# The Model Delivery Contract — give ML Kit's classic on-device models the availability state machine its GenAI models already have

**Type:** E (Delivery & lifecycle), with a B (extension) core and a C (developer experience) payoff · **Verdict:** Prototype → developer preview (composite sits at the Build boundary; the regulatory clock argues for treating it as Build) · **Opportunity: 8/10 (Strong)**
*2026-12-02 · Prepared for Android ML Kit · Evidence current as of 2026-12-02*

*Badges: `Nobody has it — for the classic path` · `Apple shipped the richer signal` · `Regulatory clock (partially verified)` · `Weak per-app build-savings`*

> Right now an Android dev ships a translation feature, tests it on their Pixel, and it works. A user in Jakarta opens it offline on day one: `MlKitException.UNAVAILABLE`. The model never downloaded, there's no download-status API to check, no progress to show, no reason code to branch on — so the dev's code "keeps the analyzer alive and hopes," and the user sees a spinner that never resolves. That exact complaint has been open, verbatim, since 2021 and recurs across every unbundled ML Kit model through 2026. Meanwhile ML Kit's *own* GenAI APIs already expose a four-state availability enum and a download callback. This proposes closing that gap — across ~185–555M device-installs, on ~27× the hardware Gemini Nano reaches.

---

## Scores

