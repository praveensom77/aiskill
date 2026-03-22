---
name: drawio-architecture
description: "Enterprise-grade draw.io architecture diagram generator. Produces highly detailed, publication-quality .drawio XML files from codebase analysis. Supports 8+ diagram types: high-level layered architecture, component containment hierarchy, multi-section data flow, sequence diagrams, deployment diagrams, ER diagrams, state machines, and class/module diagrams. Works with any programming language or framework. Use when users need architecture diagrams, system visualizations, data flow maps, component relationship diagrams, or any technical diagram in draw.io format."
---

# Enterprise Draw.io Architecture Diagram Skill

Generate **publication-quality** `.drawio` architecture diagrams from codebase analysis. This skill produces draw.io XML files with the same level of detail, layout sophistication, and visual richness found in hand-crafted enterprise architecture diagrams.

## Core Quality Principles

Every diagram produced by this skill MUST exhibit:

1. **Exhaustive Detail** — Map every individual component, not summary groups. If a page has 7 capability cards, show all 7 as separate nodes.
2. **Deep Nesting** — Use 3-4 levels of proper parent-child containment via swimlanes. Never flatten hierarchy.
3. **Semantic Color Palettes** — Each architectural tier/domain gets a unique, consistent color pair (fill + stroke). Minimum 6 distinct palettes per diagram.
4. **Shape Diversity** — Use swimlanes, rounded rectangles, diamonds (rhombus), ellipses, terminators, cylinders, text annotations, and line dividers. Never produce a diagram with only one shape type.
5. **Explicit Edge Routing** — Use waypoint arrays for clean routing. Label important edges. Use `strokeWidth=2` for primary flows, `dashed=1` for secondary/return paths, numbered labels for sequential flows.
6. **Rich Legends** — Every diagram gets a color-coded legend with labeled swatches matching the palette used.
7. **Professional Layout** — Large canvas, generous spacing (200px+ between tiers), grid-aligned positions (multiples of 10), readable font sizes.
8. **Annotations** — Include text notes for usage context, back-links, technology references. Use `text` style cells for contextual notes.

---

## Workflow

### Step 1: Context Gathering

Before generating ANY diagram, the agent MUST gather comprehensive codebase context. The quality of diagrams is directly proportional to the depth of context gathered.

**Required context for any codebase:**

```
1. Project structure (tree -L 3 or equivalent)
2. Package/build config (package.json, Cargo.toml, pom.xml, go.mod, etc.)
3. Entry points (main files, index files, app bootstrapping)
4. ALL components/modules — read every file, not just top-level
5. Routing/navigation structure
6. Authentication/authorization setup
7. API endpoints and data flow
8. External service integrations
9. Database/storage layer
10. Configuration and environment setup
11. UI component library usage (if frontend)
12. State management approach
13. Testing infrastructure
14. Deployment/infrastructure setup
```

**Critical Rule**: Do NOT start generating diagrams until you have read and understood EVERY source file relevant to the diagram type. Shallow analysis produces shallow diagrams.

### Step 2: Diagram Planning

Based on context gathered, determine which diagram types are needed:

| Diagram Type | When to Generate | Minimum Nodes |
|---|---|---|
| High-Level Architecture | Always (every project) | 30+ |
| Component Architecture | Always (every project) | 40+ |
| Data Flow | When there are API calls, auth flows, or data pipelines | 25+ per section |
| Sequence Diagram | When there are multi-step workflows (auth, checkout, etc.) | 15+ |
| Deployment Diagram | When Docker, K8s, CI/CD, or cloud infra is present | 20+ |
| ER / Data Model | When there is a database, ORM, or data schemas | 15+ |
| State Machine | When there are complex UI states or workflow states | 10+ |
| Class / Module | When the codebase uses OOP or has complex module relationships | 20+ |

### Step 3: XML Generation

Generate each diagram following the type-specific templates below and the mandatory XML quality standards.

### Step 4: Self-Validation

Run the quality checklist (at end of this document) against every generated diagram before considering it complete.

---

## Mandatory XML Standards

### Page Setup

Every `.drawio` file MUST include full `mxGraphModel` attributes. NEVER use bare `<mxGraphModel>`.

```xml
<mxGraphModel dx="1422" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1600" pageHeight="1200" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>
    <!-- All diagram cells here -->
  </root>
</mxGraphModel>
```

**Canvas sizing rules:**
- High-Level Architecture: `pageWidth="1600" pageHeight="1200"` minimum
- Component Architecture: `pageWidth="1800" pageHeight="1400"` minimum
- Data Flow (multi-section): `pageWidth="1600" pageHeight="1200"` minimum
- All others: `pageWidth="1400" pageHeight="1000"` minimum
- If the diagram has 50+ nodes, increase by 200px in each dimension per 20 additional nodes

