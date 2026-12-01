# Monthly Visibility Growth Report — November 2026

Site: https://souravchandra.com

Generated: 2026-12-01 UTC

Period covered: 2026-11-01 through 2026-11-30, with the 2026-12-01 daily rollup used as the latest available trailing-7-day cross-check.

## Executive summary

November preserved authenticated Search Console collection, full route and metadata health, and the late-October PageSpeed improvement. All 11/11 sitemap routes remained HTTP 200 with complete tracked metadata. Every available November PageSpeed sample was scored successfully, homepage mobile performance stayed between 98 and 100, and SEO stayed at 100. Accessibility did not improve: `/blog/` remains the floor at 83.

Search visibility remained almost entirely name-navigation traffic. The trailing-7-day Search Console snapshot moved from **17 impressions, 0 clicks, and average position 6.9** on 2026-11-01 to **14 impressions, 0 clicks, and average position 10.6** on 2026-11-30. The 2026-12-01 cross-check fell to **11 impressions, 0 clicks, and average position 11.2**. Five overlapping snapshots from 2026-11-23 through 2026-11-27 each contained one `sourav chandra` click; they cannot be summed and may represent one underlying branded click. Every sampled query remained a Sourav/Saurav-name variant, so the corrected topical non-brand count stayed at **0**.

AI/GEO measurement also remained blocked. November added 108 prompt rows across 20 research passes: 95 were indeterminate, 13 were bounded ordinary-search negatives, and none were a determinate AI-answer response. There was no verified Sourav/domain match in those bounded search sets. AI mention and citation rates therefore remain **n/a / blocked**, not 0%.

No substantive public copy shipped in November. Forty report-only PRs merged: the October monthly report plus 20 research PRs and 19 release-record PRs. Research strengthened the future Q10 AI-authored-code evidence protocol and Q11 board-governance memo, but both remain monitor-only. The critical blocker is unchanged: PR #123 is merged and live while Q9 remains `WAITING_HUMAN`; the substantive lane must remain `BLOCKED_UNSAFE_STATE` until Sourav interactively reconciles that exact release record.

## GSC trend and blockers

| Snapshot | Covered period | Status | Trailing-7d impressions | Clicks | CTR | Avg position | Topical non-brand queries | Interpretation |
|---|---|---|---:|---:|---:|---:|---:|---|
| 2026-11-01 | 2026-10-25→2026-10-31 | OK | 17 | 0 | 0.00% | 6.9 | 0 | Name-query discovery only. |
| November high | 2026-11-01→2026-11-07 snapshot | OK | 31 | 0 | 0.00% | 7.6 | 0 | Highest impression window; still branded. |
| November low | Rolling snapshots ending 2026-11-20/21 | OK | 7 | 0 | 0.00% | 8.0 | 0 | Low-volume fluctuation. |
| Branded-click window | Five overlapping snapshots, 2026-11-23→2026-11-27 | OK | 8–14 | 1 each | 7.14%–12.50% | 5.3–6.1 | 0 | One name-query click repeated across overlapping windows; not five independent clicks. |
| 2026-11-30 | 2026-11-23→2026-11-29 | OK | 14 | 0 | 0.00% | 10.6 | 0 | Month-end snapshot; top query remained a misspelled name variant. |
| 2026-12-01 | 2026-11-24→2026-11-30 | OK | 11 | 0 | 0.00% | 11.2 | 0 | Latest cross-check; discovery weakened and remained branded. |

- **Property access:** healthy on all 29 available November collector runs through the dedicated service account and healthy again on 2026-12-01. Search Console verification/property access is not blocked.
- **Collection gap:** there is no 2026-11-11 raw or derived collector row. Every other November date has exactly one authoritative raw row; there are no duplicate November raw dates.
- **Trend:** November rolling snapshots ranged from 7 to 31 impressions and from average position 5.3 to 10.6. The month ended below its impression peak and with weaker branded-query position.
- **Position caveat:** the scorecard still labels average position as Stretch, but sampled rows are name-navigation queries. It does not prove discovery for fractional CTO, CaaS, AI MVP, technical due diligence, or founder-guide terms.
- **Real search blocker:** the latest window has 11 impressions, 0 clicks, and 0 topical non-brand queries against 300 impressions, 8 clicks, and 12 non-brand queries in the 30-day benchmark.
- **Manual states:** sitemap submission/request-indexing completion remains unchecked in `seo/strategy.md`. Bing Webmaster ownership and sitemap submission remain unconfirmed in the repository.

## PageSpeed, performance, accessibility, and technical health

| URL | 2026-11-01 mobile perf | 2026-11-30 mobile perf | November successful range | End-of-month LCP / CLS / TBT | SEO | Accessibility |
|---|---:|---:|---:|---|---:|---:|
| `/` | 100 | 99 | 98–100 | 1.5s / 0.004 / 0ms | 100 | 96 |
| `/blog/` | 99 | 99 | 98–99 | 1.5s / 0 / 0ms | 100 | 83 |
| Fractional CTO guide | 100 | 100 | 94–100 | 1.5s / 0.001 / 0ms | 100 | 85 |
| CaaS guide | 99 | 98 | 94–100 | 1.5s / 0 / 0ms | 100 | 86 |

