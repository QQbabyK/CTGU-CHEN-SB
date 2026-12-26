---
name: ctgu-beamer-ppt
description: Creates, edits, and audits academic presentations using the CTGU Minimal Deep Teal template (ctgu_teal_theme.sty) in LaTeX Beamer OR strictly replicates the exact same visual style in PowerPoint (.pptx) for non-LaTeX users, following the research group academic presentation style. Use whenever the user asks to make, revise, convert, or structure a thesis proposal (开题报告), thesis defense (毕业答辩), group meeting report (组会汇报), midterm review (中期考核), or academic conference talk (学术报告) in Beamer/LaTeX or PowerPoint (.pptx), or asks to apply the CTGU deep teal style.
---

# ctgu-beamer-ppt

Build publication-grade 4:3 academic presentations in **LaTeX Beamer** (`ctgu_teal_theme.sty`) or **PowerPoint (`.pptx`)** with an identical CTGU Minimal Deep Teal visual identity and a concise, visual-first engineering presentation style.

## When to Use

- Creating a new academic presentation (LaTeX Beamer or PowerPoint `.pptx`) for a thesis proposal, midterm review, graduation defense, group meeting, or conference talk.
- Converting a paper draft, outline, Word document, or set of figures into a clean slide deck matching the research group style.
- Restyling or debugging an existing `.tex` or `.pptx` presentation onto the CTGU Minimal Deep Teal standard.
- Switching between Chinese and English talks or customizing accent colors while preserving the minimal academic structure.

## Output Mode Selection

Choose the output format based on the user's preference:

- **Mode A - LaTeX Beamer (Default when LaTeX/Beamer is requested)**: Use the locked `ctgu_teal_theme.sty` template from `templates/ctgu-beamer-ppt/` in the shared `CTGU-CHEN-SB` repository.
- **Mode B - PowerPoint (`.pptx`) Strict Visual Replica (When the user does not use LaTeX or asks for PowerPoint/PPTX)**: Replicate the exact `Madrid + whale` CTGU Deep Teal layout, colors, typography, and block styles in `.pptx` (e.g. via `python-pptx` or PowerPoint master slides) using the specification below.

## Core Style and Expression Principles (Applies to Both Modes)

Follow these principles so every deck from the research group maintains a unified, rigorous look regardless of software:

- **Pure `Madrid + whale` minimalism**: Never add custom decorative underlines, extra vertical accent stripes, gradient clutter, or decorative clipart icons. Rely on whitespace, rounded drop-shadow blocks, and clean round bullets.
- **Strict color discipline**:
  - Primary color (header bar, title banner, block titles): CTGU Deep Teal `#017380` (`RGB(1, 115, 128)`).
  - Slide background: pure white `#FFFFFF`.
  - Body text: pure black `#000000`.
  - Standard `block` body fill: `#E6F1F2` (`#017380` at 10% tint on white).
  - `alertblock` (reserved strictly for core bottlenecks or warnings): crimson red header `#B20000` (white bold text) + light red body `#FBEAEA` (black text).
  - `exampleblock`: deep green header `#006000` (white bold text) + light green body `#EAF3EA` (black text).
- **Visual-first, low-text slides**: Lead each content slide with a figure, schematic, flowchart, or compact table. Keep bullets to 1-2 short phrases (under 25 Chinese characters per line when possible) so the presenter speaks to the visuals instead of reading paragraphs.
- **One takeaway per slide**: End dense technical slides with at most one concise `block` or `alertblock` summarizing the key point. Never repeat the same items in both a table and a bullet list.
- **Scientific honesty**: Use only verified numbers, methods, equations, and figures provided by the user. Never fabricate benchmark metrics, convergence rates, or experimental results.
- **Slide budget by occasion**:
  - Group meeting (5-8 min): 8-12 slides focusing on progress, figures, blockers, and next steps.
  - Thesis proposal or midterm (8-10 min): 14-18 slides covering background and challenges, literature gap, research plan and methods, technical roadmap, preliminary results, and schedule.
  - Thesis defense (15-20 min): 22-30 slides organized by chapters with clear quantitative comparisons and conclusions.

## Mode A: LaTeX Beamer Workflow

