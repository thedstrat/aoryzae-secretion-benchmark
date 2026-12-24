# Curation rules: A. oryzae secretion benchmark

## Three gates, before anything else

Answer in order. If a paper fails any gate, STOP. Immediately tell the user which gate failed. Do not produce rows.

1. **Does it measure a secreted protein?** Name the measurement and the
   table or figure. Morphology, viscosity, growth and gene expression
   don't count. A result showing no improvement still passes, as long
   as the measurement exists.
2. **Is there a control to read it against?** Name the control strain.
3. **Is the intervention a host-gene edit?** Deletion, disruption,
   promoter replacement, overexpression, knockdown or point mutation.
   Changes to the expression construct alone (signal peptide, carrier,
   promoter, codon optimization) and pure process optimization are out
   of scope for now. A paper testing both is in scope for its host-gene
   arms only.

Output one of these first, before any other text:

    SCOPE: IN — <measurement, where it appears, control strain>
    SCOPE: OUT — <which gate failed>

Example failure: Müller 2003 deleted two chitin synthase genes and
measured morphology and viscosity. Native amylase was roughly
unchanged and no heterologous protein was tested. Fails gate 1.

Use these when adding or revising a curated study.

Mechanical conventions (formats, vocabularies, referential integrity) are
enforced by `scripts/validate_data.py`, not restated here. This document
covers judgment only.

### Tag excluded construct work

When a paper passes the gates but also tested a cargo-construct variable,
record it in `studies.notes` in this exact form, so it can be found later
with a plain text search:

    EXCLUDED_CONSTRUCT:<TYPE>: <short description> [<source location>]

The types:

    SIGNAL_PEPTIDE
    CARRIER_FUSION
    CLEAVAGE_LINKER
    CODON_OPTIMIZATION
    PROMOTER
    TERMINATOR
    COPY_NUMBER
    INTEGRATION_SITE
    PLASMID_RATIO
    CONSTRUCT_ARCHITECTURE

One tag per type. Leave the bracket off where the location is not
established, and do not guess a figure.

**Tag a variable the paper changed and evaluated, not a component it
merely used.** Nearly every paper here builds on an AmyB carrier fusion.
That is the shared baseline, not an experiment, and it gets no tag. Tag a
carrier fusion only where the paper compared it against something else.

A result counts whether or not it is a number. "Correctly assembled
heterodimer only at a 1:5 plasmid ratio" is as much a finding as a fold
change, and either is worth tagging.

Changing how a *host* gene is expressed is a host-gene intervention, not
construct work. `hacA` overexpression is curated as an edit and gets no
tag.

Add a tag to what the note already says. Never drop a scientific caveat
to make room for one.

A paper carrying no tag has not been shown to be free of construct work;
it may simply not have been looked at. Absence of a tag is not a review.

Example:

    EXCLUDED_CONSTRUCT:CLEAVAGE_LINKER: Added a triglycine linker after
    the KEX2 cleavage site to improve processing [Table 1; Fig. 1;
    Results].

Process work is out of scope under the same gate, and gets its own family
in the same form:

    EXCLUDED_PROCESS:<TYPE>: <short description> [<source location>]

The types:

    MEDIUM
    PH
    TEMPERATURE
    FEED_RATE
    CULTURE_SCALE
    INOCULUM

The same restriction applies. Tag a condition the paper varied and
compared, not one it simply grew everything in. A process result can
dwarf every gene edit in the dataset, which is the reason to record it
rather than leave it out.

---

## Rule 0: read the files first

Do not write a row from memory, from a summary, or from a previous
session. Those have been wrong before and reached the dataset.

Before drafting anything, read and quote back:

- the header row of all four CSVs in `data/`
- every distinct value currently in `arm`, `host_effect`, `gene_role`,
  `edit_type`, `unit`, `measured_what`
- one complete worked example across all four tables

**If you cannot read the repo, stop and say so. Do not output rows.**

Where this document and the files disagree, the files win, including
about this document.

---

## Research integrity

