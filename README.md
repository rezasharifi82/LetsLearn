# LetsLearn 🎓🧠

A portable **Agent Skill** and **Obsidian Course/Paper Design Guideline** for transforming raw lecture slides, textbooks, or research papers into intuitive, visual, deeply linked Obsidian vaults.

---

## 📦 Contents

- **[`guideline.md`](./guideline.md)** — Complete manual covering:
  - Scenario-first pedagogy (*Scenario → Question → Intuition → Math → Visual/Code*)
  - Typography, fonts, MathJax, and academic callout conventions
  - Topic & slide-number extraction from PDFs and research papers
  - Creating interactive Excalidraw diagrams & vector SVG plots
  - Obsidian linkages, tag hierarchies, `Journey.md`, `Syllabus.md`, and `README.md`
  - Keeping raw PDFs private in `Not_Include/` via `.gitignore`
- **[`obsidian-course-architect/SKILL.md`](./obsidian-course-architect/SKILL.md)** — Ready-to-use LLM Agent Skill compatible with **Claude Code**, **Antigravity**, **Gemini CLI**, and other Agent Skills–compatible tools.

---

## 🚀 How to Install the Skill

### Claude Code
```bash
# Personal (available across all projects)
ln -s "/home/mreza/Documents/Obsidian-Vault/My Documents/LetsLearn/obsidian-course-architect" ~/.claude/skills/obsidian-course-architect

# Or copy into a specific project
cp -r obsidian-course-architect /path/to/project/.claude/skills/
```

### Antigravity / Gemini CLI
```bash
ln -s "/home/mreza/Documents/Obsidian-Vault/My Documents/LetsLearn/obsidian-course-architect" ~/.gemini/antigravity/skills/obsidian-course-architect
```

Once installed, simply ask your AI assistant:
> *"Use `obsidian-course-architect` to build an Obsidian study vault from the slides in `Not_Include/Slides/`."*
