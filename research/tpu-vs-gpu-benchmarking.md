# TPU vs NVIDIA GPU Benchmarking — Research Summary
_Date compiled: 2026-04-30_

## Executive summary
- On a chip-vs-chip basis, Google's TPU v4 was reported to be 1.2x–1.7x faster and use 1.3x–1.9x less power than the contemporaneous NVIDIA A100 in the ISCA 2023 paper, but the comparison did not include H100, which shipped after TPU v4 [Jouppi2023].
- NVIDIA H100 retained the system-level training lead in MLPerf Training v4.0: 11,616 H100s trained GPT-3 175B to the reference checkpoint in ~3.4 minutes, while a 6,144-chip TPU v5p submission finished the same benchmark in ~11.77 minutes [MLPerfTraining4.0Nvidia][SpectrumIEEE2024].
- Per-GPU, NVIDIA Blackwell (B200/GB200) roughly doubled H100 performance on GPT-3 175B pre-training and delivered 2.2x on Llama-2-70B LoRA fine-tuning at 1,000 W TDP per GPU in MLPerf Training v4.1 [MLPerfTraining4.1Nvidia].
- Google Trillium (TPU v6e) achieved 99% weak-scaling efficiency in MLPerf 4.1 GPT-3 training and was reported by Google to deliver up to 1.8x better performance-per-dollar than TPU v5p, with a 45% lower cost-to-train at matched accuracy [TrilliumMLPerf4.1].
- In MLPerf Inference v5.0 (April 2025), GB200 NVL72 delivered up to 3.4x higher per-GPU server-mode throughput than an 8-way H200 system on Llama-3.1-405B and ~3x on Llama-2-70B (8-GPU B200: 98,443 tokens/s server vs. H200: 33,072 tokens/s); Trillium showed 2.9x throughput over TPU v5e on Llama-2-70B [MLPerfInference5.0Nvidia][MLPerfInference5.0]. 
- Public Google Cloud list pricing places TPU v5p around $4.20/chip-hour on-demand, TPU v5e at ~$1.20/chip-hour, and Trillium starting near $2.70/chip-hour on-demand (down to ~$1.22 with a 3-year commit), enabling the cost-per-train arguments above [GCPTPUPricing][IntrolTPUv6e]. 
- H100 SXM list prices remain in the $25K–$40K range per GPU and AWS P5 (8x H100) on-demand reached roughly $3.90/GPU-hour after mid-2025 cuts; Hopper full-system TDP (DGX H100, 8 GPUs) is rated at 10.2 kW [IntuitionLabsH100][NvidiaDGXH100][ArxivH100Power2025].
- TPU v4 deployments were reported in 2023 to use ~3x less energy and produce ~20x less CO2e than contemporary on-prem DSAs; Trillium is reported to deliver a 67% energy-efficiency improvement vs. v5e — single-source vendor claim flagged accordingly [Jouppi2023][TrilliumGA].

## Scope and methodology
This summary compares Google Cloud TPU generations v4, v5e, v5p, and v6e (Trillium) against NVIDIA Hopper-class (A100 reference, H100, H200) and Blackwell-class (B200, GB200 NVL72) GPUs, on training and inference workloads, with emphasis on:
- LLM pre-training (GPT-3 175B, Llama 3.1 405B) and fine-tuning (Llama 2 70B LoRA).
- LLM and generative inference (Llama 2 70B, Llama 3.1 405B, Mixtral 8x7B, Stable Diffusion XL).
- Recommender (DLRMv2) and image-generation training.
- Cloud cost-per-chip-hour and reported perf-per-dollar; perf-per-watt where vendor or MLPerf power data exists.

Primary sources: peer-reviewed papers (ISCA 2023 TPU v4), MLPerf Training v4.0/v4.1/v5.0 result rounds, MLPerf Inference v5.0, and vendor whitepapers from Google Cloud and NVIDIA. Industry analyses are used only for context, not load-bearing claims.

Important caveats: MLPerf submissions vary in scale and software stack, so per-chip and per-system comparisons are not always apples-to-apples. NVIDIA submissions used B200 at 1,000 W TDP. Vendor blogs select favorable baselines (e.g., Trillium-vs-v5e). On-demand cloud pricing changed multiple times across 2024–2025.

