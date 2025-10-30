# Project Requirements Document (PRD)

## 1. Project Overview

**ai-lite-erp (SME Edition)** is a lightweight, modular ERP platform designed for small and medium-sized enterprises. It combines core business modules—inventory, sales (PoS), and customer management—with AI-powered features like an intelligent chat copilot and document understanding. Built on Next.js, Clerk, Supabase, and shadcn/ui, this starter kit provides a secure, scalable foundation so teams can focus on their unique business logic instead of boilerplate setup.

The main problems it solves are rapid development of multi-tenant ERP functionality, secure user onboarding, and data isolation, while enabling AI-driven insights and streamlined payment processing. Success is measured by how quickly a developer can spin up a new ERP instance, onboard users into their own organization namespace, and see working modules for products, sales, and AI assistance—all deployed on Vercel with minimal configuration.

**Key Objectives / Success Criteria:**
- Deployable ERP starter in under 10 minutes.
- Secure sign-up and multi-tenant data isolation via Clerk authentication and Supabase RLS.
- Working CRUD modules for products, customers, and invoices.
- Integrated AI Copilot for contextual assistance using Google’s Gemini 2.5 with RAG.
- End-to-end QRIS payment flow with real-time status updates.

---

## 2. In-Scope vs. Out-of-Scope

**In-Scope (v1.0):**
- User authentication & organization management with Clerk (email/password, SSO).
- Multi-tenant database schema on Supabase with Row Level Security.
- Core ERP modules: Products, Customers, Invoices & Transactions.
- PoS interface for QRIS payments and webhook handling.
- AI Copilot chat: prompt retrieval from Supabase, RAG prompt augmentation, streaming responses.
- Document ingestion route: upload to Supabase Storage, call Gemini Vision API, store parsed JSON.
- UI built with Next.js App Router, Tailwind CSS, and shadcn/ui components (dark mode included).
- Real-time updates via Supabase Realtime subscriptions.
- Deployment on Vercel with automated migrations and environment management.

**Out-of-Scope (v1.0):**
- Advanced ERP modules (HR, payroll, accounting beyond simple invoicing).
- Mobile app or offline-first support.
- Multi-currency or multi-language features.
- Deep analytics/dashboarding beyond basic AI insights.
- Third-party integratio­ns beyond QRIS payment gateways.
- Detailed audit logs or compliance certifications (e.g., SOC2).

---

## 3. User Flow

When a new user lands on the application, they see a clean signup page powered by Clerk. After entering their details or using SSO, Clerk triggers a webhook to provision their user profile, organization record, and membership role in Supabase. The user is then redirected to the main dashboard, where a left-side navigation bar lists modules: Dashboard Overview, Products, Sales, Customers, and AI Copilot. The header shows their organization name and a profile avatar with a dropdown for settings and logout.

From the dashboard, the user can click "Products" to view or add inventory items via a server-side rendered table and modal form. Moving to "Sales," they can generate invoices, open the PoS interface, and initiate a QRIS payment. Upon tapping "Pay," the front end calls the `/api/payments/qris` route to fetch a QR code. The subsequent payment confirmation arrives via `/api/webhooks/payment`, and the invoice status updates in real time. At any time, the user can open the AI Copilot chat widget to ask questions. The chat route performs a Supabase query to gather context, sends it with the user prompt to Gemini, and streams the response back into the UI.

---

## 4. Core Features

- **Authentication & Onboarding**: Clerk integration with email, password, and SSO; webhook to populate `profiles`, `organizations`, and `organization_members`.
- **Multi-Tenant Data Isolation**: Supabase database with Row Level Security based on `organization_id` from JWT token.
- **Product Management**: CRUD UI and API routes for inventory items, including stock level adjustments.
- **Sales & Invoicing**: Invoice creation, line items, price calculations, and status tracking.
- **QRIS Payment Integration**: API route (`/api/payments/qris`) to request QR codes, webhook endpoint for payment confirmations, signature validation, and related database updates.
- **Real-Time Updates**: Supabase Realtime subscriptions for invoice status and stock changes.
- **AI Copilot (RAG)**: `/api/chat/route.ts` adapted for Google Gemini 2.5, including database retrieval step, prompt construction, and streaming responses.
- **Document Understanding**: New API route to ingest files from Supabase Storage, call Gemini Vision API, and store extracted JSON in `document_uploads`.
- **UI Components**: Consistent design using shadcn/ui and Tailwind CSS, with support for dark mode and responsive layouts.

---

## 5. Tech Stack & Tools

Frontend:
- Next.js 15 (App Router) with Server and Client Components
- TypeScript for type safety
- Tailwind CSS v4 & shadcn/ui component library

Backend & Services:
- Supabase (PostgreSQL, RLS, Realtime, Storage, Edge Functions)
- Clerk for authentication & user/session management
- Vercel AI SDK as integration layer
- Google Gemini 2.5 API for LLM and Vision capabilities
- QRIS payment gateway SDK (e.g., Midtrans or Xendit)

Deployment & Development:
- Vercel for hosting Next.js and Edge Functions
- VS Code with Git integration
- Optional IDE plugins: Cursor AI Assistant, Windsurf for code navigation

---

## 6. Non-Functional Requirements

**Performance:**
- API responses < 500ms for common queries
- Page Time to First Byte (TTFB) < 200ms in production on Vercel

**Security:**
- All routes protected by Clerk middleware
- SSL/TLS for all data in transit
- Supabase RLS policies enforced on every table
- JWT-based server-side Supabase client using Clerk token

**Usability:**
- Fully responsive UI on desktop and tablet
- Clear error messages and loading indicators
- Dark mode support by default

**Compliance:**
- Data isolation per organization (can support GDPR requirements)
- Option to enable data retention policies in Supabase

---

## 7. Constraints & Assumptions

- **Services Available:** Assumes availability of Clerk, Supabase, Vercel, and Google Gemini 2.5 APIs in the target region.
- **Network Dependency:** Real-time features depend on stable WebSocket connections for Supabase Realtime.
- **RLS Setup:** Correct RLS policies must be in place before any data is accessible.
- **API Keys:** Secure environment variables for Clerk, Supabase, payment gateway, and Gemini credentials.
- **Prompt Latency:** LLM streaming performance may vary based on prompt size and network.

---

## 8. Known Issues & Potential Pitfalls

- **API Rate Limits:** Third-party services (Gemini, payment gateway) may throttle requests. Implement exponential backoff and request caching if needed.
- **RLS Misconfiguration:** Missing or incorrect policies can expose data. Always test with multiple organizations and roles.
- **Realtime Sync Delays:** Supabase Realtime may lag under heavy load—consider polling fallback for critical flows.
- **Large Document Uploads:** Vision API may reject extremely large files. Enforce file size limits and pre-processing (e.g., PDF page extraction).
- **Webhook Reliability:** Payment gateway webhooks can fail or retry. Validate idempotency and signature checks on each call.

**Mitigation Guidelines:**
- Centralize error handling in Next.js API routes.
- Log events and errors to a monitoring service (e.g., Sentry).
- Write integration tests for RLS policies and payment workflows.
- Use feature flags for AI and payment modules during rollout.


---

This PRD serves as the definitive reference for all upcoming technical documents—frontend guidelines, backend structure, file conventions, and more. All feature details, data flows, and constraints are captured to ensure zero ambiguity when translating requirements into code.