---
runme:
  id: phase2-wire
  version: v1
shell: bash
cwd: experiments
---

# Experiment 03 — Phase-2 Wire Paths

## Overview

Experiment 02 measured container-to-container traffic on one host. BPF
forwarding beat the Linux bridge, but veth with `bpf_redirect_peer` kept up
with netkit, and was about 5 % ahead on small-packet rate. By the plan's
backlog analysis (§8.2, §8.4), that is where the devices *should* tie. Where
they should differ is traffic to and from a NIC:

| Path | netkit + BPF | veth + BPF | veth + BPF, no peer redirect | host routing, Linux bridge |
|---|---|---|---|---|
| wire → container | NIC tcx ingress → `bpf_redirect_peer`: **0** backlog passes | same: **0** | `bpf_redirect` to the host end: **1** | **1** |
| container → wire | `nk_peer` → FIB → NIC: **0** | the veth's own pass, then tcx → FIB → NIC: **1** | **1** | **1** |

This experiment measures both directions across a real 25 GbE link, and
answers:

1. **Does netkit beat veth on the path to the wire?** Predicted: yes on
   container → wire, tie on wire → container.
2. **What does the peer redirect buy on the way in?** veth with and without it
   should tie on the way out and differ on the way in.
3. **How does it compare with the netkit paper's over-the-wire claims?** The
   paper reports +37 % TCP_RR and +26 % TCP_CRR, and parity with plain host
   processes. The closest analogue to its Cilium veth baseline is veth + BPF
   without the peer redirect. Its process-to-process reference is `host-bare`:
   the client runs directly in the host namespace, with no container.

