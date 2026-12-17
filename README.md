<div align="center">

<img src="assets/header.svg" alt="Aryan Mishra, software developer working on real-time systems" width="100%"/>

<a href="mailto:aryanwork494@gmail.com"><img src="https://img.shields.io/badge/Email-0B1F3A?style=flat-square&logo=gmail&logoColor=D4AF37" alt="Email"/></a>
<a href="https://linkedin.com/in/aryan494"><img src="https://img.shields.io/badge/LinkedIn-0B1F3A?style=flat-square" alt="LinkedIn"/></a>
<a href="https://github.com/aryan-494"><img src="https://img.shields.io/badge/GitHub-0B1F3A?style=flat-square&logo=github&logoColor=D4AF37" alt="GitHub"/></a>
<a href="https://x.com/Mishra_aryan_49"><img src="https://img.shields.io/badge/Follow_on_X-0B1F3A?style=flat-square&logo=x&logoColor=D4AF37" alt="Follow on X"/></a>

</div>

---

**Electrical Engineering undergraduate (2027)** building backend systems that stay reliable under unreliable networks, concurrent writes and partial failures. Backend Developer Intern at HouseFolks (May–July 2026) · 400+ DSA problems solved.

## Flagship: NexusSync

**Offline-first collaborative task manager** · [Source](https://github.com/aryan-494/NexusSync) · [Live demo](https://nexussync-client.vercel.app/)

> **The problem:** keep multiple clients consistent when they disconnect mid-session, retry writes and reconnect in any order.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as API
    participant D as MongoDB
    participant B as Client B
    Note over A: Offline: write to IndexedDB opLog
    Note over A,S: Transient failure: exponential backoff with jitter
    A->>S: Push operation (opId)
    S->>D: Record opId, apply change with version check
    A-->>S: Retry with same opId
    S-->>A: duplicate_ignored
    D-->>S: Change stream event
    S-->>B: TASK_CHANGED (signal only)
    B->>S: Pull latest changes
    S-->>B: Current data
```

| Design decision | What it does |
| --- | --- |
| Idempotent processing | A unique MongoDB index on operation UUIDs rejects repeat deliveries |
| Notify, then pull | Change Streams notify over Socket.IO; data is fetched separately |
| Backoff with jitter | Spreads out retries after transient network failures |
| Conflict resolution | Version checks handle concurrent edits |
| Secure sessions | JWT refresh-token rotation and Zod validation |
| Presence | Socket.IO rooms with Redis-based user presence |

**Test results**

| Scenario | Result |
| --- | --- |
| Load test, 50 concurrent clients | **185 req/s** at **165 ms p95**, zero duplicate or lost writes |
| Same operation delivered 100 times | **1** persisted, **99** rejected |
| Reconnection across 20 clients | **500** queued operations replayed in **4.6 s** |

`TypeScript` `Node.js` `Express` `MongoDB` `React` `Socket.IO` `Redis` `IndexedDB` `Docker`

## More Work

<table>
<tr>
<td width="50%" valign="top">

### [CodeNest](https://github.com/aryan-494/CodeNest)
**Multi-role EdTech platform**

- Razorpay webhooks with atomic event-ID deduplication: **100** repeated and concurrent deliveries, exactly **1** enrollment
- Compound indexing cut course-listing latency by **67%** (156 ms → 51 ms, 100K documents)
- Hourly reconciliation job that caught all **10** seeded payment mismatches
- Role-based access for Student, Instructor and Admin

`React` `Redux Toolkit` `Express` `MongoDB`

</td>
<td width="50%" valign="top">

### TrueDetective
**AI-backed fact verification pipeline**

- Zod validation on input, model response and output
- Contract-first stages that reject malformed AI responses

`TypeScript` `Express` `React` `Gemini API`

</td>
</tr>
</table>

**Also:** [devops-practice](https://github.com/aryan-494/devops-practice), a Node.js API containerized with health checks, a non-root user and a PostgreSQL + Redis Compose stack.

## Toolbox

**Languages**<br/>
<img src="https://img.shields.io/badge/C%2B%2B-0B1F3A?style=flat-square&logo=cplusplus&logoColor=D4AF37" alt="C++"/>
<img src="https://img.shields.io/badge/JavaScript-0B1F3A?style=flat-square&logo=javascript&logoColor=D4AF37" alt="JavaScript"/>
<img src="https://img.shields.io/badge/TypeScript-0B1F3A?style=flat-square&logo=typescript&logoColor=D4AF37" alt="TypeScript"/>
<img src="https://img.shields.io/badge/Python-0B1F3A?style=flat-square&logo=python&logoColor=D4AF37" alt="Python"/>
<img src="https://img.shields.io/badge/SQL-0B1F3A?style=flat-square" alt="SQL"/>

**Backend**<br/>
<img src="https://img.shields.io/badge/Node.js-0B1F3A?style=flat-square&logo=nodedotjs&logoColor=D4AF37" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-0B1F3A?style=flat-square&logo=express&logoColor=D4AF37" alt="Express"/>
<img src="https://img.shields.io/badge/REST_APIs-0B1F3A?style=flat-square" alt="REST APIs"/>
<img src="https://img.shields.io/badge/WebSockets-0B1F3A?style=flat-square" alt="WebSockets"/>
<img src="https://img.shields.io/badge/JWT-0B1F3A?style=flat-square&logo=jsonwebtokens&logoColor=D4AF37" alt="JWT"/>
<img src="https://img.shields.io/badge/Event--Driven_Architecture-0B1F3A?style=flat-square" alt="Event-Driven Architecture"/>

**Databases**<br/>
<img src="https://img.shields.io/badge/PostgreSQL-0B1F3A?style=flat-square&logo=postgresql&logoColor=D4AF37" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MongoDB-0B1F3A?style=flat-square&logo=mongodb&logoColor=D4AF37" alt="MongoDB"/>
<img src="https://img.shields.io/badge/MySQL-0B1F3A?style=flat-square&logo=mysql&logoColor=D4AF37" alt="MySQL"/>
<img src="https://img.shields.io/badge/Redis-0B1F3A?style=flat-square&logo=redis&logoColor=D4AF37" alt="Redis"/>

**Messaging**<br/>
<img src="https://img.shields.io/badge/Redis_Pub/Sub-0B1F3A?style=flat-square&logo=redis&logoColor=D4AF37" alt="Redis Pub/Sub"/>
<img src="https://img.shields.io/badge/Apache_Kafka-0B1F3A?style=flat-square&logo=apachekafka&logoColor=D4AF37" alt="Apache Kafka"/>
<img src="https://img.shields.io/badge/RabbitMQ-0B1F3A?style=flat-square&logo=rabbitmq&logoColor=D4AF37" alt="RabbitMQ"/>

**Frontend**<br/>
<img src="https://img.shields.io/badge/React-0B1F3A?style=flat-square&logo=react&logoColor=D4AF37" alt="React"/>
<img src="https://img.shields.io/badge/Next.js-0B1F3A?style=flat-square&logo=nextdotjs&logoColor=D4AF37" alt="Next.js"/>
<img src="https://img.shields.io/badge/Redux_Toolkit-0B1F3A?style=flat-square&logo=redux&logoColor=D4AF37" alt="Redux Toolkit"/>
<img src="https://img.shields.io/badge/HTML-0B1F3A?style=flat-square&logo=html5&logoColor=D4AF37" alt="HTML"/>
<img src="https://img.shields.io/badge/CSS-0B1F3A?style=flat-square&logo=css&logoColor=D4AF37" alt="CSS"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-0B1F3A?style=flat-square&logo=tailwindcss&logoColor=D4AF37" alt="Tailwind CSS"/>

**DevOps and Tools**<br/>
<img src="https://img.shields.io/badge/Docker-0B1F3A?style=flat-square&logo=docker&logoColor=D4AF37" alt="Docker"/>
<img src="https://img.shields.io/badge/Docker_Compose-0B1F3A?style=flat-square&logo=docker&logoColor=D4AF37" alt="Docker Compose"/>
<img src="https://img.shields.io/badge/Git-0B1F3A?style=flat-square&logo=git&logoColor=D4AF37" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub_Actions-0B1F3A?style=flat-square&logo=githubactions&logoColor=D4AF37" alt="GitHub Actions"/>
<img src="https://img.shields.io/badge/Linux-0B1F3A?style=flat-square&logo=linux&logoColor=D4AF37" alt="Linux"/>
<img src="https://img.shields.io/badge/Postman-0B1F3A?style=flat-square&logo=postman&logoColor=D4AF37" alt="Postman"/>
<img src="https://img.shields.io/badge/Jest-0B1F3A?style=flat-square&logo=jest&logoColor=D4AF37" alt="Jest"/>
<img src="https://img.shields.io/badge/Supertest-0B1F3A?style=flat-square" alt="Supertest"/>

**Concepts:** offline-first design, idempotent APIs, eventual consistency, multi-tenant SaaS

## Experience

**Backend Developer Intern, HouseFolks** · Remote · May–July 2026
- Optimized read-heavy PostgreSQL and MongoDB queries with compound indexes, using execution plans to find bottlenecks
- Tested REST APIs with structured Postman collections covering auth, validation and edge cases
- Hardened endpoints with input validation, protected routes and safe handling of secrets

## Achievements

- **400+ DSA problems** on LeetCode and GeeksforGeeks, with a 117-day coding streak
- Winner of a college-level hackathon
- Led a 6-member team to the college-level round of Smart India Hackathon 2025

[LeetCode](https://leetcode.com/u/aryan-494/)

## How I Engineer

1. **Assume failure.** Networks drop, clients retry, writes collide.
2. **Make retries safe.** Idempotency before optimisation.
3. **Separate concerns.** Notification, data delivery and state stay apart.
4. **Type the contracts.** Clear boundaries beat ad-hoc fixes.

**Currently exploring:** distributed systems patterns · database indexing and performance · scalable backend design

## Contribution Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aryan-494/aryan-494/output/snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/aryan-494/aryan-494/output/snake.svg" alt="Animated snake moving across the contribution graph" width="100%"/>
</picture>
