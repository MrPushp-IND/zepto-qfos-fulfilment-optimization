# Zepto Quick-Commerce Fulfilment Optimisation System (QFOS) — Business Analysis Case Study

> A self-initiated, end-to-end **business-analysis case study** on Zepto's quick-commerce fulfilment problem. Authored a full requirements suite — **BRD, FRD, SRS and a Requirements Traceability Matrix (RTM)** — with a quantified business case grounded in Zepto's public FY26 financials.

![Domain](https://img.shields.io/badge/Domain-Quick%20Commerce-2E5496)
![Discipline](https://img.shields.io/badge/Discipline-Business%20Analysis-1F4E79)
![Artifacts](https://img.shields.io/badge/Artifacts-BRD%20%C2%B7%20FRD%20%C2%B7%20SRS%20%C2%B7%20RTM-3fb950)
![Traceability](https://img.shields.io/badge/BR%E2%86%92FR%E2%86%92SF%E2%86%92Test-14%2F14%20covered-d4af37)

---

## Overview

Zepto delivers everyday essentials in roughly ten minutes from a dense network of neighbourhood **dark stores** (≈1,139 stores, 66 cities, 1.75M+ orders/day in FY26). In quick commerce the product is *speed* — and that promise rests on two fragile links. This project analyses those links and specifies an internal platform to protect them, documented to professional BA standards.

## The Problem

- **Phantom stock.** When the app shows an item that isn't physically pickable at the serving store, the order is cancelled or shorted after payment — and industry data shows ~50% of affected customers switch to a rival platform.
- **Sub-optimal dispatch.** Un-batched / poorly routed rider trips inflate last-mile cost (₹40–50 per order un-batched vs ~₹30 when 2–4 orders are batched), against a reported **₹3,046 Cr** FY26 delivery-and-handling line.
- Net effect: lost orders, avoidable spoilage and cost, and a **₹78.75 adjusted-EBITDA loss per order** (FY26).

## The Solution — QFOS

An internal **Quick-Commerce Fulfilment Optimisation System** built on two pillars:
1. **Real-time dark-store inventory accuracy + Available-to-Promise (ATP)** so the app sells only what can actually be delivered.
2. **Intelligent picking, rider batching and last-mile dispatch** to hold the delivery-time SLA while lowering per-order cost.

Specified across **11 modules, 14 business requirements, 42 functional requirements** and ~39 measurable non-functional requirements, with full requirement-to-test traceability.

## Documents in this repository

| Document | What it covers |
|---|---|
| [QFOS_BRD_v1.0.docx](QFOS_BRD_v1.0.docx) | Business need, problem statement (real FY26 figures), objectives, scope, stakeholders, As-Is/To-Be, 14 business requirements, and a full quantified business case |
| [QFOS_FRD_v1.0.docx](QFOS_FRD_v1.0.docx) | 42 functional requirements across 11 modules, actor/role matrix, key use cases, business-rule catalogue, data entities |
| [QFOS_SRS_v1.0.docx](QFOS_SRS_v1.0.docx) | Event-driven architecture, 11 system features, external interfaces, and ~39 measurable NFRs (performance, security, reliability, scalability, compliance) |
| [QFOS_RTM_v1.0.xlsx](QFOS_RTM_v1.0.xlsx) | BR → FR → System Feature → Test-Case traceability (42 FRs), NFR traceability, and a formula-driven coverage dashboard (14/14 BR coverage) |
| [QFOS_Gap_Analysis_v1.0.docx](QFOS_Gap_Analysis_v1.0.docx) | Current State (As-Is) → Future State (To-Be) gap matrix across 12 capability areas — with business impact, MoSCoW priority, module mapping, quantified target outcomes and a phased closure roadmap |

## Business Case (illustrative, public-data-grounded)

| Metric | Value |
|---|---|
| One-time investment | **₹34.5 Cr** |
| Recurring cost | ₹9.8 Cr/yr |
| Net annual benefit (steady state) | **~₹215 Cr/yr** |
| Payback | **~4 months** |
| 3-year ROI | **~820%** |
| 3-year NPV (@14%) | **~₹391 Cr** |

Benefits are modelled as deliberately conservative improvements on Zepto's reported FY26 cost lines (e.g. ~2.5% of the ₹3,046 Cr delivery cost; ~0.3% of the goods cost base), so the case is interview-defensible rather than inflated.

## Skills Demonstrated

Requirements engineering · BRD / FRD / SRS authoring · Requirements Traceability Matrix (RTM) · stakeholder analysis · MoSCoW prioritisation · gap analysis · As-Is / To-Be process modelling · use-case modelling · non-functional requirements · business-case modelling (ROI, payback, NPV) · MS Word / Excel.

## Disclaimer

This is an **independent, self-directed business-analysis case study** prepared for portfolio and skill-demonstration purposes. It is based solely on publicly available information about Zepto and the Indian quick-commerce sector, together with reasonable, clearly-labelled assumptions. It is **not affiliated with, authorised by, commissioned by, or endorsed by Zepto / Kiranakart Technologies Pvt. Ltd.** Company figures are drawn from public FY26 IPO disclosures; all operational targets, costs and benefits are illustrative models.

## Author

**Pushp Raj** — Business & Data Analyst · PGDM (Business Analytics & HR), GIMS
GitHub: [MrPushp-IND](https://github.com/MrPushp-IND) · LinkedIn: [pushpraj3](https://linkedin.com/in/pushpraj3)
