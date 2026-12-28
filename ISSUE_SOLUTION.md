# Issue and Solution

## Error
`ImportError: cannot import name '_request_ctx_stack' from 'flask'` when importing `flask_gravatar`, due to incompatibility with Flask 3.x.

## Solution
Removed `flask_gravatar` dependency and implemented a custom Jinja `gravatar` filter in `main.py` using `hashlib.md5`.

## Additional Fix
Switched `flask_bootstrap.Bootstrap` (old, incompatible templates) to `flask_bootstrap.Bootstrap5` from Bootstrap-Flask.

## Error
`UserWarning: The "bleach" library is not installed, \`cleanify\` function will not be available.` when flask_ckeditor initializes.

## Solution
Installed the `bleach` library and added `bleach==6.4.0` to requirements.txt so the `cleanify` function is available.

## Error
`RuntimeError: Either 'SQLALCHEMY_DATABASE_URI' or 'SQLALCHEMY_BINDS' must be set.` raised at `db.init_app(app)` (main.py:63) because `DATABASE_URL` environment variable was not set, leaving `SQLALCHEMY_DATABASE_URI` as `None`.

## Solution
Added a local SQLite fallback in main.py so the app runs without an external database while still honoring `DATABASE_URL` in production:
```python
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL', 'sqlite:///blog.db')
```

## Error
`RuntimeError: A secret key is required to use CSRF.` when clicking the login button, because `app.config['SECRET_KEY']` was `None` (the `FLASK_KEY` value only existed in `.env`, which is not auto-loaded when running `python main.py`/`gunicorn`).

## Solution
Installed `python-dotenv==1.2.5`, added it to requirements.txt, and called `load_dotenv()` in main.py right after creating the Flask app so the `.env` file is loaded into the environment before `SECRET_KEY` is read:

```python
load_dotenv()
app.config['SECRET_KEY'] = os.environ.get('FLASK_KEY')
```
