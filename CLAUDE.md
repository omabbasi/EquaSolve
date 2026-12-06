# EquaSolve — working notes

## What this is

EquaSolve is a general engineering equation solver distributed as **one self-contained
HTML file** — no build step, no dependencies, no server. Open the release at the repo
root (currently `EquaSolve_V1_3_135.html`) in a browser and it runs. Author: Dr. Omar Al-Abbasi, Mechanical Engineering, University of
Bahrain. The accompanying paper is published in the *International Journal of
Thermodynamics*, **Vol. 29 (No. 4), pp. 325–338, 2026**, `doi:10.5541/ijot.1978096`.
Cite it with volume, issue and pages. It was published online on **1 December 2026**, and
the DOI resolves to the article on DergiPark.

**The paper's results were computed with `v1.3.100`** (Zenodo version DOI
`10.5281/zenodo.22278668`) — confirmed by the author, 8 Sep 2026. That is the build to
cite for reproducing them, the same way `v1.3.35` is the build behind the CAE
submission. v1.3.100 predates the unit-mixing fix in v1.3.104, so in that build a model
combining mechanical units (force, torque, length) with pressure or energy units is off
by 1000x, and bracketed units in optimizer-family modes were discarded rather than
converted. **The author confirmed on 8 Sep 2026 that none of the paper's examples are
affected** — they stay inside a single unit family. The published results stand; do not
re-open this.

**Done, 25 Sep 2026:** the final typeset article (`../Manuscript/3-1978096-Final.pdf`)
assigned Vol. 29 (No. 4), pp. 325–338, 2026, published online 1 December 2026. Those
details were applied in all three places — the citation block in `README.md` (prose +
BibTeX), `preferred-citation` in `CITATION.cff` (its `notes` field dropped), and the
Citation card on the About page, which shipped as v1.3.115.

**Done, 6 Dec 2026:** the paper went online on 1 December 2026. The DOI now resolves, and
Crossref holds the record with the same volume, issue and pages. The pre-publication notes
in `README.md` were replaced with the publication date, and the BibTeX entry gained
`month = dec` to match `CITATION.cff`. Nothing about the paper's citation is pending.

## How development actually happens

Builds are produced whole, not patched incrementally, and are versioned by filename
(`EquaSolve_V1_3_97.html`). Historically each new build landed in `~/Downloads`, which
is why sixty-odd versions accumulated there. **That is no longer the source of truth —
this repo is.**

**The repository root holds exactly one build: the current release.** Every earlier
version lives in `Archive/` and nowhere else. Do not leave old releases at the root.

**Bug fixes are released end to end without asking at each step** (the author's standing
instruction, 9 Nov 2026). When the author asks for a bug fix: fix it, build the new
version, run the checks, update the release files, and push to GitHub, then report what
shipped. The checks are to reproduce the bug on the old build, confirm the fix on the new
one, and compare every built-in example between the two. Stop and ask instead of pushing
if a check fails, if results change in a way the fix did not intend, or if local work has
diverged from GitHub. This covers bug fixes the author asked for, not unrequested changes,
and never force-pushing or rewriting history.

When a new build is produced:

1. `git rm` the previous release from the root.
2. Add the new build to the root as `EquaSolve_V1_3_NN.html`.
3. Copy the same file into `Archive/` under that name.
4. Commit with the version as the subject line (e.g. `v1.3.98`), then `git tag v1.3.98`.
5. Bump the version strings in `README.md` and `version:` in `CITATION.cff`.
   The **Download button** at the top of `README.md` names the build, so a download
   saves as `EquaSolve_V1_3_NNN.html` rather than a version-less `EquaSolve.html`.
   That URL is rewritten automatically by the release workflow right after the
   release is created, which pushes a one-line commit to `main` — so do not bump it
   by hand, and expect that commit to appear. Every release still carries a copy
   under the fixed name `EquaSolve.html` as well, giving
   `.../releases/latest/download/EquaSolve.html` as a permanent link for scripts.
6. Push `main` **and the tag** (`git push origin main --tags`).
7. **Create a GitHub Release from the tag** — the tag alone is not a release. Without
   this the sidebar "Latest" badge stays on the previous version and, more importantly,
   Zenodo never archives the build (it triggers on releases only, never on tags). This
   step was silently skipped for v1.3.101, v1.3.102 and v1.3.103.
8. After the release, add the newly minted **version DOI** to `identifiers` in
   `CITATION.cff` and to the DOI table in `README.md`. Leave the concept DOI alone.

To compare two builds, diff the archived copies directly — this needs no shared filename
and always works:

```bash
git diff --no-index Archive/EquaSolve_V1_3_89.html Archive/EquaSolve_V1_3_97.html
```

