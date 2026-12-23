# Lint rules

`oxlint.config.ts` carries a `disabledRules` object of preset rules not yet adopted; a rule left there is expected to carry its reason in the pull request. Use this when enabling a rule, or when `yarn lint` fails on a tree whose analysis dependencies are not installed

## Enabling a rule

- Measure before adopting: flip the rule's `"off"` entry to `"error"` in `oxlint.config.ts`, run `./node_modules/.bin/oxlint . --format=json`, and restore the file in a `finally` block. Filter `diagnostics` on `code`, normalised from `plugin(rule)` to `plugin/rule`; matching the configured spelling returns zero hits for every rule and reports a free win
- Sort candidates by hit count. A PR over roughly 100 changed files loses review coverage, so split the batch; past about 100 files, split
- One rule is one commit: remove its `disabledRules` entry and add `"<plugin>/<rule>": "error"` to the root `rules` block. Removing the `off` entry alone lints clean because the preset enables it, but it drifts from the adopted shape. Subject `build(lint): adopt <plugin>/<rule>`
- Run `./node_modules/.bin/oxlint . --fix` first for mechanical rules, then read the diff: quote conversions, lost numeric separators and redundant assertions that exposed a real cast need hand edits
- Run every gate for the trees the rule touches: root `yarn lint`, `yarn typecheck`, `yarn test:ci`, `yarn test:scripts` and `yarn check:generated`, plus `yarn --cwd analysis typecheck` and `yarn test` inside `analysis/`, and the Ko-fi gates when it is touched. The analysis config compiles shared `src/` and `scripts/` under its own lib and target: `.at()` needed `ES2022.Array` in `analysis/tsconfig.json`, which the root typecheck never sees
- Re-run lint after a rebase: code merged from `main` can break the newly enabled rule

## Type-aware lint needs the analysis tree installed

- `yarn lint` runs type-aware oxlint over `analysis/**`. Without `analysis/node_modules` it reports false `typescript/no-unnecessary-type-assertion` errors on casts the analysis typecheck needs; removing the casts breaks the analysis typecheck. Install analysis dependencies in the CI frontend job before lint (as the analysis job does) and locally before judging lint, then remove any symlink before committing
- Untracked copies and scratch directories under the repository root can carry their own `oxlint.config.ts` and fail plain `yarn lint` on duplicate plugin registration. Lint the tracked tree with `git ls-files -z | xargs -0 --no-run-if-empty ./node_modules/.bin/oxlint --deny-warnings` and name the new untracked source files explicitly
- Reproduce a lint failure at the parent head before attributing it to your change: pre-existing errors in untouched files belong in the PR body line, not in a fix commit

## Per-rule fixes

- `unicorn/prefer-at`: `.at(-1)` on a tuple types as `T | undefined`; export a constant with an explicit guard instead of a non-null assertion
- `typescript/no-misused-promises`: wrap a promise-returning handler at the call site (`onClick={() => { void handleCopy(); }}`), and type a fetch mock as `ReturnType<typeof vi.fn<typeof fetch>>`
- `typescript/require-array-sort-compare`: sort generated output with a code-unit comparator `(l, r) => (l < r ? -1 : l > r ? 1 : 0)`, never `localeCompare`, or committed JSON silently reorders
- `typescript/use-unknown-in-catch-callback-variable`: scope the exemption to `["scripts/**/*.{js,mjs}"]`, never to a constant that also matches TypeScript files such as `vite.config.mts`
- `no-instanceof` replacements: small named predicates over `nodeType`, `namespaceURI`, `Object.prototype.toString.call` and marker fields; prove cross-realm behaviour with an iframe fixture
- `no-unknown-returns`: name the type at the boundary (`JsonValue`, a `DocumentValue` for Firestore fields, `Error` for a passed-on throw) and validate or rethrow instead of casting
- Never disable a rule `main` just enabled to make a branch pass, and never add an override that hides the next real violation
