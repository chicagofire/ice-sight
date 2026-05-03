# Ice Sight - Technical Feasibility Study

## Hardware Target
- iPhone 14 and later (A15+ chip)
- Recommended: iPhone 15/16 (A16/A18 with improved Neural Engine)
- A18 chip: ~35 TOPS Neural Engine (major jump from A16's 17 TOPS)

## Core ML Performance Budget

| Task | Model | Size | Latency | FPS | ANE Compatible |
|------|-------|------|---------|-----|----------------|
| Player detection | YOLOv8n / YOLO11n | ~6.5 MB (FP16) | 8-20ms | 30-60 | Yes |
| Player detection | YOLOv8s | ~22 MB (FP16) | 15-30ms | 20-40 | Yes |
| Inter-frame tracking | Vision VNTrackObjectRequest | Built-in | <5ms | 60+ | Yes (HW accel) |
| Body pose | Vision VNDetectHumanBodyPoseRequest | Built-in | 15-30ms | 15-30 | Yes |
| Body pose | MoveNet Lightning | ~5 MB | 10-20ms | 30+ | Yes |
| Jersey number classification | Custom MobileNet/ResNet-18 | ~5-10 MB | 5-10ms | 60+ | Yes |
| Rink line detection | Classical CV or lightweight model | ~2-5 MB | 5-15ms | 30+ | Yes |
| OCR (jersey numbers) | Vision VNRecognizeTextRequest | Built-in | 10-30ms | Varies | Yes |

**Total model budget: ~20-40 MB** - very manageable for app distribution and memory.

## Feature-by-Feature Feasibility

### Rink Detection - HIGHLY FEASIBLE
- Standard NHL/USA Hockey rink dimensions (200x85 ft)
- Consistent markings: red/blue lines, face-off circles, crease
- Lines and circles provide natural fiducial points for homography
- Well-studied problem - sports field registration has extensive literature
- Classical CV (Hough transforms, color filtering) may be sufficient; ML model for robustness
- Homography mapping from camera perspective to top-down coordinates is straightforward once markings are identified
- **Challenge:** Partial rink views when camera doesn't capture full ice
- **Challenge:** Glare on ice surface, varying lighting conditions
- **Approach:** Detect 4+ known points (line intersections, circle centers), compute homography

### Player Detection and Tracking - HIGHLY FEASIBLE
- Players are large, high-contrast targets against white ice
- YOLOv8n at 30+ FPS is well within budget
- **Recommended pipeline:**
  1. Run YOLO detection every 2-3 frames (~10-15 detections/sec)
  2. Use Vision VNTrackObjectRequest for inter-frame tracking (every frame, very cheap)
  3. This effectively gives 30 FPS tracking with ~10 FPS detection cost
- Team classification by jersey color: straightforward color histogram on detected bounding boxes
- Goalie detection: distinguishable by equipment profile and position near net
- Referee/official detection: striped jersey pattern is highly distinctive
- **Existing work:** ByteTrack, BoT-SORT, DeepSORT all have iOS implementations or portable logic
- **Challenge:** Maintaining identity through collisions, occlusion, and line changes
- **Challenge:** Players bunching up (scrums, face-offs)

### Jersey Number Recognition - PARTIALLY FEASIBLE
- **Works well when:** Close range, player facing away from camera (back of jersey), relatively still, good contrast numbers
- **Struggles when:** Motion blur (very common in hockey), distant players, bad colorways (dark numbers on dark jersey), player facing camera (no number visible)
- **Better approach than general OCR:** Train a custom classifier (0-99) on cropped torso regions rather than using Apple's general-purpose OCR
- **Strategy:** Read numbers opportunistically when conditions are good (player stops, faces away, is close). Once a number is confidently read, maintain identity via body tracking.
- **Expected accuracy:** 60-80% correct reads when number is visible and facing camera. Lower in game-speed conditions.
- This is acceptable per Assumption #2 (better than a parent with a clipboard).

### Time on Ice - HIGHLY FEASIBLE (given player tracking)
- Once players are detected and tracked, TOI is straightforward
- Detect when players enter/exit the ice surface (cross the boards boundary)
- Track shifts by monitoring player presence in the rink area
- Per-player TOI, shift length, per-period breakdowns all derive from tracking data
- **Dependency:** Requires player identity (jersey number or manual assignment)

### Shot Detection - MODERATELY FEASIBLE
- **Stick wind-up + follow-through:** Detectable via pose estimation (body/arm motion pattern)
- **Goalie save reaction:** Butterfly, glove save, blocker save are distinctive poses
- From typical viewing angle (stands opposite benches), determining if a shot is actually on goal vs wide/high is difficult
- Per Assumption #2, even imperfect detection is valuable
- **Manual fallback with frame buffer:** User taps "Shot" button, app uses 3-5 second buffer to ID player involved. This is very feasible.
- **Approach:** Start with manual + buffer, layer in automated detection as training data accumulates

### Goal Detection - MODERATELY FEASIBLE
- **Referee signal (pointing at goal):** Detectable via pose estimation. Referee is identifiable (striped jersey). Arm extended pointing at goal is a distinct gesture.
- **Player celebration clustering:** Players converging, sticks raised - detectable as group motion pattern
- **Puck crossing goal line:** Nearly impossible from typical viewing angle at distance
- **Puck entering net:** Sometimes visible, but distinguishing inside vs outside of net is very hard
- **Practical approach:** Rely primarily on referee signal detection + manual fallback with frame buffer
- Deflections, tip-ins: very hard to auto-detect. Worth attempting later but not MVP.

### Penalty Detection - MODERATELY FEASIBLE
- **Official arm raised:** Detectable, but ambiguous (could be penalty, offsides, or icing)
- **Player entering penalty box:** Detectable if penalty box area is mapped (known location relative to rink)
- **Context helps:** If arm raised near a player interaction in play → likely penalty. If arm raised near blue line → likely offsides.
- **Audio capture of announcement:** iOS speech-to-text is good for clear speech. Rink acoustics may be challenging (echo, crowd noise). Worth prototyping.
- **Practical approach:** Semi-automated with manual confirmation

### Face-off Detection - FEASIBLE
- Distinct spatial pattern: two players facing each other at a dot, official between them
- Detectable from player positioning relative to known face-off locations
- Face-off win detection: which team gains possession (body motion direction after drop)
- Moderate confidence expected

### Scoreboard OCR - HIGHLY FEASIBLE
- Scoreboard is typically a fixed, high-contrast display in the frame
- LED/electronic displays have consistent fonts
- Detect scoreboard region once, then run OCR on cropped region periodically
- Time, period, and score are structured data - easy to validate
- Precedent: Hudl TV already does this for D3 lacrosse broadcasts
- **Challenge:** Locating the scoreboard initially (varies by rink). May need user to tap/identify it once.

### Puck Tracking - NOT FEASIBLE (from phone, at distance)
- Puck: 1" tall, 3" diameter, black. At typical viewing distance, often <10 pixels.
- Moves at 60-100+ mph in shots
- Frequently occluded by players, boards, sticks
- NHL uses 14+ fixed cameras per arena for puck tracking - and still struggles
- **Verdict:** Skip for phone-based product. Revisit only for fixed-camera / multi-camera setup.
- **Workaround:** Approximate puck possession from player positions and motion patterns

---

## Thermal and Battery Constraints

### Thermal
- **Primary concern** for sustained real-time ML inference during a full game
- ANE is thermally efficient - much better than GPU for sustained workloads
- YOLOv8n on ANE: device stays manageable for 15-30 minutes typically
- **Hockey advantage:** Arenas are cold (55-65°F ambient). This significantly helps thermal management.
- **Mitigation strategies:**
  - Ensure all models run on ANE (not GPU fallback)
  - Run detection every 2-3 frames, track on intermediate frames
  - Monitor `ProcessInfo.thermalState` and reduce workload if throttling
  - Adaptive quality: lower input resolution under thermal pressure
- **Realistic expectation:** Sustained operation through a full game (3 periods) is achievable on iPhone 15/16, especially in a cold rink

### Battery
- Continuous camera + ML inference is power-hungry
- Expect ~15-25% battery drain per 20-minute period
- Full game (60+ minutes of action plus intermissions): 50-80% battery
- **Recommendation:** Suggest users plug in or use a battery pack. Most stands have outlets nearby or users can use portable chargers.

### Memory
- iPhone 16: 8 GB RAM. iOS allows apps 2-4 GB before jetsam kills them.
- Models: ~20-40 MB
- Camera buffers: ~100-200 MB
- Tracking state, UI: ~100-200 MB
- 3-5 second frame buffer for event review: ~200-500 MB (depending on resolution)
- **Total:** ~500 MB - 1 GB. Well within limits.

---

## Recommended Technical Architecture

### On-Device Pipeline (Real-Time)
```
Camera (AVCaptureSession, 1080p @ 30fps)
  │
  ├─> Frame Buffer (rolling 5-second window for event review)
  │
  ├─> Rink Detection (run once at start, update periodically)
  │    └─> Homography matrix (perspective → top-down mapping)
  │
  ├─> Player Detection (YOLOv8n/YOLO11n, every 2-3 frames)
  │    ├─> Team classification (jersey color histogram)
  │    ├─> Official detection (stripe pattern)
  │    └─> Goalie detection (equipment profile + position)
  │
  ├─> Object Tracking (Vision VNTrackObjectRequest, every frame)
  │    └─> Maintain player identities across frames
  │
  ├─> Jersey Number Recognition (opportunistic, when conditions good)
  │    └─> Crop torso region → custom classifier (0-99)
  │
  ├─> Pose Estimation (on officials, on shooting players)
  │    └─> Gesture recognition for signals
  │
  ├─> Scoreboard OCR (periodic, every few seconds)
  │    └─> Time, period, score extraction
  │
  └─> Event Detection
       ├─> Line changes (players crossing board boundary)
       ├─> Face-offs (player positioning pattern)
       ├─> Shot attempts (shooting motion detection)
       ├─> Goals (referee signal + celebration pattern)
       └─> Penalties (official signal + penalty box entry)
```

### Cloud Backend
- User accounts, team/roster management
- Game data storage (stats, events, metadata)
- Video clip storage (goals, penalties, highlights)
- Season aggregation and analytics
- NOT used for real-time inference (all ML runs on device)

### Model Training Pipeline
- Collect anonymized training data from beta users (with consent)
- Label data for: players, officials, jersey numbers, rink markings, events
- Retrain/fine-tune models periodically
- Push updated models via app updates or on-demand download

---

## Key Technical Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Puck tracking infeasible from phone | High | Don't attempt. Use proxy signals (player motion, stick action). |
| Jersey number OCR unreliable at speed | Medium | Opportunistic reading + manual correction. Identity persistence via tracking. |
| Thermal throttling during full game | Medium | ANE-only inference, adaptive quality, cold rink helps. |
| Camera shake from handheld use | Medium | Software stabilization, recommend tripod/mount. |
| Varying rink lighting conditions | Low-Medium | Train models on diverse lighting. Exposure compensation. |
| Shot on goal accuracy from viewing angle | Medium | Accept imperfect detection (still better than manual). Manual fallback. |
| Goal detection false positives/negatives | Medium | Rely on referee signals + manual confirmation. |
| Battery drain over full game | Low | Recommend charging. Most users will have access to power. |

---

## Development Phases

### Phase 1: Foundation (Weeks 1-4)
- Camera capture pipeline (AVFoundation)
- Rink detection and homography
- Basic player detection with YOLOv8n
- Manual event entry with frame buffer

### Phase 2: Tracking (Weeks 5-8)
- Multi-object tracking (detection + Vision tracking)
- Team classification by jersey color
- Official detection
- Line change detection → TOI

### Phase 3: Identity (Weeks 9-12)
- Jersey number recognition (custom classifier)
- Player identity persistence
- Per-player stat attribution

### Phase 4: Automation (Weeks 13-16)
- Referee gesture recognition
- Shot detection
- Goal detection
- Scoreboard OCR

### Phase 5: Polish (Weeks 17-20)
- Game summary and reports
- Scorekeeping mode
- Sharing and export
- Beta testing with local teams
