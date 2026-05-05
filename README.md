# Course Development Template

A structured project template for TSTC instructional designers building and redesigning Canvas LMS courses using VS Code, GitHub Copilot, and CidiLabs DesignPLUS components.

---

## What This Template Provides

- **Shared CSS/JS assets** used across all lesson pages
- **7 module folders**, each with `originals/` and `redesign/` subfolders
- **Shell HTML files** for pasting in Canvas lesson content and building redesigns
- **`index.html`** — a local project hub linking all lesson files for side-by-side comparison
- **Reference templates** for CidiLabs components, layout patterns, and problem types
- **AI workflow guides** for working with GitHub Copilot on content analysis and redesign tasks

---

## Getting Started

### 1. Download and Unzip
Download the zip file from Canvas and unzip it to your local development folder.

### 2. Rename Module Folders
Rename the module folders to match your course:
```
m01-title/  →  m01-chemical-bonding/
m02-title/  →  m02-intermolecular-forces/
```

### 3. Update `index.html`
Open `index.html` and replace the `[Course Code]`, `[Course Title]`, and `[Module X Title]` placeholders with your course information.

### 4. Add Your Lesson HTML Files
For each lesson, copy the HTML from Canvas and paste it into the corresponding shell file in `originals/`. The `redesign/` folder holds your rebuilt versions.

---

## Folder Structure

```
course-template/
├── index.html                        ← Project hub / course overview
├── README.html                       ← In-browser reference guide
├── css/                              ← Shared stylesheets
├── js/                               ← Shared scripts
├── m01-title/
│   ├── originals/                    ← Paste Canvas HTML here
│   └── redesign/                     ← Build redesigned lessons here
├── m02-title/ … m07-title/           ← Same structure for all modules
└── 00-development-templates/
    ├── ai-guides/                    ← Implementation checklist & quick reference (AI context docs)
    ├── cidilabs-components/          ← CidiLabs component reference files
    ├── layout-patterns/              ← Reusable HTML layout patterns
    ├── lesson-templates/             ← Base lesson template and usage guide
    ├── problem-types/                ← Practice problem structure templates
    ├── quality-standards/            ← Accessibility and quality reference docs
    └── workflow-separation/          ← Two-phase content/build workflow guides
```

---

## Working with AI (GitHub Copilot)

Once lesson HTML files are in place, an AI agent can be directed to:

- **Analyze** existing lessons against course competencies and learning objectives
- **Generate** CidiLabs interactive activities based on learning objective action verbs
- **Redesign** lessons to updated layout patterns
- **Develop** custom practice interactions for gaps that standard components can't fill

The `00-development-templates/ai-guides/` folder contains the implementation checklist and quick reference cards that provide AI agents with project context.

---

## File Naming Convention

| Type | Pattern | Example |
|------|---------|---------|
| Module intro | `m[#]-introduction-to-[topic].html` | `m1-introduction-to-bonding.html` |
| Lesson page | `m[#]l[#]-explore-[topic].html` | `m1l1-explore-lewis-structures.html` |
| Redesign file | `m[#]l[#]-redesign.html` | `m1l1-redesign.html` |

All lowercase, hyphens for spaces, no underscores.
