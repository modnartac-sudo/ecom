# 🔐 Environment Variables - Complete Structure

## Overview

Comprehensive environment variables configuration for development, staging, and production environments.

---

## File Structure

```
project-root/
├── .env.example          # Template (commit to git)
├── .env.local            # Development (DO NOT commit)
├── .env.production       # Production (DO NOT commit)
├── .env.test             # Testing (optional)
└── .gitignore            # Ensure .env.* is ignored
```

---

## Complete .env.example

**File**: `.env.example`

```bash
# ============================================
# DATABASE
# ============================================

# Primary database connection (with connection pooling for production)
DATABASE_URL="postgresql://username:password@localhost:5432/marketplace?schema=public&pgbouncer=true"

# Direct database connection (for migrations)
DIRECT_URL="postgresql://username:password@localhost:5432/marketplace?schema=public"

# ============================================
# NEXTAUTH AUTHENTICATION
# ============================================

# NextAuth configuration
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-with: openssl rand -base64 32"

# OAuth Providers
GOOGLE_CLIENT_ID="your-google-client-id.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

GITHUB_ID="your-github-client-id"
GITHUB_SECRET="your-github-client-secret"

# Optional: Facebook, Twitter, Discord, etc.
# FACEBOOK_CLIENT_ID="your-facebook-client-id"
# FACEBOOK_CLIENT_SECRET="your-facebook-client-secret"

# ============================================
# PAYMENT PROVIDERS
# ============================================

# Razorpay (India)
RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxxx"
RAZORPAY_KEY_SECRET="your-razorpay-secret-key"
RAZORPAY_WEBHOOK_SECRET="your-webhook-secret"

# Razorpay Public Key (for client-side)
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_test_xxxxxxxxxxxxxx"

# Stripe (International)
STRIPE_SECRET_KEY="sk_test_xxxxxxxxxxxxxx"
STRIPE_WEBHOOK_SECRET="whsec_xxxxxxxxxxxxxx"

# Stripe Public Key (for client-side)
NEXT_PUBLIC_STRIPE_KEY="pk_test_xxxxxxxxxxxxxx"

# ============================================
# FILE STORAGE (AWS S3)
# ============================================

AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
AWS_S3_BUCKET="marketplace-files"

# Optional: S3-compatible storage (DigitalOcean Spaces, etc.)
# AWS_ENDPOINT="https://nyc3.digitaloceanspaces.com"

# ============================================
# FILE STORAGE (ALTERNATIVE - CLOUDINARY)
# ============================================

# Uncomment if using Cloudinary instead of S3
# CLOUDINARY_CLOUD_NAME="your-cloud-name"
# CLOUDINARY_API_KEY="your-api-key"
# CLOUDINARY_API_SECRET="your-api-secret"

# ============================================
# EMAIL SERVICE
# ============================================

# Option 1: SendGrid
EMAIL_SERVER_HOST="smtp.sendgrid.net"
EMAIL_SERVER_PORT="587"
EMAIL_SERVER_USER="apikey"
EMAIL_SERVER_PASSWORD="SG.xxxxxxxxxxxxxx"
EMAIL_FROM="noreply@yourmarketplace.com"
EMAIL_FROM_NAME="Your Marketplace"

# Option 2: Resend (Alternative)
# RESEND_API_KEY="re_xxxxxxxxxxxxxx"

# Option 3: AWS SES (Alternative)
# SES_ACCESS_KEY_ID="your-ses-access-key"
# SES_SECRET_ACCESS_KEY="your-ses-secret-key"
# SES_REGION="us-east-1"

# ============================================
# SITE CONFIGURATION
# ============================================

NEXT_PUBLIC_SITE_URL="http://localhost:3000"
NEXT_PUBLIC_SITE_NAME="Premium Digital Marketplace"

# ============================================
# ANALYTICS & TRACKING
# ============================================

# Google Analytics
NEXT_PUBLIC_GA_ID="G-XXXXXXXXXX"

# Google Tag Manager (Optional)
# NEXT_PUBLIC_GTM_ID="GTM-XXXXXXX"

# Meta Pixel (Optional)
# NEXT_PUBLIC_META_PIXEL_ID="1234567890"

# Hotjar (Optional)
# NEXT_PUBLIC_HOTJAR_ID="1234567"
# NEXT_PUBLIC_HOTJAR_VERSION="6"

# ============================================
# ERROR TRACKING & MONITORING
# ============================================

# Sentry
SENTRY_DSN="https://xxxxx@o123456.ingest.sentry.io/123456"
NEXT_PUBLIC_SENTRY_DSN="https://xxxxx@o123456.ingest.sentry.io/123456"

# LogRocket (Optional)
# NEXT_PUBLIC_LOGROCKET_APP_ID="your-app/id"

# ============================================
# CACHING & PERFORMANCE
# ============================================

# Redis (for rate limiting, caching)
REDIS_URL="redis://localhost:6379"
REDIS_TOKEN="" # If using Upstash or managed Redis

# ============================================
# SEARCH & INDEXING
# ============================================

# Algolia (Optional - for advanced search)
# NEXT_PUBLIC_ALGOLIA_APP_ID="your-app-id"
# NEXT_PUBLIC_ALGOLIA_SEARCH_KEY="your-search-only-api-key"
# ALGOLIA_ADMIN_KEY="your-admin-api-key"

# Meilisearch (Alternative)
# MEILISEARCH_HOST="http://localhost:7700"
# MEILISEARCH_API_KEY="your-master-key"

# ============================================
# FEATURE FLAGS
# ============================================

# General flags
MAINTENANCE_MODE="false"
ENABLE_BLOG="true"
ENABLE_REVIEWS="true"
ENABLE_WISHLIST="true"

# Payment provider selection
DEFAULT_PAYMENT_PROVIDER="RAZORPAY" # or "STRIPE"

# ============================================
# RATE LIMITING
# ============================================

# API rate limits (requests per minute)
RATE_LIMIT_MAX_REQUESTS="100"
RATE_LIMIT_WINDOW_MS="60000"

# ============================================
# SECURITY
# ============================================

# CORS origins (comma-separated)
ALLOWED_ORIGINS="http://localhost:3000,https://yourmarketplace.com"

# Webhook security
WEBHOOK_SECRET="your-custom-webhook-secret"

# File upload limits
MAX_FILE_SIZE_MB="50"
ALLOWED_FILE_TYPES="image/jpeg,image/png,application/pdf,application/zip"

# ============================================
# THIRD-PARTY INTEGRATIONS
# ============================================

# Customer Support (Intercom/Crisp)
# NEXT_PUBLIC_INTERCOM_APP_ID="your-intercom-app-id"

# Live Chat (Tawk.to)
# NEXT_PUBLIC_TAWK_PROPERTY_ID="your-property-id"
# NEXT_PUBLIC_TAWK_WIDGET_ID="your-widget-id"

# Social Media
# TWITTER_API_KEY="your-twitter-api-key"
# INSTAGRAM_ACCESS_TOKEN="your-instagram-token"

# ============================================
# DEVELOPMENT ONLY
# ============================================

# Skip email sending in development
SKIP_EMAIL_SEND="true"

# Mock payment in development
MOCK_PAYMENTS="false"

# Verbose logging
DEBUG_MODE="true"
LOG_LEVEL="debug" # debug | info | warn | error

# Prisma logging
# DATABASE_LOGS="query,info,warn,error"

# ============================================
# CI/CD & TESTING
# ============================================

# Test database
TEST_DATABASE_URL="postgresql://username:password@localhost:5432/marketplace_test"

# Seed data
SEED_DATABASE="false"

# ============================================
# OPTIONAL SERVICES
# ============================================

# Slack notifications (for admin alerts)
# SLACK_WEBHOOK_URL="https://hooks.slack.com/services/xxx/yyy/zzz"

# Discord notifications
# DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/xxx/yyy"

# Twilio (SMS notifications)
# TWILIO_ACCOUNT_SID="your-account-sid"
# TWILIO_AUTH_TOKEN="your-auth-token"
# TWILIO_PHONE_NUMBER="+1234567890"

# ============================================
# NOTES
# ============================================

# 1. Never commit .env files to git
# 2. Use strong, unique values for all secrets
# 3. Rotate secrets regularly (every 90 days)
# 4. Use different values for development/staging/production
# 5. Store production secrets in secure vault (Vercel, AWS Secrets Manager, etc.)
```

