---
name: mermaid-markdown
description: "Use when creating or editing Markdown content that benefits from diagrams — architecture docs, reports, READMEs, wikis, meeting notes, or any document where a Mermaid diagram would improve clarity. Covers 10+ diagram types with GitHub/Obsidian-compatible dark+light mode styling."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [markdown, mermaid, diagrams, documentation, visualization, github, obsidian]
    related_skills: [design-md, excalidraw, architecture-diagram, llm-wiki, obsidian]
---

# Mermaid Markdown Skill

Create beautiful, professional Mermaid diagrams embedded directly in Markdown. Every diagram type below uses **dark-fill + light-stroke** styling — guaranteed to render correctly on GitHub in both light and dark mode.

## When to Use

- **Documentation:** READMEs, wikis, API docs, code overviews
- **Reports:** channel research, analysis summaries, strategy docs
- **Meeting notes:** workflows, decision trees, process flows
- **Architecture:** system diagrams, deployment flows, data pipelines
- **Planning:** roadmaps (Gantt), timelines, org charts
- **Knowledge base:** Obsidian notes with embedded diagrams

**Don't use for:** pixel-perfect graphic design (use `excalidraw` or `architecture-diagram` instead), or when you need real images/photos.

## The Golden Rule: Dark Fills + Light Strokes

GitHub toggles between light and dark themes. Mermaid diagrams must work in both.

```mermaid
%% ✅ DO THIS — works in both light and dark mode
flowchart LR
  classDef process fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#fff
  classDef decision fill:#c2410c,stroke:#fed7aa,stroke-width:2px,color:#fff
  classDef success fill:#047857,stroke:#a7f3d0,stroke-width:2px,color:#fff
  A(Start):::process --> B{Check}:::decision
  B -->|OK| C(Done):::success
  B -->|Fail| D[Fix]:::process
```

```mermaid
%% ❌ DON'T — light fills are invisible in dark mode
flowchart LR
  classDef bad fill:#e0f2fe,stroke:#0284c7
  A --> B
```

### Color Palette Reference

| Role | Fill (Dark) | Stroke (Light) | Use Case |
|------|-------------|----------------|----------|
| Primary | `#5b21b6` (purple) | `#ddd6fe` | Main flow, processes |
| Secondary | `#1e40af` (blue) | `#bfdbfe` | Sub-processes, modules |
| Accent | `#c2410c` (orange) | `#fed7aa` | Decisions, warnings |
| Success | `#047857` (green) | `#a7f3d0` | Completion, positive paths |
| Error | `#be123c` (red) | `#fecdd3` | Failures, error paths |
| Neutral | `#374151` (gray) | `#d1d5db` | Default nodes |
| Data | `#9333ea` (violet) | `#e9d5ff` | Data stores, databases |
| User | `#1e3a5f` (navy) | `#93c5fd` | User-facing elements |

### Reusable Style Block (copy-paste into any diagram)

```
%% Mermaid dark/light safe style block
classDef primary fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#fff
classDef secondary fill:#1e40af,stroke:#bfdbfe,stroke-width:2px,color:#fff
classDef accent fill:#c2410c,stroke:#fed7aa,stroke-width:2px,color:#fff
classDef success fill:#047857,stroke:#a7f3d0,stroke-width:2px,color:#fff
classDef error fill:#be123c,stroke:#fecdd3,stroke-width:2px,color:#fff
classDef neutral fill:#374151,stroke:#d1d5db,stroke-width:2px,color:#fff
classDef database fill:#9333ea,stroke:#e9d5ff,stroke-width:2px,color:#fff
```

---

## Diagram Types & Templates

### 1. Flowchart (flowchart)

Best for: process flows, decision trees, workflows, site maps.

```mermaid
flowchart TD
  classDef primary fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#fff
  classDef accent fill:#c2410c,stroke:#fed7aa,stroke-width:2px,color:#fff
  classDef success fill:#047857,stroke:#a7f3d0,stroke-width:2px,color:#fff
  classDef error fill:#be123c,stroke:#fecdd3,stroke-width:2px,color:#fff

  A([Start]):::primary --> B[Gather Data]:::primary
  B --> C{Validate}:::accent
  C -->|Pass| D[Process]:::success
  C -->|Fail| E[Flag Error]:::error
  E --> B
  D --> F([End]):::success
```

**Node shapes:**

| Syntax | Shape | Example |
|--------|-------|---------|
| `A[text]` | Rectangle | Process step |
| `A(text)` | Rounded rect | Start/end |
| `A{text}` | Diamond | Decision |
| `A>text]` | Asymmetric | Output |
| `A[(text)]` | Cylinder | Database |
| `A[[text]]` | Subroutine | Sub-process |
| `A[/text/]` | Parallelogram | I/O |
| `A([text])` | Stadium | Terminal |
| `A(((text)))` | Circle | Junction |

**Link styles:**

