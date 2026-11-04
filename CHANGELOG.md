# Changelog

## models-v0.3.4-preview
- `recognition/Latin.traineddata` (Romansh `rm` Tesseract model and the `Latin` script pack) replaced:
  101.4 MB → 0.57 MB. Now Tesseract `tessdata_fast` `script/Latin` (the family every other
  language's Tesseract model already uses) with its `lstm-system-dawg` word list removed. The
  word list was 88.8 MB of vocabulary from other Latin-script languages and expanded to ~1 GB per
  loaded Tesseract instance. Romansh Tesseract CER unchanged (0.00 on two test pages); peak
  process memory on a 20-thread host 12.7 GB → 2.7 GB. Only these two entries are re-pinned.

## models-v0.3-preview
- CJK n-gram artifacts rebuilt to the v2 format (char 3/2-gram backoff): `ja`, `zh`, `zh-Hant`.
- Special-read + DOCX-font assets staged (inert until referenced by a future manifest section):
  MICR `e13b.traineddata`, YOLOX license-plate detector, OpenCV face cascade, Latin DOCX fonts.
- Repository converted to Releases-only distribution: model binaries are no longer committed to
  the git tree (history collapsed). Binaries live solely as release assets.

## models-v0.2-preview
GitHub-Releases-only channel (jsDelivr dropped — 20 MB/file cap). 283 assets + manifest.

## models-v0.1-preview
Initial preview artifact set.
