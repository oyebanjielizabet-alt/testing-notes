# Fixtures

A fixture prepares data or a resource and is passed to tests by name.

- `@pytest.fixture` marks a function as a fixture
- A test receives the fixture by using its name as an argument
- `tmp_path` is a built-in fixture for temporary files

Example: a `catalogue` fixture returns `{"widget": 12.5, "gadget": 40.0}` and a test checks `catalogue["widget"] == 12.5`.
