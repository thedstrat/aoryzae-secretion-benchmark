# Verification log: `culture_format`

What was checked against the primary sources when
`experiments.culture_format` was filled in, and on what evidence.

The column exists because a fold change carries its vessel with it, and a
CSV cell cannot show whether anybody went and looked. `not_reported` is a
claim that someone read the paper and it names no production vessel; this
file is where that reading is recorded, so the claim can be checked or
overturned.

**Status: AI-assisted primary-source review, pending independent human
verification.** The entries below were produced by reading the published
papers rather than by inference from the dataset, but they have not been
confirmed by a second human reader. Every one is a candidate for
re-checking, not a settled fact. Supplementary files, author
correspondence and non-English material were not reviewed exhaustively,
so a vessel stated only in a supplement would currently read
`not_reported` here. A corrected entry is an ordinary outcome of this
log working, not a defect in it.

Each entry names the study, the experiments it covers, the value
recorded, where in the source the question was settled, and what the
source actually says. DOIs are the ones in `data/studies.csv`.

## Rules applied

Taken from `CURATION_RULES.md` Rule 6 and restated here, because they
are what the entries below mean:

- A vessel has to be named for the production culture itself. Working
  volume, agitation speed, medium, feeding mode and laboratory
  convention establish nothing.
- A vessel named for a different experiment in the same paper does not
  transfer, and neither does its capacity.
- Assay plates, microscopy dishes and sample-processing vessels are not
  production vessels.
- `not_reported` means reviewed and silent. `TODO` means not yet
  established — unchecked, inaccessible, ambiguous, or needing further
  verification.
- Neither `not_reported` nor `TODO` is a format, so two of them do not
  match each other in a format-matched comparison.

## Formats verified from the source

### KIMURA2008 — `flask`

- Experiment: `KIMURA2008_NPTB_HLY`
- DOI: 10.1271/bbb.70582
- Source: Materials and Methods, "Strains, media, and culturing
  conditions"; Fig. 4.
- Evidence: the authors describe inoculation into flasks holding 100 mL
  of medium, and the human lysozyme production control is described as
  inoculated by that same protocol. Flask capacity is not stated and was
  not inferred; `conditions` records the 100 mL working volume and says
  the capacity is not reported.

### MIYAZAWA2019 — `flask`

- Experiments: `MIYAZAWA2019_AGS_CUTL1`, `MIYAZAWA2019_GAG_CUTL1`
- DOI: 10.3389/fmicb.2019.02090
- Source: Materials and Methods, general cultivation conditions;
  production methods and Fig. 9.
- Evidence: the authors state that YPM medium was used for flask culture
  to evaluate recombinant cutL1 production, and the production methods
  and Fig. 9 tie that cultivation to both curated experiments. The
  200-mL flask capacity belongs to this paper's separate YPD growth
  experiment and was not borrowed; `conditions` records 50 mL with the
  capacity marked not reported.

## Formats already recorded, reviewed and left unchanged

Fifteen values predate this audit and none was altered: the five
`PANCHANAWAPORN2026` flask rows, `NAKAJIMA2006_HACA_NCL`, the three
`YAVER2000` rows (`microplate`, `flask`, `bioreactor` for the plate,
flask and fermentor arms the paper separates), the three `MIYAZAWA2016`
flask rows, and the three `ICHIKAWA2022` bioreactor rows.

One is worth recording explicitly:

### NAKAJIMA2006 — `flask`, retained

- Experiment: `NAKAJIMA2006_HACA_NCL`
- DOI: 10.1128/AEM.72.5.3716-3723.2006
- Source: Materials and Methods; Fig. 2.
- Evidence: both cultivation protocols the paper documents use flasks
  (20 mL in 100-mL flasks for screening, 150 mL in 500-mL flasks for
  large scale), so the vessel type holds whichever applies to Fig. 2.
  Which of the two Fig. 2 used is unresolved, which is why `conditions`
  carries both and marks volume and inoculum `TODO`. The open question
  is the volume, not the vessel.

