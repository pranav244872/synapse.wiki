# High Level Architecture

API is built using Gin, a Go web framework. Key components:

- Handlers take HTTP requests, interact with the database, call token logic or business transactions, and send responses
- Middleware runs before handlers to perform cross-cutting logic (e.g. authentication) {what about in some cases where authentication is not required?}
- A server ties it all together: sets up the router, middleware, handlers, and starts the HTTP server

### auth_handler.go - Login User Flow

```go
type loginUserRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required,min=6"`
}

type loginUserResponse struct {
    Token string `json:"token"`
}
```

- Defines the expected JSON input and output structures
- binding:”…” tells Gin to validate input automatically

```go
func (server *Server) loginUser(ctx *gin.Context) {
    var req loginUserRequest
    if err := ctx.ShouldBindJSON(&req); err != nil {
        ctx.JSON(http.StatusBadRequest, errorResponse(err))
        return
    }
    // Validate input automatically and return 400 if invalid
```

- ctx.ShouldBindJSON(&req) populates req from incoming JSON and runs validation

```go
    user, err := server.store.GetUserByEmail(ctx, req.Email)
    if err != nil {
        if err == sql.ErrNoRows {
            ctx.JSON(http.StatusNotFound, errorResponse(err))
        } else {
            ctx.JSON(http.StatusInternalServerError, errorResponse(err))
        }
        return
    }
```

- Looks up user by email; handles “not found” vs internal errors

```go
    err = util.CheckPasswordHash(req.Password, user.PasswordHash)
    if err != nil {
        ctx.JSON(http.StatusUnauthorized, errorResponse(err))
        return
    }
```

- Verifies password; returns 401 if wrong

```go
    token, err := server.tokenMaker.CreateToken(user.ID, user.Role, server.config.AccessTokenDuration)
    if err != nil {
        ctx.JSON(http.StatusInternalServerError, errorResponse(err))
        return
    }
    rsp := loginUserResponse{Token: token}
    ctx.JSON(http.StatusOK, rsp)
}
```

- Creates a JWT token and returns it in the response body.

### invitation_handler.go - Invitation Flows

1. createInvitation(Protected Route)
2. acceptInvitation (Public Route)

### middleware.go - Authentication Middleware

```go
const (
    authorizationHeaderKey  = "authorization"
    authorizationTypeBearer = "bearer"
    authorizationPayloadKey = "authorization_payload"
)

```

- Constants define how to parse the authorization header and where to store the payload data

```go
func authMiddleware(tokenMaker *token.JWTMaker) gin.HandlerFunc {
    return func(ctx *gin.Context) {
        authorizationHeader := ctx.GetHeader(authorizationHeaderKey)
        if len(authorizationHeader) == 0 {
            ctx.AbortWithStatusJSON(http.StatusUnauthorized, errorResponse(errors.New("header missing")))
            return
        }
        fields := strings.Fields(authorizationHeader)
        if len(fields) < 2 {
            ...
        }
        authType := strings.ToLower(fields[0])
        if authType != authorizationTypeBearer {
            ...
        }
        accessToken := fields[1]
        payload, err := tokenMaker.VerifyToken(accessToken)
        if err != nil {
            ctx.AbortWithStatusJSON(http.StatusUnauthorized, errorResponse(err))
            return
        }
        ctx.Set(authorizationPayloadKey, payload)
        ctx.Next()
    }
}

```

- Extracts the authorization header
- Checks format: must be “Bearer <token>”
- Verifies the token using JWTMaker
- Stores the claims in Gin context, then calls the next Handler with ctx.Next()

```go
func getAuthorizationPayload(ctx *gin.Context) (jwt.MapClaims, error) {
    payload, exists := ctx.Get(authorizationPayloadKey)
    if !exists {
        return nil, errors.New("authorization payload not found")
    }
    claims, ok := payload.(jwt.MapClaims)
    if !ok {
        return nil, errors.New("invalid payload type")
    }
    return claims, nil
}
```

- Convenient function for handlers to extract user claims that authMiddleware stored

### server.go - Wiring It all together

```go
type Server struct {
    config          config.Config
    store           db.Store
    tokenMaker      *token.JWTMaker
    skillzProcessor skillz.Processor
    router          *gin.Engine
}

