# Aura Luxe Deployment Checklist & Configuration

## 1. Infrastructure Setup
- [ ] **Supabase (Database):**
  - Create a new project.
  - Set up PostgreSQL database.
  - Enable Row Level Security (RLS) on all tables.
  - Copy `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`.
- [ ] **Railway (Backend/API):**
  - Create a new project.
  - Connect GitHub repository.
  - Set up environment variables for database connection and OpenAI/Shopify APIs.
- [ ] **Vercel (Frontend):**
  - Connect GitHub repository.
  - Configure Framework Preset (Next.js/React).
  - Set up environment variables.
- [ ] **Cloudflare (CDN & DNS):**
  - Point domain nameservers to Cloudflare.
  - Enable Full (Strict) SSL/TLS.
  - Configure Caching and Minification rules.

## 2. Environment Variables (.env)
```env
# Database (Supabase)
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[PROJECT_ID].supabase.co:5432/postgres
NEXT_PUBLIC_SUPABASE_URL=https://[PROJECT_ID].supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Shopify Integration
SHOPIFY_STORE_DOMAIN=aura-luxe.myshopify.com
SHOPIFY_ADMIN_API_ACCESS_TOKEN=shpat_xxxxxxxx
SHOPIFY_STOREFRONT_ACCESS_TOKEN=xxxxxxxxx

# AI Engine (OpenAI)
OPENAI_API_KEY=sk-xxxxxxxxx

# Payments
STRIPE_SECRET_KEY=sk_live_xxxxxxxxx
TAP_PAYMENTS_API_KEY=sk_xxxxxxxx

# Deployment
NODE_ENV=production
```

## 3. GitHub Actions CI/CD Pipeline
Create `.github/workflows/deploy.yml`:
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, staging]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Install Dependencies
        run: npm install

      - name: Run Tests
        run: npm test

      - name: Deploy to Staging (Vercel)
        if: github.ref == 'refs/heads/staging'
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}

      - name: Deploy to Production (Vercel)
        if: github.ref == 'refs/heads/main'
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

## 4. Security Audit
- [ ] Verify `.env` is in `.gitignore`.
- [ ] Ensure all API keys are stored in GitHub Secrets/Vercel Environment Variables.
- [ ] Enable Cloudflare WAF (Web Application Firewall).
- [ ] Configure CORS policy on Railway and Supabase.
