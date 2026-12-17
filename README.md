# EstateAssist AI — Automated Real Estate Lead & CRM Assistant

An AI-powered real estate enquiry assistant built with **n8n**, **Google Gemini 2.5 Flash**, **Google Sheets**, and **Twilio WhatsApp Sandbox**. It captures incoming leads without duplicates, extracts property preferences, transitions lead stages (`New → Engaged → Booked`), and sends context-aware replies and booking confirmations.

---

## Architecture

```text
WhatsApp (Twilio Sandbox) / HTTP POST
        │
        ▼
    Webhook (/webhook/estateassist-incoming)
        │
        ▼
Normalize Incoming Message (digits-only phone, name, message, channel)
        │
        ▼
Prepare Lead Update (Gemini 2.5 Flash → JSON intent + budget/location/property_type)
        │
        ▼
   Edit Fields (safe JSON parse → stage, intent, budget, location, property_type)
        │
        ▼
Find Existing Lead (Google Sheets lookup by phone)
        │
        ▼
  Lead Exists?
   ├── TRUE  ──▶ Update Row In Sheet (forward-only stage, preserve first_message & created_at)
   └── FALSE ──▶ Create New Lead (stage = New)
        │
        ▼
Generate Chatbot Reply (Gemini 2.5 Flash using latest CRM state)
        │
        ▼
  Is WhatsApp?
   ├── TRUE  ──▶ Respond to TwiML (XML <Response><Message>...</Message></Response>)
   └── FALSE ──▶ Respond to Webhook (JSON { reply, phone, intent })
```

---

## Repository Files

- [EstateAssist AI - Lead Management.json](EstateAssist%20AI%20-%20Lead%20Management.json) — Exported n8n workflow (no API keys/secrets included).
- [write-up.md](write-up.md) — One-page assessment write-up (architecture, stage rules, scaling, costs, challenges).
- [leftovers.md](leftovers.md) — Quick resume checklist and 3–5 minute video demo script.

---

## Tech Stack

| Component | Technology |
|---|---|
| Workflow Automation | n8n Community Edition (Local Docker) |
| CRM | Google Sheets (`EstateAssist AI CRM` → `Leads`) |
| LLM | Google Gemini 2.5 Flash (`models/gemini-2.5-flash`) |
| Messaging Channel | Twilio WhatsApp Sandbox (TwiML) |
| HTTPS Tunnel | Cloudflare Quick Tunnel (`cloudflared`) |

---

## Google Sheets CRM Schema

Create a Google Sheet named **`EstateAssist AI CRM`** with a tab named **`Leads`** and these exact headers in Row 1:

| Column | Purpose | Notes |
|---|---|---|
| `phone` | Unique normalized phone (digits only) | Lookup/matching key |
| `name` | Lead name | From `ProfileName` or JSON `name` |
| `first_message` | First enquiry text | Never overwritten |
| `last_message` | Latest message text | Updated on every message |
| `stage` | `New`, `Engaged`, or `Booked` | Use Data Validation dropdown (`New`, `Engaged`, `Booked`) |
| `location` | Preferred area/city | Extracted by Gemini |
| `budget` | Stated budget | Extracted by Gemini |
| `property_type` | e.g., `2BHK`, `3BHK`, `Flat` | Extracted by Gemini |
| `intent` | `New Enquiry`, `GENERAL`, `ENGAGED`, `BOOKED` | Classified by Gemini |
| `created_at` | ISO timestamp of first message | Never overwritten |
| `updated_at` | ISO timestamp of latest message | Updated on every message |

---

## Local Setup Guide

### Prerequisites
- **Docker Desktop** running on Windows/macOS/Linux.
- **Google Cloud Project** with **Google Sheets API** and **Google Drive API** enabled, plus an OAuth 2.0 Client ID with redirect URI:
  `http://localhost:5678/rest/oauth2-credential/callback`
- **Google AI Studio** API key for Gemini (`models/gemini-2.5-flash`).
- **Twilio Account** (free trial works) for WhatsApp Sandbox.
- **Cloudflare Tunnel CLI** (`cloudflared`):
  ```powershell
  winget install Cloudflare.cloudflared
  ```

### 1. Start n8n Locally
If starting fresh with Docker:
```powershell
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```
*(If your `n8n` container already exists in Docker Desktop, just start it and open `http://localhost:5678`.)*

### 2. Import & Configure the Workflow
1. Open `http://localhost:5678` → **Workflows → Import from File** → select `EstateAssist AI - Lead Management.json`.
2. Connect your credentials in n8n:
   - **`Google Sheets account`** (OAuth2) on `Find Existing Lead`, `Create New Lead`, and `Update Row In Sheet`.
   - **`Google Gemini(PaLM) Api account`** (Google AI Studio API key) on `Prepare Lead Update` and `Generate Chatbot Reply`.
3. If you created your own Google Sheet, select your spreadsheet/tab in `Find Existing Lead`, `Create New Lead`, and `Update Row In Sheet`.
4. Click **Save** (`Ctrl+S`) and click **Publish** (top-right) so `/webhook/estateassist-incoming` is active.

### 3. Expose Local n8n via HTTPS
In a PowerShell terminal (keep it open while running/demoing):
```powershell
cloudflared tunnel --url http://localhost:5678
```
*(If you get `502 Bad Gateway` on Windows, use `http://127.0.0.1:5678` instead of `localhost`.)*

Copy the generated URL, e.g. `https://<random-subdomain>.trycloudflare.com`.

### 4. Connect Twilio WhatsApp Sandbox
1. Open **Twilio Console → Messaging → Try it out → Send a WhatsApp message**.
2. On the **Sandbox** tab, send the `join <word>-<word>` message from your WhatsApp to `+1 415 523 8886` (sandbox sessions last 72 hours).
3. Open the **Sandbox settings** tab.
4. Set **"When a message comes in"** to:
   ```text
   https://<random-subdomain>.trycloudflare.com/webhook/estateassist-incoming
   ```
   Method: **`HTTP POST`** → click **Save**.

---

## Testing

### Option A: Live WhatsApp Test
Send these 3 messages in order from your phone to the Twilio Sandbox number:
1. `"Hi, I am interested in buying a flat"` → Creates 1 row with `stage = New`.
2. `"My budget is 75 lakhs for a 3BHK in Gurgaon"` → Updates same row to `stage = Engaged` and fills `budget`, `location`, `property_type`.
3. `"Yes, please book a site visit for tomorrow at 5 PM"` → Updates same row to `stage = Booked` and sends booking confirmation.

### Option B: Local PowerShell Test (JSON Webhook)
```powershell
$body = @{
    phone   = "+919999888877"
    name    = "Test Lead"
    message = "My budget is 60 lakhs and I want a 2BHK in Noida."
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5678/webhook/estateassist-incoming" -Method POST -ContentType "application/json" -Body $body
```

---

## Troubleshooting

- **`404` on `/webhook/estateassist-incoming`:** The workflow is not **Published** in n8n. Click **Publish** at the top-right.
- **`502 Bad Gateway` from Cloudflare Tunnel:** Windows `localhost` IPv6 resolution issue—restart `cloudflared` with `http://127.0.0.1:5678`.
- **Twilio `11210 HTTP bad host name`:** Check **"When a message comes in"** in Twilio Sandbox settings for typos (e.g., an extra `/` before `.trycloudflare.com`) or an expired tunnel URL after restarting `cloudflared`.
- **Google Sheets `#NAME?` / `Unknown range name`:** Ensure `stage` in `Update Row In Sheet` is in **Expression** mode with no extra leading `=`.
