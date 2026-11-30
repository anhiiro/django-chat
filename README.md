# djangoChat

A realtime chat app I built back when I was a student, using Django Channels, Redis and a lot of Stack Overflow.

It started in early 2023 as "let me learn WebSockets" and ended as "okay, it sends messages, I'm done". It was never meant to be a product, and it still isn't.

## A confession

For a long time this repo had its `db.sqlite3`, `__pycache__` folders (for two different Python versions, no less), the `.idea` folder and some profile pictures committed in it. Every one of those is a "what was I thinking" moment.

The 30/11/2026 update is just a cleanup:

- removed the files that should never have been pushed, and added a proper `.gitignore`
- moved the `SECRET_KEY`, `DEBUG` and Redis host into environment variables
- re-encoded `requirements.txt`, which was saved as UTF-16 (pip was not amused)
- rewrote this README, which used to be a single line

I haven't touched the app logic. It works the way it worked back then, bugs included.

## What it does

- Sign up / log in
- Friend requests and a friend list
- One-to-one chat rooms, with realtime messages over WebSocket
- Basic search
- User profile with an avatar

## Stack

Python 3.12, Django 6, Django Channels + Daphne, Redis (channel layer), SQLite, plain HTML/CSS/JS.

## Running it (if you really want to)

You need Python 3.12+ and a Redis server on `localhost:6379`.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python manage.py migrate
python manage.py createsuperuser   # optional
python manage.py runserver
```

Config lives in a git-ignored `.env` file: copy [.env.example](.env.example) to `.env` and tweak it. Real environment variables take priority. Available settings:

| Variable            | Default                               |
| ------------------- | ------------------------------------- |
| `DJANGO_SECRET_KEY` | an obviously-fake dev key             |
| `DJANGO_DEBUG`      | `1`                                   |
| `REDIS_HOST`        | `127.0.0.1`                           |
| `REDIS_PORT`        | `6379`                                |

## Layout

```
djangochat/   project settings, ASGI/WSGI, root urls
authenticate/ login / signup
user/         custom user model
friends/      friend list and requests
chatroom/     rooms, messages, WebSocket consumers
templates/    HTML
static/       CSS, JS, images
```

## Status

Archived in spirit. The old secret key that lived in `settings.py` was only ever a dev key, but it is retired anyway.
