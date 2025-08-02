## Overview

The **Synapse v1 API** is a RESTful service for handling user authentication, team and project management, task creation, and skill extraction. It is implemented using the **Gin** framework in **Go** and adheres to REST principles.

---

## Common Elements

### Base URL

All endpoints are prefixed with:

```
/api/v1

```

---

### Authentication

Protected endpoints require a JSON Web Token (JWT) in the `Authorization` header:

```
Authorization: Bearer <JWT_TOKEN>

```

### JWT Payload Claims

| Claim | Type | Description |
| --- | --- | --- |
| `user_id` | number | ID of the authenticated user |
| `role` | string | Role assigned to the user (`manager`, etc.) |
| `team_id` | number | ID of the team the user belongs to |
| `exp` | number | Expiration timestamp of the token |

Unauthorized access attempts will receive a `401 Unauthorized` response.

---

### Error Response Format

All error responses follow a consistent format:

```json
{
  "error": "a message describing the failure"
}

```

---

## Endpoints

### 🔐 Authentication

### `POST /api/v1/auth/login`

Authenticates a user and returns a JWT token.

- **Authorization:** Public

**Request Body**

```json
{
  "email": "manager@synapse.com",
  "password": "securepassword123"
}

```

**Success Response**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid/missing fields |
| 401 | Unauthorized | Incorrect credentials |
| 404 | Not Found | Email not associated with any user |
| 500 | Internal Server Error | Database or server issue |

---

### 📩 Invitations

### `POST /api/v1/invitations`

Sends an invitation to join a team.

- **Authorization:** Protected (JWT)

**Request Body**

```json
{
  "email": "new.engineer@example.com",
  "role": "engineer"
}

```

**Success Response**

```json
{
  "id": 12,
  "inviter_id": 1,
  "email_to_invite": "new.engineer@example.com",
  "role_to_invite": "engineer",
  "team_id": { "Int64": 1, "Valid": true },
  "token": "unique-invitation-token-string",
  "status": "pending",
  "created_at": "2025-08-01T14:30:00Z",
  "expires_at": "2025-08-08T14:30:00Z"
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Missing/invalid fields, missing `team_id` for managers |
| 401 | Unauthorized | No valid token |
| 403 | Forbidden | Engineers cannot invite managers |
| 404 | Not Found | `team_id` does not exist |
| 409 | Conflict | Duplicate invitation or team already has a manager |
| 500 | Server Error | Database failure or other internal issue |

---

### `POST /api/v1/invitations/accept`

Accepts an invitation and registers a user.

- **Authorization:** Public

**Request Body**

```json
{
  "token": "unique-invitation-token-string",
  "name": "Jane Doe",
  "password": "newsecurepassword",
  "resumeText": "Experienced software engineer with skills in Go, Python, and AWS."
}

