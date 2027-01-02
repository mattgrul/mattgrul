This repository holds the profile README of `mattgrul`. GitHub shows `README.md` on the profile page, so keep the README to the card alone. Put notes for people who change the repository here.

## The card

The README shows `card-dark.svg` or `card-light.svg` from the branch `output`, chosen by the visitor's theme.

- `card/card.py` draws both cards. It needs only the standard library.
- `card/portrait.json` holds the ASCII portrait. `card/portrait.py` makes it from the profile picture, at 460 x 460 pixels.
- `.github/workflows/card.yml` draws the cards each night and on each merge to `main`, so the uptime and the stats stay current. It pushes them to `output`, because the ruleset refuses a push to `main` and does not cover `output`. Each run replaces `output` with one commit, so its history does not grow.

The contribution calendar includes private contributions. The card shows them as counts only. Never add a repository name to it: the card is public.

To change the text on the card, edit `info()` in `card/card.py` and open a pull request. The merge draws the card again.

To change the portrait, run `card/portrait.py` on the new picture:

```bash
uv run --with pillow card/portrait.py AVATAR card/portrait.json
```

Render the card and check the hair and the blink before you open the pull request, because the crop, the masks and the eye cells are tuned to the current photo.

Run the tests from `card/`:

```bash
python3 -m unittest -v
```

<!-- BEGIN shared text. Change it in mattgrul/repo-template. Write this repository's own text outside these lines. -->

## Synced files

A sync copies these files from `mattgrul/repo-template` into every other repository.

### Whole files

The sync replaces the whole file. Change it in `mattgrul/repo-template` only:

- `.github/workflows/gitleaks-scan.yml` and `.github/workflows/release.yml`, except in `mattgrul/.github`, which keeps its own two.
- `docs/agents/domain.md`, `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`.

### Shared text only

The sync replaces only the text from the `BEGIN shared text` line to the `END shared text` line. Change that text in `mattgrul/repo-template` only, and write the repository's own text outside those lines:

- `.github/dependabot.yml`
- `AGENTS.md`

## Agent skills

### Issue tracker

Issues and specs are tracked as GitHub issues, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

<!-- END shared text -->
