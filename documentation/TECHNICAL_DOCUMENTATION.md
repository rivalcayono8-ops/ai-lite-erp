# AI-Lite-ERP Technical Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [Database Schema](#database-schema)
5. [Core Modules & Features](#core-modules--features)
6. [User Flows](#user-flows)
7. [API Documentation](#api-documentation)
8. [Security Architecture](#security-architecture)
9. [AI Integration](#ai-integration)
10. [Payment Integration](#payment-integration)
11. [Deployment & Infrastructure](#deployment--infrastructure)
12. [Development Guidelines](#development-guidelines)

---

## Project Overview

**AI-Lite-ERP** is a lightweight, web-based Enterprise Resource Planning (ERP) system specifically designed for Small and Medium-sized Enterprises (SMEs/UMKM). The system combines essential business management modules with AI-powered features to provide intelligent automation and insights.

### Key Objectives
- **Rapid Deployment**: Fully functional ERP system deployable in under 10 minutes
- **Multi-Tenancy**: Secure data isolation for multiple organizations
- **AI-Powered**: Intelligent assistance with Google Gemini 2.5 integration
- **Payment Integration**: Seamless QRIS digital payment processing
- **Scalability**: Built on modern, scalable architecture

### Target Users
- Small to medium-sized businesses
- Retail stores and cafes
- Service providers
- Manufacturing SMEs

---

## Architecture

### High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   External      │
│   (Next.js)     │    │   (API Routes)  │    │   Services      │
│                 │    │                 │    │                 │
│ • shadcn/ui     │◄──►│ • Server Actions│◄──►│ • Clerk Auth    │
│ • Tailwind CSS  │    │ • Supabase      │    │ • Gemini AI     │
│ • TypeScript    │    │ • Edge Functions│    │ • Payment GW    │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   Database      │
                    │   (Supabase)    │
                    │                 │
                    │ • PostgreSQL    │
                    │ • RLS Security  │
                    │ • Realtime      │
                    │ • Storage       │
                    └─────────────────┘
```

### Design Principles
1. **Server-First**: Secure server-side processing with minimal client-side logic
2. **Multi-Tenant**: Complete data isolation using Row Level Security (RLS)
3. **API-Driven**: RESTful API design with consistent patterns
4. **Real-Time**: Live updates using Supabase Realtime subscriptions
5. **AI-First**: Integrated AI capabilities throughout the application

---

## Technology Stack

### Frontend Technologies
- **Next.js 15**: React framework with App Router for optimal performance
- **TypeScript**: Type-safe development for better code quality
- **Tailwind CSS v4**: Utility-first CSS framework for rapid styling
- **shadcn/ui**: High-quality, accessible UI components
- **React Hook Form**: Form management with validation
- **Zustand**: Lightweight state management
- **Recharts**: Data visualization components

### Backend Technologies
- **Next.js API Routes**: Server-side business logic
- **Supabase**: Backend-as-a-Service platform
  - PostgreSQL database with RLS
  - Real-time subscriptions
  - File storage
  - Edge functions
- **Clerk**: Authentication and user management
- **Vercel AI SDK**: AI integration framework

### External Services
- **Google Gemini 2.5**: AI model for chat and document processing
- **Midtrans/Xendit**: QRIS payment gateway integration
- **Vercel**: Deployment and hosting platform

---

## Database Schema

### Core Tables

#### Organizations & Users
```sql
-- Organizations (Multi-tenant root)
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- User Profiles (linked to Clerk)
CREATE TABLE profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    full_name TEXT,
    avatar_url TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Organization Membership (Multi-tenancy)
CREATE TABLE organization_members (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    role TEXT NOT NULL DEFAULT 'member', -- 'owner', 'admin', 'staff'
    UNIQUE(user_id, organization_id)
);
```

#### Product & Inventory Management
```sql
-- Product Categories
CREATE TABLE product_categories (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name TEXT NOT NULL
);

-- Products with Stock Tracking
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    category_id UUID REFERENCES product_categories(id) ON DELETE SET NULL,
    name TEXT NOT NULL,
    description TEXT,
    sku TEXT,
    quantity INT NOT NULL DEFAULT 0,
    price NUMERIC(10, 2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

#### Sales & Invoicing
```sql
-- Customer Management
CREATE TABLE customers (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    email TEXT,
    phone TEXT
);

-- Invoices & Sales
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    customer_id UUID REFERENCES customers(id) ON DELETE SET NULL,
    invoice_number TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'draft', -- 'draft', 'sent', 'paid', 'void'
    total_amount NUMERIC(10, 2) NOT NULL,
    due_date DATE,
    qris_payment_id TEXT, -- Payment gateway reference
    qris_payload JSONB, -- QRIS data
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Invoice Line Items
CREATE TABLE invoice_items (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    invoice_id UUID NOT NULL REFERENCES invoices(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
    quantity INT NOT NULL,
    unit_price NUMERIC(10, 2) NOT NULL
);
```

#### Purchases & Expenses
```sql
-- Suppliers
CREATE TABLE suppliers (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    contact_info TEXT
);

-- Purchase Orders & Expenses
CREATE TABLE purchases (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    supplier_id UUID REFERENCES suppliers(id) ON DELETE SET NULL,
    description TEXT NOT NULL,
    total_amount NUMERIC(10, 2) NOT NULL,
    transaction_date DATE NOT NULL,
    status TEXT DEFAULT 'draft', -- 'draft', 'processed'
    original_doc_url TEXT -- Document in Supabase Storage
);
```

#### Financial Transactions
```sql
-- Transaction Ledger
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    invoice_id UUID REFERENCES invoices(id) ON DELETE SET NULL,
    purchase_id UUID REFERENCES purchases(id) ON DELETE SET NULL,
    type TEXT NOT NULL, -- 'income', 'expense'
    amount NUMERIC(10, 2) NOT NULL,
    description TEXT,
    transaction_date TIMESTAMPTZ DEFAULT now()
);
```

#### AI & Documents
```sql
-- Document Processing
CREATE TABLE document_uploads (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    file_path TEXT NOT NULL, -- Supabase Storage path
    status TEXT NOT NULL DEFAULT 'pending', -- 'pending', 'processing', 'complete', 'error'
    extracted_data JSONB, -- AI-extracted data
    created_at TIMESTAMPTZ DEFAULT now()
);

-- AI Insights & Analytics
CREATE TABLE ai_insights (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    type TEXT NOT NULL, -- 'weekly_summary', 'product_insight', 'customer_segment'
    content TEXT NOT NULL, -- AI-generated narrative
    generated_at TIMESTAMPTZ DEFAULT now()
);

-- AI Chat History
CREATE TABLE ai_chat_history (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    session_id UUID DEFAULT uuid_generate_v4(),
    prompt TEXT,
    response TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

### Row Level Security (RLS) Policies

All tables implement RLS policies to ensure data isolation:

```sql
-- Example RLS Policy for Products
CREATE POLICY "Users can view their organization's products"
ON products FOR SELECT
USING (organization_id IN (
    SELECT organization_id FROM organization_members
    WHERE user_id = auth.uid()
));

CREATE POLICY "Users can insert products for their organization"
ON products FOR INSERT
WITH CHECK (organization_id IN (
    SELECT organization_id FROM organization_members
    WHERE user_id = auth.uid()
));
```

---

## Core Modules & Features

### 1. Authentication & Organization Management
**Technology**: Clerk.js + Supabase Webhooks

**Features**:
- User registration and login (Email/Password, Google SSO)
- Automatic organization creation on first signup
- Team member invitations with role-based access
- Session management and security

**Flow**:
1. User signs up via Clerk
2. Clerk webhook creates profile and organization
3. User is assigned as 'owner' of their organization
4. Dashboard access is granted

### 2. Product & Inventory Management
**Technology**: Next.js + Supabase + Real-time Updates

**Features**:
- CRUD operations for products and categories
- Real-time stock tracking
- Low stock alerts with AI forecasting
- SKU and barcode support
- Bulk import/export functionality

**Key Components**:
- Product data table with search and filtering
- Stock adjustment forms
- Category management
- Low stock notifications

### 3. Sales Management (PoS/Invoicing)
**Technology**: Next.js + QRIS Payment Gateway

**Features**:
- Invoice creation and management
- Point-of-Sale interface
- QRIS payment integration
- Automatic payment confirmation
- Sales reporting and analytics

**Payment Flow**:
1. Create invoice/select products
2. Generate QRIS payment code
3. Display QR code for customer scanning
4. Receive webhook confirmation
5. Update invoice status and inventory

### 4. Purchasing & Expense Management
**Technology**: AI Document Understanding + Supabase

**Features**:
- Supplier management
- Purchase order creation
- AI-powered receipt scanning
- Expense categorization
- Automatic data extraction from documents

**AI Document Processing**:
1. Upload receipt/invoice image
2. Gemini Vision API processes document
3. Extract structured data (date, amount, items)
4. Create draft expense entry
5. User review and confirmation

### 5. Customer Management (CRM)
**Technology**: Database + AI Analytics

**Features**:
- Customer database management
- Transaction history tracking
- AI-powered customer segmentation
- Communication logs
- Customer insights and analytics

**AI Segmentation**:
- High-value customers identification
- At-risk customer detection
- Purchase pattern analysis
- Personalized recommendations

### 6. AI Dashboard & Reports
**Technology**: Gemini AI + Data Visualization

**Features**:
- Financial narratives in plain language
- Profit & Loss statements
- Cash flow analysis
- Sales performance metrics
- Product performance insights

**AI Insights**:
- Weekly business summaries
- Trend analysis
- Anomaly detection
- Forecasting recommendations

### 7. AI Copilot & Help Center
**Technology**: RAG (Retrieval-Augmented Generation) + Gemini

**Features**:
- Natural language queries about business data
- Contextual assistance and guidance
- Business mentorship capabilities
- Step-by-step process instructions

**RAG Process**:
1. User asks question (e.g., "What stock is below 10?")
2. System queries relevant database data
3. Context is added to AI prompt
4. Gemini generates natural language response
5. Answer displayed with relevant data

---

## User Flows

### Flow 1: User Onboarding & Organization Setup

```mermaid
sequenceDiagram
    participant U as User
    participant C as Clerk
    participant S as Supabase
    participant A as App

    U->>C: Sign up (Email/Google)
    C->>U: Email verification
    C->>S: Webhook: user.created
    S->>S: Create profile record
    S->>S: Create organization
    S->>S: Link user to organization (owner role)
    C->>A: Redirect to app
    A->>S: Fetch user data
    A->>U: Show dashboard
```

### Flow 2: Sales Transaction with QRIS Payment

```mermaid
sequenceDiagram
    participant C as Cashier
    participant A as App
    participant P as Payment Gateway
    participant S as Supabase
    participant W as Webhook Handler

    C->>A: Create invoice/select products
    A->>S: Save invoice (draft)
    C->>A: Select QRIS payment
    A->>P: Request QR code
    P->>A: Return QR data
    A->>C: Display QR code
    C->>C: Customer scans & pays
    P->>W: Payment webhook
    W->>W: Verify signature
    W->>S: Update invoice status (paid)
    W->>S: Create transaction record
    W->>S: Update product stock
    S->>A: Real-time update
    A->>C: Show payment confirmation
```

### Flow 3: AI Copilot Interaction (RAG)

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant API as API Route
    participant S as Supabase
    participant AI as Gemini AI

    U->>A: Ask question (e.g., "Show low stock items")
    A->>API: POST /api/chat
    API->>S: Query relevant data
    S->>API: Return database results
    API->>API: Build RAG prompt with context
    API->>AI: Send enhanced prompt
    AI->>API: Stream response
    API->>A: Stream response to UI
    A->>U: Display natural language answer
```

---

## API Documentation

### Authentication
All API routes require Clerk authentication. The middleware verifies JWT tokens and creates Supabase clients with proper RLS context.

### Core API Endpoints

#### Authentication & User Management
```
POST /api/auth/webhook
- Clerk webhook handler
- Creates profiles, organizations, and memberships
- Body: Clerk webhook payload

GET /api/user/profile
- Get current user profile
- Response: { profile, organization, role }

POST /api/organizations/invite
- Invite team member
- Body: { email, role }
```

#### Products Management
```
GET /api/products
- List products with pagination and filtering
- Query: ?page=1&limit=10&category=uuid&search=term

POST /api/products
- Create new product
- Body: { name, description, price, quantity, category_id }

PUT /api/products/[id]
- Update product details
- Body: { name, description, price, quantity }

DELETE /api/products/[id]
- Delete product (soft delete recommended)

GET /api/products/categories
- List product categories

POST /api/products/categories
- Create new category
- Body: { name }
```

#### Sales & Invoicing
```
GET /api/invoices
- List invoices with filtering
- Query: ?status=paid&customer_id=uuid&date_from=2024-01-01

POST /api/invoices
- Create new invoice
- Body: { customer_id, items: [{product_id, quantity, unit_price}] }

GET /api/invoices/[id]
- Get invoice details with items

PUT /api/invoices/[id]
- Update invoice (status, due_date, etc.)

POST /api/invoices/[id]/send
- Mark invoice as sent to customer

GET /api/customers
- List customers

POST /api/customers
- Create new customer
- Body: { name, email, phone }
```

#### Payment Processing
```
POST /api/payments/qris
- Generate QRIS payment code
- Body: { invoice_id, amount }
- Response: { qr_code_url, payment_id, expires_at }

POST /api/webhooks/payment
- Payment gateway webhook handler
- Body: Payment gateway payload
- Actions: Update invoice status, create transaction, update stock

GET /api/payments/status/[payment_id]
- Check payment status
```

#### AI Features
```
POST /api/chat
- AI Copilot chat endpoint
- Body: { message, session_id }
- Response: Streaming text response

POST /api/documents/upload
- Upload document for AI processing
- Body: FormData with file
- Response: { document_id, status }

GET /api/documents/[id]
- Get document processing status and extracted data

POST /api/documents/[id]/process
- Trigger AI processing for uploaded document

GET /api/insights
- Get AI-generated business insights
- Query: ?type=weekly_summary&period=7d
```

#### Purchases & Expenses
```
GET /api/purchases
- List purchases and expenses

POST /api/purchases
- Create new purchase/expense
- Body: { supplier_id, description, amount, date }

GET /api/suppliers
- List suppliers

POST /api/suppliers
- Create new supplier
- Body: { name, contact_info }
```

### Response Formats

#### Success Response
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation completed successfully"
}
```

#### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": { ... }
  }
}
```

#### Pagination Response
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

---

## Security Architecture

### Multi-Layer Security Model

#### 1. Authentication Layer (Clerk)
- JWT-based authentication
- Social login support (Google, etc.)
- Multi-factor authentication (MFA)
- Session management and automatic logout
- Passwordless authentication options

#### 2. Authorization Layer (Supabase RLS)
- Row Level Security policies on all tables
- Organization-based data isolation
- Role-based access control (owner, admin, staff)
- Automatic JWT verification in database queries

#### 3. API Security
- Request validation and sanitization
- Rate limiting on sensitive endpoints
- CORS configuration
- HTTPS enforcement
- Input validation with Zod schemas

#### 4. Data Protection
- Encryption at rest (Supabase)
- Encryption in transit (HTTPS/TLS)
- Environment variable encryption
- Sensitive data handling policies
- Audit logging for critical operations

#### 5. Webhook Security
- HMAC signature verification
- Idempotency handling
- Replay attack prevention
- IP whitelisting (configurable)

### Security Best Practices Implemented

1. **Principle of Least Privilege**: Users only access data they need
2. **Defense in Depth**: Multiple security layers
3. **Secure by Default**: RLS policies enabled by default
4. **Regular Security Updates**: Dependencies kept current
5. **Security Monitoring**: Error tracking and alerting

---

## AI Integration

### Google Gemini 2.5 Integration

#### 1. AI Copilot (RAG Implementation)

**Architecture**:
```
User Query → Context Retrieval → Prompt Augmentation → AI Generation → Response
```

**Implementation Details**:
```typescript
// RAG Prompt Construction
const ragPrompt = `
Context: You are an AI business assistant for ${organizationName}.
Here is relevant data from their database:
${JSON.stringify(retrievedData, null, 2)}

User Question: ${userMessage}

Please provide a helpful, natural response based on the context above.
`;
```

**Use Cases**:
- "What products are running low on stock?"
- "Who are my best customers this month?"
- "How do I create a new invoice?"
- "What's my current profit margin?"

#### 2. Document Understanding (Vision API)

**Process Flow**:
1. Document upload to Supabase Storage
2. Gemini Vision API processing
3. Structured data extraction
4. Database storage with human review

**Supported Document Types**:
- Receipts and invoices
- Purchase orders
- Delivery notes
- Contracts and agreements

**Extracted Data Structure**:
```json
{
  "documentType": "invoice",
  "vendor": "Supplier Name",
  "date": "2024-01-15",
  "totalAmount": 1250.00,
  "currency": "USD",
  "lineItems": [
    {
      "description": "Product description",
      "quantity": 10,
      "unitPrice": 125.00,
      "total": 1250.00
    }
  ],
  "confidence": 0.95
}
```

#### 3. AI Insights Generation

**Automated Insights**:
- Weekly business summaries
- Financial health analysis
- Customer behavior patterns
- Inventory optimization suggestions
- Sales trend analysis

**Generation Schedule**:
- Real-time: On-demand chat responses
- Daily: Stock level alerts
- Weekly: Business summaries
- Monthly: Financial reports

### AI Configuration

**API Integration**:
```typescript
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);
const model = genAI.getGenerativeModel({ model: 'gemini-2.5-pro' });
```

**Error Handling**:
- Exponential backoff for rate limits
- Graceful degradation for AI failures
- Fallback to manual processes
- User notification of AI limitations

---

## Payment Integration

### QRIS Payment System

#### Payment Gateway Integration (Midtrans/Xendit)

**Architecture**:
```
App → Payment API → Gateway → Customer → Webhook → App Update
```

#### Payment Flow Implementation

1. **QR Code Generation**
```typescript
// API Route: POST /api/payments/qris
const paymentRequest = {
  order_id: invoiceId,
  gross_amount: totalAmount,
  payment_type: 'qris',
  customer_details: {
    email: customerEmail,
    name: customerName
  }
};

const qrResponse = await paymentGateway.createQRPayment(qrRequest);
```

2. **QR Code Display**
- Generate QR code image from gateway response
- Display with payment instructions
- Show expiration timer
- Provide payment status updates

3. **Webhook Handling**
```typescript
// API Route: POST /api/webhooks/payment
export async function POST(request: Request) {
  const payload = await request.json();
  const signature = request.headers.get('x-signature');

  // Verify webhook signature
  if (!verifyWebhookSignature(payload, signature)) {
    return Response.json({ error: 'Invalid signature' }, { status: 401 });
  }

  // Process payment confirmation
  if (payload.transaction_status === 'capture') {
    await updateInvoiceStatus(payload.order_id, 'paid');
    await createTransactionRecord(payload);
    await updateProductStock(payload.order_id);
  }
}
```

#### Payment States and Transitions

```
draft → pending → paid/failed
  ↓        ↓         ↓
void   cancelled  refunded
```

**State Management**:
- Real-time updates via Supabase Realtime
- Automatic timeout handling
- Manual override capabilities
- Audit trail maintenance

#### Error Handling and Edge Cases

- **Payment Timeouts**: Automatic cancellation and notification
- **Duplicate Payments**: Idempotency checks and refunds
- **Network Failures**: Retry mechanisms and fallback procedures
- **Partial Payments**: Handling and reconciliation processes

---

## Deployment & Infrastructure

### Hosting Architecture

#### Vercel Deployment
```
┌─────────────────┐
│   Vercel Edge   │
│                 │
│ • Next.js App   │
│ • API Routes    │
│ • Static Assets │
│ • Edge Functions│
└─────────────────┘
         │
         ▼
┌─────────────────┐
│   Supabase      │
│                 │
│ • PostgreSQL    │
│ • Auth          │
│ • Storage       │
│ • Realtime      │
│ • Edge Functions│
└─────────────────┘
```

#### Environment Configuration

**Required Environment Variables**:
```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SECRET=whsec_...

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# Google Gemini AI
GEMINI_API_KEY=AIza...

# Payment Gateway
MIDTRANS_SERVER_KEY=Mid-server-...
MIDTRANS_CLIENT_KEY=Mid-client-...
XENDIT_SECRET_KEY=xnd_development_...

# Application Settings
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
NODE_ENV=production
```

### Database Management

#### Migration Strategy
```sql
-- Example migration file: 001_initial_schema.sql
-- Each migration is versioned and runs automatically on deployment

-- Create extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Enable RLS
ALTER DATABASE postgres SET "app.settings.jwt_secret" TO 'your-jwt-secret';

-- Run schema changes
-- ... table definitions ...
```

#### Backup and Recovery
- **Automated Daily Backups**: Supabase handles automatically
- **Point-in-Time Recovery**: Available through Supabase dashboard
- **Export Capabilities**: Regular data exports for additional safety
- **Migration Testing**: Staging environment for deployment validation

### Monitoring and Observability

#### Application Monitoring
- **Vercel Analytics**: Performance metrics and user analytics
- **Supabase Dashboard**: Database performance and usage
- **Error Tracking**: Sentry integration (optional)
- **Uptime Monitoring**: External service monitoring

#### Logging Strategy
```typescript
// Structured logging example
const logger = {
  info: (message: string, data: any) => {
    console.log(JSON.stringify({
      level: 'info',
      message,
      data,
      timestamp: new Date().toISOString(),
      organizationId: data.organizationId
    }));
  },
  error: (message: string, error: Error, data: any) => {
    console.error(JSON.stringify({
      level: 'error',
      message,
      error: error.message,
      stack: error.stack,
      data,
      timestamp: new Date().toISOString()
    }));
  }
};
```

---

## Development Guidelines

### Project Structure

```
ai-lite-erp/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── (dashboard)/       # Dashboard routes
│   │   ├── api/               # API routes
│   │   ├── auth/              # Authentication pages
│   │   └── globals.css        # Global styles
│   ├── components/            # Reusable components
│   │   ├── ui/               # shadcn/ui components
│   │   ├── forms/            # Form components
│   │   └── charts/           # Chart components
│   ├── lib/                  # Utility libraries
│   │   ├── supabase.ts       # Supabase client
│   │   ├── clerk.ts          # Clerk configuration
│   │   ├── utils.ts          # Helper functions
│   │   └── validations.ts    # Zod schemas
│   ├── types/                # TypeScript type definitions
│   └── hooks/                # Custom React hooks
├── supabase/
│   ├── migrations/           # Database migrations
│   ├── functions/           # Edge functions
│   └── seed.sql             # Seed data
├── public/                  # Static assets
└── docs/                    # Documentation
```

### Coding Standards

#### TypeScript Guidelines
- Strict type checking enabled
- Interface definitions for all API responses
- Generic types for reusable components
- Proper error handling with try-catch blocks

#### Component Architecture
```typescript
// Example component structure
interface ProductListProps {
  organizationId: string;
  filters?: ProductFilters;
}

export function ProductList({ organizationId, filters }: ProductListProps) {
  // Server component for initial data fetching
  const products = await getProducts(organizationId, filters);

  return (
    <div>
      <ProductHeader />
      <ProductTable products={products} />
      <ProductPagination pagination={products.pagination} />
    </div>
  );
}
```

#### API Route Patterns
```typescript
// Standard API route structure
export async function GET(request: Request) {
  try {
    // Authentication check
    const { userId } = auth();
    if (!userId) {
      return Response.json({ error: 'Unauthorized' }, { status: 401 });
    }

    // Input validation
    const { searchParams } = new URL(request.url);
    const filters = ProductFiltersSchema.parse(Object.fromEntries(searchParams));

    // Business logic
    const result = await getProductsService(userId, filters);

    // Response
    return Response.json({ success: true, data: result });
  } catch (error) {
    console.error('API Error:', error);
    return Response.json(
      { success: false, error: error.message },
      { status: 500 }
    );
  }
}
```

### Testing Strategy

#### Unit Testing
- Component testing with React Testing Library
- API route testing with supertest
- Utility function testing with Jest
- Mock external dependencies

#### Integration Testing
- Database integration with test fixtures
- Payment gateway webhook testing
- Clerk authentication flow testing
- End-to-end testing with Playwright

#### Database Testing
```typescript
// Example test setup
beforeAll(async () => {
  // Create test database schema
  await runMigrations();

  // Seed test data
  await seedTestData();
});

afterAll(async () => {
  // Clean up test data
  await cleanupTestData();
});
```

### Performance Optimization

#### Frontend Optimization
- Server-side rendering for initial page loads
- Client-side navigation with Next.js router
- Image optimization with Next.js Image component
- Code splitting with dynamic imports

#### Backend Optimization
- Database query optimization
- Caching strategies for frequently accessed data
- API response compression
- Connection pooling for database

#### Database Optimization
```sql
-- Example indexes for performance
CREATE INDEX idx_products_organization_id ON products(organization_id);
CREATE INDEX idx_invoices_status_date ON invoices(status, created_at);
CREATE INDEX idx_transactions_type_date ON transactions(type, transaction_date);
```

### Security Best Practices

#### Input Validation
```typescript
// Zod schema validation
const CreateProductSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().optional(),
  price: z.number().positive(),
  quantity: z.number().int().min(0),
  category_id: z.string().uuid().optional()
});
```

#### Error Handling
- Sanitized error messages for users
- Detailed error logging for developers
- Graceful degradation for service failures
- Rate limiting for API endpoints

#### Data Protection
- Environment variable encryption
- Sensitive data masking in logs
- Secure file upload handling
- SQL injection prevention with parameterized queries

---

## Conclusion

This technical documentation provides a comprehensive overview of the AI-Lite-ERP system architecture, implementation details, and development guidelines. The system is designed to be:

- **Scalable**: Built on modern, serverless architecture
- **Secure**: Multi-layer security with proper data isolation
- **Intelligent**: AI-powered features for business automation
- **User-Friendly**: Intuitive interface with comprehensive functionality
- **Maintainable**: Clean code structure with proper documentation

The modular architecture allows for easy extension and customization while maintaining the core functionality and security standards. The integration of AI capabilities provides unique value propositions for SMEs looking to modernize their business operations.

For specific implementation details, refer to the individual module documentation and code comments throughout the codebase.