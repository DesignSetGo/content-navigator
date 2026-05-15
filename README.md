# Content Navigator

A searchable post browser that reads from the host WordPress site and lets a logged-in visitor save a lightweight bookmark.

## Bridge surface

- `dsgo.site.info()` for host-aware copy.
- `dsgo.posts.list()` for recent published posts.
- `dsgo.storage.user.set()` for the visitor bookmark when the visitor is logged in.

## Why this example exists

It shows the core DSGo promise in a small surface: a sandboxed app can read WordPress content through a permissioned bridge without receiving a REST token.

## Live

https://designsetgo.dev/apps/content-navigator

## Deploy

```bash
designsetgo apps deploy examples/content-navigator --site https://designsetgo.dev
```
