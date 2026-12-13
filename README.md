# Radiyo station artwork

Cover art for the Radiyo radio app. Each cover is a 1024 × 1024 WebP.
35 Rwanda stations (34 files), 40 Germany stations (37 files).

The app loads a cover when a station appears in a list or in the player. The
file stays in the image cache of the device after that; there is no custom cache
layer here.

## URL

```
https://cdn.jsdelivr.net/gh/bmarvin22/radiyo-artwork@art-v1/<country>/<file>.webp
```

The `@art-v1` tag makes every URL immutable, so jsDelivr can cache it
permanently. Bump the tag for new art.

`manifest.json` maps each station id to its file and gives the SHA-256 and byte
size of every file. Station ids are Radio Browser UUIDs; curated Rwandan rows
use the app's `curated:` ids.

The app bundles its own copy of this map (`assets/stations/<cc>/stations.json`),
so a new cover needs an app release to appear. The CDN does not push changes into
a shipped app.

## Update it

Regenerate the files from the app repository:

```bash
node scripts/build-artwork-repo.mjs
```

Then commit, tag a new version (`art-v2`), push, and set the
new tag in `artwork.config.json` in the app repository. The build refuses to
change the files under a tag that is already published.

## Provenance

`rw/SOURCES.md` and `de/SOURCES.md` list the source of every cover. The original
uploads stay in the app repository, not here.

See `NOTICE.md` for the trademark note.
