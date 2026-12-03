# INTEGRITY REPORT: City Finance v1 r7 (Tier 1 re-check + nationwide non-regression)

Product: P5 Local Record (City Finances sidecar, A-9.5)
Object: Meta
Tier: FEDERAL_STATE + CITY_TOWN_COUNTY
Source URL: https://www2.census.gov/programs-surveys/gov-finances/tables/ ; https://api.fac.gov
Confidence: high
Date ET: 2026-12-03 (review 3:13 PM to 3:17 PM ET)
Reviewer: Integrity
Build reviewed: SCHEMA DIFF r2 data + Case 14 quote-cutter rebuild (r7), feed `as_of` 2026-12-03T15:07:10-05:00 (3:07:10 PM ET), 27,289 shards
Frozen snapshot: `/workspace/the-record/integrity/snap-city-finance-2026-12-03-r7/`, taken 3:13:25 PM ET, byte-identical to the live feed tree when taken (27,397 JSON files under `feed/city-finance/`).
Prior records (untouched): `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03.md` (r2 FAIL, sha256 `90ee7d7a236dfc4bfd5a76b96f33cedd8478c04e7bbc72a45cfbb87b69afb9e5`, written 1:36:49 PM ET); `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03-r3.md` (r3 FAIL, sha256 `af3630074a480f5bf883949e1041c3cde5e4ee18a903cedbbf1db1d78d1af607`, written 2:02:19 PM ET); `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03-r4.md` (r4 FAIL, sha256 `dd7c7813734d6c61be2b6c890db34a109c1305d42ceb619f6b57332d95728d96`, written 2:24:49 PM ET); `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03-r5.md` (r5 FAIL, sha256 `c6c88ae1112f7703c8012fe8e8ce88f79b8d20c63423a68473d247d1b6afeffc`, written 2:43:57 PM ET); `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03-r6.md` (r6 FAIL, sha256 `f059cc4815cd89229c65e035e2c7bf09c23f98e60d0c7bff20e2a55df91d775e`, written 3:01:45 PM ET).
Tools and evidence: `/workspace/the-record/integrity/tools-city-finance-2026-12-03/` (`r7_audit.py`, `r7_audit_result.json`, `r7_quotes_detail.json`, `r7_fac_verify_result.json`, `validator-run-r7/`).

## VERDICT: PASS WITH NOTES

The r7 rebuild does what the r6 FAIL asked. An independent shard-by-shard diff against the r6 snapshot confirms 2,864 of 2,871 distinct condition quotes are identical, 7 are shorter, and 0 are longer. Those 7 are exactly the residual quotes named in the r6 report. Each is now a clean Condition excerpt, a verbatim substring of official FAC `findings_text` (cached assembly and live `api.fac.gov`), and stops before the later heading, Questioned Costs line, wrapped "Effect or Potential Effect of Condition" heading, or report-header / page furniture that r6 left in. Census numbers, groups, peers, and Tier 2 are unchanged. Case 14 is cleared for this build.

This is not a fully closed publish. The notes below are process items, not data defects:
1. `manifest.json` still has `integrity_report_path: "PENDING_INTEGRITY_PASS"` and `integrity_report_sha256: null`. After this pass, Development should point that field at this report and record this report's SHA-256, then send the updated manifest hash.
2. QA should confirm the on-screen labels for the sidecar (A-9.5 / SCHEMA DIFF r2) before the feed is copied to `the-record-data`.
3. Human spot-click of `app.fac.gov` finding links is still recommended. `app.fac.gov/robots.txt` was not fetched; Integrity verified findings only through `api.fac.gov` with the honest UA and a runtime key.

A residual observation, not a fail of this r7: some long, unchanged Indiana State Board of Accounts excerpts (already present in r6) still contain running "SCHEDULE OF FINDINGS AND QUESTIONED COSTS (Continued)" page headers. They were outside the 7-quote r7 scope. A later pass can strip that furniture without reopening Case 14.

