# IgnoreLatch 1.0

[配布ZIPをダウンロード](./IgnoreLatch-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review Git ignore-policy changes and reinclude selected files in a bounded candidate tree.**

A negation such as !dist/readme.txt cannot reinclude a file while dist/
is excluded. Simply opening dist/ can expose other files or activate
previously unreachable nested .gitignore rules. IgnoreLatch shows
actual winning ignore evidence, the first ignored ancestor and the
before/after status of every listed path. After explicit selection it
adds candidate rules and checks the complete listed file set before
emitting a candidate policy. It never reads or edits a real Git checkout.

## Quick start

Python 3.10+ standard library and trusted installed Git on PATH.
Optional --git points to another trusted installed Git binary.

```sh
python ignore_latch.py audit examples/jobs/config.json review
python ignore_latch.py prepare examples/jobs/config.json examples/jobs/plan.json candidate
python ignore_latch.py prepare examples/jobs/config.json examples/jobs/noop.json noop
```

Use new output directories. Audit exit 0 = same listed file status
(rule provenance may differ), 1 = status drift (receipt/template generated),
2 = invalid/unsupported/failed Git or I/O. Prepare exit 0 = candidate
**verified only for listed paths**, 1 = final verification disagreed
(no candidate), 2 = error. Candidate files are not applied to any real
repository. An I/O failure may leave a partial output directory; require
exit 0 and complete files.

## Fictional release example

The old policy ignores *.bin and a nested /private.txt.
The proposed policy also excludes dist/ and dist/sub/, with
!dist/readme.txt and a nested !keep.txt. Both intended files remain
excluded due ancestor rules. The plan selects dist/readme.txt and
dist/sub/keep.txt to reinclude.

| File | Appended rule | Reason |
|---|---|---|
| .gitignore | !/dist/ | open chosen ancestor |
| dist/.gitignore | !/sub/ | open chosen nested ancestor |
| dist/.gitignore | /draft.txt | restore other listed exclusion |
| dist/sub/.gitignore | /other.txt | restore other listed exclusion |

Previously unreachable rules now have effect. dist/draft.txt and
dist/sub/other.txt would have become visible without restoration.
All other listed proposed statuses (including *.bin and private.txt)
are preserved. The no-op example selects an already visible file
and generates no new rules.

## Your own candidate tree

Create a JSON manifest of exact candidate file names and both policy
maps. Values are arrays of exact rule lines, including blank lines
and comments:

```json
{
  "version": 1,
  "paths": ["dist/readme.txt","dist/draft.txt","src/main.txt"],
  "before": {".gitignore":[]},
  "after": {".gitignore":["dist/","!dist/readme.txt"]}
}
```

These are **not paths to your actual repository**. Supply only names,
not files. The app creates empty placeholders and policy files in a
new temporary isolated Git repository. It strips inherited GIT_*
environment, uses temporary HOME, empty external ignore config,
no init templates, and no index entries, hooks, checkout, pull or network.
Supply intended policy explicitly; no import of global ignored state.

Audit writes receipt.json (actual Git version; file status and
rule changes; native source/line/pattern; first ignored ancestor;
before/after directory probes) and plan-template.json (source hash,
empty include_paths and preserve_other_paths=true).
Directory or negation probes may return blank match evidence; the
receipt preserves what native Git reports instead of guessing.
Every file is checked against native visible and ignored ls-files lists.

Copy the plan template. Retain version, source_sha256 and
preserve_other_paths=true; fill include_paths with exact selected
file paths. Prepare starts from the **proposed after** policy:

1. In increasing ancestor depth, append an exact directory negation in
   the parent's .gitignore for each selected ancestor still ignored.
   Re-run native Git at every changed depth.
2. Append exact file negation in immediate parent for any selected file
   still ignored.
3. For other listed files which were proposed ignored and became exposed,
   append exact positive file rules in their parents to restore exclusion.
4. Verify native final classifications of all listed files: selected
   visible, others same as proposed after. Refuse output if this is
   not true.

Read receipt.json, candidate.json (original before and revised after),
and candidate-files/ (complete contents of **changed** .gitignore files).
The app can create a nested ignore file, and uses append-only updates.
File manager hidden-file display may be needed. These are review
candidates, not permission to overwrite real ignore files.

## Primary sources and workflow difference

- [Git gitignore](https://git-scm.com/docs/gitignore) defines per-directory
  precedence, negation and impossibility of reincluding a child of an
  excluded directory.
- [Git check-ignore](https://git-scm.com/docs/git-check-ignore) specifies
  verbose source/line/pattern, NUL records, non-matching and no-index.
  The app uses actual Git, not an invented wildcard interpreter.
- [Git ls-files](https://git-scm.com/docs/git-ls-files) documents the
  other/ignored lists and exclude-standard. Independent native traversals
  confirm classification.

Native tools already explain individual ignored paths. This tool
packages the **closed candidate-tree before/after comparison, ancestor
reinclude plan, other-listed-path retention and tested candidate
rules**. ArchiveBeacon covers archive/export; EolBerth covers line-ending
attributes. This is a different untracked-ignore workflow, without
claims of new Git semantics, universal novelty, minimality or patentability.

## Important limits

- Only exact listed **untracked regular files** and ancestor directories
  in an empty isolated worktree. Git ignore does not affect already tracked
  files. No real contents, submodules, symlinks, empty directory-only
  paths, local/global configuration/excludes or case-insensitive
  filesystem model. Policy files themselves are not included as candidate
  status witnesses; they may need review for tracking.
- Relative simple ASCII paths: 1–512 files, depth ≤8, component ≤64,
  path ≤200, ancestor count ≤1,024. No traversal, .git/.gitignore candidate
  components, duplicate/case-fold/path-prefix collisions.
  256 policy files, 4,096 lines, 256 KiB policy text per policy;
  512 KiB config, 64 KiB plan. UTF-8 rules without embedded line breaks or
  controls except tab; trailing spaces preserved; emitted rules LF.
- Existing lines retained, exact additional literals; no guarantee of
  globally minimum edit. Native Git timeout 30s per command; unknown
  provenance/list disagreement fails closed. No arbitrary shell,
  repo collection, credential or secret scan, security certification.
- **Never treat the candidate as a security guarantee.** Opening an
  ancestor may expose unlisted or future files. Review the whole real
  repo, applicable global/local rules, and whether the new policy
  files should be tracked. The app never applies, stages, commits or
  pushes anything. Reports contain filenames/rules; keep private as needed.

## Verify

```sh
python tests/verify.py
python tests/verify.py --git /usr/bin/git
python examples/make.py NEW_FOLDER
```

Independent generated-pattern oracle: rooted/basename literal/glob plus
ancestor reachability. Real CLI and Git file listings, additional
native-only wildcard/class cases, and separate actual replay of candidate
rule files. For faster reproduction set IGNORELATCH_IN_PROCESS=1 to use
the same public main(argv) with actual Git; default is subprocess.
Synthetic names/rules/empty files only; no package install or network.
Measured reports: verification/. MIT License.
