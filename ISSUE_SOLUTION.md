# Issue and Solution

## Error
`ImportError: cannot import name '_request_ctx_stack' from 'flask'` when importing `flask_gravatar`, due to incompatibility with Flask 3.x.

## Solution
Removed `flask_gravatar` dependency and implemented a custom Jinja `gravatar` filter in `main.py` using `hashlib.md5`.

## Additional Fix
Switched `flask_bootstrap.Bootstrap` (old, incompatible templates) to `flask_bootstrap.Bootstrap5` from Bootstrap-Flask.
