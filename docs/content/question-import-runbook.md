# Question-bank draft import: dry run and recovery

Issue #95 implements the importer locally. Issue #107 registers only the reviewed
`quilla-dev` development target and implements an internal taxonomy installer. Issue
#111 adds an internal installer for the approved v3 blueprints. **No deployment,
taxonomy installation, blueprint installation/activation or import has been executed
by this change.** The commands below describe authorized use; each exact target still
requires fresh approval and deployment credentials.

## Offline inspection — no credentials required

From the repository root with Node 22.14.0:

```powershell
node scripts/import-question-bank.mjs
node scripts/import-question-bank.mjs --json
```

Both commands validate all seven families and retain the same validated records
and image bytes for subsequent processing. They make no network requests and
write no checkpoint. JSON includes every source ID/version/checksum, manifest
identity/revision/checksum, totals, coverage, duplicate candidates and a plan hash.
Question text, answer keys and explanations are excluded from reports. Exact
cross-family ID collisions are errors; normalized content matches are editorial
warnings, not a reason to silently combine questions. Editorial correctness and
pooled exam readiness remain unassessed.

The existing validator remains available in text and JSON seed modes:

```powershell
node scripts/validate-question-bank.mjs --manifest content/question-bank/family-01/manifest.json --mode seed
node scripts/validate-question-bank.mjs --manifest content/question-bank/family-01/manifest.json --mode seed --json
```

Repeat for Families 02–07. Offline success does not prove that the target has a
sealed taxonomy or matching content: target comparison is reported as not checked.

## Prerequisites for a future authorized operation

1. Separately approve and deploy the implementation to an exact development
   deployment. Verify its deployment type through trusted Convex administration;
   a URL or client-supplied `dev` label alone does not prove its type.
2. Review a registry change binding an operator target name to that exact URL in
   `lib/question-import-contract.mjs`. The registry contains only the reviewed
   `quilla-dev` development target; no production target is registered. A
   production target requires its own reviewed registry change and fresh explicit
   approval under ADR 0022. Separately set `QUESTION_BANK_IMPORT_ENABLED=true` only
   on that development backend. The guard compares the registered URL against its
   system `CONVEX_CLOUD_URL`.
3. Provision an active Quilla admin for the ordinary importer. The importer never
   creates unknown taxonomy. The one-time taxonomy and blueprint installers and the
   bootstrap do not provision admins and do not require one; install and seal the
   matching v2 taxonomy, then (only after #54 lands with the required questionnaire
   mode) install and activate the v3 blueprints through the guarded internal paths
   below. The question-bank bootstrap under #106 follows both installations.
4. Sign in to the matching development Quilla app. Obtain a short-lived token from
   that signed-in Clerk session with `getToken()`, using its configured Convex
   audience (or the `convex` JWT template when that is how the Clerk instance is
   configured). This is a user token, not a Clerk secret key or Convex deploy key.
   The normal browser provider already obtains these tokens for app requests;
   this CLI does not introduce an automatic browser handoff or refresh mechanism.
5. Supply it as `QUESTION_BANK_IMPORT_TOKEN` only in the importing terminal. Do
   not paste a real token into a command committed to source or shared in chat.
   The standalone script deliberately does not load `.env.local`.

For PowerShell 7.1 or later, where `Read-Host` supports `-MaskInput`, a hidden
prompt can avoid entering the token directly in command history. Clear it
afterward:

```powershell
$env:QUESTION_BANK_IMPORT_TOKEN = Read-Host 'Short-lived Clerk token' -MaskInput
# Run separately approved preflight/import commands here.
Remove-Item Env:QUESTION_BANK_IMPORT_TOKEN
```

## Read-only target comparison

Replace `approved-dev` with the separately reviewed target name (`quilla-dev` for
the registered development target):

```powershell
node scripts/import-question-bank.mjs --check-target --target approved-dev --json
```

This makes authenticated reads only. Results identify new, identical, conflicting,
invalid or dependency-pending records by ordinal (joined to the reported source
inventory). Dependency-pending means a supplied reference/image has not yet been
created or uploaded; it does not permit substituting another version. Unknown
taxonomy, invalid eligibility and conflicts block application. Duplicate-candidate
counts are bounded at 51 and do not imply an exhaustive editorial review. Offline
duplicate fingerprints normalize reference-block text and case; the stored server
fingerprint hashes reference blocks as authored. Target comparison can therefore
report fewer duplicate candidates than the offline report. Both remain advisory
pending the editorial audit under #98.

