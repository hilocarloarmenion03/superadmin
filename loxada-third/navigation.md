# LOXADA Third — Planning entry point
Last updated: 2026-12-11.

This folder is the persistent planning reference for the entire Loxada enterprise, not just Headquarters. Read in order:
1. [CBP.md](CBP.md) — consolidated reviewed business baseline, all 14 account types, enterprise cycles, boundaries, integrity and conceptual information.
2. [BPO.md](BPO.md) — optimization inventory, role-specific requirements, automation, UI principles, stress scenarios and acceptance direction.
3. [decisions.md](decisions.md) — established direction, proposed decisions, open commercial policies.
4. [Scenario lab](scenarios/README.md) — 346 scenario-driven BPO cases, role-specific optimizations and acceptance criteria.
5. [diary.md](diary.md) — checkpoint and continuation instructions.

## Continuation protocol
Read these files before resuming planning. Do not rely on chat context alone. Keep documents synchronized whenever decisions change; distinguish established requirements from proposed design and open policies. If BPO exposes a missing CBP responsibility, explicitly revise CBP and record why. Do not blindly copy existing code/schema/data. First-pass CBP, broad BPO review and 346 scenario simulations are documented; exploration remains active by user direction. Consolidate only later, then resolve policy dependencies. Then design logical and physical data architecture, backend/frontend/infrastructure, audit existing implementation for reuse, implement and verify. Keep existing production untouched during planning.

This is a clean Next.js/Tailwind/Supabase Auth starter code branch. Its starter does not establish business roles, RLS or business tables. A hosted database must be separately isolated and verified before any application migration. Never connect Third to production for writes; never commit credentials. No cloud database reset or migration implied by branching GitHub.
