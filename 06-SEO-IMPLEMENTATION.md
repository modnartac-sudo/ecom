# 🚀 SEO Implementation - Complete Guide

## Overview

Enterprise-grade SEO architecture with dynamic metadata, structured data, sitemaps, and performance optimization for maximum discoverability.

---

## SEO Strategy

### Target Areas
1. **Product Pages** - Rich snippets, image SEO
2. **Category Pages** - Breadcrumbs, filtering
3. **Blog Posts** - Article schema, author markup
4. **Homepage** - Organization schema
5. **Dynamic Sitemaps** - Auto-generation
6. **Performance** - Core Web Vitals

---

## Installation

```bash
npm install next-sitemap
npm install schema-dts  # TypeScript types for structured data
```

---

## File Structure

```
src/
├── app/
│   ├── layout.tsx             # Root metadata
│   ├── sitemap.ts             # Dynamic sitemap
│   ├── robots.ts              # Robots.txt
│   └── product/
│       └── [slug]/
│           └── page.tsx       # Dynamic product metadata
├── config/
│   └── seo.ts                 # SEO configuration
└── utils/
    └── seo.ts                 # SEO utilities
```

---

## 1. SEO Configuration

**File**: `src/config/seo.ts`

```typescript
export const siteConfig = {
  name: "Premium Digital Marketplace",
  description:
    "Ultra-realistic cinematic 4K and 8K AI-generated wallpapers, digital products, and design resources for creators.",
  url: "https://yourmarketplace.com",
  ogImage: "https://yourmarketplace.com/og-image.jpg",
  links: {
    twitter: "https://twitter.com/yourhandle",
    instagram: "https://instagram.com/yourhandle",
  },
  creator: "@yourhandle",
  keywords: [
    "AI wallpapers",
    "4K wallpapers",
    "8K wallpapers",
    "digital downloads",
    "cinematic wallpapers",
    "AI art",
    "digital marketplace",
  ],
};

export const defaultMetadata = {
  title: {
    default: siteConfig.name,
    template: `%s | ${siteConfig.name}`,
  },
  description: siteConfig.description,
  keywords: siteConfig.keywords,
  authors: [{ name: siteConfig.name }],
  creator: siteConfig.creator,
  openGraph: {
    type: "website",
    locale: "en_US",
    url: siteConfig.url,
    title: siteConfig.name,
    description: siteConfig.description,
    siteName: siteConfig.name,
    images: [
      {
        url: siteConfig.ogImage,
        width: 1200,
        height: 630,
        alt: siteConfig.name,
      },
    ],
  },
  twitter: {
    card: "summary_large_image",
    title: siteConfig.name,
    description: siteConfig.description,
    images: [siteConfig.ogImage],
    creator: siteConfig.creator,
  },
  robots: {
    index: true,
    follow: true,
    googleBot: {
      index: true,
      follow: true,
      "max-video-preview": -1,
      "max-image-preview": "large",
      "max-snippet": -1,
    },
  },
  icons: {
    icon: "/favicon.ico",
    shortcut: "/favicon-16x16.png",
    apple: "/apple-touch-icon.png",
  },
};
```

---

## 2. Root Layout Metadata

**File**: `src/app/layout.tsx`

```typescript
import type { Metadata } from "next";
import { defaultMetadata } from "@/config/seo";

export const metadata: Metadata = defaultMetadata;

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <head>
        {/* Additional head tags */}
        <link rel="canonical" href="https://yourmarketplace.com" />
        <meta name="theme-color" content="#000000" />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

---

## 3. Dynamic Product Page Metadata

**File**: `src/app/product/[slug]/page.tsx`

```typescript
import { Metadata } from "next";
import { notFound } from "next/navigation";
import { prisma } from "@/lib/prisma";
import { siteConfig } from "@/config/seo";

interface ProductPageProps {
  params: { slug: string };
}

