# FlipForge — Project State
*Update this file at the end of every session. Upload alongside CLAUDE.md at the start of every session.*

---

## Current checkpoint — November 30, 2026

**Items only; readiness 80%; Houses parked.** The November 30 R2 master Part I and the owner's continuation clarifications supersede older checkpoints. No new feature or cosmetic PRs until #116, #117 and #118 are merged or deliberately closed.

- Remote refs verified before edits: frontend main `a00050f652729910f22c2bf1c4c291b82bac8b41`; backend main `0469e96fc40f67071d143695f5d767622ca3bb80`. No production merge or deployment performed.
- Preserve Claude's supplied exact-head approvals: #116 `ccab621be6310b4647c9b30bbb6d060c1daf4f5b` and #117 `51c3f3468fa9d931a52251ce782a63fe8225dcde`. Both remain unchanged. #117 awaits the owner's explicit pre-iPhone release decision or completed baseline; #116 still requires the physical-iPhone baseline.
- #118 remains a draft targeting `codex/tracking-completion`, not main. Codex owns its browser, 44px target and phone-layout verification. The new regression in CI #143 measured all five comparison disclosures at 19.1875px high at 390px, below 44px. A scoped CSS rule raises their minimum height to 44px. Tracking already had that rule. Tests exercise disclosure pointer/keyboard behavior at 390/1440 and capture comparison-to-tracking guidance. Time checks explicitly enter 2 hours at $20, expecting $75 cash profit and $35 after time in this synthetic fixture.
- CI also runs on pushes to the existing #118 branch, allowing verification without releasing or changing approved #117. The PR body records final exact-head results; do not treat a pending run as a pass or Codex checks as Claude approval.
- Release sequence: authorized #117, verify deployment; retain #118 only after verification, retarget to main, green CI and exact-head Claude approval; then integrate #116 with fresh CI/review and the physical-iPhone baseline. A changed release head needs fresh approval. Never merge #118 into #117's approved branch to bypass review.
- Key renewal remains unconfirmed and does not block free frontend verification. No paid run is authorized without **“Approve one run: Herman Miller chair.”** No provider or production-account calls are part of these synthetic checks.

### Corrected owner physical-iPhone baseline (free; still open)

Reuse **TEST — iPhone smoke — not a real flip** on the owner's signed-in iPhone. Record iOS/browser and date. Before saving an unchanged estimate, note its current saved-estimate count **N**; afterward confirm one TEST project card and **N + 1** saved estimates. Do not assume the starting count is one or create another TEST project.

Track Bought with purchase $20 and explicitly confirmed expenses; then Sold with sale $100, every expense explicitly $0, and **hours 2 / hourly value $20**. Save and confirm $80 cash profit and $40 profit after time, then refresh/reopen and confirm persistence. The zero-expense helper does not populate time or save automatically. Preserve the intended estimate link.

In the free guide, mark a check and use **Add notes to description**, confirming existing description remains. Separately exercise **Copy price evidence** on an existing photo result and record native copy or selectable fallback; if unavailable, leave that step open. These writes and physical-device evidence belong to the owner, not the CI fixture. Record pass/fail and the first failure.

## Previous refinement checkpoint — November 18, 2026

- Follow-up branch `codex/profit-status-clarity` stacks on approved #117 at `51c3f34`; neither #117 nor #116 is merged. Their approved heads are unchanged.
- Reduce repeated missing-field lists: headline results stay brief; per-figure reasons remain available under “What’s missing?”; tracking keeps the actionable missing-amount list. Use “Not complete” consistently for unavailable calculated figures. No arithmetic, saved data or request behavior changes.
- Owner direction remains refinement of existing flows. No merge-condition waiver or paid-run authorization inferred. Exact-head review and CI required before release; #116 still requires the physical-iPhone baseline. Key renewal unconfirmed; readiness 80%; Houses parked.
- Validation and final exact head are recorded in the follow-up PR.

## Previous checkpoint — November 8, 2026

**Items only. Improve the existing workflow before adding more features. Houses stays parked; readiness remains 80%.** Current master is `FlipForge_Master_Handoff_2026-11-08_R2.md`; its Part I supersedes the historical notes below.

Verified release anchors before this refinement: frontend main `a00050f652729910f22c2bf1c4c291b82bac8b41`; backend main `0469e96fc40f67071d143695f5d767622ca3bb80`. Both were already deployed; this work does not redeploy them.