Preflight runs at most four read requests concurrently, with at most ten records
and 256 KiB per request. Writes remain sequential. Token lifetime depends on the
Clerk configuration; the CLI does not extend or automatically refresh it. Obtain
a fresh token and resume if it expires during a long import. Status reads at most
100 receipts per request.

## Apply a pinned plan — future approval required

```powershell
node scripts/import-question-bank.mjs --apply --target approved-dev --expect-plan <plan-checksum> --checkpoint <private-checkpoint-path> --json
```

The importer repeats preflight before creating a run. It stages the pinned
inventory, then imports images, references and draft questions. Metadata batches
contain at most ten records and 256 KiB; each image uses the protected 1 MiB path.
The optional checkpoint contains target, run ID and plan checksum only. Treat its
path as operator-owned: the script replaces the specified checkpoint file.

Any failure stops processing. Its sanitized report contains the run ID when one
was created; it never prints raw transport errors, tokens, answers or explanations.
Exit status is nonzero for invalid input, target failure, conflict or interruption.

## Status and recovery

```powershell
node scripts/import-question-bank.mjs --status-run <run-id> --target approved-dev --json
node scripts/import-question-bank.mjs --apply --target approved-dev --expect-plan <same-plan-checksum> --resume-run <run-id> --json
```

Status reads bounded pages without writing or renewing a lease. Use a fresh token
if necessary. Resume preserves the original owner and requires unchanged source
content and the identical plan. A handled failure attempts to release its lease;
a killed process or expired token may require waiting for the five-minute lease
to expire. Do not override a live lease: another worker may still be running.

If `begin` commits but its response is lost, the report and checkpoint may not
contain the run ID. After the five-minute lease expires, the original owner can
retry the identical `--apply` command without `--resume-run`; the server resolves
the same target and plan to the existing run. Do not switch accounts or alter the
plan to work around a lost response.

Recovery is bound to the initiating admin account. If that account is suspended or
removed, another admin cannot resume the run or complete its pending image
reservations. A pending asset reservation is reusable only by its uploader; if the
bytes were never uploaded, it requires a separately authorized reconciliation
operation. No automatic takeover or storage sweep is provided.

The same rule applies after a re-encode. If a failed attempt reserved an asset and
the same asset ID later carries different bytes, preflight reports a target
conflict, and the abandoned pending reservation must be reconciled through that
separately authorized operation before retrying. Clearing it by hand or editing the
database directly is not a supported path.

Resume reads the server checkpoint rather than trusting local progress. A lost
response after a committed batch or verified upload does not cause duplicate
content. Same-plan completed reruns add no success audit events. Different plans
that reuse content still record their own administrative run/checkpoint events.

An ID/version conflict requires investigation and, for a material content change,
an explicit new immutable version. Never renumber silently, replace a blob, alter
an existing question, impersonate its contributor or reset progress manually.
Completed drafts remain after partial failure. A crash between storing an image
blob and binding it can leave a private orphan blob; inventory such blobs only
through a separately authorized reconciliation operation. No automatic sweep or
hard deletion of question/reference/history records is provided.

## Install and verify the sealed v2 taxonomy

The ordinary admin taxonomy APIs still require an active admin and cannot be used
before initial-admin provisioning exists. Issue #107 instead adds an internal,
operator-only installer invoked with deployment admin credentials or a deploy key:

```powershell
# Read-only; works before installation and after the bootstrap window closes.
node scripts/bootstrap-question-bank.mjs --verify-taxonomy --target quilla-dev --deployment <development-name> --json

# Install and seal the frozen catalog.
node scripts/bootstrap-question-bank.mjs --install-taxonomy --target quilla-dev --deployment <development-name> --json
```

Both modes require `--target quilla-dev` and the same deployment selection as the
bootstrap (`--deployment <name>`, `--prod --confirm-production`, or
`CONVEX_DEPLOY_KEY`). They reject `--expect-plan`, `--run`, `--resume-run`,
`--checkpoint`, `--reason` and combination with another mode. Selecting production
with `--prod --confirm-production` while passing `--target quilla-dev` fails closed:
production is not a registered target.

The installer accepts only the reviewed target registry entry whose URL equals the
backend's system `CONVEX_CLOUD_URL`. Installation additionally requires
`SEED_BOOTSTRAP_ENABLED=true` on that exact backend. It validates the frozen
`cse-taxonomy-2027-v2` catalog and requires:

- 33 entries: 2 levels, 3 difficulties, 2 languages, 5 subjects, 9 subtopics and
  12 concepts;
- digest `95a53420395e5df7408fbaa159fb441330f9d851daa121d6b4b847be6bcff76f`.