export async function generateMetadata({
  params,
}: ProductPageProps): Promise<Metadata> {
  const product = await prisma.product.findUnique({
    where: { slug: params.slug },
    include: { category: true },
  });

  if (!product) {
    return {
      title: "Product Not Found",
    };
  }

  const productUrl = `${siteConfig.url}/product/${product.slug}`;

  return {
    title: product.metaTitle || product.title,
    description: product.metaDescription || product.shortDesc || product.description.substring(0, 155),
    keywords: product.keywords,
    authors: [{ name: siteConfig.name }],
    openGraph: {
      title: product.title,
      description: product.shortDesc || product.description.substring(0, 155),
      url: productUrl,
      siteName: siteConfig.name,
      images: [
        {
          url: product.previewImage,
          width: 1200,
          height: 630,
          alt: product.title,
        },
      ],
      type: "website",
    },
    twitter: {
      card: "summary_large_image",
      title: product.title,
      description: product.shortDesc || product.description.substring(0, 155),
      images: [product.previewImage],
      creator: siteConfig.creator,
    },
    alternates: {
      canonical: productUrl,
    },
  };
}

export default async function ProductPage({ params }: ProductPageProps) {
  const product = await prisma.product.findUnique({
    where: { slug: params.slug },
    include: {
      category: true,
      reviews: {
        where: { status: "APPROVED" },
        take: 5,
        orderBy: { createdAt: "desc" },
      },
    },
  });

  if (!product) {
    notFound();
  }

  // Generate structured data
  const structuredData = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.title,
    image: product.previewImage,
    description: product.description,
    sku: product.id,
    brand: {
      "@type": "Brand",
      name: siteConfig.name,
    },
    offers: {
      "@type": "Offer",
      url: `${siteConfig.url}/product/${product.slug}`,
      priceCurrency: product.currency,
      price: product.price.toString(),
      availability: "https://schema.org/InStock",
      seller: {
        "@type": "Organization",
        name: siteConfig.name,
      },
    },
    aggregateRating: product.reviewCount > 0 ? {
      "@type": "AggregateRating",
      ratingValue: product.averageRating.toString(),
      reviewCount: product.reviewCount.toString(),
    } : undefined,
  };

  return (
    <>
      {/* Structured Data */}
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(structuredData) }}
      />
      
      {/* Product content */}
      <div>{/* ... */}</div>
    </>
  );
}

// Generate static paths for top products (ISR)
export async function generateStaticParams() {
  const products = await prisma.product.findMany({
    where: { status: "PUBLISHED" },
    select: { slug: true },
    take: 100, // Pre-generate top 100 products
  });

  return products.map((product) => ({
    slug: product.slug,
  }));
}
```

---

## 4. Category Page Metadata

**File**: `src/app/shop/[category]/page.tsx`

```typescript
import { Metadata } from "next";
import { prisma } from "@/lib/prisma";
import { siteConfig } from "@/config/seo";

interface CategoryPageProps {
  params: { category: string };
}

export async function generateMetadata({
  params,
}: CategoryPageProps): Promise<Metadata> {
  const category = await prisma.category.findUnique({
    where: { slug: params.category },
  });

  if (!category) {
    return { title: "Category Not Found" };
  }

  const categoryUrl = `${siteConfig.url}/shop/${category.slug}`;

  return {
    title: category.metaTitle || `${category.name} - Shop`,
    description: category.metaDescription || category.description,
    openGraph: {
      title: category.name,
      description: category.description || "",
      url: categoryUrl,
      siteName: siteConfig.name,
      images: category.image ? [{ url: category.image }] : [],
      type: "website",
    },
    alternates: {
      canonical: categoryUrl,
    },
  };
}