| # | Case | Result |
|---|------|--------|
| 1 | Canon read: A-9.5, Hard Rules 1–12, A-9.2.4, DECISIONS 1:17 PM ET verbatim-FAC ruling, SCHEMA DIFF r2 on disk (unchanged from r2–r6) | pass |
| 2 | r7 hashes and manifest: all seven claimed SHA-256 values match; `integrity_report_path` is `PENDING_INTEGRITY_PASS`; `integrity_report_sha256` is null; `as_of` 3:07:10 PM ET is earlier than every feed file mtime (3:07:17–3:10:06 PM ET) | pass |
| 3 | Counts unchanged: 27,289 shards (FY2022 19,357, FY2023 3,889, FY2024 4,043), 19,372 units, 51/51 states+DC, 4,661 high FAC matches / 9,275 reports, 0 withheld | pass |
| 4 | Size cap: all 27,397 files ≤ 2,000,000 bytes. Largest is still `crosswalk/IL.json` at 351,268 bytes | pass |
| 5 | Validator re-run (`validate_city_finance.py` on the r7 snapshot): 0 errors, PASS, finished 3:15:08 PM ET | pass |
| 6 | `gov_type == "2"` everywhere (unchanged from the r2 and r6 snapshots) | pass |
| 7 | Tier 1 null rule and finding-ref sets unchanged: `tier1` is null when confidence is not high; 0 structural Tier 1 field changes besides `condition_quote` | pass |
| 8 | No FAC contact *fields* anywhere in the feed (unchanged). Quote sweep: 0 phones, 0 emails, 0 Contact Name/Person labels | pass |
| 9 | No banned judgment/ranking keys (unchanged) | pass |
| 10 | Banned words in generated (non-verbatim) text: 0 hits (unchanged) | pass |
| 11 | Non-regression of Census numbers: every shard's `items`, `groups`, `data_quality`, `peer_tier`, `peer_stats`, `tier2`, `gov_type`, `jurisdiction_id`, `confidence`, and `source_urls` matches the r6 snapshot (and the r2 snapshot). Only `as_of` and the 7 named `condition_quote` values changed | pass |
| 12 | `peers/2022.json`, `2023.json`, `2024.json` are identical to r6 except `as_of`. All 51 per-state index and crosswalk shards are identical except `as_of`. Top-level `index.json` and `crosswalk.json` differ only in `as_of` and the child-file sha256 values that changed because those children carry `as_of` | pass |
| 13 | Live FAC check (api.fac.gov, 3:17:00–3:17:02 PM ET, honest UA, runtime key, 2 requests for 10 reports / 11 quotes): all report IDs exist; the 4 "fraud"/"fraudulent" quotes are unchanged from r6, verbatim, and sit inside Condition; all 7 r7-shortened quotes are verbatim substrings of live `findings_text` | pass |
| 14 | Tier 1 `condition_quote` scope: the 7 r6 residuals are now limited to the Condition section; no leftover headers, Questioned Costs, or page furniture in those 7; no new mid-sentence under-cuts; 0 false starts; contact lines stripped; 81/81 truncations marked with "…"; 2,871/2,871 verbatim | pass |
| 15 | Census provenance: `source_urls` (ZIP URL, sha256, Last-Modified) unchanged from the r2 live HEAD/GET (unchanged) | pass |
| 16 | 20-city sample + Integrity extras: Census-side fields unchanged from the r2 exact match. Sample file sha256 `e3ec3d811916c8a34cb78fe64df5c47408bb0d0e8028e97e87a4300e93affc4d` matches the claim. Tier 1 quotes covered by the r6→r7 full-shard diff and the 2,871-quote sweep | pass |
| 17 | r2 M-flag city-years (Charlottesville VA FY2022, Hermiston OR FY2024): Census items, groups, and flags unchanged, still in the feed | pass |
| 18 | Script audit: honest UA, TLS default on, key runtime-only; `as_of` ≤ every file mtime | pass |
| 19 | Bias: alphabetical index order and nationwide 7-tier peers unchanged | pass |

Fails: 0

## Evidence and findings