Installation and sealing happen in one transaction. The installer creates the
non-login `system:seed-taxonomy-installer` identity on first use, inserts the
version and all entries, records `seed_install` and `sealed` audit events, and moves
the version to `sealed` revision 2. A rerun against the exact sealed catalog returns
`created: false` without duplicate rows or audit events. A draft, archived or
content-mismatched version fails closed with `TAXONOMY_VERSION_CONFLICT`; a
target, URL or window failure reports `BOOTSTRAP_TARGET_DISABLED`; a digest or
catalog mismatch reports `TAXONOMY_CATALOG_MISMATCH`.

Verification is read-only, requires only the target registry (not the window), and
reports the version ID, state, revision, counts, archived-entry count and whether
the stored content exactly matches the reviewed sealed catalog. Installation writes
only taxonomy and audit records plus the non-login installer identity on first use;
it does not write questions, references or assets, and it does not provision an
admin. Installing the catalog is not editorial or content approval.

## Install and activate the approved v3 blueprints

> **Blocked until #54:** Do not run `--install-blueprints` against the current
> format-2 v3 fixtures. ADR 0029 requires #54 to add the `excluded` questionnaire
> mode to the canonical configuration and re-pin the fixture digest before any v3
> installation or activation. The digest below is the pre-#54 pin and will change.

Issue #111 adds an internal, operator-only installer for
`cse-professional-2027-v3` and `cse-subprofessional-2027-v3`. Run the taxonomy
section above first; blueprint installation requires the exact sealed
`cse-taxonomy-2027-v2` version and fails closed without it.

```powershell
# Read-only; works before installation and after the bootstrap window closes.
node scripts/bootstrap-question-bank.mjs --verify-blueprints --target quilla-dev --deployment <development-name> --json

# Install and activate both levels atomically.
node scripts/bootstrap-question-bank.mjs --install-blueprints --target quilla-dev --deployment <development-name> --json
```

Both modes require `--target quilla-dev` and the same deployment selection as the
bootstrap (`--deployment <name>`, `--prod --confirm-production`, or
`CONVEX_DEPLOY_KEY`). They reject `--expect-plan`, `--run`, `--resume-run`,
`--checkpoint`, `--reason` and combination with another mode. Selecting production
while passing `--target quilla-dev` fails closed because production is not a
registered target.

Installation additionally requires `SEED_BOOTSTRAP_ENABLED=true` on the exact
backend and a fixture digest equal to the reviewed pin
`c75b6540dd31a929a810078b2cab54b7f5cff327daacc8c31d58a2022eb4ce69`. The installer
accepts only these exact identities:

| Blueprint                     | Level           | Items | Minutes | Passing | Cells | Language totals | Concepts |
| ----------------------------- | --------------- | ----- | ------- | ------- | ----- | --------------- | -------- |
| `cse-professional-2027-v3`    | Professional    | 150   | 168     | 120     | 15    | 5               | 9        |
| `cse-subprofessional-2027-v3` | Subprofessional | 145   | 141     | 116     | 12    | 5               | 10       |

Installation and activation happen in one transaction for both levels. Each new
version is pinned to the sealed taxonomy, validation and hashing reuse the admin
blueprint helpers, and activation moves the per-level pointer. A prior active
version is archived by state and revision only; its configuration and content hash
are never changed and it is never deleted. `seed_install`, `activate` and
`supersede` audit events carry an audit timestamp and are attributed to the
non-login `system:seed-blueprint-installer` identity; install events record the
configuration hash, and activation events record the level, revision and
configuration format. The installer writes only blueprint
versions, active pointers, audit records and, on first use, that identity. It writes
no questions, references, assets, taxonomy entries or attempt snapshots.

An exact rerun is a no-op: it reports `created: false` and adds no version, pointer
change, identity or audit event. The no-op requires both exact versions to remain
active, hash-verified and stored with the current configuration format, to match the
fixture configuration, to resolve through one consistent pointer per level, and to
have been created and activated by the installer identity. Do not delete, overwrite
or renumber a conflicting version to make a rerun pass; a partial install, duplicate
version, draft or archived exact version, unattributed active version or foreign
pointer requires separate review.

Stable failure codes:

- `BOOTSTRAP_TARGET_DISABLED`: wrong or missing target, URL mismatch or closed
  bootstrap window.
- `BLUEPRINT_FIXTURE_MISMATCH`: supplied or deployed fixture digest differs from the
  reviewed pin, or the fixture itself drifted.
- `BLUEPRINT_TAXONOMY_MISMATCH`: the exact sealed taxonomy is missing, duplicated or
  does not match the frozen catalog.
