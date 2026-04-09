# /test-gen

Generate comprehensive unit tests for the specified file or module.

## Arguments

- `$ARGUMENTS` — file path, module name, or function name to test

## Instructions

1. Read the target source file completely
2. Detect the appropriate test framework (pytest/jest/go test/JUnit)
3. Generate test cases covering:
   - Happy path (normal inputs)
   - Edge cases (empty, zero, boundary, null)
   - Error cases (invalid input, external failures)
   - Parameterized tests for multiple input combinations
4. Mock all external dependencies
5. Create the test file in the appropriate location:
   - Python: `tests/test_<module>.py`
   - JS/TS: `__tests__/<module>.test.ts`
   - Go: `<module>_test.go` (same directory)
6. Output run command and coverage estimate
