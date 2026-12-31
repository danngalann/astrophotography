# Astrophotography

An English-only astrophotography portfolio built with Next.js.

## Development

```bash
pnpm install
pnpm dev
```

## Docker

The production image uses Next.js standalone output, runs as a non-root user,
and joins the external `zone-astro` Docker network without publishing a host port.
Create that network once if it does not already exist:

```bash
docker network create zone-astro
make deploy
```

The reverse proxy can reach the application at `http://astrophotography:3000`.
Use `make logs`, `make status`, `make restart`, and `make down` for routine
operations.

## Media workflow

Originals deliberately live outside this repository. The committed web assets
are responsive WebP images and H.264 videos generated with ImageMagick and
FFmpeg:

```bash
pnpm media:build
```

By default the script reads canonical source media from the ignored
`media-originals` directory. It can instead read an archive anywhere on the
local filesystem:

```bash
ASTRO_ARCHIVE_DIR=/path/to/archive pnpm media:build
```

The source paths in `scripts/process-media.mjs` are relative to the selected
archive root. Never commit the originals, private mount points, or server
directory structure.

## Editing picture metadata

See [Picture metadata](docs/media-metadata.md) for supported fields,
chronological ordering, and copy-paste examples.

Generated videos can be moved to object storage later without changing the
content model. Until Git LFS is installed, do not add camera originals or
master exports to Git.
