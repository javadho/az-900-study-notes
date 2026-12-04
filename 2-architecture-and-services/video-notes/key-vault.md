# Azure Key Vault

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure Key Vault — John Savill](https://www.youtube.com/watch?v=ZBXVAD4S0Tc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=34)

*AZ-900 study notes · from John Savill's whiteboard and video transcript*

## Diagram

<img src="images/key-vault/image1.png" width="540" alt="Diagram" />

*Key Vault contents, app authentication and permission models. Solid = from the board or video, dashed = added context.*

## Summary

Apps often need sensitive things: a password, a shared access signature (SAS) or token for another service, a private key for cryptography, or certificates for a fleet of web servers. Putting these in application code is insecure and they'll leak. Azure Key Vault is the Azure service built for exactly this, and it holds three types of entity.

1.  **Secrets** are values you can both **write** and **read** back out, such as passwords or SAS tokens.

2.  **Keys** can be **generated** or **imported**, and you perform cryptographic actions with them inside the vault, but you can **never export** a key: it lives in the vault and is only used through it.

3.  **Certificates** are about **lifecycle management** (such as renewal) and distribution.

For extra protection, some of these can be stored and used on hardware security modules (HSMs), which are physical devices designed to safeguard them.

Key Vault is an Azure resource, so you authenticate to it and are then given permission. There are two authorization models. Access policy is the old style: you add a user and pick permissions for each of the three types, but it isn't granular. It applies to everything of that type in the vault, so if people should see only certain secrets you'd need separate vaults. Azure role-based access control (RBAC) is granular: you can assign roles on individual secrets, keys or certificates in one vault, and it's the preferred option. In Savill's demo, Key Vault Reader only shows the vault at the management level, while Key Vault Secrets User on a specific secret is what lets someone actually use that secret's value.

To authenticate, an app would otherwise need a password, and you can't keep that password in the vault it's trying to get into. That's the chicken-and-egg problem. A managed identity solves it: it's an identity built into a specific Azure compute resource, available to the app as a token. You give that identity the permissions it needs through RBAC or an access policy. Many Azure services also use Key Vault for bring your own key (BYOK), for example to encrypt a storage account or database with a key kept in your vault, so you control when it's rotated or revoked.

## AZ-900 exam tips

- Match the type to the scenario: secrets = read/write values (passwords, SAS tokens), keys = cryptographic operations that never leave the vault (no export), certificates = lifecycle (renewal) and distribution.

- Credentials in app code? The answer is Key Vault plus a managed identity. The managed identity solves the chicken-and-egg problem because the app doesn't need a stored password to reach the vault.

- Access policies grant per type across the whole vault (all secrets, or all keys). Azure RBAC can be scoped to a single secret, key or certificate. 'Least privilege' or 'only this secret' means RBAC.

- Role trap: Key Vault Reader sees the vault and its items' metadata but can't read secret values. Key Vault Secrets User can read secret contents. Key Vault Administrator manages everything in the vault.

- Board vs current Azure: Savill calls access policies the 'old style' and says RBAC is generally preferred. Microsoft now labels access policies as legacy, and starting with API version 2026-02-01, Azure RBAC is the default for new vaults. Access policies are still supported.

- Bring your own key (customer-managed keys) for storage or database encryption means the key sits in your Key Vault, so you choose when to rotate or revoke it. HSM-backed keys need the Premium tier, and Azure Managed HSM is the single-tenant option.
