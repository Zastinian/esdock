# Dockers of the Eggs

This repository contains Docker images published to the GitHub Container Registry (GHCR).

## Execution Environment

Builds and publication are automated with GitHub Actions. Each workflow runs on a GitHub-hosted `ubuntu-latest` runner and builds its images for `linux/amd64` and `linux/arm64`. Authentication to GHCR uses the built-in `GITHUB_TOKEN`, so no personal access token or custom registry secret is required.

Workflows are triggered monthly on a schedule, manually with `workflow_dispatch`, or when their image sources change.

## Images

Images are published under `ghcr.io/zastinian/esdock` with tags such as `bun`, `html`, `nodejs_<version>`, `chrnodejs_<version>` and `java_<version>`.

## License

MIT
