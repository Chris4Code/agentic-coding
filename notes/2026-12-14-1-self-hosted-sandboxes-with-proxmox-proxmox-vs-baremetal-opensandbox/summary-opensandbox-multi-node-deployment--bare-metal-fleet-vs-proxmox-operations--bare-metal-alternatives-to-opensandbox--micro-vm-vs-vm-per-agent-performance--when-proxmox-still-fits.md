# Summary — Proxmox vs. a bare-metal micro-VM fleet (OpenSandbox and alternatives)

Full record: [`raw-opensandbox-multi-node-deployment--bare-metal-fleet-vs-proxmox-operations--bare-metal-alternatives-to-opensandbox--micro-vm-vs-vm-per-agent-performance--when-proxmox-still-fits.md`](./raw-opensandbox-multi-node-deployment--bare-metal-fleet-vs-proxmox-operations--bare-metal-alternatives-to-opensandbox--micro-vm-vs-vm-per-agent-performance--when-proxmox-still-fits.md). This summary is a navigation aid, not a substitute: take exact figures, quotes, versions and citation links from the raw file.

Research date 2026-12-14. Question: does Proxmox VE make sense at all for agent sandboxing, compared with OpenSandbox (or similar) on dedicated bare-metal nodes? Extends `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/` and `notes/2026-12-13-1-security-agent-sandbox-tools/`.

Legend: 🟢 primary-sourced · 🟡 corroborated-secondary · 🟠 single-source / self-reported · ⚪ could not be corroborated · 🔷 synthesis (researcher inference)

## 1. OpenSandbox multi-node deployment requirements

- 🟢 Architecture: FastAPI lifecycle server (SQLite/PostgreSQL only for snapshot/template catalog; live state in Docker containers or Kubernetes CRDs); backends Docker, Kubernetes, Fast Sandbox (Firecracker); `execd` inside each sandbox; egress as Docker netns container / K8s sidecar with `NET_ADMIN` / shared per-Fastlet process. K8s workload providers: own `batchsandbox` controller (default) or `kubernetes-sigs/agent-sandbox`.
- 🟢 Kubernetes install: K8s 1.22+, Helm 3; charts versioned in Git (no Helm repo); install order base CRDs → controller → optional fast-sandbox → ingress-gateway → server → optional node-agent; umbrella chart recommended.
- 🟢 **Multi-node requires Kubernetes.** Docker mode = "single-host development and testing". Multi-tenancy is Kubernetes-only (server refuses to start with tenants + Docker).
- 🟢 **Server HA limit:** `replicaCount: 1`; "General multi-replica Server HA is not yet supported" (2 only for snapshot coordination with PostgreSQL). Fast Sandbox FastPath is a single active replica.
- 🟢 Docker mode documents gVisor and Kata (Kata needs `/dev/kvm`). Native Firecracker (Fast Sandbox) is Kubernetes-only; Kata-Firecracker via RuntimeClass on K8s.
- 🟢 **gVisor sandboxes cannot use OpenSandbox's egress policy / Credential Vault** (rejected with 400, no nat table). Kata-QEMU/CLH: full syscalls, egress, pause/resume, GPU. Kata-Firecracker: "Limited" syscalls, no GPU.
- 🟢 Fast Sandbox node requirements: kernel ≥ 5.10, `/dev/kvm`, `/dev/net/tun`, cgroup v2, XFS `reflink=1` state root, homogeneous CPU models per pool (for memory pause/resume), disk/RAM headroom; benchmark hosts also use `ublk_drv` (OverlayBD).
- 🟢 Doc discrepancy: deployment doc says "bare-metal KVM nodes"; Firecracker doc allows "bare-metal nodes or nested-virtualization hosts".
- 🟢 Kata-Firecracker needs a per-node devmapper thin pool that kata-deploy cannot create.
- 🟢 HA semantics: node loss → micro-VMs on it go offline; paused checkpoints resume on surviving nodes; no live migration.
- 🟢 Maturity: 1.3.1 latest (14 Dec 2026), frequent RCs; ~18.4k stars; no named production users in repo; README admits signing/provenance gap. 🟠 Public launch early March 2026 (two news sources, slightly inconsistent dates).
- 🟠 Self-reported benchmark on 2× 192-vCPU / ~755 GiB bare-metal Alibaba nodes with warm OverlayBD pools: 1.3.0 65.8 ms P50 create at c=4; ~10 MiB Firecracker PSS per sandbox; 778–800 live micro-VMs per Fastlet; ≤1,023 per Fastlet bridge-port ceiling. 🔷 API-ack latency with warm pools, not cold boot.