---

## Environment-Specific Configurations

### Development (.env.local)

```bash
NODE_ENV="development"
DATABASE_URL="postgresql://postgres:password@localhost:5432/marketplace_dev"
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_SITE_URL="http://localhost:3000"

# Test keys
RAZORPAY_KEY_ID="rzp_test_xxx"
STRIPE_SECRET_KEY="sk_test_xxx"

# Skip external services
SKIP_EMAIL_SEND="true"
MOCK_PAYMENTS="true"
DEBUG_MODE="true"
```

### Staging (.env.staging)

```bash
NODE_ENV="production"
DATABASE_URL="postgresql://user:pass@staging-db.com:5432/marketplace_staging?pgbouncer=true"
NEXTAUTH_URL="https://staging.yourmarketplace.com"
NEXT_PUBLIC_SITE_URL="https://staging.yourmarketplace.com"

# Test payment keys
RAZORPAY_KEY_ID="rzp_test_xxx"
STRIPE_SECRET_KEY="sk_test_xxx"

SKIP_EMAIL_SEND="false"
MOCK_PAYMENTS="false"
DEBUG_MODE="true"
```

### Production (.env.production)

```bash
NODE_ENV="production"
DATABASE_URL="postgresql://user:pass@prod-db.com:5432/marketplace?pgbouncer=true"
DIRECT_URL="postgresql://user:pass@prod-db.com:5432/marketplace"
NEXTAUTH_URL="https://yourmarketplace.com"
NEXT_PUBLIC_SITE_URL="https://yourmarketplace.com"

# Live payment keys
RAZORPAY_KEY_ID="rzp_live_xxx"
STRIPE_SECRET_KEY="sk_live_xxx"

SKIP_EMAIL_SEND="false"
MOCK_PAYMENTS="false"
DEBUG_MODE="false"
LOG_LEVEL="error"
```

