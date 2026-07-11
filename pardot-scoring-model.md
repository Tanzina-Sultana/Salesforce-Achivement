# 📊 Account Engagement (Pardot) — Lead Scoring & Grading Model

This document outlines the prospect scoring and grading framework designed during the SMB implementation to ensure only qualified prospects surfaced to sales.

---

## Why Two Models?

| Model | Measures | Question Answered |
|---|---|---|
| **Score** | Behavioral engagement | *How interested is this prospect in us?* |
| **Grade** | Demographic fit | *Are we interested in this prospect?* |

A prospect needs **both** a high score AND a high grade to be routed to sales as a Marketing Qualified Lead (MQL).

---

## 🔵 Scoring Model — Behavioral (0–200 points)

| Action | Points | Notes |
|---|---|---|
| Email opened | +1 | Low intent signal |
| Email link clicked | +5 | Medium intent |
| Form submitted (any) | +15 | Strong engagement |
| Pricing page visit | +20 | High-intent signal |
| Case study download | +10 | Research stage |
| Webinar registration | +10 | Active interest |
| Webinar attended | +20 | Confirmed engagement |
| Demo request form | +50 | Sales-ready signal |
| Visited site 3+ times in 7 days | +15 | Repeat engagement |
| Email unsubscribed | −25 | Active opt-out |
| No activity for 90 days | −10/month | Score decay |

**MQL Score Threshold:** 75+ points triggers sales alert and rep task

---

## 🟢 Grading Model — Demographic Fit (A–F)

Starting grade: **D** (neutral). Adjustments made by profile data:

### Industry
| Match | Adjustment |
|---|---|
| Target industries (SaaS, Professional Services, Manufacturing) | +1 grade |
| Adjacent industries | No change |
| Irrelevant industries | −1 grade |

### Company Size
| Employees | Adjustment |
|---|---|
| 50–500 | +1 grade |
| 500–2000 | +0.5 grade |
| < 50 or > 2000 | No change or −0.5 |

### Job Title / Seniority
| Role Level | Adjustment |
|---|---|
| C-suite / VP / Director | +1 grade |
| Manager | +0.5 grade |
| Individual Contributor | No change |
| Student / Intern | −1 grade |

### Geography
| Location | Adjustment |
|---|---|
| Primary markets (US, Canada, UK) | +0.5 grade |
| Secondary markets | No change |

**MQL Grade Threshold:** B or above routes to sales

---

## MQL Definition

A prospect is considered **Marketing Qualified** when:
- Score ≥ 75 **AND**
- Grade ≥ B

**What happens at MQL:**
1. Pardot sends immediate alert email to assigned Salesforce rep
2. Salesforce task auto-created: "Follow up with MQL within 24 hours"
3. Prospect synced to Salesforce as a Lead (if not already)
4. Engagement Studio pauses nurture track (rep owns communication from here)

---

## Nurture Track Overview

| Track | Audience | Steps | Duration |
|---|---|---|---|
| Awareness | New leads, score < 25 | 4 emails (educational content) | 4 weeks |
| Consideration | Score 25–74 | 5 emails (case studies, comparisons) | 5 weeks |
| Decision | Score 75+, Grade < B | 3 emails (demo offer, social proof) | 2 weeks |

---

## Campaign Attribution Setup

Every Pardot form tied to a Salesforce Campaign with:
- Campaign Type (Webinar / Email / Content / Paid)
- Start Date
- Expected Revenue (for ROI reporting)
- UTM parameters passed via hidden form fields

This enabled the first-ever answer to: *"Which campaign sourced this deal?"*

---

*Part of [SMB Implementation Project](./README.md)*
