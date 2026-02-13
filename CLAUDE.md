# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is **Move 37**, a personal AI/ML knowledge base built as an [Obsidian](https://obsidian.md) vault. It is published via Obsidian Publish. There is no code to build, lint, or test — the content is entirely Markdown notes.

## Vault Structure

- **Engineering/** — Applied engineering disciplines
  - `AI Engineering (AIE)/` — Agentic AI, context engineering, MCP, memory/RAG, benchmarks & evals, frameworks, reasoning, alignment, prompts
  - `ML Engineering (MLE)/` — System design, RL-based fine-tuning
  - `Data Engineering (DE)/`, `Software Engineering (SWE)/` — Smaller sections
- **Artificial Intelligence/** — Foundational ML theory and research
  - `Machine Learning/` — Architectures (transformers, nested learning), algorithms, deep learning, in-context learning, theory
  - `Papers/` — Organized by AI and ML subfields
  - `Breakdowns/` — Simplified explanations
- **Abstract/** — High-level concepts (Bitter Lesson, Jevons Paradox, Sycophancy)
- **Resources/** — Learning resources, conference talks (NeurIPS 2025), trainings, podcasts, notebooks
- **Off Topic/** — Miscellaneous non-AI content
- **_Inbox/** — Staging area for unsorted notes and links

## Obsidian Conventions

- **Internal links** use Obsidian wiki-link syntax: `[[Path/To/Note|display text]]`
- **Attachments** go in `_attachments/` subfolders alongside related notes (configured in `.obsidian/app.json`)
- **Frontmatter** uses YAML — published notes include `publish: "true"`
- **Theme**: Things
- **Community plugins**: editing-toolbar
- New files are created in the current folder (not vault root)

## When Editing Content

- Preserve existing wiki-links (`[[...]]`) — do not convert them to standard Markdown links
- Place images and PDFs in the nearest `_attachments/` subfolder
- Use Obsidian image embed syntax: `![[filename.png]]`
- New unsorted notes go in `_Inbox/`
- Match the existing note style: headers, bullet points, external links as standard Markdown `[text](url)`