---

## Secret Generation Commands

```bash
# Generate NextAuth secret
openssl rand -base64 32

# Generate webhook secret
openssl rand -hex 32

# Generate random password
openssl rand -base64 24

# Generate UUID
uuidgen

# Generate API key
openssl rand -hex 16
```

---

## Loading Environment Variables

**File**: `src/lib/env.ts`

```typescript
import { z } from "zod";

const envSchema = z.object({
  // Database
  DATABASE_URL: z.string().url(),
  DIRECT_URL: z.string().url().optional(),

  // NextAuth
  NEXTAUTH_URL: z.string().url(),
  NEXTAUTH_SECRET: z.string().min(32),

  // OAuth
  GOOGLE_CLIENT_ID: z.string().optional(),
  GOOGLE_CLIENT_SECRET: z.string().optional(),
  GITHUB_ID: z.string().optional(),
  GITHUB_SECRET: z.string().optional(),

  // Payments
  RAZORPAY_KEY_ID: z.string().optional(),
  RAZORPAY_KEY_SECRET: z.string().optional(),
  STRIPE_SECRET_KEY: z.string().optional(),

  // Storage
  AWS_REGION: z.string(),
  AWS_ACCESS_KEY_ID: z.string(),
  AWS_SECRET_ACCESS_KEY: z.string(),
  AWS_S3_BUCKET: z.string(),

  // Email
  EMAIL_SERVER_HOST: z.string(),
  EMAIL_SERVER_PORT: z.string(),
  EMAIL_SERVER_USER: z.string(),
  EMAIL_SERVER_PASSWORD: z.string(),
  EMAIL_FROM: z.string().email(),

  // Site
  NEXT_PUBLIC_SITE_URL: z.string().url(),
  NEXT_PUBLIC_SITE_NAME: z.string(),

  // Optional
  REDIS_URL: z.string().optional(),
  SENTRY_DSN: z.string().optional(),
});

export const env = envSchema.parse(process.env);
```

---

## Vercel Environment Variables Setup

### Via CLI

```bash
# Production
vercel env add DATABASE_URL production
vercel env add NEXTAUTH_SECRET production

# Preview (staging)
vercel env add DATABASE_URL preview
vercel env add NEXTAUTH_SECRET preview

# Development
vercel env add DATABASE_URL development
vercel env add NEXTAUTH_SECRET development

# Pull all environments
vercel env pull .env.local
```

### Via Dashboard

1. Go to Project Settings
2. Click "Environment Variables"
3. Add variables for each environment:
   - Production
   - Preview
   - Development
