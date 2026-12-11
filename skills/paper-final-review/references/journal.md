# CS Journal Paper Conventions

Use this reference for archival computer science journal submissions (e.g., JMLR, IEEE TPAMI, IEEE TSE, IEEE TIFS, ACM TOSEM, ACM TOG, ACM TOCHI, ACM TOCS, JACM).

## Archival Scope & Structural Norms

Journal papers have generous or flexible page limits (often 15–40+ pages) and serve as self-contained archival references rather than compressed conference pitches. Note that many CS journals are **single-blind**—do not assume double-blind unless the venue or user specifies it.

Expected depth across sections:
- **Abstract:** ~150–300 words summarizing context, method, evaluation scope, and archival takeaway (still avoid turning the abstract into a wall of numbers).
- **Introduction:** Clear motivation, formal problem statement or Research Questions, explicit contributions, and (for long papers) a brief paper-organization roadmap at the end of §1.
- **Background & Related Work:** Thorough, well-taxonomized positioning across neighboring subfields—often supported by a structured comparison table.
- **Method / Formalism / Architecture:** Self-contained; proofs, derivations, complexity analysis, and design tradeoffs generally belong in the main text (or cleanly linked appendices for very long proofs).
- **Evaluation / Empirical Study:** Broad and deep—multiple benchmarks/datasets, ablations, sensitivity studies, error/failure analysis, and statistical rigor.
- **Threats to Validity / Limitations & Discussion:** Substantive analysis of scope limits and validity threats rather than a token paragraph.
- **Conclusion:** Synthesizes implications and open directions without repeating the Abstract verbatim.

## Journal-Specific Smells & Pitfalls

- **Conference-to-journal extension omissions:** If extending a prior conference paper (common in IEEE TPAMI/TSE, ACM TOSEM/TOCHI/TOCS), journals typically require an explicit disclosure of the prior version in §1 and a clear summary of substantial new technical material (exact thresholds—e.g., 30%—depend on the journal's policy, so flag as advisory unless verified).
- **Conference-paper bloat without depth:** Stretching a 9-page paper to 25 pages via verbose prose, oversized figures, or redundant tables instead of deeper proofs, analysis, or broader evaluation.
- **Lost-in-the-middle pacing:** Long manuscripts (20+ pages) lacking section signposting, running examples, or a notation summary table so readers lose track of symbols halfway through.
- **Long-span notation drift:** Defining a symbol in §3 and silently renaming or overloading it in §7.
- **Table narration in prose:** Walking through every cell of a large table sentence by sentence in body text instead of highlighting key patterns, anomalies, and tradeoffs.
- **Stale citations:** Flag years-old arXiv preprints to verify whether peer-reviewed versions now exist.
- **Revision-round omissions (when stage is journal revision):** Response letter failing to address every reviewer point with exact locations of changes, or diff/redline contradicting what the response letter claims was changed.
- **Submission-package items:** Missing data/code availability statement, conflict-of-interest disclosure, cover letter, or author biographies when required by the journal.
