# octo-fiesta-yturl-image

Self-maintaining patched build of [V1ck3s/octo-fiesta](https://github.com/V1ck3s/octo-fiesta)
with one addition: a YouTube link or bare video id used as a search query
resolves that exact video as a single song (catalog search never surfaces
non-catalog videos like MVs and channel covers, but the player resolves
any videoId — see `yturl-search.patch`).

## How it works

- `yturl-search.patch` — the entire delta against upstream (2 files, ~108 lines)
- `replaygain.patch` — ReplayGain 2.0 tagging on download (new ReplayGainTagger + 1 call site)
- `dockerfile-ffmpeg.patch` — apt layer: ReplayGainTagger shells out to ffmpeg
- `yt-direct.patch` — pinned (star/playlist-add) YouTubeMusic downloads land in a `direct/` subtree
  (new YtDirectStorage + 2 wiring hooks in BaseDownloadService); stream downloads stay reapable cache
- `.github/workflows/build.yml` — daily + manual:
  1. clone upstream fresh
  2. `git apply yturl-search.patch` — **on failure the workflow fails loudly
     and the previously published image stays untouched**
  3. build + push `ghcr.io/deadkper/octo-fiesta-yturl:{date-tag, latest}`

## Deploy (music stack, VPS)

```yaml
# music/compose.yaml, fiesta-yt service:
image: ghcr.io/deadkper/octo-fiesta-yturl:<date-tag>
```

Pin by tag (or digest). The compose file in dockge-stacks is the source of
truth; when the upstream PR merges, delete this workflow and flip the pin
back to `ghcr.io/v1ck3s/octo-fiesta:vX`.

## Verify after deploy

```
search3 with query=8nI1CDsNZI0 (or any youtu.be link) → one song, that video
search3 with a normal query → unchanged catalog results
```

## The patch's test coverage

12 new tests in the patch (link/ID detection, resolution, fallback);
full suite at the time of patch creation: 1138 passed / 0 failed.