```

**Success Response**

```json
{
  "user": {
    "id": 15,
    "name": "Jane Doe",
    "email": "new.engineer@example.com",
    "role": "engineer",
    "team_id": { "Int64": 1, "Valid": true },
    "created_at": "2025-08-01T14:45:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid data, expired/invalid invitation |
| 404 | Not Found | Invitation token not found |
| 500 | Server Error | Skill extraction or user creation failure |

---

### 📁 Teams

### `POST /api/v1/teams`

Creates a new team. Only accessible by users with the **admin** role.

- **Authorization:** Protected (Role: `admin`)

---

**Request Body**

```json
{
  "team_name": "Engineering Alpha"
}

```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| team_name | string | ✅ Yes | Unique name of the new team. |

---

**Success Response**

```json
{
  "id": 3,
  "team_name": "Engineering Alpha",
  "manager_id": null,
  "created_at": "2025-08-01T15:00:00Z"
}

```

| Field | Type | Description |
| --- | --- | --- |
| id | integer | Unique ID of the team. |
| team_name | string | Name of the newly created team. |
| manager_id | integer|null | Will be `null` until a manager is assigned. |
| created_at | string | Timestamp of when the team was created (ISO8601). |

---

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Input validation failed (e.g., missing or invalid `team_name`). |
| 401 | Unauthorized | JWT is missing or invalid. |
| 403 | Forbidden | User does not have admin privileges. |
| 500 | Server Error | Team creation failed due to a backend error. |

---

**Notes**

- The `manager_id` field is intentionally unset on team creation. Managers are assigned via an invitation-accept flow.
- Team names are assumed to be unique; conflicts (e.g., duplicate names) may cause server errors depending on database constraints.

---

### 📁 Projects

### `POST /api/v1/projects`

Creates a new project for the manager’s team.

- **Authorization:** Protected (Role: `manager`)

**Request Body**

```json
{
  "name": "Synapse Q4 Feature Launch",
  "description": "Develop and launch the new real-time collaboration feature set."
}

```

**Success Response**

```json
{
  "id": 5,
  "project_name": "Synapse Q4 Feature Launch",
  "description": {
    "String": "Develop and launch the new real-time collaboration feature set.",
    "Valid": true
  },
  "team_id": 1,
  "created_at": "2025-08-01T15:00:00Z"
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Validation failure |
| 401 | Unauthorized | JWT is missing or invalid |
| 403 | Forbidden | User is not a manager or lacks team assignment |
| 500 | Server Error | Project creation failed in backend |

---

### ✅ Tasks

### `POST /api/v1/tasks`

Creates a new task for a specific project. Extracts and links required skills from the description.

- **Authorization:** Protected (Role: `manager`)

**Request Body**

```json
{
  "project_id": 5,
  "title": "Setup CI/CD Pipeline",
  "description": "Implement a full CI/CD pipeline using Github Actions and Docker. Requires containerization.",
  "priority": "high"
}

```

**Success Response**

```json
{
  "Task": {
    "id": 21,
    "project_id": { "Int64": 5, "Valid": true },
    "title": "Setup CI/CD Pipeline",
    "description": {
      "String": "Implement a full CI/CD pipeline using Github Actions and Docker.",
      "Valid": true
    },
    "status": "todo",
    "priority": "high",
    "created_at": "2025-08-01T15:10:00Z",
    "updated_at": "2025-08-01T15:10:00Z"
  },
  "RequiredSkills": [
    { "id": 1, "name": "github-actions", "created_at": "2025-08-01T15:10:00Z" },
    { "id": 4, "name": "docker", "created_at": "2025-08-01T15:10:00Z" }
  ]
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Missing or invalid task fields |
| 401 | Unauthorized | Token is missing or invalid |
| 403 | Forbidden | User is not authorized to create tasks in the target project |
| 404 | Not Found | Project does not exist |
| 500 | Server Error | Skill extraction or task creation failed |

---

### 🤖 Recommendations

### `POST /api/v1/recommendations`

Fetches recommended engineers for a specific task using required skills and an external ML-based recommendation engine.

- **Authorization:** Protected (Role: `manager`)

---

**Request Body**

```json
{
  "task_id": 21,
  "limit": 5
}

```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `task_id` | number | ✅ Yes | ID of the task for which recommendations are requested |
| `limit` | number | ❌ No | Max number of recommendations to return (default: 10, max: 50) |

---

**Success Response**

```json
{
  "recommendations": [
    {
      "user_id": 7,
      "name": "Alice Engineer",
      "email": "alice@synapse.com",
      "score": 0.92
    },
    {
      "user_id": 12,
      "name": "Bob Developer",
      "email": "bob@synapse.com",
      "score": 0.85
    }
  ]
}

```

| Field | Type | Description |
| --- | --- | --- |
| `user_id` | number | ID of the recommended engineer |
| `name` | string | Name of the recommended engineer |
| `email` | string | Email of the recommended engineer |
| `score` | number | Relevance score from the recommender engine (0–1.0) |

---

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid `task_id` or request format |
| 401 | Unauthorized | JWT token is missing or invalid |
| 403 | Forbidden | Requester is not a manager or task does not belong to manager’s team |
| 404 | Not Found | Task ID not found |
| 503 | Service Unavailable | Recommender service is down or returns an error |
| 500 | Server Error | Internal DB or enrichment error |

---

**Notes**

- The endpoint first verifies the manager is authenticated and assigned to a team.
- It ensures the task belongs to the manager’s team.
- Then it fetches the required skills for the task and queries the **Synapse Recommender API**.
- Results are enriched with engineer names and emails before being returned.
- If no matching engineers are found or no skills are linked to the task, the `recommendations` array will be empty.

---