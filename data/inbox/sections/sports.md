Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "Premier League",
  "home": "Tottenham",
  "away": "Arsenal",
  "kickoff_utc": "2026-12-06T16:30:00Z"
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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Chelsea",
     "away": "Liverpool",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Bristol City",
     "away": "Swansea",
     "status": "FINISHED",
     "score": "2-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Middlesbrough",
     "away": "Derby County",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Watford",
     "away": "Millwall",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Bolton",
     "away": "Blackburn",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T13:00:00Z",
     "home": "Santander",
     "away": "Deportivo",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T14:00:00Z",
     "home": "Monza",
     "away": "Como 1907",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Augsburg",
     "away": "1. FC Köln",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Union Berlin",
     "away": "HSV",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Freiburg",
     "away": "Hoffenheim",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Leverkusen",
     "away": "M'gladbach",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "RB Leipzig",
     "away": "Mainz",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Bournemouth",
     "away": "Hull City",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Norwich",
     "away": "Wrexham",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Leeds United",
     "away": "Ipswich Town",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Stoke",
     "away": "QPR",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Southampton",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Portsmouth",
     "away": "West Brom",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Aston Villa",
     "away": "Crystal Palace",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Charlton",
     "away": "Birmingham",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Cardiff",
     "away": "Lincoln City",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T15:15:00Z",
     "home": "Rayo Vallecano",
     "away": "Levante",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "Willem II",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "CD Nacional",
     "away": "SL Benfica",
     "status": "FINISHED",
     "score": "0-4"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T16:15:00Z",
     "home": "Lille",
     "away": "Auxerre",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T16:35:00Z",
     "home": "Man United",
     "away": "Coventry City",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T17:00:00Z",
     "home": "Frosinone",
     "away": "Inter",
     "status": "FINISHED",
     "score": "4-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Nottingham",
     "away": "Brighton Hove",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Villarreal",
     "away": "Real Sociedad",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Frankfurt",
     "away": "Bremen",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T17:45:00Z",
     "home": "Sparta",
     "away": "NEC",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T18:00:00Z",
     "home": "Santa Clara",
     "away": "Porto",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T19:00:00Z",
     "home": "AZ",
     "away": "PSV",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Strasbourg",
     "away": "Lorient",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "RC Lens",
     "away": "Le Havre",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Napoli",
     "away": "Lecce",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Monaco",
     "away": "Angers SCO",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Paris FC",
     "away": "Le Mans",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Sittard",
     "away": "Zwolle",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Brentford",
     "away": "Man City",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Barça",
     "away": "Celta",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T20:30:00Z",
     "home": "Braga",
     "away": "Arouca",
     "status": "FINISHED",
     "score": "3-2"
    }
   ],
   "today": [
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T11:15:00Z",
     "home": "Heerenveen",
     "away": "Cambuur",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T11:30:00Z",
     "home": "Genoa",
     "away": "Torino",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-06T12:00:00Z",
     "home": "Burnley",
     "away": "Preston NE",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T13:00:00Z",
     "home": "Osasuna",
     "away": "Elche",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Ajax",
     "away": "Utrecht",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Go Ahead",
     "away": "Twente",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Troyes",
     "away": "Olympique Lyon",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Newcastle",
     "away": "Sunderland",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Everton",
     "away": "Fulham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Lazio",
     "away": "Atalanta",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T14:30:00Z",
     "home": "Schalke",
     "away": "Dortmund",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T15:15:00Z",
     "home": "Athletic",
     "away": "Real Madrid",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Rio Ave",
     "away": "Casa Pia",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Amadora",
     "away": "Gil Vicente",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T15:45:00Z",
     "home": "Den Haag",
     "away": "Excelsior",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Brest",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Elversberg",
     "away": "Stuttgart",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Tottenham",
     "away": "Arsenal",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T17:00:00Z",
     "home": "Juventus",
     "away": "Udinese",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T17:30:00Z",
     "home": "Getafe",
     "away": "Valencia",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T18:00:00Z",
     "home": "Estoril Praia",
     "away": "Vitória SC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Milan",
     "away": "Parma",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Marseille",
     "away": "Nice",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T20:00:00Z",
     "home": "Atleti",
     "away": "Real Betis",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T20:30:00Z",
     "home": "Famalicão",
     "away": "Acad. Viseu",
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
     "played": 14,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 14,
     "pts": 25,
     "gd": 6
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 14,
     "pts": 24,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 14,
     "pts": 23,
     "gd": 7
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 14,
     "pts": 22,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 16,
     "pts": 45,
     "gd": 44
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
     "played": 16,
     "pts": 22,
     "gd": -8
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Bayern",
     "played": 12,
     "pts": 26,
     "gd": 21
    },
    {
     "pos": 2,
     "team": "Leverkusen",
     "played": 12,
     "pts": 25,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Freiburg",
     "played": 12,
     "pts": 24,
     "gd": 11
    },
    {
     "pos": 4,
     "team": "Dortmund",
     "played": 11,
     "pts": 24,
     "gd": 9
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 12,
     "pts": 22,
     "gd": 16
    },
    {
     "pos": 6,
     "team": "Bremen",
     "played": 12,
     "pts": 19,
     "gd": 5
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
     "played": 14,
     "pts": 33,
     "gd": 28
    },
    {
     "pos": 3,
     "team": "Inter",
     "played": 14,
     "pts": 33,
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
     "played": 14,
     "pts": 29,
     "gd": 11
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 14,
     "pts": 24,
     "gd": 8
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 13,
     "pts": 32,
     "gd": 17
    },
    {
     "pos": 2,
     "team": "Paris FC",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Monaco",
     "played": 13,
     "pts": 23,
     "gd": 5
    },
    {
     "pos": 4,
     "team": "Lille",
     "played": 13,
     "pts": 22,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Marseille",
     "played": 12,
     "pts": 21,
     "gd": 9
    },
    {
     "pos": 6,
     "team": "Brest",
     "played": 12,
     "pts": 21,
     "gd": 8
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
      "status": "FINISHED",
      "score": "4-1"
     }
    ],
    "upcoming": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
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
    "away": "Boston Celtics",
    "score": "103-117",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Memphis Grizzlies",
    "score": "23-19",
    "status": "2nd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Houston Rockets",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-06T20:30:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-06T22:00:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-06T23:00:00Z"
   },
   {
    "home": "New York Knicks",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-06T23:00:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-07T00:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-07T00:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-07T02:00:00Z"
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
     "title": "Barrow through to FA Cup third round after dramatic penalty shoot-out",
     "published": "2026-12-06T00:41:29+00:00",
     "summary": "Innes Cameron scores the decisive penalty as Barrow become the first non-league side into the FA Cup third round after a dramatic win over National League rivals Kidderminster Harriers."
    },
    {
     "ref": "bbc_football#1",
     "title": "Did protest delay help Man Utd 'play angry' against Coventry?",
     "published": "2026-12-05T23:55:17+00:00",
     "summary": "Match of the Day's Joe Hart and Jermain Defoe discuss how Manchester United \"played angry\" in their 3-1 win over Coventry City, delayed after a protest at United Carrington training ground."
    },
    {
     "ref": "bbc_football#2",
     "title": "How Villa's young subs turned Palace game around",
     "published": "2026-12-05T23:55:12+00:00",
     "summary": "Match of the Day's Jermain Defoe and Joe Hart discuss the contrasting emotions for Crystal Palace and Aston Villa after their thrilling 3-3 draw at Villa Park"
    },
    {
     "ref": "bbc_football#3",
     "title": "'Main man' Calvert-Lewin finding his 'sweet spot'",
     "published": "2026-12-05T23:54:53+00:00",
     "summary": "Match of the Day's Jermain Defoe discusses the resurgence of Dominic Calvert-Lewin after the Leeds United striker scored twice in his side's 2-1 win over Ipswich Town."
    },
    {
     "ref": "bbc_football#4",
     "title": "The lowest-quality title race in years? Man City and Co stumble again",
     "published": "2026-12-05T23:50:16+00:00",
     "summary": "Brentford 1-1 Man City: Premier League title chasing pack continue to falter"
    },
    {
     "ref": "bbc_football#5",
     "title": "'No other team has our spirit' - Andrews on Man City draw",
     "published": "2026-12-05T23:21:46+00:00",
     "summary": "Brentford manager Keith Andrews believes his side showed a \"never say die\" attitude after a late equaliser earned them a point at home against Manchester City."
    },
    {
     "ref": "bbc_football#6",
     "title": "Leyton Orient through to third round after shootout win against Port Vale",
     "published": "2026-12-05T23:04:03+00:00",
     "summary": "Leyton Orient fight back from two goals down in normal time to book their place in the FA Cup third round with a thrilling penalty shootout win over Port Vale."
    },
    {
     "ref": "bbc_football#7",
     "title": "Chaos, confusion and a game that nearly didn't happen",
     "published": "2026-12-05T22:58:35+00:00",
     "summary": "Manchester United's players were stuck on buses for three-and-a-half hours during a fan protest that almost caused their Premier League match against Coventry to be called off."
    },
    {
     "ref": "bbc_football#8",
     "title": "Forest and Brighton both miss chances in goalless draw",
     "published": "2026-12-05T22:46:33+00:00",
     "summary": "Nottingham Forest and Brighton pick up a point each after a goalless draw at the City Ground in the Premier League."
    },
    {
     "ref": "bbc_football#9",
     "title": "Calvert-Lewin double sees Leeds overcome Ipswich",
     "published": "2026-12-05T22:46:16+00:00",
     "summary": "Dominic Calvert-Lewin scores twice including an added-time winner as Leeds beat Ipswich 2-1 at Elland Road."
    },
    {
     "ref": "bbc_football#10",
     "title": "Hull end Bournemouth's unbeaten run with ruthless away victory",
     "published": "2026-12-05T22:45:46+00:00",
     "summary": "Hull end Bournemouth's 12-game unbeaten run with a goal in each half to win 2-0 at the Vitality Stadium."
    },
    {
     "ref": "bbc_football#11",
     "title": "Villa fight back from three goals down to earn draw against Palace",
     "published": "2026-12-05T22:45:26+00:00",
     "summary": "Aston Villa produce a stunning recovery from 3-0 down with 11 minutes left to salvage a point against Crystal Palace."
    },
    {
     "ref": "bbc_football#12",
     "title": "Chelsea impress in victory over 10-man Liverpool",
     "published": "2026-12-05T22:45:10+00:00",
     "summary": "Chelsea register successive Premier League wins for the first time since mid-October after cruising to a 3-0 win over 10-man Liverpool at Stamford Bridge."
    },
    {
     "ref": "bbc_football#13",
     "title": "Brentford's Igor Thiago snatches late equaliser against Man City",
     "published": "2026-12-05T22:39:11+00:00",
     "summary": "A 88th-minute equaliser from Brentford striker Igor Thiago prevents Manchester City from moving within a point of Premier League leaders Arsenal."
    },
    {
     "ref": "bbc_football#14",
     "title": "Man Utd claim first win under Pochettino against Coventry",
     "published": "2026-12-05T22:31:04+00:00",
     "summary": "Manchester United secure their first Premier League win since August with a decisive 3-1 win against Coventry. Kick-off was delayed by 95 minutes due to an earlier fan protest."
    },
    {
     "ref": "bbc_football#15",
     "title": "Anderson shines as Igor Thiago gets reward - player ratings for Brentford v Man City",
     "published": "2026-12-05T21:58:18+00:00",
     "summary": "How Brentford and Manchester City's players rated in their 1-1 Premier League draw."
    },
    {
     "ref": "bbc_football#16",
     "title": "Foden might leave Man City - Sunday's gossip",
     "published": "2026-12-05T21:55:54+00:00",
     "summary": "Phil Foden might leave Manchester City in January, AC Milan want Manchester United captain Bruno Fernandes, a number of Premier League clubs are keen on Jobe Bellingham, plus more."
    },
    {
     "ref": "bbc_football#17",
     "title": "Chesterfield ease past Cheltenham to progress in the FA Cup",
     "published": "2026-12-05T21:29:11+00:00",
     "summary": "Two goals from Josh Koroma help send Chesterfield into the third round of the FA Cup for the fourth time in six years as they swept aside Cheltenham Town."
    },
    {
     "ref": "bbc_football#18",
     "title": "13 goals, stunning comeback & late drama - a Loco game in Highlands",
     "published": "2026-12-05T21:06:23+00:00",
     "summary": "The Highland League delivers a thriller for the ages as Inverurie Locos hit back from 5-1 down to win a 13-goal thriller with Forres Mechanics."
    },
    {
     "ref": "bbc_football#19",
     "title": "13 goals, stunning comeback & late drama - a Loco game in Highlands",
     "published": "2026-12-05T21:06:23+00:00",
     "summary": "The Highland League delivers a thriller for the ages as Inverurie Locos hit back from 5-1 down to win a 13-goal thriller with Forres Mechanics."
    },
    {
     "ref": "bbc_football#20",
     "title": "England wrap up World Cup qualification",
     "published": "2026-12-05T20:54:00+00:00",
     "summary": "Katie Smith, Rachel Brown-Finnis & Vicki Sparks react as England qualify for World Cup."
    },
    {
     "ref": "bbc_football#21",
     "title": "'We've grafted for two years, we deserve this' - McCabe",
     "published": "2026-12-05T20:51:25+00:00",
     "summary": "Republic of Ireland captain Katie McCabe says \"it was amazing\" to lead the side out in front of a record crowd as they beat Poland to seal 2027 World Cup qualification."
    },
    {
     "ref": "bbc_football#22",
     "title": "'We've grafted for two years, we deserve this' - McCabe",
     "published": "2026-12-05T20:51:25+00:00",
     "summary": "Republic of Ireland captain Katie McCabe says \"it was amazing\" to lead the side out in front of a record crowd as they beat Poland to seal 2027 World Cup qualification."
    },
    {
     "ref": "bbc_football#23",
     "title": "Why latest Scotland heartache feels different for 'numb' Cuthbert",
     "published": "2026-12-05T20:45:30+00:00",
     "summary": "Scotland's latest play-off pain feels \"different\", according to a \"numb\" Erin Cuthbert, after hopes of reaching the 2027 Women's World Cup are ended by Sweden."
    },
    {
     "ref": "bbc_football#24",
     "title": "Why latest Scotland heartache feels different for 'numb' Cuthbert",
     "published": "2026-12-05T20:45:30+00:00",
     "summary": "Scotland's latest play-off pain feels \"different\", according to a \"numb\" Erin Cuthbert, after hopes of reaching the 2027 Women's World Cup are ended by Sweden."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 - Football.com",
     "published": "2026-12-06T01:43:14+00:00",
     "summary": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Crew Face Revolution in MLS Cup Conference Semifinal - Wisevoter",
     "published": "2026-12-06T00:24:00+00:00",
     "summary": "Crew Face Revolution in MLS Cup Conference Semifinal Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 - Football.com",
     "published": "2026-12-06T00:19:10+00:00",
     "summary": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot - YSscores",
     "published": "2026-12-05T21:46:54+00:00",
     "summary": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot YSscores"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Who Did Miami Lose To: Inter Miami eliminated by the Columbus Crew - El-Balad.com",
     "published": "2026-12-05T17:44:47+00:00",
     "summary": "Who Did Miami Lose To: Inter Miami eliminated by the Columbus Crew El-Balad.com"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Cremaschi: Serie A a dream, Parma fans' support and pressure both felt - 懂球帝",
     "published": "2026-12-05T17:35:00+00:00",
     "summary": "Cremaschi: Serie A a dream, Parma fans' support and pressure both felt 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Messi's net worth passes €1bn as Forbes details property, hotels and club buys - 懂球帝",
     "published": "2026-12-05T14:22:00+00:00",
     "summary": "Messi's net worth passes €1bn as Forbes details property, hotels and club buys 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-05T12:34:47+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Messi gives Inter Miami a 2-1 lead - ESPN",
     "published": "2026-12-05T10:41:39+00:00",
     "summary": "Messi gives Inter Miami a 2-1 lead ESPN"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi set to lose key ally: When will Rodrigo De Paul leave Inter Miami? - Diario AS",
     "published": "2026-12-05T06:51:43+00:00",
     "summary": "Lionel Messi set to lose key ally: When will Rodrigo De Paul leave Inter Miami? Diario AS"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Columbus Crew 1 - 0 Inter Miami (11/28) - Game Report - 365Scores",
     "published": "2026-12-05T05:35:10+00:00",
     "summary": "Columbus Crew 1 - 0 Inter Miami (11/28) - Game Report 365Scores"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami Eliminated by Columbus Crew as Messi's Final Years Slip Away - 懂球帝",
     "published": "2026-12-05T03:33:00+00:00",
     "summary": "Inter Miami Eliminated by Columbus Crew as Messi's Final Years Slip Away 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Berhalter backs Messi for historic third straight MLS MVP - 懂球帝",
     "published": "2026-12-05T03:33:00+00:00",
     "summary": "Berhalter backs Messi for historic third straight MLS MVP 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Mascherano in talks to coach Tigre in Argentina, per Fabián Godoy - 懂球帝",
     "published": "2026-12-05T03:03:00+00:00",
     "summary": "Mascherano in talks to coach Tigre in Argentina, per Fabián Godoy 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Rocco Ríos Novo Could Become Inter Miami’s Starting Goalkeeper as Dayne St. Clair’s Future Remains Uncertai... - Pasión Fútbol",
     "published": "2026-12-05T02:57:01+00:00",
     "summary": "Rocco Ríos Novo Could Become Inter Miami’s Starting Goalkeeper as Dayne St. Clair’s Future Remains Uncertai... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Neymar Reportedly Set to Renew With Santos, Ending Hopes of Reuniting With Lionel Messi at Inter Miami - Pasión Fútbol",
     "published": "2026-12-05T01:00:55+00:00",
     "summary": "Neymar Reportedly Set to Renew With Santos, Ending Hopes of Reuniting With Lionel Messi at Inter Miami Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "The race to 1,000 goals: how close are Messi and Cristiano Ronaldo? - LiveScore",
     "published": "2026-12-04T23:42:52+00:00",
     "summary": "The race to 1,000 goals: how close are Messi and Cristiano Ronaldo? LiveScore"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Sheringham: Beckham buying Manchester United would make him a club hero - Operativ Məlumat Mərkəzi",
     "published": "2026-12-04T23:23:30+00:00",
     "summary": "Sheringham: Beckham buying Manchester United would make him a club hero Operativ Məlumat Mərkəzi"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time - FOX One",
     "published": "2026-12-04T22:49:32+00:00",
     "summary": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time FOX One"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years - Hooligan Soccer",
     "published": "2026-12-04T22:45:00+00:00",
     "summary": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "New England Revolution vs. Columbus Crew: Preview, Stats & Odds - news.bet365.com",
     "published": "2026-12-04T21:26:46+00:00",
     "summary": "New England Revolution vs. Columbus Crew: Preview, Stats & Odds news.bet365.com"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format - WZTV",
     "published": "2026-12-04T21:26:42+00:00",
     "summary": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format WZTV"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "LAFC Close to Hiring Wilfried Nancy as Head Coach After His Successful MLS Return Beckons - Pasión Fútbol",
     "published": "2026-12-04T20:56:56+00:00",
     "summary": "LAFC Close to Hiring Wilfried Nancy as Head Coach After His Successful MLS Return Beckons Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format - WZTV",
     "published": "2026-12-04T20:56:29+00:00",
     "summary": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format WZTV"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind - Bolavip US",
     "published": "2026-12-04T20:24:06+00:00",
     "summary": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind Bolavip US"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija And Trail Blazers Face Grizzlies On Dec. 5 - FanDuel",
     "published": "2026-12-06T01:10:19+00:00",
     "summary": "Deni Avdija And Trail Blazers Face Grizzlies On Dec. 5 FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "The new-look Blazers are proving Deni Avdija is more than a regular star - Rip City Project",
     "published": "2026-12-06T01:00:00+00:00",
     "summary": "The new-look Blazers are proving Deni Avdija is more than a regular star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-05T22:42:34+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Ranks 10th on Kia MVP Ladder After 23.9-Point Start for Trail Blazers - 懂球帝",
     "published": "2026-12-05T21:02:00+00:00",
     "summary": "Deni Avdija Ranks 10th on Kia MVP Ladder After 23.9-Point Start for Trail Blazers 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija Makes NBA MVP List - Blazer's Edge",
     "published": "2026-12-05T20:39:41+00:00",
     "summary": "Deni Avdija Makes NBA MVP List Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel - 재경일보",
     "published": "2026-12-05T17:50:00+00:00",
     "summary": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel 재경일보"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time - Haaretz",
     "published": "2026-12-05T02:19:00+00:00",
     "summary": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Avdija getting higher usage with Portland injuries - NBC Sports",
     "published": "2026-12-04T19:06:36+00:00",
     "summary": "Avdija getting higher usage with Portland injuries NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers - Rip City Project",
     "published": "2026-12-04T18:30:36+00:00",
     "summary": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings - The Times of Israel",
     "published": "2026-12-04T17:43:00+00:00",
     "summary": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists - Yardbarker",
     "published": "2026-12-04T15:18:19+00:00",
     "summary": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists Yardbarker"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz - FantasyPros",
     "published": "2026-12-04T13:38:18+00:00",
     "summary": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win - Al Jazeera",
     "published": "2026-12-04T09:32:51+00:00",
     "summary": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win Al Jazeera"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 - PhilNews",
     "published": "2026-12-04T09:22:53+00:00",
     "summary": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 PhilNews"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Nets Assign Ben Saraf, Drake Powell, Joshua Jefferson to G League on Same Day - Yahoo Sports",
     "published": "2026-12-04T07:27:07+00:00",
     "summary": "Nets Assign Ben Saraf, Drake Powell, Joshua Jefferson to G League on Same Day Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz - KPTV",
     "published": "2026-12-04T07:16:00+00:00",
     "summary": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz KPTV"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 - 懂球帝",
     "published": "2026-12-04T06:51:00+00:00",
     "summary": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah - Livemint",
     "published": "2026-12-04T06:47:14+00:00",
     "summary": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah Livemint"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz - NBA.com",
     "published": "2026-12-04T06:08:08+00:00",
     "summary": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija turns in 27/8/10 line vs. Utah - NBC Sports",
     "published": "2026-12-04T06:00:00+00:00",
     "summary": "Deni Avdija turns in 27/8/10 line vs. Utah NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit - www.razonysaber.com",
     "published": "2026-12-04T05:56:52+00:00",
     "summary": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-04T05:49:23+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-04T05:48:40+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Trail Blazers' Deni Avdija: Sniffs triple-double in win - CBS Sports",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Trail Blazers' Deni Avdija: Sniffs triple-double in win CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija News: Sniffs triple-double in win - RotoWire",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Deni Avdija News: Sniffs triple-double in win RotoWire"
    }
   ]
  }
 ]
}
</input>