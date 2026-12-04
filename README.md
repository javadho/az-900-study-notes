# AZ-900 Azure Fundamentals · Study Notes

My study notes for **Microsoft Azure Fundamentals (AZ-900)**, organized by the three exam domains. Every topic has a plain-language summary and diagrams, there's a 20-question mock exam for each module, and video notes follow [John Savill's AZ-900 course](https://www.youtube.com/playlist?list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3).

```mermaid
flowchart LR
    exam(["AZ-900 exam"])
    exam --> p1["<b>Part 1 · Cloud concepts</b><br/>25–30%"]
    exam --> p2["<b>Part 2 · Architecture & services</b><br/>35–40%"]
    exam --> p3["<b>Part 3 · Management & governance</b><br/>30–35%"]
    p1 --- p1a["Shared responsibility · cloud models<br/>pricing · serverless · IaaS/PaaS/SaaS"]
    p2 --- p2a["Regions & zones · compute · networking<br/>storage · identity & security"]
    p3 --- p3a["Cost · Policy & locks · Purview<br/>ARM & tools · monitoring"]
```

## Start here

| | |
|---|---|
| 📘 **[Part 1 · Cloud concepts](1-cloud-concepts/README.md)** | 3 modules, pricing & serverless, mock exam, 2 video notes |
| 📗 **[Part 2 · Architecture and services](2-architecture-and-services/README.md)** | 5 modules with mock exams, 26 video notes |
| 📙 **[Part 3 · Management and governance](3-management-and-governance/README.md)** | 4 modules with mock exams, 4 video notes |
| ⚡ **[Study crams](study-crams/README.md)** | Two full-course summaries of John Savill's study cram videos |
| 🧰 **[Study tools](study-tools/README.md)** | Keyword Study Guide deck (64 slides) and the interactive Study Lab |
| ✅ **[Coverage check and to-do list](COVERAGE.md)** | What's covered against the 2026 skills outline, and what's left |

Each part's README maps **every skill in the official outline** to the exact section of the notes and the matching video note.

## How the repo is organized

```text
az-900-study-notes/
├── README.md                       ← you are here
├── COVERAGE.md                     ← outline check + video-notes to-do list
├── 1-cloud-concepts/
│   ├── README.md                   ← skills → notes map
│   ├── module-1-…md … module-3-…md ← Microsoft Learn notes (summary, diagrams)
│   ├── pricing-models-and-serverless.md
│   ├── mock-exam.md
│   ├── video-notes/                ← one note per John Savill video
│   └── images/
├── 2-architecture-and-services/    ← same layout, mock exam at the end of each module
├── 3-management-and-governance/    ← same layout
├── study-crams/                    ← study cram summaries
├── study-tools/                    ← Keyword Study Guide (.pptx)
└── study-lab/index.html            ← interactive study lab (runs in the browser)
```

**What each note contains**

- **Microsoft Learn module notes:** the module rewritten as study notes, green-highlighted key terms (shown in **bold** here), diagrams, a "why and when to use each service" summary with an Azure ecosystem diagram, and a 20-question mock exam. Answers are folded under *Show answers and explanations*.
- **Video notes:** the video link, a diagram expanded from the whiteboard (solid lines = from the video, dashed = added context), a plain-language summary, and **AZ-900 exam tips** that point out common traps and where the video differs from today's Azure.

## Suggested study path

1. Read a part's module notes in order, then take its mock exams without opening the answers.
2. For anything you miss, open the matching video note from the part's skills table.
3. Use the [Keyword Study Guide](study-tools/README.md) for a fast review of keywords and "which service when".
4. Before the exam, read a [study cram summary](study-crams/README.md) end to end and drill flashcards in the [Study Lab](study-lab/index.html).

## Interactive Study Lab

[`study-lab/index.html`](study-lab/index.html) is a single-page app: a clickable Azure map, animated request flows, scenario questions, flashcards and mock exams. Progress is saved in your browser.

To run it online, turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root). It will then be at `https://javadho.github.io/az-900-study-notes/study-lab/`. Or download the file and open it in a browser.

## What's not in this repo

- **John Savill's course handout (PDF).** It's his material. Get it from his [CertificationMaterials repo on GitHub](https://github.com/johnthebrit/CertificationMaterials).
- **The 405-question practice exam.** It comes from a third-party question bank, so it's kept private (in `private/`, which is git-ignored). See [COVERAGE.md](COVERAGE.md) for notes on its outdated questions.
- **The original Word files.** All notes were converted to Markdown so they render on GitHub; the Word versions stay in my OneDrive.

## Sources and credits

- [AZ-900 study guide and skills measured](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) · Microsoft Learn learning paths: [Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/), [Describe Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/), [Describe Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/)
- [John Savill's AZ-900 Azure Fundamentals course](https://www.youtube.com/playlist?list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3) (YouTube)

These are personal study notes, not official Microsoft material. Some diagrams in the module notes come from Microsoft Learn. Azure changes often, so check the official docs when something looks off.
