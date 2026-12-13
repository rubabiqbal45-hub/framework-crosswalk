# Framework Crosswalk

A controls crosswalk mapping 11 real security controls across four frameworks simultaneously — NIST CSF 2.0, ISO/IEC 27001:2022 Annex A, SOC 2 Common Criteria, and CIS Controls v8 — for the same fictional company ("Brightloop") already assessed individually against ISO 27001, SOC 2, and CIS Controls elsewhere in this GRC series.

This is the 16th project in my security portfolio, and the capstone of the GRC series: instead of assessing one framework in depth, it shows fluency across all of them at once — the kind of work a GRC analyst actually does when a company needs to satisfy multiple compliance obligations without duplicating effort.

## Why this project matters

Real companies rarely deal with one compliance framework in isolation — a B2B SaaS company might need to pass a SOC 2 audit, pursue ISO 27001 certification, answer a NIST CSF-flavored security questionnaire, and benchmark against CIS Controls in the same year. Re-proving the same control separately for each is wasted effort. A crosswalk is what lets one piece of evidence satisfy several frameworks at once — and this project includes a worked example showing exactly that.

## Worked example: one control, four frameworks

A single quarterly access review with signed documentation satisfies NIST CSF (PR.AA-05), ISO 27001 (A.5.18), SOC 2 (CC6), and CIS Controls (Control 5, Safeguard 5.3) — at the same time, with the same evidence trail. Full crosswalk table and reasoning in [`REPORT.md`](REPORT.md).

## The harder half: where frameworks don't align

A crosswalk is only honest if it also flags divergence, not just overlap. This project explains, using results from elsewhere in this portfolio as direct evidence:

- Why the same company scored "Implemented" on a control for ISO 27001 but only "Partially Ready" for SOC 2 (SOC 2 cares about evidence accumulated *over time*, not just point-in-time design)
- Why CIS Controls rated more gaps "Not Implemented" than ISO 27001 or SOC 2 did on identical underlying controls (CIS is more technically prescriptive; ISO 27001 and SOC 2 describe outcomes, not specific implementations)
- Why NIST CSF alignment, unlike SOC 2 or ISO 27001, isn't itself an audited credential

## Skills demonstrated

- Cross-framework fluency, not single-framework depth
- Understanding **evidence reuse** as the practical payoff of compliance mapping work
- Explaining *divergence* between frameworks, not just overlap — the part of this kind of analysis that actually requires judgment
- Using results from three separate assessments in this portfolio (ISO 27001, SOC 2, CIS) as real evidence for why frameworks produce different results on the same company, rather than treating that as an inconsistency

## Running it yourself

Pick 10–12 common security controls (MFA, access reviews, asset inventory, logging, vendor risk, incident response, backups, training, vulnerability management, data classification, change management), and map each to its citation in NIST CSF, ISO 27001 Annex A, SOC 2 Common Criteria, and CIS Controls. Then go further: pick one control, write out exactly what evidence would satisfy all four auditors at once, and explicitly call out at least two places where the frameworks' expectations genuinely diverge rather than align.
