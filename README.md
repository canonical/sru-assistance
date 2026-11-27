# SRUs — Ubuntu Stable Release Updates workspace

Workspace for preparing, tracking, and releasing Ubuntu **Stable Release
Updates**. Self-contained by design — this folder may be published as a
standalone GitHub project and used by others, so keep everything inside it
and never store credentials or tokens here.

| Path                            | Purpose                                                    |
|---------------------------------|------------------------------------------------------------|
| `skills/sru.md`                 | **The SRU skill** — canonical process, conventions, rules. Registered with OpenCode via the symlink `~/.config/opencode/skills/sru.md`. |
| `templates/sru-bug-description.md` | Fillable SRU bug description template (upstream, verbatim). |
| `lp<NNNNNNN>/`                  | One folder per Launchpad bug — debdiffs, Debian source packages, notes, logs. Created on demand. |

Key conventions (details in `skills/sru.md`):

- Debdiffs: `<package>_<codename>_from_<old-version>_to_<new-version>.diff`
  (no prefix), e.g.
  `libtraceevent_stonking_from_1.9.0-2_to_1.9.0-2ubuntu1.diff`
- Debian source package folders:
  `<package>-<version>_<codename>`, e.g. `libtraceevent-1.9.0_tenacious`;
  iterations append `+ppaN` (`…1.9.0+ppa1_tenacious`, `…+ppa2…`).

**Golden rule: nothing is ever uploaded or posted anywhere without an
explicit OK.**