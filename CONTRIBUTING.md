# Contributing

Thanks for contributing to `zte-G5TS`.

## Before opening a pull request

- Keep changes focused and aligned with the existing integration structure.
- Update tests/docs when behavior changes.
- Run the checks used by CI before opening a PR:

```bash
python -m ruff check custom_components
python -m pytest -q
```

## Pull requests

- Describe the problem, the change, and verification evidence.
- Do not include secrets, private device identifiers, or account data.
- For release-related changes, keep `custom_components/zte_5g_router/manifest.json`, changelog, and release notes aligned.
