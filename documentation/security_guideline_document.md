# ai-lite-erp Security Guideline Document

This document defines the security principles, controls, and best practices for the **ai-lite-erp (SME Edition)** repository. It ensures a defense-in-depth posture throughout the application stack, from user onboarding through AI integrations and payment flows.

---

## 1. Secure Onboarding & Authentication

1. **Clerk Integration & User Provisioning**
   - Enforce **strong password policies** (minimum length, complexity) in Clerk.
   - Enable **Multi-Factor Authentication (MFA)** for elevated roles (admins, owners).
   - Use Clerk webhooks to populate `profiles`, `organizations`, and `organization_members` in Supabase.
   - Validate all webhook payloads and verify Clerk’s signature to prevent replay or injection attacks.

2. **Session Management**
   - Use secure, HTTP-only, `SameSite=Strict` cookies for session tokens.
   - Enforce **idle** and **absolute** session timeouts.
   - Protect against **session fixation** by rotating session identifiers on login.

3. **Role-Based Access Control (RBAC)**
   - Define roles (`owner`, `admin`, `member`) in `organization_members`.
   - Enforce server-side authorization checks for every sensitive operation.
   - Implement Supabase RLS policies referencing `auth.uid()` and `organization_id`.

---

## 2. Multi-Tenant Database Architecture

1. **Row-Level Security (RLS)**
   - Enable RLS on all tenant-scoped tables (`products`, `invoices`, `transactions`).
   - Use policies such as:
     ```sql
     CREATE POLICY "OrgIsolation"
       ON public.products
       FOR ALL
       USING (organization_id = current_setting('request.jwt.claim.organization_id')::uuid);
     ```
   - Verify Clerk JWT includes `organization_id` claim, and reject requests without it.

2. **Data Encryption & Integrity**
   - Enforce TLS 1.2+ for all Postgres connections.
   - Enable **at-rest** encryption for Supabase database volumes.

3. **Least Privilege**
   - Database roles only have minimal privileges (e.g., `SELECT` for read-only dashboards).
   - Do not use superuser or admin credentials in application code.

---

## 3. AI-Powered Copilot & Document Processing

1. **API Route Security** (`/api/chat/route.ts`, `/api/documents/process`)
   - Authenticate and authorize requests using Clerk JWT middleware.
   - Validate and sanitize all user inputs (prompts, file URLs).
   - Rate-limit AI endpoints to prevent abuse and control costs.

2. **Retrieval-Augmented Generation (RAG)**
   - Perform **server-side** context retrieval from Supabase via Server Components.
   - Avoid exposing raw database queries or API keys to the client.
   - Stream responses securely, ensuring no sensitive data leakage.

3. **File Upload & Vision API**
   - Validate file types, extensions, and size limits on upload.
   - Scan for malware before forwarding to Gemini Vision.
   - Store uploads outside the webroot with restricted permissions.

---

## 4. API & Third-Party Integrations

1. **Payment Gateway** (`/api/payments/qris`, `/api/webhooks/payment`)
   - Use HTTPS with valid TLS certificates.
   - Validate request signatures from payment providers (Xendit, Midtrans).
   - Enforce strict CORS allowing only your frontend origins.
   - Process webhook events idempotently and securely update Supabase.

2. **Input Validation & Error Handling**
   - Use schema validation (e.g., Zod) for all request bodies.
   - Return generic error messages; log detailed errors server-side.

3. **Rate Limiting & Throttling**
   - Implement per-endpoint and per-user rate limits (e.g., 100 requests/minute).
   - Throttle long-running AI and payment calls to prevent DoS.

---

## 5. Web Application Security Hygiene

1. **Content Security Policy (CSP)**
   - Disallow inline scripts and styles; define trusted sources for fonts, APIs, and analytics.
   - Example header:
     ```
     Content-Security-Policy: default-src 'self'; script-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline';
     ```

2. **Security Headers**
   - Strict-Transport-Security: `max-age=63072000; includeSubDomains; preload`
   - X-Frame-Options: `DENY`
   - X-Content-Type-Options: `nosniff`
   - Referrer-Policy: `strict-origin-when-cross-origin`

3. **CSRF Protection**
   - Use synchronizer tokens or double-submit cookies for all state-changing requests.

4. **Secure Cookies**
   - Set `Secure`, `HttpOnly`, and `SameSite=Strict` flags.

5. **CORS Policy**
   - Restrict to known frontend origins only; disallow wildcards in production.

---

## 6. Infrastructure & CI/CD Security

1. **Deployment & Configuration**
   - Disable Next.js debug features in production.
   - Store environment variables securely in Vercel or a secrets manager.
   - Use immutable infrastructure and automated builds.

2. **CI/CD Pipeline Hardening**
   - Require code reviews and 2FA for merge approvals.
   - Scan for secrets with pre-commit hooks (e.g., git-secrets).
   - Integrate SCA tools (Dependabot, Snyk) to detect vulnerable dependencies.

3. **Logging & Monitoring**
   - Aggregate logs centrally (e.g., Datadog, ELK) with PII redaction.
   - Configure alerts for anomalous behavior (high error rates, unauthorized access).

---

## 7. Dependency Management & Secrets Handling

1. **Secure Dependencies**
   - Maintain `package-lock.json` and pin direct dependencies.
   - Audit and update libraries regularly; retire unmaintained packages.

2. **Secrets Management**
   - Do **not** hardcode API keys or credentials in code.
   - Use environment variables or a vault (AWS Secrets Manager, HashiCorp Vault).
   - Rotate keys periodically and upon personnel changes.

3. **Supply Chain Security**
   - Validate third-party code via hash-based verification or SRI for CDN assets.
   - Limit dynamic code loading and avoid `eval` or similar constructs.

---

## Conclusion
By following these guidelines, the **ai-lite-erp** repository will adhere to a robust security posture, ensuring data confidentiality, integrity, and availability for your SME customers. Regularly review and update policies as new threats emerge, and incorporate security testing into your development lifecycle.

*Security is not a one-time task; it’s an ongoing process.*
