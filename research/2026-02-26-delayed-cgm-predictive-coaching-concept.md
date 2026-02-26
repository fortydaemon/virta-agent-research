# Delayed CGM Data + Predictive Coaching — Product Concept

**Date:** 2026-02-26
**Context:** Stelo CGM delivers glucose with 2-3hr delay via HealthKit. How do we turn delayed data into powerful predictive coaching?

---

## Core Insight

Delayed glucose data is actually **more valuable for coaching than real-time alerts** — because the insight comes from **patterns over time**, not individual readings. The agent learns YOUR patterns, then predicts before the glucose data even arrives.

The 2-3 hour delay creates a natural **post-meal scoring loop** that is the product's killer feature.

---

## Data Sources (All Delayed Is Fine)

| Source | Latency | How |
|--------|---------|-----|
| Glucose | 2-3 hours | Stelo → HealthKit |
| Food logs | Real-time | In-app (member logs meals) |
| Activity/steps | Near real-time | HealthKit (Apple Watch, phone) |
| Workouts | Near real-time | HealthKit |
| Heart rate | Near real-time | HealthKit (Apple Watch) |
| Sleep | Morning batch | HealthKit (Apple Watch, Oura) |
| Weight | Manual / scale sync | In-app or HealthKit |
| Ketones | Manual | In-app |
| Time/day patterns | Continuous | Agent learns weekly rhythm |

---

## The Core Loop

```
Eat → Log Food → 2-3 hrs later glucose arrives → Agent scores the meal → Teaches
          ↓                                              ↓
    Activity data                                 Pattern database
    (real-time)                                   (compounds daily)
          ↓                                              ↓
    "You just worked out,                     "Based on your pattern,
     here's your recovery meal"                tomorrow try X instead of Y"
```

---

## Predictive Coaching Examples

### 1. Post-Workout Recovery (Activity = real-time, no glucose delay needed)

**Trigger:** HealthKit workout completed event
**Agent message:**
> "I noticed you just finished a 45-min strength session. Based on your last 3 post-workout glucose patterns, your blood sugar typically drops 20-30 mg/dL in the next 2 hours. A recovery meal with 25-30g protein and 5-8g net carbs will keep you stable. Try: grilled chicken with avocado and greens."

**Data used:** Workout event (real-time) + historical glucose-after-workout patterns (learned)

### 2. Meal Timing Prediction (Learned from food log + glucose history)

**Trigger:** Time of day approaching usual meal time
**Agent message:**
> "It's 11:45am — you usually eat lunch around noon. Last Tuesday and Thursday, your post-lunch glucose spiked above 160 when you had sandwiches. Your best lunch days (glucose stayed under 120) were when you had salads with protein. Here are 3 options."

**Data used:** Food log timestamps (pattern) + historical glucose responses (learned)

### 3. Post-Meal Scoring (Glucose arrives 2-3hrs later — perfect timing)

**Trigger:** Glucose data arrives for a time window where food was logged
**Agent message:**
> "Your lunch at 12:30pm (chicken stir-fry with rice, 42g net carbs) caused a glucose spike to 178 mg/dL. Compare that to yesterday's lunch (burger bowl, no bun, 4g net carbs) where you peaked at 112. The rice added ~66 mg/dL to your response. Want keto swaps for stir-fry?"

**Data used:** Food log (real-time) + glucose (delayed 2-3hrs) + historical comparisons

### 4. Evening Pattern Detection (Pattern prediction)

**Trigger:** Time-of-day approaching problematic window (learned from history)
**Agent message:**
> "Your glucose has been rising between 8-10pm on weeknights for the last 2 weeks. This often correlates with late snacking or stress. Tonight, try a 15-min walk after dinner — members with your pattern see a 25% reduction in evening glucose when they walk."

**Data used:** Historical glucose patterns (time-of-day) + activity correlation

### 5. Weekly Rhythm Coaching (Multi-signal synthesis)

**Trigger:** Pattern break detected across multiple signals
**Agent message:**
> "Looking at your week: Mon-Wed your glucose averaged 108 and you were in ketosis. Thursday it jumped to 145 — you also logged fewer steps and no food that day. Weekday-to-weekend transitions are where most members slip. Want me to prep a weekend meal plan?"

