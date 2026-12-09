# Ali Eren Onay

Second-year medical student at Kocaeli University, Türkiye, building machine learning for
drug discovery. Medicine is my domain knowledge; code is how I act on it.

**What I am working toward:** computational drug design — property prediction, structure
prediction, and eventually models of cell behaviour. The plan is to be genuinely useful
at the interface, rather than a clinician who has heard of ML or an engineer who has
heard of pharmacology.

### Selected work

- **[variantshift](https://github.com/AlaEren1/variantshift)** — do fine-tuned protein language
  models learn *variants* or just *genes*? LoRA-tuned ESM-2 on 62,727 ClinVar-derived missense
  variants, evaluated on held-out MMseqs2 homology clusters, with within-gene AUROC reported
  next to pooled AUROC and the ACMG PP3/BP4 evidence levels checked on unseen clusters.
  A model that sees no mutation at all already scores 0.674 pooled AUROC (0.500 within-gene),
  which is why the pooled number alone misleads. My proposed ranking loss tied plain BCE, and
  the repository reports it as a negative result.

  <img src="https://raw.githubusercontent.com/AlaEren1/variantshift/main/assets/fig1_pooled_vs_within.png" alt="Pooled vs within-gene AUROC on held-out homology clusters" width="560">

- **[herg-tdp-risk](https://github.com/AlaEren1/herg-tdp-risk)** — predicting hERG
  channel blockade from chemical structure, then testing whether that prediction actually
  ranks drugs by clinical torsades-de-pointes risk. It does not, on its own, and the
  repository is mostly about establishing that carefully: scaffold and temporal splits
  with measured difficulty, conformal prediction intervals with verified coverage, an
  applicability-domain analysis, a shuffled-label leakage control, and a CiPA panel
  evaluation with analogue- and document-level exclusion.

- **[PerturbCFM](https://github.com/AlaEren1/PerturbCFM)** — prior-graph-conditioned,
  minibatch optimal-transport flow matching for predicting single-cell responses to genetic
  perturbations (virtual-cell modelling). One real-data run on Norman et al. 2019: on par
  with the simple additive baseline on overall discrimination, not clearly better, and the
  README lists where it loses.

- **Petro AI** — operations and accounting automation for retail fuel stations. Founded
  it, built it, and it runs in production at three locations.

### Certifications

All on Coursera, each with a public verification link:

- **[Machine Learning Specialization](https://coursera.org/verify/specialization/BM9W1RIXA5U7)** (3 courses) — DeepLearning.AI & Stanford Online, Andrew Ng · Jul 2026
- **[AI for Medical Diagnosis](https://coursera.org/verify/75GBKFSE13BQ)** — DeepLearning.AI · Aug 2026
- **[AI Materials](https://coursera.org/verify/J6O731QCUD07)** — KAIST · Jul 2026

### Currently learning

PyTorch · cheminformatics (RDKit, molecular representations) · AWS (SageMaker, Bedrock,
HealthOmics) · protein structure tooling

### How I work

Honest evaluation over flattering numbers. If a baseline beats my model I report the
baseline; if a result is underpowered I say so in the same sentence as the result. In
biological and medical work that is not a style preference — a wrong result there is not
just a bug.

Languages: Turkish (native), English (professional), German (intermediate),
Spanish (beginner).

Also: long-distance runner, club-level archer, motorsport marshal.
