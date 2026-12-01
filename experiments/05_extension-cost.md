---
runme:
  id: extension-cost
  version: v1
shell: bash
cwd: experiments
---

# Experiment 05 — The Cost of the Extension Point

## Overview

`netkit-simple-cni` lets other BPF programs run in front of its datapath:
an **extension** is linked on a container's pair ahead of the base program
(`nk_fwd`), sees every packet the container sends, and returns `NEXT` for
what it doesn't handle
([docs/extensions.md](https://github.com/tariromukute/netkit-simple-cni/blob/main/docs/extensions.md)).
Experiments 02–04 measured the base datapath alone. This one measures what the
extension point adds, which is the number any extension pays before doing
any work:

1. **What does one program in front of the base cost?** `nk_null` returns
   `NEXT` and nothing else: the pure cost of bpf_mprog running one more
   program.
2. **How does it scale?** 1, 2, 4 and 8 `nk_null`s give a per-program slope.
3. **What does a real extension cost?** `nk_isolate`, the example policy
   extension, does two lookups in the base maps and two in its own on every
   packet, then hands it on (both containers are in the same group, so the
   whole path runs and nothing is dropped).
4. **Is it the same on tcx?** veth pairs take extensions at tcx ingress
   instead of `netkit/peer`.

**Use Case:** the overhead number for the CNI's extensibility claim
**Complexity:** Beginner
**Estimated Time:** 35–40 minutes (about 30 of them unattended)
**Prerequisites:** see [Prerequisites](#prerequisites)

### Predictions, recorded before the run

- An empty program costs tens of cycles per packet (an indirect call through
  the bpf_mprog array and a return), against the ~5,000 cycles a
  container-to-container packet costs the sender in total: well under 1 % for
  `netkit-null1`, invisible in throughput within run-to-run noise.
- Cost is linear in the number of programs: `netkit-null8` ≈ 8 × `netkit-null1`,
  a few percent.
- `nk_isolate` costs more than one `nk_null` (four hash lookups), roughly
  100–250 cycles per packet: low single-digit percent at 64 B.
- TCP bulk throughput and TCP_RR latency don't move measurably: per-packet
  cost is amortised over 64 KB GSO segments, and a few tens of nanoseconds
  disappear in a ~15 µs round trip.
- veth behaves the same (tcx is also bpf_mprog).

## Architecture

Every arm is two network namespaces attached by the CNI's chain, invoked
directly: `netkit-simple-cni` with `"datapath": "bpf"`, then (for all arms but
the two bases) `netkit-ext` with the arm's extensions. All eight arms exist at
once on separate subnets, so runs are interleaved.

```text
  client netns                                               server netns
  eth0 (netkit peer)                                         eth0
     │  netkit/peer hook of the client's pair (bpf_mprog, in order):
     └─▶ [nk_null] [nk_null2] … [nk_nullN] ─NEXT─▶ nk_peer ──bpf_redirect──▶ server primary ─▶ eth0
          extensions, before-base                   base datapath (experiment 02)

  veth arms: the same chain on tcx ingress of the client's host end, base nk_ingress
```

### Arms

| Arm | Device | Programs on the client's hook, in order |
|---|---|---|
| `netkit-base` | netkit L3 | `nk_peer` |
| `netkit-null1` | netkit L3 | `nk_null`, `nk_peer` |
| `netkit-null2` | netkit L3 | 2 × `nk_null`, `nk_peer` |
| `netkit-null4` | netkit L3 | 4 × `nk_null`, `nk_peer` |
| `netkit-null8` | netkit L3 | 8 × `nk_null`, `nk_peer` |
| `netkit-isolate` | netkit L3 | `nk_isolate` (group 1 → group 1: pass), `nk_peer` |
| `veth-base` | veth | `nk_ingress` (tcx ingress) |
| `veth-null1` | veth | `nk_null_ingress`, `nk_ingress` |

The eight `nk_null`s are independent programs: the guide writes manifests
`nk_null2` … `nk_null8` that all name the same `nk_null.bpf.o` into a copy of
the BPF directory (`EXT_BPF_DIR`), and the loader, which keys everything by
manifest name, pins and links each one separately.

### Tests

Three 10 s tests per arm and run, client on `CLI_CPU`, server on `SRV_CPU`,
runs interleaved with a rotating arm order:

| Test | Command | Measured |
|---|---|---|
| `udp64` | `iperf3 -u -b 0 -l 64` | packets/s, and **cycles and instructions per packet on the client core** |
| `tcp` | `iperf3`, 1 stream | Gb/s, and client-core cycles per MB |
| `tcp_rr` | `netperf TCP_RR` | transactions/s, latency percentiles |

**Why the client core.** The extension programs, the base program, the
redirect and the server's receive softirq all run on the sending core (the
receive is queued to the sender's backlog); the server core only copies to
user space. A 64 B UDP sender saturates its core, so perf's cycle count there
is valid (experiment 04 explains why `/proc/stat` is not on this kernel).

**The perf probe.** Each measured test runs in the background; after 2 s of
warm-up, `perf stat -A -C <client>,<server> -e cycles,instructions` counts
`DUR − 4` seconds. The packets in the same window come from the base
datapath's redirect counter (`nk_stats` 0 or 5), read immediately before and
after perf, so **cycles per packet = client cycles / redirects** without
depending on iperf3's own timing.

**Fast-path and extension check.** Around every test the host's
`IpForwDatagrams` is recorded (must stay ~0), and in the `netkit-isolate` arm
`nk_isolate`'s own pass counter, which must match the redirects: proof the
extension ran on every packet.

**Power.** `POWER_PIN=yes` (default) holds both cores at the `performance`
governor with idle states deeper than 10 µs disabled, as in experiments 03/04.

### Relevant files

- `.env.extension-cost.local` (optional, ignored by Git): overrides for the tunables
- [`configs/extension-cost/`](./configs/extension-cost/): one chained CNI config per arm
- [`05_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/05_report.md): results and short analysis
- [`analysis/05_extension_cost.ipynb`](./analysis/05_extension_cost.ipynb): tables, per-program slope, Welch tests
- `results/extension-cost-<N>/`: archived runs

## Prerequisites

Everything [experiment 02](./02_phase2-bpf-forwarding.md#prerequisites) needs
(OVS is not used here), plus `perf` for the hardware counters. Install
`netkit-simple-cni` with its extensions once; `make install` puts both
plugins in `/opt/cni/bin` and the BPF objects, manifests and tools in
`BPF_DIR`:

```bash {"name":"install-cni-plugins","interactive":"false","excludeFromRunAll":"true"}
NETKIT_CNI_DIR=${NETKIT_CNI_DIR:-../../netkit-simple-cni}
make -C "$NETKIT_CNI_DIR" install
ls -l /opt/cni/bin/{netkit-simple-cni,netkit-ext,host-local} /usr/local/lib/netkit-simple-cni/
```

## Step 1: Prepare Workspace

runme runs each cell with `errexit` and `pipefail`, so the cells guard every
command that is *allowed* to fail. Values already in the environment win over
the env file, e.g. a smoke test: `RUNS=1 DUR=5 runme run --all …`.

```bash {"name":"load-environment","interactive":"false"}
if [ -f .env.extension-cost.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_]+$ ]] || continue      # skip comments and blank lines
        [ -n "${!key:-}" ] && continue              # already set: keep the override
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.extension-cost.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}"
export BPF_DIR="${BPF_DIR:-/usr/local/lib/netkit-simple-cni}"
export BPF_PIN="${BPF_PIN:-/sys/fs/bpf/netkit-simple-cni}"
export EXT_BPF_DIR="${EXT_BPF_DIR:-/var/tmp/netkit-exp05-bpf}"
export ARMS="${ARMS:-netkit-base netkit-null1 netkit-null2 netkit-null4 netkit-null8 netkit-isolate veth-base veth-null1}"
export RUNS="${RUNS:-5}" DUR="${DUR:-10}" SRV_CPU="${SRV_CPU:-2}" CLI_CPU="${CLI_CPU:-4}"
export POWER_PIN="${POWER_PIN:-yes}"
export RESTORE_FILE="${RESTORE_FILE:-/var/tmp/netkit-exp05.restore}"
export PERF_SECS=$(( DUR - 4 ))
export CONF_DIR="$PWD/configs/extension-cost"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/extension-cost}"
echo "ARMS=$ARMS"
echo "RUNS=$RUNS DUR=${DUR}s (perf window ${PERF_SECS}s) SRV_CPU=$SRV_CPU CLI_CPU=$CLI_CPU POWER_PIN=$POWER_PIN"
echo "NETKIT_CNI_DIR=$NETKIT_CNI_DIR  BPF_DIR=$BPF_DIR  EXT_BPF_DIR=$EXT_BPF_DIR"
echo "TEST_RESULTS_DIR=$TEST_RESULTS_DIR"
```

```bash {"name":"check-prerequisites","interactive":"false"}
fail() { echo "MISSING: $*"; exit 1; }
grep -q '^CONFIG_NETKIT=y' "/boot/config-$(uname -r)" || fail "CONFIG_NETKIT=y in the running kernel"
[ "$PERF_SECS" -ge 2 ] || fail "DUR of at least 6 s (the perf window is DUR-4 s)"
for tool in jq iperf3 netperf netserver bpftool nstat perf; do
    command -v "$tool" >/dev/null || fail "$tool"
