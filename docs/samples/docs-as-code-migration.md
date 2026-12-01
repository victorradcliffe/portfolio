---
title: Moving documentation to GitHub
kicker: Case study · Enterprise software
summary: How I led a documentation team's move from a CRM-based publishing system to docs-as-code on GitHub, with a Python script doing the heavy lifting.
tags: [Docs-as-code, Python, Git, Markdown]
template: sample.html
hide:
  - navigation
---

!!! info "At a glance"
    - **Where:** A global retail and banking technology company
    - **My role:** Technical writer; led the publishing-platform move
    - **Scope:** Hundreds of knowledge base articles, support guides, UX copy, and release documents
    - **Result:** Documentation moved from Salesforce to GitHub through a scripted HTML-to-Markdown conversion, with minimal manual effort

## The goal

Our documentation was published from Salesforce. Moving it to GitHub meant every article would become a Markdown file under version control, with a history of every change.

## What I did

### 1. Led the move to a docs-as-code workflow

I led the transition from Salesforce to GitHub as our documentation publishing platform, while partnering with software developers and QA teams to document processes and communicate product changes accurately.

### 2. Scripted the conversion

Converting hundreds of articles by hand wasn't realistic, so I wrote a Python script to convert the exported HTML to Markdown in bulk. The script did the repetitive work, and I reviewed the output and fixed edge cases by hand.

Here's a simplified example of the approach. It's written for this portfolio and is not the original code:

```python
"""Convert a folder of exported HTML articles to Markdown files."""
from pathlib import Path

from markdownify import markdownify as to_markdown  # pip install markdownify

SOURCE = Path("export/html")
TARGET = Path("docs")

for html_file in sorted(SOURCE.glob("*.html")):
    html = html_file.read_text(encoding="utf-8")
    markdown = to_markdown(html, heading_style="ATX", bullets="-")
    out_file = TARGET / f"{html_file.stem}.md"
    out_file.parent.mkdir(parents=True, exist_ok=True)
    out_file.write_text(markdown.strip() + "\n", encoding="utf-8")
    print(f"Converted {html_file.name} -> {out_file}")
```

### 3. Published from the repository

After conversion, the documentation was published from GitHub, with every change tracked in version control.

## Results

- Hundreds of articles moved with minimal manual effort.
- Documentation under version control, with a full history of every change.

## Why it matters

This site is built the same way: Markdown files in a Git repository, published automatically by a build pipeline every time a change is merged.
