---
runme:
  id: k8s-cilium
  version: v1
shell: bash
cwd: experiments
---

# Experiment 06 — netkit-simple-cni vs Cilium on Kubernetes

## Overview

Experiments 01–05 compared netkit-simple-cni with itself and with a Linux
bridge, OVS and veth. They ran under the same plugin and without an
orchestrator. A CNI is judged against the CNIs people actually deploy. For a
netkit datapath the reference is **Cilium**: since 1.16 it can attach pods
with netkit, and it is the implementation the netkit authors built the device
for. This experiment puts both on the same single-node Kubernetes cluster
(k3s) and asks:

1. **Pod to pod, same node: how close is a ~300-line bash CNI with a small
   BPF datapath to Cilium?** Both redirect in BPF and skip the host stack;
   Cilium's program does much more (policy, conntrack, NAT state, metrics).
2. **Does the device matter the same way in both?** Each CNI runs with netkit
   and with veth: a 2 × 2.
3. **Services.** Cilium replaces kube-proxy and translates a ClusterIP at
   `connect()`/`sendmsg()` (socket LB), so service traffic takes the same
   path as pod-to-pod traffic. netkit-simple-cni leaves services to
   kube-proxy (iptables DNAT in the host) and SNATs such connections to its
   gateway, so the reply returns through the host (see
   [Kubernetes](https://github.com/tariromukute/netkit-simple-cni/blob/main/docs/kubernetes.md)). How
   much does that cost?

Both CNIs are deployed as their documentation recommends for performance, so
the comparison is of deployable systems: netkit-simple-cni + kube-proxy
against Cilium with kube-proxy replacement, native routing, BPF host routing
and BPF masquerade.

**Use Case:** the comparison with a production CNI
**Complexity:** Intermediate (it owns k3s on the host for the whole run)
**Estimated Time:** 60–70 minutes, unattended
**Prerequisites:** see [Prerequisites](#prerequisites)

### Predictions, recorded before the run

- **Pod to pod:** netkit-simple-cni is cheaper per packet than Cilium on the
  same device. Its program is one hash lookup and a redirect; Cilium's
  `cil_from_container` also does policy lookup, conntrack and metrics. Expect
  a few hundred cycles per packet, single-digit percent at 64 B, and parity
  on TCP_RR within noise.
- **Device:** netkit beats veth by a similar margin in both CNIs for pod to
  pod on one node, or ties. Experiment 02 found veth + tcx + `redirect_peer`
  ~5 % *ahead* in 64 B pps with our datapath, so the sign isn't settled.
- **Services:** Cilium wins clearly. Its service traffic costs about the
  same as pod to pod; ours pays iptables DNAT, SNAT, conntrack and two host
  stack traversals. Expect CRR through the service to be the worst case for
  netkit-simple-cni, tens of percent behind.

## Architecture

```text
  one k3s node (v1.36), redeployed per arm from a wiped cluster
  ┌───────────────────────────────────────────────────────────────────────┐
  │  pod bench-c (pause)          pod bench-s (pause)                      │
  │   netns ◀─ nsenter: iperf3/netperf (host binaries, CLI_CPU)            │
  │                                 netns ◀─ nsenter: servers (SRV_CPU)    │
  │  Service bench-svc (ClusterIP) → bench-s:5201,12865,12866              │
  └───────────────────────────────────────────────────────────────────────┘
  nk-*      netkit-simple-cni "datapath": "bpf" + portmap; kube-proxy (iptables)
  cilium-*  Cilium 1.20, kube-proxy replacement, native routing, BPF host routing
```

### Arms

| Arm | CNI | Device | Services |
|---|---|---|---|
| `nk-netkit` | netkit-simple-cni, bpf datapath | netkit L3 | kube-proxy (iptables) + the CNI's DNAT→SNAT rule |
| `nk-veth` | netkit-simple-cni, bpf datapath | veth | as above |
| `cilium-netkit` | Cilium 1.20.2, `bpf.datapathMode=netkit` | netkit L3 | Cilium socket LB (kube-proxy replacement) |
| `cilium-veth` | Cilium 1.20.2, `bpf.datapathMode=veth` | veth | as above |

Configs: [`configs/k8s-cilium/`](./configs/k8s-cilium/).

### Tests

Per repetition, eight 10 s tests, client on `CLI_CPU`, server on `SRV_CPU`:

| Test | Path | Command | Measured |
|---|---|---|---|
| `udp64` | pod → pod IP | `iperf3 -u -b 0 -l 64` | pps; **client-core cycles and instructions per packet** |
| `tcp` | pod → pod IP | `iperf3`, 1 stream | Gb/s; client-core cycles per KB |
| `tcp_rr` | pod → pod IP | `netperf TCP_RR` | transactions/s, latency percentiles |
| `tcp_crr` | pod → pod IP | `netperf TCP_CRR` | connections/s |
| `svc_udp64` | pod → ClusterIP | as `udp64` | pps; cycles per packet |
| `svc_tcp` | pod → ClusterIP | as `tcp` | Gb/s; cycles per KB |
| `svc_rr` | pod → ClusterIP | as `tcp_rr` | transactions/s, latency |
| `svc_crr` | pod → ClusterIP | as `tcp_crr` | connections/s |

netperf's data connection uses a fixed port (`-- -P ,12866`) in every test,
so the Service can carry it.

**Method.** The pods are `pause` containers: they own the network namespace
the CNI attached, nothing more. The benchmark tools are the host's `iperf3`
and `netperf`, run inside the pods' namespaces with `nsenter` and pinned
exactly as in experiments 02–05. So the tools, their versions and their
placement are identical across arms, and container images or CPU limits
can't confound the result. Everything Kubernetes runs (`kubepods.slice`,
`k3s.service`, including the Cilium agent) is confined to the other cores
for the run.

**The probe.** As in experiment 05: after 2 s of warm-up, `perf stat` counts
cycles and instructions on both cores for `DUR − 4` seconds. The packets in
the same window come from the **client pod's eth0 transmit counter** (and the
server's receive counter). These are device counters that both CNIs
maintain, unlike netkit-simple-cni's own BPF counters, which the Cilium arms
don't have. The notebook checks them against iperf3's own counts.

**Rounds.** A cluster has one CNI, so arms can't be interleaved within a
deployment. Each arm is deployed `ROUNDS` times, from a wiped cluster each
time, and runs `REPS` repetitions per deployment. The arm order rotates each
round. Deployment-to-deployment variation is part of the data.

**Clean node between arms.** Neither `cilium uninstall` nor
`k3s-killall.sh` removes Cilium's node state: its tcx programs on the
physical NIC, its socket-LB programs on the root cgroup, `cilium_host`, and
its bpffs pins. Left behind, they would sit under the next arm. The guide
removes them and **verifies the node is clean** (no Cilium or
netkit-simple-cni programs, devices or cgroup programs) before every
deployment. It also runs netkit-simple-cni's teardown before
`k3s-killall.sh`, which deletes `/var/lib/cni` (the CNI's records) along
with its own state.

### Relevant files

- `.env.k8s-cilium.local` (optional, ignored by Git): overrides for the tunables
- [`configs/k8s-cilium/`](./configs/k8s-cilium/): k3s configs, conflists, Cilium Helm values, the benchmark pods and Service
- [`06_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/06_report.md): results and short analysis
- [`analysis/06_k8s_cilium.ipynb`](./analysis/06_k8s_cilium.ipynb): tables, the 2 × 2, Welch tests
- `results/k8s-cilium-<N>/`: archived runs

## Prerequisites

Everything [experiment 05](./05_extension-cost.md#prerequisites) needs, plus
**k3s**, the **Cilium CLI** and internet access for the images. The guide
takes over k3s on the host: stop anything you run on it first. It also
replaces `/etc/rancher/k3s/config.yaml`.

Install netkit-simple-cni (≥ the version with the Kubernetes DNAT rule),
k3s without starting it, and the Cilium CLI, once:

```bash {"name":"install-tools","interactive":"false","excludeFromRunAll":"true"}
NETKIT_CNI_DIR=${NETKIT_CNI_DIR:-../../netkit-simple-cni}
make -C "$NETKIT_CNI_DIR" install
curl -sfL https://get.k3s.io |
    INSTALL_K3S_VERSION="${K3S_VERSION:-v1.36.4+k3s1}" INSTALL_K3S_SKIP_START=true INSTALL_K3S_SKIP_ENABLE=true sh -
CLI=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -sL "https://github.com/cilium/cilium-cli/releases/download/$CLI/cilium-linux-amd64.tar.gz" | tar xz -C /usr/local/bin cilium
k3s --version | sed -n 1p; cilium version --client | sed -n 1p
```

## Step 1: Prepare Workspace

runme runs each cell with `errexit` and `pipefail`. Values already in the
environment win over the env file, e.g. a smoke test:
`ROUNDS=1 REPS=1 DUR=6 runme run --all …`.

```bash {"name":"load-environment","interactive":"false"}
if [ -f .env.k8s-cilium.local ]; then
    while IFS='=' read -r key value; do
        [[ "$key" =~ ^[A-Z_0-9]+$ ]] || continue
        [ -n "${!key:-}" ] && continue
        value=${value%\"}; value=${value#\"}
        export "$key=$value"
    done <.env.k8s-cilium.local
fi
export NETKIT_CNI_DIR="$(realpath -m "${NETKIT_CNI_DIR:-../../netkit-simple-cni}")"
export CNI_PATH="${CNI_PATH:-/opt/cni/bin}" KUBECONFIG="${KUBECONFIG:-/etc/rancher/k3s/k3s.yaml}"
export CILIUM_VERSION="${CILIUM_VERSION:-1.20.2}" NODE_IP="${NODE_IP:?set NODE_IP}"
export ARMS="${ARMS:-nk-netkit cilium-netkit nk-veth cilium-veth}"
export ROUNDS="${ROUNDS:-2}" REPS="${REPS:-3}" DUR="${DUR:-10}" SRV_CPU="${SRV_CPU:-2}" CLI_CPU="${CLI_CPU:-4}"
export POWER_PIN="${POWER_PIN:-yes}" RESTORE_FILE="${RESTORE_FILE:-/var/tmp/netkit-exp06.restore}"
export PERF_SECS=$(( DUR - 4 ))
# Housekeeping cores: everything online except the two benchmark cores and their siblings
bench_threads=$(for c in $CLI_CPU $SRV_CPU; do cat /sys/devices/system/cpu/cpu$c/topology/thread_siblings_list; done | tr ',' '\n' |
    awk -F- '{ if (NF == 2) for (i = $1; i <= $2; i++) print i; else print $1 }' | sort -un)
export HOUSE_CPUS=$(for c in $(seq 0 $(( $(nproc --all) - 1 ))); do grep -qx "$c" <<<"$bench_threads" || echo "$c"; done | paste -sd,)
export CONF_DIR="$PWD/configs/k8s-cilium"
export TEST_RESULTS_DIR="${TEST_RESULTS_DIR:-/tmp/netkit-datapath/k8s-cilium}"
echo "ARMS=$ARMS  ROUNDS=$ROUNDS REPS=$REPS DUR=${DUR}s (perf window ${PERF_SECS}s)"
echo "CLI_CPU=$CLI_CPU SRV_CPU=$SRV_CPU (threads kept free: $(echo $bench_threads)) POWER_PIN=$POWER_PIN"
echo "HOUSE_CPUS=$HOUSE_CPUS"
echo "cilium $CILIUM_VERSION, node $NODE_IP, results in $TEST_RESULTS_DIR"
```

```bash {"name":"check-prerequisites","interactive":"false"}
fail() { echo "MISSING: $*"; exit 1; }
for tool in k3s kubectl cilium jq iperf3 netperf netserver bpftool nstat perf nsenter; do
    command -v "$tool" >/dev/null || fail "$tool (run the install-tools cell)"
done
[ -x /usr/local/bin/k3s-killall.sh ] || fail "k3s-killall.sh (run the install-tools cell)"
for plugin in netkit-simple-cni portmap host-local; do
    [ -x "$CNI_PATH/$plugin" ] || fail "$CNI_PATH/$plugin"
done
grep -q 'ctstate DNAT' "$CNI_PATH/netkit-simple-cni" || fail "a netkit-simple-cni with the DNAT/SNAT rule (reinstall)"
[ -x "$NETKIT_CNI_DIR/scripts/host-teardown.sh" ] || fail "netkit-simple-cni checkout at $NETKIT_CNI_DIR"
[ "$(perf stat -C "$CLI_CPU" -e cycles -x, -- sleep 0.1 2>&1 | grep -c ',cycles')" -ge 1 ] || fail "hardware cycle counter"
for f in k3s-kube-proxy.yaml k3s-no-kube-proxy.yaml containerd-cni.toml bench.yaml; do
    [ -f "$CONF_DIR/$f" ] || fail "$CONF_DIR/$f"
done
for arm in $ARMS; do
    case $arm in
        nk-*)     [ -f "$CONF_DIR/$arm.conflist" ] || fail "$CONF_DIR/$arm.conflist" ;;
        cilium-*) [ -f "$CONF_DIR/$arm.yaml" ] || fail "$CONF_DIR/$arm.yaml" ;;
        *)        fail "a known arm kind (nk-* or cilium-*), got $arm" ;;
    esac
done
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
    k3s --version | sed -n 1p; cilium version --client 2>/dev/null | sed -n 1,2p
    iperf3 --version | sed -n 1p; netperf -V; bpftool version | sed -n 1p; perf --version
    echo "netkit-simple-cni: $(git -C "$NETKIT_CNI_DIR" describe --always --dirty 2>/dev/null || echo 'not a git checkout')"
    sha256sum "$CNI_PATH/netkit-simple-cni" /usr/local/lib/netkit-simple-cni/nk_fwd.bpf.o
    echo "cilium chart: $CILIUM_VERSION"
    echo "arms: $ARMS  rounds=$ROUNDS reps=$REPS dur=${DUR}s perf_window=${PERF_SECS}s"
    echo "client_cpu=$CLI_CPU server_cpu=$SRV_CPU house_cpus=$HOUSE_CPUS"
} | tee "$TEST_RESULTS_DIR/env.txt"
```

## Step 2: Prepare the Host

Give k3s's containerd its own CNI config directory (`/etc/cni/k3s.d`), so
neither CNI touches `/etc/cni/net.d`. Record and pin the two benchmark cores'
power settings.

```bash {"name":"prepare-host","interactive":"false"}
mkdir -p /etc/cni/k3s.d /etc/rancher/k3s /var/lib/rancher/k3s/agent/etc/containerd/config-v3.toml.d
cp "$CONF_DIR/containerd-cni.toml" /var/lib/rancher/k3s/agent/etc/containerd/config-v3.toml.d/10-netkit-cni.toml

{
    echo "CPU_POWER=\"$(for c in $CLI_CPU $SRV_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        printf '%s:%s' "$c" "$(cat $d/cpufreq/scaling_governor)"
        for st in $d/cpuidle/state*; do printf ':%s=%s' "$(basename $st)" "$(cat $st/disable)"; done
        printf ' '
    done)\""
    echo "K3S_CONFIG_SAVED=$( [ -f /etc/rancher/k3s/config.yaml ] && echo yes || echo no )"
} >"$RESTORE_FILE"
[ -f /etc/rancher/k3s/config.yaml ] && cp /etc/rancher/k3s/config.yaml /var/tmp/netkit-exp06.k3s-config.yaml
if [ "$POWER_PIN" = yes ]; then
    for c in $CLI_CPU $SRV_CPU; do
        d=/sys/devices/system/cpu/cpu$c
        echo performance >"$d/cpufreq/scaling_governor"
        for st in $d/cpuidle/state*; do
            if [ "$(cat "$st/latency")" -gt 10 ]; then echo 1 >"$st/disable"; fi
        done
    done
