# LOXADA Third — Planning diary
## 2026-12-11 — Consolidation checkpoint
- Reviewed prior CBP mapping and Puksaan across all 14 accounts, including revised Production Contractor role, analogous Commission Supplier abstraction, structured transactional supplier supply, cross-department adaptation/merchandising, inventory disposition, financial reconciliation and exception ownership.
- Consolidated CBP and BPO from conversation rather than copying older implementation. Recorded open policy decisions, automation boundaries, role-specific optimizations and stress-test cases.
- Created GitHub third from cleaned superadmin starter main. No existing production implementation or database was changed by this documentation work. No hosted database is provisioned by these Markdown files.
- Current phase: BPO. Next: decompose each CBP activity into trigger/actor/input/action/automation/authority/output/exceptions/acceptance test, validate unresolved commercial policies, then data architecture. No blind reuse and no implementation before plan.
- Keep this diary and relevant documents updated as work proceeds. Read navigation.md first when starting a new conversation.

## 2026-12-11 — Scenario-driven BPO v0.2
- Simulated 186 business cases: HQ 24, MangaLightNovel 48, Anime 46, Merchandise 48, enterprise handoffs 20. All 14 account types covered; 69 existing BPO cases, 91 refinements, 26 new candidates. Counts verified from committed rows, not implementation test results.
- Added scenarios/README.md and five case files; updated BPO.md with consolidated findings. CBP baseline unchanged; no new role or supplier internal management. No production site testing or code/database changes.
- Next: derive detailed role/activity workflow specifications from scenarios, consolidate repeated mechanisms, resolve relevant open policy decisions, verify CBP traceability, then architecture planning. Read scenario lab before continuing.

## 2026-12-11 — Scenario exploration round 2
- User requested more scenarios before consolidation. Added 160 cases: HQ 20, MangaLightNovel 40, Anime 40, Merchandise 40, enterprise 20; ten additional cases per account type plus twenty cross-role cases. Total 346 unique scenario IDs verified by reading all ten case files.
- Explored routine discovery/consumption, bulk work, supplier term changes, data quality, physical operations, BI comparability, account recovery, delivery/financial edge cases and cross-role continuity. Each case records candidate BPO and observable acceptance condition. Round 2 deliberately not consolidated or classified E/R/N. Existing CBP and BPO v0.2 remain unchanged; see scenario index for latest exploration.
- Continue scenario discovery before consolidation. No code/schema/production changes or live QA.

## 2026-12-11 — Scenario exploration round 3
- Added 192 scenarios: Headquarters 24, MangaLightNovel 48, Anime 48, Merchandise 48, enterprise 24. Twelve new situations per account type plus 24 shared/handoff cases. Total 538 unique IDs across 15 files verified from GitHub.
- Focused on routine convenience, search/filter semantics, chapter/episode navigation, context preservation, accessibility, high-volume work, supplier collaboration, analytical questions, safe bulk operations and removal of redundant manual work. Each row includes candidate BPO and an observable acceptance condition.
- User requested exploration before consolidation. Round 3 remains unclassified/unconsolidated; CBP and BPO baseline unchanged. Continue exploring as directed, then consolidate overlapping behaviors and resolve applicable policies before architecture. No live tests or code/database changes.

## 2026-12-11 — BPO consolidation v0.3
- User requested consolidation and clarified Data Warehousing/BI academic subject; OLAP cubes and analytics are core requirements. Created consolidation/README.md, mechanisms.md (17 shared mechanisms), roles.md (all 14 role workflows), BI.md (logical fact grains, dimensions, cube operations, four analytics types, ingestion/quality and acceptance requirements), traceability.md (538 unique scenario IDs assigned one primary mechanism, source links retained). Verified counts programmatically from the 15 existing scenario files. Primary assignment is a first pass; semantic/secondary dependency review remains.
- Updated BPO.md, navigation.md, decisions.md and scenario index. CBP unchanged, no physical schema, production code or database changes. Next: What–Why Puksaan and policy gates, targeted gap scenarios and BPO finalization; then transaction and dimensional data architecture.

## 2026-12-11 — Comprehensive BPO What–Why Puksaan v0.4
- Challenged all 17 mechanisms and 14 role workflows; retained legitimate scope, rejected/merged/conditioned unnecessary interactions and strengthened authority, supply, fulfillment, finance, filtering and recovery requirements. Reviewed BI cube families, fact grains, dimensions, measures, OLAP and four analytics types with 13 explicit analytical fixtures.
- Verified all 538 original scenario IDs and primary source links against 15 scenario files, zero omissions/extras/duplicate IDs/wrong paths; selected high-risk secondary dependencies and 24 composite acceptance gates. Not a complete independent semantic audit of every row or live software test.
- Created puksaan/README.md, mechanisms.md, roles.md, BI-review.md, gaps.md. Updated BPO.md, navigation.md, decisions.md and consolidation index. CBP baseline unchanged. Next: resolve P01–P13 as applicable, validate remaining semantic/secondary routing, finalize BPO, then operational/dimensional architecture. No code, schema, production data or deployment changes.

