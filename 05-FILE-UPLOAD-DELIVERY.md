# 📦 Product Upload & File Delivery System

## Overview

Comprehensive file upload, storage, and secure delivery system with AWS S3 (or compatible storage), watermarking, and signed URL generation.

---

## Architecture

```
Admin Upload
    ↓
File Processing
    ↓
Storage Service (Abstraction)
    ↓
┌──────────┬─────────────┬──────────────┐
│   AWS S3 │ Cloudinary  │  Other CDN   │
└──────────┴─────────────┴──────────────┘
    ↓
Secure Download (Signed URLs)
```

---

## Installation

```bash
# AWS SDK
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner

# File processing
npm install sharp          # Image processing
npm install pdf-lib        # PDF manipulation
npm install archiver       # ZIP creation

# Upload handling
npm install formidable     # Form parsing
```

---

## File Structure

```
src/
├── storage/
│   ├── index.ts           # Main storage service
│   ├── types.ts           # Type definitions
│   ├── s3.ts              # S3 implementation
│   ├── cloudinary.ts      # Cloudinary implementation
│   └── storageFactory.ts  # Storage factory
├── utils/
│   ├── imageProcessing.ts # Image utilities
│   ├── watermark.ts       # Watermarking
│   └── signedUrl.ts       # URL signing
└── app/
    └── api/
        ├── upload/route.ts
        └── download/
            └── [productId]/route.ts
```

---

## 1. Storage Type Definitions

**File**: `src/storage/types.ts`

```typescript
export enum StorageProvider {
  S3 = "S3",
  CLOUDINARY = "CLOUDINARY",
}

export interface StorageConfig {
  provider: StorageProvider;
  region?: string;
  bucket?: string;
  accessKeyId?: string;
  secretAccessKey?: string;
  cloudName?: string;
  apiKey?: string;
  apiSecret?: string;
}

export interface UploadParams {
  file: Buffer;
  filename: string;
  contentType: string;
  folder: string;
  metadata?: Record<string, string>;
  isPublic?: boolean;
}

export interface UploadResult {
  url: string;
  key: string;
  size: number;
  contentType: string;
}

export interface SignedUrlParams {
  key: string;
  expiresIn: number; // seconds
}

export interface IStorageProvider {
  upload(params: UploadParams): Promise<UploadResult>;
  delete(key: string): Promise<void>;
  getSignedUrl(params: SignedUrlParams): Promise<string>;
  getPublicUrl(key: string): string;
}
```

---

## 2. S3 Storage Implementation

**File**: `src/storage/s3.ts`

```typescript
import {
  S3Client,
  PutObjectCommand,
  DeleteObjectCommand,
  GetObjectCommand,
} from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import {
  IStorageProvider,
  UploadParams,
  UploadResult,
  SignedUrlParams,
} from "./types";

export class S3StorageProvider implements IStorageProvider {
  private client: S3Client;
  private bucket: string;
  private region: string;

  constructor(region: string, accessKeyId: string, secretAccessKey: string, bucket: string) {
    this.client = new S3Client({
      region,
      credentials: {
        accessKeyId,
        secretAccessKey,
      },
    });
    this.bucket = bucket;
    this.region = region;
  }

  async upload(params: UploadParams): Promise<UploadResult> {
    const key = `${params.folder}/${Date.now()}-${params.filename}`;

    const command = new PutObjectCommand({
      Bucket: this.bucket,
      Key: key,
      Body: params.file,
      ContentType: params.contentType,
      Metadata: params.metadata,
      ACL: params.isPublic ? "public-read" : "private",
    });

    await this.client.send(command);

    return {
      url: this.getPublicUrl(key),
      key,
      size: params.file.length,
      contentType: params.contentType,
    };
  }

  async delete(key: string): Promise<void> {
    const command = new DeleteObjectCommand({
      Bucket: this.bucket,
      Key: key,
    });

    await this.client.send(command);
  }

  async getSignedUrl(params: SignedUrlParams): Promise<string> {
    const command = new GetObjectCommand({
      Bucket: this.bucket,
      Key: params.key,
    });

    return await getSignedUrl(this.client, command, {
      expiresIn: params.expiresIn,
    });
  }

  getPublicUrl(key: string): string {
    return `https://${this.bucket}.s3.${this.region}.amazonaws.com/${key}`;
  }
}
```

---

## 3. Storage Factory

**File**: `src/storage/storageFactory.ts`

```typescript
import { StorageProvider, IStorageProvider } from "./types";
import { S3StorageProvider } from "./s3";

