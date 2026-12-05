# Discrepancies — 2026 primary precinct CSVs

Crosscheck results for the 2026-06-02 primary precinct files produced from county
sources (Clarity `detail.xml` for Essex/Ocean, Dominion PDF for
Warren/Hunterdon/Cape May, SOE Software Excel exports for
Middlesex/Atlantic/Somerset/Monmouth, Dominion "District by District" PDF
for Union, Dominion Primary Canvasser PDF for Camden, a Dominion SOVC +
Summary Report PDF pair for Burlington). Each file's federal contest sums
(`U.S. Senate`, `U.S. House`) were compared per candidate against the official
county totals in `2026/20260602__nj__primary__county.csv`. Passaic (Dominion
District Summary PDF) — its suppressed-cell quirks are described
below.

- **No discrepancies:** Atlantic, Somerset, Essex, Ocean, Warren, Hunterdon,
  Cape May — precinct sums match the official county totals exactly.
- **Monmouth and Middlesex fall short of the official totals** for the reasons
  below. Both are properties of the source data, not parsing errors; every
  delta is accounted for.

## Middlesex — suppressed (`protected`) counts, no per-precinct candidate totals

The source export suppresses per-vote-type counts by printing the literal
string `protected` wherever the county withheld a number (5,854 protected
cells on the federal contest pages alone), and unlike the other SOE counties
it has **no per-precinct "Total Votes" column** — only the four vote-type
columns. Parser policy: `protected` reads as 0, and `votes` is the sum of the
four breakdown columns. Precinct sums are therefore a strict undercount of
the official totals; the official county counts include those suppressed
votes (verified for Cory Booker: the official 61,981 equals the precinct
rows plus the CD 6 / CD 12 / Provisional rows that the official file counts
in full).

Affected candidates (precinct sum → official, delta = suppressed votes):

| Contest | Candidate | Precinct sum | Official | Delta |
|---|---|---:|---:|---:|
| U.S. Senate | Cory Booker | 61,446 | 61,981 | 535 |
| U.S. Senate | Richard Tabor | 8,512 | 9,223 | 711 |
| U.S. Senate | Robert S. Lebovics | 901 | 994 | 93 |
| U.S. Senate | Justin Murphy | 2,563 | 2,830 | 267 |
| U.S. Senate | Alex Zdan | 1,849 | 2,008 | 159 |
| U.S. House D6 | Frank Pallone, Jr. | 22,746 | 23,021 | 275 |
| U.S. House D6 | John Hsu | 9,648 | 9,764 | 116 |
| U.S. House D6 | Hillary Herzig | 5,385 | 6,120 | 735 |
| U.S. House D6 | Katie Bansil | 2,824 | 2,857 | 33 |
| U.S. House D12 | Squire Servance | 1,414 | 1,421 | 7 |
| U.S. House D12 | Shanel Y. Robinson | 1,326 | 1,333 | 7 |
| U.S. House D12 | Verlina Reynolds-Jackson | 1,172 | 1,176 | 4 |
| U.S. House D12 | Matt Adams | 612 | 621 | 9 |
| U.S. House D12 | Sam Wang | 1,924 | 1,932 | 8 |
| U.S. House D12 | Brad Cohen | 9,228 | 9,263 | 35 |
| U.S. House D12 | Adam Hamawy | 10,035 | 10,093 | 58 |
| U.S. House D12 | Gregg Mele | 7,019 | 7,380 | 361 |
| U.S. House D12 | Jay Vaingankar | 959 | 967 | 8 |
| U.S. House D12 | Elijah Dixon | 723 | 727 | 4 |
| U.S. House D12 | Kyle Little | 267 | 269 | 2 |
| U.S. House D12 | Sue Altman | 2,347 | 2,359 | 12 |

Total suppressed votes across federal contests: **3,439**. County-level
races will be short by the same mechanism; state totals should be taken from
the official county file when exactness matters.

## Monmouth — dropped `FED Overseas` rows

Monmouth's export reports military/UOCAVA votes as district-wide
`FED Overseas Nth CONG` rows rather than by precinct. Following the 2024
Monmouth precedent file (`2024/20241105__nj__general__monmouth__precinct.csv`),
which has no overseas rows, the parser drops them. Every remaining federal
delta equals exactly the dropped candidate's own overseas cell in the source
(94 overseas votes total; 91 affect crosschecked candidates, the other 3 are
write-in overseas votes outside the crosscheck).

