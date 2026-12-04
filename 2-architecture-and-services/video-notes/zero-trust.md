# Zero Trust model

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Zero Trust model — John Savill](https://www.youtube.com/watch?v=JX3w4to-qgo&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/zero-trust/image1.png" width="540" alt="Diagram" />

*Signals feed context and risk into Conditional Access, which decides the control before anyone reaches data and apps. Box titles are on the board; subtitles are added context.*

## Summary

Zero Trust replaces the old idea that anything inside the corporate network is safe. Instead, every access request is treated as if it came from an untrusted network. It rests on three principles: verify explicitly (check every request using all available signals), use least privilege (give only the access needed, only for as long as it is needed), and assume breach (design as if an attacker is already inside, so limit the damage they can do).

Savill's board shows how this works in practice. Signals about the identity (who is signing in, did they pass MFA), the endpoint (is the device healthy and compliant) and the network (where the request comes from) are combined into a context, including a risk score. Microsoft Entra ID Conditional Access uses that context as its policy engine and picks a control: allow, require MFA or a compliant device, limit the session, or block. Only then is access granted to the things being protected: infrastructure, data and apps.

## AZ-900 exam tips

- Memorise the three principles word for word: **verify explicitly, use least privilege access, assume breach**. Expect a question that asks which one a scenario describes.

- **Least privilege** on the exam usually means **RBAC** with **minimal** roles, **Just-In-Time / Just-Enough-Access (JIT/JEA) and Privileged Identity Management** (PIM) for **admin** roles.

- **Assume breach** means segmenting **networks**, encrypting **data** end to end, and using monitoring and analytics to detect threats — not trusting the perimeter.

- **Conditional Access** is the Zero Trust policy engine in Microsoft Entra ID: if signals (user, device, location, risk) then control (allow, require MFA, block).

- Zero Trust vs defense in depth: Zero Trust is about never trusting a request by default; defense in depth is about layering protections (physical, identity, perimeter, network, compute, app, data).

- Board vs current Azure: older material calls it Azure AD Conditional Access. The product is now Microsoft Entra ID, so recognise both names.
