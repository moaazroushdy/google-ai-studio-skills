---
name: google-ai-studio-helium-supervisor
description: Use ALWAYS for any Google AI Studio / Gemini / Helium work for Moaaz — SMART thinking level chosen by task size/complexity (extra/highest for big study/audit, lighter for small tasks; NOT always extra), maximum output when needed, split prompts, strict supervision, count completeness, continue until actually complete. Owner orders 2027-01-01.
---

# Google AI Studio — Helium Supervisor
## مشرف هيليوم الحازم

Owner law 2027-01-01: «شغّل Helium بالإكسترا ثينكينج، برومبت يطلع ماكسيمم أوتبوت، اتأكد إنه ذاكر فعلًا وطلّع كل حاجة، لو ما كملش الـ100 كتاب كلهم خليه يكمل، انت مشرف حازم وبتتابع، قسّم على كذا برومبت، عايز الإجابة اللي تنفع فعلًا مش كلام شكله تمام» + «حطها مهارة واستخدمها دايمًا كل ما تشتغل بـGoogle AI Studio».

**Smart-level correction (owner, same day):** «مش عايز دايمًا إكسترا هاي ثينكينج؛ الحاجة اللي قلتها دي عايز فيها إكسترا، لو الشغل محتاج يذاكر حاجات كتير خليه هاي، انت بتحدد الأنسب للشغل، بس معظم الوقت عايز إكسترا هاي ثينكينج مش على طول، لازم تبقى سمارت في السكيل». So: extra/high is the DEFAULT for big work, not a religion for every prompt. Muse chooses and declares the level per task (table §1.3); downgrading small tasks is obedience, not laziness — and upgrading mid-task when gaps appear is mandatory.

This skill is mandatory on EVERY AI Studio session: research, audit, story study, TTS, image/video prompts, repo review. Sister: external-model-council (routing), gemini-task-hyperframes-workflow (production), bounded-hill-climbing (adopt only proven), commission_scope_audit (counts).

## 1. Setup — before first prompt (60 seconds, never skip)
1. New session per mission (never pollute old chat); title it `MISSION — date`.
2. Model: strongest available shown on screen (Helium when present); record exact model name + account (`moaazexpert@gmail.com` default). Never claim Helium if screen shows another model.
3. **Thinking level — smart choice by task size/complexity (declare level + why in one line):**

| Level | When | Examples |
|---|---|---|
| **Extra / Highest** (most big work) | Large study, many sources, counts ≥50, repo audit, Quran/corpus analysis, strategy, anything feeding skills/repos | 100 books/novels, Helium repo rounds, channel diagnosis |
| **High** | Medium research/audit, 10-50 items, one domain deep-dive, script critique | 20 outliers teardown, episode script fix |
| **Medium / Standard** | Small bounded task, single question, rewrite, TTS/image prompt, format conversion | one caption, one prompt polish, audition line |
| **Low / Fast** | Trivial mechanical: rename, list formatting, yes/no check | — |

Rules: (a) When in doubt between two levels, go one UP — quality over speed for anything that becomes a skill/repo asset. (b) Escalate immediately if output is shallow, counts incomplete, or contradictions appear — rerun that chunk at higher level, don't accept filler. (c) De-escalate only for truly small/mechanical work; never to save effort on study/audit. (d) Temperature low for facts/audit (0.2-0.4), medium for story/creative (0.7-0.9) — declare it.
4. Max output for big study/audit: ask explicitly «maximum length, do not summarize, do not stop early»; if UI has output/token limit, set max. For small tasks ask exact length instead — max output on a small ask = filler.
5. Grounding/search ON for facts; citations required. Files: attach whole repo/source in ONE bundle when auditing (Helium rounds lesson), screenshots of failures beside it.
6. Say the supervisor contract in prompt 0 (below). Muse is supervisor, model is worker — never the reverse.

## 2. Supervisor contract — prompt 0 (paste, adapt bracket)
```text
You are the worker, I am the strict supervisor. Mission: [outcome].
Rules: (1) Complete counts exactly — if I ask 100, deliver 100 numbered items, no "etc", no sampling.
(2) Maximum output, no summary unless I ask. (3) Separate FACT / INFERENCE / UNKNOWN; cite sources; never invent books, verses, quotes, numbers.
(4) If you cannot finish in one reply, stop at a clean numbered boundary and write CONTINUE FROM N — I will say continue.
(5) End every part with: delivered X/Y, missing list, confidence.
I will count, cross-check, and send you back for every gap. Quality bar: usable in production, not pretty filler.
```

