# Frontend Guidelines for ai-lite-erp (SME Edition)

These guidelines outline the frontend setup, architecture, and best practices for the `ai-lite-erp` project. They’re designed to help any developer understand how the UI is built, styled, and maintained, even without a deep technical background.

## 1. Frontend Architecture

### 1.1 Overall Structure
- We use **Next.js (v15) App Router** as our frontend framework. It provides:
  • File‐based routing for easy page creation.
  • Server Components for fast, secure data fetching.
  • API Routes for backend communication (AI services, payments).
- The application is written in **TypeScript**, ensuring clear data structures and catching errors early.
- **shadcn/ui** (a Tailwind‐based component library) gives us a consistent set of prebuilt UI elements.
- **Clerk** handles authentication and session management, while **Supabase** provides the database, real-time subscriptions, and storage.
- The **Vercel AI SDK** is used as a template for integrating large language models (we’ll swap in Google Gemini 2.5 later).
- We deploy on **Vercel**, benefiting from automated builds, edge functions, and global CDNs.

### 1.2 Scalability, Maintainability, Performance
- **Scalability**: Modular route groups under `/src/app` let you add ERP modules (Products, Sales, CRM) without touching other code. Server Components reduce frontend bundle size as UI logic stays on the server.
- **Maintainability**: TypeScript types, clear folder conventions, and component reuse keep the codebase organized. shadcn/ui components can be copied and customized, minimizing duplication.
- **Performance**: Next.js server-side rendering, API routes for server-only logic, and Vercel edge functions ensure sub-second response times. TailwindCSS’s atomic classes deliver minimal CSS bundles.

## 2. Design Principles

### 2.1 Usability
- Intuitive forms and tables built with shadcn/ui.
- Clear navigation patterns and real-time feedback (e.g., payment status updates).
- Consistent button and input styles reduce learning curve.

### 2.2 Accessibility
- All interactive elements include ARIA attributes.
- Keyboard‐navigable components (tab order, focus styles).
- Color contrasts meet WCAG AA standards.

### 2.3 Responsiveness
- Mobile-first design using Tailwind’s responsive utilities.
- Breakpoints defined for small (mobile), medium (tablet), and large (desktop) screens.
- Flexible layouts (grids, flexbox) adapt to different viewport sizes.

## 3. Styling and Theming

### 3.1 Styling Approach
- We use **Tailwind CSS v4** combined with **shadcn/ui** for utility-first styling.
- No separate CSS files—styles live in class names for faster iteration.

### 3.2 Theming
- Dark mode is built in via Tailwind’s `dark:` variants.
- Theme toggles switch the `html` class between `light` and `dark`.

### 3.3 Visual Style
- A **modern flat design** with subtle glassmorphism accents on cards and modals.
- Consistent shadows and rounded corners (8px default radius).

### 3.4 Color Palette
- Primary: #4F46E5 (indigo)
- Secondary: #10B981 (emerald)
- Accent: #F59E0B (amber)
- Neutral: #F3F4F6 (light gray), #111827 (dark gray)

### 3.5 Typography
- Font family: **Inter**, a clean, highly legible sans-serif.
- Headings: 600 weight; Body: 400 weight; Line-height: 1.5.

## 4. Component Structure

- **`/src/app`** holds route‐based React Server and Client Components.
- **`/src/components`** contains reusable UI pieces (modals, form elements, chat widget).
- Components follow a feature-first folder structure: each module (e.g., `products/`) has its own subfolder with `List.tsx`, `Form.tsx`, and styles.
- Shared components (buttons, inputs) live in a global `ui/` directory.
- Copying shadcn/ui source code into our repo lets us tweak styles without breaking upgrades.

## 5. State Management

- **Authentication State**: Managed by Clerk’s React hooks (`useUser`, `useSession`).
- **Global UI State**: Simple React Context for theme toggles or user preferences.
- **Server Data**: Fetched in Server Components via Supabase client or custom API routes—no client‐side cache library needed for most data.
- **Real-Time Updates**: Supabase Realtime subscriptions push changes (e.g., invoice status) directly to Client Components.

## 6. Routing and Navigation

- Uses Next.js **App Router** with nested layouts and `loading.tsx` + `error.tsx` support.
- Protected routes under `/app/dashboard` are wrapped by Clerk middleware (`middleware.ts`) to enforce authentication.
- Navigation uses Next’s `<Link>` component and `useRouter()` for programmatic routing.
- Route groups map 1:1 with ERP modules (e.g., `/dashboard/products`, `/dashboard/sales`).

## 7. Performance Optimization

- **Server Components** for initial data load minimize client JS.
- **Dynamic imports** (`next/dynamic`) for heavy components like charts.
- **Code splitting** via Next.js ensures only needed code is sent to the browser.
- **Image Optimization** with Next/Image for automatic resizing and lazy loading.
- **Asset Minification** and GZIP/ Brotli compression on Vercel.

## 8. Testing and Quality Assurance

- **Unit Tests**: Write Jest tests for pure functions and small components.
- **Integration Tests**: Use React Testing Library to verify component interactions (forms, modals).
- **End-to-End Tests**: Employ Playwright or Cypress to cover critical flows—login, data CRUD, payment process.
- **Linting & Formatting**: ESLint with Next.js/TypeScript config, Prettier for consistent code style.
- **CI Pipeline**: Automate tests, linting, and type checks on every pull request.

## 9. Conclusion and Summary

This frontend setup combines Next.js, TypeScript, Clerk, Supabase, Tailwind CSS, and shadcn/ui to deliver a secure, scalable, and user-friendly ERP foundation. Key takeaways:
- Modular architecture with Server Components and API Routes.
- Clear design principles—usability, accessibility, responsiveness.
- Modern styling with a flat, glassmorphish feel and dark mode.
- Component-based organization supporting rapid feature growth.
- Lightweight state management backed by real-time capabilities.
- Robust performance strategies and a comprehensive testing suite.

Together, these guidelines ensure that `ai-lite-erp` remains maintainable, performant, and ready for future AI and payment features, giving SMEs a powerful yet easy-to-use ERP solution.