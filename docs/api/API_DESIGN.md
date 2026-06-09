# Cricology API Design

## API BASE URL
```
Production:  https://api.cricology.com/v1
Staging:     https://api-staging.cricology.com/v1
Development: http://localhost:4000/v1
```

## AUTHENTICATION
```
Headers:
  Authorization: Bearer <jwt_token>
  x-api-key: <api_key> (for enterprise API access)
  x-request-id: <uuid> (for tracing)
```

## RATE LIMITING
| Tier     | Requests/min | Burst | Endpoints |
|----------|-------------|-------|-----------|
| Free     | 60          | 100   | Public only |
| Pro      | 300         | 500   | All except enterprise |
| Enterprise | 1000      | 2000  | All |
| Internal | 10000       | 20000 | All |

---

## API ENDPOINTS

### 1. Authentication
```
POST   /auth/register                    # Register new user
POST   /auth/login                       # Login (email + password)
POST   /auth/oauth                       # OAuth login (Google)
POST   /auth/refresh                     # Refresh token
POST   /auth/forgot-password             # Send reset email
POST   /auth/reset-password              # Reset password
GET    /auth/me                          # Get current user
PATCH  /auth/me                          # Update profile
DELETE /auth/me                          # Delete account
```

### 2. Matches
```
GET    /matches                          # List matches (query: status, date, tournament, team, format, page, limit)
GET    /matches/live                     # All live matches
GET    /matches/upcoming                 # Upcoming matches (next 7 days)
GET    /matches/recent                   # Recent results (last 7 days)
GET    /matches/trending                 # Trending/popular matches
GET    /matches/:matchId                 # Match details
GET    /matches/:matchId/scorecard       # Full scorecard
GET    /matches/:matchId/commentary      # Ball-by-ball commentary
GET    /matches/:matchId/partnerships    # Partnership data
GET    /matches/:matchId/fall-of-wickets # Fall of wickets
GET    /matches/:matchId/overs           # Over-by-over data
GET    /matches/:matchId/momentum        # Momentum data
GET    /matches/:matchId/win-probability # Win probability timeline
GET    /matches/:matchId/summary         # AI match summary
GET    /matches/:matchId/impact-players  # Impact players
GET    /matches/:matchId/tactics         # AI tactical analysis
```

### 3. Players
```
GET    /players                          # List players (query: role, team, country, search, sort, page, limit)
GET    /players/top                      # Top performing players
GET    /players/trending                 # Trending players
GET    /players/emerging                 # Emerging talents
GET    /players/:playerId                # Player profile
GET    /players/:playerId/stats          # Career statistics
GET    /players/:playerId/batting        # Batting analytics
GET    /players/:playerId/bowling        # Bowling analytics
GET    /players/:playerId/fielding       # Fielding analytics
GET    /players/:playerId/trends         # Performance trends
GET    /players/:playerId/form           # Recent form (last 10 matches)
GET    /players/:playerId/milestones     # Career milestones
GET    /players/:playerId/wagon-wheel    # Wagon wheel data
GET    /players/:playerId/heatmap        # Shot heatmap (batting)
GET    /players/:playerId/pitch-map      # Pitch map (bowling)
GET    /players/:playerId/zones          # Batting zones analysis
GET    /players/:playerId/advanced       # Advanced metrics (xRuns, impact scores)
GET    /players/:playerId/comparison     # Compare with another player
GET    /players/:playerId/predictions    # Performance predictions
GET    /players/:playerId/rankings       # Rankings history
```

### 4. Teams
```
GET    /teams                            # List teams
GET    /teams/:teamId                    # Team profile
GET    /teams/:teamId/squad              # Current squad
GET    /teams/:teamId/strength           # Team strength analysis
GET    /teams/:teamId/stats              # Team statistics
GET    /teams/:teamId/matches            # Team matches
GET    /teams/:teamId/records            # Team records
GET    /teams/:teamId/venue-performance  # Venue-wise performance
GET    /teams/:teamId/head-to-head/:opponentId  # H2H against opponent
GET    /teams/:teamId/evolution          # Team evolution over time
GET    /teams/:teamId/predicted-xi       # Predicted playing XI
```

### 5. Tournaments
```
GET    /tournaments                      # List tournaments
GET    /tournaments/active              # Active tournaments
GET    /tournaments/:tournamentId       # Tournament details
GET    /tournaments/:tournamentId/standings  # Points table
GET    /tournaments/:tournamentId/matches    # Tournament matches
GET    /tournaments/:tournamentId/stats      # Tournament stats
GET    /tournaments/:tournamentId/teams      # Participating teams
```

### 6. Venues
```
GET    /venues                           # List venues
GET    /venues/:venueId                  # Venue details
GET    /venues/:venueId/stats            # Venue statistics
GET    /venues/:venueId/matches          # Matches at venue
GET    /venues/:venueId/records          # Venue records
```

### 7. Predictions
```
GET    /predictions/matches              # All match predictions
GET    /predictions/matches/:matchId     # Prediction for specific match
GET    /predictions/players/:playerId    # Player performance prediction
GET    /predictions/fantasy/:matchId     # Fantasy points predictions
GET    /predictions/explain/:predictionId  # Prediction reasoning
POST   /predictions/custom              # Custom prediction (Pro+)
```

### 8. Fantasy
```
GET    /fantasy/players                  # Fantasy-recommended players
GET    /fantasy/team-generator           # Generate Dream11 team
POST   /fantasy/team-generator           # Custom team generation
GET    /fantasy/captain-picks            # Captain recommendations
GET    /fantasy/vice-captain-picks       # VC recommendations
GET    /fantasy/differential-picks       # Differential/low-ownership picks
GET    /fantasy/risk-analysis            # Risk analysis for picks
GET    /fantasy/best-xi                  # Best XI for match
```

### 9. Rankings
```
GET    /rankings/batting                 # Batting rankings
GET    /rankings/bowling                 # Bowling rankings
GET    /rankings/all-rounder             # All-rounder rankings
GET    /rankings/team                    # Team rankings
GET    /rankings/emerging                # Emerging player rankings
GET    /rankings/captain                 # Captain rankings
GET    /rankings/college                 # College rankings
```

### 10. Scouting
```
GET    /scouting/talent-pool             # Talent pool (Enterprise)
GET    /scouting/players/emerging        # Emerging player tracking
GET    /scouting/reports                 # Scouting reports
POST   /scouting/reports                 # Create scouting report
GET    /scouting/reports/:reportId       # Get scouting report
PATCH  /scouting/reports/:reportId       # Update scouting report
GET    /scouting/tnca                    # TNCA talent tracker
GET    /scouting/tnca/players           # TNCA players
GET    /scouting/tnca/leagues           # TNCA leagues
```

### 11. College Cricket
```
GET    /colleges                         # List colleges
GET    /colleges/:collegeId              # College details
GET    /colleges/:collegeId/players      # College players
GET    /colleges/:collegeId/teams        # College teams
GET    /colleges/:collegeId/stats        # College stats
GET    /college/tournaments              # College tournaments
GET    /college/rankings                 # College rankings
```

### 12. Player Portfolio
```
GET    /portfolios                       # List portfolios
POST   /portfolios                       # Create portfolio
GET    /portfolios/:portfolioId          # Get portfolio
PATCH  /portfolios/:portfolioId          # Update portfolio
DELETE /portfolios/:portfolioId          # Delete portfolio
POST   /portfolios/:portfolioId/achievements  # Add achievement
POST   /portfolios/:portfolioId/media    # Upload media
```

### 13. Records
```
GET    /records/most-runs                # Most runs
GET    /records/most-wickets             # Most wickets
GET    /records/highest-scores           # Highest individual scores
GET    /records/fastest-centuries        # Fastest centuries
GET    /records/best-bowling             # Best bowling figures
GET    /records/most-catches             # Most catches
GET    /records/most-sixes               # Most sixes
GET    /records/most-fours               # Most fours
GET    /records/team-highest             # Team highest totals
GET    /records/team-lowest              # Team lowest totals
GET    /records/best-partnerships        # Highest partnerships
# All records support query params: format, venue, team, year, tournament, season
```

### 14. AI Assistant
```
POST   /ai/chat                          # Chat with AI assistant
POST   /ai/generate/preview              # Generate match preview
POST   /ai/generate/report               # Generate match report
POST   /ai/generate/tactical-analysis    # Generate tactical analysis
POST   /ai/generate/commentary-summary   # Summarize commentary
POST   /ai/compare/players               # AI player comparison
POST   /ai/analyze/team                  # AI team analysis
```

### 15. Captain Assistant
```
GET    /captain/field-suggestions/:matchId  # Field placement suggestions
GET    /captain/bowling-changes/:matchId    # Bowling change suggestions
GET    /captain/tactical-plans/:matchId     # Tactical plans
GET    /captain/defensive-plan/:matchId     # Defensive plan
GET    /captain/attacking-plan/:matchId     # Attacking plan
```

### 16. News
```
GET    /news                            # News feed
GET    /news/featured                   # Featured news
GET    /news/:articleId                 # Article details
GET    /news/category/:category         # News by category
GET    /news/search                     # Search news
```

### 17. Subscriptions
```
GET    /subscriptions/plans             # Available plans
GET    /subscriptions/current           # Current user's subscription
POST   /subscriptions/create            # Create subscription
POST   /subscriptions/cancel            # Cancel subscription
POST   /subscriptions/upgrade           # Upgrade plan
GET    /subscriptions/invoices          # Invoice history
```

### 18. Admin
```
GET    /admin/dashboard                 # Admin dashboard stats
GET    /admin/users                     # User management
GET    /admin/analytics                 # Platform analytics
GET    /admin/matches                   # Match management
GET    /admin/content                   # Content moderation
GET    /admin/reports                   # Revenue reports
PATCH  /admin/matches/:matchId          # Update match data
```

### 19. Webhooks
```
POST   /webhooks/cricapi               # CricAPI data push
POST   /webhooks/stripe                 # Stripe payment events
POST   /webhooks/razorpay              # Razorpay events
POST   /webhooks/slack                  # Slack bot commands
```

---

## WEBHOOK EVENTS (Server-Sent)

### Socket.io Events
```
match:score_update          # Live score change
match:ball                  # New ball delivered
match:wicket               # Wicket falls
match:over_complete        # Over finished
match:milestone            # Player milestone
match:inning_break         # Inning break
match:result               # Match result
prediction:updated         # Prediction updated
news:breaking              # Breaking news alert
fantasy:points_update      # Fantasy points updated
```

---

## REQUEST/RESPONSE FORMATS

### Standard Response Envelope
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  },
  "error": null
}
```

### Error Response
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Try again in 12 seconds.",
    "details": {
      "retryAfter": 12,
      "limit": 60,
      "remaining": 0
    }
  }
}
```

### Pagination
```
Query params: ?page=1&limit=20&sort=-created_at
Response meta includes pagination info.
Sort: prefix with - for descending (e.g., -runs)
```

### Filtering
```
Standard filters:
  ?status=live
  ?format=t20,odi
  ?date_from=2026-01-01&date_to=2026-06-30
  ?team_id=uuid
  ?tournament_id=uuid
  ?search=virat kohli
```

---

## API VERSIONING
- Version is in URL path: `/v1/`, `/v2/`
- Breaking changes trigger new version
- Deprecated versions supported for 6 months
- All versions documented in OpenAPI 3.0 spec

## API DOCUMENTATION
- Interactive docs: https://api.cricology.com/docs (Swagger UI)
- OpenAPI spec: https://api.cricology.com/openapi.json
- Postman collection available for developers
