# CS Conference Paper Conventions

Use this reference for computer science conference submissions (e.g., NeurIPS, ICML, ICLR, CVPR, ACL/EMNLP, SIGCOMM, SOSP, OSDI, CHI, CCS, IEEE S&P, USENIX Security, ICSE, FSE, PLDI, POPL, STOC, FOCS).

## Page Limits & Structural Norms (By Format)

CS conference formats vary significantly—always verify against the target venue/year CFP when possible, and do not apply a single rigid page band to all venues:
- **Standard ML/NLP/CV conferences** (e.g., NeurIPS, ICML, ICLR, CVPR, ACL/EMNLP): typically **8–9 pages** main body (excluding references/appendices).
- **Systems, Security & SE conferences** (e.g., SOSP, OSDI, SIGCOMM, CCS, IEEE S&P, USENIX Security, ICSE): commonly **10–13+ pages** (and Systems papers typically include a dedicated **Implementation** section between Design and Evaluation).
- **Short / workshop papers** (e.g., ACL Short, CHI LBW): **4–6 pages**—compressed Related Work and no standalone Background section are normal.
- **Flexible-length or single-column conferences** (e.g., CHI, POPL, PLDI, FSE): higher or flexible page budgets judged on length commensurate with contribution.
- **Theory papers** (e.g., STOC, FOCS): often have no empirical Evaluation section; Preliminaries, Technical Overview, and Proofs dominate the page budget.

## Diagnostic Section-Proportion Heuristics (For Empirical Full Papers)

Treat these as diagnostic heuristics, not rigid rules—flag deviations only when they obscure the contribution or starve essential sections:
- **Abstract:** ~150–250 words, single paragraph (problem → gap → core idea → headline takeaway).
- **Introduction:** ~1.0–1.5 pages; contributions and key insight clear by page 2 (teaser/overview figure early when helpful).
- **Related Work:** ~0.75–1.5 pages (may appear at the start or end depending on subfield convention); organized by comparison axis rather than a paper-by-paper list.
- **Background / Preliminaries:** Scoped tightly to notation and definitions actually used later; avoid textbook tutorials.
- **Method / Design (+ Implementation for Systems):** Clear progression from overview to mechanism.
- **Evaluation / Experiments:** Substantive analysis, not just setup boilerplate and giant unanalyzed tables.
- **Discussion / Limitations / Conclusion:** Honest scope boundaries and concise takeaway; Conclusion should not copy-paste the Abstract.

## Conference-Specific Smells & Desk-Reject Pitfalls

- **Buried contribution:** Reader reaches page 3 without knowing what the paper actually builds, proves, or discovers.
- **Appendix dumping:** Essential definitions, core baselines, main ablations, or key assumptions pushed to the appendix solely to beat the page limit, leaving the main paper non-self-contained.
- **Page-limit desperation hacks:** Template tampering (edited `.sty`, shrunk margins, `\linespread` hacks), excessive negative `\vspace`, `\resizebox`-crushed tables, or unreadable figure fonts.
- **Venue-required artifacts missing (verify against CFP before marking as Blocker):** Required Limitations section (ACL/EMNLP), Broader Impact / Reproducibility Checklist (NeurIPS), Ethics / Open-Science appendix (USENIX Security/CCS), or ACM CCS concepts / `\Description{}` alt text (`acmart`).
- **Double-blind leaks:** Acknowledgments, identifying URLs/repos, PDF `Author` metadata, template left in `final` mode, usernames in screenshots, institution names in IRB statements, or first-person citations to prior work.
- **Camera-ready oversights (when stage is camera-ready):** Forgetting to de-anonymize, restore acknowledgments/grant numbers/artifact links, or include the copyright block.