| Syntax | Style |
|--------|-------|
| `A --- B` | Solid line |
| `A ==> B` | Thick arrow |
| `A -.-> B` | Dotted arrow |
| `A --o B` | Circle end |
| `A --x B` | Cross end |
| `A --|text|--> B` | Labeled arrow |
| `A -->|text| B` | Label on line |

---

### 2. Sequence Diagram (sequenceDiagram)

Best for: API interactions, user journeys, protocol flows, multi-party processes.

```mermaid
sequenceDiagram
  participant U as 👤 User
  participant F as Frontend
  participant B as Backend
  participant D as Database

  U->>F: Submit order
  F->>B: POST /api/orders
  B->>D: INSERT order
  D-->>B: order_id
  B-->>F: 201 Created
  F-->>U: ✅ Order confirmed

  rect rgb(15, 20, 35)
    Note over B,D: Payment processing
    B->>D: UPDATE status=paid
    D-->>B: done
  end
```

**Key syntax:**

| Token | Meaning |
|-------|---------|
| `->>` | Solid arrow (sync call) |
| `-->>` | Dashed arrow (async/response) |
| `->` | Solid line (no arrow) |
| `-->` | Dashed line |
| `Note over A,B: text` | Note spanning participants |
| `rect rgb(r,g,b)` | Group box |
| `activate A` / `deactivate A` | Activation bar |
| `loop condition` | Loop block |
| `alt cond1 / else cond2` | Alternative paths |
| `par` | Parallel execution |
| `opt` | Optional block |

---

### 3. State Diagram (stateDiagram-v2)

Best for: state machines, game states, order lifecycle, workflow statuses.

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Processing
  Processing --> Completed
  Processing --> Failed
  Failed --> Retrying
  Retrying --> Processing
  Completed --> [*]

  note right of Processing
    Call external API
    Max 3 retries
  end note

  state Processing {
    [*] --> Validate
    Validate --> Execute
    Execute --> [*]
  }
