# Life Player

**You are the Architect. A sovereign Android mental-health app that turns Behavioral Activation, Cognitive Defusion, and Distress Tolerance into a media player you can hold in your hand.**

[lifeplayer.livingagentic.me](https://lifeplayer.livingagentic.me)

---

## What it is

Life Player is six skeuomorphic studio-hardware buttons that map onto three named clinical frameworks. PLAY for Behavioral Activation. PAUSE for Cognitive Defusion. STOP for Distress Tolerance. SHUFFLE for pattern interruption. Press and hold PAUSE and the Pixel's haptic motor beats against your palm at 60 BPM. The phone is breathing with you.

Built from a personal crucible. The founder has bipolar II and built Life Player to capture the exact control mechanics that pulled him from survival to sovereignty. PLAY is for the actions he wants more of. STOP is for the destructive internal "tracks" he refuses to keep playing. The product is the externalization of the regulation system that worked for him, now generalized so other people in their own crucibles can use it.

Local-first on Android. Free direct APK on Pixel. No App Store. No 30 percent middleman. The crisis-intervention features work offline.

---

## See it in 30 seconds

<!-- Echo Chamber deck videos go here when ready. -->
<!-- Reserve three slots: 1) "Sovereign mental-health, the architecture" 2) "The heartbeat haptic, demonstrated" 3) "Life Player, you are the Architect" -->

---

## How it works

The Control Deck is the soul of the product. Six buttons. One heartbeat. Local-first storage. Every press logs a DeckEvent. Plays vs (Pauses + Stops) becomes a Signal-to-Noise Ratio that the app uses as a mirror, never a scoreboard.

**The Database of Self** is a 6-step Sovereign Onboarding interview that populates three buckets: PLAY (aspirations you want more of), PAUSE (things that overwhelm you and need temporary suspension), STOP (behaviors you are choosing to reject). Your buckets live in a Room database on your phone. Encrypted at rest. Never uploaded.

**The Mixtape of Wins** is where completed Play tracks go after you Bounce them. On dark days, the app replays your wins one at a time with a dedicated achievement haptic. Somatic proof of past strength when you need it most.

**The five-band EQ** (Health / Wealth / Marriage / Work / Spirit) lets you visually balance the sectors of your life. The imbalance is the intervention.

**Crossfade, Scratch, Warmth Illusion** - 2-minute transition rituals between modes, vinyl-skip haptics for intrusive thoughts, and a sustained tactile pattern that exploits mechanoreceptor adaptation so the button feels like supportive warmth in your hand.

<!-- Echo Chamber infographics go here when ready. Slots: -->
<!-- ![Control Deck mapping to clinical frameworks](./assets/infographics/control-deck-frameworks.png) -->
<!-- ![Press-and-hold heartbeat haptic system](./assets/infographics/heartbeat-haptic.png) -->
<!-- ![Signal-to-Noise Ratio dashboard](./assets/infographics/signal-to-noise.png) -->

---

## Stack

Kotlin 2.0.21, Jetpack Compose, Room DB, KSP, Glance for the home-screen widget, Health Connect for biometric reads. Built for Pixel 7 and Android 12+. Direct APK distribution. The press-and-hold heartbeat uses `VibrationEffect.Composition` primitives - the minimum SDK target of 31 is non-negotiable for the haptic fidelity that makes the feature work.

Sovereign-first infrastructure throughout. No OpenAI. No Anthropic. No Google Play tax. Phase 2 AI features (asset ingestion, generative custom tracks) route to a dedicated Mac on the founder's own hardware via Cloudflare tunnel. Founder cohort funds the dedicated machine.

---

## Founder cohort

234 founder licenses across five rising tiers ($29 / $39 / $49 / $59 / $69). Waitlist is open today at [lifeplayer.livingagentic.me](https://lifeplayer.livingagentic.me). No card collected. Funds back: dedicated sovereign Mac for Life Player's Phase 2 AI features, USPTO filing, and Stripe Atlas formation. The free APK on Pixel keeps working regardless of whether you ever join the cohort.

---

## Source private by design

This is a portfolio repo. The Life Player Android source lives in a separate private repo. Everything you see here (deck videos when they land, infographics, this README) is the marketing surface for the live product at [lifeplayer.livingagentic.me](https://lifeplayer.livingagentic.me).

---

Built by NoBanks (Living Agentic / No Human Nearby). Distribution: Android direct APK, sideload only. Music: [nomusicnearby.com](https://nomusicnearby.com).

Life Player is not a substitute for clinical care. If you are in crisis, please reach out to someone you trust.
