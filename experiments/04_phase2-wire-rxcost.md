---
runme:
  id: phase2-wire-rxcost
  version: v1
shell: bash
cwd: experiments
---

# Experiment 04 — Phase-2 Receive-Side Cost

## Overview

Experiment 03 measured the wire paths and left one question open: **what does
it cost to receive a packet from the wire into a container?** It couldn't say,
for two reasons:

- **Receive throughput is capped by the sender.** Wire → container, every arm
  except the Linux bridge keeps up with the remote sender (about 878 kpps of
  64 B packets), so delivered rate can't separate them.
- **Busy time can't be trusted on this kernel.** The testbed kernel is built
  without `CONFIG_IRQ_TIME_ACCOUNTING`, and with NO_HZ, softirq work on a core
  that idles between bursts is charged to idle. The uplink IRQ core read
  1–3 % busy while delivering 880 kpps.

This experiment measures receive cost with **hardware counters** instead.
`perf stat -C <core> -e cycles,instructions` counts only cycles the core
actually spent executing, so an idling core neither hides work nor adds any.
Dividing by packets counted at the NIC over the same window gives cycles and
instructions per packet — on the uplink IRQ core for the way in, and on the
container's core for the way out.

A validation spike on five arms confirmed the method before this guide was
written:

- **The saturated reference checks out.** On the host-routing arm the IRQ core
  is saturated. At 4.1 GHz and 871 kpps that means 4,707 cycles per packet at
  100 % busy; perf measured 4,541, meaning about 96 % busy, which agrees with
  `/proc/stat` on that saturated core.
- **Spinning isn't inflating the counts.** Disabling the `POLL` idle state,
  which spins and would count cycles, changed nothing; it spent at most 2 ms
  of each 6 s window.

It answers:

1. **Do netkit and veth tie on the way in, as the backlog analysis predicts?**
   Both are delivered by `bpf_redirect_peer` from the NIC's tc ingress.
2. **What does leaving out the peer redirect cost, per packet?**
   `veth-bpf-nopeer` adds a queue pass on the receive core.
3. **How does receiving into a bpf container compare with receiving into a
   host process, and with host routing?**

