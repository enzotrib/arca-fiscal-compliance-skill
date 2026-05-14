---
name: arca-fiscal-compliance
description: Guide Argentine AFIP/ARCA fiscal compliance — invoices, credit/debit notes, CAE, WSFE/WSAA, CbtesAsoc, validation, audit. Activate on any mention of factura electrónica, ARCA, AFIP, or tax invoicing.
---

<!-- Extended description for Claude Code (no char limit):
Use when designing, reviewing, or implementing Argentine fiscal documents for AFIP/ARCA electronic invoicing systems. Covers invoices, credit notes, debit notes, CAE/CAEA issuance, WSFE/WSAA integration, immutable fiscal fields, associated vouchers (CbtesAsoc), frontend form locking, backend validation, idempotency, audit trails, voucher type codes, and compliance-oriented PRDs or QA checklists. Trigger this skill whenever the user mentions AFIP, ARCA, factura electrónica, nota de crédito, nota de débito, CAE, CAEA, wsfev1, wsfe, wsaa, CbtesAsoc, comprobante fiscal, punto de venta electrónico, or any Argentine tax invoicing topic, even if they don't explicitly ask for compliance guidance.
-->

# ARCA Fiscal Compliance

## Purpose

Use this skill when working on software that creates, edits, authorizes, displays, audits, or tests Argentine fiscal vouchers under AFIP/ARCA rules. Treat it as a product and engineering guardrail: fiscal documents are legal records, so UI convenience must never weaken backend integrity.

This skill is technology-agnostic. Apply it to the architecture in front of you, whether the project uses PHP, JavaScript, Python, Java, .NET, Ruby, Go, a low-code platform, or another stack. All pseudocode, patterns, and examples are intentionally language-neutral.

This skill is not legal or accounting advice. When a decision depends on current regulation, verify against official ARCA documentation and tell the user what was verified.

## Official Documentation

Always prefer these official sources over cached, third-party, or local copies. Confirm the version before production changes.

| Resource | URL |
|---|---|
| Portal Web Services SOAP (hub) | <https://www.afip.gob.ar/ws/> |
| Factura electrónica — WS documentation & developer manuals | <https://www.afip.gob.ar/ws/documentacion/ws-factura-electronica.asp> |
| Manual del desarrollador wsfev1 (PDF, current v4.1) | <https://www.afip.gob.ar/ws/documentacion/manuales/manual-desarrollador-ARCA-COMPG-v4-0.pdf> |
| Manual del desarrollador wsmtxca (PDF, current v0.25.4) | <https://www.afip.gob.ar/ws/documentacion/manuales/Web-Service-MTXCA-v25.pdf> |
| Especificación técnica WSAA (PDF, auth & certificates) | <https://www.afip.gob.ar/ws/wsaa/especificacion_tecnica_wsaa_1.2.2.pdf> |
| Certificados digitales (testing & producción) | <https://www.afip.gob.ar/ws/documentacion/certificados.asp> |
| Arquitectura general WS (flujo WSAA → WSN) | <https://www.afip.gob.ar/ws/documentacion/arquitectura-general.asp> |
| Tablas del sistema (tipos comprobante, IVA, monedas, etc.) | <https://www.afip.gob.ar/fe/ayuda/tablas.asp> |
| Ayuda factura electrónica — WebService | <https://www.afip.gob.ar/fe/ayuda/webservice.asp> |
| Homologación externa (testing) | <https://www.afip.gob.ar/ws/documentacion/homologacion-externa.asp> |
| Emisión y autorización — consideraciones | <https://www.afip.gob.ar/fe/emision-autorizacion/consideraciones.asp> |
| Acciones para consumir un WS de Factura Electrónica (PDF) | <https://www.afip.gob.ar/fe/documentos/AccionesarealizarparaconsumirunWebservicedeFacturaElectr.pdf> |

> **Note on domains:** `arca.gob.ar` and `afip.gob.ar` currently redirect to each other. This skill uses `afip.gob.ar` URLs because they resolve consistently. If a redirect changes in the future, verify the canonical domain.

## First Steps

1. Identify the fiscal flow: invoice, credit note, debit note, cancellation/adjustment, CAE/CAEA request, certificate/authentication, listing, PDF/rendering, or QA.
2. Locate the project's fiscal module, domain entities, services/use cases, persistence schema, frontend forms, API validation layer, integration clients, audit logging, and tests.
3. Check whether the task depends on ARCA's current rules. If yes, consult the official URLs above and the current manual version. If network access is unavailable, state the limitation clearly.
4. Load the detailed rules only if needed: [references/arca-fiscal-rules.md](references/arca-fiscal-rules.md).

## Core Rules

- An ARCA-authorized voucher is immutable inside the application.
- A credit note or debit note must reference the original authorized voucher through associated voucher data (`CbtesAsoc`).
- Fields inherited from the original voucher are read-only in the UI and authoritative in the backend.
- Never trust fiscal fields from the browser or client app when they can be derived from an existing authorized voucher.
- `readonly` or disabled frontend controls are UX only; backend validation and domain rules are the real compliance boundary.
- Store raw ARCA responses (SOAP/XML or REST payloads) for authorized and rejected attempts.
- Preserve idempotency around order-to-invoice and retry flows.
- Do not delete authorized fiscal records. Correct them through fiscal documents such as credit notes, where allowed.

