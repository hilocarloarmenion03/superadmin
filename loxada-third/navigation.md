# LOXADA Third — Planning entry point
Last updated: 2026-12-11.

This folder is the persistent planning reference for the entire Loxada enterprise, not just Headquarters. Read in order:
1. [CBP.md](CBP.md) — consolidated reviewed business baseline, all 14 account types, enterprise cycles, boundaries, integrity and conceptual information.
2. [BPO.md](BPO.md) — optimization inventory, role-specific requirements, automation, UI principles, stress scenarios and acceptance direction.
3. [BPO consolidation v0.3](consolidation/README.md) — current optimized mechanisms, role workflows, first-class warehouse/OLAP/analytics requirements and all 538 scenario assignments.
4. [Comprehensive BPO Puksaan v0.4](puksaan/README.md) — current review refinements, role/mechanism/BI verdicts and targeted acceptance gates.
5. [decisions.md](decisions.md) — established direction, proposed decisions, open commercial policies.
6. [Scenario lab](scenarios/README.md) — 538 scenario-driven BPO cases, role-specific optimizations and acceptance criteria.
7. [diary.md](diary.md) — checkpoint and continuation instructions.

## Continuation protocol
Read these files before resuming planning. Do not rely on chat context alone. Keep documents synchronized whenever decisions change; distinguish established requirements from proposed design and open policies. If BPO exposes a missing CBP responsibility, explicitly revise CBP and record why. Do not blindly copy existing code/schema/data. First-pass CBP, broad BPO review, 538 scenario simulations and BPO consolidation v0.3 are documented. Data Warehousing/BI is a first-class academic focus. Comprehensive BPO Puksaan v0.4 completed at logical planning level; 538 primary references structurally verified and 24 targeted composite gates specified. Next: resolve policy dependencies, validate remaining semantic/secondary scenario coverage, finalize BPO; use targeted discovery only for actual gaps. Then design logical and physical data architecture, backend/frontend/infrastructure, audit existing implementation for reuse, implement and verify. Keep existing production untouched during planning.

This is a clean Next.js/Tailwind/Supabase Auth starter code branch. Its starter does not establish business roles, RLS or business tables. A hosted database must be separately isolated and verified before any application migration. Never connect Third to production for writes; never commit credentials. No cloud database reset or migration implied by branching GitHub.
