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
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Bolton",
     "away": "Blackburn",
     "status": "FINISHED",
     "score": "3-1"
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
     "home": "RB Leipzig",
     "away": "Mainz",
     "status": "FINISHED",
     "score": "1-3"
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
     "home": "Augsburg",
     "away": "1. FC Köln",
     "status": "FINISHED",
     "score": "2-0"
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
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T15:15:00Z",
     "home": "Rayo Vallecano",
     "away": "Levante",
     "status": "FINISHED",
     "score": "2-1"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "Willem II",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "1-0"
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
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Frankfurt",
     "away": "Bremen",
     "status": "FINISHED",
     "score": "2-1"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Sittard",
     "away": "Zwolle",
     "status": "FINISHED",
     "score": "0-0"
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
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T11:30:00Z",
     "home": "Genoa",
     "away": "Torino",
     "status": "IN_PLAY",
     "score": "0-0"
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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Lazio",
     "away": "Atalanta",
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
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Troyes",
     "away": "Olympique Lyon",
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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Tottenham",
     "away": "Arsenal",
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
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Marseille",
     "away": "Nice",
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
    "score": "88-102",
    "status": "Final"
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
     "title": "What does missing World Cup mean for women's football in Scotland?",
     "published": "2026-12-06T11:31:32+00:00",
     "summary": "Amy Canavan explores the ramifications as a campaign full of promise ends in familiar frustration, with Scotland missing out on a place at the Women's World Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "Who has qualified for 2027 Women's World Cup?",
     "published": "2026-12-06T09:32:50+00:00",
     "summary": "BBC Sport breaks down the teams that have made it to the 2027 Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#2",
     "title": "Who has qualified for 2027 Women's World Cup?",
     "published": "2026-12-06T09:32:50+00:00",
     "summary": "BBC Sport breaks down the teams that have made it to the 2027 Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#3",
     "title": "Celtic not considering Hassan sale - gossip",
     "published": "2026-12-06T09:11:39+00:00",
     "summary": "Celtic are not ready to write off summer signing, while Barcelona exit for Rangers-linked teenager seems unlikely."
    },
    {
     "ref": "bbc_football#4",
     "title": "Plymouth Parkway - a Middle East takeover without the millions",
     "published": "2026-12-06T08:35:58+00:00",
     "summary": "Plymouth Parkway's Kuwaiti owner Muizz Mirza tells BBC Sport why he feels his model for the club will bring success."
    },
    {
     "ref": "bbc_football#5",
     "title": "Wales feel the pain at someone else's party",
     "published": "2026-12-06T08:22:02+00:00",
     "summary": "Two years after making history in Dublin, Wales are back facing the pain of missing out after a Women's World Cup play-off thrashing in Norway."
    },
    {
     "ref": "bbc_football#6",
     "title": "Wales feel the pain at someone else's party",
     "published": "2026-12-06T08:22:02+00:00",
     "summary": "Two years after making history in Dublin, Wales are back facing the pain of missing out after a Women's World Cup play-off thrashing in Norway."
    },
    {
     "ref": "bbc_football#7",
     "title": "How Republic of Ireland went from 'getting it wrong' to World Cup",
     "published": "2026-12-06T08:16:02+00:00",
     "summary": "Republic of Ireland manager Carla Ward and captain Katie McCabe reflect on leading the Irish to a second successive World Cup after a 3-0 aggregate win against Poland in their play-off."
    },
    {
     "ref": "bbc_football#8",
     "title": "How Republic of Ireland went from 'getting it wrong' to World Cup",
     "published": "2026-12-06T08:16:02+00:00",
     "summary": "Republic of Ireland manager Carla Ward and captain Katie McCabe reflect on leading the Irish to a second successive World Cup after a 3-0 aggregate win against Poland in their play-off."
    },
    {
     "ref": "bbc_football#9",
     "title": "How Kinsky became Tottenham's 'warrior' goalkeeper",
     "published": "2026-12-06T07:45:34+00:00",
     "summary": "As he prepares to face Arsenal in the north London derby, Tottenham goalkeeper Antonin Kinsky is looking forward - not back - after putting the lowest moment of his career behind him."
    },
    {
     "ref": "bbc_football#10",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-06T06:57:35+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#11",
     "title": "Why Euro 2028 draw is so complicated - and what it means for the co-hosts",
     "published": "2026-12-06T06:23:39+00:00",
     "summary": "The Euro 2028 qualifying draw takes place on Sunday - and it promises to be one of the most complicated there has ever been."
    },
    {
     "ref": "bbc_football#12",
     "title": "Why Euro 2028 draw is so complicated - and what it means for the co-hosts",
     "published": "2026-12-06T06:23:39+00:00",
     "summary": "The Euro 2028 qualifying draw takes place on Sunday - and it promises to be one of the most complicated there has ever been."
    },
    {
     "ref": "bbc_football#13",
     "title": "Barrow through to FA Cup third round after dramatic penalty shoot-out",
     "published": "2026-12-06T00:41:29+00:00",
     "summary": "Innes Cameron scores the decisive penalty as Barrow become the first non-league side into the FA Cup third round after a dramatic win over National League rivals Kidderminster Harriers."
    },
    {
     "ref": "bbc_football#14",
     "title": "Did protest delay help Man Utd 'play angry' against Coventry?",
     "published": "2026-12-05T23:55:17+00:00",
     "summary": "Match of the Day's Joe Hart and Jermain Defoe discuss how Manchester United \"played angry\" in their 3-1 win over Coventry City, delayed after a protest at United Carrington training ground."
    },
    {
     "ref": "bbc_football#15",
     "title": "How Villa's young subs turned Palace game around",
     "published": "2026-12-05T23:55:12+00:00",
     "summary": "Match of the Day's Jermain Defoe and Joe Hart discuss the contrasting emotions for Crystal Palace and Aston Villa after their thrilling 3-3 draw at Villa Park"
    },
    {
     "ref": "bbc_football#16",
     "title": "'Main man' Calvert-Lewin finding his 'sweet spot'",
     "published": "2026-12-05T23:54:53+00:00",
     "summary": "Match of the Day's Jermain Defoe discusses the resurgence of Dominic Calvert-Lewin after the Leeds United striker scored twice in his side's 2-1 win over Ipswich Town."
    },
    {
     "ref": "bbc_football#17",
     "title": "The lowest-quality title race in years? Man City and Co stumble again",
     "published": "2026-12-05T23:50:16+00:00",
     "summary": "Brentford 1-1 Man City: Premier League title chasing pack continue to falter"
    },
    {
     "ref": "bbc_football#18",
     "title": "'No other team has our spirit' - Andrews on Man City draw",
     "published": "2026-12-05T23:21:46+00:00",
     "summary": "Brentford manager Keith Andrews believes his side showed a \"never say die\" attitude after a late equaliser earned them a point at home against Manchester City."
    },
    {
     "ref": "bbc_football#19",
     "title": "Leyton Orient through to third round after shootout win against Port Vale",
     "published": "2026-12-05T23:04:03+00:00",
     "summary": "Leyton Orient fight back from two goals down in normal time to book their place in the FA Cup third round with a thrilling penalty shootout win over Port Vale."
    },
    {
     "ref": "bbc_football#20",
     "title": "Chaos, confusion and a game that nearly didn't happen",
     "published": "2026-12-05T22:58:35+00:00",
     "summary": "Manchester United's players were stuck on buses for three-and-a-half hours during a fan protest that almost caused their Premier League match against Coventry to be called off."
    },
    {
     "ref": "bbc_football#21",
     "title": "Forest and Brighton both miss chances in goalless draw",
     "published": "2026-12-05T22:46:33+00:00",
     "summary": "Nottingham Forest and Brighton pick up a point each after a goalless draw at the City Ground in the Premier League."
    },
    {
     "ref": "bbc_football#22",
     "title": "Calvert-Lewin double sees Leeds overcome Ipswich",
     "published": "2026-12-05T22:46:16+00:00",
     "summary": "Dominic Calvert-Lewin scores twice including an added-time winner as Leeds beat Ipswich 2-1 at Elland Road."
    },
    {
     "ref": "bbc_football#23",
     "title": "Hull end Bournemouth's unbeaten run with ruthless away victory",
     "published": "2026-12-05T22:45:46+00:00",
     "summary": "Hull end Bournemouth's 12-game unbeaten run with a goal in each half to win 2-0 at the Vitality Stadium."
    },
    {
     "ref": "bbc_football#24",
     "title": "Villa fight back from three goals down to earn draw against Palace",
     "published": "2026-12-05T22:45:26+00:00",
     "summary": "Aston Villa produce a stunning recovery from 3-0 down with 11 minutes left to salvage a point against Crystal Palace."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Klay Thompson's impressive journey up the NBA's 3-point list",
     "published": "2026-12-06T06:24:45+00:00",
     "summary": "The most dangerous off-ball shooter in NBA history just passed Ray Allen for third on the all-time 3s list."
    },
    {
     "ref": "espn_nba#1",
     "title": "NBA Cup: Quarterfinal takeaways, updates and more",
     "published": "2026-12-06T05:58:45+00:00",
     "summary": "Here's everything you need to know about the fourth annual in-season tournament, including which teams are headed to the quarterfinals."
    },
    {
     "ref": "espn_nba#2",
     "title": "Tatum, rounding into form, takes 'big step' in Celtics' NBA Cup win",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "Jayson Tatum, still early in his recovery from an Achilles tear, said his efficient 27-point performance in Boston's NBA Cup win over Detroit \"was a big step.\""
    },
    {
     "ref": "espn_nba#3",
     "title": "Grizzlies move past Blazers, to face Spurs in NBA Cup semifinals",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "Cam Spencer led a balanced Grizzlies scoring attack with 24 points as Memphis knocked off Portland to advance to the NBA Cup semifinals vs. San Antonio."
    },
    {
     "ref": "espn_nba#4",
     "title": "Sources: Warriors expect Curry back vs. Pels on Monday",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "The Warriors expect Stephen Curry back from a nine-game absence on Monday night vs. the Pelicans in New Orleans, sources told ESPN's Shams Charania."
    },
    {
     "ref": "espn_nba#5",
     "title": "Wemby calls Spurs' starting five NBA's best after powering team to Cup semis",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "Victor Wembanyama believes the Spurs have \"the best lineup in the NBA\" after he scored 40 points in Friday night's 129-122 win in the NBA Cup quarterfinals."
    },
    {
     "ref": "espn_nba#6",
     "title": "Hawks end Sixers' perfect run in clutch games, advance to NBA Cup semifinals",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "The Hawks rode 18 fourth-quarter points from Aaron Wiggins to hand the Sixers their first loss of the season in a clutch game and advance to the NBA Cup semifinals."
    },
    {
     "ref": "espn_nba#7",
     "title": "Tight ankle kept Kings G Monk from entering Christie's penultimate game as coach",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "In speaking with reporters Friday, Kings guard Malik Monk credited a tight ankle for his not entering Monday's game against the Pelicans when Doug Christie asked him to, a scene that occurred the same week the coach was fired."
    },
    {
     "ref": "espn_nba#8",
     "title": "Dort injures shoulder in Hawks' NBA Cup quarterfinal win",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "Hawks guard Lu Dort suffered a left shoulder contusion in the first quarter of Atlanta's win over Philadelphia in the NBA Cup quarterfinals."
    },
    {
     "ref": "espn_nba#9",
     "title": "76ers' Embiid: Injury-plagued seasons tested his love for basketball",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "76ers center Joel Embiid admitted Friday that injury-plagued seasons have tested his love for basketball over \"the last couple years.\""
    },
    {
     "ref": "espn_nba#10",
     "title": "🏀 New 2027 mock draft: Predicting all 60 picks",
     "published": "2026-12-06T05:43:31+00:00",
     "summary": "Which top prospects are making early waves ahead of the 2027 NBA draft, and which need more time to develop?"
    },
    {
     "ref": "espn_nba#11",
     "title": "'This is his team': Why a team of champions and MVPs defers to Tyrese Maxey",
     "published": "2026-12-05T14:45:36+00:00",
     "summary": "LeBron James, Joel Embiid and Jaylen Brown, a pair of MVPs and a Finals MVP, know the Sixers are Maxey's team."
    },
    {
     "ref": "espn_nba#12",
     "title": "Inside the Sacramento Kings' mess of their own creation",
     "published": "2026-12-04T18:12:05+00:00",
     "summary": "The end of Doug Christie's tenure as coach of the Kings can be tied directly back to the circumstances surrounding its beginnings."
    },
    {
     "ref": "espn_nba#13",
     "title": "NBA coaching carousel: What's next for the Kings and Wizards?",
     "published": "2026-12-04T18:12:05+00:00",
     "summary": "Sacramento (Christie) and Washington (Brian Keefe) have already made early season coaching changes."
    },
    {
     "ref": "espn_nba#14",
     "title": "McDaniels, Dosunmu have been two of fantasy's best, but how long will it last?",
     "published": "2026-12-04T12:24:45+00:00",
     "summary": "Jaden McDaniels and Ayo Dosunmu are both having star seasons, but it won't last. Andre explains what to do."
    },
    {
     "ref": "espn_nba#15",
     "title": "Why Dejounte Murray benefits in the Pelicans-Suns trade",
     "published": "2026-12-04T12:24:45+00:00",
     "summary": "Eric Moody thinks Dejounte Murray will benefit from having been traded, but the jury is out on Jalen Green."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Grading Premier League summer transfers: Which clubs, players have been hits?",
     "published": "2026-12-06T10:08:05+00:00",
     "summary": "With the midseason point ahead, Bill Connelly assesses which Premier League team has benefited the most from summer transfers, who has suffered far more than expected and how the top players have performed."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Transfer rumors, news: Phil Foden facing uncertain future at Man City",
     "published": "2026-12-06T10:01:59+00:00",
     "summary": "Phil Foden is facing an increasingly uncertain future at Man City, and AC Milan are still interested in Man United's Bruno Fernandes. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Raphinha has scored his 100th Barcelona goal. Which is the Brazil star's best so far?",
     "published": "2026-12-06T09:52:46+00:00",
     "summary": "Raphinha's legacy at Barcelona continues to grow as he reached 100 goals for the LaLiga champions. Here is a selection of his five best goals."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Everything you need to know about 2027 Women's World Cup after UEFA playoffs",
     "published": "2026-12-06T09:52:40+00:00",
     "summary": "The 2027 FIFA Women's World Cup in Brazil is fast approaching, so here is everything you need to know about the format and teams."
    },
    {
     "ref": "espn_soccer#4",
     "title": "England seal World Cup spot in style on special night for legend Bronze",
     "published": "2026-12-06T09:52:40+00:00",
     "summary": "There was never any real jeopardy, but England have secured their place at next year's Women's World Cup on a day where Lucy Bronze made yet more Lionesses history."
    },
    {
     "ref": "espn_soccer#5",
     "title": "What could have been: Xabi Alonso enjoys Chelsea high at the hands of Liverpool",
     "published": "2026-12-06T09:51:01+00:00",
     "summary": "In an alternate universe, Xabi Alonso would've be standing in the Liverpool dugout at Stamford Bridge. Instead, he had his best day yet as Chelsea manager."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Man United stormed past Coventry, but one win won't stop fan protests",
     "published": "2026-12-06T05:03:30+00:00",
     "summary": "Mauricio Pochettino's Manchester United reign can finally begin after his first win in charge, but it's unlikely to be the end of the fan protests that threatened to postpone the game."
    },
    {
     "ref": "espn_soccer#7",
     "title": "How Man United fans delayed game vs. Coventry and why they are protesting",
     "published": "2026-12-06T05:03:30+00:00",
     "summary": "A group of Man United fans tried to stop their team from reaching Old Trafford to face Coventry City."
    },
    {
     "ref": "espn_soccer#8",
     "title": "Pochettino seeks 'bridge' with Man United fans after day of protests, 1st win",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Mauricio Pochettino said he wants to \"build a bridge\" with Man United fans after protests forced a delay to their Premier League fixture against Coventry."
    },
    {
     "ref": "espn_soccer#9",
     "title": "USWNT coach Hayes hits back at criticism after 3rd-place Concacaf finish",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "USWNT head coach Emma Hayes said her players \"have been absolutely f---ing superb\" despite a third-place finish at the Concacaf W Championship."
    },
    {
     "ref": "espn_soccer#10",
     "title": "1 arrest, 2 police officers injured after Man United fans block team bus",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "One man was arrested and two police officers were injured, police said, after protesting fans blocked Manchester United's bus from leaving the team's training base."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Gil's late penalty sends Revs past Columbus, to Eastern Conference final",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Carles Gil scored an 89th-minute penalty to send the New England Revolution to the Eastern Conference final after a 2-1 victory over the Columbus Crew."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Flick salutes 'amazing' Raphinha as he joins Barcelona's 100-goal club",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Barcelona coach Hansi Flick lauded the \"amazing\" Raphinha as the Brazilian brought up 100 goals for the LaLiga side with a brace in Saturday's 4-1 win over Celta Vigo."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Guéhi's 'unlucky moment' costs Man City to give Arsenal chance to extend lead",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Enzo Maresca absolved Manchester City defender Marc Guéhi of any blame after his part in an \"unlucky moment\" proved costly in a 1-1 draw at Brentford."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Canada ends Jamaica's dream run to win 3rd Concacaf W Championship title",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Canada won its third Concacaf W Championship title and first since 2010 after a 3-1 win over upstart Jamaica in Saturday's final in Houston."
    },
    {
     "ref": "espn_soccer#15",
     "title": "Mourinho addresses Endrick reports: Real Madrid players don't want exit",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "José Mourinho has insisted that \"none\" of his Real Madrid players want to leave in January, after reports this week that Endrick had informed the club of his wish to depart in the winter window."
    },
    {
     "ref": "espn_soccer#16",
     "title": "👀 Rooney finds out about Man United's woes: 'You don't want to know'",
     "published": "2026-12-06T03:15:04+00:00",
     "summary": "Wayne Rooney has been cut off from any news in the past three weeks, and it's fair to say he's missed out on A LOT of things that have happened at his beloved Manchester United."
    },
    {
     "ref": "espn_soccer#17",
     "title": "Every Premier League team ranked by how much they run: Does it predict the best teams?",
     "published": "2026-12-06T02:11:15+00:00",
     "summary": "How much distance does every Premier League team run? All 20 teams ranked -- but does it really mean anything?"
    },
    {
     "ref": "espn_soccer#18",
     "title": "Why the 200th Arsenal vs. Spurs clash is only the 192nd North London derby",
     "published": "2026-12-06T02:11:15+00:00",
     "summary": "Tottenham host Arsenal in the 200th match between the two clubs. Why isn't it the 200th North London derby?"
    },
    {
     "ref": "espn_soccer#19",
     "title": "USWNT beat Mexico, but Concacaf has exposed deeper World Cup concerns",
     "published": "2026-12-06T00:43:52+00:00",
     "summary": "Beating Mexico steadied Emma Hayes' ship, but a turbulent Concacaf W Championship highlighted the mountain of work the USWNT still has ahead of next year's World Cup."
    },
    {
     "ref": "espn_soccer#20",
     "title": "MLS conference semifinals predictions: Who will make the playoffs' final four?",
     "published": "2026-12-05T23:29:31+00:00",
     "summary": "With the conference semifinals upon us, MLS will soon be down to its final four. ESPN analysts predict who's moving on to the conference finals."
    },
    {
     "ref": "espn_soccer#21",
     "title": "MLS Round 1 talking points: Nashville, Miami exits make playoffs wide open",
     "published": "2026-12-05T23:29:31+00:00",
     "summary": "The two favorites of MLS Cup playoffs are already out, but there was plenty more to talk about in a dramatic Round 1."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "David Beckham's Glazers out plea as Man Utd icon tipped for shock takeover - AOL.co.uk",
     "published": "2026-12-06T11:22:43+00:00",
     "summary": "David Beckham's Glazers out plea as Man Utd icon tipped for shock takeover AOL.co.uk"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "inter%252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%25252525252525252525252525252525252525252525252525252525 - Football.com",
     "published": "2026-12-06T07:41:57+00:00",
     "summary": "inter%252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%25252525252525252525252525252525252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 - Tribuna.com",
     "published": "2026-12-06T06:58:29+00:00",
     "summary": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "David Beckham wanted Glazers out and gave green light for Man Utd takeover - The Mirror",
     "published": "2026-12-06T06:00:00+00:00",
     "summary": "David Beckham wanted Glazers out and gave green light for Man Utd takeover The Mirror"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "atletico%25252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520san%252525252525252525252525252525252525252525252525252525252525252525252525252525252525 - Football.com",
     "published": "2026-12-06T05:01:46+00:00",
     "summary": "atletico%25252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520san%252525252525252525252525252525252525252525252525252525252525252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - New Castle News",
     "published": "2026-12-06T04:34:46+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez New Castle News"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Leagues Cup 2027: América, Chivas and Cruz Azul headline the Liga MX teams looking to conquer the tournamen... - Pasión Fútbol",
     "published": "2026-12-06T00:24:19+00:00",
     "summary": "Leagues Cup 2027: América, Chivas and Cruz Azul headline the Liga MX teams looking to conquer the tournamen... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Crew Face Revolution in MLS Cup Conference Semifinal - Wisevoter",
     "published": "2026-12-06T00:24:00+00:00",
     "summary": "Crew Face Revolution in MLS Cup Conference Semifinal Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup - Pasión Fútbol",
     "published": "2026-12-06T00:21:06+00:00",
     "summary": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 - Football.com",
     "published": "2026-12-06T00:19:10+00:00",
     "summary": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525252525252525252525252525252525252525252525252525252525252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX - Pasión Fútbol",
     "published": "2026-12-06T00:18:35+00:00",
     "summary": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "New England Hosts Columbus in Eastern Conference Semifinal - cwibc.co.id",
     "published": "2026-12-06T00:14:12+00:00",
     "summary": "New England Hosts Columbus in Eastern Conference Semifinal cwibc.co.id"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "LAFC prepares a major overhaul for 2027: New head coach, five confirmed departures and Son Heung-min’s futu... - Pasión Fútbol",
     "published": "2026-12-05T23:34:09+00:00",
     "summary": "LAFC prepares a major overhaul for 2027: New head coach, five confirmed departures and Son Heung-min’s futu... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "After MLS Playoff failure, Kily González targets the 2027 Leagues Cup to restore glory to Lionel Messi’s In... - Pasión Fútbol",
     "published": "2026-12-05T23:30:46+00:00",
     "summary": "After MLS Playoff failure, Kily González targets the 2027 Leagues Cup to restore glory to Lionel Messi’s In... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Will Casemiro stay alongside Lionel Messi? His future at Inter Miami after the 2026 MLS Playoff failure - Pasión Fútbol",
     "published": "2026-12-05T23:26:05+00:00",
     "summary": "Will Casemiro stay alongside Lionel Messi? His future at Inter Miami after the 2026 MLS Playoff failure Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Tigre target Javier Mascherano as head coach for 2027 season - 懂球帝",
     "published": "2026-12-05T22:33:00+00:00",
     "summary": "Tigre target Javier Mascherano as head coach for 2027 season 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot - YSscores",
     "published": "2026-12-05T21:46:54+00:00",
     "summary": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot YSscores"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Dixon Arroyo recalls first Inter Miami meeting with Lionel Messi: \"Da miedo y al mismo tiempo alegría\" - 懂球帝",
     "published": "2026-12-05T21:17:00+00:00",
     "summary": "Dixon Arroyo recalls first Inter Miami meeting with Lionel Messi: \"Da miedo y al mismo tiempo alegría\" 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "New England vs. Columbus Crew: The team that knocked out Messi wants more - Hooligan Soccer",
     "published": "2026-12-05T20:45:00+00:00",
     "summary": "New England vs. Columbus Crew: The team that knocked out Messi wants more Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Who Did Miami Lose To: Inter Miami eliminated by the Columbus Crew - El-Balad.com",
     "published": "2026-12-05T17:44:47+00:00",
     "summary": "Who Did Miami Lose To: Inter Miami eliminated by the Columbus Crew El-Balad.com"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Cremaschi: Serie A a dream, Parma fans' support and pressure both felt - 懂球帝",
     "published": "2026-12-05T17:35:00+00:00",
     "summary": "Cremaschi: Serie A a dream, Parma fans' support and pressure both felt 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Watch Frosinone vs Inter live today: TV channel and live stream details - Goal.com",
     "published": "2026-12-05T16:49:31+00:00",
     "summary": "Watch Frosinone vs Inter live today: TV channel and live stream details Goal.com"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi's Inter Miami eliminated from Champions League - Bota Sot",
     "published": "2026-12-05T16:28:00+00:00",
     "summary": "Lionel Messi's Inter Miami eliminated from Champions League Bota Sot"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Javier Mascherano in advanced talks to become Tigre coach - reports - Tribuna.com",
     "published": "2026-12-05T15:42:46+00:00",
     "summary": "Javier Mascherano in advanced talks to become Tigre coach - reports Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-05T12:34:47+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ - Ynetnews",
     "published": "2026-12-06T08:58:46+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss - NDTV Sports",
     "published": "2026-12-06T08:55:16+00:00",
     "summary": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies - Rip City Project",
     "published": "2026-12-06T07:12:17+00:00",
     "summary": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Scores 23 Points In Loss To Grizzlies - FanDuel",
     "published": "2026-12-06T06:30:28+00:00",
     "summary": "Deni Avdija Scores 23 Points In Loss To Grizzlies FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija with the hoop & harm, 12/05/2026 - Yahoo Sports",
     "published": "2026-12-06T05:27:37+00:00",
     "summary": "Deni Avdija with the hoop & harm, 12/05/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija And Trail Blazers Face Grizzlies On Dec. 5 - FanDuel",
     "published": "2026-12-06T01:10:19+00:00",
     "summary": "Deni Avdija And Trail Blazers Face Grizzlies On Dec. 5 FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "The new-look Blazers are proving Deni Avdija is more than a regular star - Rip City Project",
     "published": "2026-12-06T01:00:00+00:00",
     "summary": "The new-look Blazers are proving Deni Avdija is more than a regular star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-05T22:42:34+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija Makes NBA MVP List - Blazer's Edge",
     "published": "2026-12-05T20:39:41+00:00",
     "summary": "Deni Avdija Makes NBA MVP List Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel - 재경일보",
     "published": "2026-12-05T17:50:00+00:00",
     "summary": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel 재경일보"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time - Haaretz",
     "published": "2026-12-05T02:19:00+00:00",
     "summary": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Avdija getting higher usage with Portland injuries - NBC Sports",
     "published": "2026-12-04T19:06:36+00:00",
     "summary": "Avdija getting higher usage with Portland injuries NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers - Rip City Project",
     "published": "2026-12-04T18:30:36+00:00",
     "summary": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings - The Times of Israel",
     "published": "2026-12-04T17:43:00+00:00",
     "summary": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists - Yardbarker",
     "published": "2026-12-04T15:18:19+00:00",
     "summary": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists Yardbarker"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz - FantasyPros",
     "published": "2026-12-04T13:38:18+00:00",
     "summary": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win - Al Jazeera",
     "published": "2026-12-04T09:32:51+00:00",
     "summary": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win Al Jazeera"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 - PhilNews",
     "published": "2026-12-04T09:22:53+00:00",
     "summary": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 PhilNews"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz - KPTV",
     "published": "2026-12-04T07:16:00+00:00",
     "summary": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz KPTV"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 - 懂球帝",
     "published": "2026-12-04T06:51:00+00:00",
     "summary": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah - Livemint",
     "published": "2026-12-04T06:47:14+00:00",
     "summary": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah Livemint"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz - NBA.com",
     "published": "2026-12-04T06:08:08+00:00",
     "summary": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija turns in 27/8/10 line vs. Utah - NBC Sports",
     "published": "2026-12-04T06:00:00+00:00",
     "summary": "Deni Avdija turns in 27/8/10 line vs. Utah NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit - www.razonysaber.com",
     "published": "2026-12-04T05:56:52+00:00",
     "summary": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-04T05:48:40+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    }
   ]
  }
 ]
}
</input>