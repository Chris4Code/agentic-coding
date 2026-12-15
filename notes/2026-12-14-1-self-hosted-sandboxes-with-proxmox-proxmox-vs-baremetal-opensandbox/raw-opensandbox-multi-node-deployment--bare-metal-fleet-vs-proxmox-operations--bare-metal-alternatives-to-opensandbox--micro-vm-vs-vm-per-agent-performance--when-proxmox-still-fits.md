# Proxmox vs. a bare-metal micro-VM fleet (OpenSandbox and alternatives) for coding-agent sandboxes — deep research (raw)

## Research date / scope

Research date: 2026-12-14. Deep web research pass, run by a Claude Code research subagent, to support a new comparison section in `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md`. The author's question: **does Proxmox VE make sense at all for agent sandboxing, compared with running OpenSandbox (or a similar micro-VM sandbox platform) on several dedicated bare-metal machines?** This pass extends two earlier passes and does not repeat their findings except where needed for the comparison:

- `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/` (Proxmox building blocks, nested virtualization cost and Januscape/Zapscape, micro-VM tools inside a Proxmox VM, gVisor, LXC, VM per agent, egress on Proxmox).
- `notes/2026-12-13-1-security-agent-sandbox-tools/` (section 7: OpenSandbox overview).

Five subtopics, in order: (1) OpenSandbox multi-node deployment requirements; (2) operational cost of a bare-metal micro-VM fleet vs. Proxmox; (3) bare-metal alternatives to OpenSandbox for multi-node fleets; (4) performance and density: micro-VM on bare metal vs. VM per agent; (5) decision criteria: when Proxmox still fits, when a micro-VM fleet wins, and hybrids. Followed by a synthesis section and a deduplicated source list.

Pages were fetched on 2026-12-14 unless noted. GitHub release pages show day and month but not always the year; where the year is inferred from release-note context, this is stated. `github.com/alibaba/OpenSandbox` serves the content of `opensandbox-group/OpenSandbox`; this pass fetched the `opensandbox-group` URLs directly.

Sourcing labels used on every finding:

- **primary-sourced**: official project docs, repos, release notes, specifications, peer-reviewed papers, vendor documentation about the vendor's own product.
- **corroborated-secondary**: two or more independent secondary sources (blogs, forums, news) agree.
- **single-source**: one secondary source only, or a project's/vendor's claim about itself (including self-reported benchmarks) that nobody else has checked.
- **could not be corroborated**: searched for and not found, or only found in a form that could not be verified.
- **synthesis**: the researcher's own inference from the cited findings; not a statement any single source makes.

---

## 1. OpenSandbox multi-node deployment requirements

### Architecture