- `BLUEPRINT_VERSION_CONFLICT`: partial, duplicate, draft, archived, unattributed or
  otherwise conflicting exact version.
- `ACTIVE_BLUEPRINT_INCONSISTENT`: missing, duplicate or unresolvable active pointer,
  or a prior active version with incomplete stored configuration.

Every rejection fails before writes, so no identity or partial blueprint is left
behind.

Verification is read-only, requires only the target registry, and performs no
writes. It reports the taxonomy match, the pinned and deployed fixture digests, and
per level: version IDs, duplicate presence, state, revision, active and sealed
state, configuration format version, content hash, hash/configuration/taxonomy
matches, actual and expected counts, pointer consistency, system attribution and an
overall match. The two seed identities must use the current configuration format to
match; legacy verification remains available for unrelated blueprints. A deployed
fixture-digest mismatch keeps both the expected and deployed digests in the
sanitized JSON failure report. "Sealed" here means active plus hash-verified; there
is no separate blueprint schema state. Verification remains available after the
window closes. Installing blueprints is not content approval, question publication,
exam readiness or completion of #98.

## One-time developer bootstrap — separate approval required

Issue #96 adds a developer-only bootstrap for the initial 1,890-question bank.
Import through the ordinary #95 path still creates drafts only; this bootstrap
instead imports, accepts and publishes the exact reviewed corpus through internal
Convex functions and two non-login system identities. It needs no Clerk account,
active admin or human approver. [ADR 0022](../ADR/0022-one-time-seed-bootstrap-publication.md),
policy issue [#104](https://github.com/devcedrick/quilla/issues/104) and
[the development rehearsal](development-import-rehearsal.md) define the exception:
exactly 1,890 questions (seven families at 270), 265 references and 59 images.

Run this against a development target first. A production bootstrap is permitted
only after a separately reviewed target registry change and fresh explicit approval
for that exact production deployment, and must use `--prod --confirm-production`.
The CLI rejects the `--deployment prod` alias, but that guard covers only the alias:
when `CONVEX_DEPLOY_KEY` is set and no deployment flag is passed, the CLI does not
require `--prod --confirm-production`. Never point a production deploy key at this
command without that approval. The bootstrap requires the same reviewed target
registry as the importer, plus:

- `SEED_BOOTSTRAP_ENABLED=true` on that exact backend during the bootstrap window;
- a sealed `cse-taxonomy-2027-v2` taxonomy (install it with the guarded
  `--install-taxonomy` path above);
- deployment credentials for the Convex CLI `run` command: a Convex CLI login or
  `CONVEX_DEPLOY_KEY`, selected with `--deployment <name>`, `--prod
--confirm-production`, or the environment variable;
- the reviewed plan checksum
  `ffffcb83afccc6641ae70c09a63d78aea2a413fa05c7dccd094ed888dcfa260d`.

```powershell
# Offline plan check; no writes.
node scripts/bootstrap-question-bank.mjs
node scripts/bootstrap-question-bank.mjs --json

# Read-only status.
node scripts/bootstrap-question-bank.mjs --status --target <approved-target> --deployment <development-name> --run <run-id> --json

# Import, accept and publish in restartable batches.
node scripts/bootstrap-question-bank.mjs --apply --target <approved-target> --deployment <development-name> --expect-plan <plan-checksum> --checkpoint <private-checkpoint-path> --json

# Recovery.
node scripts/bootstrap-question-bank.mjs --pause --target <approved-target> --deployment <development-name> --run <run-id>
node scripts/bootstrap-question-bank.mjs --rollback --target <approved-target> --deployment <development-name> --run <run-id> --reason <incident-reference>
```

The CLI reuses the exact offline validated records, uploads the 59 images through the
protected Convex storage path, and retries transient transport or lease failures
against the server checkpoint. A live lease is refused; a paused or expired run
resumes with a new generation. Published versions become servable as their batches
land; there is no global all-or-nothing gate. Pause releases the lease without losing
progress. Rollback archives bootstrap-published versions and always preserves
questions, reviews and history; a partial rollback leaves the run paused and cannot
be resumed. A fully rolled-back run may be retried as a fresh run. Do not renumber,
replace content, bypass the frozen plan or delete records to force completion.

## Acceptance boundary

Successful import means validated source identities were staged as drafts or
matched existing immutable versions. Existing published versions are not
downgraded. Fresh drafts still require independent review and a separate authorized
publication action. The supplemental audit under #98, empirical calibration and
pooled assessment feasibility are separate work.