fi
for c in $CLI_CPU $SRV_CPU; do
    d=/sys/devices/system/cpu/cpu$c
    printf 'cpu%s: governor=%s idle states:' "$c" "$(cat $d/cpufreq/scaling_governor)"
    for st in $d/cpuidle/state*; do
        printf ' %s(%sus)=%s' "$(cat $st/name)" "$(cat $st/latency)" "$( [ "$(cat $st/disable)" = 1 ] && echo off || echo on)"
    done
    echo
done | tee -a "$TEST_RESULTS_DIR/env.txt"
```

## Step 3: Deploy Each Arm and Run the Benchmark

For each round, every arm in rotated order:

1. **Reset the node**: stop k3s, tear down netkit-simple-cni's network, kill
   k3s's pods, wipe the cluster state (images kept), remove Cilium's node
   state, and verify nothing of either CNI is left.
2. **Deploy**: start k3s with the arm's config; for a Cilium arm, install
   Cilium; wait for CoreDNS; confine Kubernetes to the housekeeping cores;
   create the benchmark pods and Service.
3. **Verify**: pod → pod ping, a short transaction through the Service, the
   device kind of the client's attachment, the CNI's mode (Cilium's
   `Device Mode`; netkit-simple-cni's redirect counter moving on a pod-to-pod
   ping). Snapshot the datapath to `datapath_d<N>.txt`.
4. **Measure**: `REPS` repetitions of the eight tests.

About 60 minutes with the defaults.

```bash {"name":"run-benchmark","interactive":"false"}
reset_node() {
    systemctl stop k3s 2>/dev/null || true
    # netkit-simple-cni first: k3s-killall.sh deletes /var/lib/cni, its records.
    "$NETKIT_CNI_DIR/scripts/host-teardown.sh" netkit-k8s >/dev/null 2>&1 || true
    /usr/local/bin/k3s-killall.sh >/dev/null 2>&1 || true
    rm -rf /var/lib/rancher/k3s/server /etc/rancher/k3s/k3s.yaml
    # Cilium's node state: neither `cilium uninstall` nor k3s-killall.sh removes it.
    rm -rf /sys/fs/bpf/cilium /sys/fs/bpf/tc
    ip link del cilium_host 2>/dev/null || true
    ip link del cilium_net 2>/dev/null || true
    umount /run/cilium/cgroupv2 2>/dev/null || true
    sleep 1
    local left
    left=$( { bpftool net show | grep -E 'cil_|nk_' ; bpftool cgroup show /sys/fs/cgroup | grep cil_ ;
              ip -o link | grep -E 'cilium_|lxc|nkgw0|nk[0-9a-f]{8}|vt[0-9a-f]{8}' ; ls /sys/fs/bpf ; } 2>/dev/null || true)
    [ -z "$left" ] || { echo "node not clean after reset:"; echo "$left"; return 1; }
}