## Reviewed, no production vessel identified

For each study below the methods, results and figure captions were read
for the curated experiments and no production vessel is named. These
carry `not_reported`. Working volumes, pH values and agitation speeds
appear in several of them and were deliberately not treated as evidence
of a vessel.

| Study | Experiments | DOI |
| --- | --- | --- |
| ZHU2012 | `ZHU2012_CHY`, `ZHU2012_HLY` | 10.2323/jgam.58.199 |
| YOON2010 | `YOON2010_CHY`, `YOON2010_HLY` | 10.1128/AEM.03087-09 |
| JIN2007 | `JIN2007_PEPA`, `JIN2007_PEPE`, `JIN2007_ALPA`, `JIN2007_TPPA`, `JIN2007_PALB`, `JIN2007_TPPA_PEPE`, `JIN2007_TPPA_PALB` | 10.1007/s00253-007-1088-4 |
| YOON2013 | `YOON2013_AOATG1_DELETED`, `YOON2013_AOATG4_DELETED`, `YOON2013_AOATG8_DELETED`, `YOON2013_AOATG13_DELETED`, `YOON2013_AOATG15_DELETED`, `YOON2013_AOATG1_REPRESSIBLE`, `YOON2013_AOATG4_REPRESSIBLE`, `YOON2013_AOATG8_REPRESSIBLE`, `YOON2013_AOATG15_REPRESSIBLE` | 10.1371/journal.pone.0062512 |
| YOON2011 | `YOON2011_P7_CHY`, `YOON2011_P9_CHY`, `YOON2011_P10_CHY`, `YOON2011_P10_HLY` | 10.1007/s00253-010-2937-0 |
| HOANG2015 | `HOANG2015_AOVIP36_CHY`, `HOANG2015_AOEMP47_CHY`, `HOANG2015_AOVIP36_AMYB_EGFP`, `HOANG2015_AOEMP47_AMYB_EGFP`, `HOANG2015_AOVIP36_OE_EGFP`, `HOANG2015_AOEMP47_OE_EGFP` | 10.1128/AEM.02133-14 |
| ZHU2013 | `ZHU2013_AOSEDD_CHY`, `ZHU2013_AOSEDD_HLY`, `ZHU2013_AOVPS10_CHY`, `ZHU2013_AOVPS10_HLY`, `ZHU2013_ADD_AOSEDD_CHY`, `ZHU2013_ADD_AOSEDD_HLY` | 10.1007/s00253-013-4795-z |
| YOON2009 | `YOON2009_P5_CHY` | 10.1007/s00253-008-1815-5 |
| NEMOTO2009RNAI | `NEMOTO2009RNAI_CHY` | 10.1271/bbb.90177 |
| JIN2016 | `JIN2016_AUTA_MUTANT`, `JIN2016_AUTA_DELETION` | 10.1007/s00253-016-7714-2 |
| ANTONIEL2026 | `ANTONIEL2026_MSNA_CAZY`, `ANTONIEL2026_MSNA_ABFA`, `ANTONIEL2026_CRZA_CAZY` | 10.1186/s12934-026-02975-2 |
| NEMOTO2009AUT | `NEMOTO2009AUT_TPPA_PEPE_CHY` | 10.1007/s00253-008-1851-1 |

Forty-four experiments across twelve studies.

Two of these papers come from the same group and year as papers that do
name a vessel, which is exactly the inference the column is built to
refuse: `NEMOTO2009AUT` and `NEMOTO2009RNAI` stay `not_reported`
whatever their sibling papers say.

## Reading this file against the data

```
flask         13    microplate      1    TODO     0
bioreactor     4    not_reported   44    total   62
```

An entry here and the CSV disagreeing means one of them is stale. The
CSV is what the validator checks; this file is what says why the CSV
holds what it does. Fix both.