## 2. Operational cost: bare-metal micro-VM fleet vs. Proxmox

- ⚪ No controlled comparison of operating either for agent sandboxes exists. The raw file has a component-by-component table (install, support window, patching, HA, backup, networking, egress, UI).
- 🟢 Support windows: Proxmox major ≈ 3 years; Kubernetes minors ≈ 1 year patch support (three minors maintained).
- 🟢 Proxmox HA needs ≥ 3 nodes for reliable quorum (QDevice for 2-node).
- 🟢 Cilium FQDN policies use an in-agent DNS proxy; Cilium + Kata has documented connectivity limitations (`socketLB.hostNamespaceOnly=true`). 🔷 An integration point a Proxmox VM-per-agent design does not have.
- 🟢 Fast Sandbox egress/Credential Vault run outside the guest ("invisible and immutable from inside the sandbox") — 🔷 the same property as the chapter's egress-proxy-VM design, but as a product feature.
- 🟢 RKE2: Kata via upstream kata-deploy; SUSE calls Kata "Technology Preview" (stated in GPU sections). 🟡 Talos: Kata is an official extension (QEMU only; Firecracker/CLH not bundled).
- 🟠 Practitioner/vendor views: Virtualization Howto (homelab, keeps Proxmox, Talos as VMs); PandaStack (vendor): "a VMM is not a platform" — choosing Firecracker means building scheduling, networking, snapshots, API yourself. 🔷 OpenSandbox/E2B *are* that platform layer, so the real comparison is Proxmox platform vs. OpenSandbox-on-Kubernetes platform.
- 🔷 Kubernetes nodes as Proxmox VMs + Kata/Fast Sandbox = chapter Option 3 again (nesting cost and attack surface). Proxmox VMs + gVisor avoids nesting but loses OpenSandbox egress/Credential Vault.

## 3. Bare-metal alternatives to OpenSandbox for multi-node fleets

- 🟢 **E2B (`e2b-dev/runtime`)**: code supports Nomad/Kubernetes/static node discovery, but the documented self-host product **Embed is "one machine, by design"**; multi-node via E2B enterprise/BYOC, "Private cloud" "in development". Firecracker, snapshot-restore create with lazy `userfaultfd` paging; Apache-2.0.
- 🟢 **kubernetes-sigs/agent-sandbox** v1.0.2: CRDs Sandbox/Template/Claim/WarmPool; delegates isolation to gVisor/Kata; 🔷 no egress/credential features of its own.
- 🟢 **Kata on Kubernetes** directly: multi-node via scheduler; no sandbox API, egress or vault of its own.
- 🟢 **Archived:** firecracker-containerd (10 Nov 2026), Weave Ignite (7 Dec 2023), Daytona OSS repo (3 Oct 2026; development moved private).
- 🟢 **Single-host only:** Flintlock (fleet via Brigade/CAPMVM, not checked), Matchlock (experimental), microsandbox (beta, embedded library).
- 🟢 **Coder** (AGPL-3.0): orchestration over any Terraform target, works on either side of the question.
- 🔷 **OpenSandbox is the only actively maintained, open-source, multi-node agent-sandbox platform with built-in egress and credential injection found.** The alternative is assembling Kubernetes + Kata + agent-sandbox + FQDN-capable CNI + proxy.

## 4. Performance and density

