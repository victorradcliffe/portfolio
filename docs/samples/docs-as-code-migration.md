# Case study: Moving documentation to GitHub

!!! info "At a glance"
    - **Where:** NCR, documentation for retail and financial software
    - **My role:** Technical writer; led the publishing-platform move
    - **Scope:** Hundreds of knowledge base articles, support guides, and release documents
    - **Result:** Documentation moved from Salesforce to GitHub through a scripted HTML-to-Markdown conversion, with little manual cleanup

## The situation

Our documentation was published from Salesforce as HTML. Changes were hard to track, review happened outside the content, and there was no version history writers could rely on. **[CHECK: adjust to match what actually drove the move.]**

## What I did

### 1. Chose a docs-as-code workflow

Moving to GitHub meant every article became a Markdown file under version control. Writers could propose changes in a pull request, developers and QA could review them in the same place, and every change had a history.

### 2. Scripted the conversion

Converting hundreds of articles by hand wasn't realistic, so I wrote a Python script to convert the exported HTML to Markdown in bulk. The script handled the repetitive work, and I reviewed the output and fixed the edge cases by hand.

Here's a simplified example of the approach. It's written for this portfolio and is not NCR's code:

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

**[CHECK: if your real script did more, for example fixing image paths, rewriting internal links, or adding front matter, describe it here in a sentence or two.]**

### 3. Reviewed and published

After conversion, I spot-checked the articles for formatting problems, fixed broken links and images, and published from the repository. **[CHECK: describe how review and publishing worked after the move.]**

## Results

- Hundreds of articles moved with minimal manual effort.
- Documentation changes reviewed through pull requests, with full version history.
- Writers, developers, and QA working in the same workflow when documenting product changes.

## What I learned

**[CHECK: two or three sentences in your own words.]**
