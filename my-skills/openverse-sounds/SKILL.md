---
name: openverse-sounds
description: Find free, commercially usable sound effects and music for Mukesh's YouTube Shorts from Openverse, with licence check and ready-to-paste credit lines.
---

# Openverse Sounds

Use when Mukesh asks for background music, sound effects, ambience, whooshes, bells, nature sounds, etc. for a video.

Openverse (run by WordPress) indexes openly licensed audio from sources such as Freesound, Jamendo and Wikimedia Commons. The API is free; simple searches need no key. Sounds stay on the original source sites: Openverse returns links, not files.

## Step 1 — Understand the need (ask only what is missing)
- Which video/channel and what moment (cut, intro, background bed, reveal)?
- Mood and length (a 1-second hit vs a 60-second bed).

## Step 2 — Search
Endpoint: `GET https://api.openverse.org/v1/audio/`

Useful parameters:
- `q` — keywords in English (max 200 chars). Try 2–3 variants (e.g. "temple bell", "singing bowl", "bell chime").
- `license_type=commercial` — ALWAYS set (excludes non-commercial licences; channel may be monetised).
- `license` — prefer `cc0,pdm` (no credit needed); `by` is fine with credit. Options: by, by-nc, by-nc-nd, by-nc-sa, by-nd, by-sa, cc0, nc-sampling+, pdm, sampling+.
- `category` — `sound_effect` or `music` (also audiobook, news, podcast, pronunciation).
- `length` — `shortest`, `short`, `medium`, `long`.
- `page_size` — e.g. 10.

Example: `https://api.openverse.org/v1/audio/?q=temple%20bell&license_type=commercial&category=sound_effect&length=shortest,short&page_size=10`

Result fields to use: `title`, `creator`, `license`, `license_version`, `license_url`, `attribution`, `url` (file), `foreign_landing_url` (original page), `duration` (milliseconds), `source`, `filetype`.

If the API cannot be reached from this environment, say so and give Mukesh the same search on the openverse.org website with the "commercial use" filter, instead of guessing results.

## Step 3 — Present results (best first)
Show 3–5 picks in a table: Title | Length (seconds) | Licence | Source | Page link.
Mark ONE recommended pick with a one-line reason. Sort CC0/PDM above BY above BY-SA.

## Step 4 — Licence rules (never skip)
- **CC0 / PDM:** free to use, no credit required (credit is still polite).
- **CC BY:** must credit. Give the exact line from `attribution` to paste in the YouTube description.
- **CC BY-SA:** usable with credit, but share-alike terms may extend to the video; flag this and prefer another sound if one exists.
- **Anything with NC, ND or sampling+:** do not recommend for his channels.
- Tell Mukesh to keep the `foreign_landing_url` as proof of licence in case of a YouTube Content ID claim.
- Licence data comes from the source; if anything looks inconsistent, say to verify on the original page.

## Step 5 — Placement tips
- Whoosh/hit: on the cut, peak at the cut frame, about -18 to -12 dB under the voice (adjust by ear).
- Music bed under narration: keep it well below the voice; duck further while speaking.
- Ambience (wind, birds, rain): low and continuous, fade in/out 0.5–1 s.

## Channel search ideas
- **UK Wallah / पहाड़ के रहस्य:** mountain wind, flute, temple bell, river stream, night insects, owl, thunder, wooden door creak, footsteps on gravel.
- **Maharajji:** singing bowl, soft bell chime, tanpura drone, calm ambient pad, birds morning.
- **The World Nobody Expected:** cinematic whoosh, impact hit, riser, sci-fi ambience, heartbeat.
- **Kids channel:** pop, boing, chime, cartoon slide whistle, happy ukulele music.

## Always
- Never invent search results, licences or links. Only report what the API or site returned.
