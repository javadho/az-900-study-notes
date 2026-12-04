# AZ-900 Azure Fundamentals · Study Notes

My study notes for **Microsoft Azure Fundamentals (AZ-900)**, organized exactly like the [official skills outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) (July 2026): one note per skill area, one practice exam per part, and one cheat sheet for the final review.

```mermaid
flowchart LR
    exam(["AZ-900"])
    exam --> p1["<b>Part 1 · Cloud concepts</b><br/>25–30%"]
    exam --> p2["<b>Part 2 · Architecture & services</b><br/>35–40%"]
    exam --> p3["<b>Part 3 · Management & governance</b><br/>30–35%"]
    p1 --> n11["1.1 Cloud computing"] & n12["1.2 Cloud benefits"] & n13["1.3 Service types"]
    p2 --> n21["2.1 Core architecture"] & n22["2.2 Compute & networking"] & n23["2.3 Storage"] & n24["2.4 Identity & security"]
    p3 --> n31["3.1 Cost"] & n32["3.2 Governance"] & n33["3.3 Manage & deploy"] & n34["3.4 Monitoring"]
```

## Contents

| Part | Notes | Practice |
|---|---|---|
| **1 · Describe cloud concepts** (25–30%) | [1.1 Cloud computing](1-cloud-concepts/1.1-cloud-computing.md) · [1.2 Benefits of cloud services](1-cloud-concepts/1.2-cloud-benefits.md) · [1.3 Cloud service types](1-cloud-concepts/1.3-cloud-service-types.md) | [20 questions](1-cloud-concepts/practice-exam.md) |
| **2 · Describe Azure architecture and services** (35–40%) | [2.1 Core architecture](2-architecture-and-services/2.1-core-architecture.md) · [2.2 Compute and networking](2-architecture-and-services/2.2-compute-and-networking.md) · [2.3 Storage](2-architecture-and-services/2.3-storage.md) · [2.4 Identity, access and security](2-architecture-and-services/2.4-identity-access-security.md) | [100 questions](2-architecture-and-services/practice-exam.md) |
| **3 · Describe Azure management and governance** (30–35%) | [3.1 Cost management](3-management-and-governance/3.1-cost-management.md) · [3.2 Governance and compliance](3-management-and-governance/3.2-governance-and-compliance.md) · [3.3 Managing and deploying](3-management-and-governance/3.3-managing-and-deploying.md) · [3.4 Monitoring](3-management-and-governance/3.4-monitoring.md) | [80 questions](3-management-and-governance/practice-exam.md) |
| **Final review** | [Exam facts, confusable pairs, numbers, renamed services](final-review.md) | |

## How each note works

Every note covers one area of the outline and starts with its **skills measured**, each linked to the section that answers it.

- **Main text** follows the Microsoft Learn module for that area, rewritten as study notes with key terms in **bold** and diagrams.
- **📺 Whiteboard** boxes add only what John Savill's video explains beyond the main text, with his diagram and a link to the video.
- **🔄 Update** boxes flag changes since the course material was written (renamed or retired services, new sizes), each with its source.
- **Sources** at the end list the Learn module and every related video.

Nothing is repeated between notes: when a topic belongs to another area, the note links to it.

## Suggested study path

1. Work through the notes in order, 1.1 to 3.4.
2. After each part, take its practice exam without opening the answers, then reread the sections you missed.
3. In the last week, use the [final review](final-review.md) and drill flashcards in the Study Lab.
4. Take Microsoft's free [Practice Assessment](http://aka.ms/AZ900-PA) and try the [exam sandbox](https://aka.ms/examdemo).

## Study tools

- **[AZ-900 Study Lab](https://javadho.github.io/az-900-study-notes/study-lab/)**: a clickable Azure map, animated flows, scenarios, flashcards and mock exams in the browser ([source](study-lab/index.html)).
- **[Keyword Study Guide](study-tools/AZ-900-Keyword-Study-Guide.pptx)** (PowerPoint, 64 slides): one diagram slide per key idea, exam traps, and the questions I missed in practice. Its "(File)" links open the matching notes here.

## Not in this repo

- **John Savill's course handout:** get it from his [CertificationMaterials repo](https://github.com/johnthebrit/CertificationMaterials).
- **A 405-question practice bank** from a third-party source stays private.

## Credits

- Microsoft Learn: [Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/), [Describe Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/), [Describe Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/)
- [John Savill's AZ-900 course](https://www.youtube.com/playlist?list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3) and study crams (YouTube)

Personal study notes, not official Microsoft material. Some diagrams in the main text come from Microsoft Learn. Last checked against the outline on 3 December 2026.