Builds up to v1.3.97 also share a canonical path (`EquaSolve.html`) inside their own
commits, so `git diff v1.3.89 v1.3.97 -- EquaSolve.html` still works for that range. That
file was removed from the root on 3 Sep 2026; releases after v1.3.97 will not have it.

## Conventions that matter

- **Never rewrite line endings.** `.gitattributes` marks HTML/Python as binary-ish on
  purpose. A whole-file CRLF flip would make every diff useless.
- **Version numbers are not semver.** `1.3.97` is a running counter; `1.4` exists and
  sits chronologically *between* `1.3.15` and `1.3.16`. Order by commit date, not by
  parsing the number.
- Sub-revisions use a fourth component (`v1.3.42.3`) — same-day iterations on a build.

## Repo is inside OneDrive

The working tree lives under `D:\OneDrive - University of Bahrain\`. The packed
repository is small (~1 MB for all 68 builds, thanks to delta compression), so sync
is not a practical problem, but avoid long-running git operations while OneDrive is
actively syncing.

## Publishing

`origin` is https://github.com/omabbasi/EquaSolve — **public**. Pushing to `main` is
publishing; treat every push as outward-facing.

GitHub Pages serves the live demo at https://omabbasi.github.io/EquaSolve/. The workflow
`.github/workflows/deploy-latest.yml` runs on any push touching a root-level
`EquaSolve_V*.html`, picks the newest by `sort -V | tail -1`, and deploys it.

Two traps in that mechanism:

- **`sort -V` ranks `v1.4` above `v1.3.97`.** An `EquaSolve_V1_4.html` in the repo root
  would silently become the live demo, serving an April build as "latest". The historical
  `v1.4` build is safe inside `Archive/` only because the glob is root-only — keep it there.
- **Only root-level files are globbed.** Publishing a release means copying it to the root
  as `EquaSolve_V1_3_NN.html`, not just committing it to `Archive/`.

Because the root holds only one release, `sort -V` now has a single candidate — but keep
the rule anyway: exactly one `EquaSolve_V*.html` at the root, everything else in
`Archive/`. See the release steps under "How development actually happens".

There is no committed `index.html`. The workflow generates its own at deploy time
(`cp "$latest" _site/index.html`), so the root does not need one. This holds only while
Pages is served from GitHub Actions; if it is ever switched to "deploy from branch", a
root `index.html` becomes load-bearing again.

## Resolved

`v1.3.35` was once missing from local disk entirely. It was recovered from this GitHub
repository and verified byte-identical (SHA-256) to the copy attached to the EquaSolve
project on claude.ai. It is the version cited by the CAE journal submission and by
`../Figure_1_EquaSolve_V1_3_35.py`.

## Software archiving (Zenodo)

`.zenodo.json` at the repo root supplies the metadata for the Zenodo record — title,
author, Apache-2.0 licence, keywords, and a `related_identifiers` entry pointing at the
paper's DOI. Without it Zenodo guesses from the GitHub repo and gets the author name and
licence wrong, so keep it in step with `CITATION.cff`.

How the integration works, and its one trap:

- Zenodo archives a repository **only on a GitHub Release**, and **only for releases
  published after** the repo's switch is enabled at zenodo.org/account/settings/github.
  Enabling it later does not backfill; earlier releases are never archived.
- Pushing a tag is not a release. A GitHub Release must be created from the tag.
- Each release mints a new *version DOI*; a single *concept DOI* always resolves to the
  newest. Cite the concept DOI for "the software", the version DOI for "the build I ran".

The paper's DOI (`10.5541/ijot.1978096`) identifies the article. A Zenodo DOI identifies
the code, and is what lets someone cite the exact build behind a result — which is the
point of keeping `Archive/`.

Live values, first archived 3 Sep 2026 from release `v1.3.100`:

- **Concept DOI `10.5281/zenodo.22278667`** — stable, always resolves to the newest
  release. This is the one to put in README badges, `CITATION.cff`, and the app.
- **Version DOI `10.5281/zenodo.22278668`** — release `v1.3.100` only.

**Zenodo can take a while, and that is not a failure.** Records have appeared up to
about 90 minutes after a release. On 25 Sep 2026 a timed-out poll for v1.3.115 was
recorded here as archiving having stopped; it had not, and every release from v1.3.103
on was archived normally. To check, list the records rather than polling for one:
`https://zenodo.org/api/records?q=parent.id:22278667&allversions=true&sort=newest&size=25`.
The repository switch is at zenodo.org/account/settings/github. Zenodo never backfills
releases made while it is off or never published, which is how v1.3.101 and v1.3.102 were missed.

Every future GitHub Release mints a **new version DOI**; the concept DOI never changes.
So after each release, add the new version DOI to `identifiers` in `CITATION.cff` and to
the README table, and leave the concept DOI alone.