| Contest | Candidate | Precinct sum | Official | Delta (= overseas) |
|---|---|---:|---:|---:|
| U.S. Senate | Cory Booker | 31,364 | 31,405 | 41 |
| U.S. Senate | Alex Zdan | 16,036 | 16,037 | 1 |
| U.S. Senate | Richard Tabor | 3,988 | 3,989 | 1 |
| U.S. Senate | Robert S. Lebovics | 2,071 | 2,072 | 1 |
| U.S. House CD3 | Herb Conaway | 6,308 | 6,315 | 7 |
| U.S. House CD3 | Jason Cullen | 1,376 | 1,377 | 1 |
| U.S. House CD4 | Rachel Peace | 8,562 | 8,577 | 15 |
| U.S. House CD4 | Christopher H. Smith | 12,441 | 12,442 | 1 |
| U.S. House CD4 | John Blake | 2,978 | 2,979 | 1 |
| U.S. House CD6 | Frank Pallone, Jr. | 9,727 | 9,740 | 13 |
| U.S. House CD6 | John Hsu | 3,535 | 3,540 | 5 |
| U.S. House CD6 | Katie Bansil | 977 | 980 | 3 |
| U.S. House CD6 | Hillary Herzig | 6,934 | 6,935 | 1 |

## Hunterdon — federal sums exact; 13 districts where the source's Ballots Cast is off by one

The Hunterdon Dominion PDF's federal precinct sums match the official county
totals exactly, so there is no crosscheck discrepancy. One source quirk to
note: in 13 of the 117 districts the PDF's own statistics table prints a
Ballots Cast number that is one *less* than the sum of its party columns
(REP + DEM + NP + blank), e.g. West Amwell District 1: 204 vs 85 + 119 + 0 + 1
= 205. Each is off by exactly one and each reproduces identically in the
PDF's Totals row, so it is in Dominion's numbers, not a parsing artifact.
The parser writes the printed Ballots Cast value as published:

| District | Ballots Cast (printed) | Party columns sum |
|---|---:|---:|
| Bethlehem Township D4 | 135 | 136 |
| Clinton Township D5 | 189 | 190 |
| East Amwell Township D3 | 115 | 116 |
| Franklin Township D3 | 184 | 185 |
| Hampton Borough D1 | 162 | 163 |
| Kingwood Township D2 | 173 | 174 |
| Raritan Township D19 | 182 | 183 |
| Readington Township D2 | 244 | 245 |
| Readington Township D5 | 269 | 270 |
| Tewksbury Township D5 | 188 | 189 |
| Union Township D1 | 139 | 140 |
| Union Township D4 | 166 | 167 |
| West Amwell Township D1 | 204 | 205 |

## Cape May — federal sums exact; 31 districts where the source's Ballots Cast is off by one

The Cape May Dominion PDFs (Precinct Summary Report + Statement of Vote) produce
federal precinct sums that match the official county totals exactly, so there is
no crosscheck discrepancy. The same source quirk seen in Hunterdon appears here
more often: in 31 of the 127 districts the printed Ballots Cast is one *less*
than the sum of its party columns (REP + DEM + NONPARTISAN + blank), e.g.
Wildwood District 1: 97 vs 60 + 37 + 0 + 1 = 98. Each is off by exactly one, and
the county Totals row reproduces the accumulated error (14,370 vs
7,455 + 6,915 + 0 + 35 — exactly the 35 blank ballots), so it is in Dominion's
numbers, not a parsing artifact. The parser writes the printed Ballots Cast
value as published.

Two other source quirks, both excluded from the output:

- The DEM "2ND CON ST/FED" aggregate pseudo-precinct reports 8 ballots cast but
  0 votes in every DEM contest (a Dominion accounting artifact; the
  corresponding REP aggregate is all zeros).
- Two Statement of Vote statistics rows printed without their trailing district
  digit (Lower Township Ward 2 District 10/11); both were matched to the
  Summary Report by their full 9-value registration/turnout vectors.

## Passaic — suppressed cells (1–13-ballot districts) excluded by Dominion everywhere, including Totals (1–13-ballot districts) excluded by Dominion everywhere, including Totals

