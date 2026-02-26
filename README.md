# Virta Agent Research

Research and architecture plans for an **agent-first health coaching app** — "Oura meets Virta."

This repo contains market research, CGM integration analysis, predictive coaching concepts, and a technical sprint plan for building a proactive AI health coaching companion that works alongside the existing Virta platform.

---

## Concept

Transform the Virta member experience from reactive logging to **proactive, agent-driven coaching**. The agent monitors biomarkers passively, surfaces personalized content, and intervenes proactively when patterns emerge — before the member has to ask for help.

**Key insight:** Members don't know what to do when they open the app. This app tells them.

**Core loop:** Eat → Log food → Glucose data arrives (2-3hr delay) → Agent scores the meal → Teaches and predicts

---

## Contents

### Research

| File | Summary |
|------|---------|
| [AI Health Coaching & Nutrition Market Research](research/2026-02-26-ai-health-coaching-nutrition-market-research.md) | Market sizing, behavior change science, competitor landscape (Noom, Oura, Levels), AI coaching efficacy data |
| [Dexcom Stelo CGM Integration Research](research/2026-02-26-dexcom-stelo-cgm-integration-research.md) | Deep dive on Stelo: OTC availability, API limitations, HealthKit delay, xDrip+ workaround, developer integration paths |
| [CGM Developer Integration Comparison](research/2026-02-26-cgm-developer-integration-comparison.md) | Side-by-side comparison of all consumer CGMs (Dexcom G7, Stelo, Libre 3, Abbott Lingo) — APIs, latency, cost, prescription requirements |
| [Delayed CGM Data + Predictive Coaching Concept](research/2026-02-26-delayed-cgm-predictive-coaching-concept.md) | How to turn the 2-3hr HealthKit glucose delay into a feature — post-meal scoring, pattern learning, proactive coaching architecture |

### Plans

| File | Summary |
|------|---------|
| [Virta Prototype Sprint Plan](plans/virta-prototype-sprint-plan.md) | Technical architecture: Go backend + React Native frontend, database schema, API endpoints, content feed ranking algorithm, mock data strategy, 4-day sprint breakdown |

---

## Key Findings

### Market
- AI coaching is **noninferior to human coaching** (JAMA 2025 RCT)
- Hybrid AI+human produces **70% more weight loss** than either alone
- D30 retention for health apps: 3-4% median — proactive agents could break this
- $4.9B digital health coaching market, agent-powered coaching is an empty category

### CGM Integration
- **Dexcom Stelo** is the recommended CGM: $99 OTC, no prescription, 15-day sensor
- **No official API for Stelo** — data reaches apps via HealthKit with 2-3 hour delay
- **Dexcom Official API (V3)** works with G7: 1-hour delay, free developer access, OAuth 2.0
- HealthKit delay is a **feature, not a bug** — creates the perfect post-meal scoring loop

### Predictive Coaching
- Combine delayed glucose + real-time activity data (HealthKit) + food logs for predictions
- After 7 days of data, the agent can predict glucose responses to specific foods
- Activity data (workouts, steps) arrives in near real-time — enables "you just worked out, here's your recovery meal"
- Pattern detection across time-of-day, day-of-week, sleep quality, and meal composition

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│              React Native App               │
│  ┌──────────┬──────────┬──────────────────┐ │
│  │ Feed Tab │ Agent Tab│ Dashboard Tab    │ │
│  │ (scroll) │ (chat)   │ (biomarkers)     │ │
│  └──────────┴──────────┴──────────────────┘ │
│  ┌──────────────────────────────────────────┐│
│  │ Photo Food Logger  │  HealthKit Bridge  ││
│  └──────────────────────────────────────────┘│
└────────────────────┬────────────────────────┘
                     │ REST API
┌────────────────────┴────────────────────────┐
│              Go Backend (API)               │
│  ┌──────────┬──────────┬──────────────────┐ │
│  │ Auth     │ Content  │ Agent Engine     │ │
│  │ (email   │ Feed     │ (pattern detect, │ │
│  │  gate)   │ Ranker   │  nudges, alerts) │ │
│  ├──────────┼──────────┼──────────────────┤ │
│  │ Member   │ Food Log │ Biomarker       │ │
│  │ Profiles │ (vision) │ Ingest          │ │
│  └──────────┴──────────┴──────────────────┘ │
│              PostgreSQL                      │
└──────────────────────────────────────────────┘
         │              │
   ┌─────┴─────┐  ┌─────┴─────┐
   │ HealthKit │  │ Claude    │
   │ (glucose, │  │ Vision    │
   │  activity)│  │ (food)    │
   └───────────┘  └───────────┘
```

## Tech Stack (Proposed)

| Layer | Choice | Why |
|-------|--------|-----|
| Backend | Go + Chi | Virta's stack |
| Database | PostgreSQL + sqlx | Raw SQL, no ORM |
| Auth | JWT + bcrypt | Simple, @virtahealth.com gated |
| Frontend | React Native (Expo) | Cross-platform |
| Food Analysis | Claude Vision API | Best food recognition |
| Agent LLM | Claude API | Message generation + pattern analysis |
| CGM Data | Dexcom Stelo via HealthKit | OTC, no prescription |

---

*Research conducted by [Forty Daemon](https://github.com/fortydaemon) — February 2026*
