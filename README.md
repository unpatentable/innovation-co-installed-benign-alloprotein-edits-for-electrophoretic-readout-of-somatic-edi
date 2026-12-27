# Co-Installed Benign Alloprotein Edits for Electrophoretic Readout of Somatic Edit Fraction

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Gene Editing](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=gene-editing)

---

### Why We Invented This Technology
In vivo gene editing stopped being hypothetical this year: a single GalNAc-LNP adenine base editor dose silenced ANGPTL3 and lowered LDL-C in Nature (Mizoguchi et al., November 2026, s41586-026-11233-9), inhaled ionizable-lipid base editors restored CFTR function in cystic fibrosis mice in Nature Materials (April 2026, s41563-026-02555-0), AAV9 base editing repaired up to 60% of liver alleles in Nature Biomedical Engineering (2026, s41551-026-01651-5), and on 17 December 2026 Science reported Tessera moving toward human testing of a one-shot in-body fix for the sickle mutation. But every one of these is dose-dependent and partially effective, and nobody has built a way to tell an individual patient whether their edit actually took. Ex vivo products were verified in the manufacturing lab before infusion; in-body editing moves the uncertainty into the patient, where the only current readouts are liver biopsy, deep sequencing of inaccessible tissue, or waiting months for a clinical phenotype. This hits hardest the populations these therapies are promised to: roughly 8 million people with sickle cell disease, three-quarters of them born in Africa, plus millions with familial hypercholesterolaemia, cystic fibrosis and urea-cycle and peroxisomal disorders. A patient who was under-edited and does not know it keeps living with crises and organ damage while believing they are cured; redosing is risky and may be foreclosed by anti-Cas9 and anti-LNP immunity, so the one chance can be silently wasted. No regulator, company or clinic owns the question of post-infusion edit verification outside a sequencing core, and if nothing changes the first generation of one-shot in-body therapies will be deployed into exactly the settings least able to tell success from failure.

### The Innovation
## Abstract
In-body gene editing is entering the clinic without any cheap, tissue-resolved way to confirm that a patient's edit occurred. This concept inverts the measurement problem: instead of hunting for rare edited DNA molecules in plasma, the therapy deliberately co-installs a *fiducial* edit — a single, charge-changing substitution recreating a documented benign human protein variant (e.g., an alloalbumin, or δ-globin HbA2′) — using the same editor protein and delivery particle, adding only extra guide RNAs. The patient's own liver or marrow then amplifies the signal roughly 10¹⁵-fold into gram-per-litre plasma protein, readable on routine serum or haemoglobin electrophoresis. A calibrated two-guide fiducial ladder converts the band ratio into an estimate of editing at the therapeutic locus.

## Background & Prior Work
Current clinical practice verifies somatic editing only when the target gene itself yields a serum analyte: serum TTR for NTLA-2001, LDL-C/PCSK9 for VERVE programs. Every other program — intracellular enzymes, CNS, muscle, haematopoietic targets — is effectively blind. The closest published surrogate is LogicBio's GeneRide hLB-001 trial in methylmalonic acidemia, where promoterless knock-in at the albumin stop codon produces a circulating albumin-2A fusion ("ALB-2A") detected by bespoke ELISA ([Nature Gene Therapy 2026](https://www.nature.com/articles/s41434-026-00609-1)); the same report notes the absence of circulating-DNA confirmation. cfDNA approaches remain limited by molecule scarcity and fragmentation ([PubMed 35102279](https://pubmed.ncbi.nlm.nih.gov/35102279/)). ALB-2A is an obligate byproduct of one specific albumin-locus insertion architecture, is not quantitative for a second locus, and requires a custom immunoassay. The present concept differs in three ways: the reporter is an *independent, deliberately weakened* edit decoupled from the therapeutic cargo and usable with any program; it is a *naturally occurring benign human allovariant* rather than a neo-fusion; and it is read on electrophoresis hardware already present in district hospitals.