**Use Case:** receive-side per-packet cost of the wire → container path
**Complexity:** Intermediate — it takes over the testbed's DAC ports for the duration
**Estimated Time:** 40–45 minutes (about 35 of them unattended)
**Prerequisites:** see [Prerequisites](#prerequisites)

### Predictions, recorded before the run

Informed by the five-arm validation spike above, so treat them as
expectations to confirm at n = 10 rather than blind predictions:

- **Wire → container:** `netkit-*-bpf` ≈ `veth-bpf` in cycles and instructions
  per packet.
- **The peer redirect:** `veth-bpf-nopeer` costs more than `veth-bpf` on the
  receive core; the spike shows about +500 instructions per packet.
- **Receive cost order:** every bpf arm < `host-bare` < host routing and the
  Linux bridge.
- **Container → wire:** `netkit-*-bpf` < `veth-*` in cycles per packet on the
  sending core, which is experiment 03's result measured a second way.

## Architecture

Identical to [experiment 03](./03_phase2-wire.md#architecture): the two mlx5
ports cabled back to back, `UPLINK` in the host, `REMOTE_PORT` in a namespace
playing the remote host, the same eight arms from `configs/phase2-wire/`, the
same CPU pinning. Every connection is opened from the container.

### Arms

| Arm | Device | Datapath |
|---|---|---|
| `netkit-l3-bpf` | netkit L3 | bpf, uplink |
| `netkit-l2-bpf` | netkit L2 | bpf, uplink |
| `veth-bpf` | veth | bpf, uplink, `bpf_redirect_peer` on delivery |
| `veth-bpf-nopeer` | veth | bpf, uplink, `peerRedirect: false` — the paper's baseline analogue |
| `netkit-l3` | netkit L3 | host routing |
| `veth-routed` | veth | host routing |
| `linux-bridge` | veth | Linux bridge, routed by the host to the uplink |
| `host-bare` | — | no container: the client runs in the host namespace. The ceiling, and the paper's process-to-process reference |

### Tests

Four 10 s tests per arm and run, the container always the client:

| Test | Direction | Command | Cost measured on |
|---|---|---|---|
| `udp_in` | wire → container | `iperf3 -u -b 0 -l 64 -R` | **uplink IRQ core**: cycles and instructions per packet received |
| `tcp_in` | wire → container | `iperf3 -R` | uplink IRQ core: cycles per MB received |
| `udp_out` | container → wire | `iperf3 -u -b 0 -l 64` | client core: cycles and instructions per packet sent |
| `tcp_out` | container → wire | `iperf3` | client core: cycles per MB sent |

**The perf probe.** Each test runs in the background. After 2 s of warm-up
the probe reads the uplink's NIC counters, runs
`perf stat -A -C <client core>,<uplink IRQ core> -e cycles,instructions` for
`DUR − 4` seconds, and reads the NIC counters again. Packets and bytes come
from the NIC (`/sys/class/net/<uplink>/statistics`), over exactly the perf
window. Receive tests divide by `rx_packets`/`rx_bytes`, send tests by
`tx_packets`/`tx_bytes`. The probe also records host IP forwarding and the
BPF counters over the whole test, as in experiment 03, to prove each test took
its arm's path (`probe_<test>_r<N>.json`).

### Power management

`POWER_PIN=yes` (the default) holds the four benchmark cores at the
`performance` governor with idle states deeper than 10 µs disabled, exactly as
in [experiment 03](./03_phase2-wire.md#power-management), and cleanup restores
them. A fixed clock keeps cycles comparable between arms and runs.

### Relevant files

- `.env.phase2-wire-rxcost.local` (optional, ignored by Git): overrides for the tunables, including the ports and CPUs
- [`configs/phase2-wire/`](./configs/phase2-wire/): the arms — shared with experiment 03
- [`04_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/04_report.md): results and short analysis
- [`analysis/04_phase2_wire_rxcost.ipynb`](./analysis/04_phase2_wire_rxcost.ipynb): tables, Welch tests, path verification
- `results/phase2-wire-rxcost-<N>/`: archived runs

## Prerequisites

Everything [experiment 03](./03_phase2-wire.md#prerequisites) needs, plus
`perf` for the hardware counters: everything experiment 02 needs, and two NIC
ports cabled to each other, in legacy mode with no VFs, not
attached to a bridge, and without IPv4 addresses. On this testbed that is the
mlx5 pair `ens2f0np0` ↔ `ens2f1np1`. This guide records the ports' state before
it changes anything, and its cleanup restores it.


> **Pin layout.** The CNI now pins each BPF object under its own directory
> (`$BPF_PIN/nk_fwd/{progs,maps,links}`) and attaches through pinned bpf_links;
> this guide uses that layout. The archived runs in `results/` were taken with
> the earlier flat layout (`$BPF_PIN/{progs,maps}`, prog attach). The datapath
> is otherwise unchanged -- its "not mine" returns became `NEXT`, which falls
> through to the same default pass when no other program is attached -- so the
> guide reproduces the archived arms.

```bash {"name":"install-cni-plugins","interactive":"false","excludeFromRunAll":"true"}
NETKIT_CNI_DIR=${NETKIT_CNI_DIR:-../../netkit-simple-cni}
make -C "$NETKIT_CNI_DIR" install
ls -l /opt/cni/bin/{netkit-simple-cni,bridge,host-local} /usr/local/lib/netkit-simple-cni/
```

## Step 1: Prepare Workspace

runme runs each cell with `errexit` and `pipefail`, so the cells guard every
command that is *allowed* to fail. Values already in the environment win over
the env file, e.g. a smoke test: `RUNS=1 DUR=2 runme run --all …`.

```bash {"name":"load-environment","interactive":"false"}
if [ -f .env.phase2-wire-rxcost.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_]+$ ]] || continue      # skip comments and blank lines
        [ -n "${!key:-}" ] && continue              # already set: keep the override
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.phase2-wire-rxcost.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}" BPF_DIR="${BPF_DIR:-/usr/local/lib/netkit-simple-cni}"
export BPF_PIN="${BPF_PIN:-/sys/fs/bpf/netkit-simple-cni}"
export UPLINK="${UPLINK:-ens2f0np0}" REMOTE_PORT="${REMOTE_PORT:-ens2f1np1}" REMOTE_NS="${REMOTE_NS:-nkr3}"
export UPLINK_IP="${UPLINK_IP:-10.90.0.1}" REMOTE_IP="${REMOTE_IP:-10.90.0.2}"
export ARMS="${ARMS:-netkit-l3-bpf netkit-l2-bpf veth-bpf veth-bpf-nopeer netkit-l3 veth-routed linux-bridge host-bare}"
export RUNS="${RUNS:-5}" DUR="${DUR:-10}"
export CLI_CPU="${CLI_CPU:-4}" SRV_CPU="${SRV_CPU:-2}" UPLINK_IRQ_CPU="${UPLINK_IRQ_CPU:-6}" REMOTE_IRQ_CPU="${REMOTE_IRQ_CPU:-1}"
export RESTORE_FILE="${RESTORE_FILE:-/var/tmp/netkit-exp04-nic.restore}"
export POWER_PIN="${POWER_PIN:-yes}"
if [ "$POWER_PIN" = yes ]; then export RESULTS_NAME=phase2-wire-rxcost; else export RESULTS_NAME=phase2-wire-rxcost-unpinned; fi
export CONF_DIR="$PWD/configs/phase2-wire"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/phase2-wire-rxcost}"
echo "ARMS=$ARMS"
echo "RUNS=$RUNS DUR=${DUR}s  CPUs: client=$CLI_CPU remote=$SRV_CPU uplink-irq=$UPLINK_IRQ_CPU remote-irq=$REMOTE_IRQ_CPU"
echo "UPLINK=$UPLINK ($UPLINK_IP)  REMOTE_PORT=$REMOTE_PORT in $REMOTE_NS ($REMOTE_IP)"
echo "POWER_PIN=$POWER_PIN (archived as results/$RESULTS_NAME-<N>)"
echo "TEST_RESULTS_DIR=$TEST_RESULTS_DIR"
```

This check refuses to start unless both ports are free: present in the host
namespace, legacy mode, no VFs, no bridge master, no BPF attached, no IPv4
address, and no restore file left over from an earlier run.

```bash {"name":"check-prerequisites","interactive":"false"}
fail() { echo "MISSING: $*"; exit 1; }
for tool in jq iptables iperf3 bpftool nstat devlink ethtool perf; do
    command -v "$tool" >/dev/null || fail "$tool"