- **Technical/indexability:** all 11/11 tracked routes stayed HTTP 200 with complete title, description, canonical, JSON-LD, and indexability checks. `robots.txt` and `sitemap.xml` remained healthy.
- **Performance:** all four tracked URLs had successful scored samples on each of the 29 available collector dates. Homepage performance averaged 99.62; `/blog/` averaged 98.86. Most LCP readings remained 1.5s, with isolated 3.0s samples on the two article routes.
- **SEO:** 100 on every successful monitored sample.
- **Accessibility:** unchanged. `/blog/` remains at 83 against the target of 95; the two tracked articles remain at 85 and 86. This is the clearest technical quality gap.
- **Measurement gap:** PageSpeed has no 2026-11-11 sample because the daily collector row is absent, not because the PageSpeed API failed.

## Benchmark target status

Latest scorecard snapshot: 2026-12-01.

| Metric | Current | Target | Status | Interpretation |
|---|---:|---:|---|---|
| Google impressions / trailing 7d | 11 | 300 | Behind | 289 below target; no topical query yet. |
| Google clicks / trailing 7d | 0 | 8 | Behind | No organic click in the latest window. |
| CTR | 0.0% | 1.5% | Behind | Discovery volume and intent remain insufficient. |
| Avg position | 11.18 | 50 or better | Stretch | Misleading positive because sampled rows are name-navigation queries. |
| Non-brand queries with impressions | 0 | 12 | Behind | Primary growth gap. |
| Live sitemap routes HTTP 200 | 100% (11/11) | 100% | Stretch | Protect. |
| Metadata coverage | 100% (11/11) | 100% | Stretch | Protect. |
| Homepage mobile PageSpeed | 100 | 90 | Stretch | Late-October improvement persisted through November. |
| PageSpeed SEO | 100 | 100 | Stretch | Protect. |
| Minimum accessibility | 83 | 95 | Watch | `/blog/` remains the floor. |
| AI/GEO mention rate | n/a | 5% | Blocked | Newest 40 rows contain no determinate AI-answer result. |
| AI/GEO citation rate | n/a | 2% | Blocked | Newest 40 rows contain no determinate AI-answer result. |
| SERP top-20 coverage | n/a | 5% | Blocked | Dedicated reproducible rank metric is not populated. |
| SERP top-10 coverage | n/a | 6% at 90d | Blocked | Dedicated reproducible rank metric is not populated. |
| Source-gap closure | n/a | 3 | Blocked | Action tracker does not yet populate the metric. |

Status distribution: **5 Stretch, 1 Watch, 4 Behind, and 5 Blocked**. Technical safeguards and homepage performance meet target; discovery, authority, accessibility, and measurement completeness do not.

## AI/GEO mention and citation trend

- **November volume:** 108 prompt rows across 20 weekday research dates.
- **Bounded search evidence:** 13 usable ordinary-search result sets contained no Sourav/domain match: 11 rows marked `No in usable result set` and two Brave sets explicitly marked `Not measured — ordinary search only` for AI-answer metrics.
- **Excluded evidence:** 95 rows were indeterminate because surfaces were challenged, throttled, non-extractable, mixed, unrelated, or intent-drifted.
- **Direct AI-answer denominator:** 0 determinate rows. AI-answer mention and citation rates remain **n/a / blocked**.
- **Month-over-month:** October had 109 rows, 22 bounded search negatives, one bounded search-positive set, and 86 indeterminate rows. November had no positive set and fewer usable search observations: 13 of 108 rows.
- **Measurement rule:** ordinary search results and direct source fetches do not establish AI-answer mention/citation, exact rank, demand, source independence, or Google indexation.

## Competitor and trend findings

