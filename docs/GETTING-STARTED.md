# Getting started with Lardva

This guide covers installing the `lardva` CLI, adding Lardva to a new or existing repository, updating and removing it safely, and fixing common conflicts. The [README](../README.md) has the full reference.

Requirements: Python 3.11+, git, and [uv](https://docs.astral.sh/uv/) or [pipx](https://pipx.pypa.io/).

## 1. Install the CLI

From [PyPI](https://pypi.org/project/lardva/) (recommended):

```bash
uv tool install lardva
# or
pipx install lardva

lardva --version    # lardva 2.0.1
```

Pin `lardva==2.0.1` for a reproducible install. Each release on PyPI carries Trusted Publishing attestations from this repository's `publish` workflow. Alternatively, install a release tag directly from GitHub:

```bash
uv tool install git+https://github.com/thuan-NM/Lardva.git@v2.0.1
# or
pipx install git+https://github.com/thuan-NM/Lardva.git@v2.0.1
```

`lardva` has no runtime dependencies, uses no network and runs no other programs.

## 2. Quick start: a new repository

```bash
cd my-project            # a git repository
lardva init --dry-run    # lists every file it would add; writes nothing
lardva init
lardva doctor            # read-only checks
git add -A && git commit -m "Add Lardva"
```

`init` adds the Lardva files, writes the install record `.agents/lardva.json`, seeds `.agents/PROJECT.md` and appends `/.agent-runs/` to `.gitignore`. Commit the record with the files.

Next, fill in `.agents/PROJECT.md`: commands, protected tests, permissions and budget are yours to set. Then restart Claude Code or Codex in the project and ask:

```text
Read AGENTS.md. Use context-sync on this repository; do not modify source or specs; report readiness and open decisions.
```

## 3. An existing repository

### It already has its own `AGENTS.md` or `CLAUDE.md`

`init` refuses to overwrite them and exits 1 with a conflict. Keep yours with `--keep`:

```bash
lardva init --keep AGENTS.md --dry-run
lardva init --keep AGENTS.md
lardva doctor
```

A kept file is recorded as `external`; Lardva never edits, replaces or deletes it. `doctor` warns when it does not mention `.agents/`. Add a line such as:

```text
Follow .agents/POLICY.md and the skills in .agents/skills/ (Lardva).
```

### It was installed earlier with `install.py`

Such an install has no record, so a plain `lardva init` exits 1 and names `--adopt`. Adopt it once:

```bash
lardva init --adopt --dry-run    # lists every path it would adopt
lardva init --adopt              # records known Lardva files; adds missing ones; rewrites nothing
lardva update                    # moves to the installed CLI's release
lardva status                    # exit 0 when every file is clean
```

Only content that matches a known Lardva release is adopted. Files you changed stay conflicts until you restore them or pass `--keep PATH`.

## 4. Update safely

```bash
uv tool upgrade lardva           # or: pipx upgrade lardva; for a tag: uv tool install --force git+https://github.com/thuan-NM/Lardva.git@vX.Y.Z
lardva update --dry-run          # shows replace / delete / add / keep
lardva update
lardva status
```

`update` changes only Lardva files that are unmodified since Lardva wrote them. If any recorded file was modified, the whole update stops before writing:

```text
lardva update: 1 conflict(s); nothing written
conflict:
  .agents/skills/lean-build/SKILL.md  (modified)
```

Choose one:

- Discard your edit: `git checkout -- .agents/skills/lean-build/SKILL.md`, then `lardva update`.
- Keep your version for good: `lardva update --keep .agents/skills/lean-build/SKILL.md`. Lardva records it as `external` and never writes it again.

## 5. A fresh clone, or a record changed by a pull

The record in the repository is a claim made on another machine. Before the first replace or delete on this machine, `update` and `uninstall` list their actions, print a code and stop with exit 1:

```bash
lardva uninstall --dry-run       # shows the actions and the confirmation code
lardva uninstall --trust-record <code>
```

The code is bound to this checkout's path and to the exact record. A code from another checkout, or from before the record changed, is rejected with exit 2; run the dry run again for a new one. Adds never need a code.

## 6. Uninstall

```bash
lardva uninstall --dry-run
lardva uninstall
```

It deletes unmodified Lardva files and the record. It keeps `PROJECT.md`, kept (`external`) files, modified files, your own files, empty directories and the `.gitignore` line. It exits 1 when it kept a modified file, so you can decide what to do with it.

## 7. A minimal end-to-end demonstration

Run in a scratch directory. Every command and exit code below was checked against `v2.0.0`.

```bash
git init demo && cd demo
echo "# my rules" > AGENTS.md
lardva init                       # exit 1: AGENTS.md conflicts; nothing written
lardva init --keep AGENTS.md      # exit 0
lardva status                     # exit 0: every file clean
git add -A && git commit -qm "Add Lardva"
echo tweak >> .agents/skills/lean-build/SKILL.md
lardva status                     # exit 1: one modified file
lardva update                     # exit 1: conflict; nothing written
git checkout -- .agents/skills/lean-build/SKILL.md
lardva update                     # exit 0: nothing to change
lardva uninstall                  # exit 0
cat AGENTS.md                     # still "# my rules"
```

## 8. Troubleshooting

| You see | Exit | Meaning and fix |
|---|---|---|
| `conflicts`: `(modified)` | 1 | A Lardva file has your edits. Restore it with `git checkout`, or release it with `--keep PATH`. |
| `conflicts` on `init` for `AGENTS.md`, `CLAUDE.md` or another file | 1 | The path exists with content Lardva did not write. Use `--keep PATH`, or move the file. For an old `install.py` install, use `--adopt`. |
| `confirmation_required` | 1 | The record is not confirmed on this machine. Run with `--dry-run`, check the actions, then re-run with `--trust-record <code>`. |
| `usage` after `--trust-record` | 2 | The code is stale or from another checkout. Run `--dry-run` again for the current code. |
| `invalid_record` | 2 | `.agents/lardva.json` is not a valid record. Restore it from git. |
| `newer_schema` or `downgrade` | 3 | The record was written by a newer `lardva`. Upgrade the CLI. |
| `locked` | 4 | Another `lardva` is running in this project. Wait for it. |
| `interrupted` | 4 | A previous command stopped part-way. Run `lardva recover --dry-run`, then `lardva recover`. It restores only what it can prove it changed and reports manual steps for the rest. |
| `blocked` | 1 | A path Lardva must use is a symlink, a directory or otherwise unsafe, for example `.agent-runs/lardva/journal.json`. Remove or fix that path by hand. |
| `changed` | 1 | A file changed while Lardva was working, or the filesystem refused a safe write (for example no hard-link support). Nothing of yours was overwritten. Check `lardva status` and retry. |
| `doctor` warning `pointer-AGENTS.md` | 1 | A kept `AGENTS.md` does not mention `.agents/`. Add the pointer line from section 3. |

Every command accepts `--json` and prints one JSON object with `exit_code`, `error` and `result`.
