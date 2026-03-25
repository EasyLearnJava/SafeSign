# SafeSign MVP User Stories

> **Version:** 1.0
> **Last updated:** 2026-03-25
> **Methodology:** MoSCoW prioritisation within each epic. MVP scope = Must Have only.

---

## Personas

| Persona | Description |
|---|---|
| **API Consumer** | Developer at an external application integrating with SafeSign's REST API to submit documents for signing. |
| **Signer** | End-user (customer, employee, counterparty) who receives, reviews, and signs a document. |
| **Admin** | Internal user who configures signing workflows, manages API keys, and monitors platform health. |
| **Auditor** | Compliance reviewer who inspects audit trails, signature validity, and tamper-evidence records. |

---

## Epic 1 — Document Submission (API)

### US-1.1: Submit a PDF for signing via API

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer

> As an **API Consumer**, I want to upload a PDF and specify one or more signers so that the signing workflow is initiated without manual intervention.

**Acceptance Criteria**

```gherkin
Given I have a valid API key and a PDF file (<=20 MB)
When I POST to /api/v1/documents with the PDF and a signers list (name, email per signer)
Then the system returns 201 with a document ID and status "pending"
And each listed signer is queued to receive a signing invitation.

Given I submit a request missing required fields (PDF or signers)
When the API processes the request
Then it returns 400 with a descriptive validation error.

Given I submit a request with an invalid or expired API key
When the API processes the request
Then it returns 401 Unauthorized.
```

---

### US-1.2: Receive document status via webhook callback

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer

> As an **API Consumer**, I want to register a webhook URL when submitting a document so that my application is notified when the signing flow completes or fails.

**Acceptance Criteria**

```gherkin
Given I include a callback_url in my document submission request
When all signers have completed signing
Then the system sends an HTTP POST to my callback_url with the document ID, status "completed", and a download URL for the signed PDF.

Given a signer declines to sign
When the document status changes to "declined"
Then the system sends a callback with status "declined" and the decliner's identity.

Given the callback delivery fails (non-2xx response)
When the system retries
Then it retries up to 3 times with exponential backoff (1 min, 5 min, 30 min).
```

---

### US-1.3: Retrieve document status and download signed PDF via API

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer

> As an **API Consumer**, I want to poll for document status and download the completed signed PDF so that I can handle cases where my webhook endpoint was unreachable.

**Acceptance Criteria**

```gherkin
Given a document has been submitted with a valid document ID
When I GET /api/v1/documents/{id}
Then the system returns the current status, signer statuses, and timestamps.

Given a document has status "completed"
When I GET /api/v1/documents/{id}/download
Then the system returns the signed PDF with a tamper-evident seal.

Given a document has status "pending"
When I attempt to download it
Then the system returns 409 Conflict indicating signing is not yet complete.
```

---

### US-1.4: Authenticate with API keys

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer, Admin

> As an **API Consumer**, I want to authenticate using an API key so that only authorised applications can submit documents.

**Acceptance Criteria**

```gherkin
Given I am an Admin
When I navigate to the API Keys section in the admin dashboard
Then I can generate a new API key and see it displayed once for copying.

Given an API Consumer includes a valid API key in the Authorization header
When any API endpoint is called
Then the request is authenticated and processed.

Given an API key has been revoked by an Admin
When an API Consumer uses that key
Then the system returns 401 Unauthorized.
```

---

## Epic 2 — Signer Experience

### US-2.1: Receive a signing invitation via email

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to receive an email with a secure link to the document so that I can access it without needing an account.

**Acceptance Criteria**

```gherkin
Given a document has been submitted with my email as a signer
When the system processes the submission
Then I receive an email containing a unique, time-limited signing link (valid for 7 days).

Given the signing link has expired
When I click it
Then I see a clear message that the link has expired and instructions to request a new one.

Given the signing link is valid
When I click it
Then I am taken directly to the document review page without needing to log in.
```

---

### US-2.2: Review the document before signing

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to view the full PDF document in my browser (desktop and mobile) so that I know exactly what I am signing.

**Acceptance Criteria**

```gherkin
Given I have opened a valid signing link
When the document review page loads
Then I can see every page of the PDF rendered in the browser.

Given I am on a mobile device
When I view the document
Then the viewer is responsive and I can pinch-to-zoom and scroll through pages.

Given the document has multiple pages
When I am reviewing it
Then I can navigate between pages and see my current page number out of total pages.
```

