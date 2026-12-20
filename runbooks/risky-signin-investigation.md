# Runbook: Risky Sign-In Investigation & Containment

**Owner:** Identity Security / SOC Tier-1 & Tier-2  
**Scope:** Microsoft Entra ID Identity Protection alerts (`signInRisk` / `userRisk` Medium or High)  
**Tenant Placeholder:** `<TENANT_ID>` (`corp.example.com`)

---

## 1. Alert Triggers & Initial Triage

Common detections entering this runbook:
- **Impossible Travel / Atypical Travel:** Successful login from `203.0.113.10` followed within minutes by `198.51.100.20` (RFC 5737 placeholders representing distant ASNs/geos).
- **Anonymous IP / TOR / Bulletproof Proxy:** Sign-in originating from anonymized proxy infrastructure not matching corporate VPN (`10.99.0.0/24`).
- **Leaked Credentials:** User principal + password hash match confirmed threat intelligence feeds.
- **Unfamiliar Sign-In Properties / Token Replay:** Valid session cookie used from a new device fingerprint or ASN outside `10.10.0.0/24` / approved egress IPs.
- **Suspicious Inbox / OAuth Activity:** Rapid MFA registration change or Exchange transport rule creation following sign-in.

### Triage Questions (Complete Within 15 Minutes for P1/P2)
1. **Who is the user?** Standard user, Tier-1 Admin, Tier-0 Global Admin, or Break-Glass (`bg-admin-01@corp.example.com`)?
2. **Was the sign-in blocked by Conditional Access (`CA-001` / `CA-002` / `CA-003`) or successful?**
3. **What client app and authentication method were used?** Flag legacy protocols (`IMAP`, `POP3`, `SMTP Auth`, `Basic Auth`) immediately.
4. **Is the source IP known?** Cross-check against approved corporate egress and VPN gateways (`10.99.0.0/24`).
5. **Was the user contacted out-of-band** (verified phone/Teams directory, never replying to email) to confirm travel or VPN usage?

---

## 2. Severity & Escalation Matrix

| Severity | Condition | Acknowledge SLA | Containment SLA | Escalation Owner |
| :--- | :--- | :--- | :--- | :--- |
| **P1 – Critical** | Break-Glass account sign-in, OR High-risk *successful* sign-in on Tier-0 / privileged account | 5 min | 15 min | Security Team Lead + CISO / Incident Commander |
| **P2 – High** | High-risk *successful* sign-in on standard user, OR suspected token theft / MFA bypass | 15 min | 30 min | SOC Tier-2 + Identity Admin |
| **P3 – Medium** | Blocked high-risk sign-in, OR Medium-risk unfamiliar sign-in pending user confirmation | 1 hour | 4 hours | SOC Tier-1 |
| **P4 – Low** | Repeated low-risk sign-in noise (e.g., known mobile carrier IP changes) | Next business day | 24 hours | Identity Hygiene Queue |

---

## 3. Immediate Containment & Token Revocation

> **Important:** Password resets alone **do NOT** always invalidate stolen OAuth refresh tokens or Primary Refresh Tokens (PRT) immediately. Always revoke sessions explicitly.

Execute in order when compromise is confirmed or cannot be ruled out:

1. **Revoke Active Sign-In Sessions & Refresh Tokens:**
   - Entra Admin Center → Users → `<affected_user>` → **Revoke sessions**.
   - Or via Microsoft Graph PowerShell:
     ```powershell
     # Requires User.RevokeSessions.All or equivalent PIM-activated role
     Revoke-MgUserSignInSession -UserId "<USER_OBJECT_ID>"
     ```
2. **Block Sign-In Temporarily (P1/P2):**
   - Set **Account enabled = No** on the cloud account (and disable on-prem `DC-01` AD account if hybrid-synced so password/session cannot re-authenticate).
3. **Force Password Reset:**
   - Reset to a temporary high-entropy password via authorized admin channel (if synced, reset on `DC-01` and force AD Connect delta sync).
4. **Audit & Reset Compromised MFA Methods:**
   - Remove unknown phone numbers, authenticator devices, or FIDO2 keys added after the suspicious sign-in timestamp.
   - Issue **Require re-register multifactor authentication**.
5. **Kill Active Risky Sessions on Endpoints:**
   - Confirm EDR/Defender status on user's workstation (`10.10.0.0/24`) and isolate host if malware/infostealer is suspected.

---

## 4. Deep-Dive Investigation Checklist (7-Day Lookback)

- [ ] Inspect **Entra Sign-In Logs** (Interactive + Non-Interactive) for the preceding 7 days covering IP, ASN, User-Agent, Device ID, and CA status.
- [ ] Review **Entra Audit Logs** for: MFA method additions, new device registrations, app consent grants (`OAuth2PermissionGrant`), role assignments, or password changes.
- [ ] Review **Exchange / M365 Unified Audit Log** for suspicious inbox rules (`forward`, `redirect`, `move to RSS/Archive`, `mark as read`).
- [ ] Verify **Azure / M365 / SaaS Enterprise App** tokens and revoke unauthorized third-party OAuth consents.
- [ ] Check **RD Gateway (`RDGW-01`) / VPN (`FW-HQ-01`)** logs for concurrent credential reuse from the same IP or timestamp.
- [ ] Confirm **Identity Protection** risk state is updated (`Confirm user compromised` or `Dismiss user risk` with documented justification).

---

## 5. Recovery & Post-Incident Actions

1. Re-enable account only after password reset, token revocation, MFA re-registration, and clean endpoint scan confirmation.
2. Monitor the account closely for 72 hours for re-opened alerts.
3. Update Conditional Access named locations / detection thresholds if a false positive or gap was discovered.
4. Complete a blameless Post-Incident Review (PIR) documenting root cause, dwell time, detection gap, and preventive action items.

---

## Sanitization Disclaimer

> All tenant placeholders (`<TENANT_ID>`, `<USER_OBJECT_ID>`), domains (`corp.example.com`), hostnames (`DC-01`, `RDGW-01`, `FW-HQ-01`), and IP examples (`203.0.113.10`, `198.51.100.20`, `10.10.0.0/24`, `10.99.0.0/24`) are synthetic RFC 1918 / RFC 5737 values.
