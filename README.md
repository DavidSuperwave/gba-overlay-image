# gba-overlay-image

Public GitHub Container Registry publisher for the **GBA Prisma overlay** image.

This is **not** an Instatic fork and contains **no CMS source**. Railway's `gba-instatic` project is on the Hobby plan, which cannot store private-registry credentials. Hobby can pull a **public** image. The overlay itself is built from [`DavidSuperwave/gba-instatic`](https://github.com/DavidSuperwave/gba-instatic) `overlay/build.sh` (pinned Instatic `v0.0.16` + PR #344 + es-MX + SUP-582 canvas preview patch).

## Image

```
ghcr.io/davidsuperwave/gba-overlay-image:0.0.16-esmx.1-sup582
```

Pin production by digest after each publish, not by the floating tag.

## How a tag is published

1. A gzipped `docker save` tarball is attached to a GitHub Release.
2. Workflow `publish-public-image.yml` loads that tarball and pushes to GHCR using `GITHUB_TOKEN` so the package inherits this public repository's visibility.

Do not vendor CoreBunch/Instatic into this repository.
