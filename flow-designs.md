# ⚡ Flow Automation Designs

This document outlines the logic and trigger conditions for key Flows built during the SMB implementation.

---

## Flow 1 — Renewal Opportunity Auto-Creation

**Type:** Record-Triggered Flow
**Object:** Opportunity
**Trigger:** When a record is updated

**Logic:**
- Fires when `Stage = Closed Won` AND `Renewal_Created__c = FALSE`
- Creates a new child Opportunity record with:
  - Name: `[Account Name] – Renewal [Year + 1]`
  - Stage: `Prospecting`
  - Close Date: `Current Close Date + 365 days`
  - Owner: Same as parent Opportunity
- Updates parent `Renewal_Created__c` to `TRUE` to prevent duplicate triggers

**Business Value:** Eliminated manual renewal creation; ensured 100% of closed-won deals had a renewal pipeline entry automatically.

---

## Flow 2 — Stage Change Task Assignment

**Type:** Record-Triggered Flow
**Object:** Opportunity
**Trigger:** When a record is updated AND Stage is changed

**Logic:**
- Decision element checks new Stage value:
  - `Proposal Sent` → Create Task: "Follow up on proposal" (Due: +3 days, Owner: Rep)
  - `Negotiation` → Create Task: "Schedule decision call" (Due: +5 days, Owner: Rep)
  - `Closed Lost` → Create Task: "Log loss reason and update notes" (Due: +1 day, Owner: Rep)
- All tasks created with High Priority and linked to Opportunity

**Business Value:** Replaced verbal reminders and missed follow-ups with automatic, time-bound tasks at every key stage.

---

## Flow 3 — Lead Auto-Response and Routing

**Type:** Record-Triggered Flow
**Object:** Lead
**Trigger:** When a record is created

**Logic:**
- Checks `Lead Source = Web` AND `Rating = Hot`
- If true: assigns to Senior BDR queue and sends internal alert email
- If `Lead Score >= 75`: assigns directly to top-performing rep
- Otherwise: routes to general Lead queue for round-robin assignment
- Sends auto-response email from approved template (via Email Alert)

**Business Value:** Replaced a 2-hour average response lag (manual inbox monitoring) with sub-5-minute routing and acknowledgment.

---

## Flow Design Standards Used

| Standard | Detail |
|---|---|
| Naming convention | `[Object]_[Trigger]_[Action]` e.g. `Opp_StageClosed_CreateRenewal` |
| Fault paths | Every Flow has a fault path that logs errors to a custom object |
| Bulkification | All Flows use collection variables; no DML inside loops |
| Testing | Each Flow tested in sandbox with at least 3 test records before production |
| Documentation | Every element has a description field filled in |

---

*Part of [SMB Implementation Project](./README.md)*
