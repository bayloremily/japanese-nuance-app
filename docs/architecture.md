# Architecture & Technical Roadmap

## Current: Static HTML Prototype

**Status**: ✓ Complete  
**Technology**: HTML5 + CSS3 + Vanilla JavaScript  
**Hosting**: Any static host (GitHub Pages, Vercel, Netlify)

### Why This Approach for MVP
- Zero build tools or dependencies
- Works in any browser
- Easy to share and iterate
- Perfect for validating core mechanic
- No server maintenance

---

## Phase 1: Full Web App (Weeks 1-6)

### Frontend Stack
- **Framework**: React 18+ (TypeScript)
- **Styling**: Tailwind CSS + CSS Modules for components
- **State Management**: Zustand (lightweight, intuitive)
- **Build Tool**: Vite (fast, modern, zero-config)
- **Package Manager**: pnpm (faster than npm)

### Backend Stack
- **Platform**: Supabase (PostgreSQL + real-time + auth)
- **Authentication**: Supabase Auth (email/password + social login)
- **Database**: PostgreSQL (structured schema)
- **Real-time**: Supabase WebSockets (for future social features)
- **Storage**: Supabase Storage (for audio and images)

### Project Structure
```
japanese-nuance-app/
├── public/
│   ├── audio/           # Native speaker recordings (CDN-hosted)
│   ├── backgrounds/     # Scene backgrounds
│   └── characters/      # Character portraits
├── src/
│   ├── components/
│   │   ├── SceneRenderer.tsx
│   │   ├── NuanceChallenge.tsx
│   │   ├── ExplanationPanel.tsx
│   │   └── CharacterPortrait.tsx
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Learn.tsx
│   │   ├── Progress.tsx
│   │   └── Settings.tsx
│   ├── hooks/
│   │   ├── useScenes.ts
│   │   ├── useProgress.ts
│   │   └── useAuth.ts
│   ├── services/
│   │   ├── supabaseClient.ts
│   │   ├── scenesService.ts
│   │   └── progressService.ts
│   ├── types/
│   │   ├── Scene.ts
│   │   ├── Challenge.ts
│   │   ├── User.ts
│   │   └── Progress.ts
│   ├── styles/
│   │   └── globals.css
│   └── App.tsx
├── vite.config.ts
├── tsconfig.json
└── package.json
```

### Setup Process
```bash
# Create new Vite project
npm create vite@latest japanese-nuance-app -- --template react-ts

# Install dependencies
cd japanese-nuance-app
pnpm install

# Install key packages
pnpm add supabase zustand framer-motion

# Start dev server
pnpm dev
```

---

## Phase 2: Mobile & Enhanced Features (Weeks 7-12)

### Mobile Approach: React Native / Expo

**Decision Tree:**
- **If web-first**: Use Capacitor to wrap web app as native
- **If mobile-first**: React Native with Expo (simpler than bare React Native)

**Recommended: Hybrid approach**
- Shared logic layer (business logic, API calls)
- React web app for initial launch
- React Native (Expo) for iOS/Android

### Structure for Multiplatform
```
japanese-nuance-app/
├── packages/
│   ├── shared/              # Common business logic, types, utilities
│   ├── web/                 # React web app
│   ├── mobile/              # React Native Expo app
│   └── content/             # Scenarios and data (shared)
├── monorepo root
├── pnpm-workspace.yaml
└── scripts/                 # Build & deploy scripts
```

### Features to Add
- **Offline Support**: Service Workers + local caching
- **Push Notifications**: Gentle (non-intrusive) progress reminders
- **Social Features**: See what other learners chose
- **Community Notes**: Share insights from explanations
- **Tutor Integration**: Connect with real teachers for feedback

---

## Database Schema (PostgreSQL via Supabase)

### Core Tables

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  username VARCHAR(100) UNIQUE,
  profile_picture_url VARCHAR(500),
  native_language VARCHAR(50),
  learning_level VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Scenarios/Chapters
CREATE TABLE scenarios (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255),
  description TEXT,
  setting VARCHAR(100),
  emotional_theme TEXT,
  sequence_index INT,
  release_date TIMESTAMP,
  is_published BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Scenes (part of scenarios)
CREATE TABLE scenes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  scenario_id UUID REFERENCES scenarios(id) ON DELETE CASCADE,
  title VARCHAR(255),
  narration TEXT,
  sequence_index INT,
  emotional_tone TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Characters
CREATE TABLE characters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100),
  age INT,
  personality TEXT,
  speech_style JSONB,
  portrait_url VARCHAR(500),
  backstory TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Character appearances in scenes
CREATE TABLE scene_characters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  scene_id UUID REFERENCES scenes(id) ON DELETE CASCADE,
  character_id UUID REFERENCES characters(id) ON DELETE CASCADE,
  dialogue_flow JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Nuance Challenges
CREATE TABLE nuance_challenges (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  scene_id UUID REFERENCES scenes(id) ON DELETE CASCADE,
  context_description TEXT,
  emotional_context JSONB,
  sequence_index INT,
  difficulty_level VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Challenge Options
CREATE TABLE challenge_options (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  challenge_id UUID REFERENCES nuance_challenges(id) ON DELETE CASCADE,
  japanese_text VARCHAR(255),
  romaji VARCHAR(255),
  is_correct BOOLEAN,
  order_index INT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Nuance Explanations
CREATE TABLE nuance_explanations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  challenge_id UUID REFERENCES nuance_challenges(id) ON DELETE CASCADE,
  correct_option_id UUID REFERENCES challenge_options(id),
  explanation_text TEXT,
  tone_indicators TEXT[],
  formality_level VARCHAR(20),
  cultural_note TEXT,
  audio_url VARCHAR(500),
  verified_by_native BOOLEAN DEFAULT false,
  verified_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Wrong Answer Analysis
CREATE TABLE wrong_answer_analysis (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  explanation_id UUID REFERENCES nuance_explanations(id) ON DELETE CASCADE,
  wrong_option_id UUID REFERENCES challenge_options(id),
  problem_description TEXT,
  why_awkward TEXT,
  sounds_like TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- User Progress
CREATE TABLE user_progress (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  challenge_id UUID REFERENCES nuance_challenges(id) ON DELETE CASCADE,
  selected_option_id UUID REFERENCES challenge_options(id),
  is_correct BOOLEAN,
  completed_at TIMESTAMP DEFAULT NOW(),
  revisited_count INT DEFAULT 0,
  reflection_note TEXT,
  UNIQUE(user_id, challenge_id)
);

-- Relationships & Story Branching
CREATE TABLE relationship_state (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  character_id UUID REFERENCES characters(id) ON DELETE CASCADE,
  relationship_tier VARCHAR(50),
  trust_level INT,
  last_interaction TIMESTAMP,
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Learner Notes
CREATE TABLE learner_notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  challenge_id UUID REFERENCES nuance_challenges(id) ON DELETE CASCADE,
  note_text TEXT,
  tags TEXT[],
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Indexes (for Performance)
```sql
CREATE INDEX idx_user_progress ON user_progress(user_id, completed_at);
CREATE INDEX idx_challenge_scene ON nuance_challenges(scene_id);
CREATE INDEX idx_scene_scenario ON scenes(scenario_id);
CREATE INDEX idx_user_relationship ON relationship_state(user_id, character_id);
```

---

## API Design (Supabase RPC + REST)

### REST Endpoints
```
GET    /api/scenarios              # Fetch all scenarios
GET    /api/scenarios/:id          # Fetch scenario detail
GET    /api/scenes/:id             # Fetch scene with dialogue
GET    /api/challenges/:id         # Fetch challenge with options
POST   /api/progress               # Log challenge completion
GET    /api/progress/user          # Get user's progress
PUT    /api/progress/:challengeId  # Update attempt (revisit)
GET    /api/relationships          # Get character relationships
```

### Real-time Subscriptions (Supabase WebSockets)
```typescript
// Real-time progress sync
supabase
  .from('user_progress')
  .on('*', (payload) => {
    // Update UI when progress changes on another device
  })
  .subscribe();

// Real-time leaderboard (future)
supabase
  .from('user_progress')
  .on('INSERT', (payload) => {
    // Update community stats
  })
  .subscribe();
```

---

## Deployment Strategy

### Frontend Deployment
- **Development**: `localhost:5173` (Vite dev server)
- **Staging**: Vercel preview branch
- **Production**: Vercel main branch deployment

```bash
# Vercel auto-deploys on push to main
# Environment variables in Vercel dashboard:
VITE_SUPABASE_URL=https://[project].supabase.co
VITE_SUPABASE_ANON_KEY=[your-anon-key]
```

### Backend (Supabase)
- **Development**: Supabase dev instance (free tier)
- **Production**: Supabase paid tier with backups
- Database migrations managed via Supabase CLI

```bash
# Create migration
supabase migration new add_user_table

# Push to production
supabase db push --linked
```

### Audio CDN
- Store audio files in Cloudflare R2 (cheaper than S3)
- Reference via CDN URL in database
- Future: Use Supabase Storage for simpler setup

### Mobile Deployment
```bash
# iOS via TestFlight → App Store
eas build --platform ios
eas submit --platform ios

# Android via Google Play Console
eas build --platform android
eas submit --platform android
```

---

## Development Workflow

### Local Setup
```bash
# Clone repo
git clone https://github.com/yourusername/japanese-nuance-app.git
cd japanese-nuance-app

# Install dependencies
pnpm install

# Set up environment
cp .env.example .env.local

# Start dev server
pnpm dev

# Start Supabase local (optional)
supabase start
```

### Feature Development
1. Create feature branch: `git checkout -b feature/nuance-explanations`
2. Develop locally with hot reload
3. Test in browser/mobile
4. Commit: `git commit -m "feat: add explanation UI"`
5. Push: `git push origin feature/nuance-explanations`
6. Open PR for review
7. Merge to main → auto-deploys to staging
8. Test staging → merge to production

---

## Performance Optimization

### Frontend
- **Code Splitting**: Route-based lazy loading
- **Image Optimization**: Next-gen formats, responsive sizes
- **Caching**: Service Workers for offline support
- **Bundle Analysis**: Webpack Bundle Analyzer

### Backend
- **Query Optimization**: Indexes, pagination
- **Connection Pooling**: Supabase handles automatically
- **Caching**: Redis (phase 3+)

### Target Metrics
- **FCP** (First Contentful Paint): < 2 seconds
- **LCP** (Largest Contentful Paint): < 2.5 seconds
- **CLS** (Cumulative Layout Shift): < 0.1
- **TTFB** (Time to First Byte): < 500ms

---

## Scaling Strategy

### Phase 1 (MVP - 1K users)
- Single Vercel deployment
- Supabase free/starter tier
- Static assets on Vercel CDN

### Phase 2 (Growth - 10K users)
- Supabase paid tier
- Cloudflare R2 for audio
- Redis cache layer (optional)
- Monitoring: Sentry, LogRocket

### Phase 3 (Scale - 100K+ users)
- Database replication
- Edge functions for content delivery
- Advanced analytics
- Microservices if needed

---

## Security

### Authentication
- Supabase Auth (built-in OAuth, MFA)
- JWT tokens with 1-hour expiry
- Refresh token rotation

### Data Protection
- HTTPS everywhere
- Row-level security (RLS) in PostgreSQL
- Encrypt audio URLs with expiring signatures

### Privacy
- GDPR compliant data handling
- User data export/deletion
- Privacy policy & terms

---

## Monitoring & Analytics

### User Insights
- Which challenges learners struggle with
- Common wrong answers (helps refine explanations)
- Time spent per scene
- Completion rates

### Technical Monitoring
- Error tracking (Sentry)
- Performance monitoring (Vercel Analytics)
- Database health (Supabase console)
- User session tracking (Posthog - optional)

---

## Next Steps

1. ✓ Validate core mechanic with HTML prototype
2. → Set up Supabase project
3. → Build React web app (Phase 1)
4. → Expand content (more scenarios)
5. → Mobile apps (Phase 2)
6. → Community features (Phase 3)

---

**Questions?** Open an issue or discussion!
