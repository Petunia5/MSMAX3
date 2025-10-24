# MSMAX AI MVP Technical Build Plan

## 1. Project Overview
MSMAX AI is a SaaS automation platform for service-based businesses (e.g., landscaping, washing, construction, maintenance). The MVP must automate quotes, scheduling, follow-ups, CRM updates, performance analytics, employee management, and customer self-service through AI-driven workflows.

## 2. Target Stack
- **Frontend:** React, Next.js, Tailwind CSS
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL (Supabase hosted)
- **Authentication:** Clerk (or Supabase Auth as alternative)
- **Hosting:** Vercel (frontend), Render (backend), Supabase (database)
- **Primary Dependencies**
  - Backend: `fastapi`, `uvicorn`, `openai`, `psycopg2-binary`, `sqlalchemy`, `python-dotenv`
  - Frontend: `next`, `react`, `react-dom`, `tailwindcss`, `axios`

## 3. Repository Structure
```
/msmax-ai/
├── frontend/
│   ├── pages/
│   │   ├── index.js
│   │   ├── dashboard.js
│   │   ├── clients.js
│   │   ├── quotes.js
│   │   └── settings.js
│   ├── components/
│   │   ├── Navbar.js
│   │   ├── QuoteGenerator.js
│   │   ├── ClientList.js
│   │   └── StatsPanel.js
│   ├── styles/
│   │   └── globals.css
│   └── utils/
│       └── api.js
├── backend/
│   ├── main.py
│   ├── routes/
│   │   ├── clients.py
│   │   ├── quotes.py
│   │   ├── ai.py
│   │   └── stats.py
│   ├── models/
│   │   ├── client.py
│   │   ├── quote.py
│   │   └── user.py
│   ├── services/
│   │   ├── openai_service.py
│   │   ├── quickbooks_service.py
│   │   └── stripe_service.py
│   └── database.py
├── .env
└── README.md
```

## 4. Data Models
### Clients
| Field    | Type |
|----------|------|
| id       | int  |
| name     | text |
| email    | text |
| phone    | text |
| address  | text |
| notes    | text |

### Quotes
| Field      | Type                          |
|------------|------------------------------|
| id         | int                           |
| client_id  | int (FK → clients.id)         |
| description| text                          |
| price      | numeric                       |
| status     | text (`draft`, `sent`, `approved`)|
| created_at | timestamp                     |

### Tasks / Jobs
| Field     | Type                  |
|-----------|----------------------|
| id        | int                   |
| client_id | int (FK → clients.id) |
| title     | text                  |
| date      | date                  |
| status    | text                  |

### Sales Pipeline Stages
1. Clients potentiels à contacter
2. Soumission envoyée
3. Facture envoyée
4. Facture en attente de paiement
5. À booker dans l'agenda
6. Booké dans l'agenda

## 5. Core API Routes (FastAPI)
- `/clients`
  - `GET`: list clients
  - `POST`: add client
  - `PUT /{id}`: update client
  - `DELETE /{id}`: remove client
- `/quotes`
  - `GET`: list quotes
  - `POST`: create quote
  - `PUT /{id}`: update quote
  - `DELETE /{id}`: delete quote
- `/ai/generate_quote`
  - Accepts `{ client_name, description }`
  - Returns `{ title, description, suggested_price }`
  - Uses GPT-4 Turbo to draft proposals
- `/stats`
  - Aggregate revenue, client count, approved quote totals, pipeline metrics, and job schedule summaries

### Sample AI Integration (`backend/services/openai_service.py`)
```python
import openai
import os

openai.api_key = os.getenv("OPENAI_API_KEY")

def generate_quote(client_name: str, description: str) -> dict:
    prompt = (
        f"Rédige un devis professionnel pour {client_name}. "
        f"Description du projet: {description}. "
        "Fournis un titre, un texte de devis complet et un prix suggéré."
    )
    response = openai.ChatCompletion.create(
        model="gpt-4-turbo",
        messages=[
            {
                "role": "system",
                "content": "Tu es un assistant commercial MSMAX spécialisé en services extérieurs."
            },
            {"role": "user", "content": prompt}
        ],
    )
    return response.choices[0].message.content
```

## 6. Frontend UI Requirements
- **Dashboard**
  - Totals: revenue, clients, approved quotes, scheduled jobs
  - KPI cards plus a lightweight chart (mock data initially)
- **Clients Page**
  - Table listing name, address, phone, status tags, and action buttons
  - "+ Ajouter un client" modal form
- **Quotes Page**
  - List of quotes with status chips and quick filters
  - "+ Créer avec IA" button opening modal with client selection and description field
  - Modal integrates with `/ai/generate_quote`
- **Sales Pipeline (Kanban)**
  - Trello-style column board for pipeline stages
  - Drag-and-drop client cards, stage deadlines, multi-service tagging
- **Calendar & Scheduling**
  - Calendar view (weekly/daily) for jobs with linked clients and crews
  - Auto-scheduling helper leveraging job durations and geo coordinates
- **Employee Mobile Portal**
  - Clock-in/out with geofencing, job itinerary, live progress tracking, pause/break handling
  - Automatic performance metric updates per job and employee
- **Client Portal**
  - Passwordless login via phone/email OTP
  - View & pay invoices, review & accept quotes, view upcoming/past services
  - Request additional services with instant price estimates
  - Referral program links and contest participation
- **Messaging & AI Agent**
  - Central chatbot/voice assistant able to read/write CRM data, dispatch quotes, send invoices, book appointments, schedule follow-ups, trigger Zapier automations, and analyze metrics

## 7. Automation & Integrations
- **Sales & Customer Service**
  - AI handles incoming calls/messages, populates CRM, schedules visits, and sends follow-ups
  - Auto-generate and dispatch quotes/invoices via email and SMS, including payment links
  - Set follow-up dates for pending quotes/invoices and update pipeline stages automatically
- **Employee Operations**
  - Shift scheduling, job assignment, equipment allocation, payroll exports to QuickBooks or similar
  - Track time per job (GPS-enabled clock-in/out), update performance dashboards, manage warnings & rankings
- **Calendar Orchestration**
  - Optimize daily routes, send pre-visit notifications, estimate durations
  - Provide employees with step-by-step itinerary, auto-start timers per job, maintain real-time progress view
- **Zapier/Make Hooks**
  - Provide webhooks/endpoints for invoicing, accounting, marketing workflows, and external integrations

## 8. Data & Analytics
- Capture key financial, time, and material usage metrics for each job
- Maintain service-specific performance baselines for price estimation
- Generate profitability and employee ranking dashboards
- Power an AI-driven pricing estimator using historical job metrics (e.g., lawn area vs. mowing time)

## 9. Launch Checklist
1. Initialize repo structure and environments (Next.js frontend, FastAPI backend)
2. Implement database schema and ORM models via SQLAlchemy
3. Build CRUD routes and AI service endpoints
4. Implement React pages/components with Tailwind styling
5. Connect frontend to backend via Axios API client
6. Configure authentication (Clerk/Supabase Auth)
7. Deploy frontend (Vercel), backend (Render), database (Supabase)
8. Configure environment variables and API keys (.env, platform dashboards)
9. QA end-to-end flows: client onboarding, quote generation, booking, employee mobile, client portal, AI agent automation

## 10. Prompt Script for Copilot / Codex
Use the following staged prompts to accelerate development:
1. **Project Setup**
   - "Initialize a monorepo with `frontend` (Next.js + Tailwind) and `backend` (FastAPI). Provide package installations and base configuration files."
2. **Backend Models & Routes**
   - "Inside `/backend`, create SQLAlchemy models for clients, quotes, tasks, users, and pipeline stages. Implement FastAPI routers for CRUD operations and analytics endpoints as described."
3. **AI Service**
   - "Implement `services/openai_service.py` with a function that generates quote drafts using GPT-4 Turbo based on client data and descriptions."
4. **Frontend Pages & Components**
   - "Build Next.js pages (`index`, `dashboard`, `clients`, `quotes`, `settings`) and shared components (`Navbar`, `QuoteGenerator`, `ClientList`, `StatsPanel`). Integrate Tailwind styling and sample data."
5. **Integrations & Automations**
   - "Add placeholders/services for Stripe payments, QuickBooks accounting, Google Calendar scheduling, and Zapier webhooks."
6. **Client & Employee Portals**
   - "Create authentication flows (passwordless OTP), client self-service portal, and employee mobile operations interface with clock-in/out and job itinerary."
7. **Testing & Deployment**
   - "Document test scenarios and deployment steps for Vercel, Render, and Supabase, including environment variable configuration."

## 11. Future Enhancements
- Voice interface for AI assistant with speech-to-text and telephony integration
- Advanced forecasting and automated capacity planning
- Native mobile apps for field crews (React Native or Flutter)
- Predictive maintenance tracking for equipment
- Multi-tenant architecture and white-labeling for different service businesses

This document encapsulates the blueprint required for Codex/Copilot to generate the MSMAX AI MVP efficiently while ensuring the AI agent can orchestrate end-to-end business workflows.
