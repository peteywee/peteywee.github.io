# Patrick Craven — technical portfolio

A lightweight, static portfolio for selected software, automation, infrastructure, and operations work.

## Site

The GitHub Pages source is this repository's `index.html`. The site is dependency-free: plain HTML, CSS, and JavaScript; no build step or package manager is required.

## Portfolio standards

- Claims are tied to source repositories, exact revisions, releases, or documented implementation boundaries.
- A passing CI workflow is not presented as proof of customer adoption or uninterrupted production operation.
- Private repositories and private operational records are not exposed.
- In-progress and historical work is labeled explicitly.
- Personal phone numbers and private project data are not published.

## Evidence

- [Verification ledger](evidence/verification-ledger.md) — exact revisions and workflow outcomes checked on December 2, 2026.
- [Case study notes](case-studies/README.md) — expanded problem, approach, evidence, and limitations for selected projects.

## Updating the portfolio

1. Inspect the current default-branch revision of each referenced project.
2. Re-run or inspect checks for the exact revision being described.
3. Update the verification ledger first.
4. Update the relevant project card and preserve its status boundary.
5. Validate the static page, keyboard navigation, mobile layout, and all outbound links.
6. Merge only after reviewing the complete diff.

Do not update project status based only on memory, a stale test run, or an unverified deployment claim.


## Portfolio resources

- [Live portfolio](https://peteywee.github.io/)
- [Project evidence index](https://peteywee.github.io/evidence/)
- [Printable technical résumé](https://peteywee.github.io/resume.html)
- [Architecture diagrams](https://peteywee.github.io/architecture.html)
- [Verification ledger](evidence/verification-ledger.md)

The résumé page is print-ready and supports browser Print / Save as PDF. The evidence index links exact-revision workflow runs and versioned releases. Architecture diagrams are based on the selected projects' repository documentation and explicitly mark unfinished integration boundaries.
