# Coverage check and to-do list

[← Repo home](README.md)

Checked on 3 December 2026 against the [official AZ-900 skills outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) (skills measured as of 20 July 2026).

## At a glance

| Part | Exam weight | Microsoft Learn notes | John Savill video notes | Mock exams |
|---|---|---|---|---|
| [1 · Cloud concepts](1-cloud-concepts/README.md) | 25–30% | 3 modules + 1 gap-fill note | 2 | 1 (new) |
| [2 · Architecture and services](2-architecture-and-services/README.md) | 35–40% | 5 modules | 26 | 5 |
| [3 · Management and governance](3-management-and-governance/README.md) | 30–35% | 4 modules | 4 | 4 |
| [Study crams](study-crams/README.md) | all | — | 2 full-course summaries | — |

**Every skill in the current outline has at least one Microsoft Learn note.** The gaps are in the video notes (mostly Part 3) and in a few items fixed for this GitHub version.

```mermaid
pie showData title Video notes per exam part
    "Part 1 · Cloud concepts" : 2
    "Part 2 · Architecture & services" : 26
    "Part 3 · Management & governance" : 4
```

## What was missing, and what was done about it

| # | Finding | Status |
|---|---|---|
| 1 | The 2026 outline adds **Compare cloud pricing models** and **Describe serverless** to Part 1. The Part 1 notes covered neither. | ✅ Added [pricing-models-and-serverless.md](1-cloud-concepts/pricing-models-and-serverless.md) |
| 2 | Parts 2 and 3 have a mock exam per module, **Part 1 had none**. | ✅ Added [1-cloud-concepts/mock-exam.md](1-cloud-concepts/mock-exam.md) (20 questions) |
| 3 | Part 3 · Management tools had an **unfilled diagram placeholder** ("Insert diagram: five Azure management tools"). | ✅ Replaced with a Mermaid diagram in [module 3](3-management-and-governance/module-3-managing-and-deploying-resources.md) |
| 4 | Part 2 · Compute had an **empty heading** after App Service. | ✅ Removed |
| 5 | **Part 3 has only 4 video notes** for 16 skills; Part 1 has 2 for 11. | ⬜ See the to-do list below |
| 6 | The 405-question practice exam comes from an older question bank: 56 questions still say *Azure AD* (now Microsoft Entra ID), and some cover topics no longer in the outline (support plans: 7, DevTest Labs: 6, Blueprints: 3, SLAs/service lifecycle: ~11). | ⚠️ Kept out of the public repo (see [README](README.md#whats-not-in-this-repo)). When studying, treat *Azure AD* as Entra ID and skip support-plan questions. |
| 7 | In the Keyword Study Guide deck, every **(File)** link opens a private OneDrive copy, and the last slide links to private claude.ai pages. Other GitHub visitors can't open them. | ⚠️ Deck still works for you; see [study-tools](study-tools/README.md) |

## To-do: video notes still to make

Videos are from John Savill's [AZ-900 playlist](https://www.youtube.com/playlist?list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3). Tick them off as you add notes.

### Priority 1 · in the current outline, no video note yet

**Part 3 · Management and governance**
- [ ] [Factors that affect costs](https://www.youtube.com/watch?v=fMShW_RGcxY&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Factors to reduce cost](https://www.youtube.com/watch?v=B5yiKE2DLH8&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Cost Management](https://www.youtube.com/watch?v=FoBjC9CAF08&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Tags](https://www.youtube.com/watch?v=eaf63hE_6SQ&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure management solutions (portal, Cloud Shell, CLI, PowerShell)](https://www.youtube.com/watch?v=6xp-K60ChAk&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Arc](https://www.youtube.com/watch?v=cW6_rvDYSHg&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Resource Manager](https://www.youtube.com/watch?v=g4u0NL2-3XM&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [ARM templates](https://www.youtube.com/watch?v=loxcA5MUf-I&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Advisor](https://www.youtube.com/watch?v=nqH4NboyEl0&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Service Health](https://www.youtube.com/watch?v=M1xPK4T4Vls&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Monitor](https://www.youtube.com/watch?v=v68jL-l9Fww&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

**Part 1 · Cloud concepts**
- [ ] [Types of cloud computing](https://www.youtube.com/watch?v=7dlCrF2wmXU&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [CapEx, OpEx and consumption](https://www.youtube.com/watch?v=WiwV9wb0GMo&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [High availability and scalability](https://www.youtube.com/watch?v=JRbhGzGzoOA&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Cloud service categories](https://www.youtube.com/watch?v=IqQC1EOQqeU&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Identify the right service type](https://www.youtube.com/watch?v=KH8NH76h2vc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

**Part 2 · Architecture and services**
- [ ] [Sovereign regions](https://www.youtube.com/watch?v=PdAEPAnT2uI&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Governance hierarchy](https://www.youtube.com/watch?v=ge8r_Z0LKxM&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

### Priority 2 · useful context, not a separate skill in the July 2026 outline

- [ ] [Service level agreements](https://www.youtube.com/watch?v=3QIVbgnNrR0&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Azure Marketplace](https://www.youtube.com/watch?v=b7RuB4Bymgc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [Trust Center and compliance docs](https://www.youtube.com/watch?v=QkVlogulVX4&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [AI services](https://www.youtube.com/watch?v=lgcpRpV3HPc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)
- [ ] [IoT services](https://www.youtube.com/watch?v=22z9ARaKlbU&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

### Priority 3 · probably off the current exam (playlist last updated April 2025)

Microsoft Sentinel · Big data and analytics · DevOps technologies · Azure Blueprints · Cloud Adoption Framework · Privacy Statement, OST and DPA · Service lifecycle in Azure. Links are on the last slides of the [Keyword Study Guide](study-tools/README.md).