export default async function CategoryPage({ params }: CategoryPageProps) {
  const category = await prisma.category.findUnique({
    where: { slug: params.category },
  });

  // Breadcrumb structured data
  const breadcrumbStructuredData = {
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    itemListElement: [
      {
        "@type": "ListItem",
        position: 1,
        name: "Home",
        item: siteConfig.url,
      },
      {
        "@type": "ListItem",
        position: 2,
        name: "Shop",
        item: `${siteConfig.url}/shop`,
      },
      {
        "@type": "ListItem",
        position: 3,
        name: category?.name,
        item: `${siteConfig.url}/shop/${category?.slug}`,
      },
    ],
  };

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(breadcrumbStructuredData),
        }}
      />
      {/* Category content */}
    </>
  );
}
```

---

## 5. Blog Post Metadata

**File**: `src/app/blog/[slug]/page.tsx`

```typescript
import { Metadata } from "next";
import { prisma } from "@/lib/prisma";
import { siteConfig } from "@/config/seo";

interface BlogPostProps {
  params: { slug: string };
}

export async function generateMetadata({
  params,
}: BlogPostProps): Promise<Metadata> {
  const post = await prisma.blogPost.findUnique({
    where: { slug: params.slug },
  });

  if (!post) {
    return { title: "Post Not Found" };
  }

  const postUrl = `${siteConfig.url}/blog/${post.slug}`;

  return {
    title: post.metaTitle || post.title,
    description: post.metaDescription || post.excerpt,
    keywords: post.keywords,
    authors: [{ name: post.authorName }],
    openGraph: {
      title: post.title,
      description: post.excerpt || "",
      url: postUrl,
      siteName: siteConfig.name,
      images: post.featuredImage ? [{ url: post.featuredImage }] : [],
      type: "article",
      publishedTime: post.publishedAt?.toISOString(),
      modifiedTime: post.updatedAt.toISOString(),
    },
    twitter: {
      card: "summary_large_image",
      title: post.title,
      description: post.excerpt || "",
      images: post.featuredImage ? [post.featuredImage] : [],
    },
    alternates: {
      canonical: postUrl,
    },
  };
}

export default async function BlogPost({ params }: BlogPostProps) {
  const post = await prisma.blogPost.findUnique({
    where: { slug: params.slug },
  });

  // Article structured data
  const articleStructuredData = {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    headline: post?.title,
    image: post?.featuredImage,
    datePublished: post?.publishedAt?.toISOString(),
    dateModified: post?.updatedAt.toISOString(),
    author: {
      "@type": "Person",
      name: post?.authorName,
      url: `${siteConfig.url}/author/${post?.authorId}`,
    },
    publisher: {
      "@type": "Organization",
      name: siteConfig.name,
      logo: {
        "@type": "ImageObject",
        url: `${siteConfig.url}/logo.png`,
      },
    },
    description: post?.excerpt,
    mainEntityOfPage: {
      "@type": "WebPage",
      "@id": `${siteConfig.url}/blog/${post?.slug}`,
    },
  };

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(articleStructuredData),
        }}
      />
      {/* Blog post content */}
    </>
  );
}
```

---

## 6. Dynamic Sitemap

**File**: `src/app/sitemap.ts`

```typescript
import { MetadataRoute } from "next";
import { prisma } from "@/lib/prisma";
import { siteConfig } from "@/config/seo";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const baseUrl = siteConfig.url;

  // Static pages
  const staticPages: MetadataRoute.Sitemap = [
    {
      url: baseUrl,
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 1,
    },
    {
      url: `${baseUrl}/shop`,
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 0.9,
    },
    {
      url: `${baseUrl}/blog`,
      lastModified: new Date(),
      changeFrequency: "daily",
      priority: 0.8,
    },
    {
      url: `${baseUrl}/about`,
      lastModified: new Date(),
      changeFrequency: "monthly",
      priority: 0.5,
    },
  ];

  // Product pages
  const products = await prisma.product.findMany({
    where: { status: "PUBLISHED" },
    select: {
      slug: true,
      updatedAt: true,
    },
  });

  const productPages: MetadataRoute.Sitemap = products.map((product) => ({
    url: `${baseUrl}/product/${product.slug}`,
    lastModified: product.updatedAt,
    changeFrequency: "weekly" as const,
    priority: 0.8,
  }));

  // Category pages
  const categories = await prisma.category.findMany({
    where: { isActive: true },
    select: {
      slug: true,
      updatedAt: true,
    },
  });

  const categoryPages: MetadataRoute.Sitemap = categories.map((category) => ({
    url: `${baseUrl}/shop/${category.slug}`,
    lastModified: category.updatedAt,
    changeFrequency: "weekly" as const,
    priority: 0.7,
  }));

  // Blog posts
  const posts = await prisma.blogPost.findMany({
    where: { status: "PUBLISHED" },
    select: {
      slug: true,
      updatedAt: true,
    },
  });

  const blogPages: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `${baseUrl}/blog/${post.slug}`,
    lastModified: post.updatedAt,
    changeFrequency: "monthly" as const,
    priority: 0.6,
  }));

  return [...staticPages, ...productPages, ...categoryPages, ...blogPages];
}
```

---

## 7. Robots.txt

**File**: `src/app/robots.ts`

```typescript
import { MetadataRoute } from "next";
import { siteConfig } from "@/config/seo";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: [
          "/api/",
          "/admin/",
          "/dashboard/",
          "/checkout/",
          "/_next/",
        ],
      },
    ],
    sitemap: `${siteConfig.url}/sitemap.xml`,
  };
}
```

---

## 8. Organization Structured Data (Homepage)

**File**: `src/app/page.tsx`

```typescript
import { siteConfig } from "@/config/seo";

