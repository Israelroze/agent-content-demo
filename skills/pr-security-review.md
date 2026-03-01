---
name: Security PR Review
description: Review pull requests for common security vulnerabilities and misconfigurations
type: skill
tags: [security, code-review, owasp]
techStack: [typescript, node]
level: advanced
author: Security Team
version: "1.0"
---

# Security PR Review

Review the pull request for security vulnerabilities. Systematically check for:

## Injection

- SQL injection in database queries — ensure parameterized queries are used
- Command injection in shell exec calls — never interpolate user input
- XSS in rendered HTML — sanitize all user-generated content

## Authentication & Authorization

- Verify all endpoints check authentication
- Ensure role-based access control is enforced
- Check that JWT tokens are validated properly
- Look for hardcoded secrets, API keys, or credentials

## Data Exposure

- Ensure sensitive fields (passwords, tokens, SSN) are never logged
- Check that API responses don't leak internal IDs or stack traces
- Verify PII is encrypted at rest and in transit

## Input Validation

- All user input must be validated at API boundaries
- Check for missing or overly permissive input schemas
- Ensure file uploads are restricted by type and size

## Output

Provide findings as a checklist with severity levels (Critical, High, Medium, Low) and specific line references.
