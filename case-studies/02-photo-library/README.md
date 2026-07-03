# 02 — Photo Library

> A cloud photo storage and management system that handles upload, processing, organization, and delivery at scale.

---

## Overview

A photo library service where users upload, organize, search, and share photos. The system processes uploads asynchronously — generating thumbnails, extracting EXIF metadata, and storing optimized variants for different devices.

The core design challenge: **file processing pipeline**. A single photo upload triggers multiple downstream operations (resize, compress, extract metadata, index for search), all of which must complete reliably without blocking the user.

---

## Scope

| In Scope | Out of Scope |
|----------|-------------|
| Photo upload and storage | Video support |
| Thumbnail generation (multiple sizes) | AI-based auto-tagging |
| EXIF metadata extraction | Social features |
| Album organization | Collaborative editing |
| Share links with expiration | Print ordering |
| Search by date, album, metadata | Offline sync |
| Storage tiering (hot / cold) | End-to-end encryption |

---

## Key Design Challenges

**1. Upload Pipeline**
Large files (10–50 MB RAW photos) must upload reliably over unstable connections. Resumable uploads, chunked transfer, and server-side assembly.

**2. Async Processing**
Thumbnail generation, format conversion, and metadata extraction happen after upload. The pipeline must be fault-tolerant — a failed resize should not lose the original.

**3. Storage Cost Optimization**
Frequently accessed photos on fast storage. Photos not viewed in 6+ months moved to cheaper archive storage. Transparent retrieval regardless of tier.

**4. CDN and Delivery**
Serve the right image size for the requesting device. Responsive image URLs that return optimized variants based on requested dimensions.

---

## Technical Highlights

- Resumable uploads with pre-signed URLs to object storage
- Message queue-driven processing pipeline (upload → resize → metadata → index)
- Dead letter queue for failed processing jobs
- Storage lifecycle policies for automatic tiering
- CDN with on-the-fly image transformation

---

## Status

`Planned` — Template structure defined, implementation pending.

---

[Back to Case Studies](../../README.md)