export class StorageFactory {
  static createProvider(provider: StorageProvider): IStorageProvider {
    switch (provider) {
      case StorageProvider.S3:
        return new S3StorageProvider(
          process.env.AWS_REGION!,
          process.env.AWS_ACCESS_KEY_ID!,
          process.env.AWS_SECRET_ACCESS_KEY!,
          process.env.AWS_S3_BUCKET!
        );

      default:
        throw new Error(`Unsupported storage provider: ${provider}`);
    }
  }
}
```

---

## 4. Storage Service

**File**: `src/storage/index.ts`

```typescript
import { StorageFactory } from "./storageFactory";
import { StorageProvider, UploadParams } from "./types";

export class StorageService {
  private static provider = StorageFactory.createProvider(StorageProvider.S3);

  static async uploadProductImage(
    file: Buffer,
    filename: string,
    productId: string
  ) {
    return await this.provider.upload({
      file,
      filename,
      contentType: "image/jpeg",
      folder: `products/${productId}/images`,
      metadata: {
        productId,
      },
      isPublic: true,
    });
  }

  static async uploadProductFile(
    file: Buffer,
    filename: string,
    productId: string,
    contentType: string
  ) {
    return await this.provider.upload({
      file,
      filename,
      contentType,
      folder: `products/${productId}/files`,
      metadata: {
        productId,
      },
      isPublic: false, // Private files require signed URLs
    });
  }

  static async deleteFile(key: string) {
    return await this.provider.delete(key);
  }

  static async generateDownloadUrl(key: string, expiresIn: number = 86400) {
    // 24 hours default
    return await this.provider.getSignedUrl({
      key,
      expiresIn,
    });
  }

  static getPublicUrl(key: string) {
    return this.provider.getPublicUrl(key);
  }
}
```

---

## 5. Image Processing Utilities

**File**: `src/utils/imageProcessing.ts`

```typescript
import sharp from "sharp";

export class ImageProcessor {
  /**
   * Create watermarked preview image
   */
  static async createWatermarkedPreview(
    imageBuffer: Buffer,
    watermarkPath: string
  ): Promise<Buffer> {
    const watermark = await sharp(watermarkPath)
      .resize(200) // Watermark size
      .png()
      .toBuffer();

    return await sharp(imageBuffer)
      .resize(1920, null, { withoutEnlargement: true }) // Max width 1920px
      .composite([
        {
          input: watermark,
          gravity: "center",
          blend: "over",
        },
      ])
      .jpeg({ quality: 70 }) // Reduced quality
      .toBuffer();
  }

  /**
   * Create thumbnail
   */
  static async createThumbnail(
    imageBuffer: Buffer,
    width: number = 400
  ): Promise<Buffer> {
    return await sharp(imageBuffer)
      .resize(width, null, { withoutEnlargement: true })
      .jpeg({ quality: 80 })
      .toBuffer();
  }

  /**
   * Create mobile-optimized version
   */
  static async createMobileVersion(imageBuffer: Buffer): Promise<Buffer> {
    return await sharp(imageBuffer)
      .resize(1080, null, { withoutEnlargement: true })
      .jpeg({ quality: 85 })
      .toBuffer();
  }

