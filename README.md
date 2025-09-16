# 🤖 Automated Sales Meeting Assistant (n8n Workflow)

This repository contains an **end-to-end n8n workflow** that automatically prepares you for upcoming meetings by fetching event details, enriching attendee/company data, summarizing correspondence, and sending a personalized prep note to WhatsApp.

---

## ✨ Features

- **Periodic Meeting Checks**  
  Automatically searches your calendar (Google/Outlook) for upcoming meetings at regular intervals.

- **Attendee & Company Enrichment**  
  Extracts attendee details from invites and enriches profiles using APIFY/LinkedIn or any CRM.

- **Email & LinkedIn Correspondence Fetching**  
  Pulls the last emails and LinkedIn activity of attendees to give you context.

- **AI-Powered Summaries**  
  Uses OpenAI to generate a compact, actionable pre-meeting brief tailored to each attendee.

- **WhatsApp Notifications**  
  Sends the AI-generated meeting prep straight to your WhatsApp (via Twilio/WhatsApp Business API).

- **Subworkflows**  
  - **Attendee Researcher Subworkflow**: Deep-dive on attendees in parallel.  
  - **Fetch Last Email Correspondence**: Pulls the most recent emails for context.  
  - **Summarize Correspondence**: Generates digestible summaries.

---

## 🏗 Workflow Architecture

1. **Check For Upcoming Meetings** – Scheduled trigger + Calendar API.  
2. **Extract Attendee Details From Invite** – Parses event invites.  
3. **Fetch Recent Correspondence & LinkedIn Activity** – Gets data from email + LinkedIn.  
4. **Generate Pre-Meeting Notification** – Uses AI to create summary.  
5. **Send Notification via WhatsApp** – Pushes to your phone.  

_Subworkflows_  
- 3.1 Attendee Researcher Subworkflow  
- 3.2 Fetch Last Email Correspondence  
- 3.3 Summarize Correspondence for Attendee  



---

## ⚙️ Prerequisites

- [n8n](https://n8n.io) installed (Cloud or Self-Hosted)
- Credentials/API Access:
  - Google Calendar / Microsoft Outlook
  - APIFY token
  - OpenAI API key
  - Twilio WhatsApp Business API or similar

---

## 🚀 Getting Started

1. **Clone this repo**  

   ```bash
   git clone https://github.com/yourusername/meeting-assistant-workflow.git
   cd meeting-assistant-workflow
   ```
2. **Import Workflow into n8n**
Open your n8n instance
Click Workflows → Import from file
Upload the .json workflow file
3. **Set Up Credentials**
Go to Credentials in n8n
Add:
Google/Outlook account
APIFY token
OpenAI API key
Twilio WhatsApp credentials
4. **Run**
Click Execute Workflow to test
Activate the workflow to run automatically
## 📝 Environment Variables
APIFY_TOKEN=your_apify_token
OPENAI_API_KEY=your_openai_key
TWILIO_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
CALENDAR_ACCOUNT=your_calendar_email
Store these in your n8n environment settings or in .env.
## 🧠 How It Helps You
This workflow acts like your personal meeting assistant:
Prepares research on attendees automatically
Consolidates email & LinkedIn history
Summarizes everything into a handy brief
Sends it to you on WhatsApp just before the meeting
## 🐞 Troubleshooting
Unable to sign without access token → Make sure OAuth credentials are configured for the Calendar node.
WhatsApp not sending → Verify Twilio/WhatsApp Business sandbox approval.
APIFY node error → Confirm your APIFY token is valid.
## 📜 License
MIT License – free to use and adapt.
## 👨‍💻 Author
Built with ❤️ by Umangi using n8n
  
