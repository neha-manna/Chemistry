# Diffusion — Script & Production Notes

Source recording: `WhatsApp Ptt 2026-12-15 at 18.32.28.ogg`, 259.85s (real lesson audio,
not TTS). Transcribed with `openai/whisper-base.en` (word-level timestamps), scanned for
chunk-boundary transcription glitches, and re-transcribed with `openai/whisper-small.en`
where needed. The audio file itself is untouched — only the transcript had a glitch, which
was fixed before writing scene timings. The final "Mind map" scene is silent: a recap that
plays after the real audio ends.

## Glitch found and fixed

**Stuck-timestamp loop (~t=169–174.7s): "One, two, three, four, five, five, five, five"**, all
pinned at the same timestamp — a hallucination loop that invented a false "counting" sequence
masking real content. Recovered by extracting the t=167–176s window and re-transcribing
directly with `whisper-small.en`: "...are invisible, so how do we know they exist? One piece
of evidence is diffusion in gases and liquids. In 1827, Robert Brown found evidence of the
[movement of particles]..." — this bridges cleanly into the original transcript's next clean
sentence ("...although he did not know it at the time").

## ASR corrections (transcript only, audio unchanged)

- "brown roman gas" / "roman gas" → "bromine gas" (the reddish-brown gas used in the classic
  diffusion demo)
- "Particles have air in their mind before and after the lid is removed, not to scale." →
  "Particles are drawn before and after the lid is removed, not to scale." (diagram caption)
- "What effect does it affect diffusion speed?" → "What factors affect diffusion speed?"
- "Strategic sets of the parameters shown on the right is a demonstrated fusion." → "The
  practical setup shown on the right demonstrates diffusion." (describing the HCl/NH₃ tube
  diagram)
- "before heating another particle" → "before hitting another particle"
- "post-leaving water particles" → "fast-moving water particles"
- "bronian motion" → "Brownian motion"
- "Suppose the video." → "Pause the video." (practice-question prompt)
- "Question two" → "Question B" (for consistency with "Question A")

## Scenes

1. **Opening** (0–46.52s) — title card: "Diffusion", with the hook question (covers the
   bromine-gas-jar demo narration, title, and learning objectives).
2. **What is diffusion?** (46.52–75.68s) — particles in gases and liquids moving randomly;
   over time they spread from where there's lots of them to where there's few.
3. **What affects diffusion speed?** (75.68–98.92s) — the three factors (temperature,
   particle size, state), then a closer look at temperature: hotter particles diffuse faster.
4. **Particle size: the HCl / NH₃ tube** (98.92–139.2s) — the classic tube demo: HCl and NH₃
   evaporate from cotton wool at opposite ends, diffuse toward each other, and meet to form a
   white ring closer to the HCl end — because HCl's bigger, heavier particles diffuse more
   slowly.
5. **State: gas, liquid, solid** (139.2–163.12s) — diffusion is fast in gases (particles far
   apart), slower in liquids (closer together), and doesn't happen in solids (particles can't
   move from place to place).
6. **Evidence: Brownian motion** (163.12–206.36s) — particles are invisible, so how do we know
   they exist? Robert Brown's 1827 observation of jiggling pollen grains, later explained by
   Einstein as fast-moving water particles colliding with the pollen — named Brownian motion
   (includes the recovered glitch content).
7. **See it yourself** (206.36–221.02s) — everyday evidence: dust specks drifting randomly in
   a beam of light at the cinema.
8. **Review** (221.02–259.85s) — two practice questions (draw before/after diffusion diagrams;
   list the three factors that affect diffusion speed, with its answer), closing with "Thank
   you for watching."
9. **Mind map** (silent, 13.3s) — recap of all four main ideas.