The objective is an accurate, representative dataset, not one that
supports a hypothesis or maximizes the number of positive
interventions.

**Search neutrally.** Never put an expected fold change, effect
direction or conclusion into a search query. Search by organism, gene,
intervention, protein and method. A query written to find a result
will find it.

**Apply the gates blind to the outcome.** Eligibility turns on whether
a secreted protein was measured against a control, never on which way
the number went or how useful the result would be. Do not loosen a
gate for a striking finding or tighten it against an inconvenient one.

**Anchor on schema, never on findings.** Reuse existing vocabulary
values, identifier patterns and `measured_what` strings so rows stay
comparable (Rule 6). Do not let a gene's effect in an earlier paper,
or what the biology predicts, shape what you extract from a new one. A
gene that raised production in one study is not expected to in the
next.

**Audit for completeness before finalizing.** Reconcile the draft rows
against every eligible arm and outcome in the paper. State which arms
were left out and why, and name any supplementary material you could
not reach. An eligible arm silently dropped is as much an error as a
wrong number.

Rules 8, 10, 11 and 13 carry the rest: never fill a missing value from
plausibility, keep null and unchanged results, mark what is unreadable
rather than guessing it, and check every number against the source
rather than a search snippet or a summary.

---

## Rule 1: does this paper belong here?

This is a small, trustworthy benchmark of how engineering *A. oryzae*
changes protein production. It is not a catalogue of every interesting
fungal result.

Before curating, answer in writing:

1. What production measurement does this paper report? Name the table or
   figure.
2. Is there a control to read it against?
3. How many rows will be production measurements, and how many will be
   something else?

If the answer to 1 is "none," the paper does not go in the dataset.

Prioritize introduced proteins such as chymosin and human lysozyme.
Native-protein and host measurements (growth, morphology, viscosity,
sporulation) belong in `outcomes` **when the paper also reports
production of an introduced protein**, because an edit that raises
production while impairing the host carries a real cost. They are
context for a production result, not a substitute for one.

Müller 2003 was excluded on that basis: its finding concerns morphology
and viscosity, and native alpha-amylase was roughly unchanged. That is a
scope decision about the paper, not a reason to drop unchanged results
from otherwise eligible experiments (see Rule 10).

---

## Rule 2: size sanity

Existing papers contribute roughly 4 to 11 outcome rows each.

If a draft is far outside that range, stop and explain why before
continuing. More rows is not more value. It usually means strains have
been crossed with conditions and measurements into a combinatorial pile,
or a control measured once has been duplicated.

---

## Rule 3: intervention scope

Host-gene disruptions and deletions are the present priority. The
dataset also contains promoter replacements; do not describe those as
deletions. A study changing only a signal peptide or expression
construct may need a scope decision before inclusion. Never invent a
host-gene edit to satisfy the validator.

---

## The four tables

Confirm column order against the files before editing. There is no
separate constructs table, no `conditions` column in `outcomes`, and no
gene-mapping provenance column.

A row in `studies.csv` does not mean the paper's experiments have been
curated. Check all four tables before adding anything.

---

## Rule 4: generated columns

`experiments.edited_genes_vs_control` is generated from
`experiment_genes.csv`. Never edit it by hand or treat it as a source of
truth. If it disagrees with the gene rows, the gene rows are right and
the column needs regenerating. If a source check shows the gene rows
themselves are wrong, fix those first.

It lists only edits that differ from that experiment's control, not the
strain's full genotype. Yoon 2009's quintuple disruptant shows three
genes because only three differ from its double-disruptant control.

---

## Rule 5: what counts as one experiment

One genetic change, tested with one cargo, against one measured control,
under one set of growth conditions. Change any of those four and it is a
separate experiment.

Two strains carrying the **same** edit are independent isolates, not two
experiments. They become separate `modified` outcome rows under one
experiment, named in the `strain` column. Where the paper gives them
different parent strains, record the actual names rather than
substituting a shared ancestor.

Keep combination edits together. A strain with five deletions is not
five experiments, and its combined effect must not be attributed to any
single deletion.

