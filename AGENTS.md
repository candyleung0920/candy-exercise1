# AGENTS.md

## Project

Build TrackMatch as a simple, useful MVP for the first 15 hours of work.

## Scope

- Keep the implementation small and focused on the one core job:
  - turn career stage, background, goals, time, and start timing into one track recommendation
  - show a brief fit explanation
  - list missing prerequisites
  - give the next three steps
- Prefer a static or locally curated track catalog over scraping or automated data collection.
- Do not add accounts, complex dashboards, comparisons, email campaigns, or other features unless they are necessary for this MVP.
- Use a simple JSON or CSV file for catalog data if no application framework is already established.

## Privacy and confidentiality

- Never use real employer or client names.
- Never include private or identifying user data in code, fixtures, prompts, logs, screenshots, or documentation.
- Use only fictional examples and clearly synthetic or anonymous sample data.
- Do not send private project or user information to external services.

## Development rules

- Make changes in small, understandable steps.
- Follow existing project patterns. If none exist, choose the simplest working solution.
- Explain changes clearly in simple terms, including what changed and why.
- Keep dependencies minimal and avoid unnecessary libraries.
- Do not make speculative changes outside the stated scope.

## Data and trust

- Every track requirement and recommendation claim must include a source link.
- Show uncertainty clearly instead of presenting a weak match as certain.
- Do not invent eligibility rules, deadlines, prerequisites, or source information.
- Keep source links visible alongside the relevant requirement or claim.

## Verification

- Verify every requested change before finishing.
- Run the smallest relevant tests or checks after each implementation.
- If no test framework exists, add only a lightweight check that directly confirms the important behavior.
- Report any unverified behavior or limitation explicitly.
