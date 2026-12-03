# Verification ledger

**Snapshot:** December 2, 2026  
**Purpose:** Record the exact source revisions and workflow outcomes used by the public portfolio. This is a dated snapshot, not a guarantee that the repositories remain unchanged or continuously operational.

## Public projects with exact-revision workflow evidence

| Project | Repository | Main revision checked | Workflow evidence | Portfolio status |
|---|---|---|---|---|
| Color | [top-shelf-service/color](https://github.com/top-shelf-service/color) | `74ed247a92ad439ff9f8ad5e89d763254a52d7f5` | CI — success | Released v3.5.0 |
| XQueue | [peteywee/xqueue](https://github.com/peteywee/xqueue) | `69053273330e616079fe526af0ffbdb655433992` | Reconcile Production Status Role, TSAL Conformance, verify, XQueue Integrity — all success | Released v1.2.0 |
| TopShelf Operating System | [peteywee/topshelf-operating-system](https://github.com/peteywee/topshelf-operating-system) | `ced1bf0d627a2c63fae7b4949078a93c31873abb` | TOS CI, Scheduled project manifest — both success | Implemented |
| TSAL | [peteywee/TSAL](https://github.com/peteywee/TSAL) | `496d099004bd825ebdede8f12dcd8d0b3542901e` | verify — success | Implemented |
| Teach v2 | [peteywee/teach-v2](https://github.com/peteywee/teach-v2) | `30b4c62dca6dbfe5cb709b5b6d1b34257bf5d567` | Development Self Audit — success | In progress |

### Interpretation

- These outcomes were read from workflow runs associated with the exact listed commit SHA.
- A green workflow verifies only the checks that workflow executes. It does not establish customer adoption, production uptime, revenue, or successful operation of every external integration.
- Teach v2 remains in progress. Its README explicitly lists runtime, authorization, audit-adapter, transport, and production evidence gates.
- XQueue's repository documents its production architecture and the v1.2.0 release. Workflow success is not represented as proof that every scheduled publication was delivered.
- TOS documents a bounded manifest executor. The planned `tos execute next` work-selection command is not represented as implemented.
- TSAL audits declared automation contracts and evidence; it does not itself own or execute the workload.

## Private projects — limited evidence

### Runway

Repository: private `peteywee/runway`.

The repository README was inspected. It describes a Python 3.12 provider-neutral read/preparation coordinator with a serialized SQLite writer, qualification contracts, version-bound publication outbox, receipts, privacy checks, and synthetic lifecycle tests.

The README explicitly states that production job submissions, employer messages, legal consent, and offers remain outside the release's authority, and that the repository is not yet a standalone deployed employer-action service. Private applicant data and operational receipts are not published here.

### Top Shelf Teaching

Repository: private `peteywee/teach`.

The repository README was inspected. It describes a TypeScript teaching engine, Hono API, Next.js PWA, signed content packs, governance artifacts, and an MCP reference implementation. The documented validation and build commands are `pnpm validate` and `pnpm build`.

The README states that target-device field performance remains an evidence gate. This portfolio does not claim broad customer deployment or field validation.

## Historical business work

### 2121 — restaurant information verification

Historical planning and operating materials were previously developed for a service concept focused on checking restaurant hours, menus, listings, and delivery information. This portfolio does not claim a current launch, active client roster, revenue, or customer outcomes. The private repository did not provide a README in the inspected path, so no current repository status is asserted.

## Refresh protocol

For every portfolio update:

1. Read the current default-branch commit SHA.
2. Inspect the relevant README and implementation evidence.
3. Query workflow runs for that exact SHA.
4. Record pass, fail, pending, or unknown without converting unknown into pass.
5. Update the public case study only after the evidence ledger is reconciled.
6. Preserve private data and distinguish implementation from deployment and adoption.
