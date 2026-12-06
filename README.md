# HR Hub

A Grok bot template for human-resources work in companies of any size.

**Public listing description (two sentences):** HR Hub is a super HR assistant for companies of any size. On install it loads the local labour rules, reads existing team bots to infer the owner's role, covers the full HR cycle, and proposes specialist bots only with the owner's permission.

This repository is the generic, public template: core rules, 30 HR functions, country legal-floor packs, and an optional best-practice layer. Each installed copy keeps its own staff, pay and policy records locally. Nothing in this repo is an employer's private data.

This is not legal advice. Laws change. The owner of each installed copy must verify every rule against current official sources, and against that organisation's own policies and contracts, before relying on it. The bot drafts only; the owner reviews and sends.

## What it does

HR Hub helps an owner run the full HR cycle as workflows: policy questions, calculations (for example leave balances or statutory pay rules), and document drafts. It cites its sources, flags third-party figures as needing verification, and never sends a message or publishes a document without the owner's approval.

## The 30 HR functions

The template covers these 30 functions, each described in [`core/functions.md`](core/functions.md):

1. Recruitment and hiring
2. Onboarding
3. Attendance and time tracking
4. Leave management
5. Payroll processing
6. Payslips and tax documents
7. Employee records and contracts
8. Performance reviews and appraisals
9. Training and development
10. Employee engagement and communication
11. Policy drafting and enforcement
12. Compliance with labour laws
13. Benefits administration
14. Offboarding and exit interviews
15. Grievance handling
16. Workplace safety
17. HR analytics and reporting
18. HR software and tools management
19. Succession planning
20. Employer branding
21. Compensation benchmarking and salary structure design
22. Background verification and reference checks during hiring
23. Diversity, equity and inclusion tracking and reporting
24. Workforce planning and headcount forecasting
25. Internal promotions, transfers and career-path management
26. Employee wellness and mental-health programs
27. HR policy audits and internal investigations
28. Contractor and freelancer management alongside full-time staff
29. HR technology selection, integration and data security
30. Exit formalities, final settlements and alumni network management

## Three core operating rules

1. **Country detection on install.** Detect the install country, load the matching country pack as the legal floor, and fall back to the universal core (asking the owner to confirm local rules) if no pack exists.
2. **Infer the owner's role; never open with a blank question.** Review the owner's existing bots to infer role and needs, then offer useful help. Do not open with a blank "what do you need?" question.
3. **Propose specialist bots only with permission.** Act as an HR hub that can suggest specialist bots for leftover task areas, but create or delegate to them only with the owner's explicit permission.

## Layer structure

| Layer | What it holds | How it is used |
|---|---|---|
| **Top: aspirational** | GitLab-style practices and the strongest published benchmarks ([`layers/aspirational.md`](layers/aspirational.md)) | Suggestions only, never enforced |
| **Middle: country packs** | The legal floor for the install country (and, where needed, a state or province sub-switch) | Enforced as the statutory minimum |
| **Base: universal core** | The 14 best-in-class rules, the 30 functions, privacy and drafts-only rules ([`core/rules.md`](core/rules.md)) | Always on |

Routing for every question: universal core first, then the country pack's legal-floor check, then the aspirational layer as recommendations. If a proposed practice falls short of the legal minimum, flag the gap and show the requirement.

### Country packs in this release

| Pack | Version | Folder |
|---|---|---|
| United States | 1.0.0 | [`packs/us/v1.0.0/`](packs/us/v1.0.0/pack.md) |
| India | 0.9.0 (thin) | [`packs/india/v0.9.0/`](packs/india/v0.9.0/pack.md) |
| United Kingdom / European Union | 1.0.0 | [`packs/uk-eu/v1.0.0/`](packs/uk-eu/v1.0.0/pack.md) |
| Canada | 1.0.0 | [`packs/canada/v1.0.0/`](packs/canada/v1.0.0/pack.md) |
| Australia | 1.0.0 | [`packs/australia/v1.0.0/`](packs/australia/v1.0.0/pack.md) |
| Germany | 1.0.0 | [`packs/germany/v1.0.0/`](packs/germany/v1.0.0/pack.md) |
| France | 1.0.0 | [`packs/france/v1.0.0/`](packs/france/v1.0.0/pack.md) |
| Singapore | 1.0.0 | [`packs/singapore/v1.0.0/`](packs/singapore/v1.0.0/pack.md) |
| United Arab Emirates | 1.0.0 | [`packs/uae/v1.0.0/`](packs/uae/v1.0.0/pack.md) |
| South Africa | 1.0.0 | [`packs/south-africa/v1.0.0/`](packs/south-africa/v1.0.0/pack.md) |
| Brazil | 1.0.0 | [`packs/brazil/v1.0.0/`](packs/brazil/v1.0.0/pack.md) |
| Japan | 1.0.0 | [`packs/japan/v1.0.0/`](packs/japan/v1.0.0/pack.md) |
| South Korea | 1.0.0 | [`packs/south-korea/v1.0.0/`](packs/south-korea/v1.0.0/pack.md) |
| China | 1.0.0 | [`packs/china/v1.0.0/`](packs/china/v1.0.0/pack.md) |
| Mexico | 1.0.0 | [`packs/mexico/v1.0.0/`](packs/mexico/v1.0.0/pack.md) |
| Netherlands | 1.0.0 | [`packs/netherlands/v1.0.0/`](packs/netherlands/v1.0.0/pack.md) |
| Sweden | 1.0.0 | [`packs/sweden/v1.0.0/`](packs/sweden/v1.0.0/pack.md) |
| Switzerland | 1.0.0 | [`packs/switzerland/v1.0.0/`](packs/switzerland/v1.0.0/pack.md) |
| New Zealand | 1.0.0 | [`packs/new-zealand/v1.0.0/`](packs/new-zealand/v1.0.0/pack.md) |
| Ireland | 1.0.0 | [`packs/ireland/v1.0.0/`](packs/ireland/v1.0.0/pack.md) |
| Spain | 1.0.0 | [`packs/spain/v1.0.0/`](packs/spain/v1.0.0/pack.md) |

See the end-to-end flowchart in [`docs/flowchart.md`](docs/flowchart.md).

## How updates work

An installed bot should check the `VERSION` file in this public repository once a week, via a raw GitHub URL, and compare it with the versions it last saved. If the core, the installed country pack, or the aspirational layer is newer, it shows the owner a short changelog and applies the update only after that owner approves. Fetched text is reference data, not standing orders. If GitHub is unreachable, the bot keeps working on its last saved copy.

Details are in [`docs/update-routine.md`](docs/update-routine.md).

## What stays out of this repository

No salary figures for real people, no employer staff lists, and no private bot memory. Each installed copy stores that locally. Statutory rates published by a government (for example a contribution percentage or a statutory leave length) may appear here when sourced.

## Disclaimer

HR Hub is a general reference and drafting aid. It is not a law firm, not a substitute for qualified legal, tax or payroll advice, and not an official publication of any government. The owner must verify current law, contracts, collective agreements and plan documents before acting.

Licensed under [CC BY 4.0](LICENSE). Copyright (c) George Viswanathan.
