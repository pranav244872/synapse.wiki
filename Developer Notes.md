# Developer Notes

1. ML recommendation is a seperate, small Python web service → which may potentially include pdf reader from the resume or task description
    
    The main GO application will then talk to this python service over a API (Flask or FastAPI)
    
    **Collaborative Filter (”Wisdom of the Crowd”) :** (surprise python package)
    
    - "Engineers who successfully completed `Task A` and `Task B` also tended to succeed on `Task C`."
    - So, if a new task looks like `Task C`, and Engineer Sarah has a history of completing tasks like `A` and `B`, the system will recommend her for the new task, even if the skills don't seem like a perfect match on paper.
    
    ### Implementation with `surprise`
    
    1. **Prepare the Data:** `surprise` needs data in a specific format: `(user, item, rating)`. In your case:
        - **user:** The `assignee_id` from the `tasks` table.
        - **item:** The `id` from the `tasks` table.
        - **rating:** This is the creative part! You don't have an explicit rating. You can create one. A simple starting point: give a rating of **`1.0`** to every task that has been `completed` (i.e., `status = 'done'`). This tells the model "this user successfully interacted with this item."
    2. **Train the Model:** You'll periodically run a background job (as you outlined in your plan!) to train a model on the entire history of completed tasks.
        - Load all `(assignee_id, task_id, 1.0)` triplets from your database.
        - Use `surprise` to train a model like **SVD** (Singular Value Decomposition), which is a popular and powerful algorithm for this.
        - Save the trained model to a file.
    3. **Make Predictions:** Your live recommender service will load this pre-trained model. When asked for a recommendation for a new `task_id`, it will ask the model to "predict" a rating for every single user for that task. The users with the highest predicted ratings are your recommendations.
    4. Note that unverified skills will contribute less to the reccomendation engine than verified skills
    
    This will be a seperate docker container
    
- The responsibility for adding new aliases should belong to the organization using the tool,
    
    The best approach is to build a "Manage Skills" page within Synapse that is accessible to users with an admin or manager role. This page becomes the control center for your skill taxonomy.
    
    Here’s the workflow:
    
    1. **Capture:** Your `ProcessNewTask`  and OnboardNewUsersWithSkills transaction automatically captures new, unrecognized terms (like "k8s" or "postgres15") and saves them in the `skills` table with `is_verified = false`.
    2. **Review:** The admin navigates to the "Manage Skills" page. This page displays a list of all unverified skills (i.e., `SELECT * FROM skills WHERE is_verified = false`).
    3. **Decide:** For each unverified skill, the admin has two simple actions:
        - **Approve as New Skill:** If the term (e.g., "gRPC") is a legitimate new skill, the admin clicks "Approve".
            - **Backend Logic:** This triggers a call to your `UpdateSkillVerification` function to set `is_verified = true` for that skill.
        - **Map as Alias:** If the term (e.g., "k8s") is an alias for an existing skill, the admin clicks "Map as Alias". A search box appears, they type "Kubernetes", select it, and save.
            - **Backend Logic:** This triggers a transaction that calls `CreateSkillAlias` to link "k8s" to the ID for "Kubernetes" and then calls `DeleteSkill` to remove the now-redundant "k8s" entry from the `skills` table.
- Need to figure out what new multistep transactions are to be added
- Organize code