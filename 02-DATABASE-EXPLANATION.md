# 🗄️ Database Architecture - Comprehensive Explanation

## Overview

The database is designed for a premium digital marketplace with scalability, data integrity, and future expansion in mind. Built on PostgreSQL with Prisma ORM for type-safe queries.

---

## 📊 Core Models Explanation

### 1. **User Model**

**Purpose**: Central authentication and profile management

**Key Features**:
- NextAuth compatible (supports OAuth + email/password)
- Role-based access control (USER, ADMIN, SUPER_ADMIN)
- Profile fields for personalization
- Preferences for newsletter, currency, language
- Audit fields (createdAt, lastLoginAt)

**Relations**:
- One-to-many: Orders, Reviews, Downloads, Cart items
- Many-to-many: Accounts (OAuth), Sessions (NextAuth)

**Indexes**: Email (unique), Role for filtering admin users

---

### 2. **Product Model**

**Purpose**: Core product catalog with extensive metadata

**Key Features**:

**Type System** (Extensible via Enum):
- `IMAGE` - Single wallpaper
- `IMAGE_BUNDLE` - Image + AI prompt
- `PDF` - Documents
- `ZIP` - Multiple files
- `VIDEO` - Video content
- `COURSE` - Educational content
- `WEBSITE_TEMPLATE` - Complete site templates
- `BLUEPRINT` - Design blueprints

**Status Management**:
- `DRAFT` - Not visible publicly
- `PUBLISHED` - Live on site
- `ARCHIVED` - Hidden but preserved
- `OUT_OF_STOCK` - Temporarily unavailable

**File Structure**:
- `previewImage` - Watermarked, reduced quality for preview
- `previewImageMobile` - Mobile-optimized preview
- `fullImage` - High-quality download (post-purchase)
- `fullImageMobile` - Full mobile version
- `ProductFile[]` - Additional files (for bundles)

**AI-Specific Fields**:
- `prompt` - Full AI generation prompt (hidden until purchase)
- `promptPreview` - Partial prompt shown on product page
- `modelUsed` - AI model identifier (e.g., "DALL-E 3", "Midjourney v6")

**Technical Metadata**:
- Resolution, file size, format, aspect ratio, color space
- Essential for photographers/designers

**SEO Optimization**:
- Meta title, description, keywords array
- Slug-based URLs
- Structured data ready

**Analytics**:
- View count, download count, purchase count
- Average rating (denormalized for performance)
- Review count (cached)

**Display Flags**:
- `isFeatured` - Homepage hero
- `isNew` - "New" badge
- `isBestseller` - Based on sales threshold

**Why This Design**:
- Single table for all product types (polymorphic)
- Easy to add new types without schema changes
- Rich metadata without bloat
- Optimized for search and filtering

---

### 3. **ProductFile Model**

**Purpose**: Support multiple files per product (bundles)

**Use Cases**:
- Desktop + Mobile versions
- Source files (PSD, AI)
- Multiple resolutions
- Bonus content

**Key Fields**:
- `label` - "Desktop 4K", "Mobile", "Source File"
- `order` - Display sequence
- `fileType` - MIME type
- Cascade delete when product deleted

---

### 4. **Category Model**

**Purpose**: Hierarchical product organization

**Key Features**:

**Self-Referential Hierarchy**:
```
Digital Art
  ├── Wallpapers
  │   ├── Nature
  │   └── Abstract
  └── UI Kits
```

**Parent-Child Relations**:
- `parentId` - References self for hierarchy
- `children[]` - Child categories
- Unlimited depth (though 2-3 levels recommended)

**SEO per Category**:
- Meta title/description
- Custom slug
- Featured categories

**Display Control**:
- `order` - Manual sorting
- `isActive` - Visibility toggle
- `isFeatured` - Homepage display

---

### 5. **Cart & Wishlist Models**

**Purpose**: Persistent shopping experience

**CartItem**:
- User-specific cart
- Quantity support (for future multi-license)
- Composite unique index (userId + productId)
- Auto-cleanup on product deletion

**WishlistItem**:
- Save for later functionality
- Simple many-to-many
- No quantity needed

**Why Separate Tables**:
- Wishlist often needs different retention policies
- Cart has quantity, wishlist doesn't
- Cleaner queries

---

