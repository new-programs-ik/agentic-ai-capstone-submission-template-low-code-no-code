<!--
  DEPLOYMENT (Deliverable 02: a working application that evaluators can access)
  Fill in "Our Deployment". The guidance sections below can be deleted before you submit.
-->

# Deployment: [Project Name]

## Our Deployment

| Item | Details |
|---|---|
| **Live URL** | [https://your-deployed-app-url] |
| **Platform** | [e.g., n8n Cloud / Langflow (hosted) / Hugging Face Spaces / Streamlit Community Cloud] |
| **How evaluators interact** | [e.g., public chat page / web form / Streamlit dashboard] |
| **Test inputs to try** | [e.g., paste an email from `data/sample_inquiry_emails.txt`, upload `data/sample_brd.md`] |
| **Credentials evaluators need** | [None / test account details shared privately with the program team] |
| **Secrets configured** | [e.g., OpenAI and Google credentials stored in n8n credentials] |
| **Last verified working** | [Date] |

### Steps we followed

1. [ ]
2. [ ]
3. [ ]

---

## Guidance: Making Your App Accessible (delete before submitting)

### Workflow build (n8n / Langflow)

| Platform | How to give evaluators access |
|---|---|
| **n8n** | Use a **Chat Trigger** with public chat turned on, or a **Form Trigger**, so the workflow gets a public URL. The workflow must be **active**, and n8n must run somewhere reachable (n8n Cloud or a hosted server). A tunnel from your laptop stops working when your laptop sleeps. |
| **Langflow** | Use the **shareable Playground** on a hosted Langflow instance, or call the flow's API from a small UI (see the Python build section). |
| **Either** | Put a simple Streamlit or Gradio page in front of your workflow's webhook and host it on Hugging Face Spaces or Streamlit Community Cloud. |

### Python build

| Platform | Good for | Notes |
|---|---|---|
| **Hugging Face Spaces** | Streamlit or Gradio apps and dashboards | Add API keys under *Settings → Variables and secrets*. |
| **Streamlit Community Cloud** | Streamlit apps and dashboards (e.g., Low-Code Project 2) | Connects to your GitHub repo. Add keys under *App settings → Secrets*. |
| **Render / Railway / Cloud Run** | Any containerized app | Free tiers may sleep when idle, so the first load can be slow. |

### If your project uses live accounts (Gmail, Google Calendar, Trello, Jira…)

- Connect a **test account** with mock data, never your work or personal account.
- If OAuth can't be shared safely, run the deployed app in **mock-data mode** and say so clearly on the page and in your README.

---

## Pre-submission Checks

- [ ] The live URL opens in a private/incognito browser window, with no login to your personal accounts.
- [ ] Every core flow works on the deployed version, not just in your editor.
- [ ] The workflow is active and doesn't depend on your laptop being on.
- [ ] API keys are stored as platform credentials or secrets, not in code or exported JSON.
- [ ] Usage limits or budget alerts are set on your API keys.
- [ ] The app stays online until grading is complete.
- [ ] The live URL appears at the top of your README.
