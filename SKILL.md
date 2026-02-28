---
name: spiral-book
description: Create professional spiral-bound books with color-coded sections, thumb index tabs, and print-ready PDF output. Scaffolds a complete book project from Markdown chapters through Typst typesetting to imposed print-ready PDFs. Use when the user wants to create a book, guide, manual, reference, handbook, or any multi-chapter document with professional layout.
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, AskUserQuestion, Agent
---

# Spiral Book Builder

Create professional spiral-bound books from Markdown source. The pipeline: **Markdown chapters -> Pandoc -> Typst -> PDF -> Print-ready imposed PDF**.

## When to Use This Skill

Use when the user wants to:
- Create a new book, guide, manual, handbook, or reference document
- Set up a book project with professional typesetting
- Add chapters or sections to an existing book project
- Build/compile book output (PDF, print-ready)
- Generate a cover image prompt for their book
- Review and QA a book's content

## System Requirements

These must be installed via Homebrew before building:
- `pandoc` — Markdown to Typst conversion
- `typst` — Typst compilation to PDF
- `fswatch` — (optional) file watching for live rebuild
- `pypdf` — (optional, Python) PDF imposition for print

Check with `which pandoc typst` before building. Install missing tools: `brew install pandoc typst`.

## Phase 1: Gather Book Information

Ask the user (use AskUserQuestion) for:

1. **Book title** — used in headers, document metadata, output filename
2. **Author/group name** — document metadata
3. **Topic and purpose** — what the book is about, who it's for
4. **Sections** — the major thematic groupings (2-6 recommended). Each section gets a color. Example: a cooking book might have "Basics" (gray), "Appetizers" (green), "Mains" (orange), "Desserts" (pink)
5. **Chapters** — list of chapters within each section. Each chapter = one Markdown file.
6. **Page size** — default 5.5" x 8.5" (half-letter, spiral-bound). Can also do letter (8.5x11) or A5.
7. **Binding style** — spiral-bound (default, 0.85" gutter) or perfect-bound (0.6" gutter)

If the user just has a topic and wants help planning chapters, help them brainstorm a table of contents before scaffolding.

## Phase 2: Scaffold the Project

Create the following directory structure in the user's chosen location:

```
<book-name>/
├── .gitignore
├── guide/
│   ├── build.sh              # Build automation
│   ├── impose.py             # Print imposition (optional)
│   ├── main.typ              # Master Typst assembly file
│   ├── cover-prompt.txt      # AI cover generation prompt
│   ├── template/
│   │   ├── layout.typ        # Page layout, margins, headers, footers, thumb index
│   │   └── theme.typ         # Colors, fonts, section registry
│   ├── 01-chapter-name.md    # Chapter files (Markdown)
│   ├── 02-chapter-name.md
│   └── ...
```

### 2a: Generate `template/theme.typ`

This defines the book's visual identity. Adapt from the reference template below.

**Section colors** — pick a palette appropriate to the book's topic. Use 2-6 colors. Each section group gets one color. Provide both a primary and light variant for each.

**Fonts** — defaults are Georgia (body), Helvetica Neue (headings), Menlo (mono). Change to match the book's tone. For technical manuals, consider: Source Serif Pro, Inter, JetBrains Mono. For creative works: Palatino, Futura, etc.

**Section registry** — maps each chapter filename stem to `(tab: "SHORT_LABEL", color: <color>, order: N)`. Tab labels should be max 8 characters (they render rotated 90deg in a thin thumb tab).

Reference template:

```typst
// <Book Title> — Theme

// === Section Colors ===
#let color-gray   = rgb("#5C6370")
#let color-blue   = rgb("#2B7A9B")
// ... add colors per section group

// Light variants for backgrounds
#let color-gray-light   = rgb("#E8EAED")
#let color-blue-light   = rgb("#DCEEF5")
// ... matching light variants

// === Fonts ===
#let font-body     = "Georgia"
#let font-heading  = "Helvetica Neue"
#let font-mono     = "Menlo"

// === Sizing ===
#let body-size    = 9.5pt
#let small-size   = 8pt
#let tiny-size    = 7pt
#let h1-size      = 18pt
#let h2-size      = 14pt
#let h3-size      = 11pt
#let h4-size      = 10pt

// === Section Registry ===
// Maps chapter filename stems to (tab label, color, order)
#let sections = (
  "01-intro":  (tab: "INTRO",  color: color-gray, order: 1),
  "02-basics": (tab: "BASICS", color: color-blue,  order: 2),
  // ... one entry per chapter
)

#let total-tabs = <number of chapters>
```