export default function HomePage() {
  const organizationStructuredData = {
    "@context": "https://schema.org",
    "@type": "Organization",
    name: siteConfig.name,
    url: siteConfig.url,
    logo: `${siteConfig.url}/logo.png`,
    description: siteConfig.description,
    sameAs: [siteConfig.links.twitter, siteConfig.links.instagram],
    contactPoint: {
      "@type": "ContactPoint",
      email: "support@yourmarketplace.com",
      contactType: "Customer Service",
    },
  };

  const websiteStructuredData = {
    "@context": "https://schema.org",
    "@type": "WebSite",
    name: siteConfig.name,
    url: siteConfig.url,
    potentialAction: {
      "@type": "SearchAction",
      target: {
        "@type": "EntryPoint",
        urlTemplate: `${siteConfig.url}/shop?q={search_term_string}`,
      },
      "query-input": "required name=search_term_string",
    },
  };

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(organizationStructuredData),
        }}
      />
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(websiteStructuredData),
        }}
      />
      {/* Homepage content */}
    </>
  );
}
```

---

## 9. SEO Utilities

**File**: `src/utils/seo.ts`

```typescript
/**
 * Generate canonical URL
 */
export function getCanonicalUrl(path: string): string {
  const baseUrl = process.env.NEXT_PUBLIC_SITE_URL || "https://yourmarketplace.com";
  return `${baseUrl}${path}`;
}

/**
 * Truncate description
 */
export function truncateDescription(text: string, maxLength: number = 155): string {
  if (text.length <= maxLength) return text;
  return text.substring(0, maxLength - 3) + "...";
}

/**
 * Generate keywords from text
 */
export function extractKeywords(text: string, count: number = 10): string[] {
  const words = text
    .toLowerCase()
    .replace(/[^\w\s]/g, "")
    .split(/\s+/)
    .filter((word) => word.length > 3);

  const frequency: Record<string, number> = {};
  words.forEach((word) => {
    frequency[word] = (frequency[word] || 0) + 1;
  });

  return Object.entries(frequency)
    .sort((a, b) => b[1] - a[1])
    .slice(0, count)
    .map(([word]) => word);
}

/**
 * Generate Open Graph image URL
 */
export function getOgImageUrl(
  title: string,
  description?: string
): string {
  const params = new URLSearchParams({
    title,
    ...(description && { description }),
  });
  return `/api/og?${params.toString()}`;
}
```

---

## 10. Dynamic OG Image Generation

**File**: `src/app/api/og/route.tsx`

```typescript
import { ImageResponse } from "next/og";
import { NextRequest } from "next/server";

export const runtime = "edge";

