# Active Directory IAM & Access Governance Investigation

## Executive Summary

This project simulates an enterprise Identity and Access Management (IAM) investigation involving excessive user privileges within an Active Directory environment.

An IT employee was intentionally assigned unauthorized membership in a Finance security group, allowing access to restricted financial information. The investigation focused on identifying excessive permissions, validating business risk, implementing least privilege remediation, and collecting Windows security event evidence.

The final outcome demonstrated successful revocation of unauthorized resource access while restoring the employee's legitimate departmental access.

## Project Objectives

- Conduct an identity and access review.
- Evaluate role-based access control (RBAC).
- Identify excessive group memberships.
- Investigate unauthorized access to sensitive resources.
- Enforce least privilege and separation of duties.
- Analyze Windows Security Event Logs.
- Validate remediation through practical access testing.

## Technologies Used

- Windows Server
- Active Directory Domain Services (AD DS)
- PowerShell
- Oracle VirtualBox
- NTFS Permissions
- Server Message Block (SMB)
- Windows Security Event Logs
- Active Directory Security Groups

## 1. Active Directory Environment Validation

Validated the domain infrastructure, organizational units, and existing employee identities before conducting the access review.

| Component | Configuration |
|---|---|
| Domain | corp.test |
| Domain Controller | DC01.corp.test |
| Authentication | Active Directory |
| Access Model | Role-Based Access Control |
| Administration | PowerShell |

![Domain Validation](01-AD-Environment-Validation%28a%29.png)

![Organizational Unit Validation](01-AD-Environment-Validation%28b%29.png)

## 2. Departmental Security Groups

Reviewed existing security groups to establish the organization's role-based access structure.

| Security Group | Business Function |
|---|---|
| IT-Staff | Information Technology |
| Security-Analysts | Information Security |
| HR-Staff | Human Resources |
| Finance-Staff | Finance |

Departmental security groups provide centralized access management and reduce the need to assign permissions directly to individual users.

![Departmental Security Groups](02-Departmental-Security-Groups.png)

## 3. Identity and Access Review

Conducted a baseline review of employee identities, organizational unit placement, departmental group memberships, and privileged access.

| Employee | Department | Authorized Group |
|---|---|---|
| John Smith | IT | IT-Staff |
| Alex Carter | Information Security | Security-Analysts |
| Sarah Johnson | Human Resources | HR-Staff |
| Michael Davis | Finance | Finance-Staff |

The initial review confirmed that departmental group memberships aligned with organizational unit placement.

The Domain Admins membership review also confirmed that only the Administrator account was listed.

Missing Department attributes were identified and populated to improve identity governance and administrative visibility.

![Identity Access Review](03-Identity-Access-Review.png)

## 4. Excessive Privilege Identification

### Simulated Security Finding

An unauthorized group membership was intentionally introduced by adding John Smith, an IT employee, to the Finance-Staff security group.

PowerShell command:

    Add-ADGroupMember -Identity "Finance-Staff" -Members jsmith

The resulting memberships included:

- Domain Users
- IT-Staff
- Finance-Staff

This configuration violated the intended departmental access model and introduced a separation-of-duties concern.

![Excessive Access Identified](04-Excessive-Access-Identified.png)

### Business Risk

In a production environment, excessive permissions could expose an organization to:

- Unauthorized disclosure of financial information.
- Insider threats and accidental data exposure.
- Unauthorized modification or deletion of sensitive records.
- Regulatory and compliance violations.
- Increased exposure following account compromise.

The presence of excessive permissions alone does not establish malicious intent or account compromise.

## 5. Resource-Level Access Controls

Created a restricted Finance directory containing simulated confidential financial information.

Resource:

    C:\Finance\Confidential.txt

Configured NTFS permissions using security groups and removed inherited permissions.

| Security Principal | Permission |
|---|---|
| Finance-Staff | Modify |
| Administrators | Full Control |
| SYSTEM | Full Control |

The Finance directory was subsequently published through an SMB share named FinanceLab.

This configuration demonstrated how resource authorization depends on accurate identity and security group management.

![NTFS Access Control](05-NTFS-Access-Control.png)

## 6. Unauthorized Resource Access Validation

Tested access to the restricted Finance resource using John Smith's domain credentials.

    net use Z: \\DC01.corp.test\FinanceLab /user:CORP\jsmith *

    Get-Content Z:\Confidential.txt

The employee successfully accessed the simulated confidential financial records.

The temporary password-change requirement was cleared for controlled lab testing to simulate an employee with an established password.

### Root Cause

The unauthorized access resulted from excessive Active Directory security group membership rather than an incorrectly configured resource permission.

Although the Finance resource was restricted to authorized security principals, incorrect group membership allowed an unauthorized employee to inherit Finance access.

