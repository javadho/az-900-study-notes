# Describe Azure identity, access, and security

[← Back to Describe Azure architecture and services](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe Azure identity, access, and security](https://learn.microsoft.com/en-us/training/modules/describe-azure-identity-access-security/) · study notes with summaries, diagrams and a mock exam.

## Describe Azure directory services

Microsoft Entra ID is Microsoft's cloud-based identity and access management service. It lets people sign in to Microsoft cloud applications and to cloud applications that you build. If you have used on-premises Active Directory, it will feel familiar; the difference is that **you control the identity accounts** while **Microsoft keeps the service available worldwide**.

Connecting on-premises Active Directory to Microsoft Entra ID adds protection at no extra cost. On its own, on-premises Active Directory does not watch sign-in behaviour, but once it is connected, Microsoft can detect suspicious sign-ins, such as those from unexpected locations or unknown devices.

### Who uses Microsoft Entra ID?

- **IT administrators:** Control access to applications and resources based on workload and security requirements.

- **App developers:** Add standards-based features to the apps they build, such as single sign-on or support for a user's existing credentials.

- **Users:** Manage their own identities and do maintenance tasks such as self-service password reset.

- **Online service subscribers:** Microsoft 365, Azure and Dynamics CRM Online subscribers already use Microsoft Entra ID to sign in to their accounts.

### What does Microsoft Entra ID do?

- **Authentication:** Verifies identity before granting access, including self-service password reset, multifactor authentication, banned password lists and smart lockout.

- **Single sign-on (SSO):** Lets one identity access multiple applications.

- **Application management:** Manages cloud and on-premises apps through Application Proxy, SaaS app integration and the My Apps portal.

- **Device management:** Supports device registration and management through tools such as Microsoft Intune and enables device-based Conditional Access policies that limit access to known devices.

<img src="images/module-5-identity-access-security/image38.png" width="516" alt="Diagram showing Microsoft Entra ID at the center with spokes connecting to Authentication, Single sign-on, App Management, and Device Management capabilities." />

### Connecting on-premises AD with Microsoft Entra ID

Without a connection, you would maintain two separate sets of identities: one in on-premises Active Directory and one in Microsoft Entra ID. Microsoft Entra Connect bridges the gap by synchronizing user identities between the two. Users then get a consistent experience, including SSO, multifactor authentication and self-service password reset, whether they use on-premises or cloud resources.

### Microsoft Entra Domain Services

Microsoft Entra Domain Services provides managed domain services (**domain join, group policy, LDAP, and Kerberos and NTLM authentication**) without requiring you to deploy or maintain domain controllers in the cloud. It is especially useful for **legacy applications** that cannot use modern authentication, because you can lift and shift them into a managed domain.

**Note:** Here, a domain is a shared system for managing users, sign-ins, access, and computer settings—not just a website address.

**Note:** LDAP (Lightweight Directory Access Protocol) helps apps look up directory information; Kerberos (a protocol name, not an acronym) and NTLM (NT LAN Manager) help verify identity. Kerberos is generally preferred, while NTLM supports some older systems.

Because Domain Services integrates with your existing Microsoft Entra tenant, users sign in with their existing credentials, and existing groups and user accounts carry over.

- **How it works:** You define a unique namespace (the domain name), and Azure deploys **two** Windows Server domain controllers into your chosen region. This pair is called a **replica set**. Azure manages, patches and backs up the domain controllers for you, with encryption at rest using Azure Disk Encryption.

- **Synchronization:** Synchronization is **one-way**, from Microsoft Entra ID to the managed domain. You can create resources directly in the managed domain, but they are not synchronized back. In a hybrid setup, Microsoft Entra Connect syncs on-premises AD DS to Microsoft Entra ID, which then syncs to the managed domain.

<img src="images/module-5-identity-access-security/image39.png" width="483" alt="Diagram showing the identity sync flow from on-premises Active Directory through Microsoft Entra Connect to Microsoft Entra ID and Domain Services." />

Applications, services and VMs in Azure that connect to the managed domain can then use domain join, group policy, LDAP and Kerberos or NTLM authentication.

## Describe Azure authentication methods

Authentication establishes the identity of a person, service or device by requiring credentials. Common methods in Azure include **passwords**, **single sign-on**, **multifactor authentication** and **passwordless sign-in**. Modern approaches aim to improve both security and convenience.

<img src="images/module-5-identity-access-security/image40.png" width="508" alt="Diagram comparing Password Only, Multifactor Authentication, and Passwordless methods across security and convenience. Passwordless scores highest on both scales." />

Passwordless sign-in rates high on both security and convenience, while passwords alone are low on security but high on convenience.

### Single sign-on

Single sign-on (SSO) lets a user sign in once and access multiple trusted applications. It reduces password sprawl, which lowers the chance of credential-related incidents and cuts account lockouts and reset work. It also simplifies lifecycle management, because access is tied to one identity and is easy to update or remove when roles change.

**Note:** SSO is only as secure as the initial authenticator, because every later connection relies on that first sign-in.

### Multifactor authentication

Multifactor authentication (MFA) asks for an extra factor during sign-in, so a stolen password alone is not enough. The factors fall into three categories:

- **Something you know:** A password or challenge question.

- **Something you have:** A code sent to a mobile phone.

- **Something you are:** A biometric such as a fingerprint or face scan.

Microsoft Entra multifactor authentication is the Microsoft service that provides these capabilities, letting users choose an additional form of verification such as a phone call or mobile app notification.

### Passwordless authentication

Passwords remain a usability and risk challenge even with MFA. Passwordless methods remove the password entirely and replace it with a trusted device plus a biometric or PIN. Microsoft Entra ID supports three passwordless options:

<img src="images/module-5-identity-access-security/image41.png" width="582" alt="Three-card comparison of Windows Hello for Business, Microsoft Authenticator, and FIDO2 Security Keys showing authentication type, form factor, and best-fit scenario for each." />

- **Windows Hello for Business:** Best for information workers with their own Windows PC. Biometric and PIN credentials are tied to the device, and PKI (Public Key Infrastructure) integration and built-in SSO give seamless access to on-premises and cloud resources.

- **Microsoft Authenticator app:** Turns an iOS or Android phone into a strong sign-in factor. The user gets a notification, matches the number shown on screen and confirms with a biometric or PIN.

- **FIDO2 security keys:** Unphishable hardware keys (typically USB, also Bluetooth or NFC) based on the open FIDO2 and WebAuthn standard. The user registers the key and selects it at sign-in, so no password exists to be exposed or guessed.

## Describe Azure external identities

An external identity is a person, device or service that exists outside your tenant. Microsoft Entra External ID provides the capabilities for interacting securely with users beyond your tenant boundary.

### Why external identities matter

Organizations often need to collaborate with partners, suppliers, vendors and contractors. External identities let those users reach approved resources with their existing credentials while your team still enforces access policies.

External identities can sound like single sign-on, but they cover cross-tenant and consumer scenarios. External users bring their own identities, whether work accounts, government-issued digital identities or social identities such as Google or Facebook. The external identity provider manages authentication, and you manage authorization to your applications with Microsoft Entra ID or Azure AD B2C.

<img src="images/module-5-identity-access-security/image42.png" width="517" alt="Diagram showing the three Microsoft Entra External ID capabilities: B2B Collaboration creates guest users in your directory, B2B Direct Connect uses mutual trust for Teams shared channels without directory presence, and External ID for Customers manages consumer access in a separate tenant." />

### External ID capabilities

Three capabilities make up External ID, and you can combine them depending on your collaboration goals:

| **Capability**                                    | **What it does**                                                                                                    | **Directory presence**                                                                          |
|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| B2B collaboration                                 | Lets external users sign in to your Microsoft or internal applications with their preferred identity                | Represented in your directory, typically as guest users                                         |
| B2B direct connect                                | Sets up a two-way trust with another Microsoft Entra tenant; currently supports Teams shared channels               | Not represented in your directory; visible in the shared channel and Teams admin center reports |
| External ID for customers (formerly Azure AD B2C) | Publishes SaaS or custom apps to consumers and customers with identity and access management handled by External ID | Consumers managed separately from your workforce directory                                      |

<img src="images/module-5-identity-access-security/image43.png" width="538" alt="Comparison cards for the three External ID capabilities showing who uses each, how access works, directory presence, and best-fit scenarios." />

### Manage guest access over time

Microsoft Entra ID lets administrators or authorized users invite guests from other tenants, including people using social identities such as Microsoft accounts. To make sure guests keep only the access they need, you can run access reviews. Guests or a decision maker recertify (attest to) the access, reviewers give input on each user's continued need based on Microsoft Entra ID suggestions, and you then remove access for guests who no longer need it.

## Describe Azure Conditional Access

Conditional Access is a tool that Microsoft Entra ID uses to allow or deny access to resources based on identity signals, such as **who the user is**, **where they are** and **what device they are using**. It helps IT administrators **empower users to be productive wherever and whenever**, and **protect critical assets**.

It also makes multifactor authentication more granular. A user at a known location might not be challenged for a second factor, while a user with unusual sign-in signals or at an unexpected location might be.

- **Signals:** Conditional Access collects information such as the user's location, device or the application being accessed.

- **Decision:** Based on those signals, it decides to allow full access, require a second factor or block access, for example when the location is unusual or marked high risk.

- **Enforcement:** It carries out the decision by allowing access, denying it or challenging for a multifactor authentication response.

<img src="images/module-5-identity-access-security/image44.png" width="437" alt="Diagram showing the conditional access pipeline: signals such as user role, location, and device are evaluated, then enforced as allow, require MFA, or block." />

### When can I use Conditional Access?

- **Require MFA by role, location or network:** For example, for administrators or for people connecting from outside trusted network locations.

- **Require approved client apps:** For example, limit which email applications can connect to your email service.

- **Require managed devices:** A managed device is one that meets your security and compliance standards.

- **Block untrusted sources:** Such as sign-ins from unknown or unexpected locations.

<img src="images/module-5-identity-access-security/image45.png" width="490" alt="Diagram showing four conditional access scenarios: MFA for privileged roles, approved client apps only, require managed devices, and block untrusted sources, each with their signals and enforcement actions." />

## Describe Azure role-based access control

The principle of least privilege says you should grant only the access needed to complete a task. If someone only needs to read a storage blob, give them read access to that blob, not write access or access to other blobs. Managing permissions at that level person by person would be tedious, so Azure provides Azure role-based access control (Azure RBAC).

Azure offers built-in roles that describe common access rules, and you can define your own. Each role has a set of permissions, and anyone assigned to the role, individually or through a group, receives them all. If you add a new engineer to the engineers' group, they automatically get the same access as the rest of the group, and new resources that the role is pointed at become available to everyone in it.

### How is role-based access control applied to resources?

Azure RBAC is applied to a scope, which is the **resource** or **set of resources** the access applies to. The scopes, from broadest to narrowest, are:

<img src="images/module-5-identity-access-security/image46.png" width="565" alt="A diagram showing Azure RBAC scope hierarchy from broadest to narrowest: Management Group, Subscription, Resource Group, and Resource. Each scope level shows example roles like Owner, Contributor, and Reader, with color-coded arrows indicating that permissions inherit downward from parent to child scopes." />

- **Management group:** A collection of multiple subscriptions.

- **Subscription:** A single subscription.

- **Resource group:** A container for related resources.

- **Resource:** A single resource.

Azure RBAC is hierarchical: permissions granted at a parent scope are inherited by all child scopes.

- **Owner at the management group:** The user can manage everything in every subscription in that group.

- **Reader at the subscription:** Group members can view every resource group and resource in the subscription.

### How is Azure RBAC enforced?

Azure RBAC is enforced on any action that passes through Azure Resource Manager, the management service for organizing and securing cloud resources. You usually reach Resource Manager through the Azure portal, Azure Cloud Shell, Azure PowerShell and the Azure CLI.

Azure RBAC uses an allow model. If one role assignment gives you read permission on a resource group and another gives you write permission on the same group, you have both.

**Note:** Azure RBAC **does not enforce permissions** at the **application** or **data** level. Your application must handle its own security.

## Describe the Zero Trust model

Zero Trust is a security model that assumes the worst case and protects resources accordingly. It assumes a breach has already happened and verifies every request as though it came from an uncontrolled network. Modern IT teams need a model that adapts to complex environments, embraces a mobile workforce and protects people, devices, applications and data wherever they are. Microsoft recommends Zero Trust, built on three guiding principles:

- **Verify explicitly:** Always authenticate and authorize based on all available data points.

- **Use least privilege access:** Limit user access with **Just-In-Time** and **Just-Enough-Access** (JIT/JEA), risk-based adaptive policies and data protection.

- **Assume breach:** Limit the potential impact and segment access, verify end-to-end encryption, and use analytics for visibility, threat detection and better defenses.

<img src="images/module-5-identity-access-security/image47.png" width="672" alt="Diagram showing the three Zero Trust guiding principles: Verify explicitly, Use least privilege access, and Assume breach, each with key actions listed." />

### Adjusting to Zero Trust

Traditional perimeter-based networks were restricted, protected and generally assumed safe: only managed computers could join, VPN access was tightly controlled and personal devices were often blocked. Zero Trust flips that. Instead of assuming a device is safe because it sits inside a trusted network, it requires everyone to authenticate and then grants access based on that authentication rather than on location.

### Example in practice

Suppose a user signs in from an unmanaged device on a public network. Zero Trust still evaluates identity signals, device state and risk before granting access. You might allow access to low-risk apps, require MFA for sensitive systems or block the sign-in entirely when risk is too high. In short, **access decisions are continuous and context-aware**, not based only on where the request comes from.

<img src="images/module-5-identity-access-security/image48.png" width="523" alt="Diagram comparing traditional perimeter security, which trusts based on network location, with Zero Trust, which verifies every request using identity, device, and risk signals." />

## Describe defense in depth

The objective of defense in depth is to protect information and stop unauthorized people from stealing it. The strategy uses a series of mechanisms to slow the advance of an attack that aims to gain unauthorized access to data.

### Layers of defense in depth

Picture the layers with the data at the centre and every other layer working to protect it. If one layer is breached, the next is already in place to prevent further exposure. This removes reliance on any single layer, slows an attack and produces alerts that security teams can act on, automatically or manually. Azure provides security tools and features at every layer.

<img src="images/module-5-identity-access-security/image49.png" width="484" alt="Diagram showing seven defense-in-depth layers from Physical Security (outermost) to Data (innermost), each with its role and key actions listed." />

| **Layer**           | **Role**                                                   | **Key actions**                                                                          |
|---------------------|------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Physical security   | First line of defense; protects hardware in the datacenter | Control access to buildings and hardware                                                 |
| Identity and access | Controls access to infrastructure and change control       | Use SSO and MFA; audit events and changes                                                |
| Perimeter           | Protects against network-based attacks                     | Use DDoS protection and perimeter firewalls                                              |
| Network             | Limits communication between resources                     | Segment, deny by default, restrict inbound and outbound access, secure on-premises links |
| Compute             | Secures virtual machines                                   | Secure VM access; use endpoint protection and keep systems patched                       |
| Application         | Keeps applications secure and free of vulnerabilities      | Store secrets in Azure Key Vault; make security a design requirement                     |
| Data                | Controls access to operational and customer data           | Encrypt at rest and in transit; manage keys with Azure Key Vault                         |

Attackers are almost always after data, whether it is stored in a **database**, on **disks inside virtual machines**, in **SaaS applications such as Office 365** or in **cloud storage**. Regulatory requirements often dictate the controls the data layer must have.

## Describe encryption and key management in Azure

**Encryption** protects data confidentiality by making it **unreadable to unauthorized users**.

### Encryption at rest and in transit

- **Encryption at rest:** Protects data while it is stored, such as in databases, disks and storage accounts.

- **Encryption in transit:** Protects data while it moves between services, applications and users.

A strong security posture includes both. Consider a line-of-business application that stores customer records in Azure Storage and Azure SQL: the data should be encrypted while stored in those services and while it moves between application tiers, APIs and user devices.

<img src="images/module-5-identity-access-security/image50.png" width="672" alt="Diagram showing encryption at rest protecting databases, disks, and storage, and encryption in transit protecting data moving between application tiers and users, with Azure Key Vault managing secrets, encryption keys, and certificates for both." />

### Key management with Azure Key Vault

Azure Key Vault is a service for securely storing and controlling access to three kinds of items:

- **Secrets:** Such as connection strings and passwords.

- **Encryption keys:** Used for at-rest and in-transit protection.

- **Certificates:** Such as those used for TLS and SSL.

**Note:** An encryption key is a digital key used to encrypt (lock) data and decrypt (unlock) it for authorized use.

**Note:** A certificate is a digital ID for a website, service, or device; it helps others verify its identity and establish a secure connection.

Key Vault centralizes secret and key management so sensitive values are not stored in application code or configuration files.

<img src="images/module-5-identity-access-security/image51.png" width="501" alt="Diagram showing Azure Key Vault as a central hub managing three categories: secrets such as passwords and connection strings, encryption keys for at-rest and in-transit protection, and certificates for TLS and SSL. Benefits include access control, key rotation, and usage auditing." />

### Why key management matters

- **Control access:** Decide who can view, use and rotate keys and secrets, which also separates duties.

- **Rotate keys:** Update keys over time, and set rotation policies and alerts so teams are told before keys expire and services are not disrupted.

- **Audit usage:** Track key and secret use to reduce risk and support compliance reporting.

When applications retrieve secrets from Key Vault at runtime by using managed identities, teams reduce hard-coded credentials and improve secret governance. At a fundamentals level, remember that Azure Key Vault is the primary Azure service for secure key and secret storage.

## Describe Microsoft Defender for Cloud

Defender for Cloud is a security posture management and threat protection service. It monitors **cloud**, **on-premises**, **hybrid** and **multicloud** resources and gives recommendations and alerts to improve your security posture. It helps you harden resources, track risk and respond to threats, and in Azure it is natively integrated and quick to enable.

### Coverage across cloud and hybrid environments

Because Defender for Cloud is Azure-native, many Azure services can be monitored without extra deployment. For **hybrid** and **multicloud** estates, it extends visibility so security teams can work from one control plane. When needed, it can deploy data collection components for security insights. Azure Arc can extend Defender plans to non-Azure machines, and Cloud Security Posture Management (CSPM) can assess **multicloud** resources without agents.

- **Azure-native protections:** Detects threats across **Azure PaaS** services such as App Service, Azure SQL and Azure Storage; provides **data security assessments** for services such as Azure SQL and Storage; and reduces brute-force exposure on networks through just-in-time VM access and restrictive port policies (VM access ports stay closed unless an authorized user needs temporary access, limiting opportunities for password guessing).

- **Hybrid resources:** Protects non-Azure servers and prioritizes alerts for your environment. To cover on-premises machines, deploy Azure Arc and enable Defender for Cloud's enhanced security features.

- **Other clouds:** Protects resources in AWS and GCP. For connected AWS environments it extends **CSPM** recommendations and compliance assessments, Defender for Containers protections to Amazon EKS clusters and Defender for Servers protections to EC2 instances.

### Assess, secure and defend

Defender for Cloud meets three needs when you manage the security of resources and workloads in the cloud and on-premises:

<img src="images/module-5-identity-access-security/image52.png" width="567" alt="Diagram showing three pillars of Defender for Cloud: Continuously Assess, Secure, and Defend." />

- **Continuously assess:** Know your security posture and identify and track vulnerabilities. It includes vulnerability assessment for virtual machines, container registries and SQL servers. Defender for servers integrates natively with Microsoft Defender for Endpoint, giving access to findings from Microsoft Defender Vulnerability Management.

- **Secure:** Harden resources and services with the Microsoft cloud security benchmark (MCSB). Defender for Cloud builds on Azure Policy, so controls can be scoped at **management group, subscription or tenant level**. New resources are evaluated against best practices and prioritized recommendations are surfaced. Recommendations are grouped into security controls and used to calculate a secure score, so teams can see their posture at a glance and prioritize improvements.

- **Defend:** Detect and resolve threats to resources, workloads and services through security alerts and advanced threat protection.

### Security alerts and advanced threat protection

When Defender for Cloud detects a threat anywhere in your environment, it generates a security alert. Alerts:

- **Describe:** The details of the affected resources.

- **Suggest:** Remediation steps.

- **Respond:** In some cases, offer an option to trigger a logic app in response.

Alerts from Defender for Cloud or from integrated security products can be exported. Kill-chain analysis automatically correlates related alerts so you can see the full story of an attack: where it started, which resources were affected and what the impact was.

Advanced threat protection covers resources such as virtual machines, SQL databases, containers, web applications and networks, with protections that include just-in-time VM access and adaptive application controls.

## Summary: why and when to use each identity, access and security service

Azure identity, access and security services share one goal: making sure the right people, and only the right people, get the right access, while your data and workloads stay protected and watched. The trade-off is between convenience and control: the more sensitive the resource, the stricter the checks you add.

### Where identity and security fit in the Azure ecosystem

- **Microsoft Entra ID:** The cloud identity service behind Azure and Microsoft 365. Use it as the one place that knows who your people are and signs them in, wherever they work.

  - **Microsoft Entra Connect:** Use it when you still have on-premises Active Directory and want one consistent set of identities in both places.

  - **Microsoft Entra Domain Services:** Use it when older apps need domain join, group policy, LDAP or Kerberos but you do not want to run domain controllers yourself.

- **Authentication methods:** How a person proves who they are. Pick the method that matches how sensitive the access is.

  - **Single sign-on:** Sign in once and reach many apps. Use it to cut password fatigue and simplify access changes.

  - **Multifactor authentication:** Adds a second proof, such as a phone prompt, so a stolen password is not enough. Use it for anything important.

  - **Passwordless:** Replaces the password with a device plus a biometric or PIN (Windows Hello for Business, Microsoft Authenticator or FIDO2 keys). Use it when you want the best security and convenience together.

- **External identities:** Let partners, suppliers and customers use their own identities. Use B2B collaboration for guests, B2B direct connect for Teams shared channels and External ID for customers.

- **Conditional Access:** Decides at sign-in whether to allow, challenge or block based on who, where and which device. Use it to require MFA, managed devices or approved apps, or to block risky sign-ins.

- **Azure role-based access control (Azure RBAC):** Gives people only the permissions they need, at a chosen scope that is inherited downward. Use it to follow least privilege without managing each person one by one.

- **Zero Trust:** A mindset rather than a product: verify explicitly, use least privilege and assume breach. Use it to guide every access decision instead of trusting a network location.

- **Defense in depth:** A layered approach from physical security to data, so no single failure exposes everything. Use it to decide which protection belongs at each layer.

- **Encryption and Azure Key Vault:** Encryption keeps stored and moving data unreadable to outsiders, and Key Vault safely holds the secrets, keys and certificates behind it. Use both to protect data and keep credentials out of code.

- **Microsoft Defender for Cloud:** Assesses your posture, recommends fixes and alerts you to threats across Azure, on-premises and other clouds. Use it to see and improve your overall security in one place.

- **Choosing between them:** Identity services decide who someone is, access controls decide what they can do and security tools protect and watch the result. Add stronger controls such as MFA, Conditional Access and Zero Trust for sensitive systems, and keep sign-in simple for low-risk ones.

## AZ-900 Mock Exam — Azure Identity, Access, and Security

Practice exam based on the identity, access and security topics in this document only; it is not a complete AZ-900 exam. Choose the single best answer for each question. Suggested time: 25 minutes. Score: 1 point per question.

### Questions

1.** What does Microsoft Entra Connect do?**

> A\) Deploys domain controllers into your Azure region
>
> **B)** Synchronizes user identities between on-premises Active Directory and Microsoft Entra ID
>
> C\) Blocks sign-ins from unknown locations
>
> D\) Stores secrets, keys and certificates