## 2026-12-11 — Finalized logical BPO v1.0
- User requested customer-level highest/lowest OLAP What–Why Puksaan, non-hardcoded subscription prices and finalization. Retained scoped Customer dimension and dynamic ranking by selected measure/population/period; rejected unnecessary identity disclosure and public ranking. Added configurable effective offer and plan versions, initial one monthly paid plan/manual renewal, exact price unset.
- Selected design defaults or explicit deferrals for all P01–P13, documented analytical semantics and launch gates. Reviewed all 24 composite gap cases against policies; retained 13 BI fixtures and added 7 targeted fixtures. These are conceptual design validations, not executed tests. Prior 538 scenario references retained; semantic secondary dependency review continues during architecture/test planning.
- Created finalization/README.md, policies.md, analytics-contract.md, validation.md. Next: transactional and dimensional data architecture. No application/schema/production changes.

## 2026-12-11 — Data warehouse scenario lab round 1
- User requested data warehouse scenarios (purchase, cancellation, price change) across Loxada. Added 100 synthetic scenarios: 20 each Merchandise, MangaLightNovel, Anime, Headquarters, enterprise integration. Each has required facts/dimensions/history and expected analytical result. Verified unique IDs and 12 illustrative arithmetic results, not live cube tests.
- Documented historical price and terms, lifecycle/money/recognition separation, role-playing dates, SCD versus correction, snapshots, fact grain, customer ranking, late ETL/duplicate events, and report revisions. Proposed cross-midnight engagement convention for architecture validation. No physical schema or BPO scope change, no production data/code changes. Next: use lab to design and validate operational/dimensional architecture.

## 2026-12-11 — Warehouse failure research and consolidation
- Researched 20 primary technical documentation/incident references: database isolation/locks, outbox, payment idempotency/webhooks, compensation, stale cache, retry overload, CDC, event time, Kimball grain/SCD/late dimensions and fact joins, authorization, GitHub 2018 and Cloudflare 2019 incident lessons.
- Added 60 adversarial synthetic cases, consolidated with 100 prior historical cases into 12 architecture controls, mapped all 160 unique IDs to applicable controls. Verified mapping count from source files. Cases are design acceptance specifications, not executed SQL/concurrency/fault/load tests.
- Created warehouse-scenarios/research.md, failure-scenarios.md, consolidation.md, traceability.md; updated index and planning references. BPO v1.0 remains unchanged; no selected vendors or infrastructure, no code/schema/production modifications. Next: operational and dimensional data architecture, then test implementation against controls.

## 2026-12-11 — Digital business processes and documentation classification
- User requested review of digital-native processes (accounts, registration etc.) and separation of material outside CBP/BPO. Created DBP.md (D01–D20), digital-processes/scenarios.md (DP01–DP32), documentation-map.md. Existing account and security coverage expanded/organized; no claim all processes newly discovered. Referenced NIST authentication lifecycle, OWASP authentication/recovery/session guidance and Philippine NPC data-subject/retention guidance. Proposed privileged staff MFA baseline, actual assurance/permissions/compliance require validation.
- CBP remains core purpose, DBP digital participation and service lifecycle, BPO optimizes both, BI and integrity separate, policies govern. Updated navigation, CBP, BPO and finalization links. No new roles or commercial policy changes; no live tests, code/schema/production writes. Next: operational and dimensional data architecture with DBP evidence and controls.

## 2026-12-11 — Functional and nonfunctional requirements consolidation
- User requested FR/NFR consolidation. Created requirements/README.md, FR-shared.md (28), FR-roles.md (42), FR-BI.md (24), NFR.md (24), targets.md (14 target areas), traceability.md (all 17 M, 20 D, 12 C, 14 roles, grouped original scenario linkage). 118 FR/NFR total; core BI retained, price/terms configurable and historical. Explicit acceptance criteria and applicable source references per row.
- No numeric workload/SLO or commercial values invented; proposed WCAG 2.2 AA and prior privileged MFA/cross-midnight convention require architecture validation. Group-level source mapping, not all 730 individually semantically re-audited or executable tests. No code, schema, DB or production changes. Next: domain modeling and source evidence contracts, then OLTP and dimensional architecture.

## 2026-12-11 — Domain modeling v1.0
- Created domain-model/README.md, boundaries.md, entities.md, lifecycles.md, invariants.md, evidence.md. Defined 12 logical ownership boundaries, 65 concept groups with cardinalities, 30 lifecycle families, 25 invariants and 14 role scopes, 20 source evidence families. Included conceptual relationship diagrams. Added derived discovery/action/procurement/replenishment mappings to close FR reference gaps.
- Clarified digital overlapping-purchase claim and remote HQ authority coordination as logical design candidates; eligible stock vs physical custody; independent state axes, historic accepted terms, source evidence and actual analytical grains. No commercial policy change. Next: normalized logical OLTP and dimensional star/bus architecture, source-to-fact mapping, detailed enforcement/permissions and test design. No code/database/deployment changes or live tests.
