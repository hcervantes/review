
# Speaker Write-Up: BGC Tax Preparers Cloud Migration Plan

**Total runtime:** approximately 11–12 minutes at a normal speaking pace (45–60 seconds per slide).

**Delivery notes for Hector (not read aloud):**

- Slides 2–15 map one-to-one to the paper's sections; if the professor asks where something came from, cite the paper section.
- Where the script says "we" it means BGC; "I" is you as the engineer. Keep that distinction consistent.
- Pause briefly after each numbered takeaway on a slide so the audience can read the bullet.
- Bold text = words to emphasize.

---

## Slide 1 — Title: Cloud Migration Plan, BGC Tax Preparers

Good [morning/afternoon], Dr. Phillips and classmates. I'm Hector Cervantes, and this is my signature assignment for CSC-8110: a cloud migration plan and set of corporate standards for BGC Tax Preparers, a small tax preparation and bookkeeping firm. Over the next ten minutes I'll walk through why the firm is moving to the cloud, what the target platform looks like, and the standards that make that platform secure, consistent, and auditable. The short version: BGC is replacing desktop files that individuals own with cloud records that a governed platform owns.

## Slide 2 — The Business Case for Cloud

Why move at all? Today the firm runs on a fragmented desktop stack: client data in Excel workbooks, engagement documents in Word and PDF files, and financial records re-keyed by hand into tax software. Two forces make that untenable. First, demand: tax-season traffic is roughly **ten times** heavier January through April than in June, so year-round hardware sits idle most of the year. Second, accountability: a tax preparer is legally responsible for taxpayer data under IRS Publications 4557 and 1345 and the FTC Safeguards Rule. Cloud elasticity, anywhere-access, and managed resilience solve the first problem, but the second problem, security and regulatory accountability, does not go away by moving to the cloud. It has to be engineered in. That engineering is what this presentation is about.

## Slide 3 — Cloud Models and Platform Choice

First, vocabulary, so the rest of the plan is precise. Following the NIST definitions, we use **Infrastructure as a Service** for raw compute and networking, **Platform as a Service** for managed services like our PostgreSQL database, and we consume our ERP, ERPNext, as a **managed SaaS-like offering**. The deployment model is public cloud today, with a documented path to a private fallback if a client's requirements ever demand it. The point of this slide is that the platform composes these models deliberately rather than buying one product: infrastructure and the ERP are consumed as services, while the client-facing portal and API are built in-house, because the client experience and the tenancy model are the firm's differentiators.

## Slide 4 — Benefits, Threats and Controls

Every benefit on this slide maps to a business problem: elasticity converts capital expenditure into variable cost; access moves records off individual desktops; managed backup and failover give a two-person firm resilience it could never build itself; and CI/CD automation lets us ship reviewed changes in minutes. But the cloud concentrates risk. Research by Aleem and Sprott found security is the **number-one barrier** to cloud adoption, with data loss and account hijacking the most feared threats, and many providers controlling the decryption keys to customer data. So the right side of the slide is the defense-in-depth standard: TLS everywhere, least-privilege accounts, short-lived tokens, audit trails, aggressive patching, secret rotation, and, critically, testing that every control **fails closed**. Each of these is a standard, not an aspiration.

## Slide 5 — Figure 1: From Files to Platform Records

This figure is the heart of the migration. On the left, the current state: isolated spreadsheets, documents, and desktop tax software, each a *file* owned by one staff member. On the right, the target state: a Next.js portal, a NestJS API, PostgreSQL, and ERPNext, where each artifact is a *record* owned by the platform with role-based access. The core change is exactly that shift, from files to governed records, and it's what makes this a business-model event rather than an IT upgrade.

## Slide 6 — Cloud Services and Client Experience

Here is what the client actually touches. The **Next.js portal** handles document upload, return delivery, remote e-signature, bookkeeping entry, appointments, and secure messaging, bilingual in English and Spanish. The **NestJS service API** owns all integrations, billing state, and tenant-scoped business logic. **ERPNext** provides the bookkeeping engine with one isolated Company entity per client, and **PostgreSQL** plus S3-compatible object storage hold structured records and documents respectively. One deliberate choice worth noting: the ERP sits behind the API's REST boundary, so it stays swappable for another open-source ERP like Odoo without touching the portal.

## Slide 7 — Figure 2: Target Component Architecture

This figure shows how the pieces communicate. All traffic, from clients and staff, terminates at **Caddy**, which enforces TLS. The API reaches ERPNext only through its REST boundary with tenant guards, and uploaded documents land in a pending prefix in object storage and are **not** confirmed, not made client-visible, until the **ClamAV** malware scan passes. That pending-to-permanent split gives the platform one hard guarantee: no client-visible object exists that has not been scanned.

## Slide 8 — Data Management and Minimization

