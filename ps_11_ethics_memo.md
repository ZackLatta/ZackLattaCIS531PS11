# PS 11: Ethics, Data Storytelling, & Dashboards
**Provenance & Representational-Harm Audit + Audience Dashboard Specification**

**Track:** VDB Corpus Track (CIS 731 Custom 8-Class Ontology) | **Git Tag:** `ps11-submission` | **Upstream Anchor:** MP 9 + PS 8 (MP 10 Skipped)

---

## 1. Provenance, Rights, and Privacy Audit

### Source Provenance & `license_class` Compliance
All ingested datasets strictly adhere to course provenance constraints (`license_class` $\in \{\texttt{public\_domain}, \texttt{instructor\_provided}\}$; zero Yelp review or SEC-filing records):
* **`public_domain`:** Artist identifiers, release years, and catalog metadata sourced from **MusicBrainz** and **Wikidata**.
* **`instructor_provided`:** Derived features from **RateYourMusic (`master_ontology_mapped.csv`)**, regional slang lexicons, track-level DSP acoustic scalars, and 768-dimensional dense embedding vectors.

### Broadcast Terms of Use & Zero-Lyric Compliance
Because this project executes on the static **VDB Corpus Track** rather than live radio capture, broadcast stream terms-of-use and call-in speech audio are out of scope (N/A). To prevent unauthorized copyright reproduction, `app.py` and `main.py` strip raw lyrics and persist only non-reconstructible token footprints, DSP scalars, and RYM trope descriptors.

### PII Classes, Redaction Method, and Retention Policy
* **PII Classes:** Public artist stage names and macro-region tags (`East Coast`, `West Coast`, `South`, `Midwest`) are retained solely as public catalog identifiers. Zero private listener, caller, or user-account PII is collected or stored.
* **Redaction Method:** All incoming text fields pass through an **Input Regex Sanitization** layer that strips control characters, prompt-injection payloads, and raw text snippets prior to vectorization or LLM inference.
* **Retention & Deletion Policy:** Raw source text is processed transiently in memory to compute token footprints and 768-d vectors, then immediately discarded. Only sanitized metadata, derived numeric features, and the 50-row adjudicated gold set (`gold_adjudicated.jsonl`) are persisted in version control.

---

## 2. Representational Harm and Generational Claims

### Ecological-Fallacy Risk
Release-year cohorts (`1990s`, `2000s`, `2010s`, `2020s`; $N=1,200$ silver-labeled chunks stratified at 300 chunks/decade) measure longitudinal shifts in **artist catalog production**, not listener or neighborhood demographics. To prevent demographic over-claiming, every dashboard axis, title, and caption explicitly labels **"Catalog Production Frequency"**.

### Survivorship and Selection Bias
Streaming Content Delivery Networks (CDNs) systematically under-represent 1990s regional cassette-only releases, biasing historical catalog recall toward digitized major-label discographies. Furthermore, rather than silently dropping the **1.37%** of tracks lacking audio previews, the ingestion pipeline imputes missing DSP features and surfaces an explicit boolean flag (`dsp_imputed = True`) so curators can audit imputed predictions.

### Dialect & Regional Slice Disparity (VDB Equivalent of ASR WER Disparity)
Because this VDB pipeline operates on text/DSP metadata without live ASR transcription, ASR word-error rate (WER) is N/A. However, slice evaluation reveals two concrete representational disparities:
1. **Vernacular Erasure:** Dense-only semantic retrieval under-performs on heavy Southern African American English (AAE) vernacular. Pairing dense vectors with a **region-congruent slang index** recovers local idioms missed by standard subword tokenizers.
2. **Regional Discrimination Gap:** Across the 4-region multi-modal evaluation (overall Macro AUC = **0.881**), discrimination is lower for **Midwest (AUC = 0.863)** and **West Coast (AUC = 0.870)** slices than for **East Coast (AUC = 0.902)** and **South (AUC = 0.889)**, driven by cross-regional stylistic overlap (e.g., 293 West Coast and 301 South tracks misclassified as Midwest).

---

## 3. LLM and Pipeline Risks

1. **Prompt Injection via Track Titles and Metadata:**
   * *Risk:* Adversarial instructions embedded inside scraped artist names, track titles, or RYM trope descriptors could hijack few-shot or RAG classification prompts.
   * *Mitigation:* A two-stage local defense: (1) **Input Regex Sanitization** strips instruction-like delimiters and control sequences from metadata, followed by (2) a local **Cosine Gate** ($\tau = 0.75$) that rejects out-of-domain queries prior to any external LLM API call.
2. **Hallucinated Trope Attribution:**
   * *Risk:* Conditioning an LLM on noisy top-$k$ retrieved neighbors—evidenced by Macro-F1 dropping from **0.5974** at $k=5$ to **0.4720** at $k=10$ due to cross-genre neighbor dilution—can induce fabricated trope labels or overconfident rationales.
   * *Mitigation:* **Provenance & Calibration Enforcement**—the decoder is constrained to the closed 8-class PS 6 ontology, must cite retrieved neighbor IDs from `mp9_exemplar_pool.jsonl`, and applies **temperature scaling** so predicted probabilities align with empirical accuracy.

