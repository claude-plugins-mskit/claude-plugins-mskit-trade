# Business Context: Foreign Trade Customer Development

## Who We Are

Ningbo Lingqi Hardware (brand LQHD Fastener) — manufacturer and exporter of T-bolts and strut-channel fastening systems since 2005. Certified to ISO 9001 / ISO 14001 / ISO 45001 and IATF 16949. Spec range M5–M140; carbon steel, alloy steel and stainless steel; surface finishes include hot-dip galvanizing, zinc-nickel and Dacromet. Target buyers overseas: distributors, importers and industrial users of fastening systems.

## The Development Loop

Our own company profile → overseas buyer sourcing by country / industry / company size → customer background checks, fit assessment and priority scoring → four-part English development letters → workbench data entry and quality audits → follow-up cadence (D0 → D+2 → …) with bounce governance → customer / regional intelligence reports.

## Data and Systems

- **Workbench**: the single source for our company profile, customers, contacts, email records, email templates, SMTP settings and the email signature. All reads and writes go through it — never create local profile/ or config/ files.
- **Teyi CRM** (et.topease.net): customer records with status labels (e.g. 已建档 → 已背调 / 淘汰); operated in the user's signed-in Edge session.
- **Teyi exports**: company-list and contact-list xlsx sheets that feed the development loop.

## Typical Tasks

- Develop customers in a country or industry: source buyers, score them, write letters, enter them into the workbench.
- Background-check a company and say whether it fits (rationale, fit score, risks).
- Write a four-part development letter (English) for specific customers or contacts.
- Process a Teyi sheet: company list (many companies, public mailboxes) or contact list (one company, many people).
- Sync the Teyi CRM: filter 已建档, export, background-check, write back 已背调 / 淘汰+无意向, reconcile the counts.
- Run the next follow-up wave; clean bounces; advance customer statuses.
- Produce a single-customer background report or a regional sourcing report.
- Ingest a country report into the workbench and audit data quality.

## Business Rules (apply before any task)

1. A valid company profile in the workbench is mandatory; without it, no customer development work happens — the only exception is building the profile from materials the user provides.
2. Every outgoing email requires the signature enabled in the workbench settings; the email body never carries a hand-written signature block.
3. Development letters and follow-ups are English-only; show the full text and get user confirmation before sending; dryRun first; handle bounces per the hygiene rules.
4. CRM write-backs are confirmation-gated: show the plan (who moves to which status) and proceed only after explicit approval; never enter passwords or credentials on any page.
