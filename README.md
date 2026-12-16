# IronOCR Resources

Files that **IronOCR 2.0** (`IronOcr.Universal`) downloads at run time, served
from **GitHub Release assets** at pinned release tags. The library resolves and
verifies (SHA-256) these files on its own. No manual download is required.

| Release tag | Content |
|-------------|---------|
| `models-v<version>` | OCR language models, indexed by `manifest.json` |
| `engine-v<version>` | Precompiled engine files (`.cwasm`) of one IronOCR version, with `cwasm-manifest.json` |

This repository was named `glanyte` until December 2026. Old links redirect here.

This repository is read-only for the public and does not accept issues or pull
requests. For product support, see [ironsoftware.com](https://ironsoftware.com).

## Where the models live

Model binaries are distributed **only as GitHub Release assets** — they are
**not** committed to the git tree (binaries in git history are unbounded and
unrecoverable; release assets are deletable and re-uploadable). Browse and
download them from the repository's **Releases** page, or fetch directly:

```
https://github.com/iron-software/ironocr-resources/releases/download/<tag>/<filename>
```

Release assets are a flat namespace (bare filenames, no folders). The local
on-disk layout the consuming SDK writes (e.g. `recognition/…`, `ngram/…`,
`licensePlate/…`) is dictated by each entry's `filename` in `manifest.json`,
not by the asset name.

## Index

- `manifest.json` — the authoritative index: per-entry artifact references
  (`filename`, `sha256`, `sizeBytes`, download URL + optional fallback),
  per-language model coverage, and the executable init plan.

## Model releases

Consumed at a pinned release tag. `manifest.json` is itself published as a
release asset, so the index and the artifacts it points to ship together.

© Iron Software. All rights reserved.
