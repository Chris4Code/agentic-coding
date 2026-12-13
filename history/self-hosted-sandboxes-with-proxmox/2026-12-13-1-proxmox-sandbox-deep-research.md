# 2026-12-13 — run 1 — proxmox-sandbox-deep-research

Live log, written during the run.

## Triggering request

> Which local (on premise) agent sandbox tools play well together with proxmox and provide good performance plus strong isolation?

followed (after an initial answer drawing on the existing sandbox notes plus general knowledge, with Proxmox specifics explicitly flagged as unbacked by notes) by:

> Yes, please do a deep-book-research but the "Self-hosting on Proxmox" should go into the special-use-cases folder as a new chapter `sel-hosted-sandboxes-with-proxmox.md`.

The filename was interpreted as a typo for `self-hosted-sandboxes-with-proxmox.md`.

## Scope targeted

New chapter `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md` (does not exist yet — this is the seeding pass), to be linked from `src/special-use-cases/README.md`, `src/README.md` and `src/SUMMARY.md`.

## Seeded from

* Explicit subtopics derived from the preceding conversation answer (no source URL, no existing chapter file).
* Prior notes consulted as context (no prior note mentions Proxmox):
  * `notes/2026-12-13-1-security-agent-sandbox-tools/` (Eclipse Enclave, Docker Sandboxes, Anthropic sandbox-runtime, VirtusLab Sandcat, agent-sandbox, Matchlock, OpenSandbox)
  * `notes/2026-08-30-1-local-models-agent-sandbox-landscape-research/` (E2B, Daytona, Modal, isolation technology spectrum: gVisor, Kata, Firecracker, Cloud Hypervisor, libkrun/microsandbox)
* Chapters consulted: `src/security.md` § Workspace Containers, `src/local-models.md` § Agent sandboxing.

## Subtopics carried into research

1. Proxmox VE building blocks for agent sandboxes (KVM/QEMU VMs vs LXC containers)
2. Nested virtualization in Proxmox VMs (enabling it, CPU type, performance overhead, security implications)
3. Micro-VM sandbox tools inside a Proxmox VM (Firecracker/Matchlock, Kata/OpenSandbox, Docker Sandboxes, microsandbox/libkrun, E2B self-hosting)
4. gVisor without nested virtualization (platforms systrap/KVM inside a VM)
5. LXC caveats (Docker/bubblewrap in unprivileged LXC, nesting, /dev/kvm passthrough, Proxmox guidance)
6. Plain Proxmox VM per agent (templates, linked clones, cloud-init, API/Terraform automation, clone/boot times)
7. Egress control and credential isolation on Proxmox (Proxmox firewall, SDN/VNets, egress proxy patterns)
8. Performance and isolation comparison of the options; recommendation

## Output locations

* Research record: `notes/2026-12-13-1-self-hosted-sandboxes-with-proxmox-proxmox-sandbox-deep-research/` (raw + summary pair).
* Chapter: `src/special-use-cases/self-hosted-sandboxes-with-proxmox.md` (new, drafted in the same session at the user's request), plus `src/special-use-cases/README.md`, `src/README.md`, `src/SUMMARY.md`, `src/glossary.md` updates.
