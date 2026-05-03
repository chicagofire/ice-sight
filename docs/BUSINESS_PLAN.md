# Ice Sight - Business Plan

## Vision

Real-time AI-powered sports analytics for youth athletics, starting with hockey. Paired with affordable, modular scoreboard hardware.

## Product Lines

### 1. Ice Sight App (iOS) - PRIMARY, IMMEDIATE
Real-time video analysis of youth hockey games from a phone camera.

**MVP Features:**
- Player identification and tracking via jersey numbers/colors
- Time on ice per player
- Shot on goal detection and counting
- Goal detection
- Penalty tracking (manual input initially, auto-detect later)
- +/- per player
- Game summary reports (shareable with parents/coaches)

**Phase 2 Features:**
- Shot speed estimation (using frame-by-frame puck tracking)
- Offsides detection
- Face-off win percentage
- Passing analysis / possession time
- Heat maps (player positioning tendencies)
- Multi-game season statistics and trends
- Player development tracking over time

**Phase 3 - Multi-Sport Expansion:**
- Basketball (points, rebounds, assists, minutes, shot charts)
- Lacrosse (goals, assists, ground balls, face-off wins)
- Soccer (goals, assists, possession, distance covered)
- Common analytics engine with sport-specific modules

### 2. Web Platform - SECONDARY
- Video upload for post-game analysis (same AI engine, server-side)
- Team/league management portal
- Season-long analytics dashboards
- Video clip sharing (highlights, teachable moments)
- Potential for league-wide stat aggregation

### 3. Modular Scoreboard Hardware - SEPARATE BUSINESS LINE
- Low-cost LED scoreboard panels (modular, connectable)
- Phone app controller (replaces complex proprietary control boxes)
- Configurable layouts for different sports
- Portable for travel teams / outdoor fields
- Integration with Ice Sight app (auto-update score from video analysis)

---

## Market Analysis

### Target Customers
- **Primary:** Youth hockey coaches and team managers
- **Secondary:** Hockey parents who want stats on their kids
- **Tertiary:** Youth sports leagues and rink operators (scoreboard)

### Market Size
- ~560,000 registered youth hockey players in the US (USA Hockey)
- ~40,000 youth hockey teams
- Thousands of ice rinks, many with aging/expensive scoreboard systems
- Adjacent sports multiply the addressable market significantly

### Competitive Landscape
- **Hudl:** Dominant in high school/college, expensive, not real-time, not youth-focused
- **HomeCourt (NBA):** Basketball-only, consumer-focused, proves the concept works
- **Catapult/STATSports:** Wearable-based, expensive, pro/college level
- **Scoreboards:** Daktronics, Nevco - expensive ($5K-$50K+), complex controllers
- **Gap:** No affordable real-time AI video analysis for youth hockey

### Differentiators
- Real-time (not post-game upload)
- Phone-only (no extra hardware needed for analytics)
- Youth-focused pricing and simplicity
- Hockey-first (underserved sport in tech)
- Scoreboard integration creates ecosystem lock-in

---

## Revenue Model

### App
- **Freemium:** Basic game tracking free (manual stat entry, limited auto-detection)
- **Pro subscription:** $9.99/month or $79.99/year per user
  - Full AI video analysis
  - Season stats and trends
  - Export and sharing features
- **Team plan:** $199.99/year (covers all coaches/managers on a team)
- **League plan:** Custom pricing

### Web Platform
- Included with Pro subscription
- Additional storage tiers for video archive

### Scoreboard Hardware
- Target retail: $500-$1,500 per unit (vs $5K-$50K for incumbents)
- Margin target: 40-50%
- Controller app: free (drives hardware sales)
- Recurring revenue: replacement panels, accessories

---

## Technical Architecture (App)

### Core Technology Stack
- **Platform:** iOS (Swift/SwiftUI), Android later
- **On-device ML:** Core ML for real-time inference
- **Models needed:**
  - Player detection and tracking (pose estimation + jersey recognition)
  - Puck/ball tracking
  - Action classification (shot, pass, goal, penalty)
  - Rink/field boundary detection
- **Backend:** Cloud API for user accounts, stat storage, team management
- **Video pipeline:** AVFoundation for camera capture, Vision framework for preprocessing

### Key Technical Challenges
1. **Real-time performance on phone:** Models must run at 30fps on-device
2. **Player identification:** Jersey number OCR in motion, at distance, with variable lighting
3. **Puck tracking:** Small, fast-moving object - hardest computer vision problem in the app
4. **Camera angle variability:** Users will film from stands at various angles/distances
5. **Rink detection:** Need to understand rink geometry for offsides, zones, etc.

### Recommended Approach
- Start with player tracking + manual stat augmentation (tap to record events)
- Layer in automated detection as models improve
- Use on-device inference for latency-sensitive features
- Use cloud processing for complex post-game analysis
- Collect anonymized training data from users to continuously improve models

---

## Go-to-Market Strategy

### Phase 1: Validation (Months 1-3)
- Build MVP with core tracking features
- Semi-automated: AI assists, user confirms/corrects
- Beta test with 5-10 local youth hockey teams
- Collect feedback and training data

### Phase 2: Launch (Months 4-6)
- Launch on App Store (hockey only)
- Target hockey parent Facebook groups, hockey forums
- Partner with 2-3 local youth hockey leagues
- Free tier to drive adoption, convert to Pro

### Phase 3: Growth (Months 6-12)
- Add web platform
- Expand to additional hockey markets
- Begin work on second sport
- Start scoreboard hardware prototyping

### Phase 4: Scale (Year 2+)
- Multi-sport support
- Scoreboard hardware launch
- League-level partnerships
- Android app

---

## Financials (Rough Estimates)

### Startup Costs
- Development (if self-funded/bootstrapped): $0 (sweat equity) - $150K (contractors)
- Apple Developer Account: $99/year
- Cloud infrastructure (early): $100-500/month
- ML training compute: $500-2,000 for initial model training
- Legal (LLC, terms, privacy policy): $1,000-3,000

### Revenue Targets
- Year 1: 500 paying users = ~$40K ARR
- Year 2: 5,000 paying users + scoreboard pilot = ~$400K + hardware revenue
- Year 3: 25,000 paying users + multi-sport + scoreboard scale = $2M+

### Funding Considerations
- Bootstrappable for MVP if you can build the app yourself
- Seed round ($500K-$1M) would accelerate ML development and hiring
- Sports tech VCs: Elysian Park, SeventySix Capital, Courtside Ventures

---

## Immediate Action Items

### Now (This Week)
1. **Form the business entity** (LLC or Inc - talk to a lawyer about structure given hardware plans)
2. **Set up the project repo** (this repo - Ice Sight)
3. **Define MVP scope** - lock down exactly which features ship first
4. **Research Core ML capabilities** - what's feasible on-device today for player/puck tracking

### Next 2 Weeks
5. **Prototype camera capture pipeline** - get video frames flowing through Vision/Core ML
6. **Experiment with player detection models** - test YOLO/MobileNet variants on hockey footage
7. **Design the game recording UX** - wireframes for the core filming + stat tracking flow
8. **Collect sample hockey footage** - record games for model training/testing

### Next Month
9. **Build stat tracking MVP** - manual stat entry with basic video overlay
10. **Begin ML model training** - player detection as first automated feature
11. **Set up backend** - user accounts, game/stat storage
12. **Start beta tester recruitment** - reach out to local hockey leagues
