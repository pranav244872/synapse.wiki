# API Documentation

[High Level Architecture](High%20Level%20Architecture%20240d3f155a0d8000a979ebf63eea1039.md)

## Overview

This document describes the API endpoints implemented in the `api` package, detailing request and response formats, expected headers, authorization requirements, and error handling.

The API is versioned under `/api/v1` and built using the Gin framework in Go. It uses JWT tokens for authentication and authorization on protected routes.

---

## Common Header Requirements

### Authorization Header

For **protected endpoints**, clients must include the `Authorization` header with the following format:

```
Authorization: Bearer <JWT_TOKEN>

```

- **Bearer**: Keyword indicating the token type.
- **JWT_TOKEN**: A valid JSON Web Token issued by the `/auth/login` endpoint.

Requests without this header or with an invalid token will receive a `401 Unauthorized` response.

---

## Endpoints

### 1. POST `/api/v1/auth/login`

Authenticate a user and receive a JWT token.

### Request Body (JSON)

| Field | Type | Description | Validation |
| --- | --- | --- | --- |
| email | string | User's registered email | Required, valid email format |
| password | string | User's password | Required, minimum 6 characters |

Example:

```json
{
  "email": "user@example.com",
  "password": "securepassword"
}

```

### Response Body (JSON)

| Field | Type | Description |
| --- | --- | --- |
| token | string | JWT access token |

Example:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR..."
}

```

### Errors

- `400 Bad Request`: Malformed JSON or validation failure.
- `404 Not Found`: Email not found in the system.
- `401 Unauthorized`: Password incorrect.
- `500 Internal Server Error`: Server or DB failure.

---

### 2. POST `/api/v1/invitations`

Create a new invitation (Protected Endpoint)

### Headers

| Header | Value format | Required |
| --- | --- | --- |
| Authorization | `Bearer <JWT_TOKEN>` | Yes |

Only authenticated users with valid tokens can access this endpoint.

### Request Body (JSON)

| Field | Type | Description | Validation |
| --- | --- | --- | --- |
| email | string | Email address to invite | Required, valid email |
| role | enum | Role assigned to invitee | Required, values: `manager`, `engineer` |

Example:

```json
{
  "email": "newuser@example.com",
  "role": "engineer"
}

```

### Response Body (JSON)

Returns the created invitation object (from DB).

Example:

```json
{
  "id": 123,
  "inviter_id": 1,
  "email_to_invite": "newuser@example.com",
  "role_to_invite": "engineer",
  "status": "pending",
  "created_at": "2025-07-30T10:00:00Z",
  "expires_at": "2025-08-30T10:00:00Z"
}

```

### Errors

- `400 Bad Request`: Validation failure.
- `401 Unauthorized`: Missing or invalid JWT.
- `500 Internal Server Error`: Server or DB failure.

---

### 3. POST `/api/v1/invitations/accept`

Accept an invitation and create a new user account.

### Request Body (JSON)

| Field | Type | Description | Validation |
| --- | --- | --- | --- |
| token | string | Invitation token from email | Required |
| name | string | Full name of the new user | Required |
| password | string | Password for the new account | Required, minimum 6 chars |
| resumeText | string | Plain text of user resume | Required |

Example:

```json
{
  "token": "invitation_token_abc123",
  "name": "Jane Doe",
  "password": "securepassword",
  "resumeText": "Experienced in Golang, Docker, AWS..."
}

```

### Response Body (JSON)

| Field | Type | Description |
| --- | --- | --- |
| user | object | Created user details |
| token | string | JWT token for authentication |

Example:

```json
{
  "user": {
    "id": 5,
    "name": "Jane Doe",
    "email": "invitee@example.com",
    "role": "engineer",
    "created_at": "2025-07-30T10:10:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR..."
}

```

### Errors

- `400 Bad Request`: Validation failure or expired/invalid invitation.
- `404 Not Found`: Invitation token not found.
- `500 Internal Server Error`: Server or DB failure.

---

## Middleware: JWT Authentication

- The `authMiddleware` validates the JWT token in the `Authorization` header.
- On success, JWT claims (e.g., `user_id`, `role`) are stored in the request context for handlers to access.
- On failure, returns `401 Unauthorized`.

### Authorization Header Format

```
Authorization: Bearer <JWT_TOKEN>

```

---

## Error Response Format

All error responses follow this JSON format:

```json
{
  "error": "error message describing the failure"
}

```

---