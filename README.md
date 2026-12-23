<div align="center">

# AI Arch Edu

**Interactive computer architecture learning and AI-assisted study support.**

`React` · `Vite` · `Express` · `Prisma` · `PostgreSQL` · `Gemini`

</div>

## Overview

AI Arch Edu is an educational web project about computer architecture. It combines learning materials, account screens, AI chat and image-based explanations aimed at helping students understand hardware concepts.

## What it contains

- Educational pages that compare traditional and AI-supported learning approaches.
- Registration, login and profile interfaces.
- Authenticated text chat and image analysis.
- Provider-dependent AI responses with explicit fallback response modes.
- Separate frontend and backend deployment configuration.

AI output is educational assistance; it may be incomplete or inaccurate. Never submit personal student data or sensitive images to external AI providers.

## Repository map

~~~text
frontend/
  src/pages/         Educational and account pages
  src/components/    Chat and visual components
  src/services/      API requests
backend/
  src/controllers/   Auth, chat and image analysis
  src/routes/        REST routes
  src/middleware/    Authentication and upload handling
  prisma/            User database schema
render.yaml          Backend hosting configuration
netlify.toml         Frontend hosting configuration
~~~

## Development setup

Use Node.js, npm and a local PostgreSQL database. Configure your own local `DATABASE_URL`, `JWT_SECRET`, and optional `GEMINI_API_KEY` or `GEMINI_API_KEYS`; set allowed frontend origins using `CLIENT_URLS`. Never commit provider credentials.

~~~bash
cd backend
npm ci
cp .env.example .env
npm run prisma:generate
npm run prisma:migrate
npm run dev
~~~

Run the frontend from the repository root in a second terminal:

~~~bash
cd frontend
npm ci
cp .env.example .env
# Set VITE_API_BASE_URL to the local backend
npm run dev
~~~

## Build and deployment configuration

~~~bash
# frontend/
npm run build
npm run preview
~~~

[render.yaml](render.yaml) describes the backend service, including its database initialization and `/api/health` endpoint. [netlify.toml](netlify.toml) describes the frontend build and SPA redirects. Review environment settings and automatic deploy behavior with the hosting owner before linking or publishing. Use a test database, and do not run schema changes against production just to verify documentation.
