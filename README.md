
<img width="1671" height="628" alt="image" src="https://github.com/user-attachments/assets/5b3aec58-1d59-4e16-a7ef-9ec142ab84c1" />

# AI Lead Qualification & CRM Assistant

An AI-powered n8n workflow that automatically researches companies, qualifies leads, generates personalized outreach, sends Telegram alerts for high-priority prospects, and saves every lead to Google Sheets.

---

## Features

- Automatically receives leads via Webhook
- Detects whether a company website is available
- Researches company websites automatically
- Cleans website content before AI analysis
- Uses OpenAI GPT-4.1 Mini to:
  - Analyze the business
  - Identify industry
  - Generate company summary
  - Score leads (0–100)
  - Determine lead priority
  - Estimate buying intent
  - Classify lead temperature
  - Recommend follow-up timing
  - Recommend outreach channel
  - Generate:
    - Personalized Email
    - WhatsApp Message
    - LinkedIn Message
    - Cold Call Script
  - Suggest the next action
  - Explain the lead score
- Sends instant Telegram notifications for High Priority leads
- Stores every processed lead in Google Sheets

---

## Required Credentials

### 1. OpenAI
Used to analyze leads and generate personalized outreach.

### 2. Telegram Bot
Used to send instant notifications for High Priority leads.

### 3. Google Sheets
Used to store all processed leads automatically.

---

## Optional Inputs

The workflow accepts the following fields:

| Field | Required |
|--------|----------|
| Name | ✅ |
| Email | ❌ |
| Company | ❌ |
| Website | ❌ |
| Phone | ❌ |
| Message | ❌ |

If no website is provided, the workflow skips company research and still qualifies the lead using the available information.

---

## Workflow Overview

1. Receive lead from Webhook
2. Normalize incoming data
3. Check if a website is provided
4. Download company website
5. Clean website content
6. Merge lead and company data
7. AI qualifies the lead
8. If High Priority:
   - Send Telegram alert
9. Save lead to Google Sheets

---

## Output

Each processed lead includes:

- Company Name
- Industry
- Company Summary
- Lead Score
- Lead Priority
- Buying Intent
- Lead Temperature
- Recommended Follow-up
- Recommended Channel
- Next Action
- Email Subject
- Email Body
- WhatsApp Message
- LinkedIn Message
- Call Script
- Qualification Reason

---

## Technologies

- n8n
- OpenAI GPT-4.1 Mini
- Telegram Bot API
- Google Sheets API

---

## Use Cases

- AI Agencies
- Marketing Agencies
- CRM Automation
- Sales Teams
- Lead Qualification
- Customer Outreach
- AI Sales Assistants

---

## License

MIT License