### 2b: Generate `template/layout.typ`

This controls page geometry, headers/footers, thumb index tabs, and typography rules. It is largely book-agnostic — adapt the title and page dimensions.

Use this reference implementation verbatim, changing only the title default, page dimensions, and gutter:

```typst
// <Book Title> — Layout
// Page setup, margins, tab indicators, headers/footers

#import "theme.typ": *

// Pandoc compatibility
#let horizontalrule = line(length: 100%, stroke: 0.5pt + luma(200))

// === Page Dimensions ===
#let page-width   = 5.5in
#let page-height  = 8.5in
#let gutter       = 0.85in   // binding side
#let margin-top   = 0.65in
#let margin-bottom = 0.6in

// Thumb index dimensions
#let thumb-width  = 0.35in
#let thumb-gap    = 0.08in
#let margin-outer = 0.5in + thumb-width + thumb-gap
#let thumb-tick   = 1pt

// === State ===
#let current-section = state("current-section", none)
#let current-section-title = state("current-section-title", none)

#let get-section-color(sec-order) = {
  let c = color-gray
  for (key, sec) in sections {
    if sec.order == sec-order { c = sec.color }
  }
  c
}

// === Thumb Index ===
#let draw-thumb-index(active-order, page-side) = {
  let pad = 0.125in
  let avail-height = page-height - margin-top - margin-bottom - 2 * pad
  let slot-height = avail-height / total-tabs
  let start-y = pad

  for (key, sec) in sections {
    let y-offset = (sec.order - 1) * slot-height
    let is-active = sec.order == active-order

    if is-active {
      place(
        top + if page-side == "right" { right } else { left },
        dx: 0pt,
        dy: start-y + y-offset,
        rect(
          width: thumb-width,
          height: slot-height,
          fill: sec.color,
          {
            set text(size: 5.5pt, weight: "bold", fill: white, font: font-heading)
            align(center + horizon,
              rotate(-90deg, reflow: true,
                text(sec.tab)
              )
            )
          }
        )
      )
    } else {
      place(
        top + if page-side == "right" { right } else { left },
        dx: 0pt,
        dy: start-y + y-offset + slot-height / 2 - 0.5pt,
        rect(
          width: thumb-width * 0.4,
          height: thumb-tick,
          fill: sec.color.lighten(40%),
        )
      )
    }
  }
}

// === Section Break ===
#let section-start(key) = {
  let sec = sections.at(key)
  current-section.update(sec.order)
  current-section-title.update(sec.tab)
}

// === Main Document Template ===
#let guide(
  title: "<Book Title>",
  body
) = {
  set document(title: title, author: "<Author>")

  set page(
    width: page-width,
    height: page-height,
    margin: (
      top: margin-top,
      bottom: margin-bottom,
      inside: gutter,
      outside: margin-outer,
    ),

    header: context {
      let sec-order = current-section.get()
      let sec-title = current-section-title.get()
      if sec-order != none {
        let sec-color = get-section-color(sec-order)
        set text(size: small-size, font: font-heading)
        grid(
          columns: (1fr, auto),
          align: (left, right),
          text(fill: sec-color, weight: "bold", sec-title),
          text(fill: sec-color.lighten(30%), title),
        )
        v(-2pt)
        line(length: 100%, stroke: 0.75pt + sec-color)
      }
    },

    footer: context {
      let sec-order = current-section.get()
      let sec-color = if sec-order != none { get-section-color(sec-order) } else { color-gray }
      line(length: 100%, stroke: 0.5pt + sec-color.lighten(50%))
      v(2pt)
      set text(size: small-size, font: font-heading)
      let page-num = counter(page).display("1")
      if calc.odd(counter(page).get().first()) {
        align(right, text(fill: sec-color, page-num))
      } else {
        align(left, text(fill: sec-color, page-num))
      }
    },

    background: context {
      let sec-order = current-section.get()
      if sec-order != none {
        let pg = counter(page).get().first()
        let side = if calc.odd(pg) { "right" } else { "left" }
        draw-thumb-index(sec-order, side)
      }
    },
  )

  // Typography
  set text(size: body-size, font: font-body, lang: "en")

  show heading.where(level: 1): it => context {
    let sec-order = current-section.get()
    let c = get-section-color(sec-order)
    pagebreak(weak: true)
    v(0.3in)
    block(text(size: h1-size, weight: "bold", font: font-heading, fill: c, it.body))
    v(0.15in)
    line(length: 100%, stroke: 1.5pt + c)
    v(0.15in)
  }

  show heading.where(level: 2): it => context {
    let sec-order = current-section.get()
    let c = get-section-color(sec-order)
    v(0.15in)
    block(text(size: h2-size, weight: "bold", font: font-heading, fill: c, it.body))
    v(0.08in)
  }

  show heading.where(level: 3): it => {
    v(0.1in)
    block(text(size: h3-size, weight: "bold", font: font-heading, it.body))
    v(0.05in)
  }

  show heading.where(level: 4): it => {
    v(0.08in)
    block(text(size: h4-size, weight: "bold", font: font-heading, style: "italic", it.body))
    v(0.03in)
  }

  // Tables
  set table(
    stroke: 0.5pt + luma(180),
    inset: (x: 6pt, y: 5pt),
    align: left + top,
    fill: (_, y) => if y == 0 { luma(230) },
  )
  show table: set text(size: small-size, hyphenate: true)
  show table.cell.where(y: 0): set text(weight: "bold")

  // Code blocks
  show raw.where(block: true): it => {
    set text(size: tiny-size, font: font-mono)
    block(width: 100%, fill: luma(245), inset: 8pt, radius: 3pt, it)
  }
  show raw.where(block: false): it => {
    set text(size: small-size, font: font-mono)
    box(fill: luma(240), inset: (x: 3pt, y: 1pt), radius: 2pt, it)
  }

  show strong: set text(weight: "bold")
  set par(leading: 0.6em, justify: true)
  set block(spacing: 0.7em)
  set list(indent: 0.3in, body-indent: 0.15in)
  set enum(indent: 0.3in, body-indent: 0.15in)

  body
}
```

