# 🧱 Standard Operating Procedure: Resume Structure & Print Invariants

## 🎯 Goal
Provide a deterministic, high-fidelity printable HTML resume that renders identically on screen and when compiled or printed to A4/Letter size PDF across all modern web browsers.

---

## 📥 Inputs & Data Flow
- **Data Input**: The authoritative JSON database `resume.json`.
- **Logic Mapping**: Pre-rendered semantic layout inside `index.html` containing the static schema values from the JSON input to ensure full offline support and lightning-fast SEO rendering.
- **Styling Architecture**: Vanilla CSS defined in `index.css`, driven by custom variable mappings representing theme parameters (dark/light toggles).

---

## 📤 Outputs & Print Contract
- **Responsive Screen View**: Clean vertical margins, card elevations, hover state animations, a sticky custom control panel, and active glassmorphism blur effects (`backdrop-filter: blur(12px)`).
- **Print Output (A4 & US Letter)**:
  - Background: Solid white `#ffffff`.
  - Contrast: Crisp black/dark charcoal text.
  - Page breaks: No orphaned heading elements (`h1-h4`), and zero splits within experience, project, education, or footer blocks.
  - Target Pagination Limit: Exactly 2 printable pages.
  - Browser controls: Theme and print buttons must be hidden in `@media print`.
  - Verification: Chrome headless PDF output must report two A4 media boxes before delivery.

---

## ⚠️ Edge Cases & Failure Modes

### 1. Mid-Card Page Breaks
- **Problem**: Large job descriptions split awkwardly across page breaks, separating a company header from its responsibilities bullets.
- **SOP Remedy**: Assign `break-inside: avoid; page-break-inside: avoid;` to all card blocks (`.timeline-card`, `.project-card`, `.edu-item`).

### 2. Overlong Content Pushing Content to Page 3
- **Problem**: When candidate descriptions are slightly lengthened, the footer signature block gets orphaned onto a 3rd page containing only 2-3 lines of text.
- **SOP Remedy**: Use compact grid gap settings (`1.8rem` instead of `3rem`) and reduce font sizes by `15-20%` specifically inside the `@media print` overrides, allowing dynamic buffer spaces.

### 3. Missing Web Font Failures
- **Problem**: Network latency or offline environments cause external Google Web Fonts (Inter, Outfit) to fail, resulting in browser fallbacks that distort text lengths.
- **SOP Remedy**: Explicitly configure standard system font stacks (Helvetica, Arial, system-ui) in the CSS family rule declaration as safety boundaries.

### 4. Theme Variable Leakage Into Print
- **Problem**: Screen theme variables defined on `body[data-theme]` can override print variables if print styles only target `:root`.
- **SOP Remedy**: Print variables must be applied to `:root`, `body`, `body[data-theme="light"]`, and `body[data-theme="dark"]`.

### 5. Markdown Markers Rendering In HTML
- **Problem**: Resume copy containing `**bold**` renders literal asterisks in the browser and PDF.
- **SOP Remedy**: Use semantic `<strong>` tags only inside HTML content.
