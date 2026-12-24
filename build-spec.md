---
doc_kind: build-spec
status: draft
visibility: public_sample
last_updated: 2026-05-26
team: team-4
depends_on: vision-spec.md, combined-spec.md
---

# Build Spec: SignalGraph

Technical implementation specification for a coding agent. All product decisions are in `vision-spec.md` and `combined-spec.md` — this document specifies how to build them.

---

## 1. Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | Next.js 15 (App Router, TypeScript) | SSR for SEO on artist Stories, React ecosystem, file-based routing |
| Backend API | Python 3.12, FastAPI | Async-native, typing, easy ML/NLP integration for matchmaking |
| Graph Database | Neo4j 5.x | Native graph for knowledge-relationship queries; Cypher for traversal |
| Relational DB | PostgreSQL 16 | Users, posts, transactions, consent ledger — ACID guarantees |
| Cache / Queue | Redis 7 + BullMQ (via Python rq) | Session cache, rate limiting, async job processing |
| Search | Meilisearch | Typo-tolerant, fast, self-hostable, supports Unicode/diacritics (critical for Indigenous language names) |
| Object Storage | S3-compatible (MinIO self-hosted or AWS S3 ca-central-1) | Media: artwork images, audio recordings, TTS output |
| Messaging Adapters | Twilio (WhatsApp, SMS), Telegram Bot API, Signal (via signald) | Practice Companion multi-platform delivery |
| Payments | Stripe Connect (Express accounts) | Marketplace split payments, Canadian compliance |
| Auth | NextAuth.js v5 + custom OCAP consent layer | Social login + email; consent state tracked server-side |
| TTS/ASR | EveryVoice (open-source Indigenous TTS), Whisper fine-tuned per language | Community-authorized pronunciation models |
| Deployment | Docker Compose → Railway or Fly.io (Montreal region) | Canadian data residency; single-command deploy |
| CI/CD | GitHub Actions | Lint, test, type-check, deploy on merge to main |

---

## 2. Repository Structure

```
signalgraph/
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── app/
│   │   │   ├── (auth)/               # Login, signup, onboarding
│   │   │   ├── (main)/               # Authenticated layout
│   │   │   │   ├── home/             # Connections-only feed
│   │   │   │   ├── explore/          # Discovery hub
│   │   │   │   │   ├── artists/
│   │   │   │   │   ├── opportunities/
│   │   │   │   │   ├── events/
│   │   │   │   │   └── community/
│   │   │   │   ├── language/          # Practice hub (top-level nav)
│   │   │   │   ├── connections/       # DMs, circles
│   │   │   │   ├── create/            # Post creation
│   │   │   │   ├── activity/          # Notifications
│   │   │   │   ├── profile/           # My Profile, My Graph, Dashboard, Settings
│   │   │   │   └── post/[id]/         # Expanded post view
│   │   │   └── api/                   # Next.js API routes (BFF proxy)
│   │   ├── components/
│   │   │   ├── ui/                    # Design system primitives
│   │   │   ├── post/                  # Post card, expanded view, reactions
│   │   │   ├── story/                 # Artist Story page components
│   │   │   ├── graph/                 # Knowledge identity visualization
│   │   │   ├── consent/              # Data Nutrition Labels, consent toggles
│   │   │   ├── practice/             # Language practice UI (SRS, voice)
│   │   │   └── layout/               # Nav, sidebar, responsive shell
│   │   ├── lib/                       # Client utilities, API client, hooks
│   │   └── public/
│   │
│   └── api/                           # FastAPI backend
│       ├── main.py                    # App entrypoint, CORS, middleware
│       ├── routers/
│       │   ├── auth.py                # Login, signup, session, consent
│       │   ├── users.py               # Profile CRUD, knowledge identity
│       │   ├── posts.py               # Create, read, delete posts
│       │   ├── reactions.py           # React to posts (5 types)
│       │   ├── matches.py             # Matchmaking engine API
│       │   ├── connections.py         # Follow, circle, DM
│       │   ├── feed.py                # Home feed, explore feed
│       │   ├── search.py              # Global search proxy
│       │   ├── practice.py            # Practice companion sessions
│       │   ├── communities.py         # Community admin, Language Authority
│       │   ├── commerce.py            # Stripe checkout, payouts, tips
│       │   ├── opportunities.py       # Grants/funding CRUD
│       │   ├── events.py              # Event CRUD, RSVP
│       │   ├── consent.py             # Consent ledger, data nutrition labels
│       │   ├── media.py               # Upload, presigned URLs
│       │   └── admin.py               # Community admin dashboard
│       ├── models/                     # SQLAlchemy + Pydantic models
│       ├── services/
│       │   ├── graph.py               # Neo4j operations
│       │   ├── matchmaking.py         # Scoring engine
│       │   ├── feed_ranker.py         # Feed ranking algorithm
│       │   ├── consent_engine.py      # Consent state machine
│       │   ├── messaging.py           # Multi-platform adapter
│       │   ├── practice_engine.py     # SRS scheduler, voice session
│       │   ├── tts.py                 # TTS integration (EveryVoice)
│       │   ├── asr.py                 # ASR integration (Whisper)
│       │   └── payments.py            # Stripe Connect logic
│       ├── workers/                    # Background jobs (rq)
│       │   ├── graph_updater.py       # Update Neo4j edges from events
│       │   ├── decay.py               # Daily edge decay
│       │   ├── practice_push.py       # Daily practice notifications
│       │   └── payout.py              # Stripe payout processing
│       ├── migrations/                 # Alembic
│       └── tests/
│
├── packages/
│   └── shared/                        # Shared TypeScript types (API contracts)
│       └── types/
│
├── infrastructure/
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   ├── Dockerfile.api
│   ├── Dockerfile.web
│   └── nginx.conf
│
├── scripts/
│   ├── seed.py                        # Dev seed data
│   └── migrate.py                     # Run all migrations
│
└── .env.example
```

