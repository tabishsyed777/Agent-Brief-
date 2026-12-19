# Agent Brief

Agent Brief is a small evidence-first research agent. Give it a question and a list of public webpages; it plans keywords, reads the supplied sources, selects relevant sentences, records failed sources, and writes a cited Markdown brief plus a machine-readable run record.

It does not invent uncited findings or silently ignore source failures. It deliberately only uses the URLs you provide.

## Run

```bash
python -m pip install -e .
agent-brief "What changed in the project?" \
  --source https://example.com/announcement \
  --source https://example.com/changelog \
  --out briefing
```

The output directory must not already exist. It contains `brief.md` and `run.json`.

## Test

```bash
python -m pip install -e .
python -m unittest discover -s tests -v
```

## Design

The workflow is explicit: plan → gather → extract → cite → write. Source fetching is bounded to 1.5 MB per HTTP(S) page, supports HTML and plain text, and records any per-source failure in the result. Extraction is keyword based so the output stays inspectable and deterministic; it is a simple agentic workflow rather than a model-backed autonomous system.

## License

MIT

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["Agent-Brief-"]
    root --> n0["src/ (8 files): Core source"]
    root --> n1["tests/ (1 files): Automated tests"]
    root --> n2["pyproject.toml: Python project config"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `Agent-Brief-` |
| **Status** | Active repository |
| **Files (tracked scope)** | 13 |
| **Primary Languages** | Python (4) |
| **Tests** | Included |
| **CI / Workflows** | Not configured |
| **License** | Present (`LICENSE`) |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `src/` | Directory | 8 | Core source code |
| `tests/` | Directory | 1 | Automated test suite |
| `.gitignore` | File | 1 | Git ignore rules |
| `LICENSE` | File | 1 | License terms |
| `pyproject.toml` | File | 1 | Python project configuration and dependencies |
| `README.md` | File | 1 | Project documentation |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Install (editable)** | `pip install -e .` |
| **Run tests** | `pytest` or `python3 -m unittest discover -s tests` |
