
# Active Directory IAM Security Investigation & Incident Management

## Executive Summary

This project simulates an enterprise Identity and Access Management (IAM) security investigation within Corp Federal Credit Union (CFCU), a fictional financial institution.

The investigation focuses on identifying excessive Active Directory permissions, assessing unauthorized resource access, analyzing Windows Security event logs, and implementing remediation consistent with the principle of least privilege.

Jira Service Management was incorporated to demonstrate the complete security incident management lifecycle, including incident classification, investigation documentation, evidence collection, remediation, and closure.

## Project Objectives

- Establish an enterprise Active Directory environment.
- Implement role-based access control (RBAC).
- Identify unauthorized security group membership.
- Investigate excessive access permissions.
- Validate unauthorized access to restricted resources.
- Analyze Windows Security event logs.
- Remediate excessive privileges.
- Document and resolve a security incident using Jira Service Management.
- Validate remediation while preserving legitimate business access.

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows Server | Enterprise identity infrastructure |
| Active Directory Domain Services | Identity and access management |
| PowerShell | Account administration and security auditing |
| Windows Event Viewer | Security event analysis |
| NTFS Permissions | File-level access control |
| SMB | Network resource access validation |
| Jira Service Management | Security incident management |
| Oracle VirtualBox | Virtualized lab infrastructure |

## Enterprise Lab Environment

**Organization:** Corp Federal Credit Union (CFCU)

**Domain:** corp.test

**Domain Controller:** DC01

The environment was expanded to simulate a financial institution with:

- 31 employee accounts
- 6 departmental organizational units
- 7 custom security groups
- 10 pre-staged workstation accounts
- Windows Server domain controller
- Windows 11 client virtual machine
- Jira Service Management service desk

### Organizational Structure

| Department | Security Group |
|---|---|
| Information Technology | IT-Staff |
| Information Security | Security-Analysts |
| Human Resources | HR-Staff |
| Finance | Finance-Staff |
| Risk and Compliance | Compliance-Staff |
| Lending | Lending-Staff |

A separate Security-Leadership group was established to represent Information Security leadership.

Group membership is used to represent departmental roles without automatically granting administrative privileges.

## 1. Active Directory Environment Validation

Validated the Active Directory domain, organizational units, user accounts, and supporting identity infrastructure.

![Active Directory Environment](01-AD-Environment-Validation(a).png)

![Active Directory Validation](01-AD-Environment-Validation(b).png)

## 2. Departmental Security Groups

Established departmental security groups to support role-based access control and centralized permission management.

This structure supports consistent access provisioning based on employee responsibilities.

![Departmental Security Groups](02-Departmental-Security-Groups.png)

## 3. Identity and Access Review

Reviewed employee account attributes and security group memberships to establish expected departmental access.

The affected employee, John Smith (jsmith), was assigned to the Information Technology department.

![Identity Access Review](03-Identity-Access-Review.png)

## 4. Excessive Access Identification

An unauthorized Finance-Staff group membership was intentionally introduced to simulate an excessive privilege condition.

### Investigation Findings

- Affected account: jsmith
- Authorized department: Information Technology
- Authorized group: IT-Staff
- Unauthorized group: Finance-Staff
- Security concern: Excessive access permissions

### Business Risk

Unauthorized access to financial resources could introduce:

- Confidential data exposure
- Insider threat risk
- Regulatory compliance concerns
- Segregation of duties violations
- Unauthorized modification of sensitive information

![Excessive Access Identified](04-Excessive-Access-Identified.png)

## 5. Resource Access Control

Created a simulated confidential Finance resource protected through NTFS permissions and departmental security group membership.

The Finance-Staff group was granted access to the restricted resource.

This configuration demonstrates how Active Directory group membership can directly influence access to sensitive business information.

![NTFS Access Control](05-NTFS-Access-Control.png)

## 6. Unauthorized Resource Access Validation

Established an SMB connection using the affected employee's credentials.

The employee successfully accessed a simulated confidential Finance file despite belonging to the Information Technology department.

This confirmed that the excessive group membership created an actual access control weakness rather than merely an administrative discrepancy.

![Unauthorized Resource Access](06-Unauthorized-Resource-Access.png)

## 7. Remediation and Access Revocation

Removed the unauthorized Finance-Staff membership from the affected employee account.

Established a new authenticated SMB connection to validate the updated access permissions.

Access to the restricted Finance file was denied following remediation.

![Access Revocation Validated](07-Access-Revocation-Validated.png)

## 8. Windows Security Event Analysis

Reviewed Windows Security event logs to identify evidence of the unauthorized group membership change and subsequent remediation.

| Event ID | Description |
|---|---|
| 4728 | A member was added to a security-enabled global group |
| 4729 | A member was removed from a security-enabled global group |

### Incident Timeline

| Event | Timestamp |
|---|---|
| Unauthorized group membership added | December 3, 2026 — 9:34:11 PM |
| Unauthorized group membership removed | December 3, 2026 — 9:43:39 PM |
| Simulated exposure duration | 9 minutes, 28 seconds |

These events provide an auditable record of security group membership changes and demonstrate the importance of identity-related security monitoring.

![Security Event Audit](08-Security-Event-Audit.png)

## 9. Least Privilege Validation

Validated the affected employee's final account configuration following remediation.

