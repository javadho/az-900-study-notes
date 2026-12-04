# Authentication vs Authorization

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Authentication vs Authorization — John Savill](https://www.youtube.com/watch?v=GA-yNu6aFMk&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/authentication-vs-authorization/5f3d209a507d7e6ddaa9785c03615336b23208d9.png" width="540" alt="Diagram" />

*AuthN proves who you are, then AuthZ decides what you can do. Solid = on the board, dashed = added for AZ-900.*

## Summary

Authentication (AuthN) is about validating identity: proving you really are who you claim to be. You prove it with one or more factors: something you know (a password or PIN), something you are (a biometric such as a fingerprint or face), or something you have (a token, phone or trusted PC). Using two or more different factor types together is multifactor authentication (MFA), which is far harder to break than a password alone. In Azure, Microsoft Entra ID (the service formerly called Azure Active Directory) is the identity provider that does this checking.

Authorization (AuthZ) only happens after authentication succeeds, and it answers a different question: what is this identity allowed to do? In Azure that is mainly handled by role-based access control (RBAC). You create a role assignment that combines who (a user, group, service principal or managed identity), a role (a set of permissions such as Reader or Contributor) and a scope (management group, subscription, resource group or single resource). Permissions granted at a higher scope are inherited by everything below it, so the best practice is least privilege: give only the access needed, at the narrowest scope that works.

## AZ-900 exam tips

- Memory hook: AuthN = "who are you?" (identity), AuthZ = "what can you do?" (permissions). Authentication always comes first.

- MFA means two or more different factor types (know / are / have). Two passwords is still a single factor.

- Microsoft Entra ID is Azure's identity service and was formerly named Azure Active Directory (Azure AD); older videos and some exam questions may use either name.

- Azure RBAC role assignment = security principal + role definition + scope. Know the main built-in roles: Owner (full access, can grant access), Contributor (manage resources but cannot grant access), Reader (view only), User Access Administrator (manage access only).

- RBAC permissions inherit downward: management group → subscription → resource group → resource. Assign at the lowest scope that meets the need (least privilege).

- Conditional Access (in Entra ID) uses signals like user, location and device to decide whether to allow sign-in, require MFA, or block, which often shows up alongside AuthN questions.
