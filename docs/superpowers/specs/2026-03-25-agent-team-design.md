# SafeSign Agent Team Design

## Date: 2026-03-25

## Overview

Design for a 6-agent team to support the SafeSign electronic document signing platform throughout its lifecycle — from product definition through implementation, testing, review, and documentation.

## Product Context

SafeSign is an electronic document signing platform with:
- REST API service for external applications to submit documents for signing
- Web/mobile-responsive signing UI
- Configurable signing workflows (sequential, parallel, conditional)
- Advanced e-signatures compliant with eIDAS, ESIGN Act, UETA
- Identity verification, audit trails, and tamper-evident document sealing
- Webhook/callback system for notifying originating applications
- Multi-audience: B2B, B2C, and internal enterprise use cases

## Agent Team

### 1. Product Owner (`product-owner`)
**Combined Roles**: Product Owner + UX Designer
**Purpose**: Defines what to build and ensures it serves users well
**Key Skills**: User stories, feature prioritization (MoSCoW), UX flows, accessibility review, mobile-first design
**Tools**: Read-only + web search (no code editing)
**Invoke**: `@product-owner` or via Agent tool

### 2. Architect (`architect`)
**Combined Roles**: System Architect + Technical Researcher
**Purpose**: Designs systems and researches technical options
**Key Skills**: System architecture, tech stack evaluation, API design, security architecture, compliance architecture, web research
**Tools**: Read-only + web search + bash (analysis commands)
**Invoke**: `@architect` or via Agent tool

### 3. Lead Developer (`lead-developer`)
**Combined Roles**: Lead Developer (standalone)
**Purpose**: Writes production code and sets coding standards
**Key Skills**: Full-stack implementation, project structure, coding patterns, database schemas, API endpoints
**Tools**: Full implementation access (Read, Write, Edit, Bash)
**Invoke**: `@lead-developer` or via Agent tool

### 4. Reviewer (`reviewer`)
**Combined Roles**: Code Reviewer + Security Expert
**Purpose**: Reviews code for quality, security, and compliance
**Key Skills**: OWASP Top 10 review, compliance verification, performance review, accessibility review
**Tools**: Read-only (never edits code directly)
**Invoke**: `@reviewer` or via Agent tool

### 5. Doc Writer (`doc-writer`)
**Combined Roles**: Documentation Writer (standalone)
**Purpose**: Creates clear, useful documentation for all audiences
**Key Skills**: API docs (OpenAPI), user guides, ADRs, README, compliance docs, changelog
**Tools**: Read + Write/Edit (documentation files only)
**Invoke**: `@doc-writer` or via Agent tool

### 6. QA Engineer (`qa-engineer`)
**Combined Roles**: QA Engineer (standalone)
**Purpose**: Ensures quality through testing and compliance verification
**Key Skills**: Test strategy, unit/integration/E2E tests, compliance test scenarios, performance testing, accessibility testing
**Tools**: Full access for writing tests (Read, Write, Edit, Bash)
**Invoke**: `@qa-engineer` or via Agent tool

## Workflow

Typical feature development flow:

1. **Product Owner** defines user stories and acceptance criteria
2. **Architect** designs the technical approach and makes tech decisions
3. **Lead Developer** implements the feature
4. **QA Engineer** writes and runs tests
5. **Reviewer** reviews code for quality, security, and compliance
6. **Doc Writer** documents the feature

Agents can be invoked individually or in parallel for independent tasks.

## Design Decisions

- **6 agents instead of 8**: Combined PO+UX (user-centric decisions belong together) and Reviewer+Security (security is best caught during code review). Added QA Engineer (testing was unrepresented).
- **Read-only for Reviewer**: Separation of concerns — reviewer identifies issues, developer fixes them.
- **All agents share SafeSign context**: Every agent has the product context baked into its system prompt so it can make domain-informed decisions.
- **Sonnet model for all agents**: Good balance of speed and capability for sub-agent tasks.
