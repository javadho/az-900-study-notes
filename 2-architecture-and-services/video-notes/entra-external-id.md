# Microsoft Entra External ID

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Microsoft Entra External ID — John Savill](https://www.youtube.com/watch?v=G5_z4PFgn2o&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=45)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/entra-external-id/1004e015945d516af19461a7eb8dcdb9567b34aa.png" width="540" alt="Diagram" />

*Partners (B2B) and customers (B2C) under the Entra External ID umbrella. Solid = on the board; dashed box = added current-Azure context.*

## Summary

Microsoft Entra External ID is the umbrella for letting people outside your organisation sign in to your apps and resources. The board splits them into two groups: partners, who collaborate with your staff (business-to-business, B2B), and customers, who use an app you publish (business-to-consumer, B2C). Your own staff live in your workforce Entra tenant, either created directly in the cloud or synced from on-premises Active Directory Domain Services (AD DS) with Entra Connect.

With B2B collaboration, a partner is invited (or signs up through a self-service user flow) and appears in your tenant as a guest user, but keeps signing in with their own identity: their Entra work account, a personal Microsoft account, Google, Facebook, an email one-time passcode, or their company's SAML/WS-Fed identity provider. Because the guest is an object in your tenant, your Conditional Access policies apply to them too. B2B direct connect is different: two Entra organisations set up a mutual trust, no guest object is created, and today it is used for Teams shared channels. Customers are kept completely separate in their own isolated tenant (Azure AD B2C on the board) with full branding and sign-up/sign-in user flows, typically using social IDs. Since May 2025 new customers get this through Entra External ID in an external tenant instead of Azure AD B2C.

## AZ-900 exam tips

- B2B = partners/collaborators; they show up in YOUR workforce tenant as guest users and use their OWN credentials (you don't manage their passwords).

- B2C / customer identity = consumers of your app; they live in a SEPARATE, isolated tenant with custom branding and user flows, often signing in with social IDs like Google or Facebook.

- B2B direct connect = mutual trust between two Entra tenants with NO guest account created; currently used for Microsoft Teams shared channels.

- Guest users are still subject to your Conditional Access policies (e.g. require MFA for guests).

- Hybrid identity: on-premises AD DS users are synced to Microsoft Entra ID with Microsoft Entra Connect (formerly Azure AD Connect).

- Board vs current Azure: Azure AD is now Microsoft Entra ID, and Azure AD B2C stopped being sold to new customers on 1 May 2025. New customer-facing apps use Microsoft Entra External ID in an external tenant. Expect either name on the exam.