## Voucher Type Codes (Common)

These are the most common codes used with `wsfev1`. For the full table, query `FEParamGetTiposCbte` or consult the official tables page.

| Code | Description | Letter |
|------|-------------|--------|
| 1 | Factura A | A |
| 2 | Nota de Débito A | A |
| 3 | Nota de Crédito A | A |
| 6 | Factura B | B |
| 7 | Nota de Débito B | B |
| 8 | Nota de Crédito B | B |
| 11 | Factura C | C |
| 12 | Nota de Débito C | C |
| 13 | Nota de Crédito C | C |
| 51 | Factura M | M |
| 52 | Nota de Débito M | M |
| 53 | Nota de Crédito M | M |

The mapping matters for note generation: a note must use the code that matches the original invoice's letter.

## Credit Note Workflow

When implementing or reviewing a credit note generated from an invoice:

1. Allow the action only from an authorized invoice.
2. Ensure the note type matches the invoice letter:
   - Factura A (1) → Nota de Crédito A (3)
   - Factura B (6) → Nota de Crédito B (8)
   - Factura C (11) → Nota de Crédito C (13)
   - Factura M (51) → Nota de Crédito M (53)
3. Copy fiscal receiver and voucher data from the original invoice, not from user input.
4. Lock or hide inherited fields in the UI: receiver document, receiver name, concept, currency, exchange rate, associated voucher type, point of sale, number, and original line items when present.
5. Let users provide only fields that are legitimate business inputs: date within allowed range, reason, and amount/items to credit if partial notes are supported.
6. Validate in the backend that accumulated authorized credit notes do not exceed the original invoice total.
7. Send WSFE `CbtesAsoc` using stored original voucher data.
8. Persist CAE, CAE expiration, assigned number, status, environment, and raw response.

## Debit Note Workflow

When debit notes are in scope:

1. Apply the same associated-voucher rules as credit notes.
2. Ensure the note type matches the invoice letter:
   - Factura A (1) → Nota de Débito A (2)
   - Factura B (6) → Nota de Débito B (7)
   - Factura C (11) → Nota de Débito C (12)
   - Factura M (51) → Nota de Débito M (52)
3. Debit notes increase the amount owed. Validate that the business justification is captured.
4. If debit notes are out of product scope, hide the action in the UI and reject the request in the backend. Make this an explicit product decision, not an implicit omission.

## Architecture Mapping

Apply these rules to common layers, regardless of framework:

- **Domain/entity layer**: stores fiscal vouchers, authorization status, associated voucher links, CAE data, immutable fields, and audit metadata.
- **Application/service layer**: derives note data from authorized originals, validates transitions, prevents duplicates, and orchestrates ARCA calls.
- **API/request layer**: validates request shape and permissions, but does not become the source of truth for inherited fiscal fields.
- **Integration/client layer**: builds WSAA/WSFE requests, parses ARCA responses, stores raw results, and handles retries carefully.
- **UI layer**: communicates what can and cannot be changed, but never acts as the only enforcement point.
- **Test layer**: covers tampered payloads, repeated submits, rejected ARCA responses, and accumulated credit-note totals.

## Backend Review Checklist

Look for these issues and fix them before relying on UI behavior:

- API validators accept sensitive fiscal fields for notes without reconstructing them from the associated authorized voucher.
- Application services/use cases create vouchers directly from request data for note flows.
- Associated voucher fields can be spoofed through API payload manipulation.
- Notes can be created from pending, rejected, deleted, or non-invoice vouchers.
- Credit note type can mismatch the original invoice letter.
- Authorized vouchers can be edited, deleted, or soft-deleted through generic CRUD paths.
- CAE retry logic can create duplicate pending vouchers or skip consulting the latest authorized number (`FECompUltimoAutorizado`).
- ARCA `Errors`, `Observaciones`, and raw SOAP/XML responses are not persisted.
- Voucher numbering does not use `FECompUltimoAutorizado` to determine the next number, risking gaps or duplicates.

## Frontend Review Checklist

For forms and tables:

- Show credit-note actions only on authorized invoices.
- Do not expose debit notes if they are out of product scope.
- Present the original invoice as the source of truth.
- Use disabled/readonly controls for inherited fiscal fields.
- Avoid free-text entry for associated voucher fields when the original voucher exists in the system.
- Use business-facing messages, with technical ARCA details available for support.

## Output Expectations

When using this skill, produce one of these concrete outcomes:

- A code change that enforces fiscal integrity.
- A PRD or protocol section with acceptance criteria.
- A code review with risks ordered by severity.
- A QA checklist covering UI, backend, ARCA rejection, idempotency, and tampered payloads.
- A concise implementation plan with exact files and validation steps.

Always call out uncertainty around current ARCA rules and recommend verification against the official documentation URLs listed above before production release.
