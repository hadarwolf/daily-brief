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
     "home": "Stoke",
     "away": "West Brom",
     "status": "FINISHED",
     "score": "1-0"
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
     "home": "Dortmund",
     "away": "Augsburg",
     "status": "FINISHED",
     "score": "4-2"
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
     "home": "Stuttgart",
     "away": "Union Berlin",
     "status": "FINISHED",
     "score": "2-1"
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
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Brest",
     "away": "Troyes",
     "status": "FINISHED",
     "score": "0-1"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T20:00:00Z",
     "home": "Zwolle",
     "away": "Excelsior",
     "status": "FINISHED",
     "score": "0-2"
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
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T11:30:00Z",
     "home": "Lazio",
     "away": "Roma",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T13:00:00Z",
     "home": "Atleti",
     "away": "Valencia",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T13:30:00Z",
     "home": "Willem II",
     "away": "Den Haag",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T13:30:00Z",
     "home": "Groningen",
     "away": "Feyenoord",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Inter",
     "away": "Torino",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Lorient",
     "away": "Lille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Sunderland",
     "away": "Nottingham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Lincoln City",
     "away": "Norwich",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Brighton Hove",
     "away": "Everton",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Arsenal",
     "away": "Bournemouth",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T14:30:00Z",
     "home": "Mainz",
     "away": "Freiburg",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T15:15:00Z",
     "home": "Deportivo",
     "away": "Athletic",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Moreirense",
     "away": "Famalicão",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Casa Pia",
     "away": "CD Nacional",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T15:45:00Z",
     "home": "AZ",
     "away": "NEC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Monaco",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Coventry City",
     "away": "Aston Villa",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Hoffenheim",
     "away": "Bayern",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T17:00:00Z",
     "home": "Parma",
     "away": "Fiorentina",
     "status": "TIMED",
     "score": null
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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T19:45:00Z",
     "home": "Napoli",
     "away": "Milan",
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
     "played": 14,
     "pts": 31,
     "gd": 10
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
     "team": "Liverpool",
     "played": 15,
     "pts": 26,
     "gd": 6
    },
    {
     "pos": 4,
     "team": "Brentford",
     "played": 15,
     "pts": 25,
     "gd": 15
    },
    {
     "pos": 5,
     "team": "Brighton Hove",
     "played": 14,
     "pts": 24,
     "gd": 16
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
     "played": 16,
     "pts": 34,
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
     "team": "Villarreal",
     "played": 16,
     "pts": 24,
     "gd": 6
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
     "played": 12,
     "pts": 26,
     "gd": 21
    },
    {
     "pos": 3,
     "team": "Leverkusen",
     "played": 12,
     "pts": 25,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Freiburg",
     "played": 12,
     "pts": 24,
     "gd": 11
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
     "played": 14,
     "pts": 36,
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
     "played": 13,
     "pts": 23,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Lille",
     "played": 13,
     "pts": 22,
     "gd": 5
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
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
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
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
    "score": "83-71",
    "status": "4th Qtr"
   },
   {
    "home": "Phoenix Suns",
    "away": "Minnesota Timberwolves",
    "score": "69-83",
    "status": "3rd Qtr"
   },
   {
    "home": "Utah Jazz",
    "away": "Denver Nuggets",
    "score": "44-53",
    "status": "2nd Qtr"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Atlanta Hawks",
    "score": "29-19",
    "status": "1st Qtr"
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
     "title": "Should Liverpool be concerned about a lack of goals at home?",
     "published": "2026-12-13T00:08:02+00:00",
     "summary": "Speaking on Match of the Day, Thomas Hitzlsperger discusses whether Liverpool should be concerned about their home form after another match in which they failed to score at Anfield in the Premier League."
    },
    {
     "ref": "bbc_football#1",
     "title": "Is Fernandez-Pardo the solution for Newcastle's striker problem?",
     "published": "2026-12-12T23:47:35+00:00",
     "summary": "Speaking on Match of the Day, former Premier League midfielder Thomas Hitzlsperger says Matias Fernandez-Pardo could be the answer to Newcastle's goal-scoring problems after the Belgium striker scored twice in their 3-0 win at Ipswich Town."
    },
    {
     "ref": "bbc_football#2",
     "title": "Is Lewis-Potter forcing his way into England contention?",
     "published": "2026-12-12T23:41:18+00:00",
     "summary": "Conor Coady looks at how impressive Keane Lewis-Potter was in Brentford's win at Fulham and asks if he is forcing his way in to the England set-up."
    },
    {
     "ref": "bbc_football#3",
     "title": "Catch up on Saturday's Match of the Day",
     "published": "2026-12-12T23:30:45+00:00",
     "summary": "With Man City v Chelsea, Liverpool v Leeds, Ipswich v Newcastle and Fulham v Brentford"
    },
    {
     "ref": "bbc_football#4",
     "title": "MacPhee proves key as Chelsea enjoy set-piece success - analysis",
     "published": "2026-12-12T23:30:45+00:00",
     "summary": "Speaking on Match of the Day, Conor Coady and Thomas Hitzlsperger analyse how impressive Chelsea's set-piece routines were, and the impact of coach Austin MacPhee, following their 3-3 draw at Manchester City."
    },
    {
     "ref": "bbc_football#5",
     "title": "Drama, chaos and uncertainty - a game to sum up Man City's season",
     "published": "2026-12-12T21:19:01+00:00",
     "summary": "Manchester City's dramatic 3-3 draw against Chelsea sums up Enzo Maresca's side's chaotic season and 101 minutes of action encapsulates the lack of control they possess both on and off the pitch."
    },
    {
     "ref": "bbc_football#6",
     "title": "No Lankshear, no problem for Boro - Sam Parkin's EFL takeaways",
     "published": "2026-12-12T21:04:19+00:00",
     "summary": "Final score pundit and former Swindon, Luton and Northampton striker Sam Parkin selects his takeaways from the Championship, League One and League Two."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man City draw with Chelsea in six-goal thriller after late own goal",
     "published": "2026-12-12T21:01:48+00:00",
     "summary": "An own goal from Levi Colwill six minutes from time helps Manchester City secure a 3-3 draw against Chelsea in the Premier League, in an eventful and contentious match at Etihad Stadium."
    },
    {
     "ref": "bbc_football#8",
     "title": "Jesus scores double as Barcelona put six past Malaga",
     "published": "2026-12-12T20:42:26+00:00",
     "summary": "Fermin Lopez and Gabriel Jesus both score twice as Barcelona demolish bottom club Malaga to go 11 points clear at the top of La Liga."
    },
    {
     "ref": "bbc_football#9",
     "title": "Verbruggen on Man Utd radar - Sunday's gossip",
     "published": "2026-12-12T20:33:13+00:00",
     "summary": "Brighton goalkeeper Bart Verbruggen is a target for Manchester United, Juventus are eyeing Nottingham Forest's Liam Delap, plus more."
    },
    {
     "ref": "bbc_football#10",
     "title": "Ipswich drop into relegation zone as Newcastle cruise to victory",
     "published": "2026-12-12T19:59:32+00:00",
     "summary": "Matias Fernandez-Pardo scores his first Premier League goals for Newcastle as the away side cruise past Ipswich Town 3-0 at Portman Road - a defeat which sees Ipswich drop into the Premier League relegation zone."
    },
    {
     "ref": "bbc_football#11",
     "title": "Brentford move into top four with comfortable win at Fulham",
     "published": "2026-12-12T19:59:28+00:00",
     "summary": "Jaidon Anthony and Keane Lewis-Potter score early to guide Brentford to a comfortable 2-0 win at local rivals Fulham - a victory which moves the away side into the top four of the Premier League."
    },
    {
     "ref": "bbc_football#12",
     "title": "Liverpool frustrated by Leeds in goalless draw at Anfield",
     "published": "2026-12-12T19:59:25+00:00",
     "summary": "Liverpool's indifferent form continues as they're held to a goalless draw by Leeds United at Anfield in the Premier League."
    },
    {
     "ref": "bbc_football#13",
     "title": "Lewis-Potter catches the eye in front of Tuchel",
     "published": "2026-12-12T19:54:58+00:00",
     "summary": "Brentford defender Keane Lewis-Potter caps an eye-catching display against Fulham with a goal in front of England boss Thomas Tuchel."
    },
    {
     "ref": "bbc_football#14",
     "title": "Rogers and Palmer shine against former club - Man City v Chelsea player ratings",
     "published": "2026-12-12T19:34:49+00:00",
     "summary": "How Manchester City and Chelsea players rated in their thrilling 3-3 Premier League match."
    },
    {
     "ref": "bbc_football#15",
     "title": "What does league meeting tell us about Hibs v Rangers final?",
     "published": "2026-12-12T19:16:03+00:00",
     "summary": "Away from the VAR controversies, Hibs and Rangers' league meeting poses questions for Sunday's repeat contest in the League Cup final."
    },
    {
     "ref": "bbc_football#16",
     "title": "What does league meeting tell us about Hibs v Rangers final?",
     "published": "2026-12-12T19:16:03+00:00",
     "summary": "Away from the VAR controversies, Hibs and Rangers' league meeting poses questions for Sunday's repeat contest in the League Cup final."
    },
    {
     "ref": "bbc_football#17",
     "title": "What would a trophy mean for McInnes' Rangers?",
     "published": "2026-12-12T19:04:12+00:00",
     "summary": "What would a trophy mean for Derek McInnes' Rangers, as they prepare to take on Hibernian in the Scottish League Cup final?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Liverpool's goalscoring problems prove costly for Iraola",
     "published": "2026-12-12T19:03:24+00:00",
     "summary": "Liverpool failed to score at Anfield for the fourth time in the Premier League this season in the draw with Leeds. Do they have a goal problem?"
    },
    {
     "ref": "bbc_football#19",
     "title": "'Pathetic' and 'humiliating' - pressure increases on O'Neil after loss",
     "published": "2026-12-12T18:51:30+00:00",
     "summary": "Ipswich's defending against Newcastle is described as \"pathetic\" and \"humiliating\" as pressure increases on boss Gary O'Neil following their latest loss."
    },
    {
     "ref": "bbc_football#20",
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    },
    {
     "ref": "bbc_football#21",
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    },
    {
     "ref": "bbc_football#22",
     "title": "'Every team wants to beat us' - Bronze praises Chelsea spirit",
     "published": "2026-12-12T15:45:29+00:00",
     "summary": "Lucy Bronze says Chelsea must maintain high standards as a 5-1 win against London City Lionesses puts them five points clear in the Women's Super League."
    },
    {
     "ref": "bbc_football#23",
     "title": "Chelsea's five-star statement win against London City",
     "published": "2026-12-12T15:28:40+00:00",
     "summary": "Chelsea tighten their grip on top spot in the Women's Super League with a statement victory over high-flying London City Lionesses at Stamford Bridge."
    },
    {
     "ref": "bbc_football#24",
     "title": "Is teenage superstar Lamine Yamal at risk of burnout?",
     "published": "2026-12-12T08:31:45+00:00",
     "summary": "Barcelona and Spain have a generational talent in Lamine Yamal, but a growing list of fitness problems and a huge workload are raising questions about how carefully his career is being managed."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF (KINGSLAYER) v LA Galaxy (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T02:50:47+00:00",
     "summary": "Inter Miami CF (KINGSLAYER) v LA Galaxy (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (PILLAR) v Inter Miami CF (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T01:52:36+00:00",
     "summary": "New York City FC (PILLAR) v Inter Miami CF (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "LA Galaxy (DIRECTOR) v Inter Miami CF (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T01:37:54+00:00",
     "summary": "LA Galaxy (DIRECTOR) v Inter Miami CF (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (KINGSLAYER) v Whitecaps FC (ASHE) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T01:37:54+00:00",
     "summary": "Inter Miami CF (KINGSLAYER) v Whitecaps FC (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "MLS Transfer news LIVE: Suárez to stay in Miami? Enso González wants Atlanta move - https://www.transfermarkt.us/",
     "published": "2026-12-13T01:35:21+00:00",
     "summary": "MLS Transfer news LIVE: Suárez to stay in Miami? Enso González wants Atlanta move https://www.transfermarkt.us/"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (KINGSLAYER) v New York City FC (PILLAR) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T00:54:21+00:00",
     "summary": "Inter Miami CF (KINGSLAYER) v New York City FC (PILLAR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "USAvsJAM 12-13-2026 | MLS Match Recap - MLSsoccer.com",
     "published": "2026-12-13T00:50:54+00:00",
     "summary": "USAvsJAM 12-13-2026 | MLS Match Recap MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami Begins 2027 Roster Reset With Key Negotiations and Contract Options Exercised - Yahoo Sports",
     "published": "2026-12-13T00:20:00+00:00",
     "summary": "Inter Miami Begins 2027 Roster Reset With Key Negotiations and Contract Options Exercised Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Whitecaps FC (ASHE) v Inter Miami CF (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T23:56:11+00:00",
     "summary": "Whitecaps FC (ASHE) v Inter Miami CF (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Messi Back to Barcelona on a Six-Month Deal? What We Know About the Rumor - Around Prague",
     "published": "2026-12-12T23:34:11+00:00",
     "summary": "Messi Back to Barcelona on a Six-Month Deal? What We Know About the Rumor Around Prague"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "One year after Lionel Messi, will Thomas Müller be the next world-class star to lift the MLS Cup? - Diario AS",
     "published": "2026-12-12T21:34:20+00:00",
     "summary": "One year after Lionel Messi, will Thomas Müller be the next world-class star to lift the MLS Cup? Diario AS"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Cristiano Ronaldo now just 11 goals away from 1,000 and is much closer than Lionel Messi - Bolavip US",
     "published": "2026-12-12T21:01:23+00:00",
     "summary": "Cristiano Ronaldo now just 11 goals away from 1,000 and is much closer than Lionel Messi Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times - Goal.com",
     "published": "2026-12-12T16:17:22+00:00",
     "summary": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times Goal.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami’s offseason rebuild: Five positions the club needs to strengthen for the 2027 MLS season - Pasión Fútbol",
     "published": "2026-12-12T16:07:45+00:00",
     "summary": "Inter Miami’s offseason rebuild: Five positions the club needs to strengthen for the 2027 MLS season Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi finishes 2026 with 30 goals for Inter Miami despite early MLS Cup Playoff exit - Pasión Fútbol",
     "published": "2026-12-12T16:04:33+00:00",
     "summary": "Lionel Messi finishes 2026 with 30 goals for Inter Miami despite early MLS Cup Playoff exit Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Cristian “Kily” González’s future at Inter Miami: The numbers raising questions about his continuity - Pasión Fútbol",
     "published": "2026-12-12T16:00:23+00:00",
     "summary": "Cristian “Kily” González’s future at Inter Miami: The numbers raising questions about his continuity Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Rodrigo De Paul remains under contract with Inter Miami amid Racing transfer rumors - Pasión Fútbol",
     "published": "2026-12-12T15:56:38+00:00",
     "summary": "Rodrigo De Paul remains under contract with Inter Miami amid Racing transfer rumors Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami confirms contract talks with Luis Suárez for the 2027 MLS season - Pasión Fútbol",
     "published": "2026-12-12T15:46:43+00:00",
     "summary": "Inter Miami confirms contract talks with Luis Suárez for the 2027 MLS season Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Jake Bostwick Knocks Out Zach Juusola in Round Two at Gamebred FC Miami Event - Wisevoter",
     "published": "2026-12-12T15:30:00+00:00",
     "summary": "Jake Bostwick Knocks Out Zach Juusola in Round Two at Gamebred FC Miami Event Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami Still Negotiating New Deal With Luis Suarez After Contract Expiry - Wisevoter",
     "published": "2026-12-12T11:08:00+00:00",
     "summary": "Inter Miami Still Negotiating New Deal With Luis Suarez After Contract Expiry Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "2027 Inter Miami CF Roster Decisions & Offseason Guide - Spotrac",
     "published": "2026-12-12T10:45:25+00:00",
     "summary": "2027 Inter Miami CF Roster Decisions & Offseason Guide Spotrac"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami remain in talks with Luis Suarez over new deal for 2027 - reports - Tribuna.com",
     "published": "2026-12-12T10:43:00+00:00",
     "summary": "Inter Miami remain in talks with Luis Suarez over new deal for 2027 - reports Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Vancouver Whitecaps vs St. Louis City - beIN SPORTS",
     "published": "2026-12-12T09:22:34+00:00",
     "summary": "Vancouver Whitecaps vs St. Louis City beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Lionel Messi earns more than double an entire MLS team's payroll as new salary figures are revealed - Lente Desportiva",
     "published": "2026-12-12T08:00:00+00:00",
     "summary": "Lionel Messi earns more than double an entire MLS team's payroll as new salary figures are revealed Lente Desportiva"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Miami vs. Tijuana (4 Aug, 2027) Live Score - ESPN",
     "published": "2026-12-12T05:45:06+00:00",
     "summary": "Miami vs. Tijuana (4 Aug, 2027) Live Score ESPN"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim - ClutchPoints",
     "published": "2026-12-13T02:12:19+00:00",
     "summary": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Atlanta Hawks @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-12T22:27:39+00:00",
     "summary": "Atlanta Hawks @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team - 懂球帝",
     "published": "2026-12-12T20:47:00+00:00",
     "summary": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-12T15:44:21+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 - Sports Illustrated",
     "published": "2026-12-12T15:30:00+00:00",
     "summary": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "905 122-111 Nets (12 Dec, 2026) Play-by-Play - ESPN Philippines",
     "published": "2026-12-12T04:23:10+00:00",
     "summary": "905 122-111 Nets (12 Dec, 2026) Play-by-Play ESPN Philippines"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings - Haaretz",
     "published": "2026-12-12T01:11:00+00:00",
     "summary": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "3 Observations in Blazers Blowout Loss vs. Mavericks - Yahoo Sports",
     "published": "2026-12-11T14:00:05+00:00",
     "summary": "3 Observations in Blazers Blowout Loss vs. Mavericks Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija scores 27 in blowout loss to Mavs - NBC Sports",
     "published": "2026-12-11T10:26:57+00:00",
     "summary": "Deni Avdija scores 27 in blowout loss to Mavs NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-11T10:07:59+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - BVM Sports",
     "published": "2026-12-11T04:41:45+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Trail Blazers fall flat in Dallas - KATU",
     "published": "2026-12-11T04:23:07+00:00",
     "summary": "Trail Blazers fall flat in Dallas KATU"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Trail Blazers' Deni Avdija: Plagued by turnovers - CBS Sports",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Trail Blazers' Deni Avdija: Plagued by turnovers CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija News: Plagued by turnovers - RotoWire",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Deni Avdija News: Plagued by turnovers RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija finishes through contact, 12/10/2026 - Yahoo Sports",
     "published": "2026-12-11T03:47:33+00:00",
     "summary": "Deni Avdija finishes through contact, 12/10/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner - Dallas Hoops Journal",
     "published": "2026-12-11T00:12:23+00:00",
     "summary": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard - roundtable.io",
     "published": "2026-12-10T20:44:18+00:00",
     "summary": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' - The Jerusalem Post",
     "published": "2026-12-10T20:00:00+00:00",
     "summary": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team - 懂球帝",
     "published": "2026-12-10T17:48:00+00:00",
     "summary": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks - Yahoo Sports",
     "published": "2026-12-10T17:38:29+00:00",
     "summary": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play - ESPN",
     "published": "2026-12-10T17:00:00+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    }
   ]
  }
 ]
}
</input>