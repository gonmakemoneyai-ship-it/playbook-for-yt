# Derived assets

Anything derived from `../originals/` (crops, vertical reframes, clean logo cutouts, color variants)
lives here. Each file needs a line in this README: source file, what was done, and why.
Originals are never overwritten.

| File | Derived from | Operation | Purpose |
|---|---|---|---|
| `host-studio-9x16.png` (522×928, SHA-256 `3ca88d83a13cb5ec6ed4ec4882af3fb35d9dd83f18787d72ffc9e12a8ec1cc7e`) | `originals/host-studio.png` | Plain crop at x=640, y=5, exact 9:16. No scaling, no regeneration. Verified pixel-identical to the source region | Vertical start frame for image-to-video. Higgsfield `media_id` `d2679781-89a6-4a73-b57d-80ecd5725ed0` |
