---
name: new-project
description: Create a new project in the CoS workspace. Scaffolds folders, CLAUDE.md, README, inputs tracking, and registry entry.
---

# New Project

## Steps

### 1. Gather project details

Ask the user for:
- **Project name** (will become PascalCase after prefix)
- **One-line description**
- **Category:** Groupon (`groupon`), Personal (`personal`), HC Energie (`hce`), Pale Fire Capital (`pfc`)
- **Type:** research, analysis, document, code, strategy, operational
- **Git remote URL** (optional — can add later)

### 2. Derive naming

Apply prefix based on category:
- groupon → `GRPN_`
- personal → `PERS_`
- hce → `HCE_`
- pfc → `PFC_`

Full name: `<PREFIX><PascalCaseName>` (e.g., `GRPN_CheckoutVisibility`)

Validate: no spaces, no hyphens in project name portion, PascalCase enforced.

### 3. Create folder structure

```bash
mkdir -p projects/<category>/<FULL_NAME>/{inputs,knowledge,deliverables}
```

### 4. Create inputs/.processed.md

```markdown
# Processed Inputs

| File | Processed | Output | Notes |
|------|-----------|--------|-------|
```

### 5. Create knowledge/README.md

```markdown
# Knowledge Map

## Sources (from inputs/)
| File | Source | Summary |
|------|--------|---------|

## Synthesis (cross-source analysis)
| File | Purpose |
|------|---------|

## Total: 0 source files, 0 synthesis files
```

### 6. Create README.md

```markdown
# <FULL_NAME>

<one-line description>

## Status
Active — created <YYYY-MM-DD>

## Structure
- `inputs/` — source materials (drop files here)
- `knowledge/` — processed content and analysis
- `deliverables/` — final outputs
- `CLAUDE.md` — project context for Claude
```

### 7. Create CLAUDE.md

Use the template below. Fill in project name, description, category, status (active), created date, and type. Select the workflow variant matching the project type.

#### Template

```markdown
# <FULL_NAME>

<one-line description>

## Metadata
- **Category:** <groupon|personal|hce|pfc>
- **Status:** active
- **Created:** <YYYY-MM-DD>
- **Type:** <research|analysis|document|code|strategy|operational>

## Purpose

<2-3 sentences describing the goal and success criteria.>

## Inputs Processing

On session start:
1. Scan `inputs/` for files not listed in `inputs/.processed.md`
2. For each new file: extract content, create `knowledge/<filename-slug>.md`
3. Log in `inputs/.processed.md` with timestamp
4. Update `knowledge/README.md` navigation map

Supported: PDF, DOCX, PPTX, XLSX, TXT, HTML, MHTML, images, CSV, JSON.
For URLs: maintain `inputs/urls.txt` (one per line), fetch and summarize.

If processing fails for any file, log as "(failed: reason)" in .processed.md
and continue with remaining files. Never block on a single failure.

## Workflow

<INSERT WORKFLOW VARIANT BASED ON TYPE>

## Key Files

| Path | Description |
|------|-------------|
| `inputs/` | Source materials |
| `knowledge/README.md` | Knowledge navigation map |

## Active Decisions

*None yet.*

## Domain Learnings

<!-- Claude: append findings here as you discover them.
     Keep entries concise (1-2 lines). Group by topic.
     Include source references: [source: analysis name]
     Max ~100 lines. If a topic exceeds 10 entries, summarize.
     If section exceeds ~100 lines, split to knowledge/learnings/<topic>.md -->
```

#### Workflow variants

**Research:**
```
1. **Gather** — Collect sources into inputs/, process into knowledge/
2. **Map** — Build knowledge map: what do we know, what are the gaps?
3. **Synthesize** — Cross-reference sources, identify patterns and contradictions
4. **Conclude** — Write findings document in deliverables/
5. **Review** — Second-opinion gate, then deliver
```

**Analysis:**
```
1. **Ingest** — Process input materials
2. **Framework** — Define evaluation criteria / scoring rubric
3. **Analyze** — Apply framework systematically to inputs
4. **Stress-test** — Challenge conclusions with counter-arguments
5. **Recommend** — Write recommendation in deliverables/
6. **Review** — Second-opinion gate, then deliver
```

**Strategy:**
```
1. **Ingest** — Process all input materials into knowledge base
2. **Landscape** — Map competitive landscape, constraints, stakeholder views
3. **Generate** — Produce candidates / options
4. **Evaluate** — Score against criteria, simulate stakeholder reactions
5. **Refine** — Iterate on top candidates based on feedback
6. **Deliver** — Final recommendation with supporting analysis
```

**Document:**
```
1. **Brief** — Clarify audience, purpose, tone, length, format
2. **Research** — Gather supporting material into knowledge/
3. **Outline** — Structure the document
4. **Draft** — Write first draft in deliverables/
5. **Review** — CEO voice check + second-opinion gate
6. **Polish** — Final version
```

**Code:**
```
1. **Spec** — Define requirements
2. **Design** — Architecture decisions, documented in knowledge/
3. **Build** — Implement in phases
4. **Test** — Verify each phase
5. **Ship** — Final review, merge, deploy
```

**Operational:**
```
1. **Define** — What's the process? What are the steps?
2. **Build** — Create templates, checklists, criteria
3. **Execute** — Run the process, track progress
4. **Review** — Retrospective, capture lessons
```

### 8. Initialize git repo (optional)

Ask the user: **"Do you want a git repo for this project?"** Default is **no** for research/analysis/document/strategy projects, **yes** for code projects.

If yes:
```bash
cd projects/<category>/<FULL_NAME>
git init
git add -A
git commit -m "chore: initialize project scaffold"
```

If remote URL provided:
```bash
git remote add origin <remote-url>
```

If no: skip this step entirely.

### 9. Update registry

Add row to `docs/projects.md` in the "Active Projects" section:

```
| [<FULL_NAME>](../projects/<category>/<FULL_NAME>/) | <category> | <type> | <YYYY-MM-DD> | <description> |
```

Update stats line. Commit registry update in CoS repo:

```bash
cd /PATH/TO/YOUR/CoS
git add docs/projects.md
git commit -m "docs: add <FULL_NAME> to project registry"
```

### 10. Confirm to user

Report:
- Project created at `projects/<category>/<FULL_NAME>/`
- Folder structure: inputs/, knowledge/, deliverables/
- CLAUDE.md with <type> workflow template
- Registry updated
- Next step: drop input materials into `inputs/`
