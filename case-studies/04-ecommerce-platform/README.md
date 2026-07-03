# 04 — E-Commerce Platform

> A multi-seller marketplace with cart management, inventory control, payment integration, and order fulfillment tracking.

---

## Overview

An e-commerce platform where multiple sellers list products, buyers browse and purchase, and the system handles the entire order lifecycle — from cart to payment to delivery. Inventory is decremented atomically at checkout to prevent overselling.

The core design challenge: **distributed transactions across cart, inventory, and payment**. When a customer checks out, the system must atomically reserve inventory, process payment, and create the order — with clean rollback if any step fails.

---

## Scope

| In Scope | Out of Scope |
|----------|-------------|
| Product catalog (multi-seller) | Recommendation engine |
| Shopping cart | Subscription / recurring orders |
| Inventory management | Warehouse management |
| Checkout and payment (Stripe) | Returns / refunds flow |
| Order state machine | Seller analytics dashboard |
| Order history | Customer reviews / ratings |
| Discount codes | Multi-currency |

---

## Key Design Challenges

**1. Inventory Consistency**
100 users add the last item to their cart. Only one can buy it. The system must prevent overselling without pessimistic locks that destroy throughput.

**2. Checkout Atomicity**
Checkout spans three operations: reserve inventory, charge payment, create order. If payment fails after inventory is reserved, the reservation must roll back. If the order fails after payment succeeds, a refund must be triggered.

**3. Cart Persistence**
Carts must survive page refreshes, device switches, and session expiry. Cart items reference live inventory — prices and availability may change between add-to-cart and checkout.

**4. Order State Machine**
An order moves through: pending → paid → processing → shipped → delivered (or cancelled/refunded). Each transition triggers side effects (email, inventory adjustment, seller notification).

---

## Technical Highlights

- Optimistic concurrency on inventory with `UPDATE ... WHERE quantity >= requested`
- Saga pattern for distributed checkout (inventory → payment → order)
- Compensation actions for rollback (release inventory, refund payment)
- Idempotency keys on payment API to prevent double charges
- Event-driven order state machine with audit log

---

## Status

`Planned` — Template structure defined, implementation pending.

---

[Back to Case Studies](../../README.md)