2.** Which service provides domain join, group policy, LDAP and Kerberos/NTLM authentication without requiring you to run domain controllers?**

> A\) Microsoft Entra Connect
>
> B\) Azure Key Vault
>
> C\) Microsoft Entra External ID
>
> **D)** Microsoft Entra Domain Services

**3. How does synchronization work for a Microsoft Entra Domain Services managed domain?**

> **A)** One-way, from Microsoft Entra ID to the managed domain
>
> B\) Two-way, so resources created in the managed domain sync back to Microsoft Entra ID
>
> C\) One-way, from the managed domain to Microsoft Entra ID
>
> D\) There is no synchronization; accounts must be recreated manually

**4. Which of the following is an example of "something the user has" in multifactor authentication?**

> A\) A password
>
> B\) A fingerprint
>
> **C)** A code sent to a mobile phone
>
> D\) The answer to a challenge question

**5. What important caution applies to single sign-on (SSO)?**

> A\) It requires a separate password for every application
>
> **B)** It is only as secure as the initial authenticator
>
> C\) It cannot be combined with multifactor authentication
>
> D\) It increases the number of account lockouts

**6. Which set lists the passwordless options supported by Microsoft Entra ID?**

> **A)** Windows Hello for Business, Microsoft Authenticator and FIDO2 security keys
>
> B\) SMS codes, security questions and passwords
>
> C\) Smart lockout, banned password lists and self-service password reset
>
> D\) Azure Arc, Microsoft Intune and Azure Key Vault

