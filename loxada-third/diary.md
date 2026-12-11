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