- OpenSandbox "separates lifecycle orchestration (FastAPI server + Docker, Kubernetes, or Fast Sandbox backends)" from "direct data-plane execution (`execd`, workload ports, and optional ingress gateway)" and "outbound security controls (egress policy enforcement and Credential Vault)" ([README](https://github.com/opensandbox-group/OpenSandbox)). **primary-sourced**
- Components per the architecture doc ([docs/architecture/index.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md)): **primary-sourced**
  - **Lifecycle control plane**: a FastAPI server for authentication, tenant scoping, endpoint formatting and snapshot/template metadata; its relational store is SQLite or PostgreSQL and "persists only server-owned catalog records (snapshots and templates)". "Live sandbox state lives in Docker containers or Kubernetes CRDs, not in a database table."
  - **Runtime backends**: Docker, Kubernetes, and Fast Sandbox micro-VMs.
  - **Sandbox data plane**: the workload plus `execd`, "which runs inside the container or microVM".
  - **Network and security plane**: Ingress Gateway, Egress, and runtime isolation (gVisor, Kata, Firecracker).
  - Egress placement differs per backend: on Docker it is "attached as a network-namespace-sharing container when `networkPolicy` is requested"; on Kubernetes "Egress runs as a pod sidecar holding `NET_ADMIN`"; on Fast Sandbox it is "a shared per-Fastlet process".
  - Kubernetes workload providers: **batchsandbox** (default, backed by OpenSandbox's own controller, with `Pool` pre-warming and registry-backed snapshots) and **agent-sandbox** (the `kubernetes-sigs/agent-sandbox` project, see subtopic 3).
- Kubernetes Helm charts and CRDs ([docs/deployment/index.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/deployment/index.md)): **primary-sourced**
  - Prerequisites: "Kubernetes 1.22+" and "Helm 3.x and `kubectl` configured for your cluster." Charts "are versioned alongside releases in Git" (tags `release-X.Y.Z`, under `manifests/charts/`), not published to a separate Helm repository.
  - Install order: `base` (installs the `sandbox.opensandbox.io` and `sandbox.fast.io` CRDs, shared namespaces and cluster RBAC) → `opensandbox-controller` (reconciles `BatchSandbox`, `Pool` and `SandboxSnapshot` custom resources) → `fast-sandbox` (optional; Firecracker micro-VM control plane "FastPath" plus node DaemonSet) → `ingress-gateway` → `opensandbox-server` (lifecycle REST API) → `opensandbox-node-agent` (optional DaemonSet for audit/log collection). An umbrella chart `opensandbox` is "the recommended install path".
  - **HA limit**: keep `server.replicaCount: 1`; "General multi-replica Server HA is not yet supported." A value of 2 is supported only for snapshot coordination with PostgreSQL on Kubernetes.
  - The controller watches Pods and Jobs cluster-wide by default; it can be scoped with `controller.namespaces` or label selectors.

### Is Kubernetes mandatory for multi-node?

- **Yes (as documented).** The architecture doc describes Docker as "Docker for single-host development and testing" with "Docker single-host routing" and a "Single-Host Network" doc ([architecture](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md)). No multi-Docker-host mode was found. **primary-sourced** (single-host statement); absence of a multi-Docker-host mode: **could not be corroborated** either way beyond the doc's silence.
- Multi-tenancy is Kubernetes-only: "Multi-tenancy lets a single Kubernetes-backed OpenSandbox Server serve multiple teams or customers." "Enabling `[tenants]` with `runtime.type = "docker"` or alongside `[server].api_key` fails server startup immediately." ([multi-tenancy guide](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/multi-tenancy.md)). **primary-sourced**

### Which runtimes work in Docker mode (without Kubernetes)?

From the secure-container guide ([docs/guides/secure-container.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md)): **primary-sourced**

- The `[secure_runtime]` `type` accepts `""`, `"gvisor"`, `"kata"`, or `"firecracker"`.
- **Docker mode documents gVisor and Kata.** gVisor: register `runsc` with `--overlay2=none` in `/etc/docker/daemon.json`. Kata: "Requires hardware virtualization (`/dev/kvm`)"; register the runtime under `runtimes.kata` with `"runtimeType": "io.containerd.kata.v2"`. No Docker-mode Firecracker setup steps are given, and the compatibility matrix marks snapshots for Firecracker as "Not supported on Docker."
- **Kubernetes mode** configures gVisor, Kata and Kata-Firecracker through `RuntimeClass` (`k8s_runtime_class`), with the runtime and containerd shim installed on worker nodes. Native Firecracker micro-VMs are the separate **Fast Sandbox** backend, which runs only under `runtime.type = "kubernetes"` ([Fast Sandbox overview](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/index.md)).
- The server "verifies that the configured Docker runtime or Kubernetes `RuntimeClass` exists and refuses to start if it is missing."
- Pools: "Pooled sandboxes reuse pre-created Pods, so `[secure_runtime]` does not rewrite them" — `runtimeClassName` must be set on each `Pool` CR.
- Compatibility matrix highlights:
  - **gVisor**: syscall compatibility "Partial (user-space netstack/VFS)"; egress sidecar (`networkPolicy` / Credential Vault) **"No"** — rejected with `400` because gVisor lacks the iptables/nft `nat` table; Kubernetes Pause & Resume "No" (`409`); GPU via `nvproxy`.
  - **Kata (QEMU/CLH)**: full syscall compatibility, egress and pause/resume supported, GPU passthrough supported.
  - **Kata (Firecracker)**: syscall support "Limited"; egress and pause/resume supported; GPU passthrough "No".
- **Consequence (synthesis):** on a single host without Kubernetes, OpenSandbox can give VM isolation via Kata-on-Docker, but its multi-node scheduling, multi-tenancy, warm pools via CRDs and the Firecracker Fast Sandbox path all require Kubernetes. Also: gVisor sandboxes in OpenSandbox cannot use its egress policy or Credential Vault — relevant because the book's threat model makes egress control the primary control.

### Host requirements for VM runtimes

- **Fast Sandbox (Firecracker)** node requirements ([fast-sandbox/firecracker.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/firecracker.md)): "Linux kernel ≥ 5.10 with `/dev/kvm` and `/dev/net/tun` exposed"; "bare-metal nodes or nested-virtualization hosts"; "homogeneous CPU models per pool for `full` memory pause/resume"; "Unified `cgroup v2`, raised `inotify` instance limits"; "an XFS `reflink=1` state root"; "minimum free disk/memory headroom"; "optional fast tmpfs/NVMe spill staging for memory checkpoint dumps". A runtime agent self-validates "`/dev/kvm`, XFS reflink, disk/RAM headroom" before receiving workloads and labels nodes (`sandbox.fast.io/kvm=true`, `fast-sandbox.io/firecracker-node=true`, `fast-sandbox.io/cpu-identity`). **primary-sourced**
- **Discrepancy:** the deployment doc says Fast Sandbox runs on "bare-metal KVM nodes", while the Firecracker subsystem doc allows "bare-metal nodes or nested-virtualization hosts". Both are project docs; the published benchmark used bare metal (below). **primary-sourced** (both statements).
- **OverlayBD**: the README advertises "Fast, high-density Firecracker + OverlayBD sandboxes on Kubernetes" ([README](https://github.com/opensandbox-group/OpenSandbox)); the benchmark baseline uses "OverlayBD, pre-warmed `overlaybd-ublkd` device pools" and a host with "KVM + `ublk_drv.ublks_max=65535`" ([benchmark/README.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/benchmark/README.md)). So in practice the Fast Sandbox nodes need the `ublk_drv` kernel module. **primary-sourced**. A standalone OverlayBD host-requirement page was not found in the docs fetched.
- **Fast Sandbox components** ([overview](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/index.md)): "Fastlet Pods" ("Pre-warmed host pods running multiple Firecracker microVMs in pre-provisioned network slots"); a "Runtime Agent (Node)" DaemonSet "driving Firecracker VMs over a local Unix socket"; FastPath for create/pause/resume/snapshot/policy mutations with placement "from in-memory pool state"; "DART" — "Peer-to-peer 4 MiB block delivery daemon across node-local XFS caches"; "Shared Egress" — "Multi-subject DNS, `nftables`, and Credential Vault proxy for all microVMs on a Fastlet". Durable state lives in `sandbox.fast.io` CRDs; "Authenticated tenants map directly to Kubernetes namespaces." **primary-sourced**
- **Kata on Kubernetes** (general, not OpenSandbox-specific): SUSE's RKE2 docs list "Hardware virtualization enabled on at least one node. If the node itself is a VM, nested virtualization must be enabled" and "KVM enabled on the host (`/dev/kvm`)"; AMD64 only; RKE2 "September" versions (1.37.1+rke2r1, 1.36.5+rke2r1, 1.35.9+rke2r1, 1.34.12+rke2r1); kata-deploy chart 4.3.1; runtime classes `kata` and `kata-qemu-runtime-rs`; and "Kata Containers is considered a Technology Preview" (stated in the GPU sections) ([SUSE RKE2 Kata add-on](https://documentation.suse.com/cloudnative/rke2/latest/en/add-ons/kata.html)). **primary-sourced** (vendor docs). Version discrepancy: the NVIDIA OpenSandbox-with-Kata guide pins kata-deploy 4.0.0 (prior notes), an NVIDIA confidential-containers quickstart pins 3.29.0 (search excerpt), SUSE pins 4.3.1 — different docs written at different times.
- **Kata with Firecracker** needs extra per-node storage: "In order to run Kata with AWS Firecracker a block device as the backing store for a VM is required." "To interact with `containerd` and Kata we use the `devmapper` `snapshotter`." "`kata-deploy` installs the Firecracker shim and its `kata-fc` RuntimeClass," but "it cannot create the thin-pool below, which is a storage decision per node." The example thin pool on sparse files must be recreated after each reboot ([Kata how-to: Firecracker](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-use-kata-containers-with-firecracker.md)). **primary-sourced**. Together with NVIDIA's "Kata Firecracker … not been tested" (prior notes), this makes Kata-QEMU (or Cloud Hypervisor) the path of least resistance for OpenSandbox's Kata runtime, and OpenSandbox's own Fast Sandbox the Firecracker path.

### Pooling, snapshots, persistence

- README: "warm client pools (including Redis coordination), snapshots, and idle auto-pause with wake-on-access"; "full memory + disk pause/resume" ([README](https://github.com/opensandbox-group/OpenSandbox)). **primary-sourced**
- Fast Sandbox snapshots: "Full memory+VMstate checkpoints vs. portable `rootfsOnly` snapshots"; `SandboxPool` capacity with "`LegacySlot` vs. `ResourceAware` admission" ([overview](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/index.md)). **primary-sourced**
- Fast Sandbox HA ([fast-sandbox/ha.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/ha.md)): "every sandbox's intent, placement, policy revision, and checkpoint status live in Kubernetes CRDs". On Fastlet Pod or node loss, "MicroVMs hosted on that Fastlet go offline"; they are handled per `failurePolicy` after `recoveryTimeoutSeconds`, and paused checkpoints "resume cleanly on surviving nodes". FastPath "runs as a single active replica without distributed consensus on the placement hot path". **primary-sourced**. In other words: no live migration of running sandboxes; recovery is from checkpoints. (Proxmox HA also restarts rather than live-migrates guests on node failure — **synthesis**, based on general HA semantics; not re-verified in this pass.)

### Maturity

- Releases ([GitHub releases](https://github.com/opensandbox-group/OpenSandbox/releases)): **1.3.1** (marked Latest, 14 Dec — year 2026 inferred from release notes referencing 1.2.1 dated 2026-11-13), 1.3.1-rc.1…rc.4 (4–9 Dec), **1.3.0** (30 Nov), 1.3.0-rc.4 (27 Nov), 1.2.1 (2026-11-13). Release candidates came every 1–3 days in December. Notable 1.3.0 changes: rootfs-only snapshots, `execd`-as-init by default, HMAC-derived `execd` authentication, "credential-bound egress interception by default". 1.3.1: faster Fast Sandbox snapshots and pause/resume, ES512 caller auth for the Credential Vault, cgroup v2 QoS for `execd`. **primary-sourced**. This updates the prior note, which recorded 1.3.0 as current.
- README: Apache-2.0, ~18.4k stars, 1.8k forks, 140 open issues, 209 open PRs; "Used by" section empty; "current umbrella releases have a tracked signing and provenance gap" (issue #2463); governed as an Agentic AI Foundation (AAIF) project ([README](https://github.com/opensandbox-group/OpenSandbox)). **primary-sourced**
- Public launch: a news item dates the Apache-2.0 release to 3 March 2026 ([Cryptonomist](https://en.cryptonomist.ch/2026/03/03/opensandbox-ai-sandbox-secure-execution/)); a Medium post dated 1 March 2026 calls it "production-ready" ([Medium](https://ai-engineering-trend.medium.com/alibaba-open-sources-opensandbox-production-ready-sandbox-for-ai-agents-fdefb8e7c61a)). The two dates are slightly inconsistent; the "production-ready" label was not found in the project's own README. **single-source** each; the launch period (early March 2026) is **corroborated-secondary** in approximate terms only.
- Named production users: none found in the repo. The benchmark environment is Alibaba Cloud ACK bare metal (below), and NVIDIA documents OpenSandbox-with-Kata as a deployment option for its NeMo platform (prior notes). **could not be corroborated** beyond that.
- **Synthesis:** roughly nine months old, very active (many RCs per week), Kubernetes-first, single-replica server, a stated supply-chain gap. Fast-moving rather than settled.

### Self-reported performance (Fast Sandbox)

From [benchmark/README.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/benchmark/README.md) — all **single-source** (self-reported by the project):

- Reference environment: "`2× ecs.ebmg9ae.48xlarge`, 192 vCPU / ~755 GiB RAM, Lifsea 3, KVM + `ublk_drv.ublks_max=65535`" — two **bare-metal** Alibaba Cloud ACK nodes.
- release-1.3.0: burst create "100% success (1,536/1,536) across c=4..512; 65.8 ms P50 at c=4; 131.2 RPS peak at c=128"; sustained churn 9.98 RPS, 63.4 ms P50; soak "1,994 live sandboxes … 0 OOM; 10.57 MiB FC PSS"; density "778 live MicroVMs per Fastlet".
- release-1.3.0-rc.4: "65.3 ms P50 serial; 70.9 ms P50 at c=16"; "800 live MicroVMs per Fastlet"; "`~10.2 MiB` Firecracker PSS (`~17.5 MiB` host memory delta) per 2 GiB sandbox".
- Firecracker free-page reporting: 93.7–93.9 % idle PSS reduction after 3 GiB anonymous bursts; 43.5–45.0 % after Maven heap bursts.
- Per-Fastlet density is capped by the Linux bridge port limit (`BR_MAX_PORTS=1024`), i.e. at most 1,023 sandboxes per pod — a ceiling, not a measurement.
- Methodology: OverlayBD with pre-warmed `overlaybd-ublkd` device pools, OCI blob caches, `WarmupRuns=2`. The 65 ms figure is an API-acknowledgement create latency (`t_api_ack`) on very large bare-metal hosts with warm pools; it is not a cold boot and not comparable to "time to SSH-ready" for a Proxmox VM (**synthesis**).
- **Correction to prior note:** the prior security note attributed "65.3 ms P50 create" without context; it is the rc.4 serial figure on 2× 192-vCPU bare-metal nodes. The 1.3.0 final figure is 65.8 ms P50 at concurrency 4.

---

## 2. Operational cost of a bare-metal micro-VM fleet vs. Proxmox

No published, controlled comparison of "operate Proxmox for agent sandboxes" vs. "operate Kubernetes + Kata/Firecracker on bare metal for agent sandboxes" was found. **could not be corroborated.** What follows assembles the component facts.

### Stack you operate

| Concern | Proxmox VE cluster | Bare-metal Kubernetes + micro-VM runtime (e.g. OpenSandbox) |
|---|---|---|
| Base OS / install | One Debian-based ISO; cluster via `pvecm` | A Kubernetes distribution (k3s, RKE2, Talos, kubeadm) + CNI + container runtime + kata-deploy or Fast Sandbox charts + OpenSandbox charts + PostgreSQL/SQLite (+ Redis for client pools) |
| Release cadence / support window | Major version supported "at least as long as the corresponding Debian version", "approximately 3 years" ([Proxmox FAQ](https://pve.proxmox.com/wiki/FAQ)); PVE 8 EOL 2026-08 | Kubernetes keeps "the most recent three minor releases (1.37, 1.36, 1.35)", each with "approximately 1 year of patch support" ([kubernetes.io/releases](https://kubernetes.io/releases/)); OpenSandbox ships RCs weekly (subtopic 1); kata-deploy versions vary across vendor docs |
| Kernel / hypervisor patching | Proxmox kernel packages; e.g. Januscape fix shipped within 1–2 days (prior notes) | Host distro kernel (or Talos image); plus the guest kernel inside every micro-VM image/template; plus Firecracker/QEMU/Cloud Hypervisor binaries shipped by kata-deploy or the Fast Sandbox chart |
| HA | Built in; "at least three nodes for reliable quorum"; QDevice for 2-node clusters ([pvecm docs](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)) | Kubernetes control-plane HA (3 control-plane nodes typical — general knowledge, not re-verified); OpenSandbox server single-replica; Fast Sandbox FastPath single active replica; running micro-VMs lost on node failure, checkpoints resume elsewhere (subtopic 1) |
| Backup / snapshots | vzdump, Proxmox Backup Server, storage snapshots, linked clones | Sandbox-level snapshots via OpenSandbox (`SandboxSnapshot` CRs, rootfs-only or full memory); cluster state via etcd backup / Velero (general knowledge) |
| Networking | Linux bridges, SDN zones/VNets, VRF (9.3) | CNI (e.g. Cilium, Calico, Flannel); OpenSandbox ingress gateway; Fast Sandbox pre-provisioned TAP/veth network slots |
| Egress policy | Proxmox firewall (nftables backend for forward/VNet rules), egress proxy VM (prior notes) | Kubernetes NetworkPolicy / CiliumNetworkPolicy `toFQDNs`; OpenSandbox egress sidecar (`NET_ADMIN`) or Fast Sandbox shared nftables egress + Credential Vault |
| UI | Web UI + REST API | No built-in UI for the cluster; OpenSandbox has an "optional Developer Console", `osb` CLI, MCP server ([README](https://github.com/opensandbox-group/OpenSandbox)) |

Cells citing a source are **primary-sourced**; cells marked "general knowledge" were not re-verified in this pass.

### Kubernetes distribution specifics found

- **RKE2**: Kata is installed by deploying the upstream kata-deploy chart, which "installs the binaries, configures containerd, and creates RuntimeClasses"; SELinux needs `selinux.enabled: true`; `rke2-uninstall.sh` may fail on GPU nodes because of erofs snapshotter blobs ([SUSE RKE2 Kata](https://documentation.suse.com/cloudnative/rke2/latest/en/add-ons/kata.html)). **primary-sourced**
- **Talos**: Kata is an official "extra"-tier system extension (`siderolabs/extensions`), and system extensions are "only activated during the installation or upgrade of Talos Linux" (Sidero docs, via search excerpt). A third-party guide says the extension ships QEMU and registers containerd handler `kata`, and that "Cloud Hypervisor and Firecracker are not bundled" ([OneUptime guide, 2026-03-03](https://oneuptime.com/blog/post/2026-03-03-install-kata-containers-runtime-on-talos-linux/view)); the v1.14.0-beta.0 extensions release notes mention a new `kata-qemu` runtime handler and a `kata-container-snp` extension ([newreleases.io](https://newreleases.io/project/github/siderolabs/extensions/release/v1.14.0-beta.0)). Talos upgrades use an A/B image scheme with rollback (Sidero docs via search excerpt). **corroborated-secondary** overall; the official Sidero pages were not fetched directly.
- **k3s**: one practitioner benchmark ran Kata 4.3.1 (runtime-rs, QEMU) on k3s v1.37.1+k3s1 inside a Proxmox VM (subtopic 4) ([computingforgeeks](https://computingforgeeks.com/gvisor-vs-kata-containers-vs-runc/)). **single-source**

### Egress enforcement on the Kubernetes side

- Cilium DNS-based policies: "Cilium manages the harder aspects of tracking DNS to IP mapping"; "By default, Cilium uses an in-agent DNS proxy for DNS policy enforcement"; for HA "consider using the Standalone DNS Proxy (alpha)" ([Cilium docs 1.20.5, DNS policies](https://docs.cilium.io/en/stable/security/dns/)). **primary-sourced**
- Cilium with Kata: "there are limitations that can cause connectivity disruptions in Cilium"; with kube-proxy replacement or its socket-level load balancer, "the socket-level loadbalancer should be disabled for pods by setting `socketLB.hostNamespaceOnly=true`" ([Cilium docs: Kata](https://docs.cilium.io/en/stable/network/kubernetes/kata/)). **primary-sourced**. So the CNI and the VM runtime interact; this is an integration point that a Proxmox VM-per-agent design does not have (**synthesis**).
- OpenSandbox's own egress: Kubernetes sidecar with `NET_ADMIN`; Fast Sandbox's shared egress: "Because the guest holds zero privileges in the host or pod network namespace, egress `nftables` rules and Credential Vault secrets are completely invisible and immutable from inside the sandbox" ([fast-sandbox/firecracker.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/firecracker.md)). **primary-sourced**. This is the same "enforce outside the guest" property the book's Proxmox egress-proxy-VM design aims for, delivered as a product feature (**synthesis**).
- Multi-tenancy guide recommendations: dedicated namespaces per tenant, ResourceQuota and LimitRange, disabling default ServiceAccount token automount, "enforcing network security for tenant namespaces"; "Pool management routes (`/pools`) remain platform-scoped rather than tenant-scoped" ([multi-tenancy](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/multi-tenancy.md)). **primary-sourced**

### Practitioner views on Proxmox vs. bare-metal Kubernetes (homelab/SMB, not agent-specific)

- Virtualization Howto, "Do You Even Need Proxmox in Your Home Lab Anymore?" (Brandon Lee, 11 Nov 2026): for Proxmox — snapshots and rollback, "Proxmox Backup Server is a convenient and easy way to protect and recover VMs and LXC containers", "Proxmox HA is one of the most useful features"; against — "Proxmox itself needs resources" although you "may only be losing 1% or less of your performance with the hypervisor", GPU passthrough "introduces an extra layer of steps", and on bare-metal Kubernetes "your physical mini PCs become your Kubernetes nodes" but shared storage is still needed and recovery must be documented yourself. The author keeps Proxmox and runs Talos Kubernetes nodes as VMs. Does not discuss agents or micro-VMs ([virtualizationhowto.com](https://www.virtualizationhowto.com/2026/11/do-you-even-need-proxmox-in-your-home-lab-anymore/)). **single-source**
- Search results (not individually fetched) show the common homelab pattern of Talos/k3s nodes as Proxmox VMs with Terraform modules ([alexmorbo/terraform-proxmox-talos](https://github.com/alexmorbo/terraform-proxmox-talos); [Jonas Hietala, 22 May 2026](https://www.jonashietala.se/blog/2026/05/22/talos_linux_on_proxmox_with_terraform)). **corroborated-secondary** that the pattern is common; nothing agent-specific.
- PandaStack (vendor, founder Ajay Kumar, 25 Aug 2026): "Proxmox VE is a complete virtualization management platform" while Firecracker is a VMM; choosing Firecracker means building "scheduling, networking, image management, snapshot storage, lifecycle, and the API yourself"; "the VMM was never the hard part"; "clustering is your application's problem"; Firecracker's interface is "a Unix socket and a serial console" ([PandaStack: Firecracker vs Proxmox](https://www.pandastack.ai/blog/firecracker-vs-proxmox/)). **single-source**, vendor with a commercial interest in selling the platform layer. Relevant nuance (**synthesis**): OpenSandbox/E2B *are* such platform layers, so the comparison the author asks about is "Proxmox platform vs. OpenSandbox platform on Kubernetes", not "Proxmox vs. Firecracker".
- PandaStack (8 Sep 2026): "if you are running microVMs you are operating a hypervisor"; bare metal moves "provisioning, failure handling, fixed capacity cost" to the operator; "If the two are within twenty percent, stay on cloud"; local NVMe needed for reflink cloning; the author deliberately does not quote a nested-virt overhead percentage ([PandaStack: Bare metal vs cloud VMs](https://www.pandastack.ai/blog/bare-metal-vs-cloud-vms-for-firecracker/)). **single-source**, vendor.

### Kubernetes nodes as Proxmox VMs (nesting again)

- If the Kubernetes worker is a Proxmox VM, Kata needs nested virtualization: "If the node itself is a VM, nested virtualization must be enabled" ([SUSE RKE2](https://documentation.suse.com/cloudnative/rke2/latest/en/add-ons/kata.html)); OpenSandbox Fast Sandbox nodes may be "nested-virtualization hosts" ([firecracker.md](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/firecracker.md)). **primary-sourced**
- So "OpenSandbox on Kubernetes on Proxmox VMs" is Option 3 of the chapter (micro-VM inside a VM) with all its costs: nested-KVM shadow-MMU attack surface (Januscape/Zapscape), memory-heavy slowdown, no live migration of the nested VM (prior notes). **synthesis** from primary sources.
- What it buys: Proxmox keeps managing hardware, backups and other workloads, and the Kubernetes layer can later be moved to bare metal without changing the sandbox API (**synthesis**).
- A compromise that keeps Proxmox but avoids nesting: Kubernetes worker VMs on Proxmox with **gVisor** (no KVM needed), at the cost that OpenSandbox's egress sidecar and Credential Vault are not supported for gVisor sandboxes (subtopic 1). **synthesis** from primary sources.

---

## 3. Bare-metal alternatives to OpenSandbox for multi-node fleets

Each project was checked against its own repository/docs on 2026-12-14.

### E2B self-hosting (`e2b-dev/runtime`)

- Components: API (control plane: "Public REST API: sandbox lifecycle, placement, auth, quotas"), Orchestrator ("every sandbox node" — runs Firecracker VMs), Template manager (build nodes), Client proxy (edge router, "auto-resumes on traffic"), Envd (inside every VM); backing services PostgreSQL, Redis, ClickHouse, object storage ([README](https://github.com/e2b-dev/runtime)). **primary-sourced**
- Multi-node mechanics exist in the code: "The API keeps a live map of orchestrator nodes (discovered via Nomad, Kubernetes, or a static list)"; placement samples "K ready nodes, score by the higher of CPU load and hugepage-pool load, pick the lowest"; a rolling upgrade "that runs replicas from both sides at once is unsupported" ([docs/ARCHITECTURE.md](https://github.com/e2b-dev/runtime/blob/main/docs/ARCHITECTURE.md), first ~100k of ~141k characters read). **primary-sourced**
- **But the documented self-host product is single-node**: "Embed is one machine, by design." "When you need more, E2B runs three other ways, with the same SDK and API": "Private cloud" (**in development**) — "The whole platform inside your boundary", "Bring Your Own Cloud" ("Your cloud account, operated by E2B"), and "E2B Cloud"; "If you'd like to scale in production, please talk with us at e2b.dev/enterprise" ([embed/README.md](https://github.com/e2b-dev/runtime/blob/main/embed/README.md)). The Kubernetes manifest runs Embed on "one node in your cluster". **primary-sourced**
- Isolation: one Firecracker micro-VM per sandbox; creation is a snapshot restore ("'Creating' a sandbox means restoring one, not booting a kernel"; memory "served lazily on page fault through `userfaultfd`"). License Apache-2.0. No release versions listed ("Releases are per package") ([README](https://github.com/e2b-dev/runtime)). **primary-sourced**
- **Synthesis:** for a multi-node on-premise fleet, E2B currently offers either N independent Embed hosts (no shared scheduler) or a do-it-yourself assembly of the open-source multi-node code paths (Nomad/Kubernetes/static discovery) without a published on-prem multi-node guide. The book's statement "self-hosting is documented" (Local Models chapter) is true for a single host only.

### Kubernetes `agent-sandbox` (kubernetes-sigs)

- "agent-sandbox enables easy management of isolated, stateful, singleton workloads", under SIG Apps. CRDs: `Sandbox` ("a single, stateful pod with a stable identity and persistent storage"), `SandboxTemplate`, `SandboxClaim`, `SandboxWarmPool` ("a pool of pre-warmed Sandboxes that can be quickly allocated to users"). It "delegates low-level container isolation to secure "Sandbox Runtimes" (like gVisor or Kata Containers)" via `RuntimeClass`. Install example pins `v1.0.2`; Kubernetes ≥ 1.25 (1.29+ recommended); Apache-2.0; ~4.9k stars ([kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)). **primary-sourced**
- No egress-proxy or credential-injection feature is described in the README (only isolation delegation) — egress must come from NetworkPolicy/CNI (**synthesis** from the README's scope).
- OpenSandbox can use it as its Kubernetes workload provider (subtopic 1). **primary-sourced**
- Kubernetes blog (5 Oct 2026, node swap): on GKE with Local SSD swap, "a gVisor environment hit a hard limit at 80 pods. Local SSD swap doubled that capacity, which allowed 160 concurrent gVisor pods on a single node"; "Kata Containers microVMs exhausted physical RAM at 40 concurrent pods without swap, but using GCP Local SSD swap expanded this to 50 stable Kata microVMs before CPU saturation." Unsandboxed baseline was a `c4-standard-32` node (32 vCPU, 120 GB) — a cloud VM, so the Kata runs were presumably nested; the excerpt does not say ([Kubernetes blog](https://kubernetes.io/blog/2026/10/05/scaling-kubernetes-workloads-with-node-swap/)). **primary-sourced** (project blog); the setup for the Kata run is not stated in the fetched text.

### Kata Containers directly on Kubernetes

- "Kata requires nested virtualization or bare metal" (prior notes). Installed via kata-deploy Helm chart (OCI `ghcr.io/kata-containers/kata-deploy-charts/kata-deploy`); RuntimeClasses per hypervisor (QEMU, Cloud Hypervisor, Firecracker `kata-fc`, runtime-rs variants). Firecracker variant needs a devmapper thin pool per node (subtopic 1). **primary-sourced**
- Multi-node: native via Kubernetes scheduling. No sandbox API, egress policy or credential vault of its own — those come from OpenSandbox/agent-sandbox/CNI (**synthesis**).
- Maturity: long-standing OpenInfra project; SUSE labels it a Technology Preview in RKE2 ([SUSE](https://documentation.suse.com/cloudnative/rke2/latest/en/add-ons/kata.html)). **primary-sourced**

### firecracker-containerd — archived

- "As of November 10 2026, this project is no longer maintained." "We have made the decision to deprecate firecracker-containerd" and "we have archived firecracker-containerd rather than continue partial maintenance." Archived 10 Nov 2026. It had stated "multi-tenant use cases are at the user's own risk." Maintainers point to Nitro Sandboxes, kata-containers, apple/container, nerdbox and Lima ([firecracker-containerd](https://github.com/firecracker-microvm/firecracker-containerd)). **primary-sourced**
- Note: the Edera paper's Firecracker benchmark (subtopic 4) used firecracker-containerd.

### Weave Ignite — archived

- "This repository was archived by the owner on Dec 7, 2023." "This repository is no longer maintained." "For a more up-to-date way to manage microVMs, please take a look at Flintlock." ([weaveworks/ignite](https://github.com/weaveworks/ignite)). **primary-sourced**

### Flintlock (Liquid Metal)

- "Flintlock is a service for creating and managing the lifecycle of microVMs on a host machine." "We support the Cloud Hypervisor and Firecracker VMMs." MPL-2.0. Single-host service; the README points to "Brigade", "a distributed orchestrator that schedules microVMs across a fleet of flintlock hosts", and "Cluster API Provider Microvm" (Kubernetes clusters with micro-VMs as nodes) ([liquidmetal-dev/flintlock](https://github.com/liquidmetal-dev/flintlock)). **primary-sourced**
- Releases: v0.16.0 (03 Oct, "Latest"), v0.17.0 (17 Nov, pre-release, "will be marked as a full release once it has been tried on real hosts") ([releases](https://github.com/liquidmetal-dev/flintlock/releases)). Year not shown; likely 2026 given ordering but **not verified**.
- Not an agent-sandbox product: no sandbox SDK, egress policy or credential injection described (**synthesis**). Brigade was not checked.

### Matchlock

- "a CLI tool for running AI agents in ephemeral microVMs"; SDKs for "embedding sandboxes directly in your application"; architecture shows a single host and a micro-VM over vsock; "**Experimental:** This project is still in active development and subject to breaking changes"; no releases listed, install example `0.2.4` ([jingkaihe/matchlock](https://github.com/jingkaihe/matchlock)). **primary-sourced**. Multi-node: none described → single host (inference from silence, **synthesis**).

### microsandbox

- "Spawn VMs right within your code. No setup server. No long-running daemon."; `create()` "boots a microVM as a child process"; libkrun-based; "still beta software"; Apache-2.0; boot "under 100 milliseconds" (guest boot on an M1 Mac); secrets "never enter the VM"; allow-listed hosts; a separate hosted "microsandbox cloud" is being launched ([superradcompany/microsandbox](https://github.com/superradcompany/microsandbox)). **primary-sourced**. Multi-node/Kubernetes: not described → embedded single-host library.

### Daytona — open-source repo archived

- "This repository was archived by the owner on Oct 3, 2026." "As of June 2026, Daytona's core development has moved to a private codebase." "This repository will receive no further updates, fixes, or releases." Last referenced tag v0.190.0 ([daytonaio/daytona](https://github.com/daytonaio/daytona)). **primary-sourced**. Updates the book's "maintenance-only" wording (Local Models chapter / glossary): the repo is now archived.
- A community fork "Nightona" claims to continue from v0.190.0 with Docker Compose/Kubernetes self-hosting and Helm charts (search excerpt of its README). **single-source**, not evaluated.

### Coder

- AGPL-3.0; "Define cloud development environments in Terraform" on "EC2 VMs, Kubernetes Pods, Docker Containers, etc."; "Coder Agents runs a native AI coding agent whose loop executes in the control plane"; "No LLM credentials in workspaces" ([coder/coder](https://github.com/coder/coder)). **primary-sourced**. Coder is an orchestration layer whose isolation is whatever the Terraform template provisions — including Proxmox VMs (registry template merged Aug 2025, prior notes) or Kubernetes pods with a Kata RuntimeClass (**synthesis**; no Coder+Kata guide was fetched). It works on either side of the Proxmox-vs-bare-metal question.

### Small-scale Firecracker-on-Proxmox projects

- **kjj6198/agent-sandbox** (`sbx` CLI — name collides with Docker Sandboxes' `sbx`): "HIGHLY EXPERIMENTAL, USE AT YOUR OWN RISK!"; Firecracker micro-VMs on demand; measured inside a Proxmox VM with nested virtualization (subtopic 4) ([kjj6198/agent-sandbox](https://github.com/kjj6198/agent-sandbox)). **single-source**

### Summary table

| Project | Multi-node | Isolation | License | Status (2026-12-14) |
|---|---|---|---|---|
| OpenSandbox | Yes, Kubernetes only | container, gVisor, Kata, PeerPods, Firecracker (Fast Sandbox) | Apache-2.0 | Active, 1.3.1; single-replica server; provenance gap |
| E2B runtime / Embed | Code supports Nomad/K8s/static discovery; documented self-host = single node; multi-node via enterprise/BYOC, private cloud "in development" | Firecracker | Apache-2.0 | Active |
| kubernetes-sigs/agent-sandbox | Yes (Kubernetes) | delegates to gVisor/Kata | Apache-2.0 | v1.0.2 in install example |
| Kata Containers on K8s | Yes (Kubernetes) | KVM VM per pod (QEMU, CLH, Firecracker) | Apache-2.0 (general knowledge) | Mature project; "Technology Preview" in RKE2 |
| Flintlock | Single host; fleet via Brigade / CAPMVM | Firecracker, Cloud Hypervisor | MPL-2.0 | v0.16.0 latest, v0.17.0 pre-release |
| firecracker-containerd | — | Firecracker | Apache-2.0 (general knowledge) | **Archived 10 Nov 2026** |
| Ignite | — | Firecracker | — | **Archived 7 Dec 2023** |
| Matchlock | Single host | Firecracker / Virtualization.framework | MIT | Experimental |
| microsandbox | Single host (embedded) | libkrun | Apache-2.0 | Beta |
| Daytona OSS | — | not stated in README | AGPL (per book) | **Archived 3 Oct 2026**; product now closed |
| Coder | Yes (any Terraform target) | depends on template | AGPL-3.0 | Active |

**Synthesis:** among open-source options, **OpenSandbox is the only actively maintained, agent-oriented, multi-node micro-VM sandbox platform with egress policy and credential injection built in** that was found. The other multi-node path is assembling Kubernetes + Kata + agent-sandbox + a CNI with FQDN policies + an egress/credential proxy yourself.

---

## 4. Performance and density: micro-VM on bare metal vs. VM per agent

### Firecracker reference figures (bare metal)

- Specification ([SPECIFICATION.md](https://github.com/firecracker-microvm/firecracker/blob/main/SPECIFICATION.md)): Firecracker "starts (up to API socket availability) within 8 CPU ms" (wall clock "6 ms to 60 ms, with typical durations around 12 ms"); "Firecracker's virtual machine manager threads have a memory overhead <= 5 MiB"; "It takes <= 125 ms to go from receiving the Firecracker InstanceStart API call" to guest init; "The compute-only guest CPU performance is > 95% of the equivalent bare-metal performance" (marked "[integration test pending]"); storage "up to 1 GiB/s … using <= 70% of the host CPU core" (pending); network "up to 14.5 Gbps … <= 80% of the host CPU core" (pending). Conditions: "M5D.metal instance (with hyperthreading disabled) and an M6G.metal instance", "1 CPUs and 128 MiB of RAM", "serial console disabled and a minimal kernel and root file system". **primary-sourced**. Note that several throughput statements are marked integration-test-pending in the spec itself.
- NSDI '20 paper: boot to application code in under 125 ms, under 5 MB overhead per container, "up to 150 MicroVMs per second per host" (via search excerpts of [USENIX NSDI '20](https://www.usenix.org/conference/nsdi20/presentation/agache)). **primary-sourced** (paper; figures via excerpt, consistent with the spec).
- Guest OS: Firecracker supports Linux guests and OSv guests (FAQ/design doc via search excerpts); no Windows support statement was found — "Linux-only" is an inference from wording. **corroborated-secondary** / inference.

### Snapshot restore

- Firecracker snapshot caveats ([snapshot-support.md](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md)): diff snapshots "still in developer preview"; "we consider resuming execution from the same state more than once insecure" (identifiers and cached random numbers replicate across clones; VMGenID reseeds the guest kernel PRNG on Linux 5.18+); "Snapshots must be resumed on an software and hardware configuration which is identical to what they were generated on"; "Guest network connectivity is not guaranteed to be preserved after resume"; no latency figures. **primary-sourced**. Relevance (**synthesis**): warm-pool/snapshot designs (E2B, OpenSandbox Fast Sandbox, PandaStack) restore one snapshot many times; they must handle the uniqueness problem, and they need homogeneous hosts (OpenSandbox requires "homogeneous CPU models per pool").
- Research figures: REAP (ASPLOS '21) reports a 3.7× reduction in cold-start latency vs. vanilla snapshots using userfaultfd working-set prefetch; SnapFaaS reports in-memory snapshot restore cutting a Python2 Firecracker start from ~296 ms to ~50 ms (128 MB) (via search excerpts). **primary-sourced** (papers; figures via excerpts only).
- E2B: sandbox creation is a snapshot restore with lazy `userfaultfd` paging; no number published in the README ([e2b-dev/runtime](https://github.com/e2b-dev/runtime)). E2B's 2025 blog repeats "as little as 125ms" boot, "less than 5MB RAM overhead", and "3x faster than QEMU MicroVMs and 10x faster than normal QEMU emulation" without methodology ([E2B blog, 2025-03-03](https://e2b.dev/blog/firecracker-vs-qemu)). **single-source** (vendor restating Firecracker claims).
- OpenSandbox Fast Sandbox: 65–71 ms P50 API-ack create, ~10.2–10.6 MiB Firecracker PSS per 2 GiB sandbox, 778–800 live micro-VMs per Fastlet, 1,994 live sandboxes across two 192-vCPU / 755 GiB nodes (subtopic 1). **single-source** (self-reported, bare metal).
- PandaStack: create is "a snapshot restore at 179ms p50"; snapshot restore ~49 ms; cold template boot ~3 s; fork 400–750 ms; create pipeline: network slot ~1 ms, tap patch ~6 ms, reflink ~4 ms, Firecracker fork/exec ~25 ms, snapshot load ~80 ms, resume ~6 ms, SSH readiness probe ~40 ms ([PandaStack](https://www.pandastack.ai/blog/bare-metal-vs-cloud-vms-for-firecracker/); [PandaStack](https://www.pandastack.ai/blog/firecracker-vs-proxmox/)). **single-source** (vendor).

### Nested vs. bare metal, measured (new since prior notes)

- **kjj6198/agent-sandbox** (Firecracker, experimental): "Measured on a Proxmox VM with 8 vCPUs and 8 GiB of RAM on an Intel i5-13400F with nested virtualization"; `sbx create` to guest agent answering "32 to 42 ms"; 10 concurrent creates "54 to 106 ms each"; idle sandbox "5 MiB, plus what it writes"; cold boot during template build "270 ms"; "A restored Firecracker snapshot answered its first command in 29 ms inside the VM and 20 ms on bare metal"; "20 clones restored at once cost about 9 MiB of memory each"; "workloads inside ran as fast as in a plain container"; "Cloud Hypervisor nearly tied on latency, but every restored clone loaded its full memory allocation"; "gVisor started fastest from scratch, but agent workloads ran about twice as slowly inside it" ([kjj6198/agent-sandbox](https://github.com/kjj6198/agent-sandbox)). **single-source**. The "bare metal" machine is not explicitly identified as the Proxmox host. This is the first concrete report found of Firecracker running nested in a Proxmox VM, and it suggests start-up latency survives nesting reasonably well (≈1.5× on this one measurement); it says nothing about memory-intensive build workloads, where the PVM paper reports the large slowdowns.
- **computingforgeeks benchmark** (updated 28 Nov 2026, run October 2026): host "Proxmox VM on an Intel Core i7-6700 node, 4 vCPU, 12 GiB RAM, CPU type `host`"; Ubuntu 26.04.1, kernel 7.0.0-15; k3s v1.37.1+k3s1; Kata 4.3.1 runtime-rs + QEMU, guest kernel 6.18.56; gVisor release-20261026.0; full VM = Ubuntu 26.04 cloud image, 2 vCPU, 1 GiB, **nested** ([computingforgeeks](https://computingforgeeks.com/gvisor-vs-kata-containers-vs-runc/)). **single-source**. Medians:

  | Metric | runc | gVisor | Kata (nested) | Full VM (nested) |
  |---|---|---|---|---|
  | Cold start (`nerdctl run --rm`) | 0.61 s | 0.61 s | 4.60 s | 29.1 s to SSH |
  | Pod to Ready | 0.84 s | 0.95 s | 4.76 s | n/a |
  | Idle memory per sandbox | 5.3 MiB | 30.9 MiB | 179.9 MiB | 717.5 MiB |
  | Syscall loop (`dd bs=1`, 1M bytes) | 2.31 s | 12.06 s | 0.68 s | 3.17 s |
  | fio 4k randrw read IOPS, direct | 3,122 | 50,026 | 4,864 | 1,767 |
  | fio 1 GiB seq write + fsync | 246.6 MiB/s | 245.7 MiB/s | 128.7 MiB/s | 97.3 MiB/s |
  | nginx req/s (wrk, 64 conn.) | 41,762 | 4,700 | 1,966 | 23,786 |

  Other: full-VM boots 28.4–33.8 s; Kata QEMU held "179 to 185 MiB PSS per pod"; only 7 Kata pods were schedulable (8th Pending, "Insufficient cpu", cause not found); extrapolation 60 small pods ≈ 10.5 GiB with Kata vs. 1.8 GiB with gVisor. Author caveats: "treat the Kata and VM figures as a ranking, not bare-metal values"; "Nesting adds an extra exit on every privileged operation, which mainly inflates the Kata start time and network path"; "the bare-metal gap between Kata and runc will be smaller than ours"; gVisor random-I/O figures come from its sandbox cache; the Kata guest had speculation mitigations disabled (explains the syscall-loop result). **Important for interpretation:** here the "full VM" was itself nested inside the Proxmox VM, so 29.1 s / 717.5 MiB are *not* Proxmox-native VM-per-agent figures; they are an upper-bound indication for a cloud-image VM with cloud-init.
- **Oracle Cloud blog** (Firecracker on OCI VM vs. bare metal; page returned HTTP 403, figures from search excerpts only): `VM.Standard.E5.Flex` vs `BM.Standard.E5`, identical guest artifacts, 1 vCPU / 5 GB micro-VM, five trials; sysbench CPU 1607.22 vs 1663.18 events/s (3.48 % gap); memory write bandwidth ~8.4 % gap; random I/O on bare metal "nearly 1.8x faster" (95.84 vs 171.41 MiB/s) with p95 latency 0.14 ms vs 0.075 ms; recommends bare metal for latency- or IOPS-critical work ([Oracle blog](https://blogs.oracle.com/cloud-infrastructure/firecracker-oci-vm-vs-bm)). **could not be corroborated** directly (page not readable); treat as indicative. Consistent in direction with the PVM paper and Turtles (prior notes): small CPU cost, larger I/O/memory cost.

### Kata on bare metal and build workloads

- Edera "Goldilocks Isolation" preprint (Marina Moore, Alex Zenla; Edera — a vendor of a competing Xen-based runtime): "We run all experiments on a bare metal OVH machine with virtualization extensions. The machine has 16 GB of memory and an Intel Xeon CPU with 8 cores at 3.20GHz." Container startup (cached image, "full time from VM init to starting the container"): Docker (kvm) 571.6 ms, gVisor (kvm) 684.4 ms, **Kata Containers 1913 ms** (Dragonball VMM), **Firecracker 2421.8 ms** (via firecracker-containerd); "Note that this is slower than the Firecracker startup time reported in [1] due to our reporting the complete container startup time rather than just the VM boot time." kcbench kernel build (6.11.3, 8 jobs, 8 vCPU, 16 GiB): Edera "5% slower than Docker, 59% faster than gVisor, and 52% faster than Kata" ([arXiv 2501.04580](https://arxiv.org/pdf/2501.04580)). **single-source** (vendor preprint, not peer-reviewed as far as found). Relevance: (a) end-to-end *container* start on Firecracker/Kata is seconds, not 125 ms, unless snapshot/warm pools are used; (b) on a kernel-build workload, Kata was markedly slower than Docker even on bare metal in this test (**synthesis** from the relative figures).
- The book's existing "50–100 ms boot and 100–200 MiB overhead" for Kata (Local Models chapter/glossary) is consistent with the 179–185 MiB PSS measured nested (computingforgeeks) on the memory side; the boot side depends heavily on what is measured (VM boot vs. pod-to-Ready). **synthesis**

### Proxmox VM per agent (non-nested)

- Linked clone "nearly instantaneous"; boot to ready roughly 2–30 s from informal sources (prior notes). No controlled Proxmox-native benchmark found in this pass either. **could not be corroborated** beyond prior single sources.
- Memory: each VM reserves its guest RAM; KSM "is enabled by default in Proxmox VE" and merges identical pages across VMs (helps linked clones from one template), but "it also comes with some security risks, as it can expose VMs to side-channel attacks"; per-VM opt-out `qm set <vmid> --allow-ksm 0` ([Proxmox wiki: KSM](https://pve.proxmox.com/wiki/Kernel_Samepage_Merging_(KSM))). **primary-sourced**. Trade-off (**synthesis**): KSM improves VM-per-agent density but is a cross-VM side channel among mutually untrusted agent VMs; for unattended agents consider disabling it on the agent VMs, which removes that density gain.
- Density: PandaStack characterises Proxmox as "tens of substantial VMs per host" vs. Firecracker "thousands of small guests per host" ([PandaStack](https://www.pandastack.ai/blog/firecracker-vs-proxmox/)). **single-source**, vendor, qualitative.

### Synthesis on performance

- Per-sandbox memory overhead: Firecracker ≈ 5–11 MiB VMM/PSS (spec, OpenSandbox, kjj6198) ≪ Kata-QEMU ≈ 180 MiB (computingforgeeks, nested) ≪ full QEMU VM ≈ guest RAM plus overhead (no clean Proxmox-native figure; 717.5 MiB idle for a nested 1 GiB cloud-image VM).
- Start latency: snapshot-restored Firecracker ≈ 20–70 ms (several single sources, bare metal and nested); Kata pod ≈ 2–5 s (Edera bare metal, computingforgeeks nested); full VM ≈ seconds to ~30 s.
- Runtime throughput for an *individual* agent's build/test work: no study compares a Proxmox VM per agent with a bare-metal micro-VM on the same agent workload. CPU-bound work is near-native in both; for I/O and memory-heavy work, a non-nested Proxmox VM and a non-nested micro-VM are both single-level virtualization, so large differences are not expected from first principles — the big penalty in the literature is from *nesting* (PVM paper, Oracle excerpts). **synthesis**; no benchmark found.
- Hence the decisive performance difference between the two designs is **density and start latency (churn)**, not per-agent compute speed — as long as the micro-VMs are not nested. **synthesis**

---

## 5. Decision criteria: when Proxmox still fits, when a micro-VM fleet wins, hybrids

No neutral published decision guide for "Proxmox vs. bare-metal micro-VM fleet for coding-agent sandboxes" was found. **could not be corroborated.** The vendor post closest to it (PandaStack) gives: Proxmox for "Homelabs, small private clouds, mixed-OS estates, and anything needing GPU, USB, or Windows" — "Proxmox is the correct answer and the alternatives mostly involve building Proxmox badly"; Firecracker for "Multi-tenant, high-churn, untrusted workloads such as AI agent shells, CI jobs, and previews"; "Firecracker vs Proxmox isn't a contest, it's a diagnostic" ([PandaStack](https://www.pandastack.ai/blog/firecracker-vs-proxmox/)). **single-source**, vendor. The criteria below combine that with the primary findings above; each is marked.

### Proxmox (VM per agent) is the better fit when

- **Hardware is shared with other workloads** (other VMs, CI, local-model servers, home-lab services). Proxmox schedules, backs up and HA-manages all of them in one place; a micro-VM fleet wants dedicated nodes (OpenSandbox's benchmark and Firecracker's bare-metal guidance). **synthesis** from primary sources.
- **Agents need a full OS**: systemd, a Docker daemon inside the sandbox, GUI/desktop, or Windows. Firecracker documents Linux and OSv guests only (search excerpts); Kata-Firecracker has "Limited" syscall support and no GPU in OpenSandbox's matrix ([secure-container guide](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md)). Whether Docker-in-sandbox works inside OpenSandbox/E2B micro-VMs was **not verified** in this pass. **synthesis** + partial primary.
- **Agents are long-lived** (hours/days, persistent workspace, human attaches via SSH/IDE): start latency stops mattering and Proxmox's backup/snapshot/HA tooling matters more. **synthesis**
- **Small scale** (a handful of concurrent agents): one VM per agent fits in RAM, and a Kubernetes + OpenSandbox stack (Kubernetes 1-year minor support cycle, weekly OpenSandbox RCs, single-replica server) is a disproportionate operations commitment. **synthesis** from primary sources on release cadence/HA.
- **No Kubernetes skills** in the team: OpenSandbox's multi-node, multi-tenancy, pools and Fast Sandbox all require Kubernetes (subtopic 1). **primary-sourced** requirement; the skills inference is **synthesis**.
- **GPU passthrough for local models**: Proxmox does PCI passthrough per VM; Kata-QEMU supports GPU passthrough per OpenSandbox's matrix and SUSE's GPU-operator path, but Kata-Firecracker does not ("GPU passthrough is 'No'"), and SUSE labels the GPU Kata paths a Technology Preview. **primary-sourced** (OpenSandbox, SUSE); Proxmox passthrough general knowledge. Note the local-model *server* usually does not need to be inside the agent sandbox — the agent reaches it over the allow-listed network (**synthesis**).
- **Management UI, backup, audit**: Proxmox web UI, PBS, firewall UI vs. no cluster UI on Kubernetes; OpenSandbox's optional console is sandbox-level. **primary-sourced** (feature presence) / **synthesis** (weighting).
- **Threat model is human-reviewed agents**: per the book, egress control and credentials-outside matter more than isolation level; Proxmox VM + firewall + proxy VM already gives a full kernel boundary. A micro-VM fleet adds density, not a stronger boundary than a non-nested VM. **synthesis** consistent with the chapter.

### A dedicated bare-metal micro-VM fleet (e.g. OpenSandbox on Kubernetes) wins when

- **High churn**: many short-lived sandboxes per hour (per task, per tool call, per eval/RL rollout). Snapshot-restore create in tens of ms vs. seconds-to-tens-of-seconds for a VM. **single-source** figures (several), direction **corroborated-secondary**.
- **Many concurrent sandboxes per host**: ≈10 MiB vs. hundreds of MiB to GiB per sandbox; OpenSandbox reports ~1,000 live micro-VMs per 192-vCPU node (self-reported). **single-source** figures.
- **API/SDK-driven agent platforms**: the agent harness calls `create()/exec()/snapshot()`; OpenSandbox gives SDKs in six languages, pools, pause/resume, per-sandbox egress and a Credential Vault out of the box ([README](https://github.com/opensandbox-group/OpenSandbox)). Proxmox gives a VM REST API, and the sandbox semantics (exec API, credential injection, egress allow-lists) must be built (prior notes: AgentLab, proxy-VM design). **primary-sourced** features; comparison **synthesis**.
- **Multi-tenant service** (several teams/customers): OpenSandbox maps tenants to namespaces with quotas (Kubernetes-only). **primary-sourced**
- **Unattended agents at scale with strong isolation**: micro-VM per sandbox without nesting gives a VM boundary at container-like density — the combination Proxmox cannot give without either nesting (Option 3) or unsupported host add-ons (Option 4). **synthesis** from primary sources.

### Hybrids

- **Remove one or more nodes from the Proxmox cluster and dedicate them to bare-metal micro-VMs.** Proxmox's documented path: move guests away, back up local data, power the node off and ensure it "will not power on again (in the existing cluster network) with its current configuration", run `pvecm delnode`; a QDevice must be removed first; to rejoin later, reinstall Proxmox. "Separate a Node Without Reinstalling" is "not the recommended method"; a separated node "will still have access to any shared storage" and "A Proxmox VE cluster cannot share the exact same storage with another cluster". HA needs "at least three nodes for reliable quorum" ([pvecm docs](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)). **primary-sourced**. Implication (**synthesis**): a 3-node Proxmox cluster that gives up one node drops to 2 nodes and needs a QDevice to keep HA quorum; plan the split with quorum in mind, and reinstall the removed node with a clean OS (e.g. a Kubernetes distribution) rather than separating it in place.
- **Proxmox for everything else, Kubernetes worker VMs on Proxmox for OpenSandbox with gVisor (no nesting)**: keeps one hardware platform; but OpenSandbox's egress sidecar/Credential Vault do not support gVisor sandboxes, so egress/credentials must come from CNI policies and a proxy. **synthesis** from primary.
- **Proxmox with Kubernetes worker VMs using Kata/Fast Sandbox (nested)**: workable for prototyping (several practitioner reports now exist: computingforgeeks, kjj6198), but inherits nested-KVM attack surface and memory-heavy slowdowns; Firecracker's docs recommend bare metal for production. **synthesis** from primary + single-source reports.
- **Mixed placement by agent type**: long-lived, interactive or full-OS agents in Proxmox VMs; high-churn, API-driven ephemeral sandboxes on the dedicated micro-VM nodes; both behind the same egress/credential architecture. **synthesis**

### Engineering-blog search for "why bare metal"

- No E2B, Modal or Fly.io engineering post explaining their choice of bare metal over nested VMs was found in this pass. **could not be corroborated.** Firecracker's own docs remain the primary statement ("For production workloads we recommend bare-metal hosts", prior notes). A Fly.io learn page says Firecracker needs KVM, so bare metal or a provider that exposes it (search excerpt). Sliplane (a Fly.io alternative) describes rebuilding on Firecracker on bare metal for capacity reasons (search excerpt). **single-source** each.

---

## Comparison and recommendation (synthesis)

Everything in this section is **synthesis** from the findings above.

| Dimension | Proxmox VE, VM per agent (no nesting) | Bare-metal Kubernetes + OpenSandbox (Kata / Fast Sandbox) |
|---|---|---|
| Isolation boundary | Own kernel; KVM + full QEMU device model | Own kernel; KVM + minimal VMM (Firecracker) or QEMU/CLH (Kata) |
| Nesting needed | No | No (on bare metal); yes if nodes are Proxmox VMs |
| Start latency | Clone near-instant; ready in seconds to ~30 s (informal) | Tens of ms with snapshots/warm pools (self-reported); Kata pod seconds |
| Memory per sandbox | Guest RAM + QEMU overhead (hundreds of MiB to GiB); KSM helps but is a side channel | ≈10 MiB Firecracker PSS (self-reported); ≈180 MiB Kata-QEMU (nested measurement) |
| Density | Tens of VMs per host (vendor, qualitative) | Hundreds to ~1,000 per large node (self-reported) |
| Guest flexibility | Any OS, systemd, Docker inside, GUI, Windows, GPU passthrough | Linux; Kata-QEMU has GPU; Kata-Firecracker limited syscalls, no GPU |
| Egress / credentials | Built from Proxmox firewall (nftables) + SDN + proxy VM (DIY design, untested as a whole) | Built in: per-sandbox egress policy, Credential Vault; plus CNI policy |
| Multi-node / HA | Built-in cluster, HA (≥3 nodes), live migration (without nesting) | Kubernetes; OpenSandbox server single-replica; running sandboxes lost on node failure, checkpoints resume |
| Ops stack | One product, ~3-year major support, web UI, PBS | Kubernetes (~1-year minor support) + CNI + kata-deploy/Fast Sandbox + OpenSandbox (weekly RCs) + DB |
| Maturity | Long-established platform | OpenSandbox ~9 months public, fast-moving, provenance gap |
| Other workloads on same hardware | Yes, first-class | Dedicated nodes preferred |

Recommendation for the book's comparison section:

1. **Proxmox still makes sense** — and remains the recommended default — when sandboxes are few, long-lived, interactive, need a full OS/GPU/Windows, share hardware with other workloads, or the team does not run Kubernetes. For human-reviewed agents the book's own threat model says the isolation step from VM to micro-VM adds nothing decisive; egress and credentials do.
2. **A dedicated bare-metal micro-VM fleet is the better architecture** when the workload is a sandbox *platform*: high churn, hundreds of concurrent ephemeral sandboxes, an SDK/API-driven harness, multi-tenant use, or unattended agents at scale. Among open-source options, OpenSandbox on Kubernetes is the only actively maintained multi-node agent-sandbox platform with built-in egress and credential injection found; E2B's open self-host is single-node; the alternatives are build-it-yourself assemblies (Kubernetes + Kata + agent-sandbox + Cilium + proxy) or archived (firecracker-containerd, Ignite, Daytona OSS).
3. **Do not run the fleet's Kubernetes nodes as nested Proxmox VMs for production** — that recreates Option 3 with its attack surface and slowdowns. Use it for prototyping only.
4. **Hybrid is realistic**: keep Proxmox for general and long-lived workloads and carve out dedicated nodes (removed cleanly from the Proxmox cluster, with quorum planned) for the micro-VM fleet when churn and concurrency justify it. Size the decision on measured concurrency, not on headline boot times: the 65 ms / 125 ms figures are warm-pool or minimal-guest numbers on large bare-metal hosts.

---

## Corrections and updates to the existing chapter and prior notes

1. **Chapter, Option 3 Research Note** ("no report was found of Matchlock, Docker Sandboxes, microsandbox, Kata or E2B Embed actually running inside a Proxmox VM"): now outdated for **Kata** — computingforgeeks ran Kata 4.3.1 (runtime-rs, QEMU) on k3s inside a Proxmox VM with CPU type `host` (October 2026, published/updated 28 Nov 2026). Also a Firecracker-based tool (kjj6198/agent-sandbox) reports nested-in-Proxmox figures (29 ms nested vs. 20 ms bare-metal restore). Matchlock, Docker Sandboxes, microsandbox and E2B Embed in a Proxmox VM remain unreported.
2. **Prior security note (OpenSandbox)**: current version is **1.3.1** (14 Dec 2026), not 1.3.0. The "65.3 ms P50 create" is the 1.3.0-rc.4 serial API-ack latency on 2× 192-vCPU / 755 GiB bare-metal ACK nodes with warm OverlayBD pools; 1.3.0 final reports 65.8 ms P50 at c=4.
3. **OpenSandbox runtime availability**: the security chapter's "per sandbox, you can choose a plain container, Kata, confidential PeerPods or Firecracker" should note that Firecracker (Fast Sandbox) and multi-node operation require Kubernetes, Docker mode is single-host, and gVisor sandboxes cannot use OpenSandbox's egress policy/Credential Vault.
4. **OpenSandbox host requirement wording**: the project's docs disagree — deployment doc "bare-metal KVM nodes" vs. Firecracker doc "bare-metal nodes or nested-virtualization hosts". The chapter's statement that OpenSandbox's micro-VM runtimes need nesting inside a Proxmox VM remains correct.
5. **E2B self-hosting** (Local Models chapter: "self-hosting is documented"): true for a **single host** (Embed, "one machine, by design"). Multi-node on-prem is via E2B enterprise/BYOC, with "Private cloud" still "in development"; the open code has Nomad/Kubernetes/static node discovery but no published on-prem multi-node guide.
6. **Daytona** (Local Models chapter/glossary: "maintenance-only"): the open-source repo was **archived on 3 Oct 2026**.
7. **firecracker-containerd** was archived on 10 Nov 2026 (not mentioned in the book; relevant if any section lists it as an orchestrator option).
8. **Kata Firecracker via kata-deploy** needs a per-node devmapper thin pool that kata-deploy cannot create — relevant to any "just install kata-deploy" phrasing.
9. **Kata performance figures**: the book's "50–100 ms boot" for Kata should be read as VM boot; measured pod/container start was 1.9 s (bare metal, Edera preprint) and 4.76 s pod-to-Ready (nested, computingforgeeks). The "100–200 MiB overhead" figure is consistent with the 179–185 MiB PSS measured.

---

## Sources

1. OpenSandbox README (opensandbox-group) — https://github.com/opensandbox-group/OpenSandbox
2. OpenSandbox deployment docs (Kubernetes/Helm) — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/deployment/index.md
3. OpenSandbox architecture overview — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md
4. OpenSandbox Fast Sandbox overview — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/index.md
5. OpenSandbox Fast Sandbox Firecracker subsystem — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/firecracker.md
6. OpenSandbox Fast Sandbox HA — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/ha.md
7. OpenSandbox benchmark README — https://github.com/opensandbox-group/OpenSandbox/blob/main/benchmark/README.md
8. OpenSandbox secure-container guide — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md
9. OpenSandbox multi-tenancy guide — https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/multi-tenancy.md
10. OpenSandbox releases — https://github.com/opensandbox-group/OpenSandbox/releases
11. Cryptonomist, OpenSandbox launch (3 Mar 2026) — https://en.cryptonomist.ch/2026/03/03/opensandbox-ai-sandbox-secure-execution/
12. Medium, "Alibaba open sources OpenSandbox" — https://ai-engineering-trend.medium.com/alibaba-open-sources-opensandbox-production-ready-sandbox-for-ai-agents-fdefb8e7c61a
13. SUSE RKE2 docs: Kata Containers add-on — https://documentation.suse.com/cloudnative/rke2/latest/en/add-ons/kata.html
14. Kata Containers how-to: Firecracker — https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-use-kata-containers-with-firecracker.md
15. OneUptime: Kata on Talos (2026-03-03) — https://oneuptime.com/blog/post/2026-03-03-install-kata-containers-runtime-on-talos-linux/view
16. siderolabs/extensions v1.14.0-beta.0 release notes (newreleases.io) — https://newreleases.io/project/github/siderolabs/extensions/release/v1.14.0-beta.0
17. Proxmox VE FAQ (support periods) — https://pve.proxmox.com/wiki/FAQ
18. Kubernetes releases (support policy) — https://kubernetes.io/releases/
19. Proxmox VE cluster manager (pvecm) docs — https://pve.proxmox.com/pve-docs/chapter-pvecm.html
20. Proxmox wiki: Kernel Samepage Merging — https://pve.proxmox.com/wiki/Kernel_Samepage_Merging_(KSM)
21. Cilium docs: DNS-based policies — https://docs.cilium.io/en/stable/security/dns/
22. Cilium docs: Kata Containers with Cilium — https://docs.cilium.io/en/stable/network/kubernetes/kata/
23. Virtualization Howto, "Do You Even Need Proxmox in Your Home Lab Anymore?" (11 Nov 2026) — https://www.virtualizationhowto.com/2026/11/do-you-even-need-proxmox-in-your-home-lab-anymore/
24. alexmorbo/terraform-proxmox-talos — https://github.com/alexmorbo/terraform-proxmox-talos
25. Jonas Hietala, Talos Linux on Proxmox with Terraform (22 May 2026) — https://www.jonashietala.se/blog/2026/05/22/talos_linux_on_proxmox_with_terraform
26. PandaStack, "Firecracker vs Proxmox: a VMM Is Not a Platform" (25 Aug 2026) — https://www.pandastack.ai/blog/firecracker-vs-proxmox/
27. PandaStack, "Bare Metal vs Cloud VMs for Running Firecracker" (8 Sep 2026) — https://www.pandastack.ai/blog/bare-metal-vs-cloud-vms-for-firecracker/
28. e2b-dev/runtime README — https://github.com/e2b-dev/runtime
29. e2b-dev/runtime ARCHITECTURE.md — https://github.com/e2b-dev/runtime/blob/main/docs/ARCHITECTURE.md
30. E2B Embed README — https://github.com/e2b-dev/runtime/blob/main/embed/README.md
31. E2B blog, Firecracker vs QEMU (2025-03-03) — https://e2b.dev/blog/firecracker-vs-qemu
32. kubernetes-sigs/agent-sandbox — https://github.com/kubernetes-sigs/agent-sandbox
33. Kubernetes blog, Scaling Kubernetes Workloads with Node Swap (5 Oct 2026) — https://kubernetes.io/blog/2026/10/05/scaling-kubernetes-workloads-with-node-swap/
34. firecracker-microvm/firecracker-containerd (archived) — https://github.com/firecracker-microvm/firecracker-containerd
35. weaveworks/ignite (archived) — https://github.com/weaveworks/ignite
36. liquidmetal-dev/flintlock — https://github.com/liquidmetal-dev/flintlock
37. Flintlock releases — https://github.com/liquidmetal-dev/flintlock/releases
38. jingkaihe/matchlock — https://github.com/jingkaihe/matchlock
39. superradcompany/microsandbox — https://github.com/superradcompany/microsandbox
40. daytonaio/daytona (archived) — https://github.com/daytonaio/daytona
41. coder/coder — https://github.com/coder/coder
42. kjj6198/agent-sandbox — https://github.com/kjj6198/agent-sandbox
43. Firecracker SPECIFICATION.md — https://github.com/firecracker-microvm/firecracker/blob/main/SPECIFICATION.md
44. Firecracker README — https://github.com/firecracker-microvm/firecracker
45. Firecracker snapshot support doc — https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md
46. Firecracker NSDI '20 paper — https://www.usenix.org/conference/nsdi20/presentation/agache
47. Firecracker FAQ (guest OS support; via search excerpt) — https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/FAQ.md
48. REAP, ASPLOS '21 (via search excerpt) — https://infoscience.epfl.ch/record/283308/files/asplos21-reap.pdf
49. SnapFaaS poster (via search excerpt) — https://www.cs.princeton.edu/~yuetan/assets/snapfaas-poster.pdf
50. computingforgeeks, gVisor vs Kata Containers vs runc (updated 28 Nov 2026) — https://computingforgeeks.com/gvisor-vs-kata-containers-vs-runc/
51. Oracle Cloud Infrastructure blog, Firecracker on OCI VM vs BM (HTTP 403; via search excerpts) — https://blogs.oracle.com/cloud-infrastructure/firecracker-oci-vm-vs-bm
52. Moore & Zenla, "Goldilocks Isolation: High Performance VMs with Edera" (arXiv 2501.04580) — https://arxiv.org/pdf/2501.04580
53. Fly.io learn: Firecracker vs gVisor (via search excerpt) — https://fly.io/learn/firecracker-vs-gvisor/
54. Sliplane, "Fly Away from Fly.io" (via search excerpt) — https://dev.to/code42cate/fly-away-from-flyio-i6i
55. NVIDIA NeMo docs: OpenSandbox with Kata (from prior notes) — https://docs.nvidia.com/nemo-platform/documentation/kubernetes-deployment/setup/helm/opensandbox-kata