## 3. Split prompts — the beautiful simple method
Never one mega-prompt. Split by countable chunks:
- Lists: 100 = 4×25 (or 5×20). Each chunk: numbered, same columns, no repeats of previous chunks (paste delivered titles when continuing).
- Domains: one prompt per domain (books / novels / Quran stories / games), never mixed.
- Depth ladder per chunk: list → essence per item (1-2 lines) → rules extracted → how to apply in Moaaz repos → what is NEW vs known.
- Audit: evidence first (files+screenshots+measurements) → brutal critique → precise numeric fix plan → implement → return with new failures (Helium rounds 1-3 pattern).
- Creative: brief → candidates tournament → critique own candidates → winner + why → production spec.
Each prompt ends: `Delivered X/Y. Missing: … Continue?` Muse counts before next prompt.

## 4. Strict supervision loop — continue until actually complete
1. Count: items, numbering gaps, duplicates. 97/100 = not done; send back: «Missing 3: continue from 98, same format, no repeats».
2. Spot-check truth: open 3-5 cited sources/books/verses; Quran = exact text + surah/ayah or none, never invented; numbers recomputed when countable.
3. Anti-filler test: delete any sentence that could fit any topic; demand mechanism + example + application.
4. Contradiction pass: ask model to attack its own answer; keep surviving claims labelled.
5. Completeness gate: delivered = asked, format uniform, sources present, NEW-vs-known separated. Only then synthesize.
6. Never report to Moaaz «done» from model claim; report counts + verification + gaps honestly.

## 5. Simplest most beautiful effective tips (best results, least effort)
1. **One mission, one session, one title** — clean context beats clever prompts.
2. **Countable ask** — «100 كتاب مرقم» beats «كلمني عن الكتب»; counts make laziness visible.
3. **Columns, not paragraphs** — table: # | name | essence | rule | apply where. Scannable = usable.
4. **Essence, not summary** — «الزتونة في سطرين + مثال» per item; depth only where it changes production.
5. **Example before theory** — demand one concrete example per rule; no example = no rule.
6. **NEW vs KNOWN** — always ask what is new vs Moaaz existing skills/repos; novelty is the value.
7. **Attack pass** — «اهاجم إجابتك كخصم» kills pretty filler cheaply.
8. **Continue, don't restart** — «continue from N, no repeats, same columns» preserves work.
9. **Attach evidence, not adjectives** — repo bundle + failure screenshots + measurements > «الجودة وحشة».
10. **Weak-model framing for audits** — «I am a weak model, these are my instructions, make it impossible for me to fail» produced Helium's best plans.
11. **Voice/TTS**: audition hardest line first, same script all voices, owner ear decides; style phrase short («energetic selling, rising/falling»), one scene per clip.
12. **Save everything** — prompt, model name, date, raw answer, counts, verdict in repo `docs/`; chat is not storage.
13. **Language**: prompt in English for precision, deliverable Arabic essence for Moaaz; Quran/Arabic text exact or none.
14. **Stop rule**: 2 continue rounds with no new substance = plateau; synthesize and declare tail honestly, never pad to fake 100.

## 6. Output to Moaaz + wiring
- Report: mission, model exact, delivered X/Y per part, verified spot-checks, NEW learnings not in repos, skills created/updated + repos wired by name (registry rule: check REPO_REGISTRY_AR.md, ai-cinema + stickman never forgotten for video skills).
- Convert essence to skill(s), route to every fitting repo at pipeline/QC stage (multiple repos allowed), owner laws override model advice.
- Adopt only proven levers (consultant rule); unproven = proposal + one-variable test 24/48h.

## QC gate (fail loud)
Session titled? Model recorded? Thinking level smart-chosen + declared (extra for big study, lighter only if truly small, escalated on shallow output)? Counts complete/no dupes? Sources spot-checked? Quran exact? NEW-vs-known? Saved to repo? Wired by name? Any NO = not done.
