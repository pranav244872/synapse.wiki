<h1>🧠 Synapse – Smart Task &amp; Skill Matching Platform</h1>
<p>An intelligent project management tool that automatically recommends the best-fit engineers for tasks based on skills, experience, and availability—powered by machine learning and real-time collaboration.</p>
<hr>
<h3>✅ Core Goals</h3>
<ul>
<li>Automate task assignment using skill and performance-based recommendations.</li>
<li>Eliminate manual bottlenecks in project management with ML-driven decision support.</li>
</ul>
<hr>
<h3>🧩 MVP Features</h3>
<h3>🔐 User Onboarding</h3>
<ul>
<li>Engineers are added via a form + resume upload.</li>
<li>Gemini API extracts and normalizes skills + proficiency levels.</li>
<li>Parsed skills are stored in PostgreSQL; unknown ones are added as <code>unverified</code>.</li>
</ul>
<h3>📝 Task Creation</h3>
<ul>
<li>Tasks include title + description.</li>
<li>Gemini API extracts required skills via NLP.</li>
<li>Skills are normalized and linked to the task.</li>
</ul>
<h3>🤖 ML-Based Recommendations</h3>
<ul>
<li>A Python microservice (using <code>surprise</code>) generates top engineer suggestions for each task.</li>
<li><strong>Hybrid Recommendation Engine</strong>:
<ul>
<li><em>Content-Based Filtering</em>: Matches required task skills to user profiles.</li>
<li><em>Collaborative Filtering</em>: Suggests users based on past task performance patterns.</li>
</ul>
</li>
<li>The Go backend queries this model for real-time recommendations.</li>
</ul>
<h3>🔄 Task Assignment Workflow</h3>
<ul>
<li>Assigning a task:
<ul>
<li>Sets task status to <code>in_progress</code></li>
<li>Marks engineer as <code>busy</code></li>
<li>All updates run as a PostgreSQL transaction (<code>sqlc</code> + <code>pgx</code>)</li>
</ul>
</li>
</ul>
<h3>✅ Task Completion Flow</h3>
<ul>
<li>Marks task as <code>done</code> with a timestamp.</li>
<li>Restores engineer’s availability to <code>available</code>.</li>
<li>Logs completion for future model retraining.</li>
</ul>
<hr>
<h3>⚙️ Tech Stack</h3>

Component | Tech
-- | --
Backend | Go + Gin
Database | PostgreSQL + sqlc + pgx (type-safe queries, transactional logic)
ML Recommender | Python + surprise (SVD)
NLP + Skill Extraction | Gemini API
Realtime Updates | Event-driven architecture (planned)