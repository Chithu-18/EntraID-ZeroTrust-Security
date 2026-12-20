# Checklist: Cloud-Only Break-Glass (Emergency Access) Governance

**Purpose:** Maintain resilient, monitored, phishing-resistant emergency administrative access to Microsoft Entra ID (`<TENANT_ID>`) during Conditional Access misconfigurations, MFA outages, or on-premises AD DS (`DC-01`) federation failures.

---

## 1. Account Architecture Standards

- [ ] **Two dedicated accounts created:**
  - `bg-admin-01@<TENANT_ID>.onmicrosoft.com` (Primary Emergency Access)
  - `bg-admin-02@<TENANT_ID>.onmicrosoft.com` (Secondary Emergency Access)
- [ ] **Cloud-only:** Created directly in Microsoft Entra ID using the initial `.onmicrosoft.com` domain (NOT custom federated domain `corp.example.com`, NOT synced from `DC-01` AD DS).
- [ ] **No user affinity:** Accounts are NOT tied to any individual employee's name, mailbox, mobile phone number, or daily laptop.
- [ ] **Role Assignment:** Permanent **Global Administrator** assignment (exempt from PIM activation dependency so accounts remain usable during PIM/approval outages).
- [ ] **Security Group Membership:** Both accounts belong to `<BREAK_GLASS_GROUP_ID>` and have explicit `excludeUsers` entries in every CA policy.

---

## 2. Credential & Custody Hardening

- [ ] **Unique, high-entropy passwords:** Minimum **24+ random characters**, unique per account, generated offline.
- [ ] **Split physical custody (Dual-Control):**
  - Store `bg-admin-01` password in two tamper-evident sealed envelopes (Part A / Part B) across separate physical safes or approved break-glass vaults.
  - Store `bg-admin-02` separately so a single site loss cannot lock out recovery.
- [ ] **Phishing-resistant hardware MFA:** Register FIDO2 security keys (or approved emergency-only keys) stored separately from the password halves; verify no SMS/personal phone number is registered.
- [ ] **No password expiration bypass gap:** Exempted from routine user password reset prompts; rotated immediately **after every use** and on a scheduled annual review.

---

## 3. Conditional Access Exclusion Verification

- [ ] Verify both accounts are excluded from **CA-001** (Admin MFA / Session Frequency).
- [ ] Verify both accounts are excluded from **CA-002** (Block Legacy Auth).
- [ ] Verify both accounts are excluded from **CA-003** (Block High-Risk Sign-Ins).
- [ ] Audit every **new** Conditional Access policy before enabling to ensure `<BREAK_GLASS_GROUP_ID>` is excluded.
- [ ] Confirm no **Identity Protection** auto-remediation policy blocks Emergency Access sign-ins.

---

## 4. Real-Time Monitoring & Alerting Rules

Configure Microsoft Sentinel / Log Analytics / SIEM rules to trigger a **P1 Alert** on **any** of the following events:

| Alert Rule | Log Source | Trigger Condition | Action / Notification |
| :--- | :--- | :--- | :--- |
| `ALERT-BG-001` | `SigninLogs` | Any successful **or failed** sign-in by `bg-admin-01` or `bg-admin-02` | Immediate P1 page to Security Team Lead + SOC + IT Director |
| `ALERT-BG-002` | `AuditLogs` | Any password reset, MFA method change, or attribute update on Break-Glass accounts | Immediate P1 ticket + Verify authorized change window |
| `ALERT-BG-003` | `AuditLogs` | Any member added to or removed from `<BREAK_GLASS_GROUP_ID>` | Immediate P1 alert + Block unauthorized change |
| `ALERT-BG-004` | `AuditLogs` | Deletion or disablement of Break-Glass account or CA exclusion removal | Immediate P1 alert + Escalate to Incident Commander |

---

## 5. Quarterly Validation & Audit Log

Test **one** Break-Glass account per quarter (alternating `bg-admin-01` and `bg-admin-02`) during a scheduled maintenance window:

| Check Item | Frequency | Owner | Expected Outcome | Status |
| :--- | :--- | :--- | :--- | :--- |
| Verify sealed envelope / vault tamper seals intact | Quarterly | Security Team Lead | No unauthorized access | `[ ]` |
| Perform controlled login test via clean isolated browser | Quarterly | Identity Lead + Witness | Login succeeds without CA block | `[ ]` |
| Confirm SIEM P1 alert fired within 5 minutes of test login | Quarterly | SOC Analyst | Alert received & ticket closed as test | `[ ]` |
| Confirm no unexpected CA policy targets Break-Glass group | Monthly | Security Admin | 100% policy exclusion compliance | `[ ]` |
| Confirm FIDO2 keys functional & backup password valid | Semi-Annually | Identity Lead | Keys test clean; custody logged | `[ ]` |
| Rotate credentials after any emergency use or personnel exit | Event-Driven | Two-Person Integrity | New 24+ char secret sealed; old revoked | `[ ]` |

---

## Sanitization Disclaimer

> Placeholder tenant IDs (`<TENANT_ID>`), group IDs (`<BREAK_GLASS_GROUP_ID>`), domains (`corp.example.com`), and hostnames (`DC-01`) are synthetic examples. No live credentials or account identifiers are stored in this repository.
