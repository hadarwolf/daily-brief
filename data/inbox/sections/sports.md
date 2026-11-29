Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "Primera Division",
  "home": "Deportivo",
  "away": "Barça",
  "kickoff_utc": "2026-11-29T15:15:00Z"
 },
 {
  "sport": "soccer",
  "competition": "Premier League",
  "home": "Arsenal",
  "away": "Man City",
  "kickoff_utc": "2026-11-29T16:30:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Portland Trail Blazers",
  "away": "New Orleans Pelicans",
  "kickoff_utc": "2026-11-29T23:00:00.000Z"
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
     "kickoff_utc": "2026-11-28T12:30:00Z",
     "home": "Preston NE",
     "away": "Norwich",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T12:30:00Z",
     "home": "Blackburn",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T12:30:00Z",
     "home": "Lincoln City",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-28T13:00:00Z",
     "home": "Real Betis",
     "away": "Rayo Vallecano",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-28T14:00:00Z",
     "home": "Frosinone",
     "away": "Parma",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-28T14:30:00Z",
     "home": "SC Paderborn",
     "away": "Schalke",
     "status": "FINISHED",
     "score": "8-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-28T14:30:00Z",
     "home": "1. FC Köln",
     "away": "Elversberg",
     "status": "FINISHED",
     "score": "5-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-28T14:30:00Z",
     "home": "Mainz",
     "away": "Union Berlin",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-28T14:30:00Z",
     "home": "HSV",
     "away": "Bayern",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "QPR",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Leeds United",
     "away": "Coventry City",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "West Brom",
     "away": "Bristol City",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Derby County",
     "away": "Watford",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Millwall",
     "away": "Burnley",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "West Ham",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Birmingham",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "2-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Man United",
     "away": "Brentford",
     "status": "FINISHED",
     "score": "0-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-28T15:00:00Z",
     "home": "Wrexham",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-28T15:15:00Z",
     "home": "Málaga",
     "away": "Athletic",
     "status": "FINISHED",
     "score": "3-4"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-28T15:30:00Z",
     "home": "Moreirense",
     "away": "Santa Clara",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-28T15:30:00Z",
     "home": "Excelsior",
     "away": "Telstar",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-28T15:30:00Z",
     "home": "Arouca",
     "away": "Rio Ave",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-28T16:15:00Z",
     "home": "Angers SCO",
     "away": "RC Lens",
     "status": "FINISHED",
     "score": "2-5"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-28T17:00:00Z",
     "home": "Torino",
     "away": "Lazio",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-28T17:30:00Z",
     "home": "Elche",
     "away": "Atleti",
     "status": "FINISHED",
     "score": "2-3"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-28T17:30:00Z",
     "home": "Ipswich Town",
     "away": "Aston Villa",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-28T17:30:00Z",
     "home": "Stuttgart",
     "away": "Frankfurt",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-28T17:45:00Z",
     "home": "PSV",
     "away": "Go Ahead",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-28T18:00:00Z",
     "home": "Acad. Viseu",
     "away": "Alverca",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-28T19:45:00Z",
     "home": "Le Havre",
     "away": "Strasbourg",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-28T19:45:00Z",
     "home": "Inter",
     "away": "Genoa",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-28T19:45:00Z",
     "home": "Nice",
     "away": "Troyes",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-28T19:45:00Z",
     "home": "Le Mans",
     "away": "Lille",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-28T19:45:00Z",
     "home": "PSG",
     "away": "Lorient",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Copa Libertadores",
     "kickoff_utc": "2026-11-28T20:00:00Z",
     "home": "Palmeiras",
     "away": "Estudiantes LP",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-28T20:00:00Z",
     "home": "Cambuur",
     "away": "Sparta",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-28T20:00:00Z",
     "home": "Real Madrid",
     "away": "Alavés",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-28T20:30:00Z",
     "home": "Vitória SC",
     "away": "Amadora",
     "status": "FINISHED",
     "score": "1-1"
    }
   ],
   "today": [
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T00:00:00Z",
     "home": "Botafogo",
     "away": "Bahia",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T11:15:00Z",
     "home": "Den Haag",
     "away": "Utrecht",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T11:30:00Z",
     "home": "Udinese",
     "away": "Fiorentina",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T12:00:00Z",
     "home": "Everton",
     "away": "Liverpool",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-29T12:00:00Z",
     "home": "Swansea",
     "away": "Cardiff",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T13:00:00Z",
     "home": "Valencia",
     "away": "Osasuna",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T13:30:00Z",
     "home": "Feyenoord",
     "away": "Ajax",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T13:30:00Z",
     "home": "Sittard",
     "away": "Heerenveen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T14:00:00Z",
     "home": "Sassuolo",
     "away": "Napoli",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T14:00:00Z",
     "home": "Auxerre",
     "away": "Marseille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Brighton Hove",
     "away": "Newcastle",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Crystal Palace",
     "away": "Hull City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Fulham",
     "away": "Bournemouth",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Sunderland",
     "away": "Tottenham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T14:30:00Z",
     "home": "Freiburg",
     "away": "RB Leipzig",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T15:15:00Z",
     "home": "Deportivo",
     "away": "Barça",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T15:45:00Z",
     "home": "Zwolle",
     "away": "AZ",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T16:15:00Z",
     "home": "Toulouse",
     "away": "Stade Rennais",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T16:30:00Z",
     "home": "Arsenal",
     "away": "Man City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T16:30:00Z",
     "home": "Hoffenheim",
     "away": "Augsburg",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T17:00:00Z",
     "home": "Roma",
     "away": "Monza",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T17:30:00Z",
     "home": "Celta",
     "away": "Villarreal",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-29T18:00:00Z",
     "home": "Gil Vicente",
     "away": "Estoril Praia",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T18:30:00Z",
     "home": "Dortmund",
     "away": "Leverkusen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "NEC",
     "away": "Twente",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "Vitória",
     "away": "Santos",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "Coritiba",
     "away": "Flamengo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T19:45:00Z",
     "home": "Olympique Lyon",
     "away": "Monaco",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T19:45:00Z",
     "home": "Como 1907",
     "away": "Juventus",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T20:00:00Z",
     "home": "Real Sociedad",
     "away": "Sevilla FC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-29T20:30:00Z",
     "home": "Porto",
     "away": "Sporting CP",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Corinthians",
     "away": "Grêmio",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Internacional",
     "away": "Bragantino",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Mirassol",
     "away": "Paranaense",
     "status": "TIMED",
     "score": null
    }
   ],
   "tomorrow": [
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T22:30:00Z",
     "home": "Mineiro",
     "away": "Vasco da Gama",
     "status": "TIMED",
     "score": null
    }
   ]
  },
  "standings_top6_plus_favorites": {
   "Premier League": [
    {
     "pos": 1,
     "team": "Arsenal",
     "played": 11,
     "pts": 28,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Brighton Hove",
     "played": 11,
     "pts": 22,
     "gd": 17
    },
    {
     "pos": 3,
     "team": "Man City",
     "played": 11,
     "pts": 22,
     "gd": 8
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 11,
     "pts": 21,
     "gd": 8
    },
    {
     "pos": 5,
     "team": "Brentford",
     "played": 12,
     "pts": 20,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Leeds United",
     "played": 12,
     "pts": 20,
     "gd": 8
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 13,
     "pts": 36,
     "gd": 36
    },
    {
     "pos": 2,
     "team": "Atleti",
     "played": 14,
     "pts": 34,
     "gd": 17
    },
    {
     "pos": 3,
     "team": "Real Madrid",
     "played": 14,
     "pts": 33,
     "gd": 21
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
     "team": "Real Sociedad",
     "played": 13,
     "pts": 22,
     "gd": 0
    },
    {
     "pos": 6,
     "team": "Santander",
     "played": 14,
     "pts": 20,
     "gd": -10
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 10,
     "pts": 24,
     "gd": 10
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
     "played": 10,
     "pts": 22,
     "gd": 11
    },
    {
     "pos": 4,
     "team": "RB Leipzig",
     "played": 10,
     "pts": 21,
     "gd": 18
    },
    {
     "pos": 5,
     "team": "Leverkusen",
     "played": 10,
     "pts": 19,
     "gd": 7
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
     "team": "Inter",
     "played": 13,
     "pts": 32,
     "gd": 19
    },
    {
     "pos": 3,
     "team": "Roma",
     "played": 12,
     "pts": 30,
     "gd": 25
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 12,
     "pts": 27,
     "gd": 14
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 12,
     "pts": 26,
     "gd": 10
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
     "team": "Brest",
     "played": 12,
     "pts": 21,
     "gd": 8
    },
    {
     "pos": 4,
     "team": "Lille",
     "played": 12,
     "pts": 21,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Olympique Lyon",
     "played": 11,
     "pts": 20,
     "gd": 7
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
      "competition": "Premier League",
      "kickoff_utc": "2026-11-21T17:30:00Z",
      "home": "Newcastle",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "2-2"
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-24T20:00:00Z",
      "home": "Arsenal",
      "away": "Dortmund",
      "status": "FINISHED",
      "score": "1-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-11-29T16:30:00Z",
      "home": "Arsenal",
      "away": "Man City",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-11-22T13:00:00Z",
      "home": "Barça",
      "away": "Villarreal",
      "status": "FINISHED",
      "score": "3-2"
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-25T17:45:00Z",
      "home": "Sabah FK",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-4"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-11-29T15:15:00Z",
      "home": "Deportivo",
      "away": "Barça",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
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
    "home": "Washington Wizards",
    "away": "Orlando Magic",
    "score": "91-116",
    "status": "Final"
   },
   {
    "home": "Charlotte Hornets",
    "away": "Brooklyn Nets",
    "score": "116-118",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Indiana Pacers",
    "score": "108-107",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Oklahoma City Thunder",
    "score": "119-111",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "Philadelphia 76ers",
    "score": "131-93",
    "status": "4th Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Memphis Grizzlies",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-11-29T21:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-11-29T21:00:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-11-29T22:00:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-11-29T20:30:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-11-29T23:00:00Z"
   },
   {
    "home": "New York Knicks",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-11-29T23:00:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-11-29T23:00:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-11-29T23:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-11-30T01:30:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-11-30T02:00:00Z"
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
     "title": "What Farke is doing right at Leeds United",
     "published": "2026-11-29T00:02:04+00:00",
     "summary": "Kasper Schmeichel and Danny Murphy talk about how Daniel Farke has got Leeds United playing so well as they get another good win in the Premier League."
    },
    {
     "ref": "bbc_football#1",
     "title": "How 'clever' Damsgaard picked apart Man Utd",
     "published": "2026-11-29T00:02:01+00:00",
     "summary": "Danny Murphy and Kasper Schmeichel break down the starring role Mikkel Damsgaard played for Brentford in their 4-0 win at Manchester United in the Premier League."
    },
    {
     "ref": "bbc_football#2",
     "title": "La Liga condemns racist abuse of Williams brothers",
     "published": "2026-11-28T22:30:30+00:00",
     "summary": "Brothers Nico and Inaki Williams are allegedly racially abused during Athletic Club's 4-3 win at Malaga."
    },
    {
     "ref": "bbc_football#3",
     "title": "Watch Saturday's Scottish Premiership highlights",
     "published": "2026-11-28T22:28:25+00:00",
     "summary": "Watch highlights of Saturday's Scottish Premiership games as Rangers go top by beating Falkirk, St Johnstone fire seven past Dundee United, while there are wins for Aberdeen, Kilmarnock and Motherwell."
    },
    {
     "ref": "bbc_football#4",
     "title": "Chelsea eye Estevao swap with Barca - Sunday's gossip",
     "published": "2026-11-28T21:26:08+00:00",
     "summary": "Chelsea want to swap Estevao Willian for Barcelona's Fermin Lopez, Aston Villa might terminate Alejandro Garnacho's loan, Fulham are trying to hold on to Calvin Bassey, plus more."
    },
    {
     "ref": "bbc_football#5",
     "title": "Listen: Late Ibrox drama puts Rangers top as Saints stun United",
     "published": "2026-11-28T21:22:00+00:00",
     "summary": "Reaction to Saturday's Premiership matches following a dramatic afternoon."
    },
    {
     "ref": "bbc_football#6",
     "title": "Pochettino's Man Utd in crisis after Brentford battering",
     "published": "2026-11-28T20:00:15+00:00",
     "summary": "Manchester United lose back-to-back league games by four goals after being thumped by Brentford in Mauricio Pochettino's first Premier League game in charge at Old Trafford."
    },
    {
     "ref": "bbc_football#7",
     "title": "Longstaff scores twice as Leeds stay in hunt for Europe",
     "published": "2026-11-28T20:00:12+00:00",
     "summary": "Sean Longstaff scores two goals and sets up another as Leeds United cruises past Coventry City to boost their hopes of playing European football next season."
    },
    {
     "ref": "bbc_football#8",
     "title": "Ipswich and Villa extend winless runs with draw",
     "published": "2026-11-28T20:00:03+00:00",
     "summary": "Ipswich hold Aston Villa to a draw in their Premier League clash, leaving the Tractor Boys six games without a win while Villa have yet to take victory in seven."
    },
    {
     "ref": "bbc_football#9",
     "title": "Lens striker Sima scores five goals in 38 minutes",
     "published": "2026-11-28T19:56:58+00:00",
     "summary": "Abdallah Sima becomes the first the first player to score five goals in a game in Europe’s big five leagues since 2018 as Lens beat Angers in Ligue 1."
    },
    {
     "ref": "bbc_football#10",
     "title": "Brentford aim for 'special things' after ending 89-year Old Trafford wait",
     "published": "2026-11-28T19:39:15+00:00",
     "summary": "Brentford have set their sights on Europe after ending 89-year wait for away victory against Manchester United."
    },
    {
     "ref": "bbc_football#11",
     "title": "A defence fit for relegation - no Man Utd honeymoon for Pochettino",
     "published": "2026-11-28T19:36:59+00:00",
     "summary": "Mauricio Pochettino has suffered a nightmare start as Manchester United manager, conceding 10 goals in three matches. Is there a way out of this mess for the club?"
    },
    {
     "ref": "bbc_football#12",
     "title": "From jeers to European dreams - how Farke transformed Leeds",
     "published": "2026-11-28T18:51:44+00:00",
     "summary": "Leeds United fans are starting to dream of Europe after climbing to sixth in the Premier League - but what is behind the Whites' rise under boss Daniel Farke?"
    },
    {
     "ref": "bbc_football#13",
     "title": "4-0 win over Man Utd a 'surreal' feeling - Andrews",
     "published": "2026-11-28T17:49:50+00:00",
     "summary": "Brentford head coach Keith Andrews is full of praise for his side after their massive 4-0 win at Old Trafford, highlighting their mentality to \"block out the noise\" and focus on their performance."
    },
    {
     "ref": "bbc_football#14",
     "title": "Lampard credits high-flying Leeds after 3-0 loss",
     "published": "2026-11-28T17:45:10+00:00",
     "summary": "Coventry City head coach Frank Lampard post match reaction to his sides disappointing loss to Leeds United that leaves them three points above the drop with the clubs below them still to play."
    },
    {
     "ref": "bbc_football#15",
     "title": "Difficult to be positive after Brentford loss - Pochettino",
     "published": "2026-11-28T17:42:12+00:00",
     "summary": "Manchester United Mauricio Pochettino says it is \"difficult to be positive\" after their four-goal home thrashing at the hands of Brentford, but that \"it is only a matter of time\" before things improve for the club."
    },
    {
     "ref": "bbc_football#16",
     "title": "Europe-chasing Leeds can 'dream big' - Farke",
     "published": "2026-11-28T17:23:45+00:00",
     "summary": "Leeds United manager Daniel Farke post match reaction as his side got a strong three goal win to keep in the hunt for European football for the first time since 2003."
    },
    {
     "ref": "bbc_football#17",
     "title": "Whose Man Utd days look numbered? Player ratings v Brentford",
     "published": "2026-11-28T17:04:43+00:00",
     "summary": "Callum Wilson scored twice as Brentford secured their first victory at Old Trafford since 1937 and kept Manchester United in relegation trouble - how they rated."
    },
    {
     "ref": "bbc_football#18",
     "title": "England call up Wubben-Moy for World Cup play-off",
     "published": "2026-11-28T13:41:04+00:00",
     "summary": "Arsenal defender Lotte Wubben-Moy is called up to the England squad for next month's Women's World Cup play-off ties against Ukraine, with Lauren Hemp and Jess Carter withdrawing."
    },
    {
     "ref": "bbc_football#19",
     "title": "Work in progress but Liverpool find belief again with Iraola",
     "published": "2026-11-28T12:36:26+00:00",
     "summary": "With the attack finally firing and Liverpool looking more solid at the back, Andoni Iraola has got the fans believing again. Just in time for derby day."
    },
    {
     "ref": "bbc_football#20",
     "title": "Will 2024 version of Palmer ever re-emerge for Chelsea?",
     "published": "2026-11-28T11:53:00+00:00",
     "summary": "Cole Palmer's dip in form mirrors Chelsea's recent slump and his frustration was evident after his side's recent defeat against Leeds - but will he ever get back to his best?"
    },
    {
     "ref": "bbc_football#21",
     "title": "Ranking the Premier League's ultimate free-kick specialists",
     "published": "2026-11-28T08:14:24+00:00",
     "summary": "Who are the greatest free-kick specialists in Premier League history? BBC Sport delves into the stats and ranks the top 10."
    },
    {
     "ref": "bbc_football#22",
     "title": "How a football team rebuilt after 19 players died in plane crash",
     "published": "2026-11-28T06:30:34+00:00",
     "summary": "How a Brazilian football team rose again after a plane crash that killed most of their players and staff on the way to what should have been the biggest match of their lives."
    },
    {
     "ref": "bbc_football#23",
     "title": "Glasner praises 'smart' Igor Jesus after Chelsea win",
     "published": "2026-11-27T22:47:57+00:00",
     "summary": "Nottingham Forest head coach Oliver Glasnerpraises the perfomance of striker Igor Thiago impressive 3-2 home win against a struggling Chelsea in the Premier League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Chelsea must stick together in 'difficult moment' - Alonso",
     "published": "2026-11-27T22:45:22+00:00",
     "summary": "Chelsea manager Xabi Alonso's calls for togetherness after his side fall to a third defeat in a row against a Nottingham Forest side that has struggled for form this season in the Premier League."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF - Forbes",
     "published": "2026-11-29T01:39:32+00:00",
     "summary": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF Forbes"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Columbus Crew vs Inter Miami: Major League Soccer stats & head-to-head - BBC",
     "published": "2026-11-29T00:37:58+00:00",
     "summary": "Columbus Crew vs Inter Miami: Major League Soccer stats & head-to-head BBC"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "What’s next for the Columbus Crew after eliminating Lionel Messi, Inter Miami - NBC4 WCMH-TV",
     "published": "2026-11-29T00:09:00+00:00",
     "summary": "What’s next for the Columbus Crew after eliminating Lionel Messi, Inter Miami NBC4 WCMH-TV"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Messi’s defending champion Inter Miami knocked out of MLS Cup playoffs - Soccer America",
     "published": "2026-11-28T22:52:21+00:00",
     "summary": "Messi’s defending champion Inter Miami knocked out of MLS Cup playoffs Soccer America"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Crew Coverage pres. by Medical Mutual | Courtois: ‘Unbelievable’ win over Messi, Inter Miami - Columbus Crew",
     "published": "2026-11-28T22:41:31+00:00",
     "summary": "Crew Coverage pres. by Medical Mutual | Courtois: ‘Unbelievable’ win over Messi, Inter Miami Columbus Crew"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Crew finish off Miami with stoppage-time goal, advance with 1-0 triumph - cwcolumbus.com",
     "published": "2026-11-28T20:58:23+00:00",
     "summary": "Crew finish off Miami with stoppage-time goal, advance with 1-0 triumph cwcolumbus.com"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Photos: Crew Washes Out Inter Miami 1-0 - Columbus Underground",
     "published": "2026-11-28T19:55:20+00:00",
     "summary": "Photos: Crew Washes Out Inter Miami 1-0 Columbus Underground"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami could be set for a roster refresh: who could leave - Diario AS",
     "published": "2026-11-28T18:47:51+00:00",
     "summary": "Inter Miami could be set for a roster refresh: who could leave Diario AS"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "GALLERY: Columbus Crew vs Inter Miami CF (2026 MLS PLAYOFFS) - massive report",
     "published": "2026-11-28T18:37:38+00:00",
     "summary": "GALLERY: Columbus Crew vs Inter Miami CF (2026 MLS PLAYOFFS) massive report"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami's surprise playoff exit exposes the challenges of building a cohesive team around Lionel Messi - thepress.net",
     "published": "2026-11-28T18:20:49+00:00",
     "summary": "Inter Miami's surprise playoff exit exposes the challenges of building a cohesive team around Lionel Messi thepress.net"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami's surprise playoff exit exposes the challenges of building a cohesive team around Lionel Messi - CBS Sports",
     "published": "2026-11-28T18:20:00+00:00",
     "summary": "Inter Miami's surprise playoff exit exposes the challenges of building a cohesive team around Lionel Messi CBS Sports"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "What’s Next for Inter Miami, Lionel Messi After MLS Cup Humiliation - Sports Illustrated",
     "published": "2026-11-28T18:00:00+00:00",
     "summary": "What’s Next for Inter Miami, Lionel Messi After MLS Cup Humiliation Sports Illustrated"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Messi's Inter Miami knocked out of MLS Cup playoffs - www.daily-sun.com",
     "published": "2026-11-28T18:00:00+00:00",
     "summary": "Messi's Inter Miami knocked out of MLS Cup playoffs www.daily-sun.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi’s 2026 ends with early playoff exit: What does the future hold at Inter Miami? - World Soccer Talk",
     "published": "2026-11-28T16:30:45+00:00",
     "summary": "Lionel Messi’s 2026 ends with early playoff exit: What does the future hold at Inter Miami? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi’s Inter Miami set for rebuild as coach confirms roster changes after early MLS playoff exit - World Soccer Talk",
     "published": "2026-11-28T15:23:20+00:00",
     "summary": "Lionel Messi’s Inter Miami set for rebuild as coach confirms roster changes after early MLS playoff exit World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "When Is Lionel Messi’s Next Game After Inter Miami’s Shock MLS Cup Playoffs Exit? - Sports Illustrated",
     "published": "2026-11-28T15:00:02+00:00",
     "summary": "When Is Lionel Messi’s Next Game After Inter Miami’s Shock MLS Cup Playoffs Exit? Sports Illustrated"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - Spectrum News",
     "published": "2026-11-28T14:44:00+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez Spectrum News"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami lost identity. It cost the team, Lionel Messi a shot at another MLS Cup - Decatur Radio",
     "published": "2026-11-28T14:26:04+00:00",
     "summary": "Inter Miami lost identity. It cost the team, Lionel Messi a shot at another MLS Cup Decatur Radio"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Kily González analiza la eliminación de Inter Miami: \"Superamos a Columbus, pero no pudimos marcar\" - OneFootball",
     "published": "2026-11-28T13:58:15+00:00",
     "summary": "Kily González analiza la eliminación de Inter Miami: \"Superamos a Columbus, pero no pudimos marcar\" OneFootball"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Columbus Crew on eliminating Inter Miami CF, Messi - The Columbus Dispatch",
     "published": "2026-11-28T13:48:46+00:00",
     "summary": "Columbus Crew on eliminating Inter Miami CF, Messi The Columbus Dispatch"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Kily Gonzalez comes to Lionel Messi’s defense after shotless Game 2 in Inter Miami’s elimination - World Soccer Talk",
     "published": "2026-11-28T13:48:08+00:00",
     "summary": "Kily Gonzalez comes to Lionel Messi’s defense after shotless Game 2 in Inter Miami’s elimination World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Columbus Crew stun Messi’s Inter Miami with a last-minute winner to eliminate them from the MLS playoffs - Diario AS",
     "published": "2026-11-28T13:17:47+00:00",
     "summary": "Columbus Crew stun Messi’s Inter Miami with a last-minute winner to eliminate them from the MLS playoffs Diario AS"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Columbus Crew knock Miami, petulant diva Messi out of MLS playoffs - The Columbus Dispatch",
     "published": "2026-11-28T12:53:00+00:00",
     "summary": "Columbus Crew knock Miami, petulant diva Messi out of MLS playoffs The Columbus Dispatch"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Lionel Messi, Inter Miami's failure to retain MLS Cup due to lack of identity - ESPN",
     "published": "2026-11-28T12:00:00+00:00",
     "summary": "Lionel Messi, Inter Miami's failure to retain MLS Cup due to lack of identity ESPN"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi and Inter Miami are eliminated in the first round - blue News",
     "published": "2026-11-28T11:25:09+00:00",
     "summary": "Messi and Inter Miami are eliminated in the first round blue News"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija records near triple-double in Friday's win over Warriors - FantasyPros",
     "published": "2026-11-28T22:26:35+00:00",
     "summary": "Deni Avdija records near triple-double in Friday's win over Warriors FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija records 26/7/7/2 line vs. Warriors - NBC Sports",
     "published": "2026-11-28T19:20:10+00:00",
     "summary": "Deni Avdija records 26/7/7/2 line vs. Warriors NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Highlights From Deni Avdija 26-Point Game - NBA.com",
     "published": "2026-11-28T13:21:05+00:00",
     "summary": "Highlights From Deni Avdija 26-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Blazers Top Warriors As Deni Avdija Scores 26 At Moda Center - Yardbarker",
     "published": "2026-11-28T07:56:31+00:00",
     "summary": "Blazers Top Warriors As Deni Avdija Scores 26 At Moda Center Yardbarker"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers beat the Warriors 116-94 to advance to the NBA Cup quarterfinals - ABC News - Breaking News, Latest News and Videos",
     "published": "2026-11-28T07:18:28+00:00",
     "summary": "Trail Blazers beat the Warriors 116-94 to advance to the NBA Cup quarterfinals ABC News - Breaking News, Latest News and Videos"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija leads Portland into NBA Cup quarterfinals with dominant win over Golden State - Ynetnews",
     "published": "2026-11-28T05:56:19+00:00",
     "summary": "Deni Avdija leads Portland into NBA Cup quarterfinals with dominant win over Golden State Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers' Deni Avdija: Leads Blazers to victory - CBS Sports",
     "published": "2026-11-28T05:27:14+00:00",
     "summary": "Trail Blazers' Deni Avdija: Leads Blazers to victory CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija News: Leads Blazers to victory - RotoWire",
     "published": "2026-11-28T05:27:14+00:00",
     "summary": "Deni Avdija News: Leads Blazers to victory RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija finishes through contact, 11/27/2026 - Yahoo Sports",
     "published": "2026-11-28T05:12:06+00:00",
     "summary": "Deni Avdija finishes through contact, 11/27/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija, Blazers best Warriors, finish atop NBA Cup group - Reuters",
     "published": "2026-11-27T22:43:00+00:00",
     "summary": "Deni Avdija, Blazers best Warriors, finish atop NBA Cup group Reuters"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Trail Blazers vs. Warriors Prediction: Preview, Injury Report, Advantages, X-Factors - Fadeaway World",
     "published": "2026-11-27T17:40:14+00:00",
     "summary": "Trail Blazers vs. Warriors Prediction: Preview, Injury Report, Advantages, X-Factors Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "5 Potential Destinations For Deni Avdija When He Inevitably Hits Free Agency In 2028 - Fadeaway World",
     "published": "2026-11-27T05:41:02+00:00",
     "summary": "5 Potential Destinations For Deni Avdija When He Inevitably Hits Free Agency In 2028 Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Barkley Questions Wizards Decision to Trade Deni Avdija - Limapagi",
     "published": "2026-11-27T04:32:02+00:00",
     "summary": "Barkley Questions Wizards Decision to Trade Deni Avdija Limapagi"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija's All-NBA play this season has Blazers fans feeling thankful - Hoops Habit",
     "published": "2026-11-26T20:00:00+00:00",
     "summary": "Deni Avdija's All-NBA play this season has Blazers fans feeling thankful Hoops Habit"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers' Deni Avdija: Teases triple-double in win - CBS Sports",
     "published": "2026-11-26T17:36:22+00:00",
     "summary": "Trail Blazers' Deni Avdija: Teases triple-double in win CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija News: Teases triple-double in win - RotoWire",
     "published": "2026-11-26T17:36:22+00:00",
     "summary": "Deni Avdija News: Teases triple-double in win RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Trail Blazers’ Deni Avdija Has Priceless Reaction to Shaq’s Hebrew - Yahoo Sports",
     "published": "2026-11-26T15:47:22+00:00",
     "summary": "Trail Blazers’ Deni Avdija Has Priceless Reaction to Shaq’s Hebrew Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Shaquille O’Neal shows off Hebrew skills in talk with Deni Avdija - The Times of Israel",
     "published": "2026-11-26T15:01:00+00:00",
     "summary": "Shaquille O’Neal shows off Hebrew skills in talk with Deni Avdija The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Highlights From Deni Avdija 33-Point Game - NBA.com",
     "published": "2026-11-26T14:39:40+00:00",
     "summary": "Highlights From Deni Avdija 33-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "NBA Cup Shocker: Charles Barkley Invokes Dražen Petrović While Blasting Wizards Over Deni Avdija’s Portland Explosion - NDTV Sports",
     "published": "2026-11-26T14:36:56+00:00",
     "summary": "NBA Cup Shocker: Charles Barkley Invokes Dražen Petrović While Blasting Wizards Over Deni Avdija’s Portland Explosion NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Sends Warning to NBA Rivals as Trail Blazers Hand Spurs First Road Loss of the Season - Sportskeeda",
     "published": "2026-11-26T13:39:00+00:00",
     "summary": "Deni Avdija Sends Warning to NBA Rivals as Trail Blazers Hand Spurs First Road Loss of the Season Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "'Baruch Hashem': Shaq Greets Deni Avdija in Hebrew After 33-Point Night - Haaretz",
     "published": "2026-11-26T10:47:00+00:00",
     "summary": "'Baruch Hashem': Shaq Greets Deni Avdija in Hebrew After 33-Point Night Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "\"He doesn't have a conscience\" – Charles Barkley compares Deni Avdija to Drazen Petrovic after his game-winner vs. Spurs - Basketball Network",
     "published": "2026-11-26T10:26:31+00:00",
     "summary": "\"He doesn't have a conscience\" – Charles Barkley compares Deni Avdija to Drazen Petrovic after his game-winner vs. Spurs Basketball Network"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Charles Barkley Gushes Over Deni Avdija After Portland Trail Blazers Beat Victor Wembanyama's San Antonio Spurs - NDTV Sports",
     "published": "2026-11-26T09:36:01+00:00",
     "summary": "Charles Barkley Gushes Over Deni Avdija After Portland Trail Blazers Beat Victor Wembanyama's San Antonio Spurs NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Charles Barkley Deni Avdija Comparison: ‘He reminds me of Dražen Petrović’ - Heavy.com",
     "published": "2026-11-26T09:12:34+00:00",
     "summary": "Charles Barkley Deni Avdija Comparison: ‘He reminds me of Dražen Petrović’ Heavy.com"
    }
   ]
  }
 ]
}
</input>