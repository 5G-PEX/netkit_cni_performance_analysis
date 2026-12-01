---
runme:
  id: phase1-cni-baseline
  version: v1
shell: bash
cwd: experiments
---

# Experiment 01 — Phase-1 Attachment Baseline

## Overview

Phase 1 of the netkit datapath is
[`netkit-simple-cni`](https://github.com/tariromukute/netkit-simple-cni): each
container gets a netkit pair, a `/32` host route and a default route to a
gateway on a dummy device. There is no bridge and **no BPF** — the pair runs
netkit's default `forward` policy.

This experiment asks how that attachment performs, container to container on
one host, against:

- the **same routed topology built on a veth pair** — isolating the device;
- a **Linux bridge** — the conventional container network;
- the **OVS kernel datapath** — a widely used virtual switch.

It is the control condition for Phase 2. Whatever the BPF datapath gains later
has to be measured against these numbers, and the device-only comparison tells
us how much of any gain belongs to the netkit device itself.

**Use Case:** attachment/forwarding-engine baseline
**Complexity:** Beginner
**Estimated Time:** 30–35 minutes (about 25 of them unattended)
**Prerequisites:** see [Prerequisites](#prerequisites)

## Architecture

Every arm is two network namespaces — server `b-<arm>-s` and client
`b-<arm>-c` — attached by a CNI plugin invoked directly. There is no container
runtime in the path, and **only the CNI config differs between arms**. All six
arms are up at once on separate subnets, so runs can be interleaved.

```text
  routed arms (netkit-simple-cni)                bridged arms
  ┌─────────┐          ┌─────────┐              ┌─────────┐   ┌─────────┐
  │ b-X-c   │          │ b-X-s   │              │ b-X-c   │   │ b-X-s   │
  │  eth0   │          │  eth0   │              │  eth0   │   │  eth0   │
  └────╫────┘          └────╫────┘              └────╫────┘   └────╫────┘
    netkit|veth           netkit|veth                veth          veth
  ┌────╨────────────────────╨────┐              ┌────╨─────────────╨────┐
  │ host IP routing: /32 routes, │              │ nkb-br0 (Linux bridge)│
  │ FORWARD + conntrack, nkbgw0  │              │  or nkb-ovs0 (OVS)    │
  └──────────────────────────────┘              └───────────────────────┘
```

### Arms

| Arm | Plugin | Device | Forwarding | Netfilter on the path |
|---|---|---|---|---|
| `netkit-l3` | netkit-simple-cni | netkit, `mode l3` | host IP routing | FORWARD + conntrack |
| `netkit-l2` | netkit-simple-cni | netkit, `mode l2` | host IP routing + proxy ARP | FORWARD + conntrack |
| `veth-routed` | netkit-simple-cni (`device: veth`) | veth | identical to `netkit-l2` | FORWARD + conntrack |
| `netkit-l3-notrack` | netkit-simple-cni | netkit, `mode l3` | host IP routing | FORWARD, conntrack skipped (`raw` NOTRACK) |
| `linux-bridge` | CNI `bridge` | veth | Linux bridge (L2) | none if `br_netfilter` is not loaded |
| `ovs-kernel` | ovs-simple-cni | veth | OVS kernel datapath, `NORMAL` | none |

The comparisons it is designed to make:

| Comparison | Isolates |
|---|---|
| `netkit-l2` vs `veth-routed` | the device — same routes, proxy ARP, iptables rules and plugin code; only `ip link add … type` differs |
| `netkit-l3` vs `netkit-l2` | the netkit mode |
| `netkit-l3-notrack` vs `netkit-l3` | the share of the routed path's cost that is conntrack |
| `netkit-l3` vs `linux-bridge`, `ovs-kernel` | the forwarding engine |

### Tests

Each run executes four 10 s tests per arm, client pinned to `CLI_CPU` and
server to `SRV_CPU`:

| Test | Tool | Reported |
|---|---|---|
| TCP bulk, 1 stream | `iperf3 -O 2` | receiver Gbit/s |
| UDP, 64 B payload, unlimited rate | `iperf3 -u -b 0 -l 64` | sender and delivered kpps |
| request/response | `netperf -t TCP_RR` | trans/s, mean/p50/p90/p99 µs |
| connection rate | `netperf -t TCP_CRR` | conn/s |

TCP_RR and TCP_CRR are the metrics of the netkit paper (Borkmann & Chaignon,
eBPF'26), so later phases can be compared with its claims. Runs are
**interleaved** — run 1 of every arm, then run 2 — with the arm order rotated
each run, so drift on the host spreads across arms instead of landing on one.

### Relevant files

- `.env.phase1-cni-baseline.local` (optional, ignored by Git): overrides for the tunables (`RUNS`, `DUR`, CPUs, arms, paths)
- [`configs/phase1-cni-baseline/`](./configs/phase1-cni-baseline/): one CNI config per arm
- [`01_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/01_report.md): results and short analysis
- [`analysis/01_phase1_cni_baseline.ipynb`](./analysis/01_phase1_cni_baseline.ipynb): tables, Welch tests, interpretation
- `results/phase1-cni-baseline-<N>/`: archived runs, one directory per arm plus `env.txt`

## Prerequisites

Linux ≥ 6.7 with `CONFIG_NETKIT=y`, iproute2 ≥ 6.8, Open vSwitch, `jq`,
`iptables`, `iperf3`, `netperf`, runme, and the standard CNI plugins
(`bridge`, `host-local`) in `$CNI_PATH`. Clone
[netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni) next to this repository; `NETKIT_CNI_DIR`
defaults to that layout.

Install `netkit-simple-cni` once. The OVS arm uses whatever `ovs-simple-cni`
is already installed — on a shared testbed that copy may be one other
experiments depend on, so this cell only checks for it; install it from
[ovs-simple-cni](https://github.com/tariromukute/ovs-simple-cni) (`make install`) if it is missing.
`record-environment` logs the hash of both binaries.

```bash {"name":"install-cni-plugins","interactive":"false","excludeFromRunAll":"true"}
NETKIT_CNI_DIR=${NETKIT_CNI_DIR:-../../netkit-simple-cni}
make -C "$NETKIT_CNI_DIR" install
ls -l /opt/cni/bin/{netkit-simple-cni,ovs-simple-cni,bridge,host-local}
```

netperf is not packaged for every release (Ubuntu 24.10's archive is gone).
Build it once from source; recent gcc needs `_GNU_SOURCE` for this tree:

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

runme runs each cell with `errexit` and `pipefail`, so the cells below guard
every command that is *allowed* to fail (a `grep` with no match, a `kill` of a
process that already exited) and let everything else stop the run.

Values already in the environment win over the env file, so one-off
overrides work without editing it — e.g. a 2-minute smoke test:
`RUNS=1 DUR=2 runme run --all …`.

```bash {"name":"load-environment","interactive":"false"}
if [ -f .env.phase1-cni-baseline.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_]+$ ]] || continue      # skip comments and blank lines
        [ -n "${!key:-}" ] && continue              # already set: keep the override
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.phase1-cni-baseline.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}"
export ARMS="${ARMS:-netkit-l3 netkit-l2 veth-routed netkit-l3-notrack linux-bridge ovs-kernel}"
export RUNS="${RUNS:-5}" DUR="${DUR:-10}" SRV_CPU="${SRV_CPU:-2}" CLI_CPU="${CLI_CPU:-4}"
export NOTRACK_SUBNET="${NOTRACK_SUBNET:-10.73.0.0/16}"
export CONF_DIR="$PWD/configs/phase1-cni-baseline"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/phase1-cni-baseline}"
echo "ARMS=$ARMS"
echo "RUNS=$RUNS DUR=${DUR}s SRV_CPU=$SRV_CPU CLI_CPU=$CLI_CPU"
echo "NETKIT_CNI_DIR=$NETKIT_CNI_DIR  CNI_PATH=$CNI_PATH"
echo "TEST_RESULTS_DIR=$TEST_RESULTS_DIR"
```

Check that everything the run needs is present. This fails with the first
thing missing rather than halfway through the benchmark:

```bash {"name":"check-prerequisites","interactive":"false"}
fail() { echo "MISSING: $*"; exit 1; }
grep -q '^CONFIG_NETKIT=y' "/boot/config-$(uname -r)" || fail "CONFIG_NETKIT=y in the running kernel"
ip link add nkprobe0 type netkit peer name nkprobe1 2>/dev/null || fail "iproute2 >= 6.8 (ip link add ... type netkit)"
ip link del nkprobe0
for tool in jq iptables iperf3 netperf netserver ovs-vsctl; do
    command -v "$tool" >/dev/null || fail "$tool"