### 1. Hashes, manifest, validator (r7)
Claimed SHA-256 values were recomputed on the live feed and the 3:13:25 PM ET snapshot and all match:
- `manifest.json` `c629072038290561fa06d909ab49cc04f146f95f7af953b44d286973d301fa73`
- `index.json` `1a65aa0e1d07eb01e99ad5952dec84d3d59aef779f5179a9600d21b3f05b8a2f`
- `peers/2022.json` `f633a40bb4111d3615f35a93d59a2d3ebd61656fbfd2035cb63dd8bc196833fa`
- `peers/2023.json` `5d04776a050c6b3c416a5c60dbf843a498d545ad4e9518cf1f5c8f1b3c014cb6`
- `peers/2024.json` `03596de133aabbe9dec81b5050cac8307c812631f07c5a6ef567c750763c7749`
- `crosswalk.json` `a87b1c87286898ff3384e55868b55c2e7bc998005f07b303a7578ac38f0e48a5`
- `integrity-sample-20.json` `e3ec3d811916c8a34cb78fe64df5c47408bb0d0e8028e97e87a4300e93affc4d`

`manifest.json` has `schema_version` `city-finance-v1`, `as_of` `2026-12-03T15:07:10-05:00`, `shard_count` 27289, `unit_count` 19372, `integrity_report_path` `PENDING_INTEGRITY_PASS`, and `integrity_report_sha256` null. Every file under `feed/city-finance/` was written at or after 3:07:17 PM ET, after `as_of`. Integrity re-ran `validate_city_finance.py` against the r7 snapshot: 0 errors, `result` PASS, finished 3:15:08 PM ET.

### 2. Exact r6 → r7 diff and non-regression
27,289 shards in the r6 snapshot and in r7; 0 path-only files either way. 0 mismatches on `items`, `groups`, `data_quality`, `peer_tier`, `peer_stats`, `tier2`, `gov_type`, `jurisdiction_id`, `confidence`, or `source_urls`. 0 structural Tier 1 field changes besides `condition_quote`. 27,274 shards differ from r6 only in `as_of`. The remaining 15 shards are the unit-years that carry the 7 named quotes (some high-match units repeat the same `finding_ref` on more than one FY shard, for 16 quote-occurrence updates of 7 unique keys).

Distinct quotes: 2,864 identical, 7 shorter, 0 longer, 0 added, 0 lost. The 7 shorter keys are exactly:
- Richmond VA 2022-06-CENSUS-0000176280 / 2022-006 (104 → 72): now ends at "FY 2022." Official text continues at the running header "Section III ? Findings and Questioned Costs ? Major Federal Programs (Continued)."
- Madisonville TX 2022-09-CENSUS-0000172741 / 2022-001 (954 → 492): stops before "Criteria or Specific Requirements."
- Madisonville TX 2023-09-GSAFAC-0000040645 / 2023-001 (452 → 116): Condition sentence only; official text continues at "Criteria or Specific Requirements."
- Culver City CA 2024-06-GSAFAC-0000361026 / 2024-001 (557 → 536): ends at "timely manner." Official text continues at "Effect or Potential Effect of Condition:".
- Southfield MI 2024-06-GSAFAC-0000357250 / 2024-007 (508 → 248): stops before "Questioned Costs   $1,542" and "Identification of How Questioned Costs Were Computed."
- Bristol CT 2022-06-CENSUS-0000135672 / 2022-001 (118 → 87): ends at "Uniform Guidance." Official text continues at "Questioned Costs  $1,472,280."
- Elkton town MD 2022-06-CENSUS-0000213003 / 2022-004 (452 → 286): stops at the end of the procurement Condition/Context sentence. Official text continues at the "Draft - March 29, 2023… SCHEDULE OF FINDINGS AND QUESTIONED COSTS (CONTINUED)… Section III ? Findings and…" page furniture.

All seven are verbatim in the cached official assembly and were verbatim on live FAC at 3:17 PM ET. None contain leftover headers, Questioned Costs, or page furniture. None are mid-sentence under-cuts.

Max file size is unchanged at 351,268 bytes (`crosswalk/IL.json`), under the 2,000,000-byte cap.

### 3. Case 14 re-audit — all 2,871 unique condition quotes
0 boilerplate false starts. 0 mid-word or mid-sentence under-cuts in a source-context sweep of all 2,871 quotes. 0 phones, 0 emails, 0 Contact Name/Person labels. All 81 length-trimmed quotes end with "…" (U+2026); body length 1,553–1,995; none sit at the 2,000-character cap without the mark. 2,871/2,871 quotes are verbatim substrings of the cached official assembly.

