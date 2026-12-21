# AI Lead Generation & Qualification System

### Agentic Research V2

An intelligent B2B lead generation and qualification system designed to automate business discovery, website research, prospect evaluation, and evidence-based lead scoring using multi-provider AI orchestration.

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![Groq](https://img.shields.io/badge/Groq-AI_Inference-F55036)
![Gemini](https://img.shields.io/badge/Gemini-AI_Research-4285F4)
![Python](https://img.shields.io/badge/Python-Backend-3776AB)
![Docker](https://img.shields.io/badge/Docker-Infrastructure-2496ED)
![Status](https://img.shields.io/badge/Status-Working_Prototype-success)

---

## 📌 Project Overview

This project automates the process of discovering, researching, evaluating, and ranking potential B2B clients based on configurable campaign requirements.

Unlike traditional lead generation workflows that simply collect contact information, this system evaluates business relevance, supporting evidence, geographic suitability, and potential service opportunities before selecting qualified prospects.

The system integrates multiple AI providers, self-hosted search infrastructure, a custom website research service, and deterministic validation logic.

## 🎯 Business Problem

Traditional lead generation involves several time-consuming manual processes:

- Searching for potential business clients.
- Visiting individual company websites.
- Collecting publicly available business contact information.
- Evaluating industry and location relevance.
- Identifying potential service opportunities.
- Removing duplicate and irrelevant prospects.
- Organizing and prioritizing qualified leads.

Without proper validation, automated lead generation can also produce inaccurate, irrelevant, or unsupported results.

## 💡 Proposed Solution

An automated research and qualification pipeline that transforms campaign requirements into structured, evidence-supported business prospect records.

The system combines AI reasoning with rule-based validation to improve reliability while retaining human oversight for uncertain candidates.

## ⚙️ Key Features

| Feature | Description |
|---|---|
| Campaign Configuration | Configurable service, target industry, location, lead count, and minimum qualification score |
| Automated Business Discovery | Discovers potential businesses using self-hosted search infrastructure |
| Domain Deduplication | Removes duplicate domains and filters irrelevant search results |
| Website Research | Collects publicly available business information through a custom research service |
| AI Lead Qualification | Evaluates business suitability against campaign requirements |
| Multi-Provider Orchestration | Uses Groq and Google Gemini for qualification and research |
| Provider Fallback | Routes processing to an alternative AI provider when required |
| Autonomous Research Agent | Performs additional research when existing information is insufficient |
| Evidence Validation | Checks supporting evidence and source provenance |
| Lead Scoring | Scores and ranks prospects using configurable qualification criteria |
| Manual Review | Routes uncertain candidates for human evaluation |
| Rate Limit Management | Controls processing intervals to accommodate provider limitations |
| Persistent Storage | Maintains campaign records and eligible business candidate records |
| Production Safeguards | Prevents synthetic and ineligible candidates from entering production storage |
| Authenticated API | Accepts structured campaign requests through an authenticated webhook |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Campaign Request] --> B[Request Validation]
    B --> C[Business Discovery]
    C --> D[Search Normalization]
    D --> E[Website Research]
    E --> F[Candidate Processing]
    F --> G[Groq Qualification]
    G --> H{Qualification Routing}
    H -->|Provider Fallback| I[Gemini Qualification]
    H -->|Additional Research| J[Autonomous Research Agent]
    H -->|Direct Validation| L[Qualification Validation]
    H -->|Uncertain| M[Manual Review]
    I --> K{Evaluate Fallback Result}
    K --> J
    K --> L
    K --> M
    J --> N[Evidence Validation]
    N --> O[Final Requalification]
    O --> L
    L --> P[Production Eligibility Checks]
    M --> P
    P --> Q[Campaign Reconciliation]
    Q --> R[Lead Ranking and Selection]
    R --> S[Persistent Storage]
    S --> T[Structured Campaign Results]
```

## 📸 Workflow Overview

The complete n8n workflow integrates business discovery, AI qualification, autonomous research, provider fallback, validation, and campaign processing.

### Complete Workflow

![Workflow Overview](workflow-overview.png)

### Business Discovery and Website Research

![Business Discovery](business-discovery.png)

### Multi-Provider AI Qualification and Fallback

![AI Provider Fallback](ai-provider-fallback.png)

### Autonomous Research and Evidence Validation

![Agentic Research](agentic-research.png)

### Campaign Processing and Persistent Storage

![Campaign Processing](campaign-processing.png)

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Groq | Primary AI qualification and requalification |
| Google Gemini | Alternative AI qualification and autonomous research |
| SearXNG | Self-hosted business discovery |
| Python | Custom website research service |
| JavaScript | Data transformation and deterministic validation |
| REST API | Communication between services |
| Webhooks | Authenticated campaign execution |
| JSON | Structured data exchange |
| n8n Data Tables | Persistent campaign and business candidate storage |
| Docker | Self-hosted infrastructure |

## 📊 Qualification Criteria

The system evaluates potential prospects across multiple dimensions:

- Industry relevance.
- Geographic suitability.
- Service relevance.
- Supporting evidence quality.
- Business identity.
- Business contact availability.

Candidates must satisfy the configured qualification requirements before being selected.

Candidates with insufficient or uncertain information can be routed to manual review rather than automatically accepted.

## 🛡️ Reliability and Safety

The workflow incorporates safeguards designed to reduce unsupported AI-generated results and maintain data integrity.

- Structured AI output normalization.
- Deterministic qualification validation.
- Candidate identity reconciliation.
- Supporting evidence provenance checks.
- Duplicate domain prevention.
- Controlled AI provider fallback.
- Limited additional research attempts.
- Provider failure handling.
- Synthetic data exclusion.
- Human review for uncertain candidates.
- No automatic cold email transmission.

Business email source provenance is evaluated separately from email deliverability. Mailbox deliverability verification is not currently implemented.

## 💼 Business Applications

- B2B prospect discovery.
- Sales development research.
- Marketing agency prospecting.
- Business development automation.
- Market research.
- Client acquisition research.
- Sales pipeline preparation.

## 📈 Potential Business Benefits

- Reduced repetitive prospect research.
- More consistent qualification criteria.
- Improved organization of business research.
- Prioritized prospect selection.
- Reduced reliance on unsupported AI-generated information.
- Greater visibility into qualification decisions.
- Human oversight for uncertain results.

## 🎥 Video Demonstration

Watch the complete automation, from requesting a lead generation campaign through a custom-built AI assistant to receiving a structured Excel report.

[![Watch the Video Demonstration](https://img.youtube.com/vi/tKVxJWyE1ZI/maxresdefault.jpg)](https://youtu.be/tKVxJWyE1ZI)

*Click the thumbnail to watch the demonstration.*

## 🧪 Testing & Validation

The workflow was tested using a real lead generation campaign targeting digital marketing agencies in New York, USA.

| Metric | Observed Result |
|---|---|
| Execution status | Successful |
| Businesses researched | 27 |
| Requested qualified leads | 10 |
| Qualified leads | 5 |
| Requires further research | 20 |
| Validation failures | 5 |
| Excluded businesses | 5 |
| Excel report generation | Successful |
| Automatic outreach | Disabled |

*Some result categories overlap. Uncertain prospects are retained for human review rather than automatically qualified.*

## 📋 Project Status

**Working Prototype — Agentic Research V2**

The workflow architecture and core automation components have been implemented. Further functional testing, performance evaluation, and reliability improvements are ongoing.

## 🔒 Security and Intellectual Property

This repository serves as a public technical portfolio and project case study.

The original workflow configuration, proprietary prompts, internal service endpoints, credentials, and private implementation files are intentionally excluded.

## 👨‍💻 Author

**Justine Daniel Cabawatan**

AI & Workflow Automation Specialist

Focused on building practical AI-powered automation systems, business process integrations, and intelligent workflows.