done
for plugin in netkit-simple-cni bridge host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin (run the install-cni-plugins cell)"
done
grep -q 'ensure_uplink' "$CNI_PATH/netkit-simple-cni" || fail "a netkit-simple-cni with uplink support (reinstall)"
[ -x "$BPF_DIR/nk-load" ] || fail "a netkit-simple-cni with per-object pins ($BPF_DIR/nk-load; reinstall)"
[ -x "$BPF_DIR/nk-attach" ] && { "$BPF_DIR/nk-attach" 2>&1 || true; } | grep -q detach-all ||
    fail "$BPF_DIR/nk-attach with detach-all (reinstall)"
[ -e "$RESTORE_FILE" ] && fail "a clean slate -- $RESTORE_FILE exists; run the cleanup-phase2-wire-rxcost cell"
[ -e /var/tmp/netkit-exp03-nic.restore ] && fail "a clean slate -- experiment 03 was not cleaned up (run its cleanup cell)"
ip netns list | grep -qE "^(b3-|$REMOTE_NS( |$))" && fail "a clean slate -- namespaces from an earlier run exist; run cleanup"
for port in "$UPLINK" "$REMOTE_PORT"; do
    [ -e "/sys/class/net/$port" ] || fail "$port in the host namespace"
    pci=$(basename "$(readlink "/sys/class/net/$port/device")")
    [ "$(cat "/sys/class/net/$port/device/sriov_numvfs")" = 0 ] || fail "$port without VFs"
    devlink dev eswitch show "pci/$pci" 2>/dev/null | grep -q "mode legacy" || fail "$port in legacy eswitch mode"
    ! ip -o link show "$port" | grep -q " master " || fail "$port not enslaved to a bridge"
    [ -z "$(ip -4 -o addr show dev "$port")" ] || fail "$port without an IPv4 address"
    [ "$(bpftool net show dev "$port" -j | jq '[.[] | .tc, .xdp, .netkit // [] | length] | add')" = 0 ] ||
        fail "$port with no BPF programs attached"
done
for arm in $ARMS; do
    [ "$arm" = host-bare ] || [ -f "$CONF_DIR/$arm.conflist" ] || fail "$CONF_DIR/$arm.conflist"