---

## 3. Database Schema (PostgreSQL)

### 3.1 Users & Auth

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT,
    display_name TEXT NOT NULL,
    bio TEXT,
    avatar_url TEXT,
    role TEXT NOT NULL DEFAULT 'user',  -- user | artist | community_admin | platform_admin
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ  -- soft delete for revocation
);

CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    pronouns TEXT,
    location_city TEXT,  -- coarse, never precise
    timezone TEXT,
    availability_hours_per_week INT,
    languages_spoken TEXT[],  -- ISO codes or FirstVoices identifiers
    languages_learning TEXT[],
    art_forms TEXT[],
    skills TEXT[],
    community_affiliations UUID[],  -- references communities(id)
    open_to_discover BOOLEAN NOT NULL DEFAULT FALSE,
    profile_visibility TEXT NOT NULL DEFAULT 'circle_only'  -- circle_only | open
);

CREATE TABLE artist_profiles (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    artist_name TEXT,
    artist_bio TEXT,
    portfolio_url TEXT,
    stripe_account_id TEXT,  -- Stripe Connect Express account
    annual_sales_cents BIGINT NOT NULL DEFAULT 0,  -- for zero-fee starter band calc
    zero_fee_remaining_cents BIGINT NOT NULL DEFAULT 100000  -- $1000 in cents
);
```

### 3.2 Communities & Governance

```sql
CREATE TABLE communities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    language_family TEXT,
    language_code TEXT,  -- FirstVoices identifier
    region TEXT,
    description TEXT,
    governance_contact TEXT,  -- how the community designated admins
    status TEXT NOT NULL DEFAULT 'invited',  -- invited | active | paused | withdrawn
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    withdrawn_at TIMESTAMPTZ
);

CREATE TABLE community_admins (
    community_id UUID REFERENCES communities(id),
    user_id UUID REFERENCES users(id),
    role TEXT NOT NULL DEFAULT 'admin',  -- admin | language_authority | moderator
    appointed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (community_id, user_id)
);

CREATE TABLE community_settings (
    community_id UUID PRIMARY KEY REFERENCES communities(id),
    allow_aggregation BOOLEAN NOT NULL DEFAULT FALSE,
    allow_ai_training BOOLEAN NOT NULL DEFAULT FALSE,
    practice_companion_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    tk_labels JSONB NOT NULL DEFAULT '[]',  -- Local Contexts TK/BC label codes
    default_visibility TEXT NOT NULL DEFAULT 'community_only'
);
```

### 3.3 Posts & Content

```sql
CREATE TYPE post_type AS ENUM ('share', 'ask', 'seek', 'reflect', 'story');
CREATE TYPE reaction_type AS ENUM ('helpful', 'me_too', 'i_can_help', 'vouch', 'suggest');

CREATE TABLE posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    author_id UUID NOT NULL REFERENCES users(id),
    type post_type NOT NULL,
    title TEXT,
    body TEXT NOT NULL,
    media_urls TEXT[],
    tags TEXT[],
    community_id UUID REFERENCES communities(id),
    visibility TEXT NOT NULL DEFAULT 'circle_only',  -- circle_only | community | open_to_discover
    allow_reshare BOOLEAN NOT NULL DEFAULT TRUE,
    allow_ai_training BOOLEAN NOT NULL DEFAULT FALSE,
    tk_labels JSONB NOT NULL DEFAULT '[]',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);

CREATE TABLE stories (
    post_id UUID PRIMARY KEY REFERENCES posts(id),
    artwork_url TEXT NOT NULL,
    artwork_type TEXT,  -- image | video | audio
    artist_narrative TEXT,
    artist_audio_url TEXT,
    cultural_context TEXT,
    materials TEXT,
    price_cents BIGINT,
    currency TEXT DEFAULT 'CAD',
    purchase_url TEXT,
    tip_enabled BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE reactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id),
    user_id UUID NOT NULL REFERENCES users(id),
    type reaction_type NOT NULL,
    suggest_text TEXT,  -- only for 'suggest' type, max 280 chars
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (post_id, user_id, type)
);

CREATE TABLE comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id),
    author_id UUID NOT NULL REFERENCES users(id),
    parent_id UUID REFERENCES comments(id),
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);
```

### 3.4 Connections & Circles

```sql
CREATE TABLE connections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    requester_id UUID NOT NULL REFERENCES users(id),
    recipient_id UUID NOT NULL REFERENCES users(id),
    status TEXT NOT NULL DEFAULT 'pending',  -- pending | accepted | rejected | blocked
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    accepted_at TIMESTAMPTZ,
    UNIQUE (requester_id, recipient_id)
);

CREATE TABLE circles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID NOT NULL REFERENCES users(id),
    name TEXT NOT NULL,
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE circle_members (
    circle_id UUID REFERENCES circles(id),
    user_id UUID REFERENCES users(id),
    added_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (circle_id, user_id)
);

CREATE TABLE direct_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sender_id UUID NOT NULL REFERENCES users(id),
    recipient_id UUID NOT NULL REFERENCES users(id),
    body TEXT NOT NULL,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 3.5 Matchmaking

