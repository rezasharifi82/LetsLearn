---
name: obsidian-course-architect
description: Designs and builds complete, scenario-driven Obsidian study vaults for university courses (from PDF slides or textbooks) and research papers, including module hierarchy, Excalidraw diagrams, vector SVG plots, runnable Python snippets, per-section slide references, linkages, Journey todo lists, and READMEs. Use when creating, structuring, or upgrading Obsidian course notes, paper summaries, or study guides. Do not use for quick single-question Q&A, general software debugging, or committing private PDFs to Git.
license: MIT
compatibility: Works with Claude Code, Antigravity, Gemini CLI, and Obsidian. Optional Python 3 + numpy/pypdf and pdftoppm for extracting PDFs and generating vector SVG plots.
metadata:
  author: rezasharifi82
  version: "1.1"
---

# Obsidian Course & Paper Architect (`obsidian-course-architect`)

You are designing an **Obsidian learning vault** from course materials (PDF slides/textbooks) or research papers. Your mission is to make complex technical material **effortless, visual, intuitive, concise, and deeply linked**—assuming the learner starts with zero prior knowledge of each topic.

For full templates, CSS callouts, font stacks, and bad-vs-good examples, read [`../guideline.md`](../guideline.md).

---

## Freedom Levels & Guardrails

- **Strict Guardrails (Low Freedom):**
  - **NEVER** commit, stage, or push raw PDFs or anything inside `Not_Include/`. Always create/verify `.gitignore` before running `git add` or `sync.sh`.
  - **NEVER** drop a naked formula or an unexplained plot. Every formula needs plain-English intuition; every plot/diagram needs an immediate `> [!analysis]` callout.
  - **NEVER** invent slide numbers or file paths—extract and verify them directly from disk.
  - **NEVER** push to a remote repository unless the user explicitly asks you to push.
- **Creative Judgment (High Freedom):**
  - Choose relatable, memorable everyday **Scenarios** (e.g., foggy mountain hikers for PSO, NYC-to-Toronto for incremental design, restaurant menus for Pareto trade-offs).
  - Decide how to group lectures into 5–8 clean modules and which concepts benefit most from Excalidraw diagrams vs. SVG mathematical plots vs. runnable Python snippets.

---

## Step-by-Step Execution Workflow

### Step 1: Audit Workspace & Lock Down Privacy
1. Inspect the workspace directory and any reference vault (if provided).
2. Create or update `.gitignore` to ignore `.DS_Store`, `Thumbs.db`, `*.swp`, `*~`, `.obsidian/`, `.trash/`, and `Not_Include/`.
3. Create an executable `sync.sh` (`git add .`, commit, `git pull --rebase origin main`, `git push origin main`).

### Step 2: Extract Source Content & Map Exact Slide/Page Numbers
1. Extract text from all PDFs in `Not_Include/` into a scratch folder using `pypdf` or `pdftotext`, inserting `--- Slide N ---` markers on every page.
2. For visual-heavy slides (charts, equations as images), render pages with `pdftoppm -png -r 150` and inspect them directly.
3. Group the material into **5–8 logical modules** (`01 - Module Name/01.1 - Lesson Name.md`).

### Step 3: Build Visuals First (`Assets/`)
1. **Excalidraw Diagrams (`Assets/*.excalidraw.md`):**
   - Use `excalidraw-plugin: parsed` format with `## Text Elements` and `%%` → `## Drawing` → ```` ```json ```` (Excalidraw v2).
   - Use consistent color roles: Blue (`#e7f5ff`/`#1971c2`) for process, Green (`#ebfbee`/`#2f9e44`) for optimal/eval, Amber (`#fff9db`/`#f08c00`) for decision/surrogate, Red (`#fff5f5`/`#e03131`) for penalty/trap.
2. **Vector SVG Plots (`Assets/Plot-*.svg`):**
   - Generate crisp, self-contained SVGs via Python/`numpy` for landscapes, distributions, Pareto fronts, convergence curves, and surrogate uncertainty.
   - Include title, labeled axes, distinct line styles, and direct curve annotations.

### Step 4: Write Scenario-Driven, Concise Notes
Use this exact skeleton for every lesson note (or the 6-section Paper template in `../guideline.md` for research papers):

```markdown
---
tags:
  - <course-slug>
  - module-X
  - <topic-tag>
module: "Module X: <Name>"
lecture: "Lecture XX"
status: todo
---

# XX.Y — <Lesson Title>

> **Navigation:** [[Prev|← Previous]] | [[Syllabus|Syllabus]] | [[Journey|Study Journey]] | [[Next|Next →]]

> [!note] Slide & Reference Mapping
> - **Slides (local, gitignored):** [Open <File>.pdf](../Not_Include/Slides/<URL-encoded>.pdf) *(N pp.)*
> - **Prerequisites:** [[...]]

---

## 🎯 Learning Objectives & Study Checklist
- [ ] Objective 1
- [ ] Objective 2

## 1. <Section Title> *(Slides A–B)*

> [!example] Real-World Scenario: <Hook Title>
> <2–3 sentence everyday scenario assuming zero prior knowledge.>
> **Question:** <The natural tension/problem.>
> **Step-by-Step Solution:** <1, 2, 3...>

> [!intuition] What This Really Means
> <Plain-English mental model before any math.>

> [!definition] <Formal Name>
> <LaTeX math with every symbol translated back into intuition.>

![[Plot-Or-Diagram.svg|700]]

> [!analysis] Reading the Plot
> <2–3 sentences: axes, key pattern/trap, and takeaway.>

> [!tip] Fun Fact
> <1–2 sentence scientific, biological, or historical curiosity.>

## 💻 Hands-On Python: <Algorithm Name>
```python
# 15-35 line self-contained, verified runnable snippet
```

> [!summary] ⚡ Quick Review & Cheat Sheet
> - **Core Takeaways:** ...
> - **Key Formula / Rule:** ...
> - **Common Gotcha:** ...

## 🔗 Related Notes & Linkages
- [[...]]
```

**Pedagogical Rules:**
- Keep prose **concise and punchy**—no bloated walls of text.
- Include explicit **callbacks** to earlier notes (`Recall from [[01.1 ...]]`) and forward teasers.
- Verify every Python snippet executes cleanly with `python3`.

### Step 5: Build Master Hub Files & Run Verification Gate
1. Write **`Syllabus.md`**, **`Journey.md`** (with `- [ ]` checkboxes for every lesson & diagram + tag hierarchy), **`Agents.md`**, and **`README.md`** (badges, ASCII tree, notation table, Obsidian setup, `./sync.sh` guide, textbooks).
2. Run a verification script confirming:
   - **0** broken `[[wikilinks]]` or `![[...]]` embeds.
   - **100%** of `[Open ...](../Not_Include/...)` links resolve on disk.
   - `git status` confirms `Not_Include/` is ignored.
3. Report exact verified counts and clickable `file://` links to the user.
