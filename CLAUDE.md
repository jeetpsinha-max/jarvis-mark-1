# JARVIS

Desktop voice assistant in Python: wake word, speech, face authentication, phone integration, OS automation, Groq and Gemini routing. Python 3.10+. Entry points: `run.py` (runner) and `main.py`; the web UI is in `ui/`. See `PROJECT_STRUCTURE.md` for the intended layout (the repo root has drifted from it).

## Commands
- Install: `pip install -r requirements.txt` (or `install.bat` on Windows)
- Config: copy `.env.example` to `.env` and set `GEMINI_API_KEY`
- Tests: `tests/test_api.py` (unittest + FastAPI TestClient). Not yet verified to pass; run `python -m unittest tests.test_api` and report the result before relying on it.

## Rules
- This is a PUBLIC repo. Never commit `.env`, API keys, databases (`*.db`), memory or history JSON, face data, or anything with real contacts or messages.
- Already tracked and should be removed from git and added to `.gitignore`: `jarvis.db`, `jarvis_memory.db`, `jarvis_knowledge.db`, `command_history.json`, `jarvis_long_term_memory.json`, `adaptive_memory.json`, `face_auth_config.json`, the `jarvis_video_session_*.json` file, and `__pycache__/`. Ask before removing them.
- Ask before changing anything in face or fingerprint authentication, or any code that sends messages or runs OS commands.
- Voice and automation commands act on a real computer. Prefer dry-run or confirmation steps for anything destructive.

## Workflow
- Make one change at a time; run the test above after each.
- Delete or move scratch files (`a.py`, `test_error*.py`) only when asked.
- For a new project or any multi-file feature, use the `spec-first` skill before writing code. Before calling work done, use the `fresh-eyes-review` skill. Skip both for one-sentence changes.