### 6. **Order Model**

**Purpose**: Transaction records and fulfillment

**Key Features**:

**Unique Order Number**:
- Human-readable (e.g., "ORD-2024-001234")
- Separate from UUID for customer communication

**Financial Fields**:
- `subtotal` - Before tax/discount
- `tax` - Calculated tax amount
- `discount` - Applied discounts
- `total` - Final amount
- Decimal(10,2) for currency precision

**Dual Status System**:
```
orderStatus: Overall order lifecycle
  PENDING → PROCESSING → COMPLETED
  
paymentStatus: Payment-specific state
  PENDING → PROCESSING → SUCCEEDED
```

**Customer Snapshot**:
- Email, name, address captured at order time
- Preserves data if user changes profile
- Required for refunds/support

**Audit Trail**:
- IP address, user agent
- Multiple timestamps (created, paid, completed)
- Essential for fraud detection

---

### 7. **OrderItem Model**

**Purpose**: Line items in orders

**Product Snapshot**:
- Stores product title, type, price **at time of purchase**
- Critical: Product may change price or be deleted
- Preserves historical data for accounting

**Relations**:
- Belongs to Order (cascade delete)
- References Product (no cascade - preserve if product deleted)

---

### 8. **Payment Model**

**Purpose**: Payment abstraction layer

**Provider Agnostic**:
```typescript
enum PaymentProvider {
  RAZORPAY   // Indian market
  STRIPE     // International
  MANUAL     // Admin adjustments
}
```

**Provider-Specific IDs**:
- `providerOrderId` - Razorpay order_id / Stripe PaymentIntent
- `providerPaymentId` - Transaction ID from provider
- `providerSignature` - HMAC signature for verification

**Payment Method Details**:
- `paymentMethod` - card, upi, netbanking, wallet
- `last4` - Last 4 digits (for display)
- `brand` - Visa, Mastercard, etc.

**Refund Tracking**:
- Partial refund support
- Refund reason logging
- Timestamp tracking

**Why Separate from Order**:
- One order can have multiple payment attempts
- Cleaner payment provider abstraction
- Easier to audit payment flow

---

### 9. **Download Model**

**Purpose**: Secure file delivery and access control

**Security Features**:

**Signed URLs**:
```
downloadUrl: "https://s3.../file.jpg?signature=xyz&expires=123"
```
- Time-limited access
- Unique per download request
- Prevents sharing

**Expiration Management**:
- `expiresAt` - URL validity period (e.g., 24 hours)
- `status` - AVAILABLE, EXPIRED, REVOKED
- Revoke access if refund issued

**Download Tracking**:
- `downloadCount` - Usage analytics
- `lastDownloadAt` - User activity
- IP/user agent for fraud detection

**Lifetime Access**:
- New signed URL generated on each request
- User can download indefinitely
- Control maintained server-side

---

### 10. **Review Model**

**Purpose**: Social proof and product feedback

**Key Features**:

**Three-State Approval**:
```
PENDING   → Awaiting moderation
APPROVED  → Published on site
REJECTED  → Not published
FLAGGED   → Reported by users
```

**Verified Purchase**:
- `isVerified` - Badge for actual buyers
- Cross-reference with Order
- Higher trust rating

**Admin Moderation**:
- `moderatedBy` - Admin user ID
- `moderatedAt` - Timestamp
- `moderationNote` - Internal notes

**Helpful Voting**:
- Community-driven sorting
- "Was this helpful?" feature
- Denormalized counts for performance

**Composite Unique**:
- One review per user per product
- Prevents spam
- User can edit their review

---

### 11. **BlogPost Model**

**Purpose**: SEO-optimized content marketing

**Status Workflow**:
```
DRAFT → SCHEDULED → PUBLISHED → ARCHIVED
```

**Author System**:
- `authorId` - References user (admin)
- `authorName` - Cached for performance
- `authorImage` - Profile picture
- Denormalized to avoid joins on every blog list

**SEO Optimization**:
- Meta fields
- Keywords array
- Slug-based URLs
- `readTime` calculated from word count

**Publishing Control**:
- `publishedAt` - Manual publish
- `scheduledFor` - Auto-publish at future date
- `isFeatured` - Homepage/sidebar highlight