  /**
   * Get image metadata
   */
  static async getMetadata(imageBuffer: Buffer) {
    const metadata = await sharp(imageBuffer).metadata();
    return {
      width: metadata.width,
      height: metadata.height,
      format: metadata.format,
      size: imageBuffer.length,
      aspectRatio: metadata.width && metadata.height 
        ? (metadata.width / metadata.height).toFixed(2)
        : null,
    };
  }

  /**
   * Optimize image
   */
  static async optimizeImage(
    imageBuffer: Buffer,
    quality: number = 90
  ): Promise<Buffer> {
    return await sharp(imageBuffer)
      .jpeg({ quality, mozjpeg: true })
      .toBuffer();
  }
}
```

---

## 6. Upload API Route

**File**: `src/app/api/upload/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { requireAdmin } from "@/lib/auth-helpers";
import { StorageService } from "@/storage";
import { ImageProcessor } from "@/utils/imageProcessing";
import formidable from "formidable";
import fs from "fs/promises";

export const config = {
  api: {
    bodyParser: false,
  },
};

export async function POST(req: NextRequest) {
  try {
    // Check admin permissions
    await requireAdmin();

    const formData = await req.formData();
    const file = formData.get("file") as File;
    const productId = formData.get("productId") as string;
    const type = formData.get("type") as string; // 'preview' | 'full' | 'mobile'

    if (!file || !productId) {
      return NextResponse.json(
        { error: "Missing required fields" },
        { status: 400 }
      );
    }

    // Convert to buffer
    const arrayBuffer = await file.arrayBuffer();
    const buffer = Buffer.from(arrayBuffer);

    let processedBuffer = buffer;
    let uploadResult;

    // Process based on type
    if (type === "preview") {
      // Create watermarked preview
      processedBuffer = await ImageProcessor.createWatermarkedPreview(
        buffer,
        "./public/images/watermark.png"
      );

      uploadResult = await StorageService.uploadProductImage(
        processedBuffer,
        `preview-${file.name}`,
        productId
      );
    } else if (type === "mobile") {
      // Create mobile version
      processedBuffer = await ImageProcessor.createMobileVersion(buffer);

      uploadResult = await StorageService.uploadProductImage(
        processedBuffer,
        `mobile-${file.name}`,
        productId
      );
    } else if (type === "full") {
      // Upload full quality (private)
      processedBuffer = await ImageProcessor.optimizeImage(buffer);

      uploadResult = await StorageService.uploadProductFile(
        processedBuffer,
        file.name,
        productId,
        file.type
      );
    } else {
      // General file upload
      uploadResult = await StorageService.uploadProductFile(
        buffer,
        file.name,
        productId,
        file.type
      );
    }

    // Get image metadata
    const metadata = await ImageProcessor.getMetadata(processedBuffer);

    return NextResponse.json({
      success: true,
      file: {
        ...uploadResult,
        ...metadata,
      },
    });
  } catch (error) {
    console.error("Upload error:", error);
    return NextResponse.json(
      { error: "Upload failed" },
      { status: 500 }
    );
  }
}
```

---

## 7. Download API Route (Secure)

**File**: `src/app/api/download/[productId]/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { getCurrentUser } from "@/lib/auth-helpers";
import { prisma } from "@/lib/prisma";
import { StorageService } from "@/storage";

