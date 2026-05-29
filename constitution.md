# Resume System Constitution

This file is the canonical project constitution required by the workspace instructions.
The earlier constitution content lives in `gemini.md`; this file keeps the expected
filename in place and summarizes the binding rules for the printable resume.

## Data Schemas

- Raw input shape: `resume.json`
- Processed internal shape: static semantic sections in `index.html`
- Final payload shape: printable A4 HTML resume with screen and print CSS in `index.css`
- Error shape: any rendering or content issue must be logged in `progress.md` with the cause, fix, and verification result

## Behavioral Rules

- Tone: professional, concise, high-authority, recruiter-friendly.
- Business guardrails: do not invent roles, metrics, employers, credentials, or tools.
- Anti-hallucination constraints: every content claim must trace back to `resume.json`, `findings.md`, or the source resume document.
- Do not use Markdown syntax inside rendered HTML copy.
- Do not add hidden business logic or unverified transformations.

## Architectural Invariants

- Resume data remains deterministic and reviewable.
- HTML structure, CSS styling, and resume content must stay separated enough to audit.
- Print behavior must be validated against A4 dimensions before final delivery.
- Interactive controls must never appear in print output.