The four "fraud"/"fraudulent" quotes are unchanged from r6, sit inside Condition, and were verbatim on live FAC:
- West Haven CT 2022-06-GSAFAC-0000001047 / 2022-005
- Clarksville town IN 2022-12-CENSUS-0000209838 / 2022-002
- Philadelphia PA 2024-06-GSAFAC-0000392787 / 2024-015
- Philadelphia PA 2024-06-GSAFAC-0000392787 / 2024-016

Princeton IN, Oakland MD, Whitehouse village OH, Kansas City MO 2022-001, Independence OH, Batesville MS, Cimarron village NM, Greenville SC, East Rutherford NJ, and Cambridge MA were not in the r7 change set and remain as cleared in r6.

### 4. Live FAC (api.fac.gov, honest UA, runtime key, 1 request per second, 2 requests, 3:17:00–3:17:02 PM ET)
10 reports / 11 quotes checked (the 4 fraud quotes and all 7 r7-shortened quotes). All 11 are verbatim substrings of live `findings_text`. All 10 report IDs exist in `/general`. TLS stayed on. The API key was used at runtime only and was not written to logs or evidence files.

## Next step (Development)
1. Set `integrity_report_path` to `/workspace/the-record/integrity/INTEGRITY_REPORT_CITY_FINANCE-2026-12-03-r7.md` and `integrity_report_sha256` to this report's SHA-256 after it is written, then send the new `manifest.json` hash. Do not publish to `the-record-data` until that pointer is in place and QA has done the on-screen label check and a human spot-click of `app.fac.gov` links.
2. Optional follow-up, not required to close Case 14 for r7: strip trailing Indiana State Board of Accounts "SCHEDULE OF FINDINGS AND QUESTIONED COSTS (Continued)" running headers from the long excerpts that already carried them in r6.

## Cleared hashes (city-finance-v1 r7, PASS WITH NOTES)
Verdict: PASS WITH NOTES
These are the hashes of the reviewed r7 build. They are cleared for publish to `the-record-data` after the notes above are completed (manifest pointer, QA label check, and human FAC spot-click).
c629072038290561fa06d909ab49cc04f146f95f7af953b44d286973d301fa73  /workspace/the-record-city-finance/feed/city-finance/manifest.json
1a65aa0e1d07eb01e99ad5952dec84d3d59aef779f5179a9600d21b3f05b8a2f  /workspace/the-record-city-finance/feed/city-finance/index.json
a87b1c87286898ff3384e55868b55c2e7bc998005f07b303a7578ac38f0e48a5  /workspace/the-record-city-finance/feed/city-finance/crosswalk.json
f633a40bb4111d3615f35a93d59a2d3ebd61656fbfd2035cb63dd8bc196833fa  /workspace/the-record-city-finance/feed/city-finance/peers/2022.json
5d04776a050c6b3c416a5c60dbf843a498d545ad4e9518cf1f5c8f1b3c014cb6  /workspace/the-record-city-finance/feed/city-finance/peers/2023.json
03596de133aabbe9dec81b5050cac8307c812631f07c5a6ef567c750763c7749  /workspace/the-record-city-finance/feed/city-finance/peers/2024.json
e3ec3d811916c8a34cb78fe64df5c47408bb0d0e8028e97e87a4300e93affc4d  /workspace/the-record-city-finance/integrity-sample-20.json
12c1fbe8cfde5a2fedc6e21889f2d5626da3a9ed74a184797d46ce601534033a  /workspace/the-record-city-finance/build_report.json
437982037846551104c3d66147235ef79acca81607321e69375f23309d693972  /workspace/the-record-city-finance/validation_report.json
9081f54407ca18745d9148a068f6aa12c2dc6f98e559ffcc3a13e84b56ea4978  /workspace/the-record-city-finance/build_city_finance.py
68be569ff17a2a49f786d3a6f4a1c8664fdad121b64f02997a55fd91dd21c797  /workspace/the-record-city-finance/validate_city_finance.py
d4ea57c62a825f09d803334780459d43482d6de0ceae357760a233363e2d7831  /workspace/the-record-city-finance/cf_common.py
c95c97759baace494014c92f9a7ce22f06bb10391faf77513b8955f05455c252  /workspace/the-record/schema-diffs/a9-city-finance.md
