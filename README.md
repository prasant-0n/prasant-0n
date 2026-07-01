<!-- ===================== HEADER ===================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&height=140&color=gradient&text=Prasanta%20Kumar%20Sahoo&fontSize=36&fontAlignY=55&animation=fadeIn"/>
</p>

<h3 align="center">
  Backend-Focused Full Stack Developer &nbsp;|&nbsp; Node.js • Express.js • MongoDB
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Bengaluru,%20India-Location-0A66C2?style=flat&logo=googlemaps&logoColor=white"/>
  <img src="https://img.shields.io/badge/prasantasahoo.dev@gmail.com-Email-EA4335?style=flat&logo=gmail&logoColor=white"/>
  <a href="https://linkedin.com/in/prasant-0n">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white"/>
  </a>
</p>

<p align="center">
  <em>Building multi-tenant, high-throughput backend systems — and load-testing them until the numbers prove it.</em>
</p>

---

## 👋 About Me

Backend Developer specializing in **scalable, secure REST APIs** built with **Node.js, Express.js, and MongoDB**. I design and build multi-tenant systems, role-based access workflows, and event-driven architectures — then validate them with real load testing rather than assuming they'll hold up.

**What I focus on:**
- Backend architecture, API design, and clean separation of concerns (controller/service/data layers)
- Authentication & authorization systems — JWT (access/refresh), RBAC, secure session handling
- Database schema design, indexing, and query optimization (MongoDB, PostgreSQL)
- Performance engineering — caching, rate limiting, and load testing under real concurrency

**Proof, not adjectives:**
- Reduced API latency ~35% (280ms → 170ms) through indexing and aggregation pipeline optimization
- Load-tested systems to sustain 800–1,000 req/sec with 5,000+ concurrent virtual users (k6)
- Cut main request latency 40% by offloading work to an async job queue (BullMQ + Redis)
- Achieved sub-200ms p99 API response times on a production-style serverless deployment

🎯 Currently open to **Backend Developer / Software Engineer (Node.js)** roles on product-focused engineering teams.

---

## 📄 Resume

<p>
  <img src="https://img.shields.io/badge/Resume-View%20PDF-0A66C2?style=flat&logo=googledrive&logoColor=white"/>
</p>

*(Link your hosted resume PDF here — Google Drive, or a raw GitHub link to a PDF in this repo.)*

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=35&animation=fadeIn&color=gradient"/>
</p>

## 🧩 Technical Skills

### Languages
`JavaScript (ES6+)` `TypeScript` `Java (Core)` `Python` `Shell Script`

### Backend
`Node.js` `Express.js` `REST API Design` `JWT Authentication` `Refresh Tokens` `RBAC` `MVC / Layered Architecture`

### Databases
`MongoDB (Schema Design, Indexing, Aggregation Pipelines, Query Optimization)` `PostgreSQL` `MySQL`

### Security
`JWT (Access & Refresh Tokens)` `RBAC` `bcrypt` `Input Validation` `Secure Session Management`

### System Design
`Multi-Tenancy` `Event-Driven Architecture` `API Scalability` `Rate Limiting` `Caching` `Saga Pattern` `Optimistic Locking`

### Caching & Performance
`Redis` `BullMQ` `Query Tuning` `High-Throughput API Design`

### DevOps & Tools
`Docker` `Nginx` `GitHub Actions (CI/CD)` `Linux` `Postman` `k6 (Load Testing)` `PM2`

### Observability
`Structured Logging (Winston, Pino)` `Distributed Tracing (OpenTelemetry)` `API Monitoring`

### Testing & Docs
`Jest` `Supertest` `Swagger / OpenAPI`

### Frontend (Supporting)
`React.js` `Next.js` `Redux` `Tailwind CSS`

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=35&animation=fadeIn&color=gradient"/>
</p>

## 📌 Featured Projects

### 🔹 Multi-Tenant SaaS Platform (Backend-Centric)
**Tech:** Node.js, Express.js, MongoDB, Redis, Docker, Nginx, AWS EC2

- Architected a multi-tenant backend with strict tenant-level data isolation and JWT-based RBAC for fine-grained access control
- Optimized MongoDB queries using compound indexing and aggregation pipelines — **reduced API latency from ~280ms to ~170ms (~35% improvement)**
- Integrated Redis caching for high-frequency endpoints, applied rate limiting, and added structured logging (Winston)
- Load tested with k6 using **5,000+ virtual users**, sustaining **800–1,000 requests/sec** under peak load

🔗 *[Repository link here]*

---