### Color Palette System

Each architectural tier/domain MUST use a distinct color pair. Here is the standard semantic palette:

| Tier / Domain | Fill Color | Stroke Color | Usage |
|---|---|---|---|
| Client / Browser | `#fff2cc` | `#d6b656` | Browser, client-side user-facing elements |
| UI / Presentation | `#dae8fc` | `#6c8ebf` | React components, pages, UI framework elements |
| Libraries / Design System | `#e1d5e7` | `#9673a6` | External UI libraries, design systems, shared packages |
| Server / Application | `#d5e8d4` | `#82b366` | Server-side logic, API routes, middleware |
| Auth / Security | `#fff2cc` | `#d6b656` | Authentication, authorization, identity providers |
| External Services | `#f8cecc` | `#b85450` | Third-party APIs, external systems, SaaS |
| Infrastructure | `#f5f5f5` | `#666666` | Docker, CI/CD, hosting, monitoring |
| Settings / Config | `#e0f2f1` | `#00897b` | Settings pages, configuration panels |
| Hooks / Utilities | `#fff3e0` | `#ef6c00` | Custom hooks, utility functions, helpers |
| Data / Storage | `#e8eaf6` | `#3f51b5` | Databases, caches, storage services |
| Navigation / Routing | `#c5cae9` | `#3f51b5` | Routes, pages, navigation targets |
| Interactive / Playground | `#ffcdd2` | `#c62828` | Interactive features, playgrounds, live editors |
| External Links | `#ffecb3` | `#ff8f00` | Links to external tools, third-party UIs |

**Rules:**
- Never use the same color for two different tiers in the same diagram
- Children within a container use a lighter shade of the container's palette
  - Container: `fillColor=#e0f2f1` → Children: `fillColor=#b2dfdb`
- Legend entries MUST match the exact colors used in the diagram

### Typography Standards

| Element | Font Size | Font Style | Example |
|---|---|---|---|
| Diagram title | 16px | bold | `fontSize=16;fontStyle=1` |
| Section title | 14-16px | bold | `fontSize=14;fontStyle=1` |
| Swimlane header | 12-13px | bold | `fontSize=12;fontStyle=1` |
| Primary node label | 10-11px | normal or bold | `fontSize=11` |
| Secondary/child node | 9-10px | normal | `fontSize=9` |
| Edge label | 9-10px | normal | `fontSize=10` |
| Text annotation | 9-10px | italic | `fontSize=9;fontStyle=2` |
| Legend entry | 9px | normal | `fontSize=9` |

### Node Spacing Rules

- Between horizontal swimlane tiers: 150-200px vertical gap
- Between nodes within a tier: 80-120px horizontal gap
- Between nested children: 20-30px gap
- Container padding: 20px from edges, `startSize` of 24-30 for swimlane headers
- Grid alignment: All x/y coordinates MUST be multiples of 10

### Edge Styling Rules

**Primary flow edges (important data/control paths):**
```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#b85450;strokeWidth=2;fontSize=10;"
```

**Secondary/return edges:**
```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#82b366;dashed=1;fontSize=10;"
```

**Navigation/link edges:**
```xml
style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#3f51b5;dashed=1;fontSize=9;"
```

**Rules:**
- ALWAYS use `edgeStyle=orthogonalEdgeStyle;rounded=1` for clean right-angle routing
- ALWAYS add explicit waypoint arrays when edges would cross or overlap:
  ```xml
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="300" y="150"/>
      <mxPoint x="300" y="250"/>
    </Array>
  </mxGeometry>
  ```
- Use `strokeWidth=2` for primary flows; `strokeWidth=1` (default) for secondary
- Use `dashed=1` for response paths, optional connections, external links
- Number sequential flow steps on edge labels: `value="1. Redirect to Auth0"`
- The last straight segment before a target node must be >= 20px to fit arrowheads

### Legend Template

Every diagram MUST include a legend. Use this pattern:

```xml
<!-- Legend -->
<mxCell id="legend" value="Legend" style="swimlane;startSize=24;fillColor=#ffffff;strokeColor=#333333;fontSize=12;fontStyle=1;rounded=1;" vertex="1" parent="1">
  <mxGeometry x="[RIGHT_EDGE - 240]" y="[BOTTOM - 160]" width="220" height="140" as="geometry"/>
</mxCell>
<mxCell id="leg1" value="[Category 1]" style="rounded=1;whiteSpace=wrap;fillColor=#[FILL];strokeColor=#[STROKE];fontSize=9;" vertex="1" parent="legend">
  <mxGeometry x="10" y="30" width="90" height="25" as="geometry"/>
</mxCell>
<mxCell id="leg2" value="[Category 2]" style="rounded=1;whiteSpace=wrap;fillColor=#[FILL];strokeColor=#[STROKE];fontSize=9;" vertex="1" parent="legend">
  <mxGeometry x="110" y="30" width="90" height="25" as="geometry"/>
</mxCell>
<!-- Add entries in 2-column layout, 35px vertical spacing per row -->
```

**Legend placement:** Bottom-right corner, position = `(pageWidth - 280, lastNodeY + 40)`

### Section Dividers (for multi-section diagrams)

When a diagram has multiple logical sections, separate them with titled dividers:

```xml
<!-- Section Title -->
<mxCell id="section_title" value="2. API Data Flow" style="text;html=1;fontSize=16;fontStyle=1;align=left;verticalAlign=middle;fillColor=none;strokeColor=none;fontColor=#1565c0;" vertex="1" parent="1">
  <mxGeometry x="40" y="[Y]" width="400" height="30" as="geometry"/>
</mxCell>

<!-- Divider Line -->
<mxCell id="divider" value="" style="line;strokeColor=#e0e0e0;strokeWidth=2;" vertex="1" parent="1">
  <mxGeometry x="40" y="[Y + section_height]" width="1520" height="10" as="geometry"/>
</mxCell>
```

### Annotation Template

Use text annotation cells for contextual notes:

```xml
<mxCell id="note1" value="Used by: Playground + Capabilities" style="text;fontSize=9;fontStyle=2;fontColor=#757575;" vertex="1" parent="[PARENT]">
  <mxGeometry x="10" y="70" width="250" height="20" as="geometry"/>
</mxCell>
```

---

## Diagram Type Templates

### Type 1: High-Level Architecture (Layered Tiers)

**Purpose:** Show the full system as horizontal swimlane layers, each representing an architectural tier. Every component visible within its tier.

**Structure:**
```
Tier 1: Client Layer (Browser)           [top, yellow palette]
Tier 2: Application Layer (Framework)     [blue palette]
Tier 3: API / Auth Layer                  [green palette]
Tier 4: External Services                 [red palette]
Tier 5: Infrastructure                    [gray palette]
```

**Required elements:**
- 5-7 horizontal swimlane tiers spanning full canvas width
- Each tier: `swimlane;horizontal=1;startSize=40;fillColor=...;strokeColor=...;fontStyle=1;fontSize=14;`
- Every individual component as a child node within its tier (NOT grouped summaries)
- Cross-tier edges with labels showing protocols/methods
- Legend at bottom-right

**Template:**
```xml
<mxGraphModel dx="1422" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1600" pageHeight="1200" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>

    <!-- Tier 1: Client Layer -->
    <mxCell id="tier1" value="Client Layer" style="swimlane;horizontal=1;startSize=40;fillColor=#fff2cc;strokeColor=#d6b656;fontStyle=1;fontSize=14;rounded=1;" vertex="1" parent="1">
      <mxGeometry x="40" y="40" width="1520" height="140" as="geometry"/>
    </mxCell>
    <!-- Individual nodes inside with parent="tier1", relative coordinates -->
    <mxCell id="browser" value="Web Browser&#xa;(HTTPS Client)" style="rounded=1;whiteSpace=wrap;fillColor=#ffe599;strokeColor=#d6b656;fontSize=10;fontStyle=1;" vertex="1" parent="tier1">
      <mxGeometry x="20" y="50" width="140" height="60" as="geometry"/>
    </mxCell>
    <!-- ... more children ... -->

    <!-- Tier 2: Application Layer -->
    <mxCell id="tier2" value="Application Layer" style="swimlane;horizontal=1;startSize=40;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=14;rounded=1;" vertex="1" parent="1">
      <mxGeometry x="40" y="220" width="1520" height="180" as="geometry"/>
    </mxCell>
    <!-- Children here -->

    <!-- Continue for Tier 3, 4, 5... -->

    <!-- Cross-tier edges -->
    <mxCell id="e1" value="Renders [HTML/JS]" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#6c8ebf;strokeWidth=2;fontSize=10;" edge="1" source="[source]" target="[target]" parent="1">
      <mxGeometry relative="1" as="geometry"/>
    </mxCell>

    <!-- Legend -->
    <!-- ... -->
  </root>
</mxGraphModel>
```

