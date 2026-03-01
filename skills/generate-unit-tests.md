---
name: Generate Unit Tests
description: Automatically generate comprehensive unit tests for a given function or module
type: skill
tags: [testing, automation, jest, unit-tests]
techStack: [typescript, jest]
level: intermediate
author: Platform Team
version: "1.0"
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
