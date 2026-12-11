# Microsoft Entra ID Identity Security & Incident Response Lab

## Overview

This project demonstrates a hands-on Microsoft Entra ID identity security environment designed to simulate common enterprise identity and access management scenarios.

The lab focuses on the complete identity lifecycle: creating users and security groups, assigning access and administrative roles, reviewing authentication activity, investigating suspicious sign-ins, containing potentially compromised identities, removing unnecessary privileges, and validating remediation through Microsoft Entra audit and sign-in logs.

Rather than focusing only on configuration, the project demonstrates how identity controls can be investigated and used during a security incident.

## Objectives

The objectives of this lab were to:

- Build a small enterprise-style Microsoft Entra ID environment
- Create users representing different business functions
- Implement security groups for role-based access
- Assign administrative and security roles using least-privilege principles
- Configure and validate multifactor authentication
- Analyze Microsoft Entra ID sign-in activity
- Review authentication, device, and location context
- Investigate suspicious or potentially compromised identities
- Contain accounts by revoking active sessions
- Reset compromised credentials
- Remove unnecessary administrative privileges
- Remove inappropriate group memberships
- Validate security actions through Entra ID audit logs

## Technologies Used

- Microsoft Entra ID
- Microsoft Azure
- Microsoft Entra Sign-in Logs
- Microsoft Entra Audit Logs
- Microsoft Entra Security Groups
- Microsoft Entra Administrative Roles
- Multifactor Authentication (MFA)
- Conditional Access / Security Defaults
- Role-Based Access Control (RBAC)
- Microsoft Entra Identity Governance concepts

## Lab Environment

The environment was built around several simulated users representing different organizational responsibilities.

Security groups were created to model departmental and privileged access, including:

- `GRP-Finance`
- `GRP-HR`
- `GRP-IT-Support`
- `GRP-Operations`
- `GRP-Security`

Two identities were then used for deeper security investigation scenarios:

### Marcus Lee

Marcus was used to demonstrate investigation and containment of a privileged identity. His environment included Helpdesk Administrator access and IT support group membership.

The scenario demonstrates how an administrator can investigate authentication activity, disable an identity, revoke active sessions, remove privileged access, remove group membership, and validate those changes through audit logs.

### Jordan Davis

Jordan was used to demonstrate investigation and remediation of a security-focused identity with Security Reader access and membership in the security group.

The scenario includes analysis of sign-in activity, MFA authentication, device and location context, session revocation, credential reset, privilege removal, group membership removal, and audit-log validation.

---

## Architecture

The lab follows a simplified identity-security model:

User Identity  
↓  
Microsoft Entra ID  
↓  
Authentication + MFA  
↓  
Group Membership  
↓  
RBAC / Administrative Roles  
↓  
Application & Resource Access  
↓  
Sign-in + Audit Logging  
↓  
Security Investigation  
↓  
Containment & Remediation

## Phase 1 – Identity Environment Build

The first phase of the lab focused on building the Microsoft Entra ID identity environment that would later be used for access-control testing and security incident scenarios.

### User Provisioning

Multiple test users were created in Microsoft Entra ID to represent employees across different business functions.

These identities provided the foundation for testing:

- Group-based access
- Administrative role assignments
- Multifactor authentication
- Sign-in monitoring
- Identity investigation
- Incident containment
- Privilege removal
- Account remediation

#### User Accounts Created

<img width="901" height="789" alt="02-evidence(3)" src="https://github.com/user-attachments/assets/69cf15de-6839-4d13-8932-8e1fd54968db" />


<img width="1573" height="1146" alt="03-evidence(4)" src="https://github.com/user-attachments/assets/57113745-c700-47c7-a8f1-5795e93dfcc5" />


<img width="1865" height="756" alt="04-evidence(5)" src="https://github.com/user-attachments/assets/a18c491a-7bd0-4fab-abca-e2018ac7c753" />


