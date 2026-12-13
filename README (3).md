# Inbound Voice AI Agent — Sweetpea Space Cleaning

## 🎥 Live Demo

Watch the inbound AI voice agent in action, demonstrating automated customer call handling, service qualification, quote generation, calendar availability checks, and appointment booking.

[![Watch Demo](https://img.shields.io/badge/▶_Watch_Demo-Tella-7C3AED?style=for-the-badge)](https://www.tella.com/video/ai-inbound-voice-agent-dci6)


**Client project | Conversational AI · Automated quoting · Calendar booking**

## Overview

An inbound conversational voice agent designed for a UK cleaning services business. It answers incoming calls, identifies the customer's cleaning requirements, provides service quotes and books jobs through a calendar integration. The system is designed to reduce manual call handling and turn customer enquiries into actionable bookings.

## Key capabilities

- Answer business calls and identify the requested cleaning service.
- Qualify residential, deep-cleaning, end-of-tenancy and commercial enquiries.
- Collect relevant property details and customer contact information through a structured conversation.
- Calculate quotes using business-specific pricing and add-on rules.
- Check calendar availability and offer available appointment slots.
- Book confirmed appointments through Cal.com.
- Transfer callers to a human agent when required.
- Extract structured post-call information and send call events to an n8n webhook.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Retell AI | Real-time conversational voice agent |
| OpenAI GPT-4.1 | Conversation reasoning and post-call analysis |
| Cal.com | Availability checks and appointment booking |
| n8n | Webhook-based workflow integration |
| Business knowledge base | Intended source for service information and pricing |

## System architecture

```mermaid
flowchart TD
    A[Incoming business call] --> B[Retell AI voice agent]
    B --> C[GPT-4.1 conversation engine]
    C --> D[Service and property qualification]
    D --> E[Business pricing knowledge base]
    E --> F[Quote generation]
    F --> G[Cal.com availability check]
    G --> H[Cal.com appointment booking]
    H --> I[Booking confirmation]
    C --> J[Human transfer when required]
    B --> K[Post-call analysis]
    K --> L[n8n webhook]
```

## Conversation workflow

```mermaid
flowchart TD
    A[Answer incoming call] --> B[Identify service and customer]
    B --> C[Collect property requirements]
    C --> D{Service type}
    D -->|Residential or end-of-tenancy| E[Calculate quote]
    D -->|Commercial| F[Offer site assessment]
    E --> G[Collect contact details]
    F --> G
    G --> H[Ask for preferred day]
    H --> I[Check calendar availability]
    I --> J[Offer available slots]
    J --> K{Customer accepts a slot?}
    K -->|Yes| L[Book appointment]
    K -->|Try another day| I
    K -->|Not proceeding| N[Close call]
    L --> M[Confirm booking after success]
    M --> N
    N --> O[Extract post-call data]
```

## Engineering highlights

- **Structured conversation:** one question at a time with context reuse to avoid unnecessary repetition.
- **Knowledge-grounded quoting:** the prompt instructs the agent to use approved prices and not invent service information.
- **Tool calling:** dedicated functions for calendar availability, booking, human transfer and call termination.
- **Scheduling guardrails:** offer only returned free slots, respect business hours and validate the selected slot against the latest availability response.
- **Human escalation:** support for transferring complex or sensitive enquiries to a human.
- **Structured extraction:** post-call analysis captures customer name, postcode, bedroom and bathroom counts, service type, quote, appointment time, contact information and booking status.

## Business value

- Reduces repetitive manual call handling.
- Standardizes lead qualification and quotation.
- Helps convert inbound enquiries into scheduled jobs.
- Provides structured information for subsequent business workflows.

## Portfolio and deployment notes

This case study documents the intended behavior of the supplied Retell agent configuration. Private webhook URLs, identifiers, telephone numbers, customer information and proprietary pricing are intentionally omitted. The export does not contain an attached knowledge-base ID and is marked unpublished; live deployment, pricing content and downstream n8n workflows are not independently verified here.

## Author

**Sohaib Chaudhry** — AI Automation Engineer | Agentic AI | Voice AI | Workflow Automation
