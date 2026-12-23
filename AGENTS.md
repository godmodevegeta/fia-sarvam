# fia-sarvam

## Spec anchor

- Read `PRODUCT.md` first before any scaffolding, code, product, or architecture decision.
- `PRODUCT.md` wins on product and architecture, and the Expo skills only guide Expo implementation details where they do not conflict with it.
- If a task or a skill conflicts with `PRODUCT.md`, follow `PRODUCT.md` and flag the conflict to the user.
- Do not duplicate spec content into this file; point at `PRODUCT.md` instead so the two cannot drift.
- When product or architecture decisions change, update `PRODUCT.md` in the same change.
- If the relevant section of `PRODUCT.md` is missing or still a TODO, ask the user instead of inventing the detail.

## Current state

- This is a greenfield Expo app repo that has not been scaffolded yet.
- `README.md` is a placeholder only, and all product and architecture detail belongs in `PRODUCT.md`.
- There is no `package.json`, `app.json`, `eas.json`, app lockfile, CI, lint, typecheck, or test config yet.
- Do not run or invent Expo, npm, build, or test commands until scaffolding creates them.

## Expo skills

- The 25 skills from `expo/skills` in `.agents/skills/` are committed project files, pinned in `skills-lock.json`.
- Do not hand-edit `.agents/skills/`; regenerate them with `npx skills add expo/skills` and commit the resulting lockfile changes.
- For Expo or EAS tasks, load `expo-overview` first and follow its skill routing instead of guessing a leaf skill from filenames.
- Skills run with full agent permissions, so review a skill's `SKILL.md` and any scripts before following its commands.

## Caution: `expo-upgrade`

- `expo-upgrade` was installed with `--bypass-audit` after Snyk rated it Critical (E004/W011) while Gen and Socket passed.
- The verified risk is operational rather than malicious code: its `prebuild --clean` regenerates `ios/` and `android/` and discards custom native changes, and it also uses `rm -rf node_modules .expo` and unpinned `npx --yes @expo/agent-cli@latest`.
- Warn the user and get explicit confirmation before running any of those destructive steps.
- Do not send the skill's optional `feedback` report without user agreement.

## When scaffolding the app

- Scaffold from scratch to match the architecture and MVP scope in `PRODUCT.md`, using the `expo-overview` and `expo-project-structure` guidance for a new Expo Router project where they do not conflict with it.
- After scaffolding, update this file with the real entrypoints and the exact dev, build, test, lint, and typecheck commands from `package.json`.
- Delete or correct the Current state claims above once they stop being true, instead of leaving stale greenfield notes.
