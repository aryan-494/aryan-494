<img src="assets/aryan.svg" width="100%" alt="Aryan Mishra — Backend Engineer working on real-time systems and AI retrieval" />

[Email](mailto:aryanwork494@gmail.com) · [LinkedIn](https://linkedin.com/in/aryan494) · [LeetCode](https://leetcode.com/u/aryan-494/) · [X](https://x.com/Mishra_aryan_49)

I build backends in **TypeScript and Python**. My recent projects tackle two problems I care about — tracing AI answers back to their sources and keeping shared work in sync when connections drop.

I’m a **2027 Electrical Engineering undergraduate** at MITS-DU, Gwalior, and a former backend intern at **HouseFolks**. I’m open to backend and software engineering roles.

## Selected projects

### [Assay](https://github.com/aryan-494/assay) · Retrieval and answer verification

Assay lets teams compare how different search methods rank their documents and check whether an AI answer is supported by its citations.

- **Search** combines PostgreSQL full-text and pgvector results with reciprocal rank fusion. A MiniLM cross-encoder then scores each shortlisted passage against the question.
- **Verification** checks individual claims against cited passages. If evidence is weak, Assay can revise the draft within a fixed retry budget or decline to answer.
- **Isolation and recovery** use PostgreSQL row-level security across 23 tables and worker heartbeats to detect abandoned jobs and requeue them.

> **Ranking experiment** · Reranking moved the relevant document into first place on **5 of 5** queries, up from **4 of 5**. This small test used synthetic queries, simulated embeddings and a real MiniLM reranker.

[Architecture](https://github.com/aryan-494/assay#architecture) · [Evaluation](https://github.com/aryan-494/assay#evaluation) · [Tests](https://github.com/aryan-494/assay#testing)

### [NexusSync](https://github.com/aryan-494/NexusSync) · Offline collaboration

A shared task manager that lets teammates keep editing through network outages. It handles lost acknowledgements, where the server saves an edit but the client never gets confirmation.

- The browser queues edits in IndexedDB and retries each one with its original operation ID. A unique MongoDB index prevents duplicate writes, while version checks detect competing edits.
- MongoDB change streams trigger Socket.IO notifications. Peers fetch the latest changes from the API, so the notification itself carries no task data.

| Test scenario | Observed result |
| --- | --- |
| 100 deliveries of the same edit | **1** saved, **99** duplicates ignored |
| 20 clients reconnecting | **500** queued edits replayed in **4.6 s** |
| 50 concurrent clients | **185 requests/s** at **165 ms** p95 latency |

[Try the live demo](https://nexussync-client.vercel.app/) · [Explore the code](https://github.com/aryan-494/NexusSync)

### [CodeNest](https://github.com/aryan-494/CodeNest) · Course payments and enrollment

Students buy courses, instructors manage content, and administrators oversee access. I built the Razorpay payment flow to handle repeated callbacks and missed updates.

- Atomic event deduplication produced **one enrollment** across 100 repeated and concurrent webhook deliveries. An hourly reconciliation job caught all 10 seeded payment mismatches.
- A compound MongoDB index cut course listing latency from **156 ms to 51 ms** on 100,000 documents.

### Other work

- **TrueDetective** — A fact-checking pipeline built with TypeScript and Gemini. Zod validates user input, model responses and final output so malformed responses stop at the stage that produced them.
- **[devops-practice](https://github.com/aryan-494/devops-practice)** — A Node.js API that runs as a non-root user in Docker, with health checks and a Compose environment for PostgreSQL and Redis.

## Experience

**HouseFolks · Backend Developer Intern**  
Remote · May–June 2026

I used execution plans to identify slow PostgreSQL and MongoDB reads, added compound indexes, and tested authentication and validation edge cases with Postman. I also added input checks and protected routes to REST endpoints.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend | TypeScript, JavaScript, Python, Node.js, Express, Socket.IO |
| Storage and search | PostgreSQL, pgvector, MongoDB, Redis, IndexedDB |
| Frontend | React, Next.js, Redux Toolkit, Tailwind CSS |
| Testing and delivery | pytest, Jest, Supertest, Docker, GitHub Actions, Linux |

## Beyond the projects

I’ve solved **[500+ LeetCode problems](https://leetcode.com/u/aryan-494/)**, primarily in C++. I also won a college hackathon and led a six-person team to the college round of Smart India Hackathon 2025.

## Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aryan-494/aryan-494/output/snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/aryan-494/aryan-494/output/snake.svg" alt="Animated GitHub contribution graph for Aryan Mishra" width="100%"/>
</picture>
