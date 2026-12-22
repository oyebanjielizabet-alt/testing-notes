# Parametrize

Run the same test with several inputs.

- `@pytest.mark.parametrize("units,expected", [(0, 0.0), (20, 0.05), (50, 0.10)])`
- Each tuple supplies one set of argument values
- The number of names must match each tuple
