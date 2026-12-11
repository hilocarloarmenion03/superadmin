# LOXADA Third — Scenario-driven BPO lab
2026-12-11 | v0.2 | 186 desk simulations, all 14 roles.
Read [CBP](../CBP.md), [BPO](../BPO.md) and [open policies](../decisions.md) first. Each case tests a business activity against actual participant intent and proposes an observable acceptance condition. No production execution or measured implementation status.
| Scope | Roles | Cases | Existing (E) | Refinement (R) | New candidate (N) |
|---|---:|---:|---:|---:|---:|
| [Headquarters](headquarters.md) | 2 | 24 | 4 | 12 | 8 |
| [MangaLightNovel](mangalightnovel.md) | 4 | 48 | 18 | 25 | 5 |
| [Anime](anime.md) | 4 | 46 | 21 | 20 | 5 |
| [Merchandise](merchandise.md) | 4 | 48 | 20 | 23 | 5 |
| [Enterprise handoffs](enterprise.md) | Cross-role | 20 | 6 | 11 | 3 |
| Total | 14 | 186 | 69 | 91 | 26 |

E = reinforces existing optimization; R = needs refinement to cover scenario; N = introduces candidate not explicit in baseline. Counts are scenarios, not unique features or implementation coverage. Many cases share mechanisms. All rows are proposed acceptance scenarios, not test results.

## Continuation
Use scenario IDs when designing detailed role workflows; consolidate overlapping behaviors, identify policy gates, and keep actor/input/authority/normal flow/automation/exception/output/acceptance traceable to CBP. Do not make every case a new tab, service or table. Apply What–Why Puksaan. Add further cases when a new decision, exception or legitimate activity emerges. Resolve policy dependencies before affected implementation. Schema and application implementation remain deferred.
