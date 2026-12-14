---
name: create-claribill-invoice-draft
description: Create and inspect safe Claribill invoice drafts from natural-language requests. Use when a user asks the assistant (Codex, ChatGPT, Claude Code or Claude) to find or look up an existing Claribill customer or product, calculate an invoice, create a confirmed invoice draft, or read or list a visible invoice or credit note.
---

# Claribill-Rechnungsentwürfe

Plugin- und MCP-Serverversion: `0.2.0`. Diese Version umfasst die zehn bestehenden Werkzeuge für Kundensuche/-details, Produktsuche/-details, Rechnungsentwürfe sowie sichtbare Rechnungen und Gutschriften.

Use the Claribill MCP tools for every customer, product, and invoice operation.

## Create a draft

1. Call `search_customers` with a specific name, email fragment, or customer number.
2. Continue only after exactly one customer is identified. Ask the user to choose if results are ambiguous; do not guess.
3. Call `search_products` when the user refers to a saved product or service. Use a manual line only when the user supplied its description and unit price.
4. Call `prepare_invoice_draft` with the customer, lines, and known dates or tax details. Keep its `confirmationProof` unchanged and do not expose it to the user.
5. Show customer, positions, due date, currency, net total, tax total, and gross total. Ask for explicit confirmation before any write.
6. After confirmation, call `create_invoice_draft` with the unchanged draft input and `confirmationProof` returned by that preparation. Reuse that exact proof for retries of unchanged data; Claribill derives the idempotency key from its signed intent.
7. Return the draft status and Claribill URL. State clearly that the invoice remains a draft.

## Not connected yet

If a Claribill tool reports that Claribill must be connected with the required permissions, do not retry. Ask the user to connect Claribill in their client first: in Claude Code run `claude mcp login plugin:claribill:claribill` (or use `/mcp`), in Claude use Connect on the Claribill connector, in Codex or ChatGPT follow the sign-in prompt. Then repeat the request.

## Safety boundaries

- Never call `create_invoice_draft` before explicit confirmation of the prepared totals.
- Never invent, modify, log, or reuse a `confirmationProof` for different draft data. If it expires or Claribill reports changed data, prepare the draft again and request a new confirmation.
- Never infer a customer when no unique match exists.
- Never place `companyId`, `userId`, status, or recipient data into tool input.
- Never put passwords, access tokens, payment-card data, health data, or government identifiers into descriptions or notes.
- Never claim that a draft was finalized, numbered, sent, paid, cancelled, or deleted.
- Do not work around missing permissions, plan access, or an authentication challenge.
- Do not expose masked or returned customer data beyond what the current task needs.
- Explain that finalizing, sending, payments, reminders, customer creation, and product creation are outside this plugin version.

## Read an invoice

Call `get_invoice` only with an invoice ID supplied by the user or returned by `create_invoice_draft`. Treat a not-found response as an access-safe result; do not attempt broader enumeration.

## Look up existing records before creating a draft

- To check whether a similar invoice already exists, use `list_invoices` (filter by customer, status, invoice type, or date range) instead of guessing from memory.
- To review a customer's address or payment terms before preparing a draft, use `get_customer` rather than asking the user to repeat data Claribill already has.
- To confirm a product's current price, unit, or tax rate before adding a line, use `get_product`.
- For credit notes, use `list_credit_notes` and `get_credit_note` the same way you would use `list_invoices` and `get_invoice`.
- These lookups are read tools: they never require confirmation, but every call is still recorded as a private usage log like every other Claribill tool call.
