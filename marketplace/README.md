# AI Lead Qualification & Routing Agent

An n8n workflow that turns inbound business leads into structured sales intelligence and actionable follow-up.

## Workflow
1. Receive lead through webhook
2. Normalize lead data
3. If a website is provided, fetch and clean website content
4. Combine lead and website information
5. Use GPT-4.1 Mini to qualify the lead
6. Score and classify the opportunity
7. Alert high-priority leads through Telegram
8. Log processed leads to Google Sheets

## AI output
Company insights, industry, company size, products/services, lead score, priority, buying intent, temperature, pain points, opportunities, outreach messages, follow-up recommendation, recommended channel, next action, and score reason.

## Lead scoring
- 0–39: Low / Low intent / Cold
- 40–69: Medium / Medium intent / Warm
- 70–100: High / High intent / Hot

## Required services
- n8n
- OpenAI
- Telegram
- Google Sheets

## Marketplace files
- `AI-Lead-Qualification-Routing-Agent-n8n.json` — importable workflow
- `AI-Qualification-Prompt.txt` — qualification prompt
- `Setup-Guide.md` — setup instructions
- `Sample-Lead-Data.csv` — test data
- `README.md` — product overview
- `Cover-1600x900.png` — marketplace cover

## Security
Use buyer-owned credentials. Never publish API keys, bot tokens, OAuth secrets, or private lead data.
