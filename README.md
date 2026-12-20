# Entra ID Zero Trust & Conditional Access Baseline

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Zero%20Trust-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Conditional Access](https://img.shields.io/badge/Policies-Conditional%20Access%20JSON-0F172A?style=for-the-badge)
![MFA](https://img.shields.io/badge/Auth-Phishing--Resistant%20MFA-1B5E20?style=for-the-badge)
![Identity Protection](https://img.shields.io/badge/Security-Risk--Based%20Access-B91C1C?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Sanitized **Microsoft Entra ID** Zero Trust reference architecture featuring Conditional Access JSON policy templates, privileged role separation standards, a **risky sign-in incident investigation runbook**, and a **cloud-only Break-Glass Emergency Access checklist**.

---

## Sign-In Evaluation Flowchart

```mermaid
flowchart TD
    START([User / Service Sign-In Request]) --> BG{"Is Account in<br/>Break-Glass Exclusion Group?"}

    BG -- Yes --> BG_ALLOW["Allow Without CA Blocking<br/>• Cloud-only (.onmicrosoft.com)<br/>• FIDO2 / 24+ char secret<br/>• Trigger Immediate P1 SIEM Alert"]
    BG_ALLOW --> AUDIT["Log & Review in SOC"]

    BG -- No --> LEGACY{"Legacy Auth Client?<br/>(Basic Auth / EAS / POP / IMAP / SMTP)"}
    LEGACY -- Yes --> BLOCK_LEGACY["BLOCK (CA-002)<br/>Legacy Authentication Prohibited"]

    LEGACY -- No --> RISK{"Entra ID Protection<br/>Sign-In Risk Level?"}
    RISK -- High --> BLOCK_RISK["BLOCK or Force Remediation (CA-003)<br/>• Revoke Tokens<br/>• Escalate to Risky Sign-In Runbook"]
    RISK -- Medium --> REM_RISK["Challenge MFA + Password Reset<br/>• Audit IP & Impossible Travel"]

    RISK -- "Low / None" --> ADMIN{"Holds Privileged<br/>Directory Role?"}
    ADMIN -- Yes --> CA_ADMIN["Enforce CA-001 (Admins)<br/>• Phishing-Resistant MFA (FIDO2/WHfB)<br/>• 4-Hour Sign-In Frequency<br/>• Compliant Device / Named Location"]
    ADMIN -- No --> STD_MFA["Enforce Baseline MFA<br/>• Modern Auth + MFA<br/>• Device Compliance Check"]

    CA_ADMIN --> CHECK_PASS{"All Grant Controls<br/>Satisfied?"}
    STD_MFA --> CHECK_PASS
    REM_RISK --> CHECK_PASS

    CHECK_PASS -- Yes --> GRANT([ACCESS GRANTED<br/>Session Monitored])
    CHECK_PASS -- No --> DENY([ACCESS DENIED<br/>Logged in Entra Sign-In Logs])

    style BLOCK_LEGACY fill:#7f1d1d,color:#ffffff,stroke:#ef4444,stroke-width:2px
    style BLOCK_RISK fill:#7f1d1d,color:#ffffff,stroke:#ef4444,stroke-width:2px
    style DENY fill:#7f1d1d,color:#ffffff,stroke:#ef4444,stroke-width:2px
    style BG_ALLOW fill:#78350f,color:#ffffff,stroke:#f59e0b,stroke-width:2px
    style GRANT fill:#14532d,color:#ffffff,stroke:#22c55e,stroke-width:2px
```

---

## Role Separation & Privileged Access Matrix

| Tier | Role / Persona | Assignment Model | Max PIM Activation | MFA Requirement | Approval Required | Scope / Separation Rule |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0 (Emergency)** | Break-Glass Global Admin (×2) | Permanent (Cloud-only) | Always active (monitored) | FIDO2 Security Key + Split Secret | N/A (P1 alert on use) | Excluded from CA; zero daily operational use |
| **Tier 0 (Identity)** | Global Administrator | Eligible (PIM) | 4 hours | Phishing-Resistant MFA | Yes (Peer Security Lead) | Dedicated cloud admin account; no mailbox/browsing |
| **Tier 0 (Identity)** | Privileged Role Administrator | Eligible (PIM) | 4 hours | Phishing-Resistant MFA | Yes | Manages PIM eligibility; separate from daily IT ops |
| **Tier 1 (Security)** | Security Administrator | Eligible (PIM) | 8 hours | Phishing-Resistant MFA | Yes | Manages CA policies (Report-Only first), Defender, Risky Users |
| **Tier 1 (Security)** | Security Reader / SOC Tier-1 | Eligible (PIM) | 8 hours | Standard MFA + Managed Device | No (Ticket # required) | Read-only sign-in logs, risky sign-in triage |
| **Tier 1 (Endpoint)** | Intune / Endpoint Administrator | Eligible (PIM) | 8 hours | MFA + Compliant Device | Yes | Manages compliance baselines & device policies |
| **Tier 2 (Support)** | Helpdesk Administrator | Eligible (PIM) | 8 hours | MFA | No (Ticket # required) | Non-privileged password resets & MFA re-registration only |
| **Standard User** | Corporate Workforce | Permanent | N/A | MFA (Microsoft Authenticator / WHfB) | N/A | No directory write permissions; standard user privileges |

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`policies/ca-001-require-mfa-admins.json`](policies/ca-001-require-mfa-admins.json) | Conditional Access template enforcing phishing-resistant MFA and 4-hour sign-in frequency for privileged roles (defaults to Report-Only). |
| [`policies/ca-002-block-legacy-auth.json`](policies/ca-002-block-legacy-auth.json) | Conditional Access template blocking Exchange ActiveSync and legacy authentication protocols. |
| [`policies/ca-003-risky-signin-remediation.json`](policies/ca-003-risky-signin-remediation.json) | Conditional Access template blocking high-risk sign-ins detected by Entra ID Protection. |
| [`policies/break-glass-exclusion-notes.md`](policies/break-glass-exclusion-notes.md) | Governance notes explaining group-based Break-Glass exclusions, Report-Only rollout, and Microsoft Graph deployment. |
| [`runbooks/risky-signin-investigation.md`](runbooks/risky-signin-investigation.md) | Step-by-step triage, token revocation, containment, and escalation runbook. |
| [`runbooks/break-glass-checklist.md`](runbooks/break-glass-checklist.md) | Cloud-only Emergency Access account architecture, alerting, and quarterly test checklist. |
| [`LICENSE`](LICENSE) | MIT License. |

---

## Safe Rollout Principles

1. **Always deploy in Report-Only mode first:** Every JSON template sets `"state": "enabledForReportingButNotEnforced"` to avoid accidental tenant lockouts.
2. **Validate Break-Glass exclusions before enforcement:** Confirm both emergency access accounts are members of `<BREAK_GLASS_GROUP_ID>` and tested in an isolated browser session.
3. **Require change control & rollback tags:** Export existing policies prior to deployment and enforce peer review before flipping state to `"enabled"`.

---

## Sanitization Disclaimer

> **Notice:** All tenant identifiers (`<TENANT_ID>`), object IDs (`<BREAK_GLASS_GROUP_ID>`), domains (`corp.example.com`), hostnames (`DC-01`), and IP examples (`203.0.113.10`, `198.51.100.20`, `10.10.0.0/24`, `10.99.0.0/24`) are sanitized placeholders. Standard Microsoft Graph directory role template IDs referenced in policy JSONs are public vendor constants. No live tenant credentials or client data are included.
