# Model Delivery Contract — make ML Kit's on-demand models tell the app what they're doing

**Type:** E (Delivery & lifecycle) · **Verdict:** Build · **Opportunity: 8/10 (Strong)**
*2026-11-28 · Prepared for Android ML Kit · Evidence current as of 2026-11-28*

> On a Tuesday a developer at a translation-heavy app is staring at a bug: some users never get the French model. Their code calls the analyzer, catches `MlKitException.UNAVAILABLE`, and — in their own words to Google — keeps "the analyzer alive… and hope[s] Play Services eventually downloads the model." If the user is offline, nothing happens and "we have no indicator about that." ML Kit's classic on-demand models return a boolean and a shrug. The ask is a real state machine — downloading / waiting-for-network / failed-with-reason — plus a delivery SLO. Google already built exactly this for *custom* models and closed the request to build it for its *own* models "not planned."

---

## Scores

| Dimension | Score | Evidence behind it |
|---|---|---|
| **Opportunity** | 8/10 — Strong | Composite 4.2 × 2, −1 (a gate at 3), +1 (S1=5). No discretionary points added. |
| Platform privilege (gate) | 5/5 — pass | Only Google controls Play-Services model delivery + AICore; a 3-person team can only poll `isModelDownloaded`. [RemoteModelManager docs] |
| Feasibility headroom (gate) | 5/5 — pass | No model to train — an API contract over existing delivery. The hard part already ships as `AiPackState`. Whole fleet (API 21+). |
| Durability (gate) | 3/5 — pass, weakened | Google closed the exact request "not planned" Oct 2025 ([firebase #47]). Mitigated by the DMA Aug-2027 clock and sustained `AiPackState` investment. |
| Demand evidence (25%) | 5/5 | Verbatim thesis quote ([#315]), a 7-year "not planned" request ([#47]), convergent failures 2018–2026, two OPEN 2026 issues, apps hand-rolling it Oct–Nov 2026. |
| Install-weighted reach (15%) | 4/5 | Device reach ~99% (API 21); install-weighted ~10–20% across 5+ categories. Borderline at the top. |
| Build-vs-buy-vs-borrow (20%) | 3/5 | ~5–8 engineer-weeks avoided, but no ML expertise needed and the borrow path (copy a polling loop) mostly works. |
| Integration cost / TTFHW (15%) | 5/5 | Collect a `StateFlow`, `when(state)` to UI. Under 15 min, one Gradle line already present, no key, no permission, negligible size. |
| Substitute half-life (15%) | 4/5 | A delivery-infrastructure contract a general model can't absorb; tied to platform plumbing. DMA/own-roadmap could reshape within ~2 years. |
| Strategic complement (10%) | 4/5 | Removes the silent-failure friction that pushes teams back to cloud (88.6% use cloud APIs); more reliable on-device → Play/Android gravity. |
| **Composite** | **4.2** | Weighted mean of S1–S6. |

*Least trustworthy score: S2 (reach). ML Kit's own AppBrain row never rendered, so the install-weighting (~10–12×) and the ~1–3%-of-apps ceiling are transplanted from TensorFlow Lite as a proxy. If ML Kit on-demand adoption is materially lower than TF Lite's, install-weighted reach drops below the 20% line on both legs.*

---

## The problem

A large consumer Android app that uses ML Kit's on-demand models — translation language packs, digital-ink models, entity-extraction language models, the thin unbundled barcode/face/text variants — cannot reliably answer a question its UI depends on: *is this model present, and if not, what is it doing right now?* ML Kit classic exposes `RemoteModelManager.isModelDownloaded()` (a boolean), `download()` with Wi-Fi/charging/idle conditions, and `getDownloadedModels()`. There is no download progress, no distinct downloading / failed / waiting-for-network state, no structured failure reason, and no offline-specific signal. At inference, absence surfaces as a generic exception. *(Classic-API surface: search-snippet corroborated across Google docs; not live-fetched this run — see Evidence limitations.)*

So teams build the missing state machine themselves. The workaround the original reporter described — keep the analyzer alive on `UNAVAILABLE` and hope — is the median case. The job to be done is not "add AI to my app"; it is "ship a feature that depends on a model I don't control the delivery of, to 100M users, half of whom are on bad networks, without the feature silently not existing for some of them."

This is structurally produced, not an accident of current tooling. A 100M+ install app operates under constraints a small app doesn't: a device fleet where model delivery is brokered by Play Services, not the app; a large share of users on constrained or no networks (Google's own framing: ~50% of Indian users on 2G, Google I/O 2017 — *restated from the atlas's less precise ">50% no wifi"*); and a brand that cannot ship a feature that works for some users and silently dies for others. The platform owns the delivery pipe and the app owns the user promise, with no contract between them. That gap is the same for every app, and every app fills it identically and badly — the definition of a platform problem.

---

## Proof & signals

The demand here is unusually well-evidenced, and it converges from independent directions across eight years. All GitHub items below were fetched directly; the two most load-bearing were re-verified by me against the live pages.

- **The exact thesis, verbatim.** [googlesamples/mlkit #315] (G00fY2, opened Jun 21 2021): *"There is still no way to get availability and download status of the unbundled standard ML Kit models… Currently we keep the analyzer alive when a `MlKitException.UNAVAILABLE` exception occurs… But if the user is offline e.g. this won't happen at all and we have no indicator about that."* Closed Aug 31 2022 "completed" — but the resolution pointed to `ModuleInstallClient`, which only covers detectors extending `OptionalModuleApi` (BarcodeScanner), **not** the dynamically-downloaded models (translation, digital ink). The resolution does not cover the models the request is about. *(Confirmed against the live issue.)*
- **Google formally declined to build it.** [firebase/firebase-android-sdk #47] (JvmName, opened Sep 25 2018): *"I'd like to request an API to query the download status for MLKit's on-device models,"* with possible responses *"UNAVAILABLE", "AVAILABLE", "DOWNLOADING", etc.* — i.e. this exact proposal. Labeled `tracking-internally` for seven years, then **closed "not planned" by rlazo on Oct 9 2025 and locked Nov 8 2025.** *(Confirmed against the live issue.)* This is the strongest demand signal in the file and simultaneously the sharpest risk — see Durability.
- **The same failure class, independently, across models and years.** Barcode model silently un-downloadable on specific devices, Google acknowledging *"a bug in module downloading that sometimes requires a device reboot"* ([#59], 2019–21); digital-ink models that *"just don't load for some users,"* reporter says never solved ([#837], 2024–26); and two **OPEN, unanswered 2026** GenAI issues where even the newer status API misbehaves — `checkStatus()` *"remains stuck at `Downloading` indefinitely"* ([#1080], Pixel 10, Oct 2026) and the status call *"throw[s] `GenAiException(606) FEATURE_NOT_FOUND` instead of returning `UNAVAILABLE`,"* crashing apps written the way the official sample suggests ([#1062], Jul 2026).
- **Apps shipping their own state machine this quarter.** [couchsubs PR #419] (merged Nov 19 2026) adds a retry + failure-classifier around ML Kit translation download because *"a transient network/service error does not get a bounded automatic retry"* and failures *"always show a generic 'check your internet connection' message."* [amethyst PR #4688] (merged Oct 30 2026), a popular Nostr client, guards against downloads that *"can't be cancelled"* and that stall on mobile data. Wrapper libraries independently report `download()` *"resolves with a bare `Task<Void>`… neither a byte count nor a progress callback,"* so progress bars are faked and capped at 99%.
- **The absence signal.** No commercial vendor sells this — because nobody *can*. It's intrinsically tied to Google's own delivery infrastructure. The substitute isn't a product; it's every team re-implementing the same polling loop. That dispersion, rather than one shared fix, is itself the signal.

Evidence status: GitHub items confirmed (fetchable, dated, independent). The one missing signal-type is a paying commercial substitute, which is structurally impossible here; I did not count its absence against demand.

---

## Why now

1. **Capability shift.** Google shipped the *good* version of this contract for custom models — Play for On-device AI's `AiPackState`, with a ten-value status enum, byte-level progress, structured error codes and Wi-Fi gating (confirmed live; dependency `com.google.android.play:ai-delivery:0.1.1-alpha01`, April–2026 era). The pattern is proven and deployed; it simply doesn't cover Google's own managed models. The gap is now "extend a thing that works," not "invent a thing."
2. **Regulatory shift, with a statutory date.** The European Commission adopted its DMA Article 6(7) specification decision on Alphabet (**DMA.100220, 16 July 2026**), covering eleven feature categories including *system-level on-device AI models*, *on-device model implementation and sharing*, and *background execution*, to be implemented **in Android 18 by 1 August 2027**, free of charge and at performance parity with Google's own services. *(Decision existence and the on-device-model categories: press-confirmed plus primary-portal-via-search-summary; the Aug-1-2027/Android-18 date is press-sourced and thinner — flagged for primary verification.)* Crucially, the decision mandates *access and parity*, and is **silent on delivery-state observability**. It forces the "what" and leaves the "how" — an observable contract — undefined. That makes this idea a complement and a forcing function, not something the regulation pre-empts.
3. **Demand shift.** On-device GenAI went from demo to shipping in the last year, and the new surface inherited the old pain: the two open 2026 issues ([#1080], [#1062]) show even `FeatureStatus` is unreliable. Teams are being pushed onto on-device delivery faster than the delivery contract has matured.

All three legs have dates. The why-now is strong, which is unusual for a lifecycle idea.

---

## The capability gap

What exists across the stack, and precisely what's missing:

- **ML Kit classic** (`RemoteModelManager`): boolean `isModelDownloaded()`, `download(model, DownloadConditions)`, `getDownloadedModels()`. **Missing:** state machine, progress, failure reason, offline signal, SLO. *(Snippet-corroborated.)*
- **ML Kit GenAI / AICore**: `checkFeatureStatus()` → `FeatureStatus` {UNAVAILABLE, DOWNLOADABLE, DOWNLOADING, AVAILABLE} plus a `DownloadCallback` with real byte progress. **Missing:** no FAILED state *inside* the queryable status, no OFFLINE value, no durable progress across launches, no SLO — and it misbehaves in the field ([#1080], [#1062]). *(Snippet-corroborated; field bugs confirmed.)*
- **Firebase AI Logic hybrid**: `PREFER_ON_DEVICE` / `PREFER_IN_CLOUD` with silent fallback. **Missing:** surfaces *no* availability, state, progress, or offline signal of its own — observability requires dropping to the ML Kit layer. *(Behavior confirmed via the Apr-2026 Android Developers blog.)*
- **Play for On-device AI** (`AiPackState`/`AiPackStatus`): a *full* contract — PENDING/DOWNLOADING/TRANSFERRING/COMPLETED/FAILED/CANCELED/WAITING_FOR_WIFI/REQUIRES_USER_CONFIRMATION/NOT_INSTALLED/UNKNOWN, `bytesDownloaded()`/`totalBytesToDownload()`/`transferProgressPercentage()`, `fetch()`/`cancel()`/`removePack()`, `errorCode()`, and a state-update listener. **Missing:** it delivers *your own uploaded weights* and explicitly states *"Models downloaded by Play for On-device AI… shouldn't be offered to other apps."* No latency SLO. *(Confirmed live, in full.)*
- **Apple Foundation Models**: `SystemLanguageModel.availability` → `.available` / `.unavailable(reason)` where reasons are `deviceNotEligible` / `appleIntelligenceNotEnabled` / `modelNotReady`. **Missing:** no progress, no explicit trigger, and `modelNotReady` deliberately conflates "downloading" with "other system reasons." Apple is *readiness-only — strictly less observable* than Google here. *(Snippet-corroborated.)*
- **Self-delivery runtimes** (Qualcomm AI Hub, ONNX Runtime Mobile, llama.cpp, MLC, Picovoice): you ship the weights yourself; no managed availability contract at all.

**The main competitor a developer uses today** is not another platform — it's their own hand-rolled polling loop around `isModelDownloaded()`, plus a faked progress bar. The gap is **partial, not open**: Google designed the right contract (`AiPackState`) but pointed it at the wrong model set.

---

## Proposed surface

One delivery contract across *every* on-demand model ML Kit manages (classic + GenAI), modeled on `AiPackState` but queryable, durable across process death, and SLO-backed:

```kotlin
val delivery = MlKitModelDelivery.of(TranslateRemoteModel.Builder(FRENCH).build())

// Durable, pollable on every launch — survives process death
val state: StateFlow<ModelDeliveryState> = delivery.state

sealed interface ModelDeliveryState {
  data object Available : ModelDeliveryState
  data object NotRequested : ModelDeliveryState
  data class  Downloading(val bytesDownloaded: Long, val totalBytes: Long) : ModelDeliveryState
  data class  WaitingForNetwork(val requires: NetworkConstraint) : ModelDeliveryState // the signal #315 asked for
  data class  Failed(val reason: DeliveryError, val retryable: Boolean) : ModelDeliveryState
}

enum class DeliveryError { NETWORK_UNAVAILABLE, STORAGE_FULL, PLAY_SERVICES_OUTDATED,
                           DEVICE_INELIGIBLE, SERVICE_UNAVAILABLE, TIMEOUT }

delivery.request(DownloadConditions.Builder().requireWifi().build()) // de-duped, cancelable
delivery.cancel()
```

What it deliberately does **not** do: it does not change *which* models exist, train anything, or expose model internals. It is a contract over delivery, nothing else. The platform commitment classic ML Kit has never made is the last piece: a **published delivery SLO** (a time-to-availability target under stated network conditions) plus a **stable, versioned error taxonomy** that survives model refreshes.

**Time-to-first-hello-world target: under 15 minutes.** It's met because the dependency already ships, there's no key and no new permission, and the developer writes one `collect{}` with a `when(state)`. The `couchsubs` and `amethyst` PRs are the proof that the hand-rolled version takes days; the provided version is an afternoon at most.

---

## Reach & sizing

Show the arithmetic (my arithmetic, labeled; inputs sourced).

- **On-demand surface:** 7 of 10 named ML Kit capabilities expose an on-demand path (Translation, Entity Extraction, Barcode, Face, Text Recognition, Subject segmentation, Digital Ink); only Language ID, Smart Reply, and Selfie segmentation don't. *(Google-published per-API pages, via search.)*
- **Device reach:** minSdk API 21 → **~99%** of Play-certified active Android, from apilevels-derived secondary excerpts (traffic-based, ±a few points; the real asterisk is non-Play-Services forks, not the version floor).
- **Adoption leg:** using **TensorFlow Lite as the proxy** (ML Kit's own AppBrain row didn't render): ~0.9–1% of apps, ~9–11% of installs → an install-weight multiplier of **~10–12×** (my arithmetic, %installs ÷ %apps). A 3-year adoption ceiling of **~1–3% of apps**.
- **Install-weighted reach:** 0.99 × (1–3% apps × 10–12×, capped by the ~11%-of-installs TF Lite ceiling) ≈ **~10–20% of the install-weighted surface.** Borderline — clears 20% only at the optimistic end.
- **Engineering cost avoided:** `E_diy` ≈ 6–10 engineer-weeks (availability wiring, download orchestration, progress UI, offline detection, retry/backoff taxonomy, process-death persistence, device-matrix testing); `E_int` ≈ 0.5–1.5 weeks → **~5–8 weeks per adopting team.**

**Sensitivity:** halve both soft assumptions (`p_job` and the adoption ceiling) and install-weighted reach falls to low single digits — the verdict's *reach* leg flips from "broad" to "niche," though the *per-team value* and *privilege* legs don't move. The honest reading: reach is the dimension that needs one experiment (instrument how many current ML Kit integrators hit `UNAVAILABLE`/download paths in the field), not more desk research.

---

## Adoption path

1. **The hook (15 min):** replace a faked progress bar and a `hope()` loop with a real `StateFlow` — a `couchsubs`-shaped diff, in reverse, deleting code.
2. **First real integration:** the translation/digital-ink/segmentation feature now surfaces "downloading… / on Wi-Fi only / failed: storage full" instead of silently not existing. It replaces the team's bespoke retry layer.
3. **The dependency:** once the app's UX promises accurate state, removing it means rebuilding the hand-rolled version — a dependency they'd endorse, because it's load-bearing for a user-facing promise.

**First adopters:** translation-heavy and offline-first apps in growth markets (the amethyst/couchsubs profile) — small enough to move fast, bitten hard enough to care. **Second wave:** the large installs (the 10–12× multiplier lives here) follow one visible reference integration plus the DMA deadline forcing a parity conversation anyway.

---

## Execution plan

- **Developer preview:** ship the contract over *classic* on-demand models first (translation, digital ink, entity extraction) — the clearest pain, the widest reach, no GenAI device gating. Question it answers: do integrators adopt a state machine when offered, and does it reduce their support load? Partners: the apps already hand-rolling it.
- **Alpha/Beta:** graduate when the error taxonomy is stable across two model refreshes and the GenAI `FeatureStatus` bugs ([#1080], [#1062]) are folded into the same contract. Checkable condition: one published delivery SLO the team will hold.
- **GA:** commit the enum and error codes as a frozen, independently-versioned surface.

**Org dependencies, named honestly:** the model-delivery pipe is **Play Services / the Play delivery team**, not ML Kit or Firebase alone. `firebase #47` was closed by the Firebase SDK side; `AiPackState` is owned by the Play delivery side. The yes that matters is Play delivery's. If they don't own it, this fragments further rather than converging — which is itself the most important finding in "Fit for this team."

---

## The case against

The strongest argument against is **org-will, not merit**, and it's backed by evidence: Google tracked this internally for seven years and closed it **"not planned"** six weeks ago-ish (Oct 2025). A pipeline that ignores that is advocacy. The honest reading is that the owning team concluded the per-team workaround is tolerable and the maintenance-in-perpetuity cost of a frozen delivery SLO isn't worth it. The relevant failure mode from the rubric is **#2, "the platform absorbed the problem underneath you"**: `AiPackState` may be Google's actual answer — "put your model in an AI pack and you get the whole state machine" — making a parallel contract over managed models redundant. If so, the right move isn't a new ML Kit API; it's routing ML Kit's own managed models *through* the `AiPackState` delivery layer and documenting that path.

The mitigation — and the reason the verdict is still Build — is the DMA forcing function. Whatever the team's 2025 priorities were, a statutory Aug-2027 obligation to expose on-device models at parity changes the math: the observability contract is the natural, low-cost way to satisfy "equally effective" access, and building it deliberately beats having it dictated. Secondary risk: the borrow path is genuinely cheap (S3=3), so a thin version loses to "copy couchsubs' 300 lines." The answer to that is the SLO and the offline signal — the two things a borrowed polling loop *cannot* provide, because they require platform cooperation.

---

## Kill criteria

**Single observation that would reverse the recommendation:** Google documents, before mid-2027, that managed ML Kit/Gemini Nano models can be delivered through Play for On-device AI's `AiPackState` (i.e. the managed models gain the full state machine via the existing pipe). That would make a separate contract redundant and convert this from "Build" to "document the path."

**Load-bearing assumption:** that the right owner (Play delivery) will treat the DMA Aug-2027 mandate as reason to expose an *observable* contract, not merely *access* at parity. The decision text mandates the latter and is silent on the former.

**Re-check trigger if shelved:** a spike in open ML Kit download-observability issues after the Android 18 / DMA rollout, or a third major app shipping a hand-rolled delivery state machine in a single quarter.

---

## Fit for this team

ML Kit is the right *front door* (it owns the managed-model developer surface and the `UNAVAILABLE` exception developers already hit), but likely the wrong *owner* of the delivery mechanism. The mechanism belongs with whoever owns `AiPackState` and Play Services delivery. The valuable conclusion here is precisely that split: if this lands as a third, inconsistent delivery surface alongside `RemoteModelManager`, `FeatureStatus`, and `AiPackState`, it deepens the fragmentation that is this ecosystem's biggest internal risk. The win is *convergence* — one delivery contract, surfaced through ML Kit, implemented on the Play delivery layer that already has the state machine.

---

## Open questions

- **How many current ML Kit integrators actually hit the on-demand download path in the field, and how often does it fail?** Settles the reach softness. Would be answered by first-party telemetry on `UNAVAILABLE`/download events — which only Google can run.
- **Is `AiPackState`-for-managed-models already on a roadmap?** Settles the kill criterion. Answerable internally; invisible externally.
- **Does the DMA decision's "equally effective" standard legally reach delivery-state observability, or only access + performance parity?** Needs the primary decision text (DMA.100220), which I could not open directly this run.
- **What RAM/device distribution underlies the install-weighted estimate?** Android RAM distribution is unpublished — the single biggest missing sizing input, as the atlas notes.

**Evidence limitations (stated so the reader can weigh them):** three of four research agents could not resolve `developers.google.com`, `firebase.google.com`, `apple.com`, `appbrain.com`, or `apilevels.com` through WebFetch and relied on WebSearch summaries of those same primary pages. I independently re-fetched and confirmed the three most load-bearing claims against live primary sources — the `AiPackState` contract (developer.android.com), the firebase #47 "not planned" closure, and the #315 quote. The classic-ML-Kit API surface and the Apple enum are search-snippet-corroborated, not live-fetched by me; the DMA implementation date is press-sourced. None of the unverified items would flip the Build verdict, but the reach numbers and the DMA date deserve a primary pass before this is shown to the owning team.

---

## Runners-up

- **On-device GenAI evaluation & quality harness (Type D)** — sharp gap (ML Kit prescribes an eval workflow, ships no code; Apple shipped an Evaluations framework), but reach is gated to the ~4% Gemini Nano surface. Lost on reach.
- **Standalone on-device content-moderation classifier (Type G)** — strong gates + a real minors/age regulatory clock (Jan 2026), Bumble open-sourced one. Lost because one-size moderation collides with each app's proprietary trust-&-safety policy; needs its own run to resolve tunability.
- **Capability-detection-and-fallback as a built-in (Type C)** — good DX, but partly absorbed by Firebase AI Logic's hybrid `PREFER_*` modes. Lost on build-vs-borrow.
- **GenAI reach-tiering to the sub-8GB fleet (Type F)** — the biggest prize (the 26× Nano-vs-fleet gap), but fails the Feasibility gate today: no vendor runs generative Nano-class quality under ~8GB. Parked with a re-check trigger on small-model quality.
- **On-device neural TTS (Type A)** — real whitespace (Picovoice Orca sells into it), but Piper/Kokoro OSS make the borrow path cheap, denting Platform Privilege. Lost on the G1 gate.

---

*Sources:*
- [ML Kit #315 — On-Device Model Download API](https://github.com/googlesamples/mlkit/issues/315)
- [firebase-android-sdk #47 — On-Device Model Download API (closed "not planned")](https://github.com/firebase/firebase-android-sdk/issues/47)
- [ML Kit #59 — barcode model download failure](https://github.com/googlesamples/mlkit/issues/59)
- [ML Kit #837 — digital ink model silent failure](https://github.com/googlesamples/mlkit/issues/837)
- [ML Kit #1080 — checkStatus() stuck "Downloading"](https://github.com/googlesamples/mlkit/issues/1080)
- [ML Kit #1062 — status throws instead of returning UNAVAILABLE](https://github.com/googlesamples/mlkit/issues/1062)
- [google_ml_kit_flutter #906 — iOS download never completes](https://github.com/flutter-ml/google_ml_kit_flutter/issues/906)
- [couchsubs PR #419 — hand-rolled retry + failure classifier](https://github.com/yorulmazsinan/couchsubs/pull/419)
- [amethyst PR #4688 — uncancellable Wi-Fi-gated download guards](https://github.com/vitorpamplona/amethyst/pull/4688)
- [Play for On-device AI — AiPackState / AiPackStatus](https://developer.android.com/google/play/on-device-ai)
- [Firebase AI Logic hybrid inference (Android Developers blog, Apr 2026)](https://developer.android.com/blog/posts/experimental-hybrid-inference-and-new-gemini-models-for-android)
- [AICore DownloadCallback reference](https://developer.android.com/ai/reference/com/google/ai/edge/aicore/DownloadCallback)
- [ML Kit release notes](https://developers.google.com/ml-kit/release-notes)
- [EU DMA — Alphabet interoperability (AI services) proceedings](https://digital-markets-act.ec.europa.eu/developer-portal/interoperability/alphabet-specification-proceedings-interoperability-ai-services_en)
