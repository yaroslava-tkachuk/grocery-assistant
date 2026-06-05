---
name: python-unit-tests
description: Use whenever writing or modifying Python tests in this repo. Enforces pytest with parametrize-first style and fixtures centralized in conftest.py.
---

# Python unit tests — house style

All Python tests use **pytest**. Two rules drive the style:

1. **Prefer `@pytest.mark.parametrize` over loops or duplicated test functions.** If two tests
   differ only in inputs/expected outputs, they must collapse into one parametrized test.
2. **Fixtures live in `conftest.py`, not in test modules.** A fixture used by more than one test
   file *must* be in the nearest `conftest.py` up the tree. Fixtures used in a single test file
   should also move to `conftest.py` once a second consumer appears — don't wait for a third.

## Layout

`tests/` mirrors `src/`:

```
src/services/gemini.py
tests/services/test_gemini.py
tests/services/conftest.py        ← fixtures shared across service tests
tests/conftest.py                 ← fixtures shared across the whole suite
```

- Test files: `test_<module>.py`
- Test functions: `test_<behavior>` — describe the behavior, not the function name.
- Test classes (only if grouping related cases): `class TestSomething:` with no `__init__`.

## Parametrize patterns

### Plain values

```python
@pytest.mark.parametrize(
    "raw_reply, expected_done",
    [
        ("That's all thanks", True),
        ("DONE", True),
        ("Can I also add apples?", False),
    ],
)
def test_detect_completion_intent(raw_reply, expected_done):
    assert detect_completion(raw_reply) == expected_done
```

### Named cases via `ids=`

```python
@pytest.mark.parametrize(
    "payload, expected_status",
    [
        ({"from": "a@b.com", "body": "Add 3 bananas"}, 200),
        ({"from": "unknown@b.com", "body": "Add 3 bananas"}, 403),
        ({}, 400),
    ],
    ids=["known-sender", "unknown-sender", "missing-fields"],
)
def test_email_webhook(client, payload, expected_status):
    assert client.post("/email", json=payload).status_code == expected_status
```

## Fixtures (in `conftest.py`)

```python
# tests/services/conftest.py
import pytest

@pytest.fixture
def gemini_client(monkeypatch):
    monkeypatch.setenv("GEMINI_API_KEY", "test-key")
    from src.services.gemini import GeminiClient
    return GeminiClient()

@pytest.fixture
def sample_session():
    return {
        "week": "2025-W24",
        "person_a": {"done": False, "items": [], "conversation": []},
        "person_b": {"done": False, "items": [], "conversation": []},
    }
```

Rules:

- Choose scope deliberately: default `function`, escalate to `module` / `session` only when setup
  is expensive *and* the fixture is read-only.
- Prefer `monkeypatch` over manual save/restore for env vars and attribute patching.
- Name fixtures by what they *are*, not what they *do*: `gemini_client` not `make_gemini`.

## Mocking

- Use `unittest.mock` or `pytest-mock`'s `mocker` fixture.
- **Never mock the system under test.** Mock its collaborators (Google API clients, Gemini API,
  Drive/Docs responses) — never the function you're testing.
- Mock at the import site: `monkeypatch.setattr("src.services.gemini.genai.GenerativeModel", ...)`.

## Assertions

- One behavior per test. Multiple `assert`s should all describe the same behavior.
- Use plain `assert` — pytest rewrites it for nice diffs.
- For exceptions: `with pytest.raises(SpecificError, match="regex"):`. Always pass `match=`.

## Running

```bash
pytest                              # all tests
pytest tests/services               # one subtree
pytest -k "gemini"                  # by keyword
pytest -x --ff                      # stop on first fail, replay failures first
pytest --cov=src --cov-report=term  # with coverage (requires pytest-cov)
```

## Checklist before opening a PR with tests

- [ ] New test file mirrors the path of the code under test.
- [ ] Any two tests that differ only by input/output were collapsed into a `parametrize`.
- [ ] Fixtures used by ≥ 2 tests live in the nearest `conftest.py`.
- [ ] No mock of the function being tested — only its collaborators.
- [ ] `pytest.raises` calls use `match=`.
- [ ] Tests pass locally: `pytest`.
