# Experiment storage audit and serial handoff — 2026-10-21

The user approved the prepared cleanup after the initial audit. **Candidate A
is complete**; the execution record below supersedes the initial approval gate.
No diagnostic execution was authorized or performed as part of this cleanup.
No game, replay, build, capture, trace, emulator, merge or cross-session message
was started. No applicable AGENTS.md was present in either checkout or ancestor.
The audit branch is `codex/issue-4-artifact-audit`, based on merged corrections
`adb3a2d9bd17d485a1f49d9d6e6e89ccf09244e3`.

## Locations and ownership

Paths below use these exact roots:

- `E=/Users/dallascarraher/Developer/Eco`: clean at `17a598b`, owned by
  `codex/issue-1-experiment-runner`; keep its checkout and outputs frozen.
- `I=/Users/dallascarraher/Developer/Eco-issue-4`: clean at `78f6f2e`, owned by
  `codex/issue-4-vu-divergence`; preserve the investigation.
- `A=/Users/dallascarraher/Developer/Eco-artifact-audit`: this dedicated checkout.
- Private audit: `A/local/artifact-audit-20261021/`. This ignored directory holds
  `ledger.json`, `inventory.json`, `checks.json`, `verification.json`, the exact
  `candidate-A.json` allowlist, and read-only audit/verification programs.
  These contain local identities/paths and are not committed.

At inspection, `ps -axo pid,ppid,etime,command` showed no Eco diagnostic,
build/compiler or PCSX2 execution. `lsof -nP +D` on both build directories and
both `local/experiments/.locks` directories returned no open files. Persisting
lock files are not evidence of held locks. These are point-in-time observations,
not permission to take another task's writable directories. Recheck before any
approved cleanup or execution. No worktree was reset, cleaned or rebased.

## Storage measurements

Inventory completed at 18:45 UTC; source re-stat/clean-tree checks passed at
18:47 UTC. Bytes below are sums of regular-file sizes and symlink payloads,
without following links or counting directory metadata.

| Root / tree | Logical bytes | Allocated blocks × 512 |
| --- | ---: | ---: |
| E/local | 374,535,058 | 376,872,960 |
| E/build | 764,411,025 | 772,575,232 |
| E/generated | 124,362,395 | 134,504,448 |
| I/local | 817,385,792 | 821,551,104 |
| I/build | 961,892,116 | 976,965,632 |
| I/generated | 249,148,966 | 269,336,576 |
| E/games, protected input/exploration storage | 157,525,534 | 162,705,408 |
| I/games, protected ELF | 530,357 | 532,480 |

The historical **I/local + I/build + I/generated** scope is 2,028,426,874 bytes
(1.889 GiB), 15,896 bytes above the previous ledger. Its nominal remaining
allowance is **119,056,774 bytes (113.54 MiB)** before this audit's metadata.
That historical scope excludes E's retained outputs and builds.

Counting local/build/generated in **both checkouts** gives **3,291,735,352 bytes
(3.066 GiB)**, exceeding the shared 2,147,483,648-byte cap by **1,144,251,704
bytes (1,091.24 MiB)** before this audit. This report does not silently grandfather
E or grant a new budget. New audit metadata is additional retention, 13,452,894 bytes (12.83 MiB); final exact accounting is in `allocation.json`.
Including it, shared retention is **3,305,188,246 bytes**, with a **1,157,704,598-byte
deficit**. Historical-scope headroom after audit is 105,603,880 bytes (100.71 MiB). Games/ISO/SDK inputs
are shown separately and remain protected; counting them too only worsens the
shortfall. Git/source/toolchain storage is outside this experiment ledger.

`statvfs` free space was 29,907,984,384 bytes (27.85 GiB) at final source
verification, comfortably above 10 GiB. APFS Data volume is internal, UUID
`5EF6BDA5-5C51-4873-921D-1A76F01E7B8E`; `/Volumes` exposed only Macintosh HD.
No external preservation destination was available or capacity-verified.

No inventory files have multiple hardlinks, and no inode sharing was found.
The only symlink in the scoped trees is `E/games/jak1/disc.iso`, resolving to
the existing ISO in E. No local/build/generated directory links were found.
The wgpu dependency is an explicit absolute library path under E/third_party,
not a copied SDK in I. APFS clone extents cannot be established from stat/du;
content equality is not proof of shared physical storage. Allocated block sums
are not exclusive blocks, and deletion savings may be smaller due to clones
or APFS snapshots. Logical quota never discounts that possible sharing.
Historical temporary peaks were not recorded and cannot be reconstructed from
current sizes. No large staging copy was created by this audit.

