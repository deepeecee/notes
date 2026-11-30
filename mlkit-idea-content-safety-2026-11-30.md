# ML Kit Content Safety API — an on-device, tunable harm classifier for the user content a developer is already forced to moderate

**Type:** G (Trust, safety & compliance) · **Verdict:** Build — via developer preview · **Opportunity: 7/10 (Strong but contested)**
*2026-11-30 · Prepared for Android ML Kit · Evidence current as of 2026-11-30*

*Badges: Regulatory clock (Play policy in force; DMA 1 Aug 2027) · Google already runs this classifier (walled inside AICore) · Live substitute risk (Google just killed Perspective)*

> A dating-app Android engineer spends this Tuesday wiring up Hive's cloud moderation at about $3 per 1,000 images, watching every user photo leave the phone for a round-trip it will pay for on every upload forever — and still owning the Play-policy liability if something slips through. There is no on-device option to reach for: the entire paid moderation toolchain is cloud-only, while Google Play already requires every app hosting user content to run "a robust, effective and ongoing moderation system." This proposes the missing primitive — one Gradle line, per-category harm scores computed on-device, content that never leaves the handset.

---

## Scores

| Dimension | Score | Evidence behind it |
|---|---|---|
| **Opportunity** | 7/10 — Strong but contested | composite 4.05 → formula ~8; adjusted down one point because durability and substitute-half-life are *both* soft and Google just sunset its own toxicity API |
| Platform privilege (gate) | 4/5 — pass (weakest gate) | Managed zero-APK model delivery + a first-party classifier are platform-only; but decent OSS on-device classifiers already ship ([open_nsfw_android](https://github.com/devzwy/open_nsfw_android), [nsfwjs](https://github.com/infinitered/nsfwjs)), so the borrow path is real |
| Feasibility headroom (gate) | 4/5 — pass | Text + image classification fit a p50 mid-tier device at API 31+ with 18-month-plus headroom; [EmbeddingGemma 308M <200MB, <15ms](https://developers.googleblog.com/en/introducing-embeddinggemma/); CNN image class <50ms. Quality, not compute, is the caveat |
| Durability (gate) | 3/5 — pass, flagged | A category-score surface is versionable, but Google's content-moderation track record just got worse: [Perspective API shuts down 31 Dec 2026](https://perspectiveapi.com/) |
| Demand evidence (25%) | 5/5 | 5+ converging signals: OSS re-implementations with real traction, a paid cloud market at $1–6/1k images with zero on-device option, apps open-sourcing their own classifiers, Apple shipping on-device, Play policy mandating moderation |
| Install-weighted reach (15%) | 4/5 | Apps-count ceiling is thin (~1,200–4,400 apps), but the install-heavy head (Meta/Snap/TikTok/Discord-class, tens of billions of installs) makes install-weighted reach double-digit across social, communication, dating, media. API 31+ ≈ 77.7% |
| Build-vs-buy-vs-borrow (20%) | 3/5 | A weekend with [NudeNet](https://github.com/notAI-tech/NudeNet)/DistilBERT handles overt English cases; multilingual + multi-category + maintained + tuned is engineer-months and needs ML skill the median Android team lacks |
| Integration cost / TTFHW (15%) | 5/5 | ML Kit's core competency: one Gradle line, managed model (no APK weight), no API key, no new dangerous permission, works in the emulator |
| Substitute half-life (15%) | 3/5 | The Prompt API + a system instruction already approximates this on Nano; Jigsaw killed Perspective citing "AI capabilities have evolved… less demand for a standalone tool." General-model absorption is the live threat |
| Strategic complement (10%) | 4/5 | De-risks UGC apps on Android, reduces Google's own store-liability exposure, and is the natural safety companion to the DMA-mandated on-device-model exposure |
| **Composite** | **4.05** | Weighted mean; carried by demand (5) and integration (5), pulled down by borrow-path (3) and substitute (3) |

*Least trustworthy row: install-weighted reach. The AppBrain category table and its ">50K installs" column did not render this run, so the apps-count denominator (`A_cat`, `p_job`) is estimated, not freshly fetched. The conclusion rests on the install-heavy head, which is robust to that gap.*

---

## The problem

The job, stated as a developer's job under a deadline: *"My app lets users post text and images to each other. Google Play requires me to moderate that content and holds me responsible for it. I have no ML team. What do I call?"* Today the honest answer is a cloud API — Hive, Amazon Rekognition, Azure AI Content Safety, Sightengine, OpenAI's Moderation endpoint — each of which ships every piece of user content off the device, bills per call for the life of the feature, adds a network round-trip to a latency-sensitive path, and still leaves the developer holding the Play-policy liability. The on-device shelf is empty: there is no ML Kit, MediaPipe, or Android-framework API that takes developer-supplied user content and returns harm-category scores.

This is structurally produced, not an accident of tooling. A consumer app's core loop — post → distribute → consume — leaks at the moderation step, and three constraints specific to a large Android app make the cloud answer bad. **Cost scales linearly with DAU:** a moderation call on every upload is a margin line item at full rollout, which is why apps ration (Instagram's response to AI cost was usage caps and a paid tier). **Privacy promises foreclose the cloud on exactly the sensitive content:** an app that moderates DMs cannot send them to a third-party moderation vendor without breaking the privacy posture it advertises — which is precisely why Apple runs nudity detection [on-device with results that "are never sent to Apple"](https://support.apple.com/en-us/105071). **The org is server-side:** the app's ML engineers do ranking in the datacenter; nobody on the Android team can source, quantize, and device-test a multilingual multi-category classifier, which is the one skill-pair a platform can amortize across every app at once.

What they do *instead* today is the price your API competes against: pay a cloud vendor $1–6 per 1,000 images forever, or hand-roll from OSS weights ([NudeNet](https://github.com/notAI-tech/NudeNet), [open_nsfw_android](https://github.com/devzwy/open_nsfw_android), a distilled toxicity BERT) and own the model maintenance in perpetuity. Named archetypes with this job: dating (Tinder, Bumble, Hinge), community/social (Reddit, Discord, Mastodon clients), kids/education with UGC, marketplaces with listings and messaging, and — post-GenAI — any app that now generates text or images and must screen its own output under Play policy.

---

## Proof & signals

- **Developers doing it by hand (OSS, with traction):** [nsfwjs](https://github.com/infinitered/nsfwjs) — 9,039★, actively maintained, runs client-side. [open_nsfw_android](https://github.com/devzwy/open_nsfw_android) — ~1,955★, *explicitly an offline Android NSFW image library*. [NudeNet](https://github.com/notAI-tech/NudeNet) — 2,511★, "lightweight nudity detection." [KOKOSde/localmod](https://github.com/KOKOSde/localmod) — "self-hosted, offline text and image moderation API." GitHub reports hundreds of repos for "nsfw detection" and 1,500+ for toxicity classifiers; the long tail *is* the demand signal. *(Star counts confirmed via the GitHub API this run.)*
- **Someone charging money for it — all cloud:** Hive ≈ [$3/1,000 images](https://thehive.ai/) (third-party pricing aggregators), Amazon Rekognition [≈ $1/1,000](https://aws.amazon.com/rekognition/content-moderation/), Azure AI Content Safety (metered per image and per 1,000 characters), Sightengine ≈ $1/1,000. Willingness-to-pay is proven across four independent vendors, and **not one offers an on-device SKU.** *(Prices are third-party-surfaced; re-confirm on vendor pages before quoting.)*
- **Apps that shipped it themselves:** Bumble open-sourced [Private Detector](https://github.com/bumble-tech/private-detector) (1,366★, EfficientNet-v2, Oct 2022) specifically "to allow the wider community to use and finetune" a lewd-image classifier — a dating company giving away an abuse classifier is the cleanest "the platform primitive is missing" signal there is.
- **Community voice (search-surfaced; hosts blocked for direct fetch):** a dev.to author built a self-hosted NSFW API because "the big cloud players charge $0.001 per image"; a Firefox add-on developer: "NSFW content detection is a hard task — I believe much harder than just general image recognition"; a Gemma-3 thread commenter: "every model I've tried so far is bad at distinguishing sexually explicit content from mere nudity." The last quote is the product's hardest requirement, stated by a user.
- **The absence signal:** Picovoice — the most complete on-device *audio* SDK — ships no moderation product. The on-device moderation gap isn't one vendor's oversight; it's industry-wide. Every vendor treats safety as a gate on *their own* model's output, never as a callable service over *the developer's* content.

Distinguishing figures: install and device numbers below are third-party estimates; Play-policy text and the Perspective shutdown are Google-published.

---

## Why now

1. **A capability shift (2025–2026).** Classification stopped needing a big model. [EmbeddingGemma](https://developers.googleblog.com/en/introducing-embeddinggemma/) (308M, <200MB quantized, sub-15ms on EdgeTPU, 100+ languages, Google-published) plus a linear head gives multilingual text scoring inside a mid-tier memory budget; distilled toxicity encoders run ~29ms in ~64MB; MobileNet/EfficientNet NSFW CNNs run <50ms in tens of MB. A classifier is one forward pass (or prefill + one token for a generative guard), so it never pays the autoregressive decode tax that makes on-device chat sluggish.
2. **A regulatory shift, with dates.** Google Play's generative-AI/UGC policy is *in force* and tells developers in as many words to "adopt filters and classifiers to block harmful inputs and outputs," holding them "responsible for ensuring that their generative AI apps do not generate offensive content" ([policy](https://support.google.com/googleplay/android-developer/answer/16353813); [Aug 2026 NCII tightening](https://android-developers.googleblog.com/)). The [EU DMA decision of 16 Jul 2026](https://digital-markets-act.ec.europa.eu/developer-portal/interoperability/alphabet-specification-proceedings-interoperability-ai-services_en) forces Google to expose system-level on-device AI models to third parties in Android 18 **by 1 August 2027** — opening the generative models without a shared safety layer multiplies the harmful-output surface Google remains answerable for, so a moderation companion is the natural same-timeframe build. US state age-assurance laws (Texas SB 2420, effective 1 Jan 2026) push age-differentiated content handling into the client.
3. **A demand shift, freshly dated.** Google's own cloud toxicity service, [Perspective API, shuts down 31 December 2026](https://perspectiveapi.com/) — Jigsaw stopped taking new usage requests in Feb 2026 and offers no migration path. Thousands of integrations are hunting for a replacement *this month*. Read naively that's a negative; read correctly it's the thesis (see The case against): the capability is migrating from standalone-cloud to on-device-platform.

---

## The capability gap

- **ML Kit:** no moderation, toxicity, or harm-classification API. Vision covers labeling/OCR/faces (never identity); NL covers language-ID/translation/smart-reply/entity-extraction; GenAI covers summarize/proofread/rewrite/prompt. None classify user content for harm. *(Confirmed via search snippets of the docs; direct `developers.google.com` fetch is blocked in this session.)*
- **MediaPipe Text Classifier:** a bring-your-own-model framework whose stock models are sentiment — you must train your own. Not a ready moderation task.
- **AICore (the sharp part):** Gemini Nano's inputs and outputs are already checked against Google's **on-device safety classifier** — but it is walled to gating Nano's *own* I/O. Developers cannot call it over arbitrary content, set categories, or read per-category scores. *Google already ships the model this proposal needs; it just isn't exposed.*
- **ShieldGemma / ShieldGemma 2:** real harm classifiers, but shipped as **weights, not an API**, at 2B/9B/27B (text) and 4B (image) — even 2B INT4 (~1.5GB) blows a p50 per-feature memory budget. Server/flagship-tier, or a teacher to distill from, not an on-device answer. ([model card](https://ai.google.dev/gemma/docs/shieldgemma/), [arXiv 2504.01081](https://arxiv.org/abs/2504.01081))
- **Apple Sensitive Content Analysis:** the closest thing anywhere — a *managed, on-device* framework — but single-purpose (nudity; gore/violence only from iOS 27), returns `detectedTypes` categories rather than tunable scores, is entitlement- and Screen-Time-gated, and is iOS-only. ([docs](https://developer.apple.com/documentation/sensitivecontentanalysis))
- **Meta Llama Guard:** weights, not an API. [Llama Guard 3-1B INT4](https://arxiv.org/abs/2411.17713) is ~440MB and edge-capable (text only, ~2.5s TTFT CPU); Llama Guard 4 is 12B multimodal — server-class.
- **The main competitor a developer actually uses today:** a **cloud moderation API** (Hive / Rekognition / Azure / Perspective-until-it-dies), not another on-device SDK. That is the thing this displaces.

**Clean statement of the gap:** on Android, a developer who wants to moderate user content on-device must either ship it to the cloud (latency, per-call cost, privacy) or self-integrate raw weights (ML/ops burden, single-modality, large footprint) — there is no ML Kit-style one-call, on-device, multi-category classifier, and Google's existing on-device safety classifier is locked to its own model's I/O.

---

## Proposed surface

A new ML Kit Vision/NL sibling: **Content Safety**. It returns a *signal*, never a verdict — the developer owns the threshold and therefore the liability.

```kotlin
val client = ContentSafety.getClient(
    ContentSafetyOptions.Builder()
        .setCategories(HATE, HARASSMENT, SEXUAL_EXPLICIT, VIOLENCE, SELF_HARM, DANGEROUS)
        .build()
)

// Text — one forward pass, returns per-category confidence 0f..1f
client.classifyText(userMessage)
    .addOnSuccessListener { r -> if (r.score(SEXUAL_EXPLICIT) > myThreshold) holdForReview() }

// Image — on-device CNN, content never leaves the device
client.classifyImage(InputImage.fromBitmap(bmp, 0))
    .addOnSuccessListener { r -> /* r.scores: Map<Category, Float> */ }
```

**Inputs:** text (≤ a few thousand tokens) or an `InputImage`. **Outputs:** a `Map<Category, Float>` of calibrated per-category confidences, plus the model/taxonomy version. **Model class:** a distilled multilingual encoder for text (EmbeddingGemma-class or smaller), a MobileNet/EfficientNet CNN for image, delivered through Play so APK size stays ~0. **Device requirements:** API 31+ target for widest reach; degrade to API 26+ with a smaller tier.

**What it deliberately does *not* do** — the exclusions carry the design:
- **No block decision.** It scores; the developer sets policy. This is the whole liability argument (below) and what lets one API serve a medical app and a dating app, whose lines differ.
- **No CSAM detection.** Categorically out of scope: CSAM is handled by perceptual-hash matching against known-material databases and legal reporting (NCMEC-class), *not* an ML classifier — and training one is impermissible. The API documents this boundary and points to the hash-matching path. Saying this plainly is part of the product.
- **No "is this true / is this a scam" semantic judgment.** Harm categories only.

**TTFHW target: 15 minutes.** Achievable iff the model ships via Play (no bundling step), needs no API key, and adds no dangerous permission. If any of those slips, the hello-world slips — treat them as design constraints, not footnotes.

---

## Reach & sizing

Inputs (ranges; sources inline): total Play apps ~1.7M (AppBrain, 3P); UGC-generating categories `A_cat` ≈ 300K–400K (**estimated** — the AppBrain category table did not render this run); `p_job` (apps genuinely hosting open user-to-user content) ≈ 0.5–0.7 (estimate); API 31+ reach `r_reach` ≈ 77.7% ([apilevels/Composables, Oct 2026](https://apilevels.com/)); specialized on-device ML-SDK 3-year ceiling `c_ceiling` ≈ 1–2% of apps (benchmarked to TF Lite's ~0.95% store-wide, AppBrain); install-weight multiplier ≈ 8–12× (TF Lite %installs÷%apps ≈ 10–12×).

Arithmetic (mine):
- **SAM** = `A_cat × p_job` ≈ 150K–280K apps
- **Eligible SAM** = `× r_reach` ≈ 120K–220K apps
- **SOM (year 3)** = `× c_ceiling` ≈ **1,200–4,400 apps** (~0.07–0.26% of Play)
- **Install-weighted reach (broad model)** = SOM% × multiplier ≈ **0.6–3% of the Android install surface**
- **Install-weighted top-end (head anchor):** the ~15 largest UGC apps (Facebook/WhatsApp/YouTube 10B+, Instagram/Messenger 5B+, TikTok/Snapchat/Telegram/Pinterest 1B+, Discord/Roblox 500M+, Reddit/Twitch/Tinder 100M+) sum to ~40–50B install-instances and all unambiguously need moderation. Landing even the top 30–50 pushes install-weighted reach into **double digits** of the consumer social/UGC surface.

**Engineering cost avoided:** for a mid-market app, a maintained multilingual multi-category classifier is ~3–6 engineer-months to build plus perpetual retraining; the API collapses that to days. Across even 1,000 adopters that is a four-figure engineer-year saving the platform absorbs once.

**Sensitivity:** halving `p_job` and `c_ceiling` drops SOM to ~290–1,090 apps and broad install-weighted reach to ~0.3–1.5%. **The "meaningful platform" verdict survives only through the install-heavy head** — the long tail alone does not clear the bar. The honest reading: this is a platform play if and only if a few dozen large UGC apps adopt it; the mid-market tail is upside, not the thesis.

---

## Adoption path

1. **The hook (15 min):** a dating or community app drops one Gradle line and replaces a cloud nudity call on the image-upload path — instantly killing a per-image cost and a network hop, on-device.
2. **First real integration:** text + image scoring on the post/DM path, feeding the app's existing report-and-review queue. Replaces a cloud moderation vendor (removes a bill and a data-egress) or a hand-rolled OSS model (removes a maintenance burden).
3. **The dependency:** once thresholds are tuned against the app's own policy and wired into its review tooling, the classifier is load-bearing safety infrastructure — the kind of removal a trust-and-safety lead resents, not resists.

**First adopter:** a privacy-positioned or cost-sensitive mid-market UGC app (a Discord-like or a dating app) — it has the pain, lacks the ML team, and benefits most from "content never leaves the device." **Second wave:** the large apps, once a reference integration and a published quality eval exist. The giants (Meta, Snap) build their own and adopt last or never — which is exactly why sizing must lean on the broad mid-market, not on them.

---

## Execution plan

- **Developer preview** — *question it answers:* does a sub-500MB classifier hold acceptable precision at a tolerable false-positive rate across languages and context-dependent cases? *Partners:* 3–5 UGC apps across dating/community/kids. *Evidence collected:* the quality eval that the feasibility gate says is the only thing that can actually fail this product.
- **Alpha/Beta** — *graduation condition (checkable):* published precision/recall per category on a multilingual adversarial set clears the "embarrassment threshold" agreed with partners, and false-positive rate on benign medical/artistic imagery is below an agreed bar.
- **GA** — commit a frozen `Category` enum, a taxonomy version independent of the underlying model, and an output-stability contract (scores calibrated so a model refresh doesn't silently move every threshold). This is the durability answer to the Perspective precedent.

**Org dependencies (honest):** the AICore/Gemini-Nano safety team owns the classifier this leans on, and Trust & Safety / Legal must sign off on the "signal not verdict" liability posture. If AICore won't expose or distill its safety model, the fallback is a from-scratch distilled classifier — more work, weaker quality claim, but still viable. If Legal insists the platform make the block decision, the product dies; the liability framing is load-bearing.

---

## The case against

The strongest argument against is **substitute half-life (adoption failure mode #2: the platform absorbs the problem underneath you)**, and it has fresh, first-party evidence. Google just decided a standalone content-moderation API wasn't worth keeping — Jigsaw is sunsetting Perspective on 31 Dec 2026 with the rationale that "AI capabilities have evolved" and there is "less demand for a standalone tool." The Prompt API on Nano can already approximate moderation with a system instruction, so why ship a dedicated classifier that the general model eats in two years?

The honest rebuttal, which is also the report's one non-obvious claim: **Perspective's death is evidence *for* this idea, not against it.** Perspective died as a *cloud, standalone, English-centric* tool — the exact shape the market is abandoning. What's replacing it is not "no moderation"; it's moderation pushed into the client for privacy (Apple's on-device choice), forced open by the DMA on-device-model mandate, and required by Play policy. A dedicated classifier also beats prompting a generative model at the actual job: one deterministic forward pass returning calibrated scores, versus generating and parsing a token, at a fraction of the compute, on mid-tier devices where Nano doesn't run at all. The substitute risk is real enough to keep this at a developer preview rather than a blind GA — but the capability is migrating, not evaporating, and whoever owns the on-device layer inherits the demand.

Two lesser objections, fairly stated. **The borrow path (failure mode #7):** OSS classifiers handle overt English NSFW in a weekend, so the platform's differentiation must be the hard 20% — multilingual, multi-category, maintained, tuned, zero-APK, on-device-private — or it's undifferentiated. **The one-size-classifier death:** Trust & Safety teams reject a vendor's fixed policy; the "scores + tunable thresholds, no block decision" design is the mitigation, and it must be non-negotiable.

---

## Kill criteria

**The single observation that would reverse this recommendation:** if the developer-preview quality eval shows a sub-500MB classifier cannot clear partners' false-positive bar on context-dependent content (medical/artistic nudity, reclaimed slurs, satire) across the top ~20 languages — i.e., the quality gate, not the compute gate, fails — this becomes a cloud-only capability and should be shelved on-device. Checkable at preview, against a named adversarial multilingual set.

**Load-bearing assumption:** that Google will expose or distill AICore's existing on-device safety classifier, so the quality claim doesn't start from zero.

**Re-check trigger if shelved:** the Prompt API adds a first-class, cheap, deterministic classification mode across the device fleet — at which point this merges into that surface rather than standing alone.

---

## Fit for this team

ML Kit, not MediaPipe or Firebase AI Logic. ML Kit owns the "one Gradle line, managed on-device model, no key" ergonomics this needs, and already sits as the sanctioned front door to AICore — where the classifier lives. MediaPipe would make it a bring-your-own-model task (the thing developers are trying to escape). Firebase AI Logic is cloud-capable by design, which defeats the on-device-privacy thesis. The one real fragmentation risk: if this lands in both MediaPipe and ML Kit, the developer story splits again — so ownership should be settled before preview.

---

## Open questions

- **Android RAM distribution** across the fleet is unpublished, so "fits a p50 mid-tier budget" rests on comparables (Grammarly's <300MB feature budget), not a fleet histogram. *Settle by:* partner telemetry in preview.
- **AICore classifier reuse:** can its safety model be exposed or distilled, and at what quality? *Settle by:* an internal conversation with the AICore team — this is the load-bearing assumption.
- **Exact per-SDK Android adoption** is not authoritatively published (AppBrain is a 3P crawl); the apps-count funnel carries wide error bars. *Settle by:* Play SDK Index data Google holds internally.
- **Perspective's migrating users:** how many, and are they Android-client or server-side? *Settle by:* Jigsaw's own usage data.
- **Liability posture:** does "signal not verdict" actually hold Google harmless for false negatives under the DSA and Play policy? *Settle by:* Legal review before GA.

---

## Runners-up

- **On-device GenAI evaluation & regression harness (Type D)** — Apple shipped an Evaluations framework and token accounting; ML Kit publishes a prose "evaluate prompt quality" page with no code. Lost on demand urgency and a weaker why-now, and reads as "copy Apple."
- **Capability/availability + output-stability contract for GenAI (Type C/E)** — every integrator hand-writes the same `checkFeatureStatus` + download + quota + fallback block (the clearest ML-Kit-issue-tracker pain, P8). Strong platform privilege; lost because it's a smaller, less demoable surface and overlaps the DMA remedy.
- **GenAI reach below the Nano bar via a tiered small-model path (Type F)** — addresses the defining 3.7% reach tension, but feasibility headroom is the whole game and the honest quality story is weak; also competes with Google's own Nano-4 roadmap.
- **On-device neural TTS developer API (Type A)** — genuine whitespace (Picovoice charges, Apple shipped); lost on durability/feasibility — it's a new generative model, not a cheap classifier, so a much heavier commitment.

---

*Sources:*
- [ML Kit](https://developers.google.com/ml-kit) · [release notes](https://developers.google.com/ml-kit/release-notes) · [MediaPipe Text Classifier](https://developers.google.com/edge/mediapipe/solutions/text/text_classifier)
- [ShieldGemma model card](https://ai.google.dev/gemma/docs/shieldgemma/) · [ShieldGemma 2 (arXiv 2504.01081)](https://arxiv.org/abs/2504.01081) · [EmbeddingGemma](https://developers.googleblog.com/en/introducing-embeddinggemma/)
- [Apple Sensitive Content Analysis](https://developer.apple.com/documentation/sensitivecontentanalysis) · [SCSensitivityAnalyzer](https://developer.apple.com/documentation/sensitivecontentanalysis/scsensitivityanalyzer) · [Apple on-device scanning support](https://support.apple.com/en-us/105071)
- [Llama Guard 3-1B (arXiv 2411.17713)](https://arxiv.org/abs/2411.17713) · [Llama Guard 4](https://developer.meta.com/)
- [nsfwjs](https://github.com/infinitered/nsfwjs) · [NudeNet](https://github.com/notAI-tech/NudeNet) · [open_nsfw_android](https://github.com/devzwy/open_nsfw_android) · [Bumble Private Detector](https://github.com/bumble-tech/private-detector) · [localmod](https://github.com/KOKOSde/localmod)
- [Perspective API shutdown](https://perspectiveapi.com/) · [Stream: Perspective alternative](https://getstream.io/blog/perspective-api-alternative/) · [TNW: Google shuts down Perspective](https://thenextweb.com/news/hindsight-ai-content-moderation-perspective-api-shutdown)
- [Hive](https://thehive.ai/) · [Amazon Rekognition content moderation](https://aws.amazon.com/rekognition/content-moderation/) · [Azure AI Content Safety](https://azure.microsoft.com/en-us/products/ai-services/ai-content-safety)
- [Google Play GenAI/UGC policy](https://support.google.com/googleplay/android-developer/answer/16353813) · [EU DMA Alphabet AI interoperability](https://digital-markets-act.ec.europa.eu/developer-portal/interoperability/alphabet-specification-proceedings-interoperability-ai-services_en) · [UK Online Safety Act](https://www.legislation.gov.uk/ukpga/2023/50) · [EU DSA](https://commission.europa.eu/) · [Texas SB 2420](https://capitol.texas.gov/) · [apilevels.com](https://apilevels.com/)
