# Contributing to HR Hub

Issues and pull requests are welcome.

## Approval

Every merge to the default branch requires approval from the repo owner (George).
Do not merge your own pull request. The main branch should be protected, with
reviews required before merge.

## What belongs here

This repository holds only the **generic** HR Hub template:

- the universal core (rules and the 30 functions)
- country legal-floor packs
- the optional aspirational (best-practice) layer
- the flowchart, update routine and changelog

## What must never be committed

Do not include, even in issues, comments, screenshots or example files:

- personal names of staff or family
- any organisation's confidential staff, pay or policy data
- salary, bonus, arrears or bank figures for real people
- emails, phone numbers, identity numbers or private bot memory
- tokens, passwords or deploy keys

Statutory rates that are published by a government (for example a contribution
percentage or a statutory leave length) are allowed when they are sourced.

If a pull request contains personal or company data, it will be rejected and
the data removed.

## How to propose a change

1. Open an issue describing the change, or fork and open a pull request.
2. If you are updating a country pack, bump that pack's version folder (for
   example `packs/canada/v1.0.1/`) and add a line to `CHANGELOG.md` and
   `VERSION`.
3. Cite official sources (government or regulator pages) for legal-floor
   changes. Mark third-party figures as `verify`.
4. Wait for the repo owner's review and approval before anything is merged.

## Tone and accuracy

Write in plain English. Do not present this material as legal advice. When a
source is thin or a law is in flux, say so in the pack.