### 2c: Generate `main.typ`

The master assembly file. It includes the cover, table of contents, and all chapters in order.

```typst
// <Book Title>
// Main assembly file

#import "template/layout.typ": *
#import "template/theme.typ": *

#show: guide.with(title: "<Book Title>")

// === Cover Page ===
#page(header: none, footer: none, background: none, margin: 0pt)[
  #image("cover.png", width: 100%, height: 100%, fit: "cover")
]

// === Table of Contents ===
#page(header: none, footer: none, background: none, margin: (top: margin-top, bottom: margin-bottom, inside: gutter, outside: margin-outer))[
  #text(size: h1-size, weight: "bold", font: font-heading, fill: color-gray)[Contents]
  #v(0.1in)
  #line(length: 100%, stroke: 1.5pt + color-gray)
  #v(0.15in)
  #set text(size: 8pt)
  #set par(leading: 0.45em)
  #outline(title: none, indent: 0.15in, depth: 1)
]

// === Chapters ===
// Grouped by section color for readability

// --- Section Name (Color) ---
#section-start("01-chapter-stem")
#include "01-chapter-stem.md.typ"

// ... repeat for each chapter
```

If no cover image exists yet, comment out the cover page block so the book builds without it.

### 2d: Generate `build.sh`

The build script handles the full pipeline. Adapt this reference, changing only the OUTPUT name and SECTIONS array:

```bash
#!/usr/bin/env bash
# <Book Title> — Build Script
# Converts Markdown sections to Typst, then compiles to PDF
#
# Usage:
#   ./build.sh          # Build the full PDF
#   ./build.sh clean    # Remove generated files
#   ./build.sh watch    # Watch for changes and rebuild
#   ./build.sh impose   # Only rebuild the imposed print-ready PDF

set -euo pipefail
cd "$(dirname "$0")"

OUTPUT="<book-slug>.pdf"
PRINT_READY="<book-slug>-print-ready.pdf"
SECTIONS=(
  01-chapter-stem
  02-chapter-stem
  # ... all chapter stems
)

# --- Impose only ---
if [[ "${1:-}" == "impose" ]]; then
  if ! python3 -c "import pypdf" 2>/dev/null; then
    echo "ERROR: pypdf not found."
    echo "Install: python3 -m venv .venv && source .venv/bin/activate && pip install pypdf"
    exit 1
  fi
  python3 impose.py "$OUTPUT" "$PRINT_READY"
  exit 0
fi

# --- Clean ---
if [[ "${1:-}" == "clean" ]]; then
  echo "Cleaning generated .typ files and PDF..."
  for sec in "${SECTIONS[@]}"; do
    rm -f "${sec}.md.typ"
  done
  rm -f "$OUTPUT" "$PRINT_READY"
  echo "Done."
  exit 0
fi

# --- Check dependencies ---
if ! command -v pandoc &>/dev/null; then
  echo "ERROR: pandoc not found. Install with: brew install pandoc"
  exit 1
fi
if ! command -v typst &>/dev/null; then
  echo "ERROR: typst not found. Install with: brew install typst"
  exit 1
fi

# --- Convert Markdown to Typst ---
echo "Converting Markdown → Typst..."
for sec in "${SECTIONS[@]}"; do
  src="${sec}.md"
  dst="${sec}.md.typ"
  if [[ ! -f "$src" ]]; then
    echo "  SKIP: $src (not found)"
    echo "// Placeholder — ${sec}.md not yet written" > "$dst"
    continue
  fi
  echo "  $src → $dst"
  {
    echo '#import "template/layout.typ": horizontalrule'
    pandoc "$src" \
      --from markdown \
      --to typst \
      --wrap=none \
      | sed '/^<!-- tab:/d'
  } > "$dst"
done

# --- Compile PDF ---
echo ""
echo "Compiling PDF..."
typst compile main.typ "$OUTPUT"
echo ""
echo "Done! Output: $(pwd)/$OUTPUT"

# --- Impose for print ---
if python3 -c "import pypdf" 2>/dev/null; then
  echo ""
  echo "Imposing for print..."
  python3 impose.py "$OUTPUT" "$PRINT_READY"
else
  echo ""
  echo "Skipping imposition (pypdf not installed)."
  echo "To enable: python3 -m venv .venv && source .venv/bin/activate && pip install pypdf"
fi

# --- Watch mode ---
if [[ "${1:-}" == "watch" ]]; then
  echo ""
  echo "Watching for changes... (Ctrl+C to stop)"
  typst watch main.typ "$OUTPUT" &
  TYPST_PID=$!
  trap "kill $TYPST_PID 2>/dev/null; exit" INT TERM

  fswatch -o ./*.md 2>/dev/null | while read -r; do
    echo "Markdown changed, reconverting..."
    for sec in "${SECTIONS[@]}"; do
      src="${sec}.md"
      dst="${sec}.md.typ"
      if [[ -f "$src" ]]; then
        {
          echo '#import "template/layout.typ": horizontalrule'
          pandoc "$src" --from markdown --to typst --wrap=none \
            | sed '/^<!-- tab:/d'
        } > "$dst"
      fi
    done
  done
fi
```

Mark executable: `chmod +x build.sh`

### 2e: Generate `impose.py`

Use this imposition script verbatim — it's page-size agnostic as long as pages are half-letter (5.5x8.5). For other sizes, adjust the dimension constants.

```python
#!/usr/bin/env python3
"""Cut-and-stack imposition for half-letter booklet on letter paper.

Arranges pages 2-up on landscape letter (11"x8.5") for duplex printing
with short-edge flip. After printing, cut the stack in half and place
the left pile on top of the right pile.

Usage:
    python3 impose.py [input.pdf] [output.pdf]
"""

import sys
from pathlib import Path

try:
    from pypdf import PdfReader, PdfWriter, PageObject, Transformation
except ImportError:
    print("ERROR: pypdf not found.")
    print("Install: python3 -m venv .venv && source .venv/bin/activate && pip install pypdf")
    sys.exit(1)

HALF_W = 396.0   # 5.5"
PAGE_H = 612.0   # 8.5"
LETTER_W = 792.0 # 11"
LETTER_H = 612.0 # 8.5"


def make_blank():
    return PageObject.create_blank_page(width=HALF_W, height=PAGE_H)


def impose(input_path: str, output_path: str):
    reader = PdfReader(input_path)
    num_pages = len(reader.pages)
    padded = num_pages + (-num_pages % 4)
    pages = list(reader.pages) + [make_blank() for _ in range(padded - num_pages)]
    half = padded // 2
    sheets = padded // 4

    print(f"Source: {num_pages} pages, padded to {padded}")
    print(f"Sheets: {sheets} (duplex) = {sheets * 2} output pages")

    writer = PdfWriter()

    for k in range(sheets):
        front_left  = 2 * k
        front_right = 2 * k + half
        back_left   = 2 * k + half + 1
        back_right  = 2 * k + 1

        front = PageObject.create_blank_page(width=LETTER_W, height=LETTER_H)
        front.merge_transformed_page(pages[front_left], Transformation().translate(tx=0, ty=0))
        front.merge_transformed_page(pages[front_right], Transformation().translate(tx=HALF_W, ty=0))
        writer.add_page(front)

        back = PageObject.create_blank_page(width=LETTER_W, height=LETTER_H)
        back.merge_transformed_page(pages[back_left], Transformation().translate(tx=0, ty=0))
        back.merge_transformed_page(pages[back_right], Transformation().translate(tx=HALF_W, ty=0))
        writer.add_page(back)

    writer.write(output_path)
    print(f"Output: {output_path}")


if __name__ == "__main__":
    input_pdf = sys.argv[1] if len(sys.argv) > 1 else "book.pdf"
    output_pdf = sys.argv[2] if len(sys.argv) > 2 else "book-print-ready.pdf"
    if not Path(input_pdf).exists():
        print(f"ERROR: {input_pdf} not found. Run ./build.sh first.")
        sys.exit(1)
    impose(input_pdf, output_pdf)
```

