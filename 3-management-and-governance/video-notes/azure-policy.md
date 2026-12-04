# Azure Policy

[← Back to Describe Azure management and governance](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure Policy — John Savill](https://www.youtube.com/watch?v=z7WMqHE3R8g&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/azure-policy/3e06a7b3bf5ef9527ac5041b37f7db81444432da.png" width="540" alt="Diagram" />

*Why Azure Policy: guardrails move from a manual ops check to Azure Resource Manager. Solid = on the board, dashed = added.*

<img src="images/azure-policy/172d915a78167663fadbb2275e0e76a554d1bd47.png" width="540" alt="Diagram" />

*Policy definitions roll up into initiatives, are assigned at a scope and inherited downward; each policy has one effect. Solid = on the board, dashed = added.*

## Summary

In the old model, a business user asked an operations team for a resource, and that team checked the request against company rules before building it. In Azure, users and DevOps pipelines provision resources themselves, so there is no person in the middle doing those checks. The company still has rules, though: which regions data may live in, no public IP addresses, required tags, replication to a paired region, and so on.

Every request in Azure goes through Azure Resource Manager (ARM), so that is where the rules are enforced, using Azure Policy. A policy definition is a condition (for example, a storage account whose SKU is not in an allowed list) plus a single effect: audit it, deny it, append or modify a property such as a tag, or deploy or audit something if it doesn't exist. Policies are usually grouped into an initiative (a set of policies, such as the built-in NIST or HIPAA sets), which is easier to assign and lets you track compliance as one score. Policies and initiatives are assigned at the management group, subscription or resource group level and are inherited by everything below, so put broad rules high up and more specific ones lower down.

## AZ-900 exam tips

- Azure Policy is about what resources can look like (allowed regions, SKUs, tags); RBAC is about who can do what. If a question is about enforcing standards or compliance, the answer is Azure Policy.

- An initiative is a group of policy definitions assigned and tracked together. If the question says a collection of policies, or regulatory standards like NIST or HIPAA, think initiative.

- Scopes: management group, subscription, resource group (and resource). Assignments are inherited by child scopes, the same way RBAC is.

- Effects: Audit flags non-compliance without blocking it (start here so you don't break things); Deny blocks the create or update; Modify/Append change the request, for example adding a missing tag; DeployIfNotExists can remediate by deploying what's missing.

- Azure Policy also evaluates existing resources and shows a compliance percentage, so it's for reporting as well as blocking.

- Names have changed since the video: Azure Security Center is now Microsoft Defender for Cloud, and its default initiative, Azure Security Benchmark (board), is now the Microsoft cloud security benchmark. Effects not on the board include Disabled (turn a policy off) and DenyAction (block actions such as deletes).
