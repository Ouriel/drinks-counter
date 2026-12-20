# Contributing to TipsyTap

TipsyTap is a personal project with one maintainer, [@Ouriel](https://github.com/Ouriel). Bug reports, ideas and pull requests are welcome; reviews happen in spare time.

## Before you start

- **Bugs and ideas:** open an [issue](https://github.com/Ouriel/drinks-counter/issues/new/choose) first, so we agree on the change before you write code.
- **Security problems:** never in a public issue. See [SECURITY.md](SECURITY.md).
- Everyone follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## Set up

Node 24 with its npm 11 (see `.nvmrc`).

```bash
npm ci                        # also installs the pre-commit hook (Prettier on staged files)
cp .env.example .env.local    # fill only what you need
npm run dev                   # http://localhost:3000
```

Lint, build and tests need no database and no secret. To try the database pages, use your own Postgres or a Neon branch, never a production database. The variables are listed in the [README](README.md#environment-variables).

## Make a change

1. Fork the repo and branch from `main`, named `<type>/<area>`, e.g. `fix/summary-share`.
2. Follow the rules in [AGENTS.md](AGENTS.md). They apply to people and coding agents alike.
3. Add or update tests for any change in behaviour. New UI text goes in all 9 `messages/*.json` locales.
4. Run the checks CI runs:

   ```bash
   unset POSTGRES_URL    # the database tests refuse to run against a real database
   npm run lint
   npm run build
   npm test
   ```

5. Open a pull request against `main` with a [Conventional Commits](https://www.conventionalcommits.org/) title, e.g. `fix(summary): keep the share button visible`. The template asks what changed, how you tested it, and whether production data needs a migration.

The `ci` check must be green before a merge. Pull requests are squash-merged, and every merge to `main` goes live.

## License of contributions

The project is under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). By opening a pull request, you agree that your contribution is shared under that license, and that Matthieu Jacquet may also license it under other terms, commercial ones included.
