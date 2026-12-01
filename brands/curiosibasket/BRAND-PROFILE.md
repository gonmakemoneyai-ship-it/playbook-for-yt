# curiosibasket — Permanent Brand Profile

> **Start here.** This is the master entry point for every curiosibasket production.
> A new session should read this file, then the files it links, before writing a single prompt.
> Goal: given only a *topic*, produce a professional, original, cinematic basketball short.

Established: 2026-12-01 · Owner-approved status of each section is tracked in `LEARNING-LOG.md`.

---

## 1. Who we are

**curiosibasket** is a Dominican basketball media brand: curiosities, history, stories and analysis
of basketball through a Dominican lens (LNB, the Dominican national team, Dominican players in the
NBA and abroad, the street/club culture, and global basketball stories told for a Dominican audience).

- **Language:** Spanish, Dominican register (see `knowledge/host-persona.md`).
- **Primary format (current focus):** vertical short-form (9:16, YouTube Shorts / Reels / TikTok).
- **Tone:** curious, knowledgeable, warm, proud, funny without being clownish. Facts first.

## 2. Asset map

| What | Where |
|---|---|
| Canonical originals (read-only, checksummed) | `assets/originals/` — manifest in `assets/ASSETS.md` |
| Derived assets (crops, clean logo, reframes) | `assets/derived/` |
| Reference library (other creators' videos, study only) | `reference-library/` |
| Model knowledge — Gemini Omni Flash 1.2 on Higgsfield | `knowledge/gemini-omni-flash-1-2.md` |
| Avatar prompt template (copy for every generation) | `knowledge/avatar-prompt-template.md` |
| Host persona, Dominican voice & vocabulary | `knowledge/host-persona.md` |
| Approved techniques, corrections, decisions | `LEARNING-LOG.md` |
| Test generations (prompts, settings, cost, QA) | `tests/` |
| Productions (one folder per video) | `productions/YYYY-MM-DD-slug/` |
| Production workflow skill | `.claude/skills/curiosibasket-director/SKILL.md` (repo root) |

## 3. Visual identity

- **Palette:** Curiosi Red `#E3342A`, Deep Red `#C8281A`, Ink Black `#0B0B0B`, Pure White `#FFFFFF`.
  Use for graphics, captions, lower-thirds, transitions and title cards.
- **Do not over-brand.** Real footage, real team uniforms, archival photos and natural colour stay
  natural. The palette frames the story; it never repaints it.
- **Host look is locked:** royal-blue curiosibasket polo, curly top / faded sides, short full beard.
  Never change wardrobe, hairstyle, beard, skin tone or build. Never recolour the polo to brand red.
- **Logo:** brain + basketball. Use small and confident (end card, corner bug on host shots, intro
  sting). Needs a clean master — see `assets/ASSETS.md`.
- **Typography (proposal, pending owner approval):** a condensed bold sans for headlines and numbers
  (e.g. Anton / Bebas Neue / Oswald — all open-licensed), a clean geometric sans for captions
  (e.g. Montserrat / Inter). Numbers and stats are hero elements.

## 4. Creative direction principles (creative director's standing rules)

1. **The story is the star, the host is the guide.** The host opens (hook), bridges (reactions,
   transitions, opinions) and closes (payoff / CTA). Facts, plays, people and places are shown with
   footage, archival stills, or original motion graphics. Target host screen-time: ~25–40 % of a short.
2. **When to use the host:** the hook, an opinion or reaction only a person can deliver, a transition
   between story chapters, a joke, the sign-off. **When not to:** when you can *show* the thing
   (a play, a stat, a timeline, a map, a photo), show it.
3. **When to use motion graphics:** stats, comparisons, timelines, maps (DR → NBA routes), court
   diagrams, "by the numbers" beats, records. Built locally (no credits), in brand palette.
4. **Hook in ≤ 2 s.** First frame already mid-action or mid-sentence; first word lands immediately.
   Open a curiosity gap that the video actually closes (no bait).
5. **Rhythm:** visual change every 1.5–3 s on average; vary shot type (host MCU → graphic → footage
   → host CU). Never three similar shots in a row.
6. **Sound is half the video:** clean voice, a music bed that follows the story's arc, sparse
   purposeful SFX (whooshes on transitions, ball bounce / net swish / crowd as punctuation).
7. **Avoid generic AI aesthetics:** no glossy plastic skin, no slow-motion-everything, no random
   lens flares, no orbiting camera, no fake "epic" gradients, no AI-generated text in frame.
8. **Avoid repetitive templates:** every video picks its structure from the story, not from a fixed
   template. Keep the *brand system* (palette, type, host, sound identity) consistent; vary the edit.
9. **Truth contract:** every factual claim (dates, stats, names, records) is fact-checked against at
   least two reliable sources and logged in the production's `research.md`. No invented quotes.
   Real players appear only via licensed/fair-use footage or original graphics — never AI-generated
   likenesses of real people.

## 5. Production workflow (topic → finished short)

Each stage has a gate. **No credits are spent without an explicit cost estimate and owner approval.**

1. **Research & fact-check** → `research.md` (sources, verified facts, open questions).
2. **Angle & hook options** → 3 candidate angles × 3 hooks; pick one (owner can veto).
3. **Script** in the host's Dominican voice (`knowledge/host-persona.md`) → `script.md`
   with timing (Spanish ≈ 2.5–3 words/s for natural delivery).
4. **Storyboard / shot list** → `storyboard.md`: every beat tagged HOST / FOOTAGE / GRAPHIC /
   ARCHIVE, duration, on-screen text, SFX, music cue. Decide which beats truly need the avatar.
5. **Budget** → `budget.md`: list every Higgsfield generation with model, mode, duration, resolution,
   and quoted credits (use `estimate_video_cost`). **Gate: owner approval.**
6. **Avatar generation** (Gemini Omni Flash 1.2 only) using `knowledge/avatar-prompt-template.md`.
   Draft at 360p where useful, final at the approved resolution. QA every clip (identity, lips,
   voice, hands, artefacts) before accepting.
7. **Local post-production** (ffmpeg / Python / local rendering — no credits): motion graphics,
   edit, captions (burned, brand style), transitions, music & SFX, loudness (−14 LUFS integrated
   for social, true peak ≤ −1 dBTP).
8. **QA** → `qa.md`: watch & listen end-to-end; check facts on screen, captions vs audio, A/V sync,
   artefacts, loudness, safe zones for Shorts UI.
9. **Deliver** + **learn**: append what worked / what failed to `LEARNING-LOG.md`.

## 6. Credit policy

- Balance at setup (2026-12-01): **1,000 credits**, Plus plan.
- Gemini Omni Flash 1.2 on Higgsfield, quoted 2026-12-01 (price is per second, same for every mode):

  | Resolution | Credits / second | 5 s | 8 s | 10 s |
  |---|---|---|---|---|
  | 360p | 0.75 | 3.75 | 6 | 7.5 |
  | 720p | 2.25 | 11.25 | 18 | 22.5 |
  | 1080p | 3.25 | 16.25 | 26 | 32.5 |
  | 4K | 6.75 | 33.75 | 54 | 67.5 |

  (5 s / 8 s values at 360p, 720p, 1080p and 4K were quoted directly; others are linear from the
  per-second rate — always re-quote before spending.)
- Always quote before generating; present prompt + references + settings + total; wait for approval.
- Prefer local rendering for everything that isn't a photoreal human performance.

## 7. Open items (owner input needed)

- The basketball **reference video** was not attached to the 2026-12-01 session — please re-send.
- A **clean logo master** (transparent PNG or SVG).
- Confirm the pronunciation of the brand name in speech (assumed: *cu-rio-si-BÁS-ket*).
- Confirm the host's **on-air name** (none supplied; the host currently has no spoken name).
