# Project

# 🧠 Synapse – Smart Task & Skill Matching Platform

**One-liner:**

An intelligent project management tool that automatically recommends the best-fit engineers for tasks based on skills, experience, and availability—powered by machine learning and real-time collaboration.

---

### ✅ Core Goals

- Automate task assignment using skill and performance-based recommendations.
- Eliminate manual bottlenecks in project management with ML-driven decision support.

---

### 🧩 MVP Features

### 🔐 User Onboarding

- Engineers are added via a form + resume upload.
- Gemini API extracts and normalizes skills + proficiency levels.
- Parsed skills are stored in PostgreSQL; unknown ones are added as `unverified`.

### 📝 Task Creation

- Tasks include title + description.
- Gemini API extracts required skills via NLP.
- Skills are normalized and linked to the task.

### 🤖 ML-Based Recommendations

- A Python microservice (using `surprise`) generates top engineer suggestions for each task.
- **Hybrid Recommendation Engine**:
    - *Content-Based Filtering*: Matches required task skills to user profiles.
    - *Collaborative Filtering*: Suggests users based on past task performance patterns.
- The Go backend queries this model for real-time recommendations.

### 🔄 Task Assignment Workflow

- Assigning a task:
    - Sets task status to `in_progress`
    - Marks engineer as `busy`
    - All updates run as a PostgreSQL transaction (`sqlc` + `pgx`)

### ✅ Task Completion Flow

- Marks task as `done` with a timestamp.
- Restores engineer’s availability to `available`.
- Logs completion for future model retraining.

---

### ⚙️ Tech Stack

| Component | Tech |
| --- | --- |
| Backend | Go + Gin |
| Database | PostgreSQL + `sqlc` + `pgx` (type-safe queries, transactional logic) |
| ML Recommender | Python + `surprise` (`SVD`) |
| NLP + Skill Extraction | Gemini API |
| Realtime Updates | Event-driven architecture (planned) |

---

[Developer Notes Developer Notes](https://github.com/pranav244872/synapse/wiki/Developer%20Notes.md-Developer%20Notes)

[Database Schema Documentation Database Schema Documentation](https://github.com/pranav244872/synapse/wiki/Database%20Schema%20Documentation.md-Database%20Schema%20Documentation)

[Basic CRUD Basic CRUD](https://github.com/pranav244872/synapse/wiki/Basic%20CRUD.md-Basic%20CRUD)

[Utils Package Utils Package](https://github.com/pranav244872/synapse/wiki/Utils%20Package.md-Utils%20Package)

[LLM package LLM package](https://github.com/pranav244872/synapse/wiki/LLM%20package.md-LLM%20package)

[Multi-table Transactions Multi-table Transactions](https://github.com/pranav244872/synapse/wiki/Multi-table%20Transactions.md-Multi-table%20Transactions)

[Config Package Config Package](https://github.com/pranav244872/synapse/wiki/Config%20Package.md-Config%20Package)

[JWT Package JWT Package](https://github.com/pranav244872/synapse/wiki/JWT%20Package.md-JWT%20Package)

[admin Tools admin Tools](https://github.com/pranav244872/synapse/wiki/admin%20Tools.md-admin%20Tools)

[API Documentation API Documentation](https://github.com/pranav244872/synapse/wiki/API%20Documentation.md-API%20Documentation)