## Competitive Landscape & Strategic Edge
Intellia, Verve, Beam, Editas and CRISPR Therapeutics all rely either on a fortuitous target-derived biomarker or on biopsy/NGS performed in reference laboratories at $400–1,500 per sample with 2–4 week turnaround. Assay vendors (Avance, Azenta) compete on sequencing sensitivity — the blind spot is that everyone is trying to *detect* a rare molecule rather than *design* the pharmacodynamic readout into the drug at the gRNA level. Regulators already accept allele-fraction surrogates; nobody has proposed engineering a self-normalising, electrophoretically visible surrogate because the field treats "extra edits" as pure added risk rather than as a controllable instrument. Choosing substitutions that are already present in healthy humans dissolves most of that objection.

## Core Concept

**Principle and inversion.** Three assumptions are reversed. (1) *Measure the edit* → instead, measure a co-installed proxy edit whose product is biologically amplified. (2) *Minimise edits* → instead, add two or three deliberately calibrated, deliberately sub-therapeutic edits that function as an on-board calibration ladder, exactly as a spacecraft transponder returns a known tone ratio so that receiver drift cancels. (3) *Build a better assay* → instead, retarget the cheapest assay already installed worldwide (serum protein electrophoresis; haemoglobin capillary electrophoresis/HPLC). The readout is intrinsically ratiometric — variant band ÷ total band of the same protein — so it is insensitive to haemodilution, sample volume, nutritional status and instrument gain, the biological analogue of coherent two-way Doppler turnaround.