1. **Provider-led surfaces still dominate usable search:** the two usable CaaS Brave sets exposed practitioners, consultancies, and directories without Sourav. Later DuckDuckGo, Brave, Bing, and Google ladders were mostly challenged, throttled, non-extractable, or intent-drifted, so broad absence claims are not supported.
2. **Canonical consolidation remains correct:** current sources keep repeating buyer controls already divided across Sourav's existing fractional-CTO, CaaS, AI-MVP/RAG, technical-DD, and founder/quote pairs. November research repeatedly ended as `REPEAT_CONFIRMATION`; it did not support another annual, city, pricing, checklist, handover, SBOM, or framework route.
3. **Q10 evidence advanced:** ENISA's draft AI-assisted-development guidance, CISA acquisition/SBOM material, GitHub review and attestation guidance, NIST SSDF, SLSA provenance, and a 239-practitioner survey support a future buyer artifact: intent/scope → authority and named ownership → executable checks → supply-chain evidence → reviewer reasoning → residual uncertainty → named acceptance. Draft and self-reported sources must remain explicitly labeled.
4. **Q11 evidence advanced:** NIST SP 800-221 Rev. 1 provides dated enterprise ICT-risk governance vocabulary for a future fractional-CTO board memo. Keep the artifact centered on decision → risk → runway → owner → next action; do not turn the draft into a KPI list, compliance claim, or universal threshold.
5. **AI lifecycle changed without invalidating current copy:** OpenAI moved the eligible-existing-customer fine-tuning job cutoff to 2026-12-15 while retaining the 2026-11-30 Evals shutdown and listed 2027-01-14 GPT-4.1 fine-tune shutdowns. Sourav's current RAG/fine-tuning article does not state the superseded date, so no public rewrite was justified in November.
6. **Evidence-to-decision remains the technical-DD edge:** current pages repeat checklists, evidence packs, codebase readiness, finding-to-thesis translation, remediation ownership, closure evidence, and IC synthesis. Preserve the checklist and codebase companion rather than splitting them into thin variants.
7. **Source lifecycle remains volatile:** several sources recovered from certificate, verification, or transport failures while others moved behind verification, timed out, returned 404/503, or failed resolution. Final-domain, title, transport, lifecycle, relevance, and exact claim support must be rechecked before any approved public edit.

## Actions shipped and PRs merged

**40 report-only pull requests merged in November (#146–#185), plus 29 daily collector commits on `master`.** GitHub Pages deploys from `master`; the recurring action ledger records matching Pages runs and cache-busted canonical-domain marker checks for the research/release records.

- **#146:** published the October visibility growth report.
- **20 research PRs:** #147, #148, #150, #152, #154, #156, #159, #161, #163, #165, #167, #169, #171, #173, #175, #177, #178, #180, #182, and #184.
- **19 release-record PRs:** #149, #151, #153, #155, #157, #158, #160, #162, #164, #166, #168, #170, #172, #174, #176, #179, #181, #183, and #185.
- **No substantive public change:** no November PR changed article copy, route inventory, titles, metadata, schema, CTA, offers, pricing, dependencies, workflows, or runtime code.
- **Measurement durability:** 29 authoritative November raw rows were retained with no duplicate dates; benchmark scoring and evidence-state checks were rerun after each research pass.
- **Research output:** Q10 and Q11 evidence packets advanced to monitor-only states while canonical consolidation and source-lifecycle controls prevented thin or unsupported pages.

## Next priorities for December

1. **Reconcile PR #123 interactively:** confirm the exact intended Q9 approval/release record. Until then, keep Q9 `WAITING_HUMAN`, the substantive lane `BLOCKED_UNSAFE_STATE`, and Q10 unselected.
2. **Create topical discovery:** monitor GSC for established service/topic routes. Treat name-query position and clicks as navigation, not commercial progress; require first-party topical query evidence before changing titles, anchors, or route inventory.
3. **Confirm webmaster states:** GSC property access works, so do not request new OAuth. Confirm or submit `https://souravchandra.com/sitemap.xml`, record request-indexing state where applicable, and verify Bing Webmaster ownership plus sitemap submission.
4. **Restore direct AI-answer measurement:** obtain determinate answer-engine evidence or keep mention/citation metrics at `n/a`; never turn ordinary SERP absence into a 0% AI-answer rate.
5. **Complete benchmark instrumentation:** populate reproducible SERP top-20/top-10 coverage and source-gap closure.
6. **Raise the accessibility floor:** prioritize `/blog/` at 83, followed by article templates at 85–86, toward the 95 target.
7. **Investigate the missing 2026-11-11 collector run:** preserve existing data, determine why the daily sample is absent, and prevent future gaps without manufacturing a backfill.
8. **Maintain source lifecycle:** recheck OpenAI's post-2026-11-30 Evals state, the 2026-12-15 fine-tuning cutoff, NIST draft status, and every cited provider/primary source immediately before any approved edit.

## Blockers to report

- **Search Console verification/property access is not blocked.** Service-account collection succeeded on all 29 available November runs and on 2026-12-01.
- **Topical search discovery remains blocked in practice:** 11 impressions, 0 clicks, and 0 corrected topical non-brand queries in the latest trailing-seven-day window.
- **One daily collector sample is missing:** there is no raw or derived row for 2026-11-11.
- **Sitemap submission/request-indexing and Bing Webmaster status remain unconfirmed** in the repository.
- **Direct AI-answer visibility is unmeasured:** the scorecard correctly reports mention and citation as `n/a / blocked`, not 0%.
- **SERP coverage and source-gap closure metrics remain unimplemented/blocked.**
- **Accessibility remains below target**, especially `/blog/` at 83.
- **Editorial state is unsafe:** PR #123 is merged/live while Q9 remains `WAITING_HUMAN`; substantive automation must remain blocked pending interactive reconciliation.