```sql
CREATE TYPE match_type AS ENUM (
    'study_buddy', 'mentor_mentee', 'collaborator',
    'knowledge_exchange', 'supporter_creator'
);

CREATE TABLE matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_a_id UUID NOT NULL REFERENCES users(id),
    user_b_id UUID NOT NULL REFERENCES users(id),
    type match_type NOT NULL,
    score FLOAT NOT NULL,  -- 0.0 to 1.0
    reason JSONB NOT NULL,  -- explanation of why matched
    status TEXT NOT NULL DEFAULT 'suggested',  -- suggested | accepted | declined | expired
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    acted_at TIMESTAMPTZ
);

CREATE TABLE match_preferences (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    seeking_types match_type[] NOT NULL DEFAULT '{}',
    available_for_mentor BOOLEAN NOT NULL DEFAULT FALSE,
    min_score_threshold FLOAT NOT NULL DEFAULT 0.3,
    active_signals JSONB NOT NULL DEFAULT '["knowledge_complement", "intent_alignment", "graph_proximity"]'
);
```

### 3.6 Consent Ledger

```sql
CREATE TABLE consent_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    feature TEXT NOT NULL,
    action TEXT NOT NULL,  -- granted | denied | reduced | revoked
    category TEXT NOT NULL,
    purpose TEXT NOT NULL,
    duration_days INT,
    source TEXT NOT NULL,  -- onboarding | self_serve | re_consent | community_admin
    merkle_hash TEXT NOT NULL,  -- SHA-256 chained from previous event
    previous_hash TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_consent_state (
    user_id UUID NOT NULL REFERENCES users(id),
    category TEXT NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT FALSE,
    purpose TEXT NOT NULL,
    retention_days INT,
    granted_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    PRIMARY KEY (user_id, category, purpose)
);
```

### 3.7 Practice Companion

```sql
CREATE TABLE practice_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    language_code TEXT NOT NULL,
    session_type TEXT NOT NULL,  -- srs | pronunciation | voice_coaching
    started_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at TIMESTAMPTZ,
    words_practiced INT NOT NULL DEFAULT 0,
    accuracy_score FLOAT
);

CREATE TABLE srs_cards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    language_code TEXT NOT NULL,
    word TEXT NOT NULL,
    translation TEXT,
    audio_url TEXT,  -- deep-link to FirstVoices or community-authorized TTS
    box INT NOT NULL DEFAULT 0,  -- Leitner box 0-4
    next_review_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_reviewed_at TIMESTAMPTZ,
    times_correct INT NOT NULL DEFAULT 0,
    times_incorrect INT NOT NULL DEFAULT 0
);

CREATE TABLE language_wordbanks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    community_id UUID NOT NULL REFERENCES communities(id),
    language_code TEXT NOT NULL,
    word TEXT NOT NULL,
    translation TEXT,
    phoneme_hints TEXT,
    audio_url TEXT,
    firstvoices_url TEXT,
    tier TEXT NOT NULL DEFAULT 'text',  -- full | audio | text
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMPTZ
);
```

### 3.8 Commerce

```sql
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    buyer_id UUID NOT NULL REFERENCES users(id),
    artist_id UUID NOT NULL REFERENCES users(id),
    post_id UUID REFERENCES posts(id),
    type TEXT NOT NULL,  -- purchase | tip | patronage
    gross_amount_cents BIGINT NOT NULL,
    currency TEXT NOT NULL DEFAULT 'CAD',
    commission_cents BIGINT NOT NULL,  -- 7% sales, 4% tips
    processor_fee_cents BIGINT NOT NULL,
    net_to_artist_cents BIGINT NOT NULL,
    stripe_payment_intent_id TEXT,
    stripe_transfer_id TEXT,
    status TEXT NOT NULL DEFAULT 'pending',  -- pending | completed | refunded | failed
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at TIMESTAMPTZ
);

CREATE TABLE commission_allocations (
    transaction_id UUID PRIMARY KEY REFERENCES transactions(id),
    operations_cents BIGINT NOT NULL,       -- 60%
    language_fund_cents BIGINT NOT NULL,    -- 25%
    artist_services_cents BIGINT NOT NULL,  -- 10%
    transition_reserve_cents BIGINT NOT NULL -- 5%
);

CREATE TABLE patronage_subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supporter_id UUID NOT NULL REFERENCES users(id),
    artist_id UUID NOT NULL REFERENCES users(id),
    amount_cents BIGINT NOT NULL,
    frequency TEXT NOT NULL,  -- monthly | quarterly
    stripe_subscription_id TEXT,
    status TEXT NOT NULL DEFAULT 'active',  -- active | paused | cancelled
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 3.9 Events & Opportunities

```sql
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organizer_id UUID NOT NULL REFERENCES users(id),
    community_id UUID REFERENCES communities(id),
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    location TEXT,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ,
    event_type TEXT,  -- art_fair | workshop | gathering | lecture | ceremony
    registration_url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE event_rsvps (
    event_id UUID REFERENCES events(id),
    user_id UUID REFERENCES users(id),
    status TEXT NOT NULL DEFAULT 'interested',  -- interested | going | not_going
    PRIMARY KEY (event_id, user_id)
);

CREATE TABLE opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    posted_by UUID NOT NULL REFERENCES users(id),
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    opportunity_type TEXT NOT NULL,  -- grant | scholarship | residency | job | call_for_proposals
    eligibility JSONB,  -- { nations: [], regions: [], art_forms: [], career_stages: [] }
    deadline_at TIMESTAMPTZ,
    url TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 4. Knowledge Graph Schema (Neo4j)

