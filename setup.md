# Setup Guide — N8N AI Sales Pipeline & Meeting Automator

This guide walks you through setting up the complete N8N AI Sales Pipeline workflow (`n8n-ai-sales-pipeline.json`).

## Prerequisites

- **N8N Instance** (Self-hosted via Docker or Cloud account at app.n8n.io)
- **Groq API Key** (Get key from [console.groq.com](https://console.groq.com/keys))
- **Google Cloud Console App** (with Gmail API, Google Sheets API, and Google Calendar API enabled for OAuth2)
- **Zoom Developer Account** (Server-to-Server OAuth or OAuth2 app enabled for Zoom Meetings)
- **Google Sheet** (To serve as the CRM database for leads)
- **Apollo.io Account** (or any webhook provider sending lead payloads)

---

## Step 1 — Import Workflow into N8N

1. Open your N8N workspace.
2. Go to **Workflows** → **Add Workflow** (or click **...** top-right menu).
3. Select **Import from File**.
4. Upload `n8n-ai-sales-pipeline.json`.
5. Click **Import**.

---

## Step 2 — Configure Credentials in N8N

In N8N, navigate to **Settings → Credentials → Add Credential** for each service required by the workflow nodes:

### 1. Groq API (`Groq Chat Model`, `Groq Chat Model3`)
- Credential Type: **Groq API**
- Paste your **API Key** from Groq Console.

### 2. Gmail OAuth2 (`Gmail Trigger`, `Send a message`, `Reply to a message`)
- Credential Type: **Gmail OAuth2**
- Client ID & Client Secret from your Google Cloud Console OAuth 2.0 Credentials.
- Scope: Access to read, send, and manage emails.
- Click **Connect my account** and authorize.

### 3. Google Sheets OAuth2 (`Google Sheets: Search Email1`, `Google Sheets: Append Row`, etc.)
- Credential Type: **Google Sheets OAuth2 API**
- Authorize your Google Account with read/write access to Google Drive / Sheets.

### 4. Google Calendar OAuth2 (`Create an event in Google Calendar`)
- Credential Type: **Google Calendar OAuth2 API**
- Authorize your Google Account with calendar access.

### 5. Zoom OAuth2 (`Create a meeting in Zoom`)
- Credential Type: **Zoom OAuth2 API**
- Connect your Zoom Account / App credentials.

---

## Step 3 — Google Sheets CRM Setup

1. Create a new Google Sheet named `AI Sales CRM`.
2. Ensure the sheet tab name is `Sheet1`.
3. Add the exact column headers in Row 1:

| First Name | Last Name | Email | Company | Title | Lead Status | Proposal PDF Link |
|------------|-----------|-------|---------|-------|-------------|-------------------|

4. Copy the Sheet ID from your URL:
   `https://docs.google.com/spreadsheets/d/YOUR_DOCUMENT_ID/edit`
5. Open the Google Sheets nodes in N8N and update the **Document ID** parameter to point to your Google Sheet ID.

---

## Step 4 — Apollo / Webhook Setup

1. Locate the **Apollo Webhook** node in N8N.
2. Copy the Webhook Production URL (e.g., `https://your-n8n-instance.com/webhook/apollo-webhook`).
3. In Apollo.io (or your lead generation tool), set up a Webhook action for new leads pointing to this URL.
4. Payload format expected by the workflow:
   ```json
   {
     "body": {
       "first_name": "John",
       "last_name": "Doe",
       "email": "john@example.com",
       "company_name": "Acme Corp",
       "title": "CTO"
     }
   }
   ```

---

## Step 5 — Customize Agency Branding & Prompts

The workflow comes pre-configured with customizable system prompts. Update these to match your agency details:

- **Cold Outreach Prompt (`AI Agent`)**: Change agency name, offerings (Agentic AI vs. Web Development), and outreach email templates.
- **Meeting Booker Prompt (`AI Agent: Book Meeting`)**: Adjust agency name, calendar defaults, timezone handling, and default booking duration (15 min).

---

## Step 6 — Activate Workflow

1. Click the **Active** toggle switch in the top-right corner of the N8N workflow editor.
2. Ensure background triggers (Gmail polling and Webhook listener) are active.

---

## Testing the Workflow

1. **Test Cold Outreach**: Send a test POST request to the `apollo-webhook` endpoint with sample lead data. Verify that a row is added to Google Sheets and a tailored cold email is sent via Gmail.
2. **Test Meeting Booking**: Send a reply to the cold email suggesting a meeting date/time (e.g., "Let's meet tomorrow at 3 PM EST"). Verify that Zoom and Google Calendar events are created and a confirmation reply is sent.
