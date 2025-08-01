
# 📦 `db.Store` – Transactional Data Layer for Synapse

The `Store` type wraps `db.Queries` with support for complex **multi-step transactional workflows**. It uses `pgxpool.Pool` to manage PostgreSQL connections and ensures **ACID guarantees** through explicit transaction boundaries.

---

## 🔧 Core Types

### `Store`

```go
type Store struct {
	*Queries
	dbpool *pgxpool.Pool
}

```

A high-level abstraction around `Queries` for executing grouped operations inside a transaction.

---

### `NewStore`

```go
func NewStore(dbpool *pgxpool.Pool) *Store

```

Creates a new instance of `Store` with access to query methods and transaction support.

---

### `execTx`

```go
func (s *Store) execTx(ctx context.Context, fn func(*Queries) error) error

```

Executes the given function within a database transaction.

- If the function returns an error, the transaction is rolled back.
- Otherwise, the transaction is committed.

> Used internally to ensure data consistency across multiple operations.
> 

---

## 🚀 Business Transactions

---

### ✅ `OnboardNewUserWithSkills`

```go
func (s *Store) OnboardNewUserWithSkills(
	ctx context.Context,
	arg OnboardNewUserTxParams,
) (OnboardNewUserTxResult, error)

```

Creates a new user and assigns them a set of skills with proficiencies — typically extracted from a resume.

### ⬇️ Params

```go
type OnboardNewUserTxParams struct {
	CreateUserParams      CreateUserParams
	SkillsWithProficiency map[string]ProficiencyLevel
}

```

### ⬆️ Returns

```go
type OnboardNewUserTxResult struct {
	User       User
	UserSkills []UserSkill
}

```

### 🧠 Logic

1. Create the user.
2. Resolve skill names:
    - Reuse existing ones.
    - Insert missing ones (unverified).
3. Link each skill to the user with the given proficiency.

> ✅ Entire operation is transactional — user creation and skill mapping either all succeed or none persist.
> 

## ✅ `OnboardNewUserWithSkills` Example

```go
params := db.OnboardNewUserTxParams{
	CreateUserParams: db.CreateUserParams{
		Name:         "Alice Doe",
		Email:        "alice@example.com",
		PasswordHash: "hashed-password",
		Role:         "engineer",
	},
	SkillsWithProficiency: map[string]db.ProficiencyLevel{
		"Golang":    "expert",
		"PostgreSQL": "intermediate",
		"REST APIs": "expert",
	},
}

result, err := store.OnboardNewUserWithSkills(ctx, params)
if err != nil {
	log.Fatalf("failed to onboard user: %v", err)
}

fmt.Printf("User %s onboarded with %d skills.\\n", result.User.Name, len(result.UserSkills))

```

> ✅ Onboards a new user and attaches 3 skills with proficiencies in one atomic transaction.
> 

---

### ✅ `ProcessNewTask`

```go
func (s *Store) ProcessNewTask(
	ctx context.Context,
	arg ProcessNewTaskTxParams,
) (ProcessNewTaskTxResult, error)

```

Creates a task and links required skills based on a pre-processed list (e.g., extracted via LLM or heuristics).

### ⬇️ Params

```go
type ProcessNewTaskTxParams struct {
	CreateTaskParams     CreateTaskParams
	RequiredSkillNames   []string
}

```

### ⬆️ Returns

```go
type ProcessNewTaskTxResult struct {
	Task               Task
	TaskRequiredSkills []TaskRequiredSkill
}

```

### 🧠 Logic

1. Create the task.
2. Resolve required skills:
    - Use or create them.
3. Link each skill to the task.

> ⚙️ Automates skill tagging and ensures all task-skill mappings are consistent and deduplicated.
> 

## ✅ `ProcessNewTask` Example

```go
taskParams := db.CreateTaskParams{
	ProjectID:   1,
	Title:       "Build authentication service",
	Description: "We need login, signup, and session handling built in Go with JWT.",
	Priority:    "high",
}

requiredSkills := []string{"Golang", "JWT", "OAuth2"}

result, err := store.ProcessNewTask(ctx, db.ProcessNewTaskTxParams{
	CreateTaskParams:   taskParams,
	RequiredSkillNames: requiredSkills,
})
if err != nil {
	log.Fatalf("failed to process task: %v", err)
}

fmt.Printf("Created task '%s' with %d required skills.\\n", result.Task.Title, len(result.TaskRequiredSkills))

```

> 🛠️ Automates skill tagging for a new task and ensures they are normalized and stored correctly.
> 

---

### ✅ `AssignTaskToUser`

```go
func (s *Store) AssignTaskToUser(
	ctx context.Context,
	arg AssignTaskToUserTxParams,
) (AssignTaskToUserTxResult, error)

```

Assigns a task to a user and updates both entities accordingly.

### ⬇️ Params

```go
type AssignTaskToUserTxParams struct {
	TaskID int64
	UserID int64
}

```

### ⬆️ Returns

```go
type AssignTaskToUserTxResult struct {
	Task Task
	User User
}

```

### 🧠 Logic

1. Set task `assignee_id` and `status = in_progress`.
2. Set user's `availability = busy`.

> 🔒 Ensures atomic update of both task and user state.
> 

## ✅ `AssignTaskToUser` Example

```go
assignParams := db.AssignTaskToUserTxParams{
	TaskID: 123, // Task ID
	UserID: 45,  // Engineer ID
}

result, err := store.AssignTaskToUser(ctx, assignParams)
if err != nil {
	log.Fatalf("failed to assign task: %v", err)
}

fmt.Printf("Task %d assigned to user %s. User is now busy.\\n", result.Task.ID, result.User.Name)

```

> 🔄 Updates both the task status and user availability in a single transaction.
> 

---

### ✅ `CompleteTask`

```go
func (s *Store) CompleteTask(
	ctx context.Context,
	arg CompleteTaskTxParams,
) error

```

Marks a task as completed and resets the user's availability (if assigned).

### ⬇️ Params

```go
type CompleteTaskTxParams struct {
	TaskID int64
}

```

### 🧠 Logic

1. Mark task `status = done` and set `completed_at`.
2. If the task has an assignee:
    - Set their `availability = available`.

> 🔁 Keeps task and user availability in sync after completion.
> 

## ✅ `CompleteTask` Example

```go
completeParams := db.CompleteTaskTxParams{
	TaskID: 123,
}

err := store.CompleteTask(ctx, completeParams)
if err != nil {
	log.Fatalf("failed to complete task: %v", err)
}

fmt.Println("Task marked as complete and user availability reset.")

```

> ✅ Safely marks a task as complete and resets the assignee's availability.
> 

---

## ✅ `CreateInvitationTx`

```go
func (s *Store) CreateInvitationTx(
	ctx context.Context,
	arg CreateInvitationTxParams,
) (CreateInvitationTxResult, error)

```

Creates a new invitation for a user to join the platform with a specific role and associated team. Enforces strict role hierarchy, team assignment rules, and avoids duplicate invitations. Fully transactional.

---

### ⬇️ Params

```go
type CreateInvitationTxParams struct {
	InviterID     int64        // ID of the user sending the invitation
	EmailToInvite string       // Email address of the invitee
	RoleToInvite  UserRole     // Role to assign to the invitee
	TeamID        pgtype.Int8  // Required for manager invites; ignored for engineers (auto-derived)
}

```

---

### ⬆️ Returns

```go
type CreateInvitationTxResult struct {
	Invitation Invitation
}

```

---

### 🧠 Logic

1. **Validate Inviter**
    
    Fetch the inviter and verify their role:
    
    - **Admins** can invite **Managers** only.
    - **Managers** can invite **Engineers** only.
    - Any other role is denied.
