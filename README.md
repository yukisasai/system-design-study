# System Design Study

Real-world system design case studies.
Each case study covers end-to-end architecture — from business requirements to deployment and monitoring.

---

## About

This repository documents how I approach system design.
Every case study follows a consistent structure: understand the business problem, define requirements, design the data model, build the API, plan for scale, and ship.

Not theoretical exercises. Each system is designed as if it were going to production.

**Approach**

- Start from business goals, not technology
- Define functional and non-functional requirements before writing a single diagram
- Design the data model first — everything else follows
- Make trade-offs explicit and document why
- Plan for the system at 10x and 100x current scale

**Tools**

All documentation is Markdown. All diagrams are [Mermaid](https://mermaid.js.org/) — version-controlled, diffable, no external tools required.

---

## Case Studies

| #  | System | Domain | Status |
|----|--------|--------|--------|
| 01 | [Reservation System](./case-studies/01-reservation-system/) | SaaS / Booking | Planned |
| 02 | [Photo Library](./case-studies/02-photo-library/) | Media / Storage | Planned |
| 03 | [Real Estate Platform](./case-studies/03-real-estate-platform/) | Marketplace | Planned |
| 04 | [E-Commerce Platform](./case-studies/04-ecommerce-platform/) | Retail / Payments | Planned |
| 05 | [AI Chat System](./case-studies/05-ai-chat-system/) | AI / Real-time | Planned |

---

## Roadmap

**Phase 1** — Foundation (Case Studies 01–05)

- Reservation System — concurrency control, double-booking prevention, calendar sync
- Photo Library — file upload pipeline, CDN, image processing, storage tiering
- Real Estate Platform — search, geospatial queries, listing lifecycle
- E-Commerce Platform — cart, inventory, payment integration, order state machine
- AI Chat System — streaming responses, conversation memory, token management

**Phase 2** — Advanced Patterns

- Notification System — multi-channel delivery, retry, rate limiting
- URL Shortener — high-throughput writes, analytics, redirect latency
- Video Streaming Platform — transcoding pipeline, adaptive bitrate, CDN
- Payment Gateway — idempotency, reconciliation, PCI compliance
- Social Feed — fan-out, ranking, real-time updates

**Phase 3** — Infrastructure

- Rate Limiter — token bucket, sliding window, distributed coordination
- Job Queue — at-least-once delivery, dead letter queues, backpressure
- Search Engine — inverted index, relevance scoring, faceted search
- Feature Flag System — gradual rollout, A/B testing, kill switches

---

## Template

Every case study follows the same structure.
See [Case Study Template](./templates/case-study-template.md).

**Sections**

```
Overview → Business Goal → Requirements → User Flow →
ER Diagram → Database Design → API Design →
Authentication → Authorization → Architecture →
Scalability → Deployment → Monitoring → Future Improvements
```

---

## Structure

```
system-design-study/
├── README.md
├── case-studies/
│   ├── 01-reservation-system/
│   ├── 02-photo-library/
│   ├── 03-real-estate-platform/
│   ├── 04-ecommerce-platform/
│   └── 05-ai-chat-system/
├── templates/
│   └── case-study-template.md
├── assets/
├── diagrams/
├── scripts/
└── .github/
```

---

## Author

**Yuki Sasai** — AI Product Engineer

- [GitHub](https://github.com/yukisasai)
- [LinkedIn](https://www.linkedin.com/in/%E8%A3%95%E5%B8%8C-%E4%BD%90%E3%80%85%E4%BA%95-031837235/)
- [Zenn](https://zenn.dev/seamlessly)

---

## License

MIT
