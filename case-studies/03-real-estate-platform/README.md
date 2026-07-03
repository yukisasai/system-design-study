# 03 — Real Estate Platform

> A property listing marketplace with geospatial search, listing lifecycle management, and lead generation.

---

## Overview

A platform connecting property owners, real estate agents, and buyers/renters. Agents publish listings with photos, floor plans, and location data. Buyers search by area, price, and amenities. The system manages the full listing lifecycle — from draft to published to under contract to sold.

The core design challenge: **geospatial search at scale**. Users draw a region on a map or search by station/neighborhood, and expect sub-second results across millions of listings with filters for price, size, type, and availability.

---

## Scope

| In Scope | Out of Scope |
|----------|-------------|
| Property listing CRUD | Mortgage calculator |
| Geospatial search (map-based) | Virtual tours |
| Filter by price, size, type, amenities | In-app messaging |
| Listing lifecycle (draft → published → sold) | Contract management |
| Lead capture (inquiry forms) | Payment processing |
| Saved searches with alerts | Agent CRM |
| SEO-optimized listing pages | Property valuation |

---

## Key Design Challenges

**1. Geospatial Queries**
"Show me all 2LDK apartments under 15M yen within a 10-minute walk from Shibuya Station." This requires spatial indexing, distance calculations, and compound filtering — all within 200ms.

**2. Listing Lifecycle**
A listing moves through states: draft → review → published → under contract → sold/rented. State transitions have business rules (only agents can publish, sold listings remain visible for 30 days).

**3. Search Relevance**
Beyond geospatial filtering, results must be ranked. Freshly listed properties, price-reduced properties, and exact amenity matches should rank higher.

**4. High-Read, Low-Write Workload**
Millions of search queries per day, but listings change infrequently. The architecture must optimize heavily for read performance.

---

## Technical Highlights

- PostGIS for geospatial indexing and distance queries
- Materialized views for pre-computed search results
- State machine pattern for listing lifecycle with audit trail
- Full-text search with weighted ranking (title > description > amenities)
- Read replicas dedicated to search queries

---

## Status

`Planned` — Template structure defined, implementation pending.

---

[Back to Case Studies](../../README.md)
