# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Removed

- Automated test suite and test tooling (Vitest, coverage config).

## [3.8.0] - 2026-11-24

### Added

- Mappings for 108 Biome rules, most of them added in Biome 2.6. Each pair was checked by running Biome 2.6.8 and Oxlint 1.95.0 over the examples in the Biome rule's documentation, one file per example. 83 Oxlint rules reported the same examples as the Biome rule, among them `noNull` → `unicorn/no-null`, `noUselessCall` → `no-useless-call`, `noSyncMethods` → `node/no-sync`, `noUnsafeReturn` → `typescript/no-unsafe-return`, `useSpyOn` → `jest/prefer-spy-on` and `vitest/prefer-spy-on`, and 28 Vue rules such as `noVueWatchAfterAwait` → `vue/no-watch-after-await`. Four report more than the Biome rule, which a comment on each mapping records: `noConsoleSpaces`, `noSharedBranchCode`, `useValidNamespaceImports` and `useVueTypedRef`. 21 cover only part of the Biome rule and are reported as a semantic loss that names what goes unreported, for example `noPathConcat` → `node/no-path-concat` (not `import.meta.dirname`), `useCalledWith` → `prefer-called-with` (not `toHaveBeenCalledOnce()`), `useVueValidNextTick` → `vue/valid-next-tick` (not `<script setup>`), `noExcessiveNestedBlocks` → `max-depth` and `useConsistentUnicodeBom` → `unicode-bom` (JavaScript and TypeScript only). The rule options of 16 of them carry over under their Oxlint names, such as `noDynamicRequire`'s `checkDynamicImports` as `esmodule`, `noTripleSlashReference`'s `preferImport` as `prefer-import`, and `useVueConsistentPropNameCasing`'s `ignore` names as anchored `ignoreProps` patterns. Where the defaults differ the Biome default is written out: `noVueExcessiveProps` allows 10 props (Oxlint's `vue/max-props` allows 1), and `useObjectFromEntries` keeps reporting `_.fromPairs` and `lodash.fromPairs` when more functions are configured, since Oxlint's `functions` replaces that list. Seven type-aware counterparts, such as `noUselessTypeAssertion` → `typescript/no-unnecessary-type-assertion`, are reported as not running in a migration without `--type-aware`. Biome rules whose Oxlint namesake reported none of the same examples stay unmapped: `noDelete` (`no-delete-var` only covers variables) and `noUselessSplice` (`unicorn/no-unnecessary-array-splice-count`).
- Biome 2.6 YAML and Markdown formatting. Biome 2.6 formats both by default, but the generated Oxfmt config excluded them as file types only Oxfmt formats, so after migration they were no longer formatted. They are now left in Oxfmt's scope when the project's Biome is 2.6 or later, read from the installed `@biomejs/biome` (walking up to a hoisted workspace install) or else from the version in the config's `$schema`; an unknown version is taken as current and reported as a warning. `yaml.formatter` (`lineWidth`, `indentWidth`, `lineEnding`, `quoteStyle`, `bracketSpacing`, `trailingNewline`) and `markdown.formatter` (`lineWidth`, `lineEnding`, `proseWrap`, `formatEmbeds`, `trailingNewline`) become Oxfmt overrides for the files Biome formats as each language, `enabled: false` excludes those files, and the same sections are read inside Biome `overrides`. Biome's Markdown output ignores its indent settings, so Markdown keeps an Oxfmt `tabWidth` of 2 whatever the global width. Biome formats some YAML file types Oxfmt does not recognise (`.cff`, `.eyaml`, `.eyml`, `.yaml-tmpreferences`, `.yaml-tmtheme`, `.yaml.sed`, `.yml.mysql`), so those are associated with Oxfmt's YAML formatter. Conformance tests run both binaries over YAML and Markdown under default, global and language-level options and compare the output byte for byte; Oxfmt still differs from Biome in collapsing runs of spaces inside a blockquote and in formatting code blocks nested in list items, which Biome leaves as written. `yaml` and `markdown` in a Biome config are no longer reported as top-level fields with no Oxc equivalent.
- The two type-aware rules oxlint-tsgolint 7.0.2005–7.0.2008 added, `typescript/no-unsafe-enum-assignment` and `typescript/no-unsafe-class-instance-assignment`, are treated as type-aware. Biome has no counterpart to migrate from.

### Changed

- Toolchain refreshed to Oxlint 1.95.0, Oxfmt 0.80.0, oxlint-tsgolint 7.0.2008 and Biome 2.6.8, and the inventories under `docs/` regenerated from their schemas. Oxlint 1.89–1.95 added the two tsgolint rules above, now listed in `docs/oxlint-rules.tsv`, `docs/oxlint-vs-tsgolint.tsv` and `docs/tsgolint-rules.tsv`, and marks rules as recommended in its rule metadata; that flag is not a configuration preset and does not change which rules run by default, so the category mapping is unchanged. Oxfmt 0.74–0.80 added no configuration options, so `docs/oxfmt-rules.tsv` is unchanged. Biome 2.6 added about 290 rules, promoted about 60 out of nursery and renamed `useSortedClasses` to `useTailwindSortedClasses`.
- The package now requires Node.js 24.22.3 or later (was 24.21.0), and the repository pnpm 12.23.0.
- Three mappings were re-checked because Oxlint changed what the rule reports. `unicorn/no-useless-undefined` stopped reporting `var` declarations initialised to `undefined` in 1.93, so `noUselessUndefinedInitialization` is now reported as a semantic loss. `typescript/explicit-function-return-type` (from `useExplicitType`) now also reports an untyped function inside an object returned from a typed function, and `unicorn/prefer-global-this` (from `useGlobalThis`) now also reports Web Worker APIs read through `self`; both are documented as reporting more than Biome. Oxlint 1.92 stopped `no-redeclare` reporting TypeScript declaration merging, which Biome allows, so migrated configs no longer report merged interfaces, namespaces and classes.

### Fixed

- `noMisusedPromises` reports a union that contains a promise used as a condition again, such as `Promise<void> | undefined` in an `if`. Biome reports it, but `typescript/no-misused-promises` only does with its `checksConditionals.flagUnions` option set to `"all"`, which Oxlint 1.94 added; the migration now sets it. A conformance test runs both binaries over the same fixture.
- A language-level `lineEnding` of `"auto"` (in `javascript`, `json`, `css` or `graphql` formatter settings, or in an override's `formatter`) no longer produces an Oxfmt config that fails to load. It was copied into `endOfLine`, which Oxfmt rejects with "unknown variant `auto`", so every Oxfmt run failed. It is now reported as a semantic loss and left out, as the top-level `formatter.lineEnding` already was: Oxfmt writes LF, which matches Biome's `"auto"` except on Windows.
- Oxfmt no longer formats files Biome never touches, among the Markdown, YAML and HTML file types it recognises beyond Biome's: Markdown other than `.md` and `.markdown` (`README`, `contents.lr`, `.mdx`, `.mkd`, `.mkdn`, `.mdown`, `.mdwn`, `.mkdown`, `.livemd`, `.ronn`, `.scd`, `.workbook`), YAML Oxfmt finds by name (`.clangd`, `glide.lock`, `pixi.lock`, `.prettierrc`, `.stylelintrc`, `.lintstagedrc`), and `.xht`, `.hta` and `.inc` as HTML. Each was formatted by the first `oxfmt --write` after migration although Biome never formatted it. Biome 2.6 also formats `.htm` and `.svg` as HTML when its HTML formatter is on, so `.htm` is now only excluded while it is off, and `.svg` is associated with Oxfmt's HTML formatter while it is on. The lists come from Oxfmt's file classification and Biome's language tables, and the conformance fixture holds a file of each kind that both binaries are run over.
- Oxfmt no longer formats the other file types it recognises that Biome never formats: Less, PostCSS (`.pcss`, `.postcss`) and `.wxss`, Handlebars and MJML, `.json5` and the other JSON variants Oxfmt reads (`.geojson`, `.topojson`, `.gltf`, `.har`, `.sarif`, `*.json.example` and others), JSON dotfiles such as `.babelrc`, `.swcrc`, `.nycrc` and `.jshintrc`, less common JavaScript extensions and names (`.es6`, `.jsm`, `.sjs`, `Jakefile` and others), and TOML named `Pipfile`, `Cargo.toml.orig` or `*.toml.example`. Before, `.json5` and `.less` were even given the JSON and CSS formatter options, although Biome formats neither. The conformance fixture holds a file of each group that both binaries are run over.
- Biome 2.6's top-level `tailwind` section is no longer reported as a semantic loss. It only tells Biome's Tailwind lint rules where class strings are, none of which has an Oxlint counterpart, and each one the config enables is already reported as unmapped; reporting the section as well blocked `--delete` for a config that enabled no Tailwind rule.
- `useConsistentTestIt` reported the opposite of what Biome reports. Biome prefers `it()` by default and reports `test()`, while Oxlint's `consistent-test-it` defaults to `test`, so a migrated config flagged every `it()` instead. The Biome defaults and its `function` and `withinDescribe` options are now written out (`function` as `fn`). A conformance test runs both binaries over the same fixture.
- `noNoninteractiveElementInteractions` also emits `jsx-a11y/no-static-element-interactions`. Biome reports event handlers on static elements such as `<div onClick>` too, which `jsx-a11y/no-noninteractive-element-interactions` leaves to that rule, so those handlers were silently no longer reported. A conformance test runs both binaries over the same fixture.
- Four mappings that reported none of their Biome rule's documented examples are now reported as a semantic loss naming what goes unreported: `noInvalidConstructorSuper` (`constructor-super` misses a class extending `undefined`), `noExportsInTest` (`jest/no-export` only checks files that call `test()` or `it()`), `noJsxPropsBind` (`react-perf/jsx-no-new-function-as-prop` skips JSX outside a function) and `useFocusableInteractive` (`jsx-a11y/interactive-supports-focus` needs an event handler on the element).
- The conformance test that checks Oxlint accepts the generated config now also reads stdout, where Oxlint prints "Failed to parse oxlint configuration file", so a rejected config can no longer pass it.

## [3.7.2] - 2026-10-14

### Changed

- Toolchain refreshed to Oxlint 1.88.0 and Oxfmt 0.73.0 (Biome stays at 2.5.15 and oxlint-tsgolint at 7.0.2004), and the inventories under `docs/` regenerated from their schemas. Oxlint 1.88 added no rules, so `docs/oxlint-rules.tsv`, `docs/oxlint-vs-tsgolint.tsv` and `docs/tsgolint-rules.tsv` are unchanged. Its one new rule option, `unicorn/prefer-query-selector`'s `allowWithVariables`, needs nothing: Biome's `useDomQuerySelector` reports calls with variable arguments too, which is what the option's default does. Oxfmt 0.73 added two top-level options, `astro` (formatting of `.astro` files, with `allowShorthand`, `compressHTML` and `skipFrontmatter`) and `associations` (formatting matched files as a named language); both are listed in `docs/oxfmt-rules.tsv` with their nested fields, which the inventory script now also reads. Biome has no setting that assigns a language to a path, so `associations` has nothing to migrate from.

### Fixed

- `.astro` and `.svelte` files are no longer silently left unformatted. Biome formats the frontmatter of `.astro` files and the `<script>` blocks of `.svelte` files, but Oxfmt formats neither unless its `astro` or `svelte` option is on, and the generated config set neither, so after migration those files were not formatted at all and nothing said so. Oxfmt 0.73 can now format `.astro` files, so both gaps have a remedy: when the project declares `astro` or `svelte` as a dependency, or the Biome `includes` name the extension, the migration reports a semantic loss that names the option to set and the package it needs (`@astrojs/compiler-rs` as a direct dependency for Astro, `svelte` for Svelte). The options are not turned on automatically, because Oxfmt fails on every run without the package and formats the markup too, which Biome left alone. Nothing is reported when the Biome formatter or its JavaScript formatter is off, the files are excluded, or the config already passes the option through. `astro` can now be passed through from the Biome formatter configuration like `svelte`.
- HTML files are no longer formatted when Biome left them alone. Biome's HTML formatter is off unless `html.formatter.enabled` is `true`, and even then it formats only `.html`, treating `.htm` and `.xhtml` as unknown files, while Oxfmt formats all three, so the first `oxfmt --write` after migration reformatted HTML Biome had never touched. The generated config now ignores `.htm` and `.xhtml`, and `.html` unless the Biome config turns its HTML formatter on. Conformance tests run both binaries with the HTML formatter off and on.
- The Prettier guidance printed with `--prettier` no longer gives steps that fail. It said `oxfmt --migrate=prettier` generates `.oxfmtrc.jsonc`, but Oxfmt writes `.oxfmtrc.json` and exits with "Oxfmt config file already exists" when an Oxfmt config is present, which the migration has just written; the guidance now says to move the generated config aside, run the command, and merge the two. Since Oxfmt 0.73 the command also rejects YAML, JSON5 and TOML Prettier configs and reads `.prettierrc` as JSON, so a detected `.prettierrc.yaml`, `.prettierrc.yml` or `.prettierrc.json5` is named for conversion to JSON, and a `.prettierrc` comes with a note to convert it if it is YAML.

## [3.7.1] - 2026-10-11

### Fixed

- `noInvalidConstructorSuper` and `noUnreachableSuper` were mapped to each other's Oxlint rule. `noInvalidConstructorSuper` (a `super()` call in a class that extends `null` or a literal) went to `no-this-before-super`, which reported none of it, and `noUnreachableSuper` (a missing, conditional or late `super()` call) went to `constructor-super`, which missed `this` used before `super()`. `noInvalidConstructorSuper` now maps to `constructor-super` and `noUnreachableSuper` to both rules. Because `constructor-super` covers both Biome rules, enabling only one of them also reports what the other would; both are in Biome's recommended set, which enables them together. A conformance test runs both binaries over the same fixture.
- `useConsistentBuiltinInstantiation` mapped to `no-new-wrappers`, which only reports `new String()`, `new Number()` and `new Boolean()`, so `Date()`, `Object()`, `Array()`, `Error()`, `RegExp()` and `Promise()` called without `new` were silently no longer reported. It now maps to `unicorn/new-for-builtins`, which reports both halves of the rule; it does not report the `Error` subclasses (`TypeError()`, `RangeError()` and the others) called without `new`, so the mapping is reported as a semantic loss. It also reports `Function()`, and the calls `noInvalidBuiltinInstantiation` reports.
- `noInvalidBuiltinInstantiation` is reported as a semantic loss. Its Oxlint counterpart, `no-new-native-nonconstructor`, reports `new BigInt()` and `new Symbol()` but not constructors that require `new` called without it, such as `Map()` or `Promise()`. It is not mapped to `unicorn/new-for-builtins`, which reports those, because that rule also reports `Error()`, `Array()` and `Date()` calls that Biome only reports under `useConsistentBuiltinInstantiation`, which is not in Biome's recommended set. Both mappings are checked by conformance tests that run both binaries.
- `noPrototypeBuiltins` also emits `prefer-object-has-own`. Biome reports `Object.prototype.hasOwnProperty.call(foo, key)` and `({}).hasOwnProperty.call(foo, key)` and suggests `Object.hasOwn()`, but the migration mapped the rule to `no-prototype-builtins` alone, which only reports the method called on the object itself, so those calls were silently no longer reported. A conformance test runs both binaries over the same fixture.
- `useLiteralKeys` also emits `no-useless-computed-key`. Biome reports both `a["b"]` member access and `{ ["b"]: 1 }` keys written with a literal, but the migration mapped the rule to `typescript/dot-notation` alone, which only covers member access and only runs with type-aware linting, so computed keys were never reported and a migration without `--type-aware` reported none of the rule. `no-useless-computed-key` is not type-aware, so the computed-key half now runs in every migration. With type-aware linting on, the two rules reported what Biome reported on a conformance fixture that runs both binaries.
- `noStaticOnlyClass` maps to `typescript/no-extraneous-class`, with empty and constructor-only classes allowed as Biome allows them, instead of `unicorn/no-static-only-class`. The unicorn rule skips decorated classes and any class whose static members carry a TypeScript modifier such as `private`, `public` or `readonly`, which Biome reports, so those were silently no longer reported. Neither Oxlint rule reports a class whose only member is a static initialization block, so the mapping is reported as a semantic loss. A conformance test runs both binaries over the same fixture.

## [3.7.0] - 2026-10-06

### Added

- Mappings for five Biome rules added in Biome 2.5.15, each verified by running both binaries over the same fixture. `usePromiseRejectErrors` → `prefer-promise-reject-errors` reports what the Biome rule reports, including an empty `Promise.reject()`. `noReactObjectTypeAsDefaultProp` → `react/no-object-type-as-default-prop` is reported as a semantic loss: it reports the same array, object, function, class, regex, `new` and JSX defaults, but not a `Symbol()` default. `noSelfImport` → `import/no-self-import` is reported as a semantic loss too: it reports static `import` and `export … from` statements that resolve to their own file, but not the `require()` calls and dynamic `import()` expressions Biome also reports. The other two are type-aware (tsgolint) rules, so a migration without `--type-aware` reports them as not running: `noMeaninglessVoidOperator` → `typescript/no-meaningless-void-operator` is also a semantic loss with type-aware linting on, because it reports `void` on a value typed `void` or `undefined` but not on other non-call operands such as `void 1`; `useStrictBooleanExpressions` → `typescript/strict-boolean-expressions` reported every line the Biome rule reported across conditions, negation, logical operands and assertion arguments, apart from a value whose type is a conditional type over an unconstrained type parameter, and additionally reports nullable enums, values typed `null` or implicitly `any`, and array predicate callbacks that return a nullable value.
- Fallback guidance for two Biome rules that have no Oxlint equivalent, printed with the other fallback suggestions when the config enables them. `noDeprecatedImports` points at `typescript/no-deprecated`, which is type-aware and reports each use of a deprecated symbol rather than the import, and `noForIn` at `guard-for-in` and `typescript/no-for-in-array`, neither of which forbids every for-in loop. Both rules are still reported as having no equivalent; on a shared fixture none of the three Oxlint rules reported the lines the Biome rule reported in full.

### Changed

- Toolchain refreshed to Oxlint 1.87.0, Oxfmt 0.72.0 and Biome 2.5.15 (oxlint-tsgolint stays at 7.0.2003), and the inventories under `docs/` regenerated from their schemas. Oxlint 1.86 added one rule, `typescript/no-generated-empty-object-type`, now listed in `docs/oxlint-rules.tsv` and `docs/oxlint-vs-tsgolint.tsv`; it is the tsgolint rule Oxlint 1.85 still rejected as unknown, so all 60 type-aware rules tsgolint implements can now be enabled, and the README and the type-aware guidance printed by the migration no longer say otherwise. Biome has no equivalent rule. Oxlint 1.87 added no rules, and the one new rule option, `react/only-export-components`' `allowCompoundComponents`, has no Biome counterpart to migrate from. Oxfmt 0.71–0.72 added no configuration options, so `docs/oxfmt-rules.tsv` is unchanged; 0.72 formats Markdown with its own formatter instead of Prettier, which needs nothing here because Markdown is already excluded as a language Biome never formatted. Biome 2.5.15 added 11 nursery rules; the five with an Oxlint counterpart are mapped (see Added), and `noAstroConflictingSetDirectives`, `noMisplacedListElements`, `noSvelteExportLet`, `noTailwindRawColors`, `useLogicalProperties` and `useSvelteKitRuneImports` stay unmapped because Oxlint has no rule for them.

### Fixed

- A pattern listed after a negated one in `includes` is no longer dropped. Biome applies `includes` in order, so `["**", "!build/**", "build/keep.ts"]` still formats and lints `build/keep.ts`, but the migration kept only the exclusion and reported nothing, so Oxfmt and Oxlint silently skipped the file. Top-level `files`, `linter` and `formatter` re-includes are now written as `!` entries in `ignorePatterns`, placed ahead of the other ignore sources so they only lift the exceptions they follow, and conformance tests run both binaries over the same fixture. Biome does not look inside a directory an earlier exception excluded, so a re-include of a file below one, such as `build/sub/keep.ts` after `!build/**`, reaches nothing; it is left out with a warning, which Oxfmt and Oxlint then match. Only a re-include whose glob spans directories, such as `lib/**/keep.ts`, can still reach files Biome skips: Oxfmt reads it as Biome does, Oxlint lifts the exclusion for every file it matches, and the migration warns about that one case. An override's `excludeFiles` cannot carry an exception, so an override that re-includes files is split into one override per run of re-included patterns, each excluded only by the exceptions that follow it. Re-included patterns are no longer listed in the loss for a positive selection Oxc cannot represent, since they are migrated. When both `files.includes` and a tool's own `includes` re-include files, the tool's re-includes are reported as a semantic loss, because one `ignorePatterns` list cannot keep the two apart.
- `includes` patterns without a slash are anchored at the project root, as Biome anchors them. Biome 2 matches `"!dist"` and `"!*.gen.ts"` at the config root only, so `packages/app/dist` and `src/api.gen.ts` stay formatted and linted, but the migration wrote `dist` and `*.gen.ts` into `ignorePatterns`, which Oxlint and Oxfmt match at any depth, and silently excluded them. Such an exception is now written with a leading `/` (`/dist`, `/*.gen.ts`). The same held for overrides: Biome applies `"includes": ["*.ts"]` to root files only, while an Oxlint or Oxfmt override with `files: ["*.ts"]` applied to every `.ts` file; override patterns are now written with `./` (`./*.ts`), because a leading `/` matches nothing there. The legacy `include` and `ignore` fields, which Biome 1 matched at any depth, and `.biomeignore` patterns are unchanged. Conformance tests run both binaries for the top-level and the override case.
- A pattern with a leading `/` no longer fails the migration as "an absolute path", and is rebased with the others when the configs are written above the Biome project. Oxlint and Oxfmt read a leading `/` as anchoring the pattern to the config directory, so a `.biomeignore` entry such as `/dist` produced configs both tools load; the check rejected them.
- An `includes` pattern Biome matches against no path is no longer migrated as an ignore pattern. Biome 2 matches nothing with a pattern that ends in `/`, one that starts with `/`, or an exception that starts with `./`, so `"!out/"`, `"!/out"` and `"!./out/**"` exclude nothing and Biome keeps formatting and linting the directory, while Oxlint and Oxfmt read `out/` and `/out` in `ignorePatterns` as the directory, so the migrated config silently skipped files Biome processed. Such an exception, and a force-ignore or re-include written the same way, is now left out and reported as a warning that names the pattern to add if the path was meant to be excluded. A positive pattern starting with `./` is read without the prefix, as Biome reads it. A conformance test runs both binaries over the same fixture.

## [3.6.1] - 2026-09-28

### Fixed

- A Biome rule the config turns `off` no longer counts as a semantic loss when its Oxlint counterpart covers only part of it, needs type-aware linting, or does not exist, and its options are no longer reported as unmigrated. The rule produced no diagnostics in Biome, so nothing is lost; the Oxlint rule is still emitted as `off` so it overrides any category preset.
- Existing `oxlint`, `oxfmt` and `oxlint-tsgolint` entries are no longer overwritten with this tool's pinned version. A newer range was downgraded (`^1.99.0` became `^1.85.0`), a `catalog:` or `workspace:` reference was replaced, and a tool listed under `dependencies` got a second, conflicting `devDependencies` entry. Only a plain semver range older than the target version is raised now; anything else is reported as already present.
- A script running `biome lint --unsafe` or `biome check --unsafe` without `--write` is rewritten to a read-only Oxlint command. Biome applies no fixes without `--write`, but the rewrite produced `oxlint --fix --fix-suggestions --fix-dangerously`, turning a check into a script that rewrites source files.
- `--delete` no longer removes the Biome config while package scripts still invoke Biome. The dependency was already kept in that case, but the config was deleted, so a `biome check` script left behind — for example when `--update-scripts` was not passed — silently ran with Biome's defaults. Cleanup is now skipped with `blockedReason` naming the scripts, and the report's `packageJson.scriptsStillUsingBiome` lists them.
- Biome's canonical exclusion form, `"includes": ["**", "!dist"]` — which `biome migrate` itself writes — no longer fails the migration with false semantic losses. The `**` was treated as a positive include selection Oxc cannot represent, although it selects every file, so any config excluding a directory this way reported `success: false` and could not be migrated with `--delete`. A `formatter.includes` exception also reported the internal `exclude` key as an unmigrated formatter option, although the pattern was migrated.
- Four mappings that cover only part of the Biome rule are now reported as semantic losses: `noBarrelFile` → `oxc/no-barrel-file` only counts `export *` and only reports past a threshold of 100 re-exported modules, so it reported none of Biome's documented examples; `noExcessiveCognitiveComplexity` → `complexity` scores cyclomatic rather than cognitive complexity, `useArrowFunction` → `prefer-arrow-callback` only checks callbacks, and `noUselessSwitchCase` → `unicorn/no-useless-switch-case` only checks a trailing `default`. `noExcessiveCognitiveComplexity` also carries `maxAllowedComplexity` over as `max`, defaulting to Biome's 15 instead of Oxlint's 20.
- The generated Oxlint config declares `env: { browser: true, node: true }` whenever the Biome linter is enabled. Biome resolves browser and Node.js globals without configuration, while Oxlint only knows ECMAScript builtins, so `noUndeclaredVariables` → `no-undef` reported every use of `window`, `document`, `console`, `process` and `Buffer`, and `no-global-assign` and `no-implied-eval` missed the globals they guard. With both environments the three rules report what Biome reports, which a conformance test checks.
- Six Biome rules migrated with Oxlint's defaults where those differ from Biome's, so the Oxlint rule reported something else. `noConfusingLabels` now sets `no-labels` `allowLoop`, since Biome allows labels on loops; `noDoubleEquals` sets `eqeqeq` `null: "ignore"` unless `ignoreNull` is `false`; `noRestrictedGlobals` always denies `event` and `error`, as Biome does, and carries `deniedGlobals` over, where it previously restricted nothing; `useConsistentMemberAccessibility` defaults to `no-public` like Biome's `noPublic` instead of Oxlint's `explicit`, and carries `accessibility: "explicit"` over; and `noEmptyBlockStatements` also emits `no-empty-function` and `no-empty-static-block`, because Biome reports empty functions and static blocks too. `noAssignInExpressions` uses `no-cond-assign`'s `always` mode and is reported as a semantic loss, since Oxlint does not report assignments nested in other expressions. Options Oxlint cannot express (`allowedLabels`, `accessibility: "none"`) are reported as losses. Each default is checked by a conformance test that runs both binaries.
- Four Biome rules were mapped to Oxlint rules that check something else. `noImplicitBoolean` (explicit values on boolean JSX attributes) now maps to `react/jsx-boolean-value` in `always` mode instead of `no-implicit-coercion`, and `useConsistentCurlyBraces` (braces in JSX) to `react/jsx-curly-brace-presence` instead of `curly`, which reported statement braces; a JSX element passed as a prop without braces is still not reported, so that mapping is reported as a semantic loss. `noUselessContinue` mapped to `no-continue`, which reports every `continue`, and `useSimplifiedLogicExpression` to `unicorn/prefer-logical-operator-over-ternary`, which reports `a ? a : b`; Oxlint has no equivalent for either, so both, and the legacy `noUnnecessaryContinue` name, are now reported as having no Oxlint equivalent.
- Biome rules whose only Oxlint counterpart is a type-aware (tsgolint) rule are reported as a semantic loss when the migration does not turn on type-aware linting and the Biome config has the rule enabled. Oxlint skips those rules without `--type-aware`, so twenty mappings — `useLiteralKeys`, `useOptionalChain`, `useExportType`, `noFloatingPromises` and others — previously emitted a rule that never ran, while the migration reported success. `useThrowOnlyError` instead falls back to `no-throw-literal`, which reports what the Biome rule reports.
- When several configured Biome rules map to the same Oxlint rule, the strongest severity now wins instead of whichever rule the config listed last. Previously `noUnusedVariables: "error"` followed by `noUnusedFunctionParameters: "off"` wrote `no-unused-vars: "off"` and dropped every unused-variable diagnostic; that pair now emits `no-unused-vars` with `args: "none"`, which reports exactly what Biome does. Other disabled sources whose shared Oxlint rule stays on are reported as a warning, and enabled sources carrying conflicting options are reported as a semantic loss. A conformance test runs both binaries over the same fixture.

## [3.6.0] - 2026-09-26

### Added

- Mappings for seven Biome rules added in Biome 2.5.12–2.5.14, each verified by running both binaries over the same fixture. `noReturnInFinally` → `promise/no-return-in-finally`, `noUnmodifiedLoopCondition` → `no-unmodified-loop-condition` and `useModernMathApis` → `unicorn/prefer-modern-math-apis` report what the Biome rule reports. `useConsistentFunctionStyle` → `func-style` carries `style` and `allowArrowFunctions` over and sets `allowTypeAnnotation` in declaration mode, because Biome exempts variables with a type annotation there. `useValidTestTitle` → `jest/valid-title` and `vitest/valid-title` carries `disallowedWords` over, and also reports titles that repeat the test function's name (`it('it should …')`), which Biome does not; setting `disallowedWords` is reported as a semantic loss because Oxlint then stops reporting titles with leading or trailing whitespace. `useVueBaseImport` → `vue/prefer-import-from-vue` also reports `@vue/shared` imports of names `vue` does not re-export. `noUnsafeIframeSandbox` → `react/iframe-missing-sandbox` is reported as a semantic loss: it misses the `allow-scripts allow-same-origin` combination when the value is written as a JSX expression, and it also reports iframes with no or an invalid `sandbox`, which Biome leaves to `useIframeSandbox`.
- Biome's `graphql` section is migrated instead of being reported as having no Oxc equivalent. Oxfmt has formatted GraphQL natively since 0.57, so `graphql.formatter.enabled: false` now excludes `**/*.{graphql,gql}` from Oxfmt, and `indentStyle`, `indentWidth`, `lineWidth`, `lineEnding`, `bracketSpacing` and `trailingNewline` map onto an Oxfmt override for those files, top-level and per Biome override. `quoteStyle` is accepted without a loss, since GraphQL strings are always double-quoted and neither tool acts on it. A conformance test runs both binaries over the same GraphQL source and checks the output matches. The GraphQL migration hint no longer suggests `graphql-prettier` or says Oxfmt may support GraphQL later.
- Mappings for two Biome rules whose partial Oxlint counterparts already existed, both reported as semantic losses: `noInlineStyles` → `react/forbid-dom-props` with `style` forbidden, which misses `style` passed through `React.createElement()` and in HTML, Vue, Svelte or Astro templates; and `noUnresolvedImports` → `import/named`, which reports missing named exports in JavaScript files only and does not report unresolvable import paths.

### Changed

- Toolchain refreshed to Oxlint 1.85.0, Oxfmt 0.70.0, oxlint-tsgolint 7.0.2003 and Biome 2.5.14, and the inventories under `docs/` regenerated from their schemas. Oxlint 1.82–1.85 and Oxfmt 0.67–0.70 shipped no new rules and no new Oxfmt options, so `docs/oxlint-rules.tsv`, `docs/oxfmt-rules.tsv` and `docs/oxlint-vs-tsgolint.tsv` are unchanged; the one new rule option, `no-unmodified-loop-condition`'s `checkConditionalExpressions`, has no Biome counterpart to migrate from. oxlint-tsgolint 7.0.2003 implements `no-generated-empty-object-type`, which `docs/tsgolint-rules.tsv` now lists, but Oxlint 1.85 rejects `typescript/no-generated-empty-object-type` as an unknown rule, so it cannot be enabled until an Oxlint release exposes it; Biome has no equivalent rule either way. Biome 2.5.12–2.5.14 added 22 nursery rules; the seven with an Oxlint counterpart are mapped (see Added), and `noBunModules`, `noInvalidFileInputAccept`, `noJsonUnsafeValues`, `noObsoleteTags`, `noSvelteAtDebugTags`, `noSvelteAtHtmlTags`, `noThisOutsideOfClass`, `noVueDeprecatedScopedSlots`, `noVueUndeclaredDirectives`, `noXorAsExponentiation`, `useBetterDomTraversing`, `useConsistentObjectKeys`, `useFlatMathMinMax`, `useLayeredStyles` and `useReactNamingConvention` stay unmapped because Oxlint has no rule for them.

## [3.5.0] - 2026-09-03

### Added

- `useArrayFind`, `useIncludes` and `useStringStartsEndsWith` now migrate to `unicorn/prefer-array-find`, `unicorn/prefer-includes` and `unicorn/prefer-string-starts-ends-with` when the migration does not turn on type-aware linting. Their only Oxlint counterpart was a tsgolint rule that never runs without `--type-aware`, so the default migration silently dropped those diagnostics. The fallback replaces the type-aware rule instead of joining it, so enabling the type-aware profile later never double-reports a line. `unicorn/prefer-string-starts-ends-with` covers only the anchored-regex form of what Biome flags, so the remainder is reported as a semantic loss. Overrides use the same substitution as the top-level config. ([7e03794](https://github.com/entro314-labs/biome-to-oxc/commit/7e03794))
- Biome's `assist` section is migrated instead of being dropped as an unrecognised top-level field. Actions the config names explicitly map onto the Oxfmt options that implement them: `assist.actions.source.organizeImports` → `sortImports` (with `sortBareImports` → `sortImports.sortSideEffects`), and `useSortedPackageJson` → `sortPackageJson`, which also lifts the pin that otherwise stops Oxfmt sorting a `package.json`. Every other source action, `assist.includes`, `organizeImports`' `groups` and `identifierOrder`, actions enabled only through a preset, and per-override `assist` are reported as semantic losses. Migrating either action warns that Oxfmt's first run reorders once, since Biome and Oxfmt sort imports and `package.json` keys differently, and a config that never settles `organizeImports` warns that Biome sorted imports through its recommended assist set while Oxfmt's `sortImports` defaults to off. ([0095ee1](https://github.com/entro314-labs/biome-to-oxc/commit/0095ee1), [372d0e1](https://github.com/entro314-labs/biome-to-oxc/commit/372d0e1))
- Mappings for three Biome rules whose Oxlint counterparts already existed: `noJsxPropsBind` → `react-perf/jsx-no-new-function-as-prop`, `useControlLabel` → `jsx-a11y/control-has-associated-label`, and `useStaticResponseMethods` → `unicorn/prefer-response-static-json`. The first two report what the Biome rule reports; `useStaticResponseMethods` reports a semantic loss, because the Oxlint rule does not cover the `new Response(null, { status, headers })` form Biome rewrites to `Response.redirect()`. ([08ccf92](https://github.com/entro314-labs/biome-to-oxc/commit/08ccf92))
- `useReactCompiler`'s `compilationMode` is reported as a semantic loss when set to `annotation` or `all`. Oxlint exposes no React Compiler configuration and runs it with fixed options equivalent to Biome's default `infer`, so those modes change which functions are analysed. The rules still migrate; only the option is dropped. ([5305b17](https://github.com/entro314-labs/biome-to-oxc/commit/5305b17))
### Changed

- `useReactCompiler` now maps to all 22 React Compiler rules Oxlint implements, instead of the 12 that ESLint's recommended presets enable. Biome runs the whole compiler and reports every bailout, so the shorter list lost diagnostics the source config produced; `react/void-use-memo` is now emitted too. The mapping is no longer reported as a semantic loss. ([94d35b6](https://github.com/entro314-labs/biome-to-oxc/commit/94d35b6))

## [3.4.0] - 2026-09-03

### Added

- `useArrayFind`, `useIncludes` and `useStringStartsEndsWith` now migrate to `unicorn/prefer-array-find`, `unicorn/prefer-includes` and `unicorn/prefer-string-starts-ends-with` when the migration does not turn on type-aware linting. Their only Oxlint counterpart was a tsgolint rule that never runs without `--type-aware`, so the default migration dropped those diagnostics. The fallback replaces the type-aware rule instead of joining it, so enabling the type-aware profile later never double-reports a line. `unicorn/prefer-string-starts-ends-with` covers only the anchored-regex form of what Biome flags, so the remainder is reported as a semantic loss. Overrides use the same substitution as the top-level config. ([7e03794](https://github.com/entro314-labs/biome-to-oxc/commit/7e03794))
- Biome's `assist` section is migrated instead of being dropped as an unrecognised top-level field. Actions the config names explicitly map onto the Oxfmt options that implement them: `assist.actions.source.organizeImports` → `sortImports` (with `sortBareImports` → `sortImports.sortSideEffects`), and `useSortedPackageJson` → `sortPackageJson`, which also lifts the pin that otherwise stops Oxfmt sorting a `package.json`. Every other source action, `assist.includes`, `organizeImports`' `groups` and `identifierOrder`, actions enabled only through a preset, and per-override `assist` are reported as semantic losses. Migrating either action warns that Oxfmt's first run reorders once, since Biome and Oxfmt sort imports and `package.json` keys differently, and a config that never settles `organizeImports` warns that Biome sorted imports through its recommended assist set while Oxfmt's `sortImports` defaults to off. ([0095ee1](https://github.com/entro314-labs/biome-to-oxc/commit/0095ee1), [372d0e1](https://github.com/entro314-labs/biome-to-oxc/commit/372d0e1))
- Mappings for three Biome rules whose Oxlint counterparts already existed: `noJsxPropsBind` → `react-perf/jsx-no-new-function-as-prop`, `useControlLabel` → `jsx-a11y/control-has-associated-label`, and `useStaticResponseMethods` → `unicorn/prefer-response-static-json`. The first two report what the Biome rule reports; `useStaticResponseMethods` reports a semantic loss, because the Oxlint rule does not cover the `new Response(null, { status, headers })` form Biome rewrites to `Response.redirect()`. ([08ccf92](https://github.com/entro314-labs/biome-to-oxc/commit/08ccf92))
- `useReactCompiler`'s `compilationMode` is reported as a semantic loss when set to `annotation` or `all`. Oxlint exposes no React Compiler configuration and runs it with fixed options equivalent to Biome's default `infer`, so those modes change which functions are analysed. The rules still migrate; only the option is dropped. ([5305b17](https://github.com/entro314-labs/biome-to-oxc/commit/5305b17))

### Changed

- `useReactCompiler` now maps to all 22 React Compiler rules Oxlint implements, instead of the 12 that ESLint's recommended presets enable. Biome runs the whole compiler and reports every bailout, so the shorter list lost diagnostics the source config produced; `react/void-use-memo` is now emitted too. The mapping is no longer reported as a semantic loss. ([94d35b6](https://github.com/entro314-labs/biome-to-oxc/commit/94d35b6))

## [3.3.0] - 2026-09-03

### Added

- `useArrayFind`, `useIncludes` and `useStringStartsEndsWith` now migrate to `unicorn/prefer-array-find`, `unicorn/prefer-includes` and `unicorn/prefer-string-starts-ends-with` when the migration does not enable type-aware linting. Their only Oxlint counterpart was a tsgolint rule that never runs without `--type-aware`, so the default migration dropped those diagnostics. The fallback replaces the type-aware rule instead of joining it, so enabling the type-aware profile later never double-reports a line. `unicorn/prefer-string-starts-ends-with` covers only the anchored-regex form of what Biome flags, so the remainder is reported as a semantic loss. Overrides use the same substitution as the top-level config. ([7e03794](https://github.com/entro314-labs/biome-to-oxc/commit/7e03794))
- Biome's `assist` section is migrated instead of being dropped as an unrecognised top-level field. Actions the config names explicitly map onto the Oxfmt options that implement them: `assist.actions.source.organizeImports` → `sortImports` (with `sortBareImports` → `sortImports.sortSideEffects`), and `useSortedPackageJson` → `sortPackageJson`, which also lifts the pin that otherwise stops Oxfmt sorting a `package.json`. Every other source action, `assist.includes`, `organizeImports`' `groups` and `identifierOrder`, actions enabled only through a preset, and per-override `assist` are reported as semantic losses. Migrating either action now warns that Oxfmt's first run reorders once, since Biome and Oxfmt sort imports and `package.json` keys differently, and a config that never settles `organizeImports` warns that Biome sorted imports through its recommended assist set while Oxfmt's `sortImports` defaults to off. ([0095ee1](https://github.com/entro314-labs/biome-to-oxc/commit/0095ee1), [372d0e1](https://github.com/entro314-labs/biome-to-oxc/commit/372d0e1))
- Mappings for three Biome rules whose Oxlint counterparts already existed: `noJsxPropsBind` → `react-perf/jsx-no-new-function-as-prop`, `useControlLabel` → `jsx-a11y/control-has-associated-label`, and `useStaticResponseMethods` → `unicorn/prefer-response-static-json`. The first two report what the Biome rule reports; `useStaticResponseMethods` reports a semantic loss, because the Oxlint rule does not cover the `new Response(null, { status, headers })` form Biome rewrites to `Response.redirect()`. ([08ccf92](https://github.com/entro314-labs/biome-to-oxc/commit/08ccf92))
- `useReactCompiler`'s `compilationMode` is reported as a semantic loss when set to `annotation` or `all`. Oxlint exposes no React Compiler configuration and runs it with fixed options equivalent to Biome's default `infer`, so those modes change which functions are analysed. The rules still migrate; only the option is dropped. ([5305b17](https://github.com/entro314-labs/biome-to-oxc/commit/5305b17))

### Changed

- `useReactCompiler` now maps to all 22 React Compiler rules Oxlint implements, instead of the 12 that ESLint's recommended presets enable. Biome runs the whole compiler and reports every bailout, so the shorter list lost diagnostics the source config produced; `react/void-use-memo` is now emitted too. The mapping is no longer reported as a semantic loss. ([94d35b6](https://github.com/entro314-labs/biome-to-oxc/commit/94d35b6))

## [3.2.0] - 2026-09-03

### Added

- `useArrayFind`, `useIncludes` and `useStringStartsEndsWith` now migrate to a non-type-aware Oxlint rule when the migration is not enabling type-aware linting: `unicorn/prefer-array-find`, `unicorn/prefer-includes` and `unicorn/prefer-string-starts-ends-with`. Their only Oxlint counterpart was previously a tsgolint rule that never runs without `--type-aware`, so the default migration dropped those diagnostics entirely. The fallback replaces the type-aware rule rather than joining it, so turning the type-aware profile on later never reports the same line twice. `unicorn/prefer-string-starts-ends-with` covers only the anchored-regex form of what Biome flags and reports the rest as a semantic loss. Overrides pick the same substitution as the top-level config. ([7e03794](https://github.com/entro314-labs/biome-to-oxc/commit/7e03794))
- Biome's `assist` section is migrated instead of being dropped whole as an unrecognised top-level field. Actions the config names explicitly map onto the Oxfmt options that implement them: `assist.actions.source.organizeImports` → `sortImports` (with `sortBareImports` → `sortImports.sortSideEffects`) and `useSortedPackageJson` → `sortPackageJson`, which also lifts the pin that otherwise keeps Oxfmt from sorting a `package.json` Biome left alone. Every other source action, `assist.includes`, `organizeImports`' `groups` and `identifierOrder`, actions enabled only through a preset, and per-override `assist` are reported as semantic losses. Migrating either action warns that Oxfmt's first run reorders once, because Biome and Oxfmt sort imports and `package.json` keys into different orders; a config that never settles `organizeImports` warns that Biome sorted imports anyway through its recommended assist set while Oxfmt's `sortImports` defaults to off. ([0095ee1](https://github.com/entro314-labs/biome-to-oxc/commit/0095ee1), [372d0e1](https://github.com/entro314-labs/biome-to-oxc/commit/372d0e1))
- Mappings for three Biome rules whose Oxlint counterparts already existed: `noJsxPropsBind` → `react-perf/jsx-no-new-function-as-prop`, `useControlLabel` → `jsx-a11y/control-has-associated-label`, and `useStaticResponseMethods` → `unicorn/prefer-response-static-json`. The first two report what the Biome rule reports. `useStaticResponseMethods` reports a semantic loss: the Oxlint rule covers `new Response(JSON.stringify(...))` but not the `new Response(null, { status, headers })` form Biome rewrites to `Response.redirect()`. ([08ccf92](https://github.com/entro314-labs/biome-to-oxc/commit/08ccf92))
- `useReactCompiler`'s `compilationMode` is reported as a semantic loss when set to `annotation` or `all`. Oxlint exposes no React Compiler configuration and runs the compiler with fixed options equivalent to Biome's default `infer`, so those modes change which functions are analysed and cannot be carried over. The rules still migrate; only the option is dropped. ([5305b17](https://github.com/entro314-labs/biome-to-oxc/commit/5305b17))

### Changed

- `useReactCompiler` now maps to all 22 React Compiler rules Oxlint implements, instead of only the 12 that ESLint's recommended presets enable. Biome runs the whole compiler and reports every bailout, so the shorter list dropped diagnostics the source config did produce; `react/void-use-memo`, which Oxlint enables by default, is now emitted too. The mapping is no longer reported as a semantic loss. ([94d35b6](https://github.com/entro314-labs/biome-to-oxc/commit/94d35b6))

## [3.1.0] - 2026-09-03

### Added

- `useArrayFind`, `useIncludes` and `useStringStartsEndsWith` now fall back to a non-type-aware
  Oxlint rule when the migration is not enabling type-aware linting. All three need no type
  information in Biome, but their only Oxlint counterpart is a tsgolint rule that never runs
  without `--type-aware`, so the default migration was dropping their diagnostics entirely:
  `useArrayFind` → `unicorn/prefer-array-find`, `useIncludes` → `unicorn/prefer-includes`, and
  `useStringStartsEndsWith` → `unicorn/prefer-string-starts-ends-with`. The fallback replaces the
  type-aware rule rather than joining it, so switching the profile on later never reports a line
  twice. The first two were verified to report exactly what the Biome rule reports; the third
  covers only the anchored-regex form of the four Biome flags and reports that as a semantic loss.
  Overrides pick the same substitution as the top-level config.
- Biome's `assist` section is now migrated instead of being dropped whole. `assist.actions.source`
  entries the config turns on explicitly map onto the Oxfmt options that implement them:
  `organizeImports` → `sortImports` (with `options.sortBareImports` → `sortImports.sortSideEffects`)
  and `useSortedPackageJson` → `sortPackageJson`, which lifts the pin that otherwise keeps Oxfmt
  from sorting a `package.json` Biome left alone. Every other action, `assist.includes`,
  `organizeImports`' `groups` and `identifierOrder`, actions enabled through a preset rather than
  named, and per-override `assist` are reported as semantic losses. `assist` no longer produces the
  blanket "top-level field has no Oxc equivalent" loss.
- Migrating `organizeImports` or `useSortedPackageJson` now warns that Oxfmt's first run reorders
  once, because Biome and Oxfmt sort imports and `package.json` keys into different orders — both
  verified by running the two binaries over the same fixture.
- A migration whose Biome config never settles `organizeImports` now warns that Biome sorted
  imports anyway through its recommended assist set, while Oxfmt's `sortImports` defaults to off.
  It is a warning rather than a loss because it applies to nearly every migration, the same way
  the linter's category-preset approximation does.
- Rule mappings for three Biome rules whose Oxlint counterparts already existed:
  `noJsxPropsBind` → `react-perf/jsx-no-new-function-as-prop`, `useControlLabel` →
  `jsx-a11y/control-has-associated-label`, and `useStaticResponseMethods` →
  `unicorn/prefer-response-static-json`. Each pair was verified by running both binaries over the
  same fixture. The first two report exactly what the Biome rule reports — `noJsxPropsBind`'s
  `.bind()` calls, arrow functions and function expressions in JSX props included — so neither is a
  narrowing. `useStaticResponseMethods` is: the Oxlint rule reports
  `new Response(JSON.stringify(...))` but not the `new Response(null, { status, headers: { Location } })`
  form Biome rewrites to `Response.redirect()`, so the mapping reports that as a semantic loss.
- Biome `useReactCompiler`'s `compilationMode` option is now reported as a semantic loss when it is
  set to `annotation` or `all`. Oxlint exposes no React Compiler configuration and runs the
  compiler with fixed options equivalent to Biome's default `infer`, so the migrated rules analyse
  a different set of functions: `annotation` narrowed Biome to functions carrying a `"use memo"`
  directive, and `all` widened it past components and hooks. The rules still migrate; only the
  option is dropped, and now visibly.

### Changed

- Toolchain refreshed to Oxlint 1.81.0, Oxfmt 0.66.0 and Biome 2.5.11, and the inventories under
  `docs/` regenerated from their schemas. Oxlint 1.80/1.81 and Oxfmt 0.65/0.66 shipped no new rules
  or configuration options, so `docs/oxlint-rules.tsv`, `docs/oxfmt-rules.tsv`,
  `docs/tsgolint-rules.tsv` and `docs/oxlint-vs-tsgolint.tsv` are unchanged. Biome 2.5.11 added two
  nursery rules — `noAstroSetHtmlDirective` (Astro templates) and `noUndeclaredCustomProperties`
  (CSS) — neither of which Oxlint can lint, so both stay unmapped.
- `useReactCompiler` now maps to all 22 React Compiler rules Oxlint implements instead of only the
  12 that ESLint's recommended presets enable. Biome runs the whole compiler and reports every
  bailout, so the ten rules that are off by default upstream (`react/no-deriving-state-in-effects`
  in `perf`, `react/invariant`, `react/rule-suppression`, `react/syntax` and `react/todo` in
  `restriction`, and `react/capitalized-calls`, `react/exhaustive-effect-dependencies`,
  `react/hooks` and `react/memo-dependencies` in `suspicious`) cover diagnostics the Biome rule did
  produce; leaving them out lost coverage. `react/void-use-memo`, which Oxlint enables by default
  and the previous mapping missed, is now emitted too. The rule set is no longer reported as a
  semantic loss, because it is no longer a narrowing.

## [3.0.1] - 2026-08-20

### Fixed

- Migrate Biome `noConsole`'s `allow` option to Oxlint `no-console` instead of reporting a semantic
  loss and running the rule with defaults.
- Map Biome `noFlatMapIdentity` to `unicorn/prefer-array-flat` (verified to flag the same
  `flatMap(x => x)` pattern; the Oxlint rule additionally covers other flatten idioms).

## [3.0.0] - 2026-08-20

### Added

- `pnpm docs:sync` regenerates every inventory under `docs/` from the schemas shipped by the
  installed `oxlint`, `oxfmt`, `oxlint-tsgolint`, and `@biomejs/biome` packages. Two of them are
  new: `docs/biome-rules.tsv` and `docs/biome-formatter-options.tsv` record the source side of the
  migration, which was previously untracked. `pnpm docs:check` fails when an inventory is stale and
  runs as part of `pnpm check`.
- A conformance test asserting every Biome rule name the mapper keys off still exists in Biome, so
  a mapping cannot quietly stop matching after Biome renames or drops a rule.
- Rule mappings for the Oxlint rules added in 1.66-1.79 and for Biome rules whose Oxlint
  counterparts already existed: `useSingleVarDeclarator` → `one-var`, `useReactCompiler` → the
  React Compiler rules Oxlint enables for ESLint's recommended preset, `noComponentHookFactories`,
  `noReactPropAssignments`, `noBlankTarget`, `noExcessiveLinesPerFile`,
  `noExcessiveLinesPerFunction`, `noExportsInTest`, `noGlobalDirnameFilename`, `noGlobalIsFinite`,
  `noGlobalIsNan`, `noJsRestrictedProperties`, `noNegationInEqualityCheck`, `noUnsafeTypeAssertion`,
  `noUselessContinue`, `noUselessElse`, `noUselessUndefinedInitialization`,
  `useConsistentObjectDefinitions`, `useExplicitReturnType`, `useExplicitType`, and
  `useImportExtensions`.
- Formatter mappings for the Biome options that now have Oxfmt equivalents:
  `javascript.formatter.operatorLinebreak` → `experimentalOperatorPosition` (new in Oxfmt 0.64),
  `expand` → `objectWrap`, `trailingNewline` → `insertFinalNewline`, and `formatter.bracketSameLine`
  → `bracketSameLine`. Each previously reported as an unmigratable option.
- Reinstated the hidden `--dom` flag removed in 2.0.0. It applies the opinionated script preset
  (`check`, `check:fix`, `format`, `format:check`, `lint`, `lint:fix`, `lint:fix-unsafe`,
  `check:fix-suggestions`, `type-check`). The `type-check` script now runs `tsc --noEmit` instead of
  `tsgo --noEmit`: since TypeScript 7 the native compiler ships as the regular `typescript` package
  under the `tsc` binary, which resolves the missing-`tsgo` flaw that led to the flag's removal.

### Changed

- `noUselessContinue` replaces the `noUnnecessaryContinue` mapping as the current Biome name; the
  old name is still accepted.
- Mappings where the Oxlint rule covers only part of the Biome rule now report the narrowing as a
  semantic loss instead of applying it silently.
- `react/react-compiler` was removed from the Oxlint inventory: Oxlint 1.79 split it into 22
  per-diagnostic rules.

## [2.0.0] - 2026-08-11

### Added

- Semantic-loss diagnostics. Source behaviour the generated configs provably do not reproduce is
  recorded separately from ordinary warnings, exposed as `losses` in the report, and printed with a
  distinct `⊘` marker.
- A project-scoped migration lock (`.biome-to-oxc.lock`) with stale-lock reclamation, so concurrent
  migrations cannot interleave their writes or roll back one another's work.
- Structural validation of the generated configs before anything is deleted, rejecting glob patterns
  that Oxlint and Oxfmt refuse to load.
- Lockfile detection. When dependencies change, the report names the lockfile and the install
  command required before a frozen-lockfile install.
- `--dry-run` now prints the full generated Oxlint and Oxfmt configuration.
- Rule mappings for `noExtendNative`, `noUselessCatchBinding`, and `noTsIgnore` (the last narrowed to
  `ts-ignore` only, matching Biome's semantics).
- A conformance test asserting every mapped Oxlint rule exists in the tracked rule inventory.
- A source-versus-target conformance suite that runs the real Biome, Oxlint, and Oxfmt binaries over
  shared fixtures and compares what the tools actually do — formatter file-scope parity for default
  configs, negated includes, `.biomeignore`, and formatter exclusions; generated-config
  loadability; and overlapping-override resolution.
- `publint` and `arethetypeswrong` (`esm-only` profile) now run on every build via tsdown, so a
  broken `exports` map or type-resolution regression fails the build instead of shipping.

### Changed

- **Breaking:** `--delete` and removal of the `@biomejs/biome` dependency now require a migration
  with zero semantic losses. A lossy conversion keeps the Biome config and dependency in place and
  reports `success: false`, so it can no longer delete the project's only working configuration.
- **Breaking:** `success` means "the migration is a complete replacement for Biome", not merely
  "files were written".
- **Breaking:** `--output-dir` must point at the Biome project root or an ancestor. A directory below
  the project root is rejected when the migration would emit any glob, because both target tools
  resolve patterns inside the config file's directory and reject `..`.
- **Breaking:** removed the undocumented `--dom` flag. It was hidden from help and wrote a
  `tsgo --noEmit` script without providing `tsgo`.
- Report counters measure what their names say: `rulesConverted`/`rulesSkipped` count distinct Biome
  source rules, with the emitted Oxlint rule count exposed separately as `oxlintRulesEmitted`, and
  user-derived formatter overrides separated from synthesized language overrides.
- Type-aware linting is described as stable (tsgolint v7) rather than alpha.

### Fixed

- Rewriting package scripts no longer corrupts package-qualified Biome invocations. The whole
  executable token is matched, so `npx @biomejs/biome check .` becomes `oxlint . && oxfmt --check .`
  instead of the unresolvable `npx @biomejs/oxlint .`. Covers `npx`, `npm exec`, `pnpm exec`,
  `pnpm dlx`, `yarn`, `yarn dlx`, `bunx`, `bun x`, `bun run`, `exec`, and bin-directory paths.
- `package.json` and `turbo.json` keep their original key order. Validation no longer rebuilds the
  object, which had been moving `name`, `version`, and other keys below `scripts`.
- Negated `includes` exceptions (`!pattern`) are translated into `ignorePatterns` for both tools
  instead of being dropped, which had silently widened the linted and formatted file sets.
  `!!` force-ignore patterns are migrated as plain ignores and reported as a loss.
- `.biomeignore` patterns now reach the Oxfmt config as well as the Oxlint config.
- Oxfmt no longer inherits target defaults Biome never had: `sortPackageJson` is pinned off and
  YAML, TOML, and Markdown are excluded, so migrating does not reformat files Biome left alone.
- Valid Biome 2.x configs are no longer rejected: `formatter.lineEnding: "auto"` is accepted (and the
  missing Oxfmt equivalent reported), and explicitly `null` sections are treated as unset, matching
  Biome's nullable schema.
- Biome `vcs` settings are reconciled against the Oxc tools' `.gitignore` defaults instead of being
  parsed and ignored.

- Parse `biome.json`/`biome.jsonc` configs with trailing commas the same way Biome does instead of
  failing with `PropertyNameExpected`/`ValueExpected` JSONC errors.
- Align Oxlint/Oxfmt/tsgolint inventories and dependencies with Oxlint 1.77.0, Oxfmt 0.62.0,
  and oxlint-tsgolint 7.0.2001 (adds `oxc/bad-match-all-arg`, `node/exports-style`, and
  `eslint/id-denylist`; no Biome equivalents exist for these rules).
- Accept current Biome rule presets, group severities, and `on`/`info` rule levels.
- Fail on missing, unresolved, or circular `extends` entries instead of producing incomplete output.
- Resolve package-exported Biome configs from `node_modules`.
- Keep project/package/Turbo discovery anchored to the Biome config when `--output-dir` is used, and
  rebase generated config globs and schema paths.
- Emit schema-valid Oxlint overrides with `excludeFiles`; disabled linter/formatter overrides become
  tool-specific ignore patterns.
- Keep JavaScript, JSON, and CSS formatter settings scoped to Oxfmt language overrides instead of
  leaking language-specific values into the global formatter configuration.
- Keep `@biomejs/biome` installed whenever a package script still invokes Biome, including scripts
  skipped because their shell structure or CLI flags cannot be rewritten safely.
- Merge Turborepo defaults without replacing existing task dependencies or outputs.
- Roll back all migration mutations after required-step failure or cancellation.
- Reject report paths that would overwrite generated configs, package state, backups, or legacy
  files.
- Preserve escaped `.biomeignore` literals and reject invalid current-schema `objectWrap` values.
- Warn when valid Biome severities/options cannot be represented faithfully instead of dropping
  them silently.
- Print a concise success summary for normal non-JSON CLI runs.
- Emit stable root type-aware options and migrate Biome `useReactFunctionComponentDefinition`,
  including its `namedComponents` option.
- Stop mapping Biome `noVoidTypeReturn` to the unrelated `typescript/no-invalid-void-type` rule.

## [0.6.0] - 2026-02-25

### Added - New Migration Controls

- **Type-aware profile selection** via `--type-aware-profile`:
  - `standard` → `oxlint --type-aware`
  - `strict` → `oxlint --type-aware --type-check`
- **Fix strategy levels** for script rewrites via `--fix-strategy`:
  - `safe`, `suggestions`, `dangerous`
- **Import graph recipe** via `--import-graph` with configurable `--import-cycle-max-depth`
- **JS plugin scaffolding** via `--js-plugins` and repeatable `--js-plugin <specifier>`
- New module: `src/js-plugin-scaffolder.ts` for alias-safe JS plugin generation and unsupported-rule extraction

### Added - Oxlint Configuration Coverage

- **Plugin settings scaffolds** generation for detected ecosystems:
  - `react`, `jsx-a11y`, `next`, `vitest`, `jsdoc`
- **Import cycle baseline** generation (`import/no-cycle`) with configurable max depth
- **Monorepo strategy guidance** for nested configs + `extends`
- **Ignore migration guidance** when `.eslintignore` is present (prefers `ignorePatterns`)

### Added - Rule Intelligence Assets

- `docs/oxlint-rules.tsv`: exported Oxlint rule catalog
- `docs/oxfmt-rules.tsv`: Oxfmt options catalog
- `docs/tsgolint-rules.tsv`: implemented `tsgolint` rule mapping table
- `docs/oxlint-vs-tsgolint.tsv`: comparison matrix for typed rule availability

### Changed

- **Plugin emission policy**: migration no longer emits `plugins: []` by default; preserves Oxlint defaults when explicit plugin arrays are unnecessary
- **Script rewrite engine** now supports strategy-aware rewrite output and typed profile command generation
- **Type system expanded** to include:
  - built-in plugin unions
  - `settings` and `jsPlugins` config shapes
  - migration option enums and advanced flags
- **README/CLI surface updated** with new flags, examples, and guidance
- **Formatter naming alignment** in docs and suggestions (`sortImports`, `sortPackageJson`, `sortTailwindcss`)

### Updated Dependencies & Toolchain

- `oxlint` → `^1.50.0`
- `oxfmt` → `^0.35.0`
- `oxlint-tsgolint` → `^0.15.0`
- `@types/node` → `^25.3.0`
- `typescript` → `beta`
- `pnpm` workspace + lockfile/tooling updates

### Current State

- 21 files changed since the previous changelog baseline
- ~2,500+ insertions / ~600+ deletions across migration engine, docs, and CLI
- Project version: `0.6.0`

## [0.3.0] - 2026-01-21

### Added - Exhaustive Experimental Features

- **All Oxfmt experimental options**: objectWrap, insertFinalNewline, embeddedLanguageFormatting
- **HTML/Prose options**: htmlWhitespaceSensitivity, proseWrap
- **Vue.js support**: vueIndentScriptAndStyle with auto-detection
- **Import sorting**: experimentalSortImports with auto-detection from linter rules
- **Package.json sorting**: experimentalSortPackageJson always enabled
- **Tailwind CSS integration**: experimentalTailwindcss with auto-detection
- **Advanced project detection**: Comprehensive feature detection system
- **Forward compatibility**: Unknown option pass-through for future Biome features
- **Feature-specific suggestions**: Context-aware recommendations based on detected frameworks

### Added - New Modules

- `src/advanced-detection.ts`: Detects Vue, React, Tailwind, TypeScript, GraphQL, CSS, HTML, monorepo
- `EXPERIMENTAL_FEATURES.md`: Complete documentation of all experimental features

### Changed

- Enhanced BiomeConfig types with index signatures for unknown options
- Oxfmt config now includes all cutting-edge formatting options
- Migration report includes detected project features
- Suggestions system enhanced with framework-specific guidance

### Improved

- Auto-detection for Vue files enables Vue-specific formatting
- Auto-detection for Tailwind enables class sorting
- Auto-detection for import sorting rules enables experimentalSortImports
- Pass-through of unknown formatter options for future compatibility

## [0.2.0] - 2026-01-21

### Added - Phase 1 (Critical Fixes)

- **Schema normalization**: Handles both `include` and `includes` fields consistently
- **Native TypeScript rules**: Maps to `typescript/*` instead of `@typescript-eslint/*`
- **Explicit printWidth**: Always sets printWidth explicitly to avoid silent formatting changes
- **Oxfmt overrides**: Supports per-file formatter configuration via overrides
- **attributePosition mapping**: Maps to `singleAttributePerLine` in Oxfmt

### Added - Phase 2 (Important Features)

- **Monorepo support**: Handles `"//"` extends syntax for monorepo roots
- **Type-aware flag**: `--type-aware` provides guidance for type-aware linting setup
- **JSON report**: `--report <path>` writes detailed migration report to file
- **Enhanced reporting**: Includes suggestions, detected integrations, and formatter overrides count

### Added - Phase 3 (Integrations)

- **Turborepo integration**: `--turborepo` detects and provides turbo.json update suggestions
- **ESLint bridge**: `--eslint-bridge` suggests eslint-plugin-oxlint integration
- **Prettier detection**: `--prettier` detects Prettier configs and suggests migration
- **Integration detection**: Automatically detects TypeScript, Turborepo, ESLint, and Prettier
- **Comprehensive suggestions**: Context-aware suggestions based on detected integrations

### Changed

- Updated plugin detection to recognize both `typescript/` and `@typescript-eslint/` prefixes
- Enhanced CLI output with integration detection and suggestion counts
- Improved error handling and reporting throughout the codebase

### Fixed

- Schema field normalization prevents silent config ignoring
- Proper monorepo root detection via `.git` or workspace markers
- Correct TypeScript rule mapping for better Oxlint compatibility

## [0.1.0] - 2026-01-20

### Added

- Initial release
- Basic Biome to Oxc migration
- Linter rule mapping
- Formatter option transformation
- Override support
- Package.json script updates
- Dry-run mode
- Verbose logging

[Unreleased]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.8.0...HEAD
[3.8.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.7.2...v3.8.0
[3.7.2]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.7.1...v3.7.2
[3.7.1]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.7.0...v3.7.1
[3.7.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.6.1...v3.7.0
[3.6.1]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.6.0...v3.6.1
[3.6.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.5.0...v3.6.0
[3.5.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.4.0...v3.5.0
[3.4.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.0.1...v3.1.0
[3.0.1]: https://github.com/entro314-labs/biome-to-oxc/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v0.6.0...v2.0.0
[0.6.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v0.3.0...v0.6.0
[0.3.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/entro314-labs/biome-to-oxc/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/entro314-labs/biome-to-oxc/releases/tag/v0.1.0
