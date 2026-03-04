# Skill: Testing

## When to Use
- Running existing tests to verify changes
- Writing new tests for added or modified code
- Debugging failing tests
- Checking test coverage

## Inputs Required
- Test command (from `PROJECT_CONTEXT.md`)
- Test framework in use (e.g., Jest, pytest, Go test)
- Optionally: specific test file or test name to run

## Recipes

### Run all tests
```bash
# Use the command from PROJECT_CONTEXT.md, e.g.:
npm test
# or
pytest
# or
go test ./...
```

### Run a specific test file
```bash
# Jest
npx jest path/to/test.test.ts

# pytest
pytest path/to/test_file.py

# Go
go test ./path/to/package/
```

### Run a specific test by name
```bash
# Jest
npx jest --testNamePattern="test name"

# pytest
pytest -k "test_name"

# Go
go test -run TestName ./...
```

### Write a test (general pattern)
1. Identify the function/module to test
2. Create a test file following the project's naming convention
3. Write tests covering:
   - Happy path (expected input → expected output)
   - Edge cases (empty input, null, boundary values)
   - Error cases (invalid input → appropriate error)
4. Run the test to confirm it passes

### Debug a failing test
1. Read the test and the error message carefully
2. Read the code under test
3. Check if the test expectation is correct
4. Check if the code behavior has changed
5. Fix whichever is wrong (test or code)

## Common Failure Modes
- **Wrong test command**: Always check `PROJECT_CONTEXT.md` first
- **Environment issues**: Missing env vars, database not running, ports in use
- **Flaky tests**: If a test passes sometimes and fails sometimes, flag it
- **Snapshot mismatches**: May need `--updateSnapshot` but confirm with user first

## Stop Conditions
- If tests fail and you can't diagnose after 2 attempts → ask the user
- If the test framework isn't installed → ask before installing
- If tests require external services (database, API) → ask about setup
