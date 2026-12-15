# Tenure page schema

A tenure page follows this order and leaves out a section it has nothing
for. Time order holds inside every section. The infobox sets
`schema=tenure-2026`.

Infobox (`{{Tenure}}`): `tenure_id`, `tenure_type`, `status`, `holder`,
`holder_since` (+precision),
`district`, `granted_date` (+precision), `ended_date` (+precision),
`schema=tenure-2026`. The holder is the Holders table's last row, typed
into the infobox. The area and the cut are read from the newest row; they
are not typed.

Body, with these exact headings:

1. (no heading) Lead: one paragraph — what the licence is, where, who holds it and since when, roughly how large, how it came to be.
2. `== History ==` The narrative by era in time order: the grant, who held it and how it passed, what was taken out and added, the people, companies, events and disputes that shaped it, each linked. Subsections by era are allowed (`=== 1953 to 1961 ===`).
3. `== Holders ==` `{| class="wikitable"` with `! From !! To !! Holder !! How !! Source`; one row per holding; at most one sentence of context per row below the table.
4. `== Area and boundary ==` one `{{Area row|date=|precision=|hectares=|event=|source=}}` per dated value, then `{{Area chart}}`, then the changes in time order as prose. The template renders the table and the chart; the page carries only rows. A figure is digits only (`150179`); an approximate figure keeps the digits and sets `approx=yes`. `source` holds the citation with no `<ref>` tag — `{{Cite|…|quote=…}}` — because a `<ref>` inside a template parameter is stored as a strip marker; the template adds the footnote when it renders.
5. `== Allowable annual cut ==` one `{{Cut row|effective=|precision=|m3=|event=|source=}}` per determination, then `{{Cut chart}}`, then why the cut moved. A figure is digits only (`150179`); an approximate or interim figure keeps the digits and sets `approx=yes`. The precision is on the date, and `source` carries no `<ref>` tag.
6. `== Instruments ==` `! No. !! Date !! What it did !! Source`; one row per instrument; no prose.
7. `== Overlapping territories ==` the First Nations named by the determinations, as a list, each linked.
8. `== Disputes ==` Optional, never required: used where the record holds a dispute worth telling (a labour dispute, a land or title dispute, a court case, a blockade, a protest, a regulatory hearing, an environmental finding) and left out, with no note of its absence, where it does not. One or two sentences each, linking to where History tells it. The section is historical and neither takes sides nor avoids the events: each position is attributed to whoever held it (the company, a union, a Nation, a court, protesters, the Province), the events are told plainly, and no outcome is called right or wrong in the wiki's voice. Company pages use the same section under the same rule (`SCHEMA-COMPANY.md`).
9. `== Recent developments ==` dated items only, newest first; an item older than a year moves into History.
10. `{{Relationship}}` rows, then `{{Entity footer}}`.

No "Open questions" section and no "No source found gives X" sentence: what is not known goes in the dossier's `questions.md` (STYLE rule 8).

Rows and tables. Holders and Instruments are wikitables with the columns
given above; area and cut are not tables at all but `{{Area row}}` and
`{{Cut row}}` lines with `{{Area chart}}` or `{{Cut chart}}` after them,
which renders the table and the chart. A source cell in one of those two
wikitables holds `<ref>{{Cite|…|quote=…}}</ref>` like any sentence; a row's
`source` holds the citation alone, with no `<ref>`. A date in a table is
written year first, `1961-05-18`, or `1961` when only the year is known;
prose keeps "18 May 1961".

Holders are the licensees the licence documents name. A change in who
owns a licensee — a company bought by another — is told in History and
carried by the `owned_by` rows, not by a Holders row, unless a licence
document names the new owner as licensee. A licence that has ended sets
`ended_date` in the infobox, `status` says how (cancelled, surrendered,
amalgamated into …), and the last Holders row ends on that date.

A row in the cut table is one determination with one effective date and
one figure; a span of years or a range of figures is prose, not a row.
A row's `event` says what changed — what measured or moved the figure — in
one phrase, and is left empty when the source does not say. A row's date is
the date the figure took effect or was measured, not the date of the
document that reports it.

