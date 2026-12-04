# Microsoft Entra overview

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Microsoft Entra overview — John Savill](https://www.youtube.com/watch?v=bSIF_GjaCmo&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

Two things on the board are out of date:

- **Azure AD is now Microsoft Entra ID.** It's the same service under a new name, so treat the two as the same on the exam.

- **Permissions management has been retired.** New purchases stopped on April 1, 2025, and end of support was pushed from October 1, 2025, to November 1, 2025. Its multicloud permission features moved into Microsoft Defender for Cloud, so it's unlikely to be a correct answer now.

<img src="images/microsoft-entra-overview/image1.png" width="463" alt="Diagram" />

*The Microsoft Entra product family (solid = on the board, dashed = added context)*

<img src="images/microsoft-entra-overview/image2.png" width="497" alt="Diagram" />

*Verified ID's issue → present → verify flow, and lifecycle workflows for joiners and leavers (dashed = added examples)*

## Summary

Microsoft Entra is the umbrella name for Microsoft's identity and access products. On this board Savill covers four of them.

- Entra ID (the board still says Azure AD) is the cloud directory: it holds users, groups, devices and apps, gives users single sign-on (SSO) to SaaS apps, and also gives non-human things such as apps and scripts their own workload identities.

- Verified ID lets a trusted organization, such as a bank or university, issue a digital credential to you. You keep it in a wallet and present it to anyone who needs proof, and that verifier checks it against a shared trust system without having to call the issuer.

- Permissions management looked across AWS, Azure and GCP to show which permissions each identity has versus what it actually uses, flag risky ones, right-size them, and grant extra rights only on demand. Microsoft has since retired it as a standalone product.

- Identity governance makes sure the right people have the right access for the right length of time: **entitlement management** bundles access into packages people can request, **access reviews** have managers re-confirm who still needs access, **Privileged Identity Management** (PIM) gives admin roles just-in-time instead of permanently, and **lifecycle workflows** run automatic tasks when someone joins the company (pre-hire, hire day) or leaves (before, on and after the last day).

## AZ-900 exam tips

- Name change: Azure Active Directory (Azure AD) is now Microsoft Entra ID. The board and older questions say Azure AD; current exam wording says Entra ID. Treat them as the same service.

- Entra is the product family; Entra ID is the directory inside it. AZ-900 focuses mostly on Entra ID: SSO, MFA, Conditional Access, B2B/B2C external identities and Entra Domain Services.

- Permissions management (board) → retired. New sales stopped 1 April 2025 and support ended in late 2025 (pushed from 1 October to 1 November). It's unlikely to be a correct answer now; multicloud permission insights moved into Microsoft Defender for Cloud.

- PIM = just-in-time, time-limited admin access with approval. Access reviews = periodically re-checking who still needs access. Both are least-privilege tools.

- Workload identities are identities for software (apps, service principals, managed identities), not people. Pick them when a script or app needs to sign in to Azure.

- Authentication vs authorization: Entra ID proves who you are (authentication). Azure RBAC decides what you can do on resources (authorization). The RBAC arrows on the board are about permissions, not sign-in.