7.** Which External ID capability supports Teams shared channels with external users who are not represented in your directory?**

> A\) B2B collaboration
>
> B\) External ID for customers
>
> C\) Microsoft Entra Connect
>
> **D)** B2B direct connect

8.** What helps make sure guest users keep only the access they still need?**

> A\) Azure Arc
>
> B\) Secure score
>
> **C)** Access reviews
>
> D\) Azure Policy

**9. Which sequence best describes how Conditional Access works at sign-in?**

> **A)** It collects signals, makes a decision and enforces it
>
> B\) It encrypts the data, rotates the keys and audits their use
>
> C\) It assesses, secures and defends the environment
>
> D\) It verifies explicitly, uses least privilege and assumes breach

10.** You want users to reach an application only from devices that meet your security and compliance standards. Which Conditional Access scenario applies?**

> A\) Block access from untrusted sources
>
> B\) Require managed devices
>
> **C)** Require approved client apps
>
> D\) Require MFA for administrators

**11. A group is assigned the Reader role at a subscription scope. What can its members do?**

> A\) View only the subscription settings, not the resource groups
>
> B\) Fully manage every resource in the subscription
>
> **C)** View every resource group and resource in the subscription
>
> D\) Nothing until the role is assigned again on each resource

12.** Azure RBAC is enforced on actions that pass through which service?**