**Data used:** Glucose (weekly trend) + steps (daily) + food log gaps + ketone readings

### 6. Sleep-Glucose Connection

**Trigger:** Morning glucose data arrives + sleep data available
**Agent message:**
> "Last night you got 5.5 hours of sleep (vs your 7hr average). Your fasting glucose this morning was 118 — that's 15 mg/dL higher than your well-rested days. Sleep deprivation increases insulin resistance by ~25%. Can you get to bed earlier tonight?"

**Data used:** Sleep data (HealthKit, morning batch) + fasting glucose (delayed)

### 7. Food-Glucose Personal Database

**Trigger:** Member logs a food they've eaten before
**Agent message:**
> "You've had eggs and bacon 8 times in the last month. Your average glucose response: +12 mg/dL (excellent). This is one of your safest meals. 🟢 Compare to pasta (+85 mg/dL 🔴) or oatmeal (+62 mg/dL 🟡)."

**Data used:** Food log history + glucose responses matched by time window

---

## Why Delayed Data + Activity Works Better Than Real-Time

1. **Post-meal scoring is the killer feature.** The delay creates a natural teaching moment — "here's what that meal did to you." Real-time would just be an anxiety-inducing number with no context.

2. **Pattern learning compounds.** After 7 days, the agent knows: which foods spike you, what time of day you're vulnerable, how exercise affects your glucose, how weekdays differ from weekends. It doesn't need real-time — it needs *history*.

3. **Proactive > reactive.** "Your glucose is 180 right now" is reactive (member can't undo the meal). "Based on your pattern, your post-lunch glucose is going to spike — here's how to prevent it" is proactive and actionable.

4. **Activity data IS real-time.** HealthKit delivers steps/workouts with minimal delay. So workout-triggered coaching works immediately — no glucose delay needed.

5. **The delay matches the coaching cadence.** Nutrition coaching isn't ER medicine. A 2-3 hour feedback loop is actually ideal for behavior change — fast enough to connect cause and effect, slow enough to be thoughtful rather than anxious.

---

## Agent Intelligence Architecture

### Pattern Detection Engine

The agent builds a personal model per member:

```
Member Profile
├── Food Response Map
│   ├── "eggs and bacon" → avg +12 mg/dL (n=8)
│   ├── "chicken salad" → avg +18 mg/dL (n=5)
│   └── "pasta" → avg +85 mg/dL (n=3)
├── Time-of-Day Patterns
│   ├── Fasting glucose: 95 ± 8 mg/dL
│   ├── Post-lunch peak: 135 ± 22 mg/dL
│   └── Evening trend: rising 8-10pm (weekdays)
├── Activity Correlations
│   ├── Post-walk glucose: -15 mg/dL avg
│   ├── Post-strength: -25 mg/dL avg (but delayed 2hrs)
│   └── Rest day: +8 mg/dL avg vs active day
├── Sleep Impact
│   ├── <6hrs sleep → fasting glucose +18 mg/dL
│   └── >7hrs sleep → baseline fasting glucose
└── Weekly Rhythm
    ├── Mon-Thu: avg 108, ketosis 80% of days
    └── Fri-Sun: avg 132, ketosis 40% of days
```

### Message Priority System

| Priority | Trigger | Example |
|----------|---------|---------|
| **Urgent** | Dangerous pattern (3+ days rising fasting glucose) | "Your fasting glucose has risen 3 days in a row. This can signal..." |
| **High** | Post-meal spike >180 | "That meal caused a significant spike. Here's why and what to try..." |
| **Normal** | Daily check-in, meal suggestion | "Good morning! Your glucose was stable overnight. Here's a great breakfast..." |
| **Low** | Celebration, streak, content recommendation | "You've had 5 meals in a row under 120 peak glucose!" |

---

## Product Differentiator

Most CGM apps show you a graph and let you figure it out yourself. This agent:

1. **Connects cause and effect** — "That specific food caused that specific spike"
2. **Learns YOUR body** — not generic advice, but your personal glucose responses
3. **Predicts before data arrives** — uses activity + time patterns to coach proactively
4. **Gets smarter every day** — more data = more accurate personal predictions
5. **Coaches like a human** — warm, specific, actionable messages (not just numbers)

This is the difference between a glucose graph (Stelo app) and a health coach who happens to have your glucose data (our app).
