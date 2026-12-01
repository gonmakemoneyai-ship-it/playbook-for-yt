# Avatar test 01 — two 5 s Gemini Omni Flash 1.2 clips at 360p

Status: **❌ REJECTED by the owner on 2026-12-01. Not approved for production.** (generated with owner
approval; 7.5 credits spent)

## Owner verdict (verbatim summary)

> Both avatar tests failed my quality standards. The facial identity changes between clips, and the
> mannerisms look artificial. His eye contact, facial expressions, posture and gestures feel like a
> programmed AI spokesperson rather than a real Dominican basketball commentator. Technical
> measurements are not sufficient to establish human realism or identity consistency.

Root causes and corrections (applied in `../avatar-test-02/`):
1. **Reference-to-video rebuilds the face and the set from scratch**, which causes identity drift between
   clips. → Use **image-to-video** with the original studio photo (a plain 9:16 crop) as the literal start frame.
2. **Over-directed performance:** scripted smiles, eyebrow lifts, hand gestures and "talk to the
   camera like a TV host" produced a spokesperson. → Stop prescribing individual expressions and gestures.
   Ask for an ordinary conversational moment instead.
3. **Promotional greeting lines and an "upbeat, charismatic" voice brief** push toward presenter
   enthusiasm. → Use ordinary commentary and a relaxed, unforced delivery.
4. **Claude's frame and audio metrics passed clips the owner rejected.** Metrics are support only;
   the owner's eye and ear decide realism and identity.
The exact request bodies, including the final owner-revised prompts, are in `requests.json`.

## Shared settings (both clips)

| Setting | Value | Why |
|---|---|---|
| Model | `gemini_omni_flash_1_2` | Required |
| Mode | `reference-to-video` | The only mode that takes both host images as references (image-to-video takes only start/end frames) |
| Duration | 5 s | Brief |
| Resolution | 360p | Brief |
| Aspect ratio | 9:16 | Matches the vertical short-form deliverable. Also tests the 16:9 studio being recomposed to vertical |
| Count | 1 each | |
| `medias[0]` | `8448f631-6826-4f8a-b633-c2cd1ae59134` = `host-studio.png`, role `image_references` | Called "the first reference image" in the prompt |
| `medias[1]` | `f5b7ddb6-b60c-4eac-922c-9c01d141b3e9` = `host-contact-sheet.png`, role `image_references` | Called "the second reference image" in the prompt |

No `@Image1` tags: they are deprecated for 1.2 (see `knowledge/gemini-omni-flash-1-2.md` §3).

## Final dialogue (owner-revised)

- Test 1, speech / lip sync: **"Mi gente, esto es curiosibasket. ¡Vamos a hablar de baloncesto!"** (pronunciation hint
  outside the quotes: cu-rio-si-BÁS-ket)
- Test 2, expression / gesture / identity: **"¡Diache! ¿Ustedes vieron ese tapón?"**, with one expression change
  and one small open-palm gesture.
- Owner changes before generation: simpler movements, all skin and texture instructions removed (the
  references already carry AI texture artifacts), the microphone and studio spelled out, and the same
  voice description in both prompts.

## Cost (quoted live)

| Clip | Quote ref | Credits |
|---|---|---|
| Test 1 | `quote:k_AARbfbbmj87Al2ZlPWdw` | 3.75 |
| Test 2 | `quote:pzbifgAushgzbYXmIG_dWQ` | 3.75 |
| **Total** | | **7.50**, approved by the owner and spent |

## Known risks

- Likeness filter: Google's filter may block photoreal references of a real person (`content_blocked`).
- The polo logo and the framed jersey's lettering may be garbled.
- Spanish is not officially evaluated, so word errors are possible.

## Results

| | Test 1 (speech) | Test 2 (expression) |
|---|---|---|
| Job ID | `08bba6bf-fbac-44f8-95ff-8482f2a4c411` | `6f123757-24b1-4fdb-be2d-0eb1c6a45410` |
| Seed (returned, not settable) | 820906 | 833630 |
| File | `test1-speech.mp4` | `test2-expression.mp4` |
| Output | H.264 360×640, 24 fps, 5.03 s · AAC 48 kHz stereo | same |
| Speech timing | 0.43 → 4.58 s, three phrases (pauses at 0.96 s and 2.50 s); clean ending | **1.31 s silent opening**; "¡Diache!" 1.31–1.92 s, "¿Ustedes vieron ese tapón?" 2.55–3.89 s; clean ending |
| Lip sync (mouth motion vs. voice energy) | aligned, best offset 0 ms | aligned, best offset 0 ms |
| Loudness | −18.0 LUFS, true peak −4.8 dBTP | −18.5 LUFS, true peak −4.3 dBTP |
| Voice pitch (median F0) | ~167 Hz | ~193 Hz (excited exclamation plus a rising question) |

**Measured by Claude** (from frames and audio analysis; nobody had listened at this point):
- ✅ The reference order was kept: Higgsfield passed `medias[0]` = studio and `medias[1]` = contact sheet,
  in that order.
- ✅ Identity: the face, curls, fade and beard match both references in both clips.
- ✅ Set kept: brick wall, framed #24 jersey, lamp, red LEDs, NBA ball, desk, tablet, basketball on its stand.
- ✅ The microphone is on its stand in front of his chest, below the mouth, and never covers it.
- ✅ The camera is locked off with no cuts; the 16:9 studio recomposed cleanly to 9:16.
- ✅ No burned-in captions or subtitles; quoted dialogue was not drawn as on-screen text.
- ✅ Hands look anatomically plausible at 360p.
- ⚠️ The polo logo is simplified (the brain half is lost) and its lettering is garbled ("CURIOBBASKET"/
  "CURIOCBASKET"). The jersey lettering is garbled too.
- ⚠️ Test 2 opens with 1.3 s of silence and a still, neutral face. The "start speaking within the first
  half second" line was in Test 1 only, and Test 1 started on time.
- ⚠️ The Test 2 surprise peak (≈1.3 s) is a wide open-mouth reaction, larger than "no exaggerated
  expressions" asked for.
- ⚠️ Both clips gesture with screen-right = his **left** hand (the one with the watch), not his right.
  For a viewer this doesn't matter; in prompts, say "the hand on the right side of the frame" if it does.
- ⚠️ The voice pitch is higher than the "medium-low baritone" description, and Test 2 sits ~15 % higher
  than Test 1, so a voice drift is possible.
- ℹ️ At 360p the skin reads smooth and clean. Texture artifacts can only be judged at production resolution.

**Owner to judge by ear:** the Dominican accent level, word accuracy, the "curiosibasket"
pronunciation, voice consistency across the clips, and lip sync.