1. **Initialize from template files**:
   Obtain `ctgu_teal_theme.sty`, `main.tex`, `figs/ctgu_logo.png`, and `README.md` from `templates/ctgu-beamer-ppt/` in `CTGU-CHEN-SB` (or the user's `LaTeX_Beamer_PPT_Templates` Drive folder). Keep `ctgu_teal_theme.sty` unmodified; customize everything from `main.tex`:
   - Cover metadata: `\title[short]{full}`, `\subtitle{}`, `\author[short]{name}`, `\advisor{}`, `\major{}`, `\institute[short]{full}`, `\date{}`. Leave any unused optional field empty (e.g. `\advisor{}`) and it hides automatically.
   - Labels for different occasions or English talks: `\authorlabel{Speaker:}`, `\advisorlabel{Advisor:}`, `\majorlabel{Major:}`, `\coverlogo{}` (empty hides logo).
   - Theme color override when requested: `\setthemecolor{R,G,B}`.
   - Closing slide: `\makethanks{Main line}{Sub line}` inside `\begin{frame}[plain]`.

2. **Author slides and preserve original figures**:
   - Keep user-supplied `.svg`, `.png`, and `.jpg` files in their original formats inside `figs/`. Include SVGs with `\usepackage[inkscapelatex=false]{svg}` and `\includesvg[...]{filename}` rather than pre-converting them to `.pdf` inside the delivered source package.
   - Use `\begin{columns}[c,onlytextwidth]` or `[T,onlytextwidth]` for figure-plus-text or side-by-side comparisons.
   - Use `tabularx` with `Y`, `C{width}`, `L{width}` and `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) for compact 3-4 column three-line tables.

3. **Compile and audit**:
   - Compile with **XeLaTeX** (with `-shell-escape` enabled when `\includesvg` invokes Inkscape locally).
   - Inspect every rendered slide image for text overflow, clipped captions, or figure overlap before delivery.
   - Package the editable source folder (`main.tex`, `ctgu_teal_theme.sty`, `figs/`, `README.md`) as a `.zip` alongside the compiled `.pdf`.

## Mode B: PowerPoint (`.pptx`) Strict Visual Replica Specification

When building a PowerPoint presentation for users who do not use LaTeX, replicate the Beamer `Madrid + whale` visual layout strictly:

1. **Slide size and typography**:
   - Aspect ratio: standard **4:3** (`10 in x 7.5 in`, matching Beamer `128mm x 96mm`; switch to 16:9 only if explicitly requested).
   - Font stack: clean sans-serif (`Microsoft YaHei` or `Noto Sans CJK SC` for Chinese, `Arial` or `Calibri` for Latin/numbers; `Cambria Math` or high-DPI vector/PNG images for equations).
   - Type scale: frametitle `20-22pt` bold white; body bullets `14-16pt` black; table text and block bodies `12-14pt` black; captions `11-12pt` dark gray (`#333333`); footline `9-10pt` white.

2. **Cover slide**:
   - Pure white background, no header or footline.
   - Top centered university logo (`ctgu_logo.png`, height ~`0.85 in`).
   - Centered rounded rectangle (`width ~8.8 in`, corner radius `0.08 in`, subtle drop shadow) filled with `#017380`, containing the bold white main title (`22-24pt`) and optional smaller white subtitle (`14-15pt`).
   - Centered metadata lines below in pure black (`13-14pt`): author, advisor, major, institute, date (omit empty fields cleanly).

3. **Content slides**:
   - Top full-width solid `#017380` header bar (`height 0.65-0.72 in`), left-aligned bold white slide title (`left margin 0.4 in`).
   - Body area margins: `0.45 in` left/right, generous breathing room between columns and blocks.
   - Bullets: solid round `#017380` bullets (`●`), never square or arrow clipart bullets.
   - Blocks: rounded rectangle with subtle drop shadow; top header strip (`#017380` for standard block, `#B20000` for alertblock) with bold white title (`13-14pt`), directly joined to tinted body box (`#E6F1F2` or `#FBEAEA`) with black text (`12-13pt`).
   - Three-line academic tables: NO vertical gridlines, NO heavy dark row fills; `1.5pt` black top and bottom borders, `0.75pt` black border under the bold header row, crisp left/center alignment.
   - Bottom 3-segment `Madrid` footline bar (`height 0.28 in`, flush to bottom edge):
     - Left segment (33.3% width, `#014F58`): Author (Short Institute), centered white `9pt`.
     - Center segment (33.3% width, `#01616C`): Short Title, centered white `9pt`.
     - Right segment (33.4% width, `#017380`): Date + `current / total` slide number, centered white `9pt`.

4. **Closing slide**:
   - Pure white background (no header or footline), centered rounded `#017380` card with soft drop shadow, white bold main line (`敬请各位老师批评指正！`, `22pt`) and smaller subtitle (`汇报完毕，谢谢聆听！`, `14pt`).

5. **Visual audit**:
   Convert the generated `.pptx` to PDF/PNG and visually inspect every slide to confirm zero text overflow, exact color fidelity, clean alignment, and crisp figures before delivery.

## Gotchas

- **Beamer frame subtitle trap**: Starting a frame body immediately with `{\small ...}` after `\begin{frame}{Title}` causes Beamer to swallow `{...}` as a `framesubtitle`. Always use `\begingroup \small ... \endgroup` or place `\vspace{0pt}` first.
- **Centered `beamercolorbox`**: Inside `\begin{centering}`, a `beamercolorbox` with custom width still left-aligns because it is a `\vbox`. Wrap it in `\makebox[\textwidth][c]{...}\par`.
- **Wrong LaTeX compiler**: Compiling with `pdfLaTeX` breaks Chinese fonts (`ctex`). Always use `XeLaTeX` or `LuaLaTeX`.
- **PowerPoint over-styling trap**: Do not let PowerPoint AI generators add stock icons, gradient backgrounds, 3D charts, or colored card walls; strict visual parity with the minimal Beamer aesthetic is the core requirement.
- **No personal data in shared templates**: When updating shared templates or repo files, verify zero personal names, student IDs, or private paths remain.
- **Cloud Drive rule**: Never upload or overwrite shared cloud files without explicit user confirmation in the current turn.