done
echo "all prerequisites present; $UPLINK and $REMOTE_PORT are free"
```

```bash {"name":"create-results-directory","interactive":"false"}
rm -rf "$TEST_RESULTS_DIR"
mkdir -p "$TEST_RESULTS_DIR"
echo "Results directory: $TEST_RESULTS_DIR"
```

```bash {"name":"record-environment","interactive":"false"}
{
    echo "date: $(date -Iseconds)"
    echo "host: $(hostname)"; uname -a
    lscpu | grep -E "Model name|^CPU\(s\)|Thread|Socket|NUMA node"
    echo "governor: $(cat /sys/devices/system/cpu/cpu$CLI_CPU/cpufreq/scaling_governor 2>/dev/null)"
    ip -V; iperf3 --version | sed -n 1p; bpftool version | sed -n 1p; perf --version
    echo "netkit-simple-cni: $(git -C "$NETKIT_CNI_DIR" describe --always --dirty 2>/dev/null || echo 'not a git checkout')"
    sha256sum "$CNI_PATH/netkit-simple-cni" "$BPF_DIR/nk_fwd.bpf.o" "$BPF_DIR/nk-attach"
    echo "runs=$RUNS dur=${DUR}s client_cpu=$CLI_CPU remote_cpu=$SRV_CPU uplink_irq_cpu=$UPLINK_IRQ_CPU remote_irq_cpu=$REMOTE_IRQ_CPU"
    echo "arms: $ARMS"
    echo "uplink=$UPLINK remote_port=$REMOTE_PORT"
    for port in "$UPLINK" "$REMOTE_PORT"; do
        echo "--- $port"; ethtool -i "$port" | grep -E "^(driver|version|firmware-version|bus-info)"
        echo "numa: $(cat /sys/class/net/$port/device/numa_node)"
        ethtool -l "$port" | sed -n '/Current/,$p' | grep Combined
        ethtool -k "$port" | grep -E "^(generic-receive|large-receive|tcp-segmentation|rx-checksumming|tx-checksumming)"
    done
    echo "irqbalance: $(systemctl is-active irqbalance 2>/dev/null || true)"
    echo "nf_conntrack entries at start: $(cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null)"
} | tee "$TEST_RESULTS_DIR/env.txt"
```

## Step 2: Prepare the NIC

Record what's about to change in `RESTORE_FILE` first (link states, the
affinity of every completion IRQ of both ports, and the two host TCP sysctls
the `host-bare` arm needs), then:

1. Give the uplink its address.
2. Move `REMOTE_PORT` into `REMOTE_NS`, with an address and a route back to
   every arm's subnet.
3. Pin each port's completion IRQs to its own core.
4. Wait for the link.

With irqbalance inactive the pins hold. With RSS, every flow lands on one of
the port's queues, and all of them now interrupt the same core.

```bash {"name":"prepare-nic","interactive":"false"}
irqs_of() {   # all mlx5 completion IRQs of a port, by PCI address
    local pci
    pci=$(basename "$(readlink "/sys/class/net/$1/device")")
    awk -F: -v pci="$pci" '$0 ~ "mlx5_comp[0-9]+@pci:" pci { gsub(/ /, "", $1); print $1 }' /proc/interrupts
}
UP_IRQS=$(irqs_of "$UPLINK"); RE_IRQS=$(irqs_of "$REMOTE_PORT")
[ -n "$UP_IRQS" ] && [ -n "$RE_IRQS" ] || { echo "cannot find the ports' completion IRQs"; exit 1; }
{
    echo "UPLINK_WAS_UP=$(ip -o link show "$UPLINK" | grep -q '[<,]UP[,>]' && echo 1 || echo 0)"
    echo "REMOTE_WAS_UP=$(ip -o link show "$REMOTE_PORT" | grep -q '[<,]UP[,>]' && echo 1 || echo 0)"
    echo "IRQ_AFFINITY=\"$(for i in $UP_IRQS $RE_IRQS; do printf '%s:%s ' "$i" "$(cat /proc/irq/$i/smp_affinity_list)"; done)\""
    echo "CPU_POWER=\"$(for c in $CLI_CPU $SRV_CPU $UPLINK_IRQ_CPU $REMOTE_IRQ_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        printf '%s:%s' "$c" "$(cat $d/cpufreq/scaling_governor)"
        for st in $d/cpuidle/state*; do printf ':%s=%s' "$(basename $st)" "$(cat $st/disable)"; done
        printf ' '
    done)\""
    echo "HOST_TW_REUSE=$(sysctl -n net.ipv4.tcp_tw_reuse)"
    echo "HOST_PORT_RANGE=\"$(sysctl -n net.ipv4.ip_local_port_range | tr '\t' ' ')\""
} >"$RESTORE_FILE"
cat "$RESTORE_FILE" | sed 's/IRQ_AFFINITY=.*/IRQ_AFFINITY=(recorded)/'

ip addr add "$UPLINK_IP/24" dev "$UPLINK"
ip link set "$UPLINK" up
ip netns add "$REMOTE_NS"
ip link set "$REMOTE_PORT" netns "$REMOTE_NS"
ip -n "$REMOTE_NS" link set lo up
ip -n "$REMOTE_NS" addr add "$REMOTE_IP/24" dev "$REMOTE_PORT"
ip -n "$REMOTE_NS" link set "$REMOTE_PORT" up
for arm in $ARMS; do
    [ "$arm" = host-bare ] && continue       # the host is on the link itself
    subnet=$(jq -r '.plugins[0].ipam.subnet' "$CONF_DIR/$arm.conflist")
    ip -n "$REMOTE_NS" route add "$subnet" via "$UPLINK_IP"
done
# host-bare opens its connections from the host namespace: same TCP settings
# the container namespaces get (restored by cleanup).
sysctl -qw net.ipv4.tcp_tw_reuse=1
sysctl -qw net.ipv4.ip_local_port_range="1024 65000"
for i in $UP_IRQS; do echo "$UPLINK_IRQ_CPU" >"/proc/irq/$i/smp_affinity_list"; done
for i in $RE_IRQS; do echo "$REMOTE_IRQ_CPU" >"/proc/irq/$i/smp_affinity_list"; done

# Power: the four benchmark cores only (see "Power management").
if [ "$POWER_PIN" = yes ]; then
    for c in $CLI_CPU $SRV_CPU $UPLINK_IRQ_CPU $REMOTE_IRQ_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        echo performance >"$d/cpufreq/scaling_governor"
        for st in $d/cpuidle/state*; do
            if [ "$(cat "$st/latency")" -gt 10 ]; then echo 1 >"$st/disable"; fi
        done
    done
fi
{
    echo "power_pin=$POWER_PIN"
    for c in $CLI_CPU $SRV_CPU $UPLINK_IRQ_CPU $REMOTE_IRQ_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        printf 'cpu%s: governor=%s idle states:' "$c" "$(cat $d/cpufreq/scaling_governor)"
        for st in $d/cpuidle/state*; do
            printf ' %s(%sus)=%s' "$(cat $st/name)" "$(cat $st/latency)" "$( [ "$(cat $st/disable)" = 1 ] && echo off || echo on)"
        done
        echo
    done
} | tee -a "$TEST_RESULTS_DIR/env.txt"

