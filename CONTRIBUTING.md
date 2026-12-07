# Contributing

Thanks for your interest in improving this project.

1. Fork the repository and create a branch: `git checkout -b feature/short-description`
2. Make your change. If you edit a workflow in n8n, re-export it and **remove real credentials and emails** first.
3. Update the relevant file in `docs/` and add a line to `CHANGELOG.md`.
4. Use clear commit messages, for example `Add buffer option to slot builder` or `Fix typo in setup guide`.
5. Open a pull request describing what changed and how you tested it.

## Guidelines
- Keep the four workflows' `Configuration` nodes consistent (Workflows 1 and 2 must match).
- Never let the agent say something is booked unless Google Calendar confirmed it.
- Keep patient data out of calendar titles, logs and emails wherever possible.