```cypher
// Node types
(:Person {id, display_name, role})
(:Language {code, name, family, tier})  // tier: full|audio|text
(:ArtForm {name})
(:Community {id, name, region})
(:Skill {name, category})
(:Topic {name})

// Edge types with weights and decay metadata
(:Person)-[:KNOWS {weight, source, created_at, last_signal_at}]->(:Skill)
(:Person)-[:IS_LEARNING {weight, stage, created_at}]->(:Skill)
(:Person)-[:SPEAKS {weight, fluency}]->(:Language)
(:Person)-[:LEARNING_LANGUAGE {weight, stage, started_at}]->(:Language)
(:Person)-[:CREATES {weight, medium}]->(:ArtForm)
(:Person)-[:SUPPORTS {weight, since}]->(:Person)
(:Person)-[:MENTORS {weight, topic}]->(:Person)
(:Person)-[:VOUCHED_FOR {topic, created_at}]->(:Person)
(:Person)-[:FROM_COMMUNITY {verified}]->(:Community)
(:Person)-[:CONNECTED_TO {since}]->(:Person)

// Community/language relationships
(:Community)-[:STEWARDS]->(:Language)
(:Language)-[:FAMILY_OF]->(:Language)
```

### Edge Weight Sources (descending priority)

| Source | Initial Weight | Annual Decay |
|--------|---------------|-------------|
| Explicit self-declaration | 1.0 | 0% (no decay) |
| Vouch from community member | 0.8 | 0% (no decay) |
| Consistent posting (6+ months) | 0.6 | 20% |
| Reaction pattern | 0.3 | 50% |
| Behavioral signal (opted-in) | 0.2 | 75% |

### Key Queries

```cypher
// Knowledge Exchange detection: find complementary pairs
MATCH (a:Person)-[:KNOWS]->(s1:Skill)<-[:IS_LEARNING]-(b:Person),
      (b)-[:KNOWS]->(s2:Skill)<-[:IS_LEARNING]-(a)
WHERE a.id = $user_id AND a <> b
RETURN b, s1, s2, 
       (a_knows_s1.weight + b_knows_s2.weight) / 2 AS complement_score
ORDER BY complement_score DESC
LIMIT 10

// Study Buddy: same language, similar stage
MATCH (a:Person)-[r1:LEARNING_LANGUAGE]->(lang:Language)<-[r2:LEARNING_LANGUAGE]-(b:Person)
WHERE a.id = $user_id AND a <> b
  AND abs(r1.stage - r2.stage) <= 1
RETURN b, lang, r1.stage, r2.stage
ORDER BY abs(r1.stage - r2.stage) ASC
LIMIT 10

// Cross-language phonology: same language family, different language
MATCH (a:Person)-[:LEARNING_LANGUAGE]->(lang_a:Language)-[:FAMILY_OF]->(family:Language),
      (b:Person)-[:LEARNING_LANGUAGE]->(lang_b:Language)-[:FAMILY_OF]->(family)
WHERE a.id = $user_id AND lang_a <> lang_b AND a <> b
RETURN b, lang_a, lang_b, family
LIMIT 10
```

---

## 5. API Endpoints

Base URL: `/api/v1`

### 5.1 Auth

| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/signup` | Create account (email + password) |
| POST | `/auth/login` | Login, returns JWT |
| POST | `/auth/logout` | Invalidate session |
| GET | `/auth/me` | Current user + consent state |
| POST | `/auth/forgot-password` | Password reset email |

### 5.2 Users & Profiles

| Method | Path | Description |
|--------|------|-------------|
| GET | `/users/:id` | Public profile |
| PATCH | `/users/me` | Update own profile |
| GET | `/users/me/graph` | Knowledge identity (My Graph) |
| PATCH | `/users/me/graph/edges/:edge_id` | Edit/delete inferred edge |
| GET | `/users/me/feed-signals` | "What drives your feed" panel |
| PATCH | `/users/me/feed-signals` | Toggle feed signals on/off |
| GET | `/users/me/matches` | Current match suggestions |
| POST | `/users/me/matches/:id/accept` | Accept a match |
| POST | `/users/me/matches/:id/decline` | Decline a match |

### 5.3 Posts

| Method | Path | Description |
|--------|------|-------------|
| POST | `/posts` | Create post (any type) |
| GET | `/posts/:id` | Get single post with reactions |
| PATCH | `/posts/:id` | Edit post |
| DELETE | `/posts/:id` | Soft-delete (revoke) |
| POST | `/posts/:id/reactions` | Add reaction |
| DELETE | `/posts/:id/reactions/:type` | Remove reaction |
| GET | `/posts/:id/comments` | List comments |
| POST | `/posts/:id/comments` | Add comment |

### 5.4 Stories (Artist Vertical)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/stories` | Create Story (extends post) |
| GET | `/stories/:id` | Full Story page data |
| POST | `/stories/:id/support` | Initiate purchase/tip |

### 5.5 Feed

| Method | Path | Description |
|--------|------|-------------|
| GET | `/feed/home?cursor=` | Home feed (connections only) |
| GET | `/feed/explore?tab=&cursor=` | Explore feed (artists/opportunities/events/community) |
| GET | `/feed/language` | Language hub content |

### 5.6 Connections

