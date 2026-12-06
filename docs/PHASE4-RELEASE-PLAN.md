# Phase 4 release plan: public distribution

Status: executed for 2.0.1 (2026-12-06), each step approved by the owner. `v2.0.0` was not published to PyPI (section 4a).

- Tag `v2.0.1` -> `b1f481ea0eae56072b78e60cf255157827a23179`.
- TestPyPI: run https://github.com/thuan-NM/Lardva/actions/runs/47635453211, https://test.pypi.org/project/lardva/2.0.1/
- PyPI: run https://github.com/thuan-NM/Lardva/actions/runs/47635857448 (promoted from TestPyPI, no rebuild), https://pypi.org/project/lardva/2.0.1/
- Digests on both indexes equal the independent local build: wheel `26f5a11224a7b5fd744ab0d0637ce03efad6c7963db1c3c80df8c86345fff40b`, sdist `435ef6994b47762804eae26605d418eda829dc40672506015f33c8c02c408317`. Attestations verified with `pypi-attestations verify pypi --repository https://github.com/thuan-NM/Lardva`.
- Fresh uv and pipx installs from PyPI on Linux and Windows: `init`, `status`, `doctor`, `update`, `uninstall` exit 0.

The sections below are the plan as prepared; commands shown for 2.0.0 were run with the 2.0.1 values.

Phase 4 distributes the existing `v2.0.0` release. It adds no CLI command, no runtime dependency and no change under `payload/`.

## 1. Immutable baseline

