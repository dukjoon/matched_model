# Contributing to matched_model

Thanks for helping improve model comparison and task-level routing.

## Before opening a pull request

- Search existing issues first. For a new issue, describe the observed behavior, expected behavior, and a minimal way to reproduce it.
- For benchmark-source or scoring changes, explain the data source, retrieval date, model-name mapping, and scoring rationale. Keep recommendations reproducible from the checked-in snapshot.
- Keep credentials and private data out of commits. Live API keys belong in local environment variables or repository secrets, never in source, fixtures, or logs.

## Pull requests

1. Fork the repository and create a focused branch.
2. Explain the problem, the approach, and any trade-offs in the pull request.
3. Add or update deterministic tests for behavior changes.
4. Run the test suite:

   ```bash
   python -m pip install -e ".[scraping,dev]"
   python -m pytest
   ```

5. Update user-facing documentation when CLI behavior or installation changes.

Please treat benchmark-based recommendations as decision support, not guarantees of model performance.
