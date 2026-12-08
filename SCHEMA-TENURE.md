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
