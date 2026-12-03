# Selected case study notes

These notes expand the public project cards. The public website is the concise presentation layer; this file preserves the reasoning and boundaries behind the claims.

## Color — semantic terminal interface

**Problem:** Dense terminal output makes file types and operational concepts difficult to distinguish consistently.

**Approach:** Define semantic roles centrally, validate the palette, preserve user configuration, expose a technical vocabulary reference, and integrate the role-derived palette into native interactive GNU `ls`.

**Evidence:** Release v3.5.0; main revision `74ed247a92ad439ff9f8ad5e89d763254a52d7f5`; CI passed on the checked revision.

**Boundary:** Terminal rendering still depends on terminal capabilities and user configuration.

## XQueue — controlled external side effects

**Problem:** Scheduled publishing is not just a timer. Concurrent runs, interrupted execution, and ambiguous network responses can create duplicate or untraceable external actions.

**Approach:** Separate status and publisher Worker identities; keep canonical publication authority in D1 and media in R2; use lease/fence/state compare-and-swap; persist intent before the external create call; represent confirmed posted, confirmed not posted, and needs reconciliation as distinct states.

**Evidence:** Release v1.2.0; main revision `69053273330e616079fe526af0ffbdb655433992`; four exact-revision workflows passed.

**Boundary:** A passing workflow does not establish delivery of every scheduled post or customer adoption. Ambiguous outcomes require owner reconciliation before retry.

## TopShelf Operating System — authorized bounded execution

**Problem:** An unattended worker must not silently expand its scope or claim completion against a changed workspace.

**Approach:** Bind work order and grant to the same job ID, capability, commit, scope, and local repository. Generate a manifest from the exact Git revision and compare it with a second listing. Persist and read back a compact receipt.

**Evidence:** Main revision `ced1bf0d627a2c63fae7b4949078a93c31873abb`; TOS CI and scheduled manifest workflows passed. The README documents an inventory of 105 draft contract templates.

**Boundary:** Work selection through `tos execute next` is future work. The scheduler currently supplies the job.

## TSAL — automation evidence conformance

**Problem:** An automation system's declared capability should not be accepted merely because its author says it works.

**Approach:** Define machine-readable project contracts, schemas, manifests, evidence and incident records. Provide a read-only doctor and strict audit that reject missing or invalid contract inputs.

**Evidence:** Main revision `496d099004bd825ebdede8f12dcd8d0b3542901e`; verification workflow passed.

**Boundary:** TSAL evaluates declared evidence and conformance. It does not execute the underlying workload.

## Teach v2 — contracts-first application foundation

**Problem:** A modular application needs explicit ownership and persistence boundaries before feature integration can safely scale.

**Approach:** Establish a kernel manifest, contracts, ownership map, application interfaces, persistence authority, and independently admitted physical slices.

**Evidence:** Main revision `30b4c62dca6dbfe5cb709b5b6d1b34257bf5d567`; Development Self Audit passed. The current README documents 8 tables, 5 immutable migrations, 8 PostgreSQL repositories, and 5 implemented persistence slices.

**Boundary:** Authorization/audit adapters, additional domain decisions, transport/runtime acceptance, and production backup/restore/release evidence remain open. This project is not presented as production complete.