4. Redeploy to apply changes

---

## AWS Secrets Manager Integration

```typescript
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

async function loadSecretsFromAWS() {
  const client = new SecretsManagerClient({ region: "us-east-1" });
  
  const secrets = [
    "prod/database/url",
    "prod/nextauth/secret",
    "prod/stripe/secret",
  ];
  
  for (const secretName of secrets) {
    const command = new GetSecretValueCommand({ SecretId: secretName });
    const response = await client.send(command);
    const secret = JSON.parse(response.SecretString!);
    
    // Load into process.env
    Object.assign(process.env, secret);
  }
}

// Load on application startup
if (process.env.USE_AWS_SECRETS === "true") {
  await loadSecretsFromAWS();
}
```

---

## Environment Variable Validation

```typescript
// scripts/validate-env.ts
import { z } from "zod";

const requiredEnvVars = [
  "DATABASE_URL",
  "NEXTAUTH_SECRET",
  "AWS_ACCESS_KEY_ID",
  "AWS_SECRET_ACCESS_KEY",
  "AWS_S3_BUCKET",
];

function validateEnv() {
  const missing = requiredEnvVars.filter(
    (varName) => !process.env[varName]
  );

  if (missing.length > 0) {
    console.error("❌ Missing required environment variables:");
    missing.forEach((varName) => console.error(`   - ${varName}`));
    process.exit(1);
  }

  console.log("✅ All required environment variables are set");
}

validateEnv();
```

Add to package.json:
```json
{
  "scripts": {
    "validate-env": "ts-node scripts/validate-env.ts",
    "prebuild": "npm run validate-env"
  }
}
```

---

## Security Best Practices

### 1. Never Commit Secrets

```bash
# .gitignore
.env
.env.local
.env.production
.env.staging
.env*.local

# Allow .env.example
!.env.example
```

### 2. Use Strong Secrets

```bash
# Bad
NEXTAUTH_SECRET="secret123"

# Good
NEXTAUTH_SECRET="7Kx9mP2nQ5tR8wV3yC6bN4jH1gF0dA9sL7eM2kX5vT8zU4pY6qW3rE1oI9uN"
```

### 3. Rotate Secrets Regularly

```bash
# Create rotation script
#!/bin/bash
NEW_SECRET=$(openssl rand -base64 32)
vercel env rm NEXTAUTH_SECRET production
vercel env add NEXTAUTH_SECRET production --value="$NEW_SECRET"
```

### 4. Restrict Access

```bash
# AWS IAM policy for S3 access (minimal permissions)
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::marketplace-files/*"
    }
  ]
}
```

### 5. Use Environment-Specific Secrets

```bash
# Different secrets for each environment
# Development
DATABASE_URL="postgresql://localhost:5432/marketplace_dev"

# Production
DATABASE_URL="postgresql://prod-db.com:5432/marketplace"
```

---

## Troubleshooting

### Common Issues

1. **Environment variables not loading**
   ```bash
   # Verify Next.js is reading .env.local
   console.log(process.env.DATABASE_URL);
   
   # Restart dev server
   npm run dev
   ```

2. **Different behavior in development vs production**
   ```bash
   # Test production build locally
   npm run build
   npm start
   ```

3. **Vercel deployment fails**
   ```bash
   # Check environment variables in Vercel dashboard
   # Ensure all required vars are set for production
   vercel env ls
   ```

---

## Environment Variables Checklist

Before deploying to production:

✅ All secrets generated with strong random values  
✅ No secrets committed to git  
✅ Different secrets for dev/staging/production  
✅ All required variables set in hosting platform  
✅ OAuth redirect URLs updated for production domain  
✅ Payment webhooks configured with production URLs  
✅ Email sender verified (SendGrid/SES)  
✅ S3 bucket permissions configured  
✅ Database connection pooling enabled  
✅ Monitoring/analytics keys added  
✅ Error tracking (Sentry) configured  
✅ CORS origins properly set  

---

## Summary

This environment configuration provides:

✅ Complete variable structure  
✅ Environment-specific configs  
✅ Security best practices  
✅ Validation and type safety  
✅ Integration with hosting platforms  
✅ Secret management strategies  
✅ Troubleshooting guide  

Your application is now configured for secure, scalable deployment across all environments.