done
for plugin in netkit-simple-cni ovs-simple-cni bridge host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin (run the install-cni-plugins cell)"
done
[ -x "$NETKIT_CNI_DIR/scripts/host-teardown.sh" ] || fail "netkit-simple-cni checkout at $NETKIT_CNI_DIR"
systemctl is-active --quiet openvswitch-switch || fail "openvswitch-switch running"
for arm in $ARMS; do [ -f "$CONF_DIR/$arm.conflist" ] || fail "$CONF_DIR/$arm.conflist"; done
if ip netns list | grep -q '^b-'; then
    fail "a clean slate -- namespaces from an earlier run exist; run the cleanup-phase1-cni-baseline cell"
fi
echo "all prerequisites present"
```

```bash {"name":"create-results-directory","interactive":"false"}
rm -rf "$TEST_RESULTS_DIR"
mkdir -p "$TEST_RESULTS_DIR"
echo "Results directory: $TEST_RESULTS_DIR"
```

Record the host as it is at run time — kernel, tool versions, governor, the
exact plugin binary, and the netfilter state that the routed arms will cross:

```bash {"name":"record-environment","interactive":"false"}
{
    echo "date: $(date -Iseconds)"
    echo "host: $(hostname)"; uname -a
    lscpu | grep -E "Model name|^CPU\(s\)|Thread|Socket|NUMA node"
    echo "governor: $(cat /sys/devices/system/cpu/cpu$CLI_CPU/cpufreq/scaling_governor 2>/dev/null)"
    echo "cmdline: $(cat /proc/cmdline)"
    ip -V; iperf3 --version | sed -n 1p; netperf -V; ovs-vswitchd --version | sed -n 1p
    echo "netkit-simple-cni: $(git -C "$NETKIT_CNI_DIR" describe --always --dirty 2>/dev/null || echo 'not a git checkout')"
    sha256sum "$CNI_PATH/netkit-simple-cni" "$CNI_PATH/ovs-simple-cni"
    echo "runs=$RUNS dur=${DUR}s server_cpu=$SRV_CPU client_cpu=$CLI_CPU"
    echo "arms: $ARMS"
    echo "br_netfilter loaded: $(lsmod | grep -q br_netfilter && echo yes || echo no)"
    echo "nf_conntrack entries at start: $(cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null)"
    echo "iptables filter/nat rule counts: $(iptables -S | wc -l)/$(iptables -t nat -S | wc -l)"
    sysctl net.core.rmem_max net.core.wmem_max net.ipv4.tcp_rmem net.ipv4.tcp_wmem
} | tee "$TEST_RESULTS_DIR/env.txt"
```

## Step 2: Attach Every Arm

For each arm, create the two namespaces and call the arm's CNI plugin with
`ADD`, exactly as a runtime would. The CNI result and the assigned addresses
are kept in the arm's results directory.

The client namespace gets `tcp_tw_reuse` and a wide port range on every arm:
TCP_CRR opens tens of thousands of connections per run and would otherwise run
out of ephemeral ports.

```bash {"name":"attach-arms","interactive":"false"}
for arm in $ARMS; do
    conf=$(jq -c '.plugins[0] + {cniVersion: .cniVersion, name: .name}' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    mkdir -p "$TEST_RESULTS_DIR/$arm"
    for role in s c; do
        ns="b-$arm-$role"
        ip netns add "$ns"
        ip netns exec "$ns" ip link set lo up
        if ! result=$(CNI_COMMAND=ADD CNI_CONTAINERID="bench-$arm-$role" CNI_NETNS="/var/run/netns/$ns" \
                      CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf"); then
            echo "ADD failed for $arm/$role: $result"; exit 1
        fi
        echo "$result" >"$TEST_RESULTS_DIR/$arm/cni-add-$role.json"
        addr=$(jq -r '.ips[0].address' <<<"$result")
        echo "${addr%/*}" >"$TEST_RESULTS_DIR/$arm/ip_$role"
        printf '%-18s %s  %s\n' "$arm" "$role" "$addr"
    done
    ip netns exec "b-$arm-c" sysctl -qw net.ipv4.tcp_tw_reuse=1
    ip netns exec "b-$arm-c" sysctl -qw net.ipv4.ip_local_port_range="1024 65000"
done
```

The `netkit-l3-notrack` arm is `netkit-l3` with conntrack switched off for
traffic inside its own subnet. Every other hook and rule stays on the path:

```bash {"name":"exempt-notrack-arm","interactive":"false"}
if [[ " $ARMS " == *" netkit-l3-notrack "* ]]; then
    iptables -w -t raw -I PREROUTING -s "$NOTRACK_SUBNET" -d "$NOTRACK_SUBNET" \
        -m comment --comment nkbench -j NOTRACK
    iptables -t raw -S PREROUTING | grep nkbench
fi
```

## Step 3: Verify and Record Each Datapath

Ping across every arm, and keep a record of what each datapath looks like:
the arm's config, the host-side links, the client's address and routes, and
its offloads (veth and netkit differ here, and it matters for TCP).

```bash {"name":"verify-arms","interactive":"false"}
for arm in $ARMS; do
    srv=$(cat "$TEST_RESULTS_DIR/$arm/ip_s")
    if ip netns exec "b-$arm-c" ping -c 3 -i 0.2 -W 1 "$srv" >/dev/null; then
        echo "OK    $arm  client -> $srv"
    else
        echo "FAIL  $arm  client -> $srv"; exit 1
    fi
    {
        echo "## $arm"; jq . "$CONF_DIR/$arm.conflist"
        echo "### host links"; ip -d link show | grep -A2 -E "(nk|vt)[0-9a-f]{8}|nkb-|veth" | awk 'NR <= 40' || true
        echo "### client netns"; ip netns exec "b-$arm-c" ip -d addr show eth0
        ip netns exec "b-$arm-c" ip route
        echo "### client eth0 offloads"
        ip netns exec "b-$arm-c" ethtool -k eth0 2>/dev/null |
            grep -E "^(tcp-segmentation|generic-segmentation|generic-receive|large-receive|scatter|tx-checksumming|rx-checksumming)" || true
    } >"$TEST_RESULTS_DIR/$arm/datapath.txt" 2>&1
done
```

## Step 4: Start the Servers

One `iperf3` and one `netserver` per arm, inside the server namespace. Both
tools pin the server side themselves per test (`iperf3 -A`, `netperf -T`).

```bash {"name":"start-servers","interactive":"false"}
for arm in $ARMS; do
    ip netns exec "b-$arm-s" iperf3 -s -D -p 5201
    ip netns exec "b-$arm-s" netserver -p 12865 >/dev/null
done
sleep 1
for arm in $ARMS; do
    printf '%-18s %s\n' "$arm" "$(ip netns pids "b-$arm-s" | wc -l) server processes"
done
```

## Step 5: Run the Benchmark

Interleaved: for each run, every arm once, starting one arm later than the
previous run. With the defaults this takes about 25 minutes; with
`RUNS=1 DUR=2` (see Step 1) about 2.

```bash {"name":"run-benchmark","interactive":"false"}
read -r -a ARM_LIST <<<"$ARMS"
n=${#ARM_LIST[@]}
for r in $(seq 1 "$RUNS"); do
    for k in $(seq 0 $((n - 1))); do
        arm=${ARM_LIST[$(( (k + r - 1) % n ))]}
        out="$TEST_RESULTS_DIR/$arm"
        srv=$(cat "$out/ip_s")
        echo "$(date +%T)  run $r/$RUNS  $arm"

        # A failed test is recorded (the file holds the error) and the run
        # carries on; the notebook excludes unparseable runs and says so.
        ip netns exec "b-$arm-c" iperf3 -c "$srv" -p 5201 -t "$DUR" -O 2 \
            -A "$CLI_CPU,$SRV_CPU" -J >"$out/tcp_r$r.json" 2>&1 || echo "  WARNING: $arm tcp run $r failed"
        sleep 1
        ip netns exec "b-$arm-c" iperf3 -c "$srv" -p 5201 -u -b 0 -l 64 -t "$DUR" \
            -A "$CLI_CPU,$SRV_CPU" -J >"$out/udp64_r$r.json" 2>&1 || echo "  WARNING: $arm udp run $r failed"
        sleep 1
        ip netns exec "b-$arm-c" netperf -H "$srv" -p 12865 -t TCP_RR -l "$DUR" \
            -T "$CLI_CPU,$SRV_CPU" -P 0 -- \
            -o THROUGHPUT,MEAN_LATENCY,P50_LATENCY,P90_LATENCY,P99_LATENCY \
            >"$out/tcp_rr_r$r.csv" 2>&1 || echo "  WARNING: $arm TCP_RR run $r failed"
        sleep 1
        ip netns exec "b-$arm-c" netperf -H "$srv" -p 12865 -t TCP_CRR -l "$DUR" \
            -T "$CLI_CPU,$SRV_CPU" -P 0 -- -o THROUGHPUT \
            >"$out/tcp_crr_r$r.csv" 2>&1 || echo "  WARNING: $arm TCP_CRR run $r failed"
        sleep 1
    done
done
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR"
```

## Step 6: Quick Look

Means per arm, straight from the raw files, to confirm the run is sane before
archiving it. The full analysis — confidence intervals, significance tests,
cross-run comparison — is the notebook.

```bash {"name":"quick-summary","interactive":"false"}
printf '%-18s %10s %10s %10s %10s\n' arm "TCP Gb/s" "UDP kpps" "RR tr/s" "CRR c/s"
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    tcp=$(jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$out"/tcp_r*.json)
    udp=$(jq -s 'map(.end.sum_sent.packets / .end.sum_sent.seconds) | add / length / 1e3' "$out"/udp64_r*.json)
    rr=$(cat "$out"/tcp_rr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    crr=$(cat "$out"/tcp_crr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    printf '%-18s %10.2f %10.0f %10.0f %10.0f\n' "$arm" "$tcp" "$udp" "$rr" "$crr"
done
```

## Step 7: Archive the Run

`TEST_RESULTS_DIR` is a fixed path and `create-results-directory` wipes it, so
copy each run into `results/` before running the guide again. Set `RUN_ID` to
the next free number — the notebook picks up every
`results/phase1-cni-baseline-*` directory:

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/phase1-cni-baseline-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/01_phase1_cni_baseline.ipynb`](./analysis/01_phase1_cni_baseline.ipynb)
and run all cells.

## Results

The results and their analysis are in [`01_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/01_report.md). The
full statistics — per-run tables, p-values, cross-run checks — are in
[`analysis/01_phase1_cni_baseline.ipynb`](./analysis/01_phase1_cni_baseline.ipynb).

## Troubleshooting

- **`check-prerequisites` reports iproute2** — `ip -V` below 6.8 cannot
  create netkit devices. Upgrade iproute2 or run on a newer host.
- **`attach-arms` fails on `ovs-kernel`** — `ovs-simple-cni` creates `nkb-ovs0`
  itself; confirm `openvswitch-switch` is running and the kernel module loads
  (`modprobe openvswitch`).
- **`linux-bridge` arm has no connectivity** — if `br_netfilter` is loaded
  and `bridge-nf-call-iptables=1` (Docker sets it), bridged frames traverse
  `FORWARD`, whose policy Docker sets to `DROP`. Add
  `iptables -I FORWARD -s 10.74.0.0/16 -j ACCEPT` for the run, and record that
  the bridge arm then also pays netfilter.
- **TCP_CRR file contains an error instead of a number** — the client ran out
  of ports; check that `attach-arms` set `tcp_tw_reuse` in the client
  namespace.
- **Everything is slower than the recorded run** — check the CPU governor
  (`record-environment` logs it) and that nothing else is loading
  `SRV_CPU`/`CLI_CPU`.

## Cleanup

Removes everything the guide created: servers, namespaces (with a CNI `DEL`
per attachment), the NOTRACK rule, `nkb-br0`, `nkb-ovs0`, the `nkb-*` leases,
and the netkit-simple-cni host state for the four `nkb-*` networks. Safe to
run at any point, including after a failed run.

```bash {"name":"cleanup-phase1-cni-baseline","interactive":"false"}
for arm in $ARMS; do
    for pid in $(ip netns pids "b-$arm-s" 2>/dev/null) $(ip netns pids "b-$arm-c" 2>/dev/null); do
        kill "$pid" 2>/dev/null || true
    done
done
sleep 0.5
for arm in $ARMS; do
    conf=$(jq -c '.plugins[0] + {cniVersion: .cniVersion, name: .name}' "$CONF_DIR/$arm.conflist")
    plugin="$CNI_PATH/$(jq -r .type <<<"$conf")"
    for role in s c; do
        CNI_COMMAND=DEL CNI_CONTAINERID="bench-$arm-$role" CNI_NETNS="/var/run/netns/b-$arm-$role" \
            CNI_IFNAME=eth0 CNI_ARGS="" "$plugin" <<<"$conf" >/dev/null 2>&1 || true
        ip netns del "b-$arm-$role" 2>/dev/null || true
    done
done
while iptables -w -t raw -D PREROUTING -s "$NOTRACK_SUBNET" -d "$NOTRACK_SUBNET" \
      -m comment --comment nkbench -j NOTRACK 2>/dev/null; do :; done
ip link del nkb-br0 2>/dev/null || true
ovs-vsctl --if-exists del-br nkb-ovs0
"$NETKIT_CNI_DIR/scripts/host-teardown.sh" nkb-netkit-l3 nkb-netkit-l2 nkb-veth-routed nkb-netkit-l3-notrack || true
rm -rf /var/lib/cni/networks/nkb-linux-bridge /var/lib/cni/networks/nkb-ovs-kernel
leftovers=$( { ip netns list | grep '^b-'; ip -o link show | grep -E 'nkb|(nk|vt)[0-9a-f]{8}'
               iptables -t raw -S | grep nkbench; } || true )
if [ -n "$leftovers" ]; then echo "LEFTOVERS:"; echo "$leftovers"; exit 1; fi
echo "clean: no namespaces, links or rules left behind"
```

## References

- [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni) — the Phase-1 plugin under test
- D. Borkmann, P. Chaignon, *Netkit: Specializing Linux Packet Delivery for Container Networks*, eBPF'26
- [ovs-simple-cni](https://github.com/tariromukute/ovs-simple-cni) — the OVS arm's plugin

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, iproute2 6.10, OVS 3.4, runme 3.16
