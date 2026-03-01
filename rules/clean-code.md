---
name: Clean Code Standards
description: Enforce clean, readable, and maintainable code across all projects
type: instructions
tags: [clean-code, best-practices, readability]
techStack: [typescript, javascript]
level: beginner
author: Platform Team
version: "1.0"
---

# Clean Code Standards

## Naming Conventions

- Use descriptive, intention-revealing names for variables, functions, and classes
- Avoid abbreviations unless they are universally understood (e.g., `id`, `url`)
- Use camelCase for variables and functions, PascalCase for classes and types
- Prefix boolean variables with `is`, `has`, `should`, or `can`

## Functions

- Keep functions short — ideally under 20 lines
- Each function should do one thing and do it well
- Limit function parameters to 3 or fewer; use an options object for more
- Avoid side effects — prefer pure functions where possible

## Code Organization

- Group related code together
- Keep files focused on a single responsibility
- Extract reusable logic into shared utilities only when used in 3+ places
- Delete dead code — don't comment it out
