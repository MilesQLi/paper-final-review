# CS Subfield Rigor Checklists (For Lens 3)

Load the **1–2 blocks** matching the paper's subfield(s) (e.g., ML + Systems for a learned system, ML + Security for LLM security) so Lens 3 stays sharp without irrelevant checks. For unlisted subfields (e.g., Graphics, Robotics, Databases), apply general empirical/theoretical rigor: fair baselines, failure analysis, and clear assumptions.

## ML / AI / CV / NLP
- **Evaluation integrity:** Flag model/checkpoint selection on the test set, train/test leakage, or baseline numbers copied from prior papers under incompatible splits/backbones/budgets without disclosure.
- **Ablations, error analysis & magic numbers:** Components credited with performance gains should be ablated; arbitrary hyperparameters should have justification or sensitivity checks; flag missing failure/error analysis or cherry-picked qualitative examples.
- **Statistical reporting:** Variance/error bars/multiple seeds where stochasticity matters.
- **LLM-specific papers:** Exact model version/date, prompt templates (at least in appendix), benchmark contamination discussion, and human validation if using LLM-as-a-judge.
- **Reproducibility:** Compute budget, dataset licenses/splits, and human-evaluation protocol/annotator details when applicable.

## Systems / Networking / Architecture
- **Workload realism:** Flag evaluations relying solely on microbenchmarks to support end-to-end system claims.
- **Tail behavior & overhead:** Flag reporting only averages when tail latency (p95/p99) or throughput under saturation matters; check that preprocessing/indexing/memory/network overhead is accounted for.
- **Testbed parity:** Hardware, OS/kernel, software versions, and network topology clearly specified and comparable across baselines.
- **Artifact readiness:** Artifact description / reproduction scripts aligned with paper claims.

## Theory / Algorithms / PL
- **Proof completeness:** Trace main theorems/lemmas to their proofs (including appendices)—flag main-text statements that diverge from appendix restatements, unproved helper lemmas, or unhandled boundary/edge cases.
- **Bounds & assumptions:** Check hidden constant or polylog factors in $\tilde{O}$ notation and whether claimed improvements over prior bounds hold under identical assumptions.
- **PL / Formal methods:** Soundness/completeness scope clearly stated; mechanized proof claims (Coq/Lean/Isabelle) explicitly matched to paper theorems, noting any admitted axioms.

## Software Engineering (SE)
- **Research Questions (RQs):** Verify every RQ stated in §1 maps cleanly to an Evaluation subsection and receives an explicit, evidence-backed answer.
- **Unit of analysis & leakage:** Flag cross-project claims where commits/files/issues from the same project appear in both train and test splits or are treated as independent observations.
- **Threats to Validity:** Expected at both conferences (ICSE/FSE/ASE) and journals (TSE/TOSEM)—covering internal, external, construct, and conclusion validity.
- **Empirical rigor:** Effect sizes alongside p-values, inter-rater agreement (e.g., Cohen's $\kappa$) for manual labeling, and replication package availability.

## Security & Privacy
- **Threat model alignment:** Match every security/privacy claim against explicit adversary capabilities and trust assumptions; flag hidden trusted components.
- **Defense evaluation:** Check for adaptive attacks against proposed defenses, base-rate / false-positive analysis, and temporal split hygiene (no future malware/attacks leaking into training).
- **Ethics & disclosure:** Responsible disclosure status, IRB/legal considerations, and dual-use/ethics statement where applicable.

## HCI
- **Study & participant rigor:** Participant demographics, recruitment, compensation, sample-size rationale, IRB/consent, and study design (counterbalancing, learning effects).
- **Statistical & qualitative reporting:** Complete statistical reporting (test statistic, degrees of freedom, exact $p$, effect size); for qualitative studies, clear coding/thematic analysis process showing how observations support themes.
- **Accessibility:** PDF accessibility/alt-text where required (e.g., ACM CHI).