<img width="1916" height="805" alt="image" src="https://github.com/user-attachments/assets/eccf2078-4459-4ce2-9dfa-a2872657368c" />


The Microsoft Entra ID tenant was populated with simulated employee identities representing different organizational responsibilities.

### Security Group Configuration

Security groups were created to organize access according to business responsibilities.

<img width="1947" height="900" alt="image" src="https://github.com/user-attachments/assets/5d4685a6-0c5a-4bd4-8193-ef9dd738e426" />


| Security Group | Purpose |
| --- | --- |
| `GRP-Finance` | Finance-related access |
| `GRP-HR` | Human Resources access |
| `GRP-IT-Support` | IT support access |
| `GRP-Operations` | Operations-related access |
| `GRP-Security` | Security-related access |

<img width="1948" height="1043" alt="07-evidence(8)" src="https://github.com/user-attachments/assets/09f0a57f-b1b6-49a3-9f7f-ab99e0c9c177" />
<img width="1820" height="912" alt="08-evidence(9)" src="https://github.com/user-attachments/assets/204288e7-03b9-4da0-9a63-dfafd5eb00bc" />
<img width="2017" height="902" alt="09-evidence(10)" src="https://github.com/user-attachments/assets/ca6c5cca-2422-40d1-997f-4d3b84d4e873" />
<img width="1819" height="976" alt="10-evidence(20261211-134655)" src="https://github.com/user-attachments/assets/dd01ce37-ad59-453e-88df-4767c615c754" />
<img width="1839" height="944" alt="11-evidence(20261211-134705)" src="https://github.com/user-attachments/assets/57f979c9-a35d-4c31-8234-6a9b9400d098" />








### Group Membership Assignment

Users were assigned to security groups according to their simulated business responsibilities.

<img width="2030" height="912" alt="13-evidence(20261211-135056)" src="https://github.com/user-attachments/assets/32da08ed-2c40-48b5-8268-143d036869dc" />
<img width="2012" height="859" alt="14-evidence(20261211-135157)" src="https://github.com/user-attachments/assets/c904d1da-e549-42f1-9c66-95f642ac3bec" />
<img width="2048" height="698" alt="15-evidence(20261211-135824)" src="https://github.com/user-attachments/assets/8a38e9b4-d7e3-4803-a762-91183ec51b2c" />





This demonstrates the use of group-based access rather than individually assigning permissions to every identity.

### Role-Based Access Model

The environment follows a simplified access model:

**User → Security Group → Role / Permission → Resource Access**

Administrative privileges were managed separately from standard group membership. This allowed privileged access to be reviewed and removed independently during later security investigations.


Phase 2 – Role-Based and Privileged Access

After establishing the user and group structure, administrative roles were assigned to selected identities to simulate different levels of privileged access within Microsoft Entra ID.

The purpose of these assignments was to create realistic identity-security scenarios where privileged access could later be investigated, contained, and removed.

Marcus Lee – Helpdesk Administrator

Marcus Lee was assigned the Helpdesk Administrator role and added to the GRP-IT-Support security group.

The Helpdesk Administrator role provided Marcus with elevated help-desk capabilities beyond those of a standard user. This simulated an IT support employee who requires additional permissions to perform account-support functions.

Marcus therefore had two forms of access:

Administrative access: Helpdesk Administrator

Group-based access: GRP-IT-Support

This distinction became important during the later security investigation because administrative privileges and group membership had to be reviewed and remediated separately.

Marcus was also used to generate privileged authentication and administrative activity within the lab. This provided activity that could later be reviewed through Microsoft Entra sign-in and audit logs.

Jordan Davis – Security Reader

Jordan Davis was assigned the Security Reader role and added to the GRP-Security security group.

The Security Reader role provided read-only visibility into security-related information without granting the ability to modify security configuration.

Jordan therefore had:

Administrative access: Security Reader

