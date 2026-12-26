# Contributing to LexKurion

Thanks for contributing to **LexKurion** open-source developer tools! Every repository in this organization is MIT-licensed and built to stay fast, small, and dependable in production.

## Guiding Principles

- **Zero runtime dependencies** — Use built-in Node.js APIs (`node:sqlite`, `node:crypto`, `node:fs`, `node:test`) instead of adding third-party packages.
- **Erasable TypeScript** — Code must run cleanly on Node.js `>=22.18.0` and pass `tsc --noEmit`.
- **Local-first & privacy-safe** — Never commit real credentials, tokens, personal paths, or private data in code, tests, or fixtures.
- **Focused changes** — Keep pull requests small, well-scoped, and backed by tests.

## Local Workflow

```bash
npm ci
npm run typecheck
npm run build
npm test
```

## Opening a Pull Request

1. Fork the target repository and create a short-lived feature branch.
2. Add or update unit tests covering your change.
3. Ensure `npm run typecheck`, `npm run build`, and `npm test` all pass.
4. Fill out the pull request checklist explaining what changed and why.

## Reporting Bugs & Ideas

Use the structured issue forms in the repository's **Issues** tab. For security vulnerabilities, see [`SECURITY.md`](./SECURITY.md).

## Licensing

By contributing, you agree that your contributions are licensed under the repository's **MIT License**.
