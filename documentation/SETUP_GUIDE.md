# AI-Lite-ERP Setup Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Database Configuration](#database-configuration)
4. [Authentication Setup](#authentication-setup)
5. [AI Integration Setup](#ai-integration-setup)
6. [Payment Gateway Setup](#payment-gateway-setup)
7. [Deployment](#deployment)
8. [Testing](#testing)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Accounts and Services
Before starting, you'll need accounts with:

1. **Vercel** - For deployment (free account available)
2. **Supabase** - Database and backend services (free tier available)
3. **Clerk** - Authentication service (free tier available)
4. **Google Cloud** - For Gemini AI API access
5. **Payment Gateway** - Midtrans or Xendit account

### Development Tools
- Node.js 18+
- npm or yarn
- Git
- VS Code (recommended)
- Supabase CLI (optional but recommended)

---

## Environment Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-org/ai-lite-erp.git
cd ai-lite-erp
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Environment Variables
Copy the example environment file:
```bash
cp .env.example .env.local
```

You'll need to fill in the values as you complete each setup step below.

---

## Database Configuration (Supabase)

### 1. Create Supabase Project
1. Go to [supabase.com](https://supabase.com)
2. Click "Start your project"
3. Create new organization (or use existing)
4. Create new project:
   - Project name: `ai-lite-erp`
   - Database password: Generate a strong password
   - Region: Choose closest to your users

### 2. Get Supabase Credentials
From your Supabase project dashboard:
1. Go to Settings → API
2. Copy the following values:
   - Project URL
   - `anon` public key
   - `service_role` secret key

### 3. Run Database Migrations
The project includes SQL migration files in the `/supabase/migrations` directory.

Option A: Using Supabase Dashboard
1. Go to SQL Editor in your Supabase project
2. Copy and paste the contents of each migration file
3. Run them in order (001, 002, etc.)

Option B: Using Supabase CLI
```bash
# Install Supabase CLI
npm install -g supabase

# Login to Supabase
supabase login

# Link to your project
supabase link --project-ref your-project-ref

# Push migrations
supabase db push
```

### 4. Configure Row Level Security (RLS)
The migration files include RLS policies, but you can verify they're enabled:
1. Go to Authentication → Policies in Supabase dashboard
2. Ensure RLS is enabled on all tables
3. Check that policies exist for each table

### 5. Update Environment Variables
Add to your `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

---

## Authentication Setup (Clerk)

### 1. Create Clerk Application
1. Go to [clerk.com](https://clerk.com)
2. Sign up and create new application
3. Choose authentication methods:
   - Email + password
   - Social providers (Google, etc.)

### 2. Configure Clerk
1. In Clerk dashboard, go to **JWT Templates**
2. Create a new template for Supabase:
   - Name: `Supabase`
   - Add claims:
     - `aud`: `authenticated`
     - `role`: `user`
     - `email`: `{{user.primary_email_address}}`
     - `name`: `{{user.first_name}} {{user.last_name}}`

3. Go to **Webhooks**
4. Add new webhook:
   - Endpoint URL: `https://your-app-domain.vercel.app/api/auth/webhook`
   - Events to listen: `user.created`, `user.updated`
   - Save the webhook secret

### 3. Get Clerk Keys
From Clerk dashboard → API Keys:
1. Copy the **Publishable key**
2. Copy the **Secret key**
3. Copy the **Webhook secret**

### 4. Update Environment Variables
```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your-publishable-key
CLERK_SECRET_KEY=sk_test_your-secret-key
CLERK_WEBHOOK_SECRET=whsec_your-webhook-secret
```

---

## AI Integration Setup (Google Gemini)

### 1. Get Google Cloud Access
1. Go to [Google AI Studio](https://aistudio.google.com)
2. Sign in with your Google account
3. Click "Get API Key"
4. Create new API key for Gemini

### 2. Enable Required APIs
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Select your project
3. Enable these APIs:
   - Gemini API
   - Cloud Vision API (for document processing)

### 3. Update Environment Variables
```env
GEMINI_API_KEY=AIzaSyYourGeminiApiKey
```

### 4. Test AI Integration
You can test the AI setup by running:
```bash
# Create a simple test script
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, can you help me with my business?"}'
```

---

## Payment Gateway Setup

### Option A: Midtrans Setup

### 1. Create Midtrans Account
1. Go to [midtrans.com](https://midtrans.com)
2. Sign up and create an account
3. Choose Sandbox mode for testing

### 2. Get Midtrans Credentials
From Midtrans dashboard → Settings → API Keys:
1. Copy **Server Key**
2. Copy **Client Key**

### 3. Configure Webhook
1. In Midtrans dashboard, go to Settings → Webhook
2. Add webhook URL: `https://your-app-domain.vercel.app/api/webhooks/payment`
3. Save the webhook URL

### Option B: Xendit Setup

### 1. Create Xendit Account
1. Go to [xendit.co](https://xendit.co)
2. Sign up and verify your account
3. Create API keys for your application

### 2. Get Xendit Credentials
1. Copy **Secret API Key**
2. Configure webhook endpoints in dashboard

### Update Environment Variables
```env
# For Midtrans
MIDTRANS_SERVER_KEY=Mid-server-your-server-key
MIDTRANS_CLIENT_KEY=Mid-client-your-client-key

# For Xendit
XENDIT_SECRET_KEY=xnd_development_your-secret-key
```

---

## Deployment

### 1. Deploy to Vercel

#### Option A: Using Vercel CLI
```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel --prod
```

#### Option B: Using GitHub Integration (Recommended)
1. Push your code to GitHub repository
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Configure build settings:
   - Framework: Next.js
   - Build command: `npm run build`
   - Install command: `npm install`
   - Output directory: `.next`

### 2. Configure Environment Variables in Vercel
1. In Vercel dashboard, go to your project
2. Go to Settings → Environment Variables
3. Add all the environment variables from your `.env.local`
4. Redeploy the application

### 3. Update Clerk Webhook URL
1. Go back to Clerk dashboard
2. Update webhook URL to your Vercel domain
3. Test the webhook by creating a test user

### 4. Configure Custom Domain (Optional)
1. In Vercel dashboard, go to Settings → Domains
2. Add your custom domain
3. Update DNS records as instructed
4. Update environment variables with new domain

---

## Testing

### 1. Run Local Tests
```bash
# Run unit tests
npm run test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

### 2. Test Key Features

#### Authentication Flow
1. Go to your deployed application
2. Sign up as a new user
3. Verify email verification works
4. Check that organization is created automatically

#### Product Management
1. Login to your account
2. Navigate to Products page
3. Create a new product
4. Test CRUD operations

#### Payment Flow
1. Create an invoice
2. Generate QRIS payment code
3. Use sandbox mode to test payment
4. Verify webhook processing

#### AI Features
1. Open AI Copilot chat
2. Ask questions about your business data
3. Test document upload functionality

### 3. Performance Testing
1. Test application load times
2. Verify database queries are optimized
3. Check real-time updates work properly

---

## Troubleshooting

### Common Issues

#### 1. Authentication Issues
**Problem**: Users can't login or get authentication errors
**Solutions**:
- Verify Clerk keys are correct
- Check webhook URL is properly configured
- Ensure JWT template is set up correctly
- Check CORS settings in Clerk dashboard

#### 2. Database Connection Issues
**Problem**: Can't connect to Supabase or RLS policies not working
**Solutions**:
- Verify Supabase URL and keys are correct
- Check that migrations ran successfully
- Ensure RLS policies are enabled on all tables
- Test with Supabase client directly

#### 3. AI Integration Issues
**Problem**: AI responses are not working or returning errors
**Solutions**:
- Verify Gemini API key is valid
- Check API quota limits
- Test API endpoint directly
- Review error logs for specific issues

#### 4. Payment Issues
**Problem**: QRIS payments not working or webhooks failing
**Solutions**:
- Verify payment gateway credentials
- Check webhook URL accessibility
- Test with sandbox mode first
- Verify signature validation logic

#### 5. Deployment Issues
**Problem**: Application fails to deploy or has runtime errors
**Solutions**:
- Check all environment variables are set
- Verify build process completes successfully
- Review Vercel function logs
- Test locally with production environment

### Debugging Tips

#### 1. Check Application Logs
```bash
# Vercel logs
vercel logs

# Local development logs
npm run dev
```

#### 2. Database Debugging
```sql
-- Test RLS policies
SELECT * FROM products;

-- Check table structure
\d table_name;

-- Verify user permissions
SELECT * FROM organization_members WHERE user_id = auth.uid();
```

#### 3. API Testing
```bash
# Test API endpoints directly
curl -X GET "https://your-app.vercel.app/api/products" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

#### 4. Frontend Debugging
- Use browser developer tools
- Check network requests and responses
- Review console for JavaScript errors
- Test with different user roles

### Getting Help

#### 1. Documentation
- Review the [Technical Documentation](./TECHNICAL_DOCUMENTATION.md)
- Check individual module documentation
- Review API documentation

#### 2. Community Support
- GitHub Issues: Report bugs and request features
- Discord/Slack: Real-time community support
- Stack Overflow: Technical questions

#### 3. Professional Support
- For enterprise deployments: Contact support team
- Custom development: Hire certified developers
- Security audits: Available for enterprise plans

---

## Next Steps

### 1. Customize for Your Business
- Add custom fields to products
- Implement business-specific workflows
- Create custom reports and dashboards
- Integrate with existing tools

### 2. Scale Your Deployment
- Set up monitoring and alerting
- Implement backup strategies
- Configure CDN for better performance
- Plan for high availability

### 3. Advanced Features
- Implement multi-currency support
- Add advanced reporting capabilities
- Integrate with accounting software
- Build mobile applications

### 4. Security and Compliance
- Conduct security audit
- Implement data retention policies
- Set up compliance monitoring
- Train users on security best practices

Congratulations! You now have a fully functional AI-powered ERP system running for your business.