**Relations**:
- Many-to-many with Tags (via BlogPostTag)
- Belongs to Category
- Rich filtering options

---

## 🔗 Relationship Patterns Explained

### 1. **One-to-Many (User → Orders)**

```prisma
model User {
  orders Order[]
}

model Order {
  userId String
  user   User @relation(fields: [userId], references: [id])
}
```

**Rationale**: A user has many orders, but each order belongs to one user.

---

### 2. **Many-to-Many (Products ↔ Tags)**

```prisma
model Product {
  tags ProductTag[]
}

model Tag {
  products ProductTag[]
}

model ProductTag {
  productId String
  tagId     String
  product   Product @relation(...)
  tag       Tag @relation(...)
  
  @@id([productId, tagId])
}
```

**Rationale**: 
- Explicit join table for flexibility
- Can add metadata later (e.g., tag weight)
- Better control than implicit many-to-many

---

### 3. **Self-Referential (Category Hierarchy)**

```prisma
model Category {
  parentId String?
  parent   Category? @relation("CategoryHierarchy", fields: [parentId], references: [id])
  children Category[] @relation("CategoryHierarchy")
}
```

**Rationale**:
- Unlimited depth hierarchy
- Named relation prevents ambiguity
- Nullable parentId for root categories

---

### 4. **Polymorphic Pattern (Product Types)**

Instead of separate tables per type:
```
❌ ImageProduct, PDFProduct, VideoProduct

✅ Product with type enum
```

**Advantages**:
- Single API endpoint
- Unified search
- Easy type conversion
- Consistent UI

**Trade-offs**:
- Some fields unused per type
- Acceptable with proper validation

---

## 🚀 Performance Optimizations

### 1. **Strategic Indexes**

```prisma
@@index([userId])        // Fast user lookups
@@index([status])        // Status filtering
@@index([createdAt])     // Time-based queries
@@index([slug])          // URL lookups
@@index([email])         // Auth queries
```

**Compound Indexes** (Future):
```prisma
@@index([categoryId, status, createdAt])
```
For queries like "published products in category X, sorted by date"

---

### 2. **Denormalized Fields**

**averageRating in Product**:
- Recalculated on each review
- Avoids aggregate query on every product list
- Trade-off: Slight data duplication for major speed gain

**authorName in BlogPost**:
- Cached from User table
- Avoids join on blog index pages
- Acceptable staleness (author rarely changes name)

---

### 3. **Cascade Deletes**

```prisma
product Product @relation(..., onDelete: Cascade)
```

**When Used**:
- CartItems when Product deleted
- OrderItems when Order deleted
- ProductFiles when Product deleted

**When Avoided**:
- OrderItems preserve product reference (no cascade)
- Reviews keep product ID even if product deleted
- Historical data integrity

---

## 🔒 Data Integrity

### 1. **Unique Constraints**

```prisma
email    String @unique
slug     String @unique
orderNumber String @unique

@@unique([userId, productId]) // Composite
```

**Purpose**:
- Prevent duplicates
- Enforce business rules
- Database-level validation

---

### 2. **Non-Null Fields**

```prisma
price    Decimal        // Required
title    String         // Required
status   ProductStatus  // Required with default
```

**Philosophy**:
- Required fields have no `?`
- Optional fields marked with `?`
- Defaults where sensible

---

### 3. **Enums for Type Safety**

```prisma
enum OrderStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
  REFUNDED
  CANCELLED
}
```

**Benefits**:
- TypeScript type generation
- Database constraint
- Prevents typos
- Self-documenting

---

## 📈 Scalability Considerations

### 1. **Future Extensions**

**License Model** (Commented in schema):
- Software license keys
- Usage tracking
- Expiration management
- Ready to activate when needed

**Coupon Model**:
- Discount codes
- Usage limits
- Validity periods
- Already defined, easy to integrate

---

### 2. **Soft Deletes** (Optional)

Current: Hard deletes via CASCADE
Future: Add `deletedAt DateTime?` for archival

**Trade-offs**:
- Pro: Data recovery
- Con: Query complexity (always filter deletedAt IS NULL)

---

### 3. **Partitioning Strategy** (Large Scale)

For millions of records:

**Orders Table**:
- Partition by createdAt (monthly/yearly)
- Archive old orders to separate tables

