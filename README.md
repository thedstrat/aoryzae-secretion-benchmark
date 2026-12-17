# aoryzae-secretion-benchmark

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22288125.svg)](https://doi.org/10.5281/zenodo.22288125)

A curated dataset of published *Aspergillus oryzae* secretion-engineering experiments, pairing genetic interventions with measured protein-production outcomes for benchmarking secretion-aware and strain-engineering models.

### Research coverage

![Experiments per gene-editing strategy and protein produced](figures/research_coverage.png)

### Reported protein-production improvements

![Fold change in target-protein output by gene-editing strategy](figures/production_improvements.png)

Each dot represents a reported change relative to its experimental control. Results across different proteins and conditions are not necessarily directly comparable.

Source code for both charts: [`notebooks/overview_visual.ipynb`](notebooks/overview_visual.ipynb).

## Background

*Aspergillus oryzae* is a filamentous fungus, long used to make sake, soy sauce, and miso. It is an industrial host for protein production because it secretes efficiently, exporting proteins through its cell wall into the culture liquid where they can be recovered. Inserting the gene for a foreign protein makes the fungus manufacture and export it.

The difficulty is that the pathway is tuned for the fungus's own proteins. A foreign protein can be degraded by native proteases, misrouted to the vacuole for disposal, or limited by the cell's capacity to fold it. Host engineering addresses this: delete a protease, shut off a degradation route, change how the product gene is expressed, then measure the effect on yield.

This dataset collects those experiments from the literature, pairing each genetic change with its measured production outcome and the control strain that outcome should be read against. The protein being produced is referred to throughout as the **cargo**, standard usage for anything moved through the secretory pathway; the cargoes here include chymosin, human lysozyme, and AmyB-EGFP (a fluorescent reporter fused to the native alpha-amylase carrier), among others listed in the `cargo` column of `experiments.csv`. Every value is traceable to the figure or table it came from, and effects on the organism are recorded alongside yield, since an edit that raises production while impairing growth or sporulation carries a real cost.

### Table structure

```
studies.csv                 one row per published paper
└── experiments.csv         one row per experiment in that paper
    ├── experiment_genes.csv    which genes it changed, and how
    └── outcomes.csv            one row per measurement
```

Each level joins to the one above it by ID: an experiment names its `study_id`, and gene and outcome rows name their `experiment_id`.

## What's in data/

The `data/` directory contains four CSV tables, populated incrementally as papers are curated.

### `studies.csv`

One row per published paper.

| Column | Meaning |
| --- | --- |
| `study_id` | Unique identifier for the study. |
| `title` | Paper title. |
| `authors` | Paper authors. |
| `year` | Publication year. |
| `journal` | Journal that published the paper. |
| `doi` | Digital Object Identifier for the paper. |
| `pmid` | PubMed identifier for the paper. |
| `pdf_url` | Direct link to the article PDF, where a stable official publisher or repository link exists. |
| `summary` | Plain-English overview of what the paper did and what it found, written for someone who has never read it and may have no biology background. Two to four sentences, 700 characters at most, explaining unfamiliar terms as it goes and keeping demonstrated results distinct from proposed explanations. It names no yields, fold changes or concentrations, which belong in `outcomes.csv`; structural counts, such as how many genes a paper tested, are fine. It describes the publication, never how far its curation has got. |
| `notes` | Facts about the paper as a whole, recorded once here instead of repeated on every experiment row. Anything that varies between the experiments within a paper belongs on the experiment row instead. Technical curation detail rather than an overview: measurement caveats, strain lineage, contradictions in the source. The plain-English overview is `summary`. |

### `experiments.csv`

One row per experiment. An experiment is one comparison: a genetic change, tested with one cargo, against one control strain, under one set of growth conditions. Change any of those four and it is a separate experiment.

Repeating the same comparison is not. Labs usually build several strains carrying the identical edit and measure each, to confirm a result is not an accident of where the DNA inserted. Those are multiple rows in `outcomes.csv` under one experiment, told apart by `strain`.

| Column | Meaning |
| --- | --- |
| `experiment_id` | Unique identifier for the experiment. |
| `study_id` | Study that reports the experiment. |
| `edited_parent_strain` | The strain that the modified production strain was built directly from. Strains are constructed in lineages, each edit made on top of an earlier strain, so this records the immediate predecessor rather than the original wild isolate. |
| `control_strain` | The strain the modified one was measured against. |
| `edited_genes_vs_control` | The genes this experiment edited relative to its control, joined by `; ` in the order they appear in `experiment_genes.csv`, e.g. `nptB; dppIV; dppV`. Each gene is listed once however many edit rows it has, and every edit type is included, not only deletions. `TODO` where the experiment has no gene rows or one of their `gene_name` values is missing, since an empty cell would read as "edited nothing". |
| `cargo` | The protein the fungus was engineered to produce and secrete ("cargo" is standard usage for anything moved through the secretory pathway). |
| `construct` | The DNA design used to express the cargo, written as the paper writes it: the promoter, any carrier protein the cargo is fused to, the cleavage site, the terminator, and the selection marker. |
| `conditions` | How the fungus was grown, one string in fixed order: medium, starting pH (with the pH it drifted to, if reported), volume, temperature, inoculum, duration. Production numbers only compare between strains grown the same way. `5x DPY, pH 5.5 (5.3 by d4), 20 mL, 30C, 2e5 conidia, 3-6 d` reads as: five-times-strength DPY broth, pH 5.5 falling to 5.3 by day 4, 20 mL, 30 degrees C, inoculated with 200,000 spores, sampled days 3-6. |
| `culture_format` | The kind of vessel the culture was grown in: `microplate`, `flask` or `bioreactor` where the paper names one for that experiment, `not_reported` where it has been read and names none, `TODO` where it has not been settled. Values and the difference between the last two are in the table below. Never read off a working volume, agitation speed, medium or laboratory convention, however strongly they hint, and never borrowed from another experiment in the same paper; those details stay in `conditions`. Matching formats do not make two experiments comparable, because working volume, oxygen transfer, agitation, duration, medium and feeding mode still differ between them. What this column does is mark when two numbers came out of different *kinds* of vessel, which is a gap no fold change absorbs. |
| `host_effect` | Reported qualitative effect of the intervention on the fungus itself, such as growth, sporulation, or morphology. Kept to a short standard value so the column can be filtered: `no_reported_defect`, `conidiation_impaired`, `conidiation_reduced`, `conidiation_largely_restored`, `alkaline_growth_defect`, `cell_wall_weakened`, `not_reported`. Numeric phenotype measurements belong in `outcomes`. |
| `notes` | Experiment-specific caveats or context needed to interpret the result. Facts that apply to the whole paper live in `studies.csv` `notes` instead. |

`experiment_genes.csv` is the source of truth for gene edits. `edited_genes_vs_control` in `experiments.csv` is a generated summary of the edits that differ from the experiment's control, not the strain's full genotype. Regenerate it with `scripts/build_edited_genes.py` after changing experiments or gene-edit rows; never edit it by hand.

The `host_effect` values:

| Value | Meaning |
| --- | --- |
| `no_reported_defect` | The paper reports normal growth, morphology, or another relevant lack of impairment. It does not mean every possible phenotype was tested. |
| `conidiation_impaired` | Conidia (spore) formation was markedly reduced. |
| `conidiation_reduced` | Conidia formation was affected, but the strain still produced some. |
| `conidiation_largely_restored` | Conidia formation returned to near control levels. |
| `alkaline_growth_defect` | Unable to grow under the tested alkaline conditions. |
| `cell_wall_weakened` | Measurably more sensitive to agents that attack the cell wall. |
| `not_reported` | The paper reports no relevant host phenotype. Host effects are never inferred. |

The `culture_format` values:

| Value | Meaning |
| --- | --- |
| `microplate` | Wells on a plate. |
| `flask` | A shake flask. The capacity, where the paper gives one, goes in `conditions` and is never carried over from another experiment. |
| `bioreactor` | A stirred, instrumented vessel, including one its paper calls a fermentor. |
| `not_reported` | The paper's methods, results and figure captions have been read for this experiment and identify no production vessel. Not a claim that the culture had no vessel, and not a format: two `not_reported` rows do not match each other. |
| `TODO` | Not established: the source has not been checked, could not be obtained, is ambiguous, or needs further verification. Two `TODO` rows do not match each other either. |

The split between the last two is the same one `outcomes.value` draws between blank and `TODO`: `not_reported` records that somebody looked and the paper is silent, `TODO` records that the question is still open. Only a named production vessel earns one of the first three. Assay plates, microscopy dishes and the vessels used to process samples are not production vessels, so a paper mentioning those still reads `not_reported` unless it names the vessel the culture itself grew in.

Where a fact belongs:

| The fact | Goes in |
| --- | --- |
| A numeric phenotype measurement | `outcomes.csv` |
| A qualitative host phenotype | `experiments.csv` `host_effect` |
| Interpretation or a caveat for one experiment | `experiments.csv` `notes` |
| A fact or caveat shared across a paper's experiments | `studies.csv` `notes` |
| A plain-English account of what a paper did and found | `studies.csv` `summary` |

Reading one row: `JIN2007_TPPA_PEPE` expressed human lysozyme in strain `NA-2L-peE10`, measured against control `N-2L`. Both strains carry the same cargo construct and were grown the same way, so the difference between them is attributable to the gene edits, which are listed in `experiment_genes.csv`.

### `experiment_genes.csv`

One row per gene edit in an experiment; an experiment with several edited genes has several rows.

| Column | Meaning |
| --- | --- |
| `experiment_id` | Experiment in which the gene was edited. |
| `gene_id` | Stable database identifier for the gene, which stays valid even if naming conventions change. `TODO` where it has not been looked up yet. |
| `gene_name` | The name the paper uses for the gene, e.g. `Aoatg1`. |
| `gene_role` | Why the researchers touched this gene: the strategy the edit belongs to. Values below. |
| `edit_type` | The kind of edit, using the paper's own term. Values so far:<br>• `disruption`: the gene is broken so it no longer functions.<br>• `promoter_replacement`: the native promoter is swapped for a controllable one, leaving the gene intact. In `PAoatg1::pyrG-PthiA::Aoatg1`, thiamine-repressible `PthiA` replaces the `Aoatg1` promoter, with `pyrG` for selection. Yoon 2013 used this because deleting autophagy genes impaired conidia formation.<br>• `deletion`: the gene is removed, using the paper's own term where it says deletion rather than disruption.<br>• `overexpression`: an extra copy of the gene is added under a strong promoter, leaving the native copy in place. `PANCHANAWAPORN2026` integrates a second copy of a trafficking gene driven by `PAoubi`. Not the same as `promoter_replacement`, which swaps the promoter of the single native copy.<br>• `knockdown`: the gene's expression is suppressed without the gene itself being altered, as with RNA interference. `NEMOTO2009RNAI` silences the three alpha-amylase genes with a hairpin RNA against `amyB` exon 9. Silencing is partial rather than complete, so a knockdown strain still makes some of the protein, unlike a `deletion` or `disruption`.<br>• `point_mutation`: one or a few bases of the gene are changed, leaving it in place and full length. `JIN2016` carries a single amino-acid substitution, G267R, in `autA`, found by comparing the genomes of a high-producing mutant and its parent. Unlike a `deletion` or `disruption`, the protein is still made, so a point mutation can alter what it does rather than only remove it. |
| `edit_notation` | The genetic change written exactly as the paper reported it, e.g. `ΔAosedD::pyrG`. By convention Δ means the gene was removed or broken, and `::` introduces what was put in its place, usually a marker gene used to confirm the edit worked. |

These rows list only what changed, not the strain's full genotype. A gene appears here when the modified strain has that edit and its control does not. `YOON2011_P10_CHY` lists five genes, but that strain carries ten deletions; the other five are in its control strain too, so they are not what the fold change measures.

This is what makes `vs_control` meaningful: everything else is held constant, so the change is attributable to the genes listed here.

For a strain's full genotype, see the strain table in the source paper. `edited_parent_strain`, `control_strain`, and `studies.csv` `notes` carry the lineage you need to read a result.

The `gene_role` values:

| Value | Meaning |
| --- | --- |
| `remove_protease` | Delete enzymes that chew up the product. |
| `fix_misrouting` | Stop the product being sent to the vacuole for disposal. Also covers edits that release a product held back in the ER: `HOANG2015` deletes cargo receptors that retain the carrier fusion there, which is misrouting in the same sense even though nothing reaches the vacuole. |
| `block_autophagy` | Shut down autophagy, the cell's bulk recycling route, which delivers misfolded secretory proteins from the ER to the vacuole for destruction. |
| `enhance_trafficking` | Add more of the machinery that moves cargo along the secretory pathway, so vesicles carry protein out faster. Additive, unlike `fix_misrouting`, which removes a step that sends the product the wrong way. |
| `reduce_competition` | Make less of the fungus's own secreted protein, so more capacity is free for the product. A label for the strategy the edit belongs to, not a claim that competition for secretory capacity was shown to be the mechanism. |
| `improve_folding` | Help the cell fold the extra protein correctly, or handle the stress when it can't. |
| `change_shape` | Alter hyphal shape, branching, cell wall, or broth thickness. |
| `target_regulator` | Hit one controller gene that turns many genes up or down at once, instead of editing them individually. |
| `design_the_construct` | Change how the product gene is expressed (promoter, signal peptide, carrier fusion, insertion site) rather than editing a host gene. |
| `unknown` | Found by screening or mutagenesis; the mechanism is not established. |

Reading one row: `JIN2007_TPPA_PEPE | AO090011000235 | tppA | remove_protease | disruption | ΔtppA::argB` says that experiment broke the protease gene `tppA`, replacing it with the `argB` marker. That experiment has a second row for `pepE`, because both genes were disrupted in the same strain and measured together.

`gene_role` is the only field here that is our judgment rather than a transcription. The papers do not label their work this way. It exists so the dataset can be grouped by what kind of thing was tried, showing what the field has and has not attempted. Ignore the column if you disagree with a call; nothing else depends on it.

### `outcomes.csv`

One row per measured result for one experimental arm or strain.

| Column | Meaning |
| --- | --- |
| `outcome_id` | Unique per row, formatted `{study_id}_{3-digit sequence}`. |
| `experiment_id` | Which experiment this measurement belongs to. |
| `strain` | The exact strain that produced this measurement. |
| `arm` | Which side of the comparison this row is: `control` (the unedited reference strain) or `modified` (the strain carrying the edit). |
| `value` | The number reported. |
| `unit` | What the number is measured in. Kept to a declared set, because a fold change is only comparable to another one in the same unit: `mg/L` (mass concentration, including an activity the authors converted to one), `U/mL` (enzyme activity), `% of control` (relative band or signal intensity), `AU` (arbitrary fluorescence units). Adding one is a maintainer decision, like the vocabularies above. |
| `measured_what` | What this row measured: secreted yield, growth, broth viscosity, spore formation. Free text rather than a fixed vocabulary, because papers measure different things; it is also what you filter on to separate the production result from the side effects. |
| `vs_control` | How this value compares to its control, as a multiple. `2.9x` means 2.9 times what the control produced; the control's own row is `1.0x` by definition. This is the column most benchmarks care about, since fold-change over control survives differences in assay and culture setup better than raw values do. |
| `day` | Timepoint the value was taken at. Blank where the source reports none, as in `ANTONIEL2026`, whose figures give no timepoint in the text or the legends; `TODO` only where the source does give one that has not been read yet. |
| `assay` | The method used. Activity-based assays measure only correctly folded, functional protein, so a mg/L value derived from activity is not directly comparable to one measured by mass. |
| `source_ref` | The figure, table, or section the value came from. Required on every row. |
| `notes` | Caveats needed to read the value correctly. |

Reading one row: `78.0 | mg/L | Highest secreted CHY yield reported | 2.9x` means the strain reached a maximum chymosin yield of 78.0 mg/L, 2.9 times what its control produced.

`vs_control` is only comparable within a unit, and within a culture format. A fold change is a ratio of two numbers in the same `unit`, measured by the same `assay`, so it carries that measurement's meaning with it: a `1.97x` on `AU` reporter fluorescence says the signal doubled, not that twice as much protein was secreted, and it cannot be ranked against a `1.3x` on an `mg/L` titer. Check `unit` before comparing or averaging fold changes across rows, and check `experiments.culture_format` too: a titer from a fed, aerated bioreactor and one from a static microplate well are not two readings of the same quantity.

Matching units and known formats are necessary but not sufficient. They rule out the coarsest mismatch; working volume, oxygen transfer, agitation, duration, medium and feeding mode still differ, so two rows agreeing on both are still not interchangeable. And an unknown format is not a match: two `not_reported` values, or two `TODO` values, say nothing was established about either vessel, not that the two vessels were alike. A format-matched analysis has to exclude them rather than group them, which is why they are two distinct values and not one empty cell.

One row = one measurement. A strain with both a yield and a growth measurement gets two rows, distinguished by `measured_what`, never one row holding two values. No column flags which rows are "the result" and which are side effects; `measured_what` already says what each measured.

Most assays here are activity-based (`milk-clotting assay` for chymosin, `lysozyme activity assay` for lysozyme, `alpha-amylase activity assay` for native amylase): they measure what the protein *does* and convert that to a concentration. Activity counts only protein that folded correctly, so a `mg/L` from activity is not interchangeable with one measured by mass. Check `assay` before comparing across studies. (`JIN2007` converted using the activity of pure human lysozyme, 100,000 U/mg.) `HOANG2015` is the exception: its AmyB-EGFP rows come from immunoblot densitometry, which measures band intensity relative to a control rather than an absolute amount, hence the `% of control` unit. `NEMOTO2009RNAI` reports its native alpha-amylase measurements as enzyme activity in `U/mL` straight from an assay kit, with no conversion to a concentration offered, so those rows carry activity units and cannot be compared against an `mg/L` titer. Two other units appear. `PANCHANAWAPORN2026` reads a fluorescent reporter directly off the culture liquid on a plate reader (`Extracellular GFP fluorescence`, `fluorescence assay (485/535 nm)`), which gives a signal in arbitrary units, `AU`: comparable between strains read on the same instrument, but not a protein amount and not convertible to one. The same paper measures its real cargo by antibody instead (`Secreted kappa-casein concentration`, `kappa-casein ELISA`), which is a mass concentration in `mg/L` and counts protein whether or not it folded correctly, unlike the activity assays above. `ANTONIEL2026` normalizes every cargo measurement to total secreted protein and plots the result as a percentage of its control, so those fold changes are ratios of ratios. One can rise because the cargo went up or because total protein went down, which is why the Bradford `mg/L` rows holding the denominator are curated alongside them.

### IDs

| ID | Format | Example |
| --- | --- | --- |
| `study_id` | `{FIRSTAUTHOR}{YEAR}`, uppercase | `ZHU2012` |
| `experiment_id` | `{study_id}_{label}` | `ZHU2012_CHY` |
| `outcome_id` | `{study_id}_{3-digit sequence}` | `ZHU2012_001` |

An `experiment_id` is the study name plus a short label, as in `ZHU2012_CHY`. The label means different things in different studies:

| Example | The label names | Because that study varied |
| --- | --- | --- |
| `ZHU2012_CHY` | the cargo (chymosin) | one gene, two cargoes |
| `JIN2007_PEPA` | the gene (`pepA`) | one cargo, several genes |
| `JIN2007_TPPA_PEPE` | both genes, joined | two genes disrupted in one strain |
| `YOON2013_AOATG1_DELETED` | the gene and the edit | four genes, each edited two ways |

`YOON2013` needs both halves because it tested every gene twice. `_DELETED` is the gene removed outright. `_REPRESSIBLE` leaves the gene in place but swaps its promoter for one that shuts off when thiamine is added, so expression can be turned down instead of eliminated. The authors did this because deleting these genes raised chymosin yield but severely impaired spore formation; the switchable version was built to recover sporulation, which it did for some of the four genes better than others.

## Ingestion notes

The rules followed when curating a paper into these tables. They are worth reading before using the data, since they determine what is present and what is deliberately absent.

- **Record what the paper says**, not what the authors appear to mean. Where a paper contradicts itself, both versions are recorded and the conflict noted rather than resolved by guesswork.
- **Every number cites its source.** Each outcome row names the figure, table, or section it came from, so any value can be checked against the paper.
- **A measurement needs a comparison to earn a row.** A number from a named strain, plus a control to read it against. Statements with no number ("grew normally", impaired sporulation with no counts) cannot form a row, so where they describe an effect on the organism they go in `host_effect` instead. The test is whether the paper measured against a control, not whether the finding is interesting.
- **`notes` carries the caveats.** What a value can and cannot be compared against, unverified strain or construct details, contradictions in the source, and evidence explaining why a yield moved. Facts already held in another column are not repeated here, and a caveat that applies to a whole paper is written once in `studies.csv` `notes` rather than on each of its experiment rows.
- **Results a paper cites from elsewhere get no row.** They are curated from the original publication or skipped, so that every value traces to the paper that reported it.

`CURATION_RULES.md` is the long version: the checklist someone works through when adding a paper, including how to tell one experiment from two and when to leave a number out rather than estimate it.

`docs/` holds verification logs: a record of what was checked against the primary sources, for fields where the CSV cell alone does not show whether anybody looked. [`docs/culture_format_verification.md`](docs/culture_format_verification.md) is the log for `culture_format`.

## Notebooks: explore the data

`notebooks/explore.ipynb` is a read-only tour of the four tables: what the field has tried, whether a gene has been knocked out before, experiments that changed more than one gene, and effect sizes by strategy. It also spells out what the dataset cannot answer yet. Needs pandas.

`notebooks/overview_visual.ipynb` draws the two charts at the top of this page and writes them to `figures/research_coverage.png` and `figures/production_improvements.png`. Re-run it after curating a paper and the charts pick the new rows up. Needs pandas, matplotlib, and seaborn.

## Validating the data

`python scripts/validate_data.py` checks that:

- IDs are unique within each file
- references between files point at rows that exist
- `source_ref` and `arm` are filled in on every outcome row
- `culture_format` holds one of the five declared values on every experiment row, blank included as a failure
- every experiment has at least one gene row and one outcome row
- `edited_genes_vs_control` in `experiments.csv` still agrees with `experiment_genes.csv`

`python scripts/build_edited_genes.py` rebuilds that column from `experiment_genes.csv`, which is what to run when the check above fails.

## Backlog

### Deferred by decision

- Construct interventions — signal peptides and carrier fusions. Design settled: three columns on experiments plus experiment_constructs.csv.
- Time-series data — time_course JSON column, designed but shelved. Revisit if a modeller needs rates rather than endpoints.

### Other host organisms

- K. phaffii (Pichia) — biggest secretion literature; only host with an existing model to validate against.
- T. reesei — the only host with real ovalbumin work.
- A. niger — closest biologically; its protease knowledge is known not to transfer, which is the reason to curate both.
- S. cerevisiae — pcSecYeast's own organism.

### Papers to assess

- Huang 2026 (chsY) — morphology edit, 52% more lipase. In studies.csv, not curated.
- Kitamoto 2015 — in scope, identifiers unverified.
- Arnau/Hansen 2025 — host edits behind the GRAS beta-lactoglobulin strain.
- Chutrakul 2025 (AoprtR), Maruyama 2008 — both need a scope check before curating.
- 21st.BIO patent WO2025133003A2 — needs a patent source type first.
- Susukida 2026 (rolA hydrophobin) — in studies.csv, not curated.

### Expand explore.ipynb

- Rank edits by fold change, filtered to one cargo and one unit.
- Compare each edit against what it was measured against, so increments on already-improved strains are visible.
- Show edits tested on more than one cargo, with the result for each.
- Show yield gains next to host damage.
- List combination results next to their single edits.
- Filter by growth conditions, pH especially.
- Coverage summary: which mechanisms, cargo and hosts are thin or missing.
- Flag studies with no curated experiments yet.

### Data quality

- Resolve the Yoon 2013 control strain contradiction.
- Fix Yoon 2013 "(max)" notes that should say day 4.
- Check Hoang control rows that may duplicate one measurement.
- Digitize Kimura Fig. 4 and Panchanawaporn Fig. 3 in WebPlotDigitizer.
- Decide how to mark measurement basis (absolute vs normalized).
- Optional: batch-fill gene_id locus tags against FungiDB.
- Optional: validator checks for the mechanical rules the curation doc delegates to it.

## Citation

If you use this dataset, please cite it:

> Delistraty, J. (2026). A. oryzae secretion-engineering benchmark (v0.2.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.22288125

Please also cite the original papers the data comes from. They are listed with DOIs in `data/studies.csv`.

## License

The data is released under [CC0 1.0 Universal](LICENSE): it is factual information taken from published papers, free for anyone to use for any purpose. Please cite the original papers, which are all listed in `studies.csv`.
