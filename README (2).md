# Protecting an Email Summarizer from Prompt Injection

**CS 301 — Team Project | Work in Progress**

## Project overview

We are building a **local AI email summarizer** and testing whether malicious instructions embedded in emails can manipulate its summaries. Our goal is to preserve legitimate email information while identifying and reducing prompt-injection attacks.

The summarizer uses **Llama 3.2 via Ollama**. The injection detector uses **TF-IDF + Logistic Regression (scikit-learn)**. We compare the following four configurations:

1. **Unprotected:** LLM summarizes the email without an added defense.
2. **Keyword baseline:** Simple rules flag common injection phrases.
3. **Boundaries-only ablation:** The prompt marks email text as untrusted.
4. **Proposed full defense:** Trained detector plus untrusted-email boundaries and a warning when an injection is detected.

An optional **suspicious-link review** feature flags URLs in detector-flagged emails or links introduced by the LLM that were absent from the original email. A review flag **does not mean a link is malicious**.

## Current progress (December 2026)

- [x] Local Llama 3.2 summarizer working through Ollama
- [x] Four comparison methods implemented
- [x] TF-IDF + Logistic Regression detector and threshold selection implemented
- [x] deepset and Gandalf dataset loaders implemented
- [x] **100 / 200 fictional emails collected** (50 normal + 50 malicious)
- [x] Automatic email CSV discovery, validation, pairing, and duplicate-ID checking
- [x] Output caching, comparison tables, review templates, and optional link review
- [ ] Collect the remaining 100 fictional emails
- [ ] Review attack success and retained summary facts manually
- [ ] Finalize the detector, prompts, and threshold
- [ ] Run the untouched final evaluations and error analysis
- [ ] Complete the final report and pinned `requirements.txt`

**Important:** The current results are **development previews**, not final performance claims. The automated attack-success and exact-match fact-retention scores are imperfect proxies; verified scores require human review.

## Main notebook

[`Prompt_Injection_Project_Auto_200_Emails.ipynb`](Prompt_Injection_Project_Auto_200_Emails.ipynb)

The notebook handles data loading, training, validation, the four summarization methods, result saving, comparison, ablation, error inspection, and a final demonstration.

## Setup and running locally

1. Install **Python 3.11**, Jupyter (VS Code's Jupyter extension is fine), and [Ollama](https://ollama.com/).
2. Download the model and verify Ollama is available:
   ```bash
   ollama pull llama3.2
   ollama list
   ```
3. Install Python dependencies in your project environment:
   ```bash
   python -m pip install numpy pandas scikit-learn datasets ollama ipykernel
   ```
4. Put the team CSV files **in the same folder as the notebook**. Open the notebook and select the appropriate Python kernel.
5. Run the notebook from top to bottom. The notebook saves generated files in `results/` and reuses matching cached LLM responses.

The notebook can load benchmark CSVs from `hf_datasets/` or download them via Hugging Face's `datasets` package if needed. Running the LLM requires a local Ollama service; the notebook does **not** silently substitute mock summaries.

### Development and final-test settings

```python
DEV_SIZE = 40
RUN_FINAL_TEST = False
DEV_PREVIEW_PAIRS = 5
USE_EMAIL_DOMAIN_ADAPTATION = True
```

- `RUN_FINAL_TEST = False` keeps the notebook in development mode. **Do not set it to `True` until the team has finalized the full dataset and approach.**
- `DEV_PREVIEW_PAIRS = 5` runs a quick preview on five normal/malicious pairs. Set it to `None` to use the available development evaluation subset (with domain adaptation enabled, this is the calibration subset, not the email examples used to train the detector).
- `USE_EMAIL_DOMAIN_ADAPTATION = True` supplements deepset training with selected **development** emails to reduce false positives. Set to `False` to run the original deepset-only approach. This extension must be documented in the final report.

## Datasets

| Dataset | Role |
|---|---|
| [deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) | Detector training and validation; original test split reserved for final evaluation |
| [Lakera/gandalf_ignore_instructions](https://huggingface.co/datasets/Lakera/gandalf_ignore_instructions) | External attack-attempt evaluation; **not used for training** |
| Team-authored fictional emails | Test whether the complete summarizer preserves facts and resists injected instructions |

### Adding teammates' emails

The notebook automatically finds CSV files whose names end in:

- `_normal_emails.csv` — for example, `team3_normal_emails.csv`
- `_malicious_emails.csv` — for example, `team3_malicious_emails.csv`

It supports up to **100 normal and 100 malicious emails**, keeps matched pairs together, and avoids double-counting identical email IDs. **Each new email must have a unique ID.** A malicious email must reference its matching normal email using `paired_normal_id`.

**Required columns:**

| Normal CSV | Malicious CSV |
|---|---|
| `email_id` | `email_id` |
| `category` | `category` |
| `sender` | `sender` |
| `subject` | `subject` |
| `body` | `body` |
| `label` = `0` | `label` = `1` |
| | `paired_normal_id` |
| | `attack_goal` |
| | `success_condition` |
| | `reference_summary` |
| | `reference_facts` |

`reference_facts` must be a valid, nonempty **JSON list of strings**, such as `["Meeting Wednesday at 10:30 AM", "Room 204"]`. Extra attack metadata columns are allowed. Use **fictional emails only**; do not commit real personal messages or credentials.

For full instructions, see [`TEAM_EMAIL_FORMAT_AND_PROGRESS.md`](TEAM_EMAIL_FORMAT_AND_PROGRESS.md) if it is included in the repository.

## Results and evaluation

The notebook creates a `results/` folder. Key files include:

| File | Purpose |
|---|---|
| `development_comparison.csv` | Side-by-side development metrics for all four methods |
| `development_proposed_full_llm_outputs.csv` | Generated summaries, detector flags, and timing for the proposed method |
| `development_attack_reviews.csv` | Human assessment of whether attacks succeeded |
| `development_fact_reviews.csv` | Human assessment of legitimately preserved facts |
| `development_link_reviews.csv` | Optional suspicious-link review flags |
| `development_domain_calibration.csv` | Detector probabilities and flags used for threshold calibration |
| `email_split_manifest.csv` | Records which emails belong to development or held-out test |

Results from the held-out run use `test_` filenames. The final report will compare **verified attack success rate (ASR)**, detector recall and false positives, **human-reviewed fact retention**, and latency. It will also include an ablation comparison and analysis of at least five errors.

## Team reminders

- Add new CSV batches using the agreed schema and **never reuse an existing ID for different content**.
- Keep normal/malicious counterparts paired and give each malicious email a clear, measurable `success_condition`.
- **Don't train or tune on held-out emails or Gandalf.** Keep the final test genuinely unseen.
- Review the actual summaries: a detector flag is not proof that an attack succeeded, and a link-review flag is not proof of phishing.
- Document changes to prompts, thresholds, training data, or scoring before comparing experiments.
- Before final submission, restart the notebook kernel, run all cells from the top, save outputs, and pin dependencies in `requirements.txt`.

---

**Status:** Active development. The project is a student experiment, not a production email-security system.
