---
name: make-stickman-video
description: Guide the user through producing a complete stickman animation video — language choice, topic, story, character, scene image prompts, animation, voiceover, music and edit plan — using free AI tools (Google Flow, Google AI Studio TTS, Gemini). Use when the user wants to make a stickman video, a stickman story Short/Reel, or asks for the stickman workflow.
---

# Make a stickman animation video

Run this as a strict guided sequence: one question at a time, wait for the answer, read every choice back in full words before using it. Never merge stages, never draft later material early, and never reuse the same bare numbers for two different choice lists — every list gets its own labels (this fixes the classic bug where "2" for duration was misread across lists).

Keep a project file as you go: create `stickman-project.md` in the working directory and record every confirmed choice, the scene table, and all prompts in it.

## Stage 0 — Language (always first, before format or topic)

Ask exactly this, bilingually, and wait:

> Choose the video language / اختر لغة الفيديو:
> **EN** — English
> **AR** — العربية (Arabic)

Store the answer as the project language. It controls everything downstream:

- **Conversation:** talk to the user in the chosen language from now on.
- **Narration script:** written in the chosen language. For Arabic, default to Egyptian dialect for storytelling unless the user asks for another dialect or Modern Standard Arabic. For English, write natural, punchy, spoken-style lines.
- **Voiceover:** Google AI Studio TTS by default — voice Charon, `en-US` for English projects, `ar-EG` for Arabic projects — one audio file per scene, named by scene number.
- **Captions:** burned-in or sidecar captions in the chosen language. For Arabic, render with a font/toolchain that shapes Arabic correctly (RTL, e.g. Noto Sans Arabic + a shaping renderer); replace "…" with "..." in rendered captions if the font lacks the glyph.
- **Titles/descriptions** you suggest at handover: in the chosen language.
- **Image, animation and music prompts:** ALWAYS in English, whatever the project language is. Image models follow English prompts best; only the spoken/written story changes language.

## Stage 1 — Format

Ask: landscape **16:9** for YouTube, or vertical **9:16** for Shorts / Reels / TikTok? Record it — every image and video setting follows this choice.

## Stage 2 — Topic and idea

Offer topic families labelled **T1–T8**: everyday life stories, crime, mystery and suspense, light horror, history, tales with a moral, science fiction, comedy. The user may name their own topic instead. Then propose 15 one-line story ideas with strong hooks, labelled **I1–I15**, written in the project language. Wait for the pick.

## Stage 3 — Length and scene count

Ask for total length with labels **L1–L4** (30 seconds, 1 minute, 2 minutes, 3 minutes) or a length stated in words with its unit. Then ask for scene length with different labels **S1–S5** (4, 5, 6, 8, 10 seconds) or stated in words. Read each answer back in full and get confirmation. Then compute scenes = total seconds ÷ scene seconds, show the arithmetic out loud, round up if it doesn't divide evenly, and state the final scene count. Get confirmation. Do not write the story yet.

## Stage 4 — Story and narration table

Write the narration in the project language as one continuous voiceover, split into exactly the confirmed number of scenes. Present it as a numbered table: scene number + its exact voiceover line. This table is the backbone of the edit — save it in the project file. Ask whether the user wants changes; continue only on their go-ahead.

## Stage 5 — Character

Ask how to design the lead, labels **C1–C3**: you propose three character ideas and the user picks; the user describes the character; or skip and use a random stickman with no recurring lead. For proposals, give appearance, clothes, distinctive features and style, described in the project language. Then produce the ready-to-paste character prompt **in English**: stickman style, plain white background, full body visible, clean simple design. The character image is generated first and becomes the single reference attached to every scene generation — that is what holds consistency.

## Stage 6 — Scene image prompts

For each scene, in order, give: scene number, its narration line, and one detailed English image prompt (action, setting, camera angle, composition) instructing that the attached character reference keeps the same design, colours and style. Deliver two at a time, then wait for the user to ask for the next pair.

Generation notes to give the user (Google Flow, labs.google/fx/tools/flow): new project, Agent mode OFF, image mode, the aspect ratio from Stage 1, one output; paste the character prompt first, then each scene prompt **with the character image attached as a reference**. Nano Banana 2 Lite images are free; quotas change, so check Flow's current help pages before a production run.

## Stage 7 — Animation prompt

Give ONE English animation prompt reused for every scene: smooth natural stickman movement matching the scene's action, a subtle camera move, character design, colours, background and art style kept exactly as in the source image, natural timing, no exaggeration.

Be honest about Flow video pricing: the free tier is 50 credits/day and a Veo 3.1 Lite clip costs 10 credits (720p) — five clips a day on one account. Full-quality Veo is NOT free (100 credits/clip). Never suggest opening extra accounts to multiply the allowance. Flow output carries an invisible SynthID watermark even when the visible watermark is toggled off. If the scene count exceeds the daily allowance, split production across days or animate the stills with code (Remotion/ffmpeg camera moves and animated objects) instead.

## Stage 8 — Voiceover and music

- **Voiceover:** Google AI Studio TTS by default (see Stage 0 for voice/language), one file per scene so each clip can be matched to its line. Use ElevenLabs only if the user explicitly chooses it, and warn first: its free plan has no commercial licence, so free-plan audio cannot legally carry a monetised video, and paid-marked voices are off-limits on free.
- **Music:** give one English music prompt (mood, instruments, loop-friendly structure, sized to the confirmed length). In Gemini, long tracks (up to 3 minutes) need a paid plan; the free tier produces ~30-second tracks — loop one under the edit or use a royalty-free library track. Never promise a long free Gemini track.

## Stage 9 — Edit plan (voice first)

1. Voiceover goes on the timeline FIRST — it sets the length of the whole video and of each scene slot.
2. Lay each scene clip over its own line from the Stage 4 table; trim the edge or adjust speed to fit.
3. Music low under the narration; turn down any sound effects baked into generated clips.
4. Transitions and clip animations sparingly, varied, some scenes left plain.
5. Burn in captions in the project language (Arabic: shaped/RTL rendering, see Stage 0).
6. Prefer a code render (Remotion/ffmpeg) for reliability; if editing in CapCut, export normally after removing Pro-badged items — the cache-folder export workaround is fragile and breaks with app updates, so never build a schedule on it.

## Stage 10 — Verify and hand over

Check the finished video end to end: scene order, character consistency, audible voiceover on every scene, music level, correct aspect ratio, caption spelling in the project language. Then STOP: hand the file to the user and publish only on their explicit approval naming the destination.
