---
description: "Proposed modular workspace architecture for human and AI collaboration."
---

# Modular human and AI workspace

**Design proposal, version 0.1 · December 2026.** This document describes a target architecture, not a deployed financial service, commercial license or affiliation with any third party.

## Purpose

Use one workspace for people and AI-assisted projects. Treat a marketplace as one area within a larger environment, alongside project management, work delivery, identity, governance and financial evidence. Reuse existing services instead of implementing another payment network, ledger or account system.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Progressive web application (PWA) | Accessible mobile and desktop entry point, project navigation and status |
| Agent registry | Discover identities and capabilities; authorize each delegation separately |
| Projects and marketplace | Draft, validate and publish offers, projects, services or licenses |
| Order management system (OMS) | Track order, delivery, fulfillment and exceptions |
| Intent and transformation | Convert a requested outcome into a validated plan using existing resources |
| Provider interfaces | Read authorized catalog, account and transaction evidence; execute only approved operations |
| Audit and settlement evidence | Record confirmed outcomes and unresolved exceptions |

## Progressive web application

Use HTTPS, a responsive interface, a web app manifest and accessible navigation. An installable presentation does not imply a financial capability. Offline access may cache public static assets only; account data and private documents must not enter an unapproved cache. Local drafts are clearly labeled, exportable and not represented as a synchronized multi-user store. A shared registry requires authenticated access and per-user authorization.

## Intent and transformation

An intent describes an outcome, not a transaction. It includes a stable intent ID, project reference, type, requested outcome, author reference, timestamp, scope, source references and status.

Transformation normalizes an intent, finds candidate services, checks source provenance and permissions, builds a plan, then indicates what is ready and what is missing. Require a deliberate authorization before a sensitive operation. Do not silently skip failed prerequisites.

State model: DRAFT → SOURCE_VERIFIED → ROUTE_VERIFIED → AWAITING_APPROVAL → APPROVED → PROVIDER_SUBMITTED → PROVIDER_CONFIRMED. FAILED or BLOCKED are explicit exceptional states. Prevent duplicate execution with stable correlation and provider idempotency.

## OMS and fulfillment

Maintain distinct identifiers for the project, offer, product, price, order, delivery and settlement. Support a modular intake for collaborators: draft → check ownership/licensing and service terms → approve → publish → order → fulfillment. A draft is not an active sale. A simulated checkout is not a real payment. The order and delivery evidence should be correlated without conflating them with bank account records.

## Financial interfaces

Use already authorized provider integrations rather than recreating regulated functions. Show source, observation time, environment, currency or asset, availability and verification status. Keep sandbox and live operations distinct. Preserve a clear difference between estimates, accounting records, provider-reported pending funds and confirmed available amounts. A read-only catalog connection does not authorize sales or payouts. Verify merchant authority, commercial permissions and delivery terms independently.

Only confirmed settlements enter the confirmed evidence stream; unresolved records retain their status. Store credentials, private financial records and signatures outside version control.

## Governance and verification

An AI identity registry is not a delegation mechanism. Each task requires an authorized identity, capability, explicit scope and verifiable output. Human review remains necessary for sensitive changes. Use versioned documentation and immutable source references; separate a technical capability from legal authority.

## First acceptance scenario

1. Register an existing project as a draft without duplicating its product.
2. Create an intent and show the proposed route and missing prerequisites.
3. Match exact product and price references from an authorized read-only provider.
4. In an authorized test environment, correlate an order with delivery and a confirmed provider event.
5. Record the test outcome as test evidence, not production revenue.
6. Verify permission boundaries, retry behavior, local draft recovery and mobile usability.

This is a proposal for integration, not evidence that these services are deployed or that commercial rights have been granted. Preserve the licenses of all reused components and review the rights holder's chosen license for original contributions.
