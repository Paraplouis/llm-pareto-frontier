# LLM Pareto frontier

`README.md` holds the structure, the data rules and the commands. This file holds what it does not show.

- Python tests: `uv run --with pytest python3 -m pytest -q`.
- `node tests/test_browser.mjs` needs the local server running and writes `tests/screenshot_test.png`; look at it after a layout change.
- Model names are matched to prices only in `utils/generate_synthesized_data.py`. After a change there, add cases to `tests/test_generate_synthesized_data.py` and compare `data/price_matching_debug.json` before and after `./refresh.sh`.
- `data/synthesized_data.js` and `data/price_data.json` are committed: the site and the pipeline read them.
- Prices, rankings and model names come from external sources: keep them escaped in tooltips and rendered text.
- Commit subjects: `fix: `, `test: `, `refactor: ` or `chore: `, imperative, without a ticket prefix.
