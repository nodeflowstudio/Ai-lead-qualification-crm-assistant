# Setup Guide — AI Lead Qualification & Routing Agent

## What it does
This n8n workflow receives a lead by webhook, optionally fetches the company website, analyzes the lead with GPT-4.1 Mini, scores and classifies the opportunity, sends Telegram alerts for high-priority leads, and logs processed leads to Google Sheets.

## Required credentials
- OpenAI API credential
- Telegram Bot credential
- Google Sheets OAuth2 credential

## Import
1. Open n8n.
2. Import `AI-Lead-Qualification-Routing-Agent-n8n.json`.
3. Select your own credentials in the credential-dependent nodes.

## Google Sheets
Create a lead-log sheet and connect your Google Sheets credential. Map the workflow output to your preferred columns.

## Telegram
Connect your own Telegram bot and destination chat. Only high-priority leads are routed to the Telegram notification path.

## Test webhook
Send a POST request such as:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "company": "Example Inc",
  "website": "https://example.com",
  "phone": "+1 555 555 5555",
  "message": "We are interested in automating lead qualification."
}
```

Company, website, and phone are optional inputs.

## Activate
Run a successful test first. Then activate the workflow and use the production webhook URL in your lead source, form, CRM, or website.

## Security
The marketplace version should contain no API keys, bot tokens, OAuth secrets, or private customer data. Buyers must connect their own credentials.
