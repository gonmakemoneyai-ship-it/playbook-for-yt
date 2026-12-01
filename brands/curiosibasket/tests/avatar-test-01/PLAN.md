# Avatar test 01 — two 5 s Gemini Omni Flash 1.2 clips at 360p

Status: **awaiting owner approval. Nothing has been generated.**
The exact request bodies, including the full prompts, are in `requests.json`.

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

## Test 1: Dominican speech, voice quality, lip sync

Spoken line (11 words, at about 2.8 words/s): **"¿Qué lo que, familia? Bienvenidos a curiosibasket. ¡Hoy viene una brutal!"**

Checks: the Dominican accent sits at the target level (not neutral, not caricature) · every word is
correct (transcribe) · "curiosibasket" pronunciation · lip sync · voice timbre matches the
description · no burned-in text · nothing extra after the last word.

## Test 2: expressions, body movement, hand gestures, identity

Action: glances at the tablet → surprised half-smile → turns back to camera (a profile-to-front turn
that tests the contact sheet) → small head shake → right hand open-palm gesture, left hand flat on the
desk → short laugh → leans back.
Spoken line (5 words): **"¡Diache! ¿Ustedes vieron ese tapón?"**

Checks: face matches both references through the head turn · hands and fingers are anatomically
correct · gestures are natural, not theatrical · skin texture is not waxy · polo, logo and set are
consistent · no camera movement or cuts.

## Cost (quoted live)

| Clip | Quote ref | Credits |
|---|---|---|
| Test 1 | `quote:iV7qhG9baCJNRUFcofT8Hg` | 3.75 |
| Test 2 | `quote:Wpl2D-d2byyDHzhfCntXbw` | 3.75 |
| **Total** | | **7.50** of a 1,000-credit balance |

## Known risks

- Likeness filter: Google's filter may block photoreal references of a real person (`content_blocked`).
- The polo logo and the framed jersey's lettering may be garbled.
- Spanish is not officially evaluated, so word errors are possible.

## Results

*(to be filled in after generation: job IDs, frame contact sheet, transcript, issues, fixes)*
