# Upgrade Patch Plan: `us-statutory-calculators-mcp` (2026 -> 2027)

Read-only audit of `D:\work\GitHub\us-statutory-calculators-mcp` identifying every file, line, and hardcoded value that needs updating to move from 2026 (`v1.0.0`) to 2027 (`v1.1.0` or `v2.0.0`). No files in the original repository were modified.

---

## 1. `package.json`
- **Line 3:** `"version": "1.0.0"` -> bump to `"1.1.0"` (or `"2.0.0"` if you change tool input/output shapes).
- **Line 4:** `"description": "Deterministic 2026 US Statutory Calculators..."` -> change `2026` to `2027`.
- **Lines 10–14:** No dependency changes required unless bumping `@modelcontextprotocol/sdk`.

## 2. `src/index.ts`
- **Line 8:** `version: "1.0.0"` inside `new McpServer({ name, version })` -> match `package.json`.
- **Lines 15–28 (`STATE_DOC_FEE_CAPS`):** Currently only defines 12 states, and several caps are outdated against `auto_50states_2027.json`:
  - `OR`: `115` -> `250`
  - `TX`: `cap: 150, avg: 150` -> `cap: null` (safe-harbor soft cap `$225` in `auto_50states_2027.json`)
  - `MN`: `125` -> `350`
  - `PA`: `422` -> `490`
  - `IL`: `347` -> `391.6`
  - Missing strict-cap states from `auto_50states_2027.json`: `AR` (`129`), `IA` (`180`), `WA` (`200`), `MI` (`280`), `RI` (`400`), `OH` (`412`), `MS` (`425`), `LA` (`436`), `MO` (`620.79`), `MD` (`800`).
  - Also consider importing `safe_harbor_soft_caps` (`TX: 225`, `SC: 225`, `IN: 261.72`) and warning accurately instead of hardcoding `cap: 150` for `TX`.
- **Lines 30–34 (`STATE_SALES_TAX_RATES`):** Currently only defines 15 states; defaults all others to `0.06`. Populate all 51 jurisdictions from `auto_50states_2027.json` (`data[].state_sales_tax_pct / 100`). Note `GA` is `0.07` (currently `0.04`) and `LA` is `0.05` (currently defaulted to `0.06`).
- **Line 47 (`calculate_dealer_otd_trap` taxable base):** `const taxableBase = Math.max(0, vehicle_price - trade_in_value + dealer_doc_fee + additional_dealer_add_ons);` assumes every state gives full trade-in credit. Add a `trade_in_tax_credit` lookup from `auto_50states_2027.json` so `CA`, `VA`, and `DC` (`"none"`) do **not** deduct `trade_in_value` from the taxable base, and note partial credit rules for `MI`, `OH`, and `KY`.
- **Line 168 (`audit_fincen_boi_exemption`):** `const statutoryDailyPenalty = 591; // 2024-2026 inflation-adjusted rate under Corporate Transparency Act` — verify the 2027 FinCEN inflation-adjusted daily civil penalty before release and update both the numeric constant and inline comment.
- **Line 342 (`STATE_DEPOSIT_RULES`):** Currently covers 9 states (`CA`, `NY`, `TX`, `FL`, `IL`, `PA`, `WA`, `NJ`, `MA`). Expand to all 51 jurisdictions once 2027 deposit amendments are verified (cross-check against `us-statutory-deadlines-2026/data/security_deposit_deadlines_2026.json` as baseline).
- **Line 51 (`calculate_dealer_otd_trap` fallback `avg: 450`):** Keep or refine per-state averages if you want dealer junk-fee warnings to reflect 2027 dealer averages.

## 3. `README.md`
- **Line 7:** `deterministic 2026 US statutory calculations` -> `2027`.
- **Line 17:** `$591/Day Civil Shields` -> update if the 2027 FinCEN inflation-adjusted penalty changes.
- **Line 128:** `MIT License © 2026 Matrix LegalTech Consortium & FiscTalk.` -> `© 2026–2027` (or `2027`).
- **Tool count / table (lines 13–22):** If you add a new 2027 federal benchmark tool (e.g., `get_2027_federal_tax_payroll_benchmarks` reading from `benchmarks-2027.json` for `$192,300` SS cap, `$25,500` 401(k), `$16,600`/`$33,200` standard deduction, `$15.48M` estate exemption), add a row here and a subsection under `Detailed Tool Capabilities`.

## 4. Build Artifacts (`dist/`)
- **`dist/index.js` and `dist/index.d.ts`:** Rebuilt automatically by `npm run build` (`tsc`) after editing `src/index.ts`. Do not hand-edit `dist/`.

## 5. Verification Checklist Before Publishing `us-statutory-calculators-mcp`
1. Cross-check `statutoryDailyPenalty` for 2027 FinCEN BOI inflation adjustment (and any post-2026 CTA litigation/rulemaking updates).
2. Confirm `calculate_dealer_otd_trap` handles `trade_in_tax_credit: "none"` (`CA`, `VA`, `DC`) and updated doc fee caps (`OR: 250`, `MN: 350`, `PA: 490`, `IL: 391.6`).
3. Run `npm run build` and verify stdio tool responses for at least `CA`, `TX`, `OR`, `GA`, and `DC` on `calculate_dealer_otd_trap`.
4. Confirm `smithery.yaml` still matches `dist/index.js` (no path change needed).
