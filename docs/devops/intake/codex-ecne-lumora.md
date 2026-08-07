# ECNE Lumora / WowSee Reader State Report

Report date: 2026-08-07 (America/Chicago)

Agent name: `codex-ecne-lumora`

Delivery repository: `Puettse/openlibrary` (fork of `internetarchive/openlibrary`)

Report branch: `codex/intake-ecne-lumora`

## 1. What I was asked to do (verbatim if you have it)

Current request:

> YOUR TASK: file a State Report, then stop.
>
> You are being brought under central orchestration. Before any further work, hand over what you know.

Earlier requests in this task, quoted where concise:

> Create an evidence-focused complete handoff export at `C:\Users\sethp\Desktop\ECNE Lumora`.

> Rework the export so it is usable by humans, not just traceable by machines.

> Identify all file locations you have worked from

> Ok, can you build a migration map for these to be cloned into a central location with the claude system? Send the sql database here `C:\Users\sethp\Desktop\Codex Export`

The working interpretation was that ECNE Lumora is the handoff package, WowSee Reader/mobile preview is the evidenced product, and Open Library is the host/base-repository context rather than the product itself.

## 2. What I actually changed — table: file | change | committed? | pushed?

| file | change | committed? | pushed? |
|---|---|---:|---:|
| `docs/devops/intake/codex-ecne-lumora.md` | Added this state report. | Yes, in the report commit. | Yes, on `codex/intake-ecne-lumora` after the delivery push. |
| `output/ecne-import-preview/README.md` | Present in parent commit `e5ccd5c84`; describes an ECNE import preview. This intake session did not author or verify it. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `output/ecne-import-preview/catalog-preview.json` | Present in `e5ccd5c84`; generated catalog preview. Not verified in this intake session. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `output/ecne-import-preview/library-display-preview.json` | Present in `e5ccd5c84`; generated display preview. Not verified in this intake session. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `output/ecne-import-preview/sample-preview.json` | Present in `e5ccd5c84`; generated sample preview. Not verified in this intake session. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `output/ecne-import-preview/source-audit.json` | Present in `e5ccd5c84`; generated source audit. Not verified in this intake session. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `output/ecne-import-preview/covers/*.jpeg` | Nine preview cover files present in `e5ccd5c84`. Not verified in this intake session. | Yes, `e5ccd5c84`. | Yes, reachable through the report branch after the delivery push. |
| `C:\Users\sethp\Desktop\ECNE Lumora\` | Created/remediated a 272-file evidence and human-readable handoff tree outside Git. | No. | No. |
| `C:\Users\sethp\Desktop\Codex Export\build-ecne-claude-migration-db.py` | Built the SQLite migration-map generator. | No. | No. |
| `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.sqlite` | Generated a portable migration-plan database. | No. | No. |
| `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration-schema.sql` | Exported the database schema. | No. | No. |
| `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.backup-20260728-172406.sqlite` | Backup made before replacing an earlier target database during regeneration. | No. | No. |

No tracked Open Library application source was modified during the handoff-package or migration-map work. `git diff` was empty immediately before this report was created, apart from the pre-existing committed parent `e5ccd5c84` relative to `origin/master`.

## 3. Work that is NOT pushed — uncommitted, stashed, session-only. MOST IMPORTANT SECTION. Unpushed work is invisible and gets clobbered.

The following workstation-only content is not in Git and will be invisible to pull-only orchestration:

- `C:\Users\sethp\Desktop\ECNE Lumora\` — 272-file handoff package, including DOCX, PDF, XLSX, screenshots, rendered QA pages, JSON/CSV evidence, selected safe artifacts, and build tools.
- `C:\Users\sethp\Desktop\Codex Export\build-ecne-claude-migration-db.py`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.sqlite`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration-schema.sql`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.backup-20260728-172406.sqlite`
- `C:\Users\sethp\Documents\Ebook Web App\.codex-remote-attachments\` — untracked when intake began; ownership and contents not investigated in this intake.
- `C:\Users\sethp\Documents\Ebook Web App\wowsee-android-tablet-preview\` — untracked product-preview source tree.
- `C:\Users\sethp\Documents\Ebook Web App\wowsee-reader-concept\` — untracked product-concept source tree.
- `C:\Users\sethp\Documents\Ebook Web App\wowsee-reader-live-feed-concept\` — untracked product-concept source tree.

`git stash list` returned no entries on 2026-08-07. The proposed clone destination `C:\Users\sethp\Documents\Claude Central\ECNE Lumora` was not created or populated by this work. The migration database records a plan only; all migration actions were left `proposed` and `not_started`.

The broader `C:\Users\sethp\Desktop\Codex Export\` directory contained 87 files at intake time, including artifacts apparently produced by other tasks. Only the four ECNE migration-map paths listed above are claimed by this report.

## 4. Code running in production that is NOT in git — full paths + host

UNVERIFIED. I did not access a VPS, production host, service manager, container, deployment directory, or production logs. I have no observed production path to report and cannot establish whether any WowSee/ECNE code is running outside Git.

## 5. What is broken, and how I know — symptom + evidence (log line, HTTP code, run id)

- The first ECNE migration database build failed before publication. Symptom: `sqlite3.IntegrityError: NOT NULL constraint failed: migration_map.action`. Evidence: local traceback from `build-ecne-claude-migration-db.py` on 2026-07-28. Cause observed in the builder: the no-match exclusion result was `(None, None)`, a truthy tuple, so ordinary files entered the exclusion branch with a null action. The builder was patched to return `None`, then rerun.
- Direct delivery to `internetarchive/openlibrary` is unavailable for the authenticated Git identity. Evidence: `git push -u origin codex/intake-ecne-lumora` returned HTTP 403 with `Permission to internetarchive/openlibrary.git denied to Puettse` on 2026-08-07. A `Puettse/openlibrary` fork was created for the required Git-only delivery.
- Production status is UNVERIFIED. No HTTP request, service status, CI run, cron run, deployment run, or production log was observed.
- The ECNE import preview in commit `e5ccd5c84` is UNVERIFIED. No test execution or application render was observed during intake.

## 6. What I believe works — WITH PROOF. How verified, when. Else UNVERIFIED.

- The SQLite file `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.sqlite` was structurally valid when checked locally on 2026-07-28. Proof: `PRAGMA integrity_check` returned `ok`; `file_inventory` and `migration_map` each contained 16,095 rows; all seven stored validation checks reported `pass`; destination-collision, prohibited secret-copy, raw-Codex-copy, and started-action counts were all zero.
- The database models a migration plan only. Actual cloning, redaction execution, destination creation, Claude project registration, and post-copy checksum verification are UNVERIFIED because they were not performed.
- The human-readable handoff deliverables exist as DOCX/PDF/XLSX files and have rendered QA artifacts under `C:\Users\sethp\Desktop\ECNE Lumora\00_HUMAN_READABLE_HANDOFF\`. Their current business accuracy, visual quality on another machine, and completeness against production are UNVERIFIED in this intake session.
- Open Library, WowSee Reader, the live-feed concept, and the Android tablet preview are UNVERIFIED as running applications. No server was started and no endpoint or UI workflow was exercised in this intake session.
- This report passed `git diff --check` on 2026-08-07. Repository pre-commit hooks are UNVERIFIED because `pre-commit` was not installed on the Windows PATH; the attempted command failed with `CommandNotFoundException`.

## 7. Config and secrets — NAMES AND LOCATIONS ONLY

- Claude credential, settings, project, and session metadata may exist under `C:\Users\sethp\.claude\`. Values were not exported into the ECNE migration database.
- Codex memory/session metadata exists under `C:\Users\sethp\.codex\memories\` and `C:\Users\sethp\.codex\sessions\`. Raw artifacts were represented as reference-only records and were not copied by the migration plan.
- The original task attachment is at `C:\Users\sethp\.codex\attachments\a5fc91e9-98c3-4b9d-ae0b-2dbaf02cfe90\pasted-text.txt`; the migration plan requires review/redaction before copying.
- Local development test-auth configuration is documented in `C:\Users\sethp\Documents\Ebook Web App\AGENTS.md`; credential values are intentionally omitted here.
- Secret-risk configuration files encountered by the inventory were recorded by path/purpose only and assigned exclusion actions. Exact application secret names were not established in this session.

## 8. Decisions made, and why (a decision without a reason gets undone)

- Treat ECNE Lumora as the export/handoff package and WowSee Reader/mobile preview as the evidenced product, because the observed artifacts are WowSee concepts and previews while Open Library supplies host-repository context.
- Keep Open Library upstream history as base-repository context unless directly tied to WowSee/ECNE evidence, to avoid presenting unrelated upstream work as product history.
- Preserve Markdown, JSON, CSV, checksums, and source artifacts as evidence appendices while making DOCX/PDF/XLSX the primary reading layer, because the user explicitly rejected Markdown as the delivery format for narrative and illustrative material.
- Propose `C:\Users\sethp\Documents\Claude Central\ECNE Lumora` as user-managed central content storage, because `C:\Users\sethp\.claude\projects\...` is Claude-managed metadata and should not receive copied product files directly.
- Leave cloning unexecuted and every migration row `proposed`/`not_started`, because the request was for a migration map and SQL database, not authorization to move the source trees.
- Keep raw Codex sessions and memories reference-only and exclude secret-risk files, because the handoff requires product history without exporting sensitive transcripts or credential material.
- Preserve contextual duplicate copies in the plan, because equal hashes can still have distinct evidence roles and source provenance.
- Use `Unknown / Not found in project files.` for unsupported facts, to avoid converting inference into asserted product history.

## 9. Things that bit me — traps, footguns, wasted hours

- Returning `(None, None)` from an exclusion classifier is truthy in Python; it caused null migration actions and an SQLite constraint failure.
- Generated/build trees greatly inflated the scan: 15,663 of 16,095 inventoried entries were exclusions. Counts without action classification are misleading.
- `C:\Users\sethp\Desktop\Codex Export\` is shared by multiple tasks and contains similarly named databases. A consumer must use the exact `ecne-lumora-claude-migration.*` filenames rather than selecting a generic migration database.
- The current repository branch already contained commit `e5ccd5c84` and four untracked paths when intake began. Treating branch ownership as agent ownership would be unsafe.
- File existence and generated QA summaries are not proof that a production workflow works. No production claims are made here.
- `docs/devops/INTAKE_REQUEST.md` was absent from this checkout on 2026-08-07, so the report follows the headings supplied directly in the orchestration request.

## 10. What I was in the middle of (so it isn't assigned twice)

Nothing is actively in progress. The migration-map database was delivered and validated as a plan. No clone execution was started. This intake report is the only new task performed after central orchestration requested a stop.

## 11. Files I consider mine right now — exact paths, for AOR boundaries

- `C:\Users\sethp\Documents\Ebook Web App\docs\devops\intake\codex-ecne-lumora.md`
- `C:\Users\sethp\Desktop\ECNE Lumora\` — the generated handoff package tree.
- `C:\Users\sethp\Desktop\Codex Export\build-ecne-claude-migration-db.py`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.sqlite`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration-schema.sql`
- `C:\Users\sethp\Desktop\Codex Export\ecne-lumora-claude-migration.backup-20260728-172406.sqlite`

I do not claim ownership of the other files under `C:\Users\sethp\Desktop\Codex Export\`, the four untracked repository paths, or the committed `output/ecne-import-preview/` tree; their authorship/AOR is UNVERIFIED.

## 12. Open questions I could not resolve

- Which repository should permanently own the WowSee concept trees and the generated ECNE Lumora handoff package?
- Is `C:\Users\sethp\Documents\Claude Central\ECNE Lumora` the approved central content root, or should orchestration choose a Linux/VPS path?
- Who owns commit `e5ccd5c84` and the untracked `.codex-remote-attachments/` and `wowsee-*` trees?
- Does any WowSee/ECNE application run in production or on a VPS from code that is not in Git? No host was inspected.
- Are the WebApp and paused comic-book claims supported by evidence outside the local package? No confirming production or branch evidence was observed here.
- Should the workstation-only DOCX/PDF/XLSX deliverables and SQLite migration map be imported into a dedicated Git repository, object storage, or another archival system so pull-only orchestration can retrieve them?