done
for plugin in netkit-simple-cni netkit-ext host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin (run the install-cni-plugins cell)"
done
for f in nk_fwd.bpf.o nk_fwd.json nk_null.bpf.o nk_null.json nk_isolate.bpf.o nk_isolate.json nk-load nk-attach; do
    [ -e "$BPF_DIR/$f" ] || fail "$BPF_DIR/$f (run the install-cni-plugins cell)"
done
[ -x "$NETKIT_CNI_DIR/scripts/host-teardown.sh" ] || fail "netkit-simple-cni checkout at $NETKIT_CNI_DIR"
[ "$(perf stat -C "$CLI_CPU" -e cycles -x, -- sleep 0.1 2>&1 | grep -c ',cycles')" -ge 1 ] ||
    fail "hardware cycle counter (perf stat -e cycles)"
for arm in $ARMS; do [ -f "$CONF_DIR/$arm.conflist" ] || fail "$CONF_DIR/$arm.conflist"; done
if ip netns list | grep -q '^b5-'; then
    fail "a clean slate -- namespaces from an earlier run exist; run the cleanup-extension-cost cell"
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
    grep -H . /sys/devices/system/cpu/vulnerabilities/spectre_v2 2>/dev/null || true
    echo "cmdline: $(cat /proc/cmdline)"
    ip -V; iperf3 --version | sed -n 1p; netperf -V; bpftool version | sed -n 1p; perf --version
    echo "netkit-simple-cni: $(git -C "$NETKIT_CNI_DIR" describe --always --dirty 2>/dev/null || echo 'not a git checkout')"
    sha256sum "$CNI_PATH/netkit-simple-cni" "$CNI_PATH/netkit-ext" "$BPF_DIR"/*.bpf.o "$BPF_DIR/nk-load" "$BPF_DIR/nk-attach"
    echo "runs=$RUNS dur=${DUR}s perf_window=${PERF_SECS}s server_cpu=$SRV_CPU client_cpu=$CLI_CPU"
    echo "arms: $ARMS"
    echo "nf_conntrack entries at start: $(cat /proc/sys/net/netfilter/nf_conntrack_count 2>/dev/null)"
} | tee "$TEST_RESULTS_DIR/env.txt"
```

## Step 2: Prepare the Host

Build the experiment's BPF directory: a copy of `BPF_DIR` plus manifests
`nk_null2` … `nk_null8`, each a renamed copy of `nk_null.json` naming the same
object. Then record the two cores' power settings and pin them.

```bash {"name":"prepare-host","interactive":"false"}
rm -rf "$EXT_BPF_DIR"
cp -a "$BPF_DIR" "$EXT_BPF_DIR"
for i in $(seq 2 8); do
    jq --arg n "nk_null$i" '.name = $n | .description = "copy of nk_null (experiment 05)"' \
        "$EXT_BPF_DIR/nk_null.json" >"$EXT_BPF_DIR/nk_null$i.json"
done
ls "$EXT_BPF_DIR"

{
    echo "CPU_POWER=\"$(for c in $CLI_CPU $SRV_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        printf '%s:%s' "$c" "$(cat $d/cpufreq/scaling_governor)"
        for st in $d/cpuidle/state*; do printf ':%s=%s' "$(basename $st)" "$(cat $st/disable)"; done
        printf ' '
    done)\""
} >"$RESTORE_FILE"
if [ "$POWER_PIN" = yes ]; then
    for c in $CLI_CPU $SRV_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        echo performance >"$d/cpufreq/scaling_governor"
        for st in $d/cpuidle/state*; do
            if [ "$(cat "$st/latency")" -gt 10 ]; then echo 1 >"$st/disable"; fi
        done
    done
fi
{
    echo "power_pin=$POWER_PIN"
    for c in $CLI_CPU $SRV_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        printf 'cpu%s: governor=%s idle states:' "$c" "$(cat $d/cpufreq/scaling_governor)"
        for st in $d/cpuidle/state*; do
            printf ' %s(%sus)=%s' "$(cat $st/name)" "$(cat $st/latency)" "$( [ "$(cat $st/disable)" = 1 ] && echo off || echo on)"
        done
        echo
    done
} | tee -a "$TEST_RESULTS_DIR/env.txt"
```

## Step 3: Attach Every Arm

For each arm and role, run the conflist the way a runtime would: the base
plugin's `ADD`, then `netkit-ext`'s `ADD` with the base result as
`prevResult`. Both plugins are pointed at `EXT_BPF_DIR`.

```bash {"name":"attach-arms","interactive":"false"}
for arm in $ARMS; do
    cl="$CONF_DIR/$arm.conflist"
    base=$(jq -c --arg d "$EXT_BPF_DIR" '.plugins[0] + {cniVersion: .cniVersion, name: .name, bpfDir: $d}' "$cl")
    ext=$(jq -c --arg d "$EXT_BPF_DIR" '.plugins[1] // empty | . + {bpfDir: $d}' "$cl")
    [ -n "$ext" ] && ext=$(jq -c --argjson e "$ext" '$e + {cniVersion: .cniVersion, name: .name}' "$cl")
    mkdir -p "$TEST_RESULTS_DIR/$arm"
    for role in s c; do
        ns="b5-$arm-$role"; cid="bench5-$arm-$role"
        ip netns add "$ns"
        ip netns exec "$ns" ip link set lo up
        export CNI_COMMAND=ADD CNI_CONTAINERID="$cid" CNI_NETNS="/var/run/netns/$ns" CNI_IFNAME=eth0 CNI_ARGS=""
        if ! result=$("$CNI_PATH/netkit-simple-cni" <<<"$base"); then
            echo "ADD failed for $arm/$role: $result"; exit 1
        fi
        if [ -n "$ext" ]; then
            if ! out=$("$CNI_PATH/netkit-ext" <<<"$(jq -c --argjson p "$result" '. + {prevResult: $p}' <<<"$ext")"); then
                echo "netkit-ext ADD failed for $arm/$role: $out"; exit 1
            fi
        fi
        unset CNI_COMMAND CNI_CONTAINERID CNI_NETNS CNI_IFNAME CNI_ARGS
        echo "$result" >"$TEST_RESULTS_DIR/$arm/cni-add-$role.json"
        addr=$(jq -r '.ips[0].address' <<<"$result")
        echo "${addr%/*}" >"$TEST_RESULTS_DIR/$arm/ip_$role"
        printf '%-15s %s  %s  %s extensions\n' "$arm" "$role" "$addr" "$(jq '.plugins[1].extensions // [] | length' "$cl")"
    done
    ip netns exec "b5-$arm-c" sysctl -qw net.ipv4.tcp_tw_reuse=1
done
```

## Step 4: Verify the Chains

Ping across every arm, and check the client's hook holds exactly the arm's
extensions followed by the base program. The per-arm snapshot goes to
`datapath.txt`.

```bash {"name":"verify-arms","interactive":"false"}
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"; cl="$CONF_DIR/$arm.conflist"
    srv=$(cat "$out/ip_s")
    ip netns exec "b5-$arm-c" ping -c 3 -i 0.2 -W 1 "$srv" >/dev/null ||
        { echo "FAIL  $arm  client -> $srv"; exit 1; }
    device=$(jq -r '.plugins[0].device' "$cl")
    if [ "$device" = veth ]; then hook=tcx_ingress; base_prog=nk_ingress; else hook=netkit_peer; base_prog=nk_peer; fi
    n_ext=$(jq '.plugins[1].extensions // [] | length' "$cl")
    hif=$(jq -r '.interfaces[0].name' "$out/cni-add-c.json")
    ids=$("$BPF_DIR/nk-attach" query "$hif" "$hook")
    base_id=$(bpftool prog show pinned "$BPF_PIN/nk_fwd/progs/$base_prog" -j | jq .id)
    [ "$(wc -l <<<"$ids")" -eq $(( n_ext + 1 )) ] ||
        { echo "FAIL  $arm: $(wc -l <<<"$ids") programs on $hook of $hif, expected $(( n_ext + 1 ))"; exit 1; }
    [ "$(tail -1 <<<"$ids")" = "$base_id" ] || { echo "FAIL  $arm: the base program is not last on $hook"; exit 1; }
    echo "OK    $arm  client -> $srv   $hook of $hif: $(echo $ids)  (base $base_id last)"
    {
        echo "## $arm"; jq . "$cl"
        echo "### $hook of $hif, in order"
        for id in $ids; do bpftool prog show id "$id" | sed -n 1p; done
        echo "### links"; ls "$BPF_PIN"/*/links/ | grep -B1 -F "$hif" || true
    } >"$out/datapath.txt" 2>&1
