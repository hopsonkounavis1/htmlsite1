# Test Webpage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a static webpage that visibly confirms the repository setup with the text `Test`.

**Architecture:** Use one standalone HTML5 document at the repository root. The page has no runtime dependencies, scripts, styles, or build process.

**Tech Stack:** HTML5; Python 3 standard library for markup verification

---

**File structure:**
- Create `index.html`: the complete static test webpage.
- No existing source files require modification.

### Task 1: Create the static test webpage

**Files:**
- Create: `index.html`

- [ ] **Step 1: Verify that the webpage does not already exist**

Run:

```bash
test ! -e index.html
```

Expected: exit code 0, confirming that creating the file will not overwrite existing work.

- [ ] **Step 2: Write the minimal implementation**

Create `index.html` with exactly:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Test</title>
  </head>
  <body>
    <h1>Test</h1>
  </body>
</html>
```

- [ ] **Step 3: Verify the document title and visible heading**

Run:

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path

class PageParser(HTMLParser):
    def __init__(self):
        super().__init__()
        self.target = None
        self.title = ""
        self.heading = ""

    def handle_starttag(self, tag, attrs):
        if tag in ("title", "h1"):
            self.target = tag

    def handle_endtag(self, tag):
        if tag == self.target:
            self.target = None

    def handle_data(self, data):
        if self.target == "title":
            self.title += data
        elif self.target == "h1":
            self.heading += data

parser = PageParser()
parser.feed(Path("index.html").read_text())
assert parser.title == "Test", parser.title
assert parser.heading == "Test", parser.heading
print("PASS: title and h1 both display Test")
PY
```

Expected: `PASS: title and h1 both display Test` and exit code 0.

- [ ] **Step 4: Verify the page in a browser**

Open `index.html` in a browser.

Expected: the page displays one visible heading, `Test`, and the browser tab title is `Test`.

- [ ] **Step 5: Commit the webpage and implementation plan**

Run:

```bash
git add index.html docs/superpowers/plans/2026-12-11-test-webpage.md
git commit -m "Add test webpage"
```

Expected: Git creates a commit containing `index.html` and this implementation plan. `git status --short` subsequently produces no output.
