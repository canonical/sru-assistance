---
description: >-
  Ubuntu Stable Release Updates (SRUs) — the complete workflow for SRU work in
  /root/SRUs: workspace layout and naming conventions, per-bug lp-folders, the
  SRU pipeline, acceptance criteria, bug documentation template, -proposed
  verification, release checklist, and the golden rules that always apply.
---

# SRU — Ubuntu Stable Release Updates (state of the art)

**Stable Release Updates (SRUs)** are package updates to a *currently
supported Ubuntu release*. Once a release has been published, updates for it
are only released under strict criteria and a special procedure — so that
stable releases remain stable and predictable to users.

This skill is the canonical reference for **all SRU work done in this
workspace** (`/root/SRUs`). The workspace is deliberately self-contained — it
may become a standalone GitHub project used by others — so keep everything
inside it, keep it clean, and never store credentials or tokens in it.

Upstream documentation this skill is based on (fetched 2026-11-27; upstream
wins on conflict):

| Topic                          | URL                                                        |
|--------------------------------|------------------------------------------------------------|
| SRU entry point                | https://ubuntu.com/project/docs/SRU/stable-release-updates/ |
| Perform a standard SRU         | https://ubuntu.com/project/docs/SRU/howto/standard/        |
| Requirements (what qualifies)  | https://ubuntu.com/project/docs/SRU/reference/requirements/|
| SRU bug template               | https://ubuntu.com/project/docs/SRU/reference/bug-template/ |
| SRU verification (-proposed)   | https://ubuntu.com/project/docs/SRU/reference/sru-verification/ |
| Pending SRU report             | https://ubuntu-archive-team.ubuntu.com/pending-sru.html    |

## Golden rules — always apply

1. **Never upload or post anything without an explicit OK.** No `dput` (to any
   target), no Launchpad bug comment / attachment / tag change, no `git push`,
   nothing public or irreversible. Prepare everything, present it, and wait
   for the explicit go-ahead — every single time.
2. **Never touch the GPG key without an explicit OK** (`debsign`, `gpg
   --sign`, any signing operation). Signing and uploading are the user's
   actions (or happen only on explicit instruction).
3. **All SRU data lives under `/root/SRUs`.** Per-bug artifacts go in the
   `lp<NNNNNNN>/` folder, never scattered elsewhere. **Credentials NEVER go
   into the repo — not even into git-ignored folders**: tokens stay in
   `~/.launchpadlib/`, GPG keys in `~/.gnupg/`, both outside the repo. The
   repo may be pushed to GitHub (public) at any time — treat everything
   inside it as publishable.
4. **Verify the Launchpad bug number before any write to Launchpad**: re-read
   it from its source, fetch it (e.g. `lp_ppa.py bug-info --bug N`), and
   check the title matches the package and subject. A transposed digit lands
   a file on somebody else's, possibly public, bug. Always reference bugs by
   the **canonical short URL** `https://bugs.launchpad.net/bugs/NNNNNN` —
   never project-qualified forms like
   `https://bugs.launchpad.net/<project>/+bug/NNNNNN`.
