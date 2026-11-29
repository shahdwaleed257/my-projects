# n8n — AI Business Automation Workflows

Importable [n8n](https://n8n.io) workflows that connect AI agents (Google Gemini / OpenAI) to everyday business processes.
The first five are the modules of my capstone project, **AI-Powered Multi-Agent Business Automation System**; the rest are additional systems built with the same approach.

## Workflows

| File | Nodes | What it does | Main integrations |
|---|---|---|---|
| `CRM_workflow.json` | 19 | Scheduled lead processing: pulls lead data (HTTP request / files from Google Drive), analyzes it with Gemini LLM chains, creates leads in Zoho CRM, upserts records in Airtable and sends Gmail notifications | Gemini, Zoho CRM, Airtable, Google Drive, Gmail |
| `HR_CVS_FILLTERING.json` | 13 | Recruitment screening: HR submits a job description form, candidates submit a career application form with a PDF CV; the CV text is extracted, merged with the job description and scored by an AI analyzer; results are stored in Airtable and jobs in Google Sheets | n8n Forms, OpenAI, Google Sheets, Airtable |
| `Final_Workflow_inventory.json` | 17 | Telegram inventory assistant for a clothing store: an AI agent with chat memory answers stock inquiries, checks stock levels, updates Airtable, alerts on low stock by email and confirms or apologizes to the customer | Telegram, Gemini, Airtable, SMTP |
| `Social Media AI Publisher (1).json` | 15 | Daily content pipeline: Gemini writes the post, Stable Diffusion generates the image, imgbb hosts it, then it is published to Facebook, Instagram and Telegram, announced on Discord and logged to Google Sheets and Airtable | Gemini, Stable Diffusion, Facebook/Instagram APIs, Telegram, Discord, Google Sheets, Airtable |
| `Final_Monitor_Social_Media.json` | 20 | Scheduled social-media monitoring: collects data through HTTP tools (also exposed through an MCP Server Trigger), an AI agent summarizes it, negative items trigger a Telegram alert, summary goes out by Gmail and everything is logged to Airtable | Gemini, MCP trigger, Telegram, Gmail, Airtable |
| `inventory_forecast_workflow_ar.json` | 18 | Arabic inventory forecasting and automatic reordering: reads sales history and current stock from Google Sheets, builds a forecast dataset, an OpenAI agent forecasts demand, critical stock is flagged, purchase orders and a daily report are written back to Sheets and sent by Gmail | OpenAI, Google Sheets, Gmail |
| `Hospital - Daily Slot Generator.json` | 49 | WhatsApp appointment-booking assistant for a hospital: AI agent with Redis chat memory and tools (availability, doctors, specialties, appointment lookup); routes intents (book, cancel, reschedule); uses a Redis counter to hold a slot and avoid double booking; notifies affected patients and staff; sends daily reminders and rebooking offers for no-shows | WhatsApp Business, OpenAI, Redis, Google Sheets, Google Calendar |
| `Hospital_Booking_Webhooks_HTTP (2).json` | 54 | Same hospital booking system, re-implemented with webhooks and HTTP requests to a backend API instead of the native Google Sheets nodes | WhatsApp Business, OpenAI, Redis, Webhooks, HTTP |
| `SEO_Multi-Agent_research_agent_google.json` | 47 | SEO content system: a request form starts competitor and keyword research (Brave Search, keyword autocomplete), then specialized Gemini agents handle analysis, keywords, article writing, SEO metadata and internal linking with structured output parsers; results and Search Console / GA4 performance are saved to Google Sheets | Gemini, Brave Search, Google Sheets, Search Console, GA4 |
| `SEO - Keywords, Article, Reports.json` | 60 | Two-step, form-driven SEO pipeline with a human approval point. **Step 1:** a research agent (Tavily, Bing and Google News RSS, page fetch) finds recent articles on a topic and saves them to Google Sheets, where I mark the ones to use (`Approved = yes`). **Step 2:** on the approved articles, Gemini agents analyze findings, content gaps and competitors, build a keyword map from Google Autocomplete suggestions, write an Arabic Markdown article, generate meta title / description / slug with on-page recommendations and suggest internal links; optional Search Console and GA4 reports; results go to Google Sheets tabs and Excel exports | Gemini, Tavily, Bing/Google News RSS, Google Sheets, Search Console API, GA4 API |
| `linkedin-serper scraper.json` | 8 | Lead-list builder: runs a Google search for LinkedIn profile pages through the Serper API, pages through the results, extracts name, headline, profile URL and snippet, and upserts rows into Google Sheets by profile URL to avoid duplicates. It works from search results only — it does not log in to or scrape LinkedIn | Serper API, Google Sheets |
| `linkedin-serper-ai-qualifier.json` | 11 | Same search pipeline plus AI lead qualification: each page of results is sent to Gemini in one request, which scores every lead from 1 to 10 for fit with a software-services agency, infers company, industry, decision level and size only from the text (otherwise "unknown"), suggests the offer and pitch angle, and drafts a short connection note for leads scoring 7 or higher; everything is appended to Google Sheets | Serper API, Gemini, Google Sheets |

Node counts exclude sticky notes for the three newest workflows.

## How to use

1. In n8n open **Workflows → Import from File** and choose a `.json` file.
2. Create your own credentials for each service the workflow uses (the files reference credentials by name only; no secrets are stored here).
3. Replace the placeholders that were left where secrets used to be:
   - `<FACEBOOK_ACCESS_TOKEN>` — `Final_Monitor_Social_Media.json`, `Social Media AI Publisher (1).json`
   - `<GOOGLE_API_KEY>` — `Final_Monitor_Social_Media.json`
   - `<HUGGINGFACE_TOKEN>` — `Social Media AI Publisher (1).json`
   - `your-email@example.com` — recipient address in `Final_Workflow_inventory.json`
   - `PUT_YOUR_SERPER_API_KEY_HERE` — `linkedin-serper-ai-qualifier.json` (node **Set Fields**); use your own Serper key in `linkedin-serper scraper.json` too
   - `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` — `SEO - Keywords, Article, Reports.json` (nodes **Run Settings** and **Run Settings1**)
4. Update sheet IDs, Airtable bases, Telegram chat IDs and other resource IDs to your own.
5. For the SEO pipeline, also add a Tavily API key as an HTTP Header Auth credential, and (optional) set `gsc_site` and `ga4_property` in **Run Settings1** to enable the Search Console and GA4 reports.

## Responsible use of the LinkedIn lead workflows

- They only read public Google search results through the Serper API; they do not access LinkedIn accounts or pages.
- Emails or phone numbers are picked up only if they appear in a search snippet and must be treated as unverified.
- AI scores and outreach drafts are based on the headline and snippet text alone, so check each profile manually before contacting anyone and follow LinkedIn's terms and local data-protection rules.
