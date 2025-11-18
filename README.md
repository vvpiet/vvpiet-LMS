# Engineering Faculty Feedback (Student-facing)

Simple Flask app to collect student feedback for engineering faculty with SQLite database.

Quick start (Windows PowerShell):

```powershell
cd "C:\Users\ho\Desktop\Feedback"
python -m venv venv; .\venv\Scripts\Activate
pip install -r requirements.txt
# (optional) set a custom DB: $env:DATABASE_URL = 'sqlite:///C:/path/to/feedback.db'
python app.py
```

Open http://127.0.0.1:5000/ in your browser to submit feedback. Admin view at `/admin`.

Notes:
- Uses SQLite by default and creates `feedback.db` in the project folder.
- This is a minimal example intended for demonstration and local use.
