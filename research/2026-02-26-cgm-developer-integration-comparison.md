# CGM Developer Integration Comparison

**Date:** 2026-02-26
**Context:** Evaluating all consumer CGMs for agent-first health coaching prototype integration

---

## Executive Summary

The HealthKit-as-universal-bridge approach works for **retrospective analysis** but not real-time coaching — every CGM app writes glucose to HealthKit with a **2-3 hour delay**. The best prototype path is the **Dexcom Official API V3** (1-hour delay, free, OAuth 2.0) with **Stelo hardware** ($99 OTC, no prescription).

---

## CGM Comparison Table

| CGM | Official API | Real-Time Path | HealthKit Delay | Cost/Month | Rx Required | Reading Freq | Best For |
|-----|-------------|----------------|-----------------|------------|-------------|-------------|----------|
| **Dexcom G7** | Yes (1hr delay US) | Share API (pydexcom) ~5min | 3 hours | $190 cash / $20-89 insured | Yes | 5 min | Best official API + unofficial real-time |
| **Dexcom Stelo** | Via Dexcom API | xDrip+ (Android) ~5min | 2-3 hours | **$89-99** | **No** | 5 min (15 in app) | Cheapest Dexcom, OTC |
| **Libre 3** | No | LibreLinkUp API (unofficial) | N/A (no HealthKit) | $118 cash / $0-75 insured | Yes | **1 min** | Best hardware, worst dev ecosystem |
| **Abbott Lingo** | No (partner-only) | None yet | 3 hours (HC) | **$49-89** | **No** | **1 min** | Cheapest OTC, locked ecosystem |
| **Levels** | No public API | N/A (consumer app) | N/A | $199+ | No (uses Stelo) | 5 min | Competitor reference |
| **Nutrisense** | No public API | Uses Terra API | N/A | $25-399 | No (BYOS) | Varies | Uses Terra API middleware |
| **Signos** | No public API | N/A (consumer app) | N/A | $179-299 | No (uses Stelo) | 5 min | FDA-cleared weight loss |

---

## Detailed Analysis

### Dexcom G7

- **Official API:** developer.dexcom.com — REST API, OAuth 2.0
  - Sandbox: immediate access, simulated data
  - Limited Access: 5 production users, free
  - Full Access: requires Dexcom Data Partner agreement
  - US data delay: **1 hour** from mobile app
  - Endpoints: `/egvs`, `/devices`, `/calibrations`, `/dataRange`, `/alerts`, `/events`
  - Rate limit: 60,000 calls/app/hour
- **Unofficial Share API:** `pydexcom` Python library — near real-time (~5 min), uses reverse-engineered Share endpoints. Requires Share enabled with at least one follower.
- **xDrip+:** Direct Bluetooth on Android, real-time 5-min readings, uploads to Nightscout
- **HealthKit:** Writes with **3-hour delay**
- **Cost:** Prescription required. ~$190/month cash, $20-89 with insurance.

### Dexcom Stelo

- **API:** No dedicated Stelo API, but works through Dexcom API ecosystem
- **Share API:** NOT compatible — `pydexcom` cannot read Stelo data
- **xDrip+:** YES — direct Bluetooth, 5-min readings, must uninstall Stelo app (Android only)
- **HealthKit:** 2-3 hour delay
- **Partner integrations:** Oura Ring, Levels, Signos, Nutrisense have direct integrations
- **Cost:** $89-99/month OTC, no prescription

### Abbott Libre 3

- **API:** No public developer API. Closed partner program.
- **LibreLinkUp (unofficial):** `pylibrelinkup` (Python), `libre-link-up-api-client` (JS/TS) — reads current glucose, 12-hour graph, 2-week logbook via reverse-engineered cloud API
- **LibreView:** Unofficial API at github.com/FokkeZB/libreview-unofficial
- **HealthKit:** Official app does NOT write to Apple Health
- **Hardware:** 1-minute readings (5x faster than Dexcom)
- **Cost:** Prescription required. ~$118/month cash, $0-75 insured.