In the Passaic Dominion District Summary PDF, whenever a district's party
ballots cast is between 1 and 13 (the "Suppressed" threshold — the row
label carries a `Suppressed` marker in exactly these cases), every candidate
cell for that party in that district is printed blank. Unlike the other
counties, Dominion **excludes those votes from its own Totals rows too**, so
the suppressed votes appear nowhere in the PDF: the printed Totals understate
the official county totals. Parser policy: those cells are written as 0, so
precinct sums are a strict undercount of the official totals; the missing
votes are real votes that cannot be attributed to precincts. The parser
zero-fills 365 such cells; DEM federal candidates and REP Kirrane are
unaffected (their sums match the official file exactly), and write-ins are
absent from the official file so they are not crosschecked.

Affected crosschecked candidates (precinct sum → official, delta = suppressed
votes):

| Contest | Candidate | Precinct sum | Official | Delta |
|---|---|---:|---:|---:|
| U.S. Senate (REP) | Justin Murphy | 4,861 | 5,185 | 324 |
| U.S. Senate (REP) | Alex Zdan | 3,401 | 3,492 | 91 |
| U.S. Senate (REP) | Robert S. Lebovics | 1,131 | 1,210 | 79 |
| U.S. Senate (REP) | Richard Tabor | 1,112 | 1,171 | 59 |
| U.S. House D9 (REP) | Tiffany Burress | 2,921 | 3,213 | 292 |
| U.S. House D9 (REP) | Rosie Pino | 1,700 | 1,946 | 246 |
| U.S. House D11 (REP) | Joe Hathaway | 3,240 | 3,253 | 13 |

## Union — REP U.S. Senate short 31 votes; no breakdown columns published

Union's Dominion "District by District" PDF (434 election districts plus four
`Nth Congressional Overseas` UOCAVA aggregate sections) matches the official
county totals exactly for every federal contest except the Republican U.S.
Senate race, which is 31 votes short of the official file. Those votes appear
nowhere in the PDF — every candidate row and Total Votes Cast row is
internally consistent, and only one Total cell in the whole file is
suppressed (a DEM write-ins cell in New Providence District 9, written as 0):

| Contest | Candidate | Precinct sum | Official | Delta |
|---|---|---:|---:|---:|
| U.S. Senate (REP) | Justin Murphy | 3,752 | 3,767 | 15 |
| U.S. Senate (REP) | Richard Tabor | 3,383 | 3,397 | 14 |
| U.S. Senate (REP) | Alex Zdan | 1,079 | 1,081 | 2 |

All DEM federal results, U.S. House, and write-ins are exact (write-ins are
absent from the official file).

The source prints breakdown columns (Early Voting, Election Day, Vote by
Mail, Provisionals) for every candidate, but it also prints a rotated
"Machines / Machine" watermark inside those columns; where it collides with a
data row, digits fuse into the rotated word ("Machi2n2e") and individual
breakdown cells become unrecoverable. The TOTAL column never collides, so the
file publishes `votes` only, with no breakdown columns.

## Camden — no discrepancies

Camden's 286-page "Primary Canvasser" PDF (Dominion) contains five report
sections: a countywide Summary Results report (150 contests), a District
Report statistics block (registered voters / ballots cast by party for all
386 districts, provisional precincts, one `Federal/State CD1 VBM` aggregate
and the county Totals row), the Primary Election Table report (per-district
contest tables), a Rejected Vote report (ignored) and write-in detail
reports (ignored). Federal precinct sums match the official county totals
exactly for every candidate; write-ins are absent from the official file and
so are not crosschecked.

Parser notes (`src/nj_camden_2026_primary.py`):

- The Table report lays contests out side by side; a contest's columns are
  identified by right-aligned column edges, blocks are split at rotated
  "Write-in" columns, and contests spanning pages are reassembled by
  leftmost-column edge (overlapping row labels = an oversized contest's
  column slice, disjoint labels = a continuation page). Contests too wide
  for the page (up to 24 candidates, e.g. Cherry Hill's county-committee
  races) are split into column slices re-joined when the combined Totals
  vector matches exactly one summary contest.
- Some contests print values only on the first and last pages of their
  group, with value-less "ghost" header pages in between (Woodlynne's
  committee races), so page-contiguity is not assumed when merging.
- Write-in columns occasionally first print values on a contest's final
  page (only the Totals cell populated), so a continuation page can add a
  column rather than repeat the same ones.
- Closed contests with zero votes everywhere (rosters consisting solely of
  "NO PETITION FILED", one per seat, sometimes duplicated) tie across
  summary blocks with identical totals vectors; these are disambiguated by
  the table block's own title and row labels (which carry the town), and
  where that still ties, any match produces the same output rows because
  NO PETITION columns are dropped and the write-in total is identical.
- `votes` is the election-day total per district; the PDF's per-vote-type
  breakdown (mail/provisional) is not published for Camden, and the
  `<Town> Provisional` and `Federal/State CD1 VBM` statistics rows are kept
  as pseudo-precincts, matching the source's own attribution.

## Burlington — U.S. Senate at municipality level (mail + provisional only); no U.S. House or countywide offices

Burlington publishes two PDFs, neither with sub-municipal geography:
a Dominion Statement of Votes Cast (222 pp) that covers ONLY the
`US Senate (DEM|REP)` contests, and only their Mail-In and Provisional
tabulators, aggregated by municipality (rows Mail-In / Provisional /
"<Muni> - Total" for each of 40 municipalities); and a Dominion Summary
Report (247 pp) of per-tabulator blocks used for the county committee races
(per district, Male and Female) and the municipality-wide municipal offices.
Parser: `src/nj_burlington_2026_primary.py`.

Output content, per this mixed granularity:

- **U.S. Senate** rows are at municipality level with
  `votes = mail + provisional`; the SOVC publishes no election-day or
  early-voting breakdown below the county, so the sums fall short of the
  official totals by exactly those unreported votes:

  | Contest | Candidate | SOVC mail+prov sum | Official | Delta |
  |---|---|---:|---:|---:|
  | U.S. Senate (DEM) | Cory Booker | 17,769 | 35,480 | −17,711 |
  | U.S. Senate (REP) | Justin Murphy | 2,137 | 8,043 | −5,906 |
  | U.S. Senate (REP) | Alex Zdan | 1,355 | 3,738 | −2,383 |
  | U.S. Senate (REP) | Richard Tabor | 413 | 1,857 | −1,444 |
  | U.S. Senate (REP) | Robert S. Lebovics | 409 | 1,441 | −1,032 |

- **U.S. House and the countywide offices (County Commissioner, County
  Surrogate) are omitted** — neither source breaks them out below the
  county, so there is no geography to attach them to.
- **Registered Voters / Ballots Cast** pseudo rows per municipality are
  mail+provisional only (DEM + REP summed), understating true turnout the
  same way as the Senate rows.
- **County committee** rows are per district ("`<Muni>` District N"); the
  few two-tabulator districts ("`<Muni>` N-M") are merged to district N.
  **Municipal offices** are municipality-wide, office name = the printed
  block title with the dash spelled out ("Delran Township Council Ward 1").

Source discrepancies (verified in the raw PDF text; not parsing artifacts):

- SOVC vs Summary countywide anchors: the SOVC's municipality sums give
  Booker mail+prov 17,769 vs the Summary Report's 17,792 (−23), and Murphy
  2,137 vs 2,136 (+1). The other three Republicans reconcile exactly.
- The Summary Report's write-in detail lists sum short of their own
  aggregate "Write-in" rows for six blocks — the missing votes appear
  nowhere in either PDF:

  | Block | Party | Aggregate | Details sum |
  |---|---|---:|---:|
  | US Senate | DEM | 313 | 311 |
  | Delran Township Council - Ward 3 | DEM | 2 | 1 |
  | Evesham Township - Township Council | DEM | 12 | 11 |
  | County Surrogate | REP | 1,488 | 1,470 |
  | Evesham Township - Mayor | REP | 79 | 77 |
  | Evesham Township - Township Council | REP | 87 | 85 |

## Related conventions

- Somerset redacts even per-precinct totals on some cells, but its per-candidate
  "Total Votes" column is complete, so `votes` uses that column and no
  breakdown columns are published — no discrepancy.
- Somerset publishes no Registered Voters data (its export has none); its
  Ballots Cast rows come from the two party BALLOTS CAST pages.

# Discrepancies — 2026 general county-level CSVs

Notes on `2026/counties/20261103__nj__general__{county}__county.csv`, produced
from the county summary sources in `~/code/openelections-sources-nj/2026/general/`
(parsed 2026-12-03; scripts `src/nj_2026_general_county_*.py`). Source formats:
SOE/Clarity summary CSV exports (Atlantic, Essex, Gloucester, Hudson, Monmouth,
Morris, Ocean), Dominion "Summary Report" PDFs (Camden, Cape May, Hunterdon,
Passaic, Somerset, Sussex, Warren, plus Burlington's Dominion Election Summary
Report), Hart "Election Summary Report" PDFs (Cumberland, Salem), Bergen's 82-page
Unofficial Summary (Nov 16), and — Union has no summary section at all, so its
file is aggregated from all 439 content pages of its 1490-page UCC District
Report. **Middlesex and Mercer have no 2026 general summary sources in the
folder, so they are absent.**

- **Not a discrepancy — source omissions of write-ins:** Atlantic and Essex
  summary exports contain no Write-In choice rows at all, so their county files
  have no `Write-ins` row; write-in votes for those candidates are not
  recoverable from these exports.

- **Bergen** comes from the "Unofficial Summary Nov 16" PDF (refresh footer
  11/16/2026 4:59 PM) — the only Bergen county-level summary in the folder, and
  the District Report companion refresh is one hour older than that summary.
  Every contest's candidates + write-in details tie out to the printed Total,
  except the companion-PDF disagreement noted below.

- **Burlington** — the SOE `Summary.zip` export double-counts write-in votes
  (it lists both the write-in aggregate slogan row "Personal Choice" and the
  per-name write-in details, so e.g. raw Senate sum 170,447 includes 126
  counted twice). The Dominion Election Summary Report is used, giving
  Write-ins 131 / Total 170,321. Cross-checking every one of the 135 contests
  between the two sources nets one residual: the Dominion total is 5–10 votes
  HIGHER than the corrected zip sum in five contests (U.S. Senate, County
  Surrogate, County Commissioner, both Moorestown contests; e.g. Booker
  112,015 vs 112,010) — a later refresh that reattributed a handful of
  unassigned write-in votes to candidates. The Dominion figures are published.

- **Lana Leguía (Libertarian Party, U.S. House CD7)** has no candidate row in
  any of the six CD7 county summaries (Hunterdon, Morris, Somerset, Sussex,
  Union, Warren) — the row is absent from the summary sources themselves, so
  any votes for her are folded into those counties' `Write-ins` rows. All other
  federal candidates from the state's certified July 27, 2026 official
  candidate list appear in every county they should.

- **Somerset** source repeats identical contest titles for genuinely different
  seats (two "Township Committee Bedminster", two "Township Committee
  Montgomery", two each for the Green Brook / Manville / North Plainfield /
  Somerville BOE blocks, each with different candidates and totals). The source
  distinguishes them only by order, so the second block of each pair is
  published with a ` (2)` suffix on the office name.

- **Ocean** truncates municipality suffixes to three letters, and two distinct
  "Board of Education 1YR. UNEXP. TERM - OCE (Vote For 1)" contests (Ocean
  Township vs Ocean Gate) were disambiguated by their registration/ballot
  context into "… OCE (Vote For 1) Ocean" and "… OCE (Vote For 1) Ocean Gate".

- **Party normalization:** Democratic/Republican full names; non-major
  federal candidates carry their certified ballot slogan in the party column
  (e.g. Fernandez "End the Corruption!", Kuniansky "Socialist Workers Party")
  because county vendor codes for the same candidate differ (NMC/NPC/ETC/NPB…).
  Local non-major rows keep the vendor code as parsed (NM8, NOF, NON, N-E, BOE,
  blank).

- **U.S. House districts** in each county file match the certified district
  map exactly (CD8 includes part of Union County; Union has CD7/8/10/12). Union
  includes four small UOCAVA sections on its final pages; their contests are
  aggregated in with every other district's.

- **Validation:** every contest in every county file was checked against its
  source totals identity (candidates + write-ins == Total Votes Cast, and
  + Over/Undervotes == Contest Totals / Ballots Cast where printed) — zero
  unresolved mismatches. Essex/Hudson/Gloucester-style CSV sources were also
  cross-checked against their printed percent-of-votes columns. All files pass
  the four `openelections-data-tests` checks (v2.2.0).

# Discrepancies — 2026 general precinct-level CSVs

Notes on `2026/counties/20261103__nj__general__{county}__precinct.csv`
(parsed 2026-12-03/04, source PDFs/exports in
`~/code/openelections-sources-nj/2026/general/`, scripts
`src/nj_2026_general_precinct_*.py`). Coverage: 16 of 21 counties —
**Somerset and Gloucester have no precinct/district-level source** (only
county/municipality summaries), and Mercer/Middlesex have no 2026 general
sources at all. Header: `county,precinct,office,district,party,candidate,votes`
(+ breakdown columns where the source has them), UTF-8 with BOM, matching the
2026 primary precinct files.

- **Clean (precinct sums equal the county-level CSV exactly or per the notes
  below, all four data tests pass):** Atlantic, Camden, Cumberland (see
  suppression note), Essex (see note), Hudson, Monmouth (see note), Morris,
  Passaic (rebuilt by `nj_2026_general_precinct_repair.py`), Salem (see
  write-in note), Sussex, Union (see note), Warren.

- **Vote pools and suppressed cells are not published.** As in the 2026
  primary files, district rows carry district-attributable votes only;
  Vote-By-Mail/provisional/overseas pool ballots (which Dominion/Hart/
  Clarity report separately from precincts) remain a documented county-minus-
  precinct gap, and Dominion's privacy-suppressed (`***`/`protected`) cells
  are never inferred. Quantified gaps:
  - **Monmouth**: FED Overseas pool rows dropped per the 2024 precedent
    (Senate 395, House-3 75, House-4 150, House-6 166).
  - **Essex**: the XML's three congressional-district aggregate rows
    (585 federal/UOCAVA votes) are excluded — federal candidate sums fall
    short by exactly those amounts.
  - **Union**: four countywide UOCAVA sections (415 ballots) are not
    districts; per-district rows + those sections == the county CSV (the
    source also prints Kenilworth D1's blocks twice — deduped).
  - **Passaic/Cumberland**: Dominion suppresses candidate cells for small
    districts (1-13 ballots); the residual matches the suppressed amounts
    (Cumberland's provisional pool holds 607 ballots; Salem's additive
    pools 816 with 1,139 suppressed cells).
  - **Salem**: per-district Write-in cells could not be attributed after the
    source's rotated-header restructure — district Write-in rows are 0 and
    the county Write-in totals (e.g. Alloway School Board 332) sit in
    town-wide pool/suppressed rows; candidate sums reconcile.
  - **Bergen precinct-level is NOT published.** The only precinct source is
    a 735-page per-district Dominion canvass whose candidate names are stacked
    vertically and whose rows repeat per voting method; the parse (scripts
    `nj_2026_general_precinct_canvass.py` / `..._bergen2.py`) could not tie
    every contest's district rows to the county totals this pass
    (district rows after the first page of each contest were being folded
    into pool aggregates). Bergen's county-level CSV is complete; the
    precinct file needs one more pass.

- **Bergen** — the county's per-district canvass stacks candidate names
  vertically per column and repeats them per voting-method row. The current
  output stores district rows with per-method breakdowns; where the source's
  Write-in/Not-Assigned column pairs could not be separated, the unattributed
  remainder is documented by the parser (`suppressed/unallocatable votes`).
  It is an unofficial Nov 16 refresh; see the county-level section.

- **Vote-pool rows are skipped for every county** (they aggregate many
  precincts' mail/provisional ballots); every candidate's county-minus-
  precinct gap equals the pool votes for that contest, checked per contest by
  the parsers (`precinct + pool + suppressed == county`).

- **Burlington/Monmouth (zip-vs-Dominion refresh deltas)**: a handful of
  contests differ from the county-level file by 1-10 votes where the county
  file's source is a later refresh that reattributed unassigned write-in
  votes (documented in the county-level section).

- **Party codes** follow the source per county (REP/DEM/SWP/ETC/NMC...),
  as in the 2026 primary precinct files; candidate names are the county
  roster spellings after repair (federal names match the certified list via
  the county CSV).