## Performance findings

### Training
- TPU v4 (ISCA 2023): "1.2x–1.7x faster and uses 1.3x–1.9x less power than the NVIDIA A100"; the v4 supercomputer scales to 4,096 chips and is ~10x faster than v3 overall; SparseCores accelerate embedding-heavy models 5x–7x at <5% area/power [Jouppi2023].
- MLPerf Training v4.0 (June 2024) — GPT-3 175B time-to-train at the reference checkpoint:
  - 11,616-GPU H100 system: ~3.4 minutes [MLPerfTraining4.0Nvidia][SpectrumIEEE2024].
  - 6,144-chip TPU v5p: 11.77 minutes [SpectrumIEEE2024][MLCommons2024].
  - At iso-scale (2,048 chips) Trillium beat v5p 29.6 min by ~2 minutes (~8%) [SpectrumIEEE2024].
- MLPerf Training v4.0 — Stable Diffusion: 1,024 H100s ~1:26; 1,024 TPU v5p ~2:26 [SpectrumIEEE2024].
- MLPerf Training v4.1 (Nov 2024) — per-GPU uplift of B200 vs. H100:
  - GPT-3 175B pre-training: ~2.0x per GPU (B200 64 GPUs vs. H100 256 GPUs comparison) [MLPerfTraining4.1Nvidia].
  - Llama-2-70B LoRA fine-tune: 2.2x [MLPerfTraining4.1Nvidia].
  - DLRMv2 recommender: 1.6x; text-to-image: 1.7x [MLPerfTraining4.1Nvidia].
- MLPerf Training v4.1 — Trillium: up to 1.8x better perf-per-dollar than TPU v5p on the same submission and 99% weak-scaling efficiency over multi-pod multislice deployments; up to 45% lower cost-to-train at matched validation accuracy [TrilliumMLPerf4.1].
- MLPerf Training v5.0 (June 2025) introduced a Llama 3.1 405B pre-training benchmark, replacing GPT-3. NVIDIA Blackwell delivered up to 2.6x higher performance vs. prior gen; CoreWeave submitted GB200 systems at 512–8,192 GPUs; NVIDIA was the only vendor to submit Llama-3.1-405B results [MLPerfTraining5.0][NvidiaMLPerfTraining5.0].
- Trillium GA (Google) reports up to 4x faster training on dense LLMs (Llama-2-70B, GPT3-175B) and 3.8x on MoE vs. TPU v5e — single-source vendor claim [TrilliumGA].

### Inference
- MLPerf Inference v5.0 (April 2025), 8-GPU systems on Llama-2-70B (server / offline tokens/sec):
  - B200 NVL8: 98,443 / 98,858 tokens/s [MLPerfInference5.0Nvidia].
  - H200 NVL8: 33,072 / 34,988 tokens/s [MLPerfInference5.0Nvidia].
  - Implied B200/H200 speedup: ~3x (server) and ~2.8x (offline) [MLPerfInference5.0Nvidia].
- Mixtral 8x7B, 8-GPU, MLPerf Inference v5.0: B200 126,845 vs. H200 61,802 tokens/s server (~2.1x) [MLPerfInference5.0Nvidia].
- Llama 3.1 405B, MLPerf Inference v5.0: GB200 NVL72 delivers up to 3.4x higher per-GPU server-mode throughput than an 8-way H200 system; combined with 9x more GPUs in the NVLink domain it yields up to 30x system-level uplift [MLPerfInference5.0Nvidia].
- Year-over-year Llama-2-70B median scores doubled and best scores improved 3.3x vs. MLPerf Inference v4.0 [MLPerfInference5.0].
- Trillium (Google) MLPerf Inference v5.0: 2.9x throughput on Llama-2-70B and 2.8x on Mixtral 8x7B vs. TPU v5e; 3.5x QPS on SDXL vs. v5e [MLPerfInference5.0][AICompute2025].
- H200 vs. H100 (cross-round comparison): H200 reported 33,000 tok/s on Llama-2-70B, ~40% higher than the fastest H100 v4.1 inference submission for the same model — single-source via NVIDIA blog, flagged [MLPerfInference5.0Nvidia].

