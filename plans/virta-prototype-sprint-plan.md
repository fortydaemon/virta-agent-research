# Virta Health Prototype — Sprint Plan

**Status:** IN PROGRESS
**Deadline:** Sunday, March 1, 2026
**Author:** Spike Townsend, CEO
**Investor directive:** "Oura meets Virta" — agent-first health coaching prototype

---

## Concept

A standalone companion app that transforms the Virta health coaching experience from reactive logging to proactive, agent-driven coaching. The agent monitors biomarkers passively, surfaces personalized content, and intervenes proactively when patterns emerge — before the member has to ask for help.

**Key insight:** Members don't know what to do when they open the app. This app tells them.

## Constraints

- **Backend:** Go (Virta's stack)
- **Frontend:** React Native (iOS + Android)
- **Auth:** Gated to @virtahealth.com email addresses only
- **Data:** Mock member data (realistic patterns, not production)
- **Scope:** Reference implementation for Virta AI agent squad
- **Does NOT** touch existing Virta platform

## Architecture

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
   │ Dexcom    │  │ Claude    │
   │ Share API │  │ Vision    │
   │ (CGM)     │  │ (food)    │
   └───────────┘  └───────────┘
```

## Day-by-Day Plan

### Day 1 — Thursday Feb 26: Foundation (TODAY)
**Goal:** Repo, API boots, auth works, mock data seeded

- [x] Create GitHub repo: fortydaemon/virta-prototype
- [ ] Go backend scaffolded (Gin or Chi router + PostgreSQL)
- [ ] Database schema + migrations
- [ ] Auth endpoint: email-gated signup/login (@virtahealth.com only)
- [ ] Mock data seeder: 5 realistic member profiles with 30 days of biomarker history
- [ ] React Native project scaffolded (Expo)
- [ ] Basic navigation: 3 tabs (Feed, Agent, Dashboard)
- [ ] Login screen with email gate

**Validation:** API boots, can login with @virtahealth.com email, mock data queryable

### Day 2 — Friday Feb 27: Core Features
**Goal:** Content feed working, biomarker dashboard showing data, photo food log

- [ ] Content feed API: ranked content items (recipes, articles, testimonials, wins)
- [ ] Content feed UI: Instagram-style scrollable cards
- [ ] Mock content library: 50+ items tagged by relevance signals
- [ ] Biomarker dashboard API: glucose trend, weight, ketone levels
- [ ] Biomarker dashboard UI: charts + trend indicators
- [ ] Photo food logging: camera → Claude Vision API → nutrition breakdown
- [ ] Food log history view

**Validation:** Can scroll feed, see personalized content, view biomarker trends, log a meal via photo

### Day 3 — Saturday Feb 28: Agent Intelligence
**Goal:** Proactive agent working, HealthKit concept, CGM concept

- [ ] Agent engine: pattern detection on biomarker data
  - Glucose spike detection
  - Ketosis drop-off warning
  - Weight plateau detection
  - Meal timing correlation
- [ ] Agent message generation (using Claude API or templates)
- [ ] Agent tab UI: chat-like interface showing proactive messages
- [ ] Daily check-in generation (personalized based on member data)
- [ ] HealthKit integration concept (data model + mock ingest)
- [ ] Dexcom CGM integration concept (API client + mock data flow)
- [ ] Push notification hooks (local notifications for agent alerts)

**Validation:** Agent generates relevant proactive messages based on member biomarker patterns

### Day 4 — Sunday Mar 1: Polish & Deliver
**Goal:** End-to-end demo flow, documentation for Virta squad

- [ ] End-to-end flow: login → see feed → get agent message → log food → view dashboard
- [ ] UI polish: clean design, proper loading states, error handling
- [ ] Demo mode: walkthrough of key features with mock data
- [ ] Documentation: README with setup instructions, architecture doc, API reference
- [ ] Go migration notes for Virta squad (patterns, decisions, what to keep/change)
- [ ] Record demo video or screenshots
- [ ] Deploy backend (Railway or local demo)

**Validation:** Investor can run the app end-to-end, Virta squad has clear handoff docs

## Database Schema

```sql
-- Members (mock data, gated to @virtahealth.com)
CREATE TABLE members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  profile JSONB DEFAULT '{}',  -- age, gender, start_date, goals, dietary_prefs
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Biomarker readings (glucose, weight, ketones, blood pressure)
CREATE TABLE biomarkers (
  id BIGSERIAL PRIMARY KEY,
  member_id UUID REFERENCES members(id),
  type VARCHAR(50) NOT NULL,      -- glucose, weight, ketones, blood_pressure, heart_rate
  value DECIMAL(10,2) NOT NULL,
  unit VARCHAR(20) NOT NULL,       -- mg/dL, lbs, mmol/L, mmHg, bpm
  source VARCHAR(50) DEFAULT 'manual', -- manual, healthkit, dexcom, librecgm
  recorded_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Food log entries
CREATE TABLE food_logs (
  id BIGSERIAL PRIMARY KEY,
  member_id UUID REFERENCES members(id),
  photo_url VARCHAR(500),
  description TEXT,
  nutrition JSONB,  -- {calories, carbs_g, protein_g, fat_g, fiber_g, net_carbs_g}
  meal_type VARCHAR(20),  -- breakfast, lunch, dinner, snack
  logged_at TIMESTAMPTZ DEFAULT NOW(),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Content library (recipes, articles, testimonials, tips)
CREATE TABLE content (
  id SERIAL PRIMARY KEY,
  type VARCHAR(30) NOT NULL,       -- recipe, article, testimonial, tip, milestone
  title VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  image_url VARCHAR(500),
  tags TEXT[],                      -- keto, low-carb, beginner, plateau, motivation
  nutrition JSONB,                  -- for recipes: macros
  relevance_signals JSONB,         -- {good_for: ["glucose_spike", "new_member", "plateau"]}
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Agent messages (proactive nudges, alerts, check-ins)
CREATE TABLE agent_messages (
  id BIGSERIAL PRIMARY KEY,
  member_id UUID REFERENCES members(id),
  type VARCHAR(30) NOT NULL,       -- check_in, alert, nudge, celebration, insight
  title VARCHAR(255),
  body TEXT NOT NULL,
  priority VARCHAR(10) DEFAULT 'normal', -- low, normal, high, urgent
  trigger_data JSONB,              -- what pattern triggered this message
  read_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Member content interactions (for feed ranking)
CREATE TABLE content_interactions (
  id BIGSERIAL PRIMARY KEY,
  member_id UUID REFERENCES members(id),
  content_id INTEGER REFERENCES content(id),
  action VARCHAR(20) NOT NULL,     -- viewed, saved, dismissed, completed
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_biomarkers_member ON biomarkers(member_id, type, recorded_at);
CREATE INDEX idx_food_logs_member ON food_logs(member_id, logged_at);
CREATE INDEX idx_agent_messages_member ON agent_messages(member_id, created_at);
CREATE INDEX idx_content_tags ON content USING GIN(tags);
CREATE INDEX idx_content_interactions_member ON content_interactions(member_id);
```

## Tech Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Go router | Chi | Lightweight, idiomatic, Virta-compatible |
| ORM | sqlx (raw SQL) | Go-idiomatic, no magic, Virta squads prefer explicit SQL |
| Auth | JWT + bcrypt | Simple, no external dependency for prototype |
| DB | PostgreSQL 15 | Standard, matches Virta stack |
| React Native | Expo | Fastest scaffolding, easy demo on both platforms |
| Charts | react-native-chart-kit or Victory Native | Quick biomarker visualization |
| Vision API | Claude (Anthropic) | Best food recognition, we have API access |
| Agent LLM | Claude API | For message generation and food analysis |

## API Endpoints

```
POST   /api/v1/auth/register     — Register (email must be @virtahealth.com)
POST   /api/v1/auth/login        — Login, returns JWT

GET    /api/v1/feed              — Personalized content feed
POST   /api/v1/feed/:id/interact — Log interaction (viewed, saved, dismissed)

GET    /api/v1/biomarkers        — Member's biomarker readings
POST   /api/v1/biomarkers        — Log a biomarker reading
GET    /api/v1/biomarkers/trends  — Trend analysis (7d, 30d)

POST   /api/v1/food/log          — Log food (with optional photo)
GET    /api/v1/food/log           — Food log history
POST   /api/v1/food/analyze       — Analyze food photo (Claude Vision)

GET    /api/v1/agent/messages     — Agent messages for member
POST   /api/v1/agent/messages/:id/read — Mark message as read
POST   /api/v1/agent/check-in     — Trigger daily check-in generation

GET    /api/v1/member/profile     — Member profile
PATCH  /api/v1/member/profile     — Update profile
GET    /api/v1/member/summary     — Daily summary (biomarkers + food + agent)
```

## Content Feed Ranking Algorithm

Content is ranked per-member using signals:
1. **Recency** — newer content scores higher
2. **Relevance** — content tags matched against member state (e.g., "plateau" content if weight plateau detected)
3. **Diversity** — mix of content types (don't show 10 recipes in a row)
4. **Engagement** — content similar to what this member has saved/completed
5. **Not seen** — content the member hasn't viewed yet scores higher

## Mock Data Plan

5 member profiles with distinct patterns:
1. **Sarah** — new member (week 2), still learning, glucose spikes after meals
2. **Mike** — 3 months in, good progress, hit a weight plateau this week
3. **Priya** — 6 months, excellent adherence, in stable ketosis
4. **James** — 2 months, struggling with carb cravings, inconsistent logging
5. **Elena** — 4 months, great results but glucose variability from stress

Each member gets 30 days of:
- Daily glucose readings (4-6 per day)
- Daily weight
- Daily ketone readings
- Food logs (2-4 meals per day)
- Content interactions

## Risk Register

| Risk | Mitigation |
|------|-----------|
| 4 days is tight | Prioritize: auth → feed → dashboard → agent. Photo logging and CGM are stretch goals. |
| React Native + Go unfamiliar pairing | Use Expo for RN (simplest), Chi for Go (lightest). Keep it simple. |
| Claude Vision API cost for food logging | Use sparingly, cache common foods, implement mock mode for demo. |
| Mock data not realistic enough | Generate from real clinical ranges. Glucose: 70-180 mg/dL, ketones: 0.5-3.0 mmol/L. |
