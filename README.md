# AttrLayerReceipt 1.0

[配布ZIPをダウンロード](./AttrLayerReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Offline Python + Git

Review a bounded .gitattributes migration under ordinary and cached Git attribute queries. Moving or reordering rules and changing an absent file to an empty one can change effective attribute values. Choose a minimal repair from explicitly permitted per-scope alternatives while protecting selected old or baseline observations.

Real Git is used only in freshly initialized temporary synthetic repositories. No real project files, checkout, external filters, global user configuration or credentials are involved.

## Quick walkthrough

The root attributes declare an end-of-line value for shell scripts. The indexed src/.gitattributes resets that value. When the working-tree src/.gitattributes is missing, ordinary check-attr falls back to the indexed file. An empty working-tree file prevents this fallback. Protect the old ordinary and cached values for src/a.sh.

    python3 attr_layer.py plan examples/missing-falls-back-to-index.json --output-dir repair
    python3 attr_layer.py check examples/missing-falls-back-to-index.json repair/proposal.json --recipe repair/recipe.json

The choice restores a missing worktree file at src and retains the indexed rules. Score [1,3] is one changed scope and three changed effective profile/path/attribute values compared with the baseline. No actual file is deleted; a proposal is written in a new output directory.

Exported git_probe.py, recipe.json and observations.json can replay independently of the planner. A verified example is under walkthrough/replay.

    cd walkthrough/replay
    python3 git_probe.py recipe.json > actual.json
    cmp actual.json observations.json

Windows cmd.exe equivalent for the last command is fc /b actual.json observations.json. Tested on Linux with CPython 3.12.16 and Git 2.56.1; Windows was not tested. Use a fresh redirection filename. Requires Python 3.10+ and Git on PATH; no external Python packages, accounts, network or paid API.

## Contract

Use examples/ (34 fixtures plus index.json) as templates. The root object has paths, attributes, sites, and locks.

- paths: already repository-relative query strings, not necessarily existing files. ASCII names, including spaces, are allowed. Absolute paths, "."/".." components and .git/.gitattributes components are excluded. No trailing slash.
- attributes: names of queried attributes. Supported ASCII identifiers start with a letter; binary and builtin_* are excluded.
- sites: ordered unique file scopes, with scope, old, current, allow (candidate choices, including current). scope="" is the root .gitattributes; relative directories identify nested .gitattributes; "@info" is .git/info/attributes and has highest precedence in both modes. A choice has worktree and index. null denotes an absent file, [] an existing zero-byte file, and a string array complete rule lines. LF is added per line. @info's index must be null. Each selected worktree/index pair counts as one scope edit.
- Rules: pattern followed by space/tab-separated attribute terms; blank and initial-comment lines allowed. name is set, -name unset, name=value a value, !name an explicit reset. Empty name= is a value distinct from unspecified. Literal values set/unset/unspecified are excluded to avoid ambiguity with Git's state strings. Patterns support safe ASCII components, * and ?, and ** only as a whole component. Basename patterns match at any depth; leading/internal slash anchors to the scope. * and ? do not cross anchored path separators; ** can span nested components and a final /** matches descendants. A pattern ending in slash does not recursively cover files. Quoted/escaped patterns, brackets, and macros are unsupported.
- locks: profile (worktree or cached), path, attribute, target (old or baseline). worktree falls back to index only if the worktree version is absent. cached uses indexed versions. info overrides other scopes in both. Closer directory rules override each attribute individually; later lines in a file override earlier lines. An explicit !name prevents lower-precedence rules from supplying that attribute.

Try scope-relocation-anchored, info-highest, last-line-per-attribute, unset-versus-unspecified, globstar-zero-components, trailing-slash-no-descendants, cached-drift, impossible-locks or drift-tiebreak.

The report contains full reference/baseline/selected observations and lock comparisons. choices are zero-based candidate indexes in original site order. Exported raw files appear under worktree/, index/ and info/attributes. Missing files are recorded in the recipe; empty exports are zero bytes. The check command recomputes and compares proposal/recipe; standalone replay reads recipe, not later edits to exported raw files. Inspect reports before sharing private path or attribute data.

## Optimization and limits

Candidate assignments are evaluated for fixed path/profile/attribute pairs from highest priority to lowest. Once a pair is settled by a higher-priority rule, no lower one can change it; an explicit unspecified reset also settles a pair. The solver merges equal settled sets and retains their best cumulative choice. Remaining unsettled pairs become unspecified. Optimize lexicographically by changed scopes, changed effective values from baseline, then candidate index tuple in original site order. Old, baseline and selected observations must agree with actual Git.

Exit 0: match or repair. Exit 2: hold (no feasible choice) or hold_cap (budget exceeded, no conclusion); neither emits a proposal. Exit 1: invalid input, mismatch, native error or I/O failure. Bounds: 48 scopes, 1–8 candidates/site, 64 rules/file and 512 characters/line, 64 query paths, 16 attribute names and 512 total profile/path/attribute pairs, 512 locks, 6,000 frontier states, 180,000 transitions, estimated frontier weight 8 million, 5 MB JSON.

Only attributes, not actual data transformations, are compared. No CRLF conversion, filters, diff or merge driver, archive contents, live repo config, global/system attributes, macros, symlinks, non-ASCII matching, arbitrary Git commands or future undeclared paths are evaluated.

## Sources and differentiation

[Git gitattributes](https://git-scm.com/docs/gitattributes) documents per-attribute precedence, index fallback, and directory patterns. [Git check-attr](https://git-scm.com/docs/git-check-attr) defines cached mode and NUL-delimited output. [gitattributes templates](https://github.com/gitattributes/gitattributes) supplies starter rules, and [a builder/path tester](https://leej.uk/tools/gitattributes-builder) builds and checks rules. This project instead searches permitted edits simultaneously across separate working-tree/index file versions, including missing-vs-empty semantics, under multiple locks. Documentation-based comparison only; no competitor execution or validated market uniqueness/demand.

## Test

    python3 tests/oracle.py
    python3 tests/matrix.py
    python3 tests/release.py

Independent exhaustive actual Git oracle: 154 contracts, 1,546 candidate combinations, 1,127 feasible; 1,549 native recipes and 24,520 effective values compared. 48-site stress case (2^48 nominal combinations): 96 transitions, one frontier state. Additional matrix: 144 native recipes, 6,336 values. All 34 CLI examples tested: 31 repair, 1 match, 2 hold. All 32 feasible exports matched raw bytes and standalone Git replay. Nineteen negative checks, one real search cap and one poisoned-ambient-Git environment isolation check passed. Records: verification/.
