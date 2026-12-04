# Conditional Access and MFA

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Conditional Access and MFA — John Savill](https://www.youtube.com/watch?v=DFwERh9Xxk0&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/conditional-access-and-mfa/image1.png" width="540" alt="Diagram" />

*Sign-in: apps trust Entra ID, Conditional Access checks the sign-in, and the token gives SSO (solid = on the board, dashed = added context)*

<img src="images/conditional-access-and-mfa/image2.png" width="540" alt="Diagram" />

*MFA factor types, and what you get with free security defaults vs Entra ID P1+ (solid = on the board, dashed = added context)*

## Summary

Apps are set up to trust Entra ID (Azure AD on the board), so they don't keep their own passwords. A user signs in once to Entra ID from their device and receives a token. The apps accept that token, which is single sign-on (SSO). Conditional Access sits in front of that sign-in like a gate. Its policies look at conditions (who the user is, which app, where they are, whether the device is compliant) and then decide: let them in, require MFA first, or block them.

Multifactor authentication (MFA) means proving who you are with two or more different kinds of factor: something you know (password, PIN), something you are (fingerprint, face) and something you have (phone, hardware token, a trusted PC). There are two main ways to switch it on. Security defaults are free and on by default in new tenants: everyone must use MFA with an authenticator app, and there are no custom rules. Entra ID P1 or higher (or free MFA for Global Admin accounts) adds more methods such as SMS, voice calls and hardware tokens, and P1 is the license that unlocks Conditional Access.

## AZ-900 exam tips

- Name change: "AAD P1" on the board is now Microsoft Entra ID P1. Azure AD Premium P1/P2 became Entra ID P1/P2, and the exam uses the new names.

- Conditional Access needs Entra ID P1 or higher. Risk-based policies (risky sign-ins or users) need P2, because they rely on ID Protection.

- Security defaults = free, all-or-nothing MFA with the authenticator app, on by default in new tenants. If a question asks for custom rules (only for some users, locations or apps), the answer is Conditional Access, not security defaults.

- Know the three factor types. **A password plus a PIN is NOT MFA**, because both are "something you know". **It must be two different categories**.

- SSO = sign in once, get a token, reach many apps that trust Entra ID. Authentication proves who you are; Conditional Access decides whether that sign-in is allowed.

- Newer than the board: Microsoft now makes MFA mandatory for Azure admin sign-ins, starting with the Azure portal, Entra admin center and Intune admin center, then CLI, PowerShell and IaC tools from October 2025.
