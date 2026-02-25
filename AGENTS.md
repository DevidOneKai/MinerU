# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

MinerU is a Python-based PDF-to-Markdown/JSON conversion toolkit. See `README.md` for full docs. Key entry points: `mineru` (CLI), `mineru-api` (FastAPI), `mineru-gradio` (web UI).

### Development environment

- **Python**: 3.10-3.13 (venv at `.venv`)
- **Package manager**: `uv` (installed via pip). Activate with `source .venv/bin/activate`.
- **Install from source**: `uv pip install -e ".[test]"` (includes core + test deps)
- **Models**: Pipeline models must be downloaded before CLI/API parsing works: `mineru-models-download -s huggingface -m pipeline`. Models are cached in `~/.cache/huggingface/`. Config written to `~/mineru.json`.

### Running services

| Service | Command | Port |
|---------|---------|------|
| CLI (CPU) | `mineru -p <input> -o <output> -b pipeline -d cpu` | N/A |
| FastAPI | `mineru-api --host 0.0.0.0 --port 8000` | 8000 |
| Gradio UI | `mineru-gradio --server-name 0.0.0.0 --server-port 7860` | 7860 |

### Testing

- Tests: `coverage run` (runs `tests/unittest/test_e2e.py` via pytest)
- Alternative: `pytest tests/unittest/test_e2e.py -s`
- Clean coverage first: `python tests/clean_coverage.py`
- Check coverage: `python tests/get_coverage.py`
- CI workflow ref: `.github/workflows/cli.yml`

### Caveats

- This Cloud VM has **no GPU**. Use `-b pipeline -d cpu` for CLI parsing or select "pipeline" backend in Gradio/API.
- The `hybrid-auto-engine` and `vlm-auto-engine` backends require a GPU with sufficient VRAM and will not work in this environment.
- No linter (ruff/flake8/pylint) is configured in this project. The CI only runs install checks and e2e tests.
- The `[all]` extra on Linux pulls in `vllm` (very large). Use `[test]` or `[core]` for development installs.
- First model init takes ~5-6 seconds on CPU as models are loaded. Subsequent parses in the same process are faster.
- The e2e test parses `tests/unittest/pdfs/test.pdf` using the pipeline backend and validates extraction of images, equations, tables, and text.