![Unauthorized Resource Access](06-Unauthorized-Resource-Access.png)

## 7. Remediation and Access Revocation

Removed the unauthorized Finance-Staff membership using PowerShell.

    Remove-ADGroupMember -Identity "Finance-Staff" -Members jsmith -Confirm:$false

Following removal, the employee's remaining group memberships were reviewed and access to the Finance resource was tested again.

The SMB drive mapping succeeded, but attempting to read the confidential file returned:

- Access is denied
- PermissionDenied
- UnauthorizedAccessException

This confirmed that the employee could no longer read the restricted financial records.

![Access Revocation Validated](07-Access-Revocation-Validated.png)

## 8. Security Event Log Investigation

Investigated Windows Security Event Logs to establish an audit trail of the security group membership changes.

PowerShell query:

    Get-WinEvent -FilterHashtable @{
        LogName='Security'
        ID=4728,4729
        StartTime=(Get-Date).AddHours(-2)
    } -MaxEvents 10 |
    Format-List TimeCreated, Id, Message

### Relevant Security Events

| Event ID | Description |
|---|---|
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |

### Investigation Timeline

| Timestamp | Activity |
|---|---|
| 12/03/2026 9:34:11 PM | Unauthorized Finance membership added |
| 12/03/2026 9:43:39 PM | Unauthorized Finance membership removed |

Total duration of excessive group membership: 9 minutes and 28 seconds.

The event records identified the responsible administrative account, affected employee, target security group, and timestamps.

![Security Event Audit](08-Security-Event-Audit.png)

## 9. Final Least Privilege Validation

Verified the employee's final account status and security group memberships.

    Get-ADUser jsmith -Properties Department |
    Select-Object Name, Enabled, Department

    Get-ADPrincipalGroupMembership jsmith |
    Select-Object Name

| Validation Check | Final Result |
|---|---|
| Employee account enabled | True |
| Department | IT |
| IT-Staff membership | Present |
| Domain Users membership | Present |
| Finance-Staff membership | Removed |
| Restricted Finance file access | Denied during remediation testing |

During an additional lab exercise, the employee account was temporarily disabled and its IT membership removed. This action was reconsidered because the investigation did not establish account compromise or employee termination.

The account was re-enabled and its legitimate IT membership restored.

This reinforced the importance of proportionate remediation and maintaining business continuity.

![Least Privilege Validation](09-Least-Privilege-Validation.png)

## Security Recommendations

To reduce excessive privilege risks in an enterprise environment, I recommend:

- Conducting periodic user access reviews and access certifications.
- Implementing formal approval workflows for sensitive group memberships.
- Enforcing least privilege and separation of duties.
- Monitoring Windows Security Events 4728 and 4729 through a SIEM.
- Generating alerts for unexpected changes to sensitive security groups.
- Maintaining accurate departmental identity attributes.
- Implementing documented joiner, mover, and leaver processes.
- Validating effective resource permissions after access changes.
- Reviewing active sessions and authentication tokens when revoking sensitive access.
- Requiring password changes following temporary password issuance.

## Security Framework Alignment

This project demonstrates concepts associated with the following security controls:

| Framework | Control |
|---|---|
| NIST SP 800-53 AC-2 | Account Management |
| NIST SP 800-53 AC-3 | Access Enforcement |
| NIST SP 800-53 AC-5 | Separation of Duties |
| NIST SP 800-53 AC-6 | Least Privilege |
| NIST SP 800-53 AU-6 | Audit Record Review, Analysis, and Reporting |
| CIS Control 5 | Account Management |
| CIS Control 6 | Access Control Management |
| CIS Control 8 | Audit Log Management |

This alignment illustrates relevant security principles and does not constitute formal compliance certification.

## Skills Demonstrated

- Identity and Access Management (IAM)
- Active Directory Security
- Identity Governance and Administration (IGA) Concepts
- Role-Based Access Control (RBAC)
- Least Privilege Enforcement
- Access Reviews and Entitlement Analysis
- PowerShell Administration
- NTFS and SMB Security
- Windows Security Event Analysis
- Root Cause Analysis
- Security Risk Assessment
- Remediation Validation
- Security Documentation

## Conclusion

This investigation demonstrated how excessive Active Directory group membership can expose sensitive organizational resources even when resource-level permissions are correctly configured.

By reviewing identity entitlements, validating unauthorized access, revoking excessive permissions, and analyzing security audit events, the investigation demonstrated a practical approach to identity security and access governance.

The final account configuration retained legitimate departmental permissions while removing unauthorized Finance access.

Effective IAM requires balancing security, accountability, least privilege, and business continuity.

## Lab Disclaimer

All activities were performed in a controlled virtual lab environment using simulated employee identities and fictional financial information. No production systems or real confidential data were involved.
