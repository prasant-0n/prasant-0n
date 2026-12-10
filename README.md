<div align="center">

# Prasanta Kumar Sahoo

**Node.js Backend Developer** &nbsp;|&nbsp; **TypeScript · NestJS · Express.js · PostgreSQL · Redis**

Bengaluru, India &nbsp;•&nbsp; 3+ Years Experience &nbsp;•&nbsp; 15 Days Notice

<p>
  <a href="mailto:sahooprasanta.dev@gmail.com">
    <img src="https://img.shields.io/badge/sahooprasanta.dev%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/prasant-0n">
    <img src="https://img.shields.io/badge/github.com%2Fprasant--0n-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://dev.to/prasant0n">
    <img src="https://img.shields.io/badge/dev.to%2Fprasant0n-0A0A0A?style=flat-square&logo=devdotto&logoColor=white" alt="Dev.to"/>
  </a>
</p>

</div>

---

## Engineering Focus

Backend developer with **3+ years of experience** designing modular REST APIs, ACID transactional ledgers, and asynchronous queue workers with **Node.js**, **TypeScript**, **NestJS**, **Express.js**, and **PostgreSQL**. Focused on pessimistic concurrency control, multi-tenant authorization boundaries, regulatory compliance workflows, and automated Docker/CI delivery.

* **Production Attribution:** Proprietary client delivery under **MARAX TECHNOLOGIES** (`Sep 2023 – Present`, Client: **Makkah Jewellers**).
* **Open-Source Attribution:** Public repositories on this account are clean-room synthetic reference architectures and multi-tenant systems built independently with full automated test suites — zero private client code or data.

---

## Production Experience

### MARAX TECHNOLOGIES — *Node.js Backend Developer*
**Bengaluru, Karnataka** &nbsp;|&nbsp; `Sep 2023 – Present` &nbsp;|&nbsp; *Client Engagement: Enterprise Jewellery ERP Platform (Client: Makkah Jewellers)*

* Engineered modular NestJS services across 15 retail and inventory domains using TypeScript, TypeORM, and Zod validation pipes.
* Enforced PostgreSQL `SELECT FOR UPDATE` pessimistic row locks across POS billing and vault stock mutations at **0.001g** weight precision to eliminate concurrent stock conflicts.
* Built statutory Indian jewellery compliance workflows covering **BIS Hallmarking HUID (IS 1417:2016)**, **NIC GST e-Invoicing**, and **Form ITC-04** metal balance reconciliation.
* Integrated RS-232 serial balance telemetry and RFID batch scans into **Redis** & **BullMQ** asynchronous workers with exponential backoff retries and Dead-Letter Queue (DLQ) alerting.
* Implemented policy-based RBAC, JWT sessions, presigned **AWS S3** document storage, and Dockerized backend containers behind **Nginx** reverse proxies via automated CI rolling deployments.

---

## Featured Open-Source Repositories

<table>
<tr>
<td width="50%" valign="top">

### [JewelCore ERP](https://github.com/prasant-0n/JewelCore-ERP)
*Synthetic Clean-Room Jewellery ERP & Regulatory Reference Suite*

