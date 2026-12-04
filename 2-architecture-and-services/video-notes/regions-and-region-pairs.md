# Azure regions and region pairs

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure regions and region pairs — John Savill](https://www.youtube.com/watch?v=4RjPOAN54AE&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/regions-and-region-pairs/image1.png" width="540" alt="Diagram" />

*A region is a group of nearby datacenters; paired regions sit hundreds of miles apart.*

## Summary

An Azure region is a group of datacenters that sit close enough together to talk to each other very fast, within a latency perimeter of about 2 milliseconds for a round trip. On the board, East US is one region made of several datacenters. You choose a region whenever you create most Azure resources, and that's where they physically run.

Regions are paired with another region in the same geography, usually hundreds of miles away (Microsoft says at least 300 miles where possible), like East US and West US. That distance means one disaster, such as a hurricane or a regional power failure, is unlikely to hit both. Pairing doesn't copy your data or fail over for you on its own, though. It gives you a sensible place to put a second copy, and Azure rolls out platform updates to one region of a pair at a time.

There are three reasons to use more than one region. Performance: put the app near your users so it responds quickly. Regulatory: some laws require data to stay in a particular country. Disaster recovery: if a whole region goes down, a second region keeps you running.

## AZ-900 exam tips

- Region = a set of datacenters inside a low-latency perimeter (about 2 ms round trip). Availability zones are inside one region; region pairs are two regions in the same geography.

- Scope of protection: availability zones protect against a datacenter failure; a second region (often the paired one) protects against an entire region going down.

- Region pairs are in the same geography and usually at least 300 miles apart (the board says '100s of miles'). Azure updates one region of a pair at a time and prioritises recovering one of each pair after a big outage.

- Pairing isn't automatic DR: you still have to replicate data and plan failover yourself, though some services (such as geo-redundant storage, GRS) use the pair for you. Many newer regions have no pair.

- Why pick a region: performance (closeness to users), regulatory or data-residency rules, disaster recovery, and also which services are available there and what they cost.

- Sovereign regions are separate instances of Azure for compliance, such as Azure Government (US) and Azure China (run by 21Vianet).