| Method | Path | Description |
|--------|------|-------------|
| POST | `/connections/request` | Send connection request |
| POST | `/connections/:id/accept` | Accept request |
| POST | `/connections/:id/reject` | Reject request |
| DELETE | `/connections/:id` | Remove connection |
| GET | `/connections` | List all connections |
| GET | `/messages/:user_id` | DM thread with user |
| POST | `/messages/:user_id` | Send DM |

### 5.7 Matchmaking

| Method | Path | Description |
|--------|------|-------------|
| GET | `/matches/suggestions` | Top-N suggested matches |
| GET | `/matches/knowledge-exchange` | Knowledge Exchange candidates |
| GET | `/matches/study-buddies` | Study Buddy candidates |
| PATCH | `/matches/preferences` | Update match preferences |

### 5.8 Practice Companion

| Method | Path | Description |
|--------|------|-------------|
| GET | `/practice/languages` | Available languages (enrolled communities) |
| GET | `/practice/session/new?lang=` | Start practice session |
| POST | `/practice/session/:id/answer` | Submit SRS answer |
| POST | `/practice/voice/start` | Start voice coaching session (WebSocket upgrade) |
| GET | `/practice/progress?lang=` | SRS stats, words mastered |
| GET | `/practice/daily-words?lang=` | Today's review queue |

### 5.9 Communities

| Method | Path | Description |
|--------|------|-------------|
| GET | `/communities` | List active communities |
| GET | `/communities/:id` | Community detail |
| GET | `/communities/:id/dashboard` | Admin dashboard (community admins only) |
| PATCH | `/communities/:id/settings` | Update community settings (admin only) |
| POST | `/communities/:id/pause` | Pause community participation |
| POST | `/communities/:id/withdraw` | Full withdrawal + data deletion trigger |

### 5.10 Commerce

| Method | Path | Description |
|--------|------|-------------|
| POST | `/commerce/checkout` | Create Stripe checkout session |
| POST | `/commerce/tip` | Process one-time tip |
| POST | `/commerce/patronage/subscribe` | Start recurring patronage |
| GET | `/commerce/dashboard` | Artist payout dashboard |
| GET | `/commerce/transparency` | Public transparency data |

### 5.11 Consent

| Method | Path | Description |
|--------|------|-------------|
| GET | `/consent/state` | All consent toggles for current user |
| POST | `/consent/grant` | Grant consent for category+purpose |
| POST | `/consent/revoke` | Revoke consent |
| GET | `/consent/ledger` | Full consent ledger (append-only log) |
| GET | `/consent/nutrition-label/:feature` | Data Nutrition Label for a feature |
| POST | `/consent/export` | Request full data export (GDPR/OCAP) |
| POST | `/consent/delete` | Request account + data deletion |

### 5.12 Search

| Method | Path | Description |
|--------|------|-------------|
| GET | `/search?q=&type=` | Global search (people, posts, communities, events, opportunities) |

### 5.13 Media

| Method | Path | Description |
|--------|------|-------------|
| POST | `/media/upload` | Upload file, returns presigned URL |
| GET | `/media/:id` | Retrieve media (respects TK labels / consent) |

---

## 6. Matchmaking Algorithm

### 6.1 Scoring Function

```python
def compute_match_score(user_a: str, user_b: str, match_type: MatchType) -> MatchResult:
    """
    Returns score 0.0-1.0 and explanation.
    Only uses signals that BOTH users have opted into.
    """
    active_signals_a = get_active_signals(user_a)
    active_signals_b = get_active_signals(user_b)
    shared_signals = active_signals_a & active_signals_b

    dimensions = {}

    if "knowledge_complement" in shared_signals:
        # What A knows that B is learning, and vice versa
        a_knows = graph.get_edges(user_a, "KNOWS")
        b_learning = graph.get_edges(user_b, "IS_LEARNING")
        b_knows = graph.get_edges(user_b, "KNOWS")
        a_learning = graph.get_edges(user_a, "IS_LEARNING")

        forward = cosine_similarity(a_knows, b_learning)
        reverse = cosine_similarity(b_knows, a_learning)

        if match_type == MatchType.KNOWLEDGE_EXCHANGE:
            dimensions["knowledge_complement"] = (forward + reverse) / 2
        elif match_type == MatchType.MENTOR_MENTEE:
            dimensions["knowledge_complement"] = forward  # one-directional

    if "intent_alignment" in shared_signals:
        # Both seeking same relationship type
        a_prefs = get_match_preferences(user_a)
        b_prefs = get_match_preferences(user_b)
        dimensions["intent_alignment"] = 1.0 if match_type in (a_prefs.seeking & b_prefs.seeking) else 0.0

    if "graph_proximity" in shared_signals:
        # Shared connections, communities
        shared_connections = graph.shared_neighbors(user_a, user_b, "CONNECTED_TO")
        shared_communities = graph.shared_neighbors(user_a, user_b, "FROM_COMMUNITY")
        dimensions["graph_proximity"] = min(1.0, (len(shared_connections) * 0.1 + len(shared_communities) * 0.3))

    if "interaction_history" in shared_signals:
        # Already engaged with each other's content
        interactions = count_cross_reactions(user_a, user_b)
        dimensions["interaction_history"] = min(1.0, interactions * 0.2)

    if "availability" in shared_signals:
        # Compatible timezones and frequency
        a_tz, b_tz = get_timezone(user_a), get_timezone(user_b)
        tz_diff = abs(a_tz - b_tz)
        dimensions["availability"] = max(0.0, 1.0 - tz_diff / 12.0)

    if "trust_signals" in shared_signals:
        # Vouches, suggest record
        a_vouches_for_b = graph.vouch_count(user_a, user_b)
        b_vouches_for_a = graph.vouch_count(user_b, user_a)
        dimensions["trust_signals"] = min(1.0, (a_vouches_for_b + b_vouches_for_a) * 0.25)

    # Weighted average (equal weights by default; user can't weight dimensions)
    if not dimensions:
        return MatchResult(score=0.0, reason={})

    score = sum(dimensions.values()) / len(dimensions)

    return MatchResult(
        score=score,
        reason=dimensions,
        match_type=match_type
    )
```

