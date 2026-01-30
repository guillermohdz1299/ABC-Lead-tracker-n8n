# ABC Lead Enrichment & Qualification Pipeline

This project implements an automated lead ingestion, enrichment, and qualification workflow using Google Forms, n8n, Google Sheets, and a custom enrichment API powered by Gemini.

The system get inbound leads, validates consent, enriches company data, assesses lead fit using an LLM and routes results to the appropriate tracking sheets.

---

## Architecture Overview

**High-level flow:**

→ Google Form is filled  
→ Google Apps Script webhook sends info to n8n  
→ n8n workflow is triggered via webhook  
→ Flow validates, parses and routes data to Sheets according to business rules  
→ FastAPI Enrichment Service (Python). Simple search to get website (if missing) and get public data  
→ AI qualification (Gemini)  
→ Google Sheets updated with enrichment data  
→ Email error notifications in case the enrichment service is not available or fails

---

## Components

### 1. Google Form + Apps Script
- Captures inbound lead data.
- On submission, sends a normalized JSON payload to n8n via webhook.

**File:** `FormsScript.gs`

---

### 2. n8n Workflow (Cloud Hosted)
n8n orchestrates the entire automation:

- Extracts required fields
- Parses and normalizes budget ranges (JavaScript)
- Checks consent to contact
- Routes leads:
  - **Consent = false** → stored in `NoConsentLeads`
  - **Consent = true** → stored in `Leads` and passed to enrichment service
- Calls enrichment API via HTTP Request
- Updates Google Sheets based on success or failure
- Sends alert email if enrichment fails

The workflow is cloud-hosted and integrates with the enrichment API via **ngrok** during development.

---

### 3. Enrichment API (FastAPI, Python)

FastAPI service that:
- Validates lead input
- Discovers company websites (Search via DuckDuckGo)
- Gets public company metadata
- Calls an LLM to qualify the lead
- Returns structured JSON results

**File:** `enrich.py`

#### Endpoints
- `POST /enrich` – Main enrichment endpoint
- `GET /health` – Health check

---

### 4. AI Qualification (Gemini)

Uses Google Gemini to:
- Summarize the company
- Assess fit for ABC Company
- Assign a lead score (0–100)
- Recommend next action

Responses are constrained to a JSON schema.

---

## Setup Instructions

### 1. Clone Repository
```bash
git clone <repo-url>
cd abc-lead-enrichment
```
### 2. Install Dependencies
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
### 3. Set env varaibles
**Create `.env` file:**
```bash
GEMINI_API_KEY=your_api_key_here
```
### 4. Run API locally
```bash
uvicorn enrich:app --host 0.0.0.0 --port 8000
```
### 4. Expose API with ngrok
```bash
ngrok http 8000
```
```bash
[ngrok http 8000](https://<ngrok-id>.ngrok-free.app/enrich)
```


