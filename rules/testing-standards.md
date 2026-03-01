---
name: Testing Standards
description: Guidelines for writing reliable and maintainable tests
type: instructions
tags: [testing, jest, unit-tests, integration-tests]
techStack: [typescript, jest]
level: intermediate
author: Quality Team
version: "1.2"
---

# Testing Standards

## General Principles

- Test behavior, not implementation details
- Each test should be independent and not rely on other tests
- Use descriptive test names that explain the expected behavior
- Follow the Arrange-Act-Assert pattern

## Naming Convention

```typescript
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a user with valid input', () => { ... });
    it('should throw ValidationError when email is missing', () => { ... });
    it('should hash the password before saving', () => { ... });
  });
});
```

## What to Test

- Happy path — the expected successful scenario
- Edge cases — empty inputs, boundary values, null/undefined
- Error cases — invalid input, network failures, permission denied
- Integration points — API calls, database queries, external services

## What NOT to Test

- Third-party library internals
- Private methods directly (test through public API)
- Trivial getters/setters with no logic
- Framework boilerplate code
