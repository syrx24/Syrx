## Summary

<!-- Briefly describe what this PR changes and why. -->

Related issue: <!-- e.g. Fixes #12 -->

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Documentation / examples
- [ ] Refactor / chore
- [ ] Tests

## Testing

<!-- Describe how you tested these changes. -->

- [ ] `ruff check packages tests scripts`
- [ ] `pytest -c pyproject.toml tests/unit tests/integration -m "not real_model and not slow"`
- [ ] Added or updated tests for the change (if applicable)

## Checklist

- [ ] My changes are focused and follow the existing code style.
- [ ] I have not committed any secrets, `.env` files, or model weights (`*.gguf`, `*.onnx`).
- [ ] `import syrx` remains free of global side effects.