export async function GET(req: NextRequest) {
  const { searchParams } = req.nextUrl;
  const title = searchParams.get("title") || "Premium Digital Marketplace";
  const description = searchParams.get("description") || "";

  return new ImageResponse(
    (
      <div
        style={{
          height: "100%",
          width: "100%",
          display: "flex",
          flexDirection: "column",
          alignItems: "center",
          justifyContent: "center",
          backgroundColor: "#000",
          padding: "80px",
        }}
      >
        <div
          style={{
            fontSize: 60,
            fontWeight: "bold",
            color: "#fff",
            textAlign: "center",
            marginBottom: 20,
          }}
        >
          {title}
        </div>
        {description && (
          <div
            style={{
              fontSize: 30,
              color: "#888",
              textAlign: "center",
              maxWidth: "80%",
            }}
          >
            {description}
          </div>
        )}
      </div>
    ),
    {
      width: 1200,
      height: 630,
    }
  );
}
```

---

## 11. Performance Optimizations

### Image Optimization

```typescript
import Image from "next/image";

// Automatic optimization
<Image
  src={product.previewImage}
  alt={product.title}
  width={1200}
  height={800}
  priority // Above the fold
  quality={90}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

### Font Optimization

```typescript
import { Inter, Playfair_Display } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
  variable: "--font-inter",
});

const playfair = Playfair_Display({
  subsets: ["latin"],
  display: "swap",
  variable: "--font-playfair",
});
```

### Lazy Loading

```typescript
import dynamic from "next/dynamic";

const ProductGallery = dynamic(() => import("@/components/ProductGallery"), {
  loading: () => <ProductGallerySkeleton />,
  ssr: false,
});
```

---

## 12. Analytics & Search Console Setup

### Google Analytics

```typescript
// src/app/layout.tsx
<Script
  src={`https://www.googletagmanager.com/gtag/js?id=${process.env.NEXT_PUBLIC_GA_ID}`}
  strategy="afterInteractive"
/>
<Script id="google-analytics" strategy="afterInteractive">
  {`
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', '${process.env.NEXT_PUBLIC_GA_ID}');
  `}
</Script>
```

### Google Search Console Verification

```typescript
// src/app/layout.tsx
<meta
  name="google-site-verification"
  content="your-verification-code"
/>
```

---

## 13. Core Web Vitals Checklist

✅ **LCP (Largest Contentful Paint)** < 2.5s
- Optimize hero images
- Use priority loading
- Implement CDN

✅ **FID (First Input Delay)** < 100ms
- Minimize JavaScript
- Use code splitting
- Defer non-critical scripts

✅ **CLS (Cumulative Layout Shift)** < 0.1
- Set image dimensions
- Reserve space for ads
- Avoid dynamic content injection

---

## 14. SEO Checklist

✅ **Technical SEO**
- [ ] Dynamic sitemap.xml
- [ ] Robots.txt configured
- [ ] Canonical URLs set
- [ ] SSL/HTTPS enabled
- [ ] Mobile responsive
- [ ] Fast page load (<3s)

✅ **On-Page SEO**
- [ ] Unique title tags
- [ ] Meta descriptions
- [ ] H1-H6 hierarchy
- [ ] Alt text for images
- [ ] Internal linking
- [ ] Breadcrumbs

✅ **Structured Data**
- [ ] Product schema
- [ ] Article schema
- [ ] Organization schema
- [ ] Breadcrumb schema
- [ ] Review schema

✅ **Content SEO**
- [ ] Keyword research
- [ ] Quality content
- [ ] Regular blog posts
- [ ] User reviews
- [ ] FAQ section

---

## Summary

This SEO implementation provides:

✅ Dynamic metadata generation  
✅ Structured data (JSON-LD)  
✅ Auto-generated sitemaps  
✅ Open Graph optimization  
✅ Twitter Cards  
✅ Performance optimization  
✅ Core Web Vitals compliance  
✅ Analytics integration  
✅ Search Console ready  

Production-ready for maximum search visibility and discoverability.