```

- Holds all the dependencies: configuration, data store, token maker, skill extraction engine; and the HTTP router

```go
func NewServer(config config.Config, store db.Store, skillzProcessor skillz.Processor) (*Server, error) {
    tokenMaker, err := token.NewJWTMaker(config.TokenSymmetricKey)
    if err != nil {
        return nil, fmt.Errorf("cannot create token maker: %w", err)
    }
    server := &Server{
        config:          config,
        store:           store,
        tokenMaker:      tokenMaker,
        skillzProcessor: skillzProcessor,
    }
    server.setupRouter()
    return server, nil
}

```

- Creates a Server instance and initializes the JWTMaker.
- Calls setupRouter() to configure all routes and middleware

```go
func (server *Server) setupRouter() {
    router := gin.Default()
    apiV1 := router.Group("/api/v1")
    apiV1.POST("/auth/login", server.loginUser)
    apiV1.POST("/invitations/accept", server.acceptInvitation)
    authRoutes := apiV1.Group("/").Use(authMiddleware(server.tokenMaker))
    authRoutes.POST("/invitations", server.createInvitation)
    server.router = router
}

```

- gin.Default() returns a router with logging and recovery middleware pre-configured
- Sets up:

```go
func (server *Server) Start(address string) error {
    return server.router.Run(address)
}

```

- Starts the HTTP server on the given address (eg: :8080)

```go
func errorResponse(err error) gin.H {
    return gin.H{"error": err.Error()}
}
```

- Helper to standardize error output in JSON

## Overview

The **Synapse v1 API** is a RESTful service for handling user authentication, team and project management, task creation, and skill extraction. It is implemented using the **Gin** framework in **Go** and adheres to REST principles.

---

## Common Elements

### Base URL

All endpoints are prefixed with:

```
/api/v1

```

### Authentication

Protected endpoints require a JSON Web Token (JWT) in the `Authorization` header:

```
Authorization: Bearer <JWT_TOKEN>

```

Tokens are obtained via the `POST /auth/login` or `POST /invitations/accept` endpoints.

### JWT Payload Claims

| Claim | Type | Description |
| --- | --- | --- |
| `user_id` | number | ID of the authenticated user. |
| `role` | string | Role of the user (`admin`, `manager`, `engineer`). |
| `team_id` | number | ID of the team the user belongs to. |
| `exp` | number | Expiration timestamp of the token. |

Unauthorized or forbidden access attempts will receive a `401 Unauthorized` or `403 Forbidden` response, respectively.

### Error Response Format

All error responses follow a consistent JSON format:

```json
{
  "error": "A message describing the failure."
}

```

---

## Public Endpoints

These endpoints are publicly accessible and do not require an authentication token.

### 🔐 Authenticate User

`POST /auth/login`

Authenticates a user with an email and password and returns a session JWT.

**Request Body**

```json
{
  "email": "manager@example.com",
  "password": "securepassword"
}

```

| Field | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `email` | string | ✅ Yes | Valid email format | The user's registered email address. |
| `password` | string | ✅ Yes | min=6 | The user's password. |

**Success Response (200 OK)**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid or missing fields in the request body. |
| 401 | Unauthorized | The provided password is incorrect. |
| 404 | Not Found | No user exists with the provided email. |
| 500 | Internal Server Error | A database or server-side error occurred. |

### ✅ Accept an Invitation

`POST /invitations/accept`

Allows a new user to register by providing a valid invitation token, name, and password. It also processes their resume to extract skills. On success, it returns the new user's details and a session JWT.

**Request Body**

```json
{
  "token": "unique-invitation-token-string",
  "name": "Jane Doe",
  "password": "newsecurepassword",
  "resumeText": "Experienced Go developer with skills in PostgreSQL and Docker."
}