**Checklist for this type:**
- [ ] Minimum 5 horizontal tiers
- [ ] Every component individually listed (no grouping)
- [ ] Each tier has unique color palette
- [ ] Tier swimlanes span full width (pageWidth - 80)
- [ ] Cross-tier edges labeled with protocol/method
- [ ] Legend with all tier colors

---

### Type 2: Component Architecture (Containment Hierarchy)

**Purpose:** Show the full component tree with proper parent-child nesting. Every page, component, modal, hook, and utility mapped as individual nodes within nested containers.

**Structure:**
```
Root Layout
  └── Session/Auth Wrapper
       ├── Visual Layer (backgrounds, animations)
       ├── Home Page
       │    ├── Navbar
       │    ├── Hero
       │    ├── Section1 (with all N children individually)
       │    ├── Section2 (with all M children individually)
       │    ├── Footer
       │    └── Modals
       ├── Sub-pages Container
       │    ├── Page 1
       │    ├── Page 2
       │    └── ...
       ├── Interactive Pages (Playground, etc.)
       └── Settings
            ├── Tab Control
            ├── Panel 1
            ├── Panel 2
            └── Panel 3
  UI Component Library (flat listing of all primitives)
  External Design System (flat listing of all imported components)
  Hooks and Utilities
```

**Required elements:**
- 3-4 levels of nested swimlane containers
- Every individual component/page as a node (if there are 6 service cards, show all 6)
- Each container has a unique color palette
- Navigation edges (dashed) connecting components that link to each other
- UI library and hooks sections showing every primitive
- Text annotations for usage context

**Canvas:** `pageWidth="1800" pageHeight="1400"` minimum

**Template:**
```xml
<mxGraphModel dx="1422" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1800" pageHeight="1400" math="0" shadow="0">
  <root>
    <mxCell id="0"/>
    <mxCell id="1" parent="0"/>

    <!-- Root Container (outermost) -->
    <mxCell id="root_layout" value="Root Layout (layout.tsx)" style="swimlane;startSize=30;fillColor=#f5f5f5;strokeColor=#666666;fontStyle=1;fontSize=13;rounded=1;" vertex="1" parent="1">
      <mxGeometry x="20" y="20" width="1760" height="1360" as="geometry"/>
    </mxCell>

    <!-- Level 2: Auth/Session Wrapper -->
    <mxCell id="session_wrap" value="SessionWrapper" style="swimlane;startSize=28;fillColor=#e8eaf6;strokeColor=#3f51b5;fontStyle=1;fontSize=12;rounded=1;" vertex="1" parent="root_layout">
      <mxGeometry x="20" y="40" width="1720" height="1300" as="geometry"/>
    </mxCell>

    <!-- Level 3: Home Page Container -->
    <mxCell id="home_container" value="Home Page (/)" style="swimlane;startSize=28;fillColor=#e3f2fd;strokeColor=#1565c0;fontStyle=1;fontSize=12;rounded=1;" vertex="1" parent="session_wrap">
      <mxGeometry x="20" y="40" width="800" height="500" as="geometry"/>
    </mxCell>

    <!-- Level 4: Individual components inside Home -->
    <mxCell id="navbar" value="Navbar" style="rounded=1;whiteSpace=wrap;fillColor=#bbdefb;strokeColor=#1565c0;fontSize=10;fontStyle=1;" vertex="1" parent="home_container">
      <mxGeometry x="20" y="38" width="760" height="30" as="geometry"/>
    </mxCell>
    <!-- Hero, Services (each card), Solutions (each card), Capabilities (each one), Pricing, Footer -->
    <!-- ... -->

    <!-- Level 3: Sub-pages Container -->
    <mxCell id="subpages" value="Service Detail Pages" style="swimlane;startSize=28;fillColor=#e8f5e9;strokeColor=#388e3c;fontStyle=1;fontSize=12;rounded=1;" vertex="1" parent="session_wrap">
      <mxGeometry x="840" y="40" width="480" height="200" as="geometry"/>
    </mxCell>
    <!-- Individual page nodes here -->

    <!-- UI Library (flat) -->
    <mxCell id="ui_lib" value="UI Components Library (@/components/ui/)" style="swimlane;startSize=24;fillColor=#fafafa;strokeColor=#9e9e9e;fontStyle=1;fontSize=11;rounded=1;dashed=1;" vertex="1" parent="session_wrap">
      <mxGeometry x="20" y="900" width="780" height="100" as="geometry"/>
    </mxCell>
    <!-- Each UI primitive as child: Button, Card, Input, Dialog, etc. -->

    <!-- Navigation edges between components -->
    <mxCell id="nav_e1" value="links to" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#3f51b5;dashed=1;fontSize=9;" edge="1" source="[source]" target="[target]" parent="session_wrap">
      <mxGeometry relative="1" as="geometry">
        <Array as="points">
          <mxPoint x="[x]" y="[y]"/>
        </Array>
      </mxGeometry>
    </mxCell>

    <!-- Legend + annotations -->
  </root>
</mxGraphModel>
```