---

## 4. Audience, Decision, and Storyboard

* **Target Audience:** Music catalog curators and ML data-quality engineers managing automated metadata tagging.
* **Concrete Decision:** Determine which automated trope and regional predictions can be auto-published vs. routed to human adjudicators for manual review, and calibrate the cosine-gate threshold ($\tau$) for incoming catalog batches.
* **One-Sentence "So What":** Grounding few-shot RAG classification in region-aware slang indexing and calibrated confidence thresholds doubles Macro-F1 over fixed prompting (**0.5974** vs. **0.2976**) while flagging low-confidence Southern/Midwest dialect slices and missing-preview records for targeted human review.

| View | Analytical Question | Visual Encoding & Wilke Part II Design | Source Columns (`MP 9` / `PS 8` Artifacts) | Refresh Cadence |
| :--- | :--- | :--- | :--- | :--- |
| **1. Hybrid Retrieval** | Which metadata and lexical signals support a track's retrieved neighbors without exposing lyrics? | Lyric-redacted evidence table displaying DSP scalars, slang tags, and cosine similarity (direct text, zero raw lyrics). | `id`, `artist`, `text` (sanitized RYM descriptor), `dsp_imputed`, `slang_tags`, `cosine_sim` (`mp9_exemplar_pool.jsonl`) | Per batch ingestion |
| **2. Guardrail Gate** | How does cosine threshold $\tau$ trade off valid query pass-rate against prompt-injection/OOD leakage? | Dual-curve threshold chart (Okabe-Ito colorblind-safe palette) with direct cutoff annotation ($\tau = 0.75$) and shaded uncertainty band. | `cosine_sim`, `gate_passed`, `regex_flagged` (guardrail telemetry log) | On threshold or model update |
| **3. Classifier & CIs** | Where does regional/trope classification confuse classes, and how reliable is RAG ($k=5$) vs. MP 7 baseline? | Side-by-side 4x4 regional confusion matrix (sequential blues, direct cell counts) + Macro-F1 dot-and-whisker 95% bootstrap CIs. | `y_true`, `y_pred`, `macro_region`, `f1_ci_low`, `f1_ci_high` (`results.json`, `gold_adjudicated.jsonl`) | Per model evaluation run |
| **4. Cohort Drift** | How has catalog production frequency shifted from the 1990s to 2020s across smoothing vs. learned 1-D convolutions? | Multi-series line chart (`1990s`–`2020s`) comparing PyTorch `Conv1d` ($\text{MSE} = 0.000016$) vs. $[0.25, 0.50, 0.25]$ smoothing with 95% CI ribbons and direct endpoint labels. | `release_decade`, `trope_label`, `freq_raw`, `freq_smooth`, `conv1d_pred`, `drift_ci` (`silver_labeled.jsonl`, `results.json`) | Quarterly / per catalog snapshot |
| **5. ECE & Power** | Are temperature-scaled confidence scores well-calibrated, and how does sample size $n$ shrink CI width? | 10-bin reliability diagram (diagonal reference + direct callout comparing gold $n=50$ CI width $\pm 0.140$ vs. silver $N=1,200$ CI width $\pm 0.028$). | `conf_bin`, `empirical_acc`, `mean_conf`, `sample_n`, `ci_width` (`gold_adjudicated.jsonl`, `silver_labeled.jsonl`) | Per calibration / annotation audit |

---

## 5. Dashboard Prototype and Limitations Panel

* **Prototype Description:** Implemented as a self-contained Jupyter notebook (`ps11_dashboard.ipynb`) using pinned CPU libraries (`matplotlib`, `numpy`, `pandas`) that loads `results.json` and `gold_adjudicated.jsonl` (with deterministic fallback arrays matching the verified MP 9 and regional evaluation artifacts).
* **Reproducibility Evidence:** Verified via **Kernel $\rightarrow$ Restart & Run All** inside the pinned CPU DevContainer (Python 3.10.22, 12 vCPUs) with zero external network calls and deterministic execution.
* **Limitations and Provenance Panel:** Rendered in the final notebook cell, explicitly surfacing: (1) source datasets and `license_class` tags (`MusicBrainz/Wikidata = public_domain`; `RYM/Slang/DSP/768-d = instructor_provided`), (2) 95% bootstrap CIs and small-$n$ ($n=50$ gold, $\kappa = 0.8286$) uncertainty bounds, (3) known biases (1990s cassette survivorship skew, 1.37% `dsp_imputed` preview rate, Southern AAE / Midwest slice disparity), and (4) the UTC refresh timestamp.

---

## 6. GenAI Audit

Synthesized using the **CIS 531/731 Generative AI Kit (v3.3 Tollbooth Procedure)**. All ethics audit findings, regional AUC/confusion-matrix counts, and MP 9 F1/MSE/$\kappa$ metrics were derived exclusively from student-supplied artifacts (`report.md`, `mp9.ipynb`, `gold_raw.jsonl`, regional evaluation plots, and PS 11/HW 12 storyboard slides). Full interaction log is archived in `GenAI.pdf`.