Group-based access: GRP-Security

This configuration represented a security-focused identity that required visibility into security information while maintaining limited administrative privileges.

Least-Privilege Design

The different role assignments demonstrate the principle of least privilege.

Marcus received permissions appropriate for a simulated help-desk function, while Jordan received read-only security access appropriate for a security-focused role.

These permissions also created the baseline necessary for the incident-response portion of the lab, where existing access was reviewed and removed as part of account containment and remediation.


## Phase 3 – Marcus Lee Sign-In Investigation

After establishing Marcus Lee as a privileged identity, authentication activity associated with the account was reviewed using Microsoft Entra ID sign-in logs.

Marcus had previously been assigned the **Helpdesk Administrator** role and was a member of the `GRP-IT-Support` security group. Because the account possessed elevated privileges, authentication activity involving the identity required additional scrutiny.

### Sign-In Log Analysis

Microsoft Entra ID sign-in logs were reviewed to examine Marcus's recent authentication activity.

The investigation identified multiple authentication events, including successful, interrupted, and failed sign-in attempts.


<img width="2048" height="798" alt="18-evidence(20261211-140515)" src="https://github.com/user-attachments/assets/59037a97-0e60-47e9-bea8-6ad223528ff0" />


The sign-in logs provided information that could be used during an identity investigation, including:

- Application accessed
- Authentication status
- Authentication requirement
- Sign-in timestamps
- Error codes
- Device and session information
- Authentication details

### Authentication Investigation

Individual sign-in events were opened for deeper analysis to examine the authentication result and additional context associated with the account activity.


<img width="904" height="1236" alt="19-evidence(20261211-140641)" src="https://github.com/user-attachments/assets/25547a2e-355c-480d-8ade-4b6d5bf54bfa" />
<img width="881" height="882" alt="20-evidence(20261211-140649)" src="https://github.com/user-attachments/assets/db629e53-9d97-4028-ab11-30b3a8a2793b" />



Reviewing the authentication details demonstrated how Microsoft Entra ID telemetry can be used to investigate activity associated with a privileged identity.

### Investigation Outcome

Because Marcus possessed elevated administrative access, the identity was treated as potentially compromised for the purposes of the simulated incident-response scenario.

The investigation therefore moved from **analysis** into **containment and remediation**.

The next phase demonstrates the actions taken to contain the identity, revoke access, and remove unnecessary privileges.

## Phase 4 – Marcus Lee Offboarding & Access Removal

Following the review of Marcus Lee's account and assigned access, an offboarding process was performed to securely remove the identity from the Microsoft Entra ID environment.

Because Marcus had both **Helpdesk Administrator** privileges and membership in the `GRP-IT-Support` security group, the offboarding process required more than simply disabling the account. Existing sessions, administrative privileges, and group-based access also needed to be addressed.

### Disable the User Account

The first offboarding action was to disable Marcus Lee's account, preventing additional interactive sign-ins using the identity.



<img width="1440" height="945" alt="22-evidence(20261211-140944)" src="https://github.com/user-attachments/assets/843bee03-9e3e-4d6c-a5cc-22e4ce1ae0b2" />



### Revoke Existing Sign-In Sessions

Existing sign-in sessions were revoked to invalidate active authentication sessions associated with the account.

**📸 SCREENSHOT 2 GOES HERE**

<img width="2048" height="244" alt="23-evidence(20261211-141002)" src="https://github.com/user-attachments/assets/63691959-fcec-4bb7-92ea-55ceb60dcc1d" />



Microsoft Entra ID confirmed that Marcus Lee's sign-in sessions were successfully revoked.

### Remove Administrative Privileges

Marcus had previously been assigned the **Helpdesk Administrator** role as part of his IT support responsibilities.

During offboarding, this role assignment was removed so the identity no longer retained privileged administrative access.

**📸 SCREENSHOT 3 GOES HERE**