## Identity verification and dependency map

32,031 report/input checks were performed: 32,027 passed and four historical
runner-identity checks failed. All recorded per-case artifact hashes, sealed
case JSON records, generated-file inventories, ISO/ELF checks and saved-prefix
snapshot hashes checked successfully. Files were stable during hashing and the
final stat pass. A second complete pass rehashed all regular files and checked
all 28,274 inventory entries: zero content or identity changes. A current manifest is evidence of current identity, not a
backup or attestation of build-to-source provenance.

The four mismatches are existing binary path reuse:

| Historical report under I/local/experiments | Runner path under I |
| --- | --- |
| issue4-all-510 | build/issue4/ps2run |
| issue4-chains-510 | build/issue4/ps2run |
| issue4-segments-510 | build/issue4/ps2run |
| issue4-flags-validation-510 | build/issue4-flags/ps2run |

None of those four expected binary digests was found elsewhere in the scoped
inventory. This is an exact historical executable-reproduction gap, not a
failed sealed-output hash. Do not overwrite reports or claim that today's
binary is the historical executable. All current binaries remain protected.

| Evidence / use | Required preserved dependencies |
| --- | --- |
| E/local/experiments/jak1-overnight-20261020-224647 (24 completed cases; 332,294,723 bytes) and pilot | E/build/native-jak1/ps2run, E/generated/jak1, ELF, user ISO, manifest snapshots, source/toolchain provenance |
| I issue4-validation/all/chains/segments reports, including cancelled/partial results | I/generated/jak1; I/build/issue4 archives and current runner; local/issue4 replay tools, traces, source fragments and provenance; original snapshot inputs |
| I issue4-flags-validation/check reports and long invocation vu-limit snapshot | I/generated/issue4-flags; I/build/issue4-flags archives, runner and table object; local/issue4-next/recorded-vu and verification files |
| I issue4-prefix-8192 and issue4-prefix-q-fixed-8192 | The five vu-limit input files under issue4-flags-check-validation-510/boot-idle--vu-chain-check--1--f29ec88a2acf; prefix replayers; corrected generated VU sources; flags archives; wgpu |
| I issue4-q-images-510; reference source captures | local/issue4-q-images/{ps2run,build.py,build.json,preflight.json,comparison.json,manifest.json}; local/issue4-prefix/q-fixed generated files/objects; flags archives; SDL and wgpu; ISO/ELF |

Required preflight/build/comparison/final-validation JSON files were read.
Archive/object fingerprints in the Q-image build and prefix build were rehashed
successfully. The Q-image binary and corrected-prefix binary match their sealed
reports. Preserve all completed experiment directories, logs, captures, misses,
cards, packets, traces, snapshots, historical manifests, translations and local
build/analysis scripts. Content duplicates inside sealed results are **not**
cleanup candidates. Source inputs and uncommitted work are never candidates.

The 98 available Q-image captures still match their recorded hashes; requested
5/10/15/20 captures remain absent. Prefix equality is partial, not whole-chain
or independent correctness. This audit changes no expectations or tolerances.

## Concrete cleanup candidate A — approved and completed

**Only** the 3,294 exact file paths in the private `candidate-A.json` allowlist:
loose `.o` files below `I/build/issue4/CMakeFiles/ps2{game,runtime}.dir/` and
`I/build/issue4-flags/CMakeFiles/ps2{game,runtime}.dir/`, excluding both
`vu1_table.cpp.o` files used by archived offline link commands.

Each candidate's complete bytes were independently SHA-256 matched against a
uniquely named member in its own retained static archive. A read-only parser
verified actual ar member bytes, including BSD extended names; this is stronger
than inferring duplication from filenames. The allowlist records exact path,
size, allocated blocks, mode, digest, archive path/digest and member name.

- Logical saving: **209,538,888 bytes (199.83 MiB)**.
- Candidate allocated blocks: **216,854,528 bytes (206.81 MiB)**; physical free
  gain is unproven until measured after an approved operation.
- Keep all four `I/build/{issue4,issue4-flags}/libps2{game,runtime}.a` archives,
  all executables, both table objects, every generated/source/provenance file,
  and everything in local/ unchanged. No primary-checkout file is selected.
- Exact preservation locations are those four existing archives; their verified
  member copies already occupy retained disk. No new archive capacity or copy
  is required. They are on the same volume and are **not** an independent backup.
  If an independent backup is required, stop until an actual destination is
  supplied and capacity-verified; do not create a same-volume archive by default.
