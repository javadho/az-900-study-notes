# Azure availability zones

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure availability zones — John Savill](https://www.youtube.com/watch?v=h0enGb17lnw&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/availability-zones/image1.png" width="540" alt="Diagram" />

*Each subscription's logical zones map to different physical datacenters.*

## Summary

An Azure region is made up of many physical datacenters. Availability zones (AZs) group those datacenters into at least three separate locations inside the region. Each zone has its own power, cooling and networking, so a datacenter-level problem such as a power cut, cooling failure or network outage in one zone doesn't take down the others.

The zone numbers you see (AZ1, AZ2, AZ3) are logical, not physical. Every subscription gets its own mapping, so Subscription 1's zone 1 can be a different building from Subscription 2's zone 1. On the board, Sub1's AZ3 and Sub2's AZ2 land in the same datacenter. Azure does this to spread customers evenly across the physical zones.

There are two ways to use zones. A zonal resource is pinned to one zone you choose, like VM1 in AZ1; for resilience you deploy a copy in each zone yourself (VM1, VM2, VM3). A zone-redundant resource is spread across the zones by Azure for you, like zone-redundant storage (ZRS) or a Standard load balancer.

## AZ-900 exam tips

- Availability zone = a physically separate location inside one region with independent power, cooling and networking. It protects against a datacenter failure, not a whole-region outage; for that you need a second region (region pairs).

- A region that supports availability zones has at least three of them, but not every Azure region supports zones.

- Zonal vs zone-redundant: zonal means you pick and pin one zone (for example a VM or managed disk); zone-redundant means Azure replicates across zones automatically (for example ZRS storage, a Standard load balancer or a Standard public IP).

- Zone numbers are logical per subscription: "AZ1" in two subscriptions isn't necessarily the same datacenter.

- VM SLAs: 2+ VMs across 2+ availability zones = 99.99%; 2+ VMs in an availability set = 99.95%; a single VM on Premium SSD = 99.9%.

- Resiliency ladder, smallest to largest scope: availability set (within a datacenter) → availability zones (within a region) → region pairs (across regions).
