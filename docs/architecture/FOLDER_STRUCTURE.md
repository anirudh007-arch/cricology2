# Cricology Folder Structure

## FRONTEND (Next.js 14 + TypeScript + Tailwind CSS)

```
frontend/
├── public/
│   ├── images/
│   │   ├── logos/
│   │   ├── players/
│   │   ├── teams/
│   │   ├── sponsors/
│   │   └── backgrounds/
│   ├── icons/
│   ├── fonts/
│   └── manifest.json
├── src/
│   ├── app/                          # Next.js App Router Pages
│   │   ├── (marketing)/              # Public pages (no auth required)
│   │   │   ├── page.tsx              # Homepage / Landing
│   │   │   ├── features/
│   │   │   ├── pricing/
│   │   │   ├── about/
│   │   │   ├── contact/
│   │   │   └── blog/
│   │   ├── (dashboard)/              # Authenticated pages
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx          # Main user dashboard
│   │   │   ├── live/
│   │   │   │   ├── page.tsx          # Live matches list
│   │   │   │   └── [matchId]/
│   │   │   │       └── page.tsx      # Live match center
│   │   │   ├── matches/
│   │   │   │   ├── page.tsx          # All matches
│   │   │   │   ├── upcoming/
│   │   │   │   ├── recent/
│   │   │   │   └── [matchId]/
│   │   │   │       └── page.tsx      # Match detail page
│   │   │   ├── players/
│   │   │   │   ├── page.tsx          # Player directory
│   │   │   │   ├── rankings/
│   │   │   │   └── [playerId]/
│   │   │   │       └── page.tsx      # Player analytics profile
│   │   │   ├── teams/
│   │   │   │   ├── page.tsx          # Teams directory
│   │   │   │   └── [teamId]/
│   │   │   │       └── page.tsx      # Team analytics profile
│   │   │   ├── predictions/
│   │   │   │   └── page.tsx          # Match predictions
│   │   │   ├── fantasy/
│   │   │   │   ├── page.tsx          # Fantasy assistant
│   │   │   │   ├── team-generator/
│   │   │   │   └── tips/
│   │   │   ├── scouting/
│   │   │   │   ├── page.tsx          # Scouting platform
│   │   │   │   ├── talent-pool/
│   │   │   │   ├── reports/
│   │   │   │   └── tnca-tracker/
│   │   │   ├── records/
│   │   │   │   └── page.tsx          # Records & stats database
│   │   │   ├── ai-assistant/
│   │   │   │   └── page.tsx          # AI Cricket Chatbot
│   │   │   ├── captain-assistant/
│   │   │   │   └── page.tsx          # AI Captain Assistant
│   │   │   ├── news/
│   │   │   │   ├── page.tsx          # News feed
│   │   │   │   └── [articleId]/
│   │   │   ├── tournaments/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [tournamentId]/
│   │   │   ├── venues/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [venueId]/
│   │   │   ├── college/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── teams/
│   │   │   │   └── players/
│   │   │   ├── portfolio/
│   │   │   │   └── page.tsx          # My cricket portfolio
│   │   │   └── settings/
│   │   │       ├── profile/
│   │   │       ├── subscription/
│   │   │       └── preferences/
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── forgot-password/
│   │   │   └── callback/             # OAuth callbacks
│   │   ├── api/                      # Next.js API routes (BFF layer)
│   │   │   ├── auth/
│   │   │   ├── matches/
│   │   │   ├── players/
│   │   │   ├── teams/
│   │   │   ├── predictions/
│   │   │   ├── fantasy/
│   │   │   ├── scouting/
│   │   │   ├── ai/
│   │   │   └── webhooks/
│   │   ├── layout.tsx                # Root layout
│   │   ├── loading.tsx
│   │   ├── error.tsx
│   │   └── not-found.tsx
│   │
│   ├── components/
│   │   ├── ui/                       # Design system primitives
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Select.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Avatar.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Tabs.tsx
│   │   │   ├── Tooltip.tsx
│   │   │   ├── Skeleton.tsx
│   │   │   ├── Toast.tsx
│   │   │   ├── Table.tsx
│   │   │   ├── Spinner.tsx
│   │   │   └── GlassCard.tsx         # Glassmorphism card component
│   │   │
│   │   ├── layout/                   # Layout components
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── MobileNav.tsx
│   │   │   ├── Breadcrumb.tsx
│   │   │   └── DashboardLayout.tsx
│   │   │
│   │   ├── home/                     # Homepage sections
│   │   │   ├── HeroSection.tsx
│   │   │   ├── LiveScores.tsx
│   │   │   ├── TrendingMatches.tsx
│   │   │   ├── FeaturedPlayers.tsx
│   │   │   ├── MatchPredictions.tsx
│   │   │   ├── TopPerformers.tsx
│   │   │   ├── FantasyTips.tsx
│   │   │   ├── NewsFeed.tsx
│   │   │   ├── StatsCounter.tsx
│   │   │   ├── AnimatedStats.tsx
│   │   │   └── CTASection.tsx
│   │   │
│   │   ├── match/                    # Match center components
│   │   │   ├── ScoreCard.tsx
│   │   │   ├── LiveScoreDashboard.tsx
│   │   │   ├── BallByBallFeed.tsx
│   │   │   ├── Commentary.tsx
│   │   │   ├── PartnershipTracker.tsx
│   │   │   ├── FallOfWickets.tsx
│   │   │   ├── RunRateDisplay.tsx
│   │   │   ├── MatchStatusBadge.tsx
│   │   │   ├── ScoreSummary.tsx
│   │   │   └── MiniScorecard.tsx
│   │   │
│   │   ├── charts/                   # Analytics visualizations
│   │   │   ├── WormChart.tsx
│   │   │   ├── RunRateGraph.tsx
│   │   │   ├── ManhattanChart.tsx
│   │   │   ├── WinProbability.tsx
│   │   │   ├── ProjectedScore.tsx
│   │   │   ├── OverAnalysis.tsx
│   │   │   ├── SessionAnalysis.tsx
│   │   │   ├── WagonWheel.tsx
│   │   │   ├── ShotHeatmap.tsx
│   │   │   ├── BowlingHeatmap.tsx
│   │   │   ├── PitchMap.tsx
│   │   │   ├── BattingZones.tsx
│   │   │   ├── PerformanceTrend.tsx
│   │   │   ├── FormAnalysis.tsx
│   │   │   └── ComparisonChart.tsx
│   │   │
│   │   ├── player/                   # Player components
│   │   │   ├── PlayerCard.tsx
│   │   │   ├── PlayerStats.tsx
│   │   │   ├── BattingStats.tsx
│   │   │   ├── BowlingStats.tsx
│   │   │   ├── FieldingStats.tsx
│   │   │   ├── CareerTimeline.tsx
│   │   │   ├── MilestoneTracker.tsx
│   │   │   ├── PerformanceRadar.tsx
│   │   │   ├── AdvancedBatting.tsx
│   │   │   ├── AdvancedBowling.tsx
│   │   │   └── PlayerComparison.tsx
│   │   │
│   │   ├── team/                     # Team components
│   │   │   ├── TeamCard.tsx
│   │   │   ├── TeamStats.tsx
│   │   │   ├── SquadComposition.tsx
│   │   │   ├── PlayingXIPredictor.tsx
│   │   │   ├── TeamStrengthRadar.tsx
│   │   │   ├── VenuePerformance.tsx
│   │   │   └── HistoricalTrends.tsx
│   │   │
│   │   ├── prediction/              # Prediction components
│   │   │   ├── MatchPredictionCard.tsx
│   │   │   ├── WinProbabilityDisplay.tsx
│   │   │   ├── PredictionReasoning.tsx
│   │   │   ├── PlayerPrediction.tsx
│   │   │   ├── TossImpact.tsx
│   │   │   └── ConfidenceBadge.tsx
│   │   │
│   │   ├── fantasy/                 # Fantasy components
│   │   │   ├── TeamGenerator.tsx
│   │   │   ├── FantasyTeamCard.tsx
│   │   │   ├── PlayerSelector.tsx
│   │   │   ├── CaptainSuggestions.tsx
│   │   │   ├── DifferentialPicks.tsx
│   │   │   ├── RiskAnalysis.tsx
│   │   │   └── BudgetOptimizer.tsx
│   │   │
│   │   ├── scouting/                # Scouting components
│   │   │   ├── TalentCard.tsx
│   │   │   ├── ScoutingReport.tsx
│   │   │   ├── PotentialRating.tsx
│   │   │   ├── GrowthTracker.tsx
│   │   │   ├── TNCAFeed.tsx
│   │   │   └── ComparisonTool.tsx
│   │   │
│   │   ├── ai/                      # AI components
│   │   │   ├── ChatInterface.tsx
│   │   │   ├── ChatMessage.tsx
│   │   │   ├── AIMatchSummary.tsx
│   │   │   ├── TacticalAnalysis.tsx
│   │   │   ├── MatchPreview.tsx
│   │   │   ├── CommentarySummary.tsx
│   │   │   └── AISuggestions.tsx
│   │   │
│   │   ├── captain/                 # Captain assistant
│   │   │   ├── FieldPlacement.tsx
│   │   │   ├── BowlingChange.tsx
│   │   │   ├── TacticalBoard.tsx
│   │   │   └── PlanSelector.tsx
│   │   │
│   │   ├── portfolio/               # Player portfolio
│   │   │   ├── ProfileBuilder.tsx
│   │   │   ├── StatsHighlights.tsx
│   │   │   ├── AchievementGallery.tsx
│   │   │   └── MatchDiary.tsx
│   │   │
│   │   ├── records/                 # Records & database
│   │   │   ├── RecordTable.tsx
│   │   │   ├── FilterBar.tsx
│   │   │   ├── SeasonSelector.tsx
│   │   │   └── FormatToggle.tsx
│   │   │
│   │   ├── college/                 # College cricket
│   │   │   ├── CollegeCard.tsx
│   │   │   ├── CollegeLeaderboard.tsx
│   │   │   └── CollegeStats.tsx
│   │   │
│   │   └── shared/                  # Shared components
│   │       ├── SearchBar.tsx
│   │       ├── AdPlacement.tsx
│   │       ├── ProBadge.tsx
│   │       ├── LoadingState.tsx
│   │       ├── ErrorBoundary.tsx
│   │       ├── EmptyState.tsx
│   │       ├── SubscriptionGate.tsx
│   │       ├── ShareButton.tsx
│   │       └── AnalyticsWrapper.tsx
│   │
│   ├── hooks/                       # Custom React hooks
│   │   ├── useLiveScore.ts
│   │   ├── useWebSocket.ts
│   │   ├── usePlayerStats.ts
│   │   ├── useMatchData.ts
│   │   ├── usePredictions.ts
│   │   ├── useFantasy.ts
│   │   ├── useScouting.ts
│   │   ├── useAIChat.ts
│   │   ├── useAuth.ts
│   │   ├── useDebounce.ts
│   │   ├── useIntersectionObserver.ts
│   │   └── useMediaQuery.ts
│   │
│   ├── lib/                         # Utilities & services
│   │   ├── api/                     # API client
│   │   │   ├── client.ts            # Axios/fetch wrapper
│   │   │   ├── matches.ts
│   │   │   ├── players.ts
│   │   │   ├── teams.ts
│   │   │   ├── predictions.ts
│   │   │   ├── fantasy.ts
│   │   │   ├── scouting.ts
│   │   │   ├── ai.ts
│   │   │   └── auth.ts
│   │   ├── utils/
│   │   │   ├── format.ts
│   │   │   ├── cricket.ts           # Cricket calculations
│   │   │   ├── stats.ts             # Statistical functions
│   │   │   ├── charts.ts            # Chart helpers
│   │   │   └── analytics.ts         # Tracking helpers
│   │   ├── constants/
│   │   │   ├── cricket.ts           # Cricket constants
│   │   │   ├── routes.ts            # Route definitions
│   │   │   └── tiers.ts             # Subscription tiers
│   │   ├── store/                   # Zustand stores
│   │   │   ├── userStore.ts
│   │   │   ├── matchStore.ts
│   │   │   └── uiStore.ts
│   │   └── types/                   # Shared types
│   │       ├── match.ts
│   │       ├── player.ts
│   │       ├── team.ts
│   │       ├── prediction.ts
│   │       ├── fantasy.ts
│   │       ├── scouting.ts
│   │       ├── ai.ts
│   │       └── api.ts
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   ├── animations.css
│   │   ├── glassmorphism.css
│   │   └── theme.ts                  # Design tokens
│   │
│   └── middleware.ts                 # Next.js middleware (auth, redirects)
│
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── vitest.config.ts
└── playwright.config.ts
```

## BACKEND (Node.js + Express + TypeScript)

```
backend/
├── src/
│   ├── api/
│   │   ├── routes/
│   │   │   ├── auth.routes.ts
│   │   │   ├── match.routes.ts
│   │   │   ├── player.routes.ts
│   │   │   ├── team.routes.ts
│   │   │   ├── tournament.routes.ts
│   │   │   ├── venue.routes.ts
│   │   │   ├── prediction.routes.ts
│   │   │   ├── fantasy.routes.ts
│   │   │   ├── scouting.routes.ts
│   │   │   ├── analytics.routes.ts
│   │   │   ├── ai.routes.ts
│   │   │   ├── news.routes.ts
│   │   │   ├── records.routes.ts
│   │   │   ├── college.routes.ts
│   │   │   ├── portfolio.routes.ts
│   │   │   ├── captain.routes.ts
│   │   │   ├── subscription.routes.ts
│   │   │   ├── admin.routes.ts
│   │   │   └── webhook.routes.ts
│   │   ├── controllers/
│   │   ├── validators/
│   │   └── middleware/
│   │       ├── auth.middleware.ts
│   │       ├── subscription.middleware.ts
│   │       ├── rateLimiter.middleware.ts
│   │       ├── validation.middleware.ts
│   │       ├── cache.middleware.ts
│   │       ├── errorHandler.middleware.ts
│   │       └── audit.middleware.ts
│   │
│   ├── services/
│   │   ├── match.service.ts
│   │   ├── player.service.ts
│   │   ├── team.service.ts
│   │   ├── score.service.ts
│   │   ├── prediction.service.ts
│   │   ├── fantasy.service.ts
│   │   ├── scouting.service.ts
│   │   ├── analytics.service.ts
│   │   ├── ai.service.ts
│   │   ├── news.service.ts
│   │   ├── subscription.service.ts
│   │   ├── notification.service.ts
│   │   └── cache.service.ts
│   │
│   ├── models/
│   │   └── prisma/                   # Prisma schema + migrations
│   │       └── schema.prisma
│   │
│   ├── workers/
│   │   ├── scoreIngestion.worker.ts  # Live score data ingestion
│   │   ├── dataSync.worker.ts        # Historical data sync
│   │   ├── prediction.worker.ts      # AI prediction jobs
│   │   ├── analytics.worker.ts       # Background analytics computation
│   │   ├── notification.worker.ts    # Push notification sender
│   │   ├── cleanup.worker.ts         # Data cleanup & maintenance
│   │   └── email.worker.ts           # Email sender
│   │
│   ├── ml/                           # Machine Learning (Python/FastAPI)
│   │   ├── app.py                    # FastAPI application
│   │   ├── models/
│   │   │   ├── match_predictor.py
│   │   │   ├── player_predictor.py
│   │   │   ├── fantasy_predictor.py
│   │   │   └── ensemble.py
│   │   ├── features/
│   │   │   ├── match_features.py
│   │   │   ├── player_features.py
│   │   │   └── venue_features.py
│   │   ├── training/
│   │   │   ├── train_match_model.py
│   │   │   ├── train_player_model.py
│   │   │   └── evaluate.py
│   │   └── utils/
│   │       ├── cricket_math.py
│   │       └── data_loader.py
│   │
│   ├── db/
│   │   ├── migrations/
│   │   ├── seeds/
│   │   ├── index.ts                  # Database connection
│   │   └── redis.ts                  # Redis connection
│   │
│   ├── websocket/
│   │   ├── index.ts                  # Socket.io setup
│   │   ├── matchHandler.ts
│   │   └── notificationHandler.ts
│   │
│   ├── utils/
│   │   ├── logger.ts
│   │   ├── cricket.ts
│   │   ├── encryption.ts
│   │   └── helpers.ts
│   │
│   ├── config/
│   │   ├── index.ts
│   │   ├── database.ts
│   │   ├── redis.ts
│   │   ├── auth.ts
│   │   └── payment.ts
│   │
│   └── app.ts                        # Express app entry
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── Dockerfile
├── docker-compose.yml
├── tsconfig.json
├── package.json
├── jest.config.ts
└── .env.example
```

## INFRASTRUCTURE

```
infra/
├── k8s/
│   ├── namespaces/
│   ├── deployments/
│   │   ├── frontend-deployment.yaml
│   │   ├── api-deployment.yaml
│   │   ├── ml-deployment.yaml
│   │   ├── redis-deployment.yaml
│   │   └── worker-deployment.yaml
│   ├── services/
│   ├── ingress/
│   ├── configmaps/
│   ├── secrets/
│   └── hpa/                          # Horizontal Pod Autoscalers
│
├── docker/
│   ├── frontend.Dockerfile
│   ├── backend.Dockerfile
│   ├── ml.Dockerfile
│   └── nginx.conf
│
├── terraform/
│   ├── environments/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   ├── modules/
│   │   ├── vpc/
│   │   ├── ecs/
│   │   ├── rds/
│   │   ├── redis/
│   │   ├── s3/
│   │   ├── cloudfront/
│   │   └── monitoring/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── scripts/
    ├── deploy.sh
    ├── backup.sh
    ├── migrate.sh
    ├── seed.sh
    └── healthcheck.sh
```
