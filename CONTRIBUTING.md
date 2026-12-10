# Contributing to Docker Playground

Thanks for your interest! This repository is a collection of small, self-contained Docker examples. Contributions that make an example clearer, more correct, or easier to run are very welcome.

## Ground rules

- **Each project stays self-contained.** It lives in its own folder, has its own `README.md` and `Makefile`, and must start with a single command (`make demo` or `make up`).
- **Keep examples minimal.** Show one pattern well instead of many patterns at once.
- **No real secrets.** Demo credentials are fine if they are clearly marked as such. Never commit tokens, private keys, or personal data.
- **Pin versions.** Use explicit image tags (not `latest`) so examples keep working.

## Development setup

1. Fork the repository and clone your fork.
2. Pick a project folder and run `make` to list its targets.
3. Bring the example up and verify it works: `make demo` (or `make up`).
4. Tear it down when you are done: `make down`.

Docker Compose v2 (`docker compose`) is required.

## Making a change

1. Create a branch from `main`, e.g. `feat/<project>-<short-topic>` or `fix/<project>-<short-topic>`.
2. Make your change and verify it end to end. Include the exact commands you ran in the PR description.
3. If the change is user-visible, update the project's `README.md`.
4. Open a pull request against `main` and fill in the PR template.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org):

- `feat:` a new example or capability
- `fix:` a bug fix
- `docs:` documentation only
- `chore:` maintenance (dependencies, tooling)

Example: `fix(traefik-circuit-breaker): correct half-open timeout in README`

## Reporting bugs and requesting examples

- Search [existing issues](https://github.com/messeb/docker-playground/issues) first.
- Use the **Bug report** or **Feature request** template.
- For security problems, do **not** open a public issue. See [SECURITY.md](SECURITY.md).

By participating, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).
