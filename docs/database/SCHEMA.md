# Cricology Database Schema

## Overview
PostgreSQL database with TimescaleDB extension for time-series analytics data. Redis for caching and real-time data.

---

## ENTITY RELATIONSHIP DIAGRAM (Textual)

```
Users ────> Profiles
Users ────> Subscriptions
Users ────> FantasyTeams
Users ────> PlayerPortfolios
Users ────> SavedPlayers
Users ────> ScoutingReports

Matches ────> Innings
Matches ────> BallByBall
Matches ────> Partnerships
Matches ────> FallOfWickets
Matches ────> MatchPredictions
Matches ────> MomentumData
Matches ────> WinProbability

Innings ────> BattingStats
Innings ────> BowlingStats
Innings ────> OverData

Players ────> BattingRecords
Players ────> BowlingRecords
Players ────> FieldingRecords
Players ────> PlayerRankings
Players ────> PerformanceTrends
Players ────> ShotData
Players ────> BowlingHeatmaps
Players ────> Milestones

Teams ────> TeamPlayers
Teams ────> TeamRecords
Teams ────> SquadComposition
Teams ────> VenuePerformance

Venues ────> VenueStats
Venues ────> VenueRecords

Tournaments ────> TournamentStandings
Tournaments ────> TournamentStats
Tournaments ────> TournamentTeams

Colleges ────> CollegePlayers
Colleges ────> CollegeTeams
Colleges ────> CollegeTournaments

Scouts ────> ScoutingNotes
Scouts ────> TalentRatings

AI_Models ────> PredictionLogs
AI_Models ────> ModelPerformance
AI_Models ────> FeatureImportance
```

---

## COMPLETE TABLE DEFINITIONS

### 1. Users & Authentication

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    display_name VARCHAR(100) NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    avatar_url TEXT,
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'scout', 'analyst', 'admin', 'enterprise')),
    is_verified BOOLEAN DEFAULT FALSE,
    oauth_provider VARCHAR(20),
    oauth_id VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    last_login TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);

CREATE TABLE user_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    full_name VARCHAR(150),
    phone VARCHAR(20),
    location VARCHAR(100),
    bio TEXT,
    favorite_team_id UUID,
    favorite_player_id UUID,
    playing_role VARCHAR(50),
    batting_style VARCHAR(50),
    bowling_style VARCHAR(50),
    fantasy_points_total DECIMAL(12,2) DEFAULT 0,
    fantasy_rank INTEGER,
    preferences JSONB DEFAULT '{}',
    notification_settings JSONB DEFAULT '{}'
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    plan_type VARCHAR(20) CHECK (plan_type IN ('free', 'pro_monthly', 'pro_yearly', 'enterprise')),
    status VARCHAR(20) CHECK (status IN ('active', 'cancelled', 'expired', 'trial')),
    started_at TIMESTAMPTZ DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    cancelled_at TIMESTAMPTZ,
    payment_provider VARCHAR(30),
    payment_id VARCHAR(255),
    amount DECIMAL(10,2),
    features_access JSONB,
    auto_renew BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_subscriptions_user ON subscriptions(user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
```

### 2. Matches & Live Data

```sql
CREATE TABLE matches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id VARCHAR(100) UNIQUE,
    match_type VARCHAR(20) CHECK (match_type IN ('t20', 'odi', 'test', 't10', 'the_hundred')),
    format VARCHAR(20),
    status VARCHAR(30) CHECK (status IN ('scheduled', 'live', 'completed', 'abandoned', 'cancelled')),
    team_home_id UUID REFERENCES teams(id),
    team_away_id UUID REFERENCES teams(id),
    toss_winner UUID REFERENCES teams(id),
    toss_decision VARCHAR(10) CHECK (toss_decision IN ('bat', 'bowl')),
    venue_id UUID REFERENCES venues(id),
    tournament_id UUID REFERENCES tournaments(id),
    season VARCHAR(20),
    match_date TIMESTAMPTZ NOT NULL,
    match_time TIMESTAMPTZ,
    match_number INTEGER,
    stage VARCHAR(50),
    umpires JSONB,
    tv_umpire VARCHAR(100),
    match_referee VARCHAR(100),
    player_of_match UUID REFERENCES players(id),
    winner UUID REFERENCES teams(id),
    win_margin VARCHAR(50),
    win_type VARCHAR(20) CHECK (win_type IN ('runs', 'wickets', 'super_over', 'tie', 'draw')),
    home_score VARCHAR(50),
    away_score VARCHAR(50),
    home_overs DECIMAL(4,1),
    away_overs DECIMAL(4,1),
    result_summary TEXT,
    status_note TEXT,
    is_featured BOOLEAN DEFAULT FALSE,
    popularity_score DECIMAL(5,2) DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_matches_date ON matches(match_date);
CREATE INDEX idx_matches_status ON matches(status);
CREATE INDEX idx_matches_tournament ON matches(tournament_id);
CREATE INDEX idx_matches_team ON matches(team_home_id, team_away_id);
CREATE INDEX idx_matches_featured ON matches(is_featured) WHERE is_featured = TRUE;
-- For live matches queries
CREATE INDEX idx_matches_live ON matches(status) WHERE status = 'live';

CREATE TABLE ball_by_ball (
    id BIGSERIAL PRIMARY KEY,
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER NOT NULL,
    over_number INTEGER NOT NULL,
    ball_number INTEGER NOT NULL,
    batter_id UUID REFERENCES players(id),
    bowler_id UUID REFERENCES players(id),
    non_striker_id UUID REFERENCES players(id),
    runs_scored INTEGER DEFAULT 0,
    extra_runs INTEGER DEFAULT 0,
    extra_type VARCHAR(30) CHECK (extra_type IN ('wide', 'no_ball', 'bye', 'leg_bye', 'penalty')),
    wicket_type VARCHAR(30),
    dismissal_type VARCHAR(30),
    fielder_id UUID REFERENCES players(id),
    is_four BOOLEAN DEFAULT FALSE,
    is_six BOOLEAN DEFAULT FALSE,
    is_wicket BOOLEAN DEFAULT FALSE,
    ball_type VARCHAR(30),
    shot_type VARCHAR(30),
    shot_placement VARCHAR(50),
    is_yorker BOOLEAN DEFAULT FALSE,
    is_bouncer BOOLEAN DEFAULT FALSE,
    is_full_toss BOOLEAN DEFAULT FALSE,
    is_good_length BOOLEAN DEFAULT FALSE,
    is_short BOOLEAN DEFAULT FALSE,
    pitch_x DECIMAL(4,2),
    pitch_y DECIMAL(4,2),
    shot_x DECIMAL(4,2),
    shot_y DECIMAL(4,2),
    commentary TEXT,
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(match_id, innings_number, over_number, ball_number)
);

CREATE INDEX idx_bbb_match ON ball_by_ball(match_id);
CREATE INDEX idx_bbb_batter ON ball_by_ball(batter_id);
CREATE INDEX idx_bbb_bowler ON ball_by_ball(bowler_id);
CREATE INDEX idx_bbb_over ON ball_by_ball(match_id, innings_number, over_number);
-- For wagon wheel and heatmap queries
CREATE INDEX idx_bbb_shot ON ball_by_ball(batter_id, shot_x, shot_y) WHERE shot_x IS NOT NULL;

CREATE TABLE innings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER NOT NULL CHECK (innings_number BETWEEN 1 AND 4),
    batting_team_id UUID REFERENCES teams(id),
    bowling_team_id UUID REFERENCES teams(id),
    total_runs INTEGER DEFAULT 0,
    wickets INTEGER DEFAULT 0,
    overs DECIMAL(4,1) DEFAULT 0,
    run_rate DECIMAL(5,2) DEFAULT 0,
    extras INTEGER DEFAULT 0,
    penalty_runs INTEGER DEFAULT 0,
    declared BOOLEAN DEFAULT FALSE,
    forfeited BOOLEAN DEFAULT FALSE,
    UNIQUE(match_id, innings_number)
);

CREATE TABLE partnerships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER,
    batter1_id UUID REFERENCES players(id),
    batter2_id UUID REFERENCES players(id),
    runs INTEGER DEFAULT 0,
    balls INTEGER DEFAULT 0,
    fours INTEGER DEFAULT 0,
    sixes INTEGER DEFAULT 0,
    run_rate DECIMAL(5,2) DEFAULT 0,
    is_current BOOLEAN DEFAULT FALSE,
    start_over INTEGER,
    end_over INTEGER,
    start_ball INTEGER,
    end_ball INTEGER
);

CREATE INDEX idx_partnerships_match ON partnerships(match_id);

CREATE TABLE fall_of_wickets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER,
    wicket_number INTEGER,
    player_id UUID REFERENCES players(id),
    batter_id UUID REFERENCES players(id),
    runs_at_wicket INTEGER,
    overs_at_wicket DECIMAL(4,1),
    balls_at_wicket INTEGER,
    wicket_type VARCHAR(30),
    fielder_id UUID REFERENCES players(id),
    bowler_id UUID REFERENCES players(id)
);

CREATE INDEX idx_fow_match ON fall_of_wickets(match_id, innings_number);

CREATE TABLE over_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER,
    over_number INTEGER NOT NULL,
    bowler_id UUID REFERENCES players(id),
    runs_conceded INTEGER DEFAULT 0,
    wickets INTEGER DEFAULT 0,
    dots INTEGER DEFAULT 0,
    fours INTEGER DEFAULT 0,
    sixes INTEGER DEFAULT 0,
    wides INTEGER DEFAULT 0,
    no_balls INTEGER DEFAULT 0,
    extras_total INTEGER DEFAULT 0,
    is_maiden BOOLEAN DEFAULT FALSE,
    run_rate DECIMAL(5,2) DEFAULT 0,
    is_powerplay BOOLEAN DEFAULT FALSE,
    UNIQUE(match_id, innings_number, over_number)
);

CREATE INDEX idx_over_match ON over_data(match_id, innings_number);

CREATE TABLE momentum_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    innings_number INTEGER,
    over_number INTEGER,
    home_momentum DECIMAL(5,2) DEFAULT 50,
    away_momentum DECIMAL(5,2) DEFAULT 50,
    home_win_probability DECIMAL(5,2),
    away_win_probability DECIMAL(5,2),
    projected_home_score INTEGER,
    projected_away_score INTEGER,
    impact_rating DECIMAL(4,2),
    timestamp TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_momentum_match ON momentum_data(match_id);
```

### 3. Players

```sql
CREATE TABLE players (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id VARCHAR(100) UNIQUE,
    full_name VARCHAR(150) NOT NULL,
    short_name VARCHAR(50),
    image_url TEXT,
    country VARCHAR(100),
    date_of_birth DATE,
    batting_style VARCHAR(50) CHECK (batting_style IN ('right-handed', 'left-handed')),
    bowling_style VARCHAR(100),
    bowling_arm VARCHAR(10) CHECK (bowling_arm IN ('right-arm', 'left-arm')),
    bowling_type VARCHAR(30) CHECK (bowling_type IN ('fast', 'fast-medium', 'medium-fast', 'medium', 'off-spin', 'leg-spin', 'slow-left-arm', 'chinaman')),
    playing_role VARCHAR(50) CHECK (playing_role IN ('batsman', 'bowler', 'all-rounder', 'wicket-keeper', 'batsman-wk', 'bowling-allrounder', 'batting-allrounder')),
    primary_team_id UUID REFERENCES teams(id),
    current_teams UUID[],
    debut_date DATE,
    jersey_number INTEGER,
    height_cm DECIMAL(5,1),
    is_active BOOLEAN DEFAULT TRUE,
    is_emerging BOOLEAN DEFAULT FALSE,
    is_icon BOOLEAN DEFAULT FALSE,
    total_matches INTEGER DEFAULT 0,
    total_runs INTEGER DEFAULT 0,
    total_wickets INTEGER DEFAULT 0,
    batting_impact_score DECIMAL(5,2),
    bowling_impact_score DECIMAL(5,2),
    overall_rating DECIMAL(4,2),
    potential_rating DECIMAL(4,2),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_players_name ON players(full_name);
CREATE INDEX idx_players_role ON players(playing_role);
CREATE INDEX idx_players_country ON players(country);
CREATE INDEX idx_players_team ON players(primary_team_id);
CREATE INDEX idx_players_rating ON players(overall_rating DESC);
CREATE INDEX idx_players_emerging ON players(is_emerging) WHERE is_emerging = TRUE;
-- Full text search
CREATE INDEX idx_players_search ON players USING gin(to_tsvector('english', full_name));

CREATE TABLE batting_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    tournament_id UUID REFERENCES tournaments(id),
    match_type VARCHAR(20),
    runs INTEGER DEFAULT 0,
    balls_faced INTEGER DEFAULT 0,
    fours INTEGER DEFAULT 0,
    sixes INTEGER DEFAULT 0,
    dots INTEGER DEFAULT 0,
    strike_rate DECIMAL(6,2),
    batting_average DECIMAL(6,2),
    not_outs INTEGER DEFAULT 0,
    highest_score INTEGER,
    half_centuries INTEGER DEFAULT 0,
    centuries INTEGER DEFAULT 0,
    ducks INTEGER DEFAULT 0,
    boundary_percentage DECIMAL(5,2),
    dot_ball_percentage DECIMAL(5,2),
    runs_per_ball_by_zone JSONB,
    runs_by_region JSONB,
    dismissal_types JSONB,
    powerplay_runs INTEGER DEFAULT 0,
    powerplay_balls INTEGER DEFAULT 0,
    middle_overs_runs INTEGER DEFAULT 0,
    middle_overs_balls INTEGER DEFAULT 0,
    death_overs_runs INTEGER DEFAULT 0,
    death_overs_balls INTEGER DEFAULT 0,
    expected_runs DECIMAL(8,2),
    batting_impact DECIMAL(5,2),
    pressure_index DECIMAL(5,2),
    chase_runs INTEGER DEFAULT 0,
    chase_balls INTEGER DEFAULT 0,
    first_ball_fours INTEGER DEFAULT 0,
    first_ball_sixes INTEGER DEFAULT 0,
    runs_by_shot JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_batting_player ON batting_records(player_id);
CREATE INDEX idx_batting_match ON batting_records(match_id);
CREATE INDEX idx_batting_type ON batting_records(match_type);

CREATE TABLE bowling_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    tournament_id UUID REFERENCES tournaments(id),
    match_type VARCHAR(20),
    wickets INTEGER DEFAULT 0,
    balls_bowled INTEGER DEFAULT 0,
    runs_conceded INTEGER DEFAULT 0,
    economy DECIMAL(5,2),
    bowling_average DECIMAL(6,2),
    strike_rate DECIMAL(6,2),
    four_wickets INTEGER DEFAULT 0,
    five_wickets INTEGER DEFAULT 0,
    ten_wickets INTEGER DEFAULT 0,
    best_bowling VARCHAR(20),
    dots INTEGER DEFAULT 0,
    dot_ball_percentage DECIMAL(5,2),
    wides INTEGER DEFAULT 0,
    no_balls INTEGER DEFAULT 0,
    yorkers_bowled INTEGER DEFAULT 0,
    yorker_percentage DECIMAL(5,2),
    bouncers_bowled INTEGER DEFAULT 0,
    bouncer_percentage DECIMAL(5,2),
    full_tosses INTEGER DEFAULT 0,
    good_length_balls INTEGER DEFAULT 0,
    short_balls INTEGER DEFAULT 0,
    powerplay_wickets INTEGER DEFAULT 0,
    powerplay_economy DECIMAL(5,2),
    death_overs_wickets INTEGER DEFAULT 0,
    death_overs_economy DECIMAL(5,2),
    middle_overs_wickets INTEGER DEFAULT 0,
    middle_overs_economy DECIMAL(5,2),
    bowling_impact DECIMAL(5,2),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_bowling_player ON bowling_records(player_id);
CREATE INDEX idx_bowling_match ON bowling_records(match_id);

CREATE TABLE fielding_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    match_type VARCHAR(20),
    catches INTEGER DEFAULT 0,
    catches_dropped INTEGER DEFAULT 0,
    run_outs INTEGER DEFAULT 0,
    stumpings INTEGER DEFAULT 0,
    catch_success_rate DECIMAL(5,2),
    fielding_efficiency DECIMAL(5,2),
    run_out_impact DECIMAL(5,2),
    fielding_points DECIMAL(5,2),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE player_rankings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_type VARCHAR(20),
    ranking_type VARCHAR(30) CHECK (ranking_type IN ('batting', 'bowling', 'all-rounder', 't20-batting', 't20-bowling', 'odi-batting', 'odi-bowling', 'test-batting', 'test-bowling')),
    rank INTEGER,
    rating DECIMAL(5,2),
    career_best_rank INTEGER,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_rankings_player ON player_rankings(player_id);
CREATE INDEX idx_rankings_type_rank ON player_rankings(ranking_type, rank);

CREATE TABLE player_milestones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    milestone_type VARCHAR(50) CHECK (milestone_type IN ('1000_runs', '5000_runs', '10000_runs', '50_wickets', '100_wickets', '200_wickets', '50_catches', '100_catches', 'first_century', 'first_fifer', 'first_match', '100_matches', '200_matches', 'hattrick')),
    match_id UUID REFERENCES matches(id),
    achieved_at TIMESTAMPTZ,
    description TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_milestones_player ON player_milestones(player_id);

CREATE TABLE shot_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    shot_type VARCHAR(30) CHECK (shot_type IN ('cover_drive', 'straight_drive', 'on_drive', 'square_cut', 'pull_shot', 'hook_shot', 'sweep', 'reverse_sweep', 'scoop', 'ramp', 'lofted_drive', 'slice', 'defensive', 'leave', 'flick')),
    runs_scored INTEGER DEFAULT 0,
    balls_played INTEGER DEFAULT 0,
    boundaries INTEGER DEFAULT 0,
    dismissal_count INTEGER DEFAULT 0,
    average DECIMAL(5,2),
    shot_x DECIMAL(4,2),
    shot_y DECIMAL(4,2),
    pitch_x DECIMAL(4,2),
    pitch_y DECIMAL(4,2)
);

CREATE INDEX idx_shot_player ON shot_data(player_id);

CREATE TABLE bowling_heatmap_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    line_x DECIMAL(4,2),
    length_y DECIMAL(4,2),
    runs_conceded INTEGER DEFAULT 0,
    wickets INTEGER DEFAULT 0,
    balls_delivered INTEGER DEFAULT 0,
    shots_played INTEGER DEFAULT 0
);
```

### 4. Teams

```sql
CREATE TABLE teams (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id VARCHAR(100) UNIQUE,
    name VARCHAR(150) NOT NULL,
    short_name VARCHAR(20),
    logo_url TEXT,
    country VARCHAR(100),
    team_type VARCHAR(30) CHECK (team_type IN ('international', 'domestic', 'franchise', 'college', 'club', 'academy')),
    home_venue_id UUID REFERENCES venues(id),
    coach VARCHAR(150),
    captain_id UUID REFERENCES players(id),
    founded_year INTEGER,
    batting_strength DECIMAL(5,2),
    bowling_strength DECIMAL(5,2),
    fielding_strength DECIMAL(5,2),
    overall_rating DECIMAL(4,2),
    home_record_wins INTEGER DEFAULT 0,
    home_record_losses INTEGER DEFAULT 0,
    away_record_wins INTEGER DEFAULT 0,
    away_record_losses INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_teams_country ON teams(country);
CREATE INDEX idx_teams_type ON teams(team_type);

CREATE TABLE team_players (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    jersey_number INTEGER,
    role_in_team VARCHAR(50),
    is_captain BOOLEAN DEFAULT FALSE,
    is_vice_captain BOOLEAN DEFAULT FALSE,
    is_wicket_keeper BOOLEAN DEFAULT FALSE,
    joined_date DATE,
    left_date DATE,
    is_current BOOLEAN DEFAULT TRUE,
    UNIQUE(team_id, player_id, is_current)
);

CREATE INDEX idx_team_players_team ON team_players(team_id);
CREATE INDEX idx_team_players_player ON team_players(player_id);

CREATE TABLE team_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
    opponent_id UUID REFERENCES teams(id),
    match_type VARCHAR(20),
    tournament_id UUID REFERENCES tournaments(id),
    season VARCHAR(20),
    matches_played INTEGER DEFAULT 0,
    wins INTEGER DEFAULT 0,
    losses INTEGER DEFAULT 0,
    ties INTEGER DEFAULT 0,
    no_results INTEGER DEFAULT 0,
    win_percentage DECIMAL(5,2),
    total_runs_scored INTEGER DEFAULT 0,
    total_runs_conceded INTEGER DEFAULT 0,
    highest_total INTEGER,
    lowest_total INTEGER,
    most_runs_player UUID REFERENCES players(id),
    most_wickets_player UUID REFERENCES players(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE squad_composition (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
    tournament_id UUID REFERENCES tournaments(id),
    season VARCHAR(20),
    total_players INTEGER DEFAULT 0,
    batsmen_count INTEGER DEFAULT 0,
    bowlers_count INTEGER DEFAULT 0,
    all_rounders_count INTEGER DEFAULT 0,
    wicket_keepers_count INTEGER DEFAULT 0,
    pacers_count INTEGER DEFAULT 0,
    spinners_count INTEGER DEFAULT 0,
    left_handed_batsmen INTEGER DEFAULT 0,
    right_handed_batsmen INTEGER DEFAULT 0,
    overseas_players INTEGER DEFAULT 0,
    domestic_players INTEGER DEFAULT 0,
    avg_age DECIMAL(4,1),
    avg_experience INTEGER,
    balance_score DECIMAL(5,2)
);

CREATE TABLE venue_performance (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
    venue_id UUID REFERENCES venues(id) ON DELETE CASCADE,
    matches_played INTEGER DEFAULT 0,
    wins INTEGER DEFAULT 0,
    losses INTEGER DEFAULT 0,
    win_percentage DECIMAL(5,2),
    avg_runs_scored DECIMAL(8,2),
    avg_runs_conceded DECIMAL(8,2),
    UNIQUE(team_id, venue_id)
);
```

### 5. Venues

```sql
CREATE TABLE venues (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id VARCHAR(100) UNIQUE,
    name VARCHAR(200) NOT NULL,
    city VARCHAR(100),
    country VARCHAR(100),
    capacity INTEGER,
    established_year INTEGER,
    pitch_type VARCHAR(50) CHECK (pitch_type IN ('batting', 'bowling', 'balanced', 'spin-friendly', 'pace-friendly')),
    floodlights BOOLEAN DEFAULT FALSE,
    boundary_size VARCHAR(30) CHECK (boundary_size IN ('small', 'medium', 'large', 'very_large')),
    avg_first_innings_score INTEGER,
    avg_second_innings_score INTEGER,
    matches_hosted INTEGER DEFAULT 0,
    image_url TEXT,
    description TEXT
);

CREATE INDEX idx_venues_city ON venues(city);
CREATE INDEX idx_venues_country ON venues(country);

CREATE TABLE venue_stats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    venue_id UUID REFERENCES venues(id) ON DELETE CASCADE,
    match_type VARCHAR(20),
    matches_played INTEGER DEFAULT 0,
    home_team_wins INTEGER DEFAULT 0,
    away_team_wins INTEGER DEFAULT 0,
    toss_win_bat_first INTEGER DEFAULT 0,
    toss_win_bowl_first INTEGER DEFAULT 0,
    avg_first_innings_runs DECIMAL(8,2),
    avg_second_innings_runs DECIMAL(8,2),
    avg_first_innings_wickets DECIMAL(4,1),
    avg_second_innings_wickets DECIMAL(4,1),
    highest_total INTEGER,
    lowest_total INTEGER,
    run_rate_avg DECIMAL(5,2),
    centuries_scored INTEGER DEFAULT 0,
    fours_count INTEGER DEFAULT 0,
    sixes_count INTEGER DEFAULT 0,
    UNIQUE(venue_id, match_type)
);
```

### 6. Tournaments

```sql
CREATE TABLE tournaments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    short_name VARCHAR(30),
    tournament_type VARCHAR(30) CHECK (tournament_type IN ('league', 'knockout', 'bilateral', 'multi_nation', 'college', 'domestic')),
    match_type VARCHAR(20),
    country VARCHAR(100),
    season VARCHAR(20),
    start_date DATE,
    end_date DATE,
    total_matches INTEGER,
    total_teams INTEGER,
    logo_url TEXT,
    is_active BOOLEAN DEFAULT FALSE,
    is_featured BOOLEAN DEFAULT FALSE,
    organizer VARCHAR(200),
    tier VARCHAR(20) CHECK (tier IN ('international', 'premier', 'first_class', 'domestic', 'college', 'grassroots'))
);

CREATE INDEX idx_tournaments_active ON tournaments(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_tournaments_country ON tournaments(country);

CREATE TABLE tournament_standings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tournament_id UUID REFERENCES tournaments(id) ON DELETE CASCADE,
    team_id UUID REFERENCES teams(id) ON DELETE CASCADE,
    position INTEGER,
    matches_played INTEGER DEFAULT 0,
    wins INTEGER DEFAULT 0,
    losses INTEGER DEFAULT 0,
    ties INTEGER DEFAULT 0,
    no_results INTEGER DEFAULT 0,
    points INTEGER DEFAULT 0,
    net_run_rate DECIMAL(6,3),
    for_runs INTEGER DEFAULT 0,
    for_overs DECIMAL(5,1) DEFAULT 0,
    against_runs INTEGER DEFAULT 0,
    against_overs DECIMAL(5,1) DEFAULT 0,
    qualification_status VARCHAR(30),
    UNIQUE(tournament_id, team_id)
);
```

### 7. TNCA / College / Scouting

```sql
CREATE TABLE colleges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(100) DEFAULT 'India',
    affiliation VARCHAR(200),
    team_id UUID REFERENCES teams(id),
    ranking INTEGER,
    total_players INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE college_players (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    college_id UUID REFERENCES colleges(id) ON DELETE CASCADE,
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    year VARCHAR(20),
    course VARCHAR(100),
    is_current BOOLEAN DEFAULT TRUE,
    achievements TEXT,
    UNIQUE(college_id, player_id)
);

CREATE TABLE scouting_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scout_id UUID REFERENCES users(id) ON DELETE CASCADE,
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    report_type VARCHAR(30) CHECK (report_type IN ('initial_assessment', 'follow_up', 'final_assessment', 'match_observation', 'trial')),
    overall_rating DECIMAL(4,2),
    batting_rating DECIMAL(4,2),
    bowling_rating DECIMAL(4,2),
    fielding_rating DECIMAL(4,2),
    athleticism_rating DECIMAL(4,2),
    cricket_IQ DECIMAL(4,2),
    temperament_rating DECIMAL(4,2),
    potential_rating DECIMAL(4,2),
    technical_notes TEXT,
    physical_notes TEXT,
    mental_notes TEXT,
    recommendation VARCHAR(50) CHECK (recommendation IN ('highly_recommend', 'recommend', 'monitor', 'reject')),
    is_confidential BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_scouting_player ON scouting_reports(player_id);
CREATE INDEX idx_scouting_scout ON scouting_reports(scout_id);

CREATE TABLE talent_ratings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    rating_type VARCHAR(50) CHECK (rating_type IN ('technical', 'physical', 'mental', 'potential', 'overall')),
    score DECIMAL(4,2),
    percentile DECIMAL(5,2),
    age_group VARCHAR(20),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(player_id, rating_type)
);

CREATE TABLE player_portfolios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(200),
    bio TEXT,
    achievements TEXT[],
    videos TEXT[],
    images TEXT[],
    stats_highlights JSONB,
    is_public BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 8. Fantasy & Predictions

```sql
CREATE TABLE fantasy_teams (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    tournament_id UUID REFERENCES tournaments(id),
    team_name VARCHAR(100),
    players UUID[] NOT NULL,
    captain_id UUID REFERENCES players(id),
    vice_captain_id UUID REFERENCES players(id),
    total_credits DECIMAL(5,2),
    predicted_points DECIMAL(8,2),
    actual_points DECIMAL(8,2),
    rank INTEGER,
    is_ai_generated BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_fantasy_user ON fantasy_teams(user_id);
CREATE INDEX idx_fantasy_match ON fantasy_teams(match_id);

CREATE TABLE match_predictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    predicted_winner UUID REFERENCES teams(id),
    win_probability_home DECIMAL(5,2),
    win_probability_away DECIMAL(5,2),
    predicted_home_score INTEGER,
    predicted_away_score INTEGER,
    predicted_home_wickets INTEGER,
    predicted_away_wickets INTEGER,
    toss_impact_score DECIMAL(5,2),
    model_version VARCHAR(50),
    confidence_score DECIMAL(5,2),
    key_factors TEXT[],
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE player_predictions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id UUID REFERENCES players(id) ON DELETE CASCADE,
    match_id UUID REFERENCES matches(id),
    predicted_runs DECIMAL(8,2),
    predicted_wickets DECIMAL(4,1),
    predicted_fantasy_points DECIMAL(8,2),
    predicted_strike_rate DECIMAL(6,2),
    predicted_economy DECIMAL(5,2),
    confidence DECIMAL(5,2),
    model_features JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 9. AI & ML

```sql
CREATE TABLE ai_models (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    model_name VARCHAR(100) NOT NULL,
    model_type VARCHAR(50) CHECK (model_type IN ('match_prediction', 'player_prediction', 'fantasy_prediction', 'scouting', 'classification', 'regression')),
    model_version VARCHAR(50),
    algorithm VARCHAR(50) CHECK (algorithm IN ('xgboost', 'random_forest', 'lightgbm', 'neural_network', 'ensemble', 'logistic_regression')),
    accuracy DECIMAL(5,2),
    precision DECIMAL(5,2),
    recall DECIMAL(5,2),
    f1_score DECIMAL(5,2),
    mse DECIMAL(10,4),
    training_data_count INTEGER,
    features_used TEXT[],
    hyperparameters JSONB,
    is_active BOOLEAN DEFAULT FALSE,
    deployed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE prediction_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    model_id UUID REFERENCES ai_models(id),
    prediction_type VARCHAR(50),
    input_data_hash VARCHAR(64),
    input_data JSONB,
    output_data JSONB,
    confidence DECIMAL(5,2),
    was_correct BOOLEAN,
    latency_ms INTEGER,
    user_id UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_prediction_logs_model ON prediction_logs(model_id);
CREATE INDEX idx_prediction_logs_created ON prediction_logs(created_at);

CREATE TABLE ai_chat_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id UUID,
    query_text TEXT NOT NULL,
    response_text TEXT,
    query_type VARCHAR(50) CHECK (query_type IN ('player_comparison', 'match_prediction', 'team_analysis', 'fantasy_advice', 'historical_stats', 'general_knowledge', 'scouting')),
    context_used JSONB,
    tokens_used INTEGER,
    latency_ms INTEGER,
    feedback_score INTEGER CHECK (feedback_score BETWEEN 1 AND 5),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_chat_user ON ai_chat_history(user_id);
CREATE INDEX idx_chat_session ON ai_chat_history(session_id);
```

### 10. Analytics & Time Series (TimescaleDB)

```sql
-- TimescaleDB hypertable for real-time analytics
CREATE TABLE analytics_events (
    time TIMESTAMPTZ NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    user_id UUID,
    match_id UUID,
    player_id UUID,
    page VARCHAR(100),
    action VARCHAR(50),
    metadata JSONB,
    session_id VARCHAR(100),
    device_type VARCHAR(20),
    browser VARCHAR(50),
    country VARCHAR(100),
    city VARCHAR(100),
    load_time_ms INTEGER
);

-- Convert to hypertable
SELECT create_hypertable('analytics_events', 'time');

-- Compression policy
ALTER TABLE analytics_events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'event_type'
);

CREATE TABLE performance_metrics (
    time TIMESTAMPTZ NOT NULL,
    metric_name VARCHAR(100) NOT NULL,
    metric_value DECIMAL(12,4),
    labels JSONB,
    host VARCHAR(100),
    service VARCHAR(50)
);

SELECT create_hypertable('performance_metrics', 'time');

-- User session data for real-time dashboards
CREATE TABLE live_user_sessions (
    session_id VARCHAR(100) PRIMARY KEY,
    user_id UUID,
    current_page VARCHAR(200),
    match_id UUID,
    connected_at TIMESTAMPTZ DEFAULT NOW(),
    last_activity TIMESTAMPTZ DEFAULT NOW(),
    page_data JSONB
);
```

### 11. Content & News

```sql
CREATE TABLE news_articles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(300) NOT NULL,
    slug VARCHAR(350) UNIQUE,
    excerpt TEXT,
    content TEXT,
    author VARCHAR(100),
    source VARCHAR(100),
    source_url TEXT,
    image_url TEXT,
    category VARCHAR(50) CHECK (category IN ('match_report', 'analysis', 'news', 'interview', 'feature', 'opinion', 'scouting', 'fantasy_tips')),
    related_players UUID[],
    related_teams UUID[],
    related_matches UUID[],
    tags TEXT[],
    is_featured BOOLEAN DEFAULT FALSE,
    is_ai_generated BOOLEAN DEFAULT FALSE,
    view_count INTEGER DEFAULT 0,
    published_at TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_news_category ON news_articles(category);
CREATE INDEX idx_news_published ON news_articles(published_at DESC);
CREATE INDEX idx_news_featured ON news_articles(is_featured) WHERE is_featured = TRUE;

CREATE TABLE ai_content_cache (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_type VARCHAR(50) CHECK (content_type IN ('match_preview', 'match_report', 'tactical_analysis', 'player_profile', 'team_profile', 'fantasy_advice')),
    reference_id UUID,
    content TEXT,
    model_version VARCHAR(50),
    tokens_used INTEGER,
    is_valid BOOLEAN DEFAULT TRUE,
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 12. Monetization

```sql
CREATE TABLE api_usage (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    endpoint VARCHAR(200),
    method VARCHAR(10),
    status_code INTEGER,
    response_time_ms INTEGER,
    credits_used INTEGER DEFAULT 1,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_api_usage_user ON api_usage(user_id);
CREATE INDEX idx_api_usage_created ON api_usage(created_at);

CREATE TABLE ad_impressions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    placement VARCHAR(50),
    ad_type VARCHAR(30),
    user_id UUID,
    match_id UUID,
    impression_count INTEGER DEFAULT 0,
    clicks INTEGER DEFAULT 0,
    revenue DECIMAL(10,4),
    created_at DATE DEFAULT CURRENT_DATE,
    UNIQUE(placement, created_at, ad_type)
);

CREATE TABLE sponsorship_deals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sponsor_name VARCHAR(200),
    deal_type VARCHAR(50) CHECK (deal_type IN ('banner', 'featured_section', 'tournament_sponsor', 'player_sponsor', 'api_sponsor')),
    amount DECIMAL(12,2),
    start_date DATE,
    end_date DATE,
    is_active BOOLEAN DEFAULT TRUE,
    terms JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE paid_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(300),
    report_type VARCHAR(50) CHECK (report_type IN ('player_analysis', 'team_analysis', 'tournament_report', 'scouting_report', 'custom_report')),
    price DECIMAL(10,2),
    user_id UUID REFERENCES users(id),
    is_purchased BOOLEAN DEFAULT FALSE,
    file_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 13. Captain Assistant & Tactics

```sql
CREATE TABLE field_placements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    over_number INTEGER,
    player_id UUID REFERENCES players(id),
    field_position VARCHAR(50),
    is_attacking BOOLEAN DEFAULT FALSE,
    is_defensive BOOLEAN DEFAULT FALSE,
    suggested_by_ai BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE bowling_change_suggestions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
    over_number INTEGER,
    suggested_bowler_id UUID REFERENCES players(id),
    current_bowler_id UUID REFERENCES players(id),
    reason TEXT,
    expected_impact DECIMAL(5,2),
    is_applied BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## INDEX STRATEGY SUMMARY

| Table | Key Indexes | Query Pattern |
|-------|------------|---------------|
| matches | status, date, tournament_id, team combo | Live scores, schedule, history |
| ball_by_ball | match_id, batter, bowler, over | Real-time feed, analytics |
| players | name (GIN), role, rating, emerging | Search, rankings, scouting |
| batting_records | player_id, match_type | Player analytics |
| bowling_records | player_id, match_type | Player analytics |
| momentum_data | match_id | Win probability, momentum |
| scouting_reports | player_id, scout_id | Scouting platform |
| ai_chat_history | user_id, session_id | Chat history |
| prediction_logs | model_id, created_at | Model monitoring |
| analytics_events | time (hypertable) | Real-time dashboards |

## PARTITIONING STRATEGY

- **ball_by_ball**: Partition by match_id range (100 matches per partition)
- **analytics_events**: TimescaleDB hypertable by time (7-day chunks)
- **prediction_logs**: Partition by month
- **api_usage**: Partition by month

## CACHING STRATEGY (Redis)

| Cache Key Pattern | TTL | Data |
|------------------|-----|------|
| `live:match:{id}` | 2s | Live match data |
| `score:{id}` | 1s | Current scores |
| `player:{id}:summary` | 5min | Player summary stats |
| `ranking:{type}` | 1hr | Leaderboards |
| `prediction:match:{id}` | 5min | Match predictions |
| `fantasy:picks:{match_id}` | 10min | Fantasy suggestions |
| `venue:{id}:stats` | 1hr | Venue statistics |
| `news:feed` | 5min | News feed |
| `session:{token}` | 24hr | User session |
