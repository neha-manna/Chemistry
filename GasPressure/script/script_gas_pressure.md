# Gas Pressure — Script & Production Notes

Source recording: `WhatsApp Ptt 2026-12-15 at 18.26.35.ogg`, 258.39s (real lesson audio,
not TTS). Transcribed with `openai/whisper-base.en` (word-level timestamps), scanned for
chunk-boundary transcription glitches, and re-transcribed with `openai/whisper-small.en`
where needed. The audio file itself is untouched — only the transcript had glitches, which
were fixed before writing scene timings. The final "Mind map" scene is silent: a recap that
plays after the real audio ends.

## Glitches found and fixed

1. **Chunk-boundary hallucination/duplicate (~t=28.9–29.5s).** After the clean learning
   objectives sentence, Whisper hallucinated "Why do you believe that?" and then re-emitted a
   corrupted duplicate of part of the objectives sentence ("particles and draw before and off
   the diagrams..." — note "off" instead of "after") at backward-jumping timestamps. Both are
   chunk-overlap artifacts, not real speech — dropped, keeping only the clean objectives
   sentence and resuming cleanly at "Why do balloons get bigger as you blow them up?"

2. **"Take care." stuck-timestamp loop (~t=49.9–55.5s, ~49 repetitions).** All pinned at the
   same timestamp — a classic hallucination loop masking real content. Recovered by extracting
   the t=48–57s window and re-transcribing directly with `whisper-small.en`: "Before a race,
   technicians pump up tyres to a lower pressure than they need in the race. The air pressure
   in the tyre increases as it heats up." This also fixed a 3rd, smaller issue: the original
   transcript's "racing cotides reach 100 degrees Celsius" is corrected to "racing car tyres
   reach 100 degrees Celsius" (ASR mishearing).

## ASR corrections (transcript only, audio unchanged)

- "Hardest temperature affects pressure, hotter and hotter." → "How does temperature affect
  pressure?" (heading)
- ",healing down," → "Cooling down," (heading)
- "less softening" → "less often"
- "Statewise meant by gas pressure" → "State what is meant by gas pressure" (review question)
- "Explained by adding more air increases..." → "Explain why adding more air increases..."
  (review question)
- "How explain why a plastic bottle collapses" → "Explain why a plastic bottle collapses"
  (review question)

## Scenes

1. **Opening** (0–29.54s) — title card: "Gas Pressure", with the hook question.
2. **A balloon hook** (29.54–58.22s) — why balloons get bigger when you blow them up; the
   real-world hook about racing car tyres heating up during a race (includes the recovered
   glitch content).
3. **What causes gas pressure?** (58.22–79.78s) — particles colliding with container walls;
   force per unit area = gas pressure.
4. **More particles, more pressure** (79.78–107.68s) — a stretchy container (balloon) simply
   expands; a sealed container can't, so pressure rises instead.
5. **Temperature and pressure** (107.68–142.82s) — hotter particles move faster and collide
   more often, so pressure rises; enough heat and a balloon bursts.
6. **Cooling down** (142.82–184.36s) — a sealed plastic bottle in the freezer: particles
   slow down, collide less, pressure drops, bottle collapses — then returns to shape once
   it warms back up and pressures re-equalize.
7. **Review** (184.36–258.39s) — three practice questions with their answers (state what gas
   pressure means; explain why more air raises pressure in a container; explain why a bottle
   collapses in the freezer), each with the real thinking-pause before its answer.
8. **Mind map** (silent, 13.3s) — recap of all four main ideas.