for _ in $(seq 1 30); do
    ip netns exec "$REMOTE_NS" ping -c 1 -W 1 "$UPLINK_IP" >/dev/null 2>&1 && break
    sleep 1
done
ip netns exec "$REMOTE_NS" ping -c 3 -i 0.2 -W 1 "$UPLINK_IP" >/dev/null || { echo "no link across the DAC"; exit 1; }
echo "link up: $UPLINK ($UPLINK_IP) <-> $REMOTE_PORT in $REMOTE_NS ($REMOTE_IP), $(cat /sys/class/net/$UPLINK/speed) Mb/s"
echo "IRQs pinned: $(echo $UP_IRQS | wc -w) on CPU $UPLINK_IRQ_CPU, $(echo $RE_IRQS | wc -w) on CPU $REMOTE_IRQ_CPU"
```

## Step 3: Attach Every Arm

One container namespace per arm, the client. For bpf arms the uplink is added
to the arm's config here, from `UPLINK`, so the configs stay host-agnostic. The
first bpf ADD then points the datapath at the uplink and attaches `nk_ingress`
to it.

```bash {"name":"attach-arms","interactive":"false"}
for arm in $ARMS; do
    if [ "$arm" = host-bare ]; then          # no container: the host itself
        mkdir -p "$TEST_RESULTS_DIR/$arm"; echo "$UPLINK_IP" >"$TEST_RESULTS_DIR/$arm/ip_c"
        printf '%-16s %s (host namespace)\n' "$arm" "$UPLINK_IP"; continue
    fi
    conf=$(jq -c --arg u "$UPLINK" '.plugins[0] + {cniVersion: .cniVersion, name: .name}
             | if .datapath == "bpf" then . + {uplink: $u} else . end' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    ns="b3-$arm-c"
    mkdir -p "$TEST_RESULTS_DIR/$arm"
    ip netns add "$ns"
    ip netns exec "$ns" ip link set lo up
    if ! result=$(CNI_COMMAND=ADD CNI_CONTAINERID="bench3-$arm-c" CNI_NETNS="/var/run/netns/$ns" \
                  CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf"); then
        echo "ADD failed for $arm: $result"; exit 1
    fi
    echo "$result" >"$TEST_RESULTS_DIR/$arm/cni-add-c.json"
    addr=$(jq -r '.ips[0].address' <<<"$result")
    echo "${addr%/*}" >"$TEST_RESULTS_DIR/$arm/ip_c"
    ip netns exec "$ns" sysctl -qw net.ipv4.tcp_tw_reuse=1
    ip netns exec "$ns" sysctl -qw net.ipv4.ip_local_port_range="1024 65000"
    printf '%-16s %s\n' "$arm" "$addr"
done
```

The Linux bridge arm routes through the host's FORWARD chain, whose policy
Docker sets to DROP, and the standard bridge plugin adds no accept rules of its
own (the netkit-simple-cni arms have theirs). Open it for this arm only:

```bash {"name":"open-forward-for-bridge","interactive":"false"}
if [[ " $ARMS " == *" linux-bridge "* ]]; then
    subnet=$(jq -r '.plugins[0].ipam.subnet' "$CONF_DIR/linux-bridge.conflist")
    iptables -w -I FORWARD -s "$subnet" -m comment --comment nkbench3 -j ACCEPT
    iptables -w -I FORWARD -d "$subnet" -m conntrack --ctstate RELATED,ESTABLISHED -m comment --comment nkbench3 -j ACCEPT
    iptables -S FORWARD | grep nkbench3
fi
```

## Step 4: Verify and Record Each Datapath

Ping the remote from every arm. For bpf arms, also confirm the program on the
pair, the program on the uplink and the container's endpoint.

```bash {"name":"verify-arms","interactive":"false"}
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    if [ "$arm" = host-bare ]; then
        ping -c 3 -i 0.2 -W 1 "$REMOTE_IP" >/dev/null || { echo "FAIL  $arm -> $REMOTE_IP"; exit 1; }
        echo "OK    $arm -> $REMOTE_IP  (host namespace)"
        { echo "## host-bare"; ip route get "$REMOTE_IP"; } >"$out/datapath.txt"
        continue
    fi
    ip netns exec "b3-$arm-c" ping -c 3 -i 0.2 -W 1 "$REMOTE_IP" >/dev/null ||
        { echo "FAIL  $arm -> $REMOTE_IP"; exit 1; }
    note=""
    if [ "$(jq -r '.plugins[0].datapath // "host"' "$CONF_DIR/$arm.conflist")" = bpf ]; then
        hif=$(jq -r '.interfaces[0].name' "$out/cni-add-c.json")
        attach=$( [ "$(jq -r '.plugins[0].device' "$CONF_DIR/$arm.conflist")" = veth ] && echo tcx_ingress || echo netkit_peer )
        [ -n "$("$BPF_DIR/nk-attach" query "$hif" "$attach")" ] || { echo "FAIL  $arm: no program on $hif"; exit 1; }
        [ -n "$("$BPF_DIR/nk-attach" query "$UPLINK" tcx_ingress)" ] || { echo "FAIL  $arm: no program on $UPLINK"; exit 1; }
        ip=$(cat "$out/ip_c")
        bpftool map lookup pinned "$BPF_PIN/nk_fwd/maps/nk_endpoints" key hex $(printf '%02x ' ${ip//./ }) >/dev/null ||
            { echo "FAIL  $arm: $ip not in the endpoint map"; exit 1; }
        note="  (program on $attach of the pair and on $UPLINK, endpoint present)"
    fi
    echo "OK    $arm -> $REMOTE_IP$note"
    {
        echo "## $arm"; jq . "$CONF_DIR/$arm.conflist"
        echo "### container netns"; ip netns exec "b3-$arm-c" ip -d addr show eth0
        ip netns exec "b3-$arm-c" ip route
        echo "### container eth0 offloads"
        ip netns exec "b3-$arm-c" ethtool -k eth0 2>/dev/null |
            grep -E "^(tcp-segmentation|generic-segmentation|generic-receive|tx-checksumming)" || true
        echo "### host route to the remote"; ip route get "$REMOTE_IP"
    } >"$out/datapath.txt" 2>&1
done
```

## Step 5: Start the Remote Servers

One `iperf3` server in the remote namespace serves every arm, one test at a
time, pinned to `SRV_CPU` per test (`iperf3 -A`).

```bash {"name":"start-servers","interactive":"false"}
ip netns exec "$REMOTE_NS" iperf3 -s -D -p 5201
sleep 1
echo "$(ip netns pids "$REMOTE_NS" | wc -l) server processes in $REMOTE_NS"
```

## Step 6: Run the Benchmark

Interleaved: for each run, every arm once, starting one arm later than the
previous run. Each test runs in the background while the probe counts cycles
and instructions on the client and uplink-IRQ cores, and the NIC's packets and
bytes, over the same window. About 35 minutes with the defaults.

```bash {"name":"run-benchmark","interactive":"false"}
PERF_SECS=$(( DUR - 4 ))
[ "$PERF_SECS" -ge 1 ] || { echo "DUR must be at least 5"; exit 1; }
fwd_count() { nstat -az IpForwDatagrams | awk '/IpForwDatagrams/ {print $2}'; }
bpf_counts() {   # all 12 counters, summed over CPUs, as a JSON array
    if [ -e "$BPF_PIN/nk_fwd/maps/nk_stats" ]; then
        bpftool map dump pinned "$BPF_PIN/nk_fwd/maps/nk_stats" -j |
            jq -c '[.[] | (.formatted // .) | {k: .key, v: ([.values[].value] | add)}] | sort_by(.k) | map(.v)'
    else
        echo '[0,0,0,0,0,0,0,0,0,0,0,0]'
    fi
}
nic_snap() {   # the uplink's packet and byte counters, as JSON
    local d="/sys/class/net/$UPLINK/statistics"
    jq -n --argjson rp "$(cat $d/rx_packets)" --argjson rb "$(cat $d/rx_bytes)" \
          --argjson tp "$(cat $d/tx_packets)" --argjson tb "$(cat $d/tx_bytes)" \
          '{rp: $rp, rb: $rb, tp: $tp, tb: $tb}'
}
run_test() {   # <stem> <command...> -- the command runs for DUR seconds
    local stem=$1; shift
    local f0 b0 n0 n1 pid perf_csv="$out/perf_${stem}_r$r.csv"
    f0=$(fwd_count); b0=$(bpf_counts)
    "$@" >"$out/${stem}_r$r.json" 2>&1 &
    pid=$!
    sleep 2
    n0=$(nic_snap)
    perf stat -A -C "$CLI_CPU,$UPLINK_IRQ_CPU" -e cycles,instructions -x, -o "$perf_csv" -- sleep "$PERF_SECS"
    n1=$(nic_snap)
    wait "$pid" || echo "  WARNING: $arm $stem run $r failed"
    jq -n --argjson fwd "$(( $(fwd_count) - f0 ))" --argjson a "$b0" --argjson b "$(bpf_counts)" \
          --argjson n0 "$n0" --argjson n1 "$n1" --argjson secs "$PERF_SECS" \
          --arg cli "$CLI_CPU" --arg irq "$UPLINK_IRQ_CPU" --rawfile perf "$perf_csv" '
        ($perf | split("\n") | map(select(test("^CPU[0-9]+,"))) | map(split(","))
         | map({cpu: (.[0] | ltrimstr("CPU")), value: (.[1] | tonumber? // null), event: .[3]})) as $p
        | def ev($c; $e): ($p | map(select(.cpu == $c and .event == $e)) | .[0].value);
        {host_forwarded: $fwd,
         bpf: ([$b, $a] | transpose | map(.[0] - .[1])
               | {peer_redirect: .[0], ing_redirect: .[5], ing_miss: .[6], peer_wire: .[10], ing_wire: .[11]}),
         window_s: $secs,
         nic: {rx_packets: ($n1.rp - $n0.rp), rx_bytes: ($n1.rb - $n0.rb),
               tx_packets: ($n1.tp - $n0.tp), tx_bytes: ($n1.tb - $n0.tb)},
         client: {cpu: $cli, cycles: ev($cli; "cycles"), instructions: ev($cli; "instructions")},
         irq: {cpu: $irq, cycles: ev($irq; "cycles"), instructions: ev($irq; "instructions")}}' \
        >"$out/probe_${stem}_r$r.json"
    sleep 1
}

read -r -a ARM_LIST <<<"$ARMS"
n=${#ARM_LIST[@]}
for r in $(seq 1 "$RUNS"); do
    for k in $(seq 0 $((n - 1))); do
        arm=${ARM_LIST[$(( (k + r - 1) % n ))]}
        out="$TEST_RESULTS_DIR/$arm"
        c=(ip netns exec "b3-$arm-c"); [ "$arm" = host-bare ] && c=()
        echo "$(date +%T)  run $r/$RUNS  $arm"
        run_test udp_in  "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J -R
        run_test tcp_in  "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J -R
        run_test udp_out "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
        run_test tcp_out "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
        jq -r '"           udp_in: \(.irq.cycles / .nic.rx_packets | floor) cyc/pkt, \(.irq.instructions / .nic.rx_packets | floor) ins/pkt on the IRQ core; host fwd \(.host_forwarded), uplink redirects \(.bpf.ing_redirect)"' \
            "$out/probe_udp_in_r$r.json"
    done
done
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR"
```

## Step 7: Quick Look

Means per arm, straight from the probes: receive cost on the uplink IRQ core,
send cost on the client core.

```bash {"name":"quick-summary","interactive":"false"}
printf '%-16s %11s %11s %11s %11s %11s %11s\n' arm "in cyc/pkt" "in ins/pkt" "in cyc/MB" "out cyc/pkt" "out ins/pkt" "out cyc/MB"
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    m() { jq -s "map($2) | add / length" "$out"/probe_$1_r*.json; }
    printf '%-16s %11.0f %11.0f %11.0f %11.0f %11.0f %11.0f\n' "$arm" \
        "$(m udp_in '.irq.cycles / .nic.rx_packets')" "$(m udp_in '.irq.instructions / .nic.rx_packets')" \
        "$(m tcp_in '.irq.cycles / (.nic.rx_bytes / 1e6)')" \
        "$(m udp_out '.client.cycles / .nic.tx_packets')" "$(m udp_out '.client.instructions / .nic.tx_packets')" \
        "$(m tcp_out '.client.cycles / (.nic.tx_bytes / 1e6)')"
done
```

## Step 8: Archive the Run

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/$RESULTS_NAME-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/04_phase2_wire_rxcost.ipynb`](./analysis/04_phase2_wire_rxcost.ipynb)
and run all cells.

## Results

The results and their analysis are in [`04_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/04_report.md). The full
statistics are in [`analysis/04_phase2_wire_rxcost.ipynb`](./analysis/04_phase2_wire_rxcost.ipynb).

## Troubleshooting

- **`check-prerequisites` says a port isn't free** — something else is using
  it: VFs, switchdev mode, an address, a bridge.
  Finish or clean up that work first; this guide won't take over a port in use.
- **`no link across the DAC`** — check `ethtool ens2f0np0 | grep Link` and
  the other port inside the namespace (`ip netns exec nkr3 ethtool ens2f1np1`).
  The mlx5 pair needs both ends up.
- **A bpf arm shows host forwarding on `*_out` tests** — the FIB lookup didn't
  resolve to the uplink. Check `ip route get $REMOTE_IP` and the `nk_config`
  map (`bpftool map dump pinned $BPF_PIN/nk_fwd/maps/nk_config`).
- **A host-routing arm gets nothing on `udp_in`** — FORWARD dropped the
  stream as a new connection; the container must send first, which iperf3
  does in reverse mode.
- **`perf_*.csv` says `<not supported>` or `<not counted>`** — the hardware
  counters aren't available (a VM, or another tool holding them). Check
  `perf stat -C 6 -e cycles -- sleep 1` by hand.

## Cleanup

Removes everything the guide created, then puts the NIC back:

- servers;
- namespaces, with a CNI `DEL` per container, which also removes the bpf
  endpoints;
- the bridge FORWARD rules, `nkb3-br0`, and the netkit-simple-cni host state
  for the six `nkb3-*` networks, which detaches `nk_ingress` from the uplink
  and unpins the programs unless another bpf network uses them;
- as a last guard, anything still attached to the uplink's tc ingress.

Deleting `REMOTE_NS` returns `REMOTE_PORT` to the host. The uplink address, the
link states, the IRQ affinities, the two host TCP sysctls and the four cores'
governor and idle states are restored from `RESTORE_FILE`. Safe to
run at any point, including after a failed run.

```bash {"name":"cleanup-phase2-wire-rxcost","interactive":"false"}
for arm in $ARMS; do
    for pid in $(ip netns pids "b3-$arm-c" 2>/dev/null); do kill "$pid" 2>/dev/null || true; done
done
for pid in $(ip netns pids "$REMOTE_NS" 2>/dev/null); do kill "$pid" 2>/dev/null || true; done
sleep 0.5
for arm in $ARMS; do
    [ -f "$CONF_DIR/$arm.conflist" ] || continue   # host-bare has no container
    conf=$(jq -c '.plugins[0] + {cniVersion: .cniVersion, name: .name}' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    CNI_COMMAND=DEL CNI_CONTAINERID="bench3-$arm-c" CNI_NETNS="/var/run/netns/b3-$arm-c" \
        CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf" >/dev/null 2>&1 || true
    ip netns del "b3-$arm-c" 2>/dev/null || true
done
while rule=$(iptables -w -S FORWARD | grep -m1 -- '--comment nkbench3') && [ -n "$rule" ]; do
    eval "iptables -w ${rule/-A /-D }"
done
ip link del nkb3-br0 2>/dev/null || true
"$NETKIT_CNI_DIR/scripts/host-teardown.sh" nkb3-netkit-l3-bpf nkb3-netkit-l2-bpf nkb3-veth-bpf \
    nkb3-veth-bpf-nopeer nkb3-netkit-l3 nkb3-veth-routed || true
rm -rf /var/lib/cni/networks/nkb3-linux-bridge
rm -f "$BPF_PIN"/*/links/"$UPLINK"@* 2>/dev/null || true   # unpinning a link detaches it
"$BPF_DIR/nk-attach" detach-all "$UPLINK" tcx_ingress 2>/dev/null || true

# Put the NIC back.
UPLINK_WAS_UP=1; REMOTE_WAS_UP=0; IRQ_AFFINITY=""; HOST_TW_REUSE=""; HOST_PORT_RANGE=""; CPU_POWER=""
[ -f "$RESTORE_FILE" ] && source "$RESTORE_FILE"
for entry in $CPU_POWER; do       # cpu:governor:stateN=disable:...
    IFS=: read -r -a f <<<"$entry"
    d=/sys/devices/system/cpu/cpu${f[0]}
    echo "${f[1]}" >"$d/cpufreq/scaling_governor" 2>/dev/null || true
    for kv in "${f[@]:2}"; do echo "${kv#*=}" >"$d/cpuidle/${kv%%=*}/disable" 2>/dev/null || true; done
done
[ -n "$HOST_TW_REUSE" ] && sysctl -qw net.ipv4.tcp_tw_reuse="$HOST_TW_REUSE"
[ -n "$HOST_PORT_RANGE" ] && sysctl -qw net.ipv4.ip_local_port_range="$HOST_PORT_RANGE"
ip netns del "$REMOTE_NS" 2>/dev/null || true         # REMOTE_PORT returns to the host
for _ in $(seq 1 20); do [ -e "/sys/class/net/$REMOTE_PORT" ] && break; sleep 0.5; done
ip addr del "$UPLINK_IP/24" dev "$UPLINK" 2>/dev/null || true
if [ "$UPLINK_WAS_UP" = 1 ]; then ip link set "$UPLINK" up; else ip link set "$UPLINK" down; fi
if [ "$REMOTE_WAS_UP" = 1 ]; then ip link set "$REMOTE_PORT" up; else ip link set "$REMOTE_PORT" down; fi
for pair in $IRQ_AFFINITY; do
    echo "${pair#*:}" >"/proc/irq/${pair%%:*}/smp_affinity_list" 2>/dev/null || true
done
rm -f "$RESTORE_FILE"

problems=$( {
    ip netns list | grep -E "^(b3-|$REMOTE_NS( |$))"
    ip -o link show | grep -E 'nkb3|(nk|vt)[0-9a-f]{8}'
    [ -e "/sys/class/net/$REMOTE_PORT" ] || echo "$REMOTE_PORT not back in the host namespace"
    ip -4 -o addr show dev "$UPLINK"
    [ -n "$("$BPF_DIR/nk-attach" query "$UPLINK" tcx_ingress 2>/dev/null)" ] && echo "program still on $UPLINK"
  } || true )
if [ -n "$problems" ]; then echo "LEFTOVERS:"; echo "$problems"; exit 1; fi
echo "clean: namespaces, links and programs removed; $UPLINK and $REMOTE_PORT restored"
```

## References

- [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni) — the plugin, with the bpf datapath and uplink support
- [Experiment 03](./03_phase2-wire.md) and its [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/03_report.md) — the wire paths, and why receive cost was left open
- D. Borkmann, P. Chaignon, *Netkit: Specializing Linux Packet Delivery for Container Networks*, eBPF'26

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, mlx5 (25 GbE DAC), perf 6.11, iproute2 6.10, bpftool 7.5, runme 3.16
