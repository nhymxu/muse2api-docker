# muse2api-docker

Builds [HadesDev99/muse2api](https://github.com/HadesDev99/muse2api) (MIT) and publishes `ghcr.io/nhymxu/muse2api` for `linux/amd64` and `linux/arm64`.

## Triggers

- Every 6 hours: builds the newest upstream `vX.Y.Z` tag if it is not on GHCR yet.
- Manual (`Actions > Run workflow`): any tag, branch or commit SHA; `force` rebuilds an existing tag.
- Push to `main` that changes the workflow: rebuilds the newest tag.

Tags: `X.Y.Z`, `X.Y` and `latest` for the newest release, `X.Y.Z` only for older ones, `sha-xxxxxxx` for branches and commits.

## Run

```bash
docker run -d --name muse2api --init --restart always \
  --shm-size 4g \
  -p 127.0.0.1:18610:18610 \
  -e MUSE2API_KEY=change-me \
  -e MUSE2API_MANAGED_DEPLOYMENT=1 \
  -v "$PWD/data:/app/data" \
  ghcr.io/nhymxu/muse2api:latest
```

Other variables and the WireGuard proxy ports (18801-18820) are in upstream's `docker-compose.yml`.

## Notes

- GitHub disables scheduled workflows in public repos after 60 days without repo activity. Re-enable from the Actions tab.
- The first push creates a private package. Change visibility under package settings if anonymous pulls are needed.
