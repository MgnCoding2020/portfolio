---
title: "GRC Security Program: Burn and Churn Coffee"
card_title: GRC Security Program
slug: grc-security-program
summary: "A full security program for a fictional coffee shop: risk register, 41 NIST 800-53 controls mapped to PCI DSS 4.0.1, an evidence pack with automated checks, ten vendor risk assessments, quarterly access reviews, and a Microsoft 365 migration run through change records."
date: 2026-06
status: "Simulation"
verified: "Control count recounted row-by-row from control-matrix.md on 2026-12-26: 41 controls across 16 families, 0 Implemented, 22 Partially Implemented, 19 Not Implemented, every row tracked to a POA&M item. 36 of the 41 carry a PCI DSS 4.0.1 mapping; the other 5 are marked in the matrix as having no direct PCI requirement. None is rated Implemented because the Q1 2026 access review left findings open: AC-2, AC-6 and SC-7 were downgraded from Implemented on 2026-10-30 (the matrix's own revision history). Counted in the repos the same day: 11 policies, 15 procedures, 7 incident-response playbooks, 5 change records, and 10 vendor assessments plus 1 vendor exit in the companion lab. Earlier passes said 11 and then 15 controls; the program has grown since, so treat any older figure as a snapshot. The evidence-check fix described below was merged 2026-10-21, and the three scripts are still distinct on main as of 2026-12-26. The 30-day login-staleness threshold in access_review_check.py is still not set by PR-003 — see 'What went wrong' below."
verified_summary: "Recounted row-by-row 2026-12-26: 41 controls, none yet rated fully implemented (22 partial, 19 not), every gap tracked to a POA&M item."
audience: [grc, iam]
stack: [Python, PowerShell, Microsoft Entra ID, GitHub Actions, Markdown, CSV]
repo: https://github.com/MgnCoding2020/grc-paper-project-coffee-shop
featured: 1
---

<!-- DRAFT: first full case study, written per CLAUDE.md §3 template. Diagram and screenshots are placeholders -- no visual design yet (content-first step, §5.2 step 3). -->

## At a glance

- **Problem:** A small card-accepting business has no documented security program — no risk register, no mapped controls, no way to prove anything to an auditor or a partner.
- **What I built:** A complete program for a fictional coffee shop — asset inventory, risk register, a 41-control matrix mapped to NIST SP 800-53 and PCI DSS 4.0.1, policies and procedures, an evidence pack with automated checks, a POA&M, vendor risk assessments, quarterly access reviews, and change records for a move to Microsoft 365.
- **Evidence:** 11 policies, 15 procedures, 7 incident-response playbooks, 41 controls (none fully implemented yet: 22 partially, 19 not — every gap tracked to a POA&M item), 10 vendor assessments in a companion lab, an access review across 5 systems, and redacted evidence from a live Entra ID tenant — all present in the repos.
- **Status:** Simulation, for a fictional business ("Burn and Churn Coffee").

## The problem

Most small businesses that take card payments have no formal security program — not because they don't care, but because building one from scratch (a risk register, a control matrix mapped to a real framework, evidence that controls are actually followed) is a specialized skill most owners don't have and can't easily hire for at a small scale. I built this project to practice that whole arc end to end, for a fictional business, so I could show the complete shape of the work: not just a policy document, but a program with evidence behind it.

## What I built

<figure>
<svg viewBox="0 0 635 178" role="img" aria-labelledby="dtitle ddesc" xmlns="http://www.w3.org/2000/svg">
  <title id="dtitle">Risk to evidence flow</title>
  <desc id="ddesc">Risk leads to a control, which produces evidence, which is validated, and tracked in a POA&amp;M. A separate vendor risk assessment feeds into the same POA&amp;M as item POAM-013.</desc>
  <defs>
    <marker id="mb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--brand)"/>
    </marker>
    <marker id="mm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--text-muted)"/>
    </marker>
  </defs>
  <rect x="10" y="20" width="100" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="60" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Risk</text>
  <rect x="138" y="20" width="100" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="188" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Control</text>
  <rect x="266" y="20" width="100" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="316" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Evidence</text>
  <rect x="394" y="20" width="103" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="446" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Validation</text>
  <rect x="525" y="20" width="100" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="575" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">POA&amp;M</text>
  <line x1="110" y1="43" x2="138" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb)"/>
  <line x1="238" y1="43" x2="266" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb)"/>
  <line x1="366" y1="43" x2="394" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb)"/>
  <line x1="497" y1="43" x2="525" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb)"/>
  <rect x="148" y="122" width="185" height="46" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="240" y="145" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Vendor risk assessment</text>
  <line x1="333" y1="122" x2="555" y2="66" stroke="var(--text-muted)" stroke-width="1.5" marker-end="url(#mm)"/>
  <text x="300.5" y="114" text-anchor="middle" font-family="var(--font-sans)" font-size="11.5" fill="var(--text-muted)">POAM-013</text>
</svg>
<figcaption>Risk leads to a control, which produces evidence, which is validated and tracked in a POA&amp;M. A separate vendor risk assessment feeds into the same POA&amp;M as POAM-013.</figcaption>
</figure>

The program has six pieces that connect to each other rather than standing alone:

1. **Risk register and asset inventory** — what the business has, what could go wrong.
2. **A 41-control matrix** across 16 NIST SP 800-53 families, with 36 of the controls mapped to PCI DSS 4.0.1 (the matrix marks the other 5 as having no direct PCI requirement), so the controls answer to two audiences at once: a general security framework and the card-payment standard that actually applies to this business. None is rated fully implemented. Three were, until the Q1 access review left findings open against them, so AC-2, AC-6 and SC-7 went back to Partially Implemented rather than keep a rating the evidence no longer supported.
3. **Policies, procedures, and playbooks** — 11 policies, 15 procedures and 7 incident-response playbooks, the documents a control matrix needs to actually mean something.
4. **An evidence pack** — Python scripts that read the business's real operational data (an access-review CSV, an incident log) and flag exceptions automatically, instead of someone eyeballing a spreadsheet once a quarter.
5. **A POA&M** that tracks every open gap, including the companion vendor risk assessment of a simulated payroll vendor (inherent risk High, 4 findings, approved with conditions at Moderate residual risk) rolled in as POAM-013. Nine more assessments and one vendor exit followed, including Stripe and Cloudflare once the café's website came to depend on them.
6. **Change records** — five of them, each walking a change through the NIST RMF steps. CR-001 moves the café from Google Workspace to Microsoft 365, and its tenant build on 2026-11-07 produced the program's first live, redacted Entra ID evidence.

## Decisions and trade-offs

- **Chose a real framework crosswalk (NIST 800-53 → PCI DSS 4.0.1) over a single framework**, because a real small business answering to a card network doesn't get to pick just one — showing the crosswalk is more honest about what the job actually looks like.
- **Chose Python scripts over a manual review checklist for the evidence pack**, because a control that's checked by hand once a quarter is a control that quietly stops being checked. Automating the check doesn't replace judgment, but it means the exception can't hide.
- **Chose to fold the vendor risk assessment into this program's POA&M, rather than keep it as a fully separate project**, because that's how it would actually work for a real business — a vendor finding is a gap like any other, and it should live in the same tracking document.

## What went wrong, and what I changed

When I was fact-checking this case study against the actual repo, I found something I'd gotten wrong: the evidence pack claims four distinct automated checks, including one that flags accounts missing MFA. Looking at the actual code, three of the four scripts — `mfa_review_check.py`, `access_review_check.py`, and `privileged_access_review_check.py` — are byte-for-byte identical. All three check privileged-access approval status against `user-access-review.csv`. None of them actually reads `mfa-status.csv`, even though that file exists in the evidence folder with real exception data in it (two accounts with MFA disabled).

This is exactly the kind of gap the program is supposed to catch — a control that exists on paper (four named checks) but isn't actually doing four different things. I'm leaving it visible here rather than quietly fixing the repo and pretending it was always right: the honest version of this project includes catching my own mistake.

The fix turned out to be simpler than expected: the scripts' own README already documented what each check was supposed to do — the code had just never caught up. `mfa_review_check.py` now reads `mfa-status.csv` and correctly flags both accounts with MFA disabled. `access_review_check.py` now checks all accounts (not just privileged ones) for incomplete review sign-off and stale login activity, instead of repeating the privileged-access logic. `privileged_access_review_check.py` turned out to be the one that was already correct — it's what got copy-pasted into the other two. All three were re-tested against the repo's real evidence data and produced the expected flags. The fix was [merged to main on 2026-10-21](https://github.com/MgnCoding2020/grc-paper-project-coffee-shop/pull/1), and the three scripts are byte-distinct on the default branch — re-confirmed 2026-10-25. One question it raised is still open: the staleness threshold `access_review_check.py` uses for login activity (30 days) isn't specified anywhere in the project's own procedures, so it remains a judgment call pending a check against `PR-003-quarterly-access-review.md`'s actual cadence.

## What's verified, and what isn't

- **Verified (present in the repos, recounted 2026-12-26):** the risk register, the 41-control matrix with its PCI mappings, the 11 policies, 15 procedures and 7 playbooks, the POA&M, 10 vendor assessments and 1 vendor exit, the 5 change records, and the 5-system access review.
- **Verified by running the fix against real repo data (2026-10-21):** `mfa_review_check.py`, `access_review_check.py`, and `privileged_access_review_check.py` are now distinct and each produces the expected flags. `incident_log_review_check.py` was already correct.
- **Verified on the default branch (2026-10-25):** the fix was merged 2026-10-21, and the three scripts now hash differently on `main` — the duplication is gone from the repo itself, not just from a branch. Still distinct on 2026-12-26.
- **Not yet done:** the 30-day login-staleness threshold in `access_review_check.py` still needs checking against the project's own quarterly-review procedure, `PR-003-quarterly-access-review.md`.

## What I'd do next

- Settle the 30-day staleness threshold in `access_review_check.py` against `PR-003-quarterly-access-review.md`'s stated cadence, rather than leaving it a judgment call.
- Run the full evidence pack end to end and commit real output, not just source code, as evidence.
- Add a short runbook so the quarterly access review and the evidence pack can be re-run by someone who isn't me.

## Links

- Repo: [github.com/MgnCoding2020/grc-paper-project-coffee-shop](https://github.com/MgnCoding2020/grc-paper-project-coffee-shop)
- Companion vendor risk assessment: [github.com/MgnCoding2020/Vendor-Risk-Assessment-Lab](https://github.com/MgnCoding2020/Vendor-Risk-Assessment-Lab)
- Companion IAM access review: [github.com/MgnCoding2020/IAM-Access-Review-Lab](https://github.com/MgnCoding2020/IAM-Access-Review-Lab)
