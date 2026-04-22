---
title: English Content Factory — Auto-generating personalized English curriculum with Claude Code + Higgsfield
domain: 06-homeschool
type: analysis
audience: Richard (Ark Academy) & JP homeschool
created: 2026-04-14
updated: 2026-04-14
sources:
  - "[[higgsfield-integration]]"
  - "[[moomoo-academy-architecture]]"
tags:
  - wiki/06-homeschool
  - english
  - higgsfield
  - claude-code
  - automation
  - ark-academy
share_link: https://share.note.sx/apeaz9vw#Omckj6Oxbnlje9vN4S8i7fdWJaQtk0CLuKYVqnIZxcA
share_updated: 2026-04-14T14:59:46+09:00
---

# English Content Factory

> A system that produces **personalized English learning assets — videos, images, audio, and worksheets — on a per-learner basis** with a single natural-language prompt to Claude Code. Built for small-scale homeschools, micro-schools, and learning pods (2–20 learners).

**Bottom line**: The same mechanism that powers a D2C marketing funnel can power a learner-centric content pipeline. Swap "customers" for "learners," "funnel stages" for "learning cycles," and the rest is identical.

---

## 1. Why this works — structural isomorphism

Marketing and pedagogy share the same underlying shape: **segmented audiences × content pillars × sequenced stages × feedback loop**. If you have a working automation for one, the other is mostly free.

| Marketing funnel | Learning pipeline |
|------------------|-------------------|
| Audience segments | Learner profiles |
| Content pillars (brand, product, story…) | Language domains (Phonics, Vocab, Listening, Speaking, Reading, Writing) |
| Funnel stages (Awareness → Trust → Convert → Retain) | Learning cycle (Intro → Drill → Apply → Review) |
| ICP definitions | Individual learner profiles (level, interests, growth areas) |
| Content DB (Notion) | Learning DB (Notion) |
| Distribution: social + e-commerce | Distribution: email + iPad/AirDrop + printout |

→ **Same engine, different outputs.**

---

## 2. Stack

| Layer | Role | Tool |
|-------|------|------|
| **Intent parsing** | Turn teacher's 1-line prompt into a production plan | Claude Code (Opus/Sonnet) |
| **Knowledge** | Curriculum, learner profiles, context anchors | Obsidian wiki (markdown) |
| **State** | Weekly topics, completion status, difficulty tracking | Notion DB |
| **Generation** | Images, videos, voice-overs, lipsync | **Higgsfield.ai** (`/soul`, `/dop`, `/keyframes`, `/speak`), ElevenLabs (TTS) |
| **Assembly** | Subtitles, BGM, captions, color grade | FFmpeg + Pillow (or Final Cut) |
| **Delivery** | Email + iPad AirDrop + print-ready PDFs | Gmail API + local folder sync |
| **Loop** | Post-lesson feedback → next-week adjustment | Notion + Clova Note / Otter transcription |

All layers are open-source or pay-per-use APIs. No annual subscriptions required.

---

## 3. The one-line prompt

The teacher types natural language; Claude Code unpacks the full workflow.

```
"This week's topic: farm animals. Make a package for each learner at their level."
"Aaron needs more phonics practice on letter B. 10-minute set."
"Sharon's writing assignment: introduce our ranch, plus pronunciation check video."
"Weekend challenge: foreign-visitor role-play script, one part per learner with video prompts."
```

No templates. No forms. The assistant reads the learner profiles, picks the right Higgsfield endpoints, and assembles the package.

---

## 4. Architecture

