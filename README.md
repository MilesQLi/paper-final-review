# paper-final-review

A pre-submission final review skill for **computer science conference and journal papers** (LaTeX, Markdown, or PDF).

When you ask an AI agent to "review my paper," it usually fixates on one or two surface issues while neglecting others—like abnormal section proportions, dumping raw numbers into conceptual sections, inconsistent notation, weak captions, or anonymization leaks.

`paper-final-review` fixes this by dispatching **five focused, non-overlapping review lenses** (in parallel, or batched/sequentially when concurrency is limited), paired with venue-stage and CS-subfield references.

## What It Checks

1. **Structure, Proportion & Organization** — Title scope, contextual section-length balance, subsection ordering, lone/stacked headings, contribution-to-evidence promise tracking, and repeated claims or rationales across sections.
2. **Writing Conventions, Density & Copyediting** — Number-dumping in conceptual sections (Abstract/Intro/Conclusion) vs. vague hand-waving in Results, `%` vs. percentage points, `"significant(ly)"` without a statistical test, AI-slop patterns, reviewer-facing prose ("answering an invisible reviewer"), unexplained implementation shorthand and overlong stacked sentences, Related Work laundry lists, and copyediting/terminology consistency.
3. **Factual, Mathematical & Claim-Evidence Rigor** — Cross-table/prose/abstract number accuracy, bolded-best verification, claim-to-evidence alignment, math/notation/proof hygiene, and CS subfield rigor.
4. **Figures, Tables & Visual Presentation** — Visual inspection of compiled PDF/images (when available) for self-contained, concise (non-defensive) captions, float placement, table/chart legibility, truncated axes, and visual-prose alignment.
5. **Final Polish & Submission Mechanics** — Build-log inspection (`.log`/`.blg`), leftover `TODO`/`???`, stage-appropriate anonymity or camera-ready checks (including PDF metadata and template mode), desk-reject compliance, and LaTeX/BibTeX hygiene.

## Modular References

The skill loads only the references relevant to your submission so context stays lean:

- `skills/paper-final-review/references/conference.md` — CS conference norms across formats (ML/NLP/CV, Systems/Security/SE, short/workshop papers, CHI/PL, Theory), appendix discipline, desk-reject pitfalls, double-blind vs. camera-ready.
- `skills/paper-final-review/references/journal.md` — Archival depth, conference-to-journal extension disclosures, long-document pacing, Threats to Validity, and revision-round checks.
- `skills/paper-final-review/references/subfields.md` — Compact rigor checklists for **ML/AI**, **Systems**, **Theory/PL**, **SE**, **Security**, and **HCI**.

## Installation

Using the `skills` CLI (works across Claude Code, Codex, Cursor, Gemini CLI, Antigravity, etc.):

```bash
npx skills add MilesQLi/paper-final-review
```

Or copy `skills/paper-final-review/` directly into your agent's skills directory (e.g., `~/.claude/skills/`, `~/.codex/skills/`, or `~/.gemini/config/skills/`).

## Usage

In your paper directory (ideally with both `.tex` source and compiled `.pdf`/`.log`), ask your agent:

> "Run a final pre-submission review of `main.tex` (CS conference, double-blind, ML)."

The review is **read-only by default**: it produces a **Section Health Overview**, a **Coverage & Skipped Checks** summary, and a prioritized report (**Blockers**, **Major Smells**, **Minor Polish**), and only edits files if you ask it to apply specific fixes.

## Disclaimer

This skill is provided "as-is", without warranty of any kind. AI-assisted reviews are advisory and may miss issues or produce false positives; authors remain solely responsible for verifying factual accuracy, citations, anonymization, and target venue submission requirements.

## License

[MIT](LICENSE)