### Final Account State

- Account enabled
- Authorized IT-Staff membership retained
- Unauthorized Finance-Staff membership removed
- Restricted Finance file access denied

During the investigation, the account was temporarily disabled and legitimate departmental membership was removed.

These actions were subsequently reversed after determining that the excessive permission condition did not justify full account disablement.

This demonstrated the importance of proportionate remediation, business continuity, and preserving legitimate employee access.

![Least Privilege Validation](09-Least-Privilege-Validation.png)

## 10. Security Incident Management Using Jira

Jira Service Management was implemented to simulate an enterprise security incident management workflow.

The completed technical investigation was retrospectively documented within the CFCU IT Service Desk.

### Incident Details

| Field | Value |
|---|---|
| Incident ID | IT-1 |
| Incident Title | Unauthorized Active Directory Finance Group Membership |
| Classification | Identity and Access Management |
| Priority | High |
| Affected Account | jsmith |
| Responsible Department | Information Security |
| Status | Resolved |
| Resolution | Fixed |

### Incident Management Lifecycle

1. Created and classified the security incident.
2. Assigned the incident to an analyst.
3. Transitioned the incident to Work in Progress.
4. Documented investigation findings through internal notes.
5. Assessed business and security risks.
6. Documented remediation and validation results.
7. Attached technical investigation evidence.
8. Configured the Fixed resolution option.
9. Resolved the incident.

### Investigation Documentation

Recorded the affected identity, unauthorized security group membership, Windows Security event evidence, and confirmed resource access.

Internal notes documented the investigation findings, risk assessment, and recommended remediation actions.

![Jira Incident Documentation](10_Jira_Incident_Documentation.png)

### Remediation and Evidence Collection

Documented the removal of unauthorized group membership, reviewed Event ID 4729, and confirmed that restricted resource access was successfully revoked.

Technical screenshots were attached to support investigation findings and remediation validation.

![Jira Remediation Evidence](11_Jira_Remediation_Evidence.png)

### Incident Resolution

The incident was resolved after documenting the successful remediation and preservation of legitimate departmental access.

A Fixed resolution was configured within Jira to support consistent incident closure.

![Jira Incident Resolved](12_Jira_Incident_Resolved.png)

## 11. Root Cause Analysis

The root cause was an intentionally simulated unauthorized security group membership that granted an employee access beyond their legitimate business responsibilities.

The investigation demonstrated how improper identity provisioning or insufficient access governance can result in unauthorized resource access.

No evidence of actual account compromise was established within the simulated scenario.

## 12. Security Recommendations

| Recommendation | Security Benefit |
|---|---|
| Periodic access reviews | Identify excessive or outdated permissions |
| Formal access approval workflows | Prevent unauthorized privilege assignments |
| Security group change monitoring | Improve detection of unauthorized changes |
| Role-based access control | Align permissions with business responsibilities |
| Segregation of duties | Reduce conflicts of interest and excessive access |
| Centralized security logging | Improve investigation and audit capabilities |
| Incident documentation | Establish accountability and remediation traceability |
| Post-remediation validation | Confirm security controls are functioning effectively |

## 13. Security Framework Alignment

This project demonstrates practices aligned with selected security framework controls.

### NIST SP 800-53

| Control | Description |
|---|---|
| AC-2 | Account Management |
| AC-3 | Access Enforcement |
| AC-5 | Separation of Duties |
| AC-6 | Least Privilege |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis, and Reporting |
| IR-4 | Incident Handling |
| IR-5 | Incident Monitoring |

### CIS Controls v8

| Control | Description |
|---|---|
| Control 5 | Account Management |
| Control 6 | Access Control Management |
| Control 8 | Audit Log Management |
| Control 17 | Incident Response Management |

Framework references represent conceptual alignment and do not constitute formal compliance certification.

## 14. Skills Demonstrated

- Identity and Access Management (IAM)
- Active Directory administration
- Role-Based Access Control (RBAC)
- Security group auditing
- Access governance
- Least privilege enforcement
- Segregation of duties
- PowerShell administration
- Windows Security event analysis
- NTFS and SMB access control
- Security incident investigation
- Root cause analysis
- Risk assessment
- Incident response and remediation
- Jira Service Management
- IT Service Management (ITSM)
- Security evidence collection
- Technical documentation
- Business continuity considerations

## 15. Future Enhancements

- Centralized SIEM integration
- Automated security group change alerts
- Group Policy security hardening
- Automated employee onboarding and offboarding
- Privileged access monitoring
- Formal access request and approval workflows
- Periodic access certification
- Additional security incident simulations

## Conclusion

This project demonstrates an end-to-end enterprise security investigation involving identity governance, excessive permissions, unauthorized resource access, security event analysis, and remediation.

The integration of Jira Service Management extends the investigation beyond technical execution by demonstrating incident ownership, documentation, evidence management, and formal incident closure.

The project emphasizes risk-based decision-making, least privilege, accountability, and maintaining legitimate business operations while addressing security weaknesses.

## Disclaimer

This project was conducted in a controlled homelab environment for educational and professional development purposes.

Corp Federal Credit Union is a fictional organization. Employee identities, financial resources, and security incidents are simulated.

No production systems, actual customer financial information, or employer infrastructure were involved in the technical investigation.