---

### US-2.3: Apply an electronic signature

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to sign the document by typing my name so that I can complete the signing process quickly and legally.

**Acceptance Criteria**

```gherkin
Given I have reviewed the document and clicked "Sign"
When the signature modal appears
Then I can type my full name to generate a signature.

Given I have entered my name and confirmed
When I click "Apply Signature"
Then my typed-name signature is applied, I see a confirmation screen, and the document status updates to reflect my signature.

Given I am the last required signer
When I apply my signature
Then the document status transitions to "completed" and the callback is triggered.
```

---

### US-2.4: Decline to sign a document

**Priority:** P1-High | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to decline to sign and provide a reason so that the requesting party knows I will not be signing.

**Acceptance Criteria**

```gherkin
Given I am on the document review page
When I click "Decline"
Then I am prompted to enter an optional reason for declining.

Given I confirm the decline action
When the system processes it
Then the document status changes to "declined", remaining signers are not contacted, and a callback is sent to the originating application.
```

---

### US-2.5: Agree to e-signature consent disclosure

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to see and accept an e-signature consent disclosure before signing so that my signature is legally valid under ESIGN Act and UETA.

**Acceptance Criteria**

```gherkin
Given I have opened the signing link for the first time
When the document review page loads
Then a consent disclosure is presented explaining that I am agreeing to use electronic signatures.

Given I have not accepted the consent disclosure
When I attempt to sign
Then the system prevents me from applying a signature until I accept.

Given I accept the consent disclosure
When I proceed
Then my acceptance is recorded in the audit trail with a timestamp.
```

---

## Epic 3 — Signed Document Storage

### US-3.1: Store signed documents with tamper-evident seals

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer, Auditor

> As an **API Consumer**, I want signed documents to be stored with a tamper-evident seal so that any post-signing modification is detectable.

**Acceptance Criteria**

```gherkin
Given all signers have completed signing
When the system finalises the document
Then a cryptographic hash (SHA-256) of the signed PDF is computed and stored alongside the document.

Given a signed document is downloaded
When a recipient verifies the hash
Then the hash matches the downloaded file, confirming no tampering occurred.

Given someone modifies the stored PDF
When the integrity check runs
Then the hash mismatch is detected and flagged.
```

---

### US-3.2: Retain signed documents for a configurable period

**Priority:** P1-High | **MoSCoW:** Must Have | **Audience:** Admin, Auditor

> As an **Admin**, I want signed documents to be retained for a minimum period (default 7 years) so that we meet regulatory retention requirements.

**Acceptance Criteria**

```gherkin
Given a document has been completed and stored
When the retention period has not elapsed
Then the document cannot be deleted by any user or automated process.

Given the default retention period is configured as 7 years
When an Admin views storage settings
Then the retention period is displayed and can be adjusted (minimum 1 year).
```

---

## Epic 4 — Audit Trail

### US-4.1: Generate a complete audit trail for each document

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Auditor, API Consumer

> As an **Auditor**, I want every action on a document to be recorded in an immutable audit trail so that I can verify the signing process was legitimate and compliant.

**Acceptance Criteria**

```gherkin
Given a document has been submitted
When any event occurs (submitted, email sent, email opened, document viewed, consent accepted, signed, declined, completed, downloaded)
Then an audit entry is recorded with: event type, actor (email/IP), timestamp (UTC), and user agent.

Given a document has been completed
When I GET /api/v1/documents/{id}/audit-trail
Then I receive a chronological list of all events with the above fields.

Given an audit entry has been recorded
When any attempt is made to modify or delete it
Then the system prevents the modification and the trail remains immutable.
```

---

### US-4.2: Download an audit trail certificate

**Priority:** P1-High | **MoSCoW:** Must Have | **Audience:** Auditor, API Consumer

> As an **Auditor**, I want to download a human-readable audit trail certificate (PDF) so that I can attach it to compliance records.

**Acceptance Criteria**

```gherkin
Given a document has status "completed" or "declined"
When I GET /api/v1/documents/{id}/audit-trail/certificate
Then the system returns a PDF summarising all audit events, signer identities, timestamps, IP addresses, and the document hash.
```

---

## Epic 5 — Signing Workflow

### US-5.1: Support sequential signing order

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** API Consumer

> As an **API Consumer**, I want to specify a sequential signing order so that signers are invited one at a time in the order I define.

**Acceptance Criteria**