```

---

### 4. Entity Relationship (erDiagram)

Best for: database schemas, data models, domain modeling.

```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  PRODUCT ||--|| CATEGORY : belongs_to
  PRODUCT ||--o{ LINE_ITEM : "is item in"

  CUSTOMER {
    int id PK
    string name
    string email
    datetime created_at
  }

  ORDER {
    int id PK
    int customer_id FK
    decimal total
    string status
  }

  PRODUCT {
    int id PK
    string name
    decimal price
    int category_id FK
  }
```

**Relationship markers:**

| Symbol | Meaning |
|--------|---------|
| `||--||` | One to one |
| `||--o{` | One to zero-or-many |
| `||--|{` | One to one-or-many |
| `}o--||` | Zero-or-many to one |
| `}o--o{` | Zero-or-many to zero-or-many |

---

### 5. Class Diagram (classDiagram)

Best for: OOP design, system architecture, module structure.

```mermaid
classDiagram
  class User {
    +String name
    +String email
    -String passwordHash
    +login() bool
    +logout() void
  }

  class Admin {
    +banUser(User) void
    +moderate() void
  }

  class Moderator {
    +reviewContent() void
  }

  User <|-- Admin : extends
  User <|-- Moderator : extends
  User "1" --> "*" Post : writes
  Post --> Category : belongs_to
```

---

### 6. Gantt Chart (gantt)

Best for: project timelines, roadmaps, sprint planning.

```mermaid
gantt
  title Channel Research Q3 2026
  dateFormat  YYYY-MM-DD
  axisFormat  %b %d

  section Research
  Huawei CSP Analysis    :done,    h1, 2026-07-01, 14d
  Cisco 360 Deep Dive    :active,  h2, 2026-07-10, 21d
  HPE GreenLake Review   :         h3, 2026-07-20, 14d

  section Content
  Weekly KOL Newsletter  :crit,    c1, 2026-07-07, 7d
  Panorama Report Draft  :crit,    c2, 2026-07-15, 10d

  section Review
  Internal Review        :milestone, m1, 2026-07-25, 0d
```

---

### 7. Pie Chart (pie)

Best for: market share, budget allocation, proportion analysis.

```mermaid
pie title SG ICT Channel Market Share (2026)
  "Cisco" : 35
  "Huawei" : 25
  "HPE" : 15
  "Palo Alto" : 10
  "Others" : 15
```

---

### 8. Git Graph (gitGraph)

Best for: Git branching strategy demos, release workflows.

```mermaid
gitGraph
  commit id: "init"
  commit id: "feat: auth"
  branch develop
  checkout develop
  commit id: "feat: api"
  commit id: "fix: pagination"
  branch feature/new-ui
  checkout feature/new-ui
  commit id: "feat: dashboard"
  checkout develop
  merge feature/new-ui
  checkout main
  merge develop tag: "v1.0"
```

---

### 9. Timeline (timeline)

Best for: company history, product roadmap, event sequences.

```mermaid
timeline
  title ICT Channel Evolution in Singapore
  2018 : Cisco launches IX (now 360) program
  2020 : Huawei Partner Program restructured
  2022 : HPE GreenLake goes mainstream
  2024 : AI channel incentives emerge
  2026 : Xinghe AI partner ecosystem launched
```

---

### 10. Mind Map (mindmap)

Best for: brainstorming, topic breakdown, content outlines.

```mermaid
mindmap
  root((SG ICT Channel))
    Cisco
      360 Program
      PVI Rebates
      CPI Incentives
      MSP Track
    Huawei
      CSP Program
      Hi-Care Support
      Xinghe AI
      Golden Partner
    HPE
      GreenLake
      Partner Ready
    Security
      Palo Alto NextWave
      Fortinet
      Check Point
```

---

### 11. Quadrant Chart (quadrantChart)

Best for: competitive positioning, prioritization matrices, BCG matrix.

```mermaid
quadrantChart
  title Channel Partner Competency Matrix
  x-axis "Technical Capability -->"
  y-axis "Sales Coverage -->"
  quadrant-1 "Leaders"
  quadrant-2 "Niche Specialists"
  quadrant-3 "Underperformers"
  quadrant-4 "Volume Players"
  "Cisco Gold Partner": [0.82, 0.88]
  "Huawei CSP": [0.75, 0.65]
  "MSP Partner A": [0.45, 0.80]
  "SMB Reseller": [0.30, 0.40]
  "SI Partner": [0.70, 0.55]
```

---

### 12. XY Chart (xyChart) — beta

Best for: simple data visualization, trend lines, bar charts.

```mermaid
xychart-beta
  title "SG Cloud Spend by Quarter"
  x-axis "2026" [Q1, Q2, Q3, Q4]
  y-axis "USD (M)" 0 --> 100
  bar [45, 62, 78, 91]
  line [40, 55, 70, 85]
```

---

## Quick Reference: Common Report Patterns

### Channel Analysis Report Flow

```mermaid
flowchart LR
  classDef primary fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#fff
  classDef secondary fill:#1e40af,stroke:#bfdbfe,stroke-width:2px,color:#fff
  classDef accent fill:#c2410c,stroke:#fed7aa,stroke-width:2px,color:#fff

  A[Vendor Policy]:::primary --> B{Filter by Region}:::accent
  B --> C[SG Market Data]:::secondary
  B --> D[Competitor Intel]:::secondary
  C & D --> E[Channel Analysis]:::primary
  E --> F[KOL Content]:::accent
  E --> G[Strategy]:::accent
```

### Vendor Comparison Table + Diagram

| Vendor | Program | Rebate Rate | Key Differentiator |
|--------|---------|-------------|-------------------|
| Cisco | 360 | 3-5% | Full lifecycle |
| Huawei | CSP | 5-8% | AI focus |
| HPE | GreenLake | 2-4% | As-a-service |

```mermaid
pie title Rebate Rate Comparison
  "Cisco 360" : 4
  "Huawei CSP" : 6.5
  "HPE GreenLake" : 3
  "Palo Alto NextWave" : 7
```

---

## Obsidian Usage

Obsidian renders Mermaid natively. Same syntax works. Additional tips:

- Use `%%` comments inside Mermaid blocks — Obsidian ignores them
- Link Mermaid diagrams in graph view by adding `[[wikilinks]]` in comments
- For large diagrams, put them in a separate `_assets/diagrams.md` and `![[diagrams#Section]]`

---

## Common Pitfalls

1. **Light fill colors break in dark mode.** `fill:#e0f2fe` is invisible on GitHub dark. Always use dark fills with light strokes.

2. **Unquoted labels with special chars.** Mermaid chokes on `{}`, `[]`, `()` in labels. Wrap in quotes: `A["Node with {braces}"]`.

3. **Missing classDef before use.** Define styles BEFORE nodes that reference them.

4. **Too many colors.** Stick to 3-5 colors max. One diagram = one idea.

5. **Over-complicated diagrams.** If a flowchart has 30+ nodes, split it into multiple diagrams.

6. **`graph` vs `flowchart`.** Prefer `flowchart` — it's the modern engine with nicer rendering.

7. **Line wrapping in nodes.** Use `<br>` in quoted labels: `A["Line 1<br>Line 2"]`.

8. **Chinese text in diagrams.** Mermaid supports Unicode. Wrap labels in quotes: `A["数据处理"]`.

9. **Subgraph titles with spaces.** Use parentheses: `subgraph MyGroup [Title With Spaces]`.

10. **xyChart is still beta.** May not render on all platforms. Prefer pie/bar alternatives.

## Verification Checklist

- [ ] All classDef blocks use dark fill + light stroke
- [ ] Diagram renders correctly in GitHub preview
- [ ] Labels with special chars (`{}`, `[]`, `()`, Chinese) are quoted
- [ ] Styles are defined before they are referenced (`:::class`)
- [ ] One diagram = one clear story (not 30+ nodes)
- [ ] Color count ≤ 5 per diagram
- [ ] For reports: flowchart + table + pie/bar = ideal combo