```

| Field | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `token` | string | ✅ Yes |  | The unique token from the invitation email. |
| `name` | string | ✅ Yes |  | The user's full name. |
| `password` | string | ✅ Yes | min=6 | The desired password for the new account. |
| `resumeText` | string | ✅ Yes |  | The user's resume content for skill extraction. |

**Success Response (200 OK)**

```json
{
  "user": {
    "id": 15,
    "name": "Jane Doe",
    "email": "new.user@example.com",
    "role": "engineer",
    "team_id": { "Int64": 1, "Valid": true },
    "created_at": "2025-08-02T15:45:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid or missing fields in the request body. |
| 404 | Not Found | The invitation token is invalid or has expired. |
| 500 | Internal Server Error | User creation, password hashing, or skill processing failed. |

---

## Authenticated User Endpoints

This endpoint is available to any user who is authenticated, regardless of their role.

### 👤 Get My Profile

`GET /users/me`

Retrieves the name, email, and role for the currently logged-in user, identified by their JWT.

**Request Body**
None.

**Success Response (200 OK)**

```json
{
  "name": "Alice Manager",
  "email": "manager@example.com",
  "role": "manager"
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 401 | Unauthorized | The JWT is missing, invalid, or expired. |
| 404 | Not Found | The user associated with the token could not be found. |

---

## Admin Endpoints

These endpoints are protected and require a user with the `admin` role.

### 🏛️ Team Management

### Create Team

`POST /admin/teams`

Creates a new team. The team is created without a manager, who must be invited separately.

**Request Body**

```json
{
  "team_name": "Core Platform Team"
}

```

**Success Response (201 Created)**

```json
{
  "id": 4,
  "team_name": "Core Platform Team",
  "manager_id": null,
  "created_at": "2025-08-02T16:00:00Z"
}

```

### List Teams

`GET /admin/teams`

Retrieves a paginated list of all teams and their assigned managers.

**Query Parameters**

| Parameter | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `page_id` | integer | ✅ Yes | min=1 | The page number to retrieve. |
| `page_size` | integer | ✅ Yes | min=5, max=20 | The number of teams per page. |

**Success Response (200 OK)**

```json
[
  {
    "id": 1,
    "team_name": "Frontend Wizards",
    "created_at": "2025-08-01T10:00:00Z",
    "manager_id": 2,
    "manager_name": "Alice Manager"
  }
]

```

### ✉️ Invitation Management (Admin)

### Invite a Manager

`POST /admin/invitations`

Creates and sends an invitation for a user to become a manager of a specific team.

**Request Body**

```json
{
  "email": "new.manager@example.com",
  "team_id": 4
}

```

**Success Response (201 Created)**

```json
{
  "Invitation": {
    "id": 13,
    "inviter_id": 1,
    "email_to_invite": "new.manager@example.com",
    "role_to_invite": "manager",
    "team_id": { "Int64": 4, "Valid": true },
    "token": "another-unique-invitation-token",
    "status": "pending",
    "created_at": "2025-08-02T16:10:00Z",
    "expires_at": "2025-08-09T16:10:00Z"
  }
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 404 | Not Found | The specified `team_id` does not exist. |
| 409 | Conflict | An invitation already exists for this email, or the team already has a manager. |

### List Invitations

`GET /admin/invitations`

Retrieves a paginated list of invitations. By default, it lists **all** invitations across the system. It can be filtered to show only invitations sent by the authenticated admin.

**Query Parameters**

| Parameter | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `page_id` | integer | ✅ Yes | min=1 | The page number to retrieve. |
| `page_size` | integer | ✅ Yes | min=5, max=20 | The number of invitations per page. |
| `inviter_id` | string | ❌ No | `me` | Optional. If set to `me`, returns only invitations sent by the current admin. |

**Success Response (200 OK)**
An array of invitation objects. If no filter is applied, the objects include details about the inviter.

### Delete an Invitation

`DELETE /admin/invitations/:id`

Deletes a pending invitation by its ID.

**URL Parameters**

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | ✅ Yes | The ID of the invitation to delete. |

**Success Response**
A `204 No Content` status with an empty body.

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 404 | Not Found | Invitation with the given ID not found or already processed. |

---

## Manager Endpoints

These endpoints are protected and require a user with the `manager` role.

### ✉️ Invitation Management (Manager)

### Invite an Engineer

`POST /manager/invitations`

Creates and sends an invitation for a new user to join the manager's team as an engineer. The team is inferred from the manager's JWT token.

**Request Body**

```json
{
  "email": "new.engineer@example.com"
}

```

**Success Response (200 OK)**
The created invitation object.

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 403 | Forbidden | The inviter is not authorized. |
| 409 | Conflict | An invitation for this email already exists. |

### List Sent Invitations

`GET /manager/invitations`

Retrieves a paginated list of invitations sent **only by the currently authenticated manager**.

**Query Parameters**

| Parameter | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `page_id` | integer | ✅ Yes | min=1 | The page number to retrieve. |
| `page_size` | integer | ✅ Yes | min=5, max=20 | The number of invitations per page. |

**Success Response (200 OK)**
An array of invitation objects sent by the manager.

```json
[
  {
    "id": 14,
    "inviter_id": 2,
    "email_to_invite": "new.engineer@example.com",
    "role_to_invite": "engineer",
    "team_id": { "Int64": 1, "Valid": true },
    "token": "some-engineer-invitation-token",
    "status": "pending",
    "created_at": "2025-08-02T16:30:00Z",
    "expires_at": "2025-08-09T16:30:00Z"
  }
]

```

### 📁 Project Management

### Create a Project

`POST /manager/projects`

Creates a new project within the manager's team. The `team_id` is automatically assigned based on the manager's token.

**Request Body**

```json
{
  "name": "Q4 Feature Launch",
  "description": "All tasks related to the Q4 feature launch."
}

```

**Success Response (201 Created)**
The created project object.

### ✅ Task Management

### Create a Task

`POST /manager/tasks`

Creates a new task within a project owned by the manager's team. It automatically extracts required skills from the task description.

**Request Body**

```json
{
  "project_id": 5,
  "title": "Implement Real-time API",
  "description": "Requires experience with Golang and WebSockets.",
  "priority": "high"
}

```

**Success Response (201 Created)**

```json
{
  "Task": {
    "id": 21,
    "project_id": { "Int64": 5, "Valid": true },
    "title": "Implement Real-time API",
    "description": { "String": "Requires experience with Golang and WebSockets.", "Valid": true },
    "status": "open",
    "priority": "high",
    "created_at": "2025-08-02T17:00:00Z",
    "updated_at": "2025-08-02T17:00:00Z"
  },
  "RequiredSkills": [
    { "id": 10, "name": "go", "created_at": "..." },
    { "id": 25, "name": "websockets", "created_at": "..." }
  ]
}

```

### 🤖 Get Task Recommendations

`POST /manager/recommendations`

Fetches a list of recommended engineers from the manager's team who are best suited for a given task, based on an external recommendation service.

**Request Body**

```json
{
  "task_id": 21,
  "limit": 5
}

```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `task_id` | number | ✅ Yes | ID of the task to get recommendations for. |
| `limit` | number | ❌ No | Max number of recommendations to return (default: 10, max: 50). |

**Success Response (200 OK)**

```json
{
  "recommendations": [
    {
      "user_id": 7,
      "name": "Alice Engineer",
      "email": "alice@example.com",
      "score": 0.92
    },
    {
      "user_id": 15,
      "name": "Jane Doe",
      "email": "jane.doe@example.com",
      "score": 0.85
    }
  ]
}

```

**Error Codes**

| Code | Status | Description |
| --- | --- | --- |
| 403 | Forbidden | The task does not belong to the manager's team. |
| 404 | Not Found | The `task_id` does not exist. |
| 503 | Service Unavailable | The external recommendation service failed or is unavailable. |