Now the data-management standards, which map to the assignment's ERP-and-EHR framing: the client tax record repository is the tax-domain analog to an EHR, longitudinal, access-controlled, and retention-governed. Structured records go to managed PostgreSQL; PDFs, W-2s, and receipts go to object storage, organized by client and tax year so retrieval is mechanical. The most consequential decision on this slide is **minimization**: BGC's databases never store full Social Security numbers, only the last four digits for verification. That shrinks the breach blast radius from complete identity theft to contact metadata, and it's aligned with IRS Publication 4557 and the FTC Safeguards Rule.

## Slide 9 — Multi-Tenant Isolation and Mobile Access

Because the bookkeeping platform serves multiple clients, isolation is a first-class requirement. The tenant is **always** derived from the authenticated session, never from the request. That identity is enforced twice: by the API's tenant guard, which rejects cross-tenant references with anti-enumeration 404s, and by ERPNext's own validation. Our standard requires negative cross-tenant tests, deliberate attempts to touch a foreign tenant's data, as part of the definition of done for every write endpoint, because isolation defects can hide at one validation stage and surface at another. For mobile, the standard is responsive HTTPS web rather than native apps, one hardened surface, and offline local copies are prohibited outright.

## Slide 10 — Retention, Backup and Recovery

Retention and recovery follow NIST guidance. Posted ERP financial records are **cancel-and-retain**: never deleted, only cancelled, matching accounting practice. Backup is three independent layers: database point-in-time recovery, object-storage lifecycle protection for documents, and nightly client-side-encrypted restic snapshots of configuration and secrets. And the standard I most want you to remember: a backup that has not been restored is a hypothesis, not a capability. So the firm runs a **quarterly restore drill** against documented RTO and RPO targets, with results recorded in the operations log, exactly as NIST's contingency-planning guidance and the Cybersecurity Framework's Recover function call for.

## Slide 11 — Programming Languages and Coding Standards

Language choice is deliberately boring. **TypeScript end-to-end** for all code the firm owns, one naming standard, one type-check gate before every build. SQL for PostgreSQL, and Python and JavaScript where ERPNext requires them. Standards include reviewed schema migrations that ship with the deploy, integer-cents arithmetic across service boundaries, machine-readable coded errors translated to safe user copy at the edge, and consistent naming conventions across database, API, and ERP artifacts. One language also gives AI-assisted development a single mental model, which matters on the next slide.

## Slide 12 — Algorithms and Idempotent Integration

Two representative algorithms. First, the tenant-scoped journal entry: derive the tenant from the signed session, validate the account server-side, construct a balanced entry in integer cents, then submit so ERPNext's own validation runs as a **second** isolation gate. Second, event-driven provisioning: Stripe webhooks are the pattern. The handler writes the event ID to a deduplication table first, so replays are rejected as duplicates, and provisioning runs as a tracked, resumable job; on failure the dedup row is deleted and the error re-thrown, so Stripe's retry with backoff reprocesses it safely. At-least-once delivery with idempotent effects, without the overhead of full event sourcing, which a firm this size does not yet need.

## Slide 13 — Deployment and Migration Stages

Deployment today: every service is a container on a virtual private server, with managed database and storage, reviewed CI/CD, SHA-tagged image releases, health checks, rollback markers, and a strict secrets policy. And the roadmap is staged with explicit triggers. We are deliberately **not** adopting Kubernetes yet; a single small firm's traffic does not justify cluster overhead. But the platform is Kubernetes-ready by construction: stateless containers, externalized configuration, no local-disk dependence. The documented trigger is sustained multi-office growth, and when it fires, the same images deploy to a managed cluster with no rewrite.

## Slide 14 — Applied Examples and Human Oversight

Four examples show the standards working in practice. The remote **Form 8879 signature**: identity verification with SSN last-four, a stamped PDF with a tamper-evident record, and an encrypted Practitioner PIN. Paid subscription to ERP Company provisioning: idempotent and resumable, end to end. A responsive portal serving desktop and mobile from one codebase. And the tax-software bridge, which I want to highlight: because the vendor's license prohibits automated access, our platform generates the import file and a **human preparer** performs the import. That keeps us inside the license terms, and it keeps a credentialed professional accountable for every act that touches a client's filing.

## Slide 15 — AI, Ethics and Final Takeaways

Finally, artificial intelligence, on both sides of the build. In development, AI pair-programming dramatically accelerated scaffolding and refactoring, but it shifted the work toward specifying and verifying, and it introduced a new class of defect, so the verification discipline, test the shipped artifact, trust the CI gates, never a replica, is now mandatory. In the product domain, three boundaries: no AI interaction with the licensed tax software beyond what the license authorizes, no client data to third-party AI services without data-processing terms, and AI may pre-fill but never sign, transmit, or advise. The takeaways: governed records instead of personal files, security and isolation engineered in and tested to fail closed, verified recovery, and human accountability everywhere it matters. Thank you, and I'm happy to take questions.
