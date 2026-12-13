# Radiyo station artwork

Cover art for the Radiyo radio app. Each cover is a 1024 × 1024 WebP.

- **Rwanda:** 35 stations, 34 files.
- **Germany release map:** 40 stations, 37 files.
- **German state library:** 579 stations, 299 cover files in `de/` (see `de/library.json`).

The app loads a cover when a station appears in a list or in the player. The
file stays in the image cache of the device after that; there is no custom cache
layer here.

## URL

The app uses the `@main` ref:

```
https://cdn.jsdelivr.net/gh/bmarvin22/radiyo-artwork@main/<country>/<file>.webp
```

A tag is immutable, so jsDelivr can cache it permanently. The `main` ref follows
the growing state library and revalidates about every 12 hours.

`manifest.json` maps each station id in the release map to its file and gives
the SHA-256 and byte size of every file. Station ids are Radio Browser UUIDs;
curated Rwandan rows use the app's `curated:` ids.

The app bundles the map in `assets/stations/<cc>/stations.json`. For Germany it
also merges the state batches, so those covers resolve from the same ref. A new
station still needs an app update to appear in the list.

## Update it

Release map (the top-40 set; it keeps the German state files):

```bash
node scripts/build-artwork-repo.mjs
```

German state library (one state at a time, commits and pushes after each):

```bash
node scripts/run-germany-art.mjs
```

To pin a release, commit, tag a version (for example `art-v2`), push, and set
that tag in `artwork.config.json` in the app repository. The build refuses to
change the files under a tag that is already published.

## Provenance

`rw/SOURCES.md` and `de/SOURCES.md` list the source of every cover. The original
uploads stay in the app repository, not here.

See `NOTICE.md` for the trademark note.
