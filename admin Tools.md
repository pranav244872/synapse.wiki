# admin Tools

# 🛠️ `CreateAdmin` – CLI Tool to Seed an Admin User

The `CreateAdmin` CLI command creates a new **admin user** in the database. It's used to **bootstrap the first superuser** for your system, often run once during setup or testing.

---

## ⚙️ Command-Line Usage

```bash
go run main.go --name="Alice Admin" --email="alice@example.com" --password="securepass123"

```

> All flags are required. If any are missing, the tool exits with an error.
> 

---

## 🧱 Main Logic

### `main`

```go
func main()

```

Entry point that parses flags, validates input, connects to the DB, hashes the password, and inserts the admin user.

---

## 🧾 Input Flags

| Flag | Type | Description |
| --- | --- | --- |
| `--name` | string | Full name of the admin |
| `--email` | string | Email address (must be unique) |
| `--password` | string | Plaintext password (will be hashed) |

---

## 🧠 Flow & Logic

1. **Parse CLI Flags**
    
    Uses the Go `flag` package to get user input.
    
2. **Validate Required Input**
    
    Exits with `log.Fatal` if any flag is missing.
    
3. **Load Configuration**
    
    Loads environment variables using `config.LoadConfig(".")`.
    
4. **Initialize DB Connection**
    
    Creates a PostgreSQL connection pool using `pgxpool.New`.
    
5. **Hash the Password**
    
    Uses `util.HashPassword` to securely hash the plaintext password.
    
6. **Insert Admin User**
    
    Calls `queries.CreateUser` with role set to `UserRoleAdmin`.
    
7. **Success Message**
    
    Logs the created admin user’s ID and name.
    

---

## ✅ `CreateUser` Call Example

```go
user, err := queries.CreateUser(context.Background(), db.CreateUserParams{
	Name: pgtype.Text{
		String: *name,
		Valid:  true,
	},
	Email:        *email,
	PasswordHash: hashedPassword,
	Role:         db.UserRoleAdmin,
})

```

> 👤 UserRoleAdmin ensures elevated permissions are set automatically.
> 

---

## 🧪 Example Run

```bash
go run main.go \
  --name="Pranav Singh" \
  --email="admin@company.com" \
  --password="verysecurepass"

```

### 📤 Output:

```
Admin user 'Pranav Singh' created successfully with ID 1

```

---

## 🔐 Security Notes

- **Passwords are never stored in plaintext** — `util.HashPassword` ensures proper hashing (likely using bcrypt).
- This tool should only be used in **setup scripts**, **secure internal tooling**, or **test environments**.

---

## 📦 Dependencies

| Package | Purpose |
| --- | --- |
| `config` | Loads app configs (env, DB string) |
| `db/sqlc` | Provides `CreateUser` query |
| `util` | Password hashing utility |
| `pgxpool` | PostgreSQL connection pool |
| `pgtype` | PostgreSQL type handling |

---

## 🧹 Cleanup

The database connection is closed cleanly:

```go
defer connPool.Close()

```

---

## 📍 Typical Use Cases

- Initial setup of a fresh environment
- Creating superusers in integration tests
- Seeding demo users in dev or staging environments