> A\) Azure Key Vault
>
> B\) Microsoft Entra Connect
>
> C\) Microsoft Defender for Cloud
>
> **D)** Azure Resource Manager

13.** Which set lists the guiding principles of the Zero Trust model?**

> **A)** Encrypt, rotate and audit
>
> B\) Verify explicitly, use least privilege access and assume breach
>
> C\) Assess, secure and defend
>
> D\) Allow, deny and challenge

14.** In the defense-in-depth model, which layer uses DDoS protection to filter large-scale attacks?**

> **A)** Perimeter
>
> B\) Physical security
>
> C\) Compute
>
> D\) Application

15.** Which layer sits at the centre of the defense-in-depth model, with every other layer protecting it?**

> A\) Network
>
> B\) Identity and access
>
> C\) Perimeter
>
> **D)** Data

**16. Which statement describes encryption in transit?**

> A\) It protects data stored in databases, disks and storage accounts
>
> B\) It removes the need for encryption keys
>
> **C)** It protects data while it moves between services, applications and users
>
> D\) It verifies a user's identity before granting access

**17. Which Azure service securely stores and controls access to secrets, encryption keys and certificates?**

> A\) Microsoft Entra ID
>
> B\) Azure Policy
>
> **C)** Azure Key Vault
>
> D\) Azure Arc

