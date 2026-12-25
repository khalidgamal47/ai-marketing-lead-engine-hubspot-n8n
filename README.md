# AI Marketing Lead Engine & HubSpot CRM (n8n)

<img width="1146" height="346" alt="image" src="https://github.com/user-attachments/assets/93c3f0bd-a713-4abb-87d7-15b942f89baf" />

Production-oriented **n8n** workflow that ingests incoming marketing leads via an authenticated webhook, validates and normalizes payloads, routes async responses (`202 Accepted` / `400 Bad Request`), scores leads with **Google Gemini**, and performs an idempotent contact **upsert** into **HubSpot CRM** using a Service Key / App Token.

## Architecture & Flow

POST /webhook/lead-intake (Header Auth: X-API-Key)
  |
  v
Validate & Normalize (Code Node)
  |
  +-- Invalid --> Respond 400 Bad Request --> Error DLQ Log
  |
  +-- Valid   --> Respond 202 Accepted
                    |
                    v
              Prepare AI Prompt
                    |
                    v
         Score Lead with Gemini (JSON Output)
                    |
                    v
         Parse & Validate AI JSON (Safe Fallback)
                    |
                    v
       Upsert Contact in HubSpot (App Token / Service Key)
                    |
                    v
              Execution Log

## Key Features
- **Webhook Security:** `POST /webhook/lead-intake` protected by `Header Auth` (`X-API-Key`).
- **Payload Validation & Normalization:** Trims/lowercases email addresses, validates email format and required fields (`full_name`, `email`), and splits `firstname` / `lastname`.
- **Async-Friendly Responses:** Returns `202 Accepted` for valid queued payloads and `400 Bad Request` with error details for malformed requests.
- **AI Lead Qualification:** Uses Google Gemini to produce structured scoring (`lead_score` 0–100, `intent`, `summary`, `recommended_action`) with safe fallback defaults if JSON parsing fails.
- **Idempotent CRM Sync:** Upserts contacts in HubSpot by email via Service Key / App Token and stores AI context without duplicate contact errors.
- **Observability:** Captures `Execution Log` metadata and `Error DLQ Log` records on invalid inputs.

## Repository Structure
- `README.md`
- `workflows/prod-ai-marketing-lead-engine-hubspot.json`
- `assets/` (n8n canvas, CMD verification, and HubSpot contact screenshots)

## Setup in n8n
1. Import `workflows/prod-ai-marketing-lead-engine-hubspot.json` into n8n Cloud or self-hosted n8n.
2. Configure credentials (never commit secrets):
   - **Header Auth** on `Webhook Intake (POST)` (`X-API-Key`).
   - **Google Gemini API** on the scoring node.
   - **HubSpot App Token / Service Key** on the contact upsert node.
3. Save and **Publish / Activate** the workflow to enable the Production webhook URL.

## Live Verification (Windows CMD)
curl -X POST "https://<your-n8n-instance>/webhook/lead-intake" -H "Content-Type: application/json" -H "X-API-Key: <your-api-key>" -d "{\"full_name\": \"Jane Doe\", \"email\": \"jane.doe@acme-test.com\", \"company\": \"Acme Test Corp\", \"source\": \"LinkedIn Ads\", \"message\": \"We want to automate our lead qualification and HubSpot CRM sync weekly.\"}"

Verified behaviors:
- `202 Accepted` response returned on valid payload.
- Contact created/upserted in HubSpot CRM with offline source attribution (`n8n-lead-engine`).

## Notes & Scope Boundaries
- Custom HubSpot properties (such as dedicated `lead_score` fields) can be added later; current mapping safely writes AI summary details into existing contact fields.
- Planned companion workflow: scheduled weekly reporting/aggregation (`Weekly Marketing Lead Executive Reporter`).
