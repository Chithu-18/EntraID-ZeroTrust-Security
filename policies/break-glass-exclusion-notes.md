# Conditional Access Policy Notes & Break-Glass Exclusions

## 1. Placeholder Replacement Map

Before importing any policy JSON into Microsoft Graph (`https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies`), replace every placeholder below with real tenant-specific identifiers from your target tenant `<TENANT_ID>`:

| Placeholder | Description | Source |
| :--- | :--- | :--- |
| `<TENANT_ID>` | Microsoft Entra ID Tenant GUID | Entra Admin Center → Overview |
| `<BREAK_GLASS_USER_01_OBJECT_ID>` | Object ID of primary cloud-only emergency account (`bg-admin-01@<TENANT_ID>.onmicrosoft.com`) | Entra → Users |
| `<BREAK_GLASS_USER_02_OBJECT_ID>` | Object ID of secondary cloud-only emergency account (`bg-admin-02@<TENANT_ID>.onmicrosoft.com`) | Entra → Users |
| `<BREAK_GLASS_GROUP_ID>` | Security group containing only the two emergency access accounts | Entra → Groups |
| `<PRIVILEGED_ADMINS_GROUP_ID>` | Optional supplemental group for custom admin accounts | Entra → Groups |
| `<TEMP_LEGACY_MIGRATION_EXCLUSION_GROUP_ID>` | Time-boxed exclusion group used only during legacy client discovery (remove prior to full enforcement) | Entra → Groups |
| `<PHISHING_RESISTANT_AUTH_STRENGTH_ID>` | Auth Strength GUID (built-in Phishing-Resistant MFA strength ID in your tenant) | Entra → Protection → Authentication methods → Strengths |

> **Note on Role Template IDs in `ca-001-require-mfa-admins.json`:** The six UUIDs listed under `includeRoles` are standard, publicly documented Microsoft Graph directory role template IDs: Global Administrator (`62e90394-...`), Security Administrator (`194ae4cb-...`), SharePoint Administrator (`f28a1f50-...`), Privileged Role Administrator (`e8611ab8-...`), Billing Administrator (`b0f54661-...`), and User Administrator (`fe930be7-...`). Double-check `Get-MgDirectoryRoleTemplate` in your tenant before deployment.

---

## 2. Break-Glass Exclusion Governance

Every Conditional Access policy in this repository excludes emergency access accounts via **both** `excludeGroups` (`<BREAK_GLASS_GROUP_ID>`) and explicit `excludeUsers` (`<BREAK_GLASS_USER_01_OBJECT_ID>`, `<BREAK_GLASS_USER_02_OBJECT_ID>`).

### Why Exclude Break-Glass Accounts?
1. **Prevents Tenant Lockout:** Misconfigured locations, broken federation/AD Connect sync (`DC-01`), MFA provider outages, or overly broad block policies (`CA-002` / `CA-003`) could otherwise lock out every administrator simultaneously.
2. **Defense-in-Depth Redundancy:** Including both the security group and explicit user object IDs prevents accidental removal from the group from silently breaking emergency recovery—while any membership modification triggers a SIEM alert.
3. **Strict Monitoring Trade-off:** Because Break-Glass accounts bypass Conditional Access, **compensating controls are mandatory**:
   - Cloud-only accounts (no dependency on on-premises `DC-01` AD DS).
   - High-entropy 24+ character passwords stored in split physical custody + hardware FIDO2 keys.
   - Zero assigned mailboxes or daily administrative activity.
   - Real-time P1 alert triggered on **any** interactive or non-interactive sign-in attempt, password change, MFA change, or group membership update.

---

## 3. Safe Deployment Sequence

1. Export all existing Conditional Access policies to an encrypted backup before making changes.
2. Replace placeholders and validate JSON syntax (`jq . policies/ca-001-require-mfa-admins.json`).
3. Confirm in `ca-001-require-mfa-admins.json` that you either supply the valid built-in `authenticationStrength.id` OR remove `authenticationStrength` if starting with standard `builtInControls: ["mfa"]`.
4. Deploy with `"state": "enabledForReportingButNotEnforced"` (**Report-Only**) for **7–14 days**.
5. Review **Entra Sign-In Logs → Conditional Access (Report-Only)** and remediate any legacy SMTP/IMAP scripts or service accounts flagged by `CA-002`.
6. Use the **What If** tool to test representative personas (Standard User, Admin, Service Account, Break-Glass).
7. Obtain Change Advisory Board (CAB) approval before switching `"state"` to `"enabled"`.

---

## Sanitization Disclaimer

> All tenant IDs, object IDs, domains, and hostnames (`DC-01`, `corp.example.com`) are placeholders. Review and validate against your tenant's live directory role templates and authentication strength policies before production use.