18.** How can applications retrieve secrets from Key Vault at runtime without hard-coded credentials?**

> A\) By using managed identities
>
> B\) By using guest accounts
>
> **C)** By using FIDO2 security keys
>
> D\) By using domain controllers

19.** Which Defender for Cloud area groups recommendations into security controls, aligns them to the Microsoft cloud security benchmark and calculates a secure score?**

> A\) Defend
>
> **B)** Continuously assess
>
> C\) Kill-chain analysis
>
> D\) Secure

**20. What extends Defender for Cloud protection to on-premises machines?**

> A\) Microsoft Entra Connect
>
> **B)** Azure Arc
>
> C\) Azure Key Vault
>
> D\) Conditional Access

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. B — Microsoft Entra Connect bridges on-premises Active Directory and Microsoft Entra ID by synchronizing identities, so users have one consistent experience.

2\. D — Microsoft Entra Domain Services is a managed domain that Azure operates for you, which suits legacy apps that cannot use modern authentication.

3\. A — Synchronization flows one way from Microsoft Entra ID to the managed domain, and resources created in the managed domain are not synchronized back.

4\. C — A phone that receives a code is something the user has; passwords and challenge questions are something they know, and a fingerprint is something they are.

5\. B — Every later connection relies on the first sign-in, so SSO is only as secure as the initial authenticator.

