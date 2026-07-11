# 🔐 Security Model Design

This document describes the enterprise security architecture built for the SMB implementation, aligned to Salesforce best practices.

---

## Design Principles

1. **Least privilege by default** — no user receives more access than their role requires
2. **Profiles set the floor** — baseline object/field access defined at profile level
3. **Permission Sets add access, never profiles alone** — granular additions handled via permission sets
4. **Integration security mirrors user security** — connected apps and APIs respect the same data boundaries
5. **Security Center as the audit layer** — proactive monitoring, not reactive incident response

---

## Role Hierarchy

```
CEO / Leadership
└── VP of Sales
    ├── Sales Manager — East
    │   ├── Senior BDR (East)
    │   └── BDR (East)
    └── Sales Manager — West
        ├── Senior BDR (West)
        └── BDR (West)
```

**Visibility Rules:**
- Reps: see own records only (OWD = Private for Opportunity)
- Managers: see all records below them in hierarchy
- Leadership: org-wide visibility via role + reports

---

## Object-Level Security (OWD Settings)

| Object | Default Access | Rationale |
|---|---|---|
| Account | Public Read/Write | All reps need to see all accounts |
| Contact | Public Read/Write | Shared customer contact pool |
| Opportunity | Private | Pipeline is rep-specific |
| Lead | Public Read Only | Reps can see all leads; only owners can edit |
| Campaign | Public Read Only | Marketing owns; sales views only |
| Case | Private | Service team only |

---

## Profiles Used

| Profile | Assigned To | Key Access |
|---|---|---|
| Standard User | BDRs, Reps | Leads, Contacts, Opportunities (own) |
| Sales Manager | Team Leads | + Reports, Dashboards, Territory management |
| Marketing User | Pardot/Marketing | Campaigns, Leads, Pardot connector |
| System Admin | Admin only | Full access |
| Read Only | Executives (non-sales) | View-only dashboards |

---

## Permission Sets

| Permission Set | Purpose |
|---|---|
| `CPQ_User` | Access to quote builder for senior reps only |
| `Dashboard_Creator` | Allows managers to build/share dashboards |
| `Data_Import_Access` | Grants Data Loader access to admin-designated users |
| `Pardot_Connector_User` | Required for Account Engagement sync |

---

## Salesforce Security Center — Monitoring Checklist

- [ ] MFA enforcement status: All users
- [ ] Session timeout: 2 hours (enforced via profile)
- [ ] Login IP restrictions: Admin profile restricted to office IPs
- [ ] Password policy: Minimum 10 chars, complexity required, 90-day rotation
- [ ] Connected Apps: Quarterly review of authorized OAuth apps
- [ ] User activity: Monthly review of last login dates; inactive users deactivated

---

## Integration Security

| Integration | Auth Method | Access Scope |
|---|---|---|
| Pardot (Account Engagement) | SSO / Connected App | Marketing objects only |
| JIRA | Named Credential | Cases + custom project objects |
| Fishbowl ERP | API User (restricted profile) | Product/Inventory objects read-only |
| RootStock ERP | API User (restricted profile) | Order objects read/write |

---

*Part of [SMB Implementation Project](./README.md)*