`experiment_genes` records the genetic differences the comparison
represents, not every deletion both arms inherit. Yoon 2011 compares P7,
P9 and P10 against P5, so its gene rows list only the deletions beyond
the shared P5 background. This is what makes `vs_control` attributable
to the listed genes. For a strain's full genotype, see the source
paper's strain table.

`edited_parent_strain` is the immediate strain the edited strain was
built from. `control_strain` is the strain actually measured against it.
They can differ. Never substitute a better-matched control the authors
did not measure. Note background differences that limit what can be
attributed to the edit.

One construct hitting several genes is one intervention. Where a single
RNAi hairpin or similar construct silences a family of homologous genes
because their sequences are too alike to target separately, record every
gene it hits in `experiment_genes` and keep them in one experiment. The
result belongs to the whole set, exactly as for a combination edit, and
must not be attributed to any individual gene. Say so in
`experiments.notes`, because the gene rows alone look like a deliberate
multi-gene strain. Nemoto 2009's hairpin against `amyB` exon 9 silences
`amyA`, `amyB` and `amyC` together.

---

## Rule 6: controlled vocabularies

`arm`, `host_effect`, `gene_role`, `edit_type` and `culture_format` use
short tokens from existing vocabularies. **Never prose.**

`culture_format` is one of `microplate`, `flask`, `bioreactor`,
`not_reported` or `TODO`. The first three need the paper to name the
vessel the culture grew in. Never read a format off anything else:
20 mL and 100 mL cultures are almost certainly shake flasks in these
papers, and recording that is plausibility-filling, not curation.
Working volume, agitation speed, medium, feeding mode and laboratory
convention stay in `conditions` or out of the dataset, and none of them
establishes a vessel. Neither does a vessel named for something other
than the production culture: an assay plate, a microscopy dish and a
tube used to spin down samples are not where the fungus was grown.
Neither does a vessel named for a different experiment in the same
paper, however adjacent. Miyazawa 2016 grew its YPD cultures in 200-mL
flasks; that capacity does not transfer to Miyazawa 2019's cutL1
production, which states flask culture without a size.

The last two are not interchangeable, and neither is a format:

- `not_reported` — the methods, results and figure captions have been
  read for this experiment and identify no production vessel.
- `TODO` — not established: the source has not been checked, could not
  be obtained, is ambiguous, or needs further verification.

This is the same split Rule 11 draws between blank and `TODO` in
`outcomes.value`. Choosing `not_reported` is a claim that somebody
looked, so record where that reading happened; `docs/` holds the
verification log. Where no one has looked yet, `TODO` is the honest
value and the cheap one to correct later.

Use an existing value wherever one fits. If none does, propose a new
one, flag it explicitly in your output, and note that the README
vocabulary table needs a matching line. Add one term rather than
several. A new term is a decision for the maintainer, not something to
slip in.

Two `host_effect` values are easy to confuse:

- `not_reported` — the paper reports no relevant host phenotype. Host
  effects are never inferred.
- `no_reported_defect` — the paper reports normal growth, morphology, or
  another relevant lack of impairment. It does not mean every phenotype
  was tested.

Explanation goes in `experiments.notes`. A numeric host phenotype gets
its own `outcomes` row.

`edit_type`: use `disruption` when a marker cassette is inserted into
the gene, `deletion` only when the coding sequence is removed. A paper's
title saying "deletion" does not settle this; the Methods do. A
repressible gene is still present.

`gene_role` is our interpretation, not necessarily the authors' term.

---

## Rule 7: filling experiments

`cargo` names the produced protein. Do not assume an effect on one cargo
applies to another. A fluorescent reporter is evidence about that
reporter unless another protein was tested too.

`construct` records the reported DNA design: promoter, signal peptide or
carrier, cleavage site, terminator, marker, and whatever else the paper
establishes.

`conditions` follows the existing order: medium, pH, volume,
temperature, inoculum, duration, plus relevant additions such as
thiamine. Keep details already present. Never fill an unreported
condition from a different experiment in the same paper.

