# Utils Package

# 🧰 `util` – Random Generators & Helpers for Testing / Seeding

The `util` package provides **helper functions for generating random data**, useful for testing, data seeding, and bootstrapping mock environments. It includes utilities for **random strings, emails, names, task metadata**, and **password hashing**.

---

## 🔡 Random Generators

---

### 🎲 `RandomInt`

```go
func RandomInt(min, max int64) int64

```

Generates a random integer between `min` and `max` (inclusive).

> ✅ Automatically swaps values if min > max.
> 

---

### 🔤 `RandomString`

```go
func RandomString(n int) string

```

Generates a random lowercase string of length `n`, using only characters from the set `abcdefghjklmnopqrstuvwxyz`.

---

### 🧑‍💻 `RandomName`

```go
func RandomName() string

```

Returns a random 6-character name. Primarily used for generating placeholder user names.

---

### 📧 `RandomEmail`

```go
func RandomEmail() string

```

Returns a fake but valid-looking email address in the format:

```
<random7>@<random6>.com

```

Example: `xwkgmjr@zelbfo.com`

---

### 🟢 `RandomAvailability`

```go
func RandomAvailability() string

```

Returns a random availability status:

- `"available"`
- `"busy"`

---

### 🧠 `RandomProficiency`

```go
func RandomProficiency() string

```

Returns a random skill proficiency level:

- `"beginner"`
- `"intermediate"`
- `"expert"`

---

### 💻 `RandomProjectName`

```go
func RandomProjectName() string

```

Generates a realistic-sounding tech project name by combining a prefix, a tech noun, and a suffix.

Example: `"Operation QuantumGrid"` or `"Service AICore"`

> ⚙️ Useful for generating unique project names during seeding or testing.
> 

---

### 🛠️ `RandomTaskTitle`

```go
func RandomTaskTitle() string

```

Returns a realistic developer task title by combining a verb with a tech target.

Examples:

- `"Fix login bug"`
- `"Refactor authentication flow"`

---

### 📄 `RandomTaskDescription`

```go
func RandomTaskDescription() string

```

Generates a synthetic task description resembling those seen in engineering sprints.

Format:

```
<Verb> a <adjective> <noun>.

```

Example:

```
"Deploy a scalable analytics engine."

```

---

### 🔁 `RandomStatus`

```go
func RandomStatus() string

```

Returns a random task status:

- `"open"`
- `"in_progress"`
- `"done"`

---

### 🚨 `RandomPriority`

```go
func RandomPriority() string

```

Returns a random task priority level:

- `"low"`
- `"medium"`
- `"high"`
- `"critical"`

---

## 🔐 Password Utilities

---

### 🔒 `HashPassword`

```go
func HashPassword(password string) (string, error)

```

Returns a bcrypt-hashed version of the given plaintext password. Uses `bcrypt.DefaultCost`.

> 📎 Wraps bcrypt and returns a detailed error if hashing fails.
> 

---

### ✅ `CheckPasswordHash`

```go
func CheckPasswordHash(password, hash string) error

```

Compares a plaintext password to a hashed password.

Returns `nil` if the password matches, otherwise returns an error.

> 🛡️ Safe comparison using bcrypt.
> 

---

## 📋 Responsibilities Summary

| Function | Purpose | Output Format | Use Case |
| --- | --- | --- | --- |
| `RandomInt` | Random integer generator | `int64` | Ranges, IDs, seeding |
| `RandomString` | Random string of `n` chars | `string` | Tokens, temp names |
| `RandomName` | 6-char name | `string` | Fake user names |
| `RandomEmail` | Fake email | `string` | Testing email fields |
| `RandomAvailability` | "available" or "busy" | `string` | User state seeding |
| `RandomProficiency` | Random proficiency label | `string` | Skill level simulation |
| `RandomProjectName` | Realistic tech project name | `string` | Mock project bootstrapping |
| `RandomTaskTitle` | Dev task title | `string` | Task seeding |
| `RandomTaskDescription` | Task narrative | `string` | Sprint planning simulation |
| `RandomStatus` | Task status | `string` | Task life-cycle seeding |
| `RandomPriority` | Task priority | `string` | Issue management mockup |
| `HashPassword` | Bcrypt hash | `string`, `error` | Secure password storage |
| `CheckPasswordHash` | Hash match validator | `error` | Login, auth checks |