done
```

## Step 5: Start the Servers

```bash {"name":"start-servers","interactive":"false"}
for arm in $ARMS; do
    ip netns exec "b5-$arm-s" iperf3 -s -D -p 5201
    ip netns exec "b5-$arm-s" netserver -p 12865 >/dev/null
done
sleep 1
for arm in $ARMS; do
    printf '%-15s %s\n' "$arm" "$(ip netns pids "b5-$arm-s" | wc -l) server processes"
done
```

## Step 6: Run the Benchmark

For each run, every arm once, starting one arm later than the previous run.
`udp64` and `tcp` carry the perf probe (`probe_<test>_r<N>.json`); `tcp_rr`
does not. About 30 minutes with the defaults.

```bash {"name":"run-benchmark","interactive":"false"}
fwd_count() { nstat -az IpForwDatagrams | awk '/IpForwDatagrams/ {print $2}'; }
redirects() {   # nk_peer + nk_ingress local redirects, summed over CPUs
    bpftool map dump pinned "$BPF_PIN/nk_fwd/maps/nk_stats" -j |
        jq '[.[] | (.formatted // .) | select(.key == 0 or .key == 5) | .values[].value] | add // 0'
}
iso_passed() {  # nk_isolate's pass counter (0 when it isn't loaded)
    [ -e "$BPF_PIN/nk_isolate/maps/nk_iso_stats" ] || { echo 0; return; }
    bpftool map dump pinned "$BPF_PIN/nk_isolate/maps/nk_iso_stats" -j |
        jq '[.[] | (.formatted // .) | select(.key == 0) | .values[].value] | add // 0'
}
run_probed() {   # <stem> <command...> -- the command runs for DUR seconds
    local stem=$1; shift
    local f0 pid r0 r1 i0 i1 perf_csv="$out/perf_${stem}_r$r.csv"
    f0=$(fwd_count)
    "$@" >"$out/${stem}_r$r.json" 2>&1 &
    pid=$!
    sleep 2
    r0=$(redirects); i0=$(iso_passed)
    perf stat -A -C "$CLI_CPU,$SRV_CPU" -e cycles,instructions -x, -o "$perf_csv" -- sleep "$PERF_SECS"
    r1=$(redirects); i1=$(iso_passed)
    wait "$pid" || echo "  WARNING: $arm $stem run $r failed"
    jq -n --argjson fwd "$(( $(fwd_count) - f0 ))" --argjson red "$(( r1 - r0 ))" --argjson iso "$(( i1 - i0 ))" \
          --argjson secs "$PERF_SECS" --arg cli "$CLI_CPU" --arg srv "$SRV_CPU" --rawfile perf "$perf_csv" '
        ($perf | split("\n") | map(select(test("^CPU[0-9]+,"))) | map(split(","))
         | map({cpu: (.[0] | ltrimstr("CPU")), value: (.[1] | tonumber? // null), event: .[3]})) as $p
        | def ev($c; $e): ($p | map(select(.cpu == $c and .event == $e)) | .[0].value);
        {host_forwarded: $fwd, redirects: $red, iso_passed: $iso, window_s: $secs,
         client: {cpu: $cli, cycles: ev($cli; "cycles"), instructions: ev($cli; "instructions")},
         server: {cpu: $srv, cycles: ev($srv; "cycles"), instructions: ev($srv; "instructions")}}' \
        >"$out/probe_${stem}_r$r.json"
    sleep 1
}

read -r -a ARM_LIST <<<"$ARMS"
n=${#ARM_LIST[@]}
for r in $(seq 1 "$RUNS"); do
    for k in $(seq 0 $((n - 1))); do
        arm=${ARM_LIST[$(( (k + r - 1) % n ))]}
        out="$TEST_RESULTS_DIR/$arm"
        srv=$(cat "$out/ip_s")
        c=(ip netns exec "b5-$arm-c")
        echo "$(date +%T)  run $r/$RUNS  $arm"
        run_probed udp64 "${c[@]}" iperf3 -c "$srv" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
        run_probed tcp   "${c[@]}" iperf3 -c "$srv" -p 5201 -t "$DUR" -O 2 -A "$CLI_CPU,$SRV_CPU" -J
        "${c[@]}" netperf -H "$srv" -p 12865 -t TCP_RR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- \
            -o THROUGHPUT,MEAN_LATENCY,P50_LATENCY,P90_LATENCY,P99_LATENCY \
            >"$out/tcp_rr_r$r.csv" 2>&1 || echo "  WARNING: $arm TCP_RR run $r failed"
        p="$out/probe_udp64_r$r.json"
        printf '           udp64: %s redirects, %s cycles/pkt, host fwd %s%s\n' \
            "$(jq .redirects "$p")" \
            "$(jq 'if .redirects > 0 then (.client.cycles / .redirects | floor) else "n/a" end' "$p")" \
            "$(jq .host_forwarded "$p")" \
            "$( [ "$(jq .iso_passed "$p")" != 0 ] && echo ", nk_isolate passed $(jq .iso_passed "$p")" )"
        sleep 1
    done
done
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR"
```

## Step 7: Quick Look

Means per arm straight from the raw files, with the client-core cost relative
to the arm's device base.

```bash {"name":"quick-summary","interactive":"false"}
printf '%-15s %9s %11s %8s %9s %9s %9s\n' arm "UDP kpps" "cyc/pkt" "vs base" "ins/pkt" "TCP Gb/s" "RR tr/s"
declare -A CPP
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm"
    udp=$(jq -s 'map(.end.sum_sent.packets / .end.sum_sent.seconds) | add / length / 1e3' "$out"/udp64_r*.json)
    cpp=$(jq -s 'map(select(.redirects > 0) | .client.cycles / .redirects) | add / length' "$out"/probe_udp64_r*.json)
    ipp=$(jq -s 'map(select(.redirects > 0) | .client.instructions / .redirects) | add / length' "$out"/probe_udp64_r*.json)
    tcp=$(jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$out"/tcp_r*.json)
    rr=$(cat "$out"/tcp_rr_r*.csv | awk -F, '{s += $1; n++} END {print s / n}')
    CPP[$arm]=$cpp
    base=${CPP[${arm%%-*}-base]:-$cpp}
    printf '%-15s %9.0f %11.0f %+7.1f%% %9.0f %9.2f %9.0f\n' "$arm" "$udp" "$cpp" \
        "$(echo "($cpp / $base - 1) * 100" | bc -l)" "$ipp" "$tcp" "$rr"
done
```

## Step 8: Archive the Run

`create-results-directory` wipes `TEST_RESULTS_DIR`, so copy each run into
`results/` before running the guide again. Set `RUN_ID` to the next free
number:

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/extension-cost-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/05_extension_cost.ipynb`](./analysis/05_extension_cost.ipynb)
and run all cells.

## Step 9 (optional): Profile the Extension Call

Steps 1–8 measure *what* an extension costs. This step asks *where* those
cycles go, on the sending core, with the 64 B UDP stream as the load:

- **Counters**: indirect branches and their mispredictions, all
  mispredictions, instruction-cache misses and stall cycles, iTLB walks, and
  the front-end re-steer cycles that follow a misprediction.
- **Top-down (levels 1–2)**: the share of pipeline slots that were front-end
  bound (fetch latency, fetch bandwidth), bad speculation, back-end bound,
  or retiring.
- **`perf record`**: cycles by symbol. The JITed extension programs appear as
  `bpf_prog_<tag>_<name>` (`net.core.bpf_jit_kallsyms=1`); netkit's program
  loop is inlined into `netkit_xmit`, tcx's into `tcx_run`.

Everything is normalised per packet with the base datapath's redirect
counter over the same window. Compare arms by subtraction: what grows from
`netkit-base` to `netkit-null8`, ÷ 8, is one program's share.

Run it on a subset of arms, into its own results directory, after the setup
cells (it needs the arms attached and the servers started):

```sh
export ARMS="netkit-base netkit-null1 netkit-null8 veth-base veth-null1" \
       TEST_RESULTS_DIR=/tmp/netkit-datapath/extension-cost-profile
runme run load-environment check-prerequisites create-results-directory record-environment \
    prepare-host attach-arms verify-arms start-servers profile-extension-call cleanup-extension-cost \
    --stateful --filename experiments/05_extension-cost.md
RUN_ID=1 runme run load-environment archive-profile --stateful --filename experiments/05_extension-cost.md
```

```bash {"name":"profile-extension-call","interactive":"false","excludeFromRunAll":"true"}
PROFILE_REPS=${PROFILE_REPS:-3}; WIN=${PROFILE_SECS:-5}
sysctl -qw net.core.bpf_jit_kallsyms=1
redirects() {
    bpftool map dump pinned "$BPF_PIN/nk_fwd/maps/nk_stats" -j |
        jq '[.[] | (.formatted // .) | select(.key == 0 or .key == 5) | .values[].value] | add // 0'
}
EV1=cycles,instructions,br_inst_retired.all_branches,br_inst_retired.indirect,br_misp_retired.all_branches,br_misp_retired.indirect
EV2=cycles,frontend_retired.l1i_miss,icache_data.stalls,itlb_misses.walk_completed,int_misc.clear_resteer_cycles,baclears.any
for arm in $ARMS; do
    out="$TEST_RESULTS_DIR/$arm/profile"; mkdir -p "$out"
    srv=$(cat "$TEST_RESULTS_DIR/$arm/ip_s")
    for r in $(seq 1 "$PROFILE_REPS"); do
        echo "$(date +%T)  $arm  rep $r"
        # One long stream per rep; the four windows run back to back inside it.
        ip netns exec "b5-$arm-c" iperf3 -c "$srv" -p 5201 -u -b 0 -l 64 -t $(( 4 * WIN + 6 )) \
            -A "$CLI_CPU,$SRV_CPU" -J >"$out/udp64_r$r.json" 2>&1 &
        pid=$!
        sleep 2
        for w in ev1 ev2 topdown record; do
            r0=$(redirects)
            case $w in
                ev1|ev2)
                    ev=$( [ $w = ev1 ] && echo "$EV1" || echo "$EV2" )
                    perf stat -C "$CLI_CPU" -e "$ev" -x, -o "$out/${w}_r$r.csv" -- sleep "$WIN" ;;
                topdown)
                    perf stat -C "$CLI_CPU" -M TopdownL1,TopdownL2 -x, -o "$out/topdown_r$r.csv" -- sleep "$WIN" ;;
                record)
                    perf record -q -C "$CLI_CPU" -e cycles -F 9999 -o "$out/perf_r$r.data" -- sleep "$WIN" 2>/dev/null ;;
            esac
            echo "$w $(( $(redirects) - r0 ))" >>"$out/packets_r$r.txt"
        done
        wait "$pid" || echo "  WARNING: $arm stream rep $r ended with an error"
        perf report -i "$out/perf_r$r.data" --stdio --no-children --sort sym --percent-limit 0.1 -q \
            >"$out/symbols_r$r.txt" 2>/dev/null
        rm -f "$out/perf_r$r.data"
        printf '             %s\n' "$(sed -n 1,4p "$out/symbols_r$r.txt" | awk '{printf "%s %s  ", $1, $3}')"
        sleep 1
    done
done
echo "$(date +%T)  profile done -- $TEST_RESULTS_DIR/<arm>/profile/"
```

```bash {"name":"archive-profile","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=1}
dest="results/extension-cost-profile-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

## Results

The results and their analysis are in [`05_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/05_report.md).

## Troubleshooting

- **`netkit-ext ADD failed … a different build of 'nk_null' … is loaded`**: an
  earlier run left pins from another build. Run the cleanup cell; if another
  network still uses the pins, `scripts/host-teardown.sh <network>` first.
- **`verify-arms`: wrong number of programs on the hook**: an extension's
  manifest has no program for the arm's device, or a stale link pin is left
  from an earlier run (`ls $BPF_PIN/*/links/`).
- **`nk_isolate passed` is 0 in the isolate arm**: the containers have no
  group (the `isolate.group` key in the conflist); traffic then passes
  without the group lookups, and the arm under-measures the extension.
- **`cyc/pkt` is `n/a`**: no redirects in the window, so the fast path wasn't
  taken; `verify-arms` and `bpftool map dump pinned $BPF_PIN/nk_fwd/maps/nk_endpoints`.
- Everything in [experiment 02's troubleshooting](./02_phase2-bpf-forwarding.md#troubleshooting)
  applies too.

## Cleanup

Removes everything the guide created: servers, namespaces (with the chained
`DEL`, `netkit-ext` first), the `nkb5-*` networks' host state including the
pinned objects if nothing else uses them, `EXT_BPF_DIR`, and the power
settings. Safe to run at any point.

```bash {"name":"cleanup-extension-cost","interactive":"false"}
for arm in $ARMS; do
    for pid in $(ip netns pids "b5-$arm-s" 2>/dev/null) $(ip netns pids "b5-$arm-c" 2>/dev/null); do
        kill "$pid" 2>/dev/null || true
    done
done
sleep 0.5
for arm in $ARMS; do
    cl="$CONF_DIR/$arm.conflist"
    [ -f "$cl" ] || continue
    base=$(jq -c --arg d "$EXT_BPF_DIR" '.plugins[0] + {cniVersion: .cniVersion, name: .name, bpfDir: $d}' "$cl")
    ext=$(jq -c --arg d "$EXT_BPF_DIR" '.plugins[1] // empty | . + {bpfDir: $d}' "$cl")
    for role in s c; do
        export CNI_COMMAND=DEL CNI_CONTAINERID="bench5-$arm-$role" CNI_NETNS="/var/run/netns/b5-$arm-$role" CNI_IFNAME=eth0 CNI_ARGS=""
        if [ -n "$ext" ] && [ -x "$CNI_PATH/netkit-ext" ]; then
            jq -c --argjson e "$ext" '$e + {cniVersion: .cniVersion, name: .name}' "$cl" |
                "$CNI_PATH/netkit-ext" >/dev/null 2>&1 || true
        fi
        "$CNI_PATH/netkit-simple-cni" <<<"$base" >/dev/null 2>&1 || true
        unset CNI_COMMAND CNI_CONTAINERID CNI_NETNS CNI_IFNAME CNI_ARGS
        ip netns del "b5-$arm-$role" 2>/dev/null || true
    done
done
"$NETKIT_CNI_DIR/scripts/host-teardown.sh" $(for arm in $ARMS; do printf 'nkb5-%s ' "$arm"; done) || true
rm -rf "$EXT_BPF_DIR"

CPU_POWER=""
[ -f "$RESTORE_FILE" ] && source "$RESTORE_FILE"
for entry in $CPU_POWER; do       # cpu:governor:stateN=disable:...
    IFS=: read -r -a f <<<"$entry"
    d=/sys/devices/system/cpu/cpu${f[0]}
    echo "${f[1]}" >"$d/cpufreq/scaling_governor" 2>/dev/null || true
    for kv in "${f[@]:2}"; do echo "${kv#*=}" >"$d/cpuidle/${kv%%=*}/disable" 2>/dev/null || true; done
done
rm -f "$RESTORE_FILE"

leftovers=$( { ip netns list | grep '^b5-'; ip -o link show | grep -E '(nk|vt)[0-9a-f]{8}'; } || true )
if [ -n "$leftovers" ]; then echo "LEFTOVERS:"; echo "$leftovers"; exit 1; fi
echo "clean: no namespaces or links left behind"
[ -d "$BPF_PIN" ] && echo "note: $BPF_PIN kept -- another bpf network on this host still uses it" || true
```

## References

- [netkit-simple-cni extensions](https://github.com/tariromukute/netkit-simple-cni/blob/main/docs/extensions.md): the ABI, manifests, ordering
- [Experiment 02](./02_phase2-bpf-forwarding.md): the base datapath, container to container
- [Experiment 04](./04_phase2-wire-rxcost.md): the cycle-counter method and power pinning

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, perf 6.11, iproute2 6.10, bpftool 7.5, runme 3.16