<img width="2048" height="157" alt="24-evidence(20261211-141035)" src="https://github.com/user-attachments/assets/769c49e8-7275-4c87-9e97-75aabd9007a7" />

<img width="1999" height="790" alt="25-evidence(20261211-141042)" src="https://github.com/user-attachments/assets/7e8a8e86-fd58-46ee-a640-722d7c939883" />




### Remove Group-Based Access

Marcus was also removed from the `GRP-IT-Support` security group.

This removed the group-based access associated with his previous IT support responsibilities.


<img width="2048" height="606" alt="26-evidence(20261211-141111)" src="https://github.com/user-attachments/assets/e754633f-38cd-4396-9a7c-ed93fb8cc75b" />


### Validate Account Disablement

A subsequent sign-in attempt using the offboarded account was blocked.


<img width="1892" height="1010" alt="27-evidence(20261211-141228)" src="https://github.com/user-attachments/assets/7a3336c7-1d5c-4060-9a9a-020506a92984" />

<img width="2039" height="849" alt="28-evidence(20261211-143314)" src="https://github.com/user-attachments/assets/55249968-3610-4621-9302-9ec1c1ba7952" />

<img width="813" height="862" alt="29-evidence(20261211-143357)" src="https://github.com/user-attachments/assets/c4c07934-dd96-40d3-8f40-161ec43c2b87" />

<img width="1776" height="1171" alt="30-evidence(20261211-145553)" src="https://github.com/user-attachments/assets/5f63a4d3-4b60-4529-a47b-805fecffde80" />

<img width="860" height="1228" alt="31-evidence(20261211-145758)" src="https://github.com/user-attachments/assets/cdd99dbc-0f3c-464f-bbe4-df3a1aa38127" />

<img width="804" height="877" alt="32-evidence(20261211-145811)" src="https://github.com/user-attachments/assets/4d012c7a-8931-4b01-b319-dd7976d8dacb" />

<img width="876" height="1006" alt="33-evidence(20261211-145816)" src="https://github.com/user-attachments/assets/149f1c19-be17-444b-9ec4-8c347e9fc7af" />






This provided additional validation that the account was no longer available for normal authentication.

### Offboarding Outcome

The completed offboarding process resulted in:

- Marcus Lee's account being disabled
- Existing authentication sessions being revoked
- Helpdesk Administrator privileges being removed
- `GRP-IT-Support` membership being removed
- Subsequent sign-in attempts being blocked

This demonstrates why identity offboarding should address multiple layers of access rather than relying only on account disablement.

## Phase 5 – Jordan Davis Identity Security Investigation & Remediation

Jordan Davis was used to simulate an identity-security investigation involving an account with security-related access.

Before the investigation, Jordan had been assigned the **Security Reader** role and was a member of the `GRP-Security` security group.

Unlike the Marcus Lee scenario, which demonstrated a standard privileged-user offboarding workflow, this scenario focused on reviewing authentication activity and responding to potentially suspicious identity activity.

### Sign-In Activity Review

Microsoft Entra ID sign-in logs were reviewed to analyze Jordan Davis's recent authentication activity.

The logs showed a successful Azure Portal sign-in along with an interrupted authentication event.

**📸 SCREENSHOT 1 GOES HERE**

`01-jordan-signin-activity.png`

```md
![Jordan Davis sign-in activity](screenshots/05-jordan-incident/01-jordan-signin-activity.png)
```

### Authentication & MFA Analysis

The successful authentication event was opened to examine how the identity satisfied its authentication requirements.

The authentication details showed that **multifactor authentication was required** and that the MFA requirement had been satisfied. The authentication policy applied to the sign-in was **Security Defaults**.

**📸 SCREENSHOT 2 GOES HERE**

`02-jordan-authentication-details.png`

```md
![Jordan Davis authentication details](screenshots/05-jordan-incident/02-jordan-authentication-details.png)
```

