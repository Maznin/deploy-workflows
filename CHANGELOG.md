# Changelog

One line per version. Tags are exact and never moved or deleted (a repo ruleset blocks updating or deleting `v*` tags). Sites pin an exact tag (`@v1.0.0`).
Roll out a new version one site at a time: salon-demo → svojsajt → toptrend (client, last).

| Version | Date | Change | Used by |
|---|---|---|---|
| v1.0.0 | 2026-12-13 | First version: ssh-tar + atomic swap, pinned host key, deploy marker (environment, ref), optional npm build, exclude, extra_files, pattern cache clear, dry run, LiteSpeed purge | — (salon-demo moved to v1.1.0 on 2026-12-14) |
| v1.1.0 | 2026-12-14 | Security review fixes: npm build in a separate job with no secrets (deploy job runs no repo code); actions pinned to commit SHAs; refuses a `ref` that isn't on one of the repo's branches; deploy marker no longer shows repo name/run URL; environment name passed via env; stricter theme name; swap puts the old theme back if the final rename fails | salon-demo (2026-12-14), svojsajt (2026-12-14) |
