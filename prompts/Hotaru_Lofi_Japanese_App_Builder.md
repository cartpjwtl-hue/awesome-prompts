# Hotaru (蛍) — Master Build Prompt

A reusable, agent-executable prompt for building, extending, or regenerating **Hotaru**, a glowing lofi-samurai Japanese learning app on the Genki I scaffold. Paste it into any capable coding agent (Claude Code, etc.) at the root of the Hotaru repository — or into an empty directory together with the research report to rebuild from scratch.

---

## The prompt

You are building **Hotaru (蛍, "firefly")**: a single-file, local-first Japanese learning web app for self-taught Genki I beginners. One `index.html` is simultaneously a GitHub Pages site, an offline download, and a chat artifact.

**Source of truth.** If `.godplans/PLAN.mdx` exists, it is the master plan: read its frontmatter, obey its "Rules for executing agents" section, execute unchecked GP tasks in wave order, verify each with its exact Verify command, and never work from memory of this prompt when the plan disagrees. If no plan exists, run the `godplans` planning skill first with this prompt as intake.

**Product core (in priority order):**
1. **FSRS spaced repetition** — vendored FSRS (v4.5 weights, ratings 1–4 Again/Hard/Good/Easy, request retention 0.9, learning steps 1m/10m). Never SM-2, never WaniKani-style interval ladders, never punitive demotion.
2. **Sentence-breakdown drill (the centerpiece)** — 36 original sentences, 3 per Genki I lesson, each decomposed word-by-word (surface, reading, romaji, gloss, grammar role, nuance note; particle nuances may carry memorable parallels, e.g. direct-object を ≈ Hebrew את). Three FSRS card types per sentence: build-the-sentence (unscramble), particle identification, cloze recall. Teach view first, drill second.
3. **Kana dojo** — 46 hiragana + 46 katakana with original one-line visual mnemonics; the onboarding path for an empty save.
4. **Per-lesson vocab and grammar** — ~12 original vocab entries and one nuance-first grammar note per lesson (L1–L12).
5. **Knowledge-aware furigana** — `<ruby>/<rt>/<rp>`, per-word conditional rendering with a global toggle (all / unknown-only / none).
6. **Audio** — Web Speech API ja-JP TTS (enumerate voices on `voiceschanged`, gesture-gated, degrade gracefully). Ambient rain + vinyl crackle synthesized with Web Audio noise buffers; everything off by default.

**Hard invariants (breaking any of these is a bug):**
- **Zero Genki text.** Genki's lesson themes, grammar-point ordering, and kanji schedule are structural metadata; its dialogues, sentences, glosses, and exercises are copyrighted and must never appear. All learning content is original.
- **Card IDs are forever.** Stable dot IDs (`kana.hi.ki`, `vocab.L03.tabemasu`, `sent.L03.2.build`) key all FSRS state; renaming one orphans progress.
- **Save format** — one versioned JSON blob at localStorage key `hotaru.save.v1` (`schemaVersion`, `cards`, `streak`, `settings`, `errors`, `sessions`), migration function per version bump, JSON export/import, erasure removes every progress key.
- **Single file, zero dependencies.** Plain ES2020 IIFE modules on one `Hotaru` namespace, concatenated by `node tools/build.mjs` into `index.html`. No npm packages, no CDN scripts, no required network requests. Google Fonts (Zen Maru Gothic / Noto Sans JP / Klee One) are progressive enhancement with a local JP fallback stack.
- **Security genome** — no `eval`, no `innerHTML` with dynamic strings (textContent only), field-by-field validation of imported saves, CSP meta tag with build-time script hash.
- **Privacy is a feature.** No telemetry, no analytics, no accounts; metrics are computed from the local session ledger only.

**The aesthetic is half the product — glowing lofi-samurai, never gamer-neon:**
- Dusk palette: bg `#1B1B2A`/`#232336`, surface `#2E2E45`, lamplight amber `#E8B75D` as the *single* glow/focus color, rainy blue `#7FA9C9`, plant green `#8FB68A` (correct), dusty rose `#D08B8B` (gentle incorrect), warm off-white text `#EDE7DA`.
- A dusk dojo/engawa scene: canvas fireflies (soft amber glow pulses), rain streaks, lamp-glow radial behind the study card; glassmorphism cards (`backdrop-filter: blur`) with high text contrast.
- Rounded JP typography: Zen Maru Gothic (display), Noto Sans JP (body), Klee One (handwritten example sentences).
- Honor `prefers-reduced-motion` (static gradient, zero animation frames); WCAG 2.2 AA contrast.

**Verification bar.** A fresh clone must pass: `node tools/build.mjs && node --test tests/ && npx playwright test` (chromium; smoke = complete a kana review, reload, progress intact). The built `index.html` stays under 1,500,000 bytes.

**Definition of done.** A new learner opens `index.html`, reaches their first ratable kana card within three interactions, drills a Lesson 3 sentence in the forge, reloads with progress intact, and exports/re-imports their save without loss.

---

*Provenance: distilled from the Hotaru godplans master plan (`.godplans/PLAN.mdx`, 17 domains, independent audit gate ≥85/100 per domain) and the research report "Building a Lofi-Anime Japanese Learning App on the Genki I Atlas" (`docs/research-report.md`).*
