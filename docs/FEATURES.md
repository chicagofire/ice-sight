# Ice Sight - Feature Definitions

## Assumptions
1. Most rinks have stands/bleachers on one side of the rink opposite the player benches. The top of the stands generally provides a good view of the ice surface. This is the expected camera position.
2. Existing stats tracking is done by parents and is pretty low quality, so anything automated is likely strictly better. We don't have to be perfect - we have to be better than a distracted parent with a clipboard.

## Tier 1: MVP (Semi-Automated)

### 1.1 Game Setup
- Select home/away teams (or create new)
- Input roster: player name, jersey number, position
- Select jersey colors (primary, secondary, number color) for each team
- Set period length (youth hockey varies: 10, 12, 15, 17 min periods)
- Set number of periods (typically 3, some youth leagues play 2)
- Running time vs stop time toggle

### 1.2 Camera Capture
- Landscape-only recording mode
- Stabilization (software-based, compensate for hand shake in stands)
- Guidance overlay: "Position camera to see full rink width"
- Auto-detect if camera angle covers full/half/partial rink
- Record at 1080p minimum, 4K preferred for number recognition at distance
- Frame rate: 30fps minimum, 60fps preferred for puck tracking later

### 1.3 Rink Detection (Automated)
- Detect rink boundaries (boards, glass line)
- Detect center red line
- Detect blue lines (2)
- Detect goal lines (2)
- Detect face-off circles: 4 in corners + 1 at center ice
- Detect face-off dots: 4 in neutral zone (no circles)
- Detect goals/nets (2)
- Build homography mapping from camera perspective to top-down rink coordinates
- Handle partial rink views (camera doesn't always see full ice)
- Standard NHL/USA Hockey rink: 200ft x 85ft
  - International/Olympic: 200ft x 100ft (less common in US youth)

### 1.4 Player Detection and Tracking (Automated)
- Detect all skaters on ice using object detection
- Classify players by team based on jersey color
- Track individual players across frames (maintain identity through occlusion, collisions)
- Detect goalies (distinct equipment profile, position near net)
- Detect referees (striped jerseys, distinct from players)

### 1.5 Jersey Number Recognition (Automated, Best-Effort)
- OCR on jersey backs when visible and legible
- Confidence scoring - only assign identity when confident
- Handle difficult colorways gracefully (flag low-confidence reads)
- User can manually correct/confirm player IDs during or after game
- Build per-game model: once a number is read confidently, use body tracking to maintain identity

### 1.6 Time on Ice (Automated)
- Track when each player is on the ice vs on the bench
- Detect line changes (players entering/exiting the ice surface)
- Per-player TOI per period and total
- Per-line TOI if lines are configured
- Shift length tracking (average, min, max)

### 1.7 Shot Detection (Semi-Automated Initially)
- **Automated cue:** Detect shooting motion (stick wind-up + follow-through)
- **Automated cue:** Detect goalie save posture (butterfly, glove, blocker)
- **Manual fallback:** User taps "Shot" button; app uses 3-5 second frame buffer to determine player(s) involved
- Track: shooter, shot location (if determinable), result (save, goal, miss, blocked)
- Shots on goal vs shot attempts
- Note: From standard viewing angle (stands opposite benches), shot-on-goal determination will be imperfect - but still better than manual parent tracking

### 1.8 Goal Detection (Semi-Automated)
- **Automated cues:**
  - Referee arm signal: pointing at the goal = goal scored
  - Player celebration clustering
  - Puck entering net (visible in some angles, but distinguishing inside vs outside of net is very difficult)
  - Note: No goal lights at youth/rec/community rinks - that's a pro arena feature
- **Manual fallback:** User taps "Goal" button; app uses 3-5 second frame buffer to determine player(s) involved
- Auto-attribute to nearest player or prompt user to select scorer
- Track: scorer, primary assist, secondary assist, time, period, even strength/PP/SH
- Deflections and tip-ins will be very hard to auto-detect but worth attempting
- **Scorekeeping mode:** Allow manual override of scorer/assists per referee's official determination

### 1.9 On-Ice Officials
- At higher levels: **referees** (orange/red armbands, call penalties) and **linesmen** (no armbands, call offsides/icing, conduct face-offs)
- At youth levels: often just 2 officials sharing all responsibilities (no ref/linesman split)
- **Arm raised = stoppage upcoming** but is ambiguous: could be penalty, offsides, or icing depending on context
- Delayed penalty: arm stays up until offending team touches puck, then play stops (older age divisions)
- Offsides: immediate whistle at younger ages; delayed at older ages (players can "tag up" on blue line to wave it off)

### 1.10 Penalty Detection (Semi-Automated)
- **Automated cues:**
  - Official arm raised (ambiguous - needs context to distinguish from offsides/icing)
  - Player escorted to / entering penalty box (strong penalty signal)
- **Manual input:** Penalty type, player, duration
- **Scorekeeping mode:** User presses button to trigger audio capture of official's penalty announcement (e.g., "#49, 2 minutes for roughing")
  - Speech-to-text to parse player number, duration, infraction
  - Multiple simultaneous penalties and team attribution may be tricky via audio alone - may need manual confirmation
- Track penalty kill / power play time
- Common penalties: tripping, hooking, slashing, interference, high-sticking, roughing, cross-checking, boarding, holding

### 1.11 Face-off Tracking (Semi-Automated)
- **Automated:** Detect face-off (players positioned at face-off dot/circle, official drops puck)
- **Automated:** Detect which team wins possession after face-off
- Face-off win % by player, by zone

### 1.12 Period and Stoppage Tracking
- **Scoreboard OCR:** The scoreboard is typically visible in frame from the stands - use OCR to read time, period, and score in real-time
  - Precedent: NCAA D3 Lacrosse broadcasts on Hudl TV already do this for overlay display
  - Can re-display as overlay on the video feed
- Detect period breaks (players leave ice, zamboni potentially visible)
- Manual period start/stop as fallback

### 1.13 Scorekeeping Mode
- Dedicated mode for official scorekeepers who currently juggle:
  1. Operating the scoreboard hardware
  2. Recording score/penalty/player/time on the paper scoresheet (official record)
  3. Updating the same info on Kreezee iPad app (many leagues use for real-time reporting)
- Ice Sight could consolidate these workflows:
  - Single input point that pushes to paper-equivalent digital record + Kreezee
  - Kreezee API integration (or screen automation as fallback)
- In scorekeeping mode, official's determination is authoritative - app must allow manual override of all auto-detected events
- All manual entries use 3-5 second frame buffer to assist with player identification

### 1.14 Game Summary and Reports
- Box score: goals, assists (primary + secondary), shots, penalties, TOI per player
- Team summary: total shots, goals, PP/PK, face-off %
- +/- per player
- Shareable report (PDF, image, or link)
- Export to CSV

---

## Tier 2: Enhanced Analytics

### 2.1 Puck Tracking
- Track puck position across frames
- Required for: shot speed, precise possession tracking, passing analysis
- Technically challenging: puck is 1 inch tall, 3 inches diameter, black on white ice
- May require 4K @ 60fps minimum
- Potential approach: predict puck location from player stick positions and actions when puck is not directly visible

### 2.2 Shot Speed Estimation
- Calculate puck velocity from frame-to-frame displacement
- Requires puck tracking (2.1) and calibrated distance mapping (rink homography)
- Display in mph
- Accuracy will be approximate but directionally useful

### 2.3 Possession Tracking
- Which team controls the puck, and for how long
- Zone-based possession: offensive, defensive, neutral
- Per-player possession time
- Requires puck tracking or can be approximated from team positioning

### 2.4 Passing Analysis
- Detect pass events (puck moves between teammates)
- Pass completion percentage
- Pass distance and speed
- Breakout pass patterns

### 2.5 Player Heat Maps
- Positional density over time per player
- Zone usage patterns
- Comparison between players, games, or seasons

### 2.6 Offsides Detection
- Track player positions relative to blue line
- Track puck position relative to blue line
- Flag potential offsides (puck carrier crosses blue line after attacking players)
- **Automated cue:** Official arm signal for offsides (wash-out motion)

### 2.7 Icing Detection
- Puck crosses center red line AND opposing goal line
- **Automated cue:** Official arm signal for icing
- Distinguish intentional dump-in from icing

### 2.8 Advanced Player Metrics
- Corsi (shot attempts for vs against while on ice)
- Fenwick (unblocked shot attempts)
- Expected goals (xG) based on shot location and type
- Zone entries and exits with possession
- Defensive plays (blocked shots, takeaways, hits if detectable)

### 2.9 Video Clips and Highlights
- Auto-clip goal sequences (10 seconds before, 5 seconds after)
- Auto-clip penalty events
- User-triggered clip saves
- Tag clips with metadata (players involved, event type)
- Share clips via link or export

### 2.10 Multi-Camera Support
- Support fixed camera angles (GoPro mounted in rink)
- Stitch multiple camera views for better coverage
- Improve tracking accuracy with multiple angles

---

## Tier 3: Platform Features

### 3.1 Season and Multi-Game Tracking
- Aggregate stats across games for a season
- Player development trends over time
- Team performance trends
- Season-over-season comparisons

### 3.2 Team Management
- Roster management with player profiles
- Line combinations
- Practice notes (out of scope for video analysis, but useful in app)
- Player photos for identification assistance

### 3.3 League Integration
- League standings calculated from game results
- Cross-team stat comparisons
- League-wide leaderboards (opt-in)

### 3.4 Recruiting / Showcase
- Player highlight reels (auto-generated from tagged clips)
- Stat profiles shareable with coaches/scouts
- Integration with recruiting platforms (NCSA, etc.)

---

## Feature Dependency Graph

```
Rink Detection
  └─> Player Tracking
       ├─> Jersey Number Recognition
       │    └─> Player Identity Assignment
       │         ├─> Time on Ice
       │         ├─> +/- Tracking
       │         └─> Per-Player Stats
       ├─> Line Change Detection
       │    └─> Time on Ice
       └─> Positional Data
            ├─> Heat Maps
            ├─> Zone-Based Stats
            └─> Offsides Detection

Referee Detection
  ├─> Goal Signal Detection
  ├─> Penalty Signal Detection
  ├─> Offsides Signal Detection
  └─> Icing Signal Detection

Puck Tracking (hardest)
  ├─> Shot Speed
  ├─> Possession Tracking
  ├─> Passing Analysis
  └─> Precise Goal Detection

Camera Capture
  └─> Rink Detection
       └─> Homography (perspective mapping)
            └─> Real-world distance calculations
                 └─> Speed measurements
```