| Dimension | Score | Evidence behind it |
|---|---|---|
| **Opportunity** | **8/10 — Strong** | composite 3.95 × 2 = 7.9 ≈ 8; no gate scored exactly 3; S1 is a 4 not a 5, so no +1 |
| Platform privilege (gate) | 5/5 — pass | Only Play Services owns on-device model *delivery*; nobody outside the platform can offer a delivery state or SLO for ML Kit's own models ([issue #315 resolution](https://github.com/googlesamples/mlkit/issues/315)) |
| Feasibility headroom (gate) | 5/5 — pass | Signalling, not ML. The exact shape already ships three times in Google's stack: Android's `SplitInstallSessionState` (DOWNLOADING/INSTALLED/FAILED + `bytesDownloaded()`), ML Kit GenAI's `FeatureStatus`, and Play's `AiPackState.transferProgressPercentage` |
| Durability (gate) | 4/5 — pass | Durable owned surface; a status enum won't drift. The one hard commitment — a delivery SLO — needs Play Services buy-in, which is the live durability risk |
| Demand evidence (25%) | 4/5 | [#315](https://github.com/googlesamples/mlkit/issues/315) verbatim-confirmed; convergence 2020→2026 across barcode, text, digital-ink, segmentation, translation, GenAI; [#1062](https://github.com/googlesamples/mlkit/issues/1062)/[#1079](https://github.com/googlesamples/mlkit/issues/1079) show the new status API itself throwing; propagates to [.NET MAUI #1063](https://github.com/dotnet/android-libraries/issues/1063). Discounted from 5: no willingness-to-pay or OSS-traction signal, because only the platform can supply the fix |
| Install-weighted reach (15%) | 4/5 | ~185–555M device-installs (mid ~350M), ~27× the reachable hardware of the 140M Nano base; just under the ">20% across 3+ categories" bar for a 5 (sizing proxied — AppBrain unreachable this session) |
| Build-vs-buy-vs-borrow (20%) | 3/5 | The borrow path (poll + spinner + retry) handles the happy path in ~a day; the ~20% a dev *can't* build — reason codes, the offline-no-indicator case, an SLO — is exactly the platform's to provide. Weakest dimension |
| Integration cost / TTFHW (15%) | 5/5 | One status call plus a callback; no API key, no new permission, negligible APK size, mirrors an API devs already know |
| Substitute half-life (15%) | 4/5 | No external substitute reaches platform-owned delivery. The only thing that makes it redundant is Google shipping it itself — piecemeal, per-API, which is the risk |
| Strategic complement (10%) | 4/5 | Unreliable delivery is a named reason teams stay on cloud (88.6% of LLM apps do); fixing it grows on-device adoption and Android differentiation, and aligns with the DMA interop obligation |
| **Composite** | **3.95** | Top of the Prototype band (3.0–3.9), at the Build boundary |

*Least trustworthy line in this table:* **S3 (build-vs-buy)** — the per-app engineer-week saving is a judgment call, not a measured figure, and S2's sizing inputs were proxied because AppBrain, apilevels, and `developers.google.com` were all unreachable by WebFetch this session (every Google-doc claim below rests on WebSearch snippets of the primary pages, consistent across results but not full-page fetches — a reader should open the cited URLs before quoting signatures verbatim).

---

## The problem

A consumer Android app's core loop — translate this, scan that barcode, segment this selfie, extract the entities from that receipt — leaks users at exactly one point ML Kit doesn't instrument: **the moment a model that ships *to* the device hasn't arrived yet.** ML Kit's classic APIs are overwhelmingly unbundled: the model downloads on first use via Play Services to keep the APK small (face detection unbundled adds ~800 KB vs ~6.9 MB bundled). That trade is correct — but it means the feature is, for some fraction of users on some fraction of launches, *not there yet*, and the SDK gives the developer almost nothing to reason about that state with.

What a developer gets today on the translation / entity-extraction / digital-ink path is: `RemoteModelManager.download(model, conditions)` returning a `Task<Void>` that either completes or fails; `isModelDownloaded(model)` returning a `Task<Boolean>`; and, on failure, an `MlKitException` whose relevant code is often the opaque `UNAVAILABLE`. There is **no intermediate "downloading" state, no byte-level progress, no device-eligibility reason, and — tellingly — not even the `Progress` object that ML Kit's own iOS translation path already exposes.** Android is the weaker surface within the same product. (`[confirmed — issue #315 resolution + API guide via WebSearch]`)

So what do developers do *instead*? They hand-roll the one loop the SDK won't: fire the download, show an indeterminate spinner, keep the analyzer alive, poll `isModelDownloaded`, and retry on `UNAVAILABLE` — "and hope," in the issue author's words. For the offline user the hope never pays off and there is "no indicator about that." The workaround for the *vision* detectors (barcode, subject segmentation) is a *different* API entirely — Play Services' `ModuleInstallClient`, which does have a progress listener — so a developer integrating several ML Kit features touches **three unrelated delivery mechanisms** with three mental models: `RemoteModelManager` (binary, no progress) for language and ink, `ModuleInstallClient` (progress listener) for unbundled vision, and static bundling (no runtime delivery) for selfie segmentation. `[confirmed — feasibility agent, three doc paths]`

This is structurally produced, not a bug. A 100M+ install app bundles nothing it can avoid bundling (Google's own figure: ~1% of install conversion per 6 MB, worse in the growth markets where users are also offline — the P13/P4 collision). Dynamic delivery is therefore mandatory, and dynamic delivery without an observable contract is mandatory uncertainty. The app team's Android engineers aren't ML engineers; the one thing they *can* own is UX around a download, and the SDK denies them the state they'd need to build it. A problem every app solves identically and badly, with no app-specific differentiation in the solution, is the definition of a platform problem.

---

## Proof & signals

**Developers doing it by hand — the primary channel, first-hand and verbatim.** [googlesamples/mlkit #315](https://github.com/googlesamples/mlkit/issues/315) ("On-Device Model Download API", opened G00fY2 2021-06-21, closed 2022-08-31) is the smoking gun, confirmed by direct fetch:

> "There is still no way to get availability and download status of the unbundled standard ML Kit models (e.g. barcode), right?" … "Currently we keep the analyzer alive when a `MlKitException.UNAVAILABLE` exception occurs" and "hope for the Play Services to eventually download the model." … "But if the user is offline e.g. this won't happen at all and we have no indicator about that."

It was closed not by shipping the API but by pointing to the `ModuleInstallClient` workaround — which the resolver noted applies only to detectors extending `OptionalModuleApi` (e.g. `BarcodeScanner`), i.e. *not* the translation/ink path the issue was about. `[confirmed — direct WebFetch of #315]`

This is not one anecdote. [#165](https://github.com/googlesamples/mlkit/issues/165) ("download progress using progressbar") drew a maintainer's verbatim admission that "the download API doesn't report the exact downloading progress, e.g. 10%, 20%, 50%" — workaround: "show a spinner" — and was re-asked in 2023 and 2024. The pain spans **2020→2026 across every unbundled family**: barcode ([#641](https://github.com/googlesamples/mlkit/issues/641), open, 12 comments), subject segmentation ([#829](https://github.com/googlesamples/mlkit/issues/829)), cleared-cache failures ([#858](https://github.com/googlesamples/mlkit/issues/858)). Most damning for the "GenAI already fixed this" rebuttal: the new GenAI `checkFeatureStatus()` *itself throws* instead of returning a clean state — [#1062](https://github.com/googlesamples/mlkit/issues/1062) (`FEATURE_NOT_FOUND` where `UNAVAILABLE` was expected, open, Jul 2026) and [#1079](https://github.com/googlesamples/mlkit/issues/1079) (`PERMISSION_DENIED`, open, Oct 2026). `[confirmed — demand agent, first-hand GitHub]`

**Someone charging money for it:** none, and that absence is *structural, not a demand gap* — a third party cannot sell a delivery contract for models Play Services delivers. This is why the usual strongest signal (willingness to pay) is unavailable here and S1 is capped at 4. Say it plainly rather than inflate the other signals to compensate.

**Apps shipping it themselves / cross-ecosystem spread:** no starred "availability-manager" OSS library exists (again: the fix is platform-only), but the *volume of apps each re-implementing the wait-and-hope loop* is the signal — e.g. [ciddwd/overlay-translator](https://github.com/ciddwd/overlay-translator) (1,472★, active 2026-11), plus RN/Cordova/Flutter shims that each re-handle download state. The exception even propagates into the [.NET MAUI binding](https://github.com/dotnet/android-libraries/issues/1063) ("Waiting for the Barcode UI module to be downloaded", open Dec 2024), proving it isn't a native-only quirk. `[confirmed — demand agent]`

**Community voice beyond the tracker:** a multi-year Stack Overflow cluster ("waiting for the text recognition model to be downloaded", "ml kit cannot load ocr module", etc.) corroborates the same four confusions — silent-fail-until-download, emulators never download, cleared Play-Services data wipes models, "just wait and retry." Magnitudes unverified (SO was unfetchable this session). `[moderate — WebSearch titles only]`

**The absence signal:** Hacker News and Reddit returned nothing — but both were network-unreachable this session, so that is an access artifact, **not** evidence of silence, and I'm not counting it either way.

---

## Why now

1. **Capability shift (2025):** ML Kit's GenAI APIs shipped a real four-state `FeatureStatus { AVAILABLE, DOWNLOADABLE, DOWNLOADING, UNAVAILABLE }` read via `checkFeatureStatus()`, plus `downloadFeature(DownloadCallback)` with `onDownloadStarted(bytesToDownload)` / `onDownloadCompleted()` / `onDownloadFailed()` ([Android Developers Blog, May 2025](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html); enum values confirmed, e.g. AVAILABLE=3, DOWNLOADABLE=1). The moment the pattern existed inside ML Kit, the classic path's binary boolean became an obvious, self-inflicted asymmetry. `[confirmed — spot-check]`
2. **Competitive + regulatory shift (2025–2026):** Apple shipped the *richer* signal first — `SystemLanguageModel.availability` returns reason-coded `.unavailable(.deviceNotEligible | .appleIntelligenceNotEnabled | .modelNotReady)`, and Background Assets gives true byte-level `didWriteBytes` progress with App-Store-integrated essential/prefetch delivery `[confirmed — spot-check against Apple docs]`. Separately, the EU DMA Article 6(7) specification decision against Alphabet was adopted **2026-07-16** `[confirmed]`; secondary analysis says it covers on-device model implementation/sharing and background execution, to land in Android 18 by ~1 Aug 2027, free of charge `[unverified — my spot-check confirmed the decision and date of adoption but not the on-device-model specifics or the 2027 deadline; treat as directional]`.
3. **Demand shift:** on-device ML is spreading past the Meta/Snap/keyboard core (Envision ships ML Kit summarization for low-vision users; translation/OCR overlay apps proliferate), yet 88.6% of LLM-using mobile apps still call cloud APIs — partly because the on-device path's delivery is unreliable enough to be a ship-blocker. `[atlas-sourced — P10, single systematic study]`

Honest note: the why-now is strong on (1) and (2a) and soft on (2b). If the DMA on-device-model provision is weaker than the secondary sources imply, this is "correct and not yet urgent" rather than "build this quarter."

---

## The capability gap

Precisely what exists, and where the boundary is:

- **ML Kit classic (translation, entity extraction, digital ink):** `RemoteModelManager` — `download()→Task<Void>`, `isModelDownloaded()→Task<Boolean>`, `getDownloadedModels()`, `deleteDownloadedModel()`, `DownloadConditions` (wifi/charging/idle). **No progress, no intermediate state, no reason code.** ([translation/android guide](https://developers.google.com/ml-kit/language/translation/android))
- **ML Kit unbundled vision (barcode, subject segmentation, unbundled face):** a *different* API — Play Services `ModuleInstallClient` with `installModules()`, `areModulesAlreadyInstalled()`, and a progress-capable `setListener`. ([module-install guide](https://developers.google.com/android/guides/module-install-apis))
- **ML Kit GenAI:** `FeatureStatus` four-state + `DownloadCallback`. The target contract — but only for Nano-backed features, on ~3.7% of the fleet, and itself buggy (#1062/#1079).
- **Android framework:** `SplitInstallSessionState` already ships the canonical shape — `DOWNLOADING/DOWNLOADED/INSTALLING/INSTALLED/FAILED` + `bytesDownloaded()` / `totalBytesToDownload()`. This is the proof the pattern is trivial to build.
- **Play for On-device AI:** `AiPackState` with `status()`, `bytesDownloaded()`, `totalBytesToDownload()`, `transferProgressPercentage()` (0–100) — but for *developer-shipped* packs, not ML Kit's own models, and with **no published SLO**.
- **Apple:** reason-coded availability + Background Assets byte-level progress (richer; with current-OS reliability bugs).
- **Firebase AI Logic:** a `DownloadStatus` sealed type (`DownloadInProgress` exposes `totalBytesDownloaded`) — but it is **deprecated**, pointing devs to `GenerativeModel.OnDeviceExtension`. (So "Firebase has no availability signalling" would be a *false* claim — the accurate one is "deprecated and in flux, no reason codes.")

**The main competitor a developer uses instead** isn't another SDK — it's their own poll-and-spinner loop, plus the `ModuleInstallClient` escape hatch for the detectors that support it. The un-filled whitespace, scoped honestly, is narrow and specific: **(a) bring GenAI-style state + progress to the classic unbundled models under one API, (b) add Apple-style reason codes, (c) commit a delivery SLO — which no Google surface publishes today.**

---

## Proposed surface

A single `ModelDelivery` contract that unifies the three mechanisms behind one observable state machine, mirroring `SplitInstallSessionState` and GenAI's `FeatureStatus` so it's familiar on sight.

```kotlin
// One status call, any ML Kit model — classic or GenAI.
val status: ModelAvailability = ModelDelivery.checkAvailability(translateEnglishFrench)
// sealed: Available | Downloadable | Downloading(progress) | Unavailable(reason)

when (status) {
  is Available     -> startTranslating()
  is Downloadable  -> ModelDelivery.download(model, DownloadConditions.requireWifi()) { s ->
                        // s.state, s.bytesDownloaded, s.totalBytesToDownload  ← the progress that doesn't exist today
                      }
  is Downloading   -> showProgress(status.fraction)
  is Unavailable   -> when (status.reason) {         // ← reason codes that don't exist today
      DEVICE_INELIGIBLE -> hideFeature()             // (GenAI/Nano-gated models)
      OFFLINE_NO_MODEL  -> promptConnectOnce()        // ← the #315 offline case, finally branchable
      OUT_OF_STORAGE    -> promptFreeSpace()
      PLAY_SERVICES_STALE -> promptUpdate()
  }
}
```

- **Inputs/outputs:** a model handle in; a sealed `ModelAvailability` + a progress-bearing download session out. Reason codes surface *existing* `MlKitException` semantics (`UNAVAILABLE`, `NOT_ENOUGH_SPACE`, `NETWORK_ISSUE`, `MODEL_HASH_MISMATCH`) through a lifecycle API — no new failure modes invented.
- **What it deliberately does *not* do:** it does not change *which* devices can run a model, does not guarantee a download *completes* (that's the SLO's job, and the SLO is best-effort-with-published-targets, not a hard latency promise), and does not replace `ModuleInstallClient` or `AiPackManager` for developer-shipped packs — it wraps ML Kit's *own* models only.
- **Device requirements:** none beyond Play Services + the model's existing minSdk (API 21+ for most classic models) — this is the whole point: it works on essentially the entire Play base, not the Nano 3.7%.
- **TTFHW target: under 15 minutes.** Achievable because it's a status check plus a callback on an API shape developers already know from Play Feature Delivery; one Gradle line, no key, no permission. The design constraint this imposes: the API must be *uniform across all ML Kit models*, or it just becomes a fourth mechanism and makes the fragmentation worse.

---

## Reach & sizing

Arithmetic (all figures labeled; AppBrain/apilevels unreachable this session, so adoption inputs are proxied from TensorFlow Lite and bracketed):

| Input | Value | Provenance |
|---|---|---|
| Android active base | ~3.8B | third-party estimate (not Google) |
| Nano reach (contrast) | 140M → ~3.7% | 140M Google-published; % my arithmetic |
| Device eligibility `r_reach` (Play Services + API 21+) | ~0.98 | my arithmetic from apilevels snippet |
| Install-weighting multiplier `m_install` | ~10–12× | my arithmetic, proxied from TF Lite (%installs ÷ %apps) |
| SAM (apps plausibly needing a classic-model job) | ~2k–13k (mid ~5k) | my coding of categories × `p_job` 15–30% |
| **Install-weighted reach** | **~185M–555M device-installs (mid ~350M)** | my arithmetic |

The headline isn't the app count — it's that **the reachable hardware is ~27× the Nano base** (0.98 ÷ 0.037), because this targets the models that reach essentially the whole Play-services fleet, not the flagship GenAI sliver. Mid-case ~350M device-installs is ~2.5× the entire 140M Nano device base.

**Engineering cost avoided** is the honest weak link: ~1–3 engineer-weeks per app for the hand-rolled loop, times ~5k apps — real in aggregate, modest per app. The platform test passes on *aggregate papercut removal and bug-class elimination*, not on heroic per-app savings. **Sensitivity:** halve `p_job` → ~90M–280M installs (mid ~175M), still ≥ the full Nano base. The qualitative verdict (near-total reach, not gated to 3.7%) is robust; the absolute count is not, and a 3× error in the serious-app denominator moves it proportionally.

---

## Adoption path

1. **The hook (15 min):** a dev replaces their indeterminate spinner with a real progress bar for ML Kit translation/OCR download — a visible UX win in one screen.
2. **First real integration:** they delete their poll-and-hope loop and the device-specific retry hacks, and branch on reason codes to handle the offline user deliberately instead of failing. This replaces bespoke, buggy code with a typed contract.
3. **The dependency:** once the app's download UX and its offline/ineligible handling route through the contract, removing it means re-implementing all of it — a dependency they'd endorse, because it's load-bearing for a user-facing flow, not a hidden lock-in.

**First adopter:** a translation/OCR-heavy app already fighting silent-download bugs (the demand repos name the archetype). **Second wave:** the RN/Flutter/.NET wrapper maintainers, who propagate the contract to everyone downstream the moment it exists — the same channel that propagated the *bug*.

---

## Execution plan

- **Developer preview:** ship the unified `checkAvailability` + progress callback over the *existing* `RemoteModelManager` path for translation + entity extraction. Question it answers: do developers consolidate onto it, or keep their `ModuleInstallClient`/custom code? Evidence collected: adoption + the S1 willingness that the market can't otherwise reveal.
- **Alpha/Beta:** unify the vision (`ModuleInstallClient`) path and add reason codes. Graduation condition: one API surface demonstrably covers translation, a vision detector, and a GenAI feature with identical calling code.
- **GA:** commit the versioned status contract **and** the delivery SLO. The SLO is the hard part and the real deliverable — best-effort targets with published semantics (what "downloading" guarantees, what the offline contract is), not a latency promise Play Services can't keep.
- **Org dependency, named:** the status API is ML Kit's to own; **the SLO is Play Services' to commit**, because Play Services owns delivery. If that team won't commit an SLO, the honest fallback is to ship (a)+(b) — the unified state machine and reason codes — and explicitly *not* claim an SLO. That still closes most of #315; it just doesn't close P8's "service-level commitment" half. This split is the single biggest execution risk.

---

## The case against

The strongest version: **this is a papercut aggregator, not a platform capability, and Google is already absorbing it underneath itself.** The per-app saving is a day of spinner code (S3=3); the `ModuleInstallClient` escape hatch already gives the vision detectors progress; GenAI already has `FeatureStatus`; Play already has `AiPackState` progress. On that read, the "gap" is just three teams shipping the same pattern uncoordinated, and the tidy fix is for each to finish their own surface — not a new cross-cutting contract with an SLO nobody wants to sign.

The live failure mode from the rubric is #2, **"the platform absorbed the problem underneath you"** — and here the absorbing platform is Google's own roadmap. That's not a reason to drop it; it's a reason to frame it as *coherence* (one contract across all ML Kit models) rather than *capability* (a thing that doesn't exist). The mitigation is in the proposal: the value is unification + reason codes + SLO, none of which the piecemeal path delivers, and the DMA obligation may force a coherent cross-model delivery story anyway — better to design it than to retrofit it. But if the reader's prior is "Play Services will never sign an SLO and the per-API status surfaces are good enough," that's a defensible reason to shelve, and I won't pretend otherwise.

---

## Kill criteria

**Single observation that would reverse the recommendation:** ML Kit release notes through **I/O 2027** shipping a unified status enum + progress callback across the classic `RemoteModelManager` models (backporting `FeatureStatus`). If that lands, the API half is done and only the SLO remains — demote to "advocate for the SLO within Play Services" and shelve the rest. Checkable: watch [ML Kit release notes](https://developers.google.com/ml-kit/release-notes).

**Load-bearing assumption:** that as of today the classic unbundled models still expose only a binary boolean + progressless `Task` (confirmed via #315's resolution and the API guide), *and* that developers want one contract across the three mechanisms rather than three polished-separately surfaces (demand STRONG, but the "want it unified" inference is mine).

**Re-check trigger if shelved:** the DMA Android 18 implementation (~2027). If Google's interoperability APIs must expose on-device model delivery *state* to third parties, a coherent delivery contract stops being optional.

---

## Fit for this team

ML Kit should own the **developer-facing status API**, because the fragmentation it fixes is *within ML Kit* — this is precisely the kind of capability that, handed to MediaPipe or left to Play Services alone, would fragment the developer story further rather than heal it. But the **SLO belongs to Play Services**, which owns delivery. The honest conclusion is a joint surface: ML Kit the API, Play Services the contract. If Play Services won't co-sign, ML Kit can still unilaterally ship the unified state machine + reason codes over existing primitives — a smaller but real win — and that fallback is what keeps this from being a wish dependent on another team's yes.

---

## Open questions

- **Exact `MlKitException` integer values** and whether `MODEL_INCOMPATIBLE_WITH_TFLITE` is current — unverified; the live reference page was unfetchable. Settle by opening the reference once `developers.google.com` is network-allowed.
- **The DMA on-device-model specifics** (does the decision truly cover on-device model implementation/sharing, and is the deadline 1 Aug 2027?) — my spot-check confirmed only the 2026-07-16 adoption under Art. 6(7). Settle by reading the decision PDF (DMA.100220) directly.
- **ML Kit's own AppBrain adoption row** (%apps / %installs) — not retrieved; all sizing is proxied from TF Lite. Settle by fetching AppBrain from an unrestricted network.
- **Does Play Services expose download progress internally** that ML Kit could surface without new plumbing? If yes, feasibility is even higher and the SLO conversation is the only hard part.

---

## Runners-up

- **On-device eval harness + token accounting (Type D)** — lost on durability: strong (Apple shipped `Evaluations` + token counting; ML Kit publishes a prose "evaluate prompt quality" page and ships nothing to run it), but tooling-team charter risk is higher and demand is quieter than #315's.
- **Structured document understanding — tables/forms/KV (Type B)** — lost on G1 clarity: Apple already beat Google (`RecognizeDocumentsRequest`), demand is real, but the status-quo (cloud Document AI) is a closer substitute, softening platform privilege.
- **Standalone safety/moderation classifier (Type G)** — lost on the one-size-classifier tunability risk: strong regulatory clock and privilege, but a single platform classifier may be unusable to a real trust-and-safety team without heavy tuning, and that's a design landmine.
- **On-device neural TTS (Type A)** — failed G1: Picovoice Orca ships a Gradle dependency a three-person team can license this quarter, so the platform has no privilege unless it's the managed-model path, which TTS isn't.

---

*Sources:*
- [googlesamples/mlkit #315 — On-Device Model Download API](https://github.com/googlesamples/mlkit/issues/315)
- [googlesamples/mlkit #165 — Model download progress](https://github.com/googlesamples/mlkit/issues/165)
- [googlesamples/mlkit #641 — barcode UI not downloading](https://github.com/googlesamples/mlkit/issues/641)
- [googlesamples/mlkit #829 — subject segmentation module wait](https://github.com/googlesamples/mlkit/issues/829)
- [googlesamples/mlkit #858 — segmentation crash after Play-Services data clear](https://github.com/googlesamples/mlkit/issues/858)
- [googlesamples/mlkit #1062 — checkFeatureStatus throws FEATURE_NOT_FOUND](https://github.com/googlesamples/mlkit/issues/1062)
- [googlesamples/mlkit #1079 — checkStatus throws PERMISSION_DENIED](https://github.com/googlesamples/mlkit/issues/1079)
- [dotnet/android-libraries #1063 — Waiting for Barcode UI module (.NET MAUI)](https://github.com/dotnet/android-libraries/issues/1063)
- [ciddwd/overlay-translator](https://github.com/ciddwd/overlay-translator)
- [ML Kit Translation — Android guide](https://developers.google.com/ml-kit/language/translation/android)
- [ML Kit GenAI FeatureStatus (Kotlin reference)](https://developers.google.com/android/reference/kotlin/com/google/mlkit/genai/common/FeatureStatus)
- [ML Kit GenAI Proofreading — Android](https://developers.google.com/ml-kit/genai/proofreading/android)
- [Module Install APIs (ModuleInstallClient)](https://developers.google.com/android/guides/module-install-apis)
- [On-device GenAI APIs with ML Kit and Gemini Nano (blog, May 2025)](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html)
- [Android SplitInstallSessionState](https://developer.android.com/reference/com/google/android/play/core/splitinstall/SplitInstallSessionState)
- [Play for On-device AI — AiPackState](https://developer.android.com/reference/com/google/android/play/core/aipacks/AiPackState)
- [Apple — detecting available Foundation Models](https://developer.apple.com/documentation/foundationmodels/detecting-available-apple-foundation-models)
- [Apple — SystemLanguageModel](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel)
- [Apple — Background Assets](https://developer.apple.com/documentation/backgroundassets)
- [Firebase AI Logic — on-device DownloadStatus (deprecated)](https://firebase.google.com/docs/reference/android/com/google/firebase/ai/ondevice/DownloadStatus)
- [EU DMA — Commission guidance on Google AI interoperability, 2026-07-16](https://digital-markets-act.ec.europa.eu/commission-provides-guidance-google-ai-interoperability-android-and-sharing-google-search-data-under-2026-07-16_en)
- [Wolters Kluwer — analysis of the Alphabet Art. 6(7) specification decision](https://legalblogs.wolterskluwer.com/competition-blog/keeping-the-gate-the-european-commission-issues-its-specification-decision-on-alphabets-operating-system-interoperability-with-ai-assistants/)
