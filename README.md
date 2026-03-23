# Bella Vista RAG — AI Customer Support Chatbot

An n8n workflow that powers an AI customer support chatbot for **Bella Vista**, an Italian restaurant. Uses Retrieval-Augmented Generation (RAG) to answer customer questions from a knowledge base, handle table bookings, and escalate to human support.

## Features

- Natural language Q&A from a Pinecone vector knowledge base
- Table booking via chat — collects name, email, party size, date/time and sends confirmation email
- Human support escalation — collects contact details and emails the support team
- Persistent conversation memory via PostgreSQL

## Workflow Overview

```
Customer Chat → Rachel AI Agent → Pinecone (knowledge retrieval)
                                → OpenAI GPT-4.1-mini (response generation)
                                → Gmail (booking confirmations / escalation)
                                → PostgreSQL (conversation history)
```

## Tech Stack

| Component | Service |
|-----------|---------|
| Workflow Engine | n8n |
| LLM | OpenAI GPT-4.1-mini |
| Vector Store | Pinecone |
| Chat Memory | PostgreSQL |
| Email | Gmail |

## Setup

### Prerequisites
- n8n instance (self-hosted or cloud)
- Pinecone account with a populated index (restaurant knowledge base)
- PostgreSQL database

### Required Credentials in n8n

| Credential | Used For |
|------------|----------|
| OpenAI API Key | GPT-4.1-mini + Embeddings |
| Pinecone API Key | Vector knowledge base |
| PostgreSQL | Chat memory storage |
| Gmail OAuth2 | Booking & support emails |

### Import & Run

1. Import `Bella Vista RAG.json` into your n8n instance
2. Add all required credentials
3. Populate your Pinecone index with restaurant FAQs, menu, hours, etc.
4. Activate the workflow — the chat webhook will go live
