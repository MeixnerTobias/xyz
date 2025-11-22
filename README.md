# xyz

> Opinionated starter repository you can adapt for new prototypes or demos.

## Overview

`xyz` is currently a skeleton project. Use it as a safe space to sketch ideas, spike new tooling, or document experiments before real code lands. This README outlines conventions so collaborators understand what lives here and how to get involved.

## Features

- Minimal scaffolding so you can plug in any language or framework
- Lint/test hooks ready to extend (see `scripts/` once you add them)
- Documentation-first workflow: update this file as the code evolves

## Getting Started

1. **Clone the repo**
   ```bash
   git clone <your-fork-url> xyz && cd xyz
   ```
2. **Choose a runtime**
   - Python? Create a venv (`python -m venv .venv && source .venv/bin/activate`).
   - Node? Install with `npm install` once `package.json` exists.
   - Other stack? Document the bootstrap commands here.
3. **Track decisions**
   - Record major changes in `docs/decisions/0001.md` (create the folder if missing).

## Development Flow

- Create a branch per feature/bug (`feature/short-description`).
- Keep commits small and focused; reference issues when applicable.
- Run the relevant checks before pushing (tests, linters, type checks).

## Testing

Add specific commands in this section as soon as tests exist. Until then, note any manual verification steps you perform so teammates can reproduce them.

## Deployment

Document the target environment (e.g., Docker, a serverless platform, static hosting) once defined. Include any secrets or configuration requirements, as well as rollback procedures.

## Contributing

1. Fork → branch → PR.
2. Ensure PRs describe **what** changed and **why**.
3. Request at least one review; respond to feedback promptly.

## License

Choose a license before sharing publicly (MIT, Apache-2.0, etc.). Add the license text to `LICENSE` and summarize the key points here.