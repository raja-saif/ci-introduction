# CI Introduction Lab - Copilot Instructions

## Project Overview

This is a **GitHub Classroom assignment** for learning Continuous Integration (CI) with GitHub Actions. Students build a simple Python calculator and set up automated testing.

## Expected Project Structure

When complete, the repository should have:

```
├── .github/workflows/ci.yml    # GitHub Actions CI pipeline
├── src/calculator.py           # Calculator functions (add, subtract, multiply, divide)
├── tests/test_calculator.py    # Unit tests using unittest
├── requirements.txt            # Python dependencies
└── README.md                   # Lab instructions
```

## Key Patterns

### Calculator Functions (`src/calculator.py`)
- Pure functions: `add(x, y)`, `subtract(x, y)`, `multiply(x, y)`, `divide(x, y)`
- Division must raise `ValueError` for divide-by-zero
- Keep functions simple and focused on demonstrating CI concepts

### Test Structure (`tests/test_calculator.py`)
- Uses Python's built-in `unittest` framework (not pytest)
- Import pattern: `from src.calculator import add, subtract, multiply, divide`
- Test class inherits from `unittest.TestCase`
- Use `self.assertEqual()` for value checks, `self.assertRaises()` for exceptions

### CI Pipeline (`.github/workflows/ci.yml`)
- Triggers on push/PR to `main` branch
- Uses `ubuntu-latest` runner
- Python 3.9
- Test discovery: `python -m unittest discover tests`

## Common Tasks

### Running Tests Locally
```bash
python -m unittest discover tests
```

### Adding New Calculator Functions
1. Add function to `src/calculator.py`
2. Add corresponding `test_<function_name>` method in `tests/test_calculator.py`
3. CI will automatically run new tests on push

### Exercise Extensions (per README)
- **Exercise 1**: Add `power(x, y)` function with tests
- **Exercise 3**: Add `flake8` linting step to CI pipeline
- **Exercise 5**: Add CI status badge to README

## Important Notes

- This is an educational project - keep code simple and readable
- No external dependencies required (standard library only)
- Focus changes on demonstrating CI concepts, not complex features
