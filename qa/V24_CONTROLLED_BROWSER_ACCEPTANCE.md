# Vendentory V24 — Controlled signed-in browser acceptance (HOLD)

**Status:** PLANNED / NOT EXECUTED. **Production deployment: NOT AUTHORIZED.**
Last baseline verified 2026-11-30.

## Authorities and immutable baseline
- Production: Supabase `wqkwdwtmucgfzznvloyg`, PostgreSQL 17, live GitHub Pages [main/app.html](https://github.com/LRodBaker/Vendentory/blob/main/app.html), blob `7c5e4c9a84d3b6849fe1c2a67a231b053c2babc8`.
- Current review candidate: `v24-r01-individual-product-locked-review-20261130/app.html`, blob `8f996040982f5e6671719506a0b553e94b8e1278`, SHA-256 `b473a5bd27941c9f4647f1de07602e8ed1a26b866f0dda6a66407f91c64581e7`. Both frontend switches `V23_ATOMIC_PURCHASE_RELEASE_ENABLED=false` and `V24_ATOMIC_PRODUCT_RELEASE_ENABLED=false`.
- V24 backend installed: `public.read_product_edit_snapshot(uuid)` MD5 `49547c2f6e07f2831bb67a6b2eb72e3c`; `public.save_product_atomic(uuid,uuid,jsonb,jsonb)` MD5 `d7b3d34eb32b2287b056c767404aaaaf`. Previous SQL acceptance, role gates and 27/27 fingerprints passed.
- Baseline production counts: 477 products, 162 purchases, 666 purchase lines, 2,748 inventory transactions, 0 V24 journal rows.
- Scope: **individual products only**; new product last_cost initial value and initial average_cost zero; existing cost fields immutable through this RPC. Bulk/variety and purchase receiving/refunds/count/WAC posting remain blocked.

## Gate A — Signed-in read-only HTTP preflight (PRODUCTION, NO WRITES)
Use a controlled authenticated cloud browser only. The operator signs in personally; do NOT request passwords, session cookies, JWTs, service keys, or screenshots containing them. From the real user session check V20 admin and employee role gating, and POST /rest/v1/rpc/read_product_edit_snapshot with a **known valid individual product ID**; assert HTTP response 200 has product and child arrays. Read-only tests should not modify business records. Reject anonymous and unauthorized requests without exposing identifiers. Recheck product and inventory counts and hashes after Gate A.

## Gate B — Safe negative RPC calls (PRODUCTION, NO BUSINESS WRITES)
From a genuine authenticated session, submit only known INVALID payloads (e.g. null/missing request ID) to `save_product_atomic` and verify a 4xx validation/authorization response, no product or child writes, no journal additions. Do not issue successful Create/Edit calls against production merely to test the UI. Verify product/inventory fingerprints and V20 grants.

## Gate C — Positive UI Create/Edit round trip (ISOLATED TEST ENVIRONMENT REQUIRED)
The previously used TEST project `nnatfnzvayiiupeaasij` is **not currently present among connected Supabase projects** (only production, VendSync and IdentOps appear). Do not route synthetic tests to VendSync or IdentOps, or assume the TEST URL is available. Need explicit connected/isolated TEST backend, permitted schema/functions and disposable synthetic admin/employee accounts; obtain authorization before any TEST migration. Host exact staged UI on an isolated trusted preview origin—**never a third-party HTML-preview proxy that could receive tokens**—with backend project URL pointing only to TEST; keep `main` unchanged.
Enable ONLY the V24 switch in a distinct test-only build; prove create, persisted reload, edit, aliases/alt barcode/SKU add/remove, idempotent replay, duplicate barcode, stale edit, employee denial, WAC/last cost preservation and zero inventory posts. Repeat with V23 Draft/Ordered only after scoped approval; receiving remains disabled. Verify records cleared or restore isolated TEST snapshot after testing. No production dummy records.

## Gate D — Production promotion (SEPARATE FOUNDER APPROVAL)
Only after A–C PASS, stage exact SHA, backups/rollback snapshot, access control and browser results, compatibility audit, then request exact Founder approval for `main` deployment and feature activation. Preserve old `main` SHA, GitHub Release/rollback instructions, timestamp, release manifest, all previous approved assets. Inspect live Pages response and run non-destructive smoke tests after deploy. No implied permission from this runbook.

**Blocking conditions:** Missing authenticated cloud browser, missing isolated Vendentory TEST backend, real HTTP positive testing not yet done, V24 frontend locked. **This file is a QA plan, not evidence that browser tests passed.**
