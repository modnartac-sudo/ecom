# 🚀 Deployment Guide - Production Ready

## Overview

Complete deployment guide for Vercel (recommended) with alternative options for AWS, DigitalOcean, and self-hosted solutions.

---

## Prerequisites

- Node.js 18+ installed
- PostgreSQL database (local or cloud)
- AWS S3 or compatible storage
- Domain name configured
- Payment provider accounts (Razorpay/Stripe)

---

## Quick Start (Vercel - Recommended)

### 1. Prepare Repository

```bash
# Initialize git
git init
git add .
git commit -m "Initial commit"

# Push to GitHub/GitLab
git remote add origin <your-repo-url>
git push -u origin main
```

### 2. Database Setup

**Option A: Vercel Postgres**
```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Link project
vercel link

# Create database
vercel postgres create
```

**Option B: Supabase (Recommended)**
1. Go to [supabase.com](https://supabase.com)
2. Create new project
3. Copy connection string
4. Use connection pooler for production

**Option C: Railway**
1. Go to [railway.app](https://railway.app)
2. New → PostgreSQL
3. Copy connection string

### 3. Environment Variables Setup

Create `.env.production` file:

```bash
# Database
DATABASE_URL="postgresql://user:password@host:5432/database?pgbouncer=true"
DIRECT_URL="postgresql://user:password@host:5432/database" # For migrations

# NextAuth
NEXTAUTH_URL="https://yourdomain.com"
NEXTAUTH_SECRET="generate-with: openssl rand -base64 32"

# OAuth Providers
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
GITHUB_ID="your-github-client-id"
GITHUB_SECRET="your-github-client-secret"

# Razorpay
RAZORPAY_KEY_ID="rzp_live_xxx"
RAZORPAY_KEY_SECRET="xxx"
RAZORPAY_WEBHOOK_SECRET="xxx"
NEXT_PUBLIC_RAZORPAY_KEY_ID="rzp_live_xxx"

# Stripe
STRIPE_SECRET_KEY="sk_live_xxx"
STRIPE_WEBHOOK_SECRET="whsec_xxx"
NEXT_PUBLIC_STRIPE_KEY="pk_live_xxx"

# AWS S3
AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID="xxx"
AWS_SECRET_ACCESS_KEY="xxx"
AWS_S3_BUCKET="your-bucket-name"

# Email (SendGrid/Resend)
EMAIL_SERVER_HOST="smtp.sendgrid.net"
EMAIL_SERVER_PORT="587"
EMAIL_SERVER_USER="apikey"
EMAIL_SERVER_PASSWORD="your-sendgrid-api-key"
EMAIL_FROM="noreply@yourdomain.com"

# Site Configuration
NEXT_PUBLIC_SITE_URL="https://yourdomain.com"
NEXT_PUBLIC_GA_ID="G-XXXXXXXXXX" # Google Analytics

# Redis (Optional - for rate limiting)
REDIS_URL="redis://default:xxx@xxx.redis.cache.windows.net:6380"
```

### 4. Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Or via Vercel Dashboard:
# 1. Import Git repository
# 2. Configure environment variables
# 3. Deploy
```

### 5. Database Migration

```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate deploy

# Seed database (optional)
npx prisma db seed
```

---

## Vercel Configuration

**File**: `vercel.json`

```json
{
  "buildCommand": "prisma generate && next build",
  "devCommand": "next dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["iad1"],
  "env": {
    "DATABASE_URL": "@database-url",
    "NEXTAUTH_SECRET": "@nextauth-secret"
  },
  "build": {
    "env": {
      "NEXT_PUBLIC_SITE_URL": "https://yourdomain.com"
    }
  },
  "functions": {
    "api/**/*.ts": {
      "memory": 1024,
      "maxDuration": 10
    }
  },
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ],
  "redirects": [
    {
      "source": "/admin",
      "destination": "/admin/dashboard",
      "permanent": true
    }
  ]
}
```

---

## Alternative Deployment Options

### Option 1: AWS (EC2 + RDS + S3)

#### Infrastructure Setup

```bash
# 1. Create RDS PostgreSQL instance
aws rds create-db-instance \
  --db-instance-identifier marketplace-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password <password> \
  --allocated-storage 20

# 2. Create S3 bucket
aws s3api create-bucket \
  --bucket marketplace-files \
  --region us-east-1

# 3. Create EC2 instance
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.small \
  --key-name your-key \
  --security-group-ids sg-xxx
```

#### Server Setup

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@<ec2-ip>

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install PM2
sudo npm install -g pm2

# Clone repository
git clone <your-repo>
cd marketplace

# Install dependencies
npm install

# Build
npm run build

# Start with PM2
pm2 start npm --name "marketplace" -- start
pm2 save
pm2 startup
```

#### Nginx Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

### Option 2: DigitalOcean App Platform

```bash
# 1. Create app via CLI
doctl apps create --spec app.yaml

# 2. Or via Dashboard:
# - Create App
# - Select GitHub repo
# - Configure environment variables
# - Deploy
```

**File**: `app.yaml`

```yaml
name: marketplace
services:
  - name: web
    github:
      repo: your-username/marketplace
      branch: main
      deploy_on_push: true
    build_command: npm run build
    run_command: npm start
    environment_slug: node-js
    instance_count: 1
    instance_size_slug: professional-xs
    envs:
      - key: DATABASE_URL
        scope: RUN_TIME
        value: ${db.DATABASE_URL}
      - key: NEXTAUTH_SECRET
        scope: RUN_TIME
        value: ${NEXTAUTH_SECRET}

databases:
  - name: db
    engine: PG
    version: "14"
    size: db-s-dev-database
```

---

### Option 3: Docker Deployment

**File**: `Dockerfile`

```dockerfile
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Generate Prisma Client
RUN npx prisma generate

# Build Next.js
RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

**File**: `docker-compose.yml`

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/marketplace
      - NEXTAUTH_URL=http://localhost:3000
    depends_on:
      - db
      - redis

  db:
    image: postgres:14-alpine
    environment:
      POSTGRES_DB: marketplace
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

```bash
# Build and run
docker-compose up -d

# Run migrations
docker-compose exec app npx prisma migrate deploy

# View logs
docker-compose logs -f
```

---

## Post-Deployment Checklist

### 1. DNS Configuration

```bash
# Add DNS records
A     @              <your-ip>
CNAME www            yourdomain.com
CNAME api            yourdomain.com
```

### 2. SSL Certificate

**Vercel**: Automatic
**Custom Server**: Use Let's Encrypt

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

### 3. Environment Verification

```bash
# Test production build locally
npm run build
npm start

# Check environment variables
curl https://yourdomain.com/api/health
```

### 4. Database Backup

```bash
# Automated daily backups
# Vercel Postgres: Automatic
# Supabase: Automatic (paid plans)

# Manual backup
pg_dump $DATABASE_URL > backup.sql

# Restore
psql $DATABASE_URL < backup.sql
```

### 5. Monitoring Setup

**Vercel Analytics** (Automatic)
- Speed Insights
- Web Vitals
- Page views

**Sentry** (Error Tracking)
```bash
npm install @sentry/nextjs
npx @sentry/wizard@latest -i nextjs
```

**LogRocket** (Session Replay)
```bash
npm install logrocket
```

### 6. CDN Configuration

**Vercel Edge Network**: Automatic
**Cloudflare**: 
1. Add site to Cloudflare
2. Update nameservers
3. Enable caching rules

---

## Performance Optimization

### 1. Image Optimization

```typescript
// next.config.js
module.exports = {
  images: {
    domains: ['yourbucket.s3.amazonaws.com'],
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
  },
};
```

### 2. Caching Strategy

```typescript
// Cache static assets
export const config = {
  headers: [
    {
      source: '/images/:path*',
      headers: [
        {
          key: 'Cache-Control',
          value: 'public, max-age=31536000, immutable',
        },
      ],
    },
  ],
};
```

### 3. Database Connection Pooling

```typescript
// lib/prisma.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

---

## Scaling Strategies

### Phase 1: Single Server (0-10K users)
- Vercel Pro plan
- Supabase database
- S3 for storage
- **Cost**: ~$50-100/month

### Phase 2: Multi-Region (10K-100K users)
- Vercel Team plan
- Read replicas
- CDN for assets
- Redis caching
- **Cost**: ~$200-500/month

### Phase 3: Enterprise (100K+ users)
- Kubernetes cluster
- Database sharding
- Microservices architecture
- Dedicated infrastructure
- **Cost**: Custom pricing

---

## Rollback Strategy

```bash
# Vercel - instant rollback
vercel rollback

# Git-based rollback
git revert HEAD
git push

# Database rollback
npx prisma migrate resolve --rolled-back <migration-name>
```

---

## Health Check Endpoint

**File**: `src/app/api/health/route.ts`

```typescript
import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';

export async function GET() {
  try {
    // Check database
    await prisma.$queryRaw`SELECT 1`;
    
    // Check storage
    // await StorageService.healthCheck();
    
    return NextResponse.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
    });
  } catch (error) {
    return NextResponse.json(
      {
        status: 'unhealthy',
        error: error.message,
      },
      { status: 503 }
    );
  }
}
```

---

## Maintenance Mode

```typescript
// middleware.ts
export function middleware(req: NextRequest) {
  const maintenanceMode = process.env.MAINTENANCE_MODE === 'true';
  
  if (maintenanceMode && !req.nextUrl.pathname.startsWith('/admin')) {
    return NextResponse.rewrite(new URL('/maintenance', req.url));
  }
  
  return NextResponse.next();
}
```

---

## Production Secrets Management

### Using Vercel Secret Storage

```bash
# Add secrets
vercel env add DATABASE_URL production
vercel env add NEXTAUTH_SECRET production

# Pull secrets locally
vercel env pull .env.local
```

### Using AWS Secrets Manager

```typescript
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

async function getSecret(secretName: string) {
  const client = new SecretsManagerClient({ region: "us-east-1" });
  const response = await client.send(
    new GetSecretValueCommand({ SecretId: secretName })
  );
  return JSON.parse(response.SecretString!);
}
```

---

## Summary

This deployment guide covers:

✅ Vercel deployment (recommended)  
✅ Alternative hosting options  
✅ Database setup  
✅ Environment configuration  
✅ SSL/HTTPS setup  
✅ Monitoring & analytics  
✅ Performance optimization  
✅ Scaling strategies  
✅ Backup & rollback  
✅ Security hardening  

Your marketplace is now production-ready and scalable to millions of users.
