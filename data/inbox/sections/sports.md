Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Portland Trail Blazers",
  "away": "Utah Jazz",
  "kickoff_utc": "2026-12-04T03:00:00.000Z"
 }
]. Lead with a preview of that game (what's at stake, form, table position).
- Fill israeli_players with one entry per player listed in nba_data.israeli_players, giving their latest game or news. If the input has nothing new on a player, say so plainly. Never invent stats. Box scores are often unavailable.
- Use kind "news" for everything in this section.

This section opens in English by default, so make the English version your best writing.

Output: write `drafts/sports.json` matching `schemas/sports.schema.json`.

<input>
{
 "european_soccer_data": {
  "matches": {
   "yesterday": [
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-02T18:00:00Z",
     "home": "Real Sociedad",
     "away": "Real Madrid",
     "status": "FINISHED",
     "score": "0-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Chelsea",
     "away": "Crystal Palace",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Liverpool",
     "away": "Sunderland",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Man City",
     "away": "Leeds United",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Hull City",
     "away": "Nottingham",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Brentford",
     "away": "Arsenal",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Newcastle",
     "away": "Man United",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Bournemouth",
     "away": "Brighton Hove",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Aston Villa",
     "away": "Everton",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-02T20:30:00Z",
     "home": "Barça",
     "away": "Atleti",
     "status": "FINISHED",
     "score": "2-1"
    }
   ],
   "today": [
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Grêmio",
     "away": "Mirassol",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Bahia",
     "away": "Mineiro",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Clube do Remo",
     "away": "Corinthians",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Cruzeiro",
     "away": "Internacional",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Vasco da Gama",
     "away": "Vitória",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Paranaense",
     "away": "São Paulo",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Palmeiras",
     "away": "Coritiba",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Bragantino",
     "away": "Fluminense",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Santos",
     "away": "Botafogo",
     "status": "IN_PLAY",
     "score": "2-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Flamengo",
     "away": "Chapecoense",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-03T20:00:00Z",
     "home": "Tottenham",
     "away": "Fulham",
     "status": "TIMED",
     "score": null
    }
   ],
   "tomorrow": []
  },
  "standings_top6_plus_favorites": {
   "Premier League": [
    {
     "pos": 1,
     "team": "Arsenal",
     "played": 13,
     "pts": 30,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 13,
     "pts": 26,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 13,
     "pts": 25,
     "gd": 9
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 13,
     "pts": 23,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Bournemouth",
     "played": 13,
     "pts": 22,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 13,
     "pts": 21,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 15,
     "pts": 42,
     "gd": 41
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 15,
     "pts": 36,
     "gd": 25
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 15,
     "pts": 34,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 14,
     "pts": 27,
     "gd": 4
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 14,
     "pts": 22,
     "gd": 0
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 15,
     "pts": 22,
     "gd": -6
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 11,
     "pts": 24,
     "gd": 9
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 11,
     "pts": 23,
     "gd": 20
    },
    {
     "pos": 3,
     "team": "Freiburg",
     "played": 11,
     "pts": 23,
     "gd": 11
    },
    {
     "pos": 4,
     "team": "RB Leipzig",
     "played": 11,
     "pts": 22,
     "gd": 18
    },
    {
     "pos": 5,
     "team": "Leverkusen",
     "played": 11,
     "pts": 22,
     "gd": 8
    },
    {
     "pos": 6,
     "team": "Bremen",
     "played": 11,
     "pts": 19,
     "gd": 6
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 13,
     "pts": 35,
     "gd": 20
    },
    {
     "pos": 2,
     "team": "Roma",
     "played": 13,
     "pts": 33,
     "gd": 29
    },
    {
     "pos": 3,
     "team": "Inter",
     "played": 13,
     "pts": 32,
     "gd": 19
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 13,
     "pts": 30,
     "gd": 15
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 13,
     "pts": 29,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 13,
     "pts": 23,
     "gd": 8
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 12,
     "pts": 29,
     "gd": 15
    },
    {
     "pos": 2,
     "team": "Paris FC",
     "played": 12,
     "pts": 23,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Marseille",
     "played": 12,
     "pts": 21,
     "gd": 9
    },
    {
     "pos": 4,
     "team": "Brest",
     "played": 12,
     "pts": 21,
     "gd": 8
    },
    {
     "pos": 5,
     "team": "Lille",
     "played": 12,
     "pts": 21,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Nice",
     "played": 12,
     "pts": 20,
     "gd": 5
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-24T20:00:00Z",
      "home": "Arsenal",
      "away": "Dortmund",
      "status": "FINISHED",
      "score": "1-1"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-11-29T16:30:00Z",
      "home": "Arsenal",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-2"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
      "away": "Arsenal",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-25T17:45:00Z",
      "home": "Sabah FK",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-4"
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-11-29T15:15:00Z",
      "home": "Deportivo",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-5"
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
      "status": "FINISHED",
      "score": "2-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "TIMED",
      "score": null
     }
    ]
   }
  }
 },
 "nba_data": {
  "games_last_night": [
   {
    "home": "Detroit Pistons",
    "away": "Memphis Grizzlies",
    "score": "31-39",
    "status": "2nd Qtr"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Denver Nuggets",
    "score": "65-48",
    "status": "2nd Qtr"
   },
   {
    "home": "Boston Celtics",
    "away": "Charlotte Hornets",
    "score": "15-18",
    "status": "1st Qtr"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-03T02:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-03T03:30:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   }
  ],
  "games_today": [
   {
    "home": "Miami Heat",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-04T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-04T01:00:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-04T03:00:00Z"
   }
  ],
  "israeli_players": {
   "Deni Avdija": {
    "team": "Portland Trail Blazers",
    "position": "F"
   },
   "Ben Saraf": {
    "team": "Brooklyn Nets",
    "position": "G"
   }
  },
  "israeli_player_box_scores": null
 },
 "inter_miami_and_israel_national_team": {
  "inter_miami": {
   "recent": [
    {
     "competition": "American Major League Soccer",
     "kickoff_utc": "2026-11-21T23:00:00",
     "home": "Inter Miami",
     "away": "Columbus Crew",
     "score": "0-3"
    }
   ],
   "upcoming": []
  },
  "israel_national_team": {
   "recent": [
    {
     "competition": "UEFA Nations League",
     "kickoff_utc": "2026-11-17T19:45:00",
     "home": "Israel",
     "away": "Austria",
     "score": "1-1"
    }
   ],
   "upcoming": [
    {
     "competition": "UEFA Nations League",
     "kickoff_utc": "2027-03-25T19:45:00",
     "home": "Belarus",
     "away": "Israel",
     "score": null
    }
   ]
  }
 },
 "news_feeds": [
  {
   "outlet": "BBC Sport — Football",
   "lang": "en",
   "items": [
    {
     "ref": "bbc_football#0",
     "title": "Change of striker but same story as lack of killer instinct hurts Arsenal",
     "published": "2026-12-03T00:36:57+00:00",
     "summary": "Arsenal draw for their fourth successive match as a failure to take chances continues to hurt them."
    },
    {
     "ref": "bbc_football#1",
     "title": "Five days, 12 games, 48 goals - what can we learn from Premiership chaos?",
     "published": "2026-12-03T00:35:45+00:00",
     "summary": "The Scottish Premiership has been wildly unpredictable this season, but what have we learned from the 48 goals in 12 games across the past five days?"
    },
    {
     "ref": "bbc_football#2",
     "title": "Five days, 12 games, 48 goals - what can we learn from Premiership chaos?",
     "published": "2026-12-03T00:35:45+00:00",
     "summary": "The Scottish Premiership has been wildly unpredictable this season, but what have we learned from the 48 goals in 12 games across the past five days?"
    },
    {
     "ref": "bbc_football#3",
     "title": "Murphy praises 'phenomenal' Haaland after he reaches 100 home goals for City",
     "published": "2026-12-03T00:26:35+00:00",
     "summary": "Match of the Day's Kelly Cates, Danny Murphy and Ashley Williams call Erling Haaland \"devastating\" as he reaches 100 home goals for Manchester City."
    },
    {
     "ref": "bbc_football#4",
     "title": "Pochettino makes worst Man Utd start for 105 years - next, a 'must-win' game",
     "published": "2026-12-03T00:16:50+00:00",
     "summary": "Mauricio Pochettino has made the worst start of any new Man Utd boss for 105 years - and they have a \"massive\" match next."
    },
    {
     "ref": "bbc_football#5",
     "title": "Real Madrid thrash Real Sociedad to keep pressure on Barcelona",
     "published": "2026-12-03T00:14:42+00:00",
     "summary": "Lamine Yamal scores one and wins a penalty to help Barcelona beat Atletico Madrid 2-1 in La Liga, keeping them six points clear at the top of the table."
    },
    {
     "ref": "bbc_football#6",
     "title": "Yamal stars as Barcelona beat Atletico to stay six points clear",
     "published": "2026-12-03T00:07:20+00:00",
     "summary": "Lamine Yamal scores one and wins a penalty to help Barcelona beat Atletico Madrid 2-1 in La Liga, keeping them six points clear at the top of the table."
    },
    {
     "ref": "bbc_football#7",
     "title": "Football Daily",
     "published": "2026-12-03T00:05:00+00:00",
     "summary": "Reaction as Chelsea strike late to beat Palace, and Man Utd are beaten at Newcastle."
    },
    {
     "ref": "bbc_football#8",
     "title": "Did Szoboszlai keep the ball in play for Liverpool's opening goal?",
     "published": "2026-12-02T23:59:19+00:00",
     "summary": "Danny Murphy talking on if Dominik Szoboszlai keep the ball in play just before Liverpool opened the scoring against Sunderland on Match of the Day."
    },
    {
     "ref": "bbc_football#9",
     "title": "Are Man Utd genuinely one of the worst three teams in the league?",
     "published": "2026-12-02T23:59:13+00:00",
     "summary": "Match of the Day's Kelly Cates, Danny Murphy and Ashley Williams discuss Man Utd's terrible start to the season, their poor defending against Newcastle and whether or not they are genuine relegation candidates."
    },
    {
     "ref": "bbc_football#10",
     "title": "Barcola finally 'arrives' for Liverpool - but Sunderland fury at opener",
     "published": "2026-12-02T23:58:36+00:00",
     "summary": "Bradley Barcola is Liverpool's hero with last-gasp winner against Sunderland - but are the Black Cats right to be upset with the Reds' opening goal?"
    },
    {
     "ref": "bbc_football#11",
     "title": "'We have to keep believing' - Pochettino urges Man Utd to 'stay strong'",
     "published": "2026-12-02T23:38:25+00:00",
     "summary": "Manchester United manager Mauricio Pochettino says his team must \"keep believing\" after losing 2-1 at Newcastle United, leaving the club 19th in the Premier League table."
    },
    {
     "ref": "bbc_football#12",
     "title": "'It's what we needed' - Alonso praises Chelsea spirit after victory",
     "published": "2026-12-02T23:21:59+00:00",
     "summary": "Xabi Alonso reacts to Chelsea's dramatic late win against Crystal Palace at Stamford Bridge in the Premier League."
    },
    {
     "ref": "bbc_football#13",
     "title": "Estevao's escape act drags Chelsea manager Alonso back from crisis point",
     "published": "2026-12-02T23:13:46+00:00",
     "summary": "Chelsea manager Xabi Alonso is pulled back from crisis point by a late win against Crystal Palace - but he still needs improvement says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#14",
     "title": "Bournemouth's 11-game winning streak ends against Brighton",
     "published": "2026-12-02T23:09:51+00:00",
     "summary": "Bournemouth misses the chance to move into the Premier League top four as their 11-game winning streak in all competitions is ended by a goalless draw at home against Brighton."
    },
    {
     "ref": "bbc_football#15",
     "title": "Maresca finds solution to Fernandez problem as Man City's £125m man shines",
     "published": "2026-12-02T23:05:43+00:00",
     "summary": "Enzo Maresca's decision to drop mercurial midfielder Rayan Cherki from the starting line-up for Sunday's controversial Premier League draw at champions Arsenal felt like a seismic moment in his managerial reign at Manchester City as Enzo Fernandez's talents have come to the fore."
    },
    {
     "ref": "bbc_football#16",
     "title": "Teenager Madjo scores winner as Villa come from behind to beat Everton",
     "published": "2026-12-02T23:00:02+00:00",
     "summary": "Teenage substitute Brian Madjo earns Aston Villa a first win in eight games with a goal 54 seconds after coming on against Everton."
    },
    {
     "ref": "bbc_football#17",
     "title": "Iraola hails 'big moment' for match-winner Barcola",
     "published": "2026-12-02T22:46:46+00:00",
     "summary": "Liverpool head coach Andoni Iraola says Bradley Barcola's injury-time winner against Sunderland is a \"big moment\" for the player, as he opens his Premier League account."
    },
    {
     "ref": "bbc_football#18",
     "title": "Man Utd woes continue with defeat at Newcastle",
     "published": "2026-12-02T22:43:32+00:00",
     "summary": "Manchester United's dreadful start to the season continues as they lose at Newcastle to leave new boss Mauricio Pochettino winless and his side three points adrift of a position of safety."
    },
    {
     "ref": "bbc_football#19",
     "title": "Arsenal drop points at Brentford after late Ouattara strike",
     "published": "2026-12-02T22:38:37+00:00",
     "summary": "Arsenal dropped points for the third Premier League match in a row as Dango Ouattara struck an 88th-minute equaliser to rescue a late point for Brentford."
    },
    {
     "ref": "bbc_football#20",
     "title": "McBurnie scores again as Hull come from behind to draw with Forest",
     "published": "2026-12-02T22:31:35+00:00",
     "summary": "Hull go three unbeaten as they share the spoils with a Nottingham Forest side that are struggling to put together results, as Oli McBurnie's penalty deep in first half stoppage time cancels out Ryan Yates' goal."
    },
    {
     "ref": "bbc_football#21",
     "title": "Barcola's stoppage-time winner sinks spirited Sunderland",
     "published": "2026-12-02T22:31:31+00:00",
     "summary": "Bradley Barcola scores his first Premier League goal to snatch a dramatic late win for Liverpool which heaps more woe on struggling Sunderland."
    },
    {
     "ref": "bbc_football#22",
     "title": "Man City end winless run with victory over Leeds",
     "published": "2026-12-02T22:31:27+00:00",
     "summary": "Erling Haaland moves up to second on Manchester City's all-time goalscoring list after helping his side return to winning ways with victory over Leeds United."
    },
    {
     "ref": "bbc_football#23",
     "title": "Heartbreak for Palace as Chelsea end losing streak in dramatic fashion",
     "published": "2026-12-02T22:31:21+00:00",
     "summary": "Chelsea strike twice in stoppage time to secure a dramatic victory just as Crystal Palace stood on their brink of their first Premier League win under new manager Thomas Frank."
    },
    {
     "ref": "bbc_football#24",
     "title": "Innocent Bellingham 'in prison' after losing appeal - Mourinho",
     "published": "2026-12-02T22:27:57+00:00",
     "summary": "Real Madrid boss Jose Mourinho says Jude Bellingham \"was in prison\" as he served a one-match ban for his side's 4-0 win at Real Sociedad on Wednesday."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Raptors' Rajakovic fined $25K for postgame rant over officiating",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "Raptors coach Darko Rajakovic was hit with a $25,000 fine by the NBA following his rant after Tuesday's loss in which he called the officiating \"complete B.S.\""
    },
    {
     "ref": "espn_nba#1",
     "title": "Knicks center Towns out vs. Bucks with Achilles soreness",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "New York Knicks center Karl-Anthony Towns will miss Wednesday night's game against the Milwaukee Bucks because of right Achilles soreness."
    },
    {
     "ref": "espn_nba#2",
     "title": "Sixers' Embiid, Brown, LeBron miss game against Nuggets",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "The Sixers were without Joel Embiid, Jaylen Brown and LeBron James for Wednesday night's game against the Nuggets."
    },
    {
     "ref": "espn_nba#3",
     "title": "Spencer fined $25K for booting water bottle into stands after Grizzlies' loss",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "The NBA fined Grizzlies guard Cam Spencer $25,000 after he kicked a water bottle into the stands following Tuesday's 103-97 road loss to the Sixers."
    },
    {
     "ref": "espn_nba#4",
     "title": "Kings' LaVine (knee) out at least 2 more weeks",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "Kings guard Zach LaVine will miss at least two more weeks due to pain around the patellar tendon in his right knee,"
    },
    {
     "ref": "espn_nba#5",
     "title": "Pistons' Duren sprains ankle while rehabbing hamstring, out another week",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "The Pistons' Jalen Duren, who was rehabbing his hamstring, sprained his ankle during a workout Monday and is out at least another week."
    },
    {
     "ref": "espn_nba#6",
     "title": "Rozier co-defendant pleads guilty, admits to using inside info in betting case",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "Deniro Laster, a childhood friend and co-defendant of Terry Rozier, pleaded guilty to conspiracy to commit wire fraud Wednesday and admitted using non-public information to bet on an NBA game at the center of their federal gambling case."
    },
    {
     "ref": "espn_nba#7",
     "title": "🏆 Cup bracket: The field is set for the Knockout Rounds",
     "published": "2026-12-03T00:23:51+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_nba#8",
     "title": "Five NBA blockbusters that shouldn't wait for February",
     "published": "2026-12-02T15:07:20+00:00",
     "summary": "NBA trade season is fast approaching. Let's examine five major moves that shouldn't wait until February's deadline."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA Power Rankings: Our new 1-30 list, plus every team's big weakness",
     "published": "2026-12-02T14:56:59+00:00",
     "summary": "ESPN NBA insiders examine what's plaguing all 30 teams in our latest rankings update."
    },
    {
     "ref": "espn_nba#10",
     "title": "Nikola Jokic, the struggling Nuggets and the 'elephant in the room'",
     "published": "2026-12-02T14:56:59+00:00",
     "summary": "The 2023 NBA champs are off to a slow start after not making any big changes in the offseason."
    },
    {
     "ref": "espn_nba#11",
     "title": "Enough of the Nikola Jokic bust talk; Is Kel'el Ware a must-add?",
     "published": "2026-12-02T02:43:53+00:00",
     "summary": "Eric Karabell empties out the notebook with all that he's noticing around the NBA and what it means for fantasy."
    },
    {
     "ref": "espn_nba#12",
     "title": "Fantasy basketball Category and Roto rankings: Wemby leapfrogs Jokic for No. 1",
     "published": "2026-12-02T02:43:53+00:00",
     "summary": "Updated fantasy basketball rankings for H2H category and roto leagues, with Victor Wembanyama edging out Nikola Jokic for the top spot."
    },
    {
     "ref": "espn_nba#13",
     "title": "Why Wemby might be the greatest defender the NBA has ever seen",
     "published": "2026-12-01T12:00:51+00:00",
     "summary": "There's a reasonable argument that Victor Wembanyama is playing at a higher level on defense now than anyone in NBA history. These numbers prove it."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Pochettino targets signings after making worst Man United start in 105 years",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Mauricio Pochettino said he will tell the Manchester United hierarchy they must be \"clinical\" in the January transfer market after a third straight league loss."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Flick eases Yamal injury fears after Barça star scores, exits in win over Atlético",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "After scoring and winning a penalty in the 2-1 win, Lamine Yamal was subbed off with muscle fatigue in what Flick called a \"precautionary change.\""
    },
    {
     "ref": "espn_soccer#2",
     "title": "Sources: Sacramento top candidate for relocation of Vancouver's MLS team",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Sacramento has emerged as the leading candidate for a proposed relocation of the Vancouver Whitecaps franchise in MLS, a source confirmed to ESPN."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Simeone wonders 'what would happen' if Yamal played for Atlético",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Diego Simeone said Lamine Yamal made the difference in Barcelona's 2-1 win at Camp Nou on Wednesday, with the coach arguing his Atlético Madrid team \"can't bring in those [kind of] players.\""
    },
    {
     "ref": "espn_soccer#4",
     "title": "Mourinho calls Madrid win 'fantastic' with Bellingham 'in prison'",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "José Mourinho praised Real Madrid's \"fantastic\" 4-0 win at Real Sociedad on Wednesday, saying the victory was achieved without \"in prison\" Jude Bellingham as the star midfielder served a one-game ban."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Arteta 'pissed off' with Arsenal after late goal lead to Brentford draw",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Arsenal boss Mikel Arteta has said he is \"p----d off\" with his players after Dango Ouattara's 88th-minute equaliser earned Brentford a 1-1 draw on Wednesday."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Chelsea, Alonso get needed 'release' after dramatic comeback ends slump",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Xabi Alonso spoke of a necessary \"release\" after Chelsea scored twice in stoppage time to come from behind to beat Crystal Palace 2-1 at Stamford Bridge."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Tevez hopeful Ronaldo can join Messi at farewell despite Al Nassr fixture",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "Carlos Tevez remains hopeful that his former Manchester United teammate Cristiano Ronaldo will play in his farewell match later this month in Buenos Aires."
    },
    {
     "ref": "espn_soccer#8",
     "title": "⚽ Ian Darke's Premier League breakouts, from Gross to Ngumoha",
     "published": "2026-12-03T00:30:50+00:00",
     "summary": "We're obsessed with superstars in world soccer, but Ian Darke has picked out 10 breakout players this season."
    },
    {
     "ref": "espn_soccer#9",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2026-12-03T00:29:26+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#10",
     "title": "Pochettino's Manchester United nightmare is only getting worse",
     "published": "2026-12-03T00:26:06+00:00",
     "summary": "Manchester United's crisis has only deepened under head coach Mauricio Pochettino, whose historically poor start has compounded the club's relegation fears."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Relegation scraps are every player's nightmare -- and Man United are living it",
     "published": "2026-12-03T00:26:05+00:00",
     "summary": "Man United's players are finally coming to terms with the fact that they truly could be relegated from the Premier League."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Liverpool win late, Man United lose again: Premier League reaction",
     "published": "2026-12-03T00:06:37+00:00",
     "summary": "Last-gasp goals, seismic results, and another L for Manchester United. The ESPN team breaks down all the action from a near-full slate of midweek Premier League action."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Premier League recap: Man United lose to Newcastle, winless in 11 league matches",
     "published": "2026-12-03T00:06:37+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#14",
     "title": "Arsenal-Man City was a tipping point: The Premier League's reputation is in shreds",
     "published": "2026-12-02T18:48:58+00:00",
     "summary": "The 2026-27 Premier League season is threatening to wreck the reputation of the biggest and most exciting league in the world because nobody can believe what they see anymore."
    },
    {
     "ref": "espn_soccer#15",
     "title": "How losing to Jamaica has radically shifted the USWNT's World Cup path",
     "published": "2026-12-02T16:12:09+00:00",
     "summary": "The United States had already qualified for the World Cup, but Tuesday's shock defeat to Jamaica will have ramifications that will ring through well into next year's tournament."
    },
    {
     "ref": "espn_soccer#16",
     "title": "Transfer rumors, news: Bayern move for Liverpool's Ngumoha",
     "published": "2026-12-02T09:30:18+00:00",
     "summary": "Manchester United are among the clubs interested in signing Lazio center back Oliver Provstgaard. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#17",
     "title": "Squad market value: Manchester United are Europe's most underperforming team",
     "published": "2026-12-02T09:30:18+00:00",
     "summary": "When it comes to identifying Europe's most underperforming team according to their transfer market value in 2026-27, Man United are currently in a class of their own."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Tombides' legacy lives on at U17 World Cup: 'Getting checked is a sign of strength'",
     "published": "2026-12-02T08:13:24+00:00",
     "summary": "As part of this year's U17 World Cup, nearly every player has been offered the chance to learn who Dylan Tombides is and the legacy his family has forged in his honour since his death."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Inside Renee Slegers' Arsenal exit: How players reacted, what happens now",
     "published": "2026-12-01T17:01:40+00:00",
     "summary": "Head coach Renee Slegers departed Arsenal last week, leaving behind a dressing room still searching for answers."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami Opens Champions Cup Play Feb. 2 - Wisevoter",
     "published": "2026-12-02T18:22:25+00:00",
     "summary": "Inter Miami Opens Champions Cup Play Feb. 2 Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back - Inter Miami CF",
     "published": "2026-12-02T17:35:28+00:00",
     "summary": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami and Lionel Messi hit with first major problem of 2027 - Diario AS",
     "published": "2026-12-02T17:30:04+00:00",
     "summary": "Inter Miami and Lionel Messi hit with first major problem of 2027 Diario AS"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Ghana’s Maxwell Woledzi named in MLS Best XI alongside Lionel Messi - Citi Sports Online",
     "published": "2026-12-02T16:20:59+00:00",
     "summary": "Ghana’s Maxwell Woledzi named in MLS Best XI alongside Lionel Messi Citi Sports Online"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF Academy Set to Compete at MLS NEXT Fest 2026 - Inter Miami CF",
     "published": "2026-12-02T16:15:25+00:00",
     "summary": "Inter Miami CF Academy Set to Compete at MLS NEXT Fest 2026 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "U.S. Soccer Federation To Honor USMNT Legend Jozy Altidore Ahead Of USA-Jamaica On Dec. 13 At Inter Miami CF Stadium In Fort Lauderdale, Fla. - US Soccer",
     "published": "2026-12-02T15:57:41+00:00",
     "summary": "U.S. Soccer Federation To Honor USMNT Legend Jozy Altidore Ahead Of USA-Jamaica On Dec. 13 At Inter Miami CF Stadium In Fort Lauderdale, Fla. US Soccer"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Lionel Messi named to MLS Best XI for 3rd consecutive season - Anadolu Ajansı",
     "published": "2026-12-02T15:23:40+00:00",
     "summary": "Lionel Messi named to MLS Best XI for 3rd consecutive season Anadolu Ajansı"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Lionel Messi earns third straight MLS Best XI selection alongside Antoine Griezmann - Plataforma Media",
     "published": "2026-12-02T14:55:35+00:00",
     "summary": "Lionel Messi earns third straight MLS Best XI selection alongside Antoine Griezmann Plataforma Media"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Lionel Messi joins MLS immortals with third consecutive Best XI selection despite Inter Miami playoff heartbreak - Goal.com",
     "published": "2026-12-02T11:41:39+00:00",
     "summary": "Lionel Messi joins MLS immortals with third consecutive Best XI selection despite Inter Miami playoff heartbreak Goal.com"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "South Florida 2027 CFO Awards Honorees Announced - Hoodline",
     "published": "2026-12-02T11:19:59+00:00",
     "summary": "South Florida 2027 CFO Awards Honorees Announced Hoodline"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi named in 2026 MLS Best XI for third consecutive year - ESPN",
     "published": "2026-12-02T09:45:00+00:00",
     "summary": "Lionel Messi named in 2026 MLS Best XI for third consecutive year ESPN"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-12-02T08:44:41+00:00",
     "summary": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-12-02T06:43:47+00:00",
     "summary": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - New Castle News",
     "published": "2026-12-02T00:12:54+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez New Castle News"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi earns 3rd consecutive Best XI selection after high-octane scoring season with Inter Miami - WSVN",
     "published": "2026-12-01T23:52:15+00:00",
     "summary": "Messi earns 3rd consecutive Best XI selection after high-octane scoring season with Inter Miami WSVN"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "\"A corrective revolution to help Messi\": seven players on the verge of leaving Inter Miami after a disappointing season - Goal.com",
     "published": "2026-12-01T22:33:25+00:00",
     "summary": "\"A corrective revolution to help Messi\": seven players on the verge of leaving Inter Miami after a disappointing season Goal.com"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami Lionel Messi leads 2026 MLS Best XI - ARYnews.tv",
     "published": "2026-12-01T20:49:16+00:00",
     "summary": "Inter Miami Lionel Messi leads 2026 MLS Best XI ARYnews.tv"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi’s Inter Miami lose their Concacaf Champions Cup bye as Round One window for 2027 is revealed - World Soccer Talk",
     "published": "2026-12-01T20:35:48+00:00",
     "summary": "Lionel Messi’s Inter Miami lose their Concacaf Champions Cup bye as Round One window for 2027 is revealed World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon - Bolavip US",
     "published": "2026-12-01T18:56:40+00:00",
     "summary": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats - World Soccer Talk",
     "published": "2026-12-01T18:42:52+00:00",
     "summary": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms - HotNewHipHop",
     "published": "2026-12-01T18:24:10+00:00",
     "summary": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms HotNewHipHop"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami - Bolavip US",
     "published": "2026-12-01T17:56:47+00:00",
     "summary": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years - Goal.com",
     "published": "2026-12-01T17:41:55+00:00",
     "summary": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years Goal.com"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Leo Messi named to the 2026 MLS Best XI - beIN SPORTS",
     "published": "2026-12-01T17:34:30+00:00",
     "summary": "Leo Messi named to the 2026 MLS Best XI beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - The Lufkin Daily News",
     "published": "2026-12-01T16:57:07+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI The Lufkin Daily News"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija fires back after flopper accusation by Timberwolves coach - BasketNews.com",
     "published": "2026-12-02T22:55:00+00:00",
     "summary": "Deni Avdija fires back after flopper accusation by Timberwolves coach BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "\"He Even Harps at the Refs Like Luka\": Chandler Parsons Sees Striking Similarities Between Luka Doncic and Deni Avdija - Sportskeeda",
     "published": "2026-12-02T22:53:00+00:00",
     "summary": "\"He Even Harps at the Refs Like Luka\": Chandler Parsons Sees Striking Similarities Between Luka Doncic and Deni Avdija Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija on his mindset, playing w/ Damian Lillard & Blazers' chase for NBA Cup title - ESPN",
     "published": "2026-12-02T21:02:27+00:00",
     "summary": "Deni Avdija on his mindset, playing w/ Damian Lillard & Blazers' chase for NBA Cup title ESPN"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "When will Deni Avdija return? Portland issues injury update - The Jerusalem Post",
     "published": "2026-12-02T19:05:00+00:00",
     "summary": "When will Deni Avdija return? Portland issues injury update The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija posts 20/15/7/1/2 line vs. Minnesota - NBC Sports",
     "published": "2026-12-02T18:12:54+00:00",
     "summary": "Deni Avdija posts 20/15/7/1/2 line vs. Minnesota NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Timberwolves’ Chris Finch calls out Deni Avdija’s flopping - Bring Me the Sports",
     "published": "2026-12-02T17:32:30+00:00",
     "summary": "Timberwolves’ Chris Finch calls out Deni Avdija’s flopping Bring Me the Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Chris Finch Calls Out Deni Avdija: ‘He Flops a Lot’ - Sportsnaut",
     "published": "2026-12-02T14:15:55+00:00",
     "summary": "Chris Finch Calls Out Deni Avdija: ‘He Flops a Lot’ Sportsnaut"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Chris Finch Takes Shot At Deni Avdija Over Flopping As Timberwolves Snap Blazers’ 4-Game Winning Streak - College Sports Network",
     "published": "2026-12-02T13:12:56+00:00",
     "summary": "Chris Finch Takes Shot At Deni Avdija Over Flopping As Timberwolves Snap Blazers’ 4-Game Winning Streak College Sports Network"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Timberwolves keep showing Blazers why Deni Avdija isn't playoff-proof yet - Rip City Project",
     "published": "2026-12-02T13:00:02+00:00",
     "summary": "Timberwolves keep showing Blazers why Deni Avdija isn't playoff-proof yet Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Timberwolves Coach Chris Finch Calls Out Deni Avdija for Flopping - Yahoo Sports",
     "published": "2026-12-02T11:21:53+00:00",
     "summary": "Timberwolves Coach Chris Finch Calls Out Deni Avdija for Flopping Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Chris Finch on Deni Avdija: 'He’s a tough guy to play because he drives hard and he flops a lot' - Yahoo Sports",
     "published": "2026-12-02T10:45:50+00:00",
     "summary": "Chris Finch on Deni Avdija: 'He’s a tough guy to play because he drives hard and he flops a lot' Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Chris Finch on Deni Avdija: 'He’s a tough guy to play because he drives hard and he flops a lot' - HoopsHype",
     "published": "2026-12-02T10:45:00+00:00",
     "summary": "Chris Finch on Deni Avdija: 'He’s a tough guy to play because he drives hard and he flops a lot' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Chris Finch makes bold accusation about Deni Avdija after Timberwolves win - BasketNews.com",
     "published": "2026-12-02T08:22:00+00:00",
     "summary": "Chris Finch makes bold accusation about Deni Avdija after Timberwolves win BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Scores 20 Points In Loss To Timberwolves - FanDuel",
     "published": "2026-12-02T07:30:32+00:00",
     "summary": "Deni Avdija Scores 20 Points In Loss To Timberwolves FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija with the great assist!, 12/01/2026 - Yahoo Sports",
     "published": "2026-12-02T06:44:30+00:00",
     "summary": "Deni Avdija with the great assist!, 12/01/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija (thigh) upgraded to available Tuesday - NBC Sports",
     "published": "2026-12-02T02:46:51+00:00",
     "summary": "Deni Avdija (thigh) upgraded to available Tuesday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija (thigh) available Tuesday - FantasyPros",
     "published": "2026-12-02T02:43:00+00:00",
     "summary": "Deni Avdija (thigh) available Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball - RotoBaller",
     "published": "2026-12-02T02:39:24+00:00",
     "summary": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball RotoBaller"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed - BasketNews.com",
     "published": "2026-12-02T02:22:00+00:00",
     "summary": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers' Deni Avdija: Available versus Minnesota - CBS Sports",
     "published": "2026-12-02T02:19:41+00:00",
     "summary": "Trail Blazers' Deni Avdija: Available versus Minnesota CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija News: Available versus Minnesota - RotoWire",
     "published": "2026-12-02T02:19:41+00:00",
     "summary": "Deni Avdija News: Available versus Minnesota RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija’s Star Continues to Rise Nationally - Blazer's Edge",
     "published": "2026-12-01T20:50:51+00:00",
     "summary": "Deni Avdija’s Star Continues to Rise Nationally Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming - FanSided",
     "published": "2026-12-01T19:38:42+00:00",
     "summary": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming FanSided"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - roundtable.io",
     "published": "2026-12-01T18:34:50+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - Yahoo Sports",
     "published": "2026-12-01T18:32:49+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? Yahoo Sports"
    }
   ]
  }
 ]
}
</input>