```
[Teacher: 1-line prompt]
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Claude Code (teacher agent)                              │
│  1. Parse intent → topic, vocab set, duration            │
│  2. Load learner profiles from wiki:                     │
│     • level, strengths, growth areas, cautions           │
│  3. Pull Notion state:                                   │
│     • last week's performance, difficult items           │
│  4. Choose per-learner track + Higgsfield endpoints      │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────── Per-learner parallel pipelines ───────────┐
│                                                       │
│  Track A — Narrative / Advanced                       │
│    ├─ /soul: captioned illustration cards             │
│    ├─ /keyframes: 6-panel storyboard                  │
│    ├─ /dop: 30-sec B-roll with narration              │
│    └─ Writing prompt (open-ended)                     │
│                                                       │
│  Track B — Drill / Independent                        │
│    ├─ /soul: vocab flashcards (10×)                   │
│    ├─ /speak: native-pronunciation avatar (10×)       │
│    └─ Listening quiz via ElevenLabs TTS               │
│                                                       │
│  Track C — Phonics / Visual                           │
│    ├─ /soul: letter posters (5 words per letter)      │
│    ├─ /dop: 3-sec looped animations (5×)              │
│    └─ /speak: encouragement card in parent's voice    │
│                                                       │
└───────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Delivery                                                 │
│  • Email → each learner's address                        │
│  • AirDrop folder → iPad (MP4 + PDF)                     │
│  • Notion entry:                                         │
│    {week, topic, learner, domain, assets[], done, note}  │
│  • QR card for offline field-work / homework             │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Feedback loop                                            │
│  • Transcribe lesson (Clova/Otter) → pronunciation gaps  │
│  • Difficult items queued for next week's review track   │
│  • Teacher rating → adjusts difficulty automatically     │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Personalization is profile-driven, not prompt-driven

The 1-line prompt is the same; the output diverges because the **learner profile** is loaded automatically. Example profile fields:

```yaml
name: [learner]
age: 9
grade: 3
strengths: [language sense, storytelling]
growth_areas: [perfectionism — safety needed]
learning_style: narrative, deep questions
cautions:
  - twin-sibling comparison: forbidden
  - screen time weekly cap: 20 min
preferred_tracks: [A-narrative]
anchor_context: "daily life on a Jersey dairy ranch"
```

Claude Code reads these and the **same prompt** produces a narrative-rich package for one learner and a phonics-heavy package for another.

---

## 6. The "context anchor" trick

Generic English curricula teach "apple, orange, book." But if a learner lives on a dairy farm, the vocabulary becomes:

- Cow = **Daisy** (a specific cow they milk every morning)
- Barn = the actual building they enter daily
- Hay = what they stack on weekends
- Milk = what's in their glass at breakfast

Feed real photos into Higgsfield `/soul` as reference images, and the generated flashcards show **their world**, not a stock illustration. Learning transfer accelerates because the vocabulary attaches to lived memory.

**For Ark Academy**: swap the anchor. If learners live near a harbor, it's "boat, net, tide, sail." If they're in a maker-space context, it's "solder, circuit, chassis, firmware." The architecture is agnostic; the anchor is local.

---

## 7. Worked example — "farm animals" week (3 learners)

| Learner | Track | Assets produced | Tools | Credits |
|---------|-------|-----------------|-------|---------|
| Advanced (age 9, narrative strength) | A | 30-sec "A Morning with Daisy" video | `/keyframes` + `/dop` | ~10 |
| Advanced | A | 3 writing-prompt cards | `/soul` | ~3 |
| Independent (age 9, drill) | B | 10 vocab flashcards | `/soul` | ~10 |
| Independent | B | 10 pronunciation avatars | `/speak` | ~15 |
| Phonics (age 7) | C | 5 "B is for ___" posters | `/soul` | ~5 |
| Phonics | C | 5 × 3-sec looped animations | `/dop` | ~8 |
| Phonics | C | Parent-voice encouragement card | `/speak` | ~2 |
| All | — | Lesson script + SRT captions | ElevenLabs / local | — |

**Weekly total**: ~53 credits ≈ **$2.65**
**Monthly (4 weeks, 3 learners)**: ~$10–12
**Scales linearly**: 20 learners ≈ $70–80/month in generation cost

Compare to typical outsourced custom content: $500–2,000/month per program.

---

## 8. Higgsfield endpoint reference (verified 2026-04-14)

All endpoints discovered via reverse-engineering the SDK error feedback loop. See companion note `higgsfield-integration.md` for full details.

| Endpoint | Purpose | Minimum payload |
|----------|---------|-----------------|
| `POST /soul` | Text → image | `{prompt, style_id, seed}` |
| `POST /dop` | Image → short video | `{input_images[], input_images_end[], prompt, seed, motions[{id, strength}]}` |
| `POST /keyframes` | Storyboard frames | `{prompt, seed}` |
| `POST /speak` | Lipsync (image + audio) | `{input_image{type,image_url}, input_audio{type,audio_url}, prompt}` |
| `POST /soul-id` | Personalized avatar (consented images required) | credit-gated |

Auth header: `Authorization: Key <KEY_ID>:<KEY_SECRET>`
Base URL: `https://platform.higgsfield.ai`
Python SDK: `pip install higgsfield-client`

