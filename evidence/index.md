# Project evidence

**Snapshot date:** December 2, 2026  
**Purpose:** Direct links to the source revisions, versioned releases, and successful GitHub Actions runs referenced by the public portfolio.

This page is a dated evidence snapshot. A successful workflow proves only that the named workflow completed successfully for the referenced commit; it does not prove customer adoption, uninterrupted production operation, or that every external side effect succeeded.

## Released projects

### Color — v3.5.0

- Repository: https://github.com/top-shelf-service/color
- Release: https://github.com/top-shelf-service/color/releases/tag/v3.5.0
- Checked main commit: `74ed247a92ad439ff9f8ad5e89d763254a52d7f5`
- Successful CI run #74: https://github.com/top-shelf-service/color/actions/runs/46994362128
- Result: **success** (completed)

### XQueue — v1.2.0

- Repository: https://github.com/peteywee/xqueue
- Release: https://github.com/peteywee/xqueue/releases/tag/1.2.0
- Checked main commit: `69053273330e616079fe526af0ffbdb655433992`
- Successful runs on that commit:
  - Reconcile Production Status Role #457: https://github.com/peteywee/xqueue/actions/runs/39049278781
  - TSAL Conformance #1497: https://github.com/peteywee/xqueue/actions/runs/39049278831
  - verify #597: https://github.com/peteywee/xqueue/actions/runs/39049278787
  - XQueue Integrity #602: https://github.com/peteywee/xqueue/actions/runs/39049278803
- Result: **4 of 4 success** (completed)

## Implemented systems

### TopShelf Operating System (TOS)

- Repository: https://github.com/peteywee/topshelf-operating-system
- Checked main commit: `ced1bf0d627a2c63fae7b4949078a93c31873abb`
- Successful TOS CI #271: https://github.com/peteywee/topshelf-operating-system/actions/runs/44925152628
- Successful Scheduled project manifest #10: https://github.com/peteywee/topshelf-operating-system/actions/runs/44925152644
- Result: **2 of 2 success** (completed)
- Scope note: automatic task selection through `tos execute next` remains future work; the current manifest executor verifies a supplied job.

### Top Shelf Automation Lifecycle (TSAL)

- Repository: https://github.com/peteywee/TSAL
- Checked main commit: `496d099004bd825ebdede8f12dcd8d0b3542901e`
- Successful verify #33: https://github.com/peteywee/TSAL/actions/runs/44922395724
- Result: **success** (completed)

## In-progress project

### Teach v2

- Repository: https://github.com/peteywee/teach-v2
- Checked main commit: `30b4c62dca6dbfe5cb709b5b6d1b34257bf5d567`
- Successful Development Self Audit #97: https://github.com/peteywee/teach-v2/actions/runs/40315284329
- Result: **success** (completed)
- Status: in progress. Runtime/authentication, audit/transport acceptance, and production backup/restore/release evidence gates remain open. This evidence does not imply production readiness.

## Private and historical work

Runway and Top Shelf Teaching are private repositories. Their public portfolio entries are intentionally limited to non-sensitive descriptions; private source, applicant information, operational records, and credentials are not published here.

2121 is historical business design work. No current launch, active clients, revenue, or customer outcomes are claimed.

## Verification method

1. Resolve the exact main commit for each repository.
2. Request workflow runs associated with that commit and the push event.
3. Link the completed run records directly.
4. Keep unfinished projects and private evidence explicitly labeled.

**Last checked:** December 2, 2026. Re-check repository heads and workflow records before relying on this snapshot for a hiring or procurement decision.
