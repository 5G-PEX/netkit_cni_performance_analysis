# netkit CNI performance analysis

Experiment guides and analysis notebooks for the paper *netkit-simple-cni: A Minimal,
Extensible netkit CNI and the Per-Program Cost of Extension* (T. Mukute, A. A. Lysko,
J. Mwangama).

The results, the reports that discuss them, and the raw measurements are in
[netkit_cni_performance_results](https://github.com/5G-PEX/netkit_cni_performance_results),
one folder per test platform.

The paper evaluates [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni),
a bridgeless CNI plugin for Linux's `netkit` device, on one host running Linux 6.11. It asks:

- **RQ1:** Without a BPF datapath, does a netkit pair perform differently from a veth pair,
  and what does bridgeless host routing cost against a Linux bridge?
- **RQ2:** What does a minimal BPF forwarding datapath gain, container to container and
  container to wire, and where does netkit's device-level advantage show?
- **RQ3:** What does each extension program attached in front of the datapath cost, and
  where do those cycles go?
- **RQ4:** Does netkit-simple-cni work as a Kubernetes pod network, and how does its cost
  compare with Cilium's on the same node and device?

## Experiments

Each experiment is an executable [Runme](https://runme.dev) guide: its fenced `bash`
cells are the procedure. A Jupyter notebook holds the full analysis (confidence
intervals, Welch tests, cross-run checks); its saved outputs are those of the paper's
platform, whose reports are linked below.

| # | Answers | Guide | Notebook | Paper's report |
|---|---|---|---|---|
| 01 | RQ1: netkit vs veth without BPF; host routing vs Linux bridge and OVS | [guide](experiments/01_phase1-cni-baseline.md) | [notebook](experiments/analysis/01_phase1_cni_baseline.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/01_report.md) |
| 02 | RQ2: BPF datapath, container to container | [guide](experiments/02_phase2-bpf-forwarding.md) | [notebook](experiments/analysis/02_phase2_bpf_forwarding.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/02_report.md) |
| 03 | RQ2: container to wire and back, with and without power pinning | [guide](experiments/03_phase2-wire.md) | [notebook](experiments/analysis/03_phase2_wire.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/03_report.md) |
| 04 | RQ2: cycles per packet sending to and receiving from the wire | [guide](experiments/04_phase2-wire-rxcost.md) | [notebook](experiments/analysis/04_phase2_wire_rxcost.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/04_report.md) |
| 05 | RQ3: cost per extension (0–8 no-op programs, one policy extension) and its profile | [guide](experiments/05_extension-cost.md) | [notebook](experiments/analysis/05_extension_cost.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/05_report.md) |
| 06 | RQ4: Kubernetes conformance, and netkit-simple-cni vs Cilium on netkit and veth | [guide](experiments/06_k8s-cilium.md) | [notebook](experiments/analysis/06_k8s_cilium.ipynb) | [report](https://github.com/5G-PEX/netkit_cni_performance_results/blob/main/platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/reports/06_report.md) |

The experiment numbers are the ones the paper's appendix uses.

## Layout

```text
experiments/
  NN_<name>.md               Runme guide: what is measured, and how to run it
  configs/<name>/            CNI and Kubernetes configurations used by the guides
  analysis/NN_<name>.ipynb   full analysis, with its saved outputs
```

A guide writes each run to `experiments/results/<name>-<N>/`, and a notebook writes
its summary tables to `experiments/analysis/output/`. Both folders are ignored by Git:
results belong in the results repository, under their platform.

## Working with a platform's results

Clone this repository and
[netkit_cni_performance_results](https://github.com/5G-PEX/netkit_cni_performance_results)
side by side, then point `experiments/results` at one platform's results:

```bash
ln -s ../../netkit_cni_performance_results/platforms/<platform-tag>/results experiments/results
```

The notebooks then read that platform's runs, and new runs of the guides are written
into it. To record a new platform, create its folder in the results repository first
(see that repository's README), link it as above, and run the guides.

## Running an experiment

1. **Hardware.** The paper's testbed is one host with two Intel Xeon Silver 4509Y
   processors. Experiments 03 and 04 also need two NIC ports cabled to each other
   (on the paper's testbed, a dual-port 25 GbE NVIDIA/Mellanox ConnectX looped by a
   DAC cable).
2. **Software.** Linux 6.7 or later with `CONFIG_NETKIT=y` (tested on 6.11), iproute2,
   bpftool, iperf3, netperf, perf, Open vSwitch, the standard CNI plugins, and
   [Runme](https://runme.dev). Experiment 06 also uses k3s and Cilium. Each guide lists
   its exact prerequisites and checks them before it changes anything.
3. **Plugins.** Clone [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni)
   and, for the OVS arms, [ovs-simple-cni](https://github.com/tariromukute/ovs-simple-cni)
   next to this repository. The guides look for netkit-simple-cni at
   `../netkit-simple-cni` by default; set `NETKIT_CNI_DIR` to use another path.
4. **Run.** Open a guide in VS Code with the Runme extension and run it cell by cell,
   or run it from the repository root with the Runme CLI. Every setting has a
   default in the guide's `load-environment` cell. Values already in the environment
   win, and an optional `experiments/.env.<name>.local` file can hold local overrides
   (ignored by Git). For a short smoke test, for example:
   `RUNS=1 DUR=2 runme run --all --filename experiments/01_phase1-cni-baseline.md`.

The guides change the host's network configuration and need root. Each ends with a
cleanup cell that removes what it created.