### Scaling and interconnect (ICI / NVLink / InfiniBand)
- TPU v4 uses optical circuit switches that comprise <5% of system cost and <3% of system power, enabling reconfigurable topologies at 4,096-chip scale [Jouppi2023].
- TPU v5p (Google docs): up to 8,960-chip pods, ~4,800 Gbps per-chip ICI bandwidth, 96 GB HBM (3x v4); Google reports v5p pods reach ~4.45 exaflop/s [GCPTPUv5p].
- Trillium fabric: up to 100,000-chip Jupiter fabric with 13 Pb/s bisectional bandwidth; 99% weak-scaling efficiency on GPT-3 175B in MLPerf 4.1 [TrilliumMLPerf4.1][TrilliumGA].
- NVIDIA: H100 8-GPU NVLink/NVSwitch nodes; H100 supercomputer scaled to 11,616 GPUs over Quantum-2 InfiniBand for GPT-3 in MLPerf v4.0 [MLPerfTraining4.0Nvidia]. GB200 NVL72 places 72 Blackwell GPUs in a single NVLink domain, enabling the 9x larger coherent fabric vs. an 8-GPU H200 server cited above [MLPerfInference5.0Nvidia].

## Cost findings

### Capex / list-price comparisons (where public)
- H100 SXM modules: ~$25K–$40K per GPU; full 8-GPU servers at ~$200K–$400K; DGX H100 at ~$300K–$450K; H200 8-GPU systems quoted at ~$315K [IntuitionLabsH100].
- Google does not publish a per-chip capex price for TPUs; TPUs are sold as a cloud service, so capex comparisons must be inferred via cloud pricing (below).
- TPU v4 paper notes optical interconnect is <5% of system cost — single-source [Jouppi2023].

### Cloud perf-per-dollar (TPU on GCP vs GPU on GCP/AWS/Azure/CoreWeave)
- Google Cloud on-demand list prices (as cited by industry trackers, 2025): TPU v5e ~$1.20/chip-hour, TPU v5p ~$4.20/chip-hour, Trillium starting ~$2.70/chip-hour on-demand, ~$1.89 (1-yr commit), ~$1.22 (3-yr commit) [GCPTPUPricing][IntrolTPUv6e].
- AWS P5 (8x H100): ~$3.90/GPU-hour on-demand after the mid-2025 ~44% price cut [IntuitionLabsH100].
- Vendor-reported perf-per-dollar:
  - Trillium up to 1.8x better perf-per-dollar than TPU v5p on MLPerf 4.1 GPT-3 training submission [TrilliumMLPerf4.1].
  - Trillium up to 2.5x better training perf-per-dollar (dense LLMs) and 2.1x for inference vs. TPU v5e — vendor blog, single-source [TrilliumGA].
  - Industry analysis claims TPU v6e offers up to 4x better perf-per-dollar vs. H100 for LLM training, recommenders, and large-batch inference — flagged as single-source secondary analysis [IntrolTPUv6e].

### Perf-per-watt and TCO considerations
- NVIDIA H100 SXM TDP: 700 W per GPU; PCIe variant 350 W; DGX H100 (8 GPUs) rated 10.2 kW system TDP [NvidiaDGXH100][ArxivH100Power2025].
- NVIDIA B200 MLPerf v4.1 submissions ran at 1,000 W per-GPU TDP [MLPerfTraining4.1Nvidia].
- TPU v4: chip is ~2.7x better perf/W than TPU v3, and the paper claims 1.3x–1.9x less power per workload than A100 [Jouppi2023]. Google Cloud TPU v4 deployments reportedly use ~3x less energy and ~20x less CO2e than comparable on-prem DSAs — single vendor-paper claim [Jouppi2023].
- Trillium reports a 67% energy-efficiency improvement vs. TPU v5e — single vendor source [TrilliumGA].
- Empirical H100 power study (arXiv 2025) calibrates H100 node-level power models from MLPerf v4.0 power submissions across 9 workloads — useful for TCO modeling [ArxivH100Power2025].

