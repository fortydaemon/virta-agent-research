# Dexcom Stelo Glucose Biosensor — Integration Research

**Date:** 2026-02-26
**Context:** Evaluating Stelo as CGM hardware for Virta agent-first coaching prototype

---

## What Is the Stelo?

- First FDA-cleared **OTC continuous glucose monitor** (no prescription required)
- Launched August 26, 2024
- Worn on back of upper arm, **15-day sensor life**
- Readings every **15 minutes** (vs G7's 5 minutes)
- **No real-time alerts/alarms** — positioned as wellness/behavior-change tool
- Accuracy: **8.3% MARD** (comparable to G7's 8.2%)

## Target Audience

- Adults 18+ **not using insulin**
- Type 2 diabetes (non-insulin-dependent) or prediabetes
- General wellness users
- **Not for** insulin-dependent diabetics (Type 1 or insulin-using Type 2)

## Pricing

| Option | Price | Details |
|--------|-------|---------|
| One-time | **$99** | 2 sensors (30 days) |
| Monthly | **$89/month** | 2 sensors auto-shipped |
| 3-month | ~$84/month | 15% savings |

- FSA/HSA eligible
- US only
- No insurance or prescription needed

## Data Export Paths

| Path | Platform | Latency | Notes |
|------|----------|---------|-------|
| Stelo App | iOS / Android | Real-time (15-min) | Primary interface |
| Apple HealthKit | iOS | **2-3 hour delay** | Stelo writes BG to HealthKit |
| Health Connect | Android | **~3 hour delay** | Same delayed write |
| Dexcom Clarity | Web | Unknown delay | Clinician portal, share code |
| **Dexcom Share/Follow** | — | **NOT SUPPORTED** | Major limitation vs G6/G7 |
| **Dexcom Developer API** | — | **NOT SUPPORTED** | Stelo not listed as supported device |
| xDrip+ (unofficial) | Android | **Real-time (5 min)** | Direct Bluetooth, bypasses Stelo app |

## Dexcom Developer API

- REST API with OAuth 2.0 at developer.dexcom.com
- V3 endpoints: `/egvs`, `/devices`, `/calibrations`, `/dataRange`, `/alerts`, `/events`
- **Supported devices: G6, G7, Dexcom ONE, Dexcom ONE+ — NOT Stelo**
- US data delay: 1 hour from mobile apps
- Developer tiers:
  1. **Sandbox** — free, simulated data
  2. **Limited Access** — up to 5 production users, free
  3. **Full Access** — requires Dexcom commercial review
- Rate limit: 60,000 API calls/app/hour

## Stelo vs G7 for Development

| Feature | Stelo | G7 |
|---------|-------|----|
| Prescription | No (OTC) | Yes |
| Sensor life | 15 days | 10-15 days |
| Reading frequency | 15 min | 5 min |
| Alerts/alarms | None | Yes |
| Dexcom API | **No** | **Yes** |
| Dexcom Share/Follow | **No** | **Yes** |
| HealthKit | Yes (2-3 hr delay) | Yes (similar delay) |
| xDrip+ | Yes (direct BT) | Yes (direct BT) |
| Cost | $89-99/month OTC | ~$300+/month (insurance) |
| MARD accuracy | 8.3% | 8.2% |

## Known Third-Party Integrations

**Official Stelo Partners:**
- Oura Ring — glucose + sleep/activity/stress
- Nutrisense — glucose + dietitian coaching
- Signos — AI weight management
- Life Time — fitness platform

**Unofficial:**
- xDrip+ (Android) — direct Bluetooth, real-time
- xDrip4iOS — iOS equivalent
- Nightscout — via xDrip+ upload

## Prototype Integration Strategy

### For Internal Testing (Recommended)
```
Stelo sensor → Bluetooth → xDrip+ (Android) → Nightscout → Agent API
```
- Real-time 5-minute readings
- Nightscout has well-documented REST API
- Proven pipeline used by DIY diabetes community

### For Production
```
Dexcom G7 → Dexcom Developer API (OAuth 2.0) → Agent API
```
- Official, sanctioned data path
- 1-hour delay (acceptable for coaching, not emergency alerting)
- Free Limited Access tier for up to 5 users

## Assessment

**Stelo works for internal testing:**
- No prescription barrier — buy today for $99
- Accurate data matching G7
- Target demographic aligns with Virta (wellness, non-insulin Type 2)
- xDrip+/Nightscout workaround provides real-time data

**Stelo limitations for production:**
- No official API support
- HealthKit/Health Connect delay too high for proactive coaching
- Requires unofficial tools for real-time access

**Recommendation:** Use Stelo for internal testing/UX design. Target G7 users via official Dexcom API for production. The Oura + Stelo partnership validates the "Oura meets Virta" positioning.

## Key URLs

- Dexcom Developer Portal: https://developer.dexcom.com/
- Dexcom API V3 Endpoints: https://developer.dexcom.com/docs/dexcomv3/endpoint-overview/
- Stelo Official: https://www.stelo.com/en-us
- Stelo Partners: https://www.stelo.com/en-us/partners
- xDrip+ G7/Stelo Setup: https://navid200.github.io/xDrip/docs/Dexcom/G7.html