Determinations. A determination with a decision page also sets `decision=`
(the decision page's exact title) and, where the rationale gives the day it
was made, `determined=` with `determined_precision`:
`{{Cut row|effective=|precision=|determined=|determined_precision=|m3=|event=|source=|decision=}}`
(`SCHEMA-ENTITIES.md`, "A determination's decision page"). The row's
`effective` and `m3` are the decision's; a cut set in steps is a row per
step, each naming the one decision and citing its rationale. `{{Cut chart}}`
shows each decision's summary beneath the table; the page does not repeat
it.

Cuts set by an instrument. A cut set by a regulation, a statute or an order
rather than determined by the chief forester is a row with `set_by=` (the
instrument as cited: "B.C. Reg. 327/2016, s. 18") and `set_kind=`
(`regulation`, `statute`, `order`, or `licence` for a cut first set in a
licence at its award, `set_by=` naming the licence document) in place of `decision=`:
`{{Cut row|effective=|precision=|m3=|event=|set_by=|set_kind=|source=}}`,
its `source` citing the instrument's Source page. It has no decision page
and no `determined`. A row carries `decision=` or `set_by=`, never both;
the two fields come together, or the row shows an error. Only a brief that
says so writes these rows.

Reconciling rows and sources (R1 to R10; operator, 2026-12-14; spec
2026-12-14-determinations-reconcile-design.md). A brief that writes Cut rows
decides by these rules and holds nothing for the operator but what R10
names. Each decision is recorded in the run's findings and its handover
under "Decided by rule", with its rule's number. The fields `ha=` and
`note=`, and `aac_ha=` on a decision page, exist from the deploy of plan
2026-12-14 Task 8; no brief writes them before it.

R1. Which source wins, once it is the same event. Two sources are first
shown to describe the same event: they name the same instrument, decision
or licence, or a source says so. A shared date or figure is not enough, and
two events get two rows even on one date. For one event the sources rank:
(a) the signed instrument or rationale; (b) the province's page for the
unit; (c) the province's summaries (AAC Summary by TSA, apportionment
reports); (d) the licensee's documents and management plans; (e) annual
reports and later histories. A row's date or figure that conflicts with a
higher-ranked source for the same event is corrected to it; the displaced
value and its source go in the row's `note=` and in the findings file. A
determination's effective date is the one its rationale states. A row is
paired with a decision (`decision=`) only when its effective date and
figure are the decision's, never on a register's date alone. An exact day
whose only source gives a year is a fault under this rule. R4's rule that a
temporary reduction is never a row applies only to rows the bot would
write; it does not remove a row a source states (Cascadia 2020-01-23: the
determination's row, paired with its decision, and the summary's row after
the s. 173 order, which stays with its `note=` naming the order, are two
events; where both take effect the same day the determination's row sorts
first).

R2. One event, one row. Two rows on a page are merged only when they give
the same figure, lie within twelve months of each other, their sources name
the same instrument, licence or decision (or one says the other's event is
its own), and at most one carries `decision=` or `set_by=`. The merged row
takes the higher-ranked date; the other source becomes a second citation
and its date goes in `note=`. A row no higher-ranked source gives, but that
none contradicts, stays. A pair that fails a test stays as two rows.

R3. Enrich, don't hold. A row whose date and figure match an item's, or a
coarse row (year or month precision) whose period holds the item's date with
the same figure, gains what the item adds (`set_by=` and `set_kind=`,
`decision=`, or the higher-ranked citation, cited first) once R1's
same-event test passes; a coarse row's date becomes the item's day.
Nothing else on the row changes. A row with `decision=` never gains
`set_by=`, and a row with `set_by=` never gains `decision=`; the template
refuses both. A change-only line whose resulting figure a row of that date
already states is enriched this way, with `set_kind=order`, if R1's test
passes; otherwise it is a sentence.

R4. A stated change gives a row only where a source states the cut it
leaves. For an instrument that states only a change, find a source of rank
(a) to (c) that states the cut in force once the change took effect (the
instrument itself, a later order reciting it, the next rationale's account
of the "current AAC", the province's TFL pages) and ties that figure to the
instrument or its date. Then the row gives that figure, cited to it, with
the instrument's `set_by=` and `set_kind=`, and `note=` gives the
arithmetic, or says it does not agree. If the cut before the change, plus
or minus the change, does not equal the stated figure, the figure gives a
row only if its source names this instrument or its date; a "current AAC"
stated as of a later date may already be net of a temporary reduction.
Otherwise the instrument is a cited sentence in the cut section, giving its
change, its date and what it applied to, and the arithmetic goes in the
findings file. A row already on the page with the instrument's date and
figure is enriched instead (R3); if that row carries `decision=`, which
cannot take `set_by=`, the instrument is a sentence. Where a row of the
instrument's date gives another figure (TFL 1 2011, TFL 43 2016, TFL 60
2010, TFL 52 2006), R1's same-event test decides first whether that row is
the instrument's event: if it is, and the row's source ranks (a) to (c),
the instrument enriches it and `note=` records the disagreement; otherwise
the row stands as it is and the instrument is a sentence. A step effective
on its own date gets its own row only if a source states the cut after it.
A reduction under Part 13 or s. 173 for a designated area is temporary, and
the bot never writes it as a row: it is a sentence, giving the cut in force
under it where a source states one. This limits only rows the bot would
write; a row a source itself states stays (R1). A change in hectares
applies to a cut in hectares only, and one in cubic metres to one in cubic
metres only. A computed figure never displaces a figure a source states.

