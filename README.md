# 📋 Project: Sales Cloud + Account Engagement — SMB Implementation

**Role:** Salesforce Administrator (Sole Admin)
**Org Size:** 45-person B2B services firm
**Timeline:** 90-day phased rollout
**Stack:** Sales Cloud · Account Engagement (Pardot) · Data Loader · Flows · Sandbox

---

## 🔴 The Problem

A growing mid-market B2B firm had no single source of truth for pipeline or marketing activity.

- **Leads lived in spreadsheets** — no ownership, no follow-up accountability, constant duplication
- **Marketing ran campaigns in isolation** — sales had zero visibility into who clicked, opened, or visited the site
- **Deals tracked in email inboxes** — Monday forecasting was pure guesswork
- **Zero data governance** — customer records scattered across 3 disconnected tools
- **No onboarding process** — every new rep built their own workaround

> 💸 **The real cost:** Marketing spent budget on leads sales never touched. Sales re-created leads marketing had already nurtured. Neither team trusted the other's data.

---

## 🟢 The Solution

### Phase 1 — Sales Cloud Foundation (Weeks 1–4)

**Data Model & Deduplication**
- Audited all existing data sources before import
- Designed matching rules and deduplication architecture to eliminate duplicate accounts and contacts
- Built account hierarchies for parent/child company relationships
- Established naming conventions for all objects, fields, and automations

**Security Model**
- Designed least-privilege security model: Profiles → Roles → Permission Sets
- Reps see only their own pipeline; managers have roll-up visibility; leadership sees org-wide
- Integrated Salesforce Security Center for proactive platform health monitoring

**Lead Management**
- Replaced manual email intake with Web-to-Lead + Auto-Response Rules
- Built lead scoring framework using validation rules + assignment logic
- Hot leads auto-routed to the right rep within minutes of form submission

**Automation (No Code)**
- Record-triggered Flows for renewal opportunity creation, follow-up task assignment, and stage change notifications
- Eliminated all manual handoff processes between stages

**Reporting & Dashboards**
- Every sales manager got a live pipeline dashboard
- Leadership dashboard replaced the Monday meeting with a 5-minute review

---

### Phase 2 — Account Engagement / Pardot (Weeks 5–10)

**Integration**
- Connected Pardot bi-directionally to Sales Cloud
- Every prospect touch — email open, page visit, form fill — surfaced on the Salesforce record in real time

**Prospect Intelligence**
- Built behavioral scoring model (engagement actions)
- Built profile grading model (fit: industry, company size, job title)
- Only truly qualified prospects surfaced to sales

**Nurture Programs**
- Replaced one-off email blasts with multi-step Engagement Studio drip tracks
- Tailored by buyer persona and lifecycle stage: Awareness → Consideration → Decision
- Dynamic content personalized emails and landing pages by industry — one campaign, scaled

**Attribution**
- All forms replaced with Pardot-native forms; every submission auto-created/updated Salesforce Leads with full UTM attribution
- Every marketing touchpoint tied to Salesforce Campaigns with ROI tracking
- First time the company could answer: *"Which campaign sourced this deal?"*

**Sales Alerts**
- When a prospect hit a score threshold or revisited the pricing page, the assigned rep received an immediate Salesforce task

---

### Phase 3 — Governance & Release Management (Ongoing)

- **Sandbox-first policy** — every change tested in sandbox before production
- **UAT checklist** — structured sign-off with business stakeholders before each release
- **Quarterly release reviews** — tested sandbox before each Salesforce seasonal update
- **Monthly deduplication runs** — prevented junk data re-entry at source
- **Documentation library** — every Flow, integration, and permission decision recorded

---

## 📊 Outcomes

| Metric | Before | After |
|---|---|---|
| Lead response time | Hours–days | ↓ 35% faster |
| Lead-to-opportunity rate | Untracked | ↑ 20% improvement |
| Reporting accuracy | ±30% (estimated) | Verified real-time |
| Time saved per rep/week | — | 5 hours |
| Campaign ROI visibility | None | First time ever |
| Post-release defects | Frequent | ~0 |

---

## 🔧 Key Configurations Built

```
Sales Cloud
├── Web-to-Lead with Auto-Response Rules
├── Lead Assignment Rules (score-based routing)
├── Opportunity record types by deal stage
├── Account hierarchy (parent/child)
├── Matching Rules + Deduplication Rules
├── Record-Triggered Flows (3+)
│   ├── Renewal opportunity auto-creation
│   ├── Stage change task assignment
│   └── Follow-up reminder logic
├── Validation Rules (data quality enforcement)
├── Reports & Dashboards (pipeline, forecast, rep activity)
└── Security Model (Profiles, Roles, Permission Sets)

Account Engagement (Pardot)
├── Salesforce-Pardot Connector (bi-directional sync)
├── Prospect Scoring Model (behavioral)
├── Prospect Grading Model (demographic fit)
├── Engagement Studio programs (3 nurture tracks)
├── Dynamic content rules (industry-based)
├── Pardot Forms + Landing Pages (replacing external tools)
├── Salesforce Campaign integration (UTM attribution)
└── Sales alert automations (rep notifications)
```

---

## 💡 Key Lessons

1. **Clean data before automation** — rushing into Flows on bad data creates fast, wrong outcomes
2. **Security is not optional at any org size** — a 45-person company has the same compliance exposure as a 4,500-person one
3. **Marketing-sales alignment is a configuration problem** — Pardot + Sales Cloud sync removes the excuse; process design keeps it honest
4. **Governance scales with you** — naming conventions and UAT that felt like overhead in month 1 saved weeks of debugging in month 12
5. **Declarative wins at SMB scale** — Flows, Engagement Studio, and validation rules delivered enterprise-grade automation without a single line of Apex code

---

## 📁 Files in This Folder

| File | Description |
|---|---|
| `README.md` | This case study |
| `architecture-diagram.md` | System architecture overview |
| `flow-designs.md` | Flow logic documentation |
| `security-model.md` | Security architecture reference |
| `pardot-scoring-model.md` | Lead scoring/grading criteria |

---

*Part of [Tanzina Sultana's Salesforce Portfolio](../README.md)*