export async function GET(
  req: NextRequest,
  { params }: { params: { productId: string } }
) {
  try {
    const user = await getCurrentUser();
    if (!user) {
      return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    }

    const { productId } = params;

    // Check if user has purchased this product
    const purchase = await prisma.order.findFirst({
      where: {
        userId: user.id,
        status: "COMPLETED",
        orderItems: {
          some: {
            productId,
          },
        },
      },
    });

    if (!purchase) {
      return NextResponse.json(
        { error: "Product not purchased" },
        { status: 403 }
      );
    }

    // Get or create download record
    let download = await prisma.download.findFirst({
      where: {
        userId: user.id,
        productId,
        status: "AVAILABLE",
      },
      include: {
        product: {
          include: {
            files: true,
          },
        },
      },
    });

    // Check if download expired
    if (download && download.expiresAt < new Date()) {
      // Generate new signed URL
      download = await prisma.download.update({
        where: { id: download.id },
        data: {
          expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),
        },
        include: {
          product: {
            include: {
              files: true,
            },
          },
        },
      });
    }

    if (!download) {
      // Create new download record
      download = await prisma.download.create({
        data: {
          userId: user.id,
          productId,
          expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000),
          status: "AVAILABLE",
          downloadUrl: "", // Will be generated below
        },
        include: {
          product: {
            include: {
              files: true,
            },
          },
        },
      });
    }

    // Generate signed URLs for all files
    const files = await Promise.all(
      download.product.files.map(async (file) => {
        const signedUrl = await StorageService.generateDownloadUrl(
          file.fileUrl,
          86400 // 24 hours
        );

        return {
          id: file.id,
          fileName: file.fileName,
          fileType: file.fileType,
          fileSize: file.fileSize,
          resolution: file.resolution,
          label: file.label,
          downloadUrl: signedUrl,
        };
      })
    );

    // Track download
    await prisma.download.update({
      where: { id: download.id },
      data: {
        downloadCount: { increment: 1 },
        lastDownloadAt: new Date(),
        ipAddress: req.headers.get("x-forwarded-for") || "unknown",
        userAgent: req.headers.get("user-agent") || "unknown",
      },
    });

    // Update product download count
    await prisma.product.update({
      where: { id: productId },
      data: {
        downloadCount: { increment: 1 },
      },
    });

    return NextResponse.json({
      success: true,
      product: {
        id: download.product.id,
        title: download.product.title,
        type: download.product.type,
      },
      files,
      expiresAt: download.expiresAt,
    });
  } catch (error) {
    console.error("Download error:", error);
    return NextResponse.json(
      { error: "Download failed" },
      { status: 500 }
    );
  }
}
```

---

## 8. Product Creation Service

**File**: `src/services/product.service.ts`

```typescript
import { prisma } from "@/lib/prisma";
import { StorageService } from "@/storage";
import { ImageProcessor } from "@/utils/imageProcessing";
import { ProductType } from "@prisma/client";

export class ProductService {
  /**
   * Create product with file uploads
   */
  static async createProduct(data: {
    title: string;
    description: string;
    price: number;
    categoryId: string;
    type: ProductType;
    files: {
      previewImage: Buffer;
      fullImage: Buffer;
      mobileImage?: Buffer;
      additionalFiles?: Array<{
        file: Buffer;
        fileName: string;
        fileType: string;
        label: string;
      }>;
    };
    prompt?: string;
    promptPreview?: string;
  }) {
    try {
      // Create product first
      const product = await prisma.product.create({
        data: {
          title: data.title,
          slug: this.generateSlug(data.title),
          description: data.description,
          price: data.price,
          categoryId: data.categoryId,
          type: data.type,
          status: "DRAFT",
          prompt: data.prompt,
          promptPreview: data.promptPreview,
          previewImage: "", // Will update after upload
          fullImage: "",
        },
      });

      // Upload preview image (watermarked)
      const watermarkedPreview = await ImageProcessor.createWatermarkedPreview(
        data.files.previewImage,
        "./public/images/watermark.png"
      );

      const previewUpload = await StorageService.uploadProductImage(
        watermarkedPreview,
        "preview.jpg",
        product.id
      );

      // Upload full image (private)
      const fullUpload = await StorageService.uploadProductFile(
        data.files.fullImage,
        "full.jpg",
        product.id,
        "image/jpeg"
      );

      // Get image metadata
      const metadata = await ImageProcessor.getMetadata(data.files.fullImage);

      // Upload mobile version if provided
      let mobileUpload;
      if (data.files.mobileImage) {
        mobileUpload = await StorageService.uploadProductFile(
          data.files.mobileImage,
          "mobile.jpg",
          product.id,
          "image/jpeg"
        );
      }

      // Update product with file URLs
      await prisma.product.update({
        where: { id: product.id },
        data: {
          previewImage: previewUpload.url,
          fullImage: fullUpload.key, // Store key for signed URLs
          fullImageMobile: mobileUpload?.key,
          resolution: `${metadata.width}x${metadata.height}`,
          fileSize: this.formatFileSize(metadata.size),
          fileFormat: metadata.format?.toUpperCase(),
          aspectRatio: metadata.aspectRatio || undefined,
        },
      });

      // Upload additional files
      if (data.files.additionalFiles) {
        for (const file of data.files.additionalFiles) {
          const upload = await StorageService.uploadProductFile(
            file.file,
            file.fileName,
            product.id,
            file.fileType
          );

          await prisma.productFile.create({
            data: {
              productId: product.id,
              fileName: file.fileName,
              fileUrl: upload.key,
              fileType: file.fileType,
              fileSize: this.formatFileSize(upload.size),
              label: file.label,
            },
          });
        }
      }

      return product;
    } catch (error) {
      console.error("Product creation error:", error);
      throw error;
    }
  }

