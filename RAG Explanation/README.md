# RAG Explainability Model — AML Risk Justification Pipeline

This notebook implements a **Retrieval-Augmented Generation (RAG) pipeline** that produces natural-language risk explanations for AML (Anti-Money Laundering) model outputs. Given a customer ID, it runs SHAP attribution over a pre-trained Isolation Forest, retrieves relevant AML indicators, typologies, and source literature from a knowledge base, constructs a grounded prompt, and calls **Gemini Flash** via Vertex AI to generate a human-readable risk justification (≤ 2000 characters).

---

## Pipeline Overview

```
Customer ID
    │
    ▼
Feature Vector Lookup (CSV)
    │
    ▼
SHAP Attribution (Isolation Forest)
    │
    ▼
RAG Retrieval — Top-N SHAP Features →
    AML Indicators + Typologies + Source Documents
    (from AML Knowledge Library)
    │
    ▼
Prompt Construction (risk-tier-adapted)
    │
    ▼
Gemini Flash 2.0 Lite (Vertex AI)
    │
    ▼
Risk Explanation (≤ 2000 chars)
```

Batch execution is supported via **Gemini Batch API on Vertex AI**, writing prompt JSONL to GCS and submitting batch prediction jobs for both individual and business account portfolios.

---

## Repository Structure

```
.
├── selected_features/
│   ├── individual_accounts_cleaned.csv   # Feature vectors — individual customers
│   └── business_accounts_cleaned.csv     # Feature vectors — business customers
├── model_outputs/
│   ├── model_output_individual_accounts_new.csv   # Risk scores + labels + tiers
│   └── model_output_business_accounts_new.csv
├── models_joblib/
│   ├── iso_forest_individual.joblib      # Trained Isolation Forest — individuals
│   └── iso_forest_business.joblib        # Trained Isolation Forest — businesses
├── feature_description.xlsx              # Feature descriptions + AML rationale (Sheet1)
├── batch_individual_requests.jsonl       # (Generated) Batch prompt input — individuals
├── batch_business_requests.jsonl         # (Generated) Batch prompt input — businesses
├── individual_explanations.csv           # (Generated) Final output
├── business_explanations.csv             # (Generated) Final output
└── rag_explainability_model.ipynb
```

---

## Dependencies

### Python Version

Python 3.9+ recommended (type hints use `list[str]`, `dict[str, float]`, etc.)

> **Note:** The notebook metadata references Python 2.7 but the code is Python 3.

### Install All Packages

```bash
pip install openpyxl pandas numpy shap pdfplumber scikit-learn joblib \
            google-cloud-aiplatform beautifulsoup4 requests google-genai
```

Or install individually:

| Package | Purpose |
|---|---|
| `pandas` | Data loading, feature vectors, output CSVs |
| `numpy` | Array operations, SHAP input formatting |
| `shap` | SHAP attribution over Isolation Forest models |
| `scikit-learn` | Isolation Forest model (dependency of joblib models) |
| `joblib` | Loading serialized `.joblib` model files |
| `openpyxl` | Reading `feature_description.xlsx` |
| `google-cloud-aiplatform` (`vertexai`) | Vertex AI Gemini inference (online) |
| `google-genai` | Gemini Batch API client |
| `google-cloud-storage` | Uploading JSONL prompt files to GCS for batch jobs |
| `requests` | Fetching the AML Knowledge Library JS bundle |
| `beautifulsoup4` | Parsing HTML from the knowledge base app |
| `pdfplumber` | PDF source document extraction (used in retrieval) |

---

## Google Cloud Setup

### 1. Project Configuration

Set these variables in the notebook before running:

```python
PROJECT_ID = "your-gcp-project-id"
LOCATION = "global"          # for online Vertex AI inference
# "us-central1" is used for Batch API jobs
```

### 2. Authentication

Authenticate with your Google account or a service account:

```bash
gcloud auth application-default login
```

Or for a service account:

```bash
gcloud auth activate-service-account --key-file=your-key.json
export GOOGLE_APPLICATION_CREDENTIALS="your-key.json"
```

### 3. Enable Required GCP APIs

```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage.googleapis.com
```

### 4. Create a GCS Bucket (for Batch Jobs)

The notebook uses a bucket named `aml-explainability-batch`:

```bash
gcloud storage buckets create gs://aml-explainability-batch \
    --project=your-gcp-project-id \
    --location=us-central1
```

Update `GCS_BUCKET` and `GCS_PREFIX` in the notebook if using a different bucket name.

### 5. Gemini Model

The pipeline uses `gemini-3.1-flash-lite-preview` via Vertex AI. Ensure your project has access to this model in the Vertex AI Model Garden.

---

## Running the Notebook

### Step-by-Step

1. **Install dependencies** — Run Cell 2 (`!pip install ...`)
2. **Load data and models** — Cells 4–5 load CSVs and `.joblib` models
3. **Extract knowledge base** — Cell 16 scrapes the AML Knowledge Library from `https://team23finalaml.netlify.app/`. Requires `node` (Node.js) to be installed for JS literal parsing.
4. **Build retrieval indexes** — Cell 18 indexes indicators and typologies by feature name
5. **Online inference (single customer)** — Call `explain_risk(customer_id, is_individual)` (Cell 25–26)
6. **Batch inference** — Cells 28–35 build all prompts, upload to GCS, submit batch jobs, and parse results

### Single Customer Example

```python
result = explain_risk(customer_id='SYNID0103650522', is_individual=True)
print(result['explanation'])
```

### Batch Output Parsing

After downloading batch output JSONL files from GCS:

```python
df_business = parse_batch_output_local('./business_accounts_batchjob_output.jsonl')
df_business[['customer_id', 'explanation']].to_csv('business_explanations.csv', index=False)
```

---

## Additional Requirements

### Node.js

The knowledge base extraction step parses JavaScript object literals from the React app's JS bundle using Node.js:

```bash
node --version   # v14+ recommended
```

Install via [nodejs.org](https://nodejs.org/) or your package manager.

### `feature_description.xlsx` Format

Must contain a sheet named `Sheet1` with at least these columns:

| Feature | Description | AML Rationale |
|---|---|---|

---

## Output Files

| File | Description |
|---|---|
| `individual_explanations.csv` | `customer_id`, `explanation` for all individual accounts |
| `business_explanations.csv` | `customer_id`, `explanation` for all business accounts |

Explanations are hard-capped at **2000 characters**, truncated at the last complete sentence where possible.