---

## Rule 8: gene identifiers

`gene_id` uses a verified *A. oryzae* RIB40 AO090... locus identifier.
Never substitute a protein accession, an ID from another genome, or a
plausible-looking match. Use `TODO` when unresolved; locus tags are
filled in one batch by the maintainer.

`gene_name` and `edit_notation` follow the paper.

Some Yoon 2011 mappings, especially AopepAd, were inferred by matching
published primers rather than stated by the authors. Check those and
make the inference discoverable. There is no provenance column.

---

## Rule 9: recording outcomes

One outcome row is one measurement, for one named strain, at one
timepoint. `measured_what` distinguishes production from growth,
morphology, or other effects.

The core outcome is production of the named protein in the culture
liquid. Preserve what the assay measured. mg/L is a concentration.
FAU/mL is enzyme activity. A fluorescent signal or immunoblot band is
something else again. An activity-derived mg/L is acceptable only when
the authors report it or give the calibration needed to calculate it.
Keep the assay name. **Never invent a conversion to mg/L.**

Take the unit from what the figure plots, not from how the paper says
the quantity was calculated. ANTONIEL2026 states that AbfA activity was
"expressed as U/mg", but Fig. 2C plots "Relative AbfA Activity (%)"
against a control at 100, so those rows are `% of control` and carry no
amount. Read the axis label before choosing a unit.

Format multiples as `1.0x`, `2.4x`. Keep an author-reported fold change
distinct from one calculated off estimated bars. If a reported fold
disagrees with the bars, keep the reported fold and note the
discrepancy. (Yoon 2013 Fig. 4A Aoatg8: reported 2.4x against roughly
2.08x implied by the stored estimates.)

A value read from a figure is an estimate. Check axis, legend, strain,
bar colour, condition and day. Note it, for example "read from Fig. 2,
day-4 bar, not stated in text". Do not call a single day-4 measurement a
maximum across time unless the paper establishes that it is one.

If a value is back-calculated or derived from a stated percentage, say
so briefly in `outcomes.notes` and keep the original location in
`source_ref`. Never present a calculated number as one the authors
printed.

---

## Rule 10: unchanged and negative results

Keep negative, unchanged, mixed and non-significant results wherever
there is a usable measurement. Never label a small numerical difference
an established improvement when the authors describe production as
unchanged. If the authors only say "no significant increase" without a
number, do not invent a measured `1.0x`.

---

## Rule 11: blank versus TODO in outcomes.value

- **`TODO`** — the number is recoverable from the paper but has not been
  extracted yet, such as a figure bar that could be digitized.
- **blank** — the paper gives no actual amount and no valid conversion
  can establish one. Relative band intensity alone does not establish a
  concentration. Add one short note saying so.

Blank describes what the source provides, not a claim the quantity could
never be measured.

The same split applies to `day`: `TODO` where the source gives a
timepoint nobody has read yet, blank where it gives none at all.

Keep `unit` and `vs_control` populated where supported. The unit
identifies the measurement type even when `value` is empty. Use `TODO`
for an unresolved fold change rather than inventing one.

`vs_control` is only comparable within a unit, and within a culture
format. A fold change is a ratio of two numbers in the same `unit`,
measured by the same `assay`, so it carries that measurement's meaning
with it, and it carries its vessel too: a multiple won in a fed, aerated
bioreactor is not the same achievement as the same multiple won in a
microplate well. Check both before comparing or ranking fold changes
across rows.

Matching units and known formats are necessary but not sufficient.
Agreeing on both does not make two experiments comparable, since volume,
oxygen transfer, duration, medium and feeding still differ; it only
rules out the coarsest mismatch. And an unknown format is not a match:
two `not_reported` values, or two `TODO` values, establish nothing about
either vessel, least of all that the two were alike. A format-matched
comparison excludes them rather than grouping them.

A control's `vs_control` is `1.0x` by definition. Record its actual
value when the source provides one; a relative reporter control can have
a blank value and `1.0x`.

