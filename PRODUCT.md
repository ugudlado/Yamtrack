# Yamtrack: product

What Yamtrack is, who it's for and the rules it must keep. Facts below come from the README and docs unless marked "(inferred)".

## What it does

Yamtrack is a self-hosted media tracker for movies, TV shows (per season and episode), anime, manga, video games, books, comics and board games. Each entry keeps a score, status, progress, repeats, start and end dates, notes and a history of every change. Media is looked up from external databases (TMDB, MyAnimeList, IGDB, Open Library, Hardcover, Comic Vine, MangaUpdates, BoardGameGeek) or created by hand. The full feature list is in [README.md](README.md); user docs are at https://fuzzygrim.github.io/Yamtrack/ and in [docs/](docs).

Yamtrack is FuzzyGrim's project (see the README and `zensical.toml`); this repo's only remote is `origin` (ugudlado/Yamtrack).

## Users

- A person (or a household) running their own instance with Docker, with SQLite or PostgreSQL; each account has its own tracking, and lists can be shared with other members.
- Used mainly in a browser, on desktop and phone (inferred from the responsive Tailwind UI).
- An admin who configures providers, authentication (local, OIDC, 100+ social providers via django-allauth) and imports.

## Must

- Track every supported media type with status, score, progress, dates, repeats and notes, and keep a history of changes.
- Show an upcoming-releases calendar, also as a subscribable iCalendar feed, and send release notifications through Apprise.
- Import from Trakt, Simkl, MyAnimeList, AniList and Kitsu (with periodic imports), and from Yamtrack's own CSV; export to CSV.
- Track automatically from Jellyfin, Plex and Emby webhooks.
- Support multiple users with separate data, and personal and shared lists.
- Run from the published Docker image with only a secret and Redis as required settings.

## Must not

- Mix one user's tracking data into another's (inferred).
- Commit or log API keys, `SECRET` or provider credentials (inferred).
- Break SQLite or PostgreSQL support; both are documented deployment options.
- Drop data on upgrade: schema changes need migrations that run on startup (inferred).

## Not now

- Nothing recorded by the owner. No fork-specific features are planned in this repo yet (inferred); product direction follows upstream.
