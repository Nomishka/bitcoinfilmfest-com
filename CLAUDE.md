# CLAUDE.md

@AGENTS.md

## Start of every session

1. Before any change, run `git pull` on the latest `main` from `itstomekk/bitcoinfilmfest-com`, then start a new branch from it. Forks can be behind.
2. Read the knowledge base before editing: `HANDOFF-CURRENT.md`, the latest entries in `BUILD-LOG.md`, `COLLABORATION.md`, and any `docs/context/` file for the edition being changed.

## Making changes

- Never push to `main`. Every change goes on its own branch and through a pull request into `itstomekk/bitcoinfilmfest-com`.
- Name the branch after the change it contains:
  - fixes: `bugfix/<what-is-fixed>`, for example `bugfix/broken-reel-link`
  - new features: `feat/<what-is-added>`, for example `feat/film-search`
- One change per pull request. A second change gets its own branch and pull request.
- Run the gates in `AGENTS.md` first. Changes under `site/` need a dated `CHANGELOG.md` entry.
- This repository is public. Never commit secrets, contacts, contracts or private notes.
- Ask before pushing, opening a pull request or merging.

## End of every session

- Add a dated entry to `BUILD-LOG.md`: what changed, what was checked, what is still open.
- Update `HANDOFF-CURRENT.md` so the next agent can continue: current state, branch or pull request, next step.
- Include both in the same pull request as the work.

## Working with Nomishka

- Keep answers short: only the important points.
- Nomishka is learning the GitHub process. At each step (branch, commit, push, pull request, review, merge), say in one plain sentence what it does and what to click or decide next.
