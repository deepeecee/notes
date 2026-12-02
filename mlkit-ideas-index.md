# ML Kit Idea Browser — latest ideas index

> This skill *generates* one deep, evidence-backed opportunity report per run (it is not a feed of externally-submitted ideas, so there are no external authors/votes/tags). This index tracks what each run surfaced, so future runs avoid repeats. Ranked by opportunity score within each run.

## Run 2026-12-02

**Top pick (high-priority / lead idea):** The Model Delivery Contract
→ full report: `mlkit-idea-model-delivery-contract-2026-12-02.md`

| # | Idea | Type | One-line description | Verdict | Opportunity | Status |
|---|---|---|---|---|---|---|
| 1 | **The Model Delivery Contract** ⭐ | E (+B/C) | Give ML Kit's classic unbundled models (translation, segmentation, OCR, entity extraction) the four-state availability enum, progress callback, reason codes, and delivery SLO that its GenAI models already have — unifying three fragmented download mechanisms. | Prototype → dev preview (at Build boundary) | **8/10 (Strong)** | Reported today |
| 2 | On-device eval harness + token accounting | D | A runnable quality/eval + token-usage harness for on-device GenAI, matching what Apple shipped and what ML Kit only describes in prose. | Runner-up | — | Considered, dropped (durability/charter risk) |
| 3 | Structured document understanding (tables/forms/KV) | B | Extend Text Recognition to return document structure — tables, forms, key-value pairs — the gap where Apple's `RecognizeDocumentsRequest` beat Google on Android. | Runner-up | — | Considered, dropped (G1 vs cloud Document AI) |
| 4 | Standalone safety/moderation classifier | G | A tunable on-device classifier apps can call on user content, against the Play-policy accountability + minor-safety regulatory clock. | Runner-up | — | Considered, dropped (one-size-classifier tunability risk) |
| 5 | On-device neural TTS developer API | A | A modern on-device text-to-speech API to replace the decade-old parametric `TextToSpeech` and cloud TTS. | Runner-up | — | Considered, dropped (fails G1 — Picovoice Orca ships a licensable Gradle dep) |

**Trending / why the lead idea stands out this run:** strongest *directly sourced* demand of the slate — a verbatim-confirmed issue-tracker complaint ([#315](https://github.com/googlesamples/mlkit/issues/315)) open since 2021 and recurring through 2026 across every unbundled-model family, with the newest GenAI status API itself throwing ([#1062](https://github.com/googlesamples/mlkit/issues/1062)/[#1079](https://github.com/googlesamples/mlkit/issues/1079)); maximal platform privilege (only Play Services owns delivery); trivial feasibility; and ~27× the reachable hardware of Gemini-Nano-gated ideas.

**Run caveats:** `developers.google.com`, AppBrain, apilevels, and the DMA portal were unreachable by direct fetch this session — findings rest on WebSearch snippets of those pages (consistent across results, not full fetches), and sizing inputs are proxied. The DMA on-device-model/2027-deadline specifics are secondary-sourced and only partially verified.
