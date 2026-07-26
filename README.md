# N8N AI Sales Automation & Meeting Booking System

An automated B2B sales outreach and meeting scheduling engine built with N8N, Groq LLM, Gmail, Google Sheets, Zoom, and Google Calendar. It ingests leads from webhooks, generates hyper-personalized cold outreach emails using AI agents, and autonomously schedules Zoom calls upon prospect response.

## What It Does

1. **Lead Ingestion & Cold Outreach** — Listens for lead webhooks (Apollo/CRM), stores and checks prospect records in Google Sheets, and uses an AI Agent to select tailored service templates (Agentic AI vs. Web Development) to draft and send personalized cold emails via Gmail.
2. **Autonomous Response & Meeting Scheduling** — Monitors incoming prospect replies, verifies lead status in Google Sheets, dynamically extracts date/time/timezone preferences, creates Zoom meeting links, logs calendar events on Google Calendar, and replies to the prospect with calendar invites and Zoom links.

## Tech Stack

- **N8N** (Cloud or Self-Hosted) — Workflow orchestration engine
- **Groq API (`openai/gpt-oss-120b`)** — Fast LLM powering LangChain AI Agents
- **Gmail API** — Email triggering, cold outreach, and reply threads
- **Google Sheets API** — Lead tracking database and pipeline CRM
- **Google Calendar API** — Automated meeting event creation and invitations
- **Zoom API** — Dynamic video meeting link creation
- **Apollo / Custom Webhook** — Inbound lead data ingestion

## Files

```
n8n-ai-sales-automation/
├── n8n-ai-sales-pipeline.json   # Full workflow file to import directly into N8N
├── setup.md                      # Complete setup and credential configuration guide
└── README.md                     # Project overview and architecture guide
```

## Setup

### 1. Import Workflow
- Open N8N → Workflows → Import from File → select `n8n-ai-sales-pipeline.json`

### 2. Configure Credentials in N8N
Add the following credentials in N8N settings:
- `Groq API` — Add your Groq API Key
- `Gmail OAuth2` — Connect your Google/Gmail Account
- `Google Sheets OAuth2` — Connect Google Sheets Account
- `Google Calendar OAuth2` — Connect Google Calendar Account
- `Zoom OAuth2` — Connect Zoom API credentials

### 3. Setup Google Sheet CRM
Create a Google Sheet with the tab `Sheet1` containing the following columns:
| Column Name | Description |
|-------------|-------------|
| First Name | Lead's first name |
| Last Name | Lead's last name |
| Email | Lead's email address |
| Company | Prospect company name |
| Title | Prospect job title |
| Lead Status | Status (`Outreach Sent`, `Outreach Active`, `Replied`, `Meeting Booked`) |
| Proposal PDF Link | (Optional) Link to generated proposal asset |

### 4. Activate Workflow
Toggle the workflow to **Active** in N8N.

## Workflow Diagram

```
[ Inbound Lead Webhook (Apollo) ]
               ↓
    Search Google Sheet DB
       ┌───────┴───────┐
    (New)          (Existing)
  Append Lead    Update Status
       └───────┬───────┘
  AI Agent Drafts Cold Email
  (Agentic AI vs Web Dev Template)
               ↓
    Send Outreach via Gmail
               ↓
    Mark Status: Outreach Sent

----------------------------------------------------

[ Gmail Trigger (Incoming Replies) ]
               ↓
    Verify Lead Status in Sheets
               ↓
     AI Agent (Book Meeting)
       ┌───────┴───────┐
 (Time Suggested)  (General Question)
       ↓                   ↓
Create Zoom Call      Draft Reply
       ↓                   │
Create GCalendar           │
       └───────┬───────────┘
     Reply via Gmail Thread
               ↓
  Update Status (Meeting Booked / Replied)
```

## Customization

- **Prompts & Persona**: Modify system prompts in `AI Agent` and `AI Agent: Book Meeting` nodes to customize agency branding, tone, services offered, and reply styles.
- **Timezone Rules**: Adjust default scheduling rules and default booking duration (15 min) within the `AI Agent: Book Meeting` node prompt.

## License

MIT
