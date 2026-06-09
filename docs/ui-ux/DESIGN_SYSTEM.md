# Cricology UI/UX Design System

## DESIGN PHILOSOPHY
```
Modern · Premium · Data-Rich · Immersive · Mobile-First
```

## THEME

### Dark Premium Theme
```css
:root {
  /* Primary Colors */
  --color-primary: #00E5A0;           /* Vibrant emerald green */
  --color-primary-dark: #00B87E;
  --color-primary-light: #33EBB3;
  --color-primary-glow: rgba(0, 229, 160, 0.3);

  /* Accent Colors */
  --color-accent: #7C3AED;            /* Deep purple */
  --color-accent-light: #A78BFA;
  --color-accent-glow: rgba(124, 58, 237, 0.3);

  /* Surface Colors */
  --color-surface-900: #0A0A0F;       /* Deepest background */
  --color-surface-800: #12121A;       /* Main background */
  --color-surface-700: #1A1A26;       /* Card background */
  --color-surface-600: #242438;       /* Elevated surface */
  --color-surface-500: #2E2E48;       /* Border / subtle */

  /* Text Colors */
  --color-text-primary: #F8FAFC;
  --color-text-secondary: #94A3B8;
  --color-text-muted: #64748B;

  /* Status Colors */
  --color-success: #22C55E;
  --color-warning: #F59E0B;
  --color-danger: #EF4444;
  --color-info: #3B82F6;

  /* Match Status */
  --color-live: #EF4444;
  --color-upcoming: #3B82F6;
  --color-completed: #22C55E;

  /* Specialty */
  --color-gold: #F6AD55;             /* Rankings, achievements */
  --color-silver: #A0AEC0;
  --color-bronze: #CD7F32;

  /* Glassmorphism */
  --glass-bg: rgba(255, 255, 255, 0.03);
  --glass-border: rgba(255, 255, 255, 0.06);
  --glass-shadow: 0 8px 32px rgba(0, 0, 0, 0.37);
  --glass-blur: blur(16px);

  /* Gradients */
  --gradient-primary: linear-gradient(135deg, #00E5A0 0%, #7C3AED 100%);
  --gradient-dark: linear-gradient(180deg, #0A0A0F 0%, #12121A 100%);
  --gradient-card: linear-gradient(135deg, rgba(0, 229, 160, 0.05) 0%, rgba(124, 58, 237, 0.05) 100%);

  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;
  --spacing-2xl: 48px;
  --spacing-3xl: 64px;

  /* Border Radius */
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-full: 9999px;

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --font-display: 'Cabinet Grotesk', 'Inter', sans-serif;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.5);
  --shadow-glow-primary: 0 0 20px rgba(0, 229, 160, 0.15);
  --shadow-glow-accent: 0 0 20px rgba(124, 58, 237, 0.15);

  /* Transitions */
  --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-normal: 300ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-slow: 500ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## COMPONENT SPECIFICATIONS

### 1. Glass Card
```
┌─────────────────────────────────────────┐
│  background: rgba(255,255,255,0.03)      │
│  border: 1px solid rgba(255,255,255,0.06)│
│  backdrop-filter: blur(16px)             │
│  border-radius: 16px                     │
│  padding: 24px                           │
│  hover: border-color + glow effect        │
└─────────────────────────────────────────┘
```

### 2. Score Card (Live)
```
┌──────────────────────────────────────────────┐
│  ● LIVE   4.2 ov     T20  CSK vs MI          │
│  ┌──────────────┐                             │
│  │ CSK  142/3   │                             │
│  │ MI   Need 143 │  CRR: 8.24  RR: 9.45      │
│  │ Last 2 ov: 16 runs       │                 │
│  │ Partnership: 34(28)      │                 │
│  │ Recent: . 4 1 6 W 2 .   │                 │
│  └──────────────┘                             │
│  Win Probability: CSK 62% │ MI 38%            │
└──────────────────────────────────────────────┘
```

### 3. Hero Section
```
┌──────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────┐       │
│  │  ████████████████████████████████████████████████ │       │
│  │                                                    │       │
│  │    AI-Powered Cricket Intelligence                  │       │
│  │    Real-time analytics. Smart predictions.           │       │
│  │    Your ultimate cricket companion.                  │       │
│  │                                                    │       │
│  │    [Get Started Free] [Watch Live Matches]          │       │
│  │                                                    │       │
│  │    ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐            │       │
│  │    │ 1M+  │ │ 50K+ │ │ 95%  │ │ 100+ │            │       │
│  │    │Users │ │Matches│ │Accur.│ │Leagues│           │       │
│  │    └──────┘ └──────┘ └──────┘ └──────┘            │       │
│  └──────────────────────────────────────────────────┘       │
│                                                              │
│  Floating animated cricket ball + particle effects           │
│  Gradient mesh background with subtle grid overlays          │
└──────────────────────────────────────────────────────────────┘
```

### 4. Live Match Center Layout
```
┌─────────────────────────────────────────────────────────────────────┐
│  ● Live  CSK vs MI  |  T20  |  Chennai  |  Match 34                 │
│  ┌──────────────────────┐  ┌─────────────────────────────────────────┐│
│  │   SCOREBOARD          │  │   BALL-BY-BALL COMMENTARY               ││
│  │   ┌────────────────┐  │  │                                        ││
│  │   │ CSK 142/3 (16) │  │  │  16.1: Bumrah to Dhoni,  FOUR         ││
│  │   │ MI  118/5 (14) │  │  │  Full delivery, driven through covers   ││
│  │   │ CRR: 8.24      │  │  │                                        ││
│  │   │ RR: 9.45       │  │  │  16.2: Bumrah to Dhoni,  1 run         ││
│  │   │ Target: 143    │  │  │  Pushed to mid-on for single            ││
│  │   │ Partnership:   │  │  │                                        ││
│  │   │ Dhoni 34(22)   │  │  │  16.3: Bumrah to Jadeja,  WICKET      ││
│  │   │ Jadeja 12(8)   │  │  │  Edged to slip! Huge wicket!            ││
│  │   └────────────────┘  │  │                                        ││
│  │  ┌────────────────┐   │  │  16.4: Bumrah to Bravo,  0             ││
│  │  │ RECENT: .4 1 6W2│  │  │  Defended back to bowler               ││
│  │  └────────────────┘   │  │                                        ││
│  └──────────────────────┘  └─────────────────────────────────────────┘│
│  ┌──────────────────────────────────────────────────────────────────┐│
│  │  WIN PROBABILITY & MOMENTUM GRAPH                                ││
│  │  ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲     ││
│  │  ╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱╲╱▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔▔╲││
│  │  CSK ──   MI ──   [1] [2] [3] [4] [5] [6] [7] [8] [9] [10]   ││
│  └──────────────────────────────────────────────────────────────────┘│
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐    ││
│  │ PARTNERSHIP      │ │ FALL OF WICKETS  │ │ OVER ANALYSIS    │    ││
│  │ dhoni+jadeja     │ │ 1-12, 2-45, 3-89│ │ 16th: 8 runs, 1W │    ││
│  │ 46 runs, 29 balls│ │                 │ │ 15th: 12 runs    │    ││
│  └──────────────────┘ └──────────────────┘ └──────────────────┘    ││
└─────────────────────────────────────────────────────────────────────┘│
```

### 5. Player Analytics Page
```
┌───────────────────────────────────────────────────────────────────┐
│  ⬅ Back to Players   Virat Kohli  |  IND  |  Batsman              │
│  ┌──────────────────┐  ┌─────────────────────────────────────────┐│
│  │   PLAYER CARD    │  │   QUICK STATS                           ││
│  │   [Photo]        │  │   Matches: 480 | Runs: 24,000           ││
│  │   Name: V.Kohli  │  │   Avg: 53.2 | SR: 93.5 | 100s: 70      ││
│  │   Role: Batsman  │  │   Wickets: 4 | Catches: 140             ││
│  │   Team: RCB/IND  │  │   Ranking: #1 ODI, #6 T20, #4 Test     ││
│  │   Rating: 92.4   │  │   Current Form: 45, 102, 23, 67*       ││
│  │   [Compare] [Share]│  │   Form: 🔥 🔥 🔥 🔥 🔥               ││
│  └──────────────────┘  └─────────────────────────────────────────┘│
│                                                                    │
│  ┌───────────┬───────────┬───────────┬───────────┬───────────┐    │
│  │ Batting   │ Bowling   │ Fielding  │ Trends    │ Advanced │    │
│  └───────────┴───────────┴───────────┴───────────┴───────────┘    │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  WAGON WHEEL              │  SHOT HEATMAP                    │  │
│  │  ┌────────────────┐       │  ┌────────────────┐              │  │
│  │  │                │       │  │  ██  ██  ██    │              │  │
│  │  │    Cricket     │       │  │ ████ ████ ████  │              │  │
│  │  │    Ground      │       │  │ ████ ████ ████  │              │  │
│  │  │    Diagram     │       │  │  ██  ██  ██    │              │  │
│  │  │                │       │  └────────────────┘              │  │
│  │  └────────────────┘       │  4s ■  6s ■  1s ■  Dots ■      │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  PERFORMANCE TRENDS (Last 2 Years)                           │  │
│  │  ╱╲    ╱╲    ╱╲    ╱╲    ╱╲    ╱╲    ╱╲    ╱╲    ╱╲      │  │
│  │ ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲     │  │
│  │ J F M A M J J A S O N D J F M A M J J A S O N D             │  │
│  │ Runs ──  Average ──  SR ──                                  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐              │
│  │ BATTING      │ │ BOWLING      │ │ FIELDING     │              │
│  │ ZONES        │ │ PITCH MAP    │ │ HEATMAP      │              │
│  └──────────────┘ └──────────────┘ └──────────────┘              │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ADVANCED METRICS (Pro)                                      │  │
│  │  xRuns: 12,450  |  Bat Impact: 78.5  |  Pressure: 82.3     │  │
│  │  Chase Score: 88.1  |  PP Efficiency: 142  |  Death: 136   │  │
│  └──────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

### 6. Navigation

```
DESKTOP NAVIGATION
┌──────────────────────────────────────────────────────────────────────┐
│  [Logo]  Live  Matches  Players  Teams  Predictions  Fantasy         │
│          [AI Assistant]  [Scouting]  [Records]  [News]              │
│                                                    [Search] [User]  │
└──────────────────────────────────────────────────────────────────────┘

MOBILE NAVIGATION (Bottom Tab Bar)
┌──────────┬──────────┬──────────┬──────────┬──────────┐
│  🏠      │  🏏      │  📊      │  🤖      │  👤      │
│  Home    │ Live     │ Stats   │  AI      │ Profile  │
└──────────┴──────────┴──────────┴──────────┴──────────┘

SIDEBAR (Dashboard)
┌─────────────────┐
│ [User Profile]   │
├─────────────────┤
│ Dashboard        │
│ Live Matches     │
│ Match Center     │
│ Players          │
│ Teams            │
│ Predictions      │
│ Fantasy          │
│ ├ Team Generator │
│ ├ Captain Picks  │
│ └ Tips           │
│ Scouting         │
│ ├ Talent Pool    │
│ ├ TNCA Tracker   │
│ └ Reports        │
│ AI Assistant     │
│ Captain Assist   │
│ Records          │
│ College Cricket  │
│ My Portfolio     │
├─────────────────┤
│ Settings         │
│ Subscription     │
│ Help             │
└─────────────────┘
```

