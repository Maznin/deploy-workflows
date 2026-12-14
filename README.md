# deploy-workflows

Shared GitHub Actions workflow that deploys a WordPress theme over SSH (no rsync needed on the server).

`.github/workflows/wp-theme.yml` (`on: workflow_call`): packs `wp-content/themes/<theme>` as a tar stream, unpacks it
next to the live theme, swaps it in with two renames, then clears the pattern cache (optional) and purges LiteSpeed.

Two jobs: `build` (checkout, optional npm build, pack; no secrets) and `deploy` (no checkout; gets the packed
files, reads the environment's secrets, uploads and swaps). Actions are pinned to commit SHAs.

## Use it

```yaml
jobs:
  deploy:
    uses: Maznin/deploy-workflows/.github/workflows/wp-theme.yml@v1.1.0   # exact tag, never @v1 or @main
    secrets: inherit
    with:
      theme: my-theme
```

Inputs: `theme` (required), `environment` (default `Production`), `extra_files`, `build`, `exclude`
(default `README.md`), `clear_pattern_cache`, `dry_run`, `ref`. See the comments in the workflow file.

Secrets (repo or environment level): `SSH_PRIVATE_KEY`, `SSH_KNOWN_HOSTS`, `SSH_HOST`, `SSH_PORT`, `SSH_USER`,
`WP_PATH` (WordPress root). The job sets `environment:` itself, so environment secrets work. The caller only
passes `secrets: inherit`.

## Versions

Every change gets a new exact tag (`v1.1.1`, `v1.2.0`...); a repo ruleset blocks moving or deleting `v*` tags. Roll out to
salon-demo first, check the live demo, then svojsajt, then toptrend. Rollback of a site = point it back at the
previous tag. Rollback of a deploy = run the site's workflow manually with an older `ref`. Log each version in
`CHANGELOG.md`.