6\. A — Microsoft Entra ID supports Windows Hello for Business, the Microsoft Authenticator app and FIDO2 security keys for passwordless sign-in.

7\. D — B2B direct connect sets up mutual trust with another tenant, and its users are visible in the shared channel but are not directory members.

8\. C — Access reviews let guests or decision makers recertify access so you can remove it for guests who no longer need it.

9\. A — Conditional Access gathers signals such as user, location and device, decides, and then enforces by allowing, denying or requiring MFA.

10\. B — A managed device is one that meets your standards, and Conditional Access can require access only from such devices.

11\. C — Azure RBAC is hierarchical, so permissions granted at a parent scope are inherited by all child scopes.

12\. D — Azure RBAC is enforced on any action against an Azure resource that goes through Azure Resource Manager.

13\. B — Zero Trust is built on verifying explicitly, using least privilege access and assuming breach.

14\. A — The perimeter layer uses DDoS protection and firewalls to defend against network-based attacks before they affect users.

15\. D — The data to be secured is at the centre, and all other layers work to protect it.

16\. C — Encryption in transit protects data as it moves, while encryption at rest protects data that is stored.

17\. C — Azure Key Vault is the primary Azure service for secure key and secret storage.

18\. A — Managed identities let applications fetch secrets at runtime, which reduces hard-coded credentials.

19\. D — The Secure area builds on Azure Policy and surfaces prioritized recommendations that feed the secure score.

20\. B — Deploying Azure Arc and enabling Defender for Cloud's enhanced security features extends protection to on-premises servers.

</details>

