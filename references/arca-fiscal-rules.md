# ARCA Fiscal Rules Reference

## When To Use This Reference

Read this file when implementing or reviewing fiscal documents, credit notes, debit notes, CAE/CAEA issuance, associated vouchers, backend validation, WSAA authentication, or PRDs for Argentine AFIP/ARCA electronic invoicing systems.

## Official Sources (Canonical)

Always prefer the official URLs below. If a page is unreachable, state the limitation; do not fall back to outdated cached copies silently.

### Portal & Architecture
- Portal Web Services SOAP: <https://www.afip.gob.ar/ws/>
- Arquitectura general (WSAA → WSN flow): <https://www.afip.gob.ar/ws/documentacion/arquitectura-general.asp>
- Catálogo de WS de negocio: <https://www.afip.gob.ar/ws/documentacion/catalogo.asp>

### Factura Electrónica — Developer Manuals
- WS documentation hub (all manuals listed): <https://www.afip.gob.ar/ws/documentacion/ws-factura-electronica.asp>
- **wsfev1** (Comprobantes A, B, C, M sin detalle de ítem) — Manual v4.1: <https://www.afip.gob.ar/ws/documentacion/manuales/manual-desarrollador-ARCA-COMPG-v4-0.pdf>
- **wsmtxca** (Comprobantes A, B con detalle de ítems) — Manual v0.25.4: <https://www.afip.gob.ar/ws/documentacion/manuales/Web-Service-MTXCA-v25.pdf>
- **wsfexv1** (Comprobantes E, exportación) — Manual v3.1.1: <https://arca.gob.ar/ws/documentacion/manuales/WSFEX-Manualparaeldesarrollador_V3.1.1_ARCA.pdf>
- **wsbfev1** (Bonos Fiscales Electrónicos) — Manual v3.0: <https://www.afip.gov.ar/ws/documentacion/manuales/WSBFEV1-ManualParaElDesarrollador_ARCA_V3_0.pdf>

### Authentication & Certificates
- Especificación técnica WSAA v1.2.2 (PDF): <https://www.afip.gob.ar/ws/wsaa/especificacion_tecnica_wsaa_1.2.2.pdf>
- WSAA documentation page: <https://www.afip.gob.ar/ws/documentacion/wsaa.asp>
- Certificados digitales (testing & producción): <https://www.afip.gob.ar/ws/documentacion/certificados.asp>

### Testing & Homologación
- Homologación externa: <https://www.afip.gob.ar/ws/documentacion/homologacion-externa.asp>
- Acciones para consumir un WS de FE (PDF): <https://www.afip.gob.ar/fe/documentos/AccionesarealizarparaconsumirunWebservicedeFacturaElectr.pdf>

### Tables & Parametric Data
- Tablas del sistema (tipos comprobante, IVA, monedas, conceptos, etc.): <https://www.afip.gob.ar/fe/ayuda/tablas.asp>
- Ayuda factura electrónica — WebService: <https://www.afip.gob.ar/fe/ayuda/webservice.asp>
- Emisión y autorización — consideraciones: <https://www.afip.gob.ar/fe/emision-autorizacion/consideraciones.asp>

> **Domain note:** `arca.gob.ar` and `afip.gob.ar` currently redirect to each other. This reference uses `afip.gob.ar` for consistency. Verify the canonical domain if behavior changes.

## Product Principles

1. Fiscal records are append-only once authorized.
2. Corrections must be new fiscal documents, not destructive edits.
3. UI locking improves clarity but does not provide security.
4. Backend derivation is mandatory for fields that originate from an authorized voucher.
5. Audit data must survive user mistakes, retries, and ARCA rejections.

## Voucher Type Codes

Common codes used with `wsfev1`. For the full and current table, query `FEParamGetTiposCbte` at runtime or download the official XLS from the tables page.

### Invoices
| Code | Description |
|------|-------------|
| 1    | Factura A |
| 6    | Factura B |
| 11   | Factura C |
| 51   | Factura M |
| 19   | Factura E (exportación, via wsfexv1) |

### Credit Notes
| Code | Description | Matches Invoice |
|------|-------------|-----------------|
| 3    | Nota de Crédito A | Factura A (1) |
| 8    | Nota de Crédito B | Factura B (6) |
| 13   | Nota de Crédito C | Factura C (11) |
| 53   | Nota de Crédito M | Factura M (51) |

### Debit Notes
| Code | Description | Matches Invoice |
|------|-------------|-----------------|
| 2    | Nota de Débito A | Factura A (1) |
| 7    | Nota de Débito B | Factura B (6) |
| 12   | Nota de Débito C | Factura C (11) |
| 52   | Nota de Débito M | Factura M (51) |