### 6.2 Match Type Detection

| Type | Detection Rule |
|------|---------------|
| Study Buddy | Same language, stage difference ≤ 1 |
| Mentor/Mentee | A has KNOWS edge weight ≥ 0.7 on topic B is IS_LEARNING; A has `available_for_mentor=True` |
| Collaborator | Both posted Seek in overlapping tags; or complementary art forms |
| Knowledge Exchange | A KNOWS X, B IS_LEARNING X; B KNOWS Y, A IS_LEARNING Y (bidirectional complement) |
| Supporter/Creator | B is artist; A has reacted "Support"/"Moved" on 2+ of B's Stories |

### 6.3 Match Generation Schedule

- **Real-time**: When user posts Ask/Seek → immediate candidate search
- **Daily batch**: Run full matchmaking for all users with `seeking_types` set; generate top-5 suggestions per user
- **Decay job**: Daily at 02:00 UTC — decay all graph edges per decay table

---

## 7. Feed Ranking Algorithm

```python
def rank_home_feed(user_id: str, cursor: str = None) -> list[RankedPost]:
    """
    Home feed: ONLY connections. Ranked by relevance, not recency alone.
    """
    connection_ids = get_connections(user_id)
    posts = fetch_recent_posts(author_ids=connection_ids, since_days=7, cursor=cursor)

    user_signals = get_active_feed_signals(user_id)
    user_graph = get_user_knowledge_identity(user_id)

    ranked = []
    for post in posts:
        score = 0.0
        # Base: recency (always active)
        hours_old = (now() - post.created_at).total_hours()
        score += max(0, 1.0 - hours_old / 168)  # linear decay over 7 days

        if "topic_relevance" in user_signals:
            overlap = tag_overlap(post.tags, user_graph.learning_topics)
            score += overlap * 0.4

        if "can_help" in user_signals:
            # Posts I could answer (Ask posts in my KNOWS topics)
            if post.type == "ask":
                knows_overlap = tag_overlap(post.tags, user_graph.knows_topics)
                score += knows_overlap * 0.3

        if "peer_stage" in user_signals:
            # Reflect posts from people at my stage
            if post.type == "reflect":
                stage_sim = stage_similarity(user_id, post.author_id)
                score += stage_sim * 0.2

        ranked.append(RankedPost(post=post, score=score))

    ranked.sort(key=lambda r: r.score, reverse=True)
    return ranked[:50]  # page size


def rank_explore_feed(user_id: str, tab: str, cursor: str = None) -> list[RankedPost]:
    """
    Explore feed: discovery content from opted-in users.
    Only shows content from users with open_to_discover=True.
    """
    posts = fetch_discoverable_posts(tab=tab, cursor=cursor)
    user_graph = get_user_knowledge_identity(user_id)

    ranked = []
    for post in posts:
        # Knowledge graph relevance
        relevance = graph_relevance(user_graph, post.tags, post.author_id)
        # Recency bonus
        recency = max(0, 1.0 - hours_since(post.created_at) / 336)  # 14 days
        score = relevance * 0.7 + recency * 0.3
        ranked.append(RankedPost(post=post, score=score))

    ranked.sort(key=lambda r: r.score, reverse=True)
    return ranked[:50]
```

---

## 8. Consent Engine State Machine

```python
class ConsentState(Enum):
    NOT_ASKED = "not_asked"
    GRANTED = "granted"
    DENIED = "denied"
    REVOKED = "revoked"
    EXPIRED = "expired"

CONSENT_CATEGORIES = {
    "behavioral_signals": {"tier": 1, "default": "NOT_ASKED"},
    "practice_audio": {"tier": 1, "default": "NOT_ASKED"},
    "location_coarse": {"tier": 1, "default": "NOT_ASKED"},
    "matchmaking_availability": {"tier": 1, "default": "NOT_ASKED"},
    "knowledge_identity_inference": {"tier": 1, "default": "NOT_ASKED"},
    "community_aggregation": {"tier": 2, "default": "NOT_ASKED", "requires_community_consent": True},
    "ai_training": {"tier": 3, "default": "NOT_ASKED", "requires_community_consent": True, "requires_agreement": True},
}

def grant_consent(user_id, category, purpose, duration_days=None):
    """Append to consent ledger (immutable) and update state."""
    cat_config = CONSENT_CATEGORIES[category]

    # Tier 2/3: check community consent
    if cat_config.get("requires_community_consent"):
        community = get_user_community(user_id)
        if not community_has_consented(community, category):
            raise ConsentBlockedError("Community has not enabled this category")

    previous = get_latest_consent_event(user_id)
    merkle_hash = sha256(f"{previous.merkle_hash}|{user_id}|{category}|granted|{now()}")

    insert_consent_event(
        user_id=user_id,
        feature=category,
        action="granted",
        category=category,
        purpose=purpose,
        duration_days=duration_days,
        source="self_serve",
        merkle_hash=merkle_hash,
        previous_hash=previous.merkle_hash,
    )

    upsert_consent_state(user_id, category, purpose, enabled=True, duration_days=duration_days)
```

