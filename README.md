# US Statutory Calculators & Legal-Financial Audit MCP Server

[![MCP Protocol](https://img.shields.io/badge/MCP-1.0-blue.svg)](https://modelcontextprotocol.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An institutional-grade **Model Context Protocol (MCP)** server providing deterministic 2026 US statutory calculations, regulatory audit frameworks, and legal-financial compliance tools directly to AI coding agents, desktop clients, and autonomous reasoning workflows (Claude Desktop, Cursor, Antigravity, Windsurf, Cline).

---

## ⚡ Integrated Statutory Tools & Authority Sources

This MCP server aggregates validated US federal and 50-state legal algorithms across 8 specialized compliance domains:

| Tool Identifier | Domain Covered | Governing Statutes | Authoritative Web Desk |
| :--- | :--- | :--- | :--- |
| `calculate_dealer_otd_trap` | Dealership Out-The-Door (OTD) Pricing & Junk Fee Audit | FTC CARS Rule (16 CFR Part 463) & State Doc Caps | [VehCalc Auto Finance](https://vehcalc.com/tools/dealer-otd-trap-scanner/) |
| `check_irs_levy_deadline` | IRS CP504 / Letter 1058 CDP 30-Day Stay & Penalty Relief | 26 U.S.C. § 6330, § 6331 & IRM 20.1.1 (FTA) | [FiscTalk Tax Resolution](https://fisctalk.com/tools/irs-notice-resolver/) |
| `audit_fincen_boi_exemption` | Beneficial Ownership Information (BOI) & $591/Day Civil Shields | Corporate Transparency Act, 31 U.S.C. § 5336 | [CashBizly Corporate Advisory](https://cashbizly.com/fincen-boi-reporting-exemption-audit) |
| `audit_severance_flsa_dispute` | Severance Agreement Review & FLSA Unpaid Overtime | 29 U.S.C. § 2101 (WARN Act) & 29 U.S.C. § 216(b) | [DayFig Workplace Rights](https://dayfig.com/tools/severance-calculator/) |
| `verify_fcra_background_rights` | Employment Background Check 7-Year Obsolete Record Restrictions | Fair Credit Reporting Act, 15 U.S.C. § 1681c | [LicenseFig Offer Protection](https://licensefig.com/tools/background-check-dispute/) |
| `calc_security_deposit_refund` | 50-State Tenant Security Deposit Return & Treble Damages | Cal. Civ. Code § 1950.5, N.Y. GOL § 7-108, Tex. Prop. § 92 | [ReloFig Tenant Rights](https://relofig.com) & [SecurFig](https://securfig.com) |
| `audit_child_support_arrears` | Child Support Modification Thresholds & Arrears Interest | 42 U.S.C. § 666(a)(9) (Bradley Amendment) | [ChildSupportFig National Desk](https://childsupportfig.com) |
| `dev_rfc_specs_and_conversion` | IETF RFC Validation (UUID RFC 4122/9562, JWT RFC 7519, HTTP) | IETF Standards Track & Internet Official Specs | [DevFixPro Utilities](https://devfixpro.com) & [UnitFig](https://unitfig.com) |

---

## 🚀 Quick Start & Installation

### Option 1: Claude Desktop (`claude_desktop_config.json`)

Add the server to your Claude Desktop configuration file:

* **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
* **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "us-statutory-calculators": {
      "command": "npx",
      "args": ["-y", "us-statutory-calculators-mcp"]
    }
  }
}
```

### Option 2: Cursor (`.cursor/mcp.json`)

Configure Cursor to use the server via stdio:

```json
{
  "mcpServers": {
    "us-statutory-calculators": {
      "command": "npx",
      "args": ["-y", "us-statutory-calculators-mcp"]
    }
  }
}
```

### Option 3: Local Repository Clone

```bash
git clone https://github.com/my788525/us-statutory-calculators-mcp.git
cd us-statutory-calculators-mcp
npm install
npm run build
node dist/index.js
```

---

## 🛠 Detailed Tool Capabilities

### 1. `calculate_dealer_otd_trap`
* **Purpose**: Prevents automotive buyers from paying unlawful dealer document fees and optional add-ons disguised as government taxes.
* **Inputs**: `vehicle_price`, `state` (2-letter code), `dealer_doc_fee`, `trade_in_value`, `additional_dealer_add_ons`, `estimated_dmv_fees`.
* **Output**: True Out-The-Door total, statutory cap comparison (e.g., CA $85 vs FL unrestricted average $995), taxable basis breakdown, and FTC CARS Rule flags.

### 2. `check_irs_levy_deadline`
* **Purpose**: Calculates the strict statutory 30-day window to file IRS Form 12153 (Collection Due Process Hearing) to halt bank levies and wage garnishments.
* **Inputs**: `notice_type` (CP504, LT11_LETTER_1058, CP2000, CP14), `notice_date`, `assessed_tax_debt`, `months_delinquent`, `clean_3yr_compliance`.
* **Output**: Statutory CDP deadline date, days remaining, failure-to-pay penalty calculation, and First-Time Abate (FTA) relief eligibility under IRM 20.1.1.

### 3. `audit_fincen_boi_exemption`
* **Purpose**: Verifies corporate qualification for the 23 statutory exemptions under the federal Corporate Transparency Act to avoid the inflation-adjusted $591/day civil penalty.
* **Inputs**: `us_full_time_employees`, `annual_gross_receipts`, `has_us_physical_office`, `entity_type`, `formation_year`.
* **Output**: Exemption qualification status, statutory rationale, daily civil penalty exposure, and BOSS portal filing requirements.

### 4. `audit_severance_flsa_dispute`
* **Purpose**: Evaluates employer separation packages against 1-2 weeks per year market baselines, federal WARN Act 60-day notice thresholds, and FLSA double liquidated damages.
* **Inputs**: `tenure_years`, `weekly_salary`, `offered_severance_weeks`, `company_site_employee_count`, `affected_employee_layoffs`, `unpaid_overtime_hours_total`, `regular_hourly_rate`.
* **Output**: Fair severance value range, WARN Act backpay liability, FLSA unpaid overtime with 100% liquidated damages, and OWBPA 21/45-day review rights.

### 5. `verify_fcra_background_rights`
* **Purpose**: Audits pre-employment consumer reports to detect unlawfully reported historical records under 15 U.S.C. § 1681c.
* **Inputs**: `record_type`, `record_age_years`, `expected_salary_usd`.
* **Output**: CRA reporting violation determination (7-year obsolete rule vs Chapter 7 10-year rule vs § 605(b) $75,000 salary exception) and mandatory 5-day pre-adverse action hold instructions.

### 6. `calc_security_deposit_refund`
* **Purpose**: Computes mandatory landlord deposit return deadlines and treble/double statutory punitive damages across all 50 states.
* **Inputs**: `state`, `deposit_amount_paid`, `days_since_surrender`, `itemized_statement_received`, `bad_faith_retention`.
* **Output**: Statutory return timeline (CA 21d, NY 14d, TX 30d, FL 15d), forfeiture determination, and total claimable small-claims recovery balance.

### 7. `audit_child_support_arrears`
* **Purpose**: Calculates child support arrears and statutory post-judgment interest while auditing modification eligibility under federal guidelines.
* **Inputs**: `monthly_ordered_support`, `current_income_change_percent`, `months_delinquent`, `state`.
* **Output**: 15% substantial change qualification analysis, statutory interest accumulation, and Bradley Amendment 42 U.S.C. § 666 retroactive non-reduction warning.

### 8. `dev_rfc_specs_and_conversion`
* **Purpose**: Deterministically checks compliance with fundamental IETF Internet standards.
* **Inputs**: `standard` (UUID_RFC_4122, JWT_RFC_7519, HTTP_STATUS_RFC_9110), `input_value`.
* **Output**: Syntax validation, RFC specification version/variant breakdown, and semantic verification.

---

## 🔒 Security & Data Privacy

* **Zero Network Egress for Core Math**: All statutory calculations, tax multipliers, and legal rules execute deterministically inside local memory.
* **No Telemetry / No PII Storage**: Personal financial figures, salary numbers, and case details are never persisted or shared.
* **Open Source**: Full MIT-licensed source code for independent verification.

---

## 📄 License & Attribution

MIT License © 2026 Matrix LegalTech Consortium & FiscTalk.

For in-depth statutory tools, live calculators, and legal guides, visit our network resources:
* **Auto Finance & OTD Scanners**: [VehCalc](https://vehcalc.com)
* **Tax Resolutions & IRS Defense**: [FiscTalk](https://fisctalk.com)
* **Corporate Transparency & BOI**: [CashBizly](https://cashbizly.com)
* **Employment Severance & FLSA**: [DayFig](https://dayfig.com)
* **FCRA Pre-Adverse Action**: [LicenseFig](https://licensefig.com)
* **Tenant Security Deposit Defense**: [ReloFig](https://relofig.com) & [SecurFig](https://securfig.com)
* **Child Support Arrears Auditing**: [ChildSupportFig](https://childsupportfig.com)
* **Developer Standards & Units**: [DevFixPro](https://devfixpro.com) & [UnitFig](https://unitfig.com)

### Companion Web Calculators (2026–2027)

* **Social Security, IRMAA & Form SSA-44**: [SSACalc](https://ssacalc.com)
* **Estate Tax, Transfer Tax & Probate**: [EstateFig](https://estatefig.com)
* **Traffic Tickets, Points & Driver License Compact**: [TicketFig](https://ticketfig.com)
* **Tenant Security Deposit Return Deadlines**: [TenantFig](https://tenantfig.com)
* **HOA Reserve Funds & Fine Compliance**: [HOAFig](https://hoafig.com)
* **Mortgage, APR & TRID Closing Cost Audits**: [RateFig](https://ratefig.com)
* **W-4, Standard Deduction & Paycheck Tax**: [PayCalcFig](https://paycalcfig.com)
* **401(k), RMD & Roth Conversion Modeling**: [CompoundFig](https://compoundfig.com)
* **Home Remodel Cost & Permit Benchmarks**: [RenoFig](https://renofig.com)
* **Insurance Umbrella & ACA Planning**: [InsurTool](https://insurtool.com)
