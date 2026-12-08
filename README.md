# VAG Flash logos

Radio station logos for [VAG Flash](https://github.com/dronchik123124/VAG-Flash), the pack a user copies to a card and assigns to presets through the manual image import menu of VW, Skoda and SEAT units.

Station logos are trademarks of their stations. Every image in this repository has an entry in `PROVENANCE.yaml` that records where it came from and why it may be used. An image without an entry is rejected by the tooling and never reaches a card.

## Layout

```text
PROVENANCE.yaml     one entry per image
logos/<name>.png    PNG, any size; the release build converts it to 160x120
```

File names use letters, digits, `.`, `_` and `-` only, and end in `.png`.

## PROVENANCE.yaml

```yaml
schema_version: 1
images:
  - file: example-fm.png
    station: Example FM
    source_url: https://example.com/where-the-image-was-taken
    basis: permission          # permission, license or public_domain
    terms: Allowed by the station, stated by the repository owner on 2026-12-07
    date: 2026-12-07           # when the source and terms were checked
    attribution: Credit line   # required for a licence other than CC0
```

## Adding a logo

1. Put the PNG in `logos/` and add its entry. Record the real source page and the exact terms; do not guess.
2. Run `cargo xtask logos check <path to this repository>` in the VAG Flash repository. It lists every missing or incomplete entry.
3. Open a pull request.

Logos of Russian stations and of stations in occupied territories are not accepted.

## Release

A release is built from a checked repository with `cargo xtask logos pack <path to this repository>`. The zip it writes is the release asset the VAG Flash catalog points to.

## Status

No images yet. Candidates are added one by one, each with its source and terms.