---

## 9. Practice Companion — SRS Engine

```python
LEITNER_INTERVALS = {
    0: timedelta(hours=4),     # New card: review in 4 hours
    1: timedelta(days=1),      # Box 1: review tomorrow
    2: timedelta(days=3),      # Box 2: review in 3 days
    3: timedelta(days=7),      # Box 3: review in 1 week
    4: timedelta(days=14),     # Box 4: review in 2 weeks (mastered threshold)
}

def process_answer(card_id: str, correct: bool):
    card = get_card(card_id)
    if correct:
        card.box = min(card.box + 1, 4)
        card.times_correct += 1
    else:
        card.box = 0  # Reset to box 0 on incorrect
        card.times_incorrect += 1

    card.last_reviewed_at = now()
    card.next_review_at = now() + LEITNER_INTERVALS[card.box]
    save_card(card)

    # Update knowledge graph if mastered
    if card.box >= 4:
        graph.upsert_edge(
            user_id=card.user_id,
            target_type="Skill",
            target_name=f"vocab:{card.language_code}:{card.word}",
            edge_type="KNOWS",
            weight=0.5,
            source="srs_mastered"
        )

def get_daily_queue(user_id: str, language_code: str, limit: int = 20) -> list[SRSCard]:
    """Return cards due for review, prioritizing overdue lower boxes."""
    return query("""
        SELECT * FROM srs_cards
        WHERE user_id = :uid AND language_code = :lang
          AND next_review_at <= now()
        ORDER BY box ASC, next_review_at ASC
        LIMIT :limit
    """, uid=user_id, lang=language_code, limit=limit)
```

---

## 10. Multi-Platform Messaging Adapter

```python
class MessageAdapter(Protocol):
    async def send_text(self, recipient: str, text: str) -> None: ...
    async def send_audio(self, recipient: str, audio_url: str) -> None: ...
    async def send_card(self, recipient: str, card: PracticeCard) -> None: ...

class WhatsAppAdapter(MessageAdapter):
    """Via Twilio WhatsApp Business API."""
    async def send_text(self, recipient, text):
        await twilio_client.messages.create(
            body=text, from_=f"whatsapp:{WHATSAPP_NUMBER}", to=f"whatsapp:{recipient}"
        )

class TelegramAdapter(MessageAdapter):
    """Via Telegram Bot API."""
    async def send_text(self, recipient, text):
        await bot.send_message(chat_id=recipient, text=text)

class SMSAdapter(MessageAdapter):
    """Via Twilio SMS. Fallback for users without messaging apps."""
    async def send_text(self, recipient, text):
        await twilio_client.messages.create(body=text, from_=SMS_NUMBER, to=recipient)

class WebChatAdapter(MessageAdapter):
    """WebSocket-based in-app chat for users on the web."""
    async def send_text(self, recipient, text):
        await ws_manager.send(recipient, {"type": "text", "body": text})

ADAPTERS = {
    "whatsapp": WhatsAppAdapter(),
    "telegram": TelegramAdapter(),
    "sms": SMSAdapter(),
    "web": WebChatAdapter(),
}

async def send_practice_push(user_id: str):
    """Send daily practice reminder via user's preferred channel."""
    user = get_user(user_id)
    adapter = ADAPTERS[user.preferred_channel]
    queue = get_daily_queue(user_id, user.active_language)
    if queue:
        card = queue[0]
        await adapter.send_card(user.channel_address, card)
```

---

## 11. Stripe Connect Integration

```python
COMMISSION_RATES = {
    "purchase": Decimal("0.07"),   # 7%
    "tip": Decimal("0.04"),        # 4%
    "patronage": Decimal("0.04"), # 4%
}

COMMISSION_CAPS = {
    "purchase": Decimal("0.08"),
    "tip": Decimal("0.05"),
    "patronage": Decimal("0.05"),
}

ALLOCATION = {
    "operations": Decimal("0.60"),
    "language_fund": Decimal("0.25"),
    "artist_services": Decimal("0.10"),
    "transition_reserve": Decimal("0.05"),
}

async def create_checkout(buyer_id: str, artist_id: str, post_id: str, amount_cents: int, tx_type: str):
    artist = get_artist_profile(artist_id)
    rate = COMMISSION_RATES[tx_type]

    # Zero-fee starter band
    if artist.zero_fee_remaining_cents > 0 and tx_type == "purchase":
        effective_rate = Decimal("0")
        artist.zero_fee_remaining_cents -= amount_cents
    else:
        effective_rate = rate

    commission_cents = int(amount_cents * effective_rate)
    # Stripe application_fee_amount handles the split
    session = await stripe.checkout.Session.create(
        mode="payment",
        line_items=[{"price_data": {"currency": "cad", "unit_amount": amount_cents, "product_data": {"name": f"Support for {artist.artist_name}"}}, "quantity": 1}],
        payment_intent_data={
            "application_fee_amount": commission_cents,
            "transfer_data": {"destination": artist.stripe_account_id},
        },
        metadata={"buyer_id": buyer_id, "artist_id": artist_id, "post_id": post_id, "tx_type": tx_type},
    )
    return session.url
```

---

## 12. Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/signalgraph
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PLATFORM_ACCOUNT=acct_...

# Messaging
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_NUMBER=+1...
TWILIO_SMS_NUMBER=+1...
TELEGRAM_BOT_TOKEN=

# Storage
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=
S3_SECRET_KEY=
S3_BUCKET=signalgraph-media

# Search
MEILISEARCH_URL=http://localhost:7700
MEILISEARCH_KEY=

# AI/ML
EVERYVOICE_API_URL=
WHISPER_MODEL_PATH=

# App
SITE_URL=http://localhost:3000
API_URL=http://localhost:8000
ENVIRONMENT=development  # development | staging | production
```

---

## 13. Implementation Priority (Build Order)

A coding agent should implement in this order to have a working system at each stage:

### Phase A: Core Platform (MVP — first buildable slice)

1. **Auth + Users** — signup, login, profile CRUD
2. **Posts** — create Share/Ask/Seek/Reflect, list feed (chronological)
3. **Reactions** — 5 reaction types on posts
4. **Connections** — request, accept, reject; circle membership
5. **Home Feed** — connections-only, chronological initially
6. **Basic Search** — Meilisearch indexing of posts and users
7. **UI Shell** — left nav, responsive layout, post cards

### Phase B: Knowledge Graph + Matchmaking

8. **Neo4j integration** — sync user profile data as nodes/edges
9. **Graph update worker** — posts and reactions create/update edges
10. **Edge decay worker** — daily decay job
11. **Matchmaking engine** — all 5 match types, scoring function
12. **Match suggestions UI** — display, accept, decline
13. **Feed ranking** — replace chronological with scored feed
14. **My Graph page** — knowledge identity visualization + edit

### Phase C: Artist Vertical + Commerce

15. **Stories** — extended post type with artwork, narrative, consent controls
16. **Stripe Connect onboarding** — artist Express account creation
17. **Checkout + tips** — purchase flow, commission split
18. **Patronage subscriptions** — recurring support
19. **Artist dashboard** — sales, payouts, transparency breakdown
20. **Explore: Artists tab** — masonry grid, discovery

### Phase D: Practice Companion

21. **Language wordbanks** — community-authorized vocabulary
22. **SRS engine** — Leitner boxes, daily queue, progress tracking
23. **Web practice UI** — flashcard interface, voice recording
24. **TTS integration** — EveryVoice for pronunciation playback
25. **ASR integration** — Whisper for pronunciation evaluation
26. **Messaging adapters** — WhatsApp, Telegram, SMS delivery
27. **Practice → Platform bridge** — practice events create posts/matches

### Phase E: Governance + Consent

28. **Consent engine** — state machine, ledger, merkle chain
29. **Data Nutrition Labels** — per-feature consent UI
30. **Community admin dashboard** — settings, TK labels, aggregation control
31. **Community withdrawal flow** — pause, withdraw, data extraction/deletion
32. **Living Consent Ledger UI** — full history, export

### Phase F: Remaining Features

33. **Events + Opportunities** — CRUD, RSVP, deadline tracking
34. **Explore: Opportunities, Events, Community tabs**
35. **DMs** — direct messaging between connections
36. **Notifications** — activity feed, match alerts
37. **Transparency report** — public dashboard
38. **Reciprocity rebate calculation** — annual surplus distribution

---

## 14. Key Technical Decisions

| Decision | Choice | Alternative Considered | Why |
|----------|--------|----------------------|-----|
| Separate relational + graph DB | PostgreSQL + Neo4j | Single PostgreSQL with recursive CTEs | Knowledge graph queries (multi-hop traversal, complement detection) are dramatically simpler in Cypher; relational data (transactions, consent) needs ACID |
| FastAPI backend | Python | Node.js (Express/NestJS) | ML/NLP libraries (Whisper, EveryVoice) are Python-native; async perf adequate for this scale |
| Next.js frontend | React/Next | SvelteKit, Remix | Largest ecosystem, best SSR story for SEO on artist pages, team familiarity |
| Stripe Connect Express | Express accounts | Custom accounts | Lower onboarding friction for artists; platform handles most compliance |
| Meilisearch over Elasticsearch | Meilisearch | Elasticsearch, Typesense | Native Unicode/diacritics support critical for Indigenous language names (SENĆOŦEN, Sḵwx̱wú7mesh); simpler ops |
| Canadian data residency | Montreal region (ca-central-1 or equivalent) | US regions | OCAP Possession principle; PIPEDA compliance; community trust |
| Append-only consent ledger | PostgreSQL table with merkle chain | Separate blockchain/immutable DB | Simpler ops; merkle chain provides tamper evidence without blockchain complexity |

---

## 15. Non-Functional Requirements

| Requirement | Target | How |
|-------------|--------|-----|
| Response time (API) | p95 < 200ms | Redis caching, Neo4j query optimization, connection pooling |
| Response time (feed) | p95 < 500ms | Pre-computed feed cache, incremental updates |
| Availability | 99.5% | Railway multi-instance; PostgreSQL with streaming replication |
| Data residency | Canada only | All infra in ca-central-1; no cross-border replication |
| Concurrent users (Phase 1) | 30 | Single instance sufficient |
| Concurrent users (Phase 3) | 5,000 | Horizontal scaling of API; read replicas for PostgreSQL |
| Media upload limit | 50MB per file | Presigned S3 direct upload; server never buffers |
| Deletion SLA | 24 hours | Background worker processes deletion queue; propagates to all layers including backups |
| Backup frequency | Every 6 hours | PostgreSQL WAL archiving; Neo4j dump; S3 versioning |
| Unicode support | Full ICU | All text columns UTF-8; frontend uses `Intl`; search engine configured for Indigenous orthographies |
