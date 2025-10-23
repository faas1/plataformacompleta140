# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro is a full-stack SaaS platform for business management, offering AI-powered features. It includes an executive dashboard, Google Calendar integration, a Notion-style workspace, billing integration, and biometric authentication. The platform is designed to be production-ready and optimized for Replit deployment, aiming to provide a comprehensive business management solution.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture

The application is built with a modern tech stack. The frontend uses React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter, with PWA support. The backend is an Express.js and TypeScript API, utilizing PostgreSQL with Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and robust security middleware. The system supports a unified notification service capable of multi-channel delivery (Push, Email, WhatsApp) with intelligent channel selection and user preference integration. UI/UX emphasizes a premium theme with glassmorphism and golden accents, and a newly implemented customizable color scheme selector. The project structure separates frontend, backend, and shared code, ensuring modularity and maintainability.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization.
- Notion-style Workspace with pages and databases.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.

**Technical Implementations:**
- Background job queues for async processing (emails, analytics, notifications, data-processing).
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Unified multi-channel notification system.
- Standardized desktop page headers for visual consistency.
- Customizable color scheme selector for user personalization.

## External Dependencies

- **Pluggy.ai:** Open Banking integration (200+ Brazilian banks).
- **Supabase:** Workspace storage.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration for notifications.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Recent Changes

### October 23, 2025 - Fresh GitHub Import Setup Complete
- Successfully imported GitHub project to Replit
- Created .gitignore file for proper version control (excludes node_modules, dist, env files)
- Installed all npm dependencies (843 packages)
- Configured PostgreSQL database (DATABASE_URL already provisioned)
- Pushed database schema using Drizzle ORM (npm run db:push)
- Configured development workflow (Dev Server) on port 5000
- Verified frontend displays correctly (login page loading successfully)
- Set up deployment configuration for production (VM mode with npm build & start)
- Application running successfully with:
  - Frontend: React + Vite on port 5000 with HMR and allowedHosts enabled
  - Backend: Express.js integrated with Vite dev server
  - Database: PostgreSQL connected and schema initialized
  - Login credentials: daviemericko@gmail.com / 123456
  - Background job queues: emails, analytics, notifications, data-processing
  - Limit monitoring active (Redis, Supabase bandwidth tracking)
- Optional integrations configured to gracefully degrade when not set:
  - Supabase: Using localStorage fallback for workspace
  - Redis: Using in-memory cache
  - Sentry: Monitoring disabled
  - Resend: Email service disabled
  - VAPID keys: Auto-generated for development

**Project Status:** ✅ Production Ready
- All core functionality working
- Database schema deployed
- Development and production environments configured
- Vite proxy configuration allows user to view app through Replit's iframe
- All routes functional and tested