### 2f: Generate `.gitignore`

```
# Generated Typst files (built from .md by pandoc)
guide/*.md.typ

# Build output
guide/*.pdf

# Python venv
.venv/

# macOS
.DS_Store
```

### 2g: Generate starter chapter files

Each chapter is a Markdown file with a metadata comment on line 1:

```markdown
<!-- tab: CHAPTER_TAB | color: colorname | mode: Section/Group -->

# Chapter Title

Chapter content goes here. Write in standard Markdown.

## Section Heading

Regular paragraphs, **bold**, *italic*, `code`, etc.

### Subsection

- Bullet lists
- Work normally

| Column 1 | Column 2 |
|-----------|----------|
| Tables    | too      |
```

The `<!-- tab: ... -->` metadata comment is stripped during build (by `sed`). It serves as a human-readable marker for which section group the chapter belongs to.

Create each chapter file with the metadata comment and a `# Title` heading. Add a brief placeholder paragraph if the user hasn't provided content yet.

## Phase 3: Write Chapter Content

When the user asks to write or draft chapter content:

1. **Understand the source material** — ask what references, notes, or knowledge should inform the chapter
2. **Draft in Markdown** — write clean, well-structured Markdown with appropriate heading levels (H1 = chapter title, H2 = major sections, H3 = subsections, H4 = sub-subsections)
3. **Follow the book's voice** — maintain consistent tone across chapters
4. **Use standard Markdown features** — the pipeline handles: paragraphs, headings (H1-H4), bold, italic, code (inline and block), bullet lists, numbered lists, tables, horizontal rules (`---`)
5. **Cross-reference other chapters** by name (not by link) — "see the chapter on Character Creation" rather than hyperlinks

## Phase 4: Generate Cover Art Prompt

When the user wants a cover, help them craft a detailed image generation prompt:

1. **Ask about the visual concept** — what should the cover depict?
2. **Write a multi-layer composition** — describe foreground, midground, background
3. **Specify style** — painterly, photorealistic, minimalist, etc.
4. **Include aspect ratio** — 2:3 for portrait book covers
5. **End with "No text or titles in the image"** — text is added by Typst
6. **Save to `guide/cover-prompt.txt`**

Include generation instructions at the bottom of the prompt file:
```
---
To generate:
  cd ~/Projects/hello-nanobanano
  gemini-image generate "$(cat <path>/cover-prompt.txt | head -n -5)" -o <path>/cover.png --aspect 2:3
```

## Phase 5: Build the Book

Run the build:
```bash
cd <project>/guide && ./build.sh
```

If dependencies are missing, install them:
```bash
brew install pandoc typst    # required
brew install fswatch          # optional, for watch mode
```

For print imposition (optional):
```bash
cd <project>/guide
python3 -m venv .venv
source .venv/bin/activate
pip install pypdf
./build.sh impose
```

## Phase 6: Review and QA

After the book is built, help the user review:

1. **Terminology consistency** — search for stale or inconsistent terms across chapters
2. **Cross-reference accuracy** — verify chapter names match when referenced
3. **Rules/facts accuracy** — if the book references technical material, cross-check values
4. **Quick reference completeness** — if there's a reference chapter, verify it covers all material
5. **Document fixes** in a `REVIEW-FIXES.md` file with fix IDs (FIX-01, FIX-02, etc.)

## Tips

- **Start small**: scaffold with 3-5 chapters, add more as content develops
- **Use watch mode** (`./build.sh watch`) while writing for instant PDF preview
- **Thumb tabs work best** with 8-25 chapters. Fewer than 8 makes tabs too tall; more than 25 makes them too thin to read
- **Color palette**: use 2-6 section colors. More than 6 becomes visually noisy
- **Font availability**: stick to system fonts (Georgia, Helvetica Neue, Times New Roman, Arial) unless the user has specific fonts installed. Check with `typst fonts | grep "<font name>"`
- **Chapter naming**: use `NN-slug.md` format (01-intro.md, 02-basics.md) for sort order
- **The metadata comment** (`<!-- tab: ... -->`) is for human readability only — the build pipeline strips it. The actual section mapping lives in `theme.typ`