This demonstrated that MFA was functioning as an additional authentication control within the lab environment.

### Device Analysis

The device information associated with the successful sign-in was also reviewed.

Microsoft Entra ID reported the device as:

- Windows 10
- Microsoft Edge
- **Compliant: No**
- **Managed: No**

**📸 SCREENSHOT 3 GOES HERE**

<img width="2048" height="789" alt="35-evidence(20261211-151138)" src="https://github.com/user-attachments/assets/858e66c2-a6c9-4f5a-9db6-71dbc052dad7" />


<img width="861" height="799" alt="38-evidence(20261211-151252)" src="https://github.com/user-attachments/assets/2c91bec1-9e4a-4812-8869-95543360ae09" />


The successful authentication from an unmanaged and noncompliant device provided additional context that warranted further investigation.

### Location Analysis

Location information associated with the authentication event was reviewed as another source of identity context.

The sign-in was associated with **Edmond, Oklahoma, United States**.

**📸 SCREENSHOT 4 GOES HERE**

<img width="873" height="1183" alt="37-evidence(20261211-151238)" src="https://github.com/user-attachments/assets/d608d16c-f712-4290-976d-72e69621813a" />

<img width="824" height="637" alt="39-evidence(20261211-151311)" src="https://github.com/user-attachments/assets/8fd3a0d6-9430-45f3-bb16-0e4269fd4d52" />



Location information alone does not establish that an authentication event is malicious. Instead, it can be evaluated alongside authentication method, device state, account privileges, historical activity, and other sign-in telemetry.

### Investigation Findings

The investigation identified several important characteristics of the authentication event:

- Jordan successfully authenticated to the Azure Portal
- Multifactor authentication requirements were satisfied
- Security Defaults were applied to the authentication process
- The device was not managed
- The device was not compliant
- The authentication originated from a location that could be evaluated against expected user activity
- Jordan possessed Security Reader access and `GRP-Security` membership

For the simulated security scenario, these findings were sufficient to move the identity into the **containment and remediation** stage.

### Identity Containment and Remediation

After reviewing Jordan Davis's authentication, device, location, and access context, remediation actions were performed to secure the identity.

### Revoke Active Sessions

Jordan's existing sign-in sessions were revoked to invalidate active authentication sessions associated with the account.

**📸 SCREENSHOT 5 GOES HERE**

<img width="2048" height="476" alt="40-evidence(20261211-151448)" src="https://github.com/user-attachments/assets/4566c77f-2146-49b4-846e-794ba0751f59" />


### Reset Account Credentials

The account password was reset as part of the remediation process.

Resetting the credentials ensured that the previous password could no longer be used to authenticate to the account.



<img width="334" height="165" alt="41-evidence(20261211-151557)" src="https://github.com/user-attachments/assets/e9f1aaa3-f4a5-441a-b573-157bcc74c399" />



### Remove Security Reader Privileges

Jordan had previously been assigned the **Security Reader** administrative role.

The role was removed during remediation to eliminate the identity's security-related administrative access.



<img width="453" height="262" alt="43-evidence(20261211-151718)" src="https://github.com/user-attachments/assets/fe75f5e2-e52d-46b9-b35a-e28fc9571535" />


### Remove Security Group Access

Jordan was also removed from the `GRP-Security` security group.

This addressed the group-based access associated with the identity in addition to the direct administrative role assignment.




<img width="1822" height="842" alt="45-evidence(20261211-151816)" src="https://github.com/user-attachments/assets/e6272e86-2886-4883-ade9-3902e258330e" />

### Remediation Validation

Jordan's account permissions were reviewed again after remediation to confirm that the previous privileged access had been removed.



<img width="2048" height="1113" alt="46-evidence(20261211-152438)" src="https://github.com/user-attachments/assets/0b2a5c8c-63ea-4fe8-9d48-435f9e63ab7c" />


### Remediation Outcome

The response process resulted in:

- Existing authentication sessions being revoked
- Account credentials being reset
- Security Reader privileges being removed
- `GRP-Security` membership being removed
- The account's remaining access being reviewed after remediation

This scenario demonstrates how authentication telemetry, device context, identity privileges, and access assignments can be combined during an identity-security investigation and followed by targeted remediation actions.

## Phase 6 – Audit Log Validation

The final phase of the lab focused on validating the identity-management and remediation actions through **Microsoft Entra ID Audit Logs**.

Audit logging provides an important record of administrative activity by showing what action occurred, whether it succeeded, which identity was affected, and which account or service initiated the change.

The audit trail was reviewed for both the **Marcus Lee offboarding scenario** and the **Jordan Davis security-remediation scenario**.

### Marcus Lee – Offboarding Validation

Audit logs were reviewed to validate the administrative actions performed during Marcus Lee's offboarding.

The logs confirmed successful account-management activity, including the disabling of Marcus's account.

**📸 SCREENSHOT 1 GOES HERE**

<img width="1955" height="1138" alt="image" src="https://github.com/user-attachments/assets/a784c60b-7057-42ed-9279-e71af8a96551" />

<img width="1978" height="1010" alt="image" src="https://github.com/user-attachments/assets/322b7cdc-be9b-42c9-bca1-e1e49cc62355" />


The **Disable account** event was recorded with a **Success** status, providing evidence that the account-containment portion of the offboarding process was successfully completed.

Additional audit events were used to validate the removal of Marcus's privileged and group-based access.

### Jordan Davis – Remediation Validation

Audit logs were also reviewed following the Jordan Davis identity-security scenario.

The logs confirmed successful credential-remediation activity, including an administrative password reset.

**📸 SCREENSHOT 2 GOES HERE**

<img width="1975" height="1110" alt="image" src="https://github.com/user-attachments/assets/ba2f1181-a670-4dab-8752-cbd487ea44bb" />

<img width="1961" height="1024" alt="image" src="https://github.com/user-attachments/assets/b152135c-18e5-492e-aeb2-e3a764417ef1" />



The **Reset password (by admin)** event was recorded with a **Success** status, confirming that the credential-remediation action was successfully processed by Microsoft Entra ID.

### Privileged and Group Access Validation

Role and group-management audit events were reviewed to verify that access assigned earlier in the lab was successfully removed during the offboarding and remediation workflows.


The audit trail confirmed successful access-removal activity, including:

- Removal of administrative role assignments
- Removal of security-group memberships
- Successful completion of the corresponding Microsoft Entra ID administrative operations

Together with the account and credential-management logs, these events provide an auditable record of the actions performed throughout the lab.

## Final Validation

The completed lab demonstrated two different identity-management and security workflows.

### Privileged User Offboarding

The Marcus Lee scenario demonstrated how a privileged user can be securely offboarded by:

- Reviewing existing access and authentication activity
- Disabling the user account
- Revoking active sessions
- Removing administrative privileges
- Removing group-based access
- Validating the changes through audit logging

### Identity Security Investigation & Remediation

The Jordan Davis scenario demonstrated how Microsoft Entra ID can be used to:

- Investigate authentication activity
- Review MFA authentication context
- Analyze device and location information
- Review security-related access
- Revoke existing authentication sessions
- Reset account credentials
- Remove administrative privileges
- Remove security-group access
- Validate remediation through audit logging

## Key Takeaways

This project demonstrates how Microsoft Entra ID can support the full identity lifecycle, from **user provisioning and access assignment to authentication analysis, offboarding, security remediation, and audit validation**.

The lab also demonstrates practical application of several identity-security principles:

- Role-Based Access Control (RBAC)
- Least privilege
- Multifactor authentication
- Group-based access management
- Privileged identity review
- Session revocation
- Credential remediation
- Secure user offboarding
- Identity investigation
- Audit-log analysis

