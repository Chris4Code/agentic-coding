## Run input

**Triggering request:** User asked to add the latest Apple M5 and M6 workstations to the "AI-Workstations" section of `src/local-models.md`. Run via the `deep-book-research` skill because no existing note covered M5/M6-generation Apple hardware.

**Seed:** Explicit subtopic list derived from the request (no source URL, no chapter-file header extraction). The chapter's existing "Apple Metal" and "AI-Workstations" sections were passed to the research agent as context.

**Subtopics researched (hierarchical order):**
1. m5-chip-family-specs
2. m6-chip-family-status
3. mac-workstation-lineup-and-pricing
4. local-llm-inference-performance
5. comparison-to-dgx-spark-strix-halo-m3-ultra

**Prior art checked:** `notes/2026-08-29-1-local-models-local-inference-engines-and-hardware/` covers M4 Pro/Max, M3 Ultra, M2 Ultra bandwidth/capacity, the macOS GPU working-set cap, M3 Ultra 671B tok/s figures, and a single-source report of Apple pulling the 512 GB Mac Studio option. `notes/2026-08-29-2-local-models-local-models-quantization-moe/` covers the 64–128 GB unified-memory model tier. No note covered M5 or M6.
