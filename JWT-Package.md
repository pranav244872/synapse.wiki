# 🔐 `token` – JWT Authentication Engine

The `token` package offers a secure and minimal interface to **create** and **validate JSON Web Tokens (JWTs)** using a **HMAC-SHA256 symmetric key**. It now supports embedding **user role** and **team membership** directly in the token payload.

---

## 🔧 Core Types

### `JWTMaker`

```go
type JWTMaker struct {
	secretKey string
}

```

A signer/verifier that securely generates and validates JWTs using a 32+ character secret key.

---

### `NewJWTMaker`

```go
func NewJWTMaker(secretKey string) (*JWTMaker, error)

```

Initializes a new `JWTMaker` instance with the given `secretKey`.

- ✅ Must be **at least 32 characters** to ensure HMAC security.
- ❌ Returns an error if the key is too short.

---

### ✅ Example

```go
maker, err := token.NewJWTMaker("super-secret-32-byte-key")
if err != nil {
	log.Fatal(err)
}

```

---

## 🎟️ Token Operations

### `CreateToken`

```go
func (maker *JWTMaker) CreateToken(
	userID int64,
	role db.UserRole,
	teamID pgtype.Int8,
	duration time.Duration,
) (string, error)

```

Generates a signed JWT for the specified user, optionally including their `teamID`.

### 🔐 Payload Claims

```json
{
  "user_id": 42,
  "role": "engineer",
  "exp": 1710000000,
  "iat": 1709996400,
  "team_id": 3
}

```

| Claim | Type | Description |
| --- | --- | --- |
| `user_id` | `int64` | User’s unique ID |
| `role` | `string` | Role from the `user_role` enum |
| `team_id` | `int64` | *(optional)* Team ID if user belongs to one |
| `exp` | `int64` | Expiration timestamp (UNIX) |
| `iat` | `int64` | Issued-at timestamp (UNIX) |

> Only adds team_id if it is valid (non-null).
> 

---

### ✅ Example

```go
teamID := pgtype.Int8{Int64: 3, Valid: true}

tokenStr, err := maker.CreateToken(42, "engineer", teamID, 15*time.Minute)
if err != nil {
	log.Fatal("failed to create token")
}

```

---

### `VerifyToken`

```go
func (maker *JWTMaker) VerifyToken(tokenString string) (jwt.MapClaims, error)

```

Verifies the given JWT string and returns the decoded claims.

### ✅ Validates:

- ✅ Signature algorithm is **HMAC-SHA256**
- ✅ Token is **well-formed**
- ✅ Token is **not expired**
- ✅ Claims are properly structured

---

### ✅ Example

```go
claims, err := maker.VerifyToken(tokenStr)
if err != nil {
	log.Fatal("invalid token")
}

userID := claims["user_id"]
role := claims["role"]
teamID := claims["team_id"] // may be nil if not included

```

---

## 📋 Responsibilities Summary

| Function | Description | Returns | Notes |
| --- | --- | --- | --- |
| `NewJWTMaker` | Create signer with secret key | `*JWTMaker` | Key must be ≥ 32 characters |
| `CreateToken` | Generate JWT with user metadata | `string` | Includes `user_id`, `role`, `team_id?`, `exp`, `iat` |
| `VerifyToken` | Validate JWT and extract claims | `jwt.MapClaims` | Checks signature & expiration |

---

## 🔄 Token Lifecycle Example

```go
maker, _ := token.NewJWTMaker("this-is-my-secure-key-that-is-very-long-123")
teamID := pgtype.Int8{Int64: 7, Valid: true}

tokenStr, _ := maker.CreateToken(99, "admin", teamID, 30*time.Minute)

claims, err := maker.VerifyToken(tokenStr)
if err != nil {
	log.Fatal("invalid token")
}

fmt.Printf("User %v has role %v and team %v\n",
	claims["user_id"],
	claims["role"],
	claims["team_id"])

```

> 🔁 Use in login handlers, middleware, and access guards.