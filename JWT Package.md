# JWT Package

# 🔐 `token` – JWT Authentication Engine

The `token` package provides a secure and minimal interface to **create** and **validate JSON Web Tokens (JWTs)** using a symmetric key (HMAC-SHA256).

---

## 🔧 Core Types

### `JWTMaker`

```go
type JWTMaker struct {
	secretKey string
}

```

A signer/verifier that generates and checks JWTs using a 32+ character secret.

---

### `NewJWTMaker`

```go
func NewJWTMaker(secretKey string) (*JWTMaker, error)

```

Initializes a new JWTMaker instance with the given `secretKey`.

- 🔒 Must be at least 32 characters to ensure strong HMAC security.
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

---

### `CreateToken`

```go
func (maker *JWTMaker) CreateToken(
	userID int64,
	role db.UserRole,
	duration time.Duration,
) (string, error)

```

Generates a new JWT for the specified `userID` and `role`, with a given duration until expiry.

### 🔐 Payload Claims

```json
{
  "user_id": 42,
  "role": "engineer",
  "exp": 1710000000,
  "iat": 1709996400
}

```

- `user_id`: Your app's user ID
- `role`: Custom role (from your DB)
- `exp`: Expiration time (UNIX timestamp)
- `iat`: Issued-at time

---

### ✅ Example

```go
tokenString, err := maker.CreateToken(42, "engineer", 15*time.Minute)

```

> ✅ Creates a signed token usable in Authorization headers.
> 

---

### `VerifyToken`

```go
func (maker *JWTMaker) VerifyToken(tokenString string) (jwt.MapClaims, error)

```

Verifies the given JWT string and extracts claims if valid.

### ✅ Validates:

- Signature (HMAC-SHA256)
- Expiration (`exp`)
- Structure and claims

---

### ✅ Example

```go
claims, err := maker.VerifyToken(tokenString)
if err != nil {
	log.Fatal("token is invalid")
}

userID := claims["user_id"]
role := claims["role"]

```

> 🔍 Used in auth middleware to check if the user is authorized to access protected routes.
> 

---

## 📋 Responsibilities Summary

| Function | Description | Returns | Notes |
| --- | --- | --- | --- |
| `NewJWTMaker` | Creates a signer with secret key | `*JWTMaker` | Key must be ≥ 32 chars |
| `CreateToken` | Signs a JWT for a user | `string` | Includes userID, role, exp, iat |
| `VerifyToken` | Validates a JWT and extracts claims | `jwt.MapClaims` | Rejects tampered or expired tokens |

---

## 🔐 Token Lifecycle Example

```go
maker, _ := token.NewJWTMaker("this-is-my-very-secure-key-123456789")
token, _ := maker.CreateToken(99, "admin", 30*time.Minute)

claims, err := maker.VerifyToken(token)
if err != nil {
	log.Fatal("invalid token")
}

fmt.Printf("User %v has role %v\n", claims["user_id"], claims["role"])

```

> 🔁 Typical usage for login, session handling, and API authentication.
> 

---