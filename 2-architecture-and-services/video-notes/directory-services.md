# Directory Services in Azure

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Directory Services in Azure — John Savill](https://www.youtube.com/watch?v=E4__JBVE25I&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/directory-services/image1.png" width="445" alt="Diagram" />

*Part 1: Microsoft Entra ID as the cloud identity provider, wrapped by Conditional Access.*

<img src="images/directory-services/image2.png" width="447" alt="Diagram" />

*Part 2: Hybrid identity. Solid border = on the board; dashed border = added context.*

## Summary

Microsoft Entra ID (formerly Azure AD) is the cloud identity provider. Microsoft 365, Dynamics and Azure all use it, and your own apps can federate to it using modern web protocols (OAuth, OpenID Connect, SAML, WS-Fed). Every sign-in passes through Conditional Access, which checks signals such as who the user is, where they are and whether their device is registered or joined and managed by Intune, before allowing access. Entra Internet Access and Entra Private Access extend the same identity and Conditional Access checks to internet traffic and to private apps (on-prem or in a VNet) without a traditional VPN.

Most organisations still run Active Directory Domain Services (AD DS) on-premises: domain controllers holding users, groups and computers, organised into OUs for delegation and Group Policy, and using DNS, Kerberos/NTLM and LDAP. Entra Connect Sync (a full server-based sync engine) or Entra Cloud Sync (a lightweight agent configured from the cloud) copies those identities up to Entra ID. When older apps moved to Azure VMs still need Kerberos, NTLM, LDAP or domain join, Entra Domain Services provides a managed domain in a VNet: Microsoft runs the domain controllers (a replica set), and identities sync one way from Entra ID into it. Connectivity back to on-prem uses a site-to-site VPN or ExpressRoute.

## AZ-900 exam tips

- Entra ID is not AD DS in the cloud: Entra ID speaks web protocols (OAuth, OIDC, SAML), while AD DS speaks Kerberos, NTLM and LDAP and uses OUs and Group Policy.

- Need Kerberos/NTLM/LDAP, domain join or Group Policy for Azure VMs without managing domain controllers? Pick Microsoft Entra Domain Services (formerly Azure AD DS). Microsoft deploys and patches two DCs per replica set.

- Sync from on-prem AD DS to Entra ID uses Entra Connect Sync or Entra Cloud Sync (lighter agent, Microsoft's preferred option for new deployments). Sync into Entra Domain Services is one way from Entra ID; objects created in the managed domain don't sync back.

- Conditional Access is the policy engine of Entra ID: if a question mentions conditions such as location, device compliance or risk before granting access (or requiring MFA), the answer is Conditional Access.

- Intune is mobile device management (MDM). Devices can be Entra registered (personal devices) or Entra joined (corporate devices), and that device state is a Conditional Access signal.

- All product names on the board are current: Azure AD became Microsoft Entra ID in 2023, and older exam questions may still use 'Azure AD' or 'Azure AD DS'. Entra Internet Access and Private Access together are sold as Global Secure Access.
