# Tech Stack for ai-lite-erp (SME Edition)

This document explains, in plain language, the technologies powering the ai-lite-erp starter kit. It shows how each piece fits together to give you a solid, secure, and user-friendly base for your lightweight, AI-powered ERP system.

## 1. Frontend Technologies

Our frontend is everything your users interact with in their web browser—buttons, forms, dashboards, and more. Here’s what we use and why:

- **Next.js 15 (App Router)**
  - A React-based framework that makes it easy to build fast, SEO-friendly pages.
  - Offers server-side rendering and server components, so pages load quickly and securely.

- **TypeScript**
  - A version of JavaScript that checks for mistakes as you code.
  - Helps catch errors early, keeping the user interface stable and reliable.

- **Tailwind CSS v4**
  - A utility-first styling tool that speeds up writing custom styles.
  - Lets developers create consistent layouts and quickly adjust colors, spacing, and more.

- **shadcn/ui**
  - A collection of ready-made UI components (buttons, forms, modals) built on Tailwind.
  - Ensures a clean, professional look out of the box, with dark mode support.

- **Vercel AI SDK**
  - A set of tools to add AI-powered features (like chat) right in the frontend.
  - Provides a template for integrating your AI Copilot interface smoothly.

These choices mean your app will feel snappy, look polished, and be easy to expand with new screens and components.

## 2. Backend Technologies

The backend powers all the behind-the-scenes work—data storage, user accounts, and AI interactions. Here’s the breakdown:

- **Next.js API Routes & Server Actions**
  - Let you write server-side code alongside your pages.
  - Perfect for handling form submissions, talking to databases, and calling external services.

- **Supabase (PostgreSQL + Edge Functions + Realtime + Storage)**
  - **PostgreSQL database**: Stores all your tables (products, invoices, users, etc.).
  - **Row Level Security (RLS)**: Keeps each company’s data separate and secure.
  - **Edge Functions**: Run small pieces of code close to your users for things like scheduled reports or AI insights.
  - **Realtime**: Pushes live updates (for example, payment status) to the user’s browser instantly.
  - **Storage**: Holds files like invoices or documents for AI processing.

- **Clerk**
  - Handles user registration, login, single sign-on (SSO), and session management.
  - Comes with a built-in user dashboard and secure API tokens.

- **Google Gemini 2.5 (via the Vercel AI pattern)**
  - Powers your AI Copilot and document understanding features.
  - Integrated through customizable server routes that handle prompt construction and streaming responses.

These components work together so that when a user clicks a button, the server checks their identity, pulls or stores data in Supabase, and even calls out to AI services—all without exposing sensitive keys on the client.

## 3. Infrastructure and Deployment

This section covers where and how your code runs, and how updates move from your computer to production.

- **Vercel Hosting**
  - Deploys your Next.js app automatically when you push code.
  - Offers instant rollbacks, global CDN, and built-in support for edge functions.

- **Git & GitHub**
  - Version control system for tracking changes to your code.
  - Pull requests and code reviews keep your team aligned.

- **CI/CD Pipelines (e.g., GitHub Actions)**
  - Automatically run tests and checks on each code change.
  - Deploy to Vercel only when everything passes, reducing downtime and errors.

These choices make deploying updates quick and reliable, and they let you scale easily as your user base grows.

## 4. Third-Party Integrations

We’ve plugged in a few external services to speed up development and add powerful features:

- **Clerk**
  - Complete user authentication and session management out of the box.

- **Supabase**
  - Turnkey database, real-time updates, file storage, and edge functions.

- **Google Gemini 2.5**
  - AI model for chat, document understanding, and smart insights.

- **Midtrans / Xendit (QRIS Payment Gateways)**
  - Generate payment QR codes and handle payment webhooks for your point-of-sale flow.

- **Supabase Realtime**
  - Live data streaming so your dashboards and payment status updates feel instantaneous.

These integrations mean you don’t have to reinvent the wheel for user accounts, payments, or AI—they’re ready to use and deeply connected.

## 5. Security and Performance Considerations

Keeping data safe and fast is critical. Here’s how we address it:

- **Authentication & Authorization**
  - Clerk issues JSON Web Tokens (JWT) for every user session.
  - Next.js middleware checks these tokens on protected routes.
  - Supabase Row Level Security uses the same tokens to isolate each organization’s data.

- **Server Components & API Routes**
  - Move sensitive logic and keys to the server side.
  - Prevent clients from ever seeing your database credentials or AI keys.

- **Performance Optimizations**
  - Server-side rendering and edge caching for fast page loads.
  - Tailwind’s utility classes keep CSS small and efficient.
  - Supabase Realtime minimizes full-page refreshes by pushing only changed data.

- **Data Protection**
  - All communication uses HTTPS.
  - Webhook endpoints validate signatures to prevent fake calls.

These measures ensure your app stays both secure and responsive as you add more users and data.

## 6. Conclusion and Overall Tech Stack Summary

By combining Next.js, TypeScript, Tailwind CSS, shadcn/ui, Clerk, Supabase, and the Vercel AI SDK with Google Gemini, we’ve created a lightweight, scalable, and AI-ready ERP foundation. Each technology was chosen to:

- Accelerate development with ready-made components and services
- Keep data secure with built-in authentication and row-level security
- Deliver a fast, polished user experience through server-side rendering and real-time updates
- Provide a clear path for adding features like payments, AI chat, and document processing

This tech stack aligns perfectly with the goals of ai-lite-erp: to offer SMEs a reliable, modern, and extensible platform for inventory, sales, customer management, and AI-powered insights—all deployable in minutes on Vercel.