- 🟢 Firecracker spec (bare metal, minimal guest): ≤ 5 MiB VMM overhead, ≤ 125 ms InstanceStart → guest init, > 95 % compute performance (several throughput figures marked integration-test-pending in the spec). NSDI '20 via excerpts: up to 150 micro-VMs/s/host.
- 🟢 Firecracker snapshots: restoring the same snapshot more than once is called "insecure" without uniqueness handling; identical HW/SW configuration required; diff snapshots developer preview.
- 🟠 **New nested-in-Proxmox measurements** (corrects chapter's Option 3 Research Note for Kata/Firecracker):
  - kjj6198/agent-sandbox (Firecracker, Proxmox VM on i5-13400F, nesting): snapshot restore first command 29 ms nested vs. 20 ms bare metal; ~9 MiB per clone; says nothing about memory-heavy builds.
  - computingforgeeks (Proxmox VM, CPU type `host`, k3s, Kata 4.3.1 QEMU, Oct 2026): Kata cold start 4.60 s, pod Ready 4.76 s, ~180 MiB idle PSS; full VM *nested inside the Proxmox VM* 29.1 s to SSH, 717.5 MiB idle. Author: treat as ranking, not bare-metal values. 🔷 The full-VM figures are not Proxmox-native VM-per-agent figures.
- 🟠 Edera preprint (vendor, bare metal OVH): full container start Kata 1.9 s, Firecracker (firecracker-containerd) 2.4 s; kernel build markedly slower on Kata than Docker. 🔷 End-to-end micro-VM container start is seconds unless warm pools/snapshots are used.
- ⚪ Oracle blog (403, excerpts only): Firecracker in a VM vs. bare metal ≈ 3.5 % CPU gap, ~8 % memory bandwidth gap, ~1.8× random-I/O gap.
- 🟢 Proxmox KSM is on by default; helps VM-per-agent density but is a documented cross-VM side channel; per-VM opt-out `--allow-ksm 0`.
- ⚪ Still no controlled Proxmox-native VM-per-agent start/density benchmark.
- 🔷 **Without nesting, the decisive difference is density and start latency (churn), not per-agent compute speed**: both are single-level virtualization; the large penalties in the literature come from nesting.

## 5. Decision criteria

- ⚪ No neutral published decision guide. 🟠 PandaStack (vendor): Proxmox for homelabs, small private clouds, mixed-OS, GPU/USB/Windows; Firecracker for multi-tenant, high-churn, untrusted workloads (AI agent shells, CI, previews).
- 🔷 **Proxmox fits** when: hardware is shared with other workloads; agents need a full OS (systemd, Docker inside, GUI, Windows); agents are long-lived/interactive; scale is small; no Kubernetes skills (🟢 OpenSandbox multi-node needs K8s); GPU passthrough wanted (🟢 Kata-Firecracker has none); UI/backup/audit valued; agents are human-reviewed (micro-VM adds density, not a stronger boundary than a non-nested VM).
- 🔷 **Bare-metal micro-VM fleet wins** when: high churn; many concurrent sandboxes per host; SDK/API-driven harness; multi-tenant service (🟢 tenant→namespace mapping); unattended agents at scale needing VM isolation at container-like density.
- 🟢 Hybrid mechanics: removing a node from a Proxmox cluster — `pvecm delnode` after powering off, reinstall to rejoin; QDevice removed first; separating in place "not the recommended method"; quorum needs ≥ 3 nodes. 🔷 Mixed placement by agent type behind one egress/credential architecture; nested K8s-on-Proxmox for prototyping only.
- ⚪ No E2B/Modal/Fly.io engineering post on "why bare metal" was found.

## Corrections and updates flagged by the research

1. Chapter Option 3 Research Note: Kata (computingforgeeks) and a Firecracker tool (kjj6198) *have* now been reported running nested in a Proxmox VM. Matchlock, Docker Sandboxes, microsandbox, E2B Embed remain unreported.
2. OpenSandbox current version 1.3.1 (14 Dec 2026), not 1.3.0; 65.3 ms is the 1.3.0-rc.4 serial figure on large bare-metal nodes with warm pools (1.3.0 final: 65.8 ms P50 at c=4).
3. Security chapter's OpenSandbox runtime list should note: Firecracker and multi-node need Kubernetes; Docker mode is single-host; gVisor gets no egress/Credential Vault.
4. Local Models chapter "E2B self-hosting is documented": single host only.
5. Daytona OSS repo: archived 3 Oct 2026 (book says "maintenance-only").
6. firecracker-containerd archived 10 Nov 2026.
7. Kata-Firecracker via kata-deploy needs a per-node devmapper thin pool.
8. Kata "50–100 ms boot" = VM boot; measured pod/container start 1.9 s (bare metal) to 4.76 s (nested).

## What this means for the book (suggestion — for the author to confirm)

- Add a section to `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md`, e.g. **"Proxmox or a dedicated micro-VM fleet?"**, placed before "Choosing an option" (or before the Options): Proxmox VM-per-agent vs. OpenSandbox on bare-metal Kubernetes, with a comparison table (isolation, nesting, start latency, memory/density, guest flexibility, egress/credentials, HA, ops stack, maturity), the two lists of fit criteria, the hybrid patterns, and the warning against running the fleet's K8s nodes as nested Proxmox VMs in production. Research Notes for the self-reported benchmark figures and the missing neutral comparison.
- Extend the "Choosing an option" decision diagram with a first branch: "Dedicated hardware + high churn / platform use?" → bare-metal micro-VM fleet.
- Update the Option 3 Research Note (nested Kata/Firecracker reports now exist) and the intro's framing (the chapter assumes Proxmox is already present).
- Possibly, in a separate change: fix Security (OpenSandbox runtime/K8s/gVisor caveats, version) and Local Models (E2B single-host, Daytona archived) chapters, plus glossary entries.