### Letter Matching Rule

Notes MUST match the letter of the original invoice. The backend must enforce this mapping; the UI should only offer the correct note type.

```text
INVOICE_TO_CREDIT_NOTE = {
    1  -> 3,    // A -> NC A
    6  -> 8,    // B -> NC B
    11 -> 13,   // C -> NC C
    51 -> 53,   // M -> NC M
}

INVOICE_TO_DEBIT_NOTE = {
    1  -> 2,    // A -> ND A
    6  -> 7,    // B -> ND B
    11 -> 12,   // C -> ND C
    51 -> 52,   // M -> ND M
}
```

## Immutable Fields After Authorization

Once a voucher has CAE/CAEA authorization, the application must treat these as read-only:

- voucher type (CbteTipo)
- point of sale (PtoVta)
- voucher number (CbteDesde / CbteHasta)
- date (CbteFch)
- receiver document type and number (DocTipo, DocNro)
- receiver name or business name
- concept (Concepto)
- currency and exchange rate (MonId, MonCotiz)
- net amount, exempt amount, non-taxable amount, VAT amount, total amount
- VAT aliquot/details (Iva array)
- tributes (Tributos array)
- associated voucher references (CbtesAsoc)
- CAE and CAE expiration (CodAutorizacion, FchVto)
- ARCA environment (homologación / producción)
- raw authorization response

## WSAA Authentication Flow

Before calling any business WS (wsfev1, wsmtxca, etc.), the application must authenticate via WSAA:

```text
1. Build a TRA (Login Ticket Request) XML specifying the target WSN service name
2. Sign the TRA with the X.509 certificate using CMS/PKCS#7
3. Call WSAA LoginCMS method with the signed CMS
4. Receive a TA (Ticket de Acceso) with Token and Sign
5. Include Token and Sign in every subsequent WSN call via the Auth header
6. Cache the TA until expiry (currently 12 hours); do not re-authenticate on every call
```

Key implementation details:
- Testing WSDL: `https://wsaahomo.afip.gov.ar/ws/services/LoginCms?wsdl`
- Production WSDL: `https://wsaa.afip.gov.ar/ws/services/LoginCms?wsdl`
- The service name for wsfev1 is `wsfe` (not `wsfev1`).
- Certificates for testing are managed via WSASS (Autoservicio de Acceso a APIs de Homologación).
- Certificates for production are managed via "Administración de Certificados Digitales" in the ARCA portal.

## WSFE Endpoints (wsfev1)

| Environment | WSDL |
|---|---|
| Homologación (testing) | `https://wswhomo.afip.gov.ar/wsfev1/service.asmx?WSDL` |
| Producción | `https://servicios1.afip.gov.ar/wsfev1/service.asmx?WSDL` |

### Key Methods
- `FECAESolicitar` — Authorize voucher(s) and obtain CAE.
- `FECompUltimoAutorizado` — Get last authorized voucher number for a point of sale and voucher type. Always use this before assigning the next number.
- `FEParamGetTiposCbte` — List valid voucher type codes.
- `FEParamGetTiposDoc` — List valid document types.
- `FEParamGetTiposIva` — List valid IVA aliquot codes.
- `FEParamGetTiposMonedas` — List valid currency codes.
- `FEParamGetCotizacion` — Get official exchange rate for a currency.
- `FEParamGetPtosVenta` — List points of sale enabled for electronic invoicing.
- `FECompConsultar` — Query an authorized voucher by type, point of sale, and number.

## Credit Notes From Invoices

### Mandatory backend rules

- An internal associated-voucher identifier is required when the original invoice exists in the system.
- The associated voucher must be authorized (has CAE).
- The associated voucher must be an invoice, not another note.
- The note type must match the invoice letter (see Letter Matching Rule above).
- Associated voucher data sent to ARCA must be derived from the original invoice:
  - voucher type (CbteTipo)
  - point of sale (PtoVta)
  - voucher number (Nro)
- Receiver data must be derived from the original invoice:
  - document type (DocTipo)
  - document number (DocNro)
  - receiver name or business name
- Fiscal structure must be derived or validated against the original invoice:
  - concept (Concepto)
  - currency (MonId)
  - exchange rate (MonCotiz)
  - VAT aliquot
  - totals and item lines when available

### Recommended product rules

- Require a business reason for every credit note.
- Start MVP with credit notes only if debit notes are not in scope.
- Decide explicitly whether partial credit notes are allowed.
- If partial notes are allowed, validate accumulated authorized credit notes against the original invoice total.
- If partial notes are not allowed, use full original invoice amounts and lock all amount fields.

