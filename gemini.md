# ⚖️ Gemini Constitution (LAW)

This constitution defines the authoritative invariants, schemas, and rules for the Printable HTML Resume project.

---

## 📅 Version Control
- **Created**: 2026-05-29
- **Last Modified**: 2026-05-29
- **Status**: Draft (Awaiting User Schema & Discovery Review)

---

## 1️⃣ Data Schemas

To ensure a data-driven, schema-first implementation, the resume content is modeled as a structured JSON object.

### A. Raw Input JSON Schema (`resume.json`)
The source of truth for the candidate's professional profile.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ResumeData",
  "type": "object",
  "required": ["personalInfo", "profileSummary", "experience", "projects", "education", "skills", "achievements"],
  "properties": {
    "personalInfo": {
      "type": "object",
      "required": ["name", "title", "contact", "links", "location"],
      "properties": {
        "name": { "type": "string" },
        "title": { "type": "string" },
        "contact": {
          "type": "object",
          "required": ["email", "phone"],
          "properties": {
            "email": { "type": "string", "format": "email" },
            "phone": { "type": "string" }
          }
        },
        "links": {
          "type": "object",
          "properties": {
            "github": { "type": "string", "format": "uri" },
            "linkedin": { "type": "string", "format": "uri" }
          }
        },
        "location": { "type": "string" }
      }
    },
    "profileSummary": {
      "type": "object",
      "required": ["text", "totalExperience", "domains"],
      "properties": {
        "text": { "type": "string" },
        "totalExperience": { "type": "string" },
        "domains": {
          "type": "array",
          "items": { "type": "string" }
        }
      }
    },
    "experience": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["company", "role", "location", "period", "responsibilities"],
        "properties": {
          "company": { "type": "string" },
          "role": { "type": "string" },
          "location": { "type": "string" },
          "period": { "type": "string" },
          "responsibilities": {
            "type": "array",
            "items": { "type": "string" }
          }
        }
      }
    },
    "projects": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "duration", "description", "details"],
        "properties": {
          "name": { "type": "string" },
          "duration": { "type": "string" },
          "description": { "type": "string" },
          "details": {
            "type": "array",
            "items": { "type": "string" }
          }
        }
      }
    },
    "education": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["degree", "institution", "location", "year"],
        "properties": {
          "degree": { "type": "string" },
          "institution": { "type": "string" },
          "location": { "type": "string" },
          "year": { "type": "string" }
        }
      }
    },
    "skills": {
      "type": "object",
      "required": ["core", "database", "modern"],
      "properties": {
        "core": { "type": "array", "items": { "type": "string" } },
        "database": { "type": "array", "items": { "type": "string" } },
        "modern": { "type": "array", "items": { "type": "string" } }
      }
    },
    "achievements": {
      "type": "array",
      "items": { "type": "string" }
    }
  }
}
```

### B. Normalized Internal / Rendered Output Schema
The output target is a self-contained, semantically structured, and responsive HTML file (`index.html`) that strictly adheres to the schema:
- Title tag: `[Candidate Name] - Resume`
- Correct responsive viewport
- Print stylesheet embedded using `@media print`
- Semantic elements (`<header>`, `<main>`, `<section>`, `<article>`)
- High contrast, modern design system using CSS variables

---

## 2️⃣ Behavioral Rules

- **Deterministic Rendering**: The resume must render identically across all modern browsers.
- **No External Dependencies**: All styles, icons, and layout engines must be native (CSS Grid, Flexbox, SVG). No external fonts that could fail to load on print; use system font stacks optimized for printing (e.g., system-ui, Inter, Georgia).
- **Print Optimization**:
  - CSS `@media print` rules must hide interactive controls (e.g., print button, theme toggles).
  - Page margins must be set explicitly using `@page { margin: 15mm; }`.
  - Content must utilize `page-break-inside: avoid` to prevent mid-section breaks across pages.
  - Links must display their URL in print mode (e.g., `a::after { content: " (" attr(href) ")"; }`).
- **No Hallucinations**: All details of C.E. Pushpalatha's profile must be copied with absolute fidelity from `Pushpa_Resume.docx`.

---

## 3️⃣ Architectural Invariants

- **Separation of Concerns**:
  - Content: Defined in JSON structure `resume.json`.
  - Logic/Template: `index.html` loads and parses the JSON, or pre-rendered static HTML generated via a clean build script (or standard static index.html with JS injection). Let's go with a static `index.html` that has a highly semantic, pre-populated HTML structure, which is much more reliable for offline saving and single-file printing.
  - Styling: Pure vanilla CSS with premium design aesthetics.
- **Aesthetic standard**: A premium, state-of-the-art layout (e.g., elegant typography, curated color palette, subtle dividers, structured margins) that translates perfectly to a crisp, high-fidelity PDF.
- **Interactive enhancements**: A clean toggle to switch between a premium dark/light mode for screen viewing, and a dedicated "Print Resume" action button.