---

## 9. Safety & ethics (non-negotiable)

- [ ] **Biometric consent**: Never train `/soul-id` on a learner's face without explicit written parental consent. Document the consent.
- [ ] **Data privacy**: Learner DB stays private. No public share URLs. No public model fine-tuning.
- [ ] **AI pronunciation is a supplement, not a replacement**: pair every AI-voiced asset with real human conversation practice.
- [ ] **NSFW filter**: Higgsfield returns an `NSFW` status for flagged outputs; auto-discard and log.
- [ ] **Screen-time ceiling**: Set a weekly cap per learner; track it in Notion.
- [ ] **Age-appropriate prompts**: for under-10 learners, avoid photorealistic human generation; prefer illustration styles.
- [ ] **Review before delivery**: teacher approves every asset before it reaches the learner — the system drafts, the teacher ships.

---

## 10. MVP implementation checklist

1. **Notion DB**: `Learning_Content_DB`
   ```
   {week, topic, learner, domain, assets[], difficulty, duration, completed, feedback_note}
   ```
2. **Claude Code skill**: `english_content_factory` with triggers like `english`, `phonics`, `vocab`, `week plan`
3. **Reference-image library**: a folder of anchor photos (your ranch, your harbor, your maker-space) that Claude can upload as Higgsfield references
4. **Delivery pipeline**: Gmail MCP → per-learner inbox, triggered weekly (cron or manual)
5. **First pilot**: one topic, 3 learners, 1 week. Teacher reviews, logs feedback, iterates next week.
6. **Feedback instrumentation**: post-lesson Notion form (5 seconds per learner) → auto-adjusts next week's difficulty

---

## 11. Portable beyond English

The same factory produces **any subject** where the output can be expressed as image/video/audio + worksheet:

- **Math**: animated word-problem B-roll, manipulable diagrams
- **Science**: process animations (`/dop` for chemistry, phases of matter)
- **History**: illustrated timeline cards + narrated scenes
- **Music**: score cards + audio samples (ElevenLabs voices)
- **Art**: reference-style prompts for technique drills

Swap the subject-area wiki page; the engine is unchanged.

---

## 12. For Ark Academy specifically — adaptation notes

Suggested starter path for Richard's context:
1. **Decide the anchor**: what's the lived context of Ark Academy learners? Urban? Nature? Faith-centered? Maker?
2. **Profile 3 learners first**: pick 3 with the widest level spread. Write profiles in markdown (10 min each).
3. **Pick 1 subject, 1 topic**: run the factory for a single week. See the output, iterate.
4. **Decide your delivery channel**: email? LMS? printouts? iPads? The factory adapts.
5. **Budget**: $15–30/month generation cost for up to 10 learners, weekly. Scales sub-linearly with shared assets.
6. **Consent & privacy setup**: before pilot, get parental consent forms in writing for (a) AI-generated imagery involving learners, (b) voice cloning if using `/speak`, (c) retention of learning data in Notion.

---

## 13. Why this matters

Small homeschools and micro-schools historically can't afford the custom-tailored content that large institutions buy. AI content generation collapses that cost asymmetry. A 3-learner homeschool can now produce the same **quality and personalization** as a venture-backed edtech product, at **0.5% of the cost**, with **the teacher, not the vendor, holding the pedagogical steering wheel**.

The teacher writes one line. The system reads the learners. The content arrives tailored.

That's the architecture.

---

## 14. Cross-references

- `higgsfield-integration.md` — full Higgsfield API reference and discovered schemas
- `moomoo-academy-architecture.md` — operational architecture of the JP homeschool
- `subjects/english/README.md` — domain taxonomy (Phonics / Vocab / Listening / Speaking / Reading / Writing)
- Learner profiles: `profiles/*.md`

---

*Written by JP (MooMoo Ranch homeschool) for Richard (Ark Academy), 2026-04-14. Adapt freely.*
