[Skills](../README.md) · [ui-ux-design-intelligence.md](../ui-ux-design-intelligence.md)

# ui-ux-pro-max search tool

Offline UI/UX search data and the scripts that query it. The entry point is the skill [ui-ux-design-intelligence.md](../ui-ux-design-intelligence.md); this folder is the tool it runs.

| Path | Holds |
| --- | --- |
| `scripts/search.py` | Command-line entry: `--domain`, `--stack`, `--design-system`, `--tokens`, `--persist`, `--preview` |
| `scripts/core.py`, `scripts/design_system.py`, `scripts/preview.py`, `scripts/reasoning_contract.py` | Search engine, design-system reasoning, preview page |
| `scripts/validate_data.py` | Data contract validation for the CSV catalogs |
| `scripts/tests/` | Standard-library `unittest` suite and its fixtures |
| `data/` | CSV and JSON catalogs; `data/stacks/` has one file per stack |
| `references/` | [quick-reference.md](references/quick-reference.md) (full rule set) and [pro-rules.md](references/pro-rules.md) (app polish and pre-delivery checklist) |

## Requirements

- Python 3 and its standard library only. If `python` is not found, try `python3`, then `py -3`.
- No network access: searches read only `data/`. The generated `preview.html` links Google Fonts when it is opened in a browser.

## Run

From this folder:

```bash
python scripts/search.py "keyboard focus modal" --domain ux
python scripts/search.py "dashboard" --stack react
python -m unittest discover -s scripts/tests -v
```

From anywhere else, pass the quoted absolute path to `scripts/search.py`, and always pass `--output-dir` with `--persist` or `--preview`.

## Maintenance

This is a vendored data tool. Change data and scripts here in the hub, keep the folder layout (the scripts find `data/` relative to themselves), and run the tests after any change. Projects receive a read-only mirror through `/setup-ai`; never edit the mirror.
