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
   `lp<NNNNNNN>/` folder, never scattered elsewhere; nothing secret
   (tokens, `~/.launchpadlib/credentials`, signing keys) is ever committed.
4. **Verify the Launchpad bug number before any write to Launchpad**: re-read
   it from its source, fetch it (e.g. `lp_ppa.py bug-info --bug N`), and
   check the title matches the package and subject. A transposed digit lands
   a file on somebody else's, possibly public, bug.
5. **No busy-wait polling.** Trigger builds/checks, then verify with a single
   one-shot read on demand — never in a loop.
6. The global packaging rules apply on top of this skill:
   `~/.config/opencode/AGENTS.md` → `/root/docs/packaging-guidelines.md`
   (human-in-the-loop tiers, private-bug handling, lintian, quilt, debdiff,
   long-running commands). The **Launchpad**, **dput** and **debsign** skills
   cover their respective mechanics.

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

**Case folders are local-only** — git-ignored (`.gitignore`: `lp[0-9]*/`),
never committed. Their durable homes are exactly two: this local folder and
Launchpad (bug description + attachments).

Worked example:

```
lp2054321/                                              # SRU of libtraceevent 1.9.0-2 → 1.9.0-2ubuntu1 (tenacious)
├── notes.md                                            # bug/SRU state, decisions, TODOs
├── libtraceevent_tenacious_from_1.9.0-2_to_1.9.0-2ubuntu1.diff
├── libtraceevent-1.9.0_tenacious/                     # source package tree, iteration 1
├── libtraceevent-1.9.0+ppa1_tenacious/                 # rebuilt iteration 2 (+ppaN suffix)
└── verification.md                                    # -proposed test results (also posted as bug comment)
```

### Debdiff naming (no prefix)

`<package-name>_<ubuntu-release-codename>_from_<old-version-string>_to_<new-version-string>.diff`

Example: `libtraceevent_stonking_from_1.9.0-2_to_1.9.0-2ubuntu1.diff`
(versions without epoch). One debdiff per version transition, kept in the
bug's `lp<NNNNNNN>/` folder.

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
> version, `~ppaN` sorts *below*. If an iteration version is ever built and
> thrown at a (scratch) PPA, that matters — and a `+ppaN`/`~ppaN`-suffixed
> version is never the final uploaded revision: drop the suffix and finalize
> the real Ubuntu version before any real upload (needs all-pocket check via
> `rmadison`).

## The SRU pipeline (end to end)

```
prepare (bug docs + fixed package)
  → upload → "Unapproved" queue
  → SRU team reviews upload + bug documentation
  → accepted into -proposed → builds
  → QA / Test Plan executed in -proposed, results posted to bugs
  → verification-done-<series> tags set
  → ≥ 7 days aging in -proposed, no blockers
  → released to -updates            (never Fri/Sat/Sun)
  → monitor bug mail ≥ 1 week for regressions
```

Step by step (standard SRU; special types see upstream "special" how-to):

1. **Check the upload qualifies** (see *What qualifies* below). Not a
   straightforward minimal cherry-pick → special SRU type; follow its docs.
2. **Check the general requirements** (see below).
3. **Document the SRU** on the Launchpad bug using the
   [SRU bug template](#documenting-the-bug) — justification, user impact,
   test plan, risk analysis. This is what the SRU team reviews.
4. **Prepare the upload**: minimal debdiff / source package with a correct
   changelog (correct target release, `LP: #NNNNNN`, nothing unrelated — see
   *Upload requirements*).
5. **Get it uploaded** — one of:
   - attach the debdiff to the bug and subscribe `ubuntu-sponsors`
     (sponsorship), or
   - git-ubuntu branch + merge proposal with `ubuntu-sponsors` requested to
     review, or
   - uploader uploads and sets the relevant bug task to *In Progress*.
   In this workspace: the agent prepares everything and the **user** (or
     sponsor) uploads after explicit OK — see golden rules.
6. **Review**: the SRU team reviews both the unapproved-queue upload and the
   bug documentation; address their comments. Problem found while still
   unapproved → ask the SRU team (Matrix `#sru`) to reject — the same version
   number can be reused after a rejection.
7. **Accepted into -proposed** → package builds; track via the
   [Pending SRU report](https://ubuntu-archive-team.ubuntu.com/pending-sru.html).
8. **Verify in -proposed** (see below), post results as bug comments, set the
   verification tags.
9. **Aging & release**: ≥ 7 days in -proposed plus all release criteria met
   → SRU team releases to -updates. Priority SRU stuck? Contact an SRU
   vanguard (upstream "Contact the SRU team" how-to).
10. **After release**: subscribe to the package's bug mail (if not already)
    and monitor Launchpad for regressions for at least one week. Regression
    → upstream "Report a regression" how-to.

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
  kept current, `lintian -EvIL +pedantic` clean on source **and** built
  binaries (new warnings vs the previous archive version must be fixed).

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