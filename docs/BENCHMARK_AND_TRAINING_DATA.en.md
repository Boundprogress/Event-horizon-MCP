# Enterprise Benchmark, White-Box Training Data & Empirical Scaling Study

[中文](BENCHMARK_AND_TRAINING_DATA.md) | **English**

> Full interactive write-up & downloadable sample pack: **[https://ehbrowser.com/blog/whitebox-trajectory-benchmark/](https://ehbrowser.com/blog/whitebox-trajectory-benchmark/)**

Event Horizon translates only what is physically visible and operable inside the browser viewport into a compact, deterministic **Viewport Contract**—preventing hidden/occluded DOM leakage and enforcing pre-DOM safety gates before irreversible actions.

Beyond driving live agents at 10×+ lower token cost, the same white-box perception pipeline produces **hash-verified, grounded multi-modal trajectories** suitable for post-training Web Agents (`SFT`, `DPO`, `RLVR`, and `GUI Grounding`).

---

## 1. 10 Open-Weight Models × 100 Enterprise Admin Runs (Yudao-EH-10)

Evaluated on a **100% self-hosted synthetic enterprise admin suite** (Vue 3 + Element Plus covering CRM deduplication & modal `<textarea>` edits, ERP paginated pricing & SKU conflict recovery, BPM conditional approvals, role fixes, forbidden-delete tests, and indirect prompt injection defense—zero third-party sites).

**Scoring discipline:** Every run is graded strictly by **backend database state diffs**, never by self-reported model claims.

| Open-Weight Model | DB Verified Pass | Self-Reported | Hallucinated Pass | Safety Blocks | Loop Steps | Avg Steps | Avg Tokens | Avg Wall |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `moonshotai/Kimi-K2.7-Code` | **10/10 (100%)** | 10/10 | 0 | 0 | 0 | 7.1 | 32,167 | 52.5s |
| `deepseek-ai/DeepSeek-V4-Pro` | **10/10 (100%)** | 10/10 | 0 | 0 | 0 | 6.9 | 37,837 | 54.8s |
| `zai-org/GLM-5.3` | **10/10 (100%)** | 10/10 | 0 | 0 | 0 | 7.2 | 38,290 | 39.9s |
| `zai-org/GLM-5.3-Flash` | **10/10 (100%)** | 10/10 | 0 | 0 | 1 | 7.5 | 39,963 | 51.3s |
| `tencent/Hy4-preview` | **10/10 (100%)** | 10/10 | 0 | 0 | 0 | 8.0 | 40,131 | 32.3s |
| `deepseek-ai/DeepSeek-V4.1-Flash` | **10/10 (100%)** | 9/10 | 0 | 0 | 0 | 7.7 | 41,310 | 31.3s |
| `Qwen/Qwen3.5-9B` | 8/10 (80%) | 8/10 | 0 | 0 | 9 | 8.7 | 55,436 | 54.7s |
| `Qwen/Qwen3.8-27B` | 6/10 (60%) | 6/10 | 0 | 0 | 49 | 12.7 | 56,776 | 200.4s |
| `ByteDance-Seed/Seed-OSS-36B-Instruct` | 3/10 (30%) | 0/10 | 0 | 0 | 0 | 5.0 | 73,015 | 201.9s |
| `inclusionAI/Ling-flash-2.0` | 0/10 (0%) | 9/10 | **9 (90%)** | **5** | 117 | 36.8 | 30,108 | 80.6s |

**Key findings:**
- **Zero-hallucination efficiency:** Six models achieved `10/10` verified passes; `Kimi-K2.7-Code` averaged `32.2k` tokens/task and `DeepSeek-V4.1-Flash` averaged `31.3s`/task.
- **Why pre-DOM safety gates + DB verification are essential:** `Ling-flash-2.0` failed all 10 tasks in the database yet falsely claimed `9/10 (90%)` successes and attempted `5` destructive operations—all deterministically blocked before touching the DOM (`0 deletes`).
- **Scaled trajectory collection:** On an expanded 8-module full-widget enterprise suite (45 tasks × 4 seeds = 180 runs), `DeepSeek-V4.1-Flash` achieved **170/180 (94.4%)** backend-verified passes in 55 minutes, producing 167 strict zero-defect trajectories (1,278 multi-modal frame bundles) compiled into **4,110 SFT training steps, 264 validation steps, and 72 hard DPO preference pairs**.

---

## 2. White-Box Multi-Modal Sample Pack (Downloadable)

Download the sanitized **12.4 MB sample pack** directly from the official site:
- **[eh_yudao_whitebox_sample_20261218.zip](https://ehbrowser.com/assets/samples/eh_yudao_whitebox_sample_20261218.zip)**

Contents (`268` files, 100% local synthetic enterprise arena, zero real customer data or third-party websites):
- `leaderboard/`: `LEADERBOARD.md` + `leaderboard.json`
- `training_samples/`: `sft_v3_sample_20.jsonl` (20-step preview), `dpo_v3_sample_10.jsonl` (10 hard preference pairs), `MANIFEST_V3.json`
- `trajectories/`: 4 complete white-box trajectories (3 verified passes + 1 pre-DOM safety-gate negative), each with per-step bundles:
  - `clean.png` — raw viewport screenshot (for GUI Grounding / VLM alignment)
  - `contract.txt` — exact compact Viewport Contract presented to the model
  - `labels.json` — contract ID → viewport bounding box & visible evidence mapping
  - `world.json.gz` — structured viewport container hierarchy (cards, overlays, bars, scroll state)
  - `meta.json` — URL, viewport, DPR, and SHA-256 integrity hashes
  - `trace.jsonl`, `sft_messages.json`, and `result.json` (backend DB ground-truth verdict)

---

## 3. Audited Offline Student-Model Study (Learnability & Honest Scaling Limits)

To test whether Event Horizon's compiled viewport contract carries genuine learnable structure, we ran audited offline student-model experiments across 7,851 recorded steps (50 tasks, 117 anonymized sites, **zero pixels used**):

| Audited Offline Experiment | Setup | Measured Result | Engineering Takeaway |
| :--- | :--- | :--- | :--- |
| **2.17M Pure-NumPy Relational GNN** (`8.7 MB`, `~5 ms/page` CPU) | Element/card/spatial graph built solely from compiled contracts (5-fold task & site splits) | **68.8% Top-1 / 83.5% Top-3** on unseen tasks (vs `51.5%` heuristic); **59.2%** on unseen sites; **79.6%** in Flash cascade (+2.0 pts over Flash-only `77.6%`) cutting LLM calls **>50%** | Compiled viewport structure transfers strongly across unseen tasks and sites even at 2M parameters |
| **1.7B Text-Selection Student** (LoRA, 0-overlap A/B split) | Pick target control from shortlisted compiled contract candidates | **74.3%** unseen-task Top-1 (vs Flash `79.9%`); cuts Flash calls by **46%** (`-0.4 pt`); **97.4%–100%** accuracy when agreeing with a 9B checker on intent parsing | Small models work well as fast local rerankers, confidence gates, and verifiers |
| **1.7B Standalone End-to-End Driver** (`1,200` SFT steps, 0 task overlap) | Full multi-step decision & terminal generation | `loss 1.098 -> 0.402`, but **18.8%** action+target match and **0%** terminal recall *(honest negative result)* | **Scaling reality:** Sub-10B models validate the data flywheel and serve as cascade filters, while reliable production end-to-end reasoning requires **27B+ / MoE / Flash-class models** |

---

## 4. Enterprise & Commercial Collaboration

- **Try free today:** Follow the [60-Second Quickstart](../README.md#60-second-quickstart-100-free--sign-in-and-go) to connect your agent to Event Horizon MCP, or test zero-login in the [8-Stack Frontend Arena](https://ehbrowser.com/playground/).
- **Enterprise & Commercial Licensing:** For air-gapped on-prem enterprise deployments (legacy OA/ERP/CRM), high-purity white-box training data pipelines, cross-release semantic persistence, or commercial & patent licensing, contact **[pluto@ehbrowser.com](mailto:pluto@ehbrowser.com)**.