## WSFE Associated Voucher Payload

For notes, include associated voucher data in the WSFE request. The exact code shape depends on the language/client library, but the payload must carry these values from the original authorized invoice:

```text
CbtesAsoc:
  CbteAsoc:
    Tipo:     original invoice voucher type code (e.g. 1 for Factura A)
    PtoVta:   original invoice point of sale
    Nro:      original invoice number
    Cuit:     original invoice receiver CUIT (required for some scenarios)
    CbteFch:  original invoice date (YYYYMMDD, required for some scenarios)
```

If ARCA's current manual requires additional fields for a specific scenario, source them from the original authorized voucher or official query results, not from editable form fields.

## Validation Pattern

Prefer service/use-case-level normalization for note flows:

```text
function normalizeCreditNoteInput(userInput, originalInvoice):
    require originalInvoice.status == AUTHORIZED
    require originalInvoice.kind == INVOICE
    require matchesLetter(userInput.noteType, originalInvoice.voucherType)

    inheritedFiscalData = {
        receiverDocumentType: originalInvoice.receiverDocumentType,
        receiverDocumentNumber: originalInvoice.receiverDocumentNumber,
        receiverName: originalInvoice.receiverName,
        concept: originalInvoice.concept,
        currency: originalInvoice.currency,
        exchangeRate: originalInvoice.exchangeRate,
        associatedVoucherType: originalInvoice.voucherType,
        associatedPointOfSale: originalInvoice.pointOfSale,
        associatedNumber: originalInvoice.number,
        associatedDate: originalInvoice.date,
        associatedCuit: originalInvoice.receiverDocumentNumber,
    }

    allowedUserData = {
        noteType: userInput.noteType,
        date: userInput.date,
        reason: userInput.reason,
        amountOrItemsToCredit: userInput.amountOrItemsToCredit,
    }

    return merge(inheritedFiscalData, allowedUserData)
```

Then derive or validate totals from the original voucher and the selected credit amount/items.

## Voucher Numbering

ARCA requires strictly sequential numbering per point of sale and voucher type, with no gaps:

```text
function getNextVoucherNumber(pointOfSale, voucherType):
    lastAuthorized = call FECompUltimoAutorizado(pointOfSale, voucherType)
    return lastAuthorized.CbteNro + 1
```

- Never assign the number before the authorization call succeeds.
- Never allow manual number entry.
- If a pending (not yet sent) voucher exists, resolve it before creating a new one.
- After a timeout, use `FECompConsultar` to check whether the voucher was actually authorized before retrying.

## Idempotency and Retry Handling

- Before retrying a failed authorization, always check with `FECompConsultar` or `FECompUltimoAutorizado` whether the voucher was already processed.
- Store a unique internal request identifier alongside the pending voucher to detect duplicates.
- On timeout: query ARCA for the voucher status before deciding to retry or create a new request.
- Never create a second pending voucher for the same business operation without resolving the first.

## QA Scenarios

- Create an invoice, authorize it, and generate a credit note from it.
- Confirm inherited fields are read-only in the UI.
- Tamper with request payload and try changing receiver, concept, associated voucher number, or total.
- Confirm backend restores or rejects tampered values.
- Try creating a note from a pending invoice.
- Try creating a note from a rejected invoice.
- Try creating a note from another note.
- Try mismatching invoice and note letters (e.g. Factura A → NC B).
- Try exceeding the original invoice total with accumulated credit notes.
- Simulate ARCA rejection and verify raw response persistence.
- Retry after timeout and verify no duplicate fiscal record is created.
- Verify `FECompUltimoAutorizado` is called before assigning the next number.
- Verify WSAA token caching and renewal works correctly.
- Test with expired WSAA token to confirm re-authentication.

## Technology-Agnostic Starting Points

Common places to inspect in any project:

- fiscal voucher domain model/entity
- invoice and credit-note creation use cases or services
- debit-note creation use cases (if in scope)
- ARCA/AFIP WSAA authentication client (certificate handling, token caching)
- ARCA/AFIP WSFE authorization client (SOAP/HTTP client, request building, response parsing)
- API validation/request schemas (input sanitization for fiscal fields)
- persistence migrations/schema (immutability constraints, audit columns)
- voucher listing and creation forms (readonly fields, allowed actions per status)
- PDF/print/export rendering (CAE, QR code, legal layout)
- audit log and error logging (raw ARCA responses, rejection reasons)
- integration and feature tests (happy path, rejection, tampering, idempotency)
