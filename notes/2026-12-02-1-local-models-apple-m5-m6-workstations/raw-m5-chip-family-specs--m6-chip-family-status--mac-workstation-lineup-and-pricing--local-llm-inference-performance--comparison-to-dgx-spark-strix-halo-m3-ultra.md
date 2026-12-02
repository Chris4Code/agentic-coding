# Apple M5- and M6-generation Macs as local-LLM AI workstations

Research performed 2026-12-02 (live web research, deep-book-research style pass for `src/local-models.md`, "Hardware" section → "Apple Metal" and "AI-Workstations" subsections). All facts below were checked against the cited pages on that date; where only one source or only a rumor exists, this is stated explicitly.

Summary of status as of 2026-12-02: the **M5 family is complete** (M5, M5 Pro, M5 Max, M5 Ultra all shipping). The **M6 exists only as a base chip** (Mac mini, 14-inch MacBook Pro, iMac). There is **no M6 Pro, M6 Max or M6 Ultra**; Bloomberg reports they were cancelled in favor of an M7 generation in 2027 (not confirmed by Apple). The **Mac Pro was discontinued** in March 2026. The **512 GB Mac Studio option is back** with the M5 Ultra (since 2026-10-28), at a US price of $22,299.

## m5-chip-family-specs

### M5 (base chip)

