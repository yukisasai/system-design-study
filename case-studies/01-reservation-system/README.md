# 01 — Reservation System

> A multi-tenant booking platform that handles concurrent reservations without double-booking.

---

## Overview

A SaaS reservation system for restaurants, salons, clinics, and co-working spaces. Business owners manage availability, customers book time slots, and the system guarantees no double-booking — even under concurrent access.

The core design challenge: **concurrency control**. When two users try to book the same slot at the same time, exactly one must succeed and the other must fail gracefully.

---

## Scope

| In Scope | Out of Scope |
|----------|-------------|
| Time slot management | Payment processing |
| Concurrent booking prevention | CRM features |
| Multi-tenant architecture | Marketing / notifications |
| Calendar sync (iCal export) | Multi-language support |
| Admin dashboard | Mobile app |
| Cancellation / rescheduling | Waitlist management |

---

## Key Design Challenges

**1. Double-Booking Prevention**
Multiple users viewing the same available slot. Both click "Book" within milliseconds. The system must guarantee only one reservation succeeds.

**2. Multi-Tenant Isolation**
Each business has its own availability, settings, and customer data. Queries must never leak data across tenants.

**3. Time Zone Handling**
Businesses operate in local time. Customers may be in different time zones. All times stored in UTC, displayed in local time.

**4. Availability Modeling**
Recurring schedules (every Monday 9:00–17:00) with exceptions (closed on holidays). The model must support both regular patterns and one-off overrides.

---

## Technical Highlights

- Optimistic locking with version columns for concurrent booking
- PostgreSQL `EXCLUDE` constraints for range-based overlap prevention
- Tenant-scoped queries with row-level security
- UTC storage with client-side time zone conversion
- Idempotent booking API to handle retry safety

---

## Status

`Planned` — Template structure defined, implementation pending.

---

[Back to Case Studies](../../README.md)
