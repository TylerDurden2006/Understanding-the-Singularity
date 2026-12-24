---
type: worked-example
status: example
updated: 2026-12-19
summary: "Worked example of testing and pricing one offer."
tags:
  - singularity
  - strategy
---

[[01-Productivity/1-Strategy/My Strategy For Singularity/Preparing for Singularity|Preparing for Singularity]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence|Previous]] · [[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 3 — Monthly offers and cash requirements|Cash requirements]]

# Pilot — Redirect map review

**Bottom line.** This fictional six-row redirect exercise demonstrates an independent file check a buyer can reproduce before sharing real data. It keeps four clean mappings and holds two uncertain rows for human approval.

**Jump to:** [[#The decision|Decision]] · [[#Inputs the lead supplies|Inputs & findings]] · [[#Corrected candidate file|Candidate CSV]] · [[#Exception file|Exception CSV]] · [[#Acceptance tests|Acceptance tests]] · [[#Handover text|Handover]]

#### Fictional exercise

All paths and products below are invented. This example makes no claim about a live store, prior customer, or search traffic.

## The decision

A release lead supplies six old paths. Every row has a destination, so the map looks complete. Which rows can the lead approve?

**Answer.** Keep row `01`. Fix rows `02`, `03`, and `04`. Hold rows `05` and `06` for owner decisions. Never import all six as supplied.

## Inputs the lead supplies

- Old paths `01` to `05` no longer load. Row `06` still loads.
- New catalog maps item A (red) to `/p/red` and item B (blue) to `/p/blue`. Item C is retired with no approved replacement.
- Direct links only. Source and destination must share the same item. Multiple retired paths can point to one product.
- This is a file review only. The lead tests live HTTP responses after import.

| ID | Old path | Item | Proposed destination | Finding | Proposed action |
|---|---|---|---|---|---|
| 01 | `/old/red` | A | `/p/red` | Correct item and direct path | Keep `/p/red` |
| 02 | `/old/blue` | B | `/p/red` | The page exists but shows the wrong item | Change to `/p/blue` |
| 03 | `/v1/red` | A | `/old/red` | Goes through row 01 | Change to `/p/red` |
| 04 | `/v1/blue` | B | `/v1/blue` | Points back to itself | Change to `/p/blue` |
| 05 | `/old/green` | C | `/` | The lead has approved no replacement | Hold for the owner's decision |
| 06 | `/current/red` | A | `/p/red` | The source still loads | Hold until the lead resolves the source status |

[Google's site move guide](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) covers mapping and redirect chains. [Shopify's redirect rules](https://help.shopify.com/en/manual/online-store/menus-and-links/url-redirect) explain why a live source path blocks a redirect. Apply rules for the buyer's actual platform.

## Corrected candidate file

```csv
id,old_path,new_path,item
01,/old/red,/p/red,A
02,/old/blue,/p/blue,B
03,/v1/red,/p/red,A
04,/v1/blue,/p/blue,B
```

## Exception file

```csv
id,old_path,reason,decision_owner
05,/old/green,no approved replacement,catalog owner
06,/current/red,source still active,release lead
```

These are review files. The target platform can require different import columns. The release lead controls publication.

## Acceptance tests

| Test | Expected | Result on this example |
|---|---|---|
| Coverage | Each input ID appears once across both files | 4 candidates + 2 holds = 6 unique IDs |
| Item identity | Each candidate uses the approved path for its item | A appears twice at red. B appears twice at blue. |
| Direct destination | No candidate points to itself or another old path | 0 unresolved chains or loops in the candidates |
| Missing authority | Each uncertain case has a reason and owner | 05 and 06 stay out of the candidate file |
| Evidence boundary | The report separates file checks from live results | Live responses and search rankings remain untested. |

**Mutation check.** Point row `02` back to `/p/red`: count still passes, item identity must fail. Delete row `05`: coverage must fail. If either slips through, fix the check before selling the service.

## Handover text

> I reviewed six supplied paths. One mapping passed as supplied. I corrected three and placed two on hold. Please review the exceptions before release. The attached checks cover the supplied files. Your release lead still needs to test the live paths.

[[01-Productivity/1-Strategy/My Strategy For Singularity/Stage 5 — Offer research and buyer evidence#Backup — Release file review|See the scope, price test and reasons to reject this offer]]
