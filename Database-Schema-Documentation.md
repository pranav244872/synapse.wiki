<p><a href="https://dbdiagram.io/d/687a6830f413ba3508958cb8">https://dbdiagram.io/d/687a6830f413ba3508958cb8</a></p>
<h1>📄 Synapse – Database Schema Documentation</h1>
<p>This document describes the <strong>PostgreSQL database schema</strong> powering <strong>Synapse</strong>, a collaborative talent and task management platform. It supports real-time collaboration, skill-based task assignment, structured teams, and granular user roles.</p>
<p>➡️ <a href="https://dbdiagram.io/d/687a6830f413ba3508958cb8">Explore visually on dbdiagram.io</a></p>
<hr>
<h2>🧠 Core Schema Domains</h2>
<h3>🧑‍💻 Talent &amp; Organization</h3>
<ul>
<li><strong><code>teams</code></strong>: Represents organizational units. Each team has a unique name and a designated manager (optional).</li>
<li><strong><code>users</code></strong>: All platform users. Tracks team membership, availability, and access role.</li>
<li><strong><code>skills</code></strong>: Canonical list of approved platform-wide skills.</li>
<li><strong><code>skill_aliases</code></strong>: Maps alternative names or abbreviations to canonical skills.</li>
<li><strong><code>user_skills</code></strong>: Captures user proficiency in various skills using a normalized structure.</li>
<li><strong><code>invitations</code></strong>: Handles onboarding via email, role assignment, and optional team association.</li>
</ul>
<h3>📋 Work &amp; Task Management</h3>
<ul>
<li><strong><code>projects</code></strong>: Logical containers for related tasks, now explicitly tied to teams.</li>
<li><strong><code>tasks</code></strong>: Core execution unit. Tasks belong to a project and can be assigned to users.</li>
<li><strong><code>task_required_skills</code></strong>: Defines what skills are necessary to complete a task.</li>
</ul>
<hr>
<h2>🧾 Enum Types for Data Integrity</h2>

Enum Type | Values | Description
-- | -- | --
availability_status | available, busy | Determines if a user is eligible for task assignment
task_status | open, in_progress, done | Tracks task progress
task_priority | low, medium, high, critical | Reflects urgency or importance
proficiency_level | beginner, intermediate, expert | Represents user expertise
user_role | admin, manager, engineer | Defines access levels and platform permissions


<!-- notionvc: 323f6d6c-07d7-4b20-8ba8-acc0af140143 -->https://dbdiagram.io/d/687a6830f413ba3508958cb8

# 📄 Synapse – Database Schema Documentation

This document describes the **PostgreSQL database schema** powering **Synapse**, a collaborative talent and task management platform. It supports real-time collaboration, skill-based task assignment, structured teams, and granular user roles.

➡️ [[Explore visually on dbdiagram.io](https://dbdiagram.io/d/687a6830f413ba3508958cb8)](https://dbdiagram.io/d/687a6830f413ba3508958cb8)

---

## 🧠 Core Schema Domains

### 🧑‍💻 Talent & Organization

- **`teams`**: Represents organizational units. Each team has a unique name and a designated manager (optional).
- **`users`**: All platform users. Tracks team membership, availability, and access role.
- **`skills`**: Canonical list of approved platform-wide skills.
- **`skill_aliases`**: Maps alternative names or abbreviations to canonical skills.
- **`user_skills`**: Captures user proficiency in various skills using a normalized structure.
- **`invitations`**: Handles onboarding via email, role assignment, and optional team association.

### 📋 Work & Task Management

- **`projects`**: Logical containers for related tasks, now explicitly tied to teams.
- **`tasks`**: Core execution unit. Tasks belong to a project and can be assigned to users.
- **`task_required_skills`**: Defines what skills are necessary to complete a task.

---

## 🧾 Enum Types for Data Integrity

| Enum Type | Values | Description |
| --- | --- | --- |
| `availability_status` | `available`, `busy` | Determines if a user is eligible for task assignment |
| `task_status` | `open`, `in_progress`, `done` | Tracks task progress |
| `task_priority` | `low`, `medium`, `high`, `critical` | Reflects urgency or importance |
| `proficiency_level` | `beginner`, `intermediate`, `expert` | Represents user expertise |
| `user_role` | `admin`, `manager`, `engineer` | Defines access levels and platform permissions |

---

## 🔗 Relationships & Data Behavior

| From → To | Rule | Description |
| --- | --- | --- |
| `users.team_id → teams.id` | `SET NULL` | User remains, team reference cleared |
| `teams.manager_id → users.id` | `SET NULL` | Team remains, manager reference cleared |
| `projects.team_id → teams.id` | `CASCADE` | **New**: Deleting a team removes its projects |
| `tasks.project_id → projects.id` | `CASCADE` | Deleting a project removes its tasks |
| `tasks.assignee_id → users.id` | `SET NULL` | Unassigns task if user is deleted |
| `user_skills.user_id → users.id` | `CASCADE` | Deletes skill mappings for removed users |
| `user_skills.skill_id → skills.id` | `CASCADE` | Deletes mappings if skill is removed |
| `task_required_skills.task_id → tasks.id` | `CASCADE` | Skill requirements removed with the task |
| `task_required_skills.skill_id → skills.id` | `CASCADE` | Removed if skill is deleted |
| `skill_aliases.skill_id → skills.id` | `CASCADE` | Alias removed if canonical skill is deleted |
| `invitations.inviter_id → users.id` | `CASCADE` | Deletes invite if inviter is removed |
| `invitations.team_id → teams.id` | `SET NULL` | **New**: Invitations can be optionally linked to teams |

---

## 📦 Table Descriptions

### `teams`

- `id`: Primary key
- `team_name`: Unique, required
- `manager_id`: Points to `users.id`, optional

> Organizes users and projects. Now required for projects and optionally linked to invitations.
> 

---

### `users`

- `id`: Primary key
- `name`, `email`, `password_hash`
- `role`: From `user_role`, default = `engineer`
- `availability`: From `availability_status`, default = `available`
- `team_id`: Optional reference to `teams.id`

> Users are core entities with assigned roles, skills, and team associations.
> 

---

### `skills`

- `id`: Primary key
- `skill_name`: Unique, canonical skill name
- `is_verified`: Boolean, default = `false`

> Canonical set of skills used across the platform for matching and NLP-driven tagging.
> 

---

### `skill_aliases`

- `alias_name`: Primary key (e.g., “NodeJS”)
- `skill_id`: Foreign key to `skills.id`

> Normalizes skill input by mapping common variants to canonical skills.
> 

---

### `user_skills`

- Composite PK: `user_id`, `skill_id`
- `proficiency`: Enum `proficiency_level`

> Tracks each user’s level of proficiency per skill. Core to the recommendation engine.
> 

---

### `projects`

- `id`: Primary key
- `project_name`: Required
- `team_id`: Required
- `description`: Optional text

> Projects now require a team, ensuring better access control and reporting.
> 

---

### `tasks`

- `id`: Primary key
- `project_id`: Required foreign key
- `title`: Required
- `description`: Optional
- `status`: From `task_status`, default = `open`
- `priority`: From `task_priority`, default = `medium`
- `assignee_id`: Optional reference to `users.id`
- `created_at`: Defaults to `now()`
- `completed_at`: Optional

> Tasks are the atomic unit of work, connected to projects and (optionally) users.
> 

---

### `task_required_skills`

- Composite PK: `task_id`, `skill_id`

> Defines what skills are required for a task. Typically used in recommendation logic.
> 

---

### `invitations`

- `id`: Primary key
- `email`: Required, unique
- `invitation_token`: Required, unique
- `role_to_invite`: Enum `user_role`
- `inviter_id`: Required
- `team_id`: **New**: Optional team association
- `status`: (`pending`, `accepted`, `expired`), default = `pending`
- `created_at`: Default = `now()`
- `expires_at`: Required

> Manages invitation flows and role-based onboarding. Can now enforce team context for invitations.
> 

---

## ✅ Notable Updates from Previous Schema

| Change | Impact |
| --- | --- |
| `projects.team_id` added | Ensures team ownership of work |
| `invitations.team_id` added | Enables team-aware user invites |
| `teams.manager_id` is now unique | Enforces single manager per team |
| Enums and defaults added in schema | Improves consistency and validation |
| Relationship delete behaviors reviewed | Data remains clean and logically connected |