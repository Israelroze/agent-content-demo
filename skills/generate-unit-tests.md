---
name: Generate Unit Tests
description: Automatically generate comprehensive unit tests for a given function or module
type: skill
tags: [testing, automation, jest, unit-tests]
techStack: [typescript, jest]
level: intermediate
author: Platform Team
version: "1.1"
---

# Generate Unit Tests

Given a function or module, generate comprehensive unit tests that cover:

## Steps

1. Read the function signature and understand its purpose
2. Identify all input parameters and their types
3. Determine the expected output for each scenario
4. Generate tests for the following categories:

## Test Categories

### Happy Path
- Test with typical valid inputs
- Test with minimum valid inputs
- Test with maximum valid inputs

### Edge Cases
- Empty strings, empty arrays, empty objects
- Zero, negative numbers, very large numbers
- null and undefined (where applicable)
- Boundary values (min - 1, min, max, max + 1)

### Error Cases
- Invalid types passed as arguments
- Missing required parameters
- Invalid combinations of valid parameters

### Async & Side Effects
- Test async functions with resolved and rejected promises
- Mock external dependencies (APIs, databases, file system)
- Verify side effects (function calls, state mutations)

## Output Format

Generate tests using Jest with TypeScript:

```typescript
import { functionName } from '../module';

describe('functionName', () => {
  // Happy path tests
  // Edge case tests
  // Error case tests
});
```

Include clear test descriptions and inline comments explaining the test purpose.

## Best Practices

- Use `describe` blocks to group related tests
- Use `beforeEach` / `afterEach` for shared setup and teardown
- Keep each test focused on a single assertion
- Name tests descriptively: `it('should return empty array when input is empty')`
- Prefer `toEqual` for objects/arrays, `toBe` for primitives
