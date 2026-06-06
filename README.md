# AI Lead Gen Pipeline

I built an AI agent that takes a list of prospects, researches each one, and writes a fully personalized cold email — not a fill-in-the-blank template, but a unique email based on their company, role, and context. It then pushes each contact straight into GoHighLevel with the email logged and the pipeline stage set automatically.

---

## Features

- **Prospect Research** — Enriches each lead with company and role context
- **Personalized Cold Emails** — Unique, relevant email written per prospect (not templates)
- **GHL Pipeline Integration** — Auto-creates contacts and logs the email in GHL
- **Sending Queue** — Rate-limited sending to protect deliverability
- **Reply Detection** — Flags replies and updates GHL stage automatically
- **A/B Mode** — Test two email angles across your list

---

## Architecture

```
Prospect List (CSV / GHL)
      ↓
AI Research & Enrichment
      ↓
Personalized Email Generator
      ↓
Send Queue (rate-limited)
      ↓
GHL CRM Update
  ├── New Contact Created
  ├── Email Logged
  └── Pipeline Stage Set
```

---

## Prerequisites

- Python 3.10+
- GoHighLevel API key
- AI provider API key
- SMTP credentials or SendGrid/Mailgun API key

---

## Setup

```bash
git clone https://github.com/ranamahmod/ai-lead-gen-pipeline.git
cd ai-lead-gen-pipeline
pip install -r requirements.txt
cp .env.example .env
# Fill in your credentials in .env
python main.py --prospects prospects.csv
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `AI_API_KEY` | AI provider API key |
| `GHL_API_KEY` | GoHighLevel API key |
| `GHL_LOCATION_ID` | GHL sub-account ID |
| `GHL_PIPELINE_ID` | Target pipeline ID |
| `SMTP_HOST` | SMTP server host |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |
| `FROM_EMAIL` | Sender email address |
| `FROM_NAME` | Sender display name |

---

## Prospect CSV Format

```
first_name, last_name, email, company, role, website, notes
```

---

## Usage

```bash
# Run full pipeline
python main.py --prospects prospects.csv

# Preview emails only (no send, no GHL push)
python main.py --prospects prospects.csv --dry-run

# A/B test mode
python main.py --prospects prospects.csv --ab-test
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Security

See [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE) © 2026 Rana Mahmod
