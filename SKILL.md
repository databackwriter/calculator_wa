# SKILL.md

Project instructions for Claude Code. Global baseline rules are in `BASELINE.md`.

---

## What This Project Does

`calculator_wa` is a minimal Streamlit web app that lets a user enter two numbers and an arithmetic operator in a browser and see the result. It exists as a clean, well-structured demo of the baseline project conventions applied to a simple domain.

---

## Core Domain Concepts

There are no complex domain concepts. The entire domain is:

- **Operand** — a numeric value entered by the user (stored as `float`).
- **Operator** — one of `+`, `-`, `*`, `/`.
- **Result** — the computed `float`, or an error message if the operation is invalid.

The only domain rules are:
- Division by zero must be caught and reported to the user, not raised as an unhandled exception.
- Invalid input (non-numeric text, missing values) must be caught at the UI boundary before any calculation is attempted.

---

## Architecture

This app has no database, no external APIs, and no CLI. The layer model is intentionally shallow:

```
UI (Streamlit)  →  transforms/calculator.py  →  result displayed in UI
```

| Layer | Module | Responsibility |
|-------|--------|---------------|
| UI | `src/calculator_wa/app.py` | Render inputs, call calculate, display result |
| Transform | `src/calculator_wa/transforms/calculator.py` | Pure arithmetic functions, no I/O |
| Exceptions | `src/calculator_wa/exceptions.py` | Named exception types for domain errors |

There is no `services/`, `repositories/`, or `db.py` — do not create them for this project. If a layer does not exist in this domain, do not invent it.

---

## Data Flow

```
User fills in: left operand, operator, right operand
        ↓
app.py validates inputs (raises CalculatorInputError on bad input)
        ↓
app.py calls transforms/calculator.py::calculate(left, op, right)
        ↓
calculate() returns float  —or—  raises CalculatorDivisionError
        ↓
app.py displays result or error message in the Streamlit UI
```

All validation happens in `app.py` before `calculate()` is called. `calculate()` trusts its inputs are valid operands; it only raises `CalculatorDivisionError` for divide-by-zero.

---

## Non-Obvious Design Decisions

**Float precision is intentional.** This is a demo, not a financial tool. `decimal.Decimal` would be over-engineering. If the spec changes to require exact decimal arithmetic, that is a breaking change — revisit at that point.

**Named exceptions over bare `ValueError`.** `CalculatorInputError` and `CalculatorDivisionError` are defined in `exceptions.py` so `app.py` can catch them specifically and display appropriate messages. Catching `Exception` broadly in UI code is a smell.

**`calculate()` is a pure function.** It takes three arguments and returns a float. No global state, no I/O, no side effects. This makes it trivially testable without any Streamlit context.

**No operator eval().** Never use `eval()` to parse or execute user-supplied expressions — even for a simple demo. Parse the operator explicitly with a lookup dict or `if/elif` chain.

---

## Common Pitfalls

- **Do not call `st.*` functions from inside `calculate()` or any transform.** Streamlit functions belong only in `app.py`. Mixing UI calls into pure functions breaks testability.
- **Do not catch `Exception` broadly in `app.py`.** Catch `CalculatorInputError` and `CalculatorDivisionError` specifically so unexpected errors still surface.
- **Streamlit reruns the entire script on every interaction.** Do not store state in module-level variables — use `st.session_state` if state persistence is ever needed.

---

## Planned Growth Areas

These are likely additions. Structure decisions now should not block them later:

| Area | Notes |
|------|-------|
| Calculation history | Will need `st.session_state` to accumulate results across reruns |
| Keyboard-style button UI | Replaces text inputs with a button grid; `calculate()` stays unchanged |
| More operators (`%`, `**`, `//`) | Add to the operator lookup in `calculator.py` and extend tests |
| Packaging as a reusable module | Already handled by the `src/` layout — `calculate()` is importable without Streamlit |
| Tests | `tests/test_transforms_calculator.py` covers the pure function; UI testing via `streamlit.testing` if warranted |

---

## Environment and Commands

```bash
# Create environment
micromamba create -f environment.yml
micromamba activate calculator_wa

# Install package in editable mode (included in environment.yml via pip)
pip install -e .[dev]

# Run the app
streamlit run src/calculator_wa/app.py

# Quality gate (must pass before any task is considered complete)
make all    # runs: pytest + ruff + mypy
```

---

## Quality Gate

Before considering any task complete:

```bash
make all    # test + lint + typecheck
```

- New behaviour → new test. Do not finish a task until tests cover the change.
- Fix every warning and error. Do not suppress linting rules without a comment explaining why.

### Common ruff violations to avoid on first attempt

**E741 — ambiguous variable names.** Never use `l`, `O`, or `I` as variable names. Use descriptive names.

**F401 — unused imports.** Remove any imports that are no longer referenced.

**I001 — unsorted imports.** Order: `__future__` → stdlib → third-party → local. Alphabetical within each group.

### Common mypy violations to avoid on first attempt

- All function parameters and return types must be annotated.
- Use `X | None` (not `Optional[X]`) for nullable types — requires `from __future__ import annotations`.
- Do not widen return types to silence errors — fix the type instead.