## Caveats and open questions
- No peer-reviewed Google paper for TPU v5p or Trillium exists yet; v5/Trillium technical detail comes from Google Cloud documentation and blogs, which are vendor-aligned and not peer reviewed.
- Direct head-to-head TPU vs. GPU MLPerf comparisons are limited because Google often submits at different scales than NVIDIA, and Google does not always submit every benchmark.
- B200 perf claims at 1,000 W TDP imply higher absolute power; perf-per-watt claims should account for that, but full MLPerf power submissions for Blackwell are limited.
- Cloud perf-per-dollar depends heavily on commit pricing tier, region, network topology, and whether prices are list or negotiated.
- Real-world MFU (model FLOPs utilization) gap matters: secondary analyses claim TPU MFU advantages on certain workloads, but these are not always backed by published MLPerf numbers.
- Trillium GA training claims (e.g., 4x vs. v5e) are vendor single-source and select baselines that flatter Trillium.

## Sources
- [Jouppi2023] Jouppi et al., "TPU v4: An Optically Reconfigurable Supercomputer for Machine Learning with Hardware Support for Embeddings", ISCA 2023. https://arxiv.org/abs/2304.01433 (also dl.acm.org/doi/10.1145/3579371.3589350). Accessed 2026-04-30. Used for v4 vs. A100 perf and power claims, sparse-core speedups, system-cost share of optics, energy/CO2e claims.
- [MLPerfTraining4.0Nvidia] NVIDIA, "Scaling to New Heights: NVIDIA MLPerf Training Results Showcase Unprecedented Performance and Elasticity" / "NVIDIA Sets New Generative AI Performance and Scale Records in MLPerf Training v4.0", 2024. https://developer.nvidia.com/blog/nvidia-sets-new-generative-ai-performance-and-scale-records-in-mlperf-training-v4-0/ . Accessed 2026-04-30. Used for 11,616 H100 GPT-3 ~3.4 min, near-linear scaling.
- [MLPerfTraining4.1Nvidia] NVIDIA, "NVIDIA Blackwell Doubles LLM Training Performance in MLPerf Training v4.1", 2024. https://developer.nvidia.com/blog/nvidia-blackwell-doubles-llm-training-performance-in-mlperf-training-v4-1/ . Accessed 2026-04-30. Used for B200 vs. H100 per-GPU ratios on GPT-3, Llama-2-70B LoRA, recommender, and image generation, plus the 1,000 W TDP figure.
- [TrilliumMLPerf4.1] Google Cloud, "Trillium MLPerf 4.1 training benchmarks", 2024. https://cloud.google.com/blog/products/compute/trillium-mlperf-41-training-benchmarks/ . Accessed 2026-04-30. Used for Trillium 1.8x perf/$, 99% scaling efficiency, 45% lower cost-to-train, v5p comparison.
- [TrilliumGA] Google Cloud, "Trillium TPU is GA", 2024. https://cloud.google.com/blog/products/compute/trillium-tpu-is-ga . Accessed 2026-04-30. Used for Trillium specs (4.7x compute, ICI/HBM/DRAM, 100K-chip Jupiter fabric, 13 Pb/s, 67% energy-efficiency claim, 4x training vs. v5e, 2.5x perf/$ vs. v5p).
- [MLPerfInference5.0] MLCommons, "MLPerf Inference v5.0 Benchmark Results", April 2025. https://mlcommons.org/2025/04/mlperf-inference-v5-0-results/ . Accessed 2026-04-30. Used for new benchmarks (Llama 3.1 405B, Llama 2 70B Interactive, RGAT), 2x median Llama-2-70B improvement, list of submitting hardware including Trillium and B200.
- [MLPerfInference5.0Nvidia] NVIDIA, "NVIDIA Blackwell Delivers Massive Performance Leaps in MLPerf Inference v5.0", 2025. https://developer.nvidia.com/blog/nvidia-blackwell-delivers-massive-performance-leaps-in-mlperf-inference-v5-0/ . Accessed 2026-04-30. Used for 8-GPU Llama-2-70B and Mixtral tokens/s, GB200 NVL72 vs. H200 3.4x and 30x system-level numbers, H200 vs. H100 40% uplift.
- [SpectrumIEEE2024] S. Moore, "AI Training: Newest Google and Nvidia Chips Speed AI Training", IEEE Spectrum, 2024. https://spectrum.ieee.org/ai-training-2669810566 . Accessed 2026-04-30. Used for cross-vendor MLPerf time-to-train numbers (H100 3.44 min, v5p 11.77 min, Trillium vs. v5p 29.6 min, Stable Diffusion 1:26 vs. 2:26).
- [MLCommons2024] MLCommons, "New MLPerf Training Benchmark Results Highlight Hardware and Software Innovations in AI Systems", June 2024. https://mlcommons.org/2024/06/mlperf-training-v4-benchmark-results/ . Accessed 2026-04-30. Used for MLPerf v4.0 round overview, introduction of LLM fine-tuning benchmark, first power submissions.
- [MLPerfTraining5.0] MLCommons, "MLPerf Training v5.0 Benchmark Results", June 2025. https://mlcommons.org/2025/06/mlperf-training-v5-0-results/ . Accessed 2026-04-30. Used for v5.0 round summary (Llama 3.1 405B replacing GPT-3, 201 results, 20 submitters).
- [NvidiaMLPerfTraining5.0] NVIDIA, "NVIDIA Blackwell Delivers up to 2.6x Higher Performance in MLPerf Training v5.0", 2025. https://developer.nvidia.com/blog/nvidia-blackwell-delivers-up-to-2-6x-higher-performance-in-mlperf-training-v5-0/ . Accessed 2026-04-30. Used for the 2.6x uplift claim and CoreWeave GB200 512–8,192 GPU submission scale.
- [GCPTPUPricing] Google Cloud, "TPU Pricing", https://cloud.google.com/tpu/pricing . Accessed 2026-04-30. Used for confirmation of public list pricing structure for TPU v5e, v5p, and Trillium (specific numerical rates corroborated via secondary trackers because the page returned truncated content during fetch).
- [IntrolTPUv6e] Introl, "TPU v6e vs GPU: 4x Better AI Performance Per Dollar Guide", 2025. https://introl.com/blog/google-tpu-v6e-vs-gpu-4x-better-ai-performance-per-dollar-guide . Accessed 2026-04-30. Used as secondary aggregator for Trillium chip-hour pricing tiers and the 4x perf/$ vs. H100 claim — flagged as single-source secondary analysis.
- [IntuitionLabsH100] IntuitionLabs, "NVIDIA AI GPU Prices: H100 ($27K-$40K) & H200 ($315K/8-GPU) Cost Guide", 2025. https://intuitionlabs.ai/articles/nvidia-ai-gpu-pricing-guide . Accessed 2026-04-30. Used for H100 SXM list-price range, 8-GPU server pricing, AWS P5 hourly post-cut.
- [NvidiaDGXH100] NVIDIA, "NVIDIA H100 Tensor Core GPU Architecture Whitepaper / H100 PCIe Product Brief", 2022. https://www.nvidia.com/content/dam/en-zz/Solutions/gtcs22/data-center/h100/PB-11133-001_v01.pdf and https://www.nvidia.com/en-us/data-center/h100/ . Accessed 2026-04-30. Used for H100 SXM 700 W TDP, PCIe 350 W, DGX H100 ~10.2 kW system rating, FP8 transformer-engine claims.
- [ArxivH100Power2025] "Empirically-Calibrated H100 Node Power Models for…", arXiv 2506.14551, 2025. https://arxiv.org/pdf/2506.14551 . Accessed 2026-04-30. Used to corroborate DGX H100 10.2 kW node TDP and confirm MLPerf Training v4.0 power submissions exist (116,646 observations across 9 workloads).
- [GCPTPUv5p] Google Cloud, "Cloud TPU v5p documentation", https://docs.cloud.google.com/tpu/docs/v5p . Accessed 2026-04-30. Used for TPU v5p pod size (8,960 chips), 96 GB HBM, ICI bandwidth.
- [AICompute2025] HPCwire, "MLPerf v5.0 Reflects the Shift Toward Reasoning in AI Inference", 2025. https://www.hpcwire.com/2025/04/02/mlperf-v5-0-reflects-the-shift-toward-reasoning-in-ai-inference/ . Accessed 2026-04-30. Used as secondary corroboration for Trillium 2.9x Llama-2-70B and 3.5x SDXL improvements vs. v5e in MLPerf Inference v5.0.
