# Summary — Apple M5/M6-generation Macs as local-LLM AI workstations

Raw export: [raw-m5-chip-family-specs--m6-chip-family-status--mac-workstation-lineup-and-pricing--local-llm-inference-performance--comparison-to-dgx-spark-strix-halo-m3-ultra.md](raw-m5-chip-family-specs--m6-chip-family-status--mac-workstation-lineup-and-pricing--local-llm-inference-performance--comparison-to-dgx-spark-strix-halo-m3-ultra.md)

This summary is a navigation aid, not a substitute. Pull exact figures, quotes, benchmark configurations and citation links from the raw file.

Legend: 🟢 primary · 🟡 corroborated secondary · 🟠 single source · 🔴 rumor / unconfirmed report

## Status at 2026-12-02 (one line)

The M5 family is complete (M5, M5 Pro, M5 Max, M5 Ultra). M6 exists only as a base chip. There is no M6 Pro, Max or Ultra. The Mac Pro was discontinued. The 512 GB Mac Studio is back with the M5 Ultra.

## m5-chip-family-specs

- 🟢 **M5** (2025-10-15): 3 nm (3rd gen), 10-core GPU with a Neural Accelerator per core, 153 GB/s (+28% vs. M4's 120). MacBook Air M5 followed 2026-03-03.
- 🟢 **M5 Pro / M5 Max** (2026-03-03): "Fusion Architecture" (two 3 nm dies per SoC), up to 18-core CPU.
  - M5 Pro: up to 64 GB, 307 GB/s.
  - M5 Max: up to 128 GB, 614 GB/s.
  - Binning matters: the 32-core-GPU M5 Max has only 460 GB/s and 36 GB. 48/64/128 GB need the 40-core GPU.
- 🟢 **M5 Ultra** (2026-08-25, ships 2026-09-22): up to 36-core CPU, 80-core GPU, 1.2 TB/s ("50% more than M3 Ultra" at 819 GB/s). Memory options 96/256/512 GB; 512 GB needs the top 36C/80C bin. About 300 W peak during LLM inference, vs. about 200 W for M3 Ultra.
  - 🟡 Quad-die (two M5 Max joined by UltraFusion), per MacRumors only.
  - ⚠️ The AI-compute claim vs. M3 Ultra conflicts: 4.3x on Apple's page, 4.5x per MacRumors.
- 🟢 **Neural Accelerators:**
  - MLX uses them through Metal 4 TensorOps and needs macOS 26.2 or later.
  - llama.cpp enables its Metal 4 tensor path only on M5 and later (PR #16634).
  - Apple says it explicitly: prefill is compute-bound (the accelerators help), decode is bandwidth-bound (they don't).
- Apple does not state the memory type for M5 Pro/Max/Ultra.

## m6-chip-family-status

- 🟢 **M6 base chip ships** in the Mac mini (2026-08-25), the 14-inch MacBook Pro and the iMac (2026-10-27). Specs: 12-core CPU, 12-core GPU with accelerators, up to 32 GB, 170 GB/s. The 16 GB configuration runs at 153 GB/s.
- 🟡 **TSMC 2 nm** comes from several outlets; Apple does not state the node.
- 🔴 **M6 Pro/Max reportedly cancelled** (Bloomberg/Gurman, 2026-06-25, relayed by TechTimes). The same report puts M7 in 2027 and M7 Ultra in 2028. Not confirmed by Apple.
- **M6 Ultra:** no announcement and no credible report.
- The OLED MacBook Pro ("PROLED XDR", 2026-10-28) shipped with **M5 Pro/Max**, not M6. That supersedes the earlier rumor.

## mac-workstation-lineup-and-pricing

- 🟡 **Prices:** Apple raised Mac prices across the line on 2026-06-25, citing the memory shortage. M5 Max memory upgrades reportedly doubled.
- 🟢 **Mac Studio:**
  - M5 Max from $2,499 (36 GB / 460 GB/s).
  - M5 Ultra from $5,499 (30C/64C, 96 GB). The 36C/80C bin starts at $6,799.
  - 🟡 512 GB = **$22,299** (+$15,500), orderable since 2026-10-28. Guru3D's conflicting $24,618 is not trusted.
- 🟡 **512 GB history** (resolves the earlier weak tech.yahoo claim):
  - The M3 Ultra 512 GB option ($9,499) was pulled 2026-03-04/06.
  - 256 GB was also gone by May 2026.
  - 512 GB returned with the M5 Ultra.
- 🟢 **Mac mini:** M6 from $899 (up to 32 GB); M5 Pro from $1,699 (up to 64 GB). There is no Max-chip Mac mini.
- 🟢 **MacBook Pro:**
  - 14-inch M6 from $1,999.
  - Mini-LED M5 Pro/Max launch prices: $2,199 / $2,699 / $3,599 / $3,899.
  - PROLED: 14" M5 Pro $2,899, 14" M5 Max $4,499, 16" M5 Pro $3,399, 16" M5 Max $4,799.
  - Maximum memory is 128 GB on all of them.
  - Post-June per-model mini-LED prices were not verified.
- 🟢 **iMac M6:** from $1,499, 32 GB max. Not relevant as an LLM workstation.
- 🟡 **Mac Pro:** discontinued 2026-03-26, with no M5/M6 successor.

## local-llm-inference-performance

- 🟢 **Apple (vendor-run): M5 vs. M4, MLX.** TTFT 3.3–4.1x faster, decode 1.19–1.27x faster. Models: Qwen3 1.7B–14B, gpt-oss-20b, Qwen3-30B-A3B. There are no absolute tok/s values in the text.
- 🟢 **Apple (vendor-run): M5 Ultra vs. M3 Ultra, MLX.**
  - Decode about 1.6x faster: Qwen 3.8 27B BF16 19.69 vs. 12.46 tok/s; Mistral Medium 3.5 128B FP8 7.70 vs. 4.95.
  - TTFT up to 4.6x faster.
- 🟡 **MacStories (oMLX):**
  - M5 Ultra prefill 2.3–2.7x faster than M3 Ultra; decode about 1.5x faster.
  - 27B dense, 6K prompt (prefill / decode, tok/s): RTX 5090 3,031 / 59; M5 Ultra 1,701 / 48; M3 Ultra 414 / 31.
  - The 256 GB M5 Ultra ran out of memory at a 258K prompt on GLM-5.3-Flash.
- 🟠 **llama.cpp on M5 Max 128 GB, gpt-oss-120b MXFP4:** pp2048 877 → 1,833 t/s when the tensor API is enabled; tg about 105 t/s.
- 🟠 **llama.cpp issue #30287 (Oct 2026):** stock llama.cpp reaches only about 60% of oMLX prefill on M5 Max.
- 🟠 **LM Studio runtime 2.21** failed to enable the tensor API at all.
- Not used: SEO aggregator tok/s tables. No Kimi-class or exo results were found for M5.

## comparison-to-dgx-spark-strix-halo-m3-ultra

- **Capacity and bandwidth** (🟢 vendor figures): see the table in the raw file.
- 🟡 **Competitor prices:**
  - DGX Spark 128 GB now about $6,950 (Oct 2026, OEM variance); new 64 GB Spark $4,999.
  - Framework Strix Halo 128 GB $3,449.
  - New Ryzen AI Max+ PRO 495: 192 GB / 273 GB/s, $6,799.
- 🟠 **gpt-oss-120b, llama.cpp** (prefill pp / decode tg, t/s): Spark 1,956 / 60.6; Strix Halo 1,000 / 47.5; M5 Max 1,833 / about 105.
  - The M5 Max roughly matches the Spark on prefill and decodes 1.7–2.2x faster, consistent with its bandwidth.
  - Not a controlled test: different builds.
- 🟡 **Prefill gap:** the traditional Mac prefill weakness is largely narrowed by the Neural Accelerators. Apple, MacStories and the llama.cpp issues agree on the direction. This only holds if the engine uses Metal 4 TensorOps.
- 🟢 **Clustering:**
  - RDMA over Thunderbolt 5 (macOS 26.2 or later) plus the MLX `jaccl` backend (MLX 0.30.1 or later). Not M5-specific.
  - Four M5 Ultras in tensor parallel decode an 816B MoE at 36.73 tok/s.
  - Pipeline parallelism adds capacity, not speed.
  - Behavior with more than four nodes is unverified.

## Named-entity notes / corrections

- **The OLED MacBook Pro:** earlier rumor tied it to M6 Pro/Max. It actually uses M5 Pro/Max.
- **The "Apple pulled 512 GB" claim** (weak in the 2026-08-29 note) is now corroborated. The book's AI-Workstations row ("~$10,000 for 512 GB") is outdated: that configuration no longer exists for M3 Ultra.
- **Arithmetic error in the 2026-08-29 note and the chapter:** both said an M3 Ultra has "roughly half an RTX 4090's bandwidth". In fact 819 / ~1,008 GB/s ≈ 80%. The "a 5090 is about 2x an M3 Ultra" part is correct. This was found while drafting the chapter update, which corrects it.
- **Model names** (Qwen 3.8, Muse Spark Open, Mistral Medium 3.5, GLM-5.3-Flash, Step-3.7-Flash) appear exactly as the sources print them.

## What this means for the book (suggestion — for the user to confirm)

For `src/local-models.md`:

1. **AI-Workstations table:** add rows for the Mac Studio M5 Ultra (up to 512 GB, 1.2 TB/s, $5,499 / $22,299 at 512 GB) and the M5 Max (128 GB, 614 GB/s; Mac Studio from $2,499, MacBook Pro). Optionally add the Mac mini M5 Pro (64 GB, 307 GB/s, $1,699). Turn the M3 Ultra row into a "previous gen, 512 GB withdrawn March 2026" note. Update the DGX Spark and Strix Halo prices, and add the new 64 GB Spark and the 192 GB Ryzen AI Max+ PRO 495.
2. **M6:** a short paragraph saying M6 is base-chip only (32 GB, 170 GB/s), so it is not a workstation-class part. Add a Research Note that the M6 Pro/Max cancellation rests on a single Bloomberg report. Mention that the Mac Pro is discontinued.
3. **Prefill vs. decode:** a paragraph, possibly with a mermaid diagram, on the Neural Accelerators narrowing the Mac prefill gap, plus the software caveat (MLX vs. llama.cpp vs. LM Studio).
4. **Clustering:** a brief mention of RDMA over Thunderbolt 5 clustering.
5. **Glossary:** consider adding "Neural Accelerator (Apple GPU)" and "RDMA over Thunderbolt".
6. **Mermaid bandwidth ladder** in the Hardware intro: add M5 Max 614 and M5 Ultra 1.2 TB/s.
7. **Apple Metal section:** update its bandwidth sentence and its "M3 Ultra has roughly half an RTX 4090's bandwidth" comparison. The M5 Ultra now exceeds the RTX 4090 (1.2 vs. ~1.0 TB/s).
