[![CodeGuide](/codeguide-backdrop.svg)](https://codeguide.dev)

# AI-Lite-ERP

A lightweight, AI-powered Enterprise Resource Planning (ERP) system designed for Small and Medium-sized Enterprises (SMEs). Built with Next.js 15, featuring multi-tenant architecture, QRIS payment integration, and intelligent automation through Google Gemini AI.

## Tech Stack

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
- **Language:** TypeScript
- **Authentication:** [Clerk](https://clerk.com/) - User management & SSO
- **Database:** [Supabase](https://supabase.com/) - PostgreSQL with RLS
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **AI Integration:** [Google Gemini 2.5](https://ai.google.dev/) - Chat & Document Processing
- **Payments:** [Midtrans/Xendit](https://midtrans.com/) - QRIS integration
- **Theme System:** [next-themes](https://github.com/pacocoursey/next-themes)

## Prerequisites

Before you begin, ensure you have the following:
- Node.js 18+ installed
- A [Clerk](https://clerk.com/) account for authentication
- A [Supabase](https://supabase.com/) account for database
- A [Google Cloud](https://aistudio.google.com/) account for Gemini AI API
- A payment gateway account ([Midtrans](https://midtrans.com/) or [Xendit](https://xendit.co/))
- A [Vercel](https://vercel.com/) account for deployment

## 🚀 Quick Start

### 1. Clone & Install
```bash
git clone <repository-url>
cd ai-lite-erp
npm install
```

### 2. Environment Setup
```bash
cp .env.example .env.local
# Fill in your API keys (see Setup Guide)
```

### 3. Database Setup
```bash
# Run database migrations via Supabase dashboard or CLI
# See documentation/SETUP_GUIDE.md for detailed instructions
```

### 4. Start Development
```bash
npm run dev
# Open http://localhost:3000
```

For detailed setup instructions, see the [Setup Guide](./documentation/SETUP_GUIDE.md).

## 📚 Documentation

### Core Documentation
- **[Technical Documentation](./documentation/TECHNICAL_DOCUMENTATION.md)** - Complete system architecture and implementation details
- **[Setup Guide](./documentation/SETUP_GUIDE.md)** - Step-by-step deployment and configuration instructions
- **[Project Requirements](./documentation/project_requirements_document.md)** - Detailed feature specifications and scope

### Module Documentation
- **[App Flow](./documentation/app_flow_document.md)** - User journey and interaction flows
- **[Backend Structure](./documentation/backend_structure_document.md)** - Database schema and API design
- **[Frontend Guidelines](./documentation/frontend_guidelines_document.md)** - UI/UX patterns and component structure
- **[Security Guidelines](./documentation/security_guideline_document.md)** - Security best practices and implementation

## ✨ Features

### 🏢 Multi-Tenant Architecture
- Secure data isolation between organizations
- Role-based access control (Owner, Admin, Staff)
- Automatic organization provisioning on signup

### 📦 Product & Inventory Management
- Real-time stock tracking with low stock alerts
- Product categorization and search
- Bulk import/export capabilities
- AI-powered inventory forecasting

### 💰 Sales & Invoicing
- Point-of-Sale (PoS) interface
- Invoice creation and management
- QRIS payment integration with real-time confirmation
- Automated stock updates on sales

### 🤖 AI-Powered Features
- **AI Copilot**: Natural language business assistant with RAG
- **Document Processing**: AI-powered receipt and invoice scanning
- **Business Insights**: Automated financial narratives and analytics
- **Customer Segmentation**: AI-driven customer analysis

### 💳 Payment Integration
- QRIS digital payment support
- Real-time payment status updates
- Automatic transaction recording
- Webhook-based payment confirmation

### 🔒 Enterprise Security
- Row Level Security (RLS) for data isolation
- JWT-based authentication
- Webhook signature verification
- Encrypted data storage and transmission

## 🔧 Configuration

### Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key
CLERK_SECRET_KEY=sk_test_your_secret_key
CLERK_WEBHOOK_SECRET=whsec_your_webhook_secret

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Google Gemini AI
GEMINI_API_KEY=AIzaSyYourGeminiApiKey

# Payment Gateway (choose one)
MIDTRANS_SERVER_KEY=Mid-server-your-key
MIDTRANS_CLIENT_KEY=Mid-client-your-key
# OR
XENDIT_SECRET_KEY=xnd_development_your_key

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

For detailed setup instructions for each service, see the [Setup Guide](./documentation/SETUP_GUIDE.md).

## 📁 Project Structure

```
ai-lite-erp/
├── src/
│   ├── app/                    # Next.js app router pages
│   │   ├── (dashboard)/       # Protected dashboard routes
│   │   ├── api/               # API endpoints (products, invoices, AI, etc.)
│   │   ├── auth/              # Authentication pages
│   │   ├── globals.css        # Global styles with dark mode
│   │   ├── layout.tsx         # Root layout with providers
│   │   └── page.tsx           # Landing page
│   ├── components/            # React components
│   │   ├── ui/                # shadcn/ui components
│   │   ├── forms/             # Form components
│   │   ├── charts/            # Data visualization
│   │   └── layout/            # Layout components
│   ├── lib/                   # Utility functions
│   │   ├── supabase.ts        # Supabase client with Clerk auth
│   │   ├── clerk.ts           # Clerk configuration
│   │   ├── utils.ts           # General utilities
│   │   └── validations.ts     # Zod schemas
│   ├── types/                 # TypeScript type definitions
│   └── hooks/                 # Custom React hooks
├── supabase/
│   ├── migrations/            # Database migrations with RLS
│   ├── functions/             # Edge functions
│   └── seed.sql               # Seed data
├── documentation/             # Complete documentation
│   ├── TECHNICAL_DOCUMENTATION.md
│   ├── SETUP_GUIDE.md
│   └── ... (other docs)
├── CLAUDE.md                  # AI coding agent documentation
├── components.json            # shadcn/ui configuration
└── README.md                  # This file
```

## 🏗️ Architecture

### Multi-Tenant Database Design
- **Row Level Security (RLS)** ensures complete data isolation between organizations
- **Role-based access control** with Owner, Admin, and Staff permissions
- **Automatic organization provisioning** during user signup

### AI Integration Architecture
- **RAG (Retrieval-Augmented Generation)** for contextual business assistance
- **Document Processing** with Google Gemini Vision API
- **Real-time insights** and automated reporting

### Payment Processing
- **QRIS integration** with major Indonesian payment gateways
- **Webhook-based confirmation** with signature verification
- **Real-time status updates** via Supabase Realtime

## 🚀 Deployment

### Quick Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### Environment Setup in Production
1. Add all environment variables to Vercel dashboard
2. Configure custom domain (optional)
3. Update webhook URLs in Clerk and payment gateway
4. Run database migrations in production

For complete deployment instructions, see the [Setup Guide](./documentation/SETUP_GUIDE.md#deployment).

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](./CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the [technical documentation](./documentation/TECHNICAL_DOCUMENTATION.md)
- **Issues**: [GitHub Issues](https://github.com/your-org/ai-lite-erp/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-org/ai-lite-erp/discussions)

---

Built with ❤️ for SMEs to streamline their business operations with AI-powered automation.