task_required_skills

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `AddSkillToTask` | Create (Insert) | Adds a required skill to a specific task | `ctx context.Context`,`arg AddSkillToTaskParams { TaskID int64, SkillID int64 }` | `TaskRequiredSkill`, `error` |
| `GetSkillsForTask` | Read (Select) | Retrieves all skills required for a specific task | `ctx context.Context`,`taskID int64` | `[]Skill`, `error` |
| `GetTasksForSkill` | Read (Select) | Retrieves all tasks that require a specific skill | `ctx context.Context`,`skillID int64` | `[]Task`, `error` |
| `RemoveSkillFromTask` | Delete | Removes a required skill from a specific task | `ctx context.Context`,`arg RemoveSkillFromTaskParams { TaskID int64, SkillID int64 }` | `error` |

tasks

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateTask` | Create (Insert) | Inserts a new task into the `tasks` table. | `ctx context.Context`,`arg CreateTaskParams { ProjectID pgtype.Int8, Title string, Description pgtype.Text, Status TaskStatus, Priority TaskPriority, AssigneeID pgtype.Int8 }` | `Task`, `error` |
| `GetTask` | Read (Select) | Retrieves a single task by its unique ID. | `ctx context.Context`,`id int64` | `Task`, `error` |
| `ListTasks` | Read (Select) | Retrieves a paginated list of all tasks ordered by creation date. | `ctx context.Context`,`arg ListTasksParams { Limit int32, Offset int32 }` | `[]Task`, `error` |
| `ListTasksByAssignee` | Read (Select) | Retrieves paginated tasks assigned to a specific user. | `ctx context.Context`,`arg ListTasksByAssigneeParams { AssigneeID pgtype.Int8, Limit int32, Offset int32 }` | `[]Task`, `error` |
| `ListTasksByProject` | Read (Select) | Retrieves paginated tasks for a given project. | `ctx context.Context`,`arg ListTasksByProjectParams { ProjectID pgtype.Int8, Limit int32, Offset int32 }` | `[]Task`, `error` |
| `UpdateTask` | Update | Updates the details of a specific task, allowing partial updates. | `ctx context.Context`,`arg UpdateTaskParams { ProjectID pgtype.Int8, Title pgtype.Text, Description pgtype.Text, Status NullTaskStatus, Priority NullTaskPriority, AssigneeID pgtype.Int8, CompletedAt pgtype.Timestamp, ID int64 }` | `Task`, `error` |
| `DeleteTask` | Delete | Deletes a task from the database by its ID. | `ctx context.Context`,`id int64` | `error` |

teams

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateTeam` | Create (Insert) | Inserts a new team into the `teams` table. Includes optional `manager_id`. | `ctx context.Context`,`arg CreateTeamParams { TeamName string; ManagerID pgtype.Int8 }` | `Team`, `error` |
| `CountTeams` | Read (Select) | Returns the total number of teams in the database. | `ctx context.Context` | `int64`, `error` |
| `GetTeam` | Read (Select) | Retrieves a single team by its unique ID. | `ctx context.Context`,`id int64` | `Team`, `error` |
| `GetTeamByManagerID` | Read (Select) | Fetches a team by the manager’s user ID. | `ctx context.Context`,`managerID pgtype.Int8` | `Team`, `error` |
| `ListTeams` | Read (Select) | Retrieves a paginated list of all teams ordered by ID. | `ctx context.Context`,`arg ListTeamsParams { Limit int32; Offset int32 }` | `[]Team`, `error` |
| `ListTeamsWithManagers` | Read (Join) | Lists all teams along with their manager’s name and email (via LEFT JOIN). | `ctx context.Context`,`arg ListTeamsWithManagersParams { Limit int32; Offset int32 }` | `[]ListTeamsWithManagersRow`, `error` |
| `ListUnmanagedTeams` | Read (Select) | Retrieves all teams that do not currently have a manager assigned. | `ctx context.Context` | `[]Team`, `error` |
| `UpdateTeam` | Update | Updates the team name and/or manager ID using COALESCE. | `ctx context.Context`,`arg UpdateTeamParams { ID int64; TeamName pgtype.Text; ManagerID pgtype.Int8 }` | `Team`, `error` |
| `DeleteTeam` | Delete | Deletes a team from the database by its ID. | `ctx context.Context`,`id int64` | `error` |