[![CI](https://github.com/prasant-0n/JewelCore-ERP/actions/workflows/ci.yml/badge.svg)](https://github.com/prasant-0n/JewelCore-ERP/actions/workflows/ci.yml)
[![DevSecOps](https://github.com/prasant-0n/JewelCore-ERP/actions/workflows/security.yml/badge.svg)](https://github.com/prasant-0n/JewelCore-ERP/actions/workflows/security.yml)

**Stack:** `Express 5` · `TypeScript` · `Next.js 15` · `PostgreSQL 16` · `Redis` · `BullMQ` · `Docker`

* Designed a clean-room reference backend spanning **43 PostgreSQL tables** with hash-chained audit trails and dual-custody vault approval gates.
* Exposed **96 OpenAPI REST endpoints** secured by **Argon2id** credentials, **WebCrypto ECDSA** hardware binding, and RBAC/PBAC authorization guards.
* Verified correctness across **888/888 Vitest specs** (`125` suites), **154/154 Playwright E2E specs** (`33` suites), and concurrent checkout stress checks.

[Explore Repository →](https://github.com/prasant-0n/JewelCore-ERP)

</td>
<td width="50%" valign="top">

### [OpsEngine](https://github.com/prasant-0n/opsengine)
*Multi-Tenant Operations SaaS & Zero-Cost Cloud DevOps Mesh*

[![CI](https://github.com/prasant-0n/opsengine/actions/workflows/ci.yml/badge.svg)](https://github.com/prasant-0n/opsengine/actions/workflows/ci.yml)
[![CodeQL](https://github.com/prasant-0n/opsengine/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/prasant-0n/opsengine/actions/workflows/codeql-analysis.yml)

**Stack:** `TypeScript` · `Next.js 16` · `Prisma ORM` · `Neon Postgres` · `Cloudflare R2` · `Stripe`

* Built tenant-isolated backend services enforcing server-authoritative **ReBAC** (`TENANT > TEAM > REPORTING_TREE > SELF`), Segregation of Duties, and **RFC 6238 TOTP 2FA**.
* Implemented **`BigInt` cent integer arithmetic** alongside idempotent **Stripe & Razorpay webhooks** with anti-SSRF outbound delivery queues.
* Configured **Neon Postgres** dual-URL pooling (`PgBouncer` + direct DDL), **Cloudflare R2** presigned uploads, AES-256-CBC encrypted nightly `pg_dump` backups, **509/509 Vitest specs** (`45` suites), and **CodeQL / Gitleaks** CI gates.

[Explore Repository →](https://github.com/prasant-0n/opsengine)

</td>
</tr>
</table>

---

## Core Technical Stack

| Area | Technologies & Patterns |
|---|---|
| **Languages & Frameworks** | Node.js, TypeScript, JavaScript (ES6+), NestJS, Express.js, Next.js |
| **Databases, ORMs & Storage** | PostgreSQL (`SELECT FOR UPDATE`, transactions, indexing), TypeORM, Prisma ORM, Redis, Neon Postgres, AWS S3, Cloudflare R2 |
| **APIs, Queues & Security** | REST APIs, OpenAPI 3, BullMQ (backoff retries & DLQ), RBAC, ReBAC, JWT, Argon2id, WebCrypto, Zod, Stripe & Razorpay Webhooks |
| **Infrastructure & Testing** | Docker, Nginx, GitHub Actions CI/CD, CodeQL, Gitleaks, Vitest, Playwright, Linux, Git |

---

## Certifications

| Issuer | Verified Credentials |
|---|---|
| **HackerRank** | [REST API (Intermediate)](https://www.hackerrank.com/certificates/1AF8C96DB8FC) · [SQL (Advanced)](https://www.hackerrank.com/certificates/AF44BBAC93D2) · [JavaScript (Intermediate)](https://www.hackerrank.com/certificates/A5B9EFA93352) |
| **freeCodeCamp** | [JavaScript Algorithms & Data Structures](https://freecodecamp.org/certification/fcca6aac593-4c6c-49af-a8d6-37e7fd4c6a06/javascript-algorithms-and-data-structures) |
| **Cisco Networking Academy** | [JavaScript Essentials 1](https://www.credly.com/badges/fe2daba9-b247-4ba4-9983-275b18725af3/public_url) |
| **Intellipaat** | [DevOps Course Certification](https://intellipaat.com/academy/certificate-link/?Yz0xNjU1JnU9Mjk1MjI0JmV4dD0x) |

---

<div align="center">
  <strong>Open to Backend Engineering roles (Node.js / TypeScript / PostgreSQL)</strong><br/>
  <a href="mailto:sahooprasanta.dev@gmail.com">sahooprasanta.dev@gmail.com</a> &nbsp;•&nbsp;
  <a href="https://github.com/prasant-0n">github.com/prasant-0n</a> &nbsp;•&nbsp;
  <a href="https://dev.to/prasant0n">dev.to/prasant0n</a>
</div>
