# TypeScript

Covers TypeScript and Node.js JavaScript. Three repositories declare
`typescript` and hold no `.ts` file; the rules below apply to their `.js` and
`.mjs` and `.cjs` files all the same.

## Tools

| Job | Tool | Scope |
| --- | --- | --- |
| Format | `prettier` | changed files only |
| Lint | `eslint`, or `biome` on TypeScript 7 | the gate |
| Static analysis | `tsc --noEmit` | the gate, where a `tsconfig.json` exists |
| Coach | Habit Hooks `typescript` plugin | the edit loop |

## The gate

Run `eslint` and `tsc --noEmit` through the repository's existing validation
script. Do not add a task runner.

A repository on TypeScript 7 lints with Biome instead, because
`typescript-eslint` needs the compiler API TypeScript 7 does not expose. Map the
ESLint rule set with `biome migrate eslint`, keep Biome's formatter and import
sorting off so the switch reformats nothing, and record in the pull request
which rules were mapped and which dropped. The habit-hooks `eslint` sensor cannot
run there either; the catalogue disables it per repository with
`disabled_habit_sensors`.

```bash
npm ci
bash scripts/validate
```

Baseline pre-existing findings with an ESLint bulk suppressions file. Generate
it once, commit it, and every later run reports only what the change introduced.

Do not reformat the repository to satisfy a newly introduced rule.

## Coaching

The `typescript` plugin runs `eslint`, `knip`, and a comment sensor. It needs
`node`, `eslint`, `knip`, `ts-morph`, and `jq`. `eslint`, `knip`, and `ts-morph`
resolve from the project's `node_modules`.

Its guides cover `explicit-any`, `loose-equality`, `non-const-binding`,
`non-null-assertion`, `redundant-type-annotation`, `test-only-dead-code`,
`unused-class-member`, and `var-declaration`.

The plugin scans `**/*.ts` and `**/*.tsx` by default. The generated
`.habit-hooks/config.toml` widens `files` to `**/*.js`, `**/*.mjs`, and
`**/*.cjs` for a repository whose TypeScript is JavaScript.

## Version constraints

Check the peer-dependency range before bumping TypeScript. `typescript-eslint`
declares a supported range, and a repository with no ESLint configuration can
run a version that a repository with one cannot. Moving to TypeScript 7 means
moving lint to Biome, as above; anything else that reads the compiler API
(ts-node, a test that parses source) loads it from `@typescript/typescript6`.

Record such a constraint in the repository's own `AGENTS.md`. It is local
operating truth, not universe policy.