### 🔹 Mercurion Commerce — Backend Architecture System
**Tech:** Node.js, Express, TypeScript, PostgreSQL, Redis, MongoDB, Prisma, OpenTelemetry, Docker

- Architected a production-grade e-commerce backend using modular monolith and hexagonal architecture, separating domain, application, and infrastructure layers
- Built an idempotent API layer (PostgreSQL) to prevent duplicate request side effects; implemented JWT auth with refresh-token rotation/revocation and RBAC
- Designed a high-concurrency inventory reservation model using optimistic locking; orchestrated checkout via the saga pattern with webhook-driven state transitions
- Modeled a multi-database architecture (PostgreSQL, MongoDB, Redis, RabbitMQ) with distributed tracing via OpenTelemetry

🔗 *[Repository link here]*

---

### 🔹 WorkForce — Multi-Tenant Workforce Management SaaS
**Tech:** Next.js, React, TypeScript, PostgreSQL (Neon), JWT, Zod, Tailwind CSS, Vercel

- Built a production-grade multi-tenant SaaS platform for workforce scheduling and leave management with complete tenant-level data isolation and RBAC (Admin, Manager, Employee)
- Developed end-to-end leave management with approval workflows and automated status transitions; engineered a smart scheduling module with shift-conflict detection
- Architected REST APIs via Next.js API routes with Zod validation, achieving **sub-200ms API response time (p99)** through indexed queries and serverless architecture
- Integrated JWT (access/refresh) authentication with bcrypt password storage; deployed on Vercel with CI/CD

🔗 **Live:** [workforce-management-saas.vercel.app](https://workforce-management-saas.vercel.app/) &nbsp;|&nbsp; **GitHub:** [prasant-0n/workforce-management-saas](https://github.com/prasant-0n/workforce-management-saas)

---

### 🔹 Event-Driven Background Processing System
**Tech:** Node.js, Redis, BullMQ, MongoDB

- Designed an asynchronous job-processing system using BullMQ and Redis with exponential-backoff retry logic
- **Reduced main request latency by 40%** by offloading compute-intensive operations to background workers

🔗 *[Repository link here]*

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=35&animation=fadeIn&color=gradient"/>
</p>

## 🛠️ Additional Practice Projects

*Smaller backend builds used to practice specific patterns — not production systems, but solid reference implementations of core CRUD/auth patterns.*

- **ERP/CRM-style Backend** — Node.js, Express, MongoDB, JWT, RBAC. APIs for users, roles, clients, invoices, and reports with multi-role access control and indexed schemas for reporting.
- **Social Feed Backend** — Node.js, Express, MongoDB, JWT. User auth, posts/likes/comments APIs, high-write-optimized schemas, feed pagination.

🔗 *[Repository links here]*

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=35&animation=fadeIn&color=gradient"/>
</p>

## 🎓 Certifications

| Certification | Issuer |
|---|---|
| [REST API (Intermediate)](https://www.hackerrank.com/certificates/iframe/1af8c96db8fc) | HackerRank |
| [SQL (Advanced)](https://www.hackerrank.com/certificates/iframe/af44bbac93d2) | HackerRank |
| [JavaScript (Intermediate)](https://www.hackerrank.com/certificates/iframe/a5b9efa93352) | HackerRank |
| [JavaScript Algorithms & Data Structures](https://freecodecamp.org/certification/fcca6aac593-4c6c-49af-a8d6-37e7fd4c6a06/javascript-algorithms-and-data-structures) | FreeCodeCamp |
| [JavaScript Essentials 1 & 2](https://www.credly.com/badges/fe2daba9-b247-4ba4-9983-275b18725af3/linked_in_profile) | Cisco Networking Academy |
| [DevOps Fundamentals](https://intellipaat.com/academy/certificate-link/?Yz0xNjU1JnU9Mjk1MjI0JmV4dD0x) (Git, CI/CD, Docker) | Intellipaat |

> Note: HackerRank's "Software Engineer Intern" badge is a skill-assessment certification, not a work internship — listed here as a certification only.

---

## 🧠 How I Work

- Ship production-quality backend code, not tutorial-grade demos
- Validate performance claims with real load testing, not assumptions
- Prefer clean, modular architecture over clever shortcuts
- Security and correctness first, optimization second

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=50&color=0:0f2027,100:203a43&section=footer"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/prasant-0n" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:prasantasahoo.dev@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/prasant-0n">
    <img src="https://img.shields.io/badge/GitHub-prasant--0n-181717?style=flat&logo=github&logoColor=white"/>
  </a>
</p>