5. **Never poll Launchpad (or any external service).** After a PPA test
   upload, do **not** check the build status on my own — the user tells me
   when, or I explicitly ask first because a next step depends on it. A
   **completed build** is sufficient to proceed (its binaries are
   downloadable from the build page's "Built files"); the *publishing*
   phase can take very long and is never waited on.
6. **Process EVERY affected in-service release, in order: development
   release first, then newest → oldest affected release. Never skip an
   affected release in between** — a leg is only skipped when the user
   explicitly says so. Every leg gets the *full* treatment (all gates +
   per-leg LP checklist, pipeline step 17); an upload "go" covers the
   entire leg, never just the dput.
7. The global packaging rules apply on top of this skill:
   `~/.config/opencode/AGENTS.md` → `/root/docs/packaging-guidelines.md`
   (human-in-the-loop tiers, private-bug handling, lintian, quilt, debdiff,
   long-running commands). The **Launchpad**, **dput** and **debsign** skills
   cover their respective mechanics.
8. **Prove before you present.** No MR, no push, no "ready to sign/upload"
   until the exact source package was **built** (locally in a clean chroot
   *with* the build-time tests, then in the PPA on all arches) and its
   **autopkgtests pass** (→ *Build-and-test gate*). Never call something
   "built" or "ready" that was not built; say exactly what was checked.
   (Incident LP #2062119/#2172071, 2026-12-09: a reworked patch was handed
   over as "ready" after it had only been applied, never compiled; it failed
   on every arch and the user had to reset the MRs to Work in progress.)

## Workspace layout & naming conventions

```
/root/SRUs/                          # git repo (branch main; prefixless tags 0.0.0, …)
├── README.md                        # this project
├── .gitignore                       # lp[0-9]*/ case folders are never committed
├── skills/
│   └── sru.md                       # THIS skill — canonical state of the art
├── templates/
│   └── sru-bug-description.md      # fillable SRU bug template (upstream verbatim)
└── lp<NNNNNNN>/                     # one folder per Launchpad bug — created on demand
                                      # LOCAL ONLY (git-ignored) + Launchpad — never in git
```

The skill is registered with OpenCode via the symlink
`~/.config/opencode/skills/sru.md → /root/SRUs/skills/sru.md`; the content
only ever lives here.

### Per-bug folders: `lp<NNNNNNN>`

Everything about one SRU lives in `lp<real-bug-number>` (e.g. `lp2054321`):
debdiffs, Debian source packages, notes (`notes.md`), test scripts, logs,
scratch state. Test/dry-run bugs use `8888888` (`lp8888888`); `7777777` is
only the changelog placeholder, never a folder name.

**Always create a `notes.md`** in every case folder — bug summary + links,
analysis (affected releases), plan and state ("what's done / pending /
blocked"), decisions and open questions — and keep it current as the SRU
progresses. It is the durable per-bug memory (the skill stays cross-bug).

**Case folders are local-only** — git-ignored (`.gitignore`: `lp[0-9]*/`),
never committed. Their durable homes are exactly two: this local folder and
Launchpad (bug description + attachments).

Worked example:

```
lp2054321/                                              # SRU of libtraceevent 1.9.0-2 → 1.9.0-2ubuntu1 (tenacious)
├── notes.md                                            # bug/SRU state, decisions, TODOs
├── debdiff_libtraceevent_tenacious_from_1.9.0-2_to_1.9.0-2ubuntu1.diff
├── libtraceevent-1.9.0_tenacious/                     # source package tree, iteration 1
├── libtraceevent-1.9.0+ppa1_tenacious/                 # rebuilt iteration 2 (+ppaN suffix)
└── verification.md                                    # -proposed test results (also posted as bug comment)
```

### Debdiff naming (`debdiff_` prefix)

`debdiff_<package-name>_<ubuntu-release-codename>_from_<old-version-string>_to_<new-version-string>.diff`

Example: `debdiff_libtraceevent_stonking_from_1.9.0-2_to_1.9.0-2ubuntu0.1.diff`
(versions without epoch). Do **not** use debdiff's default naming. One
debdiff per version transition, kept in the bug's `lp<NNNNNNN>/` folder.

### Git

The workspace is a standalone git repository (branch `main`), versioned
with plain numeric tags (`0.0.0`, …). Commit style follows the global
guidelines: short subject line (≤ 72 chars) plus an optional brief body,
one logical change per commit. The repo stays **local** — pushing it
anywhere needs an explicit OK, as does every commit/tag. Tracked content:
skill, templates, README — **never** the `lp<NNNNNNN>/` case folders
(`.gitignore`d; they live only locally and on Launchpad).

### Debian source package folders

`<package-name>-<version-string>_<ubuntu-release-codename>` — e.g.
`libtraceevent-1.9.0_tenacious`.

**Multiple iterations of a source package** append `+ppaN` to the version
string, `N` an integer that increases by one per new iteration:

- `libtraceevent-1.9.0+ppa1_tenacious`
- `libtraceevent-1.9.0+ppa2_tenacious`
- …

> Sorting note (from the global guidelines): `+ppaN` sorts *above* the plain
> version, `~ppaN` sorts *below*. **Folder names keep `+ppaN`; PPA test
> uploads carry `~ppaN`** (→ *PPA test builds*, "Version suffix of PPA test
> builds") — and a `+ppaN`/`~ppaN`-suffixed version is never the final
> uploaded revision: drop the suffix and finalize the real Ubuntu version
> before any real upload (needs all-pocket check via `rmadison`).

### Quilt patches — always DEP-3 compliant

Every quilt patch we create or carry gets a **DEP-3-compliant header**:

- `Description:` — what the patch does and why (user-readable).
- `Origin:` / `Applied-Upstream:` — upstream commit URL (plus `Author:`)
  when the patch is a cherry-pick/backport.
- `Bug-Ubuntu: https://bugs.launchpad.net/bugs/NNNNNN` — **canonical
  short URL**, never the long `/ubuntu/+source/<pkg>/+bug/` form.
- `Forwarded:` — the upstream issue URL once forwarded; then **no**
  additional `Bug:` line pointing to that same resource (redundant).
- `Last-Update:` — ISO date of the backport.
- Match the package's existing patch style (naming scheme, `series`
  placement) — see the **quilt** skill for mechanics.

## Release landscape & affected-release triage

**In-service Ubuntu releases (as of 2026-11-27 — re-check at the start of
every SRU, the set shifts with each release):**

| Release    | Codename  | Role                                  |
|------------|-----------|---------------------------------------|
| 24.04 LTS  | noble     | oldest in-service LTS — SRU target     |
| 26.04 LTS  | resolute  | current LTS                           |
| 26.10      | stonking  | current interim release               |
| 27.04      | tenacious | **development release**               |

**Out of service — skip without checking** (at this time): 24.10 oracular,
25.04 plucky, 25.10 questing.

**Fix ordering (user rule):** an SRU fix is applied to the current
**development release first**, then from **newest to oldest** affected
release. (Upstream SRU policy: the dev release must be fixed and its bug
task *Fix Released* before an SRU is accepted — unless the dev release is
not yet open.)

**Triage — is release X affected?**

1. Hint the initially-targeted release from the bug **title**
   (`[UBUNTU 24.04]` prefix) and **tags** (`targetmilestone-inin2404`
   etc. — often unset, then the title is the only hint).
2. Bugs can also carry each affected Ubuntu release as a **series task** —
   check the bug's *Affects* table (rows like "zlib (Ubuntu Lunar)" — see
   https://bugs.launchpad.net/bugs/2002511), i.e.
   `[t.bug_target_name for t in bug.bug_tasks]` via launchpadlib. One LP bug
   per issue, with one task per affected series.
3. `rmadison -a source <pkg>` → newest version **across all pockets**
   (`release`, `-security`, `-updates`, `-proposed`). **rmadison
   automatically skips releases that are no longer in service** — the
   quick way to list only the relevant releases.
4. `pull-lp-source -d <pkg> <suite>` (download-only) and check the exact
   upstream source file in the tarball — no need to unpack the whole tree:
   `tar -xJf <pkg>_<v>.orig.tar.xz --wildcards '<pkg>-*/<path>' -O | grep …`
   Also check `debian/patches/` for an existing Ubuntu backport of the fix.
5. Compare against the upstream fix: **sourceware gitweb/bugzilla are
   Anubis bot-blocked** — use `https://api.github.com/repos/bminor/glibc/…`
   instead (mirror archived 2026-02, but commits are current; **release
   tags stop around 2.42**, so use commit dates + the Ubuntu tarballs as
   ground truth, not tags).
   Caveat: `pull-lp-source` prints `Public key not found, could not verify
   signature` for Ubuntu dscs (LP signing key not in the local keyring) —
   always report that explicitly, never gloss over it; orig tarballs may
   still carry a gpg-verifiable upstream `.asc`.

## The SRU pipeline (end to end)

```
bug number → read & investigate → triage affected in-service releases
  → find/develop the fix (upstream cherry-pick if available)
  → source build (development release first, then SRUs newest → oldest)
  → lintian gate → minimality check on the debdiff
  → user debsigns → dput to PPA lp<NNNNNNN> (test build, all arches)
  → SRU bug documentation + upload/sponsorship → "Unapproved" queue
  → SRU team reviews upload + bug documentation
  → accepted into -proposed → builds
  → QA / Test Plan executed in -proposed, results posted to bugs
  → verification-done-<series> tags set
  → ≥ 7 days aging in -proposed, no blockers
  → released to -updates            (never Fri/Sat/Sun)
  → monitor bug mail ≥ 1 week for regressions
```

Step by step, **fine-grained** (each step = one action, roughly one command —
kept granular so parts of the flow can be automated later). Standard SRU;
special types see upstream "special" how-to.

**Phase A — intake & analysis (read-only, fully automatable):**

1. **Fetch the bug** by number from the canonical URL
   (`https://bugs.launchpad.net/bugs/NNNNNN`) — description, comments, tags,
   attachments, *Affects* series tasks; note the initially targeted release
   (title prefix, `targetmilestone-*` tag).
2. **Investigate the issue** — reproducer, root cause, affected upstream code,
   linked upstream bugs/commits.
3. **Triage affected in-service releases** — `rmadison -a source <pkg>`
   (auto-skips EOL), `pull-lp-source -d` per release, check the code in each
   tarball, check `debian/patches/` for existing backports (→
   *Release landscape & affected-release triage*).
4. **Find the fix** — upstream commit(s) to cherry-pick if available (often
   trivial, as in LP #2176181) — **else develop one** (and consider
   forwarding upstream); verify it applies per affected release.

**Phase B — package the fix (repeat per release, dev release first):**

5. **Check qualification** — SRU criteria (*What qualifies*), special SRU
   type, *General requirements* (dev release fixed first; minimal change).
6. **Pull & unpack** the base source: `pull-lp-source <pkg> <suite>`,
   `dpkg-source -x <pkg>_<ver>.dsc`.
7. **Create the quilt patch** with a **DEP-3 header** (Origin / Bug /
   Bug-Ubuntu canonical URL / Author / Last-Update), `quilt add` the
   file(s), edit, `quilt refresh`; register in `series`; then the
   **quilt fuzz check** over the whole series — no patch, old or new, may
   report fuzz (→ *Quilt fuzz check*).
   **Per-release delta check** — never assume the dev-release patch set fits
   an older release: diff `debian/tests/` (control, scripts, `*.patch`) and
   `debian/patches/series` between the dev release and the target release.
   For every Ubuntu patch that is applied at **test time** (e.g.
   `patch -p1 < debian/tests/*.patch`) run `patch --dry-run` after *each* of
   our patches, cumulatively, to find the one that conflicts. If an Ubuntu
   patch already neutralises what our patch fixes, prefer **dropping our patch
   for that release** (smaller delta) and say so in the SRU text.
   (Incident: resolute ships `d/tests/autopkgtest-specific.patch`, absent in
   stonking/tenacious. Our last patch rewrote the same line, 2 of 3 hunks
   failed, so every resolute autopkgtest would have failed at the patch step
   while all PPA builds were green.)
8. **Add the changelog entry** — `dch -v <new-version> -D <suite>
   --urgency=…`; active voice, compact, `LP: #NNNNNN`, ≤ 80 columns,
   paths abbreviated `d/`, `d/p/` (→ *Changelog entry style*).
9. **Build the source package** — `dpkg-buildpackage -S -d -uc -us`
   (unsigned).
10. **Lintian gate** — `lintian -EvIL -pedantic` on new **and** original
    `.dsc`; report errors (blockers) + warnings (OK if pre-existing).
11. **Minimality check** — `debdiff old.dsc new.dsc`, read it, confirm
    *exactly* the intended minimal delta.

**Build-and-test gate (between steps 11 and 12; mandatory before any MR,
push or "ready to sign"):**

- **Build the exact source package** (same version string, same files) locally
  in a clean chroot **with the build-time tests** — no `nocheck`, so unit
  tests get compiled — and then in the PPA on all arches (step 15). Also build
  the **final** version (without `~ppaN`), not only the `~ppaN` test version.
  **A patch that applies is not a patch that compiles**; any rework of a patch
  for another release needs a real build.
- **A green PPA build is not a passing autopkgtest.** Run the release's own
  packaged autopkgtests (`debian/tests/*`) against the exact source/binaries
  on every arch available, before the MR. When the bug *is* an autopkgtest
  failure this is the point of the SRU.
- **Timing-dependent tests need LOOPS** (10+ runs; valgrind-only loops on the
  slowest arch, but run tests in the order the package's `debian/tests/control`
  implies — a later test may rely on state left by an earlier one) and a
  **control run** without the fix. A single-run ablation cannot show a ~10%
  flake (case: a fix was dropped after one clean run, then restored — 4
  failures in 23 runs without it, 0 in 29 with it). Do not poll or log in to
  the test host while a loop runs when the test is sensitive to stray system
  activity. Keep **all** results, also discarded runs, in a test matrix file in
  the case folder.
- **Test-runner honesty**: if the runner builds with `nocheck` or needs a host
  accommodation (e.g. a CPU-mask patch only on the TEST source), record it in
  the matrix and never let it enter the shipped source.
- **Verify that downloads/greps were non-empty** before claiming "identical"
  (an empty input compares equal).
- **Build the final source the way the sponsor builds.** We do not know
  exactly how a sponsor builds; **assume `sbuild` locally with the `unshare`
  backend** (Launchpad's buildds still use schroot, so a green PPA build does
  not show unshare-only failures). Set it up once: a tarball
  (`mmdebstrap --variant=buildd --mode=unshare <series>
  ~/.cache/sbuild/<series>-<arch>.tar.zst <mirror>`) and an `/etc/subuid` +
  `/etc/subgid` entry for the build user, then
  `sbuild --chroot-mode=unshare -d <series> --no-run-autopkgtest <pkg>.dsc`.
  Run it on the **base** source too to see which failures were already there.
  (Case LP #2062119: resolute libtracefs failed with `fakeroot not found`
  because of an empty `Rules-Requires-Root:`; a sponsor found it, the PPA did
  not.)
- **Where does the autopkgtest run? Check `Restrictions:`** in
  `debian/tests/control`. A test with `isolation-machine` runs in a **VM with
  the release's own kernel**. Without it the archive runs the test in an **LXD
  container that shares the worker's host kernel** (noble hosts, 6.8.x), also
  for newer releases. Kernel-facing tests (tracefs, BTF, kprobes, ring-buffer
  mmap, page size) can therefore behave differently on the archive's
  containers, in a VM, or on a developer machine with a newer kernel (case:
  libtraceevent `read BTF` skipped or passed in the archive, failed on a 7.x
  kernel — with the unmodified archive package too). **Before interpreting a
  log, read its header**: the `command line:` (`-- lxd …`, `--vm` or not) and
  `testbed running kernel:`. For kernel-facing tests run them **in a VM with
  the release's own kernel as well as in a container**, and prove that a
  failure is pre-existing by running the **unmodified archive package** in the
  same environment (and `migration-reference/0` in the archive).
- **Test-host hygiene** (timing- and state-sensitive tests):
  - After any aborted/killed run **reset the tracing state** (current tracer,
    enabled events, leftover instances); left-over state made later runs spin
    in a read loop ("hang") and produced invalid results.
  - Do **not** poll or log in during a loop; use one waiter that reads once at
    the end. Compare a *quiet* loop with a *polled* loop, and record strays
    with a test-source-only debug patch (never shipped).
  - Match the archive's limits (e.g. the soft `nofile` limit; autopkgtest's
    runner resets `ulimit` via PAM, so set it in `/etc/security/limits.d/` on
    the test host and record that in the matrix).
  - Test output goes through a pipe and is block-buffered: the last test name
    in a log is unreliable for locating a hang.
  - Never `pkill -f` a pattern that is part of your own command line.
- **Reverse dependencies of every affected release up front**
  (`reverse-depends -r <series> <binary>` plus `-b`): run their autopkgtests
  with the archive libraries (control) and with the PPA libraries.
- **Evidence discipline**: label a cause as *hypothesis* until a test shows
  it, and correct statements that turn out wrong, in the same message.

**Phase C — test build (user-gated):**

12. **debsign** — print the copyable `debsign -k <16-char-key-id> …`
    line for the user; verify the signature afterwards.
13. **PPA prep** — `lp_ppa.py ensure --name lp<NNNNNNN> --proposed
    --arches …` (all `debian/control` arches + `amd64v3` for amd64
    packages) if the PPA does not exist yet.
14. **dput** — `echo "yes" | dput ppa:<lp-user>/lp<NNNNNNN>
    …_source.changes`.
15. **Build status — only on user signal, never poll.** Assess per arch;
    **riscv64 is extremely slow → normally do not wait for it** (proceed
    with the other arches). A build marked *failed* **with no build log**
    is a Launchpad infrastructure issue → **simply restart the build** and
    re-check later. A *completed* build suffices (fetch `.deb`s from its
    "Built files"), never wait for publishing. After the relevant builds:
    **binary lintian vs baseline** and **test runs** (→ *PPA test builds*).
    **Rejected uploads are silent**: when the user reports "uploaded" /
    "builds complete" and an expected source/version is missing in the PPA,
    report it and ask the user to check the rejection mail (case: a `~ppa2`
    was rejected because of a typo). Look only on the user's signal.

**Phase D — SRU documentation & upload (per SRU leg, user-gated):**

16. **Document the SRU** on the bug via the
    [SRU bug template](#documenting-the-bug) — impact, test plan, risk
    analysis, other info; this is what the SRU team reviews.
17. **Route the upload** — two ways to get the patched packages into the
    archive; **ask the sponsor first (debdiff route)** — the sponsor then
    either accepts the debdiff or asks for a git-ubuntu MR (their
    decision, not knowable in advance):
    - **Debdiff route (default):** an uploader or sponsor uploads based on
      the **debdiff** attached to the bug **and/or the PPA test builds** —
      attach the debdiff (checklist below) and subscribe
      `ubuntu-sponsors` to request sponsorship.
    - **git-ubuntu route (optional alternative):** an uploader or sponsor
      asks for a **git-ubuntu merge request** — branch off the package's
      git-ubuntu repo (`git://git.launchpad.net/ubuntu/<pkg>` /
      `https://git.launchpad.net/ubuntu/+source/<pkg>`), push the fix,
      open a **merge proposal** against the target repo and request
      `ubuntu-sponsors` review.
    - **Both routes may coexist**: offer the MR and attach the debdiffs as
      alternatives for the sponsor. Remove superseded debdiffs (outdated
      attachments only with the user's OK).
    - **git-ubuntu commit hygiene** (sponsors check commit boundaries and fix
      wrong ones): one logical change per commit; `d/control: update-maintainer`
      touches only `debian/control`; ALL changelog work goes into ONE last
      "changelog" commit; check every commit with `git show --stat <commit>`
      before pushing. `git checkout <commit> -- <file>` stages the file — check
      `git status` / `git diff --cached` before the next commit. Quilt patches
      need `git add -f` (upstream `.gitignore` often ignores `patches`). No
      push/MR before all `Forwarded:` URLs are final; no force-push after the
      review started. The git-ubuntu pre-commit hook rejects an inherited empty
      `debian/.debhelper/...` directory; if committing with `--no-verify`,
      **disclose it** to the sponsor.
    - (Or: direct upload by an entitled uploader — sets the relevant bug
      task *In Progress*.) In this workspace: the agent prepares
      everything and the **user** uploads after explicit OK — see golden
      rules. For **universe** packages the user (a MOTU) uploads to the
      development release *and* to stable releases directly; stable
      uploads still land in the SRU queue (Unapproved) for review by the
      SRU team.
    **Per-leg LP checklist — a leg is only DONE when all boxes are ticked:**
    - [ ] series task `glibc (Ubuntu <Series>)` exists on the bug
          (`bug.addTask(target=series.getSourcePackage(name=…))`)
    - [ ] **assignee + importance mirrored** from the previous series task
          (same "Assigned to" + "Importance" — not applicable to the
          development release)
    - [ ] that task set to *In Progress* (→ *Fix Released* when accepted)
    - [ ] **project entry checked** (e.g. "Ubuntu on IBM z Systems"): if its
          status is *New/Triaged/Confirmed* → set to *In Progress* too; if
          its "Assigned to" is *Unassigned* → assign **Skipper Bug
          Screeners** (project `ubuntu-z-systems`) or **Ubuntu on IBM Power
          Systems Bug Triage** (project `ubuntu-power-systems`)
    - [ ] the leg's **debdiff attached** to the bug (minimal comment:
          version transition + fix) — one attachment **per leg**; never
          skip the leg whose upload was just triggered
    - [ ] PPA-builds comment posted **once per PPA** (all legs share the
          same `lp<NNNNNNN>`), not per leg
    - [ ] case `notes.md` evidence-matrix row updated
    (Incident: the stonking leg was uploaded but its series task + debdiff
    attachment were forgotten when moving to the next leg — caught by the
    user. An upload "go" covers the whole checklist, not just dput.)
18. **SRU team review** — address comments on upload + documentation;
    problem while still unapproved → ask for a rejection (Matrix `#sru`;
    the same version number can be reused).

**Phase E — acceptance, verification, release (mostly LP-side):**

19. **Accepted into -proposed** → package builds; track via the
    [Pending SRU report](https://ubuntu-archive-team.ubuntu.com/pending-sru.html).
20. **Verify in -proposed** (→ *Verification in -proposed*) — run the
    agreed test plan against the -proposed packages, post results as bug
    comments (user OK), flip the `verification-done-<series>` tags.
21. **Aging & release** — ≥ 7 days in -proposed, all *Release checklist*
    criteria met → SRU team releases to -updates (never Fri/Sat/Sun);
    priority SRU stuck → contact an SRU vanguard.
22. **After release** — subscribe to the package's bug mail, monitor
    Launchpad for regressions ≥ 1 week; regression → upstream
    "Report a regression" how-to.

### PPA test builds

- PPA name: `lp<NNNNNNN>` (lower case, same number as the bug) under the LP
  user — `tools/pkg-status/scripts/lp_ppa.py ensure --owner <user>
  --name lp<NNNNNNN> --displayname lp<NNNNNNN> --description …`.
- **Always enable the `-proposed` archive dependency** (`--proposed`) — test
  builds must be able to pull from Ubuntu's `-proposed` pocket.
- **Build on ALL architectures the package supports** — derive from
  `Architecture:` in `debian/control` (`any` ⇒ amd64, arm64, armhf,
  ppc64el, riscv64, s390x; no i386). **If the package builds for amd64,
  also enable `amd64v3` by default.** Never build only the *affected*
  architecture, even for a clearly arch-specific bug (e.g. s390x):
  cross-arch builds catch surprising regressions before they reach the
  archive. **For `amd64v3`, a successful build is sufficient** — no
  separate lintian run on amd64v3 binaries on top of the amd64 ones.
- When proposing a signing key (`debsign -k …`): verify with
  `gpg --list-secret-keys --keyid-format long` (no output truncation), state
  exactly where the ID came from, **use the full 16-char key ID**
  (fingerprint suffix — never the 8-char short ID), and have the user
  confirm it is the intended key. The user's signing key:
  `56DC3CDCCE178F50` (fingerprint
  `D292B3000E85B9B7F939A0B956DC3CDCCE178F50`, UID
  `Frank Heimes <frank.heimes@canonical.com>`). Public key IDs/UIDs are not
  credentials and may be stored here; private key material never.
- **Never poll the PPA build status** — polling puts load on Launchpad.
  Check only when the user says so, or after explicitly asking because a
  next step depends on the result. (Not even a single "courtesy" check
  right after the upload.)
- **riscv64 builds are extremely slow** — normally do **not** wait for the
  riscv64 builds to complete; proceed once the other architectures are
  done (report riscv64 as still pending).
- For an **arch-specific fix**, the affected architecture's build is the
  **critical result** — it proves the fix actually builds/passes there
  (LP #2176181: s390x); the remaining arches guard against cross-arch
  regressions.
- **Remote s390x test system**: once the build for the *affected*
  architecture succeeded, **ask the user** for password-less SSH access to
  a remote z Systems/s390x machine (incl. sudo) to run reproducer/tests
  on real hardware. Such a machine is **not always available** — ask every
  time, don't assume. Record the concrete host in the case folder's
  `notes.md`, **not** in this skill (the repo may go public; internal host
  details stay local).
- **Tests that can break remote access** (e.g. anything touching OpenSSL,
  sshd, PAM, networking) — learned on LP #2178514:
  - **Safety net first**: a transient dead-man timer
    (`systemd-run --on-active=15min …`) that undoes the risky change **and**
    runs `systemctl reset-failed ssh.service ssh.socket; systemctl start
    ssh.socket ssh.service`; disarm only after a **new, separate** SSH login
    succeeded. For **reboot tests** use a persistent boot-time unit instead
    (transient timers do not survive a reboot) and condition it on the real
    failure signal, not on `ssh.service` being active — it is socket-
    activated and legitimately inactive until the first connection.
  - **Report the service state separately**: `sshd -t` also fails with
    "Missing privilege separation directory: /run/sshd" when ssh.service is
    down — never read that as a failure of the package under test.
  - **needrestart restarts ssh.service** after apt runs when an sshd process
    has a removed/replaced library mapped — e.g. a test session opened while
    a provider drop-in was active, then the package purged. If the system is
    in the broken state at that moment, SSH is gone. Open the test session
    *before* installing the provider, and purge/reinstall in a separate
    connection.
  - **apt links libcrypto** (libapt-pkg): with OpenSSL's default provider
    gone, `apt update` fails for *new* sources with `Hash Sum mismatch` (the
    "received" hashes list no SHA512 — measured on LP #2178514), so the fix
    cannot be looked up in `-proposed` afterwards (`apt-get download <pkg>/
    <series>-proposed`: "Release … was not found"). Downloads and installs
    from already indexed sources still work (`apt install ./file.deb` also
    fetched the repo copy when the same version is in -proposed). A Test Plan
    must therefore enable -proposed, `apt update` and download the fix while
    the system is still healthy, *before* reproducing. (An earlier version
    of this note claimed "apt cannot download anything" — that was wrong.)
  - **needrestart trap after a reboot**: services started while a provider
    drop-in is active (ssh.service, systemd-resolved, …) map the provider
    `.so`. Purging the package deletes it, and the next apt run lets
    needrestart restart those services — if that happens while the broken
    state is active, sshd ("PRNG is not seeded") and systemd-resolved
    ("library has no ciphers" → **no DNS**, apt cannot reach any mirror) die.
    `needrestart -b` only *lists*; before reproducing, restart what it
    flags while the system is healthy (`systemctl restart …`) and verify
    that no `NEEDRESTART-SVC` line is left.
  - **Verification transcript**: store every real command with its full
    output and exit code as `<pkg>_<version>_verification_<series>.log` in
    the case folder (clean install; harness lines marked `# harness:`).
    **Never expose the local system** in it — no local host name, IP address
    or SSH key fingerprint (they appear e.g. in the test system's sshd journal
    lines): filter the log through a redaction (`<local-system-ip>`,
    `<local-ssh-key>`, "local system") and note the redaction in the log. The
    test system's own name may stay.
- A build marked **failed but with no build log** points to a Launchpad
  **infrastructure issue**, not a package problem → **simply restart the
  build** and re-check later (on user signal).
- **Never wait for the publishing phase** — it can take very long. A
  *completed build* is enough: take the `.deb`s from the successful build's
  page ("Built files"), not from published/archive binaries.
- **Binary lintian after the build** — `lp_ppa.py fetch-debs` downloads the
  produced `.deb`s (completed builds suffice), `pull-lp-source -a <arch>
  -p debs <pkg> <suite> <old-version>` pulls the original version's debs as
  baseline; run `lintian -EvIL -pedantic ./*.deb` on both (matching arch
  subsets!) and diff the tag sets — errors are blockers, warnings are OK
  only if pre-existing on the original. Beware: arch:all packages may not
  be built yet when only some arches completed. **PPA-vs-archive artifact
  caveat (LP #2176181): a "new" tag on an arch:all package can be a build-
  environment artifact, not a delta effect** — e.g. PPA-built glibc-doc
  ships upstream `ChangeLog.old/*` (→ `wrong-name-for-upstream-changelog`)
  while archive-built glibc-doc is an empty stub (→ `empty-binary-package`).
  Judge by: (a) can the source delta plausibly affect that arch:all package?
  (b) is the tag swap identical across legs/bases? If no + yes → PPA
  artifact; report, don't act, and note the SRU upload is source-only
  (archive rebuilds it its own way).
- **Version suffix of PPA test builds**: `~ppaN` — successive iterations DO
  count as newer (`~ppa1` < `~ppa2` < `~ppa10`, compared numerically;
  `dpkg --compare-versions`), and the whole series sorts *below* the plain
  final, so the final can be uploaded later without a version bump.
  **But: once the plain version itself was uploaded + accepted in the PPA
  (a *failed build still counts as an accepted upload*), any further
  `~ppaN` sorts lower and Launchpad rejects it** — for iterations after
  that point, switch to `+ppaN` (sorts *above* the plain version). The
  `+ppaN` suffix also remains for local folder names. The final package
  must differ from the tested `~ppaN` only in changelog version/date —
  verify and state it, and build it (→ *Build-and-test gate*).
- **Exact-binary checks vs the archive** (extends *Binary lintian after the
  build*): besides lintian tag sets compare the **exported symbols, SONAME and
  NEEDED** of the PPA libraries with the archive libraries; for the same
  toolchain compare the `.text` of the library to prove which code changed
  (e.g. a test-only patch must not change library code).
- **Test hosts beyond s390x**: the *remote s390x test system* rule generalises —
  ask for password-less SSH to hardware matching the failing arch/config (e.g.
  ppc64el with 64K pages). Host names stay in the case folder's `notes.md`. Run
  long jobs detached (`setsid … < /dev/null`, `ssh -f -n`) and wait with a local
  retrying waiter — long SSH sessions drop, and `pkill -f` can match its own ssh
  command line. Never bypass SSH host-key checks without the user's
  confirmation; free disk space only by deleting our own regenerable
  artefacts, and say what was deleted. Chroot bind mounts of `/dev`, `/sys`,
  `/proc` only inside `unshare --mount --propagation private`.
- **Autopkgtest environment** — see *Build-and-test gate* ("Where does the
  autopkgtest run?"): `isolation-machine` ⇒ archive uses a VM; otherwise a
  container with the host kernel. Decide per test which kernel it needs.
- **Test story per package** — check (a) build-time tests: does the package
  run its test suite during build (glibc does — full upstream suite; assess
  the build log: `FAIL:`/`XFAIL:`/`XPASS:` lines, `tests.sum`, build
  "Status: successful") and (b) autopkgtests (`debian/tests/control` —
  glibc: `upstream-testsuite` with `@builddeps@`). Run/trigger them via
  Ubuntu's autopkgtest infra on matching arch runners — **no local s390x
  emulation on the amd64 host** (no qemu-s390x, no binfmt) — or defer to
  the -proposed SRU verification (when the tests already run as part of
  the build, deferring the standalone autopkgtest to -proposed is fine —
  LP #2176181 practice; **not** when the bug itself is an autopkgtest failure:
  then they must pass on the exact PPA binaries before any MR, see
  *Build-and-test gate*). Beware reproducers that depend on build flags
  (LP #2176181 repro crashes at -O1; stock builds use -O2): a repro not
  crashing at a given level **does not prove** that level is safe — it may
  crash there too, it is just *unknown/unverified*; state exactly that in
  the Test Plan.

## What qualifies for an SRU

Only **high-impact** fixes, or other safe cases:

- **Severe regressions** from the previous Ubuntu release (package totally
  unusable: uninstallable, crashing on startup).
- Bugs that may, under realistic circumstances, directly cause **loss of user
  data**.
- **Adjustments to environment changes** — server protocols, web services,
  commercial archive indices, virus signatures (clamav), Tor network version
  requirements — where the current version just ceases to work.
- **Other safe cases**: obviously safe patch + affects an application (not
  critical infrastructure like X.org or the kernel).
- **LTS only**: new **hardware enablement** (modalias of new drivers must not
  overlap previously shipped drivers; includes udev keymaps,
  media-player-info, PCI vendor lists) and new **features** (must not change
  behaviour on existing installations; must be demonstrated non-intrusive and
  tested). Both must be added to newer supported releases first.
- **FTBFS** fixes — usually only in conjunction with another user-facing fix.
- **autopkgtest** failures — normally in conjunction with other high-priority
  runtime fixes; an autopkgtest-only SRU of *another* package is appropriate
  when one SRU regresses that other package's tests.
- **New upstream microreleases** are acceptable (and often easier) when *all*
  their changes qualify; `autoreconf` noise is okay, structural build-system
  changes (e.g. new library dependencies) are not. Upstreams with a reliable,
  credible per-commit/per-release test suite (covering functionality +
  API/ABI, run at build time on all arches) plus an Ubuntu `autopkgtest` may
  ship microreleases without individual per-bug LP verification — the upstream
  QA process must be documented/demonstrated and linked from the SRU tracking
  bug (`~ubuntu-sru` makes the final decision).
- **Out of scope**: security vulnerabilities → the Security team's update
  process, not SRU. New-feature-only updates without critical fixes → request
  a backport instead.

## General requirements (all SRUs)

- The **development release is already fixed** and its bug task marked
  *Fix Released* — unless the dev release is not yet open, in which case the
  dev-release upload must be prepared, ready and documented.
- Changes are **minimal** — unless a documented special SRU type requires
  non-minimal, a standing package-specific permission exists, or a full
  justification is accepted by the SRU team at review.
- Any fix is **made to all future releases first** (including supported
  interim non-LTS releases), so users don't regress on upgrade. Narrow
  exceptions (documented upstream) exist for two-current-interim and
  no-resources cases — the latter needs explicit statement, *Won't Fix* bug
  tasks, and case-by-case SRU-team acceptance.
- The **SRU driver and sponsor are subscribed** to the relevant bugs.

## Documenting the bug

One Launchpad bug **per issue being fixed** (public bugs only — if info lives
in a private bug, create a separate public bug for it). If the source package
changed names across releases, add the other name via *Also affecting*. Make
sure the dev release is fixed before proceeding.

**Always draft the SRU template as a dedicated file**
`lp<NNNNNNN>/sru-template-draft.md` first (never only in chat) — for review,
iteration, and clean copy-paste into Launchpad. Only post to the bug after
explicit user OK. **Draft style (user rules):**

**LP bug-description structure when posting the template** (user rule):
headline **`SRU Justification:`**, blank line, template body, then a
separator line **`__________`** (blank lines around it), then the
**original description kept verbatim below** — never delete/replace
existing description content. Implementation: read the current
description first, compose
`SRU Justification:\n\n<template body>\n\n__________\n\n<original>`
(assert: title matches, original contained, headline present — before
saving).

**Every write to a bug description is guarded and the description is
re-checked later** (LP #2178514): other people edit the same field — the
user via the web form, LP is slow and retries, so a form loaded earlier can be
saved later and **silently overwrite the agent's earlier edits** (all
corrections made hours before were lost this way; only the user's own new
bullet was meant to change). Rules:
- Before each write read the live text and `assert live == last text I
  wrote/read`; after the write read back and compare. Keep the live text in
  the case folder (`bug-description-current.md`).
- When the user mentions that they edited the description, or any later
  read looks different (e.g. a new bullet), **diff it against my last
  written text before doing anything else** — not just "is the line there".
- Diagnose with `bug.activity` (who changed `description`, when). Then
  merge, never overwrite: `git merge-file -p ours base theirs`
  (base = the text before both edits, ours = my corrections, theirs = the
  live text). A web-form edit can turn leading spaces into **non-breaking
  spaces (U+00A0)** — normalize them before diffing/merging.
- Tell the user that and why their edit lost earlier changes, and ask them
  to reload the page before editing again.

- **Keep it compact** — the bug audience needs substance, not prose. More
  tests in the Test Plan are welcome, but **don't go over and beyond**:
  the LP #2176181 draft's level (reproducer + a few conversion/roundtrip
  checks + build-time suite note) is the upper bound — "just fine, maybe
  already a bit too much".
- **[ Test Plan ] = real, copy-pasteable steps/commands** that someone *not
  familiar with this case* can execute verbatim — **including the expected
  output** of each command (shown as it will appear).
- Arch-scope statements ("no regressions expected outside s390x …") belong
  into **[ Where problems could occur ]**, not into the Test Plan.

**Adding an affected series as a task** (launchpadlib):
`bug.addTask(target=lp.distributions['ubuntu'].getSeries(
name_or_version='<series>').getSourcePackage(name='<pkg>'))` — then
`task.status = 'In Progress'; task.lp_save()` when work on that leg starts.
**Verify bug number and title before any LP write** (rule 4).

**Launchpad API quirks** (case LP #2062119/#2172071): `removeFromBug()` works
but raises a spurious `NotFound` — check the real state afterwards instead of
retrying; `addAttachment(data=<bytes>, …)`; `createMergeProposal` needs
`reviewers=[<self_link>]` and `review_types=[""]`, bugs via `linkBug`; the file
service returns 503 at times — back off, do not hammer it. Wrap every write:
retry + re-verify bug number/title + read back.

**One fix set closing several bugs**: one PPA (`lp<A>+lp<B>`), the same SRU
description on each bug (each keeps its own original text below `__________`),
debdiffs attached to the bug(s) they belong to, the MR linked to all bugs, and
`Launchpad-Bugs-Fixed` listing them. The user sets series task status and
importance; mirror what was set. SRU text: do not repeat upstream URLs (they
are in the quilt `Forwarded:` headers); no "cherry-picks only / no version
bump" bullet; keep results structured and brief and state exactly what waits
for whom (never "waiting for X" if X was not confirmed).

**Attaching the debdiff** per release leg (`lp_ppa.py attach --bug N --file
… --comment … --description …`) — user-OK required each time. **Comment
structure** (user preference):
- **Separate comment BEFORE the attachment** (once PPA builds are up):
  `PPA test builds are available in this PPA: https://launchpad.net/~<lp-user>/+archive/ubuntu/lp<NNNNNNN>`
  — **never mention delayed/pending arches (e.g. riscv64) in LP comments;
  ignore that for the bug audience.**
- The **attachment comment stays minimal** — version transition + the
  fix: `Debdiff for <series> (<release>): <pkg> <old> -> <new>. Backports
  the upstream fix (commit <sha>, [BZ #N]) as d/p/<patch>.`
- Optional add-on (more for us than the LP audience):
  `Test suite is executed during build time.`

Fill in the **SRU bug template** (kept verbatim in
`templates/sru-bug-description.md`) — `[ Impact ]`, `[ Test Plan ]`,
`[ Where problems could occur ]`, `[ Other Info ]`:

- **Impact**: user-visible effects + justification for backporting; how the
  upload fixes it (helpful, not required).
- **Test Plan**: detailed repro + verification instructions, followable by
  someone unfamiliar with the package, unambiguous; ideally an autopkgtest
  shipped with the upload, else a test script attached to the bug, else
  written steps. Must exercise common use of the package and the risks from
  the risk analysis; must use the package from **-proposed**, no third-party
  software.
- **Where problems could occur** (risk analysis): imagine the change is wrong
  — how would that show up? **"None"/"Low"/just an argument for low risk" is
  not acceptable.** Should feed back into the Test Plan.
- **Other Info**: deviations from the norm (explained, so reviewers don't
  have to infer), special SRU type / package-specific standing exceptions
  (linked), anticipated questions from users, +1, security, Technical Board.

If package-specific SRU notes or standing exceptions exist upstream, link
them from the bug.

## Upload requirements

- Correct **release in the changelog header**, detailed user-readable
  changelog, **no unrelated changes**.
- Version number must **not conflict with any later/future version** in other
  Ubuntu releases (the security team's versioning scheme
  (`...ubuntu0.<series>.N`) is documented upstream as working well for SRUs;
  check ordering against all pockets with `rmadison`).
- At least one **`LP: #NNNNNN`** reference in the changelog; **never reference
  private bugs** in the changelog.
- New-upstream-microrelease SRUs may reference bugs that will not be
  individually verified — say so in the bug description, and add
  `verification-done-<series>` to those bugs after acceptance.
- Local packaging style (from the global guidelines): only ever add a *new*
  changelog entry, bullets start capitalized, ≤ 80 columns per line, placeholder
  `LP: #7777777` when no real bug exists, `d/watch` format + `Standards-Version`
  kept current **in the development release only. Never change
  `Standards-Version` in an SRU** — it belongs to the packages of the underlying
  release. Check: `grep '^[+-]Standards-Version' <debdiff>` must be empty.
- **Minimality is a hard requirement — always inspect the debdiff.** After
  building the new source package, generate the debdiff and read it: it must
  contain **exactly the intended minimal delta** (the fix + its changelog
  entry + patch registration), nothing else.
- **Numeric identifiers are never trusted from memory.** Bug numbers (LP,
  upstream BZ), CVE ids, commit hashes: **grep-verify against their source
  after writing them** (changelog, patch header, LP comment). Transposed
  digits (`#343452` vs `#34952`) happen — a written constant must be
  re-checked mechanically, not just visually. (Incident: LP #2176181
  resolute changelog, typo caught in self-review before build; verified
  afterwards with grep: 1× correct, 0× typo.) Any unexpected hunk, unrelated
  whitespace/formatting churn, or stray file is a blocker — re-do the change
  minimally instead of explaining the extra noise away. Report the verdict
  ("debdiff is exactly the minimal expected delta") explicitly.

### New version string per leg (dev vs SRU)

**When in doubt about versioning, consult:**
<https://ubuntu.com/project/docs/how-ubuntu-is-made/concepts/version-strings/>
— and **verify with `dpkg --compare-versions`** (the decisive check for
upgrade paths; never assert ordering without running it).

Scheme (SRU section of that page). Only the **Ubuntu revision** ever
changes for an SRU:

- **Development release:** plain increment of the number after `ubuntu` —
  `ubuntu3` → `ubuntu4` (LP #2176181 tenacious: `2.44-1ubuntu3` → `2.44-1ubuntu4`).
- **Stable releases (SRU):** increment `Y` in `ubuntuX.Y` — `ubuntu2.1` →
  `ubuntu2.2` (LP #2176181 stonking: `2.44-1ubuntu2.1` → `2.44-1ubuntu2.2`).
  **Never increment `X`** — Ubuntu delta is always captured in `Y`.
- First SRU change on a plain `ubuntuX` version → append `.1`
  (`2.43-1ubuntu2` → `2.43-1ubuntu2.1`); no `ubuntuX` at all → `ubuntu0.1`.
- **A version string may be uploaded only once, across all releases.** If
  the same base version gets the same fix in several releases, disambiguate
  with the per-release `YY.MM` between `ubuntuX` and `.Y`
  (`ubuntu0.25.04.1` vs `ubuntu0.24.04.1`).
- **Upgrade-path invariant:** starting from the current dev release going
  down, every leg's new version must compare as *older* than the one above
  it (`dpkg --compare-versions`) — e.g. LP #2176181: noble `2.39-…` <
  resolute `2.43-…` < stonking `2.44-1ubuntu2.2` < tenacious
  `2.44-1ubuntu4` (`ubuntu2.2` < `ubuntu4` ✓). Upcoming legs:
  resolute `2.43-2ubuntu2.7` → `2.43-2ubuntu2.8`, noble
  `2.39-0ubuntu8.12` → `2.39-0ubuntu8.13`.

### Changelog entry style

- **Every entry references its bug** in the form `LP: #1234567` (real number;
  `LP: #7777777` placeholder only when none exists).
- **Active voice** — "Update file abc", never "Updated file abc".
- **Hard limit: 80 characters per line** (absolute max).
- **Be compact** — say the same in fewer words; a short entry is fine
  (LP #2176181's entry is the benchmark: summary bullet + one sub-bullet
  with the patch and its upstream origin).
- **Path abbreviation**: `debian/` → `d/`, subpaths accordingly —
  `debian/patches/foo.patch` → `d/p/foo.patch`,
  `debian/patches/ubuntu/…` → `d/p/ubuntu/…`, `debian/control` → `d/control`.
- Worked example (LP #2176181; shown with the abbreviation rule applied):
  ```
  * Fix segfault in 8bit-generic.c iconv modules like IBM1047 on s390x
    (LP: #2176181)
    - d/p/s390x-8bit-generic-early-clobber.patch: mark R_TMP as
      early-clobber ("=&d") in __to_generic_vx, cherry-picked from upstream
      commit ff45d05f [BZ #34952].
  ```

### Lintian gate — mandatory, before debsign and upload

Immediately after the new/updated source package is built, and **before**
asking the user to debsign (and before any upload):

```bash
lintian -EvIL -pedantic <pkg>_<new-version>.dsc   # the update
lintian -EvIL -pedantic <pkg>_<old-version>.dsc   # original — baseline
```

- **Always run lintian on the original package too** — warnings are
  usually OK if they are also on the original; only *new* errors/warnings
  are ours to fix.
- Report a summary of the outcome: **errors definitely**, **warnings
  maybe** (with the pre-existing/new verdict), informational tags briefly.
- (The global packaging guidelines use `+pedantic`, which additionally
  displays pedantic `P:` tags; this gate uses the form above.)
- **Pre-existing lintian issues (E/W) are NOT fixed in SRUs** — they are
  packaging debt of the base version; fixing them would violate SRU
  minimality. **Report them, don't act on them** — unless they are *real
  bugs*, and then only via a **dedicated LP bug** (fix + separate upload,
  not folded into this SRU).
- **Compare the delta against the base at ALL levels (E, W, I, P, X)**, and
  for every tag that is only there in the base decide: does it **break a
  sponsor's build** (sbuild with the unshare backend, see *Build-and-test
  gate*)? A pre-existing tag is harmless only if it does not; one that does
  gets a minimal fix in its **own commit** with a changelog bullet. The delta
  itself must not add any new output (sponsors look at every level).
- **`Rules-Requires-Root`** (lintian `debian-control-has-empty-field`;
  policy 5.6.31): the field should ideally **not be in `debian/control`**
  (absent = previous default `binary-targets` at build-API level 0). Only if
  the field is **already present** and empty or invalid, set it to
  `binary-targets` (previous behaviour; `no` only if root is really never
  needed). Packages without the field are not touched.
- **In the current development release**, lintian issues (E and W) **can**
  be fixed — minimal patching is not as strict there (still: mechanical
  fixes get their own changelog bullet; nothing unrelated gets smuggled
  into a bug-fix upload).

### Quilt fuzz check — mandatory, before debsign and upload

- Applies to **every** patch in the series — the **existing/old** patches
  just as much as any **newly created** one.
- **Fuzz breaks the build**: dpkg-source / dpkg-buildpackage reject (or
  mis-apply) patches whose recorded context no longer matches — never ship
  fuzz, never build on top of it.
- Procedure (after the source package is built, from a clean tree):
  `quilt pop -a && quilt push -a` — watch the output for `fuzz` (and
  obviously `FAILED`).
- If **any** patch reports fuzz → `quilt refresh` that patch to re-record
  its context, then repeat the full `pop -a && push -a` cycle and confirm
  **zero fuzz** remains (also record a `* Refresh d/p/<patch> to solve
  fuzz.` changelog bullet).
- **Apply checks must catch silent skips**: `patch --dry-run` only counting
  `FAILED` hid a `Reversed (or previously applied) patch detected` (the
  patch's change was not applicable at all). Look for `Reversed|Skipping|fuzz|
  offset` too, and use `dpkg-source -x` (applies the series with `-F0`) as the
  real gate. Start a new source tree with `dpkg-source --skip-patches -x`
  (plain `-x` applies the patches; deleting `.pc` then fails with "unexpected
  upstream changes").
- Gate order: **zero fuzz → lintian gate → minimality check → then** ask
  the user to debsign.

## Verification in -proposed

Per bug, three steps:

1. **Enable `-proposed`** in a disposable test environment.
   Ubuntu 24.04 LTS and newer (deb822):
   ```bash
   cat << EOF | sudo tee /etc/apt/sources.list.d/proposed.sources
   Types: deb
   URIs: http://archive.ubuntu.com/ubuntu          # ports: http://ports.ubuntu.com/ubuntu-ports
   Suites: $(. /etc/os-release && echo $VERSION_CODENAME)-proposed
   Components: main restricted universe multiverse
   Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
   EOF
   sudo apt update
   ```
   Ubuntu 22.04 LTS and older: one-line `proposed.list` plus the pinning file
   (`Pin-Priority: 100`) as documented upstream.
2. **Install and confirm**: `sudo apt install -t <series>-proposed <package>`,
   then `apt policy <package>` to confirm the -proposed version is installed.
3. **Run the bug's `[ Test Plan ]`**, then **share the results**:
   - comment on the bug with the result, the tested package version, and
     (preferably) the `apt policy` output — *posting the comment needs the
     user's explicit OK*;
   - set the tags: success → `verification-needed-<series>` becomes
     `verification-done-<series>`; failure → `verification-failed-<series>`.
   Keep a local copy of the results in the bug's `lp<NNNNNNN>/` folder.

   **How the verification is posted** (user rules, LP #2178514):
   - The comment is **crisp**: tested version, the `apt policy` output,
     two sentences of result, a pointer to the attached log, the tag
     change. **No infrastructure details** (reboots, test harness, safety
     nets, aborted attempts, host rebuilds) — they do not matter for the
     verification itself.
   - The **log attached is the test plan's own transcript only**, trimmed
     accordingly (no preparation section, no harness lines, no extra reboot
     test, no notes about failed attempts); the complete log stays local as
     `…<series>-proposed.full.log`. Redact the local system (IP, SSH key
     fingerprint, host name); the test system's name may stay.
   - Attach the log as a **plain (non-patch) attachment** via
     `bug.addAttachment(…, is_patch=False)` (`lp_ppa.py attach` always
     marks files as patches) and use the verification comment as the
     attachment's comment — one message, not two.
   - Then flip the tag (keep the other tags): `verification-needed-<series>`
     → `verification-done-<series>`.
   - Log naming: `<pkg>_<version>_verification_<series>.log` for the PPA
     pre-verification (attached earlier with the comment "pre-verified
     based on PPA build", one attachment per comment) and
     `<pkg>_<version>_verification_<series>-proposed.log` for the real
     -proposed verification. Use the **real archive packages and source**
     from -proposed, with the Test Plan followed literally (no PPA
     stand-in).

## Release checklist (all must hold)

- Every referenced bug has a **QA report comment**: how the Test Plan was
  performed, which package version was tested, overall result.
- Every referenced bug has `verification-done-<series>` set;
  `verification-needed-<series>` and `verification-failed-<series>` absent.
- No `block-proposed-<series>` tags (e.g. staging holds).
- No build failures that would be a regression over the previous build status.
- All autopkgtest failures investigated with a resolution provided.
- **≥ 7 days** aged in -proposed since acceptance.
- SRUs for subsequent series already released.
- All other concerns raised in the bugs addressed.
- And: SRUs are **not** published to -updates on Friday/Saturday/Sunday.

## Keeping this skill current (auto-update protocol)

This skill is the state of the art **by design** — update it whenever
something new is done or learned here:

- After each completed work unit (debdiff produced, source package built,
  review feedback addressed, verification performed, release done): record
  the durable, reusable lessons in the matching section above and append a
  line to the *Update log* below.
- New gotchas, naming/tooling decisions, Launchpad quirks, process changes:
  same — update the skill in the same session (don't rely on chat memory)
  **and leave a short message in the session** noting what was added.
- Per-bug minutiae stays in the `lp<NNNNNNN>/` folder (its `notes.md`); only
  cross-bug, reusable knowledge goes into this skill.
- Never delete history — extend and annotate instead.

## Update log

- **2026-11-27** — Initial version. Workspace layout, naming conventions
  (per-bug `lp<NNNNNNN>` folders; debdiffs
  `<pkg>_<codename>_from_<old>_to_<new>.diff` — *no* `debdiff_` prefix, per
  explicit user decision; source-package folders
  `<pkg>-<version>_<codename>` with `+ppaN` iteration suffix), SRU pipeline,
  acceptance criteria, general requirements, documentation requirements,
  upload requirements, -proposed verification, release checklist, golden
  rules. Sources: upstream SRU docs (fetched 2026-11-27) + the global
  packaging guidelines.
- **2026-11-27** — Workspace initialized as a standalone git repository
  (branch `main`); initial commit tagged `0.0.0` (prefixless tag naming
  confirmed by the user).
- **2026-11-27** — Standing instructions confirmed: `lp<NNNNNNN>/` case
  folders are **never** stored in git (`.gitignore`: `lp[0-9]*/`) — they
  live only locally and on Launchpad; every further rule/learning is added
  to this skill automatically (announced in the session); commits/tags
  still need an explicit OK.
- **2026-11-27** — Minimality rule hardened at the user's insistence: the
  debdiff must always be **read and confirmed as exactly the minimal
  intended delta** — any extra hunk is a blocker. Toolbox reference
  (tools used and planned) added to `README.md` — tool lists live in the
  README, process rules in this skill.
- **2026-11-27** — PPA test-build rules (user-confirmed): PPA named
  `lp<bug>` per case, `-proposed` dependency **always** enabled, and test
  builds on **all package-supported architectures** (from `Architecture:`
  in `debian/control`) — never only the affected arch, even for
  arch-specific bugs — to catch cross-arch regressions. Also: signing-key
  suggestions must state their source and be confirmed by the user.
- **2026-11-27** — Signing-key rule corrected by the user: use the **full
  16-char key ID** (`56DC3CDCCE178F50`), never the 8-char short form
  (`CE178F50` — same key, but the short ID "did not work"); verify keyring
  untruncated with `--keyid-format long`, state the ID's source, user
  confirms. **Credentials never enter the repo — not even git-ignored**;
  the repo is treated as publishable (GitHub) at all times.
- **2026-11-27** — New PPA rule: **amd64 packages also get `amd64v3`
  enabled by default** (applied to lp2176181 via `ensure --union`).
- **2026-11-27** — No-polling rule sharpened by the user: after a PPA test
  upload, **never** look up the build status unprompted (load on
  Launchpad) — the user tells me, or I ask first when a next step depends
  on it. And **never wait for publishing**: a completed build is enough;
  binaries come from the build page's "Built files", not from published
  binaries.
- **2026-11-27** — **Lintian gate** added as a mandatory step (user rule):
  after the new source package is built, **before** debsign/upload —
  `lintian -EvIL -pedantic` on the new *and* the original dsc as baseline;
  summary report with errors (always) and warnings (maybe, with
  pre-existing/new verdict). First execution on LP #2176181 (tenacious
  2.44-1ubuntu4): 0 errors, 12 warnings — all pre-existing.
- **2026-11-27** — First case (LP #2176181, glibc s390x iconv early-clobber)
  added the *Release landscape & affected-release triage* section: canonical
  LP bug URL rule, in-service releases as of 2026-11 (noble/resolute/
  stonking/tenacious-dev; EOL oracular/plucky/questing skipped), fix order
  dev-first then newest→oldest, triage method (title/tags → rmadison all
  pockets → pull-lp-source -d + single-file tar extraction), sourceware
  Anubis → api.github.com fallback (bminor/glibc mirror: current commits,
  stale tags), and the pull-lp-source dsc-signature caveat.
- **2026-11-27** — Standing rules confirmed by the user and recorded:
  rmadison auto-skips out-of-service releases; initial target release is
  hinted by title/tags **and** by per-series bug tasks (*Affects* table,
  e.g. LP #2002511); fix order dev-first then newest→oldest (already
  documented); **always create a `notes.md`** per case folder; **quilt
  patch headers must always be DEP-3-compliant** (new section added).
- **2026-11-27** — **Pipeline flow completed at the front** (user rule): the
  flow starts with *which bug (number) → read & investigate → check affected
  in-service releases → find the fix* (upstream cherry-pick if available —
  trivial in LP #2176181, but **not always**; develop one otherwise) *→*
  source build (dev release first) → lintian gate → minimality check →
  debsign → PPA upload (no polling). Steps renumbered 1–14 accordingly.
- **2026-11-27** — Pipeline reworked into **22 fine-grained steps in 5
  phases** (A intake/analysis · B packaging · C test build · D docs/upload ·
  E acceptance/verification/release) — one action per step, kept granular
  for future automation. New user rules added: **riscv64 builds are
  extremely slow → normally do not wait for them**; **a failed build with
  no build log = Launchpad infrastructure issue → simply restart the
  build**. Both recorded in *PPA test builds* and in pipeline step 15.
- **2026-11-27** — New *Changelog entry style* section (user rules): every
  entry carries `LP: #1234567`; **active voice** ("Update", not "Updated");
  **80 chars/line absolute max**; **compact** (LP #2176181 entry = benchmark);
  **path abbreviation** `debian/` → `d/`, `debian/patches/` → `d/p/`
  (applies to future entries; the already-uploaded tenacious entry spelled
  `debian/patches/` out in full).
- **2026-11-27** — New **Quilt fuzz check** gate (user rule): when a new/
  updated source package is created, **no patch in the series — old or
  new — may report fuzz**; fuzz breaks the build. Procedure:
  `quilt pop -a && quilt push -a` watching for fuzz; on fuzz →
  `quilt refresh` the affected patch, re-run, confirm zero fuzz, add a
  `* Refresh d/p/<patch> to solve fuzz.` changelog bullet. Gate order
  before debsign: zero fuzz → lintian gate → minimality check. (The
  tenacious package of LP #2176181 passed: series applied with zero fuzz.)
- **2026-11-27** — PPA build triage: for an **arch-specific fix**, the
  affected arch's build is the critical result (LP #2176181: s390x build
  34027041 succeeded — reported by the user; agent did no LP lookups).
- **2026-11-27** — User corrections/decisions on the tenacious leg (LP
  #2176181): **amd64v3** — successful build suffices, no separate binary
  lintian on amd64v3 beyond amd64; **-O2 framing corrected** — a repro
  crashing at -O1 does *not* prove -O2/-O3 are safe, it's just unknown (may
  well crash there too); **autopkgtest deferred to -proposed** since the
  tests already run as part of the package build (package-specific
  decision). Debdiff created & re-verified against the signed dscs.
- **2026-11-27** — LP mechanics recorded: **adding an affected series task**
  (`bug.addTask(target=series.getSourcePackage(name=…))` + `In Progress`),
  and **attaching the per-leg debdiff** via `lp_ppa.py attach` with a
  comment carrying version transition + upstream commit + build/test
  status (LP #2176181: attachment 6021530, tenacious task added).
- **2026-11-27** — LP comment structure (user preference): PPA-build
  announcement as a **separate comment before** the debdiff attachment
  ("PPA test builds are available in this PPA: <URL>") — **never mention
  pending/delayed arches (riscv64) in LP comments**; attachment comment
  itself stays minimal (version transition + fix); optional "Test suite
  is executed during build time". New resource rule: **remote s390x test
  system** — ask the user for SSH access once the affected-arch build
  succeeded (not always available); concrete host goes in the case
  folder's notes.md, not the repo.
- **2026-11-27** — New *Version string per leg* section (user pointer to the
  upstream version-strings doc): dev release = plain `ubuntuN` increment;
  SRU = increment `Y` in `ubuntuX.Y` (never `X`), `.1` on first SRU,
  `ubuntu0.1` if no prior delta, `YY.MM` disambiguation for identical base
  versions across releases, and the **upgrade-path invariant** (dev on down
  must compare older than the release above). Stonking 2.44-1ubuntu2.2
  uploaded to lp2176181 (signature pre-verified, Good signature).
- **2026-11-27** — Incident lesson (user prompt): **numeric identifiers are
  never trusted from memory** — grep-verify LP/BZ/CVE/commit ids against
  their source after every write; transposed digits happen (LP #2176181
  resolute changelog: `#343452` typo caught pre-build, fixed to `#34952`).
  Recorded in *Upload requirements*.
- **2026-11-27** — Incident lesson (user catch): the **stonking** leg was
  uploaded to the PPA but its LP-side actions (series task, debdiff
  attachment) were skipped — "go" for an upload was mis-scoped as
  dput-only. Fix: **per-leg LP checklist** added to pipeline step 17
  (series task → In Progress; debdiff attached per leg; PPA comment once
  per PPA; notes row updated). A leg counts as done only with all boxes
  ticked. Stonking task + debdiff (attachment 6021536) added retroactively.
- **2026-11-27** — Rule elevated to **golden rule 6** (user emphasis): process
  *every* affected in-service release, dev-first then newest→oldest,
  **never skip a leg in between** unless explicitly asked; each leg gets
  the full treatment (gates + per-leg LP checklist); an upload "go" covers
  the whole leg.
- **2026-11-27** — Per-leg LP checklist extended (user hints): **mirror
  assignee + importance from the previous series task** when adding a
  series (not applicable to the dev release); **check the project entry**
  (ubuntu-z-systems / ubuntu-power-systems): New/Triaged/Confirmed → set
  *In Progress*; Unassigned → assign *Skipper Bug Screeners* resp.
  *Ubuntu on IBM Power Systems Bug Triage*. Token lesson: task-*assignee*
  fields need the **private token** (`credentials-private`) — the PPA
  token gets `ValueError: no server-side permission` on them.
- **2026-11-27** — SRU-template drafting rules (user review of the LP
  #2176181 draft): **always keep the draft as a dedicated file**
  `lp<NNNNNNN>/sru-template-draft.md` (never chat-only — copy-paste);
  **keep it compact**; **[ Test Plan ] must be copy-pasteable commands with
  expected output** (executable by someone unfamiliar with the case);
  arch-scope statements ("no regressions outside s390x") go into
  **[ Where problems could occur ]**, not the Test Plan.
- **2026-11-27** — Template-length calibration (user): more tests are fine
  but **don't go over and beyond** — the LP #2176181 draft was rated
  "just fine, maybe already a bit too much"; that level is the upper bound
  for future Test Plans.
- **2026-11-27** — LP bug-description posting rule (user): template goes on
  top under a `SRU Justification:` headline, followed by a `__________`
  separator, with the **original description kept verbatim below** —
  compose by reading the current description first and asserting the
  original survives intact. Applied to LP #2176181 (5613 chars posted).
- **2026-11-27** — SRU-leg binary lintian results (LP #2176181): all three
  legs PASS — error sets identical old vs new (noble: 11 raw E, all
  pre-existing base-version packaging debt). One new W per leg investigated:
  **glibc-doc PPA-vs-archive artifact** (PPA build ships upstream
  ChangeLog.old/*, archive build is an empty stub) — rule recorded in
  *PPA test builds*: arch:all "new" tags can be build-env artifacts; judge
  by delta-plausibility + cross-leg pattern; source-only SRU uploads
  rebuild in the archive anyway.
- **2026-11-27** — Lintian policy split (user rule, refines the gate):
  **SRU legs never fix pre-existing lintian issues** (E/W of the base
  version = packaging debt; report, don't act — SRU minimality) — unless
  it's a real bug, which then gets a **dedicated LP bug + separate fix**,
  never folded into the SRU. **Dev-release legs may fix lintian issues
  (E/W)** — minimality is not as strict there (own changelog bullet, still
  nothing unrelated smuggled into a bug-fix upload). Context: LP #2176181
  noble leg showed 11 pre-existing E on the 0ubuntu8.12 baseline.
- **2026-11-27** — Upload routing made explicit (user rule): **two routes
  into the archive** — (1) uploader/sponsor via **debdiff and/or PPA**
  (default, tried first), (2) **git-ubuntu merge request** (optional, only
  when an uploader/sponsor asks for it; branch off the git-ubuntu repo,
  push, MP + ubuntu-sponsors review). Pipeline step 17 restructured;
  `git-ubuntu`/Launchpad-MP added to the README toolbox.
- **2026-11-27** — Route nuance clarified (user): the next step is **asking
  the sponsor to upload** — the sponsor either accepts the debdiff (and/or
  PPA) or asks for a git-ubuntu MR; **their decision, not knowable in
  advance**. First full run (LP #2176181) otherwise complete.
- **2026-12-01** — LP #2178514 (libzpc2-provider OpenSSL drop-in disabling the
  default provider → sshd "PRNG is not seeded"): new *Tests that can break
  remote access* rules under *PPA test builds* — dead-man timer incl.
  `reset-failed` + socket start, persistent boot-time safety for reboot tests,
  service state reported separately from `sshd -t` (`/run/sshd`), needrestart
  restarting ssh.service when an sshd process has a removed library mapped,
  apt linking libcrypto (fetch the fix while healthy, `apt install ./deb`),
  and the `<pkg>_<version>_verification_<series>.log` transcript convention.
- **2026-12-04** — LP #2178514 SRU verification (stonking-proposed): corrected
  the apt note (measured: `apt update` fails with Hash Sum mismatch, downloads
  and installs from indexed sources work) and added the needrestart-after-
  reboot trap (services that mapped the provider lose it on purge; the next
  install restarts them while broken → sshd and systemd-resolved die → no DNS).
  A failed verification run is kept as `…-run1-aborted.log`, the clean one as
  `<pkg>_<version>_verification_<series>-proposed.log`.
- **2026-12-04** — LP #2178514 verification posted (user OK): description
  re-written as a 3-way merge after discovering that a web-form edit at 10:49
  on Dec 1 had silently overwritten the agent's two earlier corrections
  (stale form; NBSPs introduced; guard + merge + activity-log rules added to
  *Documenting the bug*); verification comment kept crisp without
  infrastructure details, log trimmed to the test plan transcript and
  attached as a plain attachment with the comment, tag flipped to
  `verification-done-stonking`; universe/MOTU upload note added to step 17.
  Also noted: upstream PR (doc) merged — a maintainer's open question there
  is the user's to answer.
- **2026-12-09** — **Debdiff naming reversed** (user): new debdiffs now carry
  a **`debdiff_` prefix** —
  `debdiff_<pkg>_<codename>_from_<old>_to_<new>.diff` (matches the user's
  original first example from 2026-11-27; supersedes that day's "no prefix"
  decision). Applies to new debdiffs; the existing LP #2176181 files and
  their Launchpad attachments keep the old prefixless names — history stays
  history.
- **2026-12-09** — LP #2062119/#2172071 (libtracefs + libtraceevent), lessons:
  golden rule 8 and the *Build-and-test gate* (exact package built locally with
  tests and in the PPA; autopkgtests on the exact binaries; loops + control
  runs); *per-release delta check* of `debian/tests/` (resolute
  `autopkgtest-specific.patch` vs our patch); git-ubuntu commit hygiene and the
  `--no-verify` disclosure; rejected uploads are silent; `~ppaN` version suffix;
  exact-binary comparison (symbols/SONAME/NEEDED/`.text`); Launchpad API quirks;
  multi-bug SRUs. **Corrections:** debdiff names carry the `debdiff_` prefix
  again (supersedes the 2026-11-27 decision); `Standards-Version` is never
  changed in an SRU (only in the development release).
- **2026-12-14** — LP #2062119/#2172071 retrospective (stonking/resolute/noble):
  build the final source the sponsor's way (sbuild unshare; tarball + subuid
  setup; run on base and final); `Rules-Requires-Root` rule (absent is ideal;
  only if already present set `binary-targets`) and the lintian "all levels,
  sponsor-breaking tags" rule; autopkgtest environment check (`isolation-machine`
  ⇒ VM with the release kernel, otherwise a container on the worker's host
  kernel) and reading the log header before interpreting; test-host hygiene
  (reset tracing state, quiet vs polled loops, fd limit, buffered output,
  `pkill -f`); reverse dependencies up front; apply checks must catch
  `Reversed`/skips; evidence discipline.