- Announced 2025-10-15 for the 14-inch MacBook Pro, iPad Pro and Apple Vision Pro ([Apple Newsroom, M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/)).
- "Built using third-generation 3-nanometer technology"; "up to a 10-core CPU made up of six efficiency cores and up to four performance cores"; "a next-generation 10-core GPU architecture with a Neural Accelerator in each core"; "an improved 16-core Neural Engine" ([Apple Newsroom, M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/)).
- Unified memory bandwidth: 153 GB/s (vs. 120 GB/s for M4, +28%) ([Apple Newsroom, M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/); [Apple ML Research, M5 + MLX](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)).
- Max memory: the press release cites a 32 GB configuration; it does not state a maximum explicitly ([Apple Newsroom, M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/)).
- AI claims: "over 4x the peak GPU compute performance compared to M4" ([Apple Newsroom, M5](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/)); for the M5 14-inch MacBook Pro, "up to 3.5x faster AI performance than M4, and up to 6x faster performance than M1" ([Apple Newsroom, M5 MacBook Pro](https://www.apple.com/newsroom/2025/10/apple-unveils-new-14-inch-macbook-pro-powered-by-the-m5-chip/)).
- MacBook Air with M5 followed on 2026-03-03 (153 GB/s, 13-inch from $1,099, 15-inch from $1,299 at launch) ([Apple Newsroom, MacBook Air M5](https://www.apple.com/newsroom/2026/03/apple-introduces-the-new-macbook-air-with-m5/)).

### M5 Pro and M5 Max

- Announced 2026-03-03, pre-orders 2026-03-04, available 2026-03-11, initially in the 14-/16-inch MacBook Pro ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/); [Apple Newsroom, MacBook Pro M5 Pro/Max](https://apple.com/newsroom/2026/03/apple-introduces-macbook-pro-with-all-new-m5-pro-and-m5-max)).
- New "Apple-designed Fusion Architecture": each chip is two third-generation 3 nm dies joined into one SoC ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)).
- CPU: up to 18 cores (6 "super cores" + 12 performance cores, no efficiency cores) ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/); [Apple MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/)).
- GPU: M5 Pro up to 20 cores, M5 Max up to 40 cores, each core with a Neural Accelerator ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)).
- Memory and bandwidth (Apple's figures):
  - M5 Pro: up to 64 GB, 307 GB/s.
  - M5 Max: up to 128 GB, up to 614 GB/s ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)).
  - Binning matters: the 32-core-GPU M5 Max has **460 GB/s** and is only offered with 36 GB; 48/64/128 GB require the 40-core-GPU M5 Max at 614 GB/s. The 16-core-GPU M5 Pro is limited to 24 or 48 GB; 64 GB requires the 20-core-GPU M5 Pro ([Apple MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/); [Apple Mac Studio tech specs](https://www.apple.com/mac-studio/specs/)).
- AI claims: "over 4x" the peak GPU compute for AI of the previous generation and "over 6x" M1 Pro/M1 Max; M5 Max delivers "higher token generation for LLMs" (no figure given) ([Apple Newsroom, M5 Pro/Max](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)).
- Memory type is not stated by Apple for M5 Pro/Max.

### M5 Ultra

- Announced 2026-08-25 in the Mac Studio, shipping 2026-09-22; the 512 GB configuration followed in late October ([Apple Newsroom, Mac Studio M5 Max/Ultra](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/); [MacRumors, Mac Studio M5 Ultra](https://macrumors.com/2026/08/25/apple-announces-new-mac-studio-with-m5-ultra-chip/)).
- CPU up to 36 cores (12 super + 24 performance), GPU up to 80 cores, 32-core Neural Engine; "the first Ultra chip with Neural Accelerators" ([Apple Newsroom, Mac Studio M5 Max/Ultra](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/); [MacRumors](https://macrumors.com/2026/08/25/apple-announces-new-mac-studio-with-m5-ultra-chip/)).
- Base binned variant: 30-core CPU (10 super + 20 performance), 64-core GPU — still 1.2 TB/s per Apple's spec page ([Apple Mac Studio tech specs](https://www.apple.com/mac-studio/specs/)).
- Memory: 96 GB base, 256 GB or 512 GB options; 512 GB requires the 36-core CPU / 80-core GPU variant ([Apple Mac Studio tech specs](https://www.apple.com/mac-studio/specs/)).
- Bandwidth: 1.2 TB/s, which Apple describes as 50% higher than the M3 Ultra (Apple's ML blog gives M3 Ultra as 819 GB/s) ([Apple Newsroom, Mac Studio M5 Max/Ultra](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/); [Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)).
- Construction: MacRumors reports two dual-die M5 Max chips joined by UltraFusion (i.e. four dies), with over 4.4 TB/s inter-die bandwidth ([MacRumors](https://macrumors.com/2026/08/25/apple-announces-new-mac-studio-with-m5-ultra-chip/)). The Apple newsroom page fetched did not itself mention Fusion/quad-die wording.
- AI claim: "up to 4.3x the peak AI compute performance" of M3 Ultra per the Apple newsroom page; MacRumors reports Apple's figure as "up to 4.5x the peak GPU compute for AI" — the two numbers disagree ([Apple Newsroom](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/); [MacRumors](https://macrumors.com/2026/08/25/apple-announces-new-mac-studio-with-m5-ultra-chip/)).
- Peak power during LLM inference: about 300 W for M5 Ultra vs. about 200 W for M3 Ultra, per Apple's ML research post ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)).

### Neural Accelerators, Metal 4 and MLX support

- Apple's ML research post "Exploring LLMs with MLX and the Neural Accelerators in the M5 GPU" (2025-11-19): MLX uses the **Tensor Operations (TensorOps) and Metal Performance Primitives** framework introduced with **Metal 4** to drive the GPU Neural Accelerators; this requires **macOS 26.2 or later** ([Apple ML Research, M5 + MLX](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)).
- Apple explicitly states that prefill/time-to-first-token is compute-bound (where Neural Accelerators help) while subsequent token generation is memory-bandwidth-bound ([Apple ML Research, M5 + MLX](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)).
- llama.cpp: PR #16634 "metal : initial Metal4 tensor API support" (opened 2025-10-17, merged 2025-11-06) reworks Metal mat-mul and uses the Tensor API "only on M5 and later" (it was slightly slower than simdgroup kernels on M2 Ultra); can be disabled via environment variable ([llama.cpp PR #16634](https://github.com/ggml-org/llama.cpp/pull/16634)). A later issue notes the tensor path was enabled for M5+ in PR #27461 ([llama.cpp issue #30287](https://github.com/ggml-org/llama.cpp/issues/30287)).
- Toolchain friction: LM Studio's bundled llama.cpp runtime 2.21 failed the Metal tensor-API check on M5 Macs, leaving the Neural Accelerators unused (upstream b9592 passed) ([LM Studio bug #2040](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)).

**Sourcing:** primary (Apple Newsroom, Apple tech-spec pages, machinelearning.apple.com, llama.cpp GitHub). Quad-die/UltraFusion construction of M5 Ultra is corroborated-secondary (MacRumors; not in the Apple page text fetched). The 4.3x vs. 4.5x peak-AI-compute discrepancy is unresolved. Memory type (LPDDR generation) for M5 Pro/Max/Ultra not stated by Apple.

## m6-chip-family-status

### Officially announced (primary)

- **M6 (base chip) is shipping.** First announced 2026-08-25 in the Mac mini (shipping 2026-09-22) ([Apple Newsroom, Mac mini M6/M5 Pro](https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/)), then 2026-10-27 in the 14-inch MacBook Pro and the 24-inch iMac (pre-order 2026-10-28, arriving 2026-11-06) ([Apple Newsroom, MacBook Pro M6](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/); [Daring Fireball, iMac M6](https://daringfireball.net/linked/2026/10/27/apple-also-announces-imac-with-m6)).
- M6 specs per Apple: 12-core CPU (2 super, 4 performance, 6 efficiency), 12-core GPU with a Neural Accelerator in each core, "Dual 16-core Neural Engine", 16 GB standard, up to 32 GB, up to 170 GB/s ([Apple Newsroom, MacBook Pro M6](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/); [Apple MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/)).
- The 16 GB M6 configuration runs at **153 GB/s**; only 24 GB and 32 GB reach 170 GB/s ([Apple MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/)). Macworld attributes this to LPDDR5X-9600 (16 GB) vs. LPDDR5X-10667 (24/32 GB) on a 128-bit bus ([Macworld, M6 deep dive](https://www.macworld.com/article/3252009/m6-deep-dive-a-brilliant-2nm-design-held-back-by-bandwidth.html)).
- Apple AI claims: up to 25% faster on-device AI than M5; "Up to 13x faster time to first token performance for LLM prompt processing" vs. the 13-inch M1 MacBook Pro and up to 1.3x vs. the 14-inch M5 ([Apple Newsroom, MacBook Pro M6](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/)); Mac mini M6: "Up to 13.5x faster LLM prompt processing in LM Studio when compared to Mac mini with M1, and up to 4.8x faster than M4" ([Apple Newsroom, Mac mini](https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/)).

### Process node (corroborated-secondary, not stated by Apple)

- Apple's M6 press releases fetched do **not** state the process node. Multiple outlets describe M6 as Apple's first TSMC 2 nm chip ([Macworld, M6 deep dive](https://www.macworld.com/article/3252009/m6-deep-dive-a-brilliant-2nm-design-held-back-by-bandwidth.html); [MacRumors, June 2026](https://macrumors.com/2026/06/25/m6-macbook-pro-2026/); [TechPowerUp](https://www.techpowerup.com/351921/apple-launches-new-mac-mini-featuring-m6-and-m5-pro)). Macworld's die-size estimate (~142 mm²) comes from third-party teardown analysis.

### M6 Pro / M6 Max / M6 Ultra (credible report, not confirmed)

- **Not announced as of 2026-12-02.** Bloomberg's Mark Gurman reported (2026-06-25, as relayed by TechTimes) that the M6 Pro and M6 Max were "cancelled entirely", with Apple moving to an AI-focused M7 generation: base M7 in H1 2027 (reportedly ~240 GB/s), M7 Pro/Max in late 2027, M7 Ultra in 2028. No Apple comment ([TechTimes, relaying Bloomberg](https://www.techtimes.com/articles/319690/20260704/mac-buyers-face-18-month-pro-chip-gap-apple-skips-m6-pro-m7-ai-push.htm); [Macworld, M6 deep dive](https://www.macworld.com/article/3252009/m6-deep-dive-a-brilliant-2nm-design-held-back-by-bandwidth.html)).
- Consequence: the OLED/touch MacBook Pro that earlier rumors tied to M6 Pro/Max ([MacRumors, Nov 2025](https://www.macrumors.com/2025/11/10/oled-display-m6-pro-max-macbook-pro/)) actually shipped with **M5 Pro / M5 Max** (see next section) ([Apple Newsroom, PROLED MacBook Pro](https://www.apple.com/newsroom/2026/10/apple-unveils-groundbreaking-macbook-pro-with-proled-xdr-display/)).

**Sourcing:** M6 existence, specs, bandwidth, prices and dates — primary. 2 nm process — corroborated-secondary (multiple outlets; Apple silent). M6 Pro/Max cancellation and M7 timeline — credible report (Bloomberg via secondary relay); treat as rumor-grade until Apple confirms. M6 Ultra — no announcement and no credible report found.

## mac-workstation-lineup-and-pricing

All prices are US list prices as reported. Apple raised Mac prices across the board on **2026-06-25**, citing the AI-driven memory-chip shortage ([TechCrunch](https://techcrunch.com/2026/06/25/apple-raises-mac-and-ipad-prices-spares-iphone-for-now/); [PBS NewsHour](https://www.pbs.org/newshour/economy/apple-increases-prices-for-macs-and-ipads-blaming-memory-chip-shortage-fueled-by-ai)). MacRumors' list of the June changes includes: MacBook Pro base $1,699 → $1,999, Mac mini (M4 Pro) $1,399 → $1,599, Mac Studio (M4 Max) $1,999 → $2,499, Mac Studio (M3 Ultra) $3,999 → $5,299, iMac $1,299 → $1,499 ([MacRumors, 14 products](https://www.macrumors.com/2026/06/29/apple-raised-prices-on-14-products/)). Memory upgrades were hit harder: the 64 GB and 128 GB upgrades for M5 Max MacBook Pros reportedly doubled in price; a maxed 16-inch M5 Max (128 GB / 8 TB / nano-texture) reached $10,149 ([9to5Mac, 2026-06-29](https://9to5mac.com/2026/06/29/a-maxed-out-16-inch-macbook-pro-now-has-a-5-figure-price-tag/)).

### Mac Studio (2026-08-25 announcement, shipping 2026-09-22)

| Chip | Memory options | Bandwidth | US price |
|---|---|---|---|
| M5 Max (18C CPU / 32C GPU) | 36 GB | 460 GB/s | from $2,499 |
| M5 Max (18C CPU / 40C GPU) | 48 / 64 / 128 GB | 614 GB/s | — (upgrade) |
| M5 Ultra (30C CPU / 64C GPU) | 96 / 256 GB | 1.2 TB/s | from $5,499 |
| M5 Ultra (36C CPU / 80C GPU) | 96 / 256 / 512 GB | 1.2 TB/s | from $6,799; with 512 GB **$22,299**; maxed (512 GB, 16 TB) $29,799 |

Sources: [Apple Newsroom, Mac Studio](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/); [Apple Mac Studio tech specs](https://www.apple.com/mac-studio/specs/); [MacRumors, 512 GB option](https://macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/); [TechRepublic, $22,299](https://www.techrepublic.com/article/news-apple-mac-studio-512gb-ram-price-specs/).

- The 512 GB option costs **+$15,500** over the 96 GB base and became orderable on 2026-10-28 ([MacRumors, 512 GB option](https://macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/)). For comparison, the 512 GB M3 Ultra configuration had been $9,499 before it disappeared ([Gadget Hacks citing Ars Technica](https://apple.gadgethacks.com/news/mac-studio-512gb-ram-removed-why-apple-pulled-its-top-config/)).
- Guru3D reported a different 512 GB figure ($24,618) — likely regional/erroneous; $22,299 is corroborated by MacRumors and TechRepublic ([Guru3D](https://www.guru3d.com/story/apple-mac-studio-with-512gb-memory-starts-at-almost/)).
- The 256 GB upgrade price was not found in a reliable source (only a MacRumors reader comment of "about $4,000" — not used).
- Ports: four rear Thunderbolt 5 (120 Gb/s); M5 Ultra adds two front Thunderbolt 5 (six total); M5 Max front ports are 10 Gb/s USB-C only ([Apple Mac Studio tech specs](https://www.apple.com/mac-studio/specs/)).

### History of the 512 GB option during the DRAM shortage (resolves the earlier weak-source tech.yahoo report)

- The 512 GB M3 Ultra Mac Studio option was removed without announcement between 2026-03-04 and 2026-03-06; the 96 → 256 GB upgrade rose from $1,600 to $2,000 ([MacRumors, 2026-03-05](https://www.macrumors.com/2026/03/05/mac-studio-no-512gb-ram-upgrade); [9to5Mac](https://9to5mac.com/2026/03/05/apple-no-longer-offers-m3-ultra-mac-studio-with-original-highest-ram-configuration/); [heise](https://heise.de/-11201946); [Tom's Hardware](https://www.tomshardware.com/tech-industry/apple-pulls-512-mac-studio-upgrade-option)).
- By May 2026 the 256 GB M3 Ultra option was also gone, reportedly leaving only 96 GB ([MacRumors, 2026-05-05](https://www.macrumors.com/2026/05/05/apple-just-killed-off-three-more-macs/); [heise](https://heise.de/-11283881)).
- 512 GB returned with the M5 Ultra on 2026-10-28 at $22,299 (see above).

### Mac mini (2026-08-25, shipping 2026-09-22)

- **M6**: 16 GB standard, up to 32 GB, up to 170 GB/s, from **$899**.
- **M5 Pro**: up to 18-core CPU, 20-core GPU, up to **64 GB**, 307 GB/s, from **$1,699**.
- Source: [Apple Newsroom, Mac mini](https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/). There is no M5 Max Mac mini; the largest Mac mini memory is 64 GB.
- heise reported Apple removing further Mac mini/Mac Studio RAM configurations during the shortage (M4 generation) ([heise](https://heise.de/-11283881)).

### MacBook Pro

- **14-inch M5** (2025-10-15): from $1,599 at launch ([Apple Newsroom](https://www.apple.com/newsroom/2025/10/apple-unveils-new-14-inch-macbook-pro-powered-by-the-m5-chip/)).
- **14-inch M6** (2026-10-27): from **$1,999**, 16–32 GB, up to 170 GB/s ([Apple Newsroom, MacBook Pro M6](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/)).
- **14/16-inch M5 Pro / M5 Max, mini-LED** (2026-03-03): launch prices 14-inch M5 Pro $2,199, 16-inch M5 Pro $2,699, 14-inch M5 Max $3,599, 16-inch M5 Max $3,899; launch maxed 16-inch config $7,349 ([Tom's Guide](https://www.tomsguide.com/computing/macbooks/macbook-pro-m5-pro-and-m5-max-announced-price-release-date-specs-and-more); [9to5Mac, $7,349](https://9to5mac.com/2026/03/03/with-the-latest-chips-the-macbook-pro-now-maxes-out-at-7349/); [The Register](https://www.theregister.com/2026/03/03/apples_m5_pro_max_macbooks/)). Prices rose again in June 2026 (maxed 16-inch → $10,149) ([9to5Mac](https://9to5mac.com/2026/06/29/a-maxed-out-16-inch-macbook-pro-now-has-a-5-figure-price-tag/)). Exact post-June per-model starting prices were not found in a primary source.
- **MacBook Pro with PROLED XDR (tandem OLED) and Touch** (2026-10-28, arriving 2026-11-06): M5 Pro or M5 Max, up to 128 GB. Starting prices: 14-inch M5 Pro $2,899, 14-inch M5 Max $4,499, 16-inch M5 Pro $3,399, 16-inch M5 Max $4,799 ([Apple Newsroom, PROLED MacBook Pro](https://www.apple.com/newsroom/2026/10/apple-unveils-groundbreaking-macbook-pro-with-proled-xdr-display/)). MacRumors reports a $400 premium over comparable mini-LED models (which remain on sale) and a top configuration of $14,549 ([MacRumors, Oct 2026 roundup](https://www.macrumors.com/2026/10/28/apple-announcements-october-2026/)).
- Memory options (from tech specs): M5 Pro 24/48/64 GB; M5 Max 36 GB (32C GPU, 460 GB/s) or 48/64/128 GB (40C GPU, 614 GB/s) ([Apple MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/)).

### iMac

- **iMac with M6** (2026-10-27, arriving 2026-11-06): from $1,499 (two-port) / $1,699 (four-port), 16 GB base, up to 32 GB, up to 170 GB/s ([Daring Fireball](https://daringfireball.net/linked/2026/10/27/apple-also-announces-imac-with-m6); [9to5Mac](https://9to5mac.com/2026/10/27/new-m6-macs-buck-apples-second-wave-of-price-hikes/); [Macworld](https://macworld.com/article/3270546/imac-gains-m6-chip-and-performance-boost-but-little-else-changes.html)). Not a meaningful local-LLM workstation (32 GB ceiling).

### Mac Pro

- **Discontinued 2026-03-26** with no planned successor; Apple confirmed to 9to5Mac, and Bloomberg reported it was dropped in favor of the Mac Studio. The last model was the M2 Ultra Mac Pro at $6,999 ([MacRumors](https://www.macrumors.com/2026/03/26/apple-discontinues-mac-pro/); [Bloomberg](https://www.bloomberg.com/news/articles/2026-03-26/apple-discontinues-mac-pro-desktop-in-favor-of-the-mac-studio); [Daring Fireball](https://daringfireball.net/linked/2026/03/26/apple-discontinues-the-mac-pro-with-no-plans-to-bring-it-back)). There is no M5- or M6-generation Mac Pro.

**Sourcing:** chip/memory/bandwidth configurations and launch prices — primary (Apple Newsroom, Apple tech specs). $22,299 / +$15,500 for 512 GB — corroborated-secondary (MacRumors, TechRepublic, Macworld headline); not shown on the fetched Apple store page (no prices rendered). June 2026 price increase — corroborated-secondary (TechCrunch, PBS/AP, MacRumors, citing Bloomberg). M3 Ultra 512 GB removal (March 2026) — corroborated-secondary (MacRumors, 9to5Mac, heise, Tom's Hardware); 256 GB removal (May 2026) — corroborated-secondary but exact date unclear. Post-June mini-LED MacBook Pro per-model prices — not verified. Mac Pro discontinuation — corroborated-secondary (Apple statement to 9to5Mac).

## local-llm-inference-performance

### Primary: Apple ML Research, M5 (base) vs. M4 with MLX (2025-11-19)

Setup: 14-inch MacBook Pro M5 24 GB vs. similarly configured M4; `mlx_lm.generate`, 4,096-token prompt, 128 generated tokens; macOS 26.2+ ([Apple ML Research, M5 + MLX](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)).

| Model | Quant | TTFT speedup M5 vs M4 | Generation speedup | Memory (GB) |
|---|---|---|---|---|
| Qwen3-1.7B | BF16 | 3.57x | 1.27x | 4.40 |
| Qwen3-8B | BF16 | 3.62x | 1.24x | 17.46 |
| Qwen3-8B | 4-bit | 3.97x | 1.24x | 5.61 |
| Qwen3-14B | 4-bit | 4.06x | 1.19x | 9.16 |
| gpt-oss-20b | MXFP4 | 3.33x | 1.24x | 12.08 |
| Qwen3-30B-A3B (MoE) | 4-bit | 3.52x | 1.25x | 17.31 |

- Apple: decode gains of 19–27% track the 28% bandwidth increase (153 vs. 120 GB/s); prefill gains up to ~4x come from the GPU Neural Accelerators. Apple says the M5 gets a 14B dense model under 10 s TTFT and a 30B MoE under 3 s TTFT for the 4K prompt (absolute values only in a figure). Absolute tok/s values are not published in the text ([Apple ML Research, M5 + MLX](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)).

### Primary: Apple ML Research, M5 Ultra vs. M3 Ultra with MLX, plus RDMA clusters (2026-10-15)

"Local and Distributed Large LLM Inference with MLX and RDMA on Mac Studio" ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)). Benchmark command shown: `mlx_lm.benchmark --model Qwen/Qwen3.8-27B -p 8192 -g 128 -b 1`; decode measured over 128 generated tokens; context sizes per table row are not labeled.

Decode (tokens/s):

| Model (precision) | M3 Ultra | M5 Ultra | 2× M5 pipeline | 2× M5 tensor | 4× M5 tensor |
|---|---|---|---|---|---|
| Muse Spark Open 816B / 42B active MoE (NVFP4) | — | — | 15.74 | 24.99 | 36.73 |
| Mistral Medium 3.5 128B dense (FP8) | 4.95 | 7.70 | 7.70 | 13.69 | 23.37 |
| Qwen 3.8 27B dense (BF16) | 12.46 | 19.69 | 19.44 | 33.27 | 50.89 |

Time to first token (seconds):

| Model | M3 Ultra | M5 Ultra | 2× M5 pipeline | 2× M5 tensor | 4× M5 tensor |
|---|---|---|---|---|---|
| Muse Spark Open | — | — | 8.4 | 8.2 | 4.8 |
| Mistral Medium 3.5 | 95.9 | 24.6 | 24.5 | 14.4 | 7.5 |
| Qwen 3.8 27B | 18.2 | 4.1 | 4.1 | 3.1 | 1.7 |

- Apple's text: M5 Ultra TTFT "up to 4.6× faster compared to an M3 Ultra"; decode "1.6× faster tokens/s" (table ratios: Qwen 1.58x, Mistral 1.56x decode; TTFT 4.44x and 3.90x). Muse Spark Open needs ~493 GB in NVFP4 (>1.6 TB in BF16) and does not fit on one machine; "over 36 tokens per second" on four Mac Studios at 8,192 context ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)).
- The 1.56–1.58x decode gain matches the 1.2 TB/s vs. 819 GB/s bandwidth ratio (~1.47x) plus overheads — consistent with the bandwidth-bound rule (inference, not Apple's statement).
- Apple's marketing (not ML research): Mac Studio M5 Max "LM Studio prompt processing is 3.9x faster than M4 Max"; M5 Ultra LM Studio prompt processing up to 4x faster than M3 Ultra (Apple testing, July 2026) ([Apple Newsroom, Mac Studio](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/)). Mac mini M5 Pro: "Up to 8.5x faster LLM prompt processing" vs. M2 Pro and up to 4x vs. M4 Pro ([Apple Newsroom, Mac mini](https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/)).

### Secondary: MacStories review, M5 Ultra (256 GB) vs. M3 Ultra (512 GB), oMLX 0.7.0.dev2

Federico Viticci, MacStories, ~2026-09-21 (images dated; page undated) ([MacStories review](https://www.macstories.net/stories/m5-ultra-mac-studio-review-the-dream-mac-for-local-ai-agents/)):

- Qwen3.8 Flash-Next, 4-bit (oQ4e): prefill at 4.2K prompt 2,733 tok/s (M5 Ultra) vs. 1,163 (M3 Ultra); at 256K prompt 2,544 vs. 1,070 tok/s (TTFT 104 s vs. 246 s). Short-prompt median decode 108 vs. 70 tok/s (+54%).
- GLM-5.3-Flash (mixed 4/8-bit): prefill at 3.4K 1,217 vs. 458 tok/s; decode ~31 vs. 21 tok/s; at 258K the 256 GB M5 Ultra ran out of memory while the 512 GB M3 Ultra completed (664 s).
- Qwen3.8 27B, 6,091-token prompt: RTX 5090 prefill 3,031 / decode 59 tok/s; M5 Ultra 1,701 / 48; M3 Ultra 414 / 31. At 63K prompt: M5 Ultra prefill 1,501 / decode 39, M3 Ultra 339 / 24. At 256K context decode: M5 Ultra 24.3, RTX 5090 30.0 (8-bit cache), M3 Ultra 15.0 tok/s; the RTX 5090 drops to 1.5–4.6 tok/s once spilling to system RAM.

### Secondary/single-source: llama.cpp (Metal) on M5 Max and M5 base

- **M5 Max 40C GPU / 128 GB, gpt-oss-120b MXFP4**, llama-bench `-fa 1 -p 2048 -n 128` (upstream b9592, macOS 26.5, June 2026): pp2048 877 t/s with tensor API off vs. **1,833 t/s on** (2.09x); tg128 **~105 t/s** (unchanged by tensor API). Step-3.7-Flash IQ3_XXS: pp2048 342 → 833 t/s, tg ~56–58 t/s ([LM Studio bug #2040](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)). Single user report.
- **M5 Max 40C / 128 GB, Qwen3.8-27B Q4_K_M**, llama.cpp b11541, macOS 27.2 (2026-10-10): prefill 633 t/s at 8K and 528 t/s at 32K; a proposed set of NAX/tensor kernels raised this to 1,064 and 884 t/s (+68%), roughly on par with oMLX 0.7.1. The author states stock llama.cpp prefilled at ~60% of oMLX speed because "the M5 NAX matrix units are mostly unused by the current ggml-metal kernels". Issue closed "not planned" 2026-10-13 ([llama.cpp issue #30287](https://github.com/ggml-org/llama.cpp/issues/30287)). Single-source; decode unchanged.
- **Base M5** (user reports in PR #16634, llama.cpp tensor API on vs. off): gpt-oss-20b MXFP4 pp512 ~847 vs. 416 t/s; Llama 3.1 8B Q4_0 pp512 609 vs. 257 t/s, tg128 ~22.9 t/s; ggerganov estimated ~2.5x prefill gain over M4 vs. Apple's marketed ~3.5x ([llama.cpp PR #16634](https://github.com/ggml-org/llama.cpp/pull/16634)).
- The long-running Apple Silicon results thread is [llama.cpp discussion #4167](https://github.com/ggml-org/llama.cpp/discussions/4167) (contains M5 Max entries; entries inconsistent in build/config — not used for numbers here).

### Not used / could not be verified

- Numerous SEO-style aggregator sites (llmcheck.net, llamaperf.com, promptquorum, samcodeman, insiderllm, etc.) publish M5 Max/Ultra tok/s tables, often mixing measured, "estimated" and extrapolated numbers (e.g. M5 Max 70B Q4 estimates ranging from 12 to 32 tok/s). These were **not** used as facts. An aggregator cites a vsesmart.cz review with gpt-oss-120b at 110 tok/s (llama.cpp b11669) on M5 Max, which is consistent with the ~105 t/s GitHub report, but the original was not fetched.
- No credible M5-family Kimi-class benchmark found. A DeepSeek "V4.1 Flash" M5 Ultra figure exists only on a single owner blog via aggregator — not used.

**Sourcing:** Apple ML Research (base M5 speedup ratios; M5 Ultra vs. M3 Ultra and cluster tables) — primary, but vendor-run. MacStories — corroborated-secondary for the direction (M5 Ultra ~2.3–2.7x M3 Ultra prefill, ~1.5x decode) matching Apple's own ratios; individual numbers are single-reviewer. llama.cpp numbers on M5 Max — single-source (individual GitHub reports), configuration given. No independent primary M5 Max MLX tok/s table from Apple exists.

## comparison-to-dgx-spark-strix-halo-m3-ultra

### Capacity and bandwidth (vendor figures)

| Machine | Max unified memory | Bandwidth | Price signal (late 2026, US) |
|---|---|---|---|
| Mac mini / MacBook Pro / iMac, M6 | 32 GB | 170 GB/s (153 GB/s at 16 GB) | Mac mini from $899; MBP from $1,999 |
| Mac mini / MacBook Pro, M5 Pro | 64 GB | 307 GB/s | Mac mini from $1,699 |
| MacBook Pro / Mac Studio, M5 Max (40C GPU) | 128 GB | 614 GB/s | Mac Studio from $2,499 (36 GB / 460 GB/s base) |
| Mac Studio, M5 Ultra | 512 GB | 1.2 TB/s | from $5,499 (96 GB); 512 GB = $22,299 |
| Mac Studio, M3 Ultra (previous gen) | 512 GB at launch, cut to 256 GB then 96 GB in 2026 | 819 GB/s | $9,499 (512 GB, before removal) |
| NVIDIA DGX Spark (GB10) | 128 GB LPDDR5X (new 64 GB variant) | ~273 GB/s | $3,999 launch → $4,699 (Feb 2026) → ~$6,950 for 128 GB (Oct 2026); 64 GB at $4,999 |
| AMD Ryzen AI Max+ 395 (Strix Halo), Framework Desktop | 128 GB LPDDR5X-8000 | ~256 GB/s | $1,999 → $2,459 (Jan 2026) → $3,449 (Sep 2026) |
| AMD Ryzen AI Max+ PRO 495, Framework Desktop | 192 GB LPDDR5X-8533 | 273 GB/s | $6,799 DIY (pre-order 2026-09-30, ships Nov 2026) |

Sources: Apple rows as cited above; DGX Spark price history [Tom's Hardware](https://www.tomshardware.com/desktops/mini-pcs/nvidia-dgx-spark-gets-18-percent-price-increase-as-memory-shortages-bite-founders-edition-now-usd4-699-up-from-usd3-999), [NVIDIA forum price change](https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713), [ServeTheHome, 2026-10-03](https://servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases); Framework [Tom's Hardware, Jan 2026](https://www.tomshardware.com/desktops/gaming-pcs/diy-pc-maker-framework-finally-succumbs-to-ram-apocalypse-is-raising-prices-on-its-desktops-now-starts-at-usd1-139-with-32gb-128gb-up-usd450), [Phoronix](https://www.phoronix.com/news/Framework-Desktop-Gorgon-Halo) (fetched via search snippet; site blocked direct fetch), [Framework blog, 192 GB](https://frame.work/blog/192gb-framework-desktop-open-for-pre-order).

- The DGX Spark 128 GB price (~$6,950) is reported with OEM variation; retail listings around $5,000 were also seen. Treat as volatile ([ServeTheHome](https://servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases)).

### Decode (bandwidth-bound)

On gpt-oss-120b MXFP4 with llama.cpp, short context:
- DGX Spark: tg32 60.57 t/s (custom kernel; 45.87 on stock DGX OS kernel) ([llama.cpp discussion #16578](https://github.com/ggml-org/llama.cpp/discussions/16578)).
- Strix Halo (GMKtec Evo X2): tg32 47.49 t/s ([llama.cpp discussion #16578](https://github.com/ggml-org/llama.cpp/discussions/16578)).
- M5 Max 128 GB: tg128 ~105 t/s ([LM Studio bug #2040](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)).

So the M5 Max decodes this MoE ~1.7–2.2x faster than Spark/Strix Halo, consistent with its ~2.25x bandwidth advantage (614 vs. ~273/256 GB/s). Different builds/dates, not a controlled A/B. The M5 Ultra (1.2 TB/s) roughly doubles M5 Max bandwidth again; Apple's own tables show ~1.6x decode over M3 Ultra.

### Prefill / prompt processing (compute-bound) — the traditional Mac weakness

- Historically Apple Silicon prefilled far slower than NVIDIA GPUs of similar bandwidth class; MacStories' M3 Ultra numbers (414 t/s prefill on a 27B dense model vs. 3,031 t/s on RTX 5090) illustrate the gap ([MacStories](https://www.macstories.net/stories/m5-ultra-mac-studio-review-the-dream-mac-for-local-ai-agents/)).
- M5 Neural Accelerators narrow it substantially: ~3.3–4x TTFT on base M5 vs. M4 (Apple), up to 4.6x on M5 Ultra vs. M3 Ultra (Apple), 2.3–4.1x in MacStories' M5 Ultra vs. M3 Ultra runs. M5 Ultra on the 27B dense model reached 1,701 t/s prefill — ~56% of an RTX 5090 rather than ~14% ([Apple ML Research, M5](https://machinelearning.apple.com/research/exploring-llms-mlx-m5); [Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference); [MacStories](https://www.macstories.net/stories/m5-ultra-mac-studio-review-the-dream-mac-for-local-ai-agents/)).
- vs. DGX Spark on gpt-oss-120b (llama.cpp pp2048, depth 0): DGX Spark 1,956 t/s; Strix Halo 1,000 t/s ([llama.cpp discussion #16578](https://github.com/ggml-org/llama.cpp/discussions/16578)); M5 Max 1,833 t/s with tensor API ([LM Studio bug #2040](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)). I.e. M5 Max is roughly at DGX Spark parity on short-prompt prefill for this model and ~1.8x Strix Halo — **if** the engine uses the Neural Accelerators. Long-context (deep KV) prefill comparisons between M5 Max and Spark were not found in a reliable source; Spark degrades to 1,027 t/s at 32K depth, Strix Halo to 349 t/s.
- Engine caveat: the speedups depend on software using Metal 4 TensorOps. MLX (macOS 26.2+) does; llama.cpp enables its tensor path only on M5+ and, per an Oct 2026 issue, still left much of the NAX capability unused (~60% of oMLX prefill on M5 Max); LM Studio runtime 2.21 failed to enable it at all ([llama.cpp issue #30287](https://github.com/ggml-org/llama.cpp/issues/30287); [LM Studio bug #2040](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)).

### Clustering (Thunderbolt 5 RDMA, MLX distributed)

- macOS 26.2 introduced a low-latency RDMA driver over Thunderbolt 5; MLX v0.30.1+ supports the `jaccl` backend; launch via `mlx.launch --backend jaccl` ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference); [AppleInsider, Dec 2025](https://appleinsider.com/articles/25/12/20/ai-calculations-on-mac-cluster-gets-a-big-boost-from-new-rdma-support-on-thunderbolt-5)). Apple's WWDC26 session 233 covers MLX distributed with JACCL and mesh vs. ring topologies (demo used four M3 Ultras) ([WWDC26 session 233](https://developer.apple.com/videos/play/wwdc2026/233/)).
- Apple claims four clustered Mac Studios give "3x faster AI inference than running the same task on a single system" ([Apple Newsroom, Mac Studio](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/)). The ML research post's topology: two cables per machine pair (full mesh for four machines); two cables vs. one cut Muse Spark Open TTFT at 65K tokens from ~50.5 s to ~40.6 s; four M5 Ultras in tensor parallel decode an 816B MoE at 36.73 tok/s ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)).
- Pipeline parallelism on 2 machines adds capacity but not decode speed (Qwen 27B: 19.44 vs. 19.69 single); tensor parallelism scales decode (2x → 33.27, 4x → 50.89) ([Apple ML Research, MLX distributed](https://machinelearning.apple.com/research/mlx-distributed-inference)).
- Clusters of five or more need a ring (six TB5 ports per M5 Ultra Mac Studio); an 8-node configuration is not officially documented — only an unanswered Apple developer forum question exists ([Apple Developer Forums](https://developer.apple.com/forums/thread/858083); [MacRumors, clustering](https://macrumors.com/2026/08/26/new-mac-studio-can-be-clustered-together/)). RDMA over TB5 is not M5-specific (any TB5 Apple Silicon Mac on macOS 26.2+), per the arXiv paper and forum comments ([arXiv 2609.18066](https://arxiv.org/pdf/2609.18066)).
- exo: no M5-specific exo source was found in this pass.

**Sourcing:** capacity/bandwidth — primary (vendor spec pages/newsrooms). DGX Spark and Framework price history — corroborated-secondary (Tom's Hardware, NVIDIA forum, ServeTheHome, Framework blog); the ~$6,950 DGX Spark 128 GB figure is single-source-ish with OEM variance. Decode/prefill cross-platform numbers — single-source GitHub reports per platform, different llama.cpp builds (not controlled). Prefill-gap narrowing — corroborated (Apple primary + MacStories + llama.cpp issues agree on direction). Clustering — primary (Apple ML Research, Apple Newsroom, WWDC26); >4-node behaviour unverified.

## Sources

1. [Apple Newsroom — Apple unleashes M5 (2025-10-15)](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5-the-next-big-leap-in-ai-performance-for-apple-silicon/)
2. [Apple Newsroom — 14-inch MacBook Pro with M5 (2025-10-15)](https://www.apple.com/newsroom/2025/10/apple-unveils-new-14-inch-macbook-pro-powered-by-the-m5-chip/)
3. [Apple Machine Learning Research — Exploring LLMs with MLX and the Neural Accelerators in the M5 GPU (2025-11-19)](https://machinelearning.apple.com/research/exploring-llms-mlx-m5)
4. [Apple Newsroom — Apple debuts M5 Pro and M5 Max (2026-03-03)](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max-to-supercharge-the-most-demanding-pro-workflows/)
5. [Apple Newsroom — MacBook Pro with M5 Pro and M5 Max (2026-03-03)](https://apple.com/newsroom/2026/03/apple-introduces-macbook-pro-with-all-new-m5-pro-and-m5-max)
6. [Apple Newsroom — MacBook Air with M5 (2026-03-03)](https://www.apple.com/newsroom/2026/03/apple-introduces-the-new-macbook-air-with-m5/)
7. [Apple Newsroom — Mac Studio with M5 Max and M5 Ultra (2026-08-25, ZA mirror)](https://www.apple.com/za/newsroom/2026/08/apple-introduces-mac-studio-with-m5-max-and-m5-ultra/)
8. [Apple Newsroom — Mac mini with M6 and M5 Pro (2026-08-25)](https://www.apple.com/newsroom/2026/08/apple-unveils-a-more-powerful-mac-mini-featuring-the-all-new-m6-and-m5-pro/)
9. [Apple Newsroom — 14-inch MacBook Pro with M6 (2026-10-27)](https://www.apple.com/newsroom/2026/10/apple-introduces-the-new-14-inch-macbook-pro-with-m6/)
10. [Apple Newsroom — MacBook Pro with PROLED XDR display (2026-10-28)](https://www.apple.com/newsroom/2026/10/apple-unveils-groundbreaking-macbook-pro-with-proled-xdr-display/)
11. [Apple — Mac Studio tech specs](https://www.apple.com/mac-studio/specs/)
12. [Apple — MacBook Pro tech specs](https://www.apple.com/macbook-pro/specs/)
13. [Apple Machine Learning Research — Local and Distributed Large LLM Inference with MLX and RDMA on Mac Studio (2026-10-15)](https://machinelearning.apple.com/research/mlx-distributed-inference)
14. [Apple Developer — WWDC26 session 233](https://developer.apple.com/videos/play/wwdc2026/233/)
15. [Apple Developer Forums — 8-node M5 Ultra cluster question](https://developer.apple.com/forums/thread/858083)
16. [llama.cpp PR #16634 — Metal4 tensor API support](https://github.com/ggml-org/llama.cpp/pull/16634)
17. [llama.cpp issue #30287 — Metal prefill speedup on M5 Max](https://github.com/ggml-org/llama.cpp/issues/30287)
18. [llama.cpp discussion #4167 — Apple Silicon performance](https://github.com/ggml-org/llama.cpp/discussions/4167)
19. [llama.cpp discussion #16578 — DGX Spark / Strix Halo gpt-oss-120b](https://github.com/ggml-org/llama.cpp/discussions/16578)
20. [LM Studio bug tracker #2040 — M5 Metal tensor-API check](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2040)
21. [MacRumors — Apple unveils Mac Studio with M5 Max and M5 Ultra (2026-08-25)](https://macrumors.com/2026/08/25/apple-announces-new-mac-studio-with-m5-ultra-chip/)
22. [MacRumors — Mac Studio with M5 Ultra now available with 512GB for $22,299 (2026-10-28)](https://macrumors.com/2026/10/28/mac-studio-m5-ultra-512gb-ram/)
23. [TechRepublic — Apple's 512GB Mac Studio now costs $22,299](https://www.techrepublic.com/article/news-apple-mac-studio-512gb-ram-price-specs/)
24. [Guru3D — 512GB Mac Studio price (conflicting figure)](https://www.guru3d.com/story/apple-mac-studio-with-512gb-memory-starts-at-almost/)
25. [MacRumors — Everything Apple announced, October 2026](https://www.macrumors.com/2026/10/28/apple-announcements-october-2026/)
26. [MacRumors — New Mac Studio can be clustered (2026-08-26)](https://macrumors.com/2026/08/26/new-mac-studio-can-be-clustered-together/)
27. [MacRumors — Mac Studio 512GB RAM option disappears (2026-03-05)](https://www.macrumors.com/2026/03/05/mac-studio-no-512gb-ram-upgrade)
28. [9to5Mac — M3 Ultra Mac Studio loses top RAM configuration (2026-03-05)](https://9to5mac.com/2026/03/05/apple-no-longer-offers-m3-ultra-mac-studio-with-original-highest-ram-configuration/)
29. [heise — Mac Studio: massive RAM no longer available](https://heise.de/-11201946)
30. [heise — Apple removes further RAM configurations for Mac mini and Mac Studio](https://heise.de/-11283881)
31. [Tom's Hardware — Apple pulls 512GB Mac Studio upgrade option](https://www.tomshardware.com/tech-industry/apple-pulls-512-mac-studio-upgrade-option)
32. [Gadget Hacks — Mac Studio 512GB RAM removed (citing Ars Technica)](https://apple.gadgethacks.com/news/mac-studio-512gb-ram-removed-why-apple-pulled-its-top-config/)
33. [MacRumors — Apple just killed off three more Macs (2026-05-05)](https://www.macrumors.com/2026/05/05/apple-just-killed-off-three-more-macs/)
34. [MacRumors — Apple confirms Mac Pro is dead (2026-03-26)](https://www.macrumors.com/2026/03/26/apple-discontinues-mac-pro/)
35. [Bloomberg — Apple discontinues Mac Pro in favor of Mac Studio (2026-03-26)](https://www.bloomberg.com/news/articles/2026-03-26/apple-discontinues-mac-pro-desktop-in-favor-of-the-mac-studio)
36. [Daring Fireball — Apple discontinues the Mac Pro](https://daringfireball.net/linked/2026/03/26/apple-discontinues-the-mac-pro-with-no-plans-to-bring-it-back)
37. [TechCrunch — Apple raises Mac and iPad prices (2026-06-25)](https://techcrunch.com/2026/06/25/apple-raises-mac-and-ipad-prices-spares-iphone-for-now/)
38. [PBS NewsHour — Apple increases prices blaming memory chip shortage](https://www.pbs.org/newshour/economy/apple-increases-prices-for-macs-and-ipads-blaming-memory-chip-shortage-fueled-by-ai)
39. [MacRumors — Apple has raised prices on 14 products (2026-06-29)](https://www.macrumors.com/2026/06/29/apple-raised-prices-on-14-products/)
40. [9to5Mac — A maxed-out 16-inch MacBook Pro now has a 5-figure price tag (2026-06-29)](https://9to5mac.com/2026/06/29/a-maxed-out-16-inch-macbook-pro-now-has-a-5-figure-price-tag/)
41. [9to5Mac — MacBook Pro now maxes out at $7,349 (2026-03-03)](https://9to5mac.com/2026/03/03/with-the-latest-chips-the-macbook-pro-now-maxes-out-at-7349/)
42. [Tom's Guide — MacBook Pro M5 Pro and M5 Max announced, prices](https://www.tomsguide.com/computing/macbooks/macbook-pro-m5-pro-and-m5-max-announced-price-release-date-specs-and-more)
43. [The Register — Apple jacks up MacBook pricing with M5 Pro/Max debut (2026-03-03)](https://www.theregister.com/2026/03/03/apples_m5_pro_max_macbooks/)
44. [Daring Fireball — Apple also announces iMac with M6 (2026-10-27)](https://daringfireball.net/linked/2026/10/27/apple-also-announces-imac-with-m6)
45. [9to5Mac — New M6 Macs buck Apple's second wave of price hikes (2026-10-27)](https://9to5mac.com/2026/10/27/new-m6-macs-buck-apples-second-wave-of-price-hikes/)
46. [Macworld — iMac gains M6 chip](https://macworld.com/article/3270546/imac-gains-m6-chip-and-performance-boost-but-little-else-changes.html)
47. [Macworld — M6 deep dive: brilliant 2nm design, short on bandwidth (2026-10-07)](https://www.macworld.com/article/3252009/m6-deep-dive-a-brilliant-2nm-design-held-back-by-bandwidth.html)
48. [MacRumors — M6 MacBook Pro expected this year with Apple's first 2nm chip (2026-06-25)](https://macrumors.com/2026/06/25/m6-macbook-pro-2026/)
49. [MacRumors — OLED display coming to M6 Pro/Max MacBook Pro (2025-11-10, superseded rumor)](https://www.macrumors.com/2025/11/10/oled-display-m6-pro-max-macbook-pro/)
50. [TechTimes — Apple skips M6 Pro for M7 (relaying Bloomberg, 2026-07-04)](https://www.techtimes.com/articles/319690/20260704/mac-buyers-face-18-month-pro-chip-gap-apple-skips-m6-pro-m7-ai-push.htm)
51. [TechPowerUp — Apple launches new Mac mini featuring M6 and M5 Pro](https://www.techpowerup.com/351921/apple-launches-new-mac-mini-featuring-m6-and-m5-pro)
52. [MacStories — M5 Ultra Mac Studio review: the dream Mac for local AI agents](https://www.macstories.net/stories/m5-ultra-mac-studio-review-the-dream-mac-for-local-ai-agents/)
53. [AppleInsider — RDMA over Thunderbolt 5 for Mac clusters (2025-12-20)](https://appleinsider.com/articles/25/12/20/ai-calculations-on-mac-cluster-gets-a-big-boost-from-new-rdma-support-on-thunderbolt-5)
54. [arXiv 2609.18066 — Fine-tuning LLMs on Apple Silicon with RDMA over Thunderbolt](https://arxiv.org/pdf/2609.18066)
55. [Tom's Hardware — DGX Spark price raised to $4,699](https://www.tomshardware.com/desktops/mini-pcs/nvidia-dgx-spark-gets-18-percent-price-increase-as-memory-shortages-bite-founders-edition-now-usd4-699-up-from-usd3-999)
56. [NVIDIA Developer Forums — 2/23/2026 price change announcement](https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713)
57. [ServeTheHome — DGX Spark 64GB launched and 128GB GB10 price increases (2026-10-03)](https://servethehome.com/nvidia-dgx-spark-64gb-launched-and-big-128gb-gb10-price-increases)
58. [Tom's Hardware — Framework raises desktop prices, 128GB up $460 (Jan 2026)](https://www.tomshardware.com/desktops/gaming-pcs/diy-pc-maker-framework-finally-succumbs-to-ram-apocalypse-is-raising-prices-on-its-desktops-now-starts-at-usd1-139-with-32gb-128gb-up-usd450)
59. [Phoronix — Framework Desktop with Ryzen AI Max+ PRO 495 starts at $6,799](https://www.phoronix.com/news/Framework-Desktop-Gorgon-Halo)
60. [Framework blog — 192GB Framework Desktop open for pre-order (2026-09-30)](https://frame.work/blog/192gb-framework-desktop-open-for-pre-order)
