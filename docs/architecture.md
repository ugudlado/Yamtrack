# Yamtrack: architecture

How Yamtrack is built. Keep it short and current; update it in the PR that changes it. Written from the code (inferred), not from an owner statement.

## Overview

A Django 5.2 project (`src/config`) served by gunicorn behind nginx, with a Celery worker and Celery beat for background work, Redis for cache and broker, and SQLite or PostgreSQL for data. In the Docker image, supervisord runs nginx, gunicorn, celery and celery-beat in one container (`supervisord.conf`, `entrypoint.sh`); Redis is a second container (`docker-compose.yml`). The UI is server-rendered Django templates with Tailwind CSS (`src/templates`, `src/static`), with no separate frontend build beyond the Tailwind CLI.

Django apps in `src/`:

- `app`: media models and views, search, statistics, and the provider clients.
- `users`: accounts, settings, the allauth adapter.
- `events`: release calendar and release notifications.
- `integrations`: imports, CSV export and media-server webhooks.
- `lists`: personal and shared custom lists.

## Layers and where code goes

- Models (`models.py` in each app) and migrations. `app/models.py` holds `Item` (a piece of media from a source) and per-user `Media` subclasses (`TV`, `Season`, `Episode`, `Movie`, `Anime`, `Manga`, `Game`, `Book`, `Comic`, `BoardGame`), with django-simple-history for the change log.
- Views and URLs per app; templates under `src/templates/<app>`; template tags in `templatetags/`.
- External metadata lives in `src/app/providers/<provider>.py`, dispatched by `services.py`; add a new source there and in the `Sources` choices.
- Imports are one module per service in `src/integrations/imports/`; webhooks are one module per media server and media type in `src/integrations/webhooks/`.
- Calendar fetchers per media type are in `src/events/calendar/`.
- Background jobs are `@shared_task` functions in each app's `tasks.py`; the schedule is in `CELERY_BEAT_SCHEDULE` in `src/config/settings.py` (database scheduler, so periodic imports can be added at runtime).
- Tests sit in each app's `tests/` folder and run with the Django runner.

## Data

SQLite (`src/db/db.sqlite3`, the default) or PostgreSQL (when `DB_HOST` is set), chosen in `src/config/settings.py`. Migrations are in each app's `migrations/`. Redis holds the cache (django-redis, optionally prefixed with `REDIS_PREFIX`) and the Celery broker; Celery results go to the database (django-celery-results).

## Integrations

- Metadata: TMDB, MyAnimeList, IGDB, Open Library, Hardcover, Comic Vine, MangaUpdates, BoardGameGeek, TVDB; keys come from environment variables ([docs/env-variables.md](docs/env-variables.md)).
- Import sources: Trakt, Simkl, MyAnimeList, AniList, Kitsu, plus Goodreads, HowLongToBeat, IMDB, Steam and Yamtrack CSV.
- Media servers: Jellyfin, Plex and Emby webhooks.
- Notifications: Apprise. Auth: django-allauth (local, OIDC, social providers).
- Delivery: GitHub Actions build and push the Docker image; the docs site is built with zensical for GitHub Pages (`.github/workflows`).

## Decisions

- Self-hosted first: one image, SQLite by default so a deployment needs no database server (inferred).
- Server-rendered templates with Tailwind instead of a JS SPA, to keep deployment to one container (inferred).
- Provider calls are rate limited (`requests-ratelimiter`) and results cached in Redis (inferred).
- The fork keeps upstream's layout so upstream changes merge cleanly (inferred).