**Checklist for this type:**
- [ ] 3-4 nesting levels via swimlane parent-child
- [ ] EVERY individual component has its own node
- [ ] Containers use distinct color palettes
- [ ] Children use lighter shade of parent color
- [ ] Navigation edges (dashed) between linked components
- [ ] UI library section with all primitives individually listed
- [ ] External design system section (if applicable)
- [ ] Hooks/utilities section
- [ ] Text annotations for usage notes
- [ ] Legend with all color categories

---

### Type 3: Data Flow (Multi-Section)

**Purpose:** Show how data moves through the system across multiple distinct flow scenarios. Each scenario is a separate titled section within the same diagram.

**Structure:**
```
Section 1: [Primary Flow Name] (e.g., Authentication Flow)
  - Numbered step-by-step with diverse shapes
  - Decision diamonds, terminators, process boxes
  [Divider line]
Section 2: [Secondary Flow Name] (e.g., API Data Flow)
  - Inline code snippets in nodes
  - Request/response paths (solid vs dashed)
  [Divider line]
Section 3: [Navigation/Routing Map]
  - All routes as nodes
  - Internal vs external links
  - Back-link annotations
  [Divider line]
Section 4: [Technology Stack Summary]
  - Category swimlanes (Frontend, Auth, Backend, DevOps)
  - Technology listings
```

**Required elements per section:**
- Section title text cell (16px bold, colored)
- Divider line between sections
- Section-specific legend (if color meaning changes)
- Numbered edge labels for sequential flows
- Diverse shapes: terminators for start/end, diamonds for decisions, ellipses for navigation hubs, rectangles for processes
- Inline code snippets in node values where relevant
- Return/response paths as dashed lines

**Shape usage in data flow:**
```xml
<!-- Terminator (start/end) -->
<mxCell style="shape=mxgraph.flowchart.terminator;whiteSpace=wrap;fillColor=#c8e6c9;strokeColor=#388e3c;fontSize=10;" .../>

<!-- Decision diamond -->
<mxCell style="rhombus;whiteSpace=wrap;fillColor=#fff9c4;strokeColor=#f9a825;fontSize=10;" .../>

<!-- Ellipse (navigation hub) -->
<mxCell style="ellipse;whiteSpace=wrap;fillColor=#c8e6c9;strokeColor=#388e3c;fontStyle=1;fontSize=10;" .../>

<!-- Process box -->
<mxCell style="rounded=1;whiteSpace=wrap;fillColor=#e3f2fd;strokeColor=#1565c0;fontSize=10;" .../>

<!-- Code snippet node -->
<mxCell value="fetch('/api/summarize', {&#xa;  method: 'POST',&#xa;  body: JSON.stringify({text})&#xa;})" style="rounded=1;whiteSpace=wrap;fillColor=#fce4ec;strokeColor=#c62828;fontFamily=Courier New;fontSize=9;align=left;spacingLeft=8;" .../>
```

**Numbered edge pattern:**
```xml
<mxCell id="step1" value="1. Redirect to Auth0" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#1565c0;strokeWidth=2;fontSize=10;" edge="1" source="[A]" target="[B]" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
<mxCell id="step2" value="2. User authenticates" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#1565c0;strokeWidth=2;fontSize=10;" edge="1" source="[B]" target="[C]" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

**Checklist for this type:**
- [ ] Minimum 3 titled sections with divider lines between them
- [ ] Section titles in 16px bold with distinct colors
- [ ] Numbered sequential edges in flow sections
- [ ] Minimum 3 different shape types used (not all rectangles)
- [ ] Inline code snippets where API calls or code is involved
- [ ] Dashed lines for response/return paths
- [ ] Each section has 10+ nodes minimum
- [ ] Navigation map section shows ALL routes
- [ ] Technology summary section with category groupings
- [ ] Section-specific or combined legend

---

### Type 4: Sequence Diagram

**Purpose:** Show detailed step-by-step interactions between actors/systems over time. Uses vertical lifelines with horizontal message arrows.

**Structure:**
```
[Actor 1]    [System A]    [System B]    [External C]
    |             |             |              |
    |--- msg1 --->|             |              |
    |             |--- msg2 --->|              |
    |             |             |--- msg3 ---->|
    |             |             |<-- resp3 ----|
    |             |<-- resp2 ---|              |
    |<-- resp1 ---|             |              |