- Cleanup temporarily prevents relinking via the loose objects. Archived
  executables and the documented offline link commands remain usable because
  their table objects and archives stay present. Restore before using CMake:
  do not let CMake rebuild these preserved historical directories from new source.

Proposed execution, only after approval of this exact allowlist and renewed
owner/process/lock checks:

1. Freeze I and rerun `python3 A/local/artifact-audit-20261021/candidate_ops.py verify`.
   Rehash the allowlist against `allocation.json`; require its recorded digest.
2. Unlink only those verified regular files, with all allowlist/archive checks
   completed before the first mutation. Reject symlinks or changed files. No
   wildcard deletion, directory removal, `git clean` or build invocation.
3. Re-measure logical totals and free space. Verify every noncandidate inventory
   path/hash and every sealed report/case artifact; record freed bytes and any
   APFS sharing discrepancy. A partial interruption leaves remaining objects
   alone and is recorded explicitly.

The approved prune command below was executed once on 2026-10-21. It
checks the exact manifest digest, obtains the common lock and revalidates every
candidate/archive before unlinking anything. Renew owner/process checks first;
locking does not stop noncooperating build tools.

```sh
python3 /Users/dallascarraher/Developer/Eco-artifact-audit/local/artifact-audit-20261021/candidate_prune.py --approved-manifest-sha256 328ace45a62b46118b3e38fe1c29c64e323ffef0b65db49f604a0ea3126a2e36
```

Exact restore command, prepared but **not run**:

```sh
python3 /Users/dallascarraher/Developer/Eco-artifact-audit/local/artifact-audit-20261021/candidate_ops.py restore
python3 /Users/dallascarraher/Developer/Eco-artifact-audit/local/artifact-audit-20261021/candidate_ops.py verify
```

For each missing object the restore program first verifies its archive, obtains
`ar -p <archive> <unique-member>`, verifies size/SHA-256 before writing, creates
only the absent original path with exclusive creation, and restores its mode.
Existing files must already match. Restore needs 209,538,888 logical bytes plus
filesystem overhead; reserve **256 MiB** and require >=10 GiB free throughout.
No rebuilding is needed for exact object-byte restoration. Timestamps/inodes
will differ; byte and mode identity are the restoration contract.

After A, combined pre-audit retention would still be **3,082,196,464 bytes**,
934,712,816 bytes above 2 GiB before audit metadata. A is useful duplicate
elimination, **not sufficient authorization or capacity for new diagnostics**.
No further primary build, historical binary, generated source or sealed result
is proposed for removal. Larger archival needs an actual destination and an
explicit agreement about retained evidence/budget accounting.

## Shared allocation and serial execution handoff

The original/pilot reports debit more time than the earlier issue-4-only
"under 20 minutes" statement. Recorded game subprocess time across both trees
is **3,403.559 seconds**. Reported cumulative active batch time, plus the two
prefix pairs, is **3,411.393 seconds**; synthetic toolchain time is separately
0.017 active seconds. Largest recorded game subprocess: 161.780 seconds.
Unreported historical standalone replays have no complete timing ledger;
neither these sums nor the earlier prose establish an exact all-history total.

For planning, debit **7,200 seconds** of the 14,400-second shared ceiling:
3,411.393 measured active seconds plus 3,788.607 seconds held for unledgered
history. This is a conservative allocation, not a claim to have measured the
missing history. If reconciliation exceeds that reserve, stop and debit more;
never erase earlier time. No new active experiment time was used by the audit.

**Effective allocation now: coverage 0 bytes/0 execution seconds; reference
0 bytes/0 execution seconds.** Both may read evidence and design original tests
without creating experiment artifacts. Builds, synthetic executions that write
products, game replay and reference capture wait for storage admission.

Single proposed release envelope, conditional on an explicit accounting-scope
resolution or a separately approved plan that actually fits the shared cap:

| Owner, strictly in order | New retained bytes | Peak extra bytes, including retained | Active experiment time |
| --- | ---: | ---: | ---: |
| codex/issue-4-vu-coverage | 32 MiB | 48 MiB | 900 s total |
| codex/issue-5-startup-reference, after coverage release | 32 MiB | 48 MiB | 900 s total |
| Shared audit/report overhead reserve | 16 MiB | 16 MiB | no execution |

The 16 MiB reserve includes this audit; it is not granted again per session.
Allow 96 MiB of total shared headroom for the proposed serial envelope,
including previous retained results and temporary peaks. Builds require a
separate measured peak estimate within that same envelope, not an implicit
exception. Time leaves 5,400 seconds unallocated after the historical debit
and two conditional slots. Every subprocess remains <=900 seconds; the
coverage continuation/instruction guards remain unchanged. Going beyond the
aggregate continuation guard requires a separate policy decision.

Before either slot: reconcile the latest central ledger, >=10 GiB free and
remaining logical/peak budget; inspect processes; acquire one common POSIX flock
at `A/local/artifact-audit-20261021/serial.lock` for the entire slot, including
builds and synthetics. Record PID, owner, start, reserved peak and cumulative
active debit in the central ignored ledger. All sessions must explicitly adopt
this cross-checkout lock: existing harness locks alone are checkout-local.
Use each task's dedicated checkout/private build and a new unique output path.
Do not share writable generated/build/game-output directories or grant both
slots concurrently. Monitor disk/output/active time through execution; report
actual retained/peak/time before releasing the lock and handing off ownership.
No session was messaged or started by this audit.

Coverage's smallest next work is read-only checkpoint/state design around the
saved vu-limit invocation, followed after admission by original finite synthetic
validation. Reference can plan scene alignment from existing frames 480/510;
its separate task must identify emulator, BIOS and configuration before any
capture. Their availability was not audited here. Neither task may infer
correctness from agreement between Eco paths.

The initial candidate-A approval gate is satisfied. Broad cleanup approval
does not reset the shared cap or authorize game/rebuild execution contrary to
the original task's limits. No further cleanup or cross-session execution was
started. The final accounting and remaining prerequisite follow.


## Approved cleanup execution and final accounting

The user approved the exact cleanup and necessary work within the original
preservation scope. At 19:08 UTC, the existing worktree revisions and clean
states were unchanged. Renewed process, open-file and lock inspections found
no active Eco diagnostic/build/emulator or build/lock consumer. No new
AGENTS.md was present. The approved allowlist digest remains
`328ace45a62b46118b3e38fe1c29c64e323ffef0b65db49f604a0ea3126a2e36`.

Before mutation, all **28,274** original inventory entries were reverified,
and all candidate/archive hashes were checked again. The prepared prune
command acquired the common exclusive flock and removed exactly **3,294**
regular, singly linked objects. It removed no directories and ran no builds.
Afterward, all **24,980 noncandidate entries** were rehashed/re-statted against
the initial inventory: **zero content or identity changes**. All selected
objects are absent. The four restore archives and both table objects remain;
all primary-checkout files, generated sources, binaries, completed batches,
snapshots, captures, logs and provenance remain unchanged.

| Result | Bytes |
| --- | ---: |
| Exact logical storage removed | 209,538,888 (199.83 MiB) |
| Removed objects' allocated block sum | 216,854,528 |
| Observed available-space increase during cleanup | 197,574,656 (188.42 MiB) |
| Combined local/build/generated retention after cleanup | 3,082,196,464 |
| Audit metadata including post-cleanup ledger | 13,461,781 |
| Final shared logical retention | **3,095,658,245 (2.883 GiB)** |
| Remaining shared allowance | **−948,174,597 (904.25 MiB deficit)** |
| Free disk at final allocation measurement | 30,090,526,720 (28.02 GiB) |

The observed free-space delta is system-wide; background allocation and APFS
sharing/snapshots prevent attributing it exclusively to unlinking. There was
no archive/extraction staging peak: deletion reduced retention directly,
with only small audit records added. Historical peak uncertainty remains.
Exact restore remains the two commands above, requiring a 256 MiB reserve;
they were not run because doing so would undo the approved saving.

The initial ledger is retained as history. The authoritative current ledger
is `A/local/artifact-audit-20261021/post-cleanup-allocation.json`; the complete
operation/result record is `approved-cleanup.json` in the same directory.
The initial inventory and exact allowlist remain available for restoration
and verification. Original worktree Git states remain clean.

The investigation-only historical scope is now 1,818,887,986 bytes, leaving
315,133,881 bytes (300.54 MiB) after audit metadata. That figure still excludes
primary-checkout retention; it is **not** new shared admission capacity.
The combined scope remains over cap, so coverage/reference effective execution
allocations remain **zero**, with the previously documented serial envelope
conditional. No game subprocess time was added; the time debit/reserves are
unchanged. Read-only evidence analysis and experiment design can proceed.

No independent archival destination was available. Additional recoverable
build material exists, but primary builds belong to the preserved issue-1
worktree and further CMake metadata includes build provenance. Removing these
without a reviewed preservation/dependency plan would exceed the evidence
protection established here. Deleting protected captures, source or binaries,
or silently excluding primary storage, is not a budget remedy. The precise
remaining prerequisite is an explicit resolution of the original accounting
scope, or a capacity-verified archival destination with a further exact
preservation plan. The numeric cap has not been increased.
