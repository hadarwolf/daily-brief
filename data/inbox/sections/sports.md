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
     "score": "0-0"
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
     "score": "0-0"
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
     "score": "0-0"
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
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Paranaense",
     "away": "São Paulo",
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
    "score": "18-21",
    "status": "1st Qtr"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Denver Nuggets",
    "score": "34-27",
    "status": "1st Qtr"
   },
   {
    "home": "Boston Celtics",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-03T00:30:00Z"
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
     "title": "Murphy praises 'phenomenal' Haaland after he reaches 100 home goals for City",
     "published": "2026-12-03T00:26:35+00:00",
     "summary": "Match of the Day's Kelly Cates, Danny Murphy and Ashley Williams call Erling Haaland \"devastating\", highlighting his discipline as a striker and his effectiveness in front of goal."
    },
    {
     "ref": "bbc_football#1",
     "title": "Pochettino makes worst Man Utd start for 105 years - next, a 'must-win' game",
     "published": "2026-12-03T00:16:50+00:00",
     "summary": "Mauricio Pochettino has made the worst start of any new Man Utd boss for 105 years - and they have a \"massive\" match next."
    },
    {
     "ref": "bbc_football#2",
     "title": "Real Madrid thrash Real Sociedad to keep pressure on Barcelona",
     "published": "2026-12-03T00:14:42+00:00",
     "summary": "Lamine Yamal scores one and wins a penalty to help Barcelona beat Atletico Madrid 2-1 in La Liga, keeping them six points clear at the top of the table."
    },
    {
     "ref": "bbc_football#3",
     "title": "Yamal stars as Barcelona beat Atletico to stay six points clear",
     "published": "2026-12-03T00:07:20+00:00",
     "summary": "Lamine Yamal scores one and wins a penalty to help Barcelona beat Atletico Madrid 2-1 in La Liga, keeping them six points clear at the top of the table."
    },
    {
     "ref": "bbc_football#4",
     "title": "Football Daily",
     "published": "2026-12-03T00:05:00+00:00",
     "summary": "Reaction as Chelsea strike late to beat Palace, and Man Utd are beaten at Newcastle."
    },
    {
     "ref": "bbc_football#5",
     "title": "Did Szoboszlai keep the ball in play for Liverpool's opening goal?",
     "published": "2026-12-02T23:59:19+00:00",
     "summary": "Danny Murphy talking on if Dominik Szoboszlai keep the ball in play just before Liverpool opened the scoring against Sunderland on Match of the Day."
    },
    {
     "ref": "bbc_football#6",
     "title": "Are Man Utd genuinely one of the worst three teams in the league?",
     "published": "2026-12-02T23:59:13+00:00",
     "summary": "Match of the Day's Kelly Cates, Danny Murphy and Ashley Williams discuss Man Utd's terrible start to the season, their poor defending against Newcastle and whether or not they are genuine relegation candidates."
    },
    {
     "ref": "bbc_football#7",
     "title": "Barcola finally 'arrives' for Liverpool - but Sunderland fury at opener",
     "published": "2026-12-02T23:58:36+00:00",
     "summary": "Bradley Barcola is Liverpool's hero with last-gasp winner against Sunderland - but are the Black Cats right to be upset with the Reds' opening goal?"
    },
    {
     "ref": "bbc_football#8",
     "title": "'We have to keep believing' - Pochettino urges Man Utd to 'stay strong'",
     "published": "2026-12-02T23:38:25+00:00",
     "summary": "Manchester United manager Mauricio Pochettino says his team must \"keep believing\" after losing 2-1 at Newcastle United, leaving the club 19th in the Premier League table."
    },
    {
     "ref": "bbc_football#9",
     "title": "'It's what we needed' - Alonso praises Chelsea spirit after victory",
     "published": "2026-12-02T23:21:59+00:00",
     "summary": "Xabi Alonso reacts to Chelsea's dramatic late win against Crystal Palace at Stamford Bridge in the Premier League."
    },
    {
     "ref": "bbc_football#10",
     "title": "Estevao's escape act drags Chelsea manager Alonso back from crisis point",
     "published": "2026-12-02T23:13:46+00:00",
     "summary": "Chelsea manager Xabi Alonso is pulled back from crisis point by a late win against Crystal Palace - but he still needs improvement says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#11",
     "title": "Bournemouth's 11-game winning streak ends against Brighton",
     "published": "2026-12-02T23:09:51+00:00",
     "summary": "Bournemouth misses the chance to move into the Premier League top four as their 11-game winning streak in all competitions is ended by a goalless draw at home against Brighton."
    },
    {
     "ref": "bbc_football#12",
     "title": "Maresca finds solution to Fernandez problem as Man City's £125m man shines",
     "published": "2026-12-02T23:05:43+00:00",
     "summary": "Enzo Maresca's decision to drop mercurial midfielder Rayan Cherki from the starting line-up for Sunday's controversial Premier League draw at champions Arsenal felt like a seismic moment in his managerial reign at Manchester City as Enzo Fernandez's talents have come to the fore."
    },
    {
     "ref": "bbc_football#13",
     "title": "Teenager Madjo scores winner as Villa come from behind to beat Everton",
     "published": "2026-12-02T23:00:02+00:00",
     "summary": "Teenage substitute Brian Madjo earns Aston Villa a first win in eight games with a goal 54 seconds after coming on against Everton."
    },
    {
     "ref": "bbc_football#14",
     "title": "Iraola hails 'big moment' for match-winner Barcola",
     "published": "2026-12-02T22:46:46+00:00",
     "summary": "Liverpool head coach Andoni Iraola says Bradley Barcola's injury-time winner against Sunderland is a \"big moment\" for the player, as he opens his Premier League account."
    },
    {
     "ref": "bbc_football#15",
     "title": "Man Utd woes continue with defeat at Newcastle",
     "published": "2026-12-02T22:43:32+00:00",
     "summary": "Manchester United's dreadful start to the season continues as they lose at Newcastle to leave new boss Mauricio Pochettino winless and his side three points adrift of a position of safety."
    },
    {
     "ref": "bbc_football#16",
     "title": "Arsenal drop points at Brentford after late Ouattara strike",
     "published": "2026-12-02T22:38:37+00:00",
     "summary": "Arsenal dropped points for the third Premier League match in a row as Dango Ouattara struck an 88th-minute equaliser to rescue a late point for Brentford."
    },
    {
     "ref": "bbc_football#17",
     "title": "McBurnie scores again as Hull come from behind to draw with Forest",
     "published": "2026-12-02T22:31:35+00:00",
     "summary": "Hull go three unbeaten as they share the spoils with a Nottingham Forest side that are struggling to put together results, as Oli McBurnie's penalty deep in first half stoppage time cancels out Ryan Yates' goal."
    },
    {
     "ref": "bbc_football#18",
     "title": "Barcola's stoppage-time winner sinks spirited Sunderland",
     "published": "2026-12-02T22:31:31+00:00",
     "summary": "Bradley Barcola scores his first Premier League goal to snatch a dramatic late win for Liverpool which heaps more woe on struggling Sunderland."
    },
    {
     "ref": "bbc_football#19",
     "title": "Man City end winless run with victory over Leeds",
     "published": "2026-12-02T22:31:27+00:00",
     "summary": "Erling Haaland moves up to second on Manchester City's all-time goalscoring list after helping his side return to winning ways with victory over Leeds United."
    },
    {
     "ref": "bbc_football#20",
     "title": "Heartbreak for Palace as Chelsea end losing streak in dramatic fashion",
     "published": "2026-12-02T22:31:21+00:00",
     "summary": "Chelsea strike twice in stoppage time to secure a dramatic victory just as Crystal Palace stood on their brink of their first Premier League win under new manager Thomas Frank."
    },
    {
     "ref": "bbc_football#21",
     "title": "Innocent Bellingham 'in prison' after losing appeal - Mourinho",
     "published": "2026-12-02T22:27:57+00:00",
     "summary": "Real Madrid boss Jose Mourinho says Jude Bellingham \"was in prison\" as he served a one-match ban for his side's 4-0 win at Real Sociedad on Wednesday."
    },
    {
     "ref": "bbc_football#22",
     "title": "Actor Jackman 'on verge of Norwich investment'",
     "published": "2026-12-02T21:12:25+00:00",
     "summary": "The Greatest Showman star has been a keen supporter of the Championship side since he was a boy."
    },
    {
     "ref": "bbc_football#23",
     "title": "Liverpool offer Mac Allister new deal - Thursday's gossip",
     "published": "2026-12-02T20:16:50+00:00",
     "summary": "Liverpool offer Alexis Mac Allister a new deal, AC Milan are ready to make a bid for Real Madrid's Endrick, plus more."
    },
    {
     "ref": "bbc_football#24",
     "title": "Ronaldo 'nervous' when son joined Al-Nassr training",
     "published": "2026-12-02T20:15:30+00:00",
     "summary": "Al-Nassr coach Ange Postecoglou says Cristiano Ronaldo was \"a bit nervous\" as his eldest son trained with the club's first team this week."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Major League Soccer - Goal.com",
     "published": "2026-12-02T22:39:02+00:00",
     "summary": "Major League Soccer Goal.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami Opens Champions Cup Play Feb. 2 - Wisevoter",
     "published": "2026-12-02T18:22:25+00:00",
     "summary": "Inter Miami Opens Champions Cup Play Feb. 2 Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back - Inter Miami CF",
     "published": "2026-12-02T17:35:28+00:00",
     "summary": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami and Lionel Messi hit with first major problem of 2027 - Diario AS",
     "published": "2026-12-02T17:30:04+00:00",
     "summary": "Inter Miami and Lionel Messi hit with first major problem of 2027 Diario AS"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF vs SJ Earthquakes: team comparison - 懂球帝",
     "published": "2026-12-02T16:28:05+00:00",
     "summary": "Inter Miami CF vs SJ Earthquakes: team comparison 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Ghana’s Maxwell Woledzi named in MLS Best XI alongside Lionel Messi - Citi Sports Online",
     "published": "2026-12-02T16:20:59+00:00",
     "summary": "Ghana’s Maxwell Woledzi named in MLS Best XI alongside Lionel Messi Citi Sports Online"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF Academy Set to Compete at MLS NEXT Fest 2026 - Inter Miami CF",
     "published": "2026-12-02T16:15:25+00:00",
     "summary": "Inter Miami CF Academy Set to Compete at MLS NEXT Fest 2026 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "MLS Best XI 2026: The Eastern Conference steals the spotlight as the league’s biggest stars earn recognitio... - Pasión Fútbol",
     "published": "2026-12-02T16:15:00+00:00",
     "summary": "MLS Best XI 2026: The Eastern Conference steals the spotlight as the league’s biggest stars earn recognitio... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "U.S. Soccer Federation To Honor USMNT Legend Jozy Altidore Ahead Of USA-Jamaica On Dec. 13 At Inter Miami CF Stadium In Fort Lauderdale, Fla. - US Soccer",
     "published": "2026-12-02T15:57:41+00:00",
     "summary": "U.S. Soccer Federation To Honor USMNT Legend Jozy Altidore Ahead Of USA-Jamaica On Dec. 13 At Inter Miami CF Stadium In Fort Lauderdale, Fla. US Soccer"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Messi named to MLS Best XI for third consecutive season - Latest news from Azerbaijan",
     "published": "2026-12-02T15:30:30+00:00",
     "summary": "Messi named to MLS Best XI for third consecutive season Latest news from Azerbaijan"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi named to MLS Best XI for 3rd consecutive season - Anadolu Ajansı",
     "published": "2026-12-02T15:23:40+00:00",
     "summary": "Lionel Messi named to MLS Best XI for 3rd consecutive season Anadolu Ajansı"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi earns third straight MLS Best XI selection alongside Antoine Griezmann - Plataforma Media",
     "published": "2026-12-02T14:55:35+00:00",
     "summary": "Lionel Messi earns third straight MLS Best XI selection alongside Antoine Griezmann Plataforma Media"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Highlights Inter Miami CF vs Montreal Impact: Inter Miami CF 7-1 Montreal Impact, goals and key moments | All Football - 懂球帝",
     "published": "2026-12-02T14:21:22+00:00",
     "summary": "Highlights Inter Miami CF vs Montreal Impact: Inter Miami CF 7-1 Montreal Impact, goals and key moments | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Messi named in MLS Best XI for third consecutive year - Daily Observer",
     "published": "2026-12-02T13:01:42+00:00",
     "summary": "Messi named in MLS Best XI for third consecutive year Daily Observer"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi joins MLS immortals with third consecutive Best XI selection despite Inter Miami playoff heartbreak - Goal.com",
     "published": "2026-12-02T11:41:39+00:00",
     "summary": "Lionel Messi joins MLS immortals with third consecutive Best XI selection despite Inter Miami playoff heartbreak Goal.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "South Florida 2027 CFO Awards Honorees Announced - Hoodline",
     "published": "2026-12-02T11:19:59+00:00",
     "summary": "South Florida 2027 CFO Awards Honorees Announced Hoodline"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi named in 2026 MLS Best XI for third consecutive year - ESPN",
     "published": "2026-12-02T09:45:00+00:00",
     "summary": "Lionel Messi named in 2026 MLS Best XI for third consecutive year ESPN"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - Ammon News",
     "published": "2026-12-02T09:38:35+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI Ammon News"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-12-02T08:44:41+00:00",
     "summary": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Miami vs. Columbus (3 Dec, 2026) Canceled - ESPN India",
     "published": "2026-12-02T06:58:08+00:00",
     "summary": "Miami vs. Columbus (3 Dec, 2026) Canceled ESPN India"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-12-02T06:43:47+00:00",
     "summary": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances - VAVEL.com",
     "published": "2026-12-02T06:20:26+00:00",
     "summary": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances VAVEL.com"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF 2026 Squad - ESPN",
     "published": "2026-12-02T05:07:34+00:00",
     "summary": "Inter Miami CF 2026 Squad ESPN"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami's Lionel Messi leads 2026 MLS Best XI - Barta 24",
     "published": "2026-12-02T04:34:59+00:00",
     "summary": "Inter Miami's Lionel Messi leads 2026 MLS Best XI Barta 24"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami Reportedly Set to Reject Matías Galarza Buy Option After Evaluating His First Season - Pasión Fútbol",
     "published": "2026-12-02T01:00:16+00:00",
     "summary": "Inter Miami Reportedly Set to Reject Matías Galarza Buy Option After Evaluating His First Season Pasión Fútbol"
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
     "title": "Should I Trade Deni Avdija for Isaiah Evans? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-02T07:20:19+00:00",
     "summary": "Should I Trade Deni Avdija for Isaiah Evans? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija with the great assist!, 12/01/2026 - Yahoo Sports",
     "published": "2026-12-02T06:44:30+00:00",
     "summary": "Deni Avdija with the great assist!, 12/01/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Should I Trade Ben Saraf for Isaiah Hartenstein? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-02T04:04:40+00:00",
     "summary": "Should I Trade Ben Saraf for Isaiah Hartenstein? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija (thigh) upgraded to available Tuesday - NBC Sports",
     "published": "2026-12-02T02:46:51+00:00",
     "summary": "Deni Avdija (thigh) upgraded to available Tuesday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija (thigh) available Tuesday - FantasyPros",
     "published": "2026-12-02T02:43:00+00:00",
     "summary": "Deni Avdija (thigh) available Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball - RotoBaller",
     "published": "2026-12-02T02:39:24+00:00",
     "summary": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball RotoBaller"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed - BasketNews.com",
     "published": "2026-12-02T02:22:00+00:00",
     "summary": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers' Deni Avdija: Available versus Minnesota - CBS Sports",
     "published": "2026-12-02T02:19:41+00:00",
     "summary": "Trail Blazers' Deni Avdija: Available versus Minnesota CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija News: Available versus Minnesota - RotoWire",
     "published": "2026-12-02T02:19:41+00:00",
     "summary": "Deni Avdija News: Available versus Minnesota RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Should I Trade Ben Saraf for Marvin Bagley III? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-02T02:08:34+00:00",
     "summary": "Should I Trade Ben Saraf for Marvin Bagley III? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija’s Star Continues to Rise Nationally - Blazer's Edge",
     "published": "2026-12-01T20:50:51+00:00",
     "summary": "Deni Avdija’s Star Continues to Rise Nationally Blazer's Edge"
    }
   ]
  }
 ]
}
</input>