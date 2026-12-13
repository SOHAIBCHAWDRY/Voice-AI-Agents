# Outbound Voice AI Agent — Sweetpea Space Cleaning

**Client project | Website lead follow-up · Conversational AI · Appointment booking**

## Overview

An outbound conversational voice agent designed for a UK cleaning services business. When a prospective customer submits an enquiry through the website, an n8n workflow passes the lead information to Retell AI to initiate a personalized outbound call. The agent explains the relevant service, qualifies the customer's requirements, provides a quote and books an appointment if the lead is interested.

## Key capabilities

- Trigger outbound calls from website enquiry submissions.
- Personalize conversations with information already supplied by the lead.
- Explain relevant cleaning services and clarify missing requirements.
- Calculate service quotes using business-specific pricing rules.
- Check calendar availability and book confirmed appointments through Cal.com.
- Handle callback requests, objections and uninterested leads politely.
- Extract structured post-call information for downstream workflows.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Website enquiry form | Lead capture and call trigger source |
| n8n | Workflow orchestration and dynamic variable injection |
| Retell AI | Outbound conversational voice calls |
| OpenAI GPT-4.1 | Conversation reasoning and post-call analysis |
| Cal.com | Availability checks and appointment booking |
| Business knowledge base | Intended source for service information and pricing |

## System architecture

```mermaid
flowchart TD
    A[Website enquiry form] --> B[n8n lead workflow]
    B --> C[Pass lead context to Retell AI]
    C --> D[Outbound voice call]
    D --> E[GPT-4.1 conversation engine]
    E --> F[Service and lead qualification]
    F --> G[Business pricing knowledge base]
    G --> H[Quote generation]
    H --> I{Lead wants to book?}
    I -->|Yes| J[Cal.com availability check]
    J --> K[Cal.com appointment booking]
    K --> L[Booking confirmation]
    I -->|No| M[Callback discussion or polite close]
    D --> N[Post-call analysis]
    N --> O[n8n webhook]
```

## Conversation workflow

```mermaid
flowchart TD
    A[Lead submits form] --> B[Initiate outbound call]
    B --> C[Introduce company and reference enquiry]
    C --> D{Lead available and interested?}
    D -->|Busy| E[Ask for preferred callback window]
    D -->|Not interested| F[Close politely]
    D -->|Yes| G[Confirm service and collect missing details]
    G --> H{Service type}
    H -->|Residential or end-of-tenancy| I[Provide quote]
    H -->|Commercial| J[Offer site assessment]
    I --> K{Interested in booking?}
    J --> K
    K -->|Yes| L[Check calendar availability]
    K -->|No| F
    L --> M[Offer free slots]
    M --> N{Slot accepted?}
    N -->|Yes| O[Book appointment]
    N -->|Try another day| L
    N -->|Not proceeding| F
    O --> P[Confirm booking after success]
    P --> Q[End call and extract outcome]
    E --> Q
    F --> Q
```

## Dynamic lead context

The agent configuration defines the following variables, supplied by n8n at call start:

| Variable | Purpose |
| --- | --- |
| `first_name` | Personalized greeting |
| `email` | Existing lead email |
| `phone` | Destination phone number |
| `service_type` | Service selected on the website |
| `message` | Additional enquiry details |

The agent reuses supplied information instead of making the customer repeat it.

## Engineering highlights

- **Event-driven orchestration:** website enquiry triggers the outbound lead follow-up flow.
- **Context-aware personalization:** the conversation references the original enquiry and asks only for missing information.
- **Knowledge-grounded quoting:** approved pricing rules guide the quote calculation.
- **Tool calling:** dedicated calendar availability and appointment booking functions.
- **Scheduling guardrails:** only returned free slots are offered, and the selected slot is validated against the latest availability response.
- **Lead handling:** the agent can discuss a preferred callback window or politely end the call when the lead is not interested. Automatic callback scheduling is not demonstrated by the supplied export.
- **Post-call analysis:** captures service type, quote, appointment time, customer details and outcome, including follow-up, voicemail and no-answer statuses.

## Business value

- Helps reduce the time between website enquiry and customer contact.
- Automates repetitive lead qualification and appointment scheduling.
- Provides consistent service explanations and quotations.
- Helps convert interested leads into bookings and gives operations structured call outcomes.

## Portfolio and deployment notes

This case study documents the intended behavior of the supplied Retell agent configuration and the described website-to-n8n integration. Private webhook URLs, identifiers, telephone numbers, customer information and proprietary pricing are intentionally omitted. The export does not contain an attached knowledge-base ID and is marked unpublished; the website trigger, live deployment and downstream n8n workflows are not independently verified here. Obtain appropriate permission for outbound calls and honor opt-out requests.

## Author

**Sohaib Chaudhry** — AI Automation Engineer | Agentic AI | Voice AI | Workflow Automation
