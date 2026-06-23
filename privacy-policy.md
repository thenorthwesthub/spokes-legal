# Spokes — Privacy Policy

**Effective date:** 2026-06-22
**Last updated:** 2026-06-22

## Who we are

Spokes is an internal reporting tool operated by **The Northwest Hub**
("the Hub", "we", "us"), a nonprofit organization. Spokes is **not a public
product**. It is used only by the Hub's own board, staff, and grant writers
to view the Hub's financial and program-impact data. It is not listed on the
QuickBooks App Store and is not offered to any third party.

## What data Spokes accesses

Spokes connects to **the Hub's own QuickBooks Online (QBO) company** via the
Intuit Accounting API. It reads:

- Financial **report data** — Profit & Loss and (later) Balance Sheet
  reports: account names, sections, and dollar amounts.
- The QBO **company (realm) ID** that identifies the connected company.

Spokes does **not** access, request, or store:

- Customer, vendor, or employee personal information beyond what appears as
  account names in standard financial reports.
- Payment-card numbers, bank-account numbers, or payroll detail.
- Any data from companies other than the Hub's own QBO company.

There are **no external end users** of Spokes, so we collect no personal
information from any consumer.

## How we use the data

The data is used for one purpose: **internal financial and program reporting**
for the Hub's board, staff, and grant applications. We do not use it for
advertising, profiling, or any automated decision-making, and we never sell or
rent it.

## How we store and protect the data

- Report data is loaded into a **Neon serverless Postgres** warehouse.
- Data is **encrypted in transit** (TLS) and **at rest** (Neon storage
  encryption).
- OAuth tokens (the credentials that let Spokes call the QBO API) are stored
  as **encrypted secrets** in the Hub's GitHub organization and are never
  committed to source code or shared.
- Access to the warehouse and to the GitHub organization is limited to
  authorized Hub personnel.

## Who we share data with

We do **not** share Hub financial data with third parties. Data flows only
between the Hub's QBO company, the Hub-controlled warehouse, and authorized
Hub staff. The infrastructure providers below process data on our behalf
under their own terms:

- **Intuit** — source of the financial data (QBO API).
- **GitHub** — runs the scheduled data-pull jobs (GitHub Actions).
- **Neon** — hosts the Postgres warehouse.

## Data retention

Financial report data is retained for as long as it is useful for the Hub's
historical reporting. The Hub can delete warehouse data or revoke the QBO
connection at any time from inside QuickBooks (Apps → Manage → Disconnect).

## Revoking access

Because Spokes connects only to the Hub's own QBO company, the Hub can revoke
Spokes' access at any time by disconnecting it in QuickBooks Online. Doing so
stops all future data pulls immediately.

## Changes to this policy

We may update this policy as Spokes evolves. The "Last updated" date above
reflects the current version.

## Contact

Questions about this policy or about data Spokes holds:

**The Northwest Hub** — <info@thenorthwesthub.org>