R5. Woodland licence and community forest adjustments. The run that meets
them first captures the Allowable Annual Cut Administration Regulation
(B.C. Reg. 69/2009) in the versions in force on the adjustments' dates and
reads its provisions for new woodland licences and community forest
agreements and their exceptions; the reading, quoted with section and
version, goes in the handover. Where the provision in force covers the
licence, the row is a set row: `set_kind=regulation`, `set_by=` the
regulation and its section (cited to the capture), the province's page
cited for the date and figure, and an event naming the licence. Where the
text does not reach it, or an exception may apply, the row is a plain row
whose event names the licence. R5 is applied before R3.

R6. A figure for part of a unit, a recited total, or no figure. A Great Bear
Rainforest or other part, a BC Timber Sales or third-party portion, a
deleted area's volume, one block's figure, a total an instrument amending a
portion merely recites, and a partition-only decision are each a cited
sentence in the unit's cut section, never a row and never a partition on a
decision page they do not belong to. An instrument that creates, splits or
ends a licence and states no cut gives no row; the licence's first cut is
the first row a source states.

R7. Cuts in hectares. A cut set as an area of harvest in hectares a year is
a row with `ha=` in place of `m3=`, paired with its decision page
(`aac_ha=`). A volume order that takes effect only on an undated future
event gives no row; it is a cited sentence stating the figure and the
condition. R7 comes before R8 for these.

R8. Dates. A rationale with no signing date but a stated effective date is
written, its signing and `issued_date` left blank; the page title's year is
the sourced year of the decision, and `determined` takes the precision the
documents support. A determination whose effective date no capture gives is
written with `precision=year` if a source states the year it took effect,
not only the year it was signed, else it stays `not found`. An effective
date earlier than the signing is written as stated, and never "corrected"
to the signing. A year-precision row covers its whole year and is never read
as 1 January. A row paired with a decision takes the precision of the
decision's effective date, and the decision page's `effective_precision`
matches.

R9. What a reconciling run may fix. A cut section with no `{{Cut chart}}`
gains it. A rationale's Source page may be corrected in `source_type` and
in the publisher's name as the document prints it (and may gain
`text_of=`), nothing else. A sentence a determinations run wrote that names
the wrong signer is corrected.

R10. What still goes to the operator: a modelling question no rule here
answers; two rank (a) documents for one event that contradict each other,
neither correcting the other; anything outside the brief's scope.

Timber supply area pages. A timber supply area's page uses `{{Tenure}}` with
`tenure_type=Timber Supply Area`, the area's number as `tenure_id`, the
natural resource district or districts in `district` only where a cited
source prints them, and no `holder`: an area is not held. The lead says
which region the area lies in and gives the allowable annual cut in effect
as the ministry's report gives it, with its effective date, each sourced; a
figure is called a determination only where its source calls it one. The
page gives the area's allowable cut as dated `{{Cut row}}` lines (the cut in
effect, and earlier ones only where the page's sources give them), then a
Licences section: the `{{Licence row}}` table, one row per forest file (a
file held jointly is one row per holder, each giving the file's whole cut)
and one for BC Timber Sales' apportionment, each with `unit` set to the page's
title. Where a row records a licence's allowable cut without a lump sum its
source prints, one cited sentence before the table gives the source's
figures. A supply area page has no Holders table and no `holds_tenure` row,
and the analysis never reads its cut as a holder's.

The Holders table and the relationship rows agree: every holder in the
table has a `holds_tenure` row, which lives on the holder's page with the
tenure as its object. Adding or correcting that row on the holder's page
is part of writing the tenure page.
The wiki page `ForestWiki:Tenure page` carries this for human editors;
when this file changes, that page changes in the same commit.