```

**Implementation approach:** Since draw.io doesn't have native sequence diagram lifelines, construct them manually:

```xml
<!-- Participant header -->
<mxCell id="p1_head" value="User&#xa;(Browser)" style="rounded=1;whiteSpace=wrap;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=11;" vertex="1" parent="1">
  <mxGeometry x="80" y="60" width="120" height="50" as="geometry"/>
</mxCell>

<!-- Lifeline (dashed vertical line) -->
<mxCell id="p1_life" value="" style="endArrow=none;dashed=1;strokeColor=#999999;" edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="140" y="110" as="sourcePoint"/>
    <mxPoint x="140" y="600" as="targetPoint"/>
  </mxGeometry>
</mxCell>

<!-- Message arrow (solid = request) -->
<mxCell id="msg1" value="1. GET /api/auth/signin" style="endArrow=block;endFill=1;strokeColor=#1565c0;fontSize=10;fontStyle=1;" edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="140" y="160" as="sourcePoint"/>
    <mxPoint x="380" y="160" as="targetPoint"/>
  </mxGeometry>
</mxCell>

<!-- Response arrow (dashed = response) -->
<mxCell id="resp1" value="JWT token" style="endArrow=open;endFill=0;dashed=1;strokeColor=#82b366;fontSize=10;" edge="1" parent="1">
  <mxGeometry relative="1" as="geometry">
    <mxPoint x="380" y="200" as="sourcePoint"/>
    <mxPoint x="140" y="200" as="targetPoint"/>
  </mxGeometry>
</mxCell>

<!-- Activation bar (narrow rectangle on lifeline) -->
<mxCell id="act1" value="" style="rounded=0;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="133" y="150" width="14" height="60" as="geometry"/>
</mxCell>
```

**Rules:**
- Space participants 240px apart horizontally
- Space messages 40-50px apart vertically
- Number all messages sequentially
- Solid arrows for requests, dashed arrows for responses
- Use activation bars for processing periods
- Add a title text cell at the top

---

### Type 5: Deployment Diagram

**Purpose:** Show the infrastructure topology — servers, containers, registries, CDNs, load balancers, and their network relationships.

**Structure:**
```
Developer Machine
  └── IDE, Git, Node.js

CI/CD Pipeline
  ├── Source Repository
  ├── Build Server (Jenkins/GitHub Actions)
  └── Artifact Registry (Docker, npm)

Runtime Environment
  ├── Load Balancer
  ├── App Container(s)
  │    ├── Next.js Server
  │    └── Node.js Runtime
  ├── Database
  └── External Services
```

**Shape usage:**
```xml
<!-- Server/machine: use cloud shape or rectangle with icon -->
<mxCell style="shape=mxgraph.aws4.resourceIcon;resIcon=mxgraph.aws4.ec2;fillColor=#ED7100;strokeColor=#ED7100;fontColor=#ffffff;..." .../>

<!-- Docker container: use rounded rect with container styling -->
<mxCell style="rounded=1;whiteSpace=wrap;fillColor=#e3f2fd;strokeColor=#1565c0;fontSize=10;image=img/lib/mscae/Docker.svg;imageAlign=left;imageWidth=20;imageHeight=20;spacingLeft=24;" .../>

<!-- Database: use cylinder -->
<mxCell style="shape=cylinder3;whiteSpace=wrap;fillColor=#e8eaf6;strokeColor=#3f51b5;fontSize=10;size=12;" .../>

<!-- If no special shapes available, use regular nodes with descriptive labels -->
```

**Checklist:**
- [ ] Show ALL environments (dev, CI/CD, staging/prod)
- [ ] Docker/container details if present
- [ ] Network boundaries (internal vs external)
- [ ] Port numbers and protocols on edges
- [ ] Environment variables or config references as annotations

---

### Type 6: ER / Data Model Diagram

**Purpose:** Show database tables, schemas, or data models with their relationships.

**Implementation:**
```xml
<!-- Table as swimlane with fields as children -->
<mxCell id="users_table" value="users" style="swimlane;startSize=24;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=12;childLayout=stackLayout;horizontal=1;horizontalStack=0;resizeParent=1;resizeParentMax=0;collapsible=0;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="200" height="130" as="geometry"/>
</mxCell>
<mxCell id="u_id" value="id: UUID (PK)" style="text;align=left;verticalAlign=top;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;fontStyle=4;fontSize=10;" vertex="1" parent="users_table">
  <mxGeometry y="24" width="200" height="26" as="geometry"/>
