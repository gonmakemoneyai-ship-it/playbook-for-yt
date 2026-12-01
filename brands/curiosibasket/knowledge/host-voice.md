# curiosibasket host — Dominican speaking style

Researched 2026-12-01 from Dominican press, Dominican linguistics papers and broadcaster profiles.
**[V]** = verified, with source. **[R]** = recommendation. No broadcast audio was listened to, so the
style notes come from print sources.

---

## 1. Locked voice description (use verbatim in every Gemini generation)

Keep quotation marks out of the voice text: in the prompt, quotes are reserved for spoken lines.

**EN (prompt version), v2, proposed for test 02:**
> Male, early 30s, Dominican Spanish speaker from Santo Domingo. Warm, medium-low baritone voice,
> smooth and confident. Brisk conversational pace with clear articulation of names and numbers.
> Moderate urban Dominican accent: soft aspiration of some final s sounds, relaxed -ao endings only in
> casual asides, bright Caribbean sing-song melody. No rural features, no r-to-l swaps, no exaggeration.
> Relaxed, unforced delivery of a knowledgeable fan talking basketball with a friend. Never shouting,
> never mocking.

v2 keeps the v1 **timbre and accent sentences word for word** and only changes the delivery: it drops
"smiling" and replaces "Upbeat, charismatic energy of a knowledgeable fan at a studio desk" with the
relaxed line above. The owner rejected the presenter-style enthusiasm of test 01.
(v1, used in test 01: "…smooth, confident and smiling… Upbeat, charismatic energy of a knowledgeable
fan at a studio desk…")

**ES (reference):**
> Hombre dominicano de unos 32 años, capitaleño. Voz cálida de barítono medio-grave, suave y
> segura. Ritmo ágil y conversacional, nombres y cifras bien articulados. Acento urbano dominicano
> moderado: aspiración suave de algunas "s" finales, terminaciones "-ao" solo en comentarios relajados,
> entonación caribeña melodiosa. Sin rasgos rurales, sin cambiar la "r" por "l", sin exageraciones.
> Entrega relajada y natural de un fanático conocedor hablando de baloncesto con un amigo. Nunca grita ni caricaturiza.

Write dialogue in **standard spelling** (e.g. "está", "lado") and let the voice description carry the
accent. Respelling the words (e.g. "tá", "lao") pushes the model toward caricature and can hurt lip
sync. Use clipped forms only where a Dominican would also write them ("pa'lante", "tá to'").

## 2. Personality [R]

- About 32, from Santo Domingo with family in Santiago, so he can reference the Cibao without using
  its accent. Played school and club ball, a regular at TBS games, follows Dominicans in the NBA and abroad.
- **Energy 5/10 on camera (revised 2026-12-01 after the owner's rejection of test 01):** a real
  commentator in an ordinary conversation, not a presenter. Relaxed and opinionated, thinking out loud.
  Dominican fans criticize constant shouting and catchphrase-heavy narration [V].
- **Register:** educated and colloquial. Grammar is standard; the Dominican flavor comes from word
  choice, melody and rhythm.
- **Humor:** affectionate *relajo* about rivalries such as Metros vs. Leones or the capital vs. the
  Cibao. He laughs at himself first and never imitates a regional accent.
- **Facts first:** statistics and names are always said clearly. Use one Dominicanism every
  15–20 seconds at most.

## 2b. On-camera behavior (what reads as a real person)

Owner verdict on test 01: eye contact, expressions, posture and gestures read as "a programmed AI
spokesperson". Observed in the owner's reference video (`reference-library/videos/ref-01-basketball.mp4`):
a real host at a studio microphone, studied frame by frame. He is not Dominican, but the behavior transfers.

- **The head is almost never still:** small tilts and turns, chin rising and dropping with the phrasing.
- **Gaze drifts off the lens mid-thought,** down and to the side. The eyes often half-close or squint
  while he forms a thought. He does not hold constant eye contact.
- **Expression is mostly neutral-relaxed,** with brief half-smiles. No sustained grin, no big reactions.
- **Hands rarely enter the frame.** The tight shoulders-up framing leans slightly into the microphone.
- **Dominican conversational shows** (*Hablan los Expertos*, *Abriendo el Podcast*, *Cuarto y Medio*) are
  multi-host conversations at microphones [V, from section 5 sources], so "talking with a co-host just
  off camera" is the natural frame. Watching their actual footage was not possible from this environment.

**Prompt consequence:** describe the situation and the qualities above. Never script individual smiles,
blinks, eyebrow lifts or gestures.

## 3. Accent level [V + R]

Target: **urban Santo Domingo, educated-relaxed (about 2 on a 0–4 scale).**

| Do | Don't |
|---|---|
| Light aspiration of some final s in casual phrases | Cibao "i" vocalization (comer → comei). Stigmatized in cultivated speech [V] |
| Keep a clear s in numbers, names and stats | r → l ("Puelto Rico") [V: popular/eastern feature] |
| "-ao" and "pa'" only in relaxed asides | Intrusive hypercorrect s [V: socially marked] |
| Non-inverted questions, e.g. "¿Qué tú crees?" [V] | Expletive "ello" (Cibao rural) [V] |
| Warm Caribbean melody, stretched vowel only on the big reveal ("¡Bruuutal!") | Swallowing whole syllables in data lines |

Sources: Klump, PUCMM (regional r/l features); López Morales and Alba (s-weakening drops with
education); Bradley 2006 (hypercorrect s); Acento on Cibao "i"; Harvard ReVista on Dominican
attitudes toward their speech. URLs are in §7.

## 4. Vocabulary

**Everyday Dominicanisms (safe):** ¿Qué lo que? (opener only) · tá to' · un chin · dique ("supposedly",
for myth-busting) · jevi · chévere · brutal · vaina (sparingly) · ¡diache! · chercha · aplatanarse ·
quedarse con el moño hecho · fanaticada · mi gente / familia.

**Basketball as written in Dominican press [V]:** encestar · lluvia de triples · donqueo (dunk; more
common there than "clavada") · tapón · bandeja · puntos en la pintura · triple doble · refuerzo
(import player) · sacar de abajo · barrer la serie · dar cátedra · poner contra la pared · salir airosos.

**Signature expressions [R]:**

| Expression | When |
|---|---|
| ¿Qué lo que, familia? | Opener, once per video |
| ¿Qué tú crees? | Rhetorical question before a reveal |
| Dique… | Sets up a myth he is about to bust |
| Un chin de historia | Into a history beat |
| ¡Brutal! | Highlight reaction |
| Eso está jevi | Cool trivia, jerseys, atmosphere |
| ¡Diache! | Genuine surprise at a number |
| Tá to' | Closing or confirming |
| Sacaron de abajo / Dieron cátedra | Comebacks / dominant performances |
| Se quedaron con el moño hecho | Near-misses |
| Ese refuerzo ya se aplatanó | Imports who have adapted |
| Como decía el Tío Frank: ¡apunten dos! | Rare, credited homage to Frank Kranwinkel [V] |

**Openers:** "¿Qué lo que, familia? Bienvenidos a curiosibasket." · "Fanaticada, hoy les traigo una que
ni ustedes se la saben." · "Mi gente, agárrense que hoy hay un chin de historia."

**Sign-offs:** "Tá to', familia. Nos vemos en la próxima." · "Esto fue curiosibasket. ¡Pa'lante
siempre!" · "Gracias, fanaticada. Nos vemos en la cancha."

**Avoid:**
- Profanity: coño, carajo, MMG, "singa…", cuero.
- "Ta de pinga" (contains a vulgar word).
- Viral dembow tags such as "upracha" (no meaning of their own, and they date quickly).
- Insults: chopo/chopa (classist), pariguayo.
- "Tíguere" as praise (mixed connotation).
- "Acho" (sounds Puerto Rican).
- Caricature phonetics and constant shouting.

## 5. Reference voices [V]

- **Frank "El Tío Frank" Kranwinkel:** called the most popular Dominican basketball narrator. His
  "¡apunten dos!" is one of the most-used phrases in Dominican sport.
- **Ernesto Kranwinkel:** TBS Distrito narrator (Tele Unión / Megavisión) with NBA broadcast
  experience. Co-host of *Hablan los Expertos*. Associated with the calls "Con la mica" and "Grandeeee"
  (the meaning of "con la mica" is not verified).
- **Ernesto Jerez:** from Santiago, ESPN Deportes play-by-play, Emmy winner.
- **Roosevelt Comarazamy:** pioneer of TBS and NBA broadcasts in the DR; Hall of Fame 2019.
- **Podcasts:** *Hablan los Expertos* (El Nuevo Diario), *Cuarto y Medio* (El Piso Digital),
  *Abriendo el Podcast*, *La Manada* (Leones). **LNBRD TV** is the league's YouTube channel.

## 6. Open items

- No broadcast audio has been listened to yet. The avatar test clips are the first real check of how
  the voice sounds.
- Unverified: the meaning of "con la mica"; whether Frank and Ernesto Kranwinkel are related.
- Brand name pronunciation assumed **cu-rio-si-BÁS-ket**. Owner to confirm.

## 7. Sources

- https://elnuevodiario.com.do/abadina-deberia-homenajear-a-frank-kranwinkel/
- https://deultimominuto.net/deportes/baloncesto/kranwinkel-marte-ugarte-y-santana-conforman-cadena-de-transmision-del-barias-para-tbs-distrito-2025/
- https://elnuevodiario.com.do/hablan-los-expertos-el-nuevo-diario-podcast/
- https://espnpressroom.com/us/bios/jerez_ernesto/
- https://eldia.com.do/fallece-historico-cronista-deportivo-don-roosevelt-comarazamy/
- https://eldia.com.do/fanaticos-anoran-narradores-y-comentaristas-del-pasado/
- https://elnuevodiario.com.do/franklyn-mirabal-monotono/
- https://www.elcaribe.com.do/opiniones/jerga-popular-dominicanay-mas/
- https://www.elcaribe.com.do/opiniones/la-peculiar-jerga-criolla-y-2/
- https://acento.com.do/opinion/mas-bueno-que-el-diablo-8994376.html
- https://acento.com.do/cultura/chercha-9001224.html
- https://acento.com.do/opinion/aplatanarse-tropicalizar-8850128.html
- https://acento.com.do/opinion/atiguerearse-tiguerear-8602210.html
- https://revistes.uab.cat/isogloss/article/view/57
- https://espndeportes.espn.com/basquetbol/fiba/nota/_/id/12415127/justin-minaya-seleccion-republica-dominicana-lesion-baja-copa-mundial-fiba
- https://www.elcaribe.com.do/sin-categoria/mauricio-baez-corona-sub25/
- https://www.degruyterbrill.com/document/doi/10.1515/shll-2024-2009/html
- https://escholarship.org/content/qt1xp5625d/qt1xp5625d.pdf
- https://spanish.ucdavis.edu/sites/g/files/dgvnsk2341/files/inline-files/Bradley%202006%20Spanish%20Rhotics%20and%20Dominican%20Hypercorrect%20s.pdf
- https://investigacion.pucmm.edu.do:443/estudios-europeos/Documents/Conferencia-PUCMM-Klump.pdf
- https://acento.com.do/cultura/los-cibaenos-hablan-con-la-i-observaciones-sobre-la-vocalizacion-9540218.html
- https://revista.drclas.harvard.edu/dominican-spanish-and-standard-spanish-how-dominicans-think-about-the-differences
- https://eldia.com.do/upracha-frases-y-expresiones-se-viralizan-e-integran-al-habla-cotidiana/
- https://acento.com.do/cultura/la-choperia-esta-aqui-9096596.html