**Use Case:** the device-level netkit comparison on the paths where it applies
**Complexity:** Intermediate — it takes over the testbed's DAC ports for the duration
**Estimated Time:** 55–60 minutes (about 50 of them unattended)
**Prerequisites:** see [Prerequisites](#prerequisites)

### Predictions, recorded before the run

- **container → wire:** netkit + BPF beats both veth + BPF arms (0 vs 1 backlog
  passes): higher 64 B packet rate, and less CPU for the same TCP rate.
- **wire → container:** netkit + BPF ≈ veth + BPF (both 0), and both beat veth
  without the peer redirect (1).
- **Everywhere:** every bpf arm beats host routing and the Linux bridge.
- **Bulk TCP is capped by the 25 GbE link** in every arm (about 23.5 Gbit/s
  of payload), so arms differ in CPU cost rather than in throughput.
- **Against the paper:** `netkit-l3-bpf` beats `veth-bpf-nopeer` on TCP_RR and
  TCP_CRR (direction predicted, size not), and comes close to `host-bare`.

## Architecture

The two mlx5 ports are cabled to each other. `UPLINK` stays in the host as the
datapath's uplink. `REMOTE_PORT` moves into a network namespace that plays the
far host, running the iperf3 and netperf servers.

```text
 container ──netkit/veth── host ── ens2f0np0 ══ 25 GbE DAC ══ ens2f1np1 ── nkr3 ("remote")
 (client, CPU 4)                  (uplink,                    (IRQs CPU 1)   iperf3 / netserver
                                  IRQs CPU 6)                                (CPU 2)
 bpf arms: nk_peer / nk_ingress ─FIB→ uplink        nk_ingress on uplink tcx ingress ─→ container
 host arms: host IP routing both ways (FORWARD + conntrack, no NAT)
```

Every arm's container is the client in every test, so every connection is
opened from the container side. That keeps the host-routing arms' FORWARD rules
(replies only into the subnet) out of the way, and makes the direction of each
test explicit.

- **No NAT.** All arms set `ipMasq: false`, and the remote namespace routes
  the arms' subnets back via `UPLINK_IP`. The bpf path never NATs, so NAT on
  the host arms would measure something else.
- **A no-op program on the host arms' ingress.** `nk_ingress` sits on the
  uplink's ingress for the whole run. For host-routing arms their addresses
  aren't in the endpoint map, so it costs them one map lookup and a pass per
  packet. That is small next to the 2+ µs routed path, but it's there.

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

Six 10 s tests per arm and run, the container always the client:

| Test | Direction | Command | Primary metric |
|---|---|---|---|
| `tcp_out` | container → wire | `iperf3 -c REMOTE` | Gbit/s, and CPU on `CLI_CPU` |
| `tcp_in` | wire → container | `iperf3 -c REMOTE -R` | Gbit/s, and CPU on `UPLINK_IRQ_CPU` |
| `udp_out` | container → wire | `iperf3 -u -b 0 -l 64` | offered kpps (the sender's core does the datapath work) |
| `udp_in` | wire → container | `iperf3 -u -b 0 -l 64 -R` | delivered kpps (the uplink IRQ core does the datapath work) |

A single TCP flow over this link is limited by per-flow latency, not by any one
core: about 20 Gbit/s between plain host processes, below the 23.5 Gbit/s that
parallel flows reach. `tcp_out`/`tcp_in` therefore reflect datapath cost as
latency, and the probes' CPU times give the direct cost.
| `tcp_rr` | both | `netperf -t TCP_RR` | trans/s, latency |
| `tcp_crr` | both | `netperf -t TCP_CRR` | conn/s |

Around every test the guide records a **probe**
(`probe_<test>_r<N>.json`) with three things:

- how many packets the host IP-forwarded;
- every BPF counter: local redirects, wire sends, uplink redirects;
- the busy time, user/sys/softirq split, of the four pinned cores.

The probe proves which path each test took, and gives CPU cost where the link
caps throughput.

### Power management

Over the wire, every request/response transaction waits for a NIC interrupt to
wake an idle core. On this host an idle core may sit in C6, whose exit latency
is 290 µs, and `schedutil` scales the clock between 0.8 and 4.1 GHz. That
noise swamps effects of a few percent: without pinning, TCP_RR varies by 2×
between repetitions of the same arm. With `POWER_PIN=yes` (the default),
`prepare-nic` sets the four benchmark cores, and only those, to the
`performance` governor with every idle state deeper than 10 µs disabled. The
previous settings go into `RESTORE_FILE` and cleanup restores them.

Runs are archived as `phase2-wire-pinned-<N>` with pinning, and as
`phase2-wire-<N>` without. The notebook reports both and compares them.

### Relevant files

- `.env.phase2-wire.local` (optional, ignored by Git): overrides for the tunables, including the ports and CPUs
- [`configs/phase2-wire/`](./configs/phase2-wire/): one CNI config per arm (the uplink is added at attach time from `UPLINK`)
- [`03_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/03_report.md): results and short analysis
- [`analysis/03_phase2_wire.ipynb`](./analysis/03_phase2_wire.ipynb): tables, Welch tests, CPU cost, path verification
- `results/phase2-wire-<N>/`: archived runs

## Prerequisites

Everything [experiment 02](./02_phase2-bpf-forwarding.md#prerequisites) needs,
plus two NIC ports cabled to each other, in legacy mode with no VFs, not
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
if [ -f .env.phase2-wire.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_]+$ ]] || continue      # skip comments and blank lines
        [ -n "${!key:-}" ] && continue              # already set: keep the override
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.phase2-wire.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}" BPF_DIR="${BPF_DIR:-/usr/local/lib/netkit-simple-cni}"
export BPF_PIN="${BPF_PIN:-/sys/fs/bpf/netkit-simple-cni}"
export UPLINK="${UPLINK:-ens2f0np0}" REMOTE_PORT="${REMOTE_PORT:-ens2f1np1}" REMOTE_NS="${REMOTE_NS:-nkr3}"
export UPLINK_IP="${UPLINK_IP:-10.90.0.1}" REMOTE_IP="${REMOTE_IP:-10.90.0.2}"
export ARMS="${ARMS:-netkit-l3-bpf netkit-l2-bpf veth-bpf veth-bpf-nopeer netkit-l3 veth-routed linux-bridge host-bare}"
export RUNS="${RUNS:-5}" DUR="${DUR:-10}"
export CLI_CPU="${CLI_CPU:-4}" SRV_CPU="${SRV_CPU:-2}" UPLINK_IRQ_CPU="${UPLINK_IRQ_CPU:-6}" REMOTE_IRQ_CPU="${REMOTE_IRQ_CPU:-1}"
export RESTORE_FILE="${RESTORE_FILE:-/var/tmp/netkit-exp03-nic.restore}"
export POWER_PIN="${POWER_PIN:-yes}"
if [ "$POWER_PIN" = yes ]; then export RESULTS_NAME=phase2-wire-pinned; else export RESULTS_NAME=phase2-wire; fi
export CONF_DIR="$PWD/configs/phase2-wire"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/phase2-wire}"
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
for tool in jq iptables iperf3 netperf netserver bpftool nstat devlink ethtool; do
    command -v "$tool" >/dev/null || fail "$tool"
done
for plugin in netkit-simple-cni bridge host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin (run the install-cni-plugins cell)"
done
grep -q 'ensure_uplink' "$CNI_PATH/netkit-simple-cni" || fail "a netkit-simple-cni with uplink support (reinstall)"
[ -x "$BPF_DIR/nk-load" ] || fail "a netkit-simple-cni with per-object pins ($BPF_DIR/nk-load; reinstall)"
[ -x "$BPF_DIR/nk-attach" ] && { "$BPF_DIR/nk-attach" 2>&1 || true; } | grep -q detach-all ||
    fail "$BPF_DIR/nk-attach with detach-all (reinstall)"
[ -e "$RESTORE_FILE" ] && fail "a clean slate -- $RESTORE_FILE exists; run the cleanup-phase2-wire cell"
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
    ip -V; iperf3 --version | sed -n 1p; netperf -V; bpftool version | sed -n 1p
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
# host-bare runs TCP_CRR from the host namespace: same settings the container
# namespaces get (restored by cleanup).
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

One `iperf3` and one `netserver` in the remote namespace serve every arm, one
test at a time. Both pin themselves to `SRV_CPU` per test (`iperf3 -A`,
`netperf -T`).

```bash {"name":"start-servers","interactive":"false"}
ip netns exec "$REMOTE_NS" iperf3 -s -D -p 5201
ip netns exec "$REMOTE_NS" netserver -p 12865 >/dev/null
sleep 1
echo "$(ip netns pids "$REMOTE_NS" | wc -l) server processes in $REMOTE_NS"
```

## Step 6: Run the Benchmark

Interleaved: for each run, every arm once, starting one arm later than the
previous run. Around each test, a probe records host forwarding, the BPF
counters and per-core CPU time. About 45 minutes with the defaults.

```bash {"name":"run-benchmark","interactive":"false"}
CPUS="$CLI_CPU $SRV_CPU $UPLINK_IRQ_CPU $REMOTE_IRQ_CPU"
fwd_count() { nstat -az IpForwDatagrams | awk '/IpForwDatagrams/ {print $2}'; }
bpf_counts() {   # all 12 counters, summed over CPUs, as a JSON array
    if [ -e "$BPF_PIN/nk_fwd/maps/nk_stats" ]; then
        bpftool map dump pinned "$BPF_PIN/nk_fwd/maps/nk_stats" -j |
            jq -c '[.[] | (.formatted // .) | {k: .key, v: ([.values[].value] | add)}] | sort_by(.k) | map(.v)'
    else
        echo '[0,0,0,0,0,0,0,0,0,0,0,0]'
    fi
}
cpu_snap() {
    awk -v want=" $CPUS " '$1 ~ /^cpu[0-9]+$/ { n = substr($1, 4); if (index(want, " " n " ")) print n, $2, $3, $4, $5, $6, $7, $8, $9 }' /proc/stat
}
cpu_delta() {   # per-core busy / user / sys / softirq fractions, as JSON
    awk 'NR == FNR { for (i = 2; i <= 9; i++) b[$1, i] = $i; next }
         { tot = 0; for (i = 2; i <= 9; i++) { d[i] = $i - b[$1, i]; tot += d[i] }
           if (tot <= 0) tot = 1
           printf "%s\"%s\": {\"busy\": %.4f, \"user\": %.4f, \"sys\": %.4f, \"softirq\": %.4f}",
                  (n++ ? ", " : "{"), $1, (tot - d[5] - d[6]) / tot, (d[2] + d[3]) / tot, d[4] / tot, d[8] / tot }
         END { print "}" }' <(echo "$1") <(echo "$2")
}
run_test() {   # <stem> <ext> <command...>
    local stem=$1 ext=$2; shift 2
    local f0 b0 c0
    f0=$(fwd_count); b0=$(bpf_counts); c0=$(cpu_snap)
    "$@" >"$out/${stem}_r$r.$ext" 2>&1 || echo "  WARNING: $arm $stem run $r failed"
    jq -n --argjson fwd "$(( $(fwd_count) - f0 ))" --argjson a "$b0" --argjson b "$(bpf_counts)" \
          --argjson cpu "$(cpu_delta "$c0" "$(cpu_snap)")" \
        '{host_forwarded: $fwd,
          bpf: ([$b, $a] | transpose | map(.[0] - .[1])
                | {peer_redirect: .[0], peer_miss: .[1], ing_redirect: .[5], ing_miss: .[6],
                   peer_wire: .[10], ing_wire: .[11]}),
          cpu: $cpu}' >"$out/probe_${stem}_r$r.json"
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
        run_test tcp_out json "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -t "$DUR" -O 2 -A "$CLI_CPU,$SRV_CPU" -J
        run_test tcp_in  json "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -t "$DUR" -O 2 -A "$CLI_CPU,$SRV_CPU" -J -R
        run_test udp_out json "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
        run_test udp_in  json "${c[@]}" iperf3 -c "$REMOTE_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J -R
        run_test tcp_rr  csv "${c[@]}" netperf -H "$REMOTE_IP" -p 12865 -t TCP_RR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- \
            -o THROUGHPUT,MEAN_LATENCY,P50_LATENCY,P90_LATENCY,P99_LATENCY
        run_test tcp_crr csv "${c[@]}" netperf -H "$REMOTE_IP" -p 12865 -t TCP_CRR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- \
            -o THROUGHPUT
        printf '           out: host fwd %s, BPF wire %s | in: host fwd %s, uplink redirect %s\n' \
            "$(jq .host_forwarded "$out/probe_udp_out_r$r.json")" \
            "$(jq '.bpf.peer_wire + .bpf.ing_wire' "$out/probe_udp_out_r$r.json")" \
            "$(jq .host_forwarded "$out/probe_udp_in_r$r.json")" \
            "$(jq .bpf.ing_redirect "$out/probe_udp_in_r$r.json")"
    done
done
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR"
```

## Step 7: Quick Look

```bash {"name":"quick-summary","interactive":"false"}
printf '%-16s %8s %8s %9s %9s %8s %8s %11s\n' arm "TCPout" "TCPin" "UDPout" "UDPin" "RR" "CRR" "cpu4 out%"
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    tcpo=$(jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$out"/tcp_out_r*.json)
    tcpi=$(jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$out"/tcp_in_r*.json)
    udpo=$(jq -s 'map(.end.sum_sent.packets / .end.sum_sent.seconds) | add / length / 1e3' "$out"/udp_out_r*.json)
    udpi=$(jq -s 'map(.end.sum_received.bytes / 64 / .end.sum_received.seconds) | add / length / 1e3' "$out"/udp_in_r*.json)
    rr=$(cat "$out"/tcp_rr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    crr=$(cat "$out"/tcp_crr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    cpu=$(jq -s --arg c "$CLI_CPU" 'map(.cpu[$c].busy) | add / length * 100' "$out"/probe_tcp_out_r*.json)
    printf '%-16s %8.2f %8.2f %9.0f %9.0f %8.0f %8.0f %11.1f\n' "$arm" "$tcpo" "$tcpi" "$udpo" "$udpi" "$rr" "$crr" "$cpu"
done
echo "(Gbit/s, Gbit/s, kpps offered, kpps delivered, trans/s, conn/s, client-core busy % during tcp_out)"
```

## Step 8: Archive the Run

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/$RESULTS_NAME-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/03_phase2_wire.ipynb`](./analysis/03_phase2_wire.ipynb) and
run all cells.

## Results

The results and their analysis are in [`03_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/03_report.md). The full
statistics are in [`analysis/03_phase2_wire.ipynb`](./analysis/03_phase2_wire.ipynb).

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

```bash {"name":"cleanup-phase2-wire","interactive":"false"}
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
- [Experiment 02](./02_phase2-bpf-forwarding.md) and its [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/02_report.md)
- D. Borkmann, P. Chaignon, *Netkit: Specializing Linux Packet Delivery for Container Networks*, eBPF'26

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, mlx5 (25 GbE DAC), iproute2 6.10, bpftool 7.5, runme 3.16
