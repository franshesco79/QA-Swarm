# Contributing to QA-Swarm

Thank you for your interest in contributing to **QA-Swarm**!

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/franshesco79/QA-Swarm.git
   cd QA-Swarm
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Linux / macOS:
   # source .venv/bin/activate

   pip install -e ".[dev]"
   playwright install chromium
   ```
3. Run the test suite:
   ```bash
   python -m pytest tests/ -v
   ```

## Pull Request Guidelines

- Keep changes focused and include unit/integration tests for bug fixes or new features.
- Ensure all existing tests and the headless CLI audit (`python -m core.cli --mock --allow-blocked`) pass before opening a PR.
- Follow existing module boundaries (`core/` for deterministic/orchestration logic, `app/` for Streamlit UI).