  /**
   * Generate URL-friendly slug
   */
  private static generateSlug(title: string): string {
    return title
      .toLowerCase()
      .replace(/[^a-z0-9]+/g, "-")
      .replace(/^-+|-+$/g, "");
  }

  /**
   * Format file size
   */
  private static formatFileSize(bytes: number): string {
    if (bytes < 1024) return bytes + " B";
    if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(2) + " KB";
    return (bytes / (1024 * 1024)).toFixed(2) + " MB";
  }
}
```

---

## 9. Environment Variables

```bash
# AWS S3
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=your-bucket-name

# Cloudinary (Alternative)
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

---

## 10. Admin Upload Interface

**File**: `src/components/admin/FileUploader.tsx`

```typescript
"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";

export function FileUploader({ productId, onSuccess }) {
  const [uploading, setUploading] = useState(false);
  const [progress, setProgress] = useState(0);

  const handleUpload = async (
    file: File,
    type: "preview" | "full" | "mobile"
  ) => {
    setUploading(true);

    const formData = new FormData();
    formData.append("file", file);
    formData.append("productId", productId);
    formData.append("type", type);

    try {
      const response = await fetch("/api/upload", {
        method: "POST",
        body: formData,
      });

      const data = await response.json();

      if (data.success) {
        onSuccess(data.file);
      }
    } catch (error) {
      console.error("Upload error:", error);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div className="space-y-4">
      <div>
        <label>Preview Image (Watermarked)</label>
        <input
          type="file"
          accept="image/*"
          onChange={(e) =>
            e.target.files?.[0] && handleUpload(e.target.files[0], "preview")
          }
        />
      </div>

      <div>
        <label>Full Quality Image</label>
        <input
          type="file"
          accept="image/*"
          onChange={(e) =>
            e.target.files?.[0] && handleUpload(e.target.files[0], "full")
          }
        />
      </div>

      <div>
        <label>Mobile Version</label>
        <input
          type="file"
          accept="image/*"
          onChange={(e) =>
            e.target.files?.[0] && handleUpload(e.target.files[0], "mobile")
          }
        />
      </div>

      {uploading && <p>Uploading... {progress}%</p>}
    </div>
  );
}
```

---

## Summary

This file system provides:

✅ S3 storage with abstraction layer  
✅ Automatic image processing  
✅ Watermarking for previews  
✅ Mobile optimization  
✅ Secure downloads with signed URLs  
✅ Download tracking  
✅ Purchase verification  
✅ Multi-file support  
✅ Admin upload interface  
✅ Easy to swap storage providers  

Production-ready with security and scalability built-in.
