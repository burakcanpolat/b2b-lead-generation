<div align="center">

# B2B Lead Generation System

**End-to-end automation pipeline that discovers leads, writes personalized German cold emails, classifies replies, and handles GDPR-compliant deletion.**

Built for 3 clients across real estate, healthcare, and education sectors in Germany. Co-developed with Onur Polat, ongoing.

*Source code is proprietary. This document describes the architecture and outcomes.*

<br/>

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-00C853?style=for-the-badge&logo=apify&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<br/>

![Workflows](https://img.shields.io/badge/Workflows-4_Pipelines-blue?style=for-the-badge)
![Clients](https://img.shields.io/badge/Clients-3_Active-brightgreen?style=for-the-badge)
![GDPR](https://img.shields.io/badge/GDPR-Fully_Compliant-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production-success?style=for-the-badge)

</div>

---

<details>
<summary><kbd>Table of Contents</kbd></summary>

- [Context](#context)
- [Results](#results)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Key Decisions](#key-decisions)
- [My Role](#my-role)

</details>

## Context

Three small-to-mid-size companies in Germany needed a way to reach potential B2B customers without hiring dedicated sales teams. Their sectors (real estate, healthcare, and education/consulting) each had specific target audiences, but the underlying challenge was the same: finding relevant businesses, writing a credible first-contact email in German, and following up consistently.

Before this system existed, outreach was manual. Someone would search Google Maps, visit each company's website, look for a contact email, draft a personalized message, and send it. For a batch of 50 leads, this could take an entire workday. Follow-ups were sporadic. When replies came back, there was no structured way to distinguish genuine interest from polite rejections or GDPR deletion requests. That last point matters in Germany, where data protection regulations require prompt and verifiable deletion when requested.

We built an automation system that handles the full cycle: discovering leads from Google Maps, scraping and enriching company data, generating personalized German emails with AI, sending in controlled batches, classifying every reply by intent, and automatically executing GDPR deletion flows when required. The same core architecture serves all three clients, with sector-specific prompt adjustments for each.

## Results

| Metric | Before | After |
|:-------|:------:|:-----:|
| **Lead research per batch** | ~1 full workday (50 leads) | Automated |
| **Email personalization** | Manual drafting | AI-generated, sector-specific |
| **Reply classification** | Manual reading | 4-way intent classification |
| **GDPR deletion requests** | Manual handling | Automated deletion + confirmation |
| **Follow-up consistency** | Sporadic | Scheduled, every qualifying lead |

## How It Works

The system runs as four connected n8n workflows, each handling a distinct phase of the outreach cycle.

- **Lead Discovery.** An operator enters a city and keyword (or a direct Google Maps URL). Apify scrapes the matching businesses, returning names, addresses, phone numbers, and website URLs. Each website is then scraped for structured data: contact emails, social media profiles, service descriptions, and legal page information.
- **Email Generation.** For each lead, the AI receives the enriched company profile and writes a personalized cold email in German. The prompt follows a problem-first structure: identify a likely pain point for that industry, propose how automation addresses it, and close with a low-commitment call to action. If no email was found on the main site, a fallback step extracts one from the company's legal/imprint page.
- **Controlled Sending.** A scheduled workflow picks up unsent leads in batches during business hours (weekdays only) and sends via SMTP. Each send updates the lead's status in the tracking sheet. Rate limiting keeps volume well below spam thresholds.
- **Reply Handling.** An IMAP trigger monitors incoming replies. When a reply arrives, the system looks up the sender, then uses AI to classify the intent into one of four categories: positive interest (draft a response), neutral acknowledgment (no action), disinterest (deactivate for follow-ups), or GDPR deletion request (delete all data and send a confirmation email in German). Positive replies get an AI-drafted response saved as a Gmail draft for human review before sending.
- **Follow-up.** A scheduled workflow identifies leads that were contacted months earlier but never replied, and sends a single follow-up email. Leads that were soft-deleted or GDPR-deleted are excluded.

All lead states are tracked in Google Sheets, which serves as both a lightweight database and a client-visible dashboard. Each lead moves through a defined state machine: created, sent, draft created, soft-deleted, deleted, or follow-up sent.

## Architecture

```mermaid
flowchart LR
    subgraph Discovery
        A[Google Maps<br/>via Apify]
        B[Website Scraping<br/>via Apify]
    end

    subgraph Enrichment
        C[AI Data Extraction<br/>GPT-4o-mini]
        D[Email Generation<br/>GPT-4o-mini]
    end

    subgraph Outreach
        E[SMTP Batch Sender<br/>Scheduled]
        F[IMAP Reply Monitor]
    end

    subgraph Classification
        G[Intent Classifier<br/>4-way routing]
    end

    subgraph Storage
        H[(Google Sheets<br/>State Machine)]
    end

    A --> B --> C --> D --> H
    E --> H
    H --> E
    F --> G
    G -->|Positive| I[Gmail Draft]
    G -->|GDPR Delete| J[Delete + Confirm]
    G -->|No Interest| K[Soft Delete]
    H --> F
```

## Tech Stack

- [**n8n**](https://n8n.io) (4 workflows, ~100+ nodes total) -- orchestration, scheduling, branching logic
- [**OpenAI GPT-4o-mini**](https://openai.com) -- data extraction, email writing, intent classification, reply drafting
- [**Apify**](https://apify.com) -- Google Maps scraping, website content extraction, social media data
- [**Google Sheets**](https://workspace.google.com/products/sheets/) -- lead database, email log, state machine tracking
- [**Google Drive**](https://workspace.google.com/products/drive/) -- report generation and file management
- [**Gmail API**](https://developers.google.com/gmail/api) -- draft creation for human-reviewed replies
- **SMTP/IMAP** -- email sending and reply monitoring
- **JavaScript** -- n8n code nodes for data transformation and parsing

## Key Decisions

<details>
<summary><strong>Google Sheets as the primary data store</strong></summary>
<br/>

For a system handling hundreds (not thousands) of leads per client, Google Sheets offered the best tradeoff. It integrates natively with n8n, requires no database administration, and gives clients direct visibility into their lead pipeline without needing a separate dashboard. The sheets serve as both the operational database and the client-facing report. If volume grows significantly, the migration path to PostgreSQL or Supabase is straightforward since the data model is simple and flat.

</details>

<details>
<summary><strong>4-way intent classification instead of binary</strong></summary>
<br/>

The initial version only distinguished two reply types: positive contact or deletion request. In practice, many replies fell into grey areas. A polite "we have noted your email" is not the same as genuine interest, and "please do not contact us again" without mentioning data deletion has different legal implications than a GDPR request. We expanded to four categories (positive, neutral, disinterest, GDPR deletion), each mapped to a specific automated action. This reduced unnecessary draft creation and ensured GDPR compliance was handled precisely, not broadly.

</details>

<details>
<summary><strong>Problem-first email structure</strong></summary>
<br/>

German B2B communication values directness and relevance. We designed the email prompt to open with a hypothesis about the recipient's industry pain point rather than an introduction about the sender. The AI draws this hypothesis from the enriched company data: if the business runs parallel construction projects, the opening addresses coordination overhead; if they are active on social media, it addresses content creation effort. This approach consistently outperformed generic introductions in reply rates.

</details>

<details>
<summary><strong>Separate prompt engineering per AI task</strong></summary>
<br/>

Rather than using a single large prompt, we built six specialized prompts, each tuned for a specific task: website data extraction, legal page email extraction, social media analysis, email writing, intent classification, and positive reply drafting. Each has its own temperature setting (0.2 for classification, 0.7 for email writing) and output format. This separation made it possible to iterate on one component (for example, tightening intent classification) without risking regressions in another (such as email tone).

</details>

## My Role

Co-developed with Onur Polat, ongoing project. I designed the prompt engineering layer (all six AI prompts), built the intent classification system including the expansion from two to four categories, and handled the GDPR compliance flow. I also adapted the core pipeline for each client's sector, adjusting the email tone, target keywords, and follow-up strategy. My co-developer handled the n8n workflow infrastructure, Apify integration, and the Google Sheets state machine. We collaborated on the overall architecture and jointly troubleshot production issues across all three client deployments.
