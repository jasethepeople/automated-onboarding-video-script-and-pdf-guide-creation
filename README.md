# automated-onboarding-video-script-and-pdf-guide-creation

Automated browser checks for the representative Asana onboarding journey, plus runbooks and guides for onboarding video scripts and PDF guide creation, packaged as a skill (`saas-onboarding-operations.skill`).

## What it is

- `asana-onboarding*.spec.ts` — Playwright specs covering the Asana onboarding journey
- `playwright.config.ts` — Playwright configuration
- `scripts/` — verification helpers (`verify-feature-completeness.mjs`, `run-all-features.sh`)
- Markdown runbooks and guides (Playwright sharding, session health, artifact pruning, and more)
- `SKILL.md` — automation-and-scheduling skill: choose the right implementation approach before building automation, scheduled tasks, bots, or API/webhook integrations
- `saas-onboarding-operations.skill` — the packaged skill

## Run the checks

```sh
npm install
npm run test:onboarding
```

## Other commands

- `npm run test:onboarding:headed` — run with a visible browser
- `npm run test:onboarding:debug` — debug mode
- `npm run test:onboarding:validate` — typecheck and list the tests
- `npm run verify:features` — verify feature completeness (writes `feature-completeness-report.json`)
- `npm run verify:all` — run all feature checks
- `npm run report:onboarding` — open the Playwright HTML report
