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
  "home": "Arsenal",
  "away": "Bournemouth",
  "kickoff_utc": "2026-12-13T14:00:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Brooklyn Nets",
  "away": "Boston Celtics",
  "kickoff_utc": "2026-12-13T20:00:00.000Z"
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
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "QPR",
     "away": "Watford",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "Preston NE",
     "away": "Middlesbrough",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "Stoke",
     "away": "West Brom",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T13:00:00Z",
     "home": "Levante",
     "away": "Alavés",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T14:00:00Z",
     "home": "Cagliari",
     "away": "Venezia FC",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "1. FC Köln",
     "away": "RB Leipzig",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "Dortmund",
     "away": "Augsburg",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "SC Paderborn",
     "away": "Elversberg",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "Stuttgart",
     "away": "Union Berlin",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Portsmouth",
     "away": "Birmingham",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Fulham",
     "away": "Brentford",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Millwall",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "West Ham",
     "away": "Bristol City",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Liverpool",
     "away": "Leeds United",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Ipswich Town",
     "away": "Newcastle",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Sheffield Utd",
     "away": "Burnley",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Charlton",
     "away": "Swansea",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Cardiff",
     "away": "Southampton",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Blackburn",
     "away": "Derby County",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T15:15:00Z",
     "home": "Villarreal",
     "away": "Rayo Vallecano",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Utrecht",
     "away": "Sittard",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Estoril Praia",
     "away": "Santa Clara",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T16:15:00Z",
     "home": "PSG",
     "away": "Paris FC",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T17:00:00Z",
     "home": "Lecce",
     "away": "Sassuolo",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T17:30:00Z",
     "home": "M'gladbach",
     "away": "Frankfurt",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T17:30:00Z",
     "home": "Man City",
     "away": "Chelsea",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T17:30:00Z",
     "home": "Málaga",
     "away": "Barça",
     "status": "FINISHED",
     "score": "0-6"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T17:45:00Z",
     "home": "Heerenveen",
     "away": "Go Ahead",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T18:00:00Z",
     "home": "Marítimo",
     "away": "Rio Ave",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Le Havre",
     "away": "Le Mans",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Nice",
     "away": "RC Lens",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Como 1907",
     "away": "Bologna",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Angers SCO",
     "away": "Strasbourg",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Brest",
     "away": "Troyes",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T20:00:00Z",
     "home": "Zwolle",
     "away": "Excelsior",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T20:00:00Z",
     "home": "Real Betis",
     "away": "Santander",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T20:30:00Z",
     "home": "Gil Vicente",
     "away": "Sporting CP",
     "status": "FINISHED",
     "score": "0-4"
    }
   ],
   "today": [
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T11:15:00Z",
     "home": "PSV",
     "away": "Telstar",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T11:30:00Z",
     "home": "Lazio",
     "away": "Roma",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T13:00:00Z",
     "home": "Atleti",
     "away": "Valencia",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T13:30:00Z",
     "home": "Willem II",
     "away": "Den Haag",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T13:30:00Z",
     "home": "Groningen",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "6-5"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Brighton Hove",
     "away": "Everton",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Inter",
     "away": "Torino",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Lorient",
     "away": "Lille",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Sunderland",
     "away": "Nottingham",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Lincoln City",
     "away": "Norwich",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Arsenal",
     "away": "Bournemouth",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T14:30:00Z",
     "home": "Mainz",
     "away": "Freiburg",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T15:15:00Z",
     "home": "Deportivo",
     "away": "Athletic",
     "status": "IN_PLAY",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Casa Pia",
     "away": "CD Nacional",
     "status": "IN_PLAY",
     "score": "0-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Moreirense",
     "away": "Famalicão",
     "status": "IN_PLAY",
     "score": "2-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T15:45:00Z",
     "home": "AZ",
     "away": "NEC",
     "status": "IN_PLAY",
     "score": "0-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Monaco",
     "status": "IN_PLAY",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Coventry City",
     "away": "Aston Villa",
     "status": "IN_PLAY",
     "score": "0-3"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Hoffenheim",
     "away": "Bayern",
     "status": "IN_PLAY",
     "score": "1-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T17:00:00Z",
     "home": "Parma",
     "away": "Fiorentina",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T17:30:00Z",
     "home": "Real Sociedad",
     "away": "Getafe",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T18:00:00Z",
     "home": "Vitória SC",
     "away": "Alverca",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T18:30:00Z",
     "home": "Bremen",
     "away": "Leverkusen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T19:00:00Z",
     "home": "Crystal Palace",
     "away": "Man United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T19:00:00Z",
     "home": "Ajax",
     "away": "Cambuur",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T19:45:00Z",
     "home": "Olympique Lyon",
     "away": "Marseille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T19:45:00Z",
     "home": "Napoli",
     "away": "Milan",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T20:00:00Z",
     "home": "Real Madrid",
     "away": "Osasuna",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T20:30:00Z",
     "home": "Porto",
     "away": "Amadora",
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
     "played": 15,
     "pts": 34,
     "gd": 13
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 15,
     "pts": 28,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 15,
     "pts": 27,
     "gd": 17
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 15,
     "pts": 26,
     "gd": 6
    },
    {
     "pos": 5,
     "team": "Brentford",
     "played": 15,
     "pts": 25,
     "gd": 15
    },
    {
     "pos": 6,
     "team": "Leeds United",
     "played": 15,
     "pts": 24,
     "gd": 7
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 17,
     "pts": 48,
     "gd": 50
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 16,
     "pts": 37,
     "gd": 25
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 17,
     "pts": 35,
     "gd": 15
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 16,
     "pts": 31,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 16,
     "pts": 26,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Athletic",
     "played": 16,
     "pts": 24,
     "gd": 9
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 13,
     "pts": 30,
     "gd": 12
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 13,
     "pts": 27,
     "gd": 21
    },
    {
     "pos": 3,
     "team": "Freiburg",
     "played": 13,
     "pts": 27,
     "gd": 14
    },
    {
     "pos": 4,
     "team": "Leverkusen",
     "played": 12,
     "pts": 25,
     "gd": 10
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 13,
     "pts": 22,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Frankfurt",
     "played": 13,
     "pts": 20,
     "gd": -3
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 15,
     "pts": 39,
     "gd": 21
    },
    {
     "pos": 2,
     "team": "Inter",
     "played": 15,
     "pts": 34,
     "gd": 19
    },
    {
     "pos": 3,
     "team": "Roma",
     "played": 15,
     "pts": 33,
     "gd": 27
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 14,
     "pts": 33,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 15,
     "pts": 32,
     "gd": 12
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 15,
     "pts": 27,
     "gd": 9
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 14,
     "pts": 35,
     "gd": 19
    },
    {
     "pos": 2,
     "team": "Marseille",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Paris FC",
     "played": 14,
     "pts": 24,
     "gd": 8
    },
    {
     "pos": 4,
     "team": "Olympique Lyon",
     "played": 13,
     "pts": 23,
     "gd": 6
    },
    {
     "pos": 5,
     "team": "Monaco",
     "played": 14,
     "pts": 23,
     "gd": 4
    },
    {
     "pos": 6,
     "team": "Stade Rennais",
     "played": 14,
     "pts": 23,
     "gd": 1
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "FINISHED",
      "score": "2-4"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "FINISHED",
      "score": "4-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-27T19:00:00Z",
      "home": "Crystal Palace",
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
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
      "status": "FINISHED",
      "score": "4-1"
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-1"
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
      "status": "FINISHED",
      "score": "0-6"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-19T20:00:00Z",
      "home": "Barça",
      "away": "Real Sociedad",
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
    "home": "Memphis Grizzlies",
    "away": "Milwaukee Bucks",
    "score": "136-103",
    "status": "Final"
   },
   {
    "home": "Washington Wizards",
    "away": "Charlotte Hornets",
    "score": "90-96",
    "status": "Final"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Orlando Magic",
    "score": "100-118",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Golden State Warriors",
    "score": "106-116",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "New York Knicks",
    "score": "104-98",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Minnesota Timberwolves",
    "score": "119-131",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Denver Nuggets",
    "score": "123-137",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Atlanta Hawks",
    "score": "114-121",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Brooklyn Nets",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-12-13T20:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-13T20:30:00Z"
   },
   {
    "home": "Indiana Pacers",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-13T22:00:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-13T23:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-14T00:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-14T02:00:00Z"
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
   "upcoming": [
    {
     "competition": "Leagues Cup",
     "kickoff_utc": "2027-08-04T20:00:00",
     "home": "Inter Miami",
     "away": "Tijuana",
     "score": null
    }
   ]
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
     "title": "Odegaard 9/10 but who got 4? Player ratings for Arsenal v Bournemouth",
     "published": "2026-12-13T15:56:27+00:00",
     "summary": "How Arsenal and Bournemouth's players rated in their Premier League match."
    },
    {
     "ref": "bbc_football#1",
     "title": "Have Hayes' once-intimidating USA lost their aura?",
     "published": "2026-12-13T08:42:42+00:00",
     "summary": "The United States are powerhouses of women's football and head into the 2027 Women's World Cup as record four-time winners - but have they lost their aura?"
    },
    {
     "ref": "bbc_football#2",
     "title": "Have Hayes' once-intimidating USA lost their aura?",
     "published": "2026-12-13T08:42:42+00:00",
     "summary": "The United States are powerhouses of women's football and head into the 2027 Women's World Cup as record four-time winners - but have they lost their aura?"
    },
    {
     "ref": "bbc_football#3",
     "title": "How fans versus owners battle gives Pochettino opportunity at Man Utd",
     "published": "2026-12-13T07:39:01+00:00",
     "summary": "Tony Pulis explains why Mauricio Pochettino's situation at Manchester United shows managers are not just tacticians and psychologists - they have to be politicians and peacemakers too."
    },
    {
     "ref": "bbc_football#4",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-13T07:10:23+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#5",
     "title": "Should Liverpool be concerned about a lack of goals at home?",
     "published": "2026-12-13T00:08:02+00:00",
     "summary": "Speaking on Match of the Day, Thomas Hitzlsperger discusses whether Liverpool should be concerned about their home form after another match in which they failed to score at Anfield in the Premier League."
    },
    {
     "ref": "bbc_football#6",
     "title": "Is Fernandez-Pardo the solution for Newcastle's striker problem?",
     "published": "2026-12-12T23:47:35+00:00",
     "summary": "Speaking on Match of the Day, former Premier League midfielder Thomas Hitzlsperger says Matias Fernandez-Pardo could be the answer to Newcastle's goal-scoring problems after the Belgium striker scored twice in their 3-0 win at Ipswich Town."
    },
    {
     "ref": "bbc_football#7",
     "title": "Is Lewis-Potter forcing his way into England contention?",
     "published": "2026-12-12T23:41:18+00:00",
     "summary": "Conor Coady looks at how impressive Keane Lewis-Potter was in Brentford's win at Fulham and asks if he is forcing his way in to the England set-up."
    },
    {
     "ref": "bbc_football#8",
     "title": "Catch up on Saturday's Match of the Day",
     "published": "2026-12-12T23:30:45+00:00",
     "summary": "With Man City v Chelsea, Liverpool v Leeds, Ipswich v Newcastle and Fulham v Brentford"
    },
    {
     "ref": "bbc_football#9",
     "title": "MacPhee proves key as Chelsea enjoy set-piece success - analysis",
     "published": "2026-12-12T23:30:45+00:00",
     "summary": "Speaking on Match of the Day, Conor Coady and Thomas Hitzlsperger analyse how impressive Chelsea's set-piece routines were, and the impact of coach Austin MacPhee, following their 3-3 draw at Manchester City."
    },
    {
     "ref": "bbc_football#10",
     "title": "Drama, chaos and uncertainty - a game to sum up Man City's season",
     "published": "2026-12-12T21:19:01+00:00",
     "summary": "Manchester City's dramatic 3-3 draw against Chelsea sums up Enzo Maresca's side's chaotic season and 101 minutes of action encapsulates the lack of control they possess both on and off the pitch."
    },
    {
     "ref": "bbc_football#11",
     "title": "No Lankshear, no problem for Boro - Sam Parkin's EFL takeaways",
     "published": "2026-12-12T21:04:19+00:00",
     "summary": "Final score pundit and former Swindon, Luton and Northampton striker Sam Parkin selects his takeaways from the Championship, League One and League Two."
    },
    {
     "ref": "bbc_football#12",
     "title": "Man City draw with Chelsea in six-goal thriller after late own goal",
     "published": "2026-12-12T21:01:48+00:00",
     "summary": "An own goal from Levi Colwill six minutes from time helps Manchester City secure a 3-3 draw against Chelsea in the Premier League, in an eventful and contentious match at Etihad Stadium."
    },
    {
     "ref": "bbc_football#13",
     "title": "Jesus scores double as Barcelona put six past Malaga",
     "published": "2026-12-12T20:42:26+00:00",
     "summary": "Fermin Lopez and Gabriel Jesus both score twice as Barcelona demolish bottom club Malaga to go 11 points clear at the top of La Liga."
    },
    {
     "ref": "bbc_football#14",
     "title": "Verbruggen on Man Utd radar - Sunday's gossip",
     "published": "2026-12-12T20:33:13+00:00",
     "summary": "Brighton goalkeeper Bart Verbruggen is a target for Manchester United, Juventus are eyeing Nottingham Forest's Liam Delap, plus more."
    },
    {
     "ref": "bbc_football#15",
     "title": "Ipswich drop into relegation zone as Newcastle cruise to victory",
     "published": "2026-12-12T19:59:32+00:00",
     "summary": "Matias Fernandez-Pardo scores his first Premier League goals for Newcastle as the away side cruise past Ipswich Town 3-0 at Portman Road - a defeat which sees Ipswich drop into the Premier League relegation zone."
    },
    {
     "ref": "bbc_football#16",
     "title": "Brentford move into top four with comfortable win at Fulham",
     "published": "2026-12-12T19:59:28+00:00",
     "summary": "Jaidon Anthony and Keane Lewis-Potter score early to guide Brentford to a comfortable 2-0 win at local rivals Fulham - a victory which moves the away side into the top four of the Premier League."
    },
    {
     "ref": "bbc_football#17",
     "title": "Liverpool frustrated by Leeds in goalless draw at Anfield",
     "published": "2026-12-12T19:59:25+00:00",
     "summary": "Liverpool's indifferent form continues as they're held to a goalless draw by Leeds United at Anfield in the Premier League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Lewis-Potter catches the eye in front of Tuchel",
     "published": "2026-12-12T19:54:58+00:00",
     "summary": "Brentford defender Keane Lewis-Potter caps an eye-catching display against Fulham with a goal in front of England boss Thomas Tuchel."
    },
    {
     "ref": "bbc_football#19",
     "title": "Rogers and Palmer shine against former club - Man City v Chelsea player ratings",
     "published": "2026-12-12T19:34:49+00:00",
     "summary": "How Manchester City and Chelsea players rated in their thrilling 3-3 Premier League match."
    },
    {
     "ref": "bbc_football#20",
     "title": "What does league meeting tell us about Hibs v Rangers final?",
     "published": "2026-12-12T19:16:03+00:00",
     "summary": "Away from the VAR controversies, Hibs and Rangers' league meeting poses questions for Sunday's repeat contest in the League Cup final."
    },
    {
     "ref": "bbc_football#21",
     "title": "Liverpool's goalscoring problems prove costly for Iraola",
     "published": "2026-12-12T19:03:24+00:00",
     "summary": "Liverpool failed to score at Anfield for the fourth time in the Premier League this season in the draw with Leeds. Do they have a goal problem?"
    },
    {
     "ref": "bbc_football#22",
     "title": "'Pathetic' and 'humiliating' - pressure increases on O'Neil after loss",
     "published": "2026-12-12T18:51:30+00:00",
     "summary": "Ipswich's defending against Newcastle is described as \"pathetic\" and \"humiliating\" as pressure increases on boss Gary O'Neil following their latest loss."
    },
    {
     "ref": "bbc_football#23",
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    },
    {
     "ref": "bbc_football#24",
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "\"I warned them in MLS and they didn't believe me\": Messi's bodyguard reveals details of his difficult job - Goal.com",
     "published": "2026-12-13T16:03:14+00:00",
     "summary": "\"I warned them in MLS and they didn't believe me\": Messi's bodyguard reveals details of his difficult job Goal.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi Emerges as Strong Frontrunner for Historic Third Consecutive MLS MVP Award - Soy Futbol",
     "published": "2026-12-13T15:59:52+00:00",
     "summary": "Lionel Messi Emerges as Strong Frontrunner for Historic Third Consecutive MLS MVP Award Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "'I warned them in MLS and they didn't believe me': Messi's bodyguard reveals details of his extraordinary mission - Goal.com",
     "published": "2026-12-13T15:53:26+00:00",
     "summary": "'I warned them in MLS and they didn't believe me': Messi's bodyguard reveals details of his extraordinary mission Goal.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Sorensen: Whitecaps have 'unbelievable' chance to win MLS Cup - beIN SPORTS",
     "published": "2026-12-13T15:40:17+00:00",
     "summary": "Sorensen: Whitecaps have 'unbelievable' chance to win MLS Cup beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami opens negotiations with River Plate to keep Matías Galarza Fonda alongside Lionel Messi in 2027 - Soy Futbol",
     "published": "2026-12-13T15:39:04+00:00",
     "summary": "Inter Miami opens negotiations with River Plate to keep Matías Galarza Fonda alongside Lionel Messi in 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi Evaluates His Professional Future at Inter Miami Following the 2026 Campaign - Soy Futbol",
     "published": "2026-12-13T15:31:37+00:00",
     "summary": "Lionel Messi Evaluates His Professional Future at Inter Miami Following the 2026 Campaign Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Vancouver Whitecaps 2-0 St. Louis City SC: White double seals MLS Cup return - beIN SPORTS",
     "published": "2026-12-13T10:41:48+00:00",
     "summary": "Vancouver Whitecaps 2-0 St. Louis City SC: White double seals MLS Cup return beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Wayne Rooney’s Prediction About Lionel Messi and Major League Soccer Looks Interesting Now - GiveMeSport",
     "published": "2026-12-13T10:40:58+00:00",
     "summary": "Wayne Rooney’s Prediction About Lionel Messi and Major League Soccer Looks Interesting Now GiveMeSport"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Luis Suarez in talks to extend Miami stay as Enzo González eyes Atlanta loan - ReadFootball",
     "published": "2026-12-13T09:35:00+00:00",
     "summary": "Luis Suarez in talks to extend Miami stay as Enzo González eyes Atlanta loan ReadFootball"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "The Whitecaps and the Revolution advance to the MLS final - voz.us",
     "published": "2026-12-13T09:08:13+00:00",
     "summary": "The Whitecaps and the Revolution advance to the MLS final voz.us"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Promise kept! How German legend Thomas Muller predicted Vancouver Whitecaps' return to MLS Cup glory - LiveScore",
     "published": "2026-12-13T09:01:17+00:00",
     "summary": "Promise kept! How German legend Thomas Muller predicted Vancouver Whitecaps' return to MLS Cup glory LiveScore"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Luis Suarez offered Inter Miami contract extension after 2026 deal expires - 懂球帝",
     "published": "2026-12-13T07:05:00+00:00",
     "summary": "Luis Suarez offered Inter Miami contract extension after 2026 deal expires 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Jamaica to Face United States in Friendly at Inter Miami CF Stadium on December 13 - Wisevoter",
     "published": "2026-12-13T06:30:00+00:00",
     "summary": "Jamaica to Face United States in Friendly at Inter Miami CF Stadium on December 13 Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi poised to make history in MLS with a third consecutive MVP award - Tribuna.com",
     "published": "2026-12-13T06:14:00+00:00",
     "summary": "Lionel Messi poised to make history in MLS with a third consecutive MVP award Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "LA Galaxy (ZEUS) v Inter Miami CF (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T05:34:32+00:00",
     "summary": "LA Galaxy (ZEUS) v Inter Miami CF (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Lionel Messi admits motivation struggle, will take career year by year - 懂球帝",
     "published": "2026-12-13T05:19:00+00:00",
     "summary": "Lionel Messi admits motivation struggle, will take career year by year 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Brian White's brace lifts Whitecaps to second straight MLS Cup final - Miami Herald",
     "published": "2026-12-13T05:04:04+00:00",
     "summary": "Brian White's brace lifts Whitecaps to second straight MLS Cup final Miami Herald"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Brian White leads Whitecaps past St. Louis, back to MLS Cup - CBS Sports",
     "published": "2026-12-13T04:22:00+00:00",
     "summary": "Brian White leads Whitecaps past St. Louis, back to MLS Cup CBS Sports"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "White fires Vancouver Whitecaps back to MLS Cup final, to take on New England - ESPN Philippines",
     "published": "2026-12-13T04:19:57+00:00",
     "summary": "White fires Vancouver Whitecaps back to MLS Cup final, to take on New England ESPN Philippines"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times - Goal.com",
     "published": "2026-12-13T04:13:55+00:00",
     "summary": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times Goal.com"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "New York City FC (TEMPEST) v Inter Miami CF (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T04:08:16+00:00",
     "summary": "New York City FC (TEMPEST) v Inter Miami CF (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF (DECIMATOR) v LA Galaxy (ZEUS) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T04:08:16+00:00",
     "summary": "Inter Miami CF (DECIMATOR) v LA Galaxy (ZEUS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF (KINGSLAYER) v LA Galaxy (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T02:50:47+00:00",
     "summary": "Inter Miami CF (KINGSLAYER) v LA Galaxy (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "New York City FC (PILLAR) v Inter Miami CF (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T01:52:36+00:00",
     "summary": "New York City FC (PILLAR) v Inter Miami CF (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "LA Galaxy (DIRECTOR) v Inter Miami CF (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T01:37:54+00:00",
     "summary": "LA Galaxy (DIRECTOR) v Inter Miami CF (KINGSLAYER) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija approaches triple-double in Saturday's loss - FantasyPros",
     "published": "2026-12-13T13:40:58+00:00",
     "summary": "Deni Avdija approaches triple-double in Saturday's loss FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more - HoopsHype",
     "published": "2026-12-13T13:32:00+00:00",
     "summary": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T10:19:00+00:00",
     "summary": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija with the 3-pointer - NBA.com",
     "published": "2026-12-13T09:29:16+00:00",
     "summary": "Deni Avdija with the 3-pointer NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T06:49:00+00:00",
     "summary": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim - ClutchPoints",
     "published": "2026-12-13T06:21:45+00:00",
     "summary": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 - Times Union",
     "published": "2026-12-13T05:53:45+00:00",
     "summary": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 Times Union"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers' Deni Avdija: Collects seventh double-double of season - CBS Sports",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Trail Blazers' Deni Avdija: Collects seventh double-double of season CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija News: Collects seventh double-double of season - RotoWire",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Deni Avdija News: Collects seventh double-double of season RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija nails it from behind the arc, 12/12/2026 - Yahoo Sports",
     "published": "2026-12-13T05:42:53+00:00",
     "summary": "Deni Avdija nails it from behind the arc, 12/12/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija elevates for the big-time block - ESPN",
     "published": "2026-12-13T05:27:28+00:00",
     "summary": "Deni Avdija elevates for the big-time block ESPN"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-13T05:22:46+00:00",
     "summary": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija gets the hoop and the harm - ESPN",
     "published": "2026-12-13T04:15:35+00:00",
     "summary": "Deni Avdija gets the hoop and the harm ESPN"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija nails the triple vs. Atlanta Hawks - ESPN",
     "published": "2026-12-13T03:45:55+00:00",
     "summary": "Deni Avdija nails the triple vs. Atlanta Hawks ESPN"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team - 懂球帝",
     "published": "2026-12-12T20:47:00+00:00",
     "summary": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-12T15:44:21+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market - Robinhood",
     "published": "2026-12-12T14:05:15+00:00",
     "summary": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Atlanta vs Portland: Points - Coinbase",
     "published": "2026-12-12T04:50:00+00:00",
     "summary": "Atlanta vs Portland: Points Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings - Haaretz",
     "published": "2026-12-12T01:11:00+00:00",
     "summary": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-11T10:07:59+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - BVM Sports",
     "published": "2026-12-11T04:41:45+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Trail Blazers' Deni Avdija: Plagued by turnovers - CBS Sports",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Trail Blazers' Deni Avdija: Plagued by turnovers CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija News: Plagued by turnovers - RotoWire",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Deni Avdija News: Plagued by turnovers RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija scores 27 in blowout loss to Mavs - NBC Sports",
     "published": "2026-12-11T03:57:00+00:00",
     "summary": "Deni Avdija scores 27 in blowout loss to Mavs NBC Sports"
    }
   ]
  }
 ]
}
</input>