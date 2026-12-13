# Framework Crosswalk — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup (same company as the rest of this GRC series)
**Date:** 2026-12-13
**Frameworks mapped:** NIST Cybersecurity Framework (CSF) 2.0, ISO/IEC 27001:2022 Annex A, SOC 2 Common Criteria (2017 TSC), CIS Critical Security Controls v8

## 1. Purpose

A real compliance team rarely deals with one framework in isolation. A B2B SaaS company like Brightloop might need to answer a customer's security questionnaire (which often borrows NIST CSF language), pass a SOC 2 audit, pursue ISO 27001 certification, and benchmark against CIS Controls — often in the same year, sometimes for the same underlying control. Re-proving the same control four separate times, in four separate projects, is wasted audit and documentation effort.

A **framework crosswalk** maps one control to its equivalent citation across multiple frameworks, so a single piece of evidence (a policy, a log, a review record) can satisfy several compliance obligations at once. This is routine, high-value GRC analyst work — and distinct from any single-framework assessment, because it requires fluency across frameworks simultaneously, not just depth in one.

This project draws directly on the control gaps and controls already assessed across this portfolio's ISO 27001 Gap Assessment, SOC 2 Readiness Assessment, and CIS Controls Implementation Assessment — rather than inventing a new, disconnected example.

## 2. Key concepts used throughout

- **Crosswalk / controls mapping** — a table showing how one real-world control satisfies the citation requirements of multiple separate frameworks
- **Control owner** — who is actually responsible for a control operating, independent of how many frameworks cite it
- **Evidence reuse** — the practical payoff of a crosswalk: one piece of audit evidence (e.g. a quarterly access review log) can be handed to an ISO 27001 auditor, a SOC 2 auditor, and a customer security questionnaire reviewer without separately re-creating it for each
- **Framework-specific nuance** — the crosswalk also has to flag where frameworks *don't* fully align, so a control isn't assumed "done everywhere" just because it satisfies one framework's lighter requirement

## 3. The crosswalk

| Control Topic | NIST CSF 2.0 | ISO/IEC 27001:2022 Annex A | SOC 2 Common Criteria | CIS Controls v8 |
|---|---|---|---|---|
| Multi-factor authentication | PR.AA-03 (Identity Management, Authentication) | A.8.5 (Authentication) | CC6 (Logical & Physical Access Controls) | Control 6 (Access Control Management) |
| Least-privilege access & quarterly reviews | PR.AA-05 (Access Permissions) | A.5.15–A.5.18 (Access Control) | CC6 | Control 5 (Account Management) |
| Asset inventory (hardware/software) | ID.AM-01, ID.AM-02 (Asset Management) | A.5.9 (Inventory of Information and Other Associated Assets) | CC3 (Risk Assessment — can't assess risk to assets you haven't inventoried) | Controls 1 & 2 (Inventory and Control of Enterprise/Software Assets) |
| Log collection and alerting | DE.CM-01, DE.CM-03 (Continuous Monitoring) | A.8.15–A.8.16 (Logging & Monitoring) | CC4 (Monitoring Activities) | Control 8 (Audit Log Management) |
| Vendor / third-party risk review | GV.SC-04, GV.SC-06 (Supply Chain Risk) | A.5.19–A.5.22 (Supplier Relationships) | CC9 (Risk Mitigation) | Control 15 (Service Provider Management) |
| Incident response plan & testing | RS.MA-01 (Incident Management) | A.5.24–A.5.28 (Incident Management) | CC7 (System Operations — incident detection/response) | Control 17 (Incident Response Management) |
| Backup and recovery testing | PR.DS-11, RC.RP-01 (Data Security / Recovery) | A.8.13 (Information Backup) | A1 (Availability criterion — recovery capability) | Control 11 (Data Recovery) |
| Security awareness training | PR.AT-01 (Awareness & Training) | A.6.3 (Information Security Awareness, Education, Training) | CC1 (Control Environment) | Control 14 (Security Awareness and Skills Training) |
| Vulnerability management | ID.RA-01, DE.CM-08 (Risk Assessment / Monitoring) | A.8.8 (Management of Technical Vulnerabilities) | CC7 (System Operations) | Control 7 (Continuous Vulnerability Management) |
| Data classification & handling | PR.DS-01 (Data-at-Rest Protection), GV.PO-01 | A.5.12–A.5.13 (Classification, Labelling) | C1 (Confidentiality criterion) | Control 3 (Data Protection) |
| Change management | PR.PS-01 (Platform Security — Secure Configuration Management) | A.8.32 (Change Management) | CC8 (Change Management) | Control 4 (Secure Configuration of Enterprise Assets) |

## 4. Worked example: one control, four frameworks

**Control: Quarterly access reviews with documented sign-off.**

If Brightloop's IT lead runs one quarterly access review and keeps a signed record of it, that single piece of evidence directly satisfies:

- **NIST CSF** PR.AA-05 (access permissions are reviewed against need)
- **ISO 27001** A.5.18 (access rights review requirement)
- **SOC 2** CC6 (an auditor will sample exactly this record during a Type II audit)
- **CIS Controls** Control 5, Safeguard 5.3 (IG1 — disable dormant accounts; the review is how you'd catch them)

Without a crosswalk, a company might build four separate "access review processes" — one per framework-specific ask — multiplying effort for no real security benefit. With it, one well-run process and one evidence trail covers all four.

## 5. Where the frameworks don't fully align — the nuance that matters

A crosswalk is only honest if it also flags where frameworks *diverge*, not just where they overlap:

- **SOC 2 cares more about evidence over time** (Type II = did the control operate for 6–12 months) than ISO 27001 or CIS, which are closer to point-in-time design checks. A control that's "Implemented" for ISO 27001 purposes might still be "Partially Ready" for SOC 2 if it was only just stood up and hasn't accumulated evidence yet — exactly the distinction found between the ISO 27001 Gap Assessment and SOC 2 Readiness Assessment results in this portfolio.
- **CIS Controls are more technically prescriptive** than NIST CSF or ISO 27001, which describe outcomes rather than specific technical implementations. A company can satisfy ISO 27001's "logging" control with a basic CloudTrail setup, but CIS Control 8 expects a more mature log management and alerting practice — which is exactly why the CIS Controls Implementation Assessment in this portfolio rated more controls "Not Implemented" than either of the other two framework assessments on the identical company.
- **NIST CSF is a risk-management language, not a certifiable standard** — it's commonly used in customer security questionnaires because it's free and widely understood, but passing "NIST CSF alignment" isn't an audited credential the way SOC 2 or ISO 27001 certification is.

## 6. What this demonstrates

- Fluency across four frameworks simultaneously, not just depth in one
- Understanding **evidence reuse** as the real-world payoff of a crosswalk, not just an academic mapping exercise
- Recognizing and explaining *where frameworks diverge*, not just where they align — the harder and more valuable half of this kind of work
- Directly explaining why the same company scored differently across the ISO 27001, SOC 2, and CIS assessments elsewhere in this portfolio, using the crosswalk to show that's a feature of each framework's design philosophy, not an inconsistency in the underlying assessments