Do not enter `value=100` merely because the control defines 100%, or
`value=0.70` merely because the effect is 0.70x. If there is neither a
usable number nor an interpretable comparison, do not create the row.

---

## Rule 12: shared controls

Record each distinct control measurement once. Several experiments can
name the same `control_strain` and use fold changes against it without a
duplicate outcome row. Add a new control row only when the control was
actually measured again: different conditions, timepoint, or measured
quantity. Never count two records of one cultivation as independent
measurements.

---

## Rule 13: sources and contradictions

Every outcome names its source figure, table or text section in
`source_ref`. Check that the strain, result, timepoint and assay all
come from that source. Distinguish text-stated values from chart
estimates.

A result quoted from an older paper belongs to the original publication,
not the paper repeating it.

Record what the source says, contradictions included. Do not guess which
conflicting strain name, copy count, control or figure is right. Use
`TODO` and explain the conflict briefly in the right notes column. Never
quietly overwrite a non-missing value.

If a paper and a patent describe the same experiment, count it once. A
genuinely different strain, condition or result can be new evidence. A
patent claim, proposed construct or unquantified assertion is not a
measured outcome. `studies.csv` has no patent source type, so flag a
patent-only candidate for a schema decision rather than forcing it into
paper fields.

---

## Rule 14: notes

One short sentence, plain English, for a reader who is not a molecular
biologist. Prefer "actual amount" to "absolute value."

Paper-wide facts go in `studies.notes`. A caveat about one comparison
goes in `experiments.notes`, about one measurement in `outcomes.notes`.
Never repeat the same explanation on every row.

Never reference another row's ID. Never repeat a fact already held in
another column. Keep a note only if removing it would make the number
misleading.

Examples:

- Paper reports a 30% drop; no actual amount given.
- Measured relative to the control; no actual amount given.
- Read from Fig. 2, day-4 bar, not stated in text.

---

## Output format

Do not lead with raw CSV. Output in this order:

1. The Rule 0 read-back.
2. The Rule 1 scope answer.
3. A plain summary: N experiments, N outcome rows, of which N are
   production measurements.
4. Every judgment call made, and every proposed new vocabulary term.
5. Only then, the rows.

---

## Repository workflow

Before editing: inspect the README, all four CSVs, existing rows for the
study, and `git diff`. Preserve unrelated uncommitted work.

After editing: run `python scripts/validate_data.py`, inspect the
changed rows and the diff. A passing validator does not establish that
the science is right. Do not commit or push unless asked.

---

## Known items to review

Review leads from earlier curation. Not verified defects, and not
permission to change historical rows without checking the sources.

- `YOON2011_001` may have taken its control value from Yoon 2009. Check
  against Rule 13.
- `JIN2007_007` stores a control of 15.6 mg/L back-calculated from the
  stated 63% increase, while the Fig. 5 control bar reads about 13.8.
  Whether 25.4 is printed in the paper or was itself read from the
  figure decides which is better evidence, and `JIN2007_009`'s 1.03x
  moves to about 1.16x if the bar read wins.
- Some YOON2013 Fig. 4A notes say "(max)", though that figure shows day
  4 rather than a demonstrated maximum across time.
- Some Hoang control outcomes appear to repeat one measurement under
  different experiment IDs. Check the paper before consolidating.

---

## Failure modes from real sessions

All of these happened, all passed a first review, all reached the repo:

- Wrong column names (`reported_value` for `value`, `edited` for
  `modified`, an invented `integration` column) from working off a chat
  summary instead of the files.
- Four-sentence paragraphs written into `host_effect`.
- `_E1`-style IDs that broke every note cross-reference.
- One control cultivation duplicated across four experiments.
- A paper whose only production result was a null result curated into 28
  rows, 20 of them morphology and viscosity.
- Three new `host_effect` terms invented where one would do.
- Eight `gene_role` values listed from memory when the file had four.

Every one traces to confident output built on a remembered schema.
Rules 0, 1 and 2 exist because of this.
