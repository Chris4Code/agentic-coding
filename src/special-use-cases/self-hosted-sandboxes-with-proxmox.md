# Self-Hosted Sandboxes with Proxmox

[Security § Sandbox tools](../security.md#sandbox-tools-eclipse-enclave-and-comparable-tools) and [Security § The isolation spectrum](../security.md#the-isolation-spectrum) describe the sandbox tools for coding agents and the isolation spectrum they sit on: in-process syscall restriction → shared-kernel container → user-space kernel (gVisor) → micro-VM per agent. Those sections assume a developer workstation, a Kubernetes cluster or a hosted service. Many teams and home labs, however, already run their on-premise compute on **Proxmox VE**, an open-source virtualization platform based on Debian that manages KVM/QEMU virtual machines and LXC containers through one web UI and REST API.

This chapter answers one question: **which sandbox setups work well on Proxmox and give good performance together with strong isolation?** The short answer is that Proxmox's own VM is already a strong sandbox, and that the popular micro-VM tools need *nested virtualization* inside a Proxmox VM — which costs performance on some workloads and, since July 2026, is a documented attack surface for the Proxmox host. The sections below explain the building blocks, the nested-virtualization trade-off, five setup options in order of recommendation, and how to build egress control and credential isolation with Proxmox's own firewall and SDN. If you do not run Proxmox yet and plan hardware only for agent sandboxes, read [Proxmox or a dedicated micro-VM fleet?](#proxmox-or-a-dedicated-micro-vm-fleet) first.

The threat model is the one from [Security § The threat model is exfiltration, not kernel escape](../security.md#the-threat-model-is-exfiltration-not-kernel-escape): for a human-reviewed agent, egress control and keeping credentials out of the sandbox matter more than the isolation level. The stronger isolation options become important when agents run unattended, especially against a local model without provider-side moderation.

## Proxmox VE building blocks

Proxmox VE offers two kinds of guests, and they give very different isolation:

* **KVM/QEMU virtual machine.** Each VM runs its own kernel. The boundary is the KVM hypervisor plus QEMU's device model. Proxmox's documentation names a QEMU VM as the place for application containers "for use cases demanding maximum isolation".
* **LXC container.** An LXC container shares the Proxmox host's kernel. In the default *unprivileged* mode, root inside the container is mapped to an unprivileged user on the host, so an escape is "a generic kernel security bug rather than an LXC issue"; the LXC team considers unprivileged containers "safe by design". *Privileged* containers are considered unsafe and are meant only for trusted environments.

The current release is **Proxmox VE 9.3** (25 November 2026; Linux kernel 7.0 by default, 7.3 optional, QEMU 11.1, LXC 7.0). Several recent features are relevant to agent sandboxes:

| Release | Feature | Relevance |
|---|---|---|
| 8.3 (Nov 2024) | Forward-direction and VNet firewall rules (nftables backend only) | Filter traffic between guests and towards the uplink at the bridge |
| 9.1 (Nov 2025) | `nested-virt` vCPU flag | Expose hardware virtualization to *one* VM without switching it to CPU type `host` |
| 9.1 (Nov 2025) | OCI images as LXC templates; OCI application containers (tech preview) | Run container images natively in LXC |
| 9.3 (Nov 2026) | nftables-based `proxmox-firewall` leaves tech preview (still opt-in) | Production-ready backend for forward/VNet rules |
| 9.3 (Nov 2026) | Dedicated VRF for SDN simple zones | Separates a sandbox network's routes from the host and other zones |
| 9.3 (Nov 2026) | Fixes for two malicious-OCI-image issues (PSA-2026-00094-1, PSA-2026-00046-1) | Importing an untrusted OCI image on the host was itself an attack path before 9.3 |

Proxmox has no native micro-VM type. In 2020 a Proxmox staff member answered a request for micro-VM support with "No plans, because we have LXC containers with much lower ressource usage", and the 2026 roadmap still lists none.

## The nested-virtualization question

Firecracker, Kata Containers, Docker Sandboxes, Matchlock, microsandbox and E2B all need access to `/dev/kvm`. Inside a Proxmox VM, `/dev/kvm` only exists if the VM can use the CPU's virtualization extensions (Intel VMX, AMD SVM) itself — this is **nested virtualization**: the Proxmox host (L0) runs the agent VM (L1), which runs the micro-VMs (L2).

```mermaid
flowchart TB
    subgraph L0["L0: Proxmox host (KVM)"]
        subgraph L1["L1: agent VM (CPU type host or nested-virt flag)"]
            subgraph L2a["L2: micro-VM"]
                A1["agent 1"]
            end
            subgraph L2b["L2: micro-VM"]
                A2["agent 2"]
            end
            T["Firecracker / Kata / sbx / Matchlock"]
        end
    end
    T --> L2a
    T --> L2b
```

### Enabling it

Two settings are needed:

1. **On the host,** the KVM module parameter `nested` must be on (`/sys/module/kvm_intel/parameters/nested` or `kvm_amd`). Linux has enabled it by default since kernel 4.20, so on a current Proxmox host it is usually already on. Otherwise set `options kvm-intel nested=Y` or `options kvm-amd nested=1` in `/etc/modprobe.d/` and reload the module.
2. **On the VM,** the virtual CPU must expose VMX/SVM. Proxmox's default vCPU types do not, which is why the Proxmox wiki says Proxmox "does not expose hardware-assisted virtualization extensions to its VMs" by default. The classic method is CPU type `host` (`qm set <vmid> --cpu host`), which passes *all* host CPU flags to the guest. Since 9.1, the narrower alternative is the `nested-virt` flag on a vCPU model that matches the host's CPU vendor and generation; it is not sufficient on a generic `x86-64-v*` type.

Proxmox's wiki states that VMs with nesting active "cannot be live-migrated". Without hardware support, nested guests fall back to emulation and become "really slow, nearly unusable (you can expect 10x slower or more)".

### Performance cost

Nested virtualization adds extra transitions between the guest hypervisor and the real one. How much that costs depends heavily on the workload:

* **CPU-bound work** loses little. The Turtles project (OSDI '10) measured common workloads "within 6-8%" of single-level virtualization, and the PVM paper (SOSP '23) calls the overhead for workloads without intensive memory access "negligible". Most system calls are handled without a VM exit.
* **Memory-management-heavy, concurrent work** can be much slower. The same PVM paper, which measured Kata-like secure containers running nested, found that frequent page-table updates and simultaneous memory accesses caused a slowdown "reaching up to two orders of magnitude".

Typical coding-agent work — compilers, package installs and test runners that fork many short-lived processes — is closer to the second case than the first.

Research Note: no current benchmark of memory-heavy or build workloads under nested virtualization on Proxmox was found. One experimental project measured only start-up: a restored Firecracker snapshot answered its first command in 29 ms inside a Proxmox VM and in 20 ms on bare metal ([kjj6198/agent-sandbox](https://github.com/kjj6198/agent-sandbox), single source). The figures above come from a 2010 paper, a 2023 paper measured in Alibaba's cloud, and older or Arm-specific vendor examples (see the raw research). The direction — small cost for CPU-bound work, large cost for memory-intensive concurrent work — is consistent across them; no single number should be taken as the overhead of a Proxmox setup. Measure on your own hardware before committing to a nested design.

### Security cost: Januscape and Zapscape

Nested virtualization forces KVM onto its *shadow MMU* code path, even on hosts with hardware-assisted paging. In 2026 two guest-to-host escapes were published in exactly that code path:

* **Januscape (CVE-2026-53359)**, disclosed on 6 July 2026: a use-after-free in KVM/x86's shadow MMU, present since 2010. It affects hosts "that accept untrusted guests and expose nested virtualization", and needs kernel privilege (root) in the L1 guest. Proxmox staff stated that "the only known mitigation at this time is disabling nested KVM" and shipped fixed kernels (`proxmox-kernel-6.8.12-33-pve`, `proxmox-kernel-7.0.14-4-pve`) on 7–8 July 2026.
* **Zapscape (CVE-2026-64561)**: a second use-after-free in the same shadow-MMU area, with the same precondition (root in an L1 guest that has nesting exposed).

An agent that runs as root inside a Proxmox VM with nesting exposed is precisely the attacker these bugs require. Turning on nesting so that the agent VM can run Firecracker or Kata therefore widens the attack surface of the **Proxmox host**, compared with a plain VM. Firecracker's own production guidance points the same way: it recommends disabling nesting on Firecracker hosts, calls running Firecracker inside a VM "a setup Firecracker is not well tested with", and recommends bare-metal hosts for production. gVisor's documentation also lists nested virtualization as "historically a cause of security issues".

Research Note: no fixed kernel version or Proxmox package for Zapscape was found at the time of writing; check the current Proxmox kernel changelog before enabling nesting for agent VMs. The conclusion that nesting widens the host's attack surface for agent workloads is an inference from the primary sources above (vulnerability write-ups, Proxmox staff posts, Firecracker documentation), not a statement any one of them makes about Proxmox agent sandboxes.

## Option 1: One Proxmox VM per agent

The simplest strong option uses no extra sandbox tool: every agent session gets its own Proxmox VM, cloned from a prepared template and destroyed (or rolled back) afterwards. The agent gets a full kernel boundary, and nesting stays off.

**Linked clones** make this practical. A linked clone shares the template's disk read-only and writes changes copy-on-write; Proxmox's documentation calls creating one "nearly instantaneous" and says it "initially consumes no additional space". Linked clones require storage with snapshot support: ZFS, LVM-thin, Ceph RBD, or qcow2 images on file storage. Thick LVM supports only full clones, which are "usually much slower".

A typical lifecycle:

1. Build a template VM once (for example with the Packer `proxmox-clone` builder), containing the agent CLI, toolchains and a cloud-init setup. Mark it as a template (`qm template`).
2. For each job, create a linked clone through the REST API, `qm clone`, or Terraform (the `bpg/proxmox` provider targets Proxmox VE 9.x). Use cloud-init to set the hostname, SSH key and job parameters.
3. Start the VM, run the agent, collect the result (Git push to an allowed remote, or copy out through the QEMU guest agent).
4. Destroy the clone, or roll back to a "clean" snapshot.

Custom cloud-init user-data lives in "snippets" storage, which in practice has to be uploaded over SSH rather than through the API; the `bpg` provider documents SSH access as needed for exactly this. Proxmox *hookscripts* can run actions at VM start and stop, for example to attach per-VM firewall state.

Existing open-source projects use this pattern. **AgentLab** runs unattended coding-agent jobs in VMs created from a template, rolls them back to a "clean" snapshot, delivers secrets only into a tmpfs, and maps its network modes `off`, `nat` and `allowlist` onto Proxmox firewall groups. A **Coder** workspace template for Proxmox VMs was merged into the Coder registry in August 2025. One published design goes further: an agent VM with **no network interface at all**, where the host talks to the guest only through the QEMU guest agent and an external relay makes every LLM call on the agent's behalf.

The costs are start-up time and memory. Each VM reserves its own guest RAM, and a full VM with firmware and cloud-init takes seconds to tens of seconds to become ready, compared with milliseconds for a micro-VM.

Research Note: start-up times for this option come only from single, informal sources: roughly 2–10 s to boot a standard Proxmox VM (pve-microvm FAQ), about 3 s to clone a template (a blog aside), and about 25 s from a full clone to a ready guest agent on a mini-PC (one write-up). No controlled benchmark was found. AgentLab describes itself as "production-ready", but at the time of research it had no releases and very low adoption; treat it as an early-stage reference design.

## Option 2: gVisor inside the agent VM

gVisor adds a second boundary *inside* the agent VM without needing nested virtualization. Its default platform, **systrap**, intercepts system calls with seccomp's `SECCOMP_RET_TRAP` and is, according to gVisor's documentation, "a better choice when running inside a VM, or on a machine without virtualization support". The alternative KVM platform "runs poorly with nested virtualization", and the old ptrace platform is no longer supported. Systrap was developed and benchmarked inside a cloud VM.

In this setup, the agent VM runs Docker or containerd with `runsc` as the container runtime. This fits two situations:

* **Defense in depth:** the VM protects the Proxmox host, and gVisor protects the VM's kernel from the agent's code.
* **Density:** one larger VM hosts many short-lived agent sandboxes that start like containers, instead of one VM per agent.

The performance profile is the one described in [Security § The isolation spectrum](../security.md#the-isolation-spectrum): no cost for CPU-bound work and raw memory access, a small and mostly fixed memory overhead per sandbox, but slower system-call-heavy work and small-file operations.

Research Note: no 2025–2026 benchmark of gVisor systrap inside a KVM guest compared with bare metal was found. Whether container-based sandbox tools such as Sandcat or agent-sandbox work unchanged with `runsc` as the runtime (for example, Sandcat's WireGuard routing) has not been verified.

## Option 3: Micro-VM sandbox tools inside a Proxmox VM

All micro-VM sandbox tools from [Security § Sandbox tools](../security.md#sandbox-tools-eclipse-enclave-and-comparable-tools) can, by their documented requirements, run inside a Proxmox VM once nesting is enabled for that VM:

| Tool | Documented requirement | Notes for Proxmox |
|---|---|---|
| **Firecracker** | KVM; read/write `/dev/kvm` | Nested use "not well tested"; bare metal recommended for production |
| **Matchlock** | "Linux with KVM support" | Firecracker-based; marked "Experimental"; transparent proxy via nftables DNAT on ports 80/443; placeholder secrets |
| **Kata Containers** (also via OpenSandbox) | "requires nested virtualization or bare metal" | Vendor guides for OpenSandbox with Kata require `/dev/kvm` and nesting if the node is a VM |
| **Docker Sandboxes** (`sbx`) on Linux | Ubuntu 24.04+, KVM, user in `kvm` group; nested virtualization "inside a virtual machine" | Debian, the usual Proxmox guest, is not a listed host OS |
| **microsandbox** (libkrun) | Linux with KVM | Beta |
| **E2B Embed** | Linux with KVM — "bare metal, or a VM created with nested virtualization enabled"; Ubuntu 24.04 recommended; 12 GiB RAM recommended | Single-host package of E2B's Firecracker stack; reserves each sandbox's full guest memory in hugepages (8 `base` sandboxes by default) |

E2B's self-hosting story changed recently: the `e2b-dev/infra` repository now redirects to `e2b-dev/runtime`, and the new **E2B Embed** package runs the complete stack on one Linux host via Docker Compose. A Proxmox VM with nesting, Ubuntu 24.04 and enough RAM meets its documented requirements.

What these tools add over Option 1 is faster start-up (milliseconds for the Firecracker- and libkrun-based tools, seconds for a Kata pod), small per-sandbox overhead and, for Matchlock, E2B and OpenSandbox, built-in egress policies and credential injection. What they cost is the nested-virtualization overhead and attack surface described above. If you choose this option:

* Use a **dedicated** Proxmox node or at least a dedicated VM for agents, and enable nesting only for that VM, preferably with the `nested-virt` flag instead of CPU type `host`.
* Run a Proxmox kernel that contains the Januscape fix (July 2026 or later), and track Zapscape.
* Expect slower builds and test runs than the bare-metal figures suggest, and accept that the VM cannot be live-migrated.

Research Note: two single-source reports show micro-VMs running inside a Proxmox VM. One benchmark ran Kata 4.3.1 with QEMU on k3s: a pod took 4.76 s to become ready and used about 180 MiB when idle; its author advises treating the figures "as a ranking, not bare-metal values" ([computingforgeeks](https://computingforgeeks.com/gvisor-vs-kata-containers-vs-runc/)). The experimental Firecracker project [kjj6198/agent-sandbox](https://github.com/kjj6198/agent-sandbox) was also measured in a Proxmox VM. No such report was found for Matchlock, Docker Sandboxes, microsandbox, E2B Embed or OpenSandbox; they should work according to their documented requirements. Kata's own CI has historically run on nested VMs in the cloud, and Firecracker and Cloud Hypervisor have been run as nested hypervisors by public playground and cloud providers, which supports the general feasibility.

## Option 4: Micro-VMs next to Proxmox on the host

Running a micro-VM tool directly on the Proxmox host (or on a separate bare-metal node) avoids nesting entirely and follows Firecracker's bare-metal recommendation. For several dedicated nodes, see [Proxmox or a dedicated micro-VM fleet?](#proxmox-or-a-dedicated-micro-vm-fleet). On the Proxmox host itself, two community projects do this:

* **pve-microvm** patches Proxmox's `qemu-server` so that `machine: microvm` uses QEMU's minimal *microvm* machine type. These micro-VMs appear in the Proxmox web UI and work with Proxmox storage, firewall, `qm`, `vzdump` and snapshots, and they can boot Firecracker root filesystem images. The author built it for agent sandboxes. The project calls itself "highly experimental" and answers "Can I use this in production?" with "Not yet". Every `qemu-server` upgrade can break the patch.
* **firecracker-farm** installs Firecracker and its jailer on a KVM host and attaches micro-VMs to a Proxmox bridge. Proxmox has "no awareness of Firecracker processes", and its network isolation features are listed as planned, not implemented.

The trade-off: micro-VMs started outside Proxmox's management are invisible to its UI, firewall, backup and HA, share resources with Proxmox guests without accounting, and add software to the hypervisor host that Proxmox upgrades are not tested against. pve-microvm keeps the Proxmox integration but modifies Proxmox internals. Neither route is supported by Proxmox.

Research Note: both projects are single-source (each project's own documentation). pve-microvm's author claims "sub-300ms boot to a fully networked guest" in a blog post, while the project's own FAQ reports roughly 4–15 s to a DHCP-ready guest on a low-end Intel Atom host; the fast figure appears to refer to repeat boots on faster hardware and is unverified.

## Option 5: LXC containers

An unprivileged LXC container per agent is the lightest option on Proxmox and starts fastest, but the Proxmox host kernel is the only isolation boundary. That places it at the "shared-kernel container" rung of the isolation spectrum — like Docker on a workstation, but with the *hypervisor's* kernel at stake.

Running container-based sandbox tools inside LXC brings additional problems:

* **Docker in LXC is officially discouraged.** Proxmox's documentation recommends nesting application containers in a QEMU VM for maximum isolation, and a Proxmox staff member confirmed in June 2026 that the recommendation against Docker in LXC "still applies". Docker needs the `keyctl` and `nesting` features; `nesting` "will expose procfs and sysfs contents of the host to the guest".
* **Upgrades break it.** Docker in LXC was a known issue in Proxmox VE 9.0 (bug #6538) and needed a fix in 9.1 (#7006).
* **bubblewrap** — the basis of Claude Code's built-in sandbox and of Anthropic's `srt` — needs unprivileged user namespaces. Inside a Proxmox LXC this works only with `nesting` enabled and a Proxmox build that includes the July 2025 fix #6573, which allows user-namespace creation in nesting containers.
* **Passing `/dev/kvm` into LXC** to run micro-VMs from a container is possible through `pct`'s device passthrough, but older reports needed privileged containers, and a Proxmox staff member's comment was "I personally would not do it". The micro-VMs then run on the host's KVM without nesting, but they are managed from a shared-kernel container that has direct access to the host's KVM interface.

One project, **AI-sandbox**, provides single-use LXC sandboxes for coding agents on Proxmox with host-side firewall policies (`lan-block`, `strict`). It copies the real credentials into the container on each rebuild, so it does not follow the "credentials stay outside" pattern.

Use LXC only for **human-reviewed** agents, where the main risk is exfiltration and a container plus egress allow-list is enough (see [Security § The isolation spectrum](../security.md#the-isolation-spectrum)), not for unattended agents running untrusted code.

Research Note: no report was found of Firecracker, Kata, Matchlock or Docker Sandboxes running inside a Proxmox LXC, or of Claude Code's bubblewrap sandbox inside a Proxmox LXC. The `/dev/kvm` passthrough reports date from 2019–2022 and use cgroup v1 syntax, which no longer applies to Proxmox VE 9 (cgroup v2 only).

## Egress control and credentials on Proxmox

Whichever option you choose, the controls that matter most for agents — default-deny egress and credentials kept outside the sandbox — can be enforced by Proxmox itself, *outside* the agent's VM or container. Rules on the Proxmox host's bridge cannot be changed by root inside the guest.

### Proxmox firewall

The Proxmox firewall is "completely disabled by default" and must be enabled at the datacenter level. Per VM, it supports an outbound policy (`policy_out: DROP`), IP sets and aliases as sources and destinations, and IP/MAC filters against address spoofing. Rules for **forwarded traffic** — between guests, and on a whole SDN VNet — only work with the nftables-based `proxmox-firewall`, which left tech preview in 9.3 but is still opt-in; the default iptables backend ignores forward rules. With the nftables backend, REJECT is not possible for guest traffic (packets are dropped instead), and running guests must be restarted after switching backends.

For agent VMs, set the outbound policy to DROP explicitly rather than relying on a default.

### SDN

Proxmox SDN can give agents their own network:

* A **simple zone** creates an isolated bridge that is not attached to a physical interface; with **SNAT** on its subnet, traffic leaves through the host's uplink address.
* **Isolate Ports** prevents guests on the same VNet from talking to each other; only the bridge (gateway) is reachable. Port isolation is local to each node, so use the VNet firewall across nodes.
* Since 9.3, a simple zone can use a **dedicated VRF**, giving it a routing table separate from the host and from other zones.

Two pitfalls are documented: separate simple zones can reach each other through the host unless host-level forward rules block it, and a default-DROP firewall blocks the zone's DHCP and DNS unless traffic to the gateway is explicitly allowed. A community project also warns that block lists for private ranges do not cover **public IPv6**; deny your delegated IPv6 prefix explicitly or disable IPv6 on the agent network.

### An egress proxy VM as the only way out

Proxmox has no feature for injecting secrets. Combining the building blocks above gives the [placeholder-secret pattern](../security.md#sandbox-tools-eclipse-enclave-and-comparable-tools) at the network level:

```mermaid
flowchart LR
    subgraph Z["SDN simple zone 'agents' (no SNAT, Isolate Ports)"]
        A1["Agent VM 1<br/>placeholder secrets"]
        A2["Agent VM 2<br/>placeholder secrets"]
    end
    subgraph P["Egress proxy VM (two NICs)"]
        PX["Allow-list by SNI / CONNECT host<br/>+ credential injection<br/>(real secrets live here)"]
    end
    A1 -->|"only allowed destination:<br/>proxy IP:port"| PX
    A2 --> PX
    A1 -.->|"blocked: VNet forward rule DROP"| I["Internet / LAN"]
    PX -->|"allowed hosts only"| I
```

1. Put the agent VMs on an isolated VNet **without** SNAT and with Isolate Ports.
2. In the VNet firewall (nftables backend), drop all forwarded traffic except traffic to the proxy VM's IP and port, plus DHCP/DNS to the gateway if used.
3. Give the proxy VM a second NIC on the uplink. It enforces the domain allow-list and inserts real credentials into requests to approved hosts, so the agent VMs only ever hold placeholders.

The proxy role can be filled by the egress components of the existing sandbox tools — for example the host-side proxies of Matchlock or Sandcat, E2B's per-sandbox egress firewall, or OpenSandbox's Credential Vault — or by a general-purpose proxy such as mitmproxy. Two other credential patterns exist on Proxmox: the zero-NIC design from Option 1, where a relay outside the VM makes every API call, and short-lived per-VM credentials minted by the orchestrator (AgentLab mints single-use Tailscale keys per VM).

The limits from [Security § Where the container does not help](../security.md#where-the-container-does-not-help) still apply: allow-listed hosts remain an exfiltration channel, and the agent can still *use* an injected credential against its approved host.

Research Note: no published design of a Proxmox egress-proxy VM as the only route out of an agent network was found. Each building block (simple zone, SNAT, Isolate Ports, VNet forward rules, dedicated VRF) is documented by Proxmox, but the combination described here is a synthesis and has not been reported as tested. The default values of the per-VM `policy_in`/`policy_out` settings could not be verified from the Proxmox documentation, which is why setting them explicitly is recommended above.

## Proxmox or a dedicated micro-VM fleet?

The options above assume that Proxmox is already in place. If you buy or free up hardware only for agent sandboxes, there is an alternative: run a sandbox platform directly on several bare-metal machines, without Proxmox. Micro-VMs then use the host's `/dev/kvm` directly, so the nested-virtualization cost and attack surface disappear.

**OpenSandbox** is the main open-source candidate. It was the only actively maintained open-source platform found that runs agent sandboxes across several machines *and* has egress control and credential injection built in. The other tools each lack one part:

* **E2B Embed** is "one machine, by design" ([E2B Embed](https://github.com/e2b-dev/runtime/blob/main/embed/README.md)). Larger E2B installations go through its commercial offers.
* **Matchlock** and **microsandbox** describe only single-host use.
* **Kata Containers** and the Kubernetes project [`agent-sandbox`](https://github.com/kubernetes-sigs/agent-sandbox) run on many nodes, but you add egress policy and credential injection yourself.

### What OpenSandbox requires

* **Kubernetes for more than one machine.** The documentation describes Docker mode as "single-host development and testing" ([architecture](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md)). Multi-tenancy and the native Firecracker backend, called *Fast Sandbox*, also need Kubernetes.
* **Prepared nodes.** Fast Sandbox needs Linux 5.10 or later, `/dev/kvm`, cgroup v2 and an XFS file system with reflink support. Pausing and resuming with full memory also needs identical CPU models within a pool ([node requirements](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/firecracker.md)).
* **The right runtime.** Sandboxes that use gVisor cannot use OpenSandbox's egress policy or Credential Vault ([runtime matrix](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md)). Because egress control is the most important control in this book's threat model, use Kata or Fast Sandbox instead.
* **Tolerance for a young project.** OpenSandbox was published in March 2026 and releases often. Its server runs as a single replica: "General multi-replica Server HA is not yet supported" ([deployment](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/deployment/index.md)). The README also states a "signing and provenance gap" in current releases.

### Comparison

| | Proxmox, one VM per agent | OpenSandbox on bare-metal Kubernetes |
|---|---|---|
| **Isolation boundary** | Own kernel; KVM + full QEMU device model | Own kernel; KVM + Firecracker (minimal device model), or Kata |
| **Nested virtualization** | No | No |
| **Start-up** | Seconds to tens of seconds | About 65 ms with pre-warmed pools (Fast Sandbox, self-reported); seconds for a Kata pod |
| **Memory overhead per sandbox** | A full guest OS in reserved RAM | About 10 MiB (Fast Sandbox, self-reported); about 180 MiB (Kata with QEMU, measured nested) |
| **Guest systems** | Any OS, including Windows and desktops; GPU passthrough | Linux; GPU passthrough with Kata on QEMU, not with Kata on Firecracker |
| **Egress and credentials** | Built from firewall, SDN and a proxy VM | Built in: egress policy per sandbox, Credential Vault |
| **Interface for the agent harness** | VM-level REST API | Sandbox SDKs: create, execute, pause, snapshot |
| **Node failure** | Cluster with built-in HA (three or more nodes) | Running micro-VMs on the node go offline; paused checkpoints resume on other nodes |
| **Software to operate** | One product; about 3 years of support per major version | Kubernetes (about 1 year of patches per minor version), network plugin, VM runtime, OpenSandbox |

The isolation boundary is of the same kind on both sides: a separate kernel behind KVM. Firecracker's smaller device model reduces the attack surface, but moving from a Proxmox VM to a micro-VM does not add a new boundary. Both designs also use only one level of virtualization, so there is no reason to expect a large difference in build or test speed for a single agent. What differs is **start-up time, density and operational effort**.

Density on Proxmox can be improved with **Kernel Samepage Merging (KSM)**, which is on by default and merges identical memory pages across VMs. Proxmox warns that KSM "can expose VMs to side-channel attacks" ([Proxmox wiki](https://pve.proxmox.com/wiki/Kernel_Samepage_Merging_(KSM))). For VMs that run unattended agents, consider switching it off with `qm set <vmid> --allow-ksm 0`.

Research Note: the OpenSandbox figures are the project's own ([benchmark](https://github.com/opensandbox-group/OpenSandbox/blob/main/benchmark/README.md)). They were measured on two bare-metal servers with 192 vCPUs and about 755 GiB RAM each, with pre-warmed storage pools; about 2,000 sandboxes ran at the same time across both. The 65 ms is the time until the API confirms the creation, so it cannot be compared directly with the time until a Proxmox VM is ready. No benchmark was found that runs the same agent workload on both designs, and no neutral comparison of their operational effort. The statements on build speed and operational effort are inferences from the documentation of the components.

### When each one fits

**Stay with Proxmox** (Option 1, optionally with Option 2) if one or more of these apply:

* The hardware also runs other workloads.
* Agents need a complete operating system, a desktop, Windows or a passed-through GPU.
* Agents run for hours or days, or people log in to their environments. Start-up time is then irrelevant, and snapshots and backups matter more.
* Only a handful of agents run at the same time.
* Nobody on the team operates Kubernetes. Learning it only to sandbox a few agents is out of proportion.

**Build a dedicated micro-VM fleet** if the sandboxes are a platform of their own:

* Many short-lived sandboxes are created, for example one per task, test run or evaluation.
* Hundreds of sandboxes run at the same time.
* An agent harness creates and controls sandboxes through an SDK.
* Several teams or customers share the installation.

### Combining both

* **Split by machine.** Keep long-lived and full-OS agents on Proxmox, and dedicate separate machines to short-lived sandboxes. To convert a Proxmox node, remove it from the cluster with `pvecm delnode` and reinstall it; Proxmox does not recommend separating a node without reinstalling. Reliable quorum needs at least three nodes, so a three-node cluster that gives one up needs an external vote (QDevice) ([Proxmox cluster manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)).
* **Kubernetes nodes as Proxmox VMs.** With Kata or Fast Sandbox, this is Option 3 again, with the same nested-virtualization cost and attack surface. It is useful for trying out OpenSandbox before buying hardware, but not recommended for production.

## Choosing an option

| Option on Proxmox | Isolation boundary | Nested virtualization | Start-up | Main caveats |
|---|---|---|---|---|
| **1. VM per agent** (linked clone) | Own kernel, KVM + full QEMU device model | No | Clone near-instant; seconds to tens of seconds to ready | Most RAM per agent; slowest start; best Proxmox integration |
| **2. gVisor inside a VM** | User-space kernel inside a VM | No | Container-like | Syscall-heavy and small-file I/O slower |
| **3. Micro-VM tool inside a VM** | Micro-VM inside a VM | **Yes** | Milliseconds (Firecracker snapshot) to seconds (Kata pod) | Memory-heavy work can slow down sharply; host exposed to nested-KVM bugs; no live migration; few reports on Proxmox |
| **4. Micro-VMs beside Proxmox** | Micro-VM on bare-metal KVM | No | Milliseconds to seconds | Outside Proxmox management or patches Proxmox internals; experimental |
| **5. LXC per agent** | Shared host kernel | No | Fastest | Hypervisor kernel is the boundary; Docker in LXC discouraged and breaks on upgrades |

```mermaid
flowchart TD
    H{"Hardware only for sandboxes,<br/>many short-lived or SDK-driven,<br/>and Kubernetes skills?"} -->|yes| K["Dedicated micro-VM fleet:<br/>OpenSandbox on bare-metal<br/>Kubernetes, no Proxmox"]
    H -->|no| S
    K --> EK["Always: default-deny egress policy<br/>+ Credential Vault"]
    S{"Does a human review<br/>every agent action?"} -->|yes| L["Option 5: LXC or Option 1<br/>+ egress allow-list"]
    S -->|"no (unattended)"| N{"Need many short-lived<br/>sandboxes per host?"}
    N -->|no| V["Option 1: VM per agent<br/>(linked clone, no nesting)"]
    N -->|yes| D{"Accept nested-virt<br/>overhead and attack surface?"}
    D -->|no| G["Option 2: gVisor (systrap)<br/>inside an agent VM"]
    D -->|"yes, on a dedicated<br/>patched node"| M["Option 3: micro-VM tool<br/>inside a VM"]
    D -->|"no, but need micro-VMs"| B["Option 4: micro-VMs on bare metal<br/>beside Proxmox"]
    V & G & M & B & L --> E["Always: default-deny egress via<br/>Proxmox firewall/SDN + proxy VM<br/>holding the credentials"]
```

For most Proxmox setups running unattended agents, the recommended default is **Option 1**: one VM per agent, linked-cloned from a template, with nesting off, the nftables firewall dropping all outbound traffic except to an egress proxy VM, and credentials held only by that proxy. It gives a full kernel boundary, uses only supported Proxmox features, and avoids the nested-virtualization attack surface. Add **Option 2** inside the VM when you need more sandboxes per VM or a second boundary. Choose **Option 3** only when micro-VM start-up and density matter more than the nested-virtualization risk, and then only on a dedicated, patched node.
