# Hugging Face Planner

Experiments with smolagents framework — building AI agents that use code execution to solve tasks.

## Prerequisites

- [uv](https://docs.astral.sh/uv/) installed
- A Hugging Face account with a [read access token](https://huggingface.co/settings/tokens)

## Setup

Clone the repo and let `uv` set up everything:

```bash
git clone https://github.com/asadmkhan/hugging-face-planner.git
cd hugging-face-planner
uv sync
```

`uv sync` reads `pyproject.toml` and `uv.lock` to install the exact dependency versions, into a local `.venv` it creates automatically.

Authenticate with Hugging Face:

```bash
uv run huggingface-cli login
```

Paste your token when prompted.

## Run

```bash
uv run python smolagents/main.py
```

`uv run` automatically uses the project's virtual environment without you having to activate it manually.

## Adding Dependencies

```bash
uv add smolagents
uv add ddgs
```

This updates `pyproject.toml` and `uv.lock` together. Commit both files.

## Project Structure
