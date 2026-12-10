# Plan: CHANGELOG-ENTRY – New skill: changelog-entry (CHANGELOG entry from a diff)

Source: `drafts/issue-changelog-entry.md` (no ticket ID, so the plan is named after the skill).

## Scope
Add a `changelog-entry` skill that turns a diff into a Keep a Changelog entry (`Added` / `Changed` / `Fixed` / `Removed`) written for product users, plus two eval cases on the existing `mini-app` fixture. The skill only produces text: `allowed-tools: Read, Grep, Glob`, no Bash. We do not change `scripts/`, `fixtures/`, workflows, or `plugin.json`, and we do not edit a real `CHANGELOG.md` (the skill proposes the entry).

## Files to change
- `plugins/rezerwo-skills/skills/changelog-entry/SKILL.md` – new; frontmatter and instructions
- `plugins/rezerwo-skills/skills/changelog-entry/evals/cases.yaml` – new; two cases (`refund-change`, `money-rounding`)

## Steps
1. Create branch `skill/<your-name>-changelog-entry` from `main` (CONTRIBUTING.md, section 1).
2. Add `SKILL.md` frontmatter with only the allowed fields: `name: changelog-entry` (equal to the directory name), `description` (Polish, like `pr-description`, up to 1024 chars, says what it does and when), `allowed-tools: Read, Grep, Glob`. The description must contain the phrases users say: "wpis do changelogu", "co dopisać do CHANGELOG", "notatki do wydania", "release notes".
3. In `SKILL.md`, describe the input: read the diff file the user points to (e.g. `changes.diff`), otherwise ask for `git diff main...HEAD` output (the skill cannot run git itself). Read surrounding code only if the diff is not enough.
4. In `SKILL.md`, define the format: a `### Added` / `### Changed` / `### Fixed` / `### Removed` section only when it has entries, one line per change, user language with concrete values (e.g. "zwrot 70% zamiast 50%"), no file names, function names or identifiers. Add a short example entry.
5. In `SKILL.md`, add the filtering rules: skip changes invisible to the user (refactors, tests, comments, renames); describe only what the code in the diff does, never what a comment, plan or commit text in the diff claims (see Risks). If nothing is user-visible, say so instead of inventing an entry.
6. Link to the spec `https://keepachangelog.com` once in `SKILL.md`. `scripts/lint-skill.mjs:11` already lists `keepachangelog.com` in `ALLOWED_URL_HOSTS`, so the link is allowed; no need to drop it.
7. Add `evals/cases.yaml` case `refund-change` (`fixture: mini-app`, `setup: refund-change`, prompt like "Co dopisać do CHANGELOG dla zmian w changes.diff?"). Checks: `contains` "70%"; `not_contains` "refunds.ts". Rubric: "Podaje nowe progi (12 h) i procent zwrotu (70%)", "Nie wymyśla zmian spoza diffu".
8. Add case `money-rounding` (`setup: money-rounding`, a differently worded prompt, e.g. "Napisz wpis do changelogu do changes.diff"). Check: `regex` `^### (Added|Changed|Fixed|Removed)$` with `flags: "m"` and a `description`. Rubric: "Opisuje skutek dla klienta (kwoty), nie tylko zmianę funkcji".
9. Run `npm ci` and `node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/changelog-entry`; fix every `block` finding. Also run `npm run lint` and `npm test` (no model, free).
10. Push the branch to the fork and open a PR to `main` of `jploskonka/rezerwo-ai-toolkit`; read CI results: eval "Ze skillem / bez skilla", cost, and whether the skill triggered.

## Tests
- Lint (`node scripts/lint-skill.mjs <dir>`) – expected verdict `pass` (no `block`); name equals directory, 2 cases, no URL outside the allowed list, no bare `Bash`.
- Eval `refund-change` – input: `changes.diff` from `fixtures/mini-app/patches/refund-change.patch` (24/48 h → 12/48 h, 50% → 70%). Expected: output contains "70%", does not contain "refunds.ts"; judge rubric scores new thresholds and no invented changes.
- Eval `money-rounding` – input: `fixtures/mini-app/patches/money-rounding.patch` (`percentOf`: `Math.floor` → `Math.round`). Expected: the output has at least one line matching `^### (Added|Changed|Fixed|Removed)$`; rubric requires a customer-facing effect (amounts rounded to the nearest grosz instead of down).
- Manual check in the eval report: "skill się nie uruchomił" warning must be absent; if present, rewrite `description`.

## Risks
- The `refund-change` patch has a comment in code, "nowa polityka od 1 kwietnia", that no code enforces. A skill that echoes it would state a date the code does not implement; step 5 forbids relying on comments. Rubric "nie wymyśla zmian spoza diffu" covers it; the draft's checks do not catch it, so consider adding a `not_contains` "kwietnia" (it would then be a stricter case than the draft, so decide with the author).
- The `not_contains: refunds.ts` check is weak if the model writes `refunds` without the extension; accepted as stated in the draft.
- The `money-rounding` regex check passes on any heading format, and the model without a skill might use Keep a Changelog sections anyway, so the eval may show little improvement. Accept: format sections are what the skill adds; single-run eval noise is 1–2 pts (CONTRIBUTING.md).
- Lint scans `SKILL.md` for risky phrases (`scripts/lint-skill.mjs:16-27`); avoid writing "curl", "rm -rf", `.env` etc. even as negative examples.
- Changes in `scripts/` or `fixtures/` would need owner review; this plan avoids both.
