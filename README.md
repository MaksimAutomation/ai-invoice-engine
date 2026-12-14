# Maxim · n8n + AI automation

Portfolio site and open n8n workflows. The site is `index.html` (GitHub Pages); the workflow JSON files sit next to it.

Портфолио и открытые схемы n8n. Сайт: `index.html` (GitHub Pages), схемы JSON лежат рядом.

## Workflows

| File | What it does |
| --- | --- |
| `invoiceflow-1-triage-engine.json` | InvoiceFlow AI core: duplicate guard (SHA-256 + invoice number), PDF text / Gemini OCR, AI classification (invoice, contract, other), IBAN mod-97 and date checks, auto-approval or Telegram approval, contract risk review, PostgreSQL + Google Sheets + Drive |
| `invoiceflow-2-gmail-dispatcher.json` | Polls Gmail for unread emails with attachments and sends each file to the core workflow |
| `invoiceflow-3-cfo-digest.json` | Weekday 9:00 Telegram digest: last 24 h, queue by currency, stuck invoices, payments due in 14 days, contract deadlines |
| `invoiceflow-4-error-handler.json` | Error workflow for InvoiceFlow: Telegram alert and failed-document log |
| `ai-lead-qualifier.json` | Form → Gemini score 1–10 and Hot / Warm / Low → Telegram, Google Sheets, Gmail draft; manual review if the AI fails |
| `lead-routing-by-budget.json` | POST webhook with Header Auth → validation → segment by budget → Telegram and the segment's sheet tab; 400 with the reason for bad input |
| `error-handler.json` | Error workflow for the lead workflows: readable Telegram alert, HTML-safe |

## Import

1. n8n → Workflows → Import from File.
2. Replace the placeholders: `YOUR_TELEGRAM_CHAT_ID`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_DRIVE_FOLDER_ID`, `TRIAGE_ENGINE_WORKFLOW_ID`.
3. Connect your own credentials: Google Gemini, Google OAuth (Gmail, Sheets, Drive), Telegram bot, PostgreSQL, Header Auth.
4. Pick the error workflow in each workflow's settings.

**AI Lead Qualifier:** one Google Sheet with tabs `Hot`, `Warm`, `Low`, `Review`, columns `Date, Name, Contact, Category, Score, Budget, Summary, Reply Draft`.

**Lead Routing:** tabs `VIP`, `Standard_1`, `Standard_2`, `mini`, `Fallback`, columns `timestamp, client_name, budget, segment, source_url`. Test call (use the header name and value from your Header Auth credential):

```bash
curl -X POST "https://YOUR-N8N/webhook/lead-routing" \
  -H "X-API-Key: YOUR_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"client_name": "Maria", "budget": 1500}'
```

**InvoiceFlow** needs a PostgreSQL database with tables for invoices, suppliers, contracts and audit logs. The schema is not included in this repository.
