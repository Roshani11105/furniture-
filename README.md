# Furniture Marketplace - Internship Starter

This is a minimal Flask-based starter project implementing the database schema you provided for a furniture marketplace.

Quick start (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
setx FLASK_APP run.py
setx FLASK_ENV development
# Optionally set a secret key
setx SECRET_KEY "replace_with_a_secret"
python run.py
```

Default DB: SQLite file `app.db` in the project folder.

APIs:
- POST `/auth/register` - register user
- POST `/auth/login` - login, returns JWT
- GET `/categories` - list categories
- POST `/items` - create a furniture item (auth)
- POST `/feedback` - submit feedback (auth)
- POST `/complaint` - submit complaint (auth)

Next steps:
- Run migrations with `flask db init && flask db migrate && flask db upgrade` (if Flask-Migrate installed)
- Build a frontend or integrate with mobile app clients.
