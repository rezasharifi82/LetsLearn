# 📚 Obsidian Course & Paper Note-Taking Guideline (`LetsLearn`)

A complete, end-to-end engineering and pedagogical manual for turning **any university course (PDF slides, textbooks, lecture notes)** or **research paper** into an intuitive, visually rich, deeply linked **Obsidian** knowledge vault.

---

## 1. Core Philosophy: The 5-Step Learning Arc

Never start a note with a dry definition, a wall of text, or a naked equation. Assume the reader knows **nothing** about the current topic and guide them through this exact 5-step arc for every major concept:

1. **Scenario (Hook):** Anchor the problem in an everyday, physical, or relatable situation.
   - *Example:* *"Imagine you want to travel from NYC to Toronto. Walking on two legs isn't fast enough—so you need a vehicle (a car). Once you have a car, you need a way to steer it—so you invent a steering wheel."*
2. **Question (Tension):** Ask the exact question or paradox that makes the upcoming concept *necessary*.
3. **Intuition (Plain-English Mental Model):** Explain *what the idea really is* without symbols.
4. **Formalism (Math / Algorithm):** Introduce the equation or pseudo-code, and immediately translate **every symbol** back into the intuition.
5. **Visual, Code & Fact Anchor:** Pair the formalism with a plot/diagram + `[!analysis]`, a short runnable Python snippet (if algorithmic), and a memorable `> [!tip] Fun Fact`.

### Bad vs. Good Note Writing (Concrete Comparison)

> [!warning] ❌ Bad (Dry Textbook Dump)
> **PSO:** Particles update velocity via $v_i(t+1) = w v_i(t) + c_1 r_1 (p_{\text{best}} - x_i) + c_2 r_2 (g_{\text{best}} - x_i)$. Here $w$ is inertia, $c_1$ is cognitive, $c_2$ is social.

> [!example] ✅ Good (Scenario → Question → Intuition → Math)
> **Scenario:** Imagine 50 hikers blindfolded in a foggy mountain range searching for the lowest valley, each carrying a walkie-talkie.
> **Question:** How should each hiker decide their next step using only their own memory and radio updates?
> **Intuition:** Every step blends three instincts: *(1) keep moving in your current direction (momentum)*, *(2) drift back toward the best spot you personally found (nostalgia)*, and *(3) drift toward the best spot anyone in the group found (social pull)*.
> **Formalism:**
> $$v_i(t+1) = \underbrace{w\,v_i(t)}_{\text{Momentum}} + \underbrace{c_1 r_1 (p_{\text{best},i} - x_i(t))}_{\text{Personal Memory}} + \underbrace{c_2 r_2 (g_{\text{best}} - x_i(t))}_{\text{Swarm Pull}}$$

---

## 2. Vault Architecture & File Hygiene

Every course or paper-reading vault must use this predictable, Git-friendly skeleton:

```text
Course-Or-Paper-Vault/
├── README.md                    # Entry point, ASCII roadmap, notation table, & setup
├── Syllabus.md                  # Master curriculum index, textbooks, & slide/paper map
├── Journey.md                   # Interactive - [ ] checklist, milestones, & tag hierarchy
├── Agents.md                    # System prompt / rules for AI study collaborators
├── sync.sh                      # Safe git pull --rebase + commit + push script
├── .gitignore                   # MUST ignore Not_Include/, .obsidian/, .trash/
├── Not_Include/                 # Local-only copyrighted PDFs, slides, & raw papers
│   └── Slides/                  # e.g., Lecture_01.pdf ... Lecture_20.pdf
├── Assets/                      # All .excalidraw.md diagrams & Plot-*.svg / .png visuals
├── 01 - Module Name/
│   ├── 01.1 - Topic Name.md
│   └── 01.2 - Topic Name.md
└── 02 - Module Name/
    └── ...
```

### Privacy & Local PDF Linking (`Not_Include/`)
1. **Always** create `.gitignore` **first** with:
   ```gitignore
   .DS_Store
   Thumbs.db
   *.swp
   *~
   .obsidian/
   .trash/
   Not_Include/
   ```
2. Never stage, commit, or push anything inside `Not_Include/`.
3. Link to local PDFs inside notes using **URL-encoded relative markdown links** so clicking them in Obsidian opens the exact PDF locally:
   ```markdown
   [Open Lecture_07.pdf](../Not_Include/Slides/Lecture%2007.pdf)
   ```

---

## 3. Typography, Fonts & Obsidian Visual Styling

### Recommended Font Stack (Obsidian → Appearance → Font)
- **Interface & Body Text:** `Inter`, `Segoe UI`, or `SF Pro Text` (16px–17px, line-height `1.6`).
- **Headings:** `Inter` (SemiBold/Bold) or `Space Grotesk` with clear `H1 > H2 > H3` contrast.
- **Code & Monospace:** `JetBrains Mono` or `Fira Code` (enable font ligatures for `->`, `<=`, `>=`, `!=`).
- **Math:** Native **MathJax** (`$...$` inline, `$$...$$` display). Never put equations inside triple-backtick code blocks.

### Standardized Academic Callouts & Custom CSS
Use consistent callout types so any note can be scanned in 5 seconds:

| Callout | Color / Role | When to Use |
| :--- | :--- | :--- |
| `> [!example]` | Emerald | Opening real-world scenario, worked trace, or numerical example |
| `> [!intuition]` | Amber | Plain-English mental model *before* the math |
| `> [!definition]` | Blue | Formal mathematical definitions & symbol tables |
| `> [!theorem]` / `[!lemma]` | Purple / Teal | Theoretical guarantees, bounds, and proofs (`[!proof]`) |
| `> [!algorithm]` | Indigo | Step-by-step pseudo-code or operator mechanics |
| `> [!tip] Fun Fact` | Cyan | Memorable biological, historical, or scientific curiosities |
| `> [!analysis]` | Slate | Mandatory 2–3 sentence interpretation right under every plot/diagram |
| `> [!summary] ⚡ Quick Review` | Vibrant | End-of-note cheat sheet (takeaways + formula table + exam gotcha) |

Optional CSS snippet (`.obsidian/snippets/academic-callouts.css`) to style `[!definition]`, `[!theorem]`, `[!intuition]`, and `[!proof]` (adding an automatic `■` end-of-proof marker):
```css
.callout[data-callout="definition"] { --callout-color: 59, 130, 246; }
.callout[data-callout="theorem"]    { --callout-color: 147, 51, 234; }
.callout[data-callout="intuition"]  { --callout-color: 245, 158, 11; }
.callout[data-callout="analysis"]   { --callout-color: 100, 116, 139; }
.callout[data-callout="proof"] {
  --callout-color: 100, 116, 139;
  border-left: 3px dashed rgb(var(--callout-color));
}
.callout[data-callout="proof"] .callout-content::after {
  content: " ■";
  float: right;
  font-weight: bold;
}
```

---

## 4. Extracting Topics & Content from PDFs and Papers

### A. Course Slides Extraction Workflow
1. **Dump Slide Text with Exact Page Numbers:**
   ```python
   import glob, os, pypdf
   for path in sorted(glob.glob("Not_Include/Slides/*.pdf")):
       reader = pypdf.PdfReader(path)
       out = [f"# {os.path.basename(path)} ({len(reader.pages)} pages)"]
       for i, page in enumerate(reader.pages):
           out.append(f"\n--- Slide {i+1} ---\n" + (page.extract_text() or "").strip())
       # Save to scratch/slides_full/<name>.txt
   ```
2. **Inspect Visual-Only Slides:** If a slide has equations rendered as images or complex charts, render that page to PNG (`pdftoppm -png -f 12 -l 12 -r 150 slide.pdf page12`) and inspect it visually before writing.
3. **Group into 5–8 Logical Modules:** Pair short overview decks with foundations; dedicate one note per major lecture (`XX.Y - Topic Title.md`).
4. **Per-Section Slide Ranges:** Tag **every** `##` section heading with its exact slide numbers:
   ```markdown
   ## 2. Pareto Dominance & Fronts *(Slides 9–15)*
   ```