### Abbott Lingo

- **API:** No public API. Withings got partner integration Q1 2026.
- **HealthKit:** Writes interstitial glucose (not blood glucose data type)
- **Health Connect:** 3-hour delay for 5-min values
- **Hardware:** 1-minute readings (same as Libre 3)
- **Workarounds:** None yet — too new for community reverse-engineering
- **Cost:** $49/14-day sensor (cheapest OTC CGM), $89/2-pack

---

## Apple HealthKit as Integration Layer

### Can an app read CGM data from HealthKit in real-time?

**Technically yes, but practically no for real-time coaching.**

- **HKObserverQuery:** Long-running query that fires when new data appears
- **Background delivery:** Best frequency is `hourly` — iOS can defer based on battery/CPU
- **CGM write delay:** 2-3 hours from CGM app to HealthKit
- **Total latency:** 3-4 hours end-to-end

**Verdict:** Works for daily analysis ("your lunch caused a spike"), not for real-time alerts ("your glucose is spiking NOW").

### Health Connect (Android)

- Background reads supported (requires `READ_HEALTH_DATA_IN_BACKGROUND` permission)
- Batch delivery, not streaming
- Same delay as source app (3 hours for Dexcom G7/Stelo, Lingo)

---

## Integration Paths Ranked

### 1. Dexcom Official API V3 + Stelo (RECOMMENDED)
- **Latency:** 1 hour (US)
- **Effort:** Register at developer.dexcom.com, OAuth 2.0, sandbox immediate
- **Cost:** Stelo $89/month (no Rx) + API free
- **Risk:** Low — official, sanctioned
- **Trade-off:** Cannot do "spiking NOW" alerts. Can do "your lunch caused a 40 mg/dL spike."

### 2. Dexcom G7 + Share API (pydexcom) — Real-time Demo
- **Latency:** ~5 minutes
- **Effort:** `pip install pydexcom`, username/password auth
- **Cost:** G7 prescription + sensors
- **Risk:** Unofficial API, could break

### 3. Stelo + xDrip+ + Nightscout — Android Real-time
- **Latency:** ~5 minutes
- **Effort:** Requires xDrip+ setup, Nightscout server, uninstall Stelo app
- **Cost:** Stelo $89/month + Nightscout hosting ~$7/month
- **Risk:** Not consumer-friendly, great for beta testers

### 4. Libre 3 + pylibrelinkup
- **Latency:** Minutes via LibreLinkUp cloud
- **Effort:** `pip install pylibrelinkup`
- **Cost:** Libre 3 with Rx
- **Risk:** Unofficial, Abbott could break it

### 5. Terra API as Middleware
- **Latency:** Varies (minutes to hours)
- **Effort:** Terra SDK integration
- **Cost:** **$399/month minimum** — over budget for prototype
- **Risk:** Low technical, high cost

---

## Key Developer URLs

- Dexcom Developer Portal: https://developer.dexcom.com/
- Dexcom API V3 Endpoints: https://developer.dexcom.com/docs/dexcomv3/endpoint-overview/
- Dexcom API Scopes & Access: https://developer.dexcom.com/docs/dexcom/scopes-access/
- pydexcom (Python, unofficial Share API): https://github.com/gagebenne/pydexcom
- pylibrelinkup (Python, unofficial Libre API): https://github.com/robberwick/pylibrelinkup
- libre-link-up-api-client (JS/TS): https://github.com/DiaKEM/libre-link-up-api-client
- xDrip+ G7/Stelo Setup: https://navid200.github.io/xDrip/docs/Dexcom/G7.html
- Nightscout: https://nightscout.github.io/
- Terra API: https://tryterra.co/
- Stelo Partners: https://www.stelo.com/en-us/partners
- Abbott Lingo: https://www.hellolingo.com/
