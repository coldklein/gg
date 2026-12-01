NEXORA — Student Hub (RAG + SQL AI Search)

Run:
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Use Live Server to open index.html (or deploy the folder to a static host).

AI connection:
1. Open AI Search in the sidebar.
2. Paste your Ollama-compatible server base URL (the link only; do not add /api/chat).
3. Press Connect, then ask a question.
4. The app expects /api/tags and /api/chat endpoints. The model name is set to qwen3:8b in index.html; change MODEL in NEXORA_AI if your server uses another model.

How search works:
- RAG retrieves relevant saved notes, tasks and goals from this browser.
- SQL creates a temporary SQLite copy of tasks, notes and goals and runs a model-generated, read-only SELECT query.
- The retrieved context and SQL results are sent to your connected AI endpoint for the final answer.
- No AI model is bundled or hosted inside this app. Your server must be running and reachable.
- Browser requests may require CORS to allow the website origin.
- Your workspace data stays in this browser's localStorage; the SQL database is rebuilt for each search.