users

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateUser` | Create (Insert) | Inserts a new user into the `users` table. | `ctx context.Context`,`arg CreateUserParams { Name pgtype.Text, Email string, TeamID pgtype.Int8 }` | `User`, `error` |
| `GetUser` | Read (Select) | Retrieves a single user by their unique ID. | `ctx context.Context`,`id int64` | `User`, `error` |
| `GetUserByEmail` | Read (Select) | Retrieves a single user by their email address. | `ctx context.Context`,`email string` | `User`, `error` |
| `ListUsers` | Read (Select) | Retrieves a paginated list of all users, ordered by ID. | `ctx context.Context`,`arg ListUsersParams { Limit int32, Offset int32 }` | `[]User`, `error` |
| `ListUsersByTeam` | Read (Select) | Retrieves a paginated list of users belonging to a specific team. | `ctx context.Context`,`arg ListUsersByTeamParams { TeamID pgtype.Int8, Limit int32, Offset int32 }` | `[]User`, `error` |
| `UpdateUser` | Update | Updates the details of a specific user (partial updates supported). | `ctx context.Context`,`arg UpdateUserParams { Name pgtype.Text, TeamID pgtype.Int8, Availability NullAvailabilityStatus, ID int64 }` | `User`, `error` |
| `DeleteUser` | Delete | Deletes a user from the database by their ID. | `ctx context.Context`,`id int64` | `error` |

skills

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateSkill` | Create (Insert) | Inserts a new skill into the `skills` table. | `ctx context.Context`, `arg CreateSkillParams { SkillName string, IsVerified bool }` | `Skill`, `error` |
| `CreateManySkills` | Create (Insert) | Inserts multiple skills into the `skills` table using array unnesting. | `ctx context.Context`, `arg CreateManySkillsParams { Column1 []string, Column2 []bool }` | `[]Skill`, `error` |
| `UpsertSkill` | Upsert (Insert/Update) | Inserts a new skill or updates it if it already exists based on `skill_name`. | `ctx context.Context`, `arg UpsertSkillParams { SkillName string, IsVerified bool }` | `Skill`, `error` |
| `CountSkillsByStatus` | Read (Select) | Returns the total number of skills for a given verification status. | `ctx context.Context`, `isVerified bool` | `int64`, `error` |
| `GetSkill` | Read (Select) | Retrieves a single skill by its unique ID. | `ctx context.Context`, `id int64` | `Skill`, `error` |
| `GetSkillByName` | Read (Select) | Retrieves a skill by its name (case-insensitive). | `ctx context.Context`, `lower string` | `Skill`, `error` |
| `ListSkills` | Read (Select) | Retrieves a paginated list of all skills, ordered by ID. | `ctx context.Context`, `arg ListSkillsParams { Limit int32, Offset int32 }` | `[]Skill`, `error` |
| `ListSkillsByNames` | Read (Select) | Retrieves all skills whose names match any in the given list. | `ctx context.Context`, `dollar_1 []string` | `[]Skill`, `error` |
| `ListSkillsByStatus` | Read (Select) | Retrieves a paginated list of skills based on their verification status. | `ctx context.Context`, `arg ListSkillsByStatusParams { IsVerified bool, Limit int32, Offset int32 }` | `[]Skill`, `error` |
| `UpdateSkill` | Update | Updates the name of a specific skill. | `ctx context.Context`, `arg UpdateSkillParams { ID int64, SkillName string }` | `Skill`, `error` |
| `UpdateSkillVerification` | Update | Updates the `is_verified` status of a skill. | `ctx context.Context`, `arg UpdateSkillVerificationParams { ID int64, IsVerified bool }` | `Skill`, `error` |
| `DeleteSkill` | Delete | Deletes a skill from the database by its ID. | `ctx context.Context`, `id int64` | `error` |

projects

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CountProjects` | Read (Select) | Returns the total number of projects. | `ctx context.Context` | `int64`, `error` |
| `CreateProject` | Create (Insert) | Inserts a new project into the `projects` table. | `ctx context.Context`, `arg CreateProjectParams { ProjectName string, TeamID int64, Description pgtype.Text }` | `Project`, `error` |
| `DeleteProject` | Delete | Deletes a project by its ID. | `ctx context.Context`, `id int64` | `error` |
| `DeleteProjectByTeam` | Delete | Deletes a project by its ID, only if it belongs to the specified team. | `ctx context.Context`, `arg DeleteProjectByTeamParams { ID int64, TeamID int64 }` | `error` |
| `GetProject` | Read (Select) | Retrieves a single project by its ID. | `ctx context.Context`, `id int64` | `Project`, `error` |
| `GetProjectByIDAndTeam` | Read (Select) | Retrieves a project by ID, only if it belongs to the specified team. | `ctx context.Context`, `arg GetProjectByIDAndTeamParams { ID int64, TeamID int64 }` | `Project`, `error` |
| `ListProjects` | Read (Select) | Retrieves a paginated list of all projects ordered by ID. | `ctx context.Context`, `arg ListProjectsParams { Limit int32, Offset int32 }` | `[]Project`, `error` |
| `ListProjectsByTeam` | Read (Select) | Retrieves paginated list of projects for a specific team. | `ctx context.Context`, `arg ListProjectsByTeamParams { TeamID int64, Limit int32, Offset int32 }` | `[]Project`, `error` |
| `UpdateProject` | Update | Updates a project's name and/or description; supports partial updates via COALESCE. | `ctx context.Context`, `arg UpdateProjectParams { ID int64, TeamID int64, ProjectName string, Description pgtype.Text }` | `Project`, `error` |

user_skills

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `AddSkillToUser` | Create (Insert) | Adds a skill to a user with a specified proficiency. | `ctx context.Context`,`arg AddSkillToUserParams { UserID int64, SkillID int64, Proficiency ProficiencyLevel }` | `UserSkill`, `error` |
| `GetSkillsForUser` | Read (Select) | Retrieves all skills and proficiency levels for a specific user. | `ctx context.Context`,`userID int64` | `[]GetSkillsForUserRow`, `error` |
| `GetUsersWithSkill` | Read (Select) | Retrieves all users with a specific skill and their proficiency. | `ctx context.Context`,`skillID int64` | `[]GetUsersWithSkillRow`, `error` |
| `UpdateUserSkillProficiency` | Update | Updates a user's proficiency level for a skill. | `ctx context.Context`,`arg UpdateUserSkillProficiencyParams { UserID, SkillID, Proficiency }` | `UserSkill`, `error` |
| `RemoveSkillFromUser` | Delete | Removes a specific skill from a user. | `ctx context.Context`,`arg RemoveSkillFromUserParams { UserID int64, SkillID int64 }` | `error` |

skills_alias

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateSkillAlias` | Create (Insert) | Creates a new alias and links it to a canonical skill. | `ctx context.Context`,`arg CreateSkillAliasParams { AliasName string, SkillID int64 }` | `SkillAlias`, `error` |
| `GetSkillAlias` | Read (Select) | Retrieves a specific alias by name. | `ctx context.Context`,`aliasName string` | `SkillAlias`, `error` |
| `ListAliasesForSkill` | Read (Select) | Retrieves all aliases associated with a specific skill. | `ctx context.Context`,`skillID int64` | `[]SkillAlias`, `error` |
| `ListSkillAliases` | Read (Select) | Lists all aliases (paginated). | `ctx context.Context`,`ListSkillAliasesParams { Limit int32, Offset int32 }` | `[]SkillAlias`, `error` |
| `UpdateSkillAlias` | Update | Reassigns an alias to a different skill. | `ctx context.Context`,`UpdateSkillAliasParams { SkillID int64, AliasName string }` | `SkillAlias`, `error` |
| `DeleteSkillAlias` | Delete | Deletes an alias by name. | `ctx context.Context`,`aliasName string` | `error` |
| `GetAllSkillAliases` | Read (Select) | Retrieves all skill aliases along with their canonical skill names. | `ctx context.Context` | `[]GetAllSkillAliasesRow`, `error` |

invitations

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `CreateInvitation` | Create (Insert) | Inserts a new invitation into the `invitations` table. | `ctx context.Context`,`arg CreateInvitationParams { Email string, InvitationToken string, RoleToInvite UserRole, InviterID int64, ExpiresAt pgtype.Timestamp, TeamID pgtype.Int8 }` | `Invitation`, `error` |
| `CountInvitations` | Read (Select) | Returns the total count of all invitations in the database. | `ctx context.Context` | `int64`, `error` |
| `CountInvitationsByInviter` | Read (Select) | Returns the total count of invitations sent by a specific inviter. | `ctx context.Context`, `inviterID int64` | `int64`, `error` |
| `GetExpiredPendingInvitations` | Read (Select) | Retrieves all **pending** invitations that have **expired**. | `ctx context.Context` | `[]Invitation`, `error` |
| `GetInvitationByEmail` | Read (Select) | Retrieves a **pending** invitation for a given email to prevent duplicates. | `ctx context.Context`, `email string` | `Invitation`, `error` |
| `GetInvitationByToken` | Read (Select) | Fetches a **valid, non-expired** pending invitation using the token. | `ctx context.Context`, `invitationToken string` | `Invitation`, `error` |
| `ListInvitations` | Read (Select) | Retrieves a paginated list of all invitations, ordered by creation date. | `ctx context.Context`,`arg ListInvitationsParams { Limit int32, Offset int32 }` | `[]Invitation`, `error` |
| `ListInvitationsByInviter` | Read (Select) | Retrieves a paginated list of invitations sent by a specific inviter. | `ctx context.Context`,`arg ListInvitationsByInviterParams { InviterID int64, Limit int32, Offset int32 }` | `[]Invitation`, `error` |
| `ListInvitationsWithInviter` | Read (Select) | Retrieves invitations with inviter’s name and email by joining with the `users` table. | `ctx context.Context`,`arg ListInvitationsWithInviterParams { Limit int32, Offset int32 }` | `[]ListInvitationsWithInviterRow`, `error` |
| `UpdateInvitationStatus` | Update | Updates the status (e.g., to `'accepted'`, `'expired'`, or `'revoked'`) of an invitation. | `ctx context.Context`,`arg UpdateInvitationStatusParams { ID int64, Status string }` | `Invitation`, `error` |
| `DeleteInvitation` | Delete | Deletes a pending invitation by its ID. | `ctx context.Context`, `id int64` | `error` |

helper functions

| Function Name | Operation Type | Description | Arguments | Returns |
| --- | --- | --- | --- | --- |
| `createRandomTeam` | Create (Insert) | Creates a random team without a manager for basic test cases. | `t *testing.T` | `Team` |
| `createRandomTeamWithManager` | Create (Insert) | Creates a random team with a manager user. | `t *testing.T` | `Team`, `User` |
| `createRandomSkill` | Create (Insert) | Creates a new skill with `is_verified = false`. | `t *testing.T` | `Skill` |
| `createRandomProject` | Create (Insert) | Creates a random project with a random name. | `t *testing.T` | `Project` |
| `createRandomUser` | Create (Insert) | Creates a user with a hashed password and random team. | `t *testing.T` | `User`, `string (plaintext password)` |
| `createRandomTask` | Create (Insert) | Creates a task tied to a project and assignee. | `t *testing.T` | `Task` |
| `createRandomUserSkill` | Create (Insert) | Links a random skill to a user with a random proficiency. | `t *testing.T` | `UserSkill` |
| `createRandomTaskSkill` | Create (Insert) | Adds a required skill to a task (many-to-many). | `t *testing.T` | `Task`, `Skill`, `TaskRequiredSkill` |
| `createRandomSkillAlias` | Create (Insert) | Creates an alias for an existing skill. | `t *testing.T` | `SkillAlias` |
| `createRandomInvitation` | Create (Insert) | Creates a random invitation with a token and inviter user (status defaults to pending). | `t *testing.T` | `Invitation` |