# Database Schema Documentation

[https://dbdiagram.io/d/687a6830f413ba3508958cb8](https://dbdiagram.io/d/687a6830f413ba3508958cb8)

# 📄 Synapse – Database Schema Documentation

This document describes the PostgreSQL database schema that powers **Synapse**, a collaborative talent and task management platform. The schema is structured to support real-time collaboration, skill-based task assignment, and organizational visibility through teams and roles.

Use [dbdiagram.io](https://dbdiagram.io/d/687a6830f413ba3508958cb8) to explore the full schema visually.

---

## 🧠 Core Schema Domains

The schema supports two primary domains in Synapse:

### 🧑‍💻 Talent & Organization

- **`teams`**: Represents functional or organizational teams within Synapse. Each team has a manager.
- **`users`**: Represents all talent on the platform. Tracks availability, team, and role-based permissions.
- **`skills`**: A canonical list of technical and non-technical skills used across the platform.
- **`skill_aliases`**: Normalizes alternate terms (e.g., “JS” or “TypeScript”) to canonical skills.
- **`user_skills`**: A mapping of user skills and their proficiency levels for accurate task matching.
- **`invitations`**: Used to invite users to join Synapse with role pre-assignment and expiration tracking.

### 📋 Work & Task Management

- **`projects`**: Logical containers for related tasks. Useful for filtering and grouping workstreams.
- **`tasks`**: The core unit of execution in Synapse. Each task can be prioritized, assigned, and tracked.
- **`task_required_skills`**: Lists the specific skills needed to complete a given task, typically derived using NLP.

---

## 🧾 Enum Types for Data Integrity

Synapse uses `ENUM` types for consistency and validation across common status and classification fields:

| Enum Type | Values | Description |
| --- | --- | --- |
| `availability_status` | `available`, `busy` | Controls whether users are eligible for task assignment |
| `task_status` | `open`, `in_progress`, `done` | Tracks where a task is in its lifecycle |
| `task_priority` | `low`, `medium`, `high`, `critical` | Indicates task urgency |
| `proficiency_level` | `beginner`, `intermediate`, `expert` | Used in task-skill matching and LLM extraction |
| `user_role` | `admin`, `manager`, `engineer` | Controls access level and permissions in Synapse |

---

## 🔗 Relationships & Data Behavior

Foreign keys and cascade rules ensure that data remains consistent and connected across Synapse’s schema:

| From → To | Rule | Description |
| --- | --- | --- |
| `users.team_id → teams.id` | `SET NULL` | Users retain data if team is deleted |
| `teams.manager_id → users.id` | `SET NULL` | Teams survive if their manager is removed |
| `tasks.project_id → projects.id` | `CASCADE` | Deleting a project removes its tasks |
| `tasks.assignee_id → users.id` | `SET NULL` | Tasks become unassigned if user is deleted |
| `user_skills.user_id → users.id` | `CASCADE` | Deletes associated skills if user is deleted |
| `user_skills.skill_id → skills.id` | `CASCADE` | Removes skill links if skill is deleted |
| `task_required_skills.task_id → tasks.id` | `CASCADE` | Deletes skill requirements with the task |
| `task_required_skills.skill_id → skills.id` | `CASCADE` | Cleans up if skill is removed from Synapse |
| `skill_aliases.skill_id → skills.id` | `CASCADE` | Removes alias mappings if a skill is deleted |
| `invitations.inviter_id → users.id` | `CASCADE` | Deletes invites if the sender is removed |

---

## 📦 Table Descriptions

### `teams`

- `id`: Primary key
- `team_name`: Unique name of the team
- `manager_id`: Points to the team lead (`users.id`)

> Organizes users for filtering, reporting, and assignment workflows.
> 

---

### `users`

- `id`: Primary key
- `name`, `email`, `password_hash`
- `role`: From `user_role` enum
- `availability`: From `availability_status` enum
- `team_id`: Optional team association

> Represents a Synapse user, including their team and access role.
> 

---

### `skills`

- `id`: Primary key
- `skill_name`: Canonical name (e.g., "PostgreSQL", "React Hooks")
- `is_verified`: Whether it’s approved by an admin or ML engine

> Centralized skill list for all extraction and normalization workflows.
> 

---

### `skill_aliases`

- `alias_name`: Primary key (e.g., "Golang")
- `skill_id`: Foreign key to `skills`

> Handles fuzzy matching and NLP synonym normalization.
> 

---

### `user_skills`

- `user_id`, `skill_id`: Composite primary key
- `proficiency`: From `proficiency_level` enum

> Models a user’s expertise, used for task matching and filtering.
> 

---

### `projects`

- `id`: Primary key
- `project_name`: Required field

> Project context for grouping and tracking tasks.
> 

---

### `tasks`

- `id`: Primary key
- `project_id`: Required FK
- `title`, `description`
- `status`: Task progress state
- `priority`: Urgency of task
- `assignee_id`: Optional user assignment
- `created_at`, `completed_at`

> Core entity in Synapse used for task execution and reporting.
> 

---

### `task_required_skills`

- `task_id`, `skill_id`: Composite primary key

> Defines the required skills for a task, typically extracted via LLM.
> 

---

### `invitations`

- `id`: Primary key
- `email`, `invitation_token`: Unique fields
- `role_to_invite`: From `user_role` enum
- `inviter_id`: Who sent the invitation
- `status`: Pending, accepted, or expired
- `created_at`, `expires_at`

> Handles user invitations, roles, and lifecycle management.
> 

---