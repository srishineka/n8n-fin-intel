# FinIntel

FinIntel is a full-stack financial intelligence platform for organizing company research, ingesting documents, monitoring market signals, and generating reporting workflows. The project combines a React frontend with a Node.js backend and automation pipelines for document ingestion and alerts.

## What the project includes

- Authentication and organization-based access control
- Company and market data exploration
- AI-assisted chat and research workflows
- Document ingestion with vector search support
- Alert and reporting workflows
- n8n automation integrations

## Tech stack

- Frontend: React, TypeScript, Vite, Tailwind CSS, React Query
- Backend: Node.js, Express, TypeScript, Supabase, LangChain, Gemini
- Automation: n8n
- Data services: Supabase Postgres, Storage, and pgvector

## Repository structure

- backend/: Express API, services, modules, and database migrations
- frontend/: React application and UI components
- n8n/: workflow definitions for ingestion, monitoring, and alerts
- supabase/: SQL migrations and database setup

## Getting started

### 1. Install dependencies

From the repository root:

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure environment variables

Create a .env file in the backend directory with the variables required by the application, including:

```env
PORT=3001
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
JWT_SECRET=your_jwt_secret
GOOGLE_GEMINI_API_KEY=your_gemini_key
FINNHUB_API_KEY=your_finnhub_key
FRONTEND_URL=http://localhost:5173
```

### 3. Start the applications

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm run dev
```

The frontend will typically run at http://localhost:5173 and the backend at http://localhost:3001.

## Development notes

- The backend uses TypeScript and runs through tsx in development mode.
- The frontend uses Vite for local development and bundling.
- Supabase migrations are stored in the supabase/migrations directory and should be applied to your Supabase project.
- The n8n workflow files can be imported into an n8n instance for automation.

## Next steps

If you are setting up the project for the first time, the most important follow-up tasks are:

1. Create and configure your Supabase project
2. Apply the SQL migrations
3. Add the required API keys and secrets to the backend environment file
4. Start the backend and frontend services
5. Import the n8n workflows if you want automated ingestion and alerts