### 7. Data Tables

```
┌────────────────────────────────────────────────────────────────────┐
│  PLAYER RANKINGS — T20                                      ⚙️    │
│  ┌────────────────────────────────────────────────────────────────┐│
│  │ Rank │ Player         │ Team │ Runs  │ Avg  │ SR   │ 4s │ 6s ││
│  ├──────┼────────────────┼──────┼───────┼──────┼──────┼────┼────┤│
│  │ 🥇 1 │ Virat Kohli    │ RCB  │ 7,264 │ 51.5 │ 131  │ 643│ 234││
│  │ 🥈 2 │ KL Rahul       │ PBKS │ 5,432 │ 48.3 │ 142  │ 487│ 198││
│  │ 🥉 3 │ Jos Buttler    │ RR   │ 5,211 │ 47.8 │ 147  │ 512│ 212││
│  │  4   │ Rohit Sharma   │ MI   │ 5,987 │ 46.2 │ 128  │ 534│ 267││
│  │  5   │ Suryakumar Y.  │ MI   │ 4,876 │ 45.9 │ 156  │ 423│ 289││
│  └────────────────────────────────────────────────────────────────┘│
│  Rows per page: 20  ◀ 1 2 3 ... 50 ▶                               │
└────────────────────────────────────────────────────────────────────┘
```

---

## ANIMATIONS & MICRO-INTERACTIONS

### Page Transitions
- Route changes: fade + slide (300ms)
- Content load: staggered fade-in-up (children sequence)
- Error states: shake animation

### Hover States
- Cards: subtle lift + glow + border highlight
- Buttons: scale(1.02) + gradient shift
- Links: underline slide-in
- Stats: counter animation on reveal

### Data Visualization
- Charts: draw animation (500ms-2s duration)
- Score updates: number flip animation
- Rankings: smooth reorder transitions
- Progress bars: progress fill with bounce ease-out

### Loading States
- Skeleton: shimmer animation (gradient slide)
- Spinner: rotating cricket ball
- Page load: progressive content reveal

---

## WIREFRAMES (Textual Blueprints)

### Homepage Wireframe
```
┌──────────────────────────────────────────────────────────────────┐
│  ╔══════════════════════════════════════════════════════════════╗ │
│  ║  HERO SECTION                                                ║ │
│  ║  ┌─────────────┐  ┌─────────────────────────────────┐       ║ │
│  ║  │ Animated     │  │ Headline: AI-Powered Cricket    │       ║ │
│  ║  │ Cricket      │  │ Intelligence                    │       ║ │
│  ║  │ Visual       │  │ Subtitle: Real-time analytics.. │       ║ │
│  ║  │ (3D/WebGL)   │  │ [CTA Buttons]                   │       ║ │
│  ║  │              │  │ Stats Row: 1M+ Users etc        │       ║ │
│  ║  └─────────────┘  └─────────────────────────────────┘       ║ │
│  ╚══════════════════════════════════════════════════════════════╝ │
│                                                                    │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐              │
│  │ LIVE MATCH 1 │ │ LIVE MATCH 2 │ │ LIVE MATCH 3 │              │
│  │ Score card    │ │ Score card    │ │ Status card  │              │
│  └──────────────┘ └──────────────┘ └──────────────┘              │
│                                                                    │
│  ┌──────────────────┐ ┌──────────────────┐                       │
│  │ MATCH            │ │ MATCH            │                       │
│  │ PREDICTIONS      │ │ PREDICTIONS      │                       │
│  │ CSK vs MI        │ │ IND vs AUS       │                       │
│  │ Win%: CSK 68%    │ │ Win%: IND 72%    │                       │
│  │ Reasoning: ...   │ │ Reasoning: ...   │                       │
│  └──────────────────┘ └──────────────────┘                       │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ FEATURED PLAYERS (Horizontal Scroll)                         │ │
│  │ [Kohli] [Smith] [Bumrah] [Rashid] [Buttler] [Warner]        │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ TOP PERFORMERS TABLE                                         │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐  │
│  │ FANTASY TIPS     │ │ TRENDING TEAMS   │ │ LATEST NEWS      │  │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘  │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ POPULAR ANALYTICS SECTION                                    │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ CTA SECTION + FOOTER                                         │ │
│  └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

### Fantasy Team Generator Wireframe
```
┌──────────────────────────────────────────────────────────────────┐
│  ╔══════════════════════════════════════════════════════════════╗ │
│  ║  FANTASY TEAM GENERATOR                  [Pro Feature] 🚀  ║ │
│  ╚══════════════════════════════════════════════════════════════╝ │
│                                                                    │
│  Match: CSK vs MI | T20 | Apr 12, 2026                           │
│                                                                    │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐        │
│  │ Budget   │ Players  │ AI       │ Captain  │ Preview  │        │
│  │ ₹100 Cr  │ 11/11    │ Optimize │ ✓        │ [View]   │        │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘        │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  ┌────────────────────────────────────────────────────────┐  │ │
│  │  │  PITCHED XI                                           │  │ │
│  │  │                                                        │  │ │
│  │  │  ✦ Ruturaj Gaikwad    ₹9.5 Cr  ★★★★☆  Pred: 45-55   │  │ │
│  │  │  ✦ Devon Conway       ₹9 Cr   ★★★★☆  Pred: 40-50    │  │ │
│  │  │  ✦ Virat Kohli (C)    ₹11 Cr  ★★★★★  Pred: 65-80    │  │ │
│  │  │  ✦ Rohit Sharma       ₹10.5   ★★★★☆  Pred: 35-45    │  │ │
│  │  │  ✦ Suryakumar Yadav   ₹10 Cr  ★★★★★  Pred: 55-70    │  │ │
│  │  │  ✦ Hardik Pandya (VC) ₹9.5 Cr ★★★★☆  Pred: 50-65    │  │ │
│  │  │  ✦ Ravindra Jadeja    ₹8.5 Cr ★★★★☆  Pred: 40-55    │  │ │
│  │  │  ✦ Jasprit Bumrah     ₹10 Cr  ★★★★★  Pred: 45-60    │  │ │
│  │  │  ✦ Rashid Khan        ₹9 Cr   ★★★★★  Pred: 50-65    │  │ │
│  │  │  ✦ Deepak Chahar      ₹7.5 Cr ★★★☆☆  Pred: 30-40    │  │ │
│  │  │  ✦ Yuzvendra Chahal   ₹8 Cr   ★★★★☆  Pred: 35-45    │  │ │
│  │  └────────────────────────────────────────────────────────┘  │ │
│  │  [Regenerate] [Optimize Budget] [Manual Edit] [Save Team]    │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────┐ ┌──────────────────────────────────────┐│
│  │ DIFFERENTIAL PICKS   │ │ RISK ANALYSIS                        ││
│  │ (Low Ownership)      │ │                                       ││
│  │                      │ │ Team Risk: LOW (8/10)                 ││
│  │ Rahane: 3% owned     │ │ Balanced across all categories        ││
│  │ Moeen: 5% owned      │ │ 3 batsmen, 2 bowlers, 2 AR, 1 WK    ││
│  │ Expected pts: 50+    │ │ CSK players: 5, MI players: 6        ││
│  └──────────────────────┘ └──────────────────────────────────────┘│
│                                                                    │
│  Predicted Fantasy Points: 825-875  |  Confidence: 85%           │
└──────────────────────────────────────────────────────────────────┘
```

### AI Chatbot Wireframe
```
┌──────────────────────────────────────────────────────────────────┐
│  ╔══════════════════════════════════════════════════════════════╗ │
│  ║  CRICOLOGY AI ASSISTANT                     [Pro] ✦         ║ │
│  ╚══════════════════════════════════════════════════════════════╝ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                                                               │ │
│  │  AI: Welcome to Cricology AI! I can help you with:           │ │
│  │  · Player comparisons                                         │ │
│  │  · Match predictions                                          │ │
│  │  · Fantasy recommendations                                    │ │
│  │  · Historical statistics                                      │ │
│  │  · Team analysis                                              │ │
│  │                                                               │ │
│  │  Suggested: [Compare Kohli & Smith] [IPL 2026 Predictions]   │ │
│  │                                                               │ │
│  │  ─────────────────────────────────────────────               │ │
│  │                                                               │ │
│  │  You: Compare Virat Kohli and Steve Smith in Test cricket    │ │
│  │                                                               │ │
│  │  AI: Here's a detailed comparison:                           │ │
│  │                                                               │ │
│  │  ┌──────────────────────────────────────────────────────┐    │ │
│  │  │ Metric          │ Kohli      │ Smith                 │    │ │
│  │  │─────────────────┼────────────┼───────────────────────│    │ │
│  │  │ Matches         │ 108        │ 102                   │    │ │
│  │  │ Runs            │ 8,548      │ 9,362                 │    │ │
│  │  │ Average         │ 49.12      │ 56.87                 │    │ │
│  │  │ 100s            │ 28         │ 32                    │    │ │
│  │  │ Highest         │ 254*       │ 239                   │    │ │
│  │  │ Away Avg        │ 45.2       │ 54.1                  │    │ │
│  │  └──────────────────────────────────────────────────────┘    │ │
│  │                                                               │ │
│  │  Smith has a superior Test average (56.87 vs 49.12)          │ │
│  │  but Kohli has been more consistent across conditions...      │ │
│  │  Would you like me to analyze their ODI or T20 stats too?    │ │
│  │                                                               │ │
│  │  [Thumbs Up] [Thumbs Down] [Copy] [Share]                    │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  Ask cricket questions...                         [Send] 🔍 │ │
│  └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

### Mobile Responsive Breakpoints

```
xs: 0-480px   - Phone (single column, bottom nav)
sm: 481-768px  - Large phone/tablet (2 columns)
md: 769-1024px - Tablet (2-3 columns, sidebar hidden)
lg: 1025-1280px - Desktop (3-4 columns, full sidebar)
xl: 1281px+    - Large desktop (max content width 1400px)
```

### Accessibility

```
- All interactive elements focusable and keyboard-navigable
- ARIA labels on all charts and visualizations
- Color contrast ratio: WCAG AA minimum (4.5:1)
- Reduced motion media query support
- Screen reader friendly data tables
- Alt text on all images
- Semantic HTML structure
- Skip to content link
