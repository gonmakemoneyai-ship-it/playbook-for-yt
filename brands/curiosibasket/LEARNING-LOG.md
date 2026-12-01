# curiosibasket — Learning Log

Append-only. Newest entries at the top. Each entry: date · area · what we learned · evidence ·
action taken (which file was updated). **Newer entries override older guidance anywhere else.**

Status tags: `APPROVED` (owner signed off) · `PROPOSED` (awaiting owner) · `CORRECTION`
(a previous rule was wrong) · `OBSERVATION` (seen once, not yet a rule).

---

## 2026-12-01 · Setup session

- `OBSERVATION` · infrastructure · The cloud environment initially blocked `upload.higgsfield.ai`
  (uploads) and `d2ol7oe51mr4n9.cloudfront.net` (Higgsfield media CDN). Both were added to the
  allowed hosts of the Default environment. If uploads fail with a proxy 403 again, check the
  environment's allowed hosts first.
- `OBSERVATION` · infrastructure · Higgsfield presigned PUT URLs sign an `if-none-match` header:
  upload with `-H "If-None-Match: *"` in addition to `Content-Type`.
- `OBSERVATION` · pricing · Gemini Omni Flash 1.2 costs the same per second across
  text/image/reference modes (360p 0.75 cr/s, 720p 2.25, 1080p 3.25, 4K 6.75), quoted on 2026-12-01.
- `PROPOSED` · assets · Originals were kept byte-identical with their true extensions
  (`host-studio.png`, `host-contact-sheet.png`, `curiosibasket-logo.jpg`) instead of the requested
  `.jpg/.jpg/.png`, because the supplied bytes are PNG/PNG/JPEG.
- `PROPOSED` · creative · Host on camera for ~25–40 % of a short; the story is shown through footage
  and local motion graphics.
- `PROPOSED` · approval keywords mirror the owner's existing Higgsfield workflow:
  `APPROVE AVATAR TESTS`, `APPROVE GENERATION`, `PLANNING ONLY`.
