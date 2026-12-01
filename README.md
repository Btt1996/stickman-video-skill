# Make a Stickman Video — a Claude Code skill

A Claude Code skill that walks you through producing a complete stickman animation video, one question at a time: **language → format → topic → story → character → scene prompts → animation → voiceover → music → edit plan**.

It is the corrected, production-tested version of the "one prompt" stickman workflow circulating on YouTube, with the traps fixed:

- **Language layer first (new):** the very first question is *English or Arabic?* — it drives the narration language (Egyptian dialect by default for Arabic), the TTS voice (`en-US` / `ar-EG`), captions (with proper Arabic RTL shaping) and the suggested titles, while all image/animation/music prompts stay in English, which is what the image models follow best.
- **No more misread numbers:** every choice list has unique labels (T/I/L/S/C), every answer is read back in full words, and the scene-count division is shown and confirmed — no more "13 scenes for a 12-scene video".
- **Honest free-tier math:** Flow's free tier is 50 credits/day and Veo 3.1 Lite costs 10 credits a clip (5 clips/day); full-quality Veo is not free. ElevenLabs' free plan carries **no commercial licence**. Long Gemini music tracks need a paid plan; free gives ~30 seconds. The skill plans around the real limits instead of pretending everything is free, and never suggests multi-account workarounds.

## Install

**Personal (all your projects):**

```bash
git clone https://github.com/Btt1996/stickman-video-skill.git
mkdir -p ~/.claude/skills
cp -r stickman-video-skill/.claude/skills/make-stickman-video ~/.claude/skills/
```

**Per-project:** copy the `.claude/skills/make-stickman-video` folder into your project's `.claude/skills/` directory.

## Use

In Claude Code, run:

```
/make-stickman-video
```

or just ask: *"Help me make a stickman video."* The skill asks one question at a time and keeps a `stickman-project.md` file with every confirmed choice, the scene/narration table, and all prompts.

Don't have the skill installed? [`references/master-prompt.md`](.claude/skills/make-stickman-video/references/master-prompt.md) is the same workflow as a single drop-in prompt for any chat model.

## What you need

- [Google Flow](https://labs.google/fx/tools/flow) — character/scene images and animation (free tier, Lite model)
- Google AI Studio TTS — voiceover (default; Charon voice)
- [Gemini](https://gemini.google.com) — background music within your plan's limits
- Any editor — CapCut works; a code render (Remotion/ffmpeg) is the more reliable route

## Notes

- Flow output carries an invisible SynthID watermark even when the visible watermark is off.
- The skill stops before publishing and hands the finished video over for your explicit approval.

Built by [Ahmed Taboubi](https://github.com/Btt1996) — the workflow behind the stickman stories on the Btt stories YouTube channel (@Bttstoriess).
