# BUGHUNT-FINDINGS — prefaces_lan — 30.12.2026

_Nightly bug hunt (MG ruling 26-09-2026: nightly, one repo, auto-fix HIGH). Hunted against **origin/main @ `0e418666810c0237c91360c08fb688ef765265d8`** — the local main tree was behind 4 and was not used. Scope: repo CODE (`prefaces/build_combined.py`, `tests/test_combined_links.py`, `.githooks/*`, `.github/*`, `.pre-commit-config.yaml`) with the committed data probed only as the builder's input/output. Every finding below carries evidence actually run during this session (worktree `.worktrees/bughunt-3012`, suite live-run, builder live-run, byte-diff).

**Elapsed: ~24 min wall.** · Verdict: **0 HIGH · 2 MEDIUM · 3 LOW** — no auto-fixable HIGH code bug; one MEDIUM-regen residual filed as GTD @DO.

---

## Findings

### M1 · MEDIUM — Committed combined files are stale: builder output ≠ committed files (3-way drift)

The committed `prefaces/lanpref_all.en.md` / `.ru.md` are **not** what the committed builder produces from the committed page files. Live run of `python3 prefaces/build_combined.py` in a clean worktree at `0e41866` regenerates both files with a **+74/−6** byte-diff against the committed copies (`git diff --stat`: 2 files changed, 74 insertions(+), 6 deletions(-)). The drift is three concrete content losses in the published artifact:

