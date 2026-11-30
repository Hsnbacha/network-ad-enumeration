# Security Assessment Findings

## 1. Overview

A security assessment is not complete when enumeration or testing finishes. The results must be analysed, validated, documented, and communicated in a way that helps an organisation understand and address security risks.

A professional security finding should explain:

- What was identified.
- Where the issue exists.
- How it was validated.
- Why it matters.
- What the potential impact is.
- How the organisation can remediate it.

This document presents a structured approach to documenting findings from authorised network and Active Directory security assessments.

## 2. Finding Structure

Use a consistent structure for every finding.

| Field | Description |
|---|---|
| Finding ID | Unique reference, e.g. AD-001 |
| Title | Short description of the issue |
| Severity | Critical, High, Medium, Low, or Informational |
| Affected asset | Host, service, account, or configuration |
| Description | Explanation of the observation |
| Evidence | Sanitised output or screenshot |
| Impact | Potential technical and business consequences |
| Recommendation | Practical remediation guidance |
| References | Relevant security standards or vendor guidance |
| Status | Open, In Progress, or Resolved |

## 3. Severity Classification

Severity should reflect the likelihood and impact of exploitation, not simply the presence of a configuration issue.

| Severity | General interpretation |
|---|---|
| Critical | Severe impact with a credible path to major compromise |
| High | Significant security impact requiring prompt attention |
| Medium | Meaningful risk with limited scope or additional prerequisites |
| Low | Limited impact or difficult-to-exploit weakness |
| Informational | Observation or improvement opportunity without a demonstrated vulnerability |

Where possible, use the Common Vulnerability Scoring System (CVSS) for applicable vulnerabilities.

CVSS is not a substitute for business-context risk assessment. A configuration weakness may require additional context before a defensible severity can be assigned.

Reference: [FIRST — CVSS](https://www.first.org/cvss/)

## 4. Example Finding: SMB Signing Not Required

**Finding ID:** NET-001

**Title:** SMB Signing Is Not Required

**Severity:** Medium — illustrative only; actual severity depends on exposure and environment.

**Affected service:** SMB

**Description:**

During an authorised assessment, the SMB configuration on an in-scope Windows host was reviewed.

The service configuration indicated that SMB signing was not required.

SMB signing helps protect message integrity and can reduce the risk of certain relay and interception scenarios.

**Evidence:**

Example of a sanitised assessment record:

```text
Host: 192.0.2.10
Service: SMB
Port: 445/tcp
Signing: Enabled but not required
```

The address above is reserved for documentation examples and does not identify a real target.

**Potential impact:**

Where other conditions permit, insufficient SMB signing enforcement may increase exposure to NTLM relay attacks.

This finding alone does not demonstrate that a successful relay attack is possible.

**Recommendation:**

- Review SMB signing requirements across relevant Windows systems.
- Enforce signing where operationally supported.
- Review NTLM usage and relay exposure.
- Monitor authentication activity.
- Validate the change through an authorised retest.

**References:**

- [Microsoft Learn — SMB signing](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
- [Microsoft Security — NTLM overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/ntlm-overview)

## 5. Example Finding: Excessive Privileged Group Membership

**Finding ID:** AD-001

**Title:** Unnecessary Privileged Group Membership

**Severity:** High — illustrative only; validate actual privileges and exposure.

**Affected asset:** Active Directory service account

**Description:**

An account used by an application was identified as a member of a privileged security group.

The account's documented business purpose did not establish a requirement for the level of access assigned.

**Evidence:**

```text
Account: svc_application
Group: <PRIVILEGED_GROUP>
Membership: Confirmed in authorised lab
```

All account and group names in this example are fictional.

**Potential impact:**

If the service account is compromised, excessive privileges could increase the attacker's ability to access sensitive systems or perform unauthorised administrative actions.

**Recommendation:**

- Confirm the service account owner.
- Identify the application's actual permission requirements.
- Remove unnecessary group memberships through change control.
- Consider managed service accounts where appropriate.
- Review privileged group membership periodically.

## 6. Example Finding: Potentially Stale Enabled Accounts

**Finding ID:** AD-002

**Title:** Enabled Accounts With No Recent Logon Activity

**Severity:** Low to Medium — depends on account purpose, access level, and supporting evidence.

**Description:**

The directory review identified enabled accounts with no recent recorded logon activity.

Inactive accounts may retain access even when they are no longer required.

**Evidence:**

```text
Account: user_example
Enabled: True
LastLogonDate: Older than the organisation's review threshold
```

This is a fictional example. A last-logon timestamp alone does not establish that an account is unused.

**Potential impact:**

Unnecessary active accounts increase the organisation's identity attack surface.

**Recommendation:**

- Confirm account ownership and business purpose.
- Validate logon activity using appropriate domain-wide records.
- Check application and service dependencies.
- Disable accounts confirmed as unnecessary.
- Establish periodic account reviews.

## 7. Example Finding: Unnecessary Anonymous SMB Access

**Finding ID:** NET-002

**Title:** Unnecessary Anonymous SMB Access

**Severity:** Medium — subject to the information exposed and environmental context.

**Description:**

An authorised assessment identified SMB access that did not require normal authenticated user credentials.

The accessible resources should be reviewed to determine whether anonymous access is intentional and appropriately restricted.

**Evidence:**

```text
Host: 192.0.2.20
Service: SMB
Port: 445/tcp
Anonymous access: Observed
Resource access: Restricted test share
```

**Potential impact:**

Unnecessary anonymous access may expose information that should be restricted to authorised users.

**Recommendation:**

- Disable unnecessary guest or anonymous access.
- Review share and NTFS permissions.
- Apply least-privilege access