- Inspection editor [PR #116](https://github.com/Gurmindersingh27/flipforge-frontend/pull/116) remains unchanged at `ccab621be6310b4647c9b30bbb6d060c1daf4f5b`. Claude's exact-head code approval was supplied by the owner; Codex independently confirmed [CI #141](https://github.com/Gurmindersingh27/flipforge-frontend/actions/runs/42525945025) green. It is not merged. The owner's signed-in physical-iPhone baseline remains open.
- Owner screenshots show a saved synthetic manual estimate, one My Flips test card and tracking comparison on **Windows desktop**. They do not establish iPhone completion, refresh persistence, guide append or native clipboard success. The last screenshot has blank actual expenses/time and correctly withholds profit. No app failure or completed baseline is inferred.
- Active branch: `codex/tracking-completion`, independently based on released main. Scope: make incomplete-profit recovery obvious, show missing amounts before saving, open/focus missing or invalid hidden fields, and explicitly confirm only blank expenses as $0. Existing amounts, unknown time/dates, saved estimates, calculators and exact-retry behavior remain intact. Nothing is automatically saved.
- Validation: 197 local unit tests, production build and changed-file lint passed. Focused browser cases cover the owner's missing-cost case, explicit zero confirmation, validation focus, exact retry after lost confirmation, reload persistence, optional dates, phone/desktop layout and zero assessment/provider calls. Final browser evidence and exact review head belong to this branch's PR/CI; no browser pass is claimed here before it runs. Local Chromium is blocked by the workspace socket restriction noted in #116.
- The existing free-guide test's new-document wait is carried unchanged from approved #116 to avoid inspecting the old DOM during reload; application behavior and its assertions are unchanged. Browser CI pins the released backend `0469e96`.
- Keep #116's three minor inspection follow-ups separate: blank-text display, leave-warning wording after a confirmed save with failed reload, and an untouched first inspection save. They are not included in this tracking refinement.
- Merge still requires the applicable exact-head Claude review, green required CI and owner baseline. Do not claim the user waived the phone gate by asking to keep building. Key expiry is Friday, November 13, 2026; renewal is unconfirmed. No paid chair run without “Approve one run: Herman Miller chair”; comparable eligibility is unchanged.

## Historical status — October 2 and earlier

These older goals and release references do not override the current checkpoint above.

### Last Updated
2026-10-02

Latest status: frontend main is `51748bda48bef0cb04e3543abf76f9040f76139a` (#77), merged after Claude approved `019ddd4eba96d10ed9a6d7333c8195272ef78998` and exact-head CI `37048318364` passed (74 unit tests, 34 browser checks, build). Merge parents are `e37655a3b249a096748fe404f23a4a8459d3dd53` and the approved head; both trees are `1cea54b4515461f5cdfbd3e71e39e4947e3ccaea`. Codex production verification passed 15/15 from the merge, started 2026-10-02 18:56:23 UTC, including byte-identical JS/CSS. Backend remains `e4a4b2016f6187af6ffc8c3f363bf4a4dc429462`. Detail draft guard PR #78 is on `codex/detail-draft-guard`, unmerged. Its new purchase_price:null click test exposed an existing analyzer crash; the approved four-file amendment normalizes null/undefined data points in fixDp. Code head `44b7cc05aca321362c76a49483c252c3a69b396b` passed CI `37058907425`: 74 unit tests, 34 browser checks and build. Renders inspected at 390/1440; minimal drafts now analyze with blank rent. Final documentation-inclusive head and CI are tracked on PR #78. Final exact-head review is required before merge. Owner spending controls, signed-in phone QA and Vargas invitation remain unconfirmed.

---

## 1. Current Phase & Progress

**Product direction:** Bold Premium Investor one-page analyzer.

**Short pitch:** FlipForge helps real estate investors decide if a property is worth flipping before they waste time, money, or emotion on it. Upload photos, estimate rehab, stress-test the deal, and know your max safe offer before chasing the property. Core promise: "Upload the house. Know the rehab. Know the offer."

**Visual workflow (one-page analyzer):**
Property → Photos/Rehab Intelligence → Deal Assumptions → Analyze → Investor Memo.

**Current core loop:**
1. Enter property or deal info.
2. Upload property photos.
3. Photo Rehab Analyzer estimates visible condition and rehab range.
4. User applies mid rehab estimate into the deal.
5. Existing underwriting engine calculates max safe offer, risk, verdict, and investor outputs.
6. User decides whether to offer, negotiate, verify, or walk away.

**Current product state:**
- Snapshot Integrity v1 is implemented and validated on `codex/analysis-snapshot-integrity-v1`. Every successful result now carries a detached, immutable copy of the exact submitted deal and assumptions; memo/PDF/script/save consumers no longer read mutable form or stale draft state. PR, merge, deployment, and signed-in production QA are pending.
- Underwriting Controls v1 is merged in frontend PR #59 (merge commit `7278934`) and deployed. This frontend-only integrity build makes all existing transaction-cost, financing, holding, LTC, and required-margin inputs editable and ensures the same assumptions drive both manual and draft/address analysis. The public production bundle contains the controls and Assumptions Used block; signed-in visual QA remains pending.
- Bold Premium Investor one-page analyzer shipped through v1.1 (frontend PRs #49, #50, #51, #52 — all merged).
- Demo Readiness / Lender Credibility Polish v1A COMPLETE (frontend PR #54, merged 2026-07-16, commit 18622b9) — breakpoint prominence + surgical lender-memo copy polish. Production deployment completed; production smoke test passed 2026-07-16 (see Production QA entry below).
- Lender demo integrity fixes COMPLETE (frontend PRs #56 + #57, merged 2026-07-31) — production-tested against the locked demo set (see Production QA entry below). Both are surgical frontend-only fixes: no backend, engine, schema, AnalyzeRequest, API-contract, type, dependency, scoring, confidence, risk-logic, or five-zone-hierarchy changes.
  - **LTC display integrity (PR #56, source 8e5e710, merge 6f0b01c):** the Investor Memo previously displayed 80% LTC while underwriting used 90%. The misleading manual LTC input (which did not affect underwriting) was removed. Draft/finalize flow now displays the actual LTC submitted to underwriting; manual flow displays the actual 90% underwriting default (single `DEFAULT_LTC_PCT` constant mirroring the backend default). LTC explanatory copy was updated so it is accurate in both flows.
  - **Non-positive rent normalization (PR #57, source 7c643d7, merge fc0aab5):** blank, zero, and negative rent now normalize to omitted/null across the manual `/api/analyze` flow, manual memo/PDF metadata, and the draft/finalize flow (via a shallow copy; existing draft state is not mutated). Positive rent values are unchanged. Zero rent no longer produces a false `Weak rent-to-cost for BRRRR` flag, false "Rent provided" wording, or a misleading BRRRR CONDITIONAL / "What Could Still Go Wrong" result on an otherwise clean BUY.
- QA status: local v1.1 visual smoke test passed against merged main. Production smoke test passed 2026-07-12 (see Production QA entry below).
- Investor Memo Results Layout v1 merged (frontend PR #49) — five-zone lender-grade memo: Decision Header → Offer Safety → Downside & Stress → Investor Action Plan → Supporting Detail.
- Product Experience Reset v1 merged (frontend PR #50) — premium hero, Investor Memo Preview panel, visual-only workflow rail, core product cards, grouped assumptions, "Generate Investor Memo" CTA.
- Product Experience Reset v1.1 merged (frontend PR #51) — analyzer body and results aligned to Bold Premium Investor (black/gold) direction.
- WorkflowRail label overlap fix merged (frontend PR #52).
- Investor Action Plan v1 merged (frontend PR #47); negotiate-first verdict modifier merged (frontend PR #48).
- Photo Rehab Analyzer v1 is built, deployed, and QA-verified in production (backend PR #13, frontend PR #42).
- Live browser QA complete — core loop validated end-to-end in production.
- Live Anthropic vision call confirmed working in production (provider_status: live_success).
- Repair Budget Builder available in all flows.
- Offer Gap callout, verdict rationale, and stress tests render in all flows.
- Verdict and narrative agree (hard-fail fix from backend PR #11).
- Deal Killer Summary v1 merged (frontend PR #45) — visual QA complete (2026-06-08).
- ShieldHeader has been unmounted since PR #49; removal is not scoped.

### Done
- [x] Backend Day 1 complete — DraftDeal, DataPoint/Confidence models built
- [x] `/api/draft-from-url` working
- [x] `/api/finalize-and-analyze` working (stress tests, breakpoints, rehab_reality, narratives)
- [x] NarrativeGenerator fixed — accepts base metrics
- [x] Frontend MVP exists — App.tsx, AnalysisResult.tsx, api.ts, types.ts all in place
- [x] CLAUDE.md added to both repos
- [x] PROJECT_STATE.md added to both repos
- [x] Backend audited — requirements.txt clean, all routes present, start command correct
- [x] Render backend deployed successfully
- [x] Live backend URL confirmed: https://flipforge-backend.onrender.com
- [x] GET /api/health confirmed live and returning {"status":"ok"}
- [x] Frontend deployed on Vercel: https://flipforge-frontend.vercel.app
- [x] VITE_API_BASE_URL set to live Render URL on Vercel
- [x] POST /api/analyze confirmed working in prod
- [x] POST /api/export/lender-report confirmed returning application/pdf in prod
- [x] Full frontend → backend → PDF pipeline validated end-to-end
- [x] Draft Deal editor: assumption fields exposed as editable inputs
- [x] Draft Deal editor: extraction notes displayed in panel
- [x] View Saved Deal — /deal/:id (read-only)
- [x] Resume UX polish (conditional header, specific 422 messaging, assumption input highlighting)
- [x] Results page clarity (max_safe_offer, confidence_score, risk flags, Integrity Gate)
- [x] Saved Deals page clarity (max_safe_offer column, verdict badges, Resume action)
- [x] Deal page clarity (max_safe_offer in header, duplicate buttons removed, allowed_outputs fixed)
- [x] Legacy Manual Analyze hidden by default behind subtle toggle link
- [x] RentCast address lookup cache — ProviderStatus type + cache metadata fields added to types.ts (PR #38)
- [x] Repair Budget Builder — src/components/RepairBudgetBuilder.tsx (PR #39, frontend-only)
  - 9 repair categories with None/Light/Medium/Heavy levels
  - Bathroom count stepper, sqft-based flooring
  - Low/Mid/High estimates + contingency selector
  - "Use Mid as Rehab Budget" writes into rehab_budget field
  - Available in Draft Deal / Resume Deal flows (PR #39)
  - Available in Legacy Manual Analyze flow (PR #41)
- [x] Result screen deal-memo polish — src/AnalysisResult.tsx (PR #40, frontend-only)
  - Offer Gap callout (Overpay Risk / Offer Gap / Offer Cushion)
  - "Why this verdict" now driven by backend result.notes
  - Stress-test downgrade context added
- [x] RepairBudgetBuilder wired into Legacy Manual Analyze — frontend PR #41 (commit 3a2b600)
- [x] Verdict hard-fail fix — backend PR #11 (merge commit 14d4dd4)
  - overall_verdict now hard-fails to PASS when net_profit <= 0 AND purchase_price > max_safe_offer
- [x] Offer Gap QA complete — all three callout states verified in production (red/amber/green)
- [x] Photo Rehab Analyzer v1 — backend PR #13 (merge commit f39b1db)
  - New endpoint: POST /api/photo-rehab-analysis (multipart/form-data)
  - Anthropic vision AI identifies condition/severity per room
  - Backend rehab pricing table (rehab_pricing.py) controls all dollar estimates
  - AI never invents dollar amounts — only classifies
  - New models: PhotoRehabAnalysisResponse, RoomFinding, RehabItem, PhotoRehabRiskFlag, PhotoRehabTotals
  - Photos processed in memory only — never stored
  - Validation: 1-8 photos, max 3MB each, JPEG/PNG/WEBP only
  - Totals semantics: subtotal_low/mid/high = before contingency; low/mid/high = after contingency
  - Dev stub available only when PHOTO_REHAB_DEV_STUB=true (NOT set in production)
  - Prod env vars: ANTHROPIC_API_KEY (set, hidden), ANTHROPIC_MODEL=claude-sonnet-4-5
  - analysis_engine.py untouched. AnalyzeRequest unchanged. AnalyzeResponse unchanged.
- [x] Photo Rehab Analyzer v1 — frontend PR #42 (commit 370f5f2)
  - New component: src/components/PhotoRehabAnalyzer.tsx
  - New types: PhotoRehabCondition, PhotoRehabProviderStatus, RoomFinding, RehabItem, PhotoRehabRiskFlag, PhotoRehabTotals, PhotoRehabAnalysisResponse
  - New API function: analyzePhotosForRehab() — multipart/form-data, 120s timeout
  - Client validation: max 8 photos, 3MB each, JPEG/PNG/WEBP only
  - Wired into Draft Deal / Resume flow: onApply → setDraftDpNumber("rehab_budget", v)
  - Wired into Legacy Manual Analyze flow: onApply → setRehabBudget(mid)
  - Placed after RepairBudgetBuilder in both flows
  - formData.append("photos", photo) — field name exactly "photos" (not "photos[]")
  - "Use Mid as Rehab Budget" applies result.totals.mid (post-contingency, not subtotal_mid)
  - provider_status handled: live_success (normal), dev_stub (amber warning), ai_not_configured (red warning), ai_error (red warning)
  - npm run build passes cleanly. No new dependencies.
- [x] Photo Rehab Analyzer live browser QA — COMPLETE (2026-06-04)
- [x] Deal Killer Summary v1 — frontend PR #45 (merged, commits c213c1b + b96c13f)
  - New component: src/components/DealKillerSummary.tsx
  - Renders in src/AnalysisResult.tsx between Offer Gap callout and Verdict card
  - Up to 3 plain-English bullets — priority: overpay, negative profit, thin margin, stress test downgrade, risk flags, low confidence, photo rehab uncertainty
  - Title by verdict: PASS → "What Kills This Deal" / CONDITIONAL → "What Makes This Risky" / BUY → "What Could Still Go Wrong"
  - Returns null on clean BUY with no qualifying issues
  - Uses existing AnalyzeResponse fields only: overall_verdict, max_safe_offer, net_profit, profit_pct, confidence_score, risk_flags, typed_flags, stress_tests, purchase_price via existing meta
  - No backend changes. No schema changes. No App.tsx changes. No analysis_engine.py changes. No RentCast or Anthropic calls.
  - Photo rehab mid threading deferred: PhotoRehabAnalysisResponse state lives inside PhotoRehabAnalyzer.tsx and is not lifted to App.tsx — Priority 7 bullet will not fire until state lift is approved
  - Build passed cleanly (110 modules).
  - Visual QA: COMPLETE (2026-06-08) — see session entry below
  - Manual Analyze Legacy flow: 1 photo uploaded, live_success, estimate displayed, mid applied, Analyze Deal ran successfully
  - Draft/Resume flow: URL draft opened, photo uploaded, live_success, mid applied into draft rehab_budget, Finalize & Analyze ran successfully
  - Invalid upload: PDF blocked at file-picker, 12 photos triggered frontend validation ("Maximum 8 photos. You selected 12.")
  - Oversized file not tested (no >3MB test file available — not a blocker)
  - Core loop validated: upload photo → estimate rehab → apply mid → run underwriting
- [x] Investor Action Plan v1 — frontend PR #47 (merged 2026-06-08, commit 0338fcd)
  - New component: src/components/InvestorActionPlan.tsx — 3-5 prioritized next-action bullets after DealKillerSummary, before Verdict card
  - Bullet priority: overpay delta, verdict action (PASS/CONDITIONAL/BUY), low confidence (<60), major systems access, do-not-waive-inspection
  - Frontend-only: no types.ts, api.ts, App.tsx, backend, or engine changes
- [x] Negotiate-first verdict modifier — frontend PR #48 (merged, commit d60ac18)
  - Adds NEGOTIATE FIRST verdict treatment when purchase price exceeds Max Safe Offer
  - PR #49 later reuses the same trigger, unchanged logic, as a compact status chip
- [x] Investor Memo Results Layout v1 — frontend PR #49 (merged 2026-07-09, commit 5509ee9)
  - Results screen reorganized from dashboard into five-zone lender-grade underwriting memo:
    Decision Header → Offer Safety → Downside & Stress → Investor Action Plan → Supporting Detail
  - Uses existing AnalyzeResponse + meta data only — no backend, schema, api.ts, or types.ts changes
  - Copy Offer / Copy Summary actions ported from ShieldHeader (byte-identical summary format)
  - Offer Gap dollar math consolidated into Offer Safety as its single home; NEGOTIATE FIRST becomes a status chip
  - ShieldHeader unmounted from App.tsx (its verdict/strategy/confidence/metrics duplicated the new Decision Header); ShieldHeader.tsx itself untouched — unmounted since PR #49, removal is not scoped
  - Files: src/AnalysisResult.tsx, src/App.tsx, src/components/DealKillerSummary.tsx, src/components/InvestorActionPlan.tsx
- [x] Product Experience Reset v1 — frontend PR #50 (merged 2026-07-09, commit bf36b5e)
  - Bold Premium Investor (black/gold) one-page analyzer direction
  - Premium hero with product promise (hidden once a real result exists)
  - Static Investor Memo Preview panel, clearly labeled as a sample (src/components/InvestorMemoPreview.tsx)
  - Visual-only workflow rail: Property → Photos/Rehab → Deal Assumptions → Analyze → Investor Memo (src/components/WorkflowRail.tsx — presentational only, no stepper state, no gating)
  - Photo Rehab Analyzer + Repair Budget Builder promoted into large core product cards (internals untouched — wrapped only)
  - Deal assumption inputs grouped: Deal Numbers / Financing & Holding / Investor Criteria
  - Analyze CTA renamed to "Generate Investor Memo" (handlers unchanged); "Legacy" wording removed — now "Manual Entry"
  - Nav simplified to Analyze + Saved Deals; PR #49 memo hierarchy preserved (AnalysisResult.tsx untouched)
- [x] Product Experience Reset v1.1 — frontend PR #51 (merged 2026-07-10, commit 7f0101a)
  - Manual analyzer body upgraded to step-labeled premium underwriting workspace
  - Photo Rehab Analyzer + Repair Budget Builder as elevated core cards under "Step 2 — Photos / Rehab Intelligence" (onApply wiring untouched)
  - "Step 5 — Investor Memo" wrapper around results in both flows
  - AnalysisResult.tsx styling aligned (className/static-text changes only); five-zone memo hierarchy preserved exactly
  - Files: src/App.tsx, src/AnalysisResult.tsx, src/components/WorkflowRail.tsx
- [x] WorkflowRail label overlap fix — frontend PR #52 (merged 2026-07-12, commit 75eef17)
  - Removed whitespace-nowrap from the step label span so long labels wrap inside their own slot (1 insertion, 1 deletion, one file)
  - Fixes desktop-width label overlap/truncation introduced with the v1.1 rail labels
- [x] Local v1.1 visual smoke test passed against merged main
- [x] Production smoke test passed 2026-07-12 (see Production QA — Bold Premium Investor v1.1 below)
- [x] Demo Readiness / Lender Credibility Polish v1A — frontend PR #54 (merged 2026-07-16, commit 18622b9)
  - Breakpoint callout at the top of the DOWNSIDE & STRESS zone:
    - Fragile state: red treatment, shows first breaking scenario, engine-provided break_reason in lender-readable language, exact net profit at the breaking scenario
    - Non-fragile state: emerald treatment, states the deal survives the full stress set
  - breakpoints.break_reason now surfaced in the frontend — already produced by the underwriting engine but previously discarded by the UI; no new engine calculation introduced
    - Wording: NEGATIVE_PROFIT → "profit goes negative", BELOW_MARGIN → "profit falls below your required margin", VERDICT_FAIL → "the deal no longer qualifies under this strategy"
  - Stress-test chips now include net-profit magnitude — compact rounded nearest-$1,000 shorthand (e.g. -$18K, minus sign preserved, exact under $1,000); exact figures remain in the primary Breakpoint callout
  - Removable Decision-zone echo chip on fragile deals: BREAKS AT {scenario} (isolated JSX block, deletable alone)
  - Surgical lender-memo copy polish: Why-this-verdict breakpoint bullet, Integrity Gate suppressed caption, Deal Killer Summary stress bullet; Copy Offer / Copy Summary strings byte-identical
  - Five-zone Investor Memo hierarchy unchanged: DECISION → OFFER SAFETY → DOWNSIDE & STRESS → Investor Action Plan → SUPPORTING DETAIL
  - Files changed: src/AnalysisResult.tsx, src/components/DealKillerSummary.tsx (one copy string). InvestorActionPlan.tsx, App.tsx, WorkflowRail.tsx, api.ts, types.ts untouched.
  - Explicitly not included: monthly holding-cost burn, contingency/reserve-discipline display, confidence-score recalibration, backend changes, schema changes, PDF work
  - Validation: build passed; lint reports the same 12 pre-existing errors from main, zero new; component-level visual QA passed for 4 states (fragile PASS, fragile BUY, clean non-fragile BUY, missing-purchase-price flow) at ~1440px and ~390px using real analyze_deal() engine output rendered through the actual AnalysisResult component and Vite/Tailwind pipeline in a temporary harness (harness deleted after QA)
  - Production smoke test passed 2026-07-16: bad PASS deal + clean BUY deal (see Production QA entry below)

### Not Done / Blocked
- [x] Tighten CORS from * to https://flipforge-frontend.vercel.app
  - Code in app/main.py allows the Vercel domain + localhost dev origins; CLAUDE.md updated to match the code (2026-07-12)
- [x] Add minimal frontend GitHub Actions CI — Snapshot Integrity v1 adds `npm test` + `npm run build` on pull requests to `main`
- [ ] Add minimal backend GitHub Actions CI — import/startup check for FastAPI app
- [ ] Do NOT start AIM / cars / furniture / non-real-estate expansion

### Next Session Goal
**Snapshot Integrity v1 release and production QA, then real-deal usage**

Underwriting Controls v1 is merged and deployed. The PM approved Snapshot Integrity v1 as the final code gate for this validation cycle so every memo, PDF, negotiation script, and saved deal remains tied to the exact inputs that produced its result.

**Current release state:**
- Branch: `codex/analysis-snapshot-integrity-v1`
- Changed product files: `src/App.tsx`, `src/AnalysisResult.tsx`, new `src/lib/analysisSnapshot.ts`
- Tests/CI: new `tests/analysisSnapshot.test.ts`, new `.github/workflows/frontend-ci.yml`, `package.json` test script
- Documentation: `PROJECT_STATE.md`
- No backend, engine, schema, API-contract, shared-type, dependency, PDF-service, RentCast, or Anthropic changes
- 22 snapshot tests and the frontend production build pass
- Locked demo API results remain: obvious PASS → PASS; corrected offer → BUY; clean deal → BUY
- Manual and draft sensitivity confirmed: changing hold/rate changes project cost, profit, Max Safe Offer, confidence, and (for the Addison case) verdict
- Repo-wide lint reports 10 pre-existing errors; this scope introduces zero and removes two old `any` findings with the typed snapshot metadata
- PM approved implementation, commit, push, PR, merge, deployment, and verification
- Local browser execution is blocked by the workspace Chromium security policy; signed-in production visual QA remains required

**Next actions:**
1. Commit, push, open, verify, and merge the approved frontend PR.
2. Verify the Vercel deployment, then perform signed-in production QA for manual and draft/address flows, including post-analysis edits, PDF metadata, and saved-deal reopen behavior.
3. Then stop coding and return to commercial validation: screen nine more public listings, obtain five outside deal submissions, and let repeated real-user questions determine any future feature.

Union Point is not a validation gate. Its construction scope and actual costs are unresolved; use it later as a rehab-calibration data point once real pricing and execution exist.

---

## 2. Repos

| Repo | GitHub | Deployed |
|------|--------|----------|
| Frontend | Gurmindersingh27/flipforge-frontend | https://flipforge-frontend.vercel.app |
| Backend | Gurmindersingh27/flipforge-backend | https://flipforge-backend.onrender.com |

No active dev branch. Work on named feature branches; never push to main directly.

---

## 3. What This App Does

FlipForge is a risk-first real estate deal underwriting tool for serious investors.

**The core loop:** Upload the house → know the rehab → know the offer.

The investor enters (or pastes a listing URL for) a property, optionally uploads photos for AI rehab estimation, and gets:
- Photo Rehab Analyzer — upload property photos, AI estimates visible rehab scope and cost range
- Net profit, ROI, profit margin
- Flip / BRRRR / Wholesale scores and verdicts (BUY / CONDITIONAL / PASS)
- Max Safe Offer (MAO)
- Offer Gap callout comparing offer vs MAO (Overpay Risk / Offer Gap / Offer Cushion) — renders in all flows
- Repair Budget Builder — manual line-item rehab estimator, available in all flows
- Rehab Reality classification (LIGHT / MEDIUM / HEAVY / EXTREME)
- Stress test scenarios (ARV -5%, ARV -10%, Rehab +15%, Hold +2mo)
- Risk flags with severity levels
- Breakpoints (first stress scenario that kills the deal)
- Confidence score (0-100)
- "Why this verdict" rationale (backend notes + stress context)
- Lender report PDF export

---

## 4. Backend (Python / FastAPI)

**Stack:** FastAPI 0.115 / Uvicorn / Pydantic v2 / httpx / BeautifulSoup4 / ReportLab / anthropic / python-multipart
**Entry point:** `app/main.py` (NOT root `main.py` — that is an older v1 setup)
**Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
**Deploy:** Render.com (`render.yaml` present in repo)
**Live URL:** https://flipforge-backend.onrender.com

### Dependencies (requirements.txt)
```
fastapi==0.115.0
uvicorn==0.32.0
pydantic==2.10.0
httpx==0.28.0
beautifulsoup4==4.12.3
reportlab==4.2.5
python-multipart>=0.0.9
anthropic>=0.40.0
```

### File Structure
```
app/
  main.py                      ← FastAPI app + ALL active routes (use this)
  models.py                    ← ALL Pydantic models (canonical — sync with types.ts)
  analysis_engine.py           ← Core deal math (ACTIVE engine — do not rewrite)
  core/
    analysis_engine.py         ← Duplicate/older — verify which is imported before editing
    config.py                  ← Dead code — not imported by app/main.py, do not activate
    scoring.py
  services/
    url_service.py             ← Scrapes listing URLs → DraftDeal
    pdf_service.py             ← Generates lender report PDF (ReportLab)
    rentcast_service.py        ← RentCast enrichment + SQLite cache (30-day TTL, provider_status contract)
    photo_rehab_service.py     ← Photo rehab analysis (Anthropic vision AI + rehab_pricing.py)
    rehab_pricing.py           ← Controlled SE US contractor pricing constants (flat/per_sqft/per_bath)
    analyze_service.py
    deal_service.py
    scenario_service.py
  schemas/                     ← analysis, deal, investor_profile, scenario
  api/
    deals.py
    v1/analyze.py, deals.py, profile.py, scenarios.py
  db/                          ← SQLite models (deal, user, analysis, scenario, investor_profile, rentcast_cache)
main.py                        ← Root entry — older v1 router setup, NOT active
render.yaml
requirements.txt
```

### Active API Endpoints
```
GET  /api/health                        ← confirmed live in prod
POST /api/analyze                       ← AnalyzeRequest → AnalyzeResponse (SCHEMA FROZEN)
POST /api/draft-from-url                ← { url } → DraftFromUrlResponse
POST /api/finalize-and-analyze          ← DraftDeal → AnalyzeResponse (422 if fields missing)
POST /api/export/lender-report          ← LenderReportRequest → PDF bytes
POST /api/enrich-address                ← { address } → EnrichAddressResponse (SQLite cache, 30d TTL)
                                           provider_status: cache_hit | live_success | quota_exhausted | provider_unavailable
POST /api/photo-rehab-analysis          ← multipart/form-data (photos + optional sqft/region/property_type/user_notes)
                                           → PhotoRehabAnalysisResponse
                                           Validation: 1-8 photos, max 3MB each, JPEG/PNG/WEBP only
                                           provider_status: live_success | ai_not_configured | ai_error | dev_stub
```

### Analysis Engine Logic (analysis_engine.py)
- `compute_base_metrics()` — all core financials
- `compute_max_safe_offer()` — binary search for max purchase price at required margin
- `compute_flip/brrrr/wholesale_score()` — scoring per strategy
- `build_stress_tests()` — 5 scenarios: Base, ARV-5%, ARV-10%, Rehab+15%, Hold+2mo
- `compute_rehab_reality()` — ratio thresholds: <20% LIGHT, 20-40% MEDIUM, 40-60% HEAVY, >=60% EXTREME
- `compute_breakpoints()` — finds first stress scenario that fails
- `compute_confidence_score()` — weighted: margin strength (45%), stress robustness (30%), risk penalty (25%)
- Verdict thresholds: score >= 75 = BUY, >= 55 = CONDITIONAL, else PASS
- `build_notes()` — produces 2–3 human-readable rationale strings surfaced in frontend "Why this verdict"

### Photo Rehab Analyzer (photo_rehab_service.py + rehab_pricing.py)
- `analyze_photos()` — main entry point, called from /api/photo-rehab-analysis
- Sends base64-encoded images to Anthropic Claude vision model
- AI identifies condition/severity per category — AI never invents dollar amounts
- `rehab_pricing.py` maps severity to controlled dollar ranges (SE US contractor pricing, 2026)
- 9 pricing categories: kitchen, bathrooms, flooring, paint_drywall, roof, hvac, electrical, plumbing, windows_exterior
- Pricing types: flat, per_sqft, per_bath
- Contingency: confidence <50 → 20%, 50-75 → 15%, >75 → 10%
- Totals: subtotal_low/mid/high = pre-contingency; low/mid/high = post-contingency
- Dev stub: activated ONLY when PHOTO_REHAB_DEV_STUB=true — NOT set in production
- Env vars: ANTHROPIC_API_KEY (required for live_success), ANTHROPIC_MODEL (default: claude-sonnet-4-5)

### URL Scraping (url_service.py)
- httpx fetch with browser User-Agent
- Returns SOURCE_BLOCKED on 403/429 (Zillow/Redfin block this — known, not a bug)
- ARV and rehab_budget are ALWAYS missing — investor must fill manually
- Only purchase_price can realistically be scraped

### PDF Export (pdf_service.py)
- Uses ReportLab (pure Python, no system deps)
- ⚠️ Production risk: must use in-memory bytes (StreamingResponse), no disk writes

---

## 5. Frontend (React / TypeScript / Vite)

**Stack:** React 19 / TypeScript ~5.9 / Vite 7 / No UI library / Vanilla CSS

### File Structure
```
src/
  main.tsx                       ← App entry point
  App.tsx                        ← Root component
  App.css / index.css            ← Global styles
  config.ts                      ← API_BASE_URL (keep separate from api.ts — do not merge)
  shield.ts                      ← Shield logic
  AnalysisResult.tsx             ← Investor Memo results display — five-zone memo (PR #49), premium styling (PR #51)
  components/
    ShieldHeader.tsx             ← Header component — unmounted since PR #49; removal is not scoped
    RepairBudgetBuilder.tsx      ← Manual repair budget estimator (PR #39+#41, all flows)
    PhotoRehabAnalyzer.tsx       ← Photo rehab analyzer (PR #42, all flows)
    DealKillerSummary.tsx        ← Deal Killer Summary (PR #45, frontend-only)
    InvestorActionPlan.tsx       ← Investor Action Plan v1 (PR #47, frontend-only)
    InvestorMemoPreview.tsx      ← Static sample Investor Memo Preview panel (PR #50, presentational)
    WorkflowRail.tsx             ← Visual-only workflow rail (PR #50, label wrap fix PR #52)
    DealPage.tsx                 ← View Saved Deal page (/deal/:id)
    DealsPage.tsx                ← Saved Deals list page
  lib/
    api.ts                       ← ALL fetch calls to backend
    types.ts                     ← ALL TypeScript types (canonical contract)
  assets/
    react.svg
```

### API Config
- Reads env var: `VITE_API_BASE_URL`
- Fallback (dev): `http://127.0.0.1:8000`
- `config.ts` and `api.ts` are intentionally separate — do not consolidate

### API Functions (api.ts)
- `analyzeDeal(payload)` → `POST /api/analyze`
- `draftFromUrl(url)` → `POST /api/draft-from-url`
- `finalizeAndAnalyze(draft)` → `POST /api/finalize-and-analyze` (handles 422 missing_fields)
- `exportLenderReportPdf(payload)` → `POST /api/export/lender-report`
- `generateNegotiationScript(payload)` → `POST /api/generate/negotiation-script`
- `saveDeal(payload, token)` → `POST /api/deals/save`
- `getDeals(token)` → `GET /api/deals`
- `getDeal(id, token)` → `GET /api/deals/:id`
- `enrichAddress(address)` → `POST /api/enrich-address`
- `analyzePhotosForRehab(params)` → `POST /api/photo-rehab-analysis` (multipart/form-data, 120s timeout)

### NPM Scripts
```
npm run dev       # Vite dev server (http://localhost:5173)
npm run build     # tsc + vite build
npm run lint      # ESLint
npm run preview   # Preview production build
```

---

## 6. Shared Data Contract

Any change must be made in BOTH `src/lib/types.ts` (frontend) AND `app/models.py` (backend) in the same session.

| Type | Frontend | Backend |
|------|----------|---------|
| `AnalyzeRequest` | ✅ | ✅ |
| `AnalyzeResponse` | ✅ | ✅ |
| `DraftDeal` | ✅ | ✅ |
| `DraftFromUrlResponse` | ✅ | ✅ |
| `DataPoint<T>` | ✅ | ✅ |
| `RehabReality` | ✅ | ✅ |
| `Breakpoints` | ✅ | ✅ |
| `RiskFlag` | ✅ | ✅ |
| `StressTestScenario` | ✅ | ✅ |
| `Verdict` | `"BUY"\|"CONDITIONAL"\|"PASS"` | same |
| `Strategy` | `"flip"\|"brrrr"\|"wholesale"` | same |
| `Confidence` | `"HIGH"\|"MEDIUM"\|"LOW"\|"MISSING"` | same |
| `RehabSeverity` | `"LIGHT"\|"MEDIUM"\|"HEAVY"\|"EXTREME"` | same |
| `ProviderStatus` | `"cache_hit"\|"live_success"\|"quota_exhausted"\|"provider_unavailable"` | same |
| `PhotoRehabCondition` | `"light"\|"medium"\|"heavy"\|"unknown"` | same |
| `PhotoRehabProviderStatus` | `"live_success"\|"ai_not_configured"\|"ai_error"\|"dev_stub"` | same |
| `PhotoRehabAnalysisResponse` | ✅ | ✅ |
| `RoomFinding` | ✅ | ✅ |
| `RehabItem` | ✅ | ✅ |
| `PhotoRehabRiskFlag` | ✅ | ✅ |
| `PhotoRehabTotals` | ✅ | ✅ |

**AnalyzeRequest schema is frozen. Do not modify it.**

---

## 7. Commit History

**Frontend:**
```
fc0aab5  Merge pull request #57 — fix: treat non-positive rent as omitted
7c643d7  fix: treat non-positive rent as omitted (PR #57)
6f0b01c  Merge pull request #56 — fix: align displayed LTC with underwriting assumption
8e5e710  fix: align displayed LTC with underwriting assumption (PR #56)
5ee54a8  Merge pull request #55 — docs: close Demo Readiness v1A and set demo conversion goal
90cf29f  docs: close Demo Readiness v1A and set demo conversion goal (PR #55)
77d9434  Merge pull request #54 — Demo Readiness v1A: Breakpoint prominence and lender memo polish
18622b9  feat: elevate breakpoint risk in investor memo (PR #54)
75eef17  Merge pull request #52 — fix: prevent workflow rail label overlap
e51c196  fix: prevent workflow rail label overlap (PR #52)
7f0101a  Merge pull request #51 — style: align analyzer body with product experience reset
a9fbf37  style: align analyzer body with product experience reset (PR #51)
bf36b5e  Merge pull request #50 — feat: add product experience reset layout
0f7228d  feat: add product experience reset layout (PR #50)
5509ee9  Merge pull request #49 — feat: add investor memo results layout
7cd2c1d  feat: add investor memo results layout (PR #49)
d60ac18  Merge pull request #48 — Add negotiate-first verdict modifier
738ee37  Add negotiate-first verdict modifier (PR #48)
009e311  feat: Investor Action Plan v1
0338fcd  feat: add Investor Action Plan v1 to result screen (PR #47)
e042aea  Merge pull request #46 — docs: record Deal Killer Summary visual QA results
316adb7  docs: record Deal Killer Summary visual QA results (2026-06-08)
1776104  Merge pull request #45 — feat: add Deal Killer Summary v1
44bc45d  docs: record Deal Killer Summary merge status
b96c13f  chore: replace em dashes with ASCII hyphens in comments (PR #45)
c213c1b  feat: add Deal Killer Summary v1 to result screen (PR #45)
370f5f2  feat: add photo rehab analyzer frontend (PR #42)
cb3444d  docs: session closeout 2026-05-11 — correct known-issues and capture QA results
b2d2307  docs: update PROJECT_STATE and CLAUDE.md after PR #41 merge
3a2b600  fix: show repair budget builder in legacy manual analyzer (#41)
07654861 feat: result screen deal-memo polish — offer gap callout + verdict rationale (#40)
a46dda8  Merge pull request #39 — feat: add Repair Budget Builder
c5809c2  fix: add ProviderStatus type and cache metadata fields to EnrichAddressResponse (#38)
0c2a97a  Hide Legacy Manual Analyze section by default
22d97b0  Fix hardcoded API_BASE in AnalysisResult.tsx
ad39f86  Fix meta bridge + lender report + address override
e307963  Restore UI styles
23826a4  FlipForge frontend MVP
```

**Backend:**
```
f39b1db  Merge pull request #13 — feat: photo rehab analyzer backend v1
14d4dd4  Merge pull request #11 — fix: hard-fail overall_verdict to PASS
196502b  fix: add RentCast cache and provider status handling (#10)
fa30d10  fix(pdf): render None percentage fields as '—' instead of 'None%'
741c4c2  FlipForge backend MVP
```

---

## 8. Known Issues

- ShieldHeader has been unmounted since PR #49; removal is not scoped. `src/components/ShieldHeader.tsx` remains in the repo as unmounted dead code.
- Root `main.py` (backend) is an older v1 router setup — active app is `app/main.py`
- `app/core/analysis_engine.py` exists alongside `app/analysis_engine.py` — confirm which is imported before editing either
- `app/core/config.py` imports pydantic-settings but is dead code — not in active import chain
- CORS: `app/main.py` allows `https://flipforge-frontend.vercel.app` plus `http://localhost:5173` / `http://127.0.0.1:5173` dev origins, with `allow_credentials=True`; CLAUDE.md now matches the code (updated 2026-07-12)
- Zillow/Redfin block URL scraping (SOURCE_BLOCKED) — known limitation, not a bug
- PDF generation must use in-memory bytes in production — disk writes will fail on Render
- Render free tier cold starts — first request after inactivity may take 50+ seconds
- No GitHub Actions CI — import/type errors are only caught at review time
- RentCast quota may be exhausted — do not run live /api/enrich-address without explicit approval
- **Photo Rehab Analyzer — estimate variability observed across repeated calls on same image**
  - Same photo produced Medium vs Heavy classifications across calls
  - Mid estimate range observed ~$24K–$52K on the same image
  - Root cause: non-deterministic LLM classification without temperature=0 enforcement
  - Not a current blocker; flagged for future prompt/consistency tuning
- **Photo Rehab Analyzer — API cost exists per photo analysis call (Anthropic charges per token)**
- **Photo Rehab Analyzer — cold start + AI call may be slow on first request (50s cold start + AI processing)**
- **Photo Rehab Analyzer — results are AI-assisted planning estimates, not contractor bids**
- **Photo Rehab Analyzer — unknown/invisible systems (roof, HVAC, electrical, plumbing) generate warnings, not pricing**
- **Verdict credibility gap — BUY via BRRRR with poor flip metrics:**
  - When best_strategy is BRRRR, overall_verdict can show BUY even when purchase_price > max_safe_offer, confidence is low, and flip margins are thin.
  - Example payload: purchase_price=140000, arv=200000, rehab_budget=25000, est_monthly_rent=1800, holding_months=6, interest_rate=10, ltc=80.
  - Observed UI: BUY / BRRRR / confidence 40/100 / net_profit $7,375 / profit_pct 3.8% / max_safe_offer $126,900 / "Purchase is $13,100 over Max Safe Offer."
  - Future fix: verdict consistency review — decide whether BUY should be suppressed or visually downgraded when purchase exceeds max safe offer, even if BRRRR is the best strategy.
  - Do not fix now. Do not touch analysis_engine.py.
- **Missing-purchase-price contradiction (integrity bug, predates PR #54):**
  - A missing-purchase state may still display backend-generated notes or risk flags claiming the purchase price is above Max Safe Offer even though purchase-price metadata is unavailable (e.g. "Your purchase price is above Max Safe Offer" in Why This Verdict / "Offer is far above Max Safe Offer" risk flag).
  - Backend notes/flags are computed from the analyzed request; the frontend meta is what can be missing.
  - Log as a focused integrity bug. Do not fix in a docs PR.
- **Stress-chip PASS terminology ambiguity:**
  - PASS can mean the overall deal should be passed on, and it also appears inside stress-test chips as a per-scenario verdict.
  - The dollar magnitude added in PR #54 reduces confusion, but the terminology should be reviewed later.
- **Session-boot skill has a stale branch-name reference:**
  - The flipforge-session-boot skill checklist expects branch claude/load-claude-skills-IpLZn; sessions run on their own designated branches (e.g. claude/flipforge-session-setup-4znzae on 2026-07-16).
  - Record for a future documentation/skill maintenance task. Skill files were not edited in this closeout.

---

## 9. Feature Backlog

**Bold Premium Investor one-page analyzer shipped through v1.1. Demo Readiness / Lender Credibility Polish v1A complete (PR #54, 2026-07-16). Next strategic goal: Demo Conversion Readiness (see Next Session Goal). Any feature requires PM scope approval before any code.**

### Backlog Notes

- **Confidence score credibility:** clean deals can still display approximately 98–100/100 confidence, and thin or imperfect deals may appear more certain than a lender would expect. Review before live lender demos. This is engine territory (`analysis_engine.py`) — do not change without a separately approved backend/engine investigation.

### Next Features To Add (in priority order)

**Priority 1 — Deal Killer Summary** *(complete — PR #45, visual QA passed 2026-06-08)*
- Shipped frontend-only in src/components/DealKillerSummary.tsx.
- Renders between Offer Gap callout and Verdict card.
- Visual QA complete: PASS and BUY verdict cases confirmed in production. CONDITIONAL title not reproduced during QA due to test-data economics, not a component failure.
- Photo rehab mid threading (Priority 7 bullet) deferred — requires state lift from PhotoRehabAnalyzer into App.tsx.

**Priority 2 — Investor Action Plan** *(complete — PR #47, merged 2026-06-08; overpay action copy trimmed in PR #49)*
- Shipped frontend-only in src/components/InvestorActionPlan.tsx.
- 3-5 prioritized next-action bullets: overpay delta, verdict action, low confidence, major systems access, do not waive inspection.
- Renders as zone 4 of the Investor Memo layout since PR #49.

**Priority 3 — Copyable Investor Summary**
- One-click copy of property basics, rehab estimate, max safe offer, verdict, deal killers, risk warnings, next action.
- Useful for texting lenders, partners, agents, or investors.

**Priority 4 — Lender / Investor Report Polish**
- Make PDF/report feel lender-grade with better visual hierarchy.
- Include photo rehab summary (QA confirmed — ready to include).
- Include deal killer summary and action plan once built.

**Priority 5 — Comps / ARV Confidence Engine**
- Data-agnostic comp analysis, ARV bands (low/mid/high), confidence scoring, outlier handling.
- MLS/public data upgrades later.

**Priority 6 — Title / Lien / Auction Risk Engine**
- Tax delinquency, HOA/municipal liens, judgments/mechanic liens, preforeclosure, scheduled auction, probate/estate, code violations, closing delay risk, title-health badge.

**Priority 7 — Deal Alert Engine**
- Scan listings against buy box. Alert users to possible deals. Use underwriting/risk gates. Later premium feature.

**Priority 8 — Saved Deals / Deal Memory**
- Better saved deal history. Track photo rehab results. Track user decisions. Later feeds Learning Brain.

**Priority 9 — Contractor Marketplace** *(later, not now)*
- Contractor bidding from generated rehab scope. License/insurance profiles. Bid comparison. Marketplace revenue.

**Priority 10 — Learning Brain** *(later, not now)*
- Learn from analyzed, bought, sold, rented, failed deals. Calibrate rehab, ARV, title delays, contractor accuracy.

**Priority 11 — Social / Investor Profiles** *(later, not now)*
- Profiles, track record, reputation, connections.

**Parked: AIM — Asset Intelligence Modules**
- Cars, furniture, equipment, non-real-estate assets.
- Keep named and parked. Do not build until real estate MVP is validated.

---

## 10. Product Boundary

Real estate only for now.
- No AIM build.
- No marketplace build.
- No learning brain build.
- No social / investor profiles build.
- No agent system build.
- No comps viewer build.
- No backend rewrite. No engine rewrite.
- No beginner education scope.
- No new feature implementation without explicit PM scope approval.

---

## 11. How to Start a New Session

1. Open claude.ai in any browser
2. Start a new Claude Code session
3. Upload both `CLAUDE.md` and `PROJECT_STATE.md`
4. Say exactly:

```
Read CLAUDE.md and PROJECT_STATE.md completely before doing anything.

Then clone both repos:
https://github.com/Gurmindersingh27/flipforge-frontend
https://github.com/Gurmindersingh27/flipforge-backend

Confirm:
1. Both repos are loaded
2. Which branch each repo is on
3. That you can read and modify files in both

Do not make any code changes yet.
```

5. Wait for confirmation, then give one goal.

---

## Session 2026-05-09 — Finalize & Analyze button visibility fixed

**Root cause:** Vite boilerplate `button { background-color: #1a1a1a; }` in src/index.css overrode Tailwind v4 `@layer` utilities.
**Fixes:** PR #34 (Number() coercion for RentCast estimates), PR #36 (remove global button rules), PR #37 (remove diagnostic panel).
**Note:** RentCast quota exhausted during debugging. Do not run more live tests without approval.

---

## Session 2026-05-10 — RentCast caching / quota protection

**PR:** backend #10, frontend #38
- New `rentcast_cache` SQLite table, 30-day TTL, cache key = normalized address
- `provider_status` Literal contract: cache_hit | live_success | quota_exhausted | provider_unavailable
- Cache write only on live_success. Failed/quota responses never cached.

---

## Session 2026-05-10 — Repair Budget Builder

**PR:** frontend #39 (merged, commit a46dda8)
- New component: src/components/RepairBudgetBuilder.tsx
- 9 repair categories, Low/Mid/High estimates, bathroom count stepper, sqft-based flooring, contingency selector
- "Use Mid as Rehab Budget" applies to existing rehab_budget field
- No backend changes. No AnalyzeRequest changes. No types.ts changes.

---

## Session 2026-05-10 — Result screen deal-memo polish

**PR:** frontend #40 (merged, commit 07654861)
- Offer Gap callout: Overpay Risk (red) / Offer Gap (amber) / Offer Cushion (green)
- "Why this verdict" rebuilt using backend result.notes as primary bullets
- Dead verdictReason lookup removed
- No backend changes. No schema changes.

---

## Session 2026-05-11 — Wire RepairBudgetBuilder into Legacy Manual Analyze

**PR:** frontend #41 (merged, commit 3a2b600)
- One line added inside {showLegacy && (...)} block: `<RepairBudgetBuilder onApply={(mid) => setRehabBudget(mid)} />`
- Live QA confirmed: visible in Manual Analyze Legacy, result screen still renders correctly.

---

## Session 2026-05-11 — Backend verdict hard-fail fix

**PR:** backend #11 (merged, commit 14d4dd4)
- overall_verdict now hard-fails to PASS when net_profit <= 0 AND purchase_price > max_safe_offer
- app/analysis_engine.py only. No schema/model/route changes.

---

## Production QA — Offer Gap callout (completed 2026-05-11)

All three Offer Gap callout states verified in production after backend PR #11 and frontend PR #40/#41.
- Red Overpay Risk (purchase 220k, ARV 300k, rehab 50k): PASS verdict, red card, narrative agrees.
- Amber Tight Offer (purchase 176k, ARV 300k, rehab 50k): Offer Gap card shown amber.
- Green Offer Cushion (purchase 160k, ARV 300k, rehab 50k): Offer Cushion card green, PDF + Negotiation Script available.

---

## Session 2026-06-04 — Photo Rehab Analyzer v1

**Backend PR:** #13 (merged, commit f39b1db)
**Frontend PR:** #42 (merged, commit 370f5f2)

**Backend (PR #13):**
- New endpoint: POST /api/photo-rehab-analysis (multipart/form-data)
- New service: app/services/photo_rehab_service.py — Anthropic vision AI call, response normalization, dev stub
- New pricing module: app/services/rehab_pricing.py — controlled SE US contractor pricing constants
- New Pydantic models in app/models.py: RoomFinding, RehabItem, PhotoRehabRiskFlag, PhotoRehabTotals, PhotoRehabAnalysisResponse
- New dependencies: python-multipart>=0.0.9, anthropic>=0.40.0
- AI identifies condition/severity only. Backend pricing controls all dollar estimates.
- Photos processed in memory only — never stored.
- Dev stub activated ONLY when PHOTO_REHAB_DEV_STUB=true. Not set in production.
- analysis_engine.py untouched. AnalyzeRequest unchanged. AnalyzeResponse unchanged.

**Frontend (PR #42):**
- New component: src/components/PhotoRehabAnalyzer.tsx
- New types in src/lib/types.ts: PhotoRehabCondition, PhotoRehabProviderStatus, RoomFinding, RehabItem, PhotoRehabRiskFlag, PhotoRehabTotals, PhotoRehabAnalysisResponse
- New API function in src/lib/api.ts: analyzePhotosForRehab() — multipart/form-data, 120s timeout
- Wired into Draft Deal flow: setDraftDpNumber("rehab_budget", v)
- Wired into Legacy Manual Analyze flow: setRehabBudget(mid)
- Both flows placed after RepairBudgetBuilder
- "Use Mid as Rehab Budget" applies result.totals.mid (post-contingency)
- npm run build passes cleanly. No new dependencies.

**Known risks going into QA:**
- Real Anthropic call not yet browser-tested
- API cost per photo analysis call
- Cold start + AI processing may be slow on first request
- Results are planning estimates, not contractor bids

---

## Production QA — Photo Rehab Analyzer (completed 2026-06-04)

**Result: PASS — core product loop validated end-to-end in production.**

**Manual Analyze Legacy flow:**
- 1 real property photo uploaded via https://flipforge-frontend.vercel.app
- provider_status: live_success (confirmed — real Anthropic vision call)
- Rehab estimate returned: overall condition, confidence score, low/mid/high totals, contingency %, missing photo warnings, risk flags, disclaimer
- "Use Mid as Rehab Budget" applied mid value into rehab_budget field
- Analyze Deal ran successfully using the applied rehab budget

**Draft/Resume flow:**
- URL draft flow opened
- Photo Rehab Analyzer appeared in draft flow
- 1 real property photo uploaded
- provider_status: live_success
- Mid rehab value applied into draft rehab_budget DataPoint field
- Finalize & Analyze ran successfully afterward

**Invalid upload checks:**
- PDF file: blocked at file-picker level (browser MIME filter)
- 12 photos: frontend validation triggered — "Maximum 8 photos. You selected 12."
- Oversized file: not tested — no >3MB test file available (not a blocker)

**Observation — estimate variability:**
- Same photo produced different condition classifications across calls (Medium vs Heavy)
- Mid estimate range ~$24K–$52K observed on the same image across calls
- Non-deterministic LLM behavior without temperature=0 enforcement
- Flagged for future tuning — not a current blocker

**QA conclusion:** Core loop is production-ready. Feature is ready for demo.
**Next step:** Scope Deal Killer Summary before any implementation.

---

## Session 2026-06-04 — Deal Killer Summary v1

**Frontend PR:** #45 (merged, commits c213c1b + b96c13f)

- New component: src/components/DealKillerSummary.tsx (frontend-only)
- Updated: src/AnalysisResult.tsx — import added, component placed between Offer Gap callout and Verdict card
- Up to 3 plain-English kill-reason bullets, title adapts by verdict
- Uses existing AnalyzeResponse fields only — no new API, no schema change, no backend change, no App.tsx change
- Fields used: overall_verdict, max_safe_offer, net_profit, profit_pct, confidence_score, risk_flags, typed_flags, stress_tests, purchase_price (via existing meta)
- Priority 7 (photo rehab uncertainty) wired but deferred: PhotoRehabAnalysisResponse state is internal to PhotoRehabAnalyzer.tsx and not available in App.tsx without a state lift
- Build: passed cleanly (110 modules, no errors)
- Unicode cleanup: 7 em dashes in comments replaced with ASCII hyphens (commit b96c13f) to clear GitHub Unicode warning
- Visual QA: COMPLETE (2026-06-08) — see Production QA session entry below

---

## Production QA — Deal Killer Summary (completed 2026-06-08)

**Result: PASS — component renders correctly for PASS and BUY verdict cases.**

**PASS / overpay case:**
- Deal with purchase price above max safe offer returned PASS verdict.
- Deal Killer Summary rendered with title "What Kills This Deal."
- Placement correct: between Offer Gap callout and Verdict card.
- Bullets were deal-specific and useful (over max safe offer, negative net profit, risk flag).
- Desktop layout clean.

**Clean BUY case:**
- Clean deal returned BUY verdict.
- Deal Killer Summary correctly rendered nothing — no empty card, no blank space.
- Desktop layout clean.

**BUY-with-risk case:**
- Deal returned BUY with qualifying risk conditions.
- Deal Killer Summary rendered with title "What Could Still Go Wrong" and useful guardrails.

**CONDITIONAL title:**
- Not reproduced during this QA pass.
- Test inputs kept resolving to BUY or PASS depending on strategy and economics.
- Engine/local testing found a flip-side CONDITIONAL-style case around purchase=140000 / arv=200000 / rehab=25000 / holding=6, but production UI resolved the full deal as BUY when BRRRR/rent inputs were included.
- Not a Deal Killer Summary failure. Component will render "What Makes This Risky" correctly when it receives a CONDITIONAL verdict.

**Known product issue discovered:**
- A deal can show overall_verdict BUY (via best_strategy=BRRRR) while also showing purchase above max safe offer, low confidence, and thin flip margins.
- See Known Issues section for full payload and future fix direction.
- Do not fix now.

**QA conclusion:** Deal Killer Summary v1 is visually confirmed. Ready to scope Investor Action Plan.

---

## Session 2026-06-08 — Investor Action Plan v1 + negotiate-first verdict modifier

**Frontend PRs:** #47 (merged 2026-06-08, commit 0338fcd), #48 (merged, commit d60ac18)

**PR #47 — Investor Action Plan v1:**
- New component: src/components/InvestorActionPlan.tsx — 3-5 prioritized next-action bullets rendered after DealKillerSummary, before the Verdict card
- Bullet priority order: overpay delta (only when purchase price known and above max_safe_offer), verdict action (PASS/CONDITIONAL/BUY branches), low confidence (<60), major systems access, do-not-waive-inspection (never dropped by the 5-bullet cap)
- Files: src/components/InvestorActionPlan.tsx (new), src/AnalysisResult.tsx (+3 lines)
- No types.ts, api.ts, App.tsx, backend, or analysis_engine.py changes. No new dependencies.

**PR #48 — negotiate-first verdict modifier:**
- Adds NEGOTIATE FIRST verdict treatment when purchase price exceeds Max Safe Offer
- PR #49 later reuses the same trigger, unchanged logic, as a compact status chip in the Decision Header

---

## Session 2026-07-09 — Investor Memo Results Layout v1

**Frontend PR:** #49 (merged 2026-07-09, commit 5509ee9)

- Results screen reorganized from a dashboard into a five-zone lender-grade underwriting memo:
  1. **Decision Header** — verdict badge, NEGOTIATE FIRST status chip (PR #48 trigger, unchanged logic), best strategy with per-strategy verdict, confidence score, one-line decision summary, Copy Offer / Copy Summary actions ported from ShieldHeader (byte-identical summary format)
  2. **Offer Safety** — Max Safe Offer dominant, plus Purchase Price, Offer Gap, Total Project Cost, LTC (assumed, explicitly captioned as user-entered), Margin of Safety; red/amber/green overpay explanation moved here as the single home of the gap dollar math
  3. **Downside & Stress** — Rehab severity + Breakpoint badges, stress-test verdict chip row, Deal Killer Summary
  4. **Investor Action Plan** — unchanged component, trimmed overpay action copy
  5. **Supporting Detail** — Net Profit / Profit % / ROI / ARV / strategy scores, Risk Flags, Why This Verdict, Integrity Gate + Lender Report / Negotiation Script actions
- Uses existing AnalyzeResponse + meta data only — no backend, schema, api.ts, or types.ts changes
- ShieldHeader unmounted from App.tsx; ShieldHeader.tsx itself untouched. ShieldHeader has been unmounted since PR #49; removal is not scoped.
- Files: src/AnalysisResult.tsx, src/App.tsx, src/components/DealKillerSummary.tsx, src/components/InvestorActionPlan.tsx
- Build passed cleanly; lender PDF payload untouched

---

## Session 2026-07-09/10 — Product Experience Reset v1 + v1.1

**Frontend PRs:** #50 (merged 2026-07-09, commit bf36b5e), #51 (merged 2026-07-10, commit 7f0101a)

**PR #50 — Product Experience Reset v1:**
- Bold Premium Investor (black/gold) one-page analyzer direction established
- Premium hero with product promise "Upload the house. Know the rehab. Know the offer." (hidden once a real result exists)
- Static Investor Memo Preview panel, clearly labeled as a sample: src/components/InvestorMemoPreview.tsx
- Visual-only workflow rail: Property → Photos/Rehab → Deal Assumptions → Analyze → Investor Memo (src/components/WorkflowRail.tsx — presentational only, no stepper state, no gating)
- Photo Rehab Analyzer and Repair Budget Builder promoted into large core product cards (internals untouched — wrapped only)
- Deal assumption inputs grouped: Deal Numbers / Financing & Holding / Investor Criteria
- Analyze CTA renamed "Generate Investor Memo" (handlers unchanged); visible "Legacy" wording removed — now "Manual Entry" / "Analyze without address lookup"
- Nav simplified to Analyze + Saved Deals; AnalysisResult.tsx untouched
- Files: src/App.tsx + two new presentational components. Build passed cleanly (113 modules).

**PR #51 — Product Experience Reset v1.1:**
- Manual analyzer body upgraded into step-labeled premium underwriting workspace
- Photo Rehab Analyzer + Repair Budget Builder as elevated core cards under "Step 2 — Photos / Rehab Intelligence" (onApply wiring untouched)
- "Step 5 — Investor Memo" wrapper around results in both flows
- AnalysisResult.tsx styling aligned with Bold Premium Investor direction — className/static-text changes only; PR #49 five-zone hierarchy preserved exactly
- Files: src/App.tsx, src/AnalysisResult.tsx, src/components/WorkflowRail.tsx. Build passed cleanly.

---

## Session 2026-07-10/12 — WorkflowRail label overlap fix

**Frontend PR:** #52 (merged 2026-07-12, commit 75eef17)

- Problem: after v1.1, rail step labels overlapped/truncated at desktop width (1440px) — labels carried whitespace-nowrap inside equal-width flex slots
- Fix: removed whitespace-nowrap from the step label span in src/components/WorkflowRail.tsx so long labels wrap inside their own slot (1 insertion, 1 deletion, one file)
- Verified via build + 1440px screenshot with DOM measurements showing clear space between every label and the next step's circle
- Local v1.1 visual smoke test passed against merged main after this merge

---

## Production QA — Bold Premium Investor v1.1 (completed 2026-07-12)

**Result: PASS — production smoke test passed on 2026-07-12.**

Verified by PM on production Vercel (signed in) after PR #52 merged:
- Workflow rail labels no longer overlap and wrap cleanly
- Step 5 is fully visible
- Manual Entry opens
- Photo Rehab Analyzer and Repair Budget Builder render as large cards
- Grouped assumptions render correctly
- BUY / manual analysis renders
- PASS / manual analysis renders
- Max Safe Offer / Offer Gap / Downside & Stress / What Kills This Deal / Investor Action Plan render correctly
- Quick narrow/mobile viewport check did not show obvious breakage

**QA conclusion:** Bold Premium Investor one-page analyzer is shipped through v1.1 and smoke-tested in production. Next recommended sprint: Demo Readiness / Lender Credibility Polish v1 (candidates only — scope requires PM approval).

---

## Session 2026-07-16 — Demo Readiness / Lender Credibility Polish v1A

**Frontend PR:** #54 (merged 2026-07-16, commit 18622b9)

**Scope decision:** PM approved v1A as breakpoint prominence + surgical lender-memo copy polish only. Inspected but explicitly parked: monthly holding-cost burn (holding_cost is engine-internal, not an AnalyzeResponse field — would require frontend re-derivation or an additive backend field; also meta.holding_months uses manual-flow state even in draft flow, App.tsx pdfMeta), and contingency/reserve-discipline display (rehab_reality.contingency_pct is advisory-only — never applied to project cost, profit, or confidence in the engine; reserve data does not exist).

**Shipped:**
- Breakpoint callout at the top of DOWNSIDE & STRESS — fragile: red, first breaking scenario, engine break_reason in lender-readable language, exact net profit at the breaking scenario; non-fragile: emerald, deal survives the full stress set
- breakpoints.break_reason surfaced for the first time (engine already produced it; UI previously discarded it — no new engine calculation)
- Stress chips show net-profit magnitude: compact nearest-$1,000 shorthand in chips only; exact figures in the callout; minus sign preserved; exact under $1,000
- Removable Decision-zone echo chip on fragile deals: BREAKS AT {scenario}
- Copy polish: Why-this-verdict breakpoint bullet, Integrity Gate suppressed caption ("Outputs are withheld — this deal did not meet the underwriting viability threshold."), Deal Killer stress bullet ("...no longer meets underwriting standards.")
- Five-zone memo hierarchy preserved exactly

**Files:** src/AnalysisResult.tsx, src/components/DealKillerSummary.tsx. No backend, schema, api.ts, types.ts, App.tsx, WorkflowRail.tsx, PDF, or dependency changes. InvestorActionPlan.tsx deliberately zero-diff.

**Validation:**
- Build passed; lint unchanged — same 12 pre-existing errors as unmodified main (verified via stash comparison), zero new
- Component-level visual QA: 4 states (fragile PASS 220k/300k/50k; fragile BUY via known BRRRR case 140k/200k/25k/rent 1800/6mo/10%/80 LTC; clean non-fragile BUY 160k/300k/50k; missing-purchase-price flow) x 1440px and ~390px — all passed
- QA method: Clerk credentials unavailable in the session environment, so QA used real analyze_deal() engine output rendered through the actual AnalysisResult component and the project's Vite/Tailwind pipeline in a temporary harness page; harness deleted after QA
- Verified in QA: zone order (DOM probe), no breakpoint duplication after old chip removal, chip wrap at 390px, Decision header not crowded (echo chip kept per PM approval), Copy Offer / Copy Summary clipboard strings byte-identical, zero non-localhost network requests (no RentCast or Anthropic calls)

---

## Production QA — Demo Readiness v1A (completed 2026-07-16)

**Result: PASS — production deployment completed and smoke test passed manually.**

- Bad PASS deal: verified in production
- Clean BUY deal: verified in production

**Conclusion:** Demo Readiness / Lender Credibility Polish v1A is complete. Next strategic goal: Demo Conversion Readiness (see Next Session Goal) — demos, feedback, credibility, and revenue before any v1B build sprint.

---

## Session 2026-07-31 — Lender demo integrity fixes (LTC display + non-positive rent)

Two surgical, frontend-only integrity fixes found during Demo Conversion Readiness demo preparation. Each was investigated read-only, scoped and approved by the PM, implemented, validated, merged, and production-tested before this closeout.

**LTC display integrity — Frontend PR #56** (source 8e5e710, merge 6f0b01c)
- The Investor Memo's "LTC (assumed)" previously displayed 80% while underwriting used 90%. It was wired to a legacy manual-flow state (`loanToCostPct`, default 80) that never reached the engine.
- Removed the misleading editable "Loan-to-Cost (LTC %)" input from the manual Financing & Holding section — it did not affect underwriting (the manual `/api/analyze` request omits `loan_to_cost_pct`, so the backend applies its 90% default).
- Draft/finalize flow now displays the actual LTC submitted to underwriting (`draft.loan_to_cost_pct * 100`); manual flow displays the actual 90% underwriting default via a single named `DEFAULT_LTC_PCT` constant mirroring the backend default.
- LTC explanatory copy updated to read accurately in both flows: "LTC is an underwriting assumption used in the analysis, not a calculated result."
- **Files:** `src/App.tsx`, `src/AnalysisResult.tsx` (one copy line).

**Non-positive rent normalization — Frontend PR #57** (source 7c643d7, merge fc0aab5)
- The manual `Est. Monthly Rent` field entered as `0` was sent as a real `$0` rent. The engine distinguishes rent only by `None` vs not-`None`, so `0` triggered `Weak rent-to-cost for BRRRR`, the "Rent provided — BRRRR logic includes rent-to-cost check" note, a BRRRR CONDITIONAL downgrade on a clean BUY, and a "What Could Still Go Wrong" card.
- Blank, zero, and negative rent now normalize to omitted/null across: the manual `/api/analyze` flow, manual memo/PDF metadata, and the draft/finalize flow (via a shallow copy). Positive rent values are unchanged. Existing draft state is not mutated during normalization.
- **Files:** `src/App.tsx` only.

**Scope confirmation (both fixes):** no backend source changes, no `analysis_engine.py` changes, no schema changes, no `AnalyzeRequest` changes, no API-contract changes, no type changes, no dependencies, no scoring changes, no confidence changes, no risk-logic changes, no five-zone-hierarchy changes. Code is source of truth; PRs #56/#57 touched only frontend `src/` files (verified: `src/App.tsx`, `src/AnalysisResult.tsx`).

**Validation:** `npm run build` passed for both; repo-wide lint had zero new findings versus `origin/main` (per-file baseline comparison). PR #57 additionally verified via a runtime truth-table of the normalization expressions (manual blank/0/negative → null; positive unchanged; draft 0 → null; draft null/positive unchanged; original draft not mutated).

**Note (supersedes earlier wording):** the 2026-07-09 Investor Memo layout entry described LTC as "user-entered." As of PR #56 that is no longer accurate — LTC is an underwriting assumption shown from the value actually used by the engine (draft-edited value, or the 90% default in manual). The historical session log is left intact; this note is the current source of truth.

---

## Production QA — Lender demo integrity fixes (completed 2026-07-31)

**Result: PASS — both fixes deployed and production-tested against the locked demo set.**

**Scenario 1 — Obvious PASS**
- Purchase $185,000 / ARV $240,000 / Rehab $45,000
- Decision: PASS
- Max Safe Offer ≈ $137,700; purchase ≈ $47,300 above Max Safe Offer
- Net profit ≈ -$25,100; breaks at ARV -5%
- Lender outputs withheld (Integrity Gate)

**Scenario 2 — Corrected offer (same property)**
- Purchase $135,000 / ARV $240,000 / Rehab $45,000
- Decision: BUY; ≈ $2,700 below Max Safe Offer
- LTC displays 90% (correct — matches underwriting)

**Scenario 3 — Clean BUY (zero-rent case)**
- Purchase $200,000 / ARV $345,000 / Rehab $50,000; rent entered as 0 → correctly treated as omitted
- Decision: BUY; Confidence 93/100
- Max Safe Offer $212,300; offer gap $12,300 under
- Net profit $50,150; profit margin 17.0%; ROI 34.0%
- All stress scenarios remain BUY
- No weak rent-to-cost flag; no false "Rent provided" note; no unnecessary "What Could Still Go Wrong" card
- Lender Report and Negotiation Script available

**Conclusion:** Both lender demo integrity fixes are complete and production-verified. Demo Conversion Readiness remains the active phase; the demo set is locked and the next work is go-to-market (see Next Session Goal). No further product sprint is approved.

---

## Session 2026-09-02 — Underwriting Controls v1 (implementation approved for PR)

**Why this build was approved:** Manual Entry displayed holding months and interest rate but omitted both from the `/api/analyze` payload, so the backend silently used its 6-month / 10% defaults. The address/draft flow did submit its edited assumptions. The same deal could therefore be underwritten differently depending on which input path was used. Manual copy disclosed that the fields were PDF-only, but a visible control that does not affect underwriting is still an integrity defect.

**Implemented locally:**
- Manual Entry now submits all existing `AnalyzeRequest` controls: acquisition closing costs, selling costs, holding months, annual interest rate, LTC, and required profit margin.
- Draft/address flow keeps holding, interest, and LTC editable and now also exposes acquisition closing costs, selling costs, and required profit margin.
- Investor Memo adds a compact **Assumptions Used** block showing the exact six values used by underwriting, with a verification warning.
- Memo metadata now uses draft assumptions in the draft flow and manual assumptions in the manual flow; it no longer leaks manual hold/rate state into a draft memo.
- Newly saved manual deals now persist a complete manual `DraftDeal` snapshot, including all six assumptions, so reopening/resuming does not lose them.
- Resume logic backfills backend defaults for older saved deals that predate assumption persistence.
- Saved Deal view displays the same assumption set and corrects its stale missing-data LTC fallback from 80% to the current 90% backend default.

**Files:** `src/App.tsx`, `src/AnalysisResult.tsx`, `src/components/DealPage.tsx`, `PROJECT_STATE.md`.

**Explicitly unchanged:** backend source, `app/analysis_engine.py`, `AnalyzeRequest`, response schemas, API routes, `src/lib/types.ts`, dependencies, scoring, confidence, risk logic, stress scenarios, PDF service, RentCast, Anthropic, and the five-zone memo hierarchy.

**Validation completed before PM review:**
- `npm run build`: PASS (113 modules). Existing CSS `@import` ordering warning remains; not introduced or changed by this scope.
- `npm run lint`: 12 pre-existing repository errors remain in existing files; no lint cleanup was attempted.
- Live production `/api/analyze` regression set:
  - $185K / $240K / $45K → PASS; Max Safe Offer $137,700; net profit -$25,100.
  - $135K / $240K / $45K → BUY; Max Safe Offer $137,700; net profit $28,650.
  - $200K / $345K / $50K / rent omitted → BUY; Max Safe Offer $212,300; net profit $50,150; confidence 93.
- Assumption sensitivity on $150K / $270K / $50K:
  - Base (3% close / 8% sell / 6 months / 10% / 90% LTC / 12% margin): project cost $235,100; net profit $34,900; Max Safe Offer $155,600; BUY.
  - Hold changed to 12 months: project cost $244,100; net profit $25,900; Max Safe Offer $147,300.
  - Rate changed to 14%: project cost $238,700; net profit $31,300; Max Safe Offer $152,200.
  - LTC changed to 70%: project cost $233,100; net profit $36,900; Max Safe Offer $157,500.
  - Conservative combined assumptions (5% close / 10% sell / 12 months / 14% / 90% LTC / 15% margin): project cost $259,700; net profit $10,300; Max Safe Offer $128,800; CONDITIONAL.
- Attempted local browser QA through the available cloud browser, but loopback access was blocked by the browser client. Temporary QA-only auth mock and Vite alias were removed completely; neither appears in the final diff. Production visual QA remains required after merge.

**Current stop point:** implementation and validation are complete on `codex/underwriting-controls-v1`. PM reviewed the diff and approved commit, push, and PR creation. Deployment and production QA remain separate post-merge steps.

---

## Session 2026-09-08 — Analysis Snapshot Integrity v1

**Why this build was approved:** The API result was stable after analysis, but the Investor Memo metadata was recomputed from live form and draft state. Editing a price, assumption, address, or URL after analysis could therefore change the displayed assumptions and PDF payload without recalculating the result. A stale draft could also leak into a later manual result or saved deal. That made one artifact contain numbers from two different deal states.

**Implemented locally:**
- Added one snapshot boundary for both analysis paths. The exact normalized request/draft and property identity are copied before the request and committed beside the result only after a successful response.
- Memo metadata, lender-report metadata, negotiation-script property address, and saved-deal input now read from the successful analysis snapshot instead of mutable UI state.
- Manual results always save a manual snapshot; draft/address results always save their submitted draft snapshot. Later edits cannot cross-contaminate either flow.
- Blank/zero/negative rent remains normalized to omitted/null in both memo metadata and saved draft input.
- Snapshot objects, nested data points, notes, and signals are runtime-frozen after being detached from source state.
- Starting a new fetch, lookup, analysis, or resume clears the prior result snapshot and stale save-success state.
- Added a dependency-free Node test suite and frontend pull-request CI (`npm test` then `npm run build`).

**Files:** `src/App.tsx`, `src/AnalysisResult.tsx`, new `src/lib/analysisSnapshot.ts`, new `tests/analysisSnapshot.test.ts`, `package.json`, new `.github/workflows/frontend-ci.yml`, `PROJECT_STATE.md`.

**Explicitly unchanged:** backend source, `app/analysis_engine.py`, `AnalyzeRequest`, response schemas, API routes, `src/lib/types.ts`, dependencies, scoring, confidence formulas, risk logic, stress scenarios, PDF service, RentCast, Anthropic, and the five-zone memo hierarchy.

**Validation completed before PR:**
- `npm test`: PASS — 22/22 snapshot tests.
- `npm run build`: PASS — TypeScript and Vite production build, 114 modules.
- `git diff --check`: PASS.
- `npm run lint`: 10 pre-existing repository errors remain; this scope adds zero and removes two old `any` errors by replacing untyped memo metadata.
- Live `/api/analyze` locked set:
  - S1 $185K / $240K / $45K → PASS; Max Safe Offer $137,700; net profit -$25,100; confidence 12.
  - S2 $135K / $240K / $45K → BUY; Max Safe Offer $137,700; net profit $28,650; confidence 86.
  - S3 $200K / $345K / $50K / rent omitted → BUY; Max Safe Offer $212,300; net profit $50,150; confidence 93.
- Live manual sensitivity, $150K / $270K / $50K: 6 months at 10% → project cost $235,100, net $34,900, Max Safe Offer $155,600, confidence 88; 12 months at 14% → project cost $251,300, net $18,700, Max Safe Offer $141,200, confidence 52.
- Live draft/finalize sensitivity, Addison inputs $90K / $190K / $60K: 6 months at 10% → BUY, project cost $174,650, net $15,350, Max Safe Offer $85,300; 12 months at 14% → PASS, project cost $186,800, net $3,200, Max Safe Offer $75,200.
- Browser launch was attempted with both agent-browser and Playwright Chromium. The workspace denied Chromium's required socket operation (`Operation not permitted`). The temporary auth mock/Vite alias was removed completely and is absent from the diff. No visual claim is made from this environment.

**Current stop point:** implementation and non-visual validation are complete on `codex/analysis-snapshot-integrity-v1`. PM approved commit, push, PR, merge, deployment, and verification. Signed-in production visual QA remains a release check, not a reason to add more code.

## 2026-09-10 — Rehab Budget + Revisions v1

PR #60 is already merged (c11d3de); the earlier pending release entry is stale. User approved building the next budget/revision workflow despite unproven commercial demand. Five real pilot users and paid repeat use remain business tests, not completed milestones.

Implemented on codex/rehab-budget-revisions-v1: persistent itemized scopes, estimate/quote basis with source/date, contingency, notes, immutable scope snapshots, linked saved revisions, and previous/current comparisons. Repair builder selections become editable scope. Existing saved deals remain usable. Both manual and resumed draft paths preserve their submitted scope; editing after analysis does not mutate the saved snapshot. Recalculating after a save links to that saved version. New photo estimates explicitly replace itemized scope with a lump-sum allowance. No retained photos, hosted intake, outreach sending, billing or full carrying-cost model is included.

Backend PR #18 adds the companion table and optional fields. Its 11 tests and CI pass. Frontend shared types mirror the backend. Deploy backend first and confirm OpenAPI includes rehab_scope/parent_deal_id before releasing this frontend.

Local verification: 29 frontend tests pass, production build passes, diff check passes, same 10 pre-existing lint errors. React review found no added hook/dependency or label issues in the new components. Local Chromium cannot run in this container. A dependency-free CDP browser workflow is added to CI, using the runner's Chrome, isolated auth/database fixtures, and backend commit 784f4cf075162fc85e2efe3b1a241053922f9d5e. Its result is pending at this commit. Fixtures are generated in a temporary directory and never shipped in the production bundle.

Release status: backend PR open, merge blocked by automatic approval review requiring explicit merge/deployment authorization. Frontend PR preparation in progress. No claim of production deployment or signed-in production visual QA. Pilot outreach/intake and laptop QA checklist prepared separately; no messages sent. No underwriting engine, AnalyzeRequest, PDF service, runtime dependencies, or paid-provider calls changed.

## 2026-09-11 — Release closeout (supersedes historical pending status)

Fresh remote checks confirm backend PR #18 merged at `efe27e032ef85dd130ec267e9166ce878fcdc1cc` and frontend PR #61 merged at `0e56e784efbc41cc840c6bd1e1e18a6212eca92b`, backend first. Frontend #59 and #60 remain completed. The earlier automatic approval block was resolved by the user's subsequent authorization; both merged PR descriptions were corrected. No completed feature is being rebuilt.

Fresh public checks passed September 11 at 03:23 UTC. A production build of the frontend merge, using only the two public build values shipped in the browser, exactly matched BOTH deployed assets byte-for-byte:
- JS `/assets/index-Byz3X__K.js`: SHA-256 `5d23368faf73982df1f513a9b429ec3103e941210af80fc2f6cc0ed9e80bc109`.
- CSS `/assets/index-CHMAGN1q.css`: SHA-256 `a7056cda05939ab0c12cbed148adb1597d710bf78877f19edc3ff3f1a7bb256d`.
- API health returned `{"status":"ok"}`. Live OpenAPI includes RehabScope/RehabScopeItem and all three scope/revision fields on save/read contracts. Production-origin CORS preflight passed. Unauthenticated GET /api/deals returned 403; its body was not read.
- Live S1/S2/S3 returned PASS/BUY/BUY; maximum offers $137,700/$137,700/$212,300; net profits -$25,100/$28,650/$50,150; confidence 12/86/93. Complete common inputs: close .03, sell .08, hold 6, rate .10, LTC .90, required return .12, rent null. Purchase/ARV/rehab respectively: 185000/240000/45000; 135000/240000/45000; 200000/345000/50000.

GitHub also reports Vercel success for the frontend merge. Direct Vercel team API access was not retried. Initial local HTTP timeouts were transient; subsequent public checks succeeded. No production sign-in, credentials, 2FA, auth bypass, saved write, provider-backed request, or deployment was performed.

Prior regression evidence remains 29 frontend tests, 11 backend tests and the Chrome → frontend → backend → isolated SQLite workflow (frontend run 34529580917; backend run 34527748723). These historical suites were not silently recounted as new tests.

Still outstanding: Gurminder's signed-in production save/reopen/revise workflow, actual runtime database persistence/backups/restore, and deployed provider usage limits. Source inspection confirms the repo defaults to relative SQLite and render.yaml does not declare a disk/database; that is NOT proof the live service lacks separately configured storage. Provider-backed routes lack application-level authentication in reviewed code; CORS is not usage enforcement. No paid users, real outside submissions or repeat-use traction have been established.

Added `tests/productionSmoke.mjs` and `.github/workflows/release-verification.yml` to make the public check repeatable. The script uses only native Node APIs and existing build dependencies; it writes an evidence JSON even on failure. Run from a clean checkout of the intended frontend release after npm ci. The workflow checks out production source separately from its checker, runs for changes to the checker and on manual dispatch, and uploads results. It performs three stateless analysis requests, never a saved-deal write. It does not test signed-in browser behavior. New workflow publication/CI is pending at this local record.

## 2026-09-11 — Scope evidence comparison improvement

The previous comparison noticed item changes but displayed only category, line price and latest provenance. A cost-neutral change to exclusions/specification could be invisible in the summary. Added a structured diff of description, quantity/unit/rate, basis, contractor, date and exact notes; shows previous/current passages, changed budget notes and optional monthly rent. Reordering item/object keys does not invent changes. Add/remove labels refer to itemization, not verified scope coverage.

Files: src/lib/revisionDiff.ts, src/components/RevisionComparison.tsx, tests/revisionDiff.test.ts, tests/browserFlow.mjs, PROJECT_STATE.md. No shared types, engine, saved records, snapshots, API or dependencies changed. Browser CI remains pinned to the already deployed backend contract; the parallel backend experiment changes no runtime behavior.

Local verification: 37 frontend tests PASS (29 existing + 8 meaningful evidence regressions), production build PASS (118 modules), same 10 pre-existing lint errors; no new lint errors. Extended browser regression saves a cost-neutral third revision, asserts both exclusion passages, unchanged modeled economics, unchanged prior record and mobile layout. That new browser run is pending publication/CI at this entry.

Frontend PR #62 contains the public checker, closeout record and this improvement; it is a draft for review, not merged or deployed. Full Quote Review + Missing Scope v1 remains unbuilt in the production UI. The backend branch contains an explicitly synthetic manual-review CLI experiment; real quote-pair validation and structured review persistence remain outstanding.
## Bid Impact v1 — implementation on a stacked draft branch, 2026-09-11

- Base: frontend PR #62 at `35e5014a52811d5490363e34ee08c94098dad890`. Main is still `0e56e784efbc41cc840c6bd1e1e18a6212eca92b`; no new merge or production deployment is claimed.
- Branch: `codex/bid-impact-v1`, intended to be reviewed against `codex/release-closeout-20260911`. Review/merge #62 before retargeting this work to main. Existing CI is enabled for the stacked PR's base branch.
- Quote entry: apply contractor/date only to selected lines. Converting allowances and replacing existing quote provenance require separate explicit confirmations. Amounts, IDs, notes and unselected sources remain intact. Categories stay editable, with suggestions matching the existing budget builder.
- Comparison: load the owner's quoted sibling revisions through existing `getDeals`. Compare exactly two options using their saved results. Both require a common baseline/owner, valid scope totals/provenance and matching recorded property/non-rehab assumptions, including the baseline. Missing historical inputs block comparison instead of receiving silent defaults.
- Cost display separates new/changed quoted lines, new/changed allowances, unchanged baseline lines, subtotal and contingency. Raw line source/date/descriptions/exclusions and budget notes remain visible. Missing category itemization is explicitly unknown coverage, not a zero price or proof of exclusion. Category synonyms are not inferred.
- Continue opens a selected saved bid through the existing Resume flow. Saving produces a child of that bid; it does not edit the baseline or other bids.
- Local validation: 58 frontend tests passed (37 prior + 6 stamping + 15 comparison). Production build passed with the existing CSS import warning. The browser flow now covers both quote options, explicit stamping consent, different-hold rejection, mobile comparison, selected-bid continuation and immutable earlier records. Its CI result must be checked at the published PR head before merge; no local Chrome executable is available here.
- No backend, shared types/API, frozen AnalyzeRequest, engine, authentication, snapshot capture, dependency or provider changes. Backend #19 remains a separate synthetic manual-review experiment.
- This is saved-budget comparison, not full Quote Review + Missing Scope persistence, document parsing or a scope-completeness guarantee. Unknown work is not priced by this view; full explicit coverage-resolution records remain future scope. No pilot enrollment, payment or customer validation is established. Signed-in production QA and live storage/backups/provider limits remain separate checks.

## Bid Impact review corrections — 2026-09-11

- Claude reviewed #62 at `35e5014` with no reported merge blockers and #63 at `8c3d49f` with two reproduced defects. On that original #63 head, GitHub confirms browser and test/build CI run `34561981765` succeeded. Reviewer access limits did not mean the run was absent. The passing original test did not exercise the baseline page or an unchanged allowance price; those gaps are now covered.
- D1: candidate discovery now uses an explicit baseline. The current version's quoted children take precedence, including when that baseline is itself a revision. Unquoted revisions with no bids retain their own baseline. A quoted version can explicitly start new bids from itself before any children exist. Parent and child resolution remains owner-scoped; a missing parent is not guessed. No baseline link is asserted before saved records load.
- D2: bulk conversion explicitly says quantities and prices carry over and must match the contractor quote. Item edits invalidate consent. A quote retaining a baseline allowance's line total is flagged and cannot qualify as a new quote line or unlock comparison until the user explicitly confirms that exact amount against its source/date. All such lines must be confirmed even when another quote price changed. A legitimate equal-price quote is allowed after confirmation; changing a price is not proof of provenance.
- Amount confirmations are temporary, bound to exact saved line/baseline identity and evidence. Unchecking, changing selections, refresh or reload resets them. They do not write saved data, authenticate documents or create durable quote-review records.
- Missing baseline assumptions now instruct the user to confirm inputs, save a new baseline and create both bids from that baseline; historical omissions cannot be repaired by editing an unrelated sibling.
- Exact fix files: `src/lib/bidComparison.ts`, `src/components/BidComparison.tsx`, `src/components/DealPage.tsx`, `src/lib/rehabScope.ts`, `src/components/RehabScopeEditor.tsx`, `tests/bidComparison.test.ts`, `tests/browserFlow.mjs`, `PROJECT_STATE.md`. No runtime/backend/shared-contract/authentication/dependency changes.
- Local unit validation: 67 tests passed (58 prior + 9 focused cases). Production build passed; lint remains at ten pre-existing errors in unchanged files, and the existing CSS import warning remains. Browser cases now include a revised baseline with seven holding months versus its parent's six, candidate discovery from both baseline and bid pages, equal-price review/reset behavior, explicit new-baseline selection and unchanged prior records. Fresh CI at the published correction head is required before merge; the successful original run does not validate these edits.
- #63 remains stacked on #62. The existing extra CI base-branch trigger is needed while stacked; remove it when retargeting to main, then verify the resulting PR base and checks. No merge or production deployment was performed. Full Quote Review and customer validation remain outstanding.


## Saved-deal read recovery - September 24, 2026 continuation

- Starting state freshly verified: frontend main `2adf36038856444d57225abf914a8b1fcecb4219` (#66), backend main `14a7dcedbe4ef2c914ea786122bdff88a2a5e35f` (#21). Render deployment `dep-daqunvqvcj2c739rm3dg` reports live. The September 24 master handoff supersedes earlier pending-release notes above.
- Public checks in this continuation: health HTTP 200 in approximately 5.0 and 5.5 seconds; stateless manual baseline analysis HTTP 200 in 4.8 seconds, correct production CORS, BUY / $34,900 profit / $155,600 max offer. These are individual observations from the execution environment, not measured browser cold starts or database idle/wake tests.
- Problem found in source: saved reads shared a 60-second fetch timeout, loading copy never explained a longer wait, and list/detail failures offered no retry. Render documents roughly one minute to spin up a free service (https://render.com/docs/free); this is a readiness risk, not proof a production user timed out.
- Scope: only saved GET requests receive a 120-second deadline covering headers and body. After eight seconds, list/detail loading explains the wait without asserting a cause. A failed load offers a user-triggered retry that obtains a fresh auth token. There is no automatic retry or change to save requests, analysis, contracts, calculation math, ownership, snapshots, providers, or dependencies.
- Local validation before publication: 67 unit tests pass; production build passes with the existing CSS import warning; targeted ESLint for the three changed source files passes. This does not claim the full lint baseline is clean. The browser regression adds delayed success, header/body timeout, authenticated user retry, 403 handling, mobile overflow, and unchanged-record assertions. New browser checks require CI at the published head because local Chrome is unavailable. Browser CI retains its existing backend #20 pin and isolated SQLite/auth fixtures; it does not test live Neon.
- Status: implemented locally for independent PR review; not merged, deployed or user-tested. Backup retention and restore remain unverified: no connected Neon settings access or production recovery drill was available. Signed-in idle/revision/bid checks remain user-deferred. No hosting upgrade, paid service, outreach, billing, or customer traction was created.

## Analyzer and save cold-start recovery - September 25, 2026

- Starting release: frontend PR #67 was independently approved by Claude at `d64dd4ac0af2622980125c156bc58cf8d731973f`, then merged as `7499658632e09e8ca99565462167061bfada55ec`. All 13 public production checks passed, including byte-for-byte JS/CSS matching; release evidence is recorded on #67. Backend remains #21 at `14a7dcedbe4ef2c914ea786122bdff88a2a5e35f`. These checks did not exercise signed-in Neon recovery.
- Remaining problem: manual analysis, draft finalization, URL drafting and save requests still had 60-second header-only deadlines and no delayed-request explanation. Merely opening the frontend does not prove that its backend is awake.
- This branch extends only those four requests to a 120-second deadline covering response bodies. There are no automatic retries. Each associated UI explains a long wait after eight seconds and clears the explanation when the request finishes or the UI unmounts. Analysis errors retain inputs for a user-triggered retry; both existing 422 missing-field response shapes remain supported.
- Save attempts lock before session-token retrieval to prevent rapid duplicate submissions. A timeout, network failure, server error or invalid success response is treated as an unconfirmed save, with a link to Saved Deals and no success claim or repeat-save button for that memo. A received 4xx rejection remains distinct. Starting a different analysis while token retrieval is pending prevents the obsolete save from being sent; late failures cannot overwrite a different memo's save status. No server idempotency or cross-tab duplicate prevention is claimed.
- Files: `src/lib/api.ts`, `src/App.tsx`, `tests/browserFlow.mjs`, `PROJECT_STATE.md`. No backend, schemas, calculation math, frozen snapshots, owner checks, provider paths, dependencies, hosting plans or paid calls changed.
- Local validation: production build and 67 existing unit tests pass; API lint and browser-script syntax pass. App.tsx retains its two existing explicit-any lint errors in the unchanged resume normalizer. The existing CSS import warning remains.
- New browser regressions cover slow successes, stalled headers and bodies, manual retries, 422 shapes, authenticated saves, delayed token retrieval, and committed saves whose confirmations are lost. They run with isolated SQLite and temporary test-only auth/network fixtures, never production accounts or a real listing fetch. Published-head CI is pending at this local entry; consult the PR for the exact head and CI result.
- Independent review and release of this new change remain pending. Signed-in production idle/revision/bid QA, actual Neon backup settings and restore, and provider usage budgets remain open. The Vargas invitation is drafted and the business contact verified; nothing was sent or scheduled, and no paying users or pilot enrollment are established.

## Review follow-up - September 27, 2026

- Claude approved PR #68 at `b82030ee4fbe1b3844890e1cd780da320c4f1c2f`, with a nonblocking recovery concern: navigating to Saved Deals could discard the unsaved analyzer form.
- The unconfirmed-save link now opens Saved Deals in a separate tab with `noopener noreferrer`, explicitly labels that behavior, and tells users to return and regenerate the memo before saving if their deal is absent. No request, save, calculation, snapshot or ownership logic changed.
- Updated the existing committed-save browser check to open the new tab, find the saved record, return to the original tab and verify its URL, rehab input and unconfirmed memo remain intact. Validation and independent review of the new head are pending; the prior approval does not cover this follow-up.

## Direct-route release blocker - September 27, 2026

- Claude approved the code at `8b0c7f3ec589d40df9013e7cb1003f539f122b6b` subject to verifying direct `/deals` navigation on Vercel. Both frontend CI jobs passed at that head (run `36335099308`), including new-tab preservation.
- Direct unauthenticated GET to production `/deals` returned HTTP 404 with Vercel `NOT_FOUND` on September 27 at 17:11 UTC. The prior 13-check release verification did not cover direct SPA routes. PR #68 is held, not merged.
- Added the SPA fallback rewrite from Vercel's official Vite documentation in `vercel.json`. The public release checker now requires `/deals` and `/deal/1` to return the HTML app shell with matching asset references. These requests do not authenticate or read saved records.
- The production checker is expected to fail against the old production deployment until the rewrite is reviewed and deployed. Local builds and Vite browser tests cannot establish Vercel rewrite behavior. Preview/live route verification and independent review of this new commit remain required; no production routing fix is claimed yet.


## September 27, 2026 — release and recovery evidence; saved-deal comparison build

- PR #68 was approved by Claude at `bbbf373f5293131c5e59880176280a24e08bde22`, merged as frontend main `6b000a820e907781d7cf35da0cfa48c8720c2a72`, and deployed. All 15 public production checks passed, including direct `/deals` and `/deal/1` app-shell routes and exact deployed asset hashes. These were public checks, not authenticated record reads. Earlier #68 held/pending entries are historical. Backend remains #21 at `14a7dce`.
- Gurminder's signed-in screenshots showed deal #1 with profit $34,900, max safe offer $155,600, BUY and confidence 88. On September 27 he created the manual Neon production snapshot at 18:43:52 UTC (expires never), used multi-step restore into a separate branch, and queried saved_deals ID 1 there. The screenshot of the restored JSON matches those four values. This verifies one snapshot restore and record inspection, not scheduled backups or a production failover. Migrate connections and settings was not part of the drill. Signed-in 20+ minute idle recovery and full revision/bid QA remain pending.
- User authorized another focused product improvement. Implemented side-by-side comparison of two or three selected saved versions in My Deals on `codex/saved-deal-comparison`. Selection is local to the mounted page, clears on reload, and uses the already-loaded owner-scoped records. It adds no requests or writes and does not persist a shortlist.
- Comparison shows saved offer/profit/verdict/ROI/project cost, original inputs, six timing/financing/cost/return assumptions, version/parent identity, date and expandable revision note. Differing and missing assumptions are flagged from exact finite saved values; missing values never receive defaults. No automatic ranking, winner, recalculation, combined portfolio total, new underwriting policy, contract, backend, dependency, or provider call. Existing detailed scope/revision and contractor bid comparisons remain intact.
- Seven new unit cases cover saved economics/order/immutability, missing legacy inputs, all six assumption differences, differences below display precision, malformed/nonfinite data, zero/negative/cents, and identity fallback. All 74 unit tests pass; production build passes with the existing CSS import warning; targeted lint and browser-script syntax pass. React review: pure derivation, event-driven selection, native labeled checkboxes, live selection count, keyboard-focusable scroll region, column/row headers; no effect-derived comparison state or extra fetching.
- Browser regression added to the existing isolated Chrome/API/SQLite workflow for exact saved figures, mismatched holding periods, two/three selection and cap, removing/clearing, keyboard access, mobile containment, reload reset, and no additional requests/writes. Local Chrome is unavailable; published-head CI and independent Claude review remain pending at this entry. Not merged or deployed.
- No investor messages sent or scheduled, paying users, or customer repeat-use validation. Vargas invitation is prepared; this feature is a product hypothesis, not evidence of demand.


## September 27, 2026 — sample offer visual and focused presentation changes

- PR #69 was independently approved at `4f6416915ca7d9a796058260d4fbb007eb3832b2`, merged as `811b1aa7b05b6a05659be3b3478b54f66a7d1f21`, and deployed. All 15 public production checks passed; exact JS/CSS bytes and direct SPA routes matched. CI run `36343597697` passed both jobs. These are separate from signed-in production QA, which remains pending.
- New branch `codex/sample-offer-visual`, based on that main, implements only three requested improvements: two labeled offer bars with purchase-price markers in the public fictional sample; a hero-level Analyze your own deal button using the existing Clerk signup modal action; and whole-dollar formatting in saved comparison while retaining two decimal places for fractional dollar values.
- The chart reads existing preset offers, keeps an unchanged zero-based scale across all three scenarios, and prints exact currency values plus a labeled purchase-price legend. Decorative bars are hidden from assistive technology; the existing live result region still announces scenario results. No new calculation policy, palette/panel redesign or animation is introduced.
- Local validation: 74 unit tests and production build pass; SampleDealDemo and saved comparison helper lint pass; browser-script syntax passes. Existing global lint errors and CSS import ordering warning remain. Browser assertions cover fixed rendered proportions, exact labels/markers, hero CTA placement/focus, mobile containment and the existing no-API/no-write sample guarantee. The isolated fixture does not exercise real Clerk signup. Published-head CI and independent Claude review are required before merge.
- No backend, API, schema, analysis math, sample preset, save/snapshot, ownership, dependency, storage, region or provider changes. Manual snapshot and isolated restore are already complete as recorded above. Outreach remains unsent and unscheduled; no investor repeat use or paying traction is claimed.


## September 27, 2026 — PR #70 independent review correction

- Claude approved `ff67eb5a9e0a34f458c8a54d8845e5c117064a2c`, with a recommended first-view correction: identical baseline bars hide the impact until a visitor clicks. That head passed CI run `36364779129`, including all 27 reported browser checks. Vercel preview built successfully but required sign-in for visual inspection; no sign-in was attempted.
- The sample now starts on A higher rehab quote, showing the original $155,600 and selected $139,000 against the $150,000 purchase marker immediately. Browser regression checks both first-load and reload defaults, then uses the keyboard to select the original estimate. Sample figures, chart scale, API and saved data are unchanged.
- The corrected head requires fresh CI and independent review before merge. User explicitly wants to continue building; a separate scoped visual design PR may follow, without conditioning work on outreach.


## September 27, 2026 — restrained accents and simplified panels

- User explicitly authorized continuing with the design work. Branch `codex/visual-hierarchy` is based on corrected PR #70 head `d385836515ef109104053d35d16ad08275adcadd`; #70 is not merged. Its corrected head passed both CI jobs in run `36365267925`. Review and merge #70 before this dependent change.
- Scope: presentation in App, AnalysisResult, SampleDealDemo, WorkflowRail, InvestorMemoPreview and shared index.css styles. Neutral section labels and static step markers; warm-white hero/offer emphasis; charcoal main/raised surfaces; fewer nested frames around inputs and memo assumptions; a muted amber sample warning with an explicit Review purchase price heading. Gold actions, selected sample state, focus indicators and existing semantic status colors are retained.
- Existing visual workflow remains presentational, not a guided onboarding flow. The memo's five-zone hierarchy, calculations, handlers, requests, inputs, sample presets, snapshots, saved data, ownership, schema and dependencies are unchanged. No new animation, decorative illustration or global selector override is added.
- Local 74 tests and production build pass. Focused component lint passes; the existing nine global lint errors and CSS import warning remain. Browser CI is required on the published design head. Local Vite starts, but the cloud browser cannot access its loopback address (ERR_BLOCKED_BY_CLIENT). The Vercel preview requires sign-in. No visual inspection or real-account authentication is claimed; CI screenshots and independent review remain necessary.


## September 28, 2026 — #70 merge and #71 visual review corrections

- Claude approved #70 at `d385836515ef109104053d35d16ad08275adcadd`. Rechecked head/base and successful exact-head CI `36365267925`, then merged as `63bbe5c348251f11e4f0563fa5375533a4533a16`. Public production verification follows deployment; consult PR #70 for the final evidence. Backend remains `14a7dce`.
- Claude reviewed #71 at `fa04609d67dd0ec9a675e1b0b707e6a0b24f9f1d`, rendered local desktop/mobile fixtures, and supplied screenshots. Codex recovered and visually inspected all three supplied PNGs. These are local fixtures, not signed-in production checks.
- Corrected the unselected sample controls with a subtle border/background and clearer hover styling so they look clickable. Restored the gold accent specifically on the public headline phrase See what changes it. Quieter offer numbers, neutral section labels and the labeled muted warning remain.
- Only two source class strings change in this follow-up: SampleDealDemo.tsx and App.tsx. No handlers, calculations, data, save/API or authentication changes. Fresh CI and exact-head re-review are required before merging #71; fa04609 approval does not cover this follow-up.

- Production verification for #70 completed: all 15 public checks passed from merge `63bbe5c`, starting 2026-09-28 13:28:55 UTC. Deployed asset bytes match; direct saved-deal routes serve the app shell. Codex visually inspected the live signed-out desktop sample and its higher-quote default. No authenticated production QA is implied.
- #71 follow-up `050f157` passed unit/build CI, but browser CI `36429003153` stopped on Chrome protocol error -32000, Inspected target navigated or closed, during a polling read around navigation. The existing bounded until helper now retries only that exact protocol error. Actions are never replayed; other errors still throw and a persistent navigation failure still times out. This test-only correction requires a new CI run and is included in the fresh review head.


## 2026-09-29 — My Deals presentation polish (pending review)

Approved seven-file scope: DealsPage, DealPage, App (copy only), BidComparison (copy only), lib/bidComparison (strings only), browserFlow and this document. Saved detail and analyzer copy now say Create revision; all bid guidance matches, while Continue with Bid B and router-state keys remain unchanged. Details wrap their header and expose the missing-input reason visibly. Parent links describe lineage. Notes preserve newlines, use two-line previews, and offer an accessible keyboard-operable toggle only when measured content overflows.

Validation: 74/74 unit tests and production build pass; lint remains at 9 pre-existing errors. Browser suite adds 2,000-character multiline notes, keyboard expansion/collapse, short-note no-toggle, descriptive parent labels, no-write checks and detail views with/without draft inputs at 1440/390 px. Local Chrome launch is blocked by the workspace socket sandbox, so verification ran in the existing GitHub browser CI. All 29 browser checks passed at code head `1028ebdc0b42162b2eef4429004564a18aaf2a7a` (run `36646389803`). Screenshots were downloaded and visually inspected: collapsed/expanded lists and details with/without inputs at 1440/390 px. Notes preserve line breaks and keyboard focus; unavailable copy wraps visibly. The existing table remains horizontally scrollable on mobile, with no page overflow. No application dependencies added.

Frozen: AnalyzeRequest, underwriting math, snapshots, saved data, ownership, API calls, save paths, types and lineage. No production auth changes. Browser mocks remain isolated fixtures. No merge until Claude approves the exact published head.

Release reconciliation: #71 and backend #22 are merged. The prior session reported 15/15 production smoke checks; this session independently rechecked the remote SHAs only. Usage caps limit admitted requests per process; reset on restart; not a spend ceiling. Provider dollar limits remain unverified.

Customer path remains open: no outreach sent. Data note must say lookup results are reused for 30 days and may remain in the database afterward. Billing entity, cancellation/access policy, support contact and deletion/export process/timeline still require operator decisions; no customer-facing promises or paid-access behavior added by this PR.


## 2026-09-30 — PR #72 review correction (pending re-review)

Claude requested changes at `e5ef6da`: the unlayered global anchor rule overrode the Create revision link's gold text. Earlier screenshot inspection missed that color mismatch. Corrected one class line in DealPage: `!text-[#E8C547]`, normal surface `--ff-raised`, hover surface `--ff-panel`. Built CSS confirms `color:#e8c547!important` and both token-based backgrounds. No global anchor CSS changes.

Validation on the correction: 74/74 unit tests, production build pass, lint unchanged at 9 errors. This is CSS-output verification, not a new computed-style browser inspection. Prior 29/29 browser evidence belongs to the previous head; new-head CI status is tracked on PR #72. Exact-head Claude re-review is required before merge.

Separate future scopes: move global anchor reset into the base layer with before/after renders; mobile saved-deal cards below sm; bounded revision notes in the detail comparison. None implemented here.


## 2026-09-30 — Mobile My Deals cards (pending review)

Approved three-file scope: DealsPage.tsx, browserFlow.mjs and this document. Cards below sm expose labeled metrics and 44px action/compare tap areas; the desktop table remains. Both layouts share selectedIds, existing RevisionNote, formatting helpers, identity/parent wording and actions/router state. API, save/type files, math, snapshots, saved data and ownership remain untouched. No dependencies added.

Browser helpers now select visible controls by nonzero bounds and computed display/visibility. Pointer tests scroll the chosen control into view, check horizontal bounds and hit-testing, then send actual pointer events. Tests cover both resize directions for shared selection, visible metric labels/ROI disclaimer, tap sizes, multiline notes, both actions at 390/1440, no-input read fixtures and unchanged saved records. Initial local validation: 74/74 unit tests, build pass, lint unchanged at 9 errors. Browser CI passed 31/31 checks at code head `7702c1f5e244392fa1694b23b872053d6d2e0b77`, run `36736288649`. Downloaded artifacts and inspected 390/1440 screenshots, including collapsed/expanded long notes, CONDITIONAL verdicts, parent labels, no-input cards and the comparison panel. Mobile actions are visible and gold; no page overflow. Local Chrome remains blocked by workspace socket restrictions, so these renders came from CI.

Confirmed next follow-up: SavedDealComparison still scrolls sideways at 390px (580px content in a 218px viewport); its component is unchanged. Global anchor-layer correction and bounded detail-page revision notes remain separate scopes. No merge before Claude approves the final exact head.


## 2026-10-01 — Saved-deal action clarity (pending review)

Approved three-file scope: DealsPage.tsx, browserFlow.mjs, PROJECT_STATE.md. canCreateRevision applies precisely the analyzer guard: a truthy object containing purchase_price. Both list layouts replace rejected drafts' revision link with nonfocusable plain text, "Create revision (unavailable: no saved inputs)"; Open stays active. Card action text is centered. Cards derive "Compare version #N" from their wrapping label; the desktop input uses that identical aria-label. Existing old selectors have been updated and the visible-control helper also resolves native input labels.

Tests reuse the isolated null-draft read fixture at 390/1440; add missing-property object, string and array cases, plus purchase_price present with null value to prevent stricter-than-analyzer validation. They check visible noninteractive reasons, absence of revision links, working Open, existing valid-draft revision flows and identical saved records. Local validation: 74/74 unit tests and build pass; lint stays at 9 existing errors. Browser CI passed 32/32 checks at code head `b6cd34749b51af08aa561576b2f109387cba7af4`, run `36936070167`. Downloaded and inspected CI screenshots at 390/1440: unavailable reasons are visible beside active Open actions; normal mobile actions are centered and compare labels match. Local Chrome remains blocked by workspace socket restrictions, so renders came from CI.

Explicit follow-up: DealPage.tsx still uses the looser `draft ?` check. Align it in a separately scoped change; not edited here. API, save/type files, math, snapshots, ownership, router-state keys and dependencies remain unchanged. No merge before exact-head Claude approval.


## 2026-10-02 - Link base layer (#75 merged)

At the start of #75, frontend main was 86d8618123b3fcf117be117917968ca35489ba3f (#74), tree-identical to Claude-approved bfc8c3d4b279364fb7fce3bf67967163568303e1. Production checks passed 15/15; signed-in phone verification remains open. Backend remains e4a4b2016f6187af6ffc8c3f363bf4a4dc429462.

Approved four-file scope on codex/link-base-layer: src/index.css, src/components/DealPage.tsx (class only), tests/browserFlow.mjs, this document. Existing a and a:hover declarations are wrapped unchanged in @layer base; gold important overrides stay. DealPage back link changes white/40 to white/60 to avoid a contrast regression. Deliberate visible change: View saved version after saving now renders emerald-400 (emerald-300 on hover) as its existing success styling specifies.

Browser checks cover computed desktop action colors and hover, parent and amber baseline underlines, unchanged gold mobile/detail actions, and white/60 back navigation. Paired renders restore the exact old CSS and back-link class temporarily on identical fixtures, then remove them, for public sample, My Deals, detail and saved analyzer at 390/1440. Visible-link contrast is checked against composited ancestor background colors. Validation: CI 74/74 unit tests, 33/33 browser checks and build pass at code head `ea2bc5dfbb3df8a40792045156f0530c32e7f01b`, run `37021655925`; local lint remains at 9 existing errors. Downloaded and inspected all eight before/after pairs, including detailed crops. Public sample layout stays stable, table actions dim as intended, parent underlines return, gold actions retain their color, and the saved success link turns emerald. Existing font-weight utilities also take effect (notably logo and detail action). No additional failing link contrast found on these fixtures. Desktop actions measured about 5.17:1; parent links about 6.81:1.

Harness notes: full-page captures/mobile emulation reset headless pointer capability. Desktop hover now runs in a fresh real page target with explicit Chrome pointer launch settings, requiring hover capability and checking computed color after a real pointer move. The resize-selection test waits for the click state before resizing. Earlier CI failures were these harness conditions, not a relaxed color expectation. Paired baseline images use temporary prior CSS/class restoration, not a separate old-build run.

No API, math, save, type, snapshot, ownership, router-state or dependency changes. Date-cell wrapping, detail guard, mobile comparison and bounded detail revision notes were excluded from #75. Claude approved final head ab9e043bff009c04d72cbde092bd19e33809a5da, final-head CI 37022250162 passed, and #75 merged as 232eec4975c4de5ce5946b1073f5650a5abefdcd. Production 15/15 and tree identity are recorded above.


## 2026-10-02 - Desktop table clarity (#76 merged)

Claude approved the three-file plan with desktop action underlines and a 768px check. Only src/components/DealsPage.tsx, tests/browserFlow.mjs and this file change. Desktop date cells use whitespace-nowrap. Working Open/Create revision links use white/70 with an underline, white/30 decoration and 2px underline offset; hover uses white/80 and white/60 decoration. Unavailable text stays plain white/60; mobile gold buttons stay unchanged.

Browser checks cover both desktop links at rest and real-pointer hover, unavailable text without decoration, and a fixed Sep 28, 2026 read fixture with an unavailable row at 390/768/1440. Date checks measure actual rendered line boxes. The tablet wrapper's client/scroll widths are logged and both scroll positions captured; wrapper scrolling is a product observation, not an automatic failure. Existing Open/revision, restored-input and saved-record integrity checks remain. Fixtures modify isolated read responses only. The existing #75 CSS-restoration render pairs remain historical-style comparisons, not a separate old build or a before/after comparison for this change.

Local 74/74 unit tests (test-isolation=none in this sandbox) and production build pass; lint remains at 9 existing errors. Initial code-head CI 37036456478 at 0ddee8969dd9a12cf1f21f5594e0723c8f92e0ab passed 74 unit tests, 34 browser checks and build. Downloaded and inspected 390/768/1440 list and public sample renders. At 1440 the table fits (950px content/viewport); at 768 it scrolls inside its wrapper (889px content/615px viewport), with no page overflow and a one-line date. Both tablet scroll positions were inspected. Retaining this scroll is a product decision for Gurminder; no breakpoint change is bundled. A follow-up expands real-pointer coverage to unavailable text at rest and hover, scoped to the visible desktop row; final-head CI is recorded in the PR and handoff. This workspace lacks installed Chrome; browser validation and renders will use existing CI (backend remains pinned to #20). No changes to APIs, math, snapshots, saved records, ownership, router-state keys, dependencies or backend. Claude approved final head e0636791ab888cb252344b70c365e3390cffc34c; CI 37037820044 passed 74 unit/34 browser checks/build, and merge/production verification are recorded above. Owner spending controls, phone check and Vargas invitation remain unconfirmed; existing outreach drafts and pilot-term decisions are unchanged.


## 2026-10-02 - Tablet cards (initial #77 attempt; superseded by xl amendment below)

Claude approved this amended three-file scope: src/components/DealsPage.tsx, tests/browserFlow.mjs and PROJECT_STATE.md. Three class-only product edits move card visibility and table visibility from sm to lg, and shared address truncation from sm:truncate to lg:truncate. Cards remain one column below 1024px; the table starts at 1024px. No two-column layout, detail guard, comparison overflow or detail-note changes are included.

A long-address read fixture uses the existing isolated draft/date fixture pattern. Browser assertions cover the full multiline address without ellipsis on cards at 390/768/1023, actual table ellipsis with the full title at 1024/1440, one-line dates and table container fit at 1024/1440, selection preservation across 1023/1024 both directions, actual Open/revision navigation at all five widths, unavailable states and unchanged saved records. Inspect the single-column 1023px cards for sparse metrics; report the appearance without expanding scope.

Independent prior-release evidence (Claude review supplied by Gurminder): Claude ran 34/34 browser checks at #76 head e063679 against backend e4a4b20 using Python 3.11, Chromium 1194 and Node 22.22. He also reports 74 unit tests/build passing and the same nine lint errors, and verified #76 merge parents/tree. This differs from GitHub CI, which uses Node 24 and backend #20; CI's pin remains unchanged. Codex production verification is separate evidence.

Local validation: 74/74 unit tests (test-isolation=none in this sandbox), production build and browser-script syntax pass; lint remains at nine existing errors. CI run 37043765507 at code head 0dc35c63572a72b208a1d43984811d33fcb5efda passed 74 unit tests and build, but the browser suite failed the new 1024px table-fit assertion: content 949px, container 871px. The date remained one rendered line and address truncation/title assertions passed. Full browser completion and the later 1440px fixture assertions were not reached. No 34/34 pass is claimed for this change. The existing root padding plus page/panel padding and the vertical scrollbar reduce available width; the planned 950px assumption at 1024 was incorrect. The fit assertion remains intact.

Downloaded and inspected CI renders at 390/768/1023 and the 1024 failure. The long address wraps fully into three lines at 768 and two at 1023. Actions remain visible on cards. At 1023, metrics are spread across a wide single column with considerable empty space, but the labels and actions remain clear; no card-grid change was made. At 1024, the table clips Create revision at the right edge, so this is a real usability issue, not a test-only failure. Selection across 1023/1024 and valid Open/revision pointer flows at all five widths had passed before the failure.

Proposed plan amendment, not implemented: use xl (1280px) for all three breakpoint classes; keep 1024px in card coverage, add selection/visibility boundary checks at 1279/1280, and require table fit/date-nowrap/address-truncation at 1280/1440. Retain 390/768/1023 coverage. Same three files and no global padding/layout change. This needs Claude plan review because the approved breakpoint was explicitly 1024px. PR #77 remains draft and unmerged. No new dependencies or backend/API/math/type/snapshot/ownership/router-state/saved-data changes. Final exact-head Claude approval remains required before merge. This scope does not complete owner spending controls, phone QA or outreach.


## 2026-10-02 - Tablet cards: xl amendment approved

Claude approved cards below 1280px and table/address truncation from 1280px, still only three class swaps against main in DealsPage.tsx. Page padding, container widths, card grid and cell padding stay unchanged. The earlier 1024px fit failure remains valid historical evidence, not an accepted overflow or a weakened assertion.

Browser coverage retains 390/768/1023/1024 and adds 1279/1280. Selection crosses 1279/1280 both directions; long card addresses wrap fully, table addresses truncate with full title, and one-line dates/table fit are required at 1280/1440. A separate read-only 1280px fixture logs a CONDITIONAL row with -$123,456 profit and $1,234,567 max offer, including container/content widths, overflow pixels and left/right renders. Its overflow is observational, not a failing assertion. Saved-record integrity checks remain. Amended local validation: 74/74 unit tests, build and browser-script syntax pass; lint remains at nine existing errors. CI 37047563771 passed at code head e00182addef9e3308cf4e2460446f81cb04d7af3: 74/74 unit tests, 34/34 browser checks and build. Downloaded and inspected all seven list widths plus both worst-case scroll positions. Card addresses wrap into three lines at 768 and two at 1023/1024/1279. The wide cards remain spacious but readable, with visible actions; no grid change. At 1280 and 1440, the standard fixture measures 950px content/950px container, dates stay on one line and addresses truncate with the full title.

The worst-case row renders CONDITIONAL, $-123,456 profit (existing formatting) and $1,234,567 max offer. At 1280 its content is 983px inside a 950px container: 33px internal overflow, page width 1265px versus 1280px viewport. The right-edge unavailable label is clipped until scrolling; both scroll positions were inspected. This is observational evidence, not a failing assertion, and any cell-padding fix needs a separate scope. Saved records remained unchanged. Final documentation-inclusive head CI is tracked in PR #77 to avoid recursive status commits; Claude must approve that final exact head before merge. No new handoff was created.


## 2026-10-02 - #77 released; initial detail draft guard scope (amended below)

#77 merge, exact-head CI and Codex production 15/15 are recorded above. Claude independently verified the merge parents/tree and reports 74/74 unit tests, build, unchanged nine lint errors and 34/34 browser checks against backend e4a4b20. Claude's sandbox can't load Google Fonts; CI widths are authoritative. His worst-case row measured 0px with fallback fonts versus CI's 33px with the real fonts. This affects exact widths, not his behavior/logic verification. No signed-in production verification is claimed.

Approved scope: src/components/DealPage.tsx, tests/browserFlow.mjs and PROJECT_STATE.md. A local canCreateRevision(deal) duplicates the exact list guard: !!incoming && typeof incoming === "object" && "purchase_price" in incoming. Only the detail button condition uses it. The draft variable, PDF metadata/defaults, source label, router-state payload and saved records remain unchanged. No shared-helper extraction or fourth file.

The isolated list/detail read fixture shares a mode-to-draft mapping. At 390/1440, null, empty object, string and array show nonfocusable unavailable text while PDF summary/report controls still render. A purchase_price:null object is accepted and resumes with a blank price and saved scope; a valid draft resumes unchanged. Tests check exact router-state inputs, saved-record equality and absence of API write requests. Local validation: 74/74 unit tests, build and browser-script syntax pass; lint remains at nine existing errors. Browser CI/render inspection pending. No dependencies, backend/API/math/type/snapshot/ownership changes. No merge before Claude approval of the final exact head.

Next order remains mobile comparison overflow, then detail notes. Separate follow-ups: 33px worst-case desktop table overflow (pr-4 to pr-3 alone may be insufficient); negative-money formatting ($-123,456); then the unguarded Continue with Bid link in BidComparison.tsx. None is included in this change. Existing customer drafts and unresolved payment terms remain intact.


## 2026-10-02 - #78 initial browser blocker (resolved by amendment below)

At code head b99d0fd9b509b98d5872bae15c51a77121d1d8c6, CI 37056045085 passed 74 unit tests and build, then failed the new 390px purchase_price:null detail-to-analyzer restoration check. Null, empty object, string and array detail cases had already passed their unavailable-state, PDF-summary, record-integrity and no-write checks at 390. The valid-draft and 1440 detail cases were not reached; no full browser pass is claimed. The failure render shows an empty root after clicking the available revision link.

Source inspection identifies an existing unguarded render read in App.tsx at the RehabScopeEditor budget prop: draft.rehab_budget.value ?? 0. The exact accepted fixture {purchase_price:null} has no rehab_budget; the resume path preserves that absence. Other input displays already use optional chaining. This predates #78 and cannot be fixed in the approved three-file scope. The test and exact presence guard are retained; the fixture was not padded with extra fields to hide the problem.

Proposed amendment for Claude review, not implemented: add src/App.tsx as a fourth file and change only that budget prop to draft.rehab_budget?.value ?? 0, matching the surrounding safe reads and existing zero fallback. Keep draft normalization, validation, math, state keys and all other analyzer behavior unchanged. Re-run the complete suite and inspect blank-price restoration at both widths. The already-scoped DealPage.tsx, browserFlow.mjs and PROJECT_STATE.md remain as approved. PR #78 stays draft and unmerged pending amendment approval, successful validation and final exact-head review.


## 2026-10-02 - #78 null-field normalization amendment approved

Claude approved src/App.tsx as the fourth file, changing the cause rather than the individual render read. In the resume cleanup, fixDp maps only null/undefined to {value:null,confidence:"MISSING",source:null}. Existing object confidence handling and other non-object values pass through as before. The proposed line-941 optional-chain edit was not applied. Snapshot code, math, request format, detail draft/PDF defaults, router-state keys and saved data are unchanged. This addresses an existing analyzer crash found by the new test, including later blank-rent reads during Analyze.

The purchase_price:null case now continues through Analyze at 390/1440: fill price/ARV, populate rehab by editing its restored itemized scope (the total is intentionally read-only), leave rent blank, require a memo with no error text, and do not save. API-method assertions allow exactly the explicit stateless finalize-and-analyze POST for that case and no other writes; saved records stay identical. The test captures router payload at pushState because the existing analyzer clears it after consuming it. All earlier malformed/valid detail cases remain. Local validation: 74/74 unit tests, build and browser-script syntax pass; lint remains at nine existing errors. Code head 44b7cc05aca321362c76a49483c252c3a69b396b passed CI 37058907425: 74/74 unit tests, 34/34 browser checks and build, using the existing CI backend #20 pin. Downloaded and inspected 390/1440 renders: unavailable states and PDF summary controls remain visible, the minimal draft restores blank fields with the saved scope, and price/ARV/rehab inputs produce a memo with blank rent and no error. The tests verify unchanged saved records and only the expected stateless analysis POST in each minimal-draft case; no save occurs. PDF download itself was not exercised. Final documentation-inclusive head and its CI are tracked on PR #78 to avoid recursive status commits; final exact-head Claude approval remains required before merge. No new handoff was created.
