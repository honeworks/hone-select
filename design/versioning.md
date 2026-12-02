# Versioning and releases

This document says what a version number promises, how the next one is
chosen, and how a release reaches users. Part 1 is the same in every
project of this family; part 2 is this project's own.

## Part 1: the rules

### Semantic versioning

Versions follow [Semantic Versioning 2.0](https://semver.org):
`MAJOR.MINOR.PATCH`, for example `1.4.2`. The number is a promise about the
**public surface**, the things users rely on. Part 2 lists them for this
project. Anything not on that list can change in any release.

| Bump | When | Examples |
|---|---|---|
| **Major** (1.4.2 → 2.0.0) | Something on the public surface is removed, renamed or behaves differently, so a user may have to change their code, config, data or commands | an endpoint or flag removed, a default changed, a response field renamed, a file format the new version cannot read without help |
| **Minor** (1.4.2 → 1.5.0) | Something new is added and everything existing keeps working; or something is deprecated; or a minimum requirement goes up | a new endpoint, flag, option or function; a deprecation warning; Go, Node or Python minimum raised; a data migration that old versions cannot undo |
| **Patch** (1.4.2 → 1.4.3) | Nothing is added or changed on purpose: the code is brought back in line with its documentation | a bug fix, a security fix, a speed-up, a dependency update, a clearer error message |

When in doubt between two levels, take the higher one.

A few cases decided once, so they are not argued again:

- **A bug fix that changes documented behaviour** is a fix if the
  documentation was what we meant, and a breaking change if the bug was what
  we documented. Fixing behaviour to match the docs is a patch.
- **A security fix** is a patch even if it refuses something that used to
  work, when that something was the vulnerability. The changelog says so in
  bold.
- **Documentation only** needs no release: the documentation site publishes
  `main` as the `dev` version.
- **Tests, refactoring, CI and tooling** need no release on their own.

### Before 1.0

All projects start at `0.1.0`. While the major version is `0`, the levels
shift down by one (as Cargo and many others do):

- a breaking change bumps the **minor**: `0.4.2` → `0.5.0`;
- everything else, new features included, bumps the **patch**: `0.4.2` → `0.4.3`.

So `0.4.x` releases are always safe to take, and a new `0.y` means "read
the changelog first".

A project goes to `1.0.0` when its public surface is written down in part 2
and we are willing to keep it working for a while. That is a decision, not
a milestone in features.

### Deprecation

Nothing on the public surface disappears without warning. It is first
deprecated in a minor release (a patch before 1.0): it keeps working, the
documentation marks it, and using it logs or prints a warning naming its
replacement. It is removed no earlier than the next major (the next minor
before 1.0), and the changelog entry for the removal says what to use
instead.

### Prereleases

A version may carry a suffix: `2.0.0-rc.1` comes before `2.0.0`. Only
`-alpha.N`, `-beta.N` and `-rc.N` are used, because Python packages can
express exactly those (`2.0.0rc1`; `scripts/changelog.sh pep440` converts).
Prereleases are published but never become the default (`latest` on npm and
the image registries; pip skips them unless asked). Every major release
after 1.0 goes out as at least one release candidate first.

### The changelog decides

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every pull request that changes what users get adds an entry under
`## [Unreleased]`, in one of six sections. CI checks this; a change nobody
can notice gets the `no-changelog` label instead.

| Section | Meaning | Bump (from 1.0) | Bump (before 1.0) |
|---|---|---|---|
| Removed | something on the public surface is gone | major | minor |
| Changed | existing behaviour differs; mark breaking entries **Breaking:** | major if any entry is breaking, otherwise minor | minor if breaking, otherwise patch |
| Added | something new | minor | patch |
| Deprecated | still works, will go | minor | patch |
| Fixed | behaviour brought back to what is documented | patch | patch |
| Security | a vulnerability closed | patch | patch |

The next version is the highest bump any entry asks for. Entries are
written for users: what they can now do or must now change, not which file
moved.

### How a release happens

The tag is the release, and nobody pushes it by hand:

1. **Choose.** The `/release` skill compares `main` with the latest tag:
   the `[Unreleased]` entries, the changes to the public surface it can see
   in the code, the commits. It proposes a version and the reasons for it,
   and flags anything that disagrees (say, only "Fixed" entries but a
   removed flag).
2. **Release pull request.** After the maintainer agrees, it opens a pull
   request that only renames `## [Unreleased]` to `## [X.Y.Z] - <date>`,
   starts a new empty `[Unreleased]`, updates the comparison links, and
   bumps the version in any file that holds one. Its title is
   `Release vX.Y.Z`. The maintainer reviews it and merges it. Closing it
   releases nothing.
3. **Tag.** On `main`, `.github/workflows/tag.yml` sees a merged
   `Release vX.Y.Z` commit, checks that the changelog's newest version is
   `X.Y.Z`, untagged and newer than every tag, and that every file holding
   the version agrees, then tags the merge commit `vX.Y.Z` and starts the
   release workflow. Any other commit to `main` releases nothing, even one
   that edits the changelog's version headings.
   Where a ruleset protects `v*` tags, the GitHub Actions app needs a
   bypass for creating them, or `tag.yml` is refused.
4. **Publish.** `.github/workflows/release.yml` runs all of CI on the tag,
   then publishes every artefact (part 2) and a GitHub release whose notes
   are that version's changelog section.
5. **Documentation.** The documentation site reads the tags: a new minor
   gets its own documentation version, a patch updates the docs of its
   minor.

A published version is never changed or reused. A broken release is fixed
by the next patch; a dangerous one is also yanked or deprecated on the
registries.

## Part 2: hone-select

### What is released

One Python package, `hone-select`, on PyPI (`pip install hone-select`, extras `openai`, `langchain`,
`models`, `cli`), and a GitHub release with the same files and the changelog section. The version is
written in one place, `__version__` in `src/hone_select/_version.py`; `pyproject.toml` reads it. The extra
`models` requires hone-models by version (`hone-models>=0.1`).

### The public surface

1. **The Python API** (design §3 to §5, `docs/concepts.md`, `docs/scorers.md`): the names in
   `hone_select.__all__` and the error classes with what they mean; `hone_select.experiments.__all__`
   (`Project`, `start`, `stop`, `report`, `Ctx`, `TransientError`); `hone_select.explain.explain_run`; and
   `hone_select.dashboard.list_runs`, `run_detail` and `all_candidates`.
2. **The ports** (design §7, `hone_select.ports`): `DecisionClient`, `TextClient`, `Embedder`,
   `RecordSink`, `ScoreCache`, `MachineProbe`, `ModelGuides`, the scorer shape, the trace context keys and
   `PORTS_VERSION`; the entry point groups read (`hone.decision_clients`, `hone.machine_probes`,
   `hone.model_guides`, `hone.<kind>_clients`) and the entry points registered (`hone_models:decision`,
   `hone_models:machine`, `hone_models:guides`). Changing a shape is breaking and raises `PORTS_VERSION`.
3. **The configuration** (design §6, `docs/config.md`): every section and key of `selection.toml`.
   Unknown keys are rejected, so a new optional key is minor; removing or renaming one is breaking.
4. **Records** (design §8, `docs/records.md`): the span names and attributes, `hone.schema_version`, and
   the store (`$HONE_HOME/select/spans.db` and its tables, or JSONL). A new version reads and explains
   stores written by every earlier version of the same major; a new attribute is minor.
5. **Experiments** (design §12, `docs/experiments.md`): the folder layout, the format of
   `experiment.toml` and `cases/`, and the files hone-select writes (`plan.json`, `review.json`,
   `run.json`, `outputs/.../result.json`, `selection.json`, `ratings.jsonl`, `ab_plan.json`, `ab.jsonl`,
   `results/results.json`, `summary.md`). A new version reads, resumes and reports experiments written by
   every earlier version of the same major. Changing how the definition hash or setup ids are computed
   makes approved plans drafts again and moves outputs: breaking.
6. **The dashboard API** (design §9.2, `src/hone_select/experiments/web.py`): `/api/info`, `/api/runs`,
   `/api/runs/<id>`, `/api/candidates`, the `/api/experiments` routes and their writes (review, rate,
   A/B picks and undo).
7. **The command line** (design §9.2, `docs/records.md`, extra `cli`): commands, flags, defaults and exit
   codes.
8. **Settings from the environment**: `HONE_HOME`, `HONE_CAPTURE_CONTENT`, `HONE_GPU_LOCK`, and what
   subjects are given (`HONE_WORKDIR`, `HONE_SEED`, `HONE_GPU_LOCK_HELD`).
9. **The adapters** (design §9.1, `docs/adapters.md`): their classes, constructors and behaviour.
10. The extras and the supported Python versions in `pyproject.toml`.

**Defaults that change outputs** (a judge prompt, `[generate] n`, aggregation, tie margin, the OpenAI
judge's `temperature=0`, the bootstrap in results) change the ranking or totals for the same config and
seed: such a change is minor and its changelog entry says so.

Not on the public surface: modules starting with `_`, names not exported, the dashboard page's layout
(`dashboard.html`), log and error wording, examples and tests. `hone_select.testing` is public (fakes and
contract checkers, design §7.9), for other packages' tests.

### Where to check a change

| Surface | Look at |
|---|---|
| Python API | `src/hone_select/__init__.py`, `src/hone_select/experiments/__init__.py`, design §3 to §5 |
| Ports | `src/hone_select/ports.py`, design §7 |
| Configuration | `src/hone_select/config.py`, `docs/config.md` |
| Records | `src/hone_select/_records.py`, `src/hone_select/explain.py`, `docs/records.md` |
| Experiments | `src/hone_select/experiments/definition.py`, `src/hone_select/experiments/results.py`, `docs/experiments.md` |
| Dashboard API | `src/hone_select/dashboard.py`, `src/hone_select/experiments/web.py` |
| Command line | `src/hone_select/cli.py`, `src/hone_select/experiments/cli.py`, design §9.2 |
| Extras, Python versions | `pyproject.toml` |
