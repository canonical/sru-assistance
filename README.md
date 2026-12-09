# SRUs — Ubuntu Stable Release Updates workspace

Workspace for preparing, tracking, and releasing Ubuntu **Stable Release
Updates**. Self-contained by design — this folder may be published as a
standalone GitHub project and used by others, so keep everything inside it
and never store credentials or tokens here.

| Path                            | Purpose                                                    |
|---------------------------------|------------------------------------------------------------|
| `skills/sru.md`                 | **The SRU skill** — canonical process, conventions, rules. Registered with OpenCode via the symlink `~/.config/opencode/skills/sru.md`. |
| `templates/sru-bug-description.md` | Fillable SRU bug description template (upstream, verbatim). |
| `lp<NNNNNNN>/`                  | One folder per Launchpad bug — debdiffs, Debian source packages, notes, logs. Created on demand. **Local-only (git-ignored)** — lives here and on Launchpad, never in git. |

Key conventions (details in `skills/sru.md`):

- Debdiffs: `debdiff_<package>_<codename>_from_<old-version>_to_<new-version>.diff`
  (with `debdiff_` prefix), e.g.
  `debdiff_libtraceevent_stonking_from_1.9.0-2_to_1.9.0-2ubuntu1.diff`
- Debian source package folders:
  `<package>-<version>_<codename>`, e.g. `libtraceevent-1.9.0_tenacious`;
  iterations append `+ppaN` (`…1.9.0+ppa1_tenacious`, `…+ppa2…`).

**Golden rule: nothing is ever uploaded or posted anywhere without an
explicit OK.**

## Toolbox

The standard toolset for SRU work in this workspace (process rules and
conventions live in `skills/sru.md`, not here):

| Tool | Purpose |
|------|---------|
| `rmadison -a source <pkg>` | Current package version per Ubuntu release/pocket; **auto-skips releases out of service** — first stop for the release landscape |
| `pull-lp-source [-d] <pkg> <suite>` | Download (and by default unpack) the Ubuntu source package from any pocket; `-d` = download-only |
| `dpkg-source -x / -b` | Unpack / build a source package (build here = no signing; signing is `debsign`, user-gated) |
| `quilt` | Manage `debian/patches` — every patch **must** carry a DEP-3 header; `pop -a` + `push -a` to verify the series, zero fuzz |
| `dch` | New `debian/changelog` entry (`-v`, `-D`, `--urgency`) |
| `debdiff old.dsc new.dsc` | Generate the debdiff for a version transition — then **read it**: must be exactly the minimal intended delta |
| `lintian -EvIL +pedantic` | QA on source (and later binaries); compare against the previous version — only *new* tags are ours to fix |
| `autopkgtest` | Run the package's test suite (locally or via Ubuntu infra) |
| `debsign` / `gpg` | Sign `.changes`/`.dsc` — **only with explicit OK** |
| `dput` | Upload — **only with explicit OK**, and never `dput ubuntu` (archive) — PPA targets only |
| `launchpadlib` (Python) | LP API — bugs, series/tasks, tags, attachments, PPAs |
| `git-ubuntu` / Launchpad MP | Optional upload route: branch off the package's git-ubuntu repo (`git.launchpad.net/ubuntu/+source/<pkg>`), push the fix, open a merge proposal + request `ubuntu-sponsors` review — used when an uploader/sponsor prefers an MP over the debdiff (debdiff route is the default) |
| `tools/pkg-status/scripts/lp_ppa.py` | Tested LP helpers: `bug-info`, `attach`, PPA `ensure`/`builds`/`fetch-debs` (prefers the private token for bugs) |
| `tools/pkg-status/scripts/lp_auth_private.py` | Web-authorize a private-capable LP token (LP answers 404 for invisible private bugs) |
| Web: `api.github.com`, `raw.githubusercontent.com` | Upstream research — sourceware gitweb/bugzilla are Anubis bot-blocked; use mirrors/APIs instead |