# gzsync

One-way, duplicate-aware migration from one [Immich](https://immich.app) server
to another. Think rsync for your photo library: run it as often as you like.
Anything already on the destination is skipped, everything else is copied,
and nothing on the source is ever changed or deleted.

It works with any two Immich servers. If both also run the
[Gadzoinks sidecar](https://github.com/neal3000/immich_gadzoinks), the AI
generation data (prompts, models, LoRAs, ComfyUI workflows, auto-tags) comes
along too. Everything goes through HTTP APIs with ordinary Immich API keys;
no database access or shell access to the servers is needed.

Not affiliated with the Immich project.

## What it copies

- Original files, checksum-verified, with capture and modified dates,
  filename, favorite and archive state
- Live photos (the hidden motion video is copied and re-linked)
- Description, star rating and capture date
- Tags, by full path
- Albums you own (matched by name on the destination, created if missing)
- With the Gadzoinks sidecar on both ends: prompts and generation settings,
  LoRAs, ComfyUI workflows, and the auto-tagger's results, so the destination
  does not re-run tag inference

Not copied: faces/people, stacks, shared-album membership, partner sharing,
the locked folder, the trash, and non-destructive edits.

## How duplicates are handled

Duplicates are detected the way Immich does it, by SHA1 checksum per user. A
file already on the destination is not uploaded again, but its tags, albums
and favorite flag are merged onto the existing copy. A description or rating
is only filled in where the destination has none.

Gadzoinks data follows the destination sidecar's import rules: metadata
written by the ComfyUI node is never replaced by metadata parsed from the
file, and a destination's own tagger results are kept.

## Capture dates

After copying, gzsync compares each copy's capture date with the source. If
they differ by more than a time-zone difference could explain, it sets the
source's date on the copy through the API. Immich then treats that date as
user-set, so its own metadata extraction will not replace it. Re-running
gzsync also repairs copies made earlier.

## Install

```
pipx install git+https://github.com/neal3000/gzsync
```

Or without pipx:

```
python3 -m venv ~/gzsync-venv
~/gzsync-venv/bin/pip install git+https://github.com/neal3000/gzsync
```

Requires Python 3.9+.

## Use

Create an API key for the same user on both servers (Account Settings, API
Keys; "All permissions" is simplest). Pass the keys as flags or environment
variables:

```
export GZSYNC_SRC_KEY=source-api-key
export GZSYNC_DST_KEY=destination-api-key
```

Dry run first, then a single album, then everything:

```
gzsync --src http://old.example:2283 --dst http://new.example:2283 --dry-run
gzsync --src http://old.example:2283 --dst http://new.example:2283 --album "Some album"
gzsync --src http://old.example:2283 --dst http://new.example:2283 --jobs 4
```

Run once per Immich user, since API keys belong to a user. An interrupted run
is safe to repeat; it picks up where it stopped.

| Option | Meaning |
|---|---|
| `--src`, `--dst` | Server URLs |
| `--src-key`, `--dst-key` | API keys (or `GZSYNC_SRC_KEY`, `GZSYNC_DST_KEY`) |
| `--src-gz`, `--dst-gz` | URL that serves `/gz`, if different from the server URL |
| `--jobs N` | Parallel file transfers (default 4) |
| `--album NAME` | Only assets in this source album (repeatable) |
| `--taken-after YYYY-MM-DD` | Only assets taken on or after this date |
| `--no-tags`, `--no-albums`, `--no-gz` | Skip that part |
| `--no-meta` | Skip description, rating, favorite and capture date |
| `--tmp DIR` | Folder for files in flight (default: system temp) |
| `--dry-run` | Report what would happen, write nothing |
| `-v` | Verbose logging |

Files stream through the machine running gzsync one at a time per job, so it
needs only enough temp space for the largest few files, not the library.

### API key permissions

If you prefer a restricted key, it needs: `asset.read`, `asset.download`,
`asset.upload`, `asset.update`, `asset.share`, `album.read`, `album.create`,
`albumAsset.create`, `tag.read`, `tag.create`, `tag.asset`, `user.read`.

### With the Gadzoinks sidecar

gzsync looks for the sidecar at `<server URL>/gz/migrate`. With the standard
Gadzoinks setup, Caddy on port 2281 routes both Immich and `/gz`, so point
`--src`/`--dst` at port 2281. If you point at Immich directly (2283), add
`--src-gz`/`--dst-gz` with the URL that serves `/gz`.

If either side has no sidecar, gzsync says so and copies standard Immich data
only.

Tip: set `GZ_TAG_ENABLED=0` on the destination sidecar while migrating, so
its tagger does not start on new uploads before their tag results arrive.

The sidecar endpoints gzsync uses are documented in
[MIGRATE_API.md](https://github.com/neal3000/immich_gadzoinks/blob/immich_gadzoinks_v3/docker/gadzoinks/MIGRATE_API.md).

## License

MIT
