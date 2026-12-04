# Defense in depth

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Defense in depth — John Savill](https://www.youtube.com/watch?v=CHKS2FcEMek&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/defense-in-depth/image1.png" width="540" alt="Diagram" />

*Seven layers, physical security outermost to data at the centre. Layer names and CIA are on the board; subtitles are added examples.*

## Summary

Defense in depth means protecting data with many layers of security instead of relying on one wall. Think of a castle: an attacker who gets past one layer still has to get through the next, so each layer slows them down and gives you time to notice. Data sits at the centre because it is what everything else is protecting.

From the outside in, the layers are:

1.  physical security (locked, guarded datacenters),

2.  identity and access (who can sign in and what they can reach),

3.  perimeter (the edge of your network, such as DDoS protection and firewalls),

4.  network (limiting traffic between resources),

5.  compute (securing and patching virtual machines),

6.  application (building apps securely and keeping secrets out of code), and

7.  data (encryption and access control on the data itself).

On the left, Savill lists the **CIA** triad, the three goals all this security serves: **confidentiality** (only the right people can see data), **integrity** (data isn't changed without permission) and **availability** (systems are up when people need them).

## AZ-900 exam tips

- Memorise the order from outermost to innermost: Physical security → Identity and access → Perimeter → Network → Compute → Application → Data. A handy order check: data is always at the centre.

- Match an example to its layer: **datacenter guards and badges = physical; MFA and Entra ID = identity and access; DDoS Protection and Azure Firewall = perimeter; network security groups (NSGs) and segmentation = network; patching VMs and closing ports = compute; secure coding and Key Vault for secrets = application; encryption = data.**

- Know CIA: confidentiality = keep data private, integrity = keep data unaltered, availability = keep it accessible. A **DDoS attack is an availability** threat.

- Physical security of Azure datacenters is Microsoft's job under the shared responsibility model; you share responsibility for the inner layers depending on IaaS, PaaS or SaaS.

- The point of defense in depth is that no single layer has to be perfect: if one is breached, the others still slow or stop the attack.