**ProductViews**:
- Time-series data
- Aggregate to daily summaries
- Purge raw data after 90 days

---

## 🔍 Query Patterns

### 1. **Product Listing**

```typescript
const products = await prisma.product.findMany({
  where: {
    status: 'PUBLISHED',
    categoryId: 'xyz',
  },
  include: {
    category: true,
    tags: { include: { tag: true } },
  },
  orderBy: { purchaseCount: 'desc' },
  take: 20,
  skip: page * 20,
});
```

**Optimized by**:
- Index on [status, categoryId]
- Denormalized purchaseCount

---

### 2. **User Dashboard**

```typescript
const userDashboard = await prisma.user.findUnique({
  where: { id: userId },
  include: {
    orders: {
      where: { status: 'COMPLETED' },
      include: { orderItems: { include: { product: true } } },
    },
    downloads: {
      where: { status: 'AVAILABLE' },
      include: { product: true },
    },
  },
});
```

**Efficient**:
- Single query with nested includes
- Filtered at database level

---

### 3. **Admin Analytics**

```typescript
const stats = await prisma.$transaction([
  prisma.order.aggregate({
    where: { status: 'COMPLETED' },
    _sum: { total: true },
    _count: true,
  }),
  prisma.product.count(),
  prisma.user.count(),
]);
```

**Transaction** ensures consistency across stats

---

## 🎯 Business Logic in Database

### 1. **Order Number Generation**

```typescript
async function generateOrderNumber() {
  const year = new Date().getFullYear();
  const count = await prisma.order.count({
    where: {
      orderNumber: { startsWith: `ORD-${year}` },
    },
  });
  return `ORD-${year}-${String(count + 1).padStart(6, '0')}`;
}
```

---

### 2. **Rating Recalculation**

```typescript
async function updateProductRating(productId: string) {
  const reviews = await prisma.review.findMany({
    where: { productId, status: 'APPROVED' },
  });
  
  const average = reviews.reduce((sum, r) => sum + r.rating, 0) / reviews.length;
  
  await prisma.product.update({
    where: { id: productId },
    data: {
      averageRating: average,
      reviewCount: reviews.length,
    },
  });
}
```

Triggered on review create/update/delete

---

### 3. **Download URL Generation**

```typescript
async function createDownload(userId: string, productId: string) {
  const signedUrl = await generateSignedUrl(productId); // 24hr expiry
  
  return prisma.download.create({
    data: {
      userId,
      productId,
      downloadUrl: signedUrl,
      expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),
      status: 'AVAILABLE',
    },
  });
}
```

---

## 🧪 Migration Strategy

### Development
```bash
npx prisma migrate dev --name add_license_model
```

### Production
```bash
# 1. Generate SQL
npx prisma migrate deploy

# 2. Review migration
cat prisma/migrations/XXX_add_license_model/migration.sql

# 3. Apply
npm run migrate:prod
```

---

## 📊 Database Sizing Estimates

**Small Scale** (1K users, 10K products):
- Storage: ~500 MB
- Indexes: ~100 MB
- Total: < 1 GB

**Medium Scale** (100K users, 1M products):
- Storage: ~50 GB
- Indexes: ~10 GB
- Total: ~60 GB

**Large Scale** (1M users, 10M products):
- Storage: ~500 GB
- Indexes: ~100 GB
- Total: ~600 GB
- Consider: Read replicas, connection pooling

---

## 🔐 Security Notes

1. **Never Store**:
   - Full credit card numbers
   - Plain-text passwords
   - Unencrypted sensitive data

2. **Always Hash**:
   - User passwords (bcrypt, 10+ rounds)
   - API keys in settings

3. **Validate**:
   - All inputs server-side
   - Enum constraints at DB level
   - Check constraints for ranges

4. **Audit**:
   - Log all admin actions
   - Track payment failures
   - Monitor download patterns

---

## 🎓 Summary

This database design prioritizes:

1. **Flexibility** - Easy to extend with new product types
2. **Performance** - Strategic indexes and denormalization
3. **Integrity** - Strong relationships and constraints
4. **Scalability** - Modular design for future growth
5. **Security** - Proper data handling and access control

The schema supports the entire marketplace lifecycle from browsing to purchasing to delivery, with comprehensive analytics and future-proofing built in.
