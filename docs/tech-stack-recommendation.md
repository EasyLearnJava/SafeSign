# SafeSign Tech Stack Recommendation

> Architecture Decision Records for each technology layer.
> Authored by: System Architect Agent
> Date: 2026-03-25

---

## Table of Contents

1. [Frontend Framework](#1-frontend-framework)
2. [Backend Framework](#2-backend-framework)
3. [Database](#3-database)
4. [File Storage](#4-file-storage)
5. [Queue / Background Jobs](#5-queue--background-jobs)
6. [Authentication](#6-authentication)
7. [PDF Processing](#7-pdf-processing)
8. [Digital Signatures](#8-digital-signatures)
9. [Deployment](#9-deployment)
10. [Summary Table](#summary-recommended-stack)

---

## 1. Frontend Framework

### Status: **Proposed**

### Context

SafeSign needs a mobile-responsive web UI where signers review documents and place signatures. The UI must render PDF pages, support touch/draw signature input, and manage multi-step signing workflows. As a solo developer project, developer experience (DX), ecosystem maturity, and hiring/community support matter significantly.

### Options Considered

#### Option A: React + Next.js

| Attribute | Assessment |
|-----------|------------|
| Maturity | Extremely mature. React is the most widely adopted frontend library. Next.js (by Vercel) is the dominant React meta-framework. |
| Ecosystem | Largest ecosystem of any frontend framework. Thousands of component libraries, PDF viewers (react-pdf), signature pads (react-signature-canvas), UI kits (shadcn/ui, Radix, MUI). |
| Mobile-responsive | Excellent. Tailwind CSS + any responsive component library works seamlessly. |
| DX for solo dev | Good. Huge amount of tutorials, StackOverflow answers, AI coding assistant support. The App Router (introduced Next.js 13, stable in 14+) adds complexity but provides powerful patterns (Server Components, streaming). |
| SSR/SSG | Built-in with Next.js. Important for SEO on marketing pages, less critical for the signing app itself. |
| Downsides | React ecosystem churn can be fatiguing. Next.js has grown complex with App Router, Server Actions, and middleware patterns. Bundle size can be large without careful management. |

#### Option B: Vue 3 + Nuxt 3

| Attribute | Assessment |
|-----------|------------|
| Maturity | Mature. Vue 3 with Composition API is stable and well-regarded. Nuxt 3 is production-ready. |
| Ecosystem | Smaller than React but sufficient. vue-pdf-embed for PDF rendering, signature libraries exist. Vuetify, PrimeVue, Naive UI for component libraries. |
| Mobile-responsive | Excellent. Same CSS frameworks (Tailwind) work fine. |
| DX for solo dev | Often cited as having the best DX of the three. Vue's single-file components are clean. Nuxt auto-imports reduce boilerplate. Gentler learning curve. |
| SSR/SSG | Built-in with Nuxt 3. Nitro server engine is fast and flexible. |
| Downsides | Smaller community means fewer third-party libraries and fewer AI-generated code examples. Recruiting (if the project ever grows) is harder. PDF-related libraries are fewer and less maintained than React equivalents. |

#### Option C: SvelteKit

| Attribute | Assessment |
|-----------|------------|
| Maturity | Svelte 5 (with runes) is stable. SvelteKit 2 is production-ready. Smaller but growing community. |
| Ecosystem | Smallest ecosystem of the three. Fewer pre-built component libraries. PDF viewer options are limited (would likely wrap a vanilla JS library). |
| Mobile-responsive | Excellent. Tailwind CSS works perfectly. |
| DX for solo dev | Outstanding DX. Svelte's compiler approach means less boilerplate, smaller bundles, and faster performance by default. Runes (Svelte 5) provide fine-grained reactivity. |
| SSR/SSG | Built-in with SvelteKit. Adapter system supports multiple deployment targets. |
| Downsides | Smallest ecosystem is the critical weakness. For a document signing app that needs PDF rendering, signature pads, and complex form handling, you will be writing more custom code or wrapping vanilla JS libraries yourself. AI coding assistant support is weakest for Svelte. |

### Decision: **React + Next.js**

### Rationale

For a document signing platform, the **ecosystem advantage of React is decisive**. SafeSign needs:
- **PDF rendering in the browser** -- `react-pdf` (based on PDF.js) is mature and well-maintained.
- **Signature capture** -- `react-signature-canvas` and `signature_pad` have robust React wrappers.
- **Complex form workflows** -- React Hook Form + Zod provide excellent form validation.
- **UI components** -- shadcn/ui (built on Radix primitives) provides accessible, customizable components with Tailwind CSS.
- **AI assistance** -- React/Next.js has the best coverage in AI coding tools, which is a major productivity multiplier for a solo developer.

Use the **Pages Router** initially for simplicity, migrating to App Router selectively where Server Components add clear value (e.g., dashboard pages). Use **Tailwind CSS** for responsive design.

### Key Libraries

| Purpose | Library |
|---------|---------|
| UI Components | shadcn/ui (Radix + Tailwind) |
| PDF Viewer | react-pdf (PDF.js wrapper) |
| Signature Capture | signature_pad + react wrapper |
| Forms | React Hook Form + Zod |
| State Management | Zustand (lightweight) or TanStack Query (server state) |
| HTTP Client | Axios or native fetch with TanStack Query |
| CSS | Tailwind CSS |

---

## 2. Backend Framework

### Status: **Proposed**

### Context

SafeSign's backend is a REST API that handles document uploads, signing workflow orchestration, webhook delivery, audit trail generation, and cryptographic signing operations. It must be robust, maintainable by a solo developer, and support compliance requirements.

### Options Considered

#### Option A: Node.js with NestJS

| Attribute | Assessment |
|-----------|------------|
| Architecture | Opinionated, modular architecture inspired by Angular. Uses decorators, dependency injection, modules. Enforces clean separation of concerns. |
| TypeScript | First-class TypeScript support. Shared types between frontend (Next.js) and backend. |
| Performance | Good. Can use Fastify under the hood instead of Express for better throughput. |
| Ecosystem | Access to entire npm ecosystem. Excellent libraries for PDF processing (pdf-lib, pdfjs), crypto (node:crypto, node-forge), queues (BullMQ). |
| DX for solo dev | Moderate learning curve due to decorators/DI pattern, but pays off in maintainability. Swagger/OpenAPI generation is built-in. Excellent documentation. |
| Downsides | More boilerplate than Express/Fastify. Decorator-heavy syntax can feel over-engineered for smaller projects. |

#### Option B: Node.js with Fastify

| Attribute | Assessment |
|-----------|------------|
| Architecture | Minimal, plugin-based. Less opinionated than NestJS. |
| TypeScript | Good TypeScript support with type providers. |
| Performance | Fastest Node.js framework. Schema-based serialization is very efficient. |
| Ecosystem | Same npm ecosystem as NestJS. |
| DX for solo dev | Lower learning curve, faster to get started. But less structure means you must enforce your own architectural patterns. |
| Downsides | Lack of structure can lead to messy code as the project grows. No built-in DI, no built-in module system. |

#### Option C: Python with FastAPI

| Attribute | Assessment |
|-----------|------------|
| Architecture | Modern async Python framework. Type hints drive automatic validation and OpenAPI docs. |
| TypeScript sharing | None. Separate type definitions needed for frontend and backend. |
| Performance | Good for Python (async/await with uvicorn), but slower than Node.js or Go for I/O-heavy workloads. |
| Ecosystem | Excellent Python libraries for PDF (PyPDF2, reportlab, pikepdf) and crypto (cryptography, pyOpenSSL). |
| DX for solo dev | Excellent. Very little boilerplate. Auto-generated docs. Python is concise. |
| Downsides | Context switching between TypeScript (frontend) and Python (backend). No shared types or validation schemas. GIL limits CPU-bound parallelism (though async I/O is fine). |

#### Option D: Go

| Attribute | Assessment |
|-----------|------------|
| Performance | Best raw performance. Excellent for high-throughput API services. |
| Ecosystem | Limited PDF and crypto ecosystem compared to Node.js/Python. |
| DX for solo dev | Fast compilation, but more verbose code. No generics ecosystem yet (generics are relatively new). Fewer web framework conveniences. |
| Downsides | Significant context switching from TypeScript frontend. Much more code to write for the same features. Overkill for the initial scale of SafeSign. |

### Decision: **Node.js with NestJS**

### Rationale

NestJS is the best fit for SafeSign because:

1. **Full-stack TypeScript**: Sharing types, validation schemas (Zod), and interfaces between Next.js frontend and NestJS backend eliminates an entire class of bugs and reduces development time.
2. **Enforced architecture**: NestJS's module/service/controller pattern prevents the codebase from becoming a tangle as a solo developer adds features over time. This is critical for a compliance-focused app.
3. **Built-in OpenAPI/Swagger**: External applications consuming the SafeSign REST API get auto-generated, always-up-to-date API documentation.
4. **Built-in guards, interceptors, pipes**: Perfect for implementing authentication, audit logging, request validation, and rate limiting as cross-cutting concerns.
5. **BullMQ integration**: `@nestjs/bullmq` provides first-class job queue support for webhook delivery and async PDF processing.
6. **Fastify adapter**: Use Fastify under the hood for better performance than Express, with the same NestJS DX.

### Key Libraries

| Purpose | Library |
|---------|---------|
| Framework | NestJS with Fastify adapter |
| Validation | class-validator + class-transformer, or Zod with nestjs-zod |
| ORM | Prisma (type-safe, excellent DX, migrations) |
| API Docs | @nestjs/swagger (auto-generated OpenAPI) |
| Queue | @nestjs/bullmq |
| Config | @nestjs/config (env-based) |
| Testing | Jest (built-in with NestJS) |

---

## 3. Database

### Status: **Proposed**

### Context

SafeSign must store: user accounts, documents and metadata, signing workflows (state machines), signature records, audit trail events (immutable append-only), API keys, webhook configurations, and session/token data. Compliance requires strong data integrity, audit trails, and the ability to prove that records have not been tampered with.

### Options Considered

#### Option A: PostgreSQL

| Attribute | Assessment |
|-----------|------------|
| Data integrity | Gold standard. ACID transactions, foreign keys, constraints, triggers. |
| Audit trails | Append-only audit tables with triggers or application-level inserts. `pg_audit` extension for database-level auditing. Row-level security for multi-tenant isolation. |
| JSON support | Excellent JSONB support for semi-structured data (workflow definitions, form field configs). |
| Workflow modeling | Enum types for workflow states. Complex queries with CTEs for workflow reporting. Full-text search built-in. |
| Scalability | Excellent vertical scaling. Read replicas for horizontal read scaling. Partitioning for large audit tables. |
| Ecosystem | Best ORM/driver support across all languages. Prisma, TypeORM, Drizzle all have first-class PostgreSQL support. |
| Hosting | Supabase, Neon, Railway, AWS RDS, any VPS. Many free tiers available. |
| Downsides | Slightly more complex to set up than SQLite. Requires a running server process. |

#### Option B: MySQL

| Attribute | Assessment |
|-----------|------------|
| Data integrity | Good ACID compliance (with InnoDB). |
| Audit trails | Less built-in support than PostgreSQL. No row-level security. |
| JSON support | Functional but less powerful than PostgreSQL's JSONB. |
| Ecosystem | Well-supported but PostgreSQL has overtaken it in modern tooling. Prisma, TypeORM support is good. |
| Downsides | Fewer advanced features. No native enum arrays, weaker JSON querying, no row-level security. Less suitable for compliance-heavy applications. |

#### Option C: MongoDB

| Attribute | Assessment |
|-----------|------------|
| Flexibility | Schema-less design is flexible for evolving document structures. |
| Audit trails | Append-only collections work well. Change streams can capture mutations. |
| JSON support | Native document model -- no impedance mismatch. |
| Downsides | **Lack of ACID transactions across collections** (multi-document transactions exist but are slower and limited). No foreign keys means referential integrity must be enforced in application code. This is a significant risk for a signing platform where data integrity is a compliance requirement. Eventual consistency model is wrong for a platform where a signature must be atomically recorded. |

### Decision: **PostgreSQL**

### Rationale

For a document signing platform, **data integrity is non-negotiable**. PostgreSQL provides:

1. **ACID transactions**: Signing a document involves updating the document status, creating a signature record, appending an audit event, and triggering webhooks -- all atomically.
2. **Append-only audit tables**: Create an `audit_events` table with no UPDATE/DELETE permissions. Use database triggers or application-level inserts to guarantee an immutable audit trail.
3. **JSONB for flexible data**: Workflow definitions, form field configurations, and webhook payloads can be stored as JSONB, combining the flexibility of a document store with the integrity of a relational database.
4. **Row-level security**: If SafeSign ever supports multi-tenant (multiple organizations), PostgreSQL RLS provides database-level isolation.
5. **Prisma integration**: Prisma + PostgreSQL provides type-safe database access with excellent migration tooling, perfect for a solo developer.
6. **Partitioning**: The audit_events table will grow large over time. PostgreSQL table partitioning (by date range) keeps queries fast.

### Schema Design Notes

```
Key tables:
- organizations        -- multi-tenant support
- users                -- signers, admins
- api_keys             -- for external API consumers
- documents            -- PDF metadata, status
- signing_workflows    -- workflow definition (JSONB config)
- signing_requests     -- individual signer assignments
- signatures           -- captured signature data, timestamps
- audit_events         -- immutable append-only log
- webhooks             -- callback configurations
- webhook_deliveries   -- delivery attempts and status
```

---

## 4. File Storage

### Status: **Proposed**

### Context

SafeSign must store original PDFs, signed PDFs, signature images, and potentially identity verification documents. Files must be durable, accessible via the API, and secure. Signed documents must be retrievable for years (legal retention requirements).

### Options Considered

#### Option A: AWS S3

| Attribute | Assessment |
|-----------|------------|
| Durability | 99.999999999% (11 nines). Industry gold standard. |
| Cost | Pay-per-use. Very cheap for storage ($0.023/GB/month for S3 Standard). Free tier: 5GB for 12 months. |
| Features | Versioning, lifecycle policies, server-side encryption (SSE-S3, SSE-KMS), presigned URLs for direct upload/download, event notifications. |
| Integration | AWS SDK for JavaScript is mature. `@aws-sdk/client-s3` is modular and tree-shakeable. |
| Downsides | AWS vendor lock-in. Requires an AWS account. Costs scale with usage (but very gradually). |

#### Option B: MinIO (S3-compatible, self-hosted)

| Attribute | Assessment |
|-----------|------------|
| Durability | Depends on your infrastructure. Single-node is as durable as the underlying disk. |
| Cost | Free (open source). Only pay for the infrastructure you run it on. |
| Features | S3-compatible API. Same SDK, same presigned URLs, same patterns. Encryption at rest. Versioning. |
| Integration | Uses the same `@aws-sdk/client-s3` SDK since it is S3-API-compatible. |
| Downsides | You manage the infrastructure. Backups, redundancy, and monitoring are your responsibility. Not suitable for production without proper ops. |

#### Option C: Local filesystem + CDN

| Attribute | Assessment |
|-----------|------------|
| Durability | Only as durable as your server's disk. |
| Cost | Free (part of your server). |
| Features | Simple. No external dependencies. |
| Downsides | No presigned URLs, no built-in encryption, no versioning. Doesn't scale. Cannot survive server failure. Not suitable for production. |

### Decision: **MinIO for development, S3 for production (S3-compatible API throughout)**

### Rationale

Use the **S3-compatible API pattern** everywhere:

1. **Development**: Run MinIO in Docker locally. Zero cost, no AWS account needed, full S3 API compatibility.
2. **Production**: Point the same code at AWS S3 (or any S3-compatible service like Cloudflare R2, Backblaze B2, DigitalOcean Spaces) by changing environment variables.
3. **Presigned URLs**: Critical for SafeSign. Signers can download PDFs directly from storage without proxying through the backend. Upload presigned URLs allow large PDF uploads without burdening the API server.
4. **Server-side encryption**: S3 SSE-S3 or SSE-KMS encrypts documents at rest with zero application code changes. Important for compliance.
5. **Lifecycle policies**: Automatically transition old documents to cheaper storage tiers (S3 Glacier) or delete after retention period expires.

### Configuration Pattern

```typescript
// Same code works for MinIO (dev) and S3 (prod)
const s3Client = new S3Client({
  endpoint: process.env.S3_ENDPOINT,       // MinIO: http://localhost:9000, S3: omit
  region: process.env.S3_REGION,           // us-east-1
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY,
    secretAccessKey: process.env.S3_SECRET_KEY,
  },
  forcePathStyle: process.env.S3_FORCE_PATH_STYLE === 'true', // true for MinIO
});
```

---

## 5. Queue / Background Jobs

### Status: **Proposed**

### Context

SafeSign needs asynchronous processing for: webhook delivery (with retries and exponential backoff), PDF processing (stamping signatures, generating signed copies), email notifications, audit log aggregation, and scheduled cleanup tasks.

### Options Considered

#### Option A: BullMQ + Redis

| Attribute | Assessment |
|-----------|------------|
| Features | Priority queues, delayed jobs, retries with exponential backoff, rate limiting, job progress tracking, repeatable/cron jobs, dead letter queues. |
| Reliability | Redis-backed. Jobs survive process restarts. Optional Redis persistence (AOF) for durability. |
| Monitoring | Bull Board or Arena provide web-based dashboards for monitoring queues. |
| NestJS integration | `@nestjs/bullmq` provides decorators for processors, events, and queue injection. First-class support. |
| DX | Excellent. Define a queue, write a processor function, done. TypeScript types throughout. |
| Downsides | Requires Redis. Redis is an additional service to manage (though it is lightweight and runs easily in Docker). |

#### Option B: RabbitMQ

| Attribute | Assessment |
|-----------|------------|
| Features | Full AMQP message broker. Exchanges, routing keys, dead letter queues, exactly-once delivery semantics. |
| Reliability | Persistent messages survive broker restarts. Clustering for HA. |
| Downsides | Overkill for SafeSign's needs. More complex to configure and operate than Redis + BullMQ. AMQP protocol adds conceptual overhead. No built-in delayed/scheduled jobs without plugins. |

#### Option C: Database polling (pg-boss)

| Attribute | Assessment |
|-----------|------------|
| Features | Uses PostgreSQL as the job queue. No additional infrastructure. Transactional job creation (enqueue a job in the same transaction as a database write). |
| Reliability | As reliable as PostgreSQL. ACID guarantees for job creation. |
| DX | Simple. `pg-boss` is a well-maintained library. |
| Downsides | Polling adds latency (configurable, but inherently slower than push-based). PostgreSQL is not optimized for queue workloads -- high job throughput can create table bloat and vacuum pressure. No NestJS-native integration (would need custom module). |

### Decision: **BullMQ + Redis**

### Rationale

BullMQ is the clear winner for SafeSign:

1. **Webhook delivery**: BullMQ's built-in retry with exponential backoff is exactly what webhook delivery needs. Failed deliveries are retried automatically, and permanently failed deliveries land in a dead letter queue.
2. **NestJS integration**: `@nestjs/bullmq` provides seamless integration with decorators and dependency injection. Adding a new queue takes minutes.
3. **Delayed jobs**: Schedule a reminder email if a signer hasn't signed within X hours. BullMQ handles this natively.
4. **Job progress**: Track PDF processing progress and report it to the UI via WebSocket/SSE.
5. **Redis is also useful for**: session caching, rate limiting (API key rate limits), and real-time features (signing status updates). Having Redis in the stack serves multiple purposes.
6. **Bull Board**: Free monitoring dashboard that can be mounted as a NestJS route. Essential for debugging webhook delivery issues.

### Queue Design

```
Queues:
- webhook-delivery     -- deliver webhooks with retry/backoff
- pdf-processing       -- stamp signatures, generate signed PDFs
- email-notification   -- send signing invitations, reminders, completions
- audit-export         -- generate audit trail PDFs on demand
- cleanup              -- scheduled: expire old tokens, clean temp files
```

---

## 6. Authentication

### Status: **Proposed**

### Context

SafeSign has two authentication audiences:
1. **External API consumers** (applications submitting documents for signing) -- need API keys.
2. **Signers** (humans reviewing and signing documents) -- need a lightweight, possibly passwordless auth flow.
3. **Admin users** (managing workflows, viewing audit trails) -- need traditional auth.

### Options Considered

#### Option A: JWT (access + refresh tokens)

| Attribute | Assessment |
|-----------|------------|
| Statelessness | JWTs are self-contained. No database lookup on every request (until expiry/revocation is needed). |
| API consumers | JWTs work well for machine-to-machine (M2M) auth when issued via API key exchange. |
| Signers | JWTs can encode signing session context (document ID, signer ID, permissions). |
| Downsides | Revocation is hard. Requires a blocklist (in Redis) or short expiry + refresh tokens. Token size is larger than session IDs. Complexity of refresh token rotation. |

#### Option B: Server-side sessions (express-session / NestJS equivalent)

| Attribute | Assessment |
|-----------|------------|
| Simplicity | Simple. Session ID in cookie, session data in Redis/DB. |
| Revocation | Trivial. Delete the session from the store. |
| Downsides | Stateful. Every request requires a session store lookup. Not ideal for API consumers (cookies don't work well for M2M). |

#### Option C: Hybrid (JWT for API + Sessions for UI)

| Attribute | Assessment |
|-----------|------------|
| Flexibility | Best of both worlds. API consumers get stateless JWTs. UI users get session cookies. |
| Complexity | Two auth systems to maintain. More code, more testing. |

### Decision: **JWT-based with short-lived access tokens + refresh tokens, plus API keys for external consumers**

### Rationale

A unified JWT approach with separate API key management:

1. **API consumers**: Issue API key pairs (public key ID + secret). Consumers exchange API key for a short-lived JWT (15 min). All subsequent requests use the JWT. This allows rate limiting per API key and revoking access by deactivating the key.
2. **Signing sessions**: When a signer clicks a signing link, a short-lived JWT is issued scoped to that specific document and signer. No password needed -- the link itself is the authentication (like DocuSign). JWT contains: `{ documentId, signerId, permissions: ['sign'], exp: 24h }`.
3. **Admin users**: Standard email/password login issuing JWT access token (15 min) + refresh token (7 days, stored in HttpOnly cookie). Refresh token rotation on each use.
4. **Revocation**: Store a minimal blocklist in Redis (only needed for compromised tokens). Short access token expiry (15 min) limits the window of exposure.
5. **Passport.js**: Use `@nestjs/passport` with JWT strategy for consistent auth guard implementation.

### API Key Design

```
API Key format: sk_live_<random_32_bytes_base62>
                sk_test_<random_32_bytes_base62>

Storage: Hash the secret with SHA-256 before storing.
         Store the key prefix (sk_live_abc...) for identification.
         Never store or log the full secret.
```

### Key Libraries

| Purpose | Library |
|---------|---------|
| JWT | @nestjs/jwt (wraps jsonwebtoken) |
| Auth guards | @nestjs/passport + passport-jwt |
| Password hashing | bcrypt or argon2 |
| API key generation | node:crypto (randomBytes + base62 encoding) |
| Rate limiting | @nestjs/throttler (per API key) |

---

## 7. PDF Processing

### Status: **Proposed**

### Context

SafeSign must: render PDF pages in the browser for signers to review, overlay signature images/text onto PDF pages, add tamper-evident seals and metadata, flatten form fields after signing, and generate audit trail PDFs.

### Options Considered

#### Option A: pdf-lib (JavaScript, works in Node.js and browser)

| Attribute | Assessment |
|-----------|------------|
| Capabilities | Create and modify PDFs. Add images, text, draw shapes. Embed fonts. Flatten forms. Preserve existing PDF content. |
| Digital signatures | Does NOT support PKCS#7/CAdES digital signatures natively. Can add visual signature appearances but not cryptographic signatures. |
| License | MIT. Fully open source. |
| Isomorphic | Works in both Node.js and browser. Could do client-side preview of signature placement. |
| DX | Excellent API design. Well-documented. TypeScript types included. |
| Downsides | No native digital signature support. Cannot validate existing signatures. Limited support for some advanced PDF features (AcroForms support is basic). |

#### Option B: pdf.js (Mozilla, browser-side rendering)

| Attribute | Assessment |
|-----------|------------|
| Capabilities | Renders PDF pages to canvas. The gold standard for browser PDF viewing. |
| Limitations | Read-only. Cannot modify PDFs. Browser-only (Node.js support exists but is less common). |
| Use case | Perfect for the **viewing** side -- rendering PDF pages for signers to review. |
| License | Apache 2.0. |

#### Option C: node-signpdf + pdf-lib

| Attribute | Assessment |
|-----------|------------|
| Capabilities | `node-signpdf` adds PKCS#7 digital signatures to PDFs. Works with `pdf-lib` for visual appearance and placeholder creation. |
| Digital signatures | Supports PAdES (PDF Advanced Electronic Signatures) compatible signatures. Can embed certificates, timestamps. |
| License | MIT. |
| Downsides | Smaller community. Less documentation than commercial alternatives. Requires understanding of PKCS#7/X.509 infrastructure. |

#### Option D: Commercial options (PSPDFKit, Nutrient, Adobe PDF Services)

| Attribute | Assessment |
|-----------|------------|
| Capabilities | Full-featured PDF viewing, annotation, form filling, and digital signatures. |
| Downsides | Expensive. Vendor lock-in. Per-document or per-user pricing. Not suitable for a personal project starting out. |

### Decision: **pdf-lib (modification) + PDF.js via react-pdf (viewing) + node-signpdf (digital signatures)**

### Rationale

A combination of open-source libraries covers all SafeSign's PDF needs:

1. **Browser viewing**: `react-pdf` (wraps PDF.js) renders PDF pages in the Next.js frontend. Signers see a faithful rendering of the document with UI overlays for signature placement.
2. **Server-side modification**: `pdf-lib` handles all PDF modifications:
   - Embedding signature images onto the correct page/position
   - Adding timestamps and metadata
   - Flattening form fields
   - Creating signature placeholder fields for digital signatures
   - Generating audit trail PDFs
3. **Digital signatures**: `node-signpdf` adds PKCS#7 cryptographic signatures using the placeholder created by pdf-lib. This provides the actual tamper-evident seal.
4. **All MIT licensed**: No cost, no vendor lock-in.

### Processing Pipeline

```
1. Upload: Original PDF stored in S3
2. View:   react-pdf renders pages in browser
3. Sign:   User places signature(s) via UI overlay
4. Stamp:  pdf-lib embeds signature images at specified positions
5. Seal:   node-signpdf adds PKCS#7 digital signature
6. Store:  Signed PDF stored in S3 with metadata
7. Verify: Signed PDF can be verified by any PDF reader (Adobe, etc.)
```

---

## 8. Digital Signatures

### Status: **Proposed**

### Context

SafeSign must provide tamper-evident document sealing that complies with eIDAS (EU), ESIGN Act (US), and UETA. This requires cryptographic digital signatures, timestamping, and certificate management. There are different levels of electronic signature:

- **Simple Electronic Signature (SES)**: A captured image/drawing of a signature placed on a PDF. Legally valid in most US contexts under ESIGN/UETA.
- **Advanced Electronic Signature (AdES)**: Uniquely linked to the signatory, capable of identifying them, created using data under their sole control, and linked to the document so any change is detectable. Required for many EU contexts under eIDAS.
- **Qualified Electronic Signature (QES)**: An AdES created by a qualified electronic signature creation device (QSCD) based on a qualified certificate. Equivalent to a handwritten signature in the EU. Requires a trusted third-party certificate authority.

### Options Considered

#### Option A: Self-managed PKI with node-forge + node-signpdf

| Attribute | Assessment |
|-----------|------------|
| Approach | Generate a SafeSign root CA certificate. Use it to sign all documents. Self-signed but tamper-evident. |
| Compliance | Sufficient for SES (US: ESIGN/UETA). NOT sufficient for AdES/QES (eIDAS) without a recognized CA. |
| Cost | Free. No external dependencies. |
| Capabilities | `node-forge` handles X.509 certificate creation, PKCS#7 signing, timestamp generation. `node-signpdf` embeds the signature into the PDF. |
| Downsides | Self-signed certificates will show "unknown signer" warnings in Adobe Reader. Not suitable for QES. |

#### Option B: External TSA (Time Stamping Authority) + self-managed signing

| Attribute | Assessment |
|-----------|------------|
| Approach | Self-managed signing key (as in Option A) but use a trusted external TSA for timestamps. FreeTSA.org provides free RFC 3161 timestamps. |
| Compliance | Better than pure self-managed. Trusted timestamps prove when a document was signed. |
| Cost | Free (FreeTSA) or low-cost (commercial TSAs). |
| Downsides | Still self-signed certificate for the signature itself. |

#### Option C: Integration with external signing services (GlobalSign, DigiCert, SSL.com)

| Attribute | Assessment |
|-----------|------------|
| Approach | Use a trusted CA to issue document signing certificates. Signatures are recognized by Adobe and other PDF readers. |
| Compliance | Supports AdES and potentially QES (with qualified certificates). Full eIDAS compliance possible. |
| Cost | Significant. Document signing certificates cost $200-500/year. Per-signature pricing from cloud signing services. |
| Downsides | External dependency. Cost. More complex integration. |

### Decision: **Self-managed PKI (node-forge + node-signpdf) with external TSA, designed for future CA integration**

### Rationale

Start with a practical, free approach that provides genuine tamper-evidence, with a clear upgrade path:

1. **Phase 1 (Launch)**: Self-managed SafeSign signing certificate + FreeTSA timestamps.
   - Every signed document gets a real PKCS#7 digital signature embedded in the PDF.
   - Any PDF reader can verify the document hasn't been tampered with (even if the signer is "unknown").
   - RFC 3161 timestamps from FreeTSA prove when the document was signed.
   - This is **legally sufficient** for US ESIGN/UETA compliance (which focuses on intent to sign, not certificate authority trust).

2. **Phase 2 (Growth)**: Integrate with a recognized CA (e.g., SSL.com's eSigner API, GlobalSign DSS) for documents requiring AdES/eIDAS compliance.
   - The architecture supports swapping the signing certificate without changing the pipeline.
   - Offer as a premium feature.

3. **Phase 3 (Enterprise)**: Support customer-provided certificates and qualified electronic signatures.

### Key Libraries

| Purpose | Library |
|---------|---------|
| X.509 / PKCS#7 | node-forge |
| PDF signature embedding | node-signpdf (@signpdf/signpdf) |
| PDF placeholder creation | @signpdf/placeholder-pdf-lib |
| Timestamp (RFC 3161) | Custom HTTP client to TSA endpoint |
| Hash computation | node:crypto (SHA-256, SHA-512) |
| Certificate storage | Filesystem or HashiCorp Vault (production) |

### Signature Verification Flow

```
Verification (any PDF reader or SafeSign API):
1. Extract PKCS#7 signature from PDF
2. Compute hash of signed byte range
3. Verify hash matches the signature's digest
4. Verify certificate chain (self-signed or CA-signed)
5. Verify timestamp token (RFC 3161)
6. Return: VALID / TAMPERED / EXPIRED / UNKNOWN_SIGNER
```

---

## 9. Deployment

### Status: **Proposed**

### Context

SafeSign needs a deployment strategy that supports local development, staging, and production environments. As a personal project by a solo developer, simplicity and cost-effectiveness are paramount. The deployment must support: the Next.js frontend, NestJS API, PostgreSQL, Redis, MinIO (dev) / S3 (prod), and background workers.

### Options Considered

#### Option A: Docker Compose (dev) + Single VPS (prod)

| Attribute | Assessment |
|-----------|------------|
| Development | Docker Compose runs all services locally: postgres, redis, minio, api, frontend, worker. One command to start everything. |
| Production | Single VPS (DigitalOcean Droplet, Hetzner, Railway) running Docker Compose or individual containers. |
| Cost | $5-20/month for a VPS. Very affordable. |
| Complexity | Low. Docker Compose is well-understood. No orchestration complexity. |
| Scaling | Vertical only (bigger VPS). Fine for initial launch and moderate traffic. |
| Downsides | Single point of failure. Manual deployment (or simple CI/CD with GitHub Actions). No auto-scaling. |

#### Option B: Managed services (Vercel + Railway/Render)

| Attribute | Assessment |
|-----------|------------|
| Frontend | Vercel for Next.js (free tier is generous, built by the same team). |
| Backend | Railway or Render for NestJS API + workers. Managed PostgreSQL and Redis included. |
| Cost | Free tiers cover development and light production. $5-25/month for moderate usage. |
| Complexity | Lowest. Push to git, auto-deploy. No Docker knowledge needed for deployment. |
| Scaling | Auto-scaling available on paid tiers. |
| Downsides | Split deployment (frontend and backend on different platforms). Cold starts on free tiers. Less control over infrastructure. Potential for vendor lock-in. |

#### Option C: Kubernetes (EKS, GKE, or self-managed)

| Attribute | Assessment |
|-----------|------------|
| Capabilities | Full orchestration, auto-scaling, self-healing, rolling deployments. |
| Downsides | Massively overkill for a solo developer personal project. Significant operational complexity. Minimum $50-100/month for managed Kubernetes. |

### Decision: **Docker Compose for all environments, with managed services as an alternative production path**

### Rationale

1. **Development**: Docker Compose with all services. `docker compose up` starts the entire stack. Hot-reload for both frontend and backend via volume mounts.

2. **Production (primary recommendation)**: Docker Compose on a single VPS.
   - **Hetzner** (best value: 4 vCPU, 8GB RAM, 80GB SSD for ~$7/month) or **DigitalOcean** ($12-24/month).
   - Caddy or Traefik as reverse proxy with automatic HTTPS (Let's Encrypt).
   - GitHub Actions for CI/CD: build Docker images, push to GitHub Container Registry, SSH deploy to VPS.
   - Backups: Automated PostgreSQL dumps to S3 via cron.

3. **Production (alternative)**: If you prefer managed services:
   - **Vercel** for Next.js frontend (free tier).
   - **Railway** for NestJS API + workers + PostgreSQL + Redis ($5-20/month).
   - **AWS S3** for document storage.
   - This path trades cost-efficiency for operational simplicity.

4. **Future scaling path**: When traffic justifies it, migrate to:
   - Separate managed PostgreSQL (Supabase, Neon, or AWS RDS).
   - Separate managed Redis (Upstash or AWS ElastiCache).
   - Container orchestration (Docker Swarm or Kubernetes) if horizontal scaling is needed.

### Docker Compose Structure

```yaml
services:
  # --- Infrastructure ---
  postgres:     # PostgreSQL 16
  redis:        # Redis 7 (BullMQ + caching)
  minio:        # S3-compatible storage (dev only)

  # --- Application ---
  api:          # NestJS API server (Fastify)
  worker:       # NestJS BullMQ worker processes
  frontend:     # Next.js (dev: dev server, prod: standalone build)

  # --- Monitoring (optional) ---
  bull-board:   # Queue monitoring dashboard

  # --- Reverse Proxy (prod) ---
  caddy:        # Automatic HTTPS, reverse proxy
```

### CI/CD Pipeline (GitHub Actions)

```
on push to main:
  1. Run tests (Jest for API, Vitest/Jest for frontend)
  2. Run linter (ESLint) and type-check (tsc)
  3. Build Docker images
  4. Push to GitHub Container Registry
  5. SSH to VPS, pull new images, docker compose up -d
  6. Run database migrations (prisma migrate deploy)
  7. Health check
```

---

## Summary: Recommended Stack

| Layer | Technology | Key Reason |
|-------|-----------|------------|
| **Frontend** | Next.js (React) + Tailwind CSS + shadcn/ui | Largest ecosystem, best PDF/signature libraries, strongest AI coding support |
| **Backend** | NestJS (Fastify adapter) + TypeScript | Full-stack TypeScript, enforced architecture, built-in OpenAPI, first-class queue support |
| **Database** | PostgreSQL (via Prisma ORM) | ACID transactions, JSONB flexibility, audit trail support, row-level security |
| **File Storage** | MinIO (dev) / AWS S3 (prod) | S3-compatible API everywhere, presigned URLs, server-side encryption |
| **Queue** | BullMQ + Redis | Retry/backoff for webhooks, delayed jobs, NestJS integration, monitoring dashboard |
| **Auth** | JWT (short-lived) + API keys | Stateless for API, scoped signing tokens, API key management for external consumers |
| **PDF Viewing** | react-pdf (PDF.js) | Gold standard browser PDF rendering |
| **PDF Modification** | pdf-lib | Create/modify PDFs, embed signatures, MIT license |
| **Digital Signatures** | node-forge + node-signpdf | PKCS#7 signatures, X.509 certificates, tamper-evident sealing |
| **Timestamps** | FreeTSA (RFC 3161) | Trusted third-party timestamps, free |
| **Deployment** | Docker Compose + VPS (Hetzner/DO) | Simple, cheap, full control, GitHub Actions CI/CD |
| **Reverse Proxy** | Caddy | Automatic HTTPS, simple config |
| **Monitoring** | Bull Board (queues) + Pino (logging) | Built-in NestJS/Fastify logging, queue visibility |

### Full TypeScript Monorepo Structure

```
safesign/
  packages/
    shared/          -- Shared types, Zod schemas, constants
  apps/
    web/             -- Next.js frontend
    api/             -- NestJS backend
  docker-compose.yml
  docker-compose.prod.yml
  .github/workflows/ -- CI/CD
  prisma/
    schema.prisma    -- Database schema
    migrations/      -- Version-controlled migrations
  docs/              -- Architecture decisions, API docs
```

### Estimated Monthly Production Cost

| Service | Cost |
|---------|------|
| VPS (Hetzner CX31) | ~$7 |
| Domain name | ~$1 |
| S3 storage (10GB) | ~$0.25 |
| FreeTSA | Free |
| Email sending (Resend, 3000/month free) | Free |
| **Total** | **~$8-10/month** |

---

## Appendix: Key Decision Principles

1. **Full-stack TypeScript**: One language across frontend, backend, and shared libraries. Eliminates context switching, enables shared validation schemas, maximizes AI coding assistant effectiveness.

2. **Open source throughout**: Every technology in the stack is open source. No vendor lock-in. No per-seat or per-document licensing fees.

3. **Start simple, scale later**: Docker Compose on a VPS is sufficient for launch and early growth. The architecture supports migrating individual services to managed offerings as needed.

4. **Compliance by architecture**: PostgreSQL ACID transactions, append-only audit tables, PKCS#7 digital signatures, and RFC 3161 timestamps provide a solid compliance foundation without over-engineering.

5. **Solo developer optimization**: NestJS enforces clean architecture even when you're the only one reviewing the code. Prisma eliminates hand-written SQL for common operations. BullMQ's NestJS integration minimizes queue boilerplate. AI coding tools work best with React/TypeScript.
