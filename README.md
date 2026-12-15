# InsultHub

A multilingual community web application exploring humour, language and user interactions.

**Portfolio project by Ouma Leduc · AI-assisted development**

[Live prototype](https://oumaleduc.pythonanywhere.com/) · [Professional portfolio](https://ouma-portfolio.pages.dev)

> Content notice: the original prototype contains strong language and is intended for adults.

## Features

- Language discovery pages and illustrative rankings.
- User registration, authentication and community posts.
- Comments and likes backed by relational models.
- Author-restricted post editing and POST-only like actions in this showcase.

## Architecture

Django handles URL routing, views, forms, authentication and database access. HTML templates and CSS provide the interface. SQLite stores local demonstration data; no production user database is needed.

| Component | Purpose |
| --- | --- |
| `mysite/` | Project configuration and routing |
| `blog/` | Application views, models, forms, templates and migrations |
| `manage.py` | Django management commands |
| `requirements.txt` | Local dependencies |

## Run locally

Requires Python 3.10 or later (a maintained Python version is recommended).

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export DJANGO_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(50))')"
export DJANGO_DEBUG=1
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser. Use fictional demonstration accounts only.

## Scope and limitations

This repository is a local showcase, not a production deployment configuration. Rankings should not be interpreted as measured usage statistics. The original hosted application is separate from this copy. This clean-history showcase excludes the original database and an illustration with unverified redistribution rights. The contact form is a client-side simulation and sends no email. The predecessor copy was tested locally; this exact snapshot has not received a full security audit or end-to-end runtime validation.

Interface icons: Bootstrap Icons (MIT license; https://github.com/twbs/icons).

My contribution includes the concept, interface, functional implementation and iteration with AI assistance.