1. **Dead index link still live in the committed docs:** committed [prefaces/lanpref_all.en.md:5](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/prefaces/lanpref_all.en.md#L5) (same in `.ru.md`) still points at `../../Uprava-h4060-drain/README.md` — a sibling directory that exists only inside a drain worktree, dead on GitHub — while the fixed builder ([prefaces/build_combined.py:32](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/prefaces/build_combined.py#L32)) emits `[README.md](README.md)`.
2. **19 bylines missing:** every page source carries a `_Dr. Mārcis Gasūns_` tail (verified: `git show origin/main:prefaces/lanpref01.md | grep -c` → 1), and the builder flows it into the combined output (diff shows `+_Dr. Mārcis Gasūns_` ×19 per file); the committed combined files have none of them in the page sections.
3. **Stripped stamp regression:** committed files still open with the `_Created: …` maintenance stamp; the builder strips it ([prefaces/build_combined.py:13](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/prefaces/build_combined.py#L13)).

**Root cause (measured):** PR #13 (`da32026`, "Build the LAN prefaces by default and restore their contents links") **hand-patched the 19 TOC anchor lines** (`git show da32026 -- prefaces/lanpref_all.en.md` touches only TOC lines) instead of regenerating with the fixed builder — so the fix landed in code but never in the committed artifact. **Why the suite missed it:** `tests/test_combined_links.py` asserts TOC-anchor shape and per-page metadata presence, but has **no committed-vs-generated parity test**, so byte drift of the committed artifacts is invisible to it (suite green 4/4 while the artifact is stale — verified live this session).

**Why not auto-fixed here:** MEDIUM = report-only under the standing ruling. Residual → GTD @DO: regenerate both files with the committed builder and add a `build_combined.py --check` style parity gate so this drift class cannot recur (per recurring-means-rule).

### M2 · MEDIUM — Test suite has no CI wiring and no discoverable invocation

The repo's only test suite, [tests/test_combined_links.py](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/tests/test_combined_links.py) (added by PR #13), **runs nowhere automatically**: `.github/workflows/` contains exactly two workflows, `secret-scan.yml` and `dependabot-auto-merge.yml` (verified: `git ls-tree origin/main .github/workflows/`) — nothing runs `unittest`. A builder/data repo whose combined docs are the product relies on a human remembering `python3 tests/test_combined_links.py`.

Secondary: the standard invocation `python3 -m unittest discover -s tests` **fails outright** on the estate's py3.9 (`TypeError: expected str, bytes or os.PathLike object, not NoneType` — namespace-package discovery quirk; reproduced live this session). The working invocation is only the direct-file run. Both facts together mean the guard PR #13 added is effectively off unless hand-invoked.

Fix recipe (not applied, MEDIUM): one small `test.yml` (python3, `python3 tests/test_combined_links.py`) + a `tests/__init__.py` if discovery mode is wanted.

### L1 · LOW — Root README dead cross-repo pointer

[README.md:6](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/README.md#L6): `See [prefaces/README.md](../Uprava-h4060-drain/README.md).` — the target is a sibling directory from a drain worktree (dead outside that context), and the link *text* names `prefaces/README.md`, which does not exist in the repo (verified: `ls prefaces/README.md` → No such file). Same `Uprava-h4060-drain` family as M1-1.

### L2 · LOW — Mutable action tag in dependabot-auto-merge workflow

[.github/workflows/dependabot-auto-merge.yml:21](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/.github/workflows/dependabot-auto-merge.yml#L21): `uses: dependabot/fetch-metadata@v3` — a mutable tag, while the sibling `secret-scan.yml` pins `actions/checkout` and `setup-python` to full SHAs citing the mutable-action-tag rule. Inconsistent with the repo's own pinning standard (low severity: first-party action, `GITHUB_TOKEN`-only permissions).

### L3 · LOW — Stale pre-commit hook pin

[.pre-commit-config.yaml:3](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/.pre-commit-config.yaml#L3): `pre-commit-hooks` pinned at `v4.6.0` (2024-era). Cosmetic staleness; dependabot does not cover this ecosystem here (`.github/dependabot.yml` registers only `github-actions`).

---

## Checked and verified clean (evidence run this session)

- **Suite green at the hunted tip:** `python3 tests/test_combined_links.py -v` in a clean worktree @ `0e41866` → **Ran 4 tests, OK** (committed-TOC shape, builder defaults to `lan`, generated TOC, per-page scan metadata).
- **Builder runs clean and deterministically:** `python3 prefaces/build_combined.py` → `wrote lanpref_all.en.md` / `wrote lanpref_all.ru.md`; output byte-stable on the committed inputs.
- **No crash paths in the builder:** the only unguarded parse (`re.search(r'(\d\d)\.md$', de).group(1)`, [prefaces/build_combined.py:35](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/prefaces/build_combined.py#L35)) is guaranteed by its own glob pattern `lanpref[0-9][0-9].md`; empty-glob runs write a header-only stub under a *different* name (DICT-dependent), so no committed file is at risk of silent wipe.
- **Heading-deepen regex ([prefaces/build_combined.py:41](https://github.com/gasyoun/prefaces_lan/blob/0e418666810c0237c91360c08fb688ef765265d8/prefaces/build_combined.py#L41)) is safe on current data:** it would also deepen `#` lines inside fenced code blocks, but zero fenced blocks exist in any `lanprefNN*.md` (verified: `grep -c '```'` → no hits).
- **No committed secrets / credential-shaped strings** in the repo's tracked files (githooks house gate `secret_gate.py` 1.11.0 + `secret_rules.py` are the installed H8764/H8837 template — upstream-owned in Uprava, battle-hardened, not re-hunted copy-deep; the CI range materializes scanner+rules from the base commit, so the pushed copy cannot judge itself).
- **`manifest.txt` `_images/…` paths and `lanpref_index.html` `../../_static/…` links** are imported provenance artifacts from the CSDL csldoc source tree, not repo wiring — no repo-internal breakage.
- **Workflows' known edge cases are already fenced** (branch-deletion red, self-hosted minutes, force-push base resolution, no-cancel-in-progress coverage hole — each with a dated measured note in-file).

## Auto-fix outcome (Phase 3)

**0 HIGH code bugs found → no auto-fix branch.** No HIGH credential/infra finding → no credential GTD row. One MEDIUM residual (M1 regen + parity gate) filed as GTD @DO in the same pass.

---

_BUGHUNT-FINDINGS-prefaces_lan-30.12.2026 · Dr. Mārcis Gasūns estate, agent nightly lane_
