# Microsoft Defender for Cloud

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Microsoft Defender for Cloud — John Savill](https://www.youtube.com/watch?v=eWcoMi_nQt4&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/defender-for-cloud/fb4346092c86a010b578bb082f8a2cf6312ca4b2.png" width="540" alt="Diagram" />

*What you get free vs with enhanced security (Defender plans). Board/video names shown with current names where they changed.*

<img src="images/defender-for-cloud/6ca355d2f7d1280dd545ff37ddca9da3b27e5cbc.png" width="540" alt="Diagram" />

*Just-in-time VM access, as drawn on the board. Solid = on the board or in the video, dashed = added context.*

## Summary

Microsoft Defender for Cloud (formerly Azure Security Center) is Azure's security hub. It works with Azure Policy to check your resources against a security benchmark, then gives you a list of recommendations such as turning on MFA, securing management ports or applying system updates. Each recommendation is worth points based on how critical it is, and together they make up your secure score: one number for your overall security posture. Some recommendations have a quick fix, and ones that don't apply to you can be marked exempt.

The free level gives you the benchmark, the secure score, recommendations and a compliance view against that benchmark. Turning on enhanced security (the paid Defender plans, chosen per resource type such as servers, storage or databases) adds more: extra regulatory compliance dashboards, threat protection such as server EDR, coverage for AWS, GCP and on-premises machines, and just-in-time VM access. With just-in-time access, the RDP/SSH ports on a VM stay closed. When you ask to connect, Defender for Cloud changes the NSG to let in only your public IP for a set time, such as 2 hours, then closes it again. Security alerts can trigger automated responses through action groups, like Azure Monitor alerts.

## AZ-900 exam tips

- Name change: Azure Security Center is now Microsoft Defender for Cloud. Older exam questions and videos may use either name.

- Secure score = a measure of your security posture. You raise it by completing recommendations; higher-impact ones (like MFA) are worth more points.

- Free vs paid: secure score, recommendations and the default benchmark are free. Defender plans (enhanced security) add threat protection, JIT VM access, extra compliance standards and multicloud/hybrid coverage.

- Just-in-time VM access: management ports (RDP/SSH) stay closed and open only on request, only for your IP, only for a limited time, by changing the NSG. It now needs Defender for Servers Plan 2.

- Board vs current Azure: the Azure Security Benchmark (ASB) in the video is now the Microsoft cloud security benchmark (MCSB). Adaptive application controls and adaptive network hardening, shown in the video, were retired in August 2024.

- Scope: Defender for Cloud protects Azure plus other clouds (AWS, GCP) and on-premises machines, so it's the answer for 'one place to see security posture across hybrid/multicloud'. Microsoft Sentinel, the next lesson, is the SIEM/SOAR.
