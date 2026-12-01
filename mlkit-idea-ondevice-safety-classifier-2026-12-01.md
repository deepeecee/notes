# On-Device Content-Safety Classifier — the one GenAI job that *should* be universal and technically *can* be

**Type:** G (Trust, safety & compliance), with a Type F (reach) thesis carrying it · **Verdict:** Prototype → developer preview · **Opportunity: 7/10 (Timely, contested on privilege)**
*2026-12-01 · Prepared for Android ML Kit · Evidence current as of 2026-12-01*

> Today a Bumble engineer is still maintaining a fork of an EfficientNet classifier the company open-sourced in 2022, because four years later there is still no Android API that will tell an app whether a user just uploaded a lewd image — on the device, before it leaves the phone. Two dating apps (Bumble, Lovoo) each built and gave away their own on-device nudity detector rather than wait for one. Meanwhile Google Play's own policy tells every UGC app it is accountable for blocking harmful content and should "adopt filters and classifiers" — and ships none. That gap is about to become a compliance obligation in California on 1 July 2027.

---

## Scores

| Dimension | Score | Evidence behind it |
|---|---|---|
| **Opportunity** | 7/10 — Timely, contested on privilege | composite 3.8 × 2 = 7.6, minus 1 because Platform Privilege scores exactly 3 → 6.6 ≈ 7 |
| Platform privilege (gate) | 3/5 — pass (weakest gate) | A three-person team ships a Gradle wrapper of `open_nsfw` in a weekend; the privilege lives only in the *compliance-grade* layer — safe data provenance, Play-services delivery, age-signal integration, AICore escalation |
| Feasibility headroom (gate) | 5/5 — pass | Small encoder/CNN safety gate runs sub-100 ms, tens of MB, trivial thermal, on the billions-device [TFLite/LiteRT-in-Play-services base](https://blog.tensorflow.org/2022/09/tensorflow-lite-in-google-play-services.html) — not Nano's ~3.7% |
| Durability (gate) | 4/5 — pass | Safety is a structurally permanent concern with regulatory backing; the wrinkle is whether it is ML Kit's charter or a central Trust & Safety org's, and output stability across model refreshes |
| Demand evidence (25%) | 4/5 | [Bumble Private Detector](https://github.com/bumble-tech/private-detector) (~1.4k★) + [Lovoo NSFWDetector](https://github.com/lovoo/NSFWDetector) (~1.7k★) self-builds; strong OSS ([nsfwjs](https://github.com/infinitered/nsfwjs) 9k★, [open_nsfw_android](https://github.com/devzwy/open_nsfw_android) 2k★); every paid vendor is cloud; [Perspective API shuts down 31 Dec 2026](https://perspectiveapi.com/). Gap: nobody pays for *on-device* yet because none exists |
| Install-weighted reach (15%) | 4/5 | ~10–25% of Play installs sit in UGC-bearing apps [my arithmetic, via the TFLite ~10× app→install multiplier]; device reach ~99% at minSdk 24/26 |
| Build-vs-buy-vs-borrow (20%) | 3/5 | The **borrow** path wins for a toy NSFW flag (a weekend with `open_nsfw`); the platform only wins on the compliance-grade, safely-sourced, tunable, text+image, delivered version — 3+ engineer-months an indie can't safely do |
| Integration cost / TTFHW (15%) | 5/5 | Design target: one Gradle line, Play-delivered model (no APK bloat), one call returning tunable category scores, no new permission, emulator-friendly — under 15 minutes |
| Substitute half-life (15%) | 3/5 | Basic NSFW is already commoditized by OSS; the fleet-wide, compliance-grade niche is defensible ~2–3 years. General on-device LLMs can't be the fleet substitute because they're flagship-gated |
| Strategic complement (10%) | 4/5 | Makes safe on-device UGC AI easy → more Android engagement, closes a gap where [Apple already ships a 3P on-device safety API](https://developer.apple.com/documentation/sensitivecontentanalysis), strengthens the Play compliance story |
| **Composite** | **3.8** | Weighted mean — a Prototype-band score, not a Build |

*Least trustworthy row:* install-weighted reach. The AppBrain "≥50K installs" per-category column was network-blocked this run, so the 10–25% figure is my arithmetic on third-party category counts and the TFLite install-multiplier, not a retrieved number.

---

## The problem

A consumer app whose loop is **capture → post → others see it** — social, dating, messaging, photo-sharing, kids' and education apps with any user content — has one job it cannot skip: stop harmful content before it reaches another user or the app's own backend. For the app developer under a deadline, the competing solution today is a cloud moderation API (Hive at [~$3 per 1,000 images](https://thehive.ai/pricing), Sightengine, Rekognition, Azure Content Safety) or a hand-rolled model. Both have the same fatal property for the highest-value content: to moderate it, you must first send it off the device. For an app that promised end-to-end encryption or handles minors' photos, that is precisely the content you cannot ship to a server — a contradiction [Meta described in its own confidential-compute work](https://engineering.fb.com/) (P9 in the problem atlas).

So the teams that most need moderation build it themselves, on-device, by hand. Bumble trained an EfficientNet-v2 lewd-image classifier and [open-sourced it in 2022](https://github.com/bumble-tech/private-detector) "to allow for the wider community to use and finetune" — a dating company spending real engineering money and then giving it away because no platform primitive existed. Lovoo did the [same thing independently](https://github.com/lovoo/NSFWDetector), a 17 kB CoreML nudity model. Two apps, same gap, same year. On the open-source side, developers hand-assemble Android moderation out of `open_nsfw_android`, Detoxify, and Flutter TFLite plugins, [fighting model size and GPU-delegate stability](https://pub.dev/) as they go.

This is a platform problem, not an app problem, by the atlas's own test: every app solves it identically and badly, and the thing that makes it hard — sourcing safe training data for CSAM-adjacent categories, delivering a model without an APK tax, and keeping a frozen contract across model refreshes — is exactly what an app team's server-side ML org is not staffed to do (P12). The structural reason it stays unsolved is that Android exposes **no** developer-callable safety classifier at all. [AICore runs safety filters internally](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html) to protect Gemini Nano's own output; Play policy makes the developer accountable for *their users'* content; the two never meet in an API.

---

## Proof & signals

- **Developers doing it by hand (the strongest signal):** [Bumble Private Detector](https://github.com/bumble-tech/private-detector), EfficientNet-v2, ~1.4k★, Apache-2.0 — *confirmed from GitHub.* [Lovoo NSFWDetector](https://github.com/lovoo/NSFWDetector), CoreML, ~1.7k★ — *confirmed.* The pattern repeats across two independent dating apps, which is a reproducible gap, not an anecdote.
- **OSS re-implementations with traction:** [nsfwjs](https://github.com/infinitered/nsfwjs) 9.0k★ (maintained, push Oct 2026); [yahoo/open_nsfw](https://github.com/yahoo/open_nsfw) 6.0k★; [NudeNet](https://github.com/notAI-tech/NudeNet) 2.5k★; [devzwy/open_nsfw_android](https://github.com/devzwy/open_nsfw_android) ~2.0k★ (offline on-device, Android); [Detoxify](https://github.com/unitaryai/detoxify) ~1.3k★ (text) — *all confirmed from GitHub.*
- **Someone charging money for it:** Hive, Sightengine, Amazon Rekognition, Azure AI Content Safety all sell moderation — *every one of them cloud* (third-party pricing pages). Willingness to pay is proven; the on-device slot is empty, which is the point.
- **A free primitive vanishing:** [Google's own Perspective API shuts down 31 Dec 2026](https://perspectiveapi.com/) — one month from this report. Vendors are spending to capture the refugees (TheNextWeb reported Hindsight putting "up to $1M" behind a replacement). A primitive disappearing plus money chasing the displaced users is live, monetizable demand — *third-party, dated.*
- **Community voice:** an [Ask HN on UGC moderation](https://news.ycombinator.com/item?id=42830018) has developers citing NSFWJS and running NudeNet *offline* ("nothing uploaded, nothing shared"); a [Show HN titled "Built a free moderation API after failing to find one"](https://news.ycombinator.com/item?id=46914190) is itself the demand statement. *(Verbatim HN comment text was network-blocked this run; these are titles and search snippets.)*
- **The absence signal:** every *paid* product is cloud; every *on-device* implementation is an OSS self-build. That split is the gap stated precisely — the pull toward on-device is real and repeated, but there is nothing first-party to adopt.
- **A caution that belongs in the evidence, not hidden:** NudeNet drew a [2026 controversy over CSAM-adjacent material in its scraped training set](https://github.com/notAI-tech/NudeNet). That is a direct argument *for* a platform-sourced classifier — and a direct warning about the liability of shipping one.

---

## Why now

1. **Capability shift — classification got cheap enough to be universal (2024–2026).** Small safety models now hit usable accuracy at fleet-wide sizes: [Tiny-toxic-detector](https://arxiv.org/abs/2409.02114) (2.1M params, ~87–91% on ToxiGen/Jigsaw), Detoxify-small (AUC 93–98), MobileBERT (25M, [62 ms on a Pixel 4 CPU](https://arxiv.org/abs/2004.02984)), and image detectors like `open_nsfw` (~23 MB, ~20 ms on Android). These ride the TFLite/LiteRT base, which Google reported in 2022 as "[distributed across billions of Android devices](https://blog.tensorflow.org/2022/09/tensorflow-lite-in-google-play-services.html)" serving 100B+ daily inferences.
2. **Regulatory shift — the hard dated clock (2024 → 2027).** In force today: the [Texas SCOPE Act](https://www.texasattorneygeneral.gov/) (content-filtering strategy for minors, since Sep 2024), [UK Online Safety Act illegal-content and child-safety duties](https://www.ofcom.org.uk/online-safety/) (Mar–Jul 2025), and the EU DSA. The single hardest forcing function is **California AB 1043, the Digital Age Assurance Act — law 1 Jan 2027, compliance 1 Jul 2027** — which pushes an authoritative per-user *age signal* from the OS to the developer and deems the developer "on notice." That is exactly the input a per-user on-device moderation gate would branch on.
3. **Demand/competitive shift — Apple already shipped the narrow version (WWDC 2025–2026).** Apple's [Sensitive Content Analysis framework](https://developer.apple.com/documentation/sensitivecontentanalysis) exposes on-device nudity/graphic-violence detection to third-party developers, extended to live video-call streams in iOS 26. Android has no first-party equivalent. This is a competitive gap to close, not open whitespace — and the honest version of this report says so.

---

## The capability gap

Be exact about the boundary; an unchecked negative is where this report would get embarrassed.

- **Google ML Kit:** no safety/moderation classifier API, confirmed against the [release notes through 26 Oct 2026](https://developers.google.com/ml-kit/release-notes). GenAI safety is internal-only, [stated by Google](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html) as input/output classifiers that protect Nano's output — not a developer surface.
- **ShieldGemma / ShieldGemma 2:** Google's safety models exist — SG1 text (2B/9B/27B), [SG2 image (4B)](https://arxiv.org/abs/2504.01081), with strong benchmarks (SG 9B F1 0.821 on OpenAI Mod, beating Llama Guard and GPT-4). But they ship as **downloadable weights you run yourself**, not as a managed ML Kit/MediaPipe/AICore API, and at 2B–27B they are flagship/server-class. The small-classifier path, not ShieldGemma, is what spans the fleet.
- **MediaPipe:** Text Classifier is bring-your-own-TFLite-model; the bundled default is movie-review sentiment. No ready-made safety task.
- **Perspective API:** cloud-only, and [sunsetting after 2026](https://perspectiveapi.com/).
- **Apple:** [Sensitive Content Analysis](https://developer.apple.com/documentation/sensitivecontentanalysis) is a genuine first-class on-device 3P safety API — but narrow (nudity + graphic violence, image/video only, binary "likely contains" flag, no text, no tunable per-category scores).

**Correction to the Aug-2026 landscape snapshot:** whitespace item #7 ("Every vendor treats safety as a gate on their own model, never as a service") is now partly wrong — Apple's SCA *is* that service, in narrow form. The accurate claim is: *no vendor ships a general, multi-category, tunable, text-and-image on-device moderation classifier as a managed API; Apple ships a narrow image/video slice of it, and Android ships none.*

**The main competitor** a developer uses instead today: a cloud moderation API (Hive/Sightengine/Rekognition/Azure) — or, for the privacy-constrained content that matters most, a hand-maintained OSS model.

---

## Proposed surface

A managed ML Kit **Content Safety** API: a small, Play-delivered classifier that returns tunable per-category confidence scores for text and images, entirely on-device.

```kotlin
val safety = ContentSafety.getClient(
  ContentSafetyOptions.Builder()
    .setCategories(SEXUAL, VIOLENCE, HATE, HARASSMENT, SELF_HARM, DANGEROUS)
    .setThreshold(SEXUAL, 0.85f)        // per-category, tunable by the app's own T&S policy
    .build())

val result: SafetyResult = safety.classify(userText)        // or classify(bitmap)
result.scores[SEXUAL]        // 0.0–1.0, not a binary flag
result.verdict               // ALLOW / REVIEW / BLOCK, derived from the app's thresholds
result.escalationAvailable   // true on Nano-capable devices → optional second-pass
```

What it deliberately does **not** do, and why the exclusions matter:
- **It is not the final arbiter.** It is a recall-biased *first-pass gate* that flags/holds/routes; the app decides the action. Small on-device models are usable triage, not adjudicators.
- **It does not do CSAM hash-matching.** Known-CSAM detection is perceptual hashing (a different, tightly governed primitive), not a classifier. The API covers *novel* UGC as a first filter and says so.
- **It does not impose one safety policy.** Tunable thresholds and per-category opt-in are the product, not a setting — a one-size classifier dies on contact with a real Trust & Safety team. The app supplies its own policy; the API supplies the signal.
- **Escalation path:** on Gemini-Nano-capable devices, an optional second pass through a ShieldGemma-class model for the uncertain band; server escalation is the app's call.

**Time-to-first-hello-world target: under 15 minutes.** What has to be true: the model ships via Play services (no APK tax, no bundling decision), no new dangerous permission (the app already holds the content), and the first call works in the emulator. If any of those slips, that is a finding about the design, not a footnote.

---

## Reach & sizing

Show the arithmetic; label every number **[G]** Google-published, **[3P]** third-party, **[ARITH]** mine.

- **Addressable apps (SAM):** UGC-bearing Play categories (Social, Dating, Communication, Photo/Video, Kids/Education-with-UGC, forums) at the ≥50K-install tier ≈ **10,000–40,000 apps** [ARITH on 3P 42matters/AppBrain category counts; the exact AppBrain ≥50K column was network-blocked this run].
- **Device eligibility:** a minSdk-24/26 classifier reaches **~97–99%** of the active base [3P, StatCounter/Heise cumulatives]; requiring API 31 still reaches ~70–78%. Contrast **Gemini Nano ~3.7%** (140M devices [G, Apr 2026] ÷ ~3.8B base [3P] = my arithmetic). This two-order-of-magnitude reach gap is the whole thesis.
- **Install-weighted reach:** specialized ML SDKs carry ~10× their app-count share by installs — TFLite is [~0.9% of apps but ~9–11% of installs](https://www.appbrain.com/stats/libraries) [3P]. Applying that to a UGC SAM that skews install-heavy → **~10–25% of Play consumer installs** sit in apps with a genuine moderation need [ARITH]. Small slice of *apps*, large slice of *content volume*.
- **Engineering cost avoided (the platform-test numerator):** each serious adopter avoids ~3+ engineer-months of model sourcing, safe-data curation, quantization, device testing, and perpetual maintenance. Across even a few thousand adopters this clears the platform test — *provided* the differentiator over the free borrow path holds (see the case against).

**Sensitivity:** halve the SAM app-count and the install-weighted conclusion *strengthens* (more concentration in the install-heavy giants). The verdict is robust to sizing error in one direction and fragile in another: it does **not** survive the borrow-path objection if the product is only a basic NSFW flag. The decision therefore hinges on a design choice (compliance-grade vs toy), not on the market size — which is the honest finding.

---

## Adoption path

1. **The hook (15-minute win):** a dating or forum app drops in one Gradle line and gets a tunable NSFW/toxicity score on an image or message, on-device, no key, no new permission, working in the emulator. It replaces a `TODO: wire up Hive` or a half-maintained OSS fork.
2. **First real integration:** the app routes its upload path through `classify()` as a pre-filter — blocking the obvious, holding the uncertain for human review, and *never sending clean private content to a server*. This is what it ships to production, and it replaces either a cloud moderation bill or a hand-rolled model.
3. **The dependency they'd endorse:** once the app's T&S thresholds, review queue, and compliance evidence (AB 1043 / SCOPE Act) are built on the API's category scores, removing it means rebuilding the safety pipeline. That is a dependency a T&S lead *wants*, not resents, because the alternative is owning model provenance liability themselves.

**First adopters:** the apps already doing this by hand — dating (Bumble/Lovoo archetype) and kids'/education apps under the sharpest legal exposure. **Second wave:** mid-size UGC and messaging apps pulled in by AB 1043 and the Perspective shutdown. The plausible first adopter is nameable, which means the funnel starts.

---

## Execution plan

- **Developer preview** — ship the text + image small-classifier gate (minSdk 26, Play-delivered) to the hand-rolling apps. *Question it answers:* will teams replace their own model with a tunable first-pass gate? *Evidence it collects:* the missing S1 datum — whether anyone adopts an *on-device* classifier when offered, the one thing no current evidence proves.
- **Alpha/Beta** — graduate when category precision/recall clears the apps' own embarrassment threshold on their content *and* the tunability model survives contact with two real T&S teams. Add the Nano escalation path for the uncertain band.
- **GA** — commit a frozen category taxonomy and a score-stability contract versioned independently of the underlying model, so a model refresh never silently moves an app's thresholds (the P8/P6 lifecycle failure mode).

**Org dependencies, named honestly:** this needs AICore/Gemini-Nano's team for the escalation path, a central Trust & Safety / child-safety org for the taxonomy and the safely-sourced training data, and Play Policy to bless it as the compliance-grade reference. If the T&S org won't own the data-provenance burden, this ships as a toy and the case against wins. That is the real gating dependency, not engineering.

---

## The case against

The strongest argument against is **undifferentiated against a free substitute** — failure mode #7 in the rubric, and exactly what a Platform-Privilege score of 3 looks like eighteen months out. A basic NSFW flag is a weekend with `open_nsfw`; a basic toxicity score is an afternoon with Detoxify. If ML Kit ships only that, it is a permanent maintenance liability competing with free software that ships faster. The idea is only defensible if the differentiator is the part an indie *can't* safely do: sourcing CSAM-adjacent training data without becoming the next NudeNet, delivering the model without an APK tax, offering a tunable multi-category text+image surface under one contract, integrating the AB 1043 age signal, and holding a frozen output contract for five years. The design above is built around that differentiator precisely because the toy version loses.

The second argument: **safety is each company's proprietary policy surface.** A dating app, a kids' app, and a political forum draw the line in different places; a one-size classifier is unusable to all three. The mitigation is in the product — tunable per-category thresholds and ALLOW/REVIEW/BLOCK left to the app — but if that tunability is thin, the idea dies on contact with a real T&S team.

The third: **Apple is ahead, and absorption risk from below is real.** Apple shipped a narrow on-device safety API; a general on-device LLM could, in principle, do this as a prompt. But the general-model substitute is flagship-gated (~3.7%), so it cannot be the *fleet-wide* answer — which is the one niche this classifier defends and a general model cannot reach for years.

What it is *not*: an "API that outran the hardware." The opposite — the hardware is universal and the API is missing. That inversion is the reason to build, and the reason to build it as a reach product.

---

## Kill criteria

**The single observation that would reverse this recommendation:** Google (or a well-resourced OSS project) ships a *managed, safely-sourced, Play/MediaPipe-delivered, tunable, multi-category text+image* Android moderation API before this does — watch MediaPipe and ML Kit release notes and the top GitHub Android-moderation repos. A basic NSFW SDK appearing does *not* trip this; a compliance-grade one does.

**Load-bearing assumption:** that the compliance-grade/provenance/delivery layer is enough differentiation over the free borrow path to justify a five-year platform commitment. Everything rests on this one belief, and it is the belief the developer preview exists to test.

**Re-check trigger if shelved:** a dated detection mandate lands — the EU CSAR/"Chat Control" enacted *with* detection duties, or Apple extending SCA to text — either of which turns "should moderate" into "must detect on-device" and sharply raises urgency.

---

## Fit for this team

ML Kit is the right front door for the *fleet-wide small-classifier gate*: ML Kit already owns the on-device vision classifiers (image labeling, object detection) that ship through Play services to the whole base, and that delivery mechanism — not a generative model — is the core of this product. MediaPipe is the wrong owner (it is bring-your-own-model by design; this needs a managed, sourced model). The *escalation* path touches AICore/Nano, but the primary surface is classic ML Kit. The genuine risk is organizational: a safety taxonomy and safely-sourced CSAM-adjacent training data are a central Trust & Safety charter, not a developer-platform one. If this lands in the wrong part of Google's stack it fragments the safety story further — so the honest recommendation is ML Kit *owns the API surface and delivery*, T&S *owns the model and taxonomy*, and the report should say that out loud rather than claim the whole thing for ML Kit.

---

## Open questions

- **Does anyone adopt an on-device classifier when offered one?** No current evidence proves it — all demand is OSS self-builds and cloud purchases. This is the single biggest gap and the explicit purpose of the developer preview. *Settled by:* preview adoption data.
- **What is the true ≥50K-install UGC app count?** The AppBrain per-category column was network-blocked this run. *Settled by:* allow-listing appbrain.com and re-pulling.
- **Will a one-size taxonomy satisfy dating + kids' + forum apps simultaneously?** Unknown until tested against real T&S policies. *Settled by:* two design-partner T&S reviews in alpha.
- **Does the EU DMA interop decision ([dated 16 Jul 2026](https://digital-markets-act.ec.europa.eu/), implementation "2027") force any of this?** The decision targets AI *assistants'* access, not moderation — indirect at most. *Note:* the Aug-2026 snapshot's "Android 18 by 1 Aug 2027" specificity is **not** primary-source confirmed; the Commission says only "2027." Flag for snapshot update.

---

## Runners-up

- **Model availability & delivery state machine (Type E)** — the best-sourced single developer complaint in the ML Kit tracker (P8), maximum platform privilege. Lost on reach: it only matters to apps *already* adopting on-device models, a narrower install-weighted surface than safety's regulatory-driven one.
- **On-device eval / quality harness (Type D)** — Apple shipped Evaluations; ML Kit publishes a prose page with no tooling. Lost on demand strength: strong gap, thinner independent evidence that developers are doing it by hand *today*.
- **On-device neural TTS (Type A)** — real whitespace (Picovoice Orca sells it, Apple shipped speech gen). Parked: feasibility on mid-tier is the open question, and it does not carry the fleet-reach thesis that makes the safety idea distinctive.
- **Guaranteed-valid constrained decoding (Type B)** — strong demand (P6: 30–50% constraint-violation rates). Lost: Structured Output already shipped Alpha (Jul 2026), so it is an extension fight, not a clean opening, and the reach argument is weaker.

---

*Sources:*
- [ML Kit release notes](https://developers.google.com/ml-kit/release-notes) · [ML Kit GenAI overview](https://developers.google.com/ml-kit/genai) · [On-device GenAI APIs (Android Developers Blog, May 2025)](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html)
- [Bumble Private Detector](https://github.com/bumble-tech/private-detector) · [Lovoo NSFWDetector](https://github.com/lovoo/NSFWDetector) · [nsfwjs](https://github.com/infinitered/nsfwjs) · [yahoo/open_nsfw](https://github.com/yahoo/open_nsfw) · [open_nsfw_android](https://github.com/devzwy/open_nsfw_android) · [NudeNet](https://github.com/notAI-tech/NudeNet) · [Detoxify](https://github.com/unitaryai/detoxify) · [GantMan/nsfw_model](https://github.com/GantMan/nsfw_model)
- [ShieldGemma paper (arXiv 2407.21772)](https://arxiv.org/abs/2407.21772) · [ShieldGemma 2 (arXiv 2504.01081)](https://arxiv.org/abs/2504.01081) · [Tiny-toxic-detector (arXiv 2409.02114)](https://arxiv.org/abs/2409.02114) · [MobileBERT (arXiv 2004.02984)](https://arxiv.org/abs/2004.02984) · [TFLite in Google Play services](https://blog.tensorflow.org/2022/09/tensorflow-lite-in-google-play-services.html)
- [Apple Sensitive Content Analysis](https://developer.apple.com/documentation/sensitivecontentanalysis) · [Apple Child Safety](https://www.apple.com/child-safety/)
- [Perspective API (shutdown notice)](https://perspectiveapi.com/) · [Hive pricing](https://thehive.ai/pricing) · [Ask HN: UGC moderation](https://news.ycombinator.com/item?id=42830018) · [Show HN: moderation API](https://news.ycombinator.com/item?id=46914190)
- [Texas AG — SCOPE Act](https://www.texasattorneygeneral.gov/) · [Ofcom Online Safety](https://www.ofcom.org.uk/online-safety/) · [California AB 1043 (bill tracker)](https://calmatters.digitaldemocracy.org/bills/ca_202520260AB1043) · [EU DMA developer portal](https://digital-markets-act.ec.europa.eu/) · [AppBrain ML SDK stats](https://www.appbrain.com/stats/libraries)
