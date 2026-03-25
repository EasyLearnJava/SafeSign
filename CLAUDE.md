# SafeSign

Electronic document signing platform — API service + web/mobile signing UI.

## Agent Team

This project uses 6 specialized agents in `.claude/agents/`:

| Agent | Role | Invoke |
|-------|------|--------|
| `product-owner` | Product Owner + UX Designer | `@product-owner` |
| `architect` | System Architect + Researcher | `@architect` |
| `lead-developer` | Lead Developer | `@lead-developer` |
| `reviewer` | Code Reviewer + Security Expert | `@reviewer` |
| `doc-writer` | Documentation Writer | `@doc-writer` |
| `qa-engineer` | QA Engineer | `@qa-engineer` |

## Product Context

- REST API for external apps to submit documents for e-signing
- Configurable signing workflows (sequential, parallel, conditional)
- Advanced e-signatures: eIDAS, ESIGN Act, UETA compliant
- Identity verification, audit trails, tamper-evident sealing
- Webhooks/callbacks to originating applications
- Mobile-responsive signing experience
- Multi-audience: B2B, B2C, internal