```gherkin
Given I submit a document with signers listed in a specific order and signing_order set to "sequential"
When the document is created
Then only the first signer receives an invitation email.

Given the first signer completes signing
When their signature is recorded
Then the next signer in the sequence receives their invitation email.

Given any signer in the sequence declines
When the decline is processed
Then subsequent signers are not invited and the document is marked "declined".
```

---

### US-5.2: Support parallel signing

**Priority:** P1-High | **MoSCoW:** Must Have | **Audience:** API Consumer

> As an **API Consumer**, I want to specify parallel signing so that all signers receive invitations simultaneously and can sign in any order.

**Acceptance Criteria**

```gherkin
Given I submit a document with signing_order set to "parallel"
When the document is created
Then all signers receive invitation emails simultaneously.

Given one signer completes signing while others have not
When their signature is recorded
Then the document status remains "in_progress" until all signers complete.
```

---

## Epic 6 — Admin & Configuration

### US-6.1: Manage API keys via admin dashboard

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Admin

> As an **Admin**, I want to create, view, and revoke API keys from a dashboard so that I can control which applications access SafeSign.

**Acceptance Criteria**

```gherkin
Given I am logged in as an Admin
When I navigate to Settings > API Keys
Then I see a list of all active and revoked API keys with creation dates and labels.

Given I click "Generate New Key"
When the key is created
Then it is displayed once for copying and cannot be retrieved again.

Given I click "Revoke" on an active key
When I confirm the action
Then the key is immediately invalidated and all subsequent API calls with that key return 401.
```

---

### US-6.2: Admin login with email and password

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Admin

> As an **Admin**, I want to log in with email and password so that I can access the admin dashboard securely.

**Acceptance Criteria**

```gherkin
Given I am a registered Admin
When I enter valid credentials on the login page
Then I am authenticated and redirected to the admin dashboard.

Given I enter invalid credentials
When I submit the login form
Then I see a generic error message ("Invalid email or password") that does not reveal which field is wrong.

Given I am not authenticated
When I attempt to access any admin route
Then I am redirected to the login page.
```

---

## Epic 7 — Email Notifications

### US-7.1: Notify signers via email

**Priority:** P0-Critical | **MoSCoW:** Must Have | **Audience:** Signer

> As a **Signer**, I want to receive clear email notifications so that I know when action is needed and when signing is complete.

**Acceptance Criteria**

```gherkin
Given I am listed as a signer and it is my turn (or signing is parallel)
When the system processes the signing invitation
Then I receive an email with the document title, requester name, and a "Review & Sign" button linking to the signing page.

Given I have completed signing
When all signers have signed
Then I receive a completion email with a link to download the signed PDF.

Given a signer declines
When the document is marked "declined"
Then all signers who previously signed are notified that the document was declined.
```

---

## Summary: MoSCoW Classification

### Must Have (MVP)

| ID | Story | Priority |
|---|---|---|
| US-1.1 | Submit PDF via API | P0 |
| US-1.2 | Webhook callback on completion | P0 |
| US-1.3 | Poll status and download signed PDF | P0 |
| US-1.4 | API key authentication | P0 |
| US-2.1 | Signing invitation email | P0 |
| US-2.2 | Document review in browser | P0 |
| US-2.3 | Type-to-sign | P0 |
| US-2.4 | Decline to sign | P1 |
| US-2.5 | E-signature consent disclosure | P0 |
| US-3.1 | Tamper-evident storage | P0 |
| US-3.2 | Document retention | P1 |
| US-4.1 | Audit trail | P0 |
| US-4.2 | Audit trail certificate | P1 |
| US-5.1 | Sequential signing | P0 |
| US-5.2 | Parallel signing | P1 |
| US-6.1 | API key management | P0 |
| US-6.2 | Admin login | P0 |
| US-7.1 | Signer email notifications | P0 |

### Should Have (post-MVP)

- Draw-to-sign and image upload signature options
- SMS/OTP identity verification before signing
- Conditional signing workflows (sign if field X > Y)
- Custom email branding and templates
- Bulk document submission (batch API)
- Signer authentication via SSO

### Could Have (future)

- In-person signing mode (kiosk)
- Advanced eIDAS qualified electronic signatures (QES)
- Template management for reusable documents
- Signing field placement (drag-and-drop)
- Multi-language support
- Mobile native apps

### Won't Have (not planned)

- Document authoring/editing within SafeSign
- Payment collection at signing
- CRM integration (build via API instead)