| Item | Value |
|---|---|
| Tag | `v2.0.0` (annotated, object `b9f7d5a8507817dca7c675890a46a10c871b5fa7`) |
| Release commit | `4a1923bfee24314ef7e4a90b577da094a9d88370` (merge of PR #10 into `main`) |
| Commit time (`SOURCE_DATE_EPOCH`) | `1796467885` |
| `__version__` | `2.0.0` |
| History snapshot | `gen_history.py --check`: snapshot `2.0.0` equals `payload/` |
| CI on the release commit | run 47511495502 (push `main`), run 47511519249 (PR #11): success |
| `main` / `dev` | same tree; `dev` = `afe3335` (PR #11), CI run 47512840750 success |
| GitHub Release | `Lardva v2.0.0 — Portable Developer Kit`, no assets |

The tag is never moved or recreated. A published PyPI version is never rebuilt with different contents; a fix ships as `2.0.1`.

## 2. Manual acceptance (E1)

Script: `e1_acceptance.py` (kept in the evidence archive). It runs the `lardva` installed with `uv tool install git+https://github.com/thuan-NM/Lardva.git@v2.0.0`, in scratch repositories, on Windows 11 (Python 3.12 tool env) and Ubuntu on WSL (Python 3.14): 36 checks each, all pass.

1. `install.py` from `v1.0` installs; no record. Plain `lardva init` exits 1 (`conflicts`) and names `--adopt`; nothing written.
2. `lardva init --adopt` exits 0, rewrites no existing file, adds the record, the lock file and the payload files missing from `v1.0` (AC-003a; SDD lock).
3. `lardva update` 0, `lardva status` 0, record version `2.0.0`, user file untouched.
4. Committed install cloned with a separate `LARDVA_STATE_DIR`: `status` 1 (modified file); `uninstall` 1 `confirmation_required` with listed actions and a code; nothing written.
5. The origin checkout's code is rejected in the clone (exit 2); a malformed code is rejected (exit 2).
6. After the origin changes its record (`update --keep`) and the clone pulls, the old code is rejected (exit 2, nothing written); a new dry run prints a new code; `uninstall --trust-record <new>` exits 1 and keeps the user-modified file, the `external` `CLAUDE.md`, the released file, the edited `PROJECT.md`, `src/main.py` and the `.gitignore` line, and deletes unmodified managed files. The origin checkout is untouched.
7. Extra: a clone with `core.autocrlf=true` (CRLF working tree): `status`, `doctor`, `update` all exit 0, no actions.

The first run reported 3 failures; all were test defects, not product defects: `git stash pop` under `core.autocrlf=true` rewrote LF to CRLF (the files were preserved), and the adopt check wrongly expected no added files. No code or payload change is needed.

## 3. Discoverability (E2) — proposal, not applied

Repository description (remote metadata; owner applies):

> Portable, spec-driven engineering harness for AI coding agents: shared skills, agent instructions and deterministic local checks for Claude Code and Codex.

Topics: `ai-coding-agents`, `claude-code`, `codex`, `agent-skills`, `spec-driven-development`, `developer-tools`, `engineering-workflow`, `context-engineering`, `python`, `cli`.

Website field: `https://pypi.org/project/lardva/`.

README (this branch): CI, latest-release and license badges; a link to [Getting started](GETTING-STARTED.md). The PyPI badge and `uv tool install lardva` are added only after a verified publish.

Positioning stays as in the README: an instruction harness with deterministic local checks, not an autonomous runtime orchestrator, ML router or permission-enforcement system.

## 4. PyPI (E3)

### Name

On 2026-12-06, `https://pypi.org/pypi/lardva/json`, `https://pypi.org/simple/lardva/` and the TestPyPI equivalents returned 404: the name is not registered. The PyPI simple index (958,662 projects) has no project normalizing to `lardva`; the closest is `larva`, which PyPI's confusable-name rule does not treat as equal. A pending publisher does not reserve the name until the first upload, so the name can still be taken before then.

### Workflow `.github/workflows/publish.yml`

- Trigger: `workflow_dispatch` only, from `main`, with inputs `tag`, `sha`, `target` (`testpypi` | `pypi`) and `expected_sha256` (optional for `testpypi`, required for `pypi`).
- `build` job (`contents: read`): validates inputs (`pypi` requires `expected_sha256`); checks out `refs/tags/<tag>` without persisted credentials; fails unless the tag and `HEAD` resolve to `sha`, `__version__` equals the tag and `gen_history.py --check` passes; for `testpypi`, builds with uv 0.13.1 (no cache), Python 3.12, `SOURCE_DATE_EPOCH` = the commit time and pinned build dependencies (`hatchling==1.33.0`, `packaging==26.4`, `pathspec==1.1.1`, `pluggy==1.7.0`, `tomlkit==0.15.3`, `trove-classifiers==2026.9.21.13`, passed with `uv build -b`); for `pypi`, does not build but downloads the files already on TestPyPI, so production receives the exact bytes verified there; checks the file names and records SHA-256 before any other tool runs; requires the hashes to equal `expected_sha256` when given; runs `twine check --strict` (twine 7.0.0) and `scripts/smoke_wheel.py` (byte-for-byte payload inventory, then uv and pipx installs and the lifecycle with `payload/` moved aside); re-checks the hashes; uploads `dist/`.
- `publish` job (`id-token: write` only, environment `testpypi` or `pypi`): downloads `dist/`, verifies the hashes from the build job and the file count; if the version already exists, continues only to complete a partial upload whose existing files have identical digests; uploads with `pypa/gh-action-pypi-publish` v1.14.3 (`attestations: true`, `skip-existing: true`).
- All actions are pinned to commit SHAs. No API token or secret is used.

Local replica of the build job (Ubuntu on WSL, fresh clone at `v2.0.0`, uv 0.13.1, Python 3.12, the pinned build dependencies above): every check passed; repeated builds, with and without the constraints, gave identical bytes:

```text
874e328104ec43e4e2efc24504a1bb9af3850c121aa42abd06c1eb5011e35874  lardva-2.0.0-py3-none-any.whl
b3d5af284b89e55e86d19463f93fa90245fb8c1207969a7083414ce7e6b661e2  lardva-2.0.0.tar.gz
```

The tag declares only `hatchling>=1.27`; the workflow pins the backend instead, so the tag stays unchanged. Pass the hashes above as `expected_sha256` on both runs. On the PyPI run they are checked against the files fetched from TestPyPI, so `expected_sha256` must come from an independent build (this replica, or the `SHA256SUMS` in the TestPyPI run's build log), never from the TestPyPI JSON digests. A mismatch stops the run before upload; never change the expected value to make it pass.

Metadata-Version 2.5: Warehouse (`warehouse/forklift/metadata.py`, `SUPPORTED_METADATA_VERSIONS`) accepts 2.1 to 2.6, and the pinned `gh-action-pypi-publish` v1.14.3 bundles twine 7.0.0.

### Owner setup (one time)

1. Commit and push `phase4/distribution`, merge it into `dev` by PR, then `dev` into `main` by PR (both branches reject direct pushes). `publish.yml` must be on `main`, the default branch, to be dispatched; it builds the tag, not `main`.
2. GitHub → Settings → Environments → New environment, once for `testpypi` and once for `pypi`. For each:
   - Deployment protection rules: tick **Required reviewers**, add `thuan-NM`. Leave **Prevent self-review** off (the owner is the only reviewer and dispatches the runs).
   - Deployment branches and tags: **Selected branches and tags** → Add rule → branch `main`. No tag rules: the workflow runs on `main` and checks out the tag itself.
   - No environment secrets or variables.
3. TestPyPI (separate account at test.pypi.org, 2FA on) → Account → Publishing → add a pending GitHub publisher: project name `lardva`, owner `thuan-NM`, repository `Lardva`, workflow `publish.yml`, environment `testpypi`.
4. PyPI (2FA on) → Account → Publishing → the same with environment `pypi`. Two separate publishers, one per index; no API tokens.
5. Confirm the field labels on screen; PyPI's documentation shows the form only as screenshots.

### 4a. Versioning decision (owner approval needed)

The `v2.0.0` long description, frozen in its wheel and sdist, has a relative logo and relative links that break on PyPI, a mermaid diagram that PyPI shows as code, and the sentence "it is not published to PyPI". PyPI cannot replace a version's description, so publishing 2.0.0 would leave that page wrong for good.

Recommendation: do not publish 2.0.0 to PyPI. Release **2.0.1**, documentation and packaging only, as the first PyPI version:

- README presentation fix (on `phase4/distribution`): absolute logo URL pinned to `v2.0.0`, absolute links, the diagram as a plain-text block, and the PyPI sentence removed. It does not add PyPI install instructions.
- Release steps after approval: `__version__ = "2.0.1"`; `scripts/gen_history.py 2.0.1 <release commit>` (payload unchanged, so the snapshot equals 2.0.0's); CHANGELOG entry; PR, CI, tag `v2.0.1`; a new local replica for the 2.0.1 hashes; then the TestPyPI and PyPI runs below with 2.0.1 values.
- Unchanged: the 21 skills, `payload/`, the install and context engines, `evidence.py`, `install.py`. `v2.0.0` stays as it is.

A TestPyPI run of 2.0.0 is still possible as a workflow rehearsal, but it is not the production gate: the gate needs TestPyPI proof for the exact version and files going to PyPI.

## 5. Publication commands (each needs separate approval)

```bash
# Shown for v2.0.0. If the owner approves v2.0.1 (section 4a), use its tag, SHA, version and hashes instead.
# A. TestPyPI: CI must reproduce the locally verified bytes
gh workflow run publish.yml --repo thuan-NM/Lardva --ref main \
  -f tag=v2.0.0 -f sha=4a1923bfee24314ef7e4a90b577da094a9d88370 -f target=testpypi \
  -f expected_sha256="874e328104ec43e4e2efc24504a1bb9af3850c121aa42abd06c1eb5011e35874 b3d5af284b89e55e86d19463f93fa90245fb8c1207969a7083414ce7e6b661e2"
RUN=$(gh run list --repo thuan-NM/Lardva --workflow publish.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch "$RUN" --repo thuan-NM/Lardva
# The publish job waits for approval: open the run page and use "Review deployments" -> testpypi -> Approve.

# verify TestPyPI (digests, provenance, a real install from the index, not from a cached git install)
curl -s https://test.pypi.org/pypi/lardva/2.0.0/json | python -c "import sys,json; [print(u['digests']['sha256'], u['filename']) for u in json.load(sys.stdin)['urls']]"
curl -s -H 'Accept: application/vnd.pypi.integrity.v1+json' https://test.pypi.org/integrity/lardva/2.0.0/lardva-2.0.0-py3-none-any.whl/provenance | head -c 300
T=$(mktemp -d)
UV_TOOL_DIR=$T/uv UV_TOOL_BIN_DIR=$T/uvbin uv tool install --no-cache --index-url https://test.pypi.org/simple/ lardva==2.0.0
PIPX_HOME=$T/pipx PIPX_BIN_DIR=$T/pipxbin pipx install --index-url https://test.pypi.org/simple/ --pip-args=--no-cache-dir lardva==2.0.0
# not a git install: no direct_url.json; RECORD lists the wheel's files
find "$T" -path '*lardva-2.0.0.dist-info/*' \( -name direct_url.json -o -name RECORD \)
"$T/uvbin/lardva" --version && "$T/pipxbin/lardva" --version     # lardva 2.0.0
# lifecycle with each binary in a scratch repo: init, status, doctor, update, uninstall (exit 0 each)

# B. PyPI: promotes the files from TestPyPI; expected_sha256 = the independent hashes used in A
gh workflow run publish.yml --repo thuan-NM/Lardva --ref main \
  -f tag=v2.0.0 -f sha=4a1923bfee24314ef7e4a90b577da094a9d88370 -f target=pypi \
  -f expected_sha256="874e328104ec43e4e2efc24504a1bb9af3850c121aa42abd06c1eb5011e35874 b3d5af284b89e55e86d19463f93fa90245fb8c1207969a7083414ce7e6b661e2"
# approve the pypi environment the same way
```

Post-publish verification:

```bash
curl -s https://pypi.org/pypi/lardva/2.0.0/json | python -c "import sys,json; [print(u['digests']['sha256'], u['filename']) for u in json.load(sys.stdin)['urls']]"
curl -s -H 'Accept: application/vnd.pypi.integrity.v1+json' https://pypi.org/integrity/lardva/2.0.0/lardva-2.0.0-py3-none-any.whl/provenance | head -c 300
uvx --isolated --refresh --from lardva==2.0.0 lardva --version
uv tool install --reinstall lardva==2.0.0 && lardva --version    # or: pipx install --force lardva==2.0.0
# check the install came from the index: no direct_url.json pointing at git in the tool's lardva-2.0.0.dist-info
# then in a scratch git repo: lardva init, status, doctor, update, uninstall (all exit 0)
```

Only after this passes: add the PyPI install line and badge to the README, in a docs change for the next release.

## 6. Release artifacts (E4)

- Verified wheel and sdist: the local replica above. The CI build of the publish run is authoritative.
- Checksums: the `SHA256SUMS` printed by the build job, and the TestPyPI/PyPI digests, which must match.
- GitHub Release asset plan (owner approval): after PyPI, attach the files downloaded from PyPI, so there is one set of bytes:

  ```bash
  mkdir rel && cd rel
  curl -s https://pypi.org/pypi/lardva/2.0.0/json | python -c "import sys,json; [print(u['url']) for u in json.load(sys.stdin)['urls']]" | xargs -n1 curl -sSLO
  sha256sum lardva-2.0.0* > SHA256SUMS && cat SHA256SUMS     # must equal the PyPI digests
  gh release upload v2.0.0 lardva-2.0.0-py3-none-any.whl lardva-2.0.0.tar.gz SHA256SUMS --repo thuan-NM/Lardva
  ```
- Onboarding: [GETTING-STARTED.md](GETTING-STARTED.md): quick start, existing repositories, adoption, safe update, clone confirmation, uninstall, a verified end-to-end demo, troubleshooting.

## 7. skills.sh (E5) — deferred

`npx skills add` copies a single skill directory into `.agents/skills/<name>` (Codex) or `.claude/skills/<name>` (Claude Code). Of the 21 canonical skills, 12 are self-contained. Nine depend on the shared runtime (`.agents/scripts/context.py` or `evidence.py`, `.agents/schemas/`, `.agents/templates/`, `PROJECT.md`, `AGENTS.md`, `.agent-runs/`): agent-orchestrator, context-engineering, context-refresh, context-sync, epic-delivery, evidence-review, session-handoff, spec-driven-design, spec-reconciliation. Installed alone, they would point the agent at files that do not exist. The `.claude/skills` shims only point to the canonical tree, so they break when installed alone. A CLI install into a project that already has Lardva would overwrite Lardva's shims, which `lardva status` then reports as modified.

Decision: defer. Offering the standalone subset needs a `skills.sh.json` (format only partly documented) or frontmatter changes under `payload/`, which would require a new release and snapshot. Revisit with a tested `npx skills add ... -l` run.

## 8. Dogfooding plan (E6)

Use only public repositories or repositories the owner authorizes. One session each:

| Case | Setup | Expected path |
|---|---|---|
| Greenfield | empty git repo | `init`, fill `PROJECT.md`, `context-sync`, one `spec-driven-design` brief |
| Brownfield | an existing public repo, no agent files | `init`, `context-sync`, one `investigate-first` task |
| Existing instructions | a repo with its own `AGENTS.md` or `CLAUDE.md` | `init` conflict, `--keep`, pointer line, `doctor` clean |
| Legacy | a project installed with `install.py` at `v1.0` | `init` names `--adopt`, `init --adopt`, `update`, `status` 0 |

Record per case: time from install to first `context-sync` report, every non-zero exit code and its message, manual steps taken, `context.py check` result, and the developer's notes. Store results in the evidence archive, not in the repository. No telemetry code is added.

## 9. Acceptance checklist

- [x] Baseline verified: tag, commit, Release, `main`/`dev` sync, CI, version, snapshot.
- [x] E1 manual acceptance on Windows and Linux: 36/36 each.
- [x] Name `lardva` unregistered on PyPI and TestPyPI (2026-12-06).
- [x] `publish.yml` passes actionlint; build job replicated locally with the pinned backend; reproducible bytes.
- [x] Owner: versioning decision (section 4a): 2.0.1.
- [x] Getting-started guide; README badges and link.
- [x] Owner: environments and pending publishers (section 4).
- [x] Owner-approved TestPyPI run; install from TestPyPI verified; attestations visible.
- [x] Owner-approved PyPI run with `expected_sha256`; post-publish verification.
- [ ] Owner-approved repository description, topics, Release assets.
- [ ] Dogfooding sessions recorded.

## 10. Known risks

- The `v2.0.0` long description is unfit for PyPI (relative logo and links, mermaid, "not published to PyPI"). Fixed in the README for 2.0.1 (section 4a); confirmed with `readme_renderer` 44.0 (no relative `src`/`href`, no diagram source). The logo is an SVG served from raw.githubusercontent.com as `image/svg+xml`; only the TestPyPI page proves PyPI's image proxy shows it.
- `pyproject.toml` at `v2.0.0` has no classifiers or keywords and only a `Repository` URL, so the PyPI page has little metadata. Also a next-version change.
- `Metadata-Version: 2.5`: accepted by Warehouse's source and by the action's twine 7.0.0; the TestPyPI upload is the first real index to see it.
- Build environment: the backend and its dependencies, uv, twine and Python are pinned in the workflow; the runner image (`ubuntu-latest`) and `setup-python`'s 3.12 patch release are not. A drift that changes the bytes stops the run at the hash check.
- The name can be registered by someone else before the first upload.
- The publish workflow has only been run locally; the TestPyPI dispatch is its first end-to-end run.
- PEP 740 attestations depend on `pypa/gh-action-pypi-publish`; confirm them on TestPyPI before PyPI.
