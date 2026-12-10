# Adventure Pass "where to buy" answer-first rewrite — December 9, 2026

Status: prepared December 9, 2026; **not committed or deployed**. Fill in the
release section when it ships, and date the read windows from the verified
deploy date.

## Bet and scope

`/adventure-pass/` already ranks for "where to buy" variants, on average just
outside the top half of page one, and earns few clicks from them. A page that opens
with the official purchase channels should win more of those clicks: Forest Service
offices, the vendor map with its REI and Big 5 counts, mail order, and the same-day
San Bernardino digital pass. Adding the price, the second-vehicle pass, seller groups
for the Cleveland and Los Padres forests and the Big Pines exception should also help.
This is the same pattern as the [September 19 guide](2026-09-19-adventure-pass-buying-guide.md),
whose read was closed November 13 as inconclusive and leaning positive.

Changed on the existing canonical URL only (`data/pages.json`, `adventure-pass`
feature): H1, meta title, meta description, card summary, opening answer, fact
rows (price, where to buy, also covered by), badge date, `verified` (September 19
→ December 9, 2026), the where-to-buy intro, the Crestline/Running Springs seller,
the REI/Big 5, digital-pass, buy-online, sold-out and pass-rules sections, five
FAQ answers plus one new FAQ, and one related link. New sections `#cleveland` and
`#los-padres`. All existing section IDs are kept, so the seven trailhead pages'
deep links still resolve. No other page changed in the built output.

Sources and corrections: [December 9 source check](../docs/adventure-pass-buying-sources-2026-12-09.md),
[selected vendor records](../docs/adventure-pass-vendors-2026-12-09.json).
Arrowbear Liquor and Deli was removed because it is no longer on the vendor map.
That is a factual correction made inside this treatment.

## Baseline

Final GSC web data, November 9–December 6, 2026 (28 days), pulled December 9.
These are visible query/page rows restricted to the canonical page.

| Filter | Rows | Clicks | Impressions | CTR | Weighted position |
|---|---:|---:|---:|---:|---:|
| Purchase filter (September 19 definition: `buy`, `rei`, `big 5`, `big5`, `purchase`, `near me`, `online`) | 43 | 5 | 391 | 1.3% | 7.9 |
| Generic guardrail (`adventure pass`, none of the above) | 56 | 8 | 516 | 1.6% | 9.5 |
| Cleveland / Los Padres queries | 4 | 0 | 42 | 0.0% | 8.7 |
| Page total (page dimension) | — | 133 | 5,785 | 2.3% | 6.9 |

The request that started this cited 383 impressions, 5 clicks and position 7.9 for
the same cluster. Our 391 comes from a different 28-day window. The largest rows:
"where to buy adventure pass" (117 impressions, 1 click, 8.3), "big 5 adventure pass"
(35, 1, 6.2), "rei adventure pass" (34, 0, 9.3), "where to buy an adventure pass near
me" (24, 0, 8.2), "does big 5 sell adventure passes" (19, 3, 1.7). Several one-impression
rows are conversational ("can i buy online", "where to grab one").

## Read plan

Let D be the verified deploy date. The post window is D+1 through D+28, and the
pre window is D−28 through D−1. Both are re-pulled as final GSC data at read time,
at least four days after the post window ends; do not compare against the table
above. D itself is excluded. If D is December 12, 2026, the windows are November 14–
December 11 against December 13–January 9, and the read is due **January 13, 2027**.
If deploy slips, move the due date by the same number of days.

Primary metric: purchase-filter clicks, with impressions, CTR and impression-weighted
position. Secondary metrics: page-total clicks and CTR, Cleveland / Los Padres query
impressions, and Tinylytics `/adventure-pass/` pageviews. Guardrail: generic-query
clicks and CTR on the same page.

- **Success:** purchase-filter clicks of at least 10, against 5 in the baseline;
  purchase CTR at or above 2.0%; weighted position no worse by more than 1.0; generic
  guardrail CTR not down more than 20% relative.
- **Kill:** purchase CTR below baseline *and* page-total clicks down more than 20%
  while page impressions are within ±20%. If so, restore the September title and meta
  description, but keep the factual corrections.
- **Inconclusive:** fewer than 10 purchase-filter clicks in both windows combined
  counts as inconclusive whatever the direction. Extend 28 days rather than declaring a
  result. The September read moved from 6 to 8 clicks, which was too few to call.
- **Between success and kill** (for example, 7 purchase clicks with the guardrail
  holding): record the result as no detectable effect, keep the page, and close the
  read. Do not extend a read that has enough clicks but only a flat result.

## Confounders

- San Bernardino National Forest was renamed John Wayne National Forest on December 7,
  2026, just before this change. Query mix and competing pages may shift. The renamed
  forest's own pages and other sites may rank differently.
- Holiday and winter seasonality: the windows cover Christmas, New Year and snow-play
  weekends. The baseline covers November 9–December 6. No year-ago data exists for this
  page.
- `CONTENT_YEAR` and any "(2026)" → "(2027)" title change during the window would be a
  second title change. The meta title here hard-codes "(2026)". Record any bump as an
  intervention.
- The Arrowbear removal and the new Cleveland and Los Padres sections are part of the
  treatment and cannot be separated from it.
- Sitekit restamps sitemap `lastmod` on every deploy, which may trigger recrawls.
- GSC withholds some query text, and outbound purchases are not measured.

## Results

Pending. Record both windows for every metric above, the decision (retain, revise
or extend) and whether low counts make the read inconclusive.

## Release verification

Local only, December 9, 2026: `uv run build.py` exited 0 and built 85 pages, with no
freshness warnings. Stay22 was 79/79 on `bigbearmapcom`; Amazon and Viator are
declared, unconfigured and render no links, as before. `sitekit-audit` reported
0 errors and the standing `/404` canonical warning. Diffing the build against the
pre-change `dist` showed that only `/adventure-pass/index.html` changed. The
held `/angeles-closures/`, Eaton Canyon, Echo Mountain and Mount Wilson Trail
pages are byte-identical. All in-page fragment links resolve, and the FAQ JSON-LD has
nine questions matching the visible FAQ. Commit, deploy ID, deploy date and
production check: pending.

## Release — December 9, 2026

Committed as `bec6da0` (Sitekit `be0ed3a`) and deployed as Netlify `6b1a3823485018ff6785a5fb`
at 2026-12-10 05:26 UTC (December 9, 21:26 PST). Only /adventure-pass/ changed in the
build; live bytes match it. Deploy day D = December 9 (Pacific), so the read compares
December 10, 2026 to January 6, 2027 against November 11 to December 8, due January 10, 2027.
