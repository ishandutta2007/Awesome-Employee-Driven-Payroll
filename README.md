# Awesome-Employee-Driven-Payroll

## Top Employee-Driven Payroll Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employee-Verified Payroll, Pre-Payday Error Resolution & Self-Hosted Payroll Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Employee-Driven Payroll**. These tools shift payroll verification from HR to employees—covering everything from Paycom's Beti, which guides workers to review and approve their pay before submission, to open-source HRMS platforms that give employees self-service access to payslips, leave, and personal data.

**Examples** include Paycom Beti, Gusto, Rippling, Paylocity, ADP Workforce Now, Dayforce, Deel, Paycor, UKG Ready, and OnPay (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted payroll with employee self-service, open-source HRMS platforms, and community-driven payroll engines—ideal for organizations seeking data sovereignty, avoiding per-employee-per-month SaaS fees that compound across headcount, and maintaining full control over payroll data. The open-source landscape is genuinely functional: **Frappe HR** provides a complete HRMS with payroll, taxation, and employee self-service , **Horilla** offers a flat-cost self-hosted HRMS with payroll and ESS , and **JantaHR** delivers India-specific statutory payroll with employee self-service on web and Android .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[ADP Workforce Now](https://www.adp.com/)** | Enterprise HCM with payroll and ESS. Positioned for organizations wanting ADP's payroll infrastructure with employee self-service. | $23–$30/employee/mo (core, est.) + 10%–20% implementation fee | No free tier or free trial (guided sales demo only) | ~$120B–$123B market cap ($21.94B annual revenue) |
| **[UKG Ready](https://www.ukg.com/)** | Unified HCM for small and mid-sized businesses. Positioned for organizations wanting payroll, time, and HR in one platform. | $21–$33/employee/mo (est.) + 20%–40% implementation fee | No free tier or free trial (guided sales demo only) | Tens of billions valuation (PE-backed by Hellman & Friedman & Blackstone) |
| **[Deel](https://www.deel.com/)** | Global payroll and contractor management. Positioned for companies with global teams. | $5/user/mo (Deel HR); ~$29/employee/mo (Global Payroll); $49/contractor/mo | Free forever for Deel HR up to 200 employees (no free trial for paid Payroll/EOR tiers) | $17.3B valuation ($1.4B–$1.5B ARR) |
| **[Rippling](https://www.rippling.com/)** | Unified HR, IT, and Finance platform with payroll. Combines payroll with devices, apps, and benefits. | Starts at $8/user/mo (core) + mandatory base fee (~$15+/user/mo with Payroll) | No free trial for HR/Payroll (14-day trial for standalone IT; up to 6-mo startup promo via VCs) | $16.8B valuation ($1B+ ARR) |
| **[Dayforce (Ceridian)](https://www.dayforce.com/)** | Continuous payroll calculation with real-time visibility. Positioned for organizations wanting continuous payroll rather than batch runs. | ~$20–$35+/employee/mo (est. enterprise quote) | No free tier or free trial (guided sales demo only) | $12.3B acquisition valuation (~$1.63B TTM revenue) |
| **[Paylocity](https://www.paylocity.com/)** | Mid-market HCM with employee self-service and payroll. 10–20% discounts common for multi-year commitments. | $15–$35+/employee/mo (est.; ~$30k/yr median minimum) | No free tier or free trial (guided sales demo only) | ~$9.1B–$9.5B market cap ($1.771B annual revenue) |
| **[Gusto](https://gusto.com/)** | Payroll-first HR with employee self-service. Month-to-month, cancel anytime; unlimited payroll runs included. | Starts at $49/mo base + $6/person/mo (Simple/Solo) | Free account setup (no billing until first payroll run; no free trial for core payroll) | $9.3B valuation ($1B+ TTM revenue) |
| **[Paycom Beti](https://www.paycom.com/)** | Category-defining employee-driven payroll tool. Guides employees to review, troubleshoot, and approve paychecks before submission. | $25–$36/employee/mo (est.) + 15%–30% implementation fee | No free tier or free trial (guided sales demo only) | ~$8B–$15B+ market cap ($1.7B–$1.8B+ annual revenue) |
| **[Paycor](https://www.paycor.com/)** | Payroll and HR platform for SMBs. Integrated payroll and HR solution with employee self-service. | Starts at $99/mo base + PEPM (Basic, <50 employees) | No free tier or free trial (live product demo only) | $4.1B acquisition valuation by Paychex (~$726M–$733M annual revenue) |
| **[OnPay](https://onpay.com/)** | Payroll and HR for small businesses. Simple, all-inclusive payroll with employee self-service. | $49/mo base + $6/person/mo (all-inclusive) | 30-day free trial (first month free, unlimited trial payrolls) | ~$27M–$100M+ est. ARR ($128M total funding) |

## Open-Source GitHub Projects

- **[Frappe HR](https://github.com/frappe/hrms)**  
  **The most complete open-source HRMS with payroll, taxation, and employee self-service.** **GPL-3.0**, Python/Frappe Framework. **13+ modules**: employee lifecycle, onboarding, leave, attendance with geolocation check-in/check-out, expense claims with multi-level approvals, performance management, and **payroll & taxation with salary structures and income tax slabs** [citation:10]. **Payroll capabilities**: create salary structures, configure income tax slabs, run standard payroll, accommodate additional salaries and off-cycle payments, view income breakup on salary slips [citation:10]. **Employee self-service**: apply for and approve leaves, check-in and check-out, access employee profile via mobile app [citation:10]. **Integration with ERPNext accounting** for salary expense reconciliation [citation:2]. **Best for growing teams (20–200 employees)** wanting a complete open-source HRMS with payroll and employee self-service—not a dedicated employee-driven payroll tool like Beti, but a full platform where employees can access their data.

- **[Horilla HRMS](https://github.com/horilla/horilla-hr)**  
  **The most genuinely free standalone open-source HRMS with flat-cost hosting.** **LGPL-2.1**, Python/Django/PostgreSQL/SQLite, **~1,500 GitHub stars**, version 2.4.0 shipped November 2026 [citation:3]. **Payroll module**: salary structures, allowances, deductions, tax brackets, loans and payslips [citation:3]. **Employee self-service**: every employee can get a login to view payslips, apply for leave, check in and update their own details [citation:3]. **Deployment**: self-hosted on Railway for **~$10–15/month flat** regardless of employee count—versus BambooHR at ~$10/employee/month [citation:3]. **Best for small and mid-sized companies** wanting a complete HRMS with payroll and ESS on infrastructure they control, at a flat cost.

- **[JantaHR](https://github.com/devag7/jantahr)**  
  **The most complete open-source HR and payroll platform for India with statutory compliance and employee self-service.** **AGPL-3.0**, self-hostable on Supabase (Postgres 17 + OrioleDB) [citation:6]. **Payroll**: salary structures from CTC, loss of pay/proration from attendance, bonus, arrears, loans, salary advances, TDS under old/new regimes, payslips [citation:6]. **Compliance**: PF, ESI, professional tax, LWF, labour codes calculated monthly; **EPF ECR, ESI, professional tax, bank advice, salary register, quarterly TDS extract** files ready for upload; compliance calendar with challan numbers [citation:6]. **Employee self-service**: employees and managers handle attendance, leave, payslips and approvals themselves, **on the web or in the Android app** [citation:6]. **DPDP Act 2023** consent ledger, data export/correction/erasure, breach register, field-level encryption for PAN/Aadhaar/bank numbers [citation:6]. **Free for up to 20 employees** on cloud; **self-hosted with no employee limit** [citation:6]. **Best for Indian SMBs** wanting a self-hosted payroll platform with statutory compliance and employee self-service.

- **[@hasna/open-payroll](https://www.npmjs.com/package/@hasna/payroll)**  
  **The most AI-agent-ready open-source payroll management system.** **Apache-2.0**, TypeScript. **CLI + MCP server + React web dashboard + TypeScript SDK** [citation:13]. **Multi-org support** and **fiscal zones** (Romania, US) with country-specific tax rules and deductions [citation:13]. **MCP tools** expose employee management and payroll run operations to AI agents—create employees, run payroll, calculate payroll, get summaries [citation:13]. **Best for developers building AI-powered payroll workflows** or teams wanting a lightweight, agent-accessible payroll engine—not a full HRMS, but a payroll calculation and management core.

- **[Euron Open HRMS](https://github.com/euron-sde-team/euron-open-hrms)**  
  **The most security-engineered open-source multi-tenant HRMS with payroll in 24 countries.** **MIT licensed**, Python/Django/PostgreSQL [citation:14]. **Multi-tenant from the ground up**—every database query is scoped to the caller's workspace by the repository layer, with a test sweeping every endpoint to prove it [citation:14]. **Payroll in 24 countries** with country rule packs. **Employee self-service**: self-service balances, requests, payslips and documents [citation:14]. **Security**: national ID numbers and bank details encrypted with a per-workspace key wrapped by KMS; TOTP two-factor with trusted devices; lockout; operator impersonation with a visible banner [citation:14]. **Access**: built-in roles (admin, HR, manager, employee, vendor), custom roles from a permission catalogue, several roles per user, department or office scope [citation:14]. **Best for platform teams and MSPs** needing multi-tenant HRMS with cryptographic data isolation and employee self-service.

- **[OrangeHRM Starter](https://github.com/orangehrm/orangehrm)**  
  **The most established free and open-source HRMS.** **GPL-3.0**, PHP/Symfony/MySQL, version 5.9 [citation:11]. **Core features**: employee records (PIM), leave management, time and attendance, recruitment, performance, **employee directory**, expense claims, and reports [citation:11]. **Employee self-service (ESS)**: staff can apply for leave, punch in and out, and browse the directory [citation:11]. **Self-hosted on Railway** for **~$10–15/month flat** regardless of employee count [citation:11]. **Trade-off**: payroll is not included in Starter—payroll requires the Advanced or Enterprise tier. **Best for organizations wanting a proven, widely deployed HR foundation** with employee self-service—but payroll requires a separate solution.

### Additional Strong Open-Source Options

- **WP-HR Manager** (WordPress plugin) — **Open-source HRM system for WordPress** with employee self-service (ESS) portal, leave management, attendance tracking, appraisals, and **three built-in user levels (Admin, HR Manager, Employee)** [citation:7]. **No incremental/per-employee charges**—manage as many employees as you wish [citation:7]. **GDPR compliance** via data retention control [citation:7]. **Best for SMEs already on WordPress** wanting an HRIS with ESS—not a payroll processor, but a self-service portal that can feed payroll.

- **Mobioos/hrmsmob** (Frappe HR fork) — **Open-source HR and payroll software** forked from Frappe HR [citation:10]. **Best as an alternative Frappe HR distribution**—same features, potentially different maintenance cadence.

- **Staff Financial Management System** (Supabase-based) — **Comprehensive system for managing staff advances, salary calculations, and commissions with automated attendance integration** [citation:4]. **Formula**: `Final Salary = Gross Salary + Commissions - Advances` [citation:4]. **Role-based access**: staff see own data, admin sees all [citation:4]. **Best as a reference implementation** for advance/commission payroll logic—not a full HRMS, but a useful pattern for employee-facing financial self-service.

**Frameworks for building custom systems**: Choose **Frappe HR** for a complete HRMS with payroll and ESS, **Horilla** for flat-cost self-hosted HRMS with payroll and ESS on Railway, or **JantaHR** for India-specific statutory payroll with employee self-service. For AI-agent-accessible payroll, **@hasna/open-payroll** provides MCP tools and a CLI.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Employee-driven payroll platforms handle sensitive employee PII including SSNs, bank details, and tax withholding data; enforce encryption at rest and in transit, least-privilege access, and compliance with applicable payroll and data protection regulations.
- **Employee-driven payroll is a workflow innovation, not a payroll engine.** **Paycom Beti's contribution is the workflow**—employees verify and approve their pay before submission, eliminating retroactive corrections [citation:1]. **Open-source projects provide the payroll engine and ESS portal**—Frappe HR, Horilla, and JantaHR handle salary calculation, tax deductions, and payslip generation [citation:2][citation:3][citation:6]. **None of the open-source projects replicate Beti's pre-payday employee verification workflow**—they provide employee self-service for viewing payslips and requesting leave, but not the guided pre-submission error resolution that Beti offers. **Validate whether you need a managed employee-driven payroll platform (Paycom, Gusto, Rippling) or a self-hosted payroll engine with ESS (Frappe HR, Horilla, JantaHR)** before committing.

---

**Made for payroll administrators, HR operations teams, and organizations building employee-centric payroll infrastructure.**  
Let's make employee-driven payroll more open, error-resistant, and employee-empowering.