**Fiducial design rules and chemistry.** The fiducial must satisfy: (i) installable by the *same editor chemistry* as the therapeutic payload, so only a gRNA is added, not a second protein; (ii) located in a gene expressed exclusively by the target tissue and secreted or sampled abundantly; (iii) recreate a substitution documented in healthy human carriers; (iv) produce a ≥1-unit net charge change for electrophoretic resolution. For adenine base editor (ABE) programs, a Lys→Glu change (AAA→GAA) is a canonical A•T→G•C edit; for cytosine base editor (CBE) programs, Glu→Lys (GAA→AAA, C→T on the antisense strand) is the mirror edit. Human alloalbuminaemia includes exactly such benign charge-flip variants (Albumin Naskapi, Albumin B type), carried asymptomatically and detected only incidentally as a split albumin band on electrophoresis ([Bisalbuminemia review](https://pubmed.ncbi.nlm.nih.gov/17555727/); [Wikipedia summary](https://en.wikipedia.org/wiki/Bisalbuminemia)). Prime-editor programs can install any fiducial. Fiducial gRNA is dosed at 5–15% of total gRNA mass to limit competition for editor protein; the competition penalty is characterised in the calibration step rather than assumed negligible.

**Readout tiers and quantitation.** Let f = variant band area ÷ (variant + reference band area). Because the edit is random with respect to a hepatocyte's secretory rate, E[f] equals the fiducial-locus allele fraction among albumin-expressing cells, assuming equal per-allele transcription and equal catabolic half-life for a single surface charge change (verifiable by radiolabelled turnover in a humanised mouse). Sensitivity follows from physiology: plasma albumin is 35–50 g/L, so a 1% allele fraction yields 0.35–0.5 g/L ≈ 5–7 µM of variant protein. By contrast, plasma cfDNA at ~10 ng/mL is ~3,000 genome-equivalents/mL, of which 1–10% is hepatic; a 1% edit leaves ~0.3–3 molecules/mL ≈ 5×10⁻²¹ M. The physiological amplification factor is therefore ~10¹⁵ (derived, not measured). Three detection tiers follow: capillary zone electrophoresis or agarose SPEP resolves a second albumin fraction at ≳1–2% (district hospital, ~$2/test); a sandwich immunoassay pairing an anti-variant-epitope mAb with anti-total-albumin reaches ~0.05%; LC-MS/MRM of the variant tryptic peptide against the wild-type peptide gives ~0.1% with isotope-dilution precision for regulatory filings.

**The calibration ladder and inference algorithm.** A single fiducial gives presence/absence; a *ladder* gives a quantitative inference about the therapeutic locus. Two fiducial gRNAs with pre-characterised, deliberately different intrinsic activities k₁ and k₂ (achieved by spacer truncation to 19 nt, or a single engineered PAM-distal mismatch, yielding ~3–10× activity separation) are co-dosed. Modelling per-cell editor exposure E as gamma-distributed (shape α, scale θ) — the natural consequence of stochastic LNP particle uptake — and per-locus editing as Poisson with rate k_iE, the observable is p_i = 1 − (1 + k_iθ)^(−α). Algorithm: (1) measure f₁ and f₂ from the two fiducial bands/peptides; (2) convert to p₁, p₂ by dividing by the known allelic-expression factor; (3) solve the two equations for (α, θ) by Newton iteration; (4) predict therapeutic-locus editing p_t = 1 − (1 + k_tθ)^(−α) using k_t measured in the same primary-cell calibration run; (5) propagate assay CV (±5% relative for CZE) through the Jacobian to report a confidence interval. Deliberately setting k₁, k₂ < k_t makes the ladder conservative: detectable fiducial signal implies therapeutic editing *exceeded* the ladder rungs, which is the clinically safe direction of error.

**Kinetics, two-timescale channels, and the redose decision.** Albumin's 19-day half-life gives a time constant τ = t½/ln2 ≈ 27 days, so f(t) = f_ss(1 − e^(−t/τ)); at day 14 only ~40% of the steady-state fraction has accumulated. Three draws at days 7, 14 and 28 are fitted to this one-parameter exponential (τ is known physiology) to extrapolate f_ss, delivering an actionable estimate by week 3 — inside the redosing window for LNP therapies. An optional *fast channel* uses a short-half-life hepatocyte protein (transthyretin, t½ ≈ 2 days, via the documented benign-to-protective Thr119Met variant installable by CBE; or retinol-binding protein 4) reaching equilibrium in ~1 week for early go/no-go. Divergence between fast and slow channels over months reports loss of edited cells — hepatocyte turnover, immune clearance, or selection — which no DNA snapshot provides. Decision rule: if extrapolated f_ss implies p_t below the program's efficacy threshold, redose while the window is open; if the fast channel later decays faster than protein turnover predicts, flag edited-cell attrition.

**Erythroid embodiment and the loss-of-signal channel.** For haematopoietic programs — the highest-humanitarian-value targets, sickle cell and β-thalassaemia, treated in exactly the settings that lack sequencing — the fiducial locus is *HBD* (δ-globin), a dispensable gene whose loss causes asymptomatic δ-thalassaemia. Base-editor programs install a benign δ-globin charge variant of the documented HbA2′ type, appearing as a resolved extra peak on the same capillary-electrophoresis or HPLC instrument already used for haemoglobinopathy diagnosis; variant ÷ (variant + HbA2) gives the fraction of erythroid output from edited stem cells. For nuclease programs, which cannot make precise substitutions, the ladder inverts into an *occultation* measurement: indels at *HBD* abolish HbA2, so the fractional drop from the baseline 2.0–3.5% HbA2 reports allele disruption, resolving ~5–8% allele fraction at typical 0.1–0.2% absolute HbA2 precision. Measuring in a reticulocyte-enriched lysate rather than whole blood reports *current* marrow output within 2–3 weeks instead of waiting one 120-day erythrocyte lifespan.

## Physics & Logical Feasibility
Every step uses established mechanisms: base editors perform the exact A→G and C→T transitions needed for the specified codon flips; albumin and globin expression levels and half-lives are standard physiology; electrophoretic resolution of single-charge protein variants is routine clinical chemistry (that is how bisalbuminaemia and HbA2′ are found). The amplification factor is a ratio of concentrations, not a claim about new biology. Critical assumptions, each testable: (1) the charge-variant protein has the same per-allele expression and catabolic rate as wild type, so f tracks allele fraction linearly; (2) the gamma-Poisson exposure model adequately describes LNP or AAV dose heterogeneity across the tissue; (3) co-delivered fiducial gRNAs do not materially alter therapeutic editing beyond the characterised competition term; (4) the one-residue neo-epitope does not provoke clinically relevant immunity at continuous high soluble antigen concentration.

## Implementation Readiness & Key Constraints
Phase 1 (12–18 months, ~$8M): screen 20–40 candidate fiducial substitutions from alloalbumin and benign globin variant catalogues for base-editable codons, HLA-binding risk by in-silico MHC-I/II prediction, and electrophoretic resolution of recombinant standards. Phase 2 (12–24 months): primary human hepatocytes and CD34⁺ cells to measure k₁, k₂, k_t, competition coefficients and the allelic-expression factor; raise anti-variant mAbs; validate MRM peptide assays. Phase 3 (18–30 months): humanised-liver mouse and NHP studies correlating the plasma band ratio against terminal liver-biopsy amplicon NGS — the single decisive experiment. Phase 4: regulatory qualification of the ladder as a pharmacodynamic surrogate. Total well under $200M. The dominant constraint is editor-chemistry matching: nuclease-only programs are restricted to the loss-of-signal channel.

## Utility & Purpose
A district hospital running a $2 electrophoresis gel could answer, three weeks after dosing, whether a patient's liver or marrow was actually edited and roughly at what fraction — the information needed to redose, add a second agent, or stop. Beneficiaries are patients in low- and middle-income countries where in-body sickle cell and metabolic-disease editing is expected to be deployed without biopsy infrastructure or reference sequencing; regulators needing a validated surrogate endpoint; and sponsors who currently cannot distinguish delivery failure from biological non-response, the single most expensive ambiguity in gene-editing development.

## Potential Applications & Impact
Beyond patient monitoring, the ladder is an enabling instrument: it converts every dosed animal and patient into a quantitative delivery assay, letting LNP and capsid engineers rank formulations by *in vivo* per-cell exposure distribution rather than bulk averages. Ripple effects include dose-finding with fewer animals, serial longitudinal readouts replacing terminal biopsies, and post-marketing durability surveillance over decades from archived serum. The design pattern — install a benign, instrument-visible allovariant as telemetry — generalises to any cell therapy needing persistence tracking, and may seed a convention in which somatic therapies carry a standardised, declared "flight recorder" channel.

## Market/Adoption Feasibility
Marginal cost of goods is one or two additional synthetic gRNAs (single-digit percent of drug COGS) and no new device. Adoption friction is regulatory rather than technical: a sponsor must justify two extra on-target edits. Choosing substitutions already carried asymptomatically by thousands of healthy humans, placed in dispensable or charge-tolerant positions, is the key enabler, as is the existing global base of SPEP and haemoglobin HPLC instruments — tens of thousands of units, with sickle-cell programs already running capillary electrophoresis.

## Risk & Counterarguments
Principal risks: immunogenicity against the single-residue neo-epitope (mitigated by HLA screening, flexible-loop positioning, and albumin's tolerogenic high-concentration presentation, but requiring anti-drug-antibody monitoring); imperfect correlation between fiducial and therapeutic loci in cells receiving marginal editor dose (addressed by the conservative ladder design, never by assuming equality); off-target liability of extra gRNAs (requires full GUIDE-seq/ONE-seq nomination per fiducial); and diagnostic confounding — an engineered HBD edit permanently alters HbA2, the clinical marker for β-thalassaemia trait, mandating a patient alert card and registry entry. Ethically, deliberately altering a healthy gene for measurement purposes demands explicit consent framing.

## Open Questions & Future Research Directions
Does a single surface charge change alter albumin's FcRn-mediated recycling enough to bias f? Can three-rung ladders recover the full exposure distribution rather than two moments? Are there secreted fiducial loci for skeletal muscle (e.g., a myokine) and CNS (a CSF-accessible protein) to extend coverage beyond liver and marrow? Can the same ladder be read from dried blood spots for mail-in monitoring? Finally, can fiducials be placed *in cis* with the therapeutic edit, within a single guide's editing window, to eliminate the correlation assumption entirely for base-editing programs?

## Novelty Threshold Justification
**High novelty.** The closest prior art — hLB-001's ALB-2A circulating tag ([link](https://www.nature.com/articles/s41434-026-00609-1)) — is an obligate fusion byproduct of one albumin knock-in architecture, measured by a bespoke ELISA, reporting only on itself. Serum TTR and LDL-C readouts (Intellia, Verve, from recall) work only when the therapeutic target is the biomarker. Surrogate/traffic-light reporter constructs (Kim lab, from recall) operate in transfected cells *in vitro*. No prior art, to my knowledge, discloses deliberately co-installing benign human allovariants as independent fiducials, deliberately detuning their guide activity to form a calibration ladder, inverting that ladder through a gamma-Poisson exposure model to predict therapeutic-locus editing, or reading the result as a band ratio on routine clinical electrophoresis.

## References & Prior Art Checks
- hLB-001 / ALB-2A trial, Nature Gene Therapy 2026: https://www.nature.com/articles/s41434-026-00609-1
- Bisalbuminaemia clinical reviews (benign alloalbumin charge variants on SPEP): https://en.wikipedia.org/wiki/Bisalbuminemia; https://www.hippokratia.gr/images/PDF/12-2/308.pdf
- cfDNA analytical limitations: https://pubmed.ncbi.nlm.nih.gov/35102279/; https://www.biorxiv.org/content/10.1101/2023.01.13.523947.full.pdf
- From recall (not search-verified here): Komor et al. 2016 and Gaudelli et al. 2017 base editors; Richter et al. 2020 ABE8e; Sangamo albumin intron-1 safe harbour ZFN programs; Intellia NTLA-2001 serum TTR pharmacodynamics; benign TTR Thr119Met; δ-thalassaemia and HbA2′ variants.

**Prior art searched:**
1. "co-edited surrogate reporter locus secreted serum protein variant to measure in vivo CRISPR editing efficiency" — *returned no results (blocked by platform safeguards); no data obtained.*
2. "engineered benign albumin charge variant biomarker gene editing patent 'bisalbuminemia' reporter" — top used results: bisalbuminaemia clinical reviews (benign, electrophoretically split albumin); USPTO 10,781,245 "Albumin variants and uses thereof" (recombinant albumin engineering, not editing telemetry).
3. "measuring in vivo gene editing efficiency patient blood cell-free DNA pharmacodynamic biomarker limitations" — top used results: hLB-001/ALB-2A trial report (closest prior art); cfDNA limitation reviews.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/co-installed-benign-alloprotein-edits-for-electrophoretic-readout-of-somatic-edit-fraction)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-co-installed-benign-alloprotein-edits-for-electrophoretic-readout-of-somatic-edit-fraction)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-co-installed-benign-alloprotein-edits-for-electrophoretic-readout-of-somatic-edit-fraction)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Co-Installed-Benign-Alloprotein-Edits-for-Electrophoretic-Readout-of-Somatic-Edit-Fraction.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Co-Installed-Benign-Alloprotein-Edits-for-Electrophoretic-Readout-of-S.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Co-Installed-Benign-Alloprotein-Edits-for-Electrophoretic-Readout-of.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1NZoOLYJXlztJmCQnQEXQUOQeW1525hg_FAATPePbSM)
- [View Implementation Guide on Arweave](https://arweave.net/2yxRlPxnssUSc11VebhUZmsn3dnh3Nr0lr1-V6i8Ynw)

**Suggested Citation:**
> Unpatentable.org (2026). *Co-Installed Benign Alloprotein Edits for Electrophoretic Readout of Somatic Edit Fraction.* Defensive Publication Series.
> https://unpatentable.org/innovation/co-installed-benign-alloprotein-edits-for-electrophoretic-readout-of-somatic-edit-fraction

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Gene Editing",
  "published": "2026-12-27",
  "arweave_main_tx": "1NZoOLYJXlztJmCQnQEXQUOQeW1525hg_FAATPePbSM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "2yxRlPxnssUSc11VebhUZmsn3dnh3Nr0lr1-V6i8Ynw",
  "value_unlocked": "$186B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