</mxCell>
<mxCell id="u_email" value="email: VARCHAR(255)" style="text;align=left;verticalAlign=top;spacingLeft=4;spacingRight=4;overflow=hidden;rotatable=0;fontSize=10;" vertex="1" parent="users_table">
  <mxGeometry y="50" width="200" height="26" as="geometry"/>
</mxCell>

<!-- Relationship edge (1-to-many) -->
<mxCell id="rel1" value="1:N" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#6c8ebf;fontSize=10;startFill=0;endFill=0;endSize=12;startSize=12;sourcePerimeterSpacing=0;targetPerimeterSpacing=0;" edge="1" source="users_table" target="orders_table" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

**Rules:**
- Primary keys underlined (`fontStyle=4`)
- Foreign keys in italic (`fontStyle=2`)
- Relationship labels (1:1, 1:N, N:M) on edges
- Color-code by domain/schema

---

### Type 7: State Machine Diagram

**Purpose:** Show states, transitions, and guards for complex stateful behavior.

```xml
<!-- Start state (filled circle) -->
<mxCell id="start" value="" style="ellipse;fillColor=#333333;strokeColor=#333333;" vertex="1" parent="1">
  <mxGeometry x="200" y="40" width="30" height="30" as="geometry"/>
</mxCell>

<!-- State (rounded rectangle) -->
<mxCell id="idle" value="Idle" style="rounded=1;whiteSpace=wrap;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=11;fontStyle=1;" vertex="1" parent="1">
  <mxGeometry x="160" y="100" width="120" height="50" as="geometry"/>
</mxCell>

<!-- Transition with guard -->
<mxCell id="t1" value="submit [valid]" style="edgeStyle=orthogonalEdgeStyle;rounded=1;strokeColor=#6c8ebf;fontSize=10;" edge="1" source="idle" target="loading" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- End state (filled circle with ring) -->
<mxCell id="end" value="" style="ellipse;fillColor=#333333;strokeColor=#333333;shape=doubleCircle;" vertex="1" parent="1">
  <mxGeometry x="200" y="500" width="30" height="30" as="geometry"/>
</mxCell>
```

---

### Type 8: Class / Module Diagram

**Purpose:** Show classes, interfaces, modules, and their inheritance/composition relationships.

```xml
<!-- Class with sections (use verticalLabelPosition for multi-section) -->
<mxCell id="class1" value="&lt;b&gt;UserService&lt;/b&gt;&#xa;&#xa;- userRepo: UserRepository&#xa;- logger: Logger&#xa;&#xa;+ getUser(id): User&#xa;+ createUser(data): User&#xa;+ deleteUser(id): void" style="rounded=0;whiteSpace=wrap;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=10;align=left;verticalAlign=top;spacingLeft=8;spacingTop=4;overflow=hidden;" vertex="1" parent="1">
  <mxGeometry x="100" y="100" width="200" height="140" as="geometry"/>
</mxCell>

<!-- Interface (dashed border) -->
<mxCell id="interface1" value="&lt;i&gt;&amp;lt;&amp;lt;interface&amp;gt;&amp;gt;&lt;/i&gt;&#xa;&lt;b&gt;IUserRepository&lt;/b&gt;&#xa;&#xa;+ findById(id): User&#xa;+ save(user): void" style="rounded=0;whiteSpace=wrap;fillColor=#e1d5e7;strokeColor=#9673a6;fontSize=10;align=left;verticalAlign=top;spacingLeft=8;spacingTop=4;dashed=1;" vertex="1" parent="1">
  <mxGeometry x="400" y="100" width="200" height="100" as="geometry"/>
</mxCell>

<!-- Inheritance arrow (hollow triangle) -->
<mxCell id="inherit1" style="edgeStyle=orthogonalEdgeStyle;endArrow=block;endFill=0;strokeColor=#9673a6;" edge="1" source="class1" target="interface1" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>

<!-- Composition (filled diamond) -->
<mxCell id="comp1" style="edgeStyle=orthogonalEdgeStyle;startArrow=diamondThin;startFill=1;endArrow=open;strokeColor=#6c8ebf;" edge="1" source="class2" target="class1" parent="1">
  <mxGeometry relative="1" as="geometry"/>
</mxCell>
```

---

## XML Well-Formedness Rules

These are MANDATORY and violation causes broken diagrams:

1. **NEVER use double hyphens (`--`) inside XML comments.** Use single hyphens or rephrase. `<!-- comment -->` is OK. `<!-- my -- comment -->` is ILLEGAL.
2. **Escape special characters in attribute values:**
   - `&` → `&amp;`
   - `<` → `&lt;`
   - `>` → `&gt;`
   - `"` → `&quot;`