pod_pid() { k3s crictl inspectp "$(k3s crictl pods --name "^$1\$" --namespace default --state ready -q)" | jq .info.pid; }
host_dev() {   # the host-side device of a pod's eth0
    local idx
    idx=$(nsenter -t "$1" -n ip -j link show eth0 | jq '.[0].link_index')
    ip -j link show | jq -r --argjson i "$idx" '.[] | select(.ifindex == $i) | .ifname'
}

deploy_arm() {   # <arm> <deployment tag> -- sets SPID CPID SRV_IP SVC_IP SERVERS
    local arm=$1 tag=$2 out="$TEST_RESULTS_DIR/$1" kind=${1%%-*} hif want
    reset_node
    rm -f /etc/cni/k3s.d/*
    if [ "$kind" = nk ]; then
        cp "$CONF_DIR/k3s-kube-proxy.yaml" /etc/rancher/k3s/config.yaml
        cp "$CONF_DIR/$arm.conflist" /etc/cni/k3s.d/10-netkit.conflist
    else
        cp "$CONF_DIR/k3s-no-kube-proxy.yaml" /etc/rancher/k3s/config.yaml
    fi
    systemctl start k3s
    until kubectl get nodes >/dev/null 2>&1; do sleep 2; done
    if [ "$kind" = cilium ]; then
        cilium install --version "$CILIUM_VERSION" --values "$CONF_DIR/$arm.yaml" --set k8sServiceHost="$NODE_IP" >/dev/null
        cilium status --wait --wait-duration 5m >/dev/null
    fi
    kubectl wait --for=condition=Ready node --all --timeout=300s >/dev/null
    until [ -n "$(kubectl -n kube-system get pod -l k8s-app=kube-dns -o name 2>/dev/null)" ]; do sleep 2; done
    kubectl -n kube-system wait --for=condition=Ready pod -l k8s-app=kube-dns --timeout=300s >/dev/null
    systemctl set-property --runtime kubepods.slice AllowedCPUs="$HOUSE_CPUS"
    systemctl set-property --runtime k3s.service AllowedCPUs="$HOUSE_CPUS"
    kubectl apply -f "$CONF_DIR/bench.yaml" >/dev/null
    kubectl wait --for=condition=Ready pod/bench-s pod/bench-c --timeout=180s >/dev/null
    SPID=$(pod_pid bench-s); CPID=$(pod_pid bench-c)
    SRV_IP=$(kubectl get pod bench-s -o jsonpath='{.status.podIP}')
    SVC_IP=$(kubectl get svc bench-svc -o jsonpath='{.spec.clusterIP}')
    nsenter -t "$SPID" -n iperf3 -s -p 5201 >/dev/null 2>&1 &
    SERVERS=$!
    nsenter -t "$SPID" -n netserver -D -p 12865 >/dev/null 2>&1 &
    SERVERS="$SERVERS $!"
    sleep 1

    # Verify: reachability, service, device kind, CNI mode.
    nsenter -t "$CPID" -n ping -c 3 -i 0.2 -W 1 "$SRV_IP" >/dev/null || { echo "FAIL $arm: pod -> pod"; return 1; }
    timeout 10 nsenter -t "$CPID" -n netperf -H "$SVC_IP" -p 12865 -t TCP_RR -l 1 -P 0 -- -P ,12866 >/dev/null ||
        { echo "FAIL $arm: pod -> ClusterIP"; return 1; }
    hif=$(host_dev "$CPID")
    want=${arm#*-}
    [ "$(ip -d -j link show "$hif" | jq -r '.[0].linkinfo.info_kind')" = "$want" ] ||
        { echo "FAIL $arm: client attachment $hif is not $want"; return 1; }
    if [ "$kind" = cilium ]; then
        kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status 2>/dev/null |
            grep -cE "Device Mode: +$want" >/dev/null || { echo "FAIL $arm: Cilium device mode is not $want"; return 1; }
    else
        local r0 r1
        r0=$(nk_redirects); nsenter -t "$CPID" -n ping -c 5 -i 0.1 -W 1 "$SRV_IP" >/dev/null; r1=$(nk_redirects)
        [ $(( r1 - r0 )) -ge 5 ] || { echo "FAIL $arm: pod -> pod did not take the bpf fast path"; return 1; }
    fi
    {
        echo "## $arm, deployment $tag"; date -Iseconds
        kubectl get nodes -o wide; kubectl get pods -A -o wide
        echo "### client attachment $hif"; ip -d link show "$hif"; bpftool net show dev "$hif"
        echo "### eno1"; bpftool net show dev eno1
        if [ "$kind" = cilium ]; then
            kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status --verbose 2>/dev/null |
                grep -E "KubeProxyReplacement|Routing|Device Mode|Masquerading|Socket LB|Cilium:" || true
        else
            cat /etc/cni/k3s.d/10-netkit.conflist; iptables -t nat -S NKCNI-POSTROUTING
        fi
    } >"$out/datapath_$tag.txt" 2>&1
    echo "           deployed: pod $SRV_IP, service $SVC_IP, client device $hif ($want)"
}

stop_servers() { kill $SERVERS 2>/dev/null || true; wait $SERVERS 2>/dev/null || true; }
fwd_count() { nstat -az IpForwDatagrams | awk '/IpForwDatagrams/ {print $2}'; }
nk_redirects() {
    local m=/sys/fs/bpf/netkit-simple-cni/nk_fwd/maps/nk_stats
    [ -e "$m" ] || { echo 0; return; }
    bpftool map dump pinned "$m" -j | jq '[.[] | (.formatted // .) | select(.key == 0 or .key == 5) | .values[].value] | add // 0'
}
dev_pkts() { nsenter -t "$1" -n ip -s -j link show eth0 | jq ".[0].stats64.$2.packets"; }

run_probed() {   # <stem> <command...>
    local stem=$1; shift
    local f0 pid t0 t1 x0 x1 r0 r1 perf_csv="$out/perf_${stem}_r$rep.csv"
    f0=$(fwd_count)
    "$@" >"$out/${stem}_r$rep.json" 2>&1 &
    pid=$!
    sleep 2
    t0=$(dev_pkts "$CPID" tx); x0=$(dev_pkts "$SPID" rx); r0=$(nk_redirects)
    perf stat -A -C "$CLI_CPU,$SRV_CPU" -e cycles,instructions -x, -o "$perf_csv" -- sleep "$PERF_SECS"
    t1=$(dev_pkts "$CPID" tx); x1=$(dev_pkts "$SPID" rx); r1=$(nk_redirects)
    wait "$pid" || echo "  WARNING: $arm $stem rep $rep failed"
    jq -n --argjson fwd "$(( $(fwd_count) - f0 ))" --argjson tx "$(( t1 - t0 ))" --argjson rx "$(( x1 - x0 ))" \
          --argjson red "$(( r1 - r0 ))" --argjson secs "$PERF_SECS" --arg cli "$CLI_CPU" --arg srv "$SRV_CPU" \
          --arg dep "$dep" --rawfile perf "$perf_csv" '
        ($perf | split("\n") | map(select(test("^CPU[0-9]+,"))) | map(split(","))
         | map({cpu: (.[0] | ltrimstr("CPU")), value: (.[1] | tonumber? // null), event: .[3]})) as $p
        | def ev($c; $e): ($p | map(select(.cpu == $c and .event == $e)) | .[0].value);
        {deployment: $dep, host_forwarded: $fwd, client_tx: $tx, server_rx: $rx, nk_redirects: $red, window_s: $secs,
         client: {cpu: $cli, cycles: ev($cli; "cycles"), instructions: ev($cli; "instructions")},
         server: {cpu: $srv, cycles: ev($srv; "cycles"), instructions: ev($srv; "instructions")}}' \
        >"$out/probe_${stem}_r$rep.json"
    sleep 1
}
run_plain() {    # <stem> <command...>
    local stem=$1; shift
    local f0
    f0=$(fwd_count)
    "$@" >"$out/${stem}_r$rep.csv" 2>&1 || echo "  WARNING: $arm $stem rep $rep failed"
    jq -n --argjson fwd "$(( $(fwd_count) - f0 ))" --arg dep "$dep" '{deployment: $dep, host_forwarded: $fwd}' \
        >"$out/probe_${stem}_r$rep.json"
    sleep 1
}

read -r -a ARM_LIST <<<"$ARMS"
n=${#ARM_LIST[@]}
for round in $(seq 1 "$ROUNDS"); do
    for k in $(seq 0 $((n - 1))); do
        arm=${ARM_LIST[$(( (k + round - 1) % n ))]}
        out="$TEST_RESULTS_DIR/$arm"; mkdir -p "$out"
        dep="d$round"
        echo "$(date +%T)  round $round/$ROUNDS  $arm: deploying"
        deploy_arm "$arm" "$dep"
        c=(nsenter -t "$CPID" -n)
        rr_opts=(-o THROUGHPUT,MEAN_LATENCY,P50_LATENCY,P90_LATENCY,P99_LATENCY -P ,12866)
        for i in $(seq 1 "$REPS"); do
            rep=$(( (round - 1) * REPS + i ))
            echo "$(date +%T)    rep $rep"
            run_probed udp64     "${c[@]}" iperf3 -c "$SRV_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
            run_probed tcp       "${c[@]}" iperf3 -c "$SRV_IP" -p 5201 -t "$DUR" -O 2 -A "$CLI_CPU,$SRV_CPU" -J
            run_plain  tcp_rr    "${c[@]}" netperf -H "$SRV_IP" -p 12865 -t TCP_RR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- "${rr_opts[@]}"
            run_plain  tcp_crr   "${c[@]}" netperf -H "$SRV_IP" -p 12865 -t TCP_CRR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- -o THROUGHPUT -P ,12866
            run_probed svc_udp64 "${c[@]}" iperf3 -c "$SVC_IP" -p 5201 -u -b 0 -l 64 -t "$DUR" -A "$CLI_CPU,$SRV_CPU" -J
            run_probed svc_tcp   "${c[@]}" iperf3 -c "$SVC_IP" -p 5201 -t "$DUR" -O 2 -A "$CLI_CPU,$SRV_CPU" -J
            run_plain  svc_rr    "${c[@]}" netperf -H "$SVC_IP" -p 12865 -t TCP_RR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- "${rr_opts[@]}"
            run_plain  svc_crr   "${c[@]}" netperf -H "$SVC_IP" -p 12865 -t TCP_CRR -l "$DUR" -T "$CLI_CPU,$SRV_CPU" -P 0 -- -o THROUGHPUT -P ,12866
            p="$out/probe_udp64_r$rep.json"; q="$out/probe_svc_udp64_r$rep.json"
            printf '             udp64 %s cyc/pkt, svc_udp64 %s cyc/pkt, RR %s, svc RR %s tr/s\n' \
                "$(jq 'if .client_tx > 0 then (.client.cycles / .client_tx | floor) else "n/a" end' "$p")" \
                "$(jq 'if .client_tx > 0 then (.client.cycles / .client_tx | floor) else "n/a" end' "$q")" \
                "$(cut -d, -f1 "$out/tcp_rr_r$rep.csv" | cut -d. -f1)" "$(cut -d, -f1 "$out/svc_rr_r$rep.csv" | cut -d. -f1)"
        done
        stop_servers
    done
done
reset_node
echo "$(date +%T)  done -- results in $TEST_RESULTS_DIR (node reset, k3s stopped)"
```

## Step 4: Quick Look

Means per arm straight from the raw files.

```bash {"name":"quick-summary","interactive":"false"}
printf '%-14s %8s %9s %8s %8s %8s | %9s %8s %8s %8s\n' arm "cyc/pkt" "UDP kpps" "TCP Gb/s" "RR" "CRR" "svc cyc" "svc Gb/s" "svc RR" "svc CRR"
for arm in $ARMS; do
    o="$TEST_RESULTS_DIR/$arm"
    cpp() { jq -s 'map(select(.client_tx > 0) | .client.cycles / .client_tx) | if length > 0 then add / length else 0 end' "$o"/probe_$1_r*.json; }
    kpps() { jq -s 'map(.end.sum_sent.packets / .end.sum_sent.seconds) | add / length / 1e3' "$o"/$1_r*.json; }
    gbps() { jq -s 'map(.end.sum_received.bits_per_second) | add / length / 1e9' "$o"/$1_r*.json; }
    avg() { cat "$o"/$1_r*.csv | awk -F, '{s += $1; n++} END {print s / n}'; }
    printf '%-14s %8.0f %9.0f %8.2f %8.0f %8.0f | %9.0f %8.2f %8.0f %8.0f\n' "$arm" \
        "$(cpp udp64)" "$(kpps udp64)" "$(gbps tcp)" "$(avg tcp_rr)" "$(avg tcp_crr)" \
        "$(cpp svc_udp64)" "$(gbps svc_tcp)" "$(avg svc_rr)" "$(avg svc_crr)"
done
```

## Step 5: Archive the Run

```bash {"name":"archive-results","interactive":"false","excludeFromRunAll":"true"}
RUN_ID=${RUN_ID:?set RUN_ID, e.g. RUN_ID=2}
dest="results/k8s-cilium-$RUN_ID"
[ -e "$dest" ] && { echo "$dest already exists -- pick another RUN_ID"; exit 1; }
cp -a "$TEST_RESULTS_DIR" "$dest"
echo "archived to $dest"; ls "$dest"
```

Then open [`analysis/06_k8s_cilium.ipynb`](./analysis/06_k8s_cilium.ipynb)
and run all cells.

## Results

The results and their analysis are in [`06_report.md`](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/06_report.md).

## Troubleshooting

- **`node not clean after reset`**: something survived the reset. The
  message lists it (programs on a device, cgroup programs, devices, bpffs
  pins). Remove it by hand, e.g. `nk-attach detach-all eno1 tcx_ingress`
  or `bpftool cgroup detach /sys/fs/cgroup <type> id <id>`, then re-run.
- **`FAIL …: pod -> ClusterIP` on an nk arm**: the CNI lacks the DNAT→SNAT
  rule (`iptables -t nat -S NKCNI-POSTROUTING` must show `--ctstate DNAT`);
  reinstall netkit-simple-cni.
- **Cilium install times out**: images are pulled from quay.io on the first
  deployment. Check `kubectl -n kube-system get pods`, and rerun.
- **k3s-killall.sh removed other networks' rules**: it deletes every iptables
  rule containing `CNI-` or `KUBE-` on the host, including other
  netkit-simple-cni networks' `NKCNI-*` rules. Don't run this guide beside
  other container networks you need.

## Cleanup

Resets the node (as between arms), leaves k3s stopped with its images,
restores the k3s config that was there before, and restores the power
settings. Safe to run at any point.

```bash {"name":"cleanup-k8s-cilium","interactive":"false"}
pkill -f '[i]perf3 -s -p 5201' 2>/dev/null || true
pkill -f '[n]etserver -D -p 12865' 2>/dev/null || true
systemctl stop k3s 2>/dev/null || true
"$NETKIT_CNI_DIR/scripts/host-teardown.sh" netkit-k8s >/dev/null 2>&1 || true
/usr/local/bin/k3s-killall.sh >/dev/null 2>&1 || true
rm -rf /var/lib/rancher/k3s/server /etc/rancher/k3s/k3s.yaml /etc/cni/k3s.d/*
rm -rf /sys/fs/bpf/cilium /sys/fs/bpf/tc
ip link del cilium_host 2>/dev/null || true
ip link del cilium_net 2>/dev/null || true
umount /run/cilium/cgroupv2 2>/dev/null || true

CPU_POWER=""; K3S_CONFIG_SAVED=no
[ -f "$RESTORE_FILE" ] && source "$RESTORE_FILE"
for entry in $CPU_POWER; do
    IFS=: read -r -a f <<<"$entry"
    d=/sys/devices/system/cpu/cpu${f[0]}
    echo "${f[1]}" >"$d/cpufreq/scaling_governor" 2>/dev/null || true
    for kv in "${f[@]:2}"; do echo "${kv#*=}" >"$d/cpuidle/${kv%%=*}/disable" 2>/dev/null || true; done
done
if [ "$K3S_CONFIG_SAVED" = yes ] && [ -f /var/tmp/netkit-exp06.k3s-config.yaml ]; then
    mv /var/tmp/netkit-exp06.k3s-config.yaml /etc/rancher/k3s/config.yaml
fi
rm -f "$RESTORE_FILE"

left=$( { bpftool net show | grep -E 'cil_|nk_'; bpftool cgroup show /sys/fs/cgroup | grep cil_;
          ip -o link | grep -E 'cilium_|lxc|nk[0-9a-f]{8}|vt[0-9a-f]{8}'; } 2>/dev/null || true)
if [ -n "$left" ]; then echo "LEFTOVERS:"; echo "$left"; exit 1; fi
echo "clean: k3s stopped, no CNI state left"
```

## References

- [netkit-simple-cni on Kubernetes](https://github.com/tariromukute/netkit-simple-cni/blob/main/docs/kubernetes.md)
- [Cilium: netkit device mode](https://docs.cilium.io/en/stable/operations/performance/tuning/#netkit-device-mode), [kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- [Experiment 02](./02_phase2-bpf-forwarding.md) and [05](./05_extension-cost.md): the methods reused here
- D. Borkmann, P. Chaignon, *Netkit: Specializing Linux Packet Delivery for Container Networks*, eBPF'26

---

**Last Updated**: September 2026
**Version**: 1.0.0
**Tested On**: Ubuntu 24.10, kernel 6.11, k3s v1.36.4, Cilium 1.20.2, perf 6.11, runme 3.16
