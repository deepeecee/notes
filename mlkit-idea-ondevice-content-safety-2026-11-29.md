# On-Device Content Safety API — ship Play-policy moderation to 99% of the fleet, not 4%

**Type:** G — Trust, Safety & Compliance (with a Type F reach spine) · **Verdict:** Prototype / developer-preview · **Opportunity: 7/10 (Promising)**
*2026-11-29 · Prepared for Android ML Kit · Evidence current as of 2026-11-29*

> *Badges: Regulatory clock · Nobody ships it on-device · Borrowable simple slice · Apple hasn't either*

> A trust-and-safety engineer at a 50M-install dating app is, this Tuesday, quantizing a copy of Bumble's open-sourced nudity model, hand-labelling ceiling-and-blank frames because ImageNet is photos not camera frames, and wiring a cloud toxicity call to Perspective — which Google is switching off on Dec 31 2026. No Android platform ships a first-class, on-device classifier they can call on a user's image or message to get a per-category safety score before it's shown, stored, or sent. A small classifier that does this reaches **99%+ of the Android fleet** (apilevels/Statcounter, Oct 2026) against Gemini Nano's **~3.7%** — a ~27× gap, my arithmetic — and the duty to moderate now lands in their client by law.

---

## Scores

| Dimension | Score | Evidence behind it |
|---|---|---|
| **Opportunity** | **7/10 — Promising** | composite 3.8 × 2 = 7.6, minus 1 for G1 scoring exactly 3; no S1=5 bonus → ~7 |
| Platform privilege (gate) | 3/5 — pass (borderline) | Raw NSFW/toxicity classification is borrowable OSS (nsfwjs, 9,038★); privilege sits only in age-signal fusion, Play-policy alignment, and whole-fleet managed delivery |
| Feasibility headroom (gate) | 4/5 — pass | MB-class models run <50 ms on 6-yr-old CPUs; quality at whole-fleet size is the live risk, not size/latency |
| Durability (gate) | 4/5 — pass | Regulatory duty, not an OKR, is the rationale — but output-score stability across model refreshes must be versioned |
| Demand evidence (25%) | 4/5 | Bumble open-sourced one; Meta ships two on-device; every commercial vendor charges and is cloud-only; Perspective vacating |
| Install-weighted reach (15%) | 4/5 | ~99% device eligibility at minSdk 21–26; UGC install surface huge; realized install-weighting hinges on giants adopting |
| Build-vs-buy-vs-borrow (20%) | 3/5 | Borrow path (nsfwjs, ShieldGemma weights) wins for the simple slice; the compliant, whole-fleet, quality-controlled version is a 3-month+ lift |
| Integration cost / TTFHW (15%) | 5/5 | One Gradle line, no key, no cloud, model via Play Services, bundled base model ~2.6 MB |
| Substitute half-life (15%) | 3/5 | No whole-fleet general substitute (Nano is 3.7%); but OSS is at parity for NSFW and ships monthly |
| Strategic complement (10%) | 4/5 | Lowers Play-policy compliance cost, keeps UGC apps on Play/Android, Android-only so it adds stickiness |
| **Composite** | **3.8** | weighted mean → "Prototype and developer-preview, explicitly to collect S1 evidence" |

*Least trustworthy row: install-weighted reach (S2). The headline device-eligibility number is robust, but whether that converts to install-weighted adoption depends almost entirely on whether a few dozen giant UGC apps — who already run mature in-house or Hive/Thorn moderation — rip and replace it. That is an adoption question a developer preview answers, not a sizing spreadsheet.*

---

## The problem

The job, stated as an engineer's job under a deadline: *"Before I show this user-submitted image, or store this comment, or pass this chat to my backend, tell me whether it's sexual, violent, hateful, self-harm, scam, or inappropriate for a minor — without sending it to a server, and without me becoming an ML engineer."* The customer is an Android developer on a UGC app; the competing solution is their own code plus a cloud bill.

This problem is structurally produced, not incidental. A 100M-install consumer app operates under four constraints that converge here. **The brand can't ship an embarrassing output**, so moderation is non-negotiable, not a nice-to-have. **The org is server-side** — their ML people do ranking, their Android people aren't ML people, and an on-device classifier needs both skills in one head. **Cost scales with DAU**: a cloud moderation call on every image and message is a margin line item that grows linearly with engagement, which is why vendors price per-thousand and apps ration. And **privacy promises foreclose the cloud path on exactly the highest-stakes content** — a nude image of a possible minor, or an E2E-encrypted message, is the content you least want to transmit to a third-party API, and increasingly may not legally transmit.

What they do *instead* today, concretely: (1) call a cloud vendor — Hive (~$3/1,000 images, [third-party estimate](https://www.paxmod.com/blog/content-moderation-api-pricing-comparison)), Sightengine, AWS Rekognition ($0.001/image, [AWS](https://aws.amazon.com/about-aws/whats-new/2021/11/amazon-rekognition-pricing-apis/)), Azure AI Content Safety, OpenAI Moderation (free but cloud), or Google's own Perspective (free, cloud, **shutting down Dec 31 2026**); or (2) hand-roll an on-device model from open weights — Bumble's Private Detector, nsfwjs, Detoxify, ShieldGemma. Both are real work with permanent maintenance, and neither is a platform.

---

## Proof & signals

- **Apps that built it themselves (the strongest signal — revealed preference by sophisticated teams):**
  - **Bumble open-sourced "Private Detector"** — an EfficientNetv2 lewd-image classifier — Apache-2.0, Oct 2022, explicitly "to allow for the wider community to use and finetune a Private Detector model of their own." **1,366★** ([repo](https://github.com/bumble-tech/private-detector), [announcement](https://bumble.com/en-us/the-buzz/bumble-open-source-private-detector-ai-cyberflashing-dick-pics)) [confirmed].
  - **Meta ships two on-device classifiers.** Instagram "Nudity Protection" (Apr 2024) blurs nude images on-device specifically so it "works in end-to-end encrypted chats, where Meta can't see the images" ([Instagram help](https://help.instagram.com/995996839195964/), [TechCrunch](https://techcrunch.com/2024/04/11/meta-will-auto-blur-nudity-in-instagram-dms-in-latest-teen-safety-step)). WhatsApp "Scam Alert" (Aug 2026): *"all inference happens on-device and no message content leaves the user device for classification"* ([Meta Engineering](https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/)) [confirmed].
  - **Samsung R&D** published "On-Device Content Moderation" (SSD + MobileNetV3, 85 ms on-device, privacy-framed) — an Android OEM independently pursuing exactly this ([arXiv 2107.11845](https://arxiv.org/pdf/2107.11845)) [confirmed].
- **Someone charging money for it:** every commercial moderation API above sells into this demand — and **every one is cloud-only**. Willingness to pay is proven; the on-device niche is the unfilled part. Perspective's retirement ([perspectiveapi.com](https://perspectiveapi.com/), new access closed ~Feb 2026) vacates the free incumbent and creates active migration demand ([dev.to roundup](https://dev.to/tomer_n/7-profanity-filters-for-developers-in-2026-perspective-api-is-shutting-down-1klj)) [third-party estimate].
- **Developers doing it by hand (OSS traction):** nsfwjs **9,038★** ([repo](https://github.com/infinitered/nsfwjs)), GantMan/nsfw_model **2,112★**, unitaryai/detoxify **1,320★** (active, pushed 2026-11-27). The tell: the only on-device **Android-native** repo above 50★ is nipunru/nsfw-detector-android at **57★**, built on Firebase AutoML + TFLite — the ML Kit lineage itself. **Enormous want, no good on-device Android option.** [confirmed via GitHub search]
- **Community voice (quote, don't paraphrase):** an engineer who built on-device nudity detection for a real-time video app: *"an incredibly large proportion of frames are either blank (camera is blocked) or ceiling (camera is misdirected)… ImageNet is photos, not video frames."* And the core client-side objection, from the same thread: *"if the content detection is client-side, how are you preventing clients from just modifying/blocking the detection code and evading detection?"* ([HN 26617201](https://news.ycombinator.com/item?id=26617201)).
- **The absence signal:** a search of the googlesamples/mlkit issue tracker for moderation/nsfw/toxicity returned **zero** ML-Kit-specific feature requests this run. I read that as "developers never expected ML Kit to offer this, so they ask elsewhere," not as "no demand" — but it is the soft spot in the demand case and the first thing a developer preview should test.

---

## Why now

1. **Capability shift — small classifiers now cover the fleet, late 2025→2026.** Production NSFW image models run at **2.6–4.2 MB and ~5 ms int8** on a Cortex-A76; mobile text-toxicity (MobileBERT, 25.7 MB) runs ~37–42 ms including on a 2019 Snapdragon 665 (sources in *Capability gap*). The reach barrier that defines every Nano-era idea does not bind here.
2. **Competitive/regulatory shift — the duty landed in the client, with dates.** Google Play's AI-generated-content policy ([answer 14094294](https://support.google.com/googleplay/android-developer/answer/14094294)) already requires developers to prevent restricted content and "utilize user reports to inform **content filtering and moderation**" in-app (note: it mandates the *function* a classifier performs; it does not say the word "classifiers" — do not over-quote). **EU AI Act Art. 50** transparency/deepfake-marking **applies 2 Aug 2026**, machine-readable marking by **2 Dec 2026** ([EU guidance](https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-transparency-obligations)). The **TAKE IT DOWN Act** platform removal duty (48-hour NCII takedown) went **live 19 May 2026** ([CRS](https://www.congress.gov/crs-product/LSB11314)). And the US app-store age-signal cluster now feeds developers directly: **Texas's App Store Accountability Act (SB 2420)** took effect ~**4 Jun 2026**, with Google's Play Age Signals API returning signals for eligible Texas accounts ([MoFo](https://www.mofo.com/resources/insights/251111-texas-targets-app-stores-with-new-accountability-law)); Utah's equivalent is delayed to **6 May 2027**. *(Correction to the Aug-2026 snapshot: the "Texas, Jan 1 2026" entry conflated two laws — the SCOPE Act/HB18 took effect 1 Sep 2024 with its filtering duties enjoined; the Jan-2026/app-store date belongs to SB 2420.)*
3. **Demand shift — the free cloud default is being removed.** Perspective's Dec 31 2026 sunset forces thousands of apps to re-choose a moderation path in exactly the window this would ship into.

This is a rare case where all three legs carry real dates. The one weak leg is grassroots ML-Kit-specific demand (above).

---

## The capability gap

Checked against live pages, late Nov 2026. State each negative with the page:

- **Google ML Kit** — no safety/moderation/toxicity/NSFW task in the GenAI or classic surface. AICore applies safety filters to Nano *internally* and states "Developers are solely responsible for the safety of their API client" ([developer.android.com/ai/gemini-nano](https://developer.android.com/ai/gemini-nano)). No standalone classifier.
- **Google MediaPipe** — Text/Image Classifier tasks exist but are **bring-your-own-model**; no safety model bundled ([MediaPipe docs](https://ai.google.dev/edge/mediapipe/solutions/vision/image_classifier)).
- **Google ShieldGemma / ShieldGemma 2** — these are **model weights, not an API**: ShieldGemma text (2B/9B/27B, Gemma 2), ShieldGemma 2 image (4B, Gemma 3), open weights on Hugging Face/Kaggle ([ShieldGemma docs](https://ai.google.dev/gemma/docs/shieldgemma), [arXiv 2504.01081](https://arxiv.org/abs/2504.01081)). No ML Kit wrapper. A developer must convert, quantize, and integrate via MediaPipe LLM Inference or llama.cpp themselves — and at 4B+ these are flagship-only.
- **Google Perspective / Checks** — cloud-only; Perspective sunsetting ([perspectiveapi.com](https://perspectiveapi.com/)).
- **Apple Foundation Models** — guardrails are **internal to Apple's own model**, always-on, not callable on arbitrary third-party content. WWDC26 added refined guardrails and deterministic tool-call interception but **still no standalone moderation classifier** ([WWDC25 s248](https://developer.apple.com/videos/play/wwdc2025/248/), [Apple ML](https://machinelearning.apple.com/research/apple-foundation-models-2025-updates)).
- **Qualcomm / Samsung / MediaTek** — no safety classifier for third-party developers; AI Hub is a model catalog.

**The boundary, stated precisely:** every shipped on-device "safety" layer is an internal guardrail bolted to the platform's *own* generative model. None is a classifier a developer can call on *their* user's content. **The main competitor a developer uses today is therefore either a cloud moderation API (breaks the on-device/privacy premise) or self-wrapping ShieldGemma-2/Llama-Guard weights (the heavy, fragmented DIY lift ML Kit exists to abstract).**

---

## Proposed surface

A Type-G classifier API with a Type-F reach spine. One synchronous call returning typed per-category confidence scores, so the developer branches on a result rather than parsing prose.

```kotlin
val safety = ContentSafety.getClient(
    ContentSafetyOptions.Builder()
        .setTier(Tier.AUTO)              // AUTO picks the best model the device can run
        .setCategories(SEXUAL, VIOLENCE, HATE, SELF_HARM, SCAM)
        .setAgeContext(playAgeSignal)    // optional: fuse Play Age Signals for an age-appropriateness rollup
        .build()
)
// Image or text; returns per-category scores in [0,1] + the tier that ran
val result: SafetyResult = safety.classify(inputImage).await()
if (result.score(SEXUAL) > myThreshold) blur()
```

- **Inputs/outputs:** image or text in; per-category float scores + the tier actually executed + a model-version tag, out. Thresholds are the developer's — the API scores, it does not decide. **Age-appropriateness is an advisory rollup derived from the category heads plus the Play age signal, never a standalone verdict** (it is the highest false-positive component — see *The case against*).
- **Model class / tiering (what the developer writes once, what each device runs):**
  - **Tier 1 — whole fleet (minSdk 21–26, CPU):** MobileNet-class NSFW (2.6–4.2 MB) + word-embedding/MobileBERT text toxicity. ~99% device eligibility.
  - **Tier 2 — mid-tier (API 31+, NNAPI/LiteRT NPU):** larger multilingual toxicity for language coverage and quality.
  - **Tier 3 — flagship (≈Nano reach):** ShieldGemma-class for best quality. The API surfaces *which tier ran* so the app can show or log the quality difference rather than hide it.
- **Deliberately NOT:** not a content *decision* engine, not a face-identity matcher, not a CSAM hash-matcher (that is Thorn/NCMEC territory with distinct legal handling), and not a claim of completeness — it is a screening aid the developer tunes.
- **Delivery:** base Tier-1 model bundled (~2.6 MB) for day-one, offline, first-run operation; larger tiers downloaded via Play Services with an observable availability state.
- **TTFHW target: under 15 minutes** — one Gradle line, no API key, no cloud project, no new dangerous permission, works in the emulator. This is achievable *only if* the base model is bundled (so no first-run network dependency) and the result is a typed object (so no prompt engineering). If it can't bundle a non-embarrassing base model under ~5 MB, that is a finding about the design, not a footnote.

---

## Reach & sizing

Arithmetic, with sources and a range (all AppBrain figures are a **third-party crawl, not Google ground truth**):

- **Gross SAM** = serious apps (≥50K installs) in moderation-relevant categories (Social, Communication, Dating, Photography, Entertainment, Education, games-with-UGC) ≈ **75,000 apps** ([AppBrain category stats](https://www.appbrain.com/stats/android-market-app-categories), Nov 2026).
- **× p_job** (blended **0.35**, range 0.25–0.45; Dating/Social ≈1.0, Communication ≈0.8, Photography ≈0.4, Entertainment/Education/games ≈0.25) → **Eligible SAM ≈ 26,000 apps**.
- **× 3-yr adoption ceiling 15%** (range 8–25%, anchored to TensorFlow Lite's **1.17% of apps / 10.50% of installs**, a 9× install-weighting, [AppBrain TFLite](https://www.appbrain.com/stats/libraries/details/tensorflow/tensorflow-lite)) → **SOM ≈ 3,900 serious apps** (range 1,500–8,400) = **~0.18% of all 2.13M Play apps**.
- **× ~9× install-weighting** → **~1.6% of all Android installs** (range 0.6–3.5%) — but because UGC volume concentrates in a few dozen apps, this is **~40–70% of UGC-category content volume *if the giants adopt***.

**The headline is device eligibility, not adoption:** a bundled classifier at minSdk 21–26 reaches **99.2–99.8% of the active fleet** ([apilevels/Statcounter](https://apilevels.com/), Oct 2026; ML Kit face detection already ships at minSdk 21). Gemini Nano reaches **~3.7%** (Google's 140M+ figure against a ~3.8B third-party active base, my arithmetic). **~27× fleet reach.** This is the slide.

**Engineering cost avoided** (the platform-test numerator): if ~3,900 apps each avoid ~3 engineer-months of model sourcing, quantization, fleet device-testing, and perpetual maintenance, that is thousands of engineer-years — comfortably clearing the platform test *on reach*, less comfortably on the borrow-adjusted delta (see S3).

**Sensitivity:** halve both soft inputs (p_job → 0.175, ceiling → 7.5%) and SOM falls to **~1,000 serious apps** — and the conclusion still survives, for one reason independent of adoption: **the 99%-vs-3.7% device-reach case does not depend on p_job or ceiling at all.** The argument "ship safety to the whole fleet, not just flagships" holds even in the pessimistic sizing. What the sensitivity *does* expose is that install-weighted reach and app-count reach point at different customers (giants vs mid-tier) — that's the real decision, below.

---

## Adoption path

1. **The hook (15-minute win):** drop in one Gradle line, call `classify()` on a test image, get a nudity score, blur in the emulator — no key, no cloud, offline. The thing a developer tries on a Tuesday and keeps.
2. **First real integration:** a mid-tier dating or social app replaces a $X/month cloud moderation bill (and its privacy/latency cost) with a bundled on-device call on the upload path. What it replaces is a line item and a data-transfer liability.
3. **The dependency they'd endorse:** category scores mapped to Play-policy categories plus the Play age signal become the app's documented compliance story ("we screen on-device with the platform's classifier"). Removing it later means re-acquiring a compliance artifact, not just code.

**First adopter:** a mid-tier or new UGC app without a moderation budget — the ~26k eligible serious apps where new-app adoption of on-device ML runs ~2× the overall rate. **Second wave:** the giants, *only if* a reference implementation plus a regulatory-safe-harbor narrative makes rip-and-replace worth it. If you can't get one visible mid-tier app to blog a win, the funnel doesn't start — which is exactly what the developer preview is for.

---

## Execution plan

- **Developer preview — question: does a whole-fleet-sized model clear the embarrassment bar?** Ship Tier-1 (NSFW image + text toxicity) to ~10 partners spanning dating, social, and a kids app. Collect: false-positive rates on *their* real content (especially identity-term over-blocking), and whether they'd enable it by default. This also collects the missing S1 (ML-Kit-specific demand). Graduate only if partners enable-by-default.
- **Alpha/Beta — graduation condition (checkable):** per-category false-positive rate below each partner's stated enable-by-default threshold on a shared eval set, across the Tier-1 device class; age-rollup shipped as advisory only. Add Tier-2 multilingual.
- **GA — the frozen surface:** category enum, score semantics, and a **model-version tag with an output-stability contract** so a model refresh can't silently move an app's thresholds. This is the durability commitment that distinguishes it from the OSS churn.
- **Org dependencies (honest):** the **AICore/Gemma team** owns ShieldGemma and must agree to a small-model Tier-1 distribution (not just the flagship ShieldGemma path); **Play Policy** must bless the compliance-narrative framing or the safe-harbor story evaporates; **Play Services delivery** owns the model-download state machine. If Play Policy won't align category outputs to policy, the idea loses its sharpest differentiator and reverts to "a classifier you could have borrowed."

---

## The case against

Argued at full strength. The live failure mode here is **#7, undifferentiated against a free substitute** — the G1 warning made concrete. For the single most common use case, "screen an image for nudity," a competent team borrows nsfwjs (MIT, 9k★, a React Native mobile port exists) in a week. If ML Kit ships only that, it is a maintenance liability competing with free software that ships faster — and an experienced platform reviewer will say so in the first paragraph.

The second, sharper argument is **quality at the size that gives you reach.** The models cheap enough to reach the fleet are the weakest: ShieldGemma-2B scores F1 ≈ 0.42 in independent benchmarks; the genuinely good guards (Llama Guard-2-8B, F1 ≈ 0.72–0.82) are GB-class and flagship-only — i.e. *no reach advantage over Nano.* Worse, the cheap toxicity models carry documented identity-term false-positive bias (one audit hand-checked flagged outputs and found **32% false positives**; benign sentences with "gay," "black" over-flagged). For a 100M-user brand, a classifier that over-blocks benign identity speech or an SFW photo is a reputational incident, not a rounding error. **Reach and quality pull in opposite directions by construction**, and the whole bet is that the Tier-1 model can be made non-embarrassing. That is the thing the preview must prove, and it might not.

Third, **the giants won't rip-and-replace** mature in-house/Hive/Thorn pipelines, so install-weighted reach may never materialize — leaving an app-count-led, mid-tier story that undercuts the "huge install reach" headline.

Fourth, **client-side evasion** (the HN objection): on-device classification is bypassable by a modified client, so it is a UX-and-compliance aid, not an adversarial-integrity control. The honest framing is "screen content for the honest majority and discharge the moderation duty," not "stop bad actors."

*Mitigations, after the argument:* lead with the age/compliance/Play-aligned version (where privilege is real) rather than the commodity NSFW filter; ship the tier that actually ran so quality is surfaced not hidden; scope age as advisory; and gate GA on partner-measured false-positive rates. None of these rescue the idea if Tier-1 quality can't clear the bar — hence Prototype, not Build.

---

## Kill criteria

**The single observation that would reverse this recommendation:** if, in the developer preview, no whole-fleet-sized (Tier-1) model configuration clears partner apps' enable-by-default false-positive thresholds on their own content — specifically if identity-term over-blocking stays above ~a few percent — then the reach premise is hollow (the only models that work are flagship-only, which is just Nano), and this should be shelved.

**Load-bearing assumption:** that a < ~5 MB, bundled, CPU-only classifier can hit non-embarrassing per-category quality for a mainstream brand. Everything else (reach, TTFHW, regulatory fit) is solid; this one is not yet proven.

**Re-check trigger if shelved:** a new small open safety model (a distilled ShieldGemma-nano, say) published with F1 materially above today's small-model ceiling, or a Play Policy change that makes using the platform classifier a formal safe harbor — either would flip quality or privilege.

---

## Fit for this team

ML Kit is the right owner *if* the idea is framed as a task API, not a model. The job — "classify this content on-device, one call, works across the fleet, no ML expertise" — is precisely ML Kit's charter and its existing superpower (one Gradle line, Play-Services delivery, whole-fleet reach). MediaPipe already has the classifier *runtime* but is bring-your-own-model; LiteRT is the escape hatch for custom models; Firebase AI Logic is cloud-capable and so breaks the privacy premise. The one real internal tension: ShieldGemma lives with the AICore/Gemma team, and the flagship-quality path is theirs. The clean division is **ML Kit owns the task API and the Tier-1 whole-fleet models; AICore owns the Tier-3 ShieldGemma path the API routes to on capable devices.** If that division can't be agreed, this fragments the developer story further and should not ship.

---

## Open questions

- **Tier-1 quality on real content** — unresolved and decisive. Settled by the developer preview's false-positive measurements.
- **Will any giant adopt?** Install-weighted reach hinges on it; they have sunk infra. Settled by one partner commitment.
- **Does Play Policy grant a safe-harbor framing?** This is the difference between G1=3 and G1=4. Settled by a policy-team conversation, not research.
- **Verification caveat for this run:** several primary hosts (developers.google.com, ai.google.dev, huggingface.co, appbrain.com, apilevels.com) did not resolve via direct fetch in this session; their figures were captured via web search against the same pages. Canonical URLs are cited throughout and should be re-opened directly before anything load-bearing is quoted — in particular the exact Play-policy wording and ShieldGemma 2 size/F1 numbers.
- **Android RAM distribution** remains unpublished, so the Tier-1-vs-Tier-2 device split is estimated from API-level reach, not memory.

---

## Runners-up

- **Model-availability / delivery state machine (Type E)** — highest platform privilege of any candidate and the best-documented ML Kit issue-tracker pain (P8), but lower ceiling; it's infrastructure, not a capability, and harder to make a reader care. *Lost on opportunity ceiling, not on merit — strong second.*
- **Deferred / opportunistic inference scheduling (Type E)** — genuine whitespace, max privilege, but thinner external demand evidence than safety. *Lost on S1.*
- **On-device neural TTS (Type A)** — real whitespace (Google has none; Apple added speech generation), but **fails G1**: Piper/Kokoro are redistributable OSS a three-person team wraps in a quarter. *Lost on Platform Privilege.*
- **On-device eval / quality harness (Type D)** — Apple shipped Evaluations and ML Kit ships prose-with-no-code; feasibility trivial, but **weak G1** (anyone can build an eval harness; the privilege is thin). *Lost on Platform Privilege.*
- **Structured document understanding — tables/forms (Type B)** — Apple already shipped it; reads as whitespace only if you look at Android alone. *Lost: it's a gap where a competitor already won, not industry whitespace.*

---

*Sources:*
- https://developer.android.com/ai/gemini-nano
- https://ai.google.dev/gemma/docs/shieldgemma
- https://arxiv.org/abs/2504.01081
- https://ai.google.dev/edge/mediapipe/solutions/vision/image_classifier
- https://perspectiveapi.com/
- https://developer.apple.com/videos/play/wwdc2025/248/
- https://machinelearning.apple.com/research/apple-foundation-models-2025-updates
- https://github.com/bumble-tech/private-detector
- https://bumble.com/en-us/the-buzz/bumble-open-source-private-detector-ai-cyberflashing-dick-pics
- https://help.instagram.com/995996839195964/
- https://techcrunch.com/2024/04/11/meta-will-auto-blur-nudity-in-instagram-dms-in-latest-teen-safety-step
- https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/
- https://arxiv.org/pdf/2107.11845
- https://github.com/infinitered/nsfwjs
- https://github.com/GantMan/nsfw_model
- https://github.com/unitaryai/detoxify
- https://github.com/nipunru/nsfw-detector-android
- https://news.ycombinator.com/item?id=26617201
- https://www.paxmod.com/blog/content-moderation-api-pricing-comparison
- https://aws.amazon.com/about-aws/whats-new/2021/11/amazon-rekognition-pricing-apis/
- https://dev.to/tomer_n/7-profanity-filters-for-developers-in-2026-perspective-api-is-shutting-down-1klj
- https://support.google.com/googleplay/android-developer/answer/14094294
- https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-transparency-obligations
- https://www.congress.gov/crs-product/LSB11314
- https://www.mofo.com/resources/insights/251111-texas-targets-app-stores-with-new-accountability-law
- https://ec.europa.eu/competition/digital_markets_act/cases/202629/DMA_100220_2683.pdf
- https://www.appbrain.com/stats/android-market-app-categories
- https://www.appbrain.com/stats/libraries/details/tensorflow/tensorflow-lite
- https://apilevels.com/
- https://developers.google.com/ml-kit/vision/face-detection/android
