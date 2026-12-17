# Summary: how OpenCode and Pi sandbox by default

Navigation aid for `raw-opencode-default-sandboxing--pi-default-sandboxing.md` in this folder. Not a substitute: take exact quotes and citations from the raw file.

Legend: 🟢 primary source · 🟡 corroborated secondary · 🟠 single source / unverified

## Per subtopic

* **OpenCode** 🟢 — No sandbox, stated explicitly in SECURITY.md; the permission system is "a UX feature". V2 default policy allows everything except `.env` reads (ask), including shell commands and paths outside the project. Confirmed in the source at v2.6.0. Recommended isolation: Docker container or VM.
* **Pi** 🟢 — No sandbox ("intentionally") and no permission system. *Project trust* controls only which project resources load at startup. Documented isolation: plain Docker, Docker Sandboxes, NVIDIA OpenShell, or the Gondolin micro-VM extension (tools only; not a credential boundary).

## Corrections / discrepancies flagged

* OpenCode's SECURITY.md says it prompts before commands and file writes; the V2 documentation and source allow both by default.
* OpenCode V1 defaults differ (`external_directory` asks) 🟠, search result only.
* A "hardened mode" sandbox for OpenCode 🟠, described in one blog article, was not found in the mainline file tree.
* Repositories moved: `sst/opencode` → `anomalyco/opencode`, `badlogic/pi-mono` → `earendil-works/pi`.

## What this means for the book (suggestion)

Add both agents to the table and list in `src/security.md` § How current agents sandbox by default as agents without any built-in sandbox, and point to § Sandbox tools for external isolation.
