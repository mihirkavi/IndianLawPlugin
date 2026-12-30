# Agent guide: Indian Law Plugin

Agent plugin for researching, briefing and drafting Indian law from official sources. See [`README.md`](README.md).

## Commands

- Tests: `python -m unittest discover -s tests -v`
- Build release ZIPs: `python scripts/build_release.py`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Never commit client or matter files.
- Quotes and citations must come from official originals; don't add authorities from memory.

## Folders

- `docs/`: Design, evaluation and demo reports.
- `eval/`: Evaluations of the plugin.
- `plugins/`: The plugin that is shipped to users.
- `scripts/`: Release build and package validation.
- `tests/`: Unit tests for retrieval, casework, drafting and packaging.

Each has its own `AGENTS.md`, as do their subfolders.

No `AGENTS.md` goes inside these folders:

- `plugins/indian-law/`: every file inside is packed into the release ZIPs.
