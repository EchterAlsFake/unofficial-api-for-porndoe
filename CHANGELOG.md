# 2.1.0 — 2026-12-24

- Read producer and publisher names and URLs from structured card data, including entries with several organizations. Keep the listed video quality, license URL and title when present.
- Requires `eaf-base-api>=5.1.0`.

# 2.0.0

Release 2.0.0

Update pagination handling, validation, and documentation.

Changes since v1.0.2:

```text
README.md          |  14 ++++
 porndoe_api/api.py | 217 +++++++++++++++++++++++++++++++++++++++++------------
 pyproject.toml     |   4 +-
 3 files changed, 184 insertions(+), 51 deletions(-)
```

# Changelog

## 1.0.2 - 2026-11-14

- Preserve structured credits and roles for media library metadata export.