3. **Use `&#xa;` for newlines within `value` attributes** (NOT literal newlines).
4. **Every `mxCell` must have a unique `id` attribute.** Use descriptive prefixes: `tier1_`, `home_`, `nav_`, `e_`, `leg_` etc.
5. **All `vertex="1"` cells must have an `mxGeometry` child with explicit `x`, `y`, `width`, `height`.**
6. **All `edge="1"` cells must have `source` and `target` attributes** referencing valid node IDs (unless using explicit `sourcePoint`/`targetPoint`).
7. **Child nodes use coordinates relative to their parent container**, not absolute canvas coordinates.

---

## Generic Codebase Mapping Strategy

This skill works for ANY codebase. Here's how to map different technology stacks to diagram elements:

### Frontend (React, Vue, Angular, Svelte, etc.)
- **Components** → Individual nodes in Component Architecture
- **Pages/Routes** → Nodes in Navigation Map section of Data Flow
- **State management** → Nodes with "state" styling in Data Flow
- **UI libraries** → Separate "Library" container in Component Architecture
- **API calls** → Edges in Data Flow with method labels

### Backend (Node.js, Python, Java, Go, Rust, etc.)
- **Controllers/Handlers** → Nodes in API/Server tier
- **Services** → Nodes in Application tier
- **Repositories/DAOs** → Nodes connected to Data tier
- **Middleware** → Nodes between tiers
- **Models/Entities** → ER Diagram nodes

### Infrastructure
- **Dockerfile** → Container node in Deployment Diagram
- **docker-compose.yml** → Multiple container nodes with network edges
- **CI/CD config** → Pipeline nodes in Deployment Diagram
- **Cloud config (Terraform, CloudFormation)** → Infrastructure tier nodes

### General Patterns
- **Auth flows** → Sequence Diagram + Data Flow Section 1
- **External API integrations** → External Services tier + edges with protocol labels
- **Database schemas** → ER Diagram
- **Complex business logic states** → State Machine Diagram
- **Module dependencies** → Class/Module Diagram

---

## Quality Validation Checklist

Run this checklist against EVERY generated diagram before finalizing:

### Structural Quality
- [ ] `mxGraphModel` has ALL required attributes (dx, dy, grid, gridSize, guides, tooltips, connect, arrows, fold, page, pageScale, pageWidth, pageHeight)
- [ ] `pageWidth` and `pageHeight` meet minimum size requirements for the diagram type
- [ ] Root cells `id="0"` and `id="1"` are present
- [ ] Every `mxCell` has a unique `id`
- [ ] All parent references point to valid IDs
- [ ] No orphaned nodes (every vertex has valid parent)
- [ ] Child coordinates are relative to parent, not absolute

### Visual Quality
- [ ] Minimum 6 distinct color palettes used
- [ ] Colors are semantically consistent (same tier = same color)
- [ ] Children use lighter shade than parent container
- [ ] Font sizes follow the typography standards table
- [ ] All coordinates are grid-aligned (multiples of 10)
- [ ] Minimum spacing maintained between all elements

### Content Quality
- [ ] Node count meets or exceeds minimum for diagram type
- [ ] Every individual component/file/endpoint has its own node (no summary groups)
- [ ] Swimlane nesting depth is >= 3 for architecture diagrams
- [ ] All edges have labels (except simple containment references)
- [ ] Important edges use `strokeWidth=2`
- [ ] Sequential flows use numbered edge labels
- [ ] At least 3 different shape types used

### Completeness
- [ ] Legend is present with color-coded entries matching all palettes used
- [ ] Section dividers are present (for multi-section diagrams)
- [ ] Text annotations provide usage context
- [ ] All codebase components are represented (cross-reference with file tree)
- [ ] External integrations are all shown
- [ ] No XML well-formedness violations (no `--` in comments, all special chars escaped)

### Edge Routing Quality
- [ ] All edges use `edgeStyle=orthogonalEdgeStyle;rounded=1`
- [ ] Waypoint arrays used where edges would cross
- [ ] Last segment before target is >= 20px for arrowhead clearance
- [ ] Response/return paths use `dashed=1`
- [ ] External link edges use `dashed=1`

---

## Output

Generate `.drawio` XML files only. Place them in the directory specified by the user (default: `./docs/diagrams/`).

**File naming convention:**
- `high-level-architecture.drawio`
- `component-architecture.drawio`
- `data-flow.drawio`
- `sequence-[flow-name].drawio`
- `deployment.drawio`
- `er-data-model.drawio`
- `state-[feature-name].drawio`
- `class-module-diagram.drawio`

Use lowercase with hyphens. Descriptive names based on content.