2. **Team Assignment**
    - If inviting a **Manager**:
        - `TeamID` must be explicitly provided.
        - The specified team must exist and not already have a manager.
    - If inviting an **Engineer**:
        - The team is automatically inferred from the inviter (manager).
        - The manager must already be assigned to a team.
3. **Deduplication**
    - Prevents sending another invitation if one is already pending for the same email.
4. **Secure Token Generation**
    - Generates a UUID token for the invite.
5. **Set Expiration**
    - Default: 72 hours from creation.
6. **Persist Invitation**
    - Creates the invitation in the database along with all necessary details.

---

### ❌ Possible Errors

```go
var (
	ErrPermissionDenied           = errors.New("user does not have permission for this action")
	ErrDuplicateInvitation        = errors.New("a pending invitation for this email already exists")
	ErrInvalidRoleSequence        = errors.New("invitations can only be for a lower role in the hierarchy (admin -> manager -> engineer)")
	ErrTeamIDRequiredForManager   = errors.New("a team ID must be provided when inviting a manager")
	ErrManagerMustHaveTeam        = errors.New("a manager must be assigned to a team to invite engineers")
	ErrTeamNotFound               = errors.New("the specified team was not found")
	ErrTeamAlreadyHasManager      = errors.New("the specified team already has a manager assigned")
)

```

---

### ✅ Example

```go
params := db.CreateInvitationTxParams{
	InviterID:     1, // Admin user
	EmailToInvite: "new.manager@example.com",
	RoleToInvite:  db.UserRoleManager,
	TeamID:        pgtype.Int8{Int64: 10, Valid: true}, // Must be valid for manager
}

result, err := store.CreateInvitationTx(ctx, params)
if err != nil {
	log.Fatalf("failed to create invitation: %v", err)
}

fmt.Printf("Created invitation for %s with token %s (expires at %v)\n",
	result.Invitation.Email,
	result.Invitation.InvitationToken,
	result.Invitation.ExpiresAt.Time)

```

> 🔐 Role-Aware + Team-Specific + Fully Transactional
> 
> 
> ⚠️ Enforces **strict hierarchy** and **team validation**, prevents accidental or unauthorized invitations.
> 

## 🔒 Internal Helpers

---

### `_resolveSkills`

```go
func (s *Store) _resolveSkills(
	ctx context.Context,
	q *Queries,
	skillNames []string,
) (map[string]Skill, error)

```

Resolves canonical `skills` by name, batch-inserting any that don’t exist yet.

### 🧠 Logic

1. Query for existing skills.
2. Identify and insert missing ones (`is_verified = false`).
3. Return a name-indexed map of `Skill` objects.

> ⚡️ Optimized for bulk processing and deduplication with minimal roundtrips.
> 

## 🔒 `_resolveSkills` (Internal) Example

> ⚠️ This function is internal/private and meant to be used within transactions only.
> 

But for educational purposes, here’s how it might be used internally:

```go
skillMap, err := store._resolveSkills(ctx, queries, []string{"Golang", "GraphQL", "Docker"})
if err != nil {
	log.Fatalf("skill resolution failed: %v", err)
}

for name, skill := range skillMap {
	fmt.Printf("Resolved: %s -> ID %d\\n", name, skill.ID)
}

```

---

## 📋 Responsibilities Summary

| Function | Creates | Updates | Uses AI/LLM | Auto Skill Linking | Transactional |
| --- | --- | --- | --- | --- | --- |
| `OnboardNewUserWithSkills` | ✅ User, UserSkill | – | External | ✅ | ✅ |
| `ProcessNewTask` | ✅ Task, TaskSkill | – | External | ✅ | ✅ |
| `AssignTaskToUser` | – | ✅ Task, User | ❌ | – | ✅ |
| `CompleteTask` | – | ✅ Task, User | ❌ | – | ✅ |
| `CreateInvitationTx` | ✅ Invitation | – | ❌ | – | ✅ |⏎     