# Model audit log

## 2026-12-23, Claude Fable 5.2 (planner and verifier), Opus reader

Branch `model-audit-2026-12`. "Verified" means I re-read the cited lines myself. "Reader" means reported by the reader and not independently checked. GitHub returned 404 for this repo, so open work elsewhere is unknown.

### Fixed and verified

None. The findings are documentation choices.

### For review (not changed)

1. Verified. The repo tracks only `.gitignore`, `LICENSE`, `README.md`, `config.yaml` and 16 image assets. Reader says `README.md:193-245,407-409,467-493,541-583` documents `docker-compose.yml`, `requirements.txt`, `scripts/materialize_corpus.sh` and more. None of them is here. Fix: restore the code or mark this folder a stub.
2. Reader. `README.md:28` says the stack publishes no ports. `:225,308` put the API on loopback port 8000.
3. Reader. `config.yaml:111` needs `requirements-qdrant.txt`, which `README.md:545-548` does not list.
4. Reader. `README.md:72-74` holds a leftover screenshot placeholder.

### What this pass likely caught that a single-file read would miss

The README reads as complete on its own. Only the file list shows the code is missing.
