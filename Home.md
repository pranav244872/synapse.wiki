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

[Developer Notes](Developer%20Notes%20238d3f155a0d80f7979cec9078df8316.md)

[Database Schema Documentation](Database%20Schema%20Documentation%20234d3f155a0d80449b76dd39d5e41403.md)

[Basic CRUD](Basic%20CRUD%20236d3f155a0d80659066c8eb5016f8f0.md)

[Utils Package](Utils%20Package%2023fd3f155a0d801389ffff1747a36e58.md)

[LLM package](LLM%20package%20238d3f155a0d8073ba1cc2cea4270825.md)

[Multi-table Transactions](Multi-table%20Transactions%20236d3f155a0d80fc9626e74be22dbaf5.md)

[Config Package](Config%20Package%20240d3f155a0d807b853ec330bfa7ddaa.md)

[JWT Package](JWT%20Package%20240d3f155a0d80a59f90f2926d45bff6.md)

[admin Tools](admin%20Tools%20240d3f155a0d80788fb7cb325cd4f200.md)

[API Documentation](API%20Documentation%20240d3f155a0d80659ac8c14d56766df8.md)