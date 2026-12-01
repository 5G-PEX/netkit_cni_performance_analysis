---
runme:
  id: phase2-bpf-forwarding
  version: v1
shell: bash
cwd: experiments
---

# Experiment 02 — Phase-2 BPF Forwarding

## Overview

Experiment 01 found that the netkit device alone gives no speedup: with no BPF
program, netkit performs exactly like veth. The routed Phase-1 topology also
trailed a Linux bridge by 11–31 %, about 0.73 µs per packet, because every
packet takes an extra backlog pass and the host's IP forwarding path.

Phase 2 adds netkit's own advantage: `"datapath": "bpf"` in
[`netkit-simple-cni`](https://github.com/tariromukute/netkit-simple-cni). A BPF
program on each container's pair looks the destination up in a map of local
containers and redirects the packet to its device, bypassing host IP
forwarding. This experiment measures what that buys, and answers three
questions:

1. **Does netkit's advantage reproduce here?** BPF forwarding against the same
   devices on host routing, and against the Linux bridge and OVS.
2. **What does L2 cost once BPF forwards?** In L2 mode every forwarded frame
   needs a MAC rewrite that L3 doesn't.
3. **Does the device matter under BPF?** netkit (`bpf_redirect` from the peer
   hook) against veth (`bpf_redirect_peer` from tc ingress). By backlog count
   they should tie container to container.

**Use Case:** single-hop forwarding baseline
**Complexity:** Beginner
**Estimated Time:** 40–45 minutes (about 35 of them unattended)
**Prerequisites:** see [Prerequisites](#prerequisites)

### Predictions, recorded before the run

From the plan, §8.5:

- `netkit-*-bpf` beats `netkit-*` by roughly the routed-path cost.
- `netkit-l3-bpf` at least matches `linux-bridge` on every metric.
- `netkit-l2-bpf` trails `netkit-l3-bpf` slightly (the MAC rewrite): low
  single-digit percent on 64 B packets, nothing measurable on bulk TCP.
- `netkit-*-bpf` ≈ `veth-bpf` container to container.

## Architecture

Every arm is two network namespaces attached by a CNI plugin invoked directly.
Only the CNI config differs between arms, and all eight run at once on
separate subnets, so runs can be interleaved.

```text
  datapath bpf, netkit                          datapath bpf, veth
  ┌─────────┐            ┌─────────┐            ┌─────────┐          ┌─────────┐
  │ client  │            │ server  │            │ client  │          │ server  │
  └────╫────┘            └────╫────┘            └────╫────┘          └────╫────┘
    netkit peer             netkit peer            veth                 veth
  nk_peer (netkit/peer) ──bpf_redirect──▶ primary   host end: nk_ingress (tcx/ingress)
  lookup dst in nk_endpoints, TTL-1, L2: MACs      ──bpf_redirect_peer──▶ server netns

  datapath host (Phase 1): host IP routing, FORWARD + conntrack, as in experiment 01
```

A destination that is not a local container (the gateway, the internet) misses
the map and goes through the host stack unchanged, so only container-to-
container traffic changes path.

### Arms

| Arm | Device | Datapath | How packets get between the namespaces |
|---|---|---|---|
| `netkit-l3-bpf` | netkit L3 | bpf | `nk_peer` → `bpf_redirect` to the server's primary |
| `netkit-l2-bpf` | netkit L2 | bpf | as above, plus MAC rewrite |
| `veth-bpf` | veth | bpf | `nk_ingress` on tcx ingress → `bpf_redirect_peer` |
| `netkit-l3` | netkit L3 | host | host IP routing (Phase-1 reference) |
| `netkit-l2` | netkit L2 | host | host IP routing + proxy ARP (Phase-1 reference) |
| `veth-routed` | veth | host | host IP routing + proxy ARP (Phase-1 reference) |
| `linux-bridge` | veth | — | Linux bridge — the bar |
| `ovs-kernel` | veth | — | OVS kernel datapath, `NORMAL` |

| Comparison | Isolates |
|---|---|
| `netkit-l3-bpf` vs `netkit-l3`, `netkit-l2-bpf` vs `netkit-l2` | what BPF forwarding buys on netkit |
| `veth-bpf` vs `veth-routed` | what BPF forwarding buys on veth |
| `netkit-l2-bpf` vs `netkit-l3-bpf` | the price of L2 under BPF |
| `netkit-l2-bpf` vs `veth-bpf` | the device, under BPF (both L2, both rewrite MACs) |
| `netkit-l3-bpf` vs `linux-bridge`, `ovs-kernel` | against the bar |

`netkit-l2`, `veth-routed`, `netkit-l2-bpf` and `veth-bpf` form a 2 × 2 —
device × datapath, all in L2 — which separates the device from the forwarding
engine.

### Tests

Identical to experiment 01: four 10 s tests per arm and run (iperf3 TCP
1 stream; iperf3 UDP, 64 B payload, unlimited rate; netperf TCP_RR; netperf
TCP_CRR), client on `CLI_CPU`, server on `SRV_CPU`, runs interleaved with a
rotating arm order.

**Fast-path check.** Around every arm-run, the benchmark records the host's
`IpForwDatagrams` and the BPF redirect counters. A bpf arm whose packets
quietly fell back to host routing would otherwise produce Phase-1 numbers
under a Phase-2 label. With the check, every measurement carries proof of
which path it took.

### Relevant files

- `.env.phase2-bpf-forwarding.local` (optional, ignored by Git): overrides for the tunables
- [`configs/phase2-bpf-forwarding/`](./configs/phase2-bpf-forwarding/): one CNI config per arm
- [`02_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/02_report.md): results and short analysis
- [`analysis/02_phase2_bpf_forwarding.ipynb`](./analysis/02_phase2_bpf_forwarding.ipynb): tables, Welch tests, the 2 × 2, fast-path verification
- `results/phase2-bpf-forwarding-<N>/`: archived runs

## Prerequisites

Everything [experiment 01](./01_phase1-cni-baseline.md#prerequisites) needs,
plus `bpftool` and `nstat` at run time, and `clang` and a C compiler to build
the datapath. Clone [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni) next to this repository.

Install `netkit-simple-cni` with its BPF datapath once. `make install` compiles
`nk_fwd.bpf.o` and the `nk-attach` helper and installs both to `BPF_DIR`. Like
experiment 01, this cell leaves any installed `ovs-simple-cni` alone.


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
ls -l /opt/cni/bin/{netkit-simple-cni,ovs-simple-cni,bridge,host-local} /usr/local/lib/netkit-simple-cni/
```

Build netperf once if the host has none (same recipe as experiment 01):

```bash {"name":"build-netperf","interactive":"false","excludeFromRunAll":"true"}
mkdir -p /root/build && cd /root/build
rm -rf netperf && git clone -q https://github.com/HewlettPackard/netperf.git
cd netperf
./autogen.sh >/dev/null 2>&1 || true   # warns about obsolete macros; configure still gets generated
./configure --enable-demo --prefix=/usr/local CFLAGS="-O2 -D_GNU_SOURCE -fcommon" >/dev/null
make -j"$(nproc)" >/dev/null && make install >/dev/null
netperf -V
```

## Step 1: Prepare Workspace

runme runs each cell with `errexit` and `pipefail`, so the cells guard every
command that is *allowed* to fail and let everything else stop the run.

Values already in the environment win over the env file, e.g. a 2-minute smoke
test: `RUNS=1 DUR=2 runme run --all …`.

```bash {"name":"load-environment","interactive":"false"}
if [ -f .env.phase2-bpf-forwarding.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_]+$ ]] || continue      # skip comments and blank lines
        [ -n "${!key:-}" ] && continue              # already set: keep the override
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.phase2-bpf-forwarding.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}"
export BPF_DIR="${BPF_DIR:-/usr/local/lib/netkit-simple-cni}"
export BPF_PIN="${BPF_PIN:-/sys/fs/bpf/netkit-simple-cni}"
export ARMS="${ARMS:-netkit-l3-bpf netkit-l2-bpf veth-bpf netkit-l3 netkit-l2 veth-routed linux-bridge ovs-kernel}"
export RUNS="${RUNS:-5}" DUR="${DUR:-10}" SRV_CPU="${SRV_CPU:-2}" CLI_CPU="${CLI_CPU:-4}"
export CONF_DIR="$PWD/configs/phase2-bpf-forwarding"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/phase2-bpf-forwarding}"
echo "ARMS=$ARMS"
echo "RUNS=$RUNS DUR=${DUR}s SRV_CPU=$SRV_CPU CLI_CPU=$CLI_CPU"
echo "NETKIT_CNI_DIR=$NETKIT_CNI_DIR  CNI_PATH=$CNI_PATH  BPF_DIR=$BPF_DIR"
echo "TEST_RESULTS_DIR=$TEST_RESULTS_DIR"
```

```bash {"name":"check-prerequisites","interactive":"false"}
fail() { echo "MISSING: $*"; exit 1; }
grep -q '^CONFIG_NETKIT=y' "/boot/config-$(uname -r)" || fail "CONFIG_NETKIT=y in the running kernel"
ip link add nkprobe0 type netkit peer name nkprobe1 2>/dev/null || fail "iproute2 >= 6.8 (ip link add ... type netkit)"
ip link del nkprobe0
for tool in jq iptables iperf3 netperf netserver ovs-vsctl bpftool nstat; do
    command -v "$tool" >/dev/null || fail "$tool"
done
for plugin in netkit-simple-cni ovs-simple-cni bridge host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin (run the install-cni-plugins cell)"
done
[ -f "$BPF_DIR/nk_fwd.bpf.o" ] && [ -x "$BPF_DIR/nk-attach" ] ||
    fail "$BPF_DIR/{nk_fwd.bpf.o,nk-attach} (run the install-cni-plugins cell)"
[ -x "$BPF_DIR/nk-load" ] || fail "a netkit-simple-cni with per-object pins ($BPF_DIR/nk-load; reinstall)"
[ -x "$NETKIT_CNI_DIR/scripts/host-teardown.sh" ] || fail "netkit-simple-cni checkout at $NETKIT_CNI_DIR"
systemctl is-active --quiet openvswitch-switch || fail "openvswitch-switch running"
for arm in $ARMS; do [ -f "$CONF_DIR/$arm.conflist" ] || fail "$CONF_DIR/$arm.conflist"; done
if ip netns list | grep -q '^b2-'; then
    fail "a clean slate -- namespaces from an earlier run exist; run the cleanup-phase2-bpf-forwarding cell"
fi
echo "all prerequisites present"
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
    echo "cmdline: $(cat /proc/cmdline)"
    ip -V; iperf3 --version | sed -n 1p; netperf -V; ovs-vswitchd --version | sed -n 1p
    bpftool version | sed -n 1p
    echo "netkit-simple-cni: $(git -C "$NETKIT_CNI_DIR" describe --always --dirty 2>/dev/null || echo 'not a git checkout')"
    sha256sum "$CNI_PATH/netkit-simple-cni" "$CNI_PATH/ovs-simple-cni" "$BPF_DIR/nk_fwd.bpf.o" "$BPF_DIR/nk-attach"
    echo "runs=$RUNS dur=${DUR}s server_cpu=$SRV_CPU client_cpu=$CLI_CPU"
    echo "arms: $ARMS"
    echo "br_netfilter loaded: $(lsmod | grep -q br_netfilter && echo yes || echo no)"
    echo "nf_conntrack entries at start: $(cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null)"
    echo "iptables filter/nat rule counts: $(iptables -S | wc -l)/$(iptables -t nat -S | wc -l)"
    sysctl net.core.rmem_max net.core.wmem_max net.ipv4.tcp_rmem net.ipv4.tcp_wmem
} | tee "$TEST_RESULTS_DIR/env.txt"
```

## Step 2: Attach Every Arm

Create the two namespaces per arm and call the arm's CNI plugin with `ADD`. For
a bpf arm, the plugin also loads and pins the BPF object (first arm only),
attaches the program to the new pair and writes the container into the
endpoint map. The client namespace gets `tcp_tw_reuse` and a wide port range
on every arm, for TCP_CRR.

```bash {"name":"attach-arms","interactive":"false"}
for arm in $ARMS; do
    conf=$(jq -c '.plugins[0] + {cniVersion: .cniVersion, name: .name}' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    mkdir -p "$TEST_RESULTS_DIR/$arm"
    for role in s c; do
        ns="b2-$arm-$role"
        ip netns add "$ns"
        ip netns exec "$ns" ip link set lo up
        if ! result=$(CNI_COMMAND=ADD CNI_CONTAINERID="bench2-$arm-$role" CNI_NETNS="/var/run/netns/$ns" \
                      CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf"); then
            echo "ADD failed for $arm/$role: $result"; exit 1
        fi
        echo "$result" >"$TEST_RESULTS_DIR/$arm/cni-add-$role.json"
        addr=$(jq -r '.ips[0].address' <<<"$result")
        echo "${addr%/*}" >"$TEST_RESULTS_DIR/$arm/ip_$role"
        printf '%-15s %s  %s\n' "$arm" "$role" "$addr"
    done
    ip netns exec "b2-$arm-c" sysctl -qw net.ipv4.tcp_tw_reuse=1
    ip netns exec "b2-$arm-c" sysctl -qw net.ipv4.ip_local_port_range="1024 65000"
done
```

## Step 3: Verify and Record Each Datapath

Ping across every arm. For bpf arms, also confirm that the program is attached
to both pairs and that both containers are in the endpoint map, and record the
loaded program. The datapath snapshot per arm is kept for the record.

```bash {"name":"verify-arms","interactive":"false"}
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    srv=$(cat "$out/ip_s")
    ip netns exec "b2-$arm-c" ping -c 3 -i 0.2 -W 1 "$srv" >/dev/null ||
        { echo "FAIL  $arm  client -> $srv"; exit 1; }
    note=""
    datapath=$(jq -r '.plugins[0].datapath // "host"' "$CONF_DIR/$arm.conflist")
    if [ "$datapath" = bpf ]; then
        attach=$( [ "$(jq -r '.plugins[0].device' "$CONF_DIR/$arm.conflist")" = veth ] && echo tcx_ingress || echo netkit_peer )
        for role in s c; do
            hif=$(jq -r '.interfaces[0].name' "$out/cni-add-$role.json")
            [ -n "$("$BPF_DIR/nk-attach" query "$hif" "$attach")" ] ||
                { echo "FAIL  $arm/$role: no program on $attach of $hif"; exit 1; }
            ip=$(cat "$out/ip_$role")
            bpftool map lookup pinned "$BPF_PIN/nk_fwd/maps/nk_endpoints" key hex $(printf '%02x ' ${ip//./ }) >/dev/null ||
                { echo "FAIL  $arm/$role: $ip not in the endpoint map"; exit 1; }
        done
        note="  (program on $attach of both pairs, both endpoints present)"
    fi
    echo "OK    $arm  client -> $srv$note"
    {
        echo "## $arm"; jq . "$CONF_DIR/$arm.conflist"
        echo "### host links"; ip -d link show | grep -A2 -E "(nk|vt)[0-9a-f]{8}|nkb2-|veth" | awk 'NR <= 40' || true
        echo "### client netns"; ip netns exec "b2-$arm-c" ip -d addr show eth0
        ip netns exec "b2-$arm-c" ip route
        echo "### client eth0 offloads"
        ip netns exec "b2-$arm-c" ethtool -k eth0 2>/dev/null |
            grep -E "^(tcp-segmentation|generic-segmentation|generic-receive|large-receive|scatter|tx-checksumming|rx-checksumming)" || true
        if [ "$datapath" = bpf ]; then
            echo "### BPF"; bpftool prog show pinned "$BPF_PIN/nk_fwd/progs/nk_peer" || true
            bpftool prog show pinned "$BPF_PIN/nk_fwd/progs/nk_ingress" || true
        fi
    } >"$out/datapath.txt" 2>&1
done
```

## Step 4: Start the Servers

```bash {"name":"start-servers","interactive":"false"}
for arm in $ARMS; do
    ip netns exec "b2-$arm-s" iperf3 -s -D -p 5201
    ip netns exec "b2-$arm-s" netserver -p 12865 >/dev/null
done
sleep 1
for arm in $ARMS; do
    printf '%-15s %s\n' "$arm" "$(ip netns pids "b2-$arm-s" | wc -l) server processes"
done
```

## Step 5: Run the Benchmark

Interleaved, as in experiment 01: for each run, every arm once, starting one
arm later than the previous run. Around each arm's four tests, the cell
records how many packets the host IP-forwarded and how many the BPF programs
redirected (`fastpath_r<N>.json`). About 35 minutes with the defaults.

```bash {"name":"run-benchmark","interactive":"false"}
fwd_count() { nstat -az IpForwDatagrams | awk '/IpForwDatagrams/ {print $2}'; }
redirect_count() {   # nk_peer + nk_ingress redirects, summed over CPUs
    [ -e "$BPF_PIN/nk_fwd/maps/nk_stats" ] || { echo 0; return; }
    bpftool map dump pinned "$BPF_PIN/nk_fwd/maps/nk_stats" -j |
        jq '[.[] | (.formatted // .) | select(.key == 0 or .key == 5) | .values[].value] | add // 0'
}

read -r -a ARM_LIST <<<"$ARMS"
n=${#ARM_LIST[@]}
for r in $(seq 1 "$RUNS"); do
    for k in $(seq 0 $((n - 1))); do
        arm=${ARM_LIST[$(( (k + r - 1) % n ))]}
        out="$TEST_RESULTS_DIR/$arm"
        srv=$(cat "$out/ip_s")
        echo "$(date +%T)  run $r/$RUNS  $arm"
        fwd0=$(fwd_count); red0=$(redirect_count)

        # A failed test is recorded (the file holds the error) and the run
        # carries on; the notebook excludes unparseable runs and says so.
        ip netns exec "b2-$arm-c" iperf3 -c "$srv" -p 5201 -t "$DUR" -O 2 \
            -A "$CLI_CPU,$SRV_CPU" -J >"$out/tcp_r$r.json" 2>&1 || echo "  WARNING: $arm tcp run $r failed"
        sleep 1
        ip netns exec "b2-$arm-c" iperf3 -c "$srv" -p 5201 -u -b 0 -l 64 -t "$DUR" \
            -A "$CLI_CPU,$SRV_CPU" -J >"$out/udp64_r$r.json" 2>&1 || echo "  WARNING: $arm udp run $r failed"
        sleep 1
        ip netns exec "b2-$arm-c" netperf -H "$srv" -p 12865 -t TCP_RR -l "$DUR" \
            -T "$CLI_CPU,$SRV_CPU" -P 0 -- \
            -o THROUGHPUT,MEAN_LATENCY,P50_LATENCY,P90_LATENCY,P99_LATENCY \
            >"$out/tcp_rr_r$r.csv" 2>&1 || echo "  WARNING: $arm TCP_RR run $r failed"
        sleep 1
        ip netns exec "b2-$arm-c" netperf -H "$srv" -p 12865 -t TCP_CRR -l "$DUR" \
            -T "$CLI_CPU,$SRV_CPU" -P 0 -- -o THROUGHPUT \
            >"$out/tcp_crr_r$r.csv" 2>&1 || echo "  WARNING: $arm TCP_CRR run $r failed"

        jq -n --argjson fwd "$(( $(fwd_count) - fwd0 ))" --argjson red "$(( $(redirect_count) - red0 ))" \
            '{host_forwarded: $fwd, bpf_redirected: $red}' >"$out/fastpath_r$r.json"
        echo "           host forwarded $(jq .host_forwarded "$out/fastpath_r$r.json"), BPF redirected $(jq .bpf_redirected "$out/fastpath_r$r.json")"
        sleep 1
    done
done
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR"
```

## Step 6: Quick Look

Means per arm, and the fast-path totals, straight from the raw files. A bpf arm
must show BPF redirects and (almost) no host forwarding; a host arm the
opposite.

```bash {"name":"quick-summary","interactive":"false"}
printf '%-15s %9s %9s %9s %9s %13s %13s\n' arm "TCP Gb/s" "UDP kpps" "RR tr/s" "CRR c/s" "host fwd" "BPF redirect"
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    tcp=$(jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$out"/tcp_r*.json)
    udp=$(jq -s 'map(.end.sum_sent.packets / .end.sum_sent.seconds) | add / length / 1e3' "$out"/udp64_r*.json)
    rr=$(cat "$out"/tcp_rr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    crr=$(cat "$out"/tcp_crr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    fwd=$(jq -s 'map(.host_forwarded) | add' "$out"/fastpath_r*.json)
    red=$(jq -s 'map(.bpf_redirected) | add' "$out"/fastpath_r*.json)
    printf '%-15s %9.2f %9.0f %9.0f %9.0f %13s %13s\n' "$arm" "$tcp" "$udp" "$rr" "$crr" "$fwd" "$red"
done
```

## Step 7: Archive the Run

`create-results-directory` wipes `TEST_RESULTS_DIR`, so copy each run into
`results/` before running the guide again. Set `RUN_ID` to the next free
number:

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/phase2-bpf-forwarding-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/02_phase2_bpf_forwarding.ipynb`](./analysis/02_phase2_bpf_forwarding.ipynb)
and run all cells.

## Results

The results and their analysis are in [`02_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/02_report.md). The full
statistics are in
[`analysis/02_phase2_bpf_forwarding.ipynb`](./analysis/02_phase2_bpf_forwarding.ipynb).

## Troubleshooting

- **`ADD failed … BPF object changed since it was loaded`** — the pinned
  programs came from a different `nk_fwd.bpf.o` than the one now installed.
  Run the cleanup cell; if another bpf network still holds the pins, tear it
  down with `scripts/host-teardown.sh <network>`.
- **A bpf arm shows host forwarding and no BPF redirects** — the fast path
  isn't being taken. `verify-arms` should have caught a missing program or
  endpoint; check `bpftool map dump pinned $BPF_PIN/nk_fwd/maps/nk_endpoints`.
- **`netkit-l2-bpf` has no connectivity but `netkit-l3-bpf` does** — the MAC
  rewrite. In L2 the endpoint must hold the server's container MAC; compare
  the map entry with `ip netns exec b2-netkit-l2-bpf-s ip link show eth0`.
- Everything in [experiment 01's troubleshooting](./01_phase1-cni-baseline.md#troubleshooting)
  applies too.

## Cleanup

Removes everything the guide created: servers, namespaces (with a CNI `DEL`
per attachment, which also removes the bpf endpoints), `nkb2-br0`, `nkb2-ovs0`,
the `nkb2-*` leases, and the netkit-simple-cni host state for the six `nkb2-*`
networks. That includes the pinned BPF programs and maps, unless another bpf
network on the host still uses them. Safe to run at any point.

```bash {"name":"cleanup-phase2-bpf-forwarding","interactive":"false"}
for arm in $ARMS; do
    for pid in $(ip netns pids "b2-$arm-s" 2>/dev/null) $(ip netns pids "b2-$arm-c" 2>/dev/null); do
        kill "$pid" 2>/dev/null || true
    done
done
sleep 0.5
for arm in $ARMS; do
    conf=$(jq -c '.plugins[0] + {cniVersion: .cniVersion, name: .name}' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    for role in s c; do
        CNI_COMMAND=DEL CNI_CONTAINERID="bench2-$arm-$role" CNI_NETNS="/var/run/netns/b2-$arm-$role" \
            CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf" >/dev/null 2>&1 || true
        ip netns del "b2-$arm-$role" 2>/dev/null || true
    done
done
ip link del nkb2-br0 2>/dev/null || true
ovs-vsctl --if-exists del-br nkb2-ovs0
"$NETKIT_CNI_DIR/scripts/host-teardown.sh" nkb2-netkit-l3-bpf nkb2-netkit-l2-bpf nkb2-veth-bpf \
    nkb2-netkit-l3 nkb2-netkit-l2 nkb2-veth-routed || true
rm -rf /var/lib/cni/networks/nkb2-linux-bridge /var/lib/cni/networks/nkb2-ovs-kernel
leftovers=$( { ip netns list | grep '^b2-'; ip -o link show | grep -E 'nkb2|(nk|vt)[0-9a-f]{8}'; } || true )
if [ -n "$leftovers" ]; then echo "LEFTOVERS:"; echo "$leftovers"; exit 1; fi
echo "clean: no namespaces or links left behind"
[ -d "$BPF_PIN" ] && echo "note: $BPF_PIN kept -- another bpf network on this host still uses it" || true
```

## References

- [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni) — the plugin, with the bpf datapath under test
- [Experiment 01](./01_phase1-cni-baseline.md) and its [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/01_report.md) — the Phase-1 baseline
- D. Borkmann, P. Chaignon, *Netkit: Specializing Linux Packet Delivery for Container Networks*, eBPF'26

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, iproute2 6.10, bpftool 7.5, OVS 3.4, runme 3.16