### B. Research Paper Note Template (`Paper.md`)
When summarizing a single research paper instead of a course, use this exact 6-section structure:
1. **Frontmatter & Citation:** Authors, venue, year, DOI/arXiv, `[Open Paper PDF](../Not_Include/Papers/paper.pdf)`.
2. **1-Minute Pitch (`[!example]` Scenario + Gap):** What problem in prior work motivated this paper?
3. **Core Method & Architecture:** Plain-English intuition $\to$ formal equations $\to$ Excalidraw block diagram.
4. **Experimental Setup & Plot Analysis:** Datasets, baselines, key tables, and `[!analysis]` of the main result plots.
5. **Strengths, Limitations & Open Questions:** Honest critique (compute cost, assumptions, failure cases).
6. **Quick Review & Vault Linkages:** `[!summary]` + `[[wikilinks]]` to related methods/courses.

---

## 5. Plots, Excalidraw Diagrams & Visual Rules (`Assets/`)

Never leave an abstract concept unillustrated. Use two complementary visual formats in `Assets/`:

### 1. Interactive Excalidraw Diagrams (`*.excalidraw.md`)
- **Use for:** System loops, pipelines, vector decompositions, crossover/mutation step-by-step traces, and neural architectures.
- **Format:** `excalidraw-plugin: parsed` with `## Text Elements` and valid `%%` → `## Drawing` → ```` ```json ```` (Excalidraw v2 schema).
- **Color Palette Convention:**
  - Process / Input: `#e7f5ff` fill, `#1971c2` stroke (Blue)
  - Evaluation / Optimal / Target: `#ebfbee` fill, `#2f9e44` stroke (Green)
  - Decision / Warning / Surrogate: `#fff9db` fill, `#f08c00` stroke (Amber)
  - Penalty / Dominated / Expensive: `#fff5f5` fill, `#e03131` stroke (Red)
- **Embed Syntax:** `![[Diagram-Name.excalidraw|800]]`

### 2. Vector Mathematical Plots (`Plot-*.svg`)
- **Use for:** Objective landscapes (unimodal vs. multimodal), probability densities, selection pressure curves, Pareto fronts & hypervolume, convergence curves, and surrogate uncertainty bands.
- **Design Rules:** White card background (`#ffffff`), `#dee2e6` border, clear title, labeled X/Y axes, distinct line styles (`solid` vs. `stroke-dasharray`), and direct text labels near curves.
- **Embed Syntax:** `![[Plot-Name.svg|700]]`

### 3. Mandatory Plot Analysis (`> [!analysis]`)
Immediately below **every** embedded diagram or plot, write a 2–3 sentence `> [!analysis]` callout answering:
1. **What the axes/boxes represent**
2. **What visual pattern or trade-off is visible**
3. **What actionable takeaway the learner should remember**

---

## 6. Linkages, Tag Hierarchy & Master Hub Files

### YAML Frontmatter & Tag Hierarchy
Every note must carry structured tags so Obsidian's **Search** and **Graph View** work effortlessly:
- **Root tag:** `#<course-slug>` (e.g., `#ecsi`, `#info-theory`, `#ml-papers`)
- **Module tag:** `#module-1` … `#module-N`
- **Concept tags:** 2–5 lowercase kebab-case tags (e.g., `#pareto`, `#nsga-ii`, `#pso`)
- **Progress field:** `status: todo` $\to$ `status: in-progress` $\to$ `status: complete`

### Master Hub Files
1. **`Syllabus.md`:** Complete module-by-module index with 1-line summaries, slide mappings, and textbook links.
2. **`Journey.md`:** Step-by-step `- [ ]` todo list organized by phase, an Excalidraw/visuals checklist, and the vault's tag hierarchy.
3. **`README.md`:** Badges, 3-step study loop, ASCII directory tree, mathematical notation table, Obsidian callout/visual guide, `./sync.sh` instructions, and references.
4. **`Agents.md`:** Operating rules for AI assistants collaborating on the vault.

---

## 7. Quality & Verification Gate

Before finishing any vault build, run a single automated check verifying:
1. **0** broken `[[wikilinks]]` and **0** broken `![[...]]` embeds.
2. **100%** of `[Open PDF](../Not_Include/...)` links resolve to real files on disk.
3. All runnable Python snippets execute with exit code `0`.
4. `git status` confirms `Not_Include/` is **completely ignored** by `.gitignore`.
