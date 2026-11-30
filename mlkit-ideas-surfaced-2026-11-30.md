# ML Kit Ideas Surfaced — 2026-11-30

*Run of the `mlkit-idea-browser` skill. This skill **generates and scores** on-device AI opportunities for the Android ML Kit team against live research — it is not a community idea board, so there are no authors or vote counts. The "metadata" below is the real signal this pipeline produces: idea **type** (A–G), **verdict**, **opportunity score (1–10)**, and **evidence status**. One idea is taken deep each run; the rest are this run's scored runners-up.*

**Status vs. last run:** no prior ledger or report existed in this workspace — this is the first recorded run, so every idea below is new.

---

## ⭐ Recommended (taken deep) — high-priority

### 1. ML Kit Content Safety API
- **Description:** A one-line, on-device, multi-category harm classifier that scores developer-supplied user text and images (hate, harassment, sexual, violence, self-harm) and returns tunable per-category confidences — never leaving the device — for the moderation Google Play already requires every UGC app to do.
- **Type:** G (Trust, Safety & Compliance) · **Verdict:** Build — via developer preview · **Opportunity: 7/10 ("Strong but contested")**
- **Why high-priority / trending now:** Google Play policy *in force* mandates developer-run content classifiers; the EU DMA forces Google to expose on-device models by **1 Aug 2027**; and Google's own **Perspective API shuts down 31 Dec 2026**, pushing thousands of integrations to seek a replacement this month. No vendor ships a managed on-device user-content moderation API today.
- **Evidence status:** Gap confirmed (independently, plus 5-agent research). Demand strong and converging (nsfwjs 9k★, cloud market $1–6/1k images, Bumble open-sourced its own, Apple ships on-device nudity detection). Feasibility PASS on compute; quality is the open risk. Durability + substitute risk are the soft spots.
- **Full report:** `mlkit-idea-content-safety-2026-11-30.md`

---

## Runners-up (scored, not taken deep)

### 2. On-device GenAI evaluation & regression harness
- **Description:** A build/CI/on-device harness that lets a developer measure whether their Gemini Nano feature's output quality changed between app or model releases — the thing they currently cannot see.
- **Type:** D (Tooling) · **Status:** Viable; lost this run.
- **Note:** Apple shipped an Evaluations framework + token accounting at WWDC26; ML Kit publishes a prose "evaluate prompt quality" page with *no code*. Sharp, clean gap — but weaker why-now and reads as "copy Apple."

### 3. GenAI capability/availability + output-stability contract
- **Description:** A managed status + delivery contract so apps stop hand-writing the same `checkFeatureStatus` + model-download + quota + fallback boilerplate, with a commitment that output format doesn't drift across model refreshes.
- **Type:** C/E (Developer Experience / Delivery & Lifecycle) · **Status:** Strong platform privilege; lost on surface size.
- **Note:** The clearest developer-voiced pain in the ML Kit issue tracker (silent, unobservable model-download failures). Overlaps the DMA remedy.

### 4. GenAI reach below the Nano bar (tiered small-model path)
- **Description:** A single API a developer writes once that executes a graceful small-model path on the ~96% of the fleet that can't run Gemini Nano, surfacing (not hiding) the quality tier.
- **Type:** F (Reach) · **Status:** Addresses the product's defining 3.7%-reach tension; lost on feasibility.
- **Note:** Honest quality story on sub-8GB devices is weak, and it competes with Google's own expanding Nano-4 roadmap.

### 5. On-device neural TTS developer API
- **Description:** A modern on-device text-to-speech API for offline read-aloud and accessibility, replacing Android's decade-old parametric `TextToSpeech`.
- **Type:** A (New Capability API) · **Status:** Genuine whitespace; lost on durability/feasibility.
- **Note:** Picovoice charges for Orca; Apple's newer on-device model added speech generation; Google has no answer. But it's a heavy new generative-model commitment, not a cheap classifier.

---

*Highlighted as trending: Idea #1 — it is the only one with a dated regulatory clock (Play policy + DMA 1 Aug 2027) **and** a dated market vacuum opening in 31 days (Perspective API shutdown). Reconfirm the AppBrain sizing inputs and the AICore-classifier-reuse assumption before acting (see the full report's Open Questions).*
