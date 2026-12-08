# CIS 531 / 731 — Generative AI Kit Interaction Audit Log (`GenAI.pdf`)

* **Assignment:** PS 11 (Ethics, Data Storytelling, & Dashboards)
* **Kit Version:** Generative AI Project Kit v3.3 (CIS 531/731 Project Tollbooth)
* **Date:** 2026-12-07
* **Track:** VDB Corpus Track (CIS 731 Custom 8-Class Ontology) | **Upstream MP 10:** Skipped (Anchored to MP 9 + PS 8)

---

## 1. System Prompt & Tollbooth Compliance Attestation
* **Tollbooth 1 (Anti-Spooning Stick):** No gold-standard labels (`source=gold`) were generated or modified by the AI. All 50 gold records (`gold_raw.jsonl` / `gold_adjudicated.jsonl`) and partner IAA metrics ($n=20$ overlap, $\kappa = 0.8286$) were human-adjudicated prior to PS 11.
* **Tollbooth 2 (Systems Thinking Carrot):** Every quantitative claim, confusion-matrix cell, AUC value, Macro-F1 confidence interval, and cohort MSE in `ps11_memo.md` and `ps11_dashboard.ipynb` was synthesized exclusively from student-provided artifacts:
  * `mp9/report.md`, `mp9/mp9.ipynb`, `mp9/gold_raw.jsonl`
  * Regional multi-modal evaluation plots (`regional_roc_curves.jpg`, `regional_confusion_matrix.png`)
  * Student PS 11 / HW 12 Ethics Audit & Security & 5-View Storyboard slides

---

## 2. Turn-by-Turn Interaction Summary
1. **Turn 1 (Intake & Dependency Check):** Student supplied `ps11_ethics_storytelling_dashboards.md` and `generative_ai_kit_v3.md`. Assistant initiated the PS 11 intake gate requesting PS 4 coordinates, team composition, PS 8 provenance table, and upstream metrics.
2. **Turn 2 (MP 9 Grounding & Skipped-MP 10 Bridging):** Student noted MP 10 was skipped and uploaded `gold_raw.jsonl`, `mp9.ipynb`, and `report.md`. Assistant bridged the skipped MP 10 dependency using MP 9's bootstrap CIs, $P@k$/$\text{Recall}@k$, and cohort convolutions, and requested PS 8 provenance and regional metrics.
3. **Turn 3 (Regional Metrics & Artifact Verification):** Student uploaded `regional_roc_curves.jpg` (Macro AUC = `0.881`) and `regional_confusion_matrix.png`. Assistant confirmed Workspace permissions were unnecessary and requested the remaining PS 8 provenance/storyboard notes.
4. **Turn 4 (Ethics & Storyboard Grounding):** Student uploaded PS 11/HW 12 Ethics Audit and Security & 5-View Storyboard slides (`license_class` assignments, zero-lyric token footprints, 1.37% `dsp_imputed`, Southern AAE slang mitigation, 3-layer prompt-injection defense, and 5 storyboard views).
5. **Turn 5 (Deliverable Compilation & Rubric Verification):** Student requested proper `.md`, `.ipynb`, and `.pdf` deliverable files and a final PS 11 requirement check. Assistant generated `ps11_memo.md`, `ps11_dashboard.ipynb`, and `GenAI.pdf`, and executed a line-by-line rubric audit.

---

## 3. Verification Checklist (For Grader Check by Hand or Automatically)
* [x] `license_class` verified in `{"public_domain", "instructor_provided"}` (zero Yelp/SEC data).
* [x] Zero verbatim song lyrics or copyrighted text persisted or rendered in memo or dashboard.
* [x] Ecological fallacy, 1990s cassette survivorship bias, 1.37% `dsp_imputed`, and regional/dialect slice disparities documented concretely.
* [x] Prompt-injection (regex sanitization + cosine gate) and hallucination (citation + temperature scaling) mitigations specified.
* [x] Dashboard prototype uses Okabe-Ito colorblind-safe palette, direct labels, 95% CIs, and includes the Limitations & Provenance panel.