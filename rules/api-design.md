---
name: REST API Design Guidelines
description: Standards for designing consistent and predictable REST APIs
type: instructions
tags: [api, rest, http, design]
techStack: [node, express, typescript]
level: intermediate
author: Backend Team
version: "2.1"
---

# REST API Design Guidelines

## URL Structure

- Use nouns, not verbs: `/users` not `/getUsers`
- Use plural resource names: `/users`, `/orders`, `/products`
- Nest related resources: `/users/:id/orders`
- Keep URLs lowercase with hyphens: `/order-items` not `/orderItems`

## HTTP Methods

| Method | Usage | Idempotent |
|--------|-------|------------|
| GET | Read a resource | Yes |
| POST | Create a resource | No |
| PUT | Replace a resource | Yes |
| PATCH | Partially update | No |
| DELETE | Remove a resource | Yes |

## Response Codes

- `200` — Success
- `201` — Created (after POST)
- `204` — No Content (after DELETE)
- `400` — Bad Request (validation error)
- `401` — Unauthorized
- `403` — Forbidden
- `404` — Not Found
- `409` — Conflict
- `500` — Internal Server Error

## Pagination

Use cursor-based pagination for large collections:

```
GET /users?cursor=eyJpZCI6MTAwfQ&limit=25
```

Response:

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6MTI1fQ",
    "has_more": true
  }
}
```

- Default `limit` to 25, max 100
- Return `has_more` boolean and `next_cursor` for the next page
- Avoid offset-based pagination for large datasets (performance degrades)

## Error Format

Always return errors in a consistent format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      { "field": "email", "message": "must not be empty" }
    ]
  }
}
```
