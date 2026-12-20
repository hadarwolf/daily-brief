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
  "away": "Man United",
  "kickoff_utc": "2026-12-20T16:30:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Brooklyn Nets",
  "away": "Washington Wizards",
  "kickoff_utc": "2026-12-20T20:00:00.000Z"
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
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Brentford",
     "away": "Newcastle",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Millwall",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Swansea",
     "away": "Preston NE",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Bristol City",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Birmingham",
     "away": "West Ham",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Watford",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T13:00:00Z",
     "home": "Sevilla FC",
     "away": "Santander",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T14:00:00Z",
     "home": "Sassuolo",
     "away": "Parma",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Mainz",
     "away": "1. FC Köln",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Elversberg",
     "away": "HSV",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Augsburg",
     "away": "SC Paderborn",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Leverkusen",
     "away": "Frankfurt",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Southampton",
     "away": "Blackburn",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Derby County",
     "away": "Lincoln City",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Norwich",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Man City",
     "away": "Hull City",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Burnley",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Leeds United",
     "away": "Fulham",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Middlesbrough",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Bournemouth",
     "away": "Coventry City",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Wrexham",
     "away": "QPR",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T15:15:00Z",
     "home": "Valencia",
     "away": "Espanyol",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T15:30:00Z",
     "home": "Excelsior",
     "away": "AZ",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T17:00:00Z",
     "home": "Milan",
     "away": "Como 1907",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "RB Leipzig",
     "away": "Dortmund",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "Liverpool",
     "away": "Tottenham",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "Osasuna",
     "away": "Villarreal",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T17:45:00Z",
     "home": "Sittard",
     "away": "Sparta",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-19T18:00:00Z",
     "home": "Alverca",
     "away": "Gil Vicente",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T19:45:00Z",
     "home": "Roma",
     "away": "Juventus",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T20:00:00Z",
     "home": "Barça",
     "away": "Real Sociedad",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T20:00:00Z",
     "home": "Utrecht",
     "away": "Heerenveen",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-19T20:30:00Z",
     "home": "Arouca",
     "away": "Casa Pia",
     "status": "FINISHED",
     "score": "1-1"
    }
   ],
   "today": [
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T11:15:00Z",
     "home": "NEC",
     "away": "Den Haag",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T11:30:00Z",
     "home": "Fiorentina",
     "away": "Bologna",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T13:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Málaga",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T13:30:00Z",
     "home": "Feyenoord",
     "away": "Twente",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T13:30:00Z",
     "home": "Cambuur",
     "away": "Groningen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Venezia FC",
     "away": "Monza",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Sunderland",
     "away": "Crystal Palace",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Brighton Hove",
     "away": "Ipswich Town",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Nottingham",
     "away": "Everton",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Torino",
     "away": "Cagliari",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T14:30:00Z",
     "home": "Freiburg",
     "away": "Stuttgart",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T15:15:00Z",
     "home": "Celta",
     "away": "Atleti",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T15:30:00Z",
     "home": "CD Nacional",
     "away": "Moreirense",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T15:45:00Z",
     "home": "Go Ahead",
     "away": "Ajax",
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
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T16:30:00Z",
     "home": "Union Berlin",
     "away": "Hoffenheim",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T17:00:00Z",
     "home": "Genoa",
     "away": "Udinese",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T17:30:00Z",
     "home": "Getafe",
     "away": "Levante",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T17:30:00Z",
     "home": "Alavés",
     "away": "Elche",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T18:00:00Z",
     "home": "Amadora",
     "away": "Marítimo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T18:30:00Z",
     "home": "Schalke",
     "away": "M'gladbach",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T19:00:00Z",
     "home": "PSV",
     "away": "Zwolle",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T19:45:00Z",
     "home": "Atalanta",
     "away": "Napoli",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T20:00:00Z",
     "home": "Deportivo",
     "away": "Real Madrid",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T20:30:00Z",
     "home": "Santa Clara",
     "away": "Vitória SC",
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
     "played": 16,
     "pts": 31,
     "gd": 11
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 16,
     "pts": 29,
     "gd": 7
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 15,
     "pts": 27,
     "gd": 17
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 16,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 16,
     "pts": 25,
     "gd": 12
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 18,
     "pts": 51,
     "gd": 53
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 17,
     "pts": 40,
     "gd": 30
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
     "played": 17,
     "pts": 29,
     "gd": 9
    },
    {
     "pos": 6,
     "team": "Villarreal",
     "played": 17,
     "pts": 27,
     "gd": 8
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Leverkusen",
     "played": 14,
     "pts": 31,
     "gd": 16
    },
    {
     "pos": 2,
     "team": "Dortmund",
     "played": 14,
     "pts": 30,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Bayern",
     "played": 14,
     "pts": 29,
     "gd": 21
    },
    {
     "pos": 4,
     "team": "Freiburg",
     "played": 13,
     "pts": 27,
     "gd": 14
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 14,
     "pts": 25,
     "gd": 15
    },
    {
     "pos": 6,
     "team": "Augsburg",
     "played": 14,
     "pts": 21,
     "gd": 7
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 16,
     "pts": 42,
     "gd": 25
    },
    {
     "pos": 2,
     "team": "Inter",
     "played": 16,
     "pts": 37,
     "gd": 23
    },
    {
     "pos": 3,
     "team": "Milan",
     "played": 16,
     "pts": 35,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Roma",
     "played": 16,
     "pts": 33,
     "gd": 24
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 16,
     "pts": 33,
     "gd": 12
    },
    {
     "pos": 6,
     "team": "Juventus",
     "played": 16,
     "pts": 27,
     "gd": 10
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
     "played": 14,
     "pts": 27,
     "gd": 11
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
     "played": 14,
     "pts": 23,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Monaco",
     "played": 14,
     "pts": 23,
     "gd": 3
    },
    {
     "pos": 6,
     "team": "Stade Rennais",
     "played": 14,
     "pts": 23,
     "gd": 2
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-19T20:00:00Z",
      "home": "Barça",
      "away": "Real Sociedad",
      "status": "FINISHED",
      "score": "3-0"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2027-01-02T20:00:00Z",
      "home": "Espanyol",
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
    "home": "Charlotte Hornets",
    "away": "Portland Trail Blazers",
    "score": "108-119",
    "status": "Final"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Orlando Magic",
    "score": "99-91",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Chicago Bulls",
    "score": "128-107",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Los Angeles Lakers",
    "score": "106-114",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Brooklyn Nets",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-20T20:00:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-20T20:30:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-20T21:00:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-20T23:00:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-20T23:00:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-21T00:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-21T00:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-21T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-21T01:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-21T03:00:00Z"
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
     "competition": "Club Friendlies",
     "kickoff_utc": "2027-01-20T00:00:00",
     "home": "River Plate",
     "away": "Inter Miami",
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
     "title": "Why Real Madrid are thriving in Europe but stumbling in La Liga",
     "published": "2026-12-20T07:45:20+00:00",
     "summary": "Real Madrid have enjoyed a perfect Champions League run this season, but are misfiring in La Liga. BBC Sport looks at why they appear like two different sides."
    },
    {
     "ref": "bbc_football#1",
     "title": "'Celtic would want to recoup fee to sell Hassan' - gossip",
     "published": "2026-12-20T07:42:48+00:00",
     "summary": "Celtic will reportedly only sell Haissem Hassan if they recoup his transfer fee, while Ryan Gauld reveals his illness before captaining Vancouver Whitecaps to cup glory."
    },
    {
     "ref": "bbc_football#2",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-20T07:02:56+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#3",
     "title": "Man Utd's January signings need 'mentality for a relegation battle'",
     "published": "2026-12-20T06:37:35+00:00",
     "summary": "Tony Pulis explains what Manchester United boss Mauricio Pochettino needs from any January signings, and why a tweak in playing style is necessary too."
    },
    {
     "ref": "bbc_football#4",
     "title": "'He's forcing it' - What went wrong with Donnarumma blunder?",
     "published": "2026-12-20T00:01:47+00:00",
     "summary": "Match of the Day pundits Dion Dublin and Joe Hart look at what led to the Manchester City goalkeeper Gianluigi Donnarumma gifting Hull City a goal in his side's 2-1 win in the Premier League."
    },
    {
     "ref": "bbc_football#5",
     "title": "Donnarumma slips up again to leave questions over Man City keeper",
     "published": "2026-12-20T00:01:36+00:00",
     "summary": "Gianluigi Donnarumma's latest howler for Manchester City was met with sheer disbelief at Etihad Stadium on Saturday."
    },
    {
     "ref": "bbc_football#6",
     "title": "Could Valdimarsson have saved Barnes' free-kick?",
     "published": "2026-12-20T00:01:33+00:00",
     "summary": "Match of the Day pundit Joe Hart explains why Hakon Valdimarsson struggled to save Harvey Barnes' freekick, having just come on after Caoimhin Kelleher's sending off in Brentford's defeat to Newcastle United."
    },
    {
     "ref": "bbc_football#7",
     "title": "Spurs crying out for a goalscorer - and a penalty",
     "published": "2026-12-19T23:57:30+00:00",
     "summary": "Tottenham Hotspur desperately need a goalscorer, with Dominic Solanke missing a sitter in the defeat at Liverpool and penalties proving elusive."
    },
    {
     "ref": "bbc_football#8",
     "title": "Why Spurs should have been given a penalty in Liverpool loss",
     "published": "2026-12-19T22:58:57+00:00"
    },
    {
     "ref": "bbc_football#9",
     "title": "Watkins attracting Premier League interest - Sunday's gossip",
     "published": "2026-12-19T22:50:08+00:00",
     "summary": "Ollie Watkins might be handed a route back to the Premier League, Manchester United are assessing left-back options, Dominik Szoboszlai is considering his Liverpool future, plus more."
    },
    {
     "ref": "bbc_football#10",
     "title": "'Thief of our own wallets again' - Reedijk bemoans Hibs collapse",
     "published": "2026-12-19T22:44:58+00:00",
     "summary": "After yet another disappointing result at Easter Road, Hibernian head coach Marink Reedijk bemoans the \"easy mistakes\" made by his players."
    },
    {
     "ref": "bbc_football#11",
     "title": "'Thief of our own wallets again' - Reedijk bemoans Hibs collapse",
     "published": "2026-12-19T22:44:58+00:00",
     "summary": "After yet another disappointing result at Easter Road, Hibernian head coach Marink Reedijk bemoans the \"easy mistakes\" made by his players."
    },
    {
     "ref": "bbc_football#12",
     "title": "Pochettino was once his 'protection', now Arteta is the benchmark",
     "published": "2026-12-19T22:30:48+00:00",
     "summary": "Mikel Arteta has overseen a big transformation at Arsenal since taking charge in his first managerial role seven years ago, but what lies ahead for the Spaniard?"
    },
    {
     "ref": "bbc_football#13",
     "title": "Two-goal Gakpo offers Liverpool timely reminder of quality",
     "published": "2026-12-19T21:58:13+00:00",
     "summary": "Liverpool's win over Tottenham showed that Cody Gakpo is still a valuable asset for Andoni Iraola's side."
    },
    {
     "ref": "bbc_football#14",
     "title": "Spurs denied 'clear penalty' in Liverpool defeat - De Zerbi",
     "published": "2026-12-19T20:41:48+00:00",
     "summary": "Tottenham manager Roberto De Zerbi questions VAR's decision not to award his side a penalty for Bradley Barcola's challenge on Destiny Udogie following their 2-1 Premier League defeat at Liverpool."
    },
    {
     "ref": "bbc_football#15",
     "title": "McClaren takes interim charge of Rotherham after Bruce sacking",
     "published": "2026-12-19T20:35:02+00:00",
     "summary": "League Two strugglers Rotherham United sack boss Alex Bruce after less than five months in charge and replace him with head of football Steve McClaren."
    },
    {
     "ref": "bbc_football#16",
     "title": "Liverpool deserved win in 'high-level' game - Iraola",
     "published": "2026-12-19T20:29:47+00:00",
     "summary": "Andoni Iraola reacts to his Liverpool side's 2-1 win over Tottenham in an \"open and entertaining\" contest at Anfield."
    },
    {
     "ref": "bbc_football#17",
     "title": "Gakpo nets twice as Liverpool beat Spurs to keep pressure on top two",
     "published": "2026-12-19T20:17:15+00:00",
     "summary": "Cody Gakpo's double gives Liverpool a 2-1 win over Tottenham in a tightly contested fixture, to move third in the Premier League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Coventry earn late point to extend Bournemouth's winless run",
     "published": "2026-12-19T20:00:40+00:00",
     "summary": "Substitute Tatsuhiro Sakamoto's 89th-minute equaliser earns Coventry City a 1-1 away draw at Bournemouth, as Marco Rose's side go six games without a win in all competitions."
    },
    {
     "ref": "bbc_football#19",
     "title": "Barnes scores twice as Newcastle come back to thrash Brentford",
     "published": "2026-12-19T20:00:34+00:00",
     "summary": "Harvey Barnes scores twice as Newcastle United come from behind to beat 10-man Brentford 4-1 at the Gtech Community Stadium in the Premier League."
    },
    {
     "ref": "bbc_football#20",
     "title": "Calvert-Lewin at the double as Leeds see off 10-man Fulham",
     "published": "2026-12-19T20:00:31+00:00",
     "summary": "Dominic Calvert-Lewin scores twice as Leeds United beat 10-man Fulham 3-0 at Elland Road, to move up to fifth in the Premier League table."
    },
    {
     "ref": "bbc_football#21",
     "title": "Haaland scores twice as Man City beat Hull to keep pressure on Arsenal",
     "published": "2026-12-19T20:00:18+00:00",
     "summary": "Erling Haaland scores either side of half-time to give Manchester City just their second win in the Premier League in two months, with a 2-1 victory over Hull City at the Etihad to move to within three points of champions Arsenal at the top of the table."
    },
    {
     "ref": "bbc_football#22",
     "title": "Gakpo stars while Solanke flops - player ratings for Liverpool v Spurs",
     "published": "2026-12-19T19:24:58+00:00",
     "summary": "How Liverpool and Tottenham's players rated in their Premier League match at Anfield."
    },
    {
     "ref": "bbc_football#23",
     "title": "Clement celebrates Norwich win on call with team",
     "published": "2026-12-19T19:24:12+00:00",
     "summary": "Norwich City players celebrate win against Wolves with video call with manager Phillippe Clement, who was watching from home."
    },
    {
     "ref": "bbc_football#24",
     "title": "'Best referees in the galaxy' - Arbeloa fumes after loss",
     "published": "2026-12-19T19:06:55+00:00",
     "summary": "Fulham boss Alvaro Arbeloa sarcastically states he has to say the Premier League has \"the best referees in the galaxy\" after several decisions in the 3-0 defeat by Leeds."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "In final outing as teenager, Flagg pours in 48 points in Mavericks' victory",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "Dallas star Cooper Flagg, 19, who checked out with 5:05 remaining, had 48 points, seven rebounds, eight assists, three steals and two blocks Saturday night, helping the Mavericks to a 128-107 victory over the Chicago Bulls at American Airlines Center."
    },
    {
     "ref": "espn_nba#1",
     "title": "Shorthanded Lakers stay 'connected' in victory over Nuggets",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "Down two starters including league MVP candidate Luka Doncic and finishing a road trip on the second night of a back-to-back, the Los Angeles Lakers outlasted the Nuggets 114-106 on Saturday, with coach JJ Redick calling his team \"a very connected group.\""
    },
    {
     "ref": "espn_nba#2",
     "title": "NBA to strip Bucks of two first-round picks for Trent deal",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "The NBA found the Bucks guilty of salary cap circumvention when they re-signed Gary Trent Jr., and it is stripping them of two first-round picks."
    },
    {
     "ref": "espn_nba#3",
     "title": "Injury-ravaged Thunder lose Mitchell for year with torn ACL, MCL",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "Thunder guard Ajay Mitchell is out for the rest of the season after tearing the ACL and MCL in his left knee."
    },
    {
     "ref": "espn_nba#4",
     "title": "Brown calls out starting five after 'inconsistent' Knicks lose to Wizards",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "The Knicks' starting five, long a source of championship strength for the franchise, was called out after coach Mike Brown watched his club lose to the short-handed Wizards."
    },
    {
     "ref": "espn_nba#5",
     "title": "Sources: Knicks coaches, staffers have now all received rings",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "All Knicks coaches and staffers have now received their 2026 NBA championship rings, after months of delay for some, sources told ESPN."
    },
    {
     "ref": "espn_nba#6",
     "title": "Love and basketball: A'ja Wilson, Bam Adebayo are engaged, expecting first child",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "The sports power couple announced the addition of two new titles to their already stacked resume: fiancés and parents-to-be."
    },
    {
     "ref": "espn_nba#7",
     "title": "Sources: Pacers' Haliburton (hamstring) to miss extended time",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "Pacers star Tyrese Haliburton will miss extended time due to an aggravated strain of his left hamstring, sources told ESPN's Shams Charania."
    },
    {
     "ref": "espn_nba#8",
     "title": "👀 Marks' trade season preview: Players, picks, deals to watch",
     "published": "2026-12-20T07:06:44+00:00",
     "summary": "Happy NBA trade season! To celebrate, we're examining the top priorities, targets and draft assets -- and ESPN Trade Lab proposals -- for all 30 teams."
    },
    {
     "ref": "espn_nba#9",
     "title": "Two lost picks, a $15M fine and the GM suspended: Why the NBA was hard on the Bucks",
     "published": "2026-12-20T02:46:26+00:00",
     "summary": "How does this compare to Kawhi? Our insiders answer the biggest questions about Gary Trent Jr and the Bucks."
    },
    {
     "ref": "espn_nba#10",
     "title": "NBA trade intel: Execs on Nuggets-Clippers deal, Cavs' options",
     "published": "2026-12-20T01:44:37+00:00",
     "summary": "Brian Windhorst and Tim MacMahon canvass the league on Aaron Gordon trade aftermath and Cleveland's options before the deadline."
    },
    {
     "ref": "espn_nba#11",
     "title": "NBA expansion is coming to Las Vegas and Seattle: Everything we know right now",
     "published": "2026-12-19T22:29:27+00:00",
     "summary": "The NBA is expected to approve ownership groups for Las Vegas and Seattle expansion. Here's what that means for the league and cities involved."
    },
    {
     "ref": "espn_nba#12",
     "title": "How lessons learned from Luka and Wemby can help forecast Brooks and Hachimura",
     "published": "2026-12-19T22:28:57+00:00",
     "summary": "Andre looks at which players turn high usage into fantasy points, and how to spot the players likely to improve."
    },
    {
     "ref": "espn_nba#13",
     "title": "2027 NBA draft rankings: Updated top 100 prospects",
     "published": "2026-12-19T22:27:58+00:00",
     "summary": "Jeremy Woo ranks the top 100 prospects in the 2027 draft class. Which players moved up or got bumped down?"
    },
    {
     "ref": "espn_nba#14",
     "title": "Is Luka's historic dominance sustainable? Should the Lakers even want it to be?",
     "published": "2026-12-19T05:30:10+00:00",
     "summary": "The Lakers' star is averaging 36, 7 and 8, with the third-highest usage rate in NBA history. Even if Doncic can successfully sustain playing this way ... should the Lakers even want him to?"
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "The USMNT wanted another big-name coach. Is Roberto Martinez the right pick?",
     "published": "2026-12-20T02:25:06+00:00",
     "summary": "After Mauricio Pochettino left for Man United, the sense inside the U.S. Soccer Federation was that they would go for another big name. But will Roberto Martinez prove to be the right choice?"
    },
    {
     "ref": "espn_soccer#1",
     "title": "How should USMNT fans feel about Martinez as next coach? Will he succeed?",
     "published": "2026-12-20T02:25:06+00:00",
     "summary": "ESPN's experts share their reactions to the expected hiring of Martinez as the USMNT's next coach."
    },
    {
     "ref": "espn_soccer#2",
     "title": "U.S. star Pulisic scores 50th goal for Milan in draw with Como",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "Christian Pulisic scored his 50th goal for AC Milan in a 1-1 draw with Como at home on Saturday."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Müller says some MLS players 'wouldn't play here' if they worked harder",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "Thomas Müller has once again criticized aspects of MLS, saying there are a number of players in the league who would be playing elsewhere if they worked harder."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Bloodied Barça keeper García suffers broken nose after collision with teammate",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "Barcelona coach Hansi Flick confirmed goalkeeper Joan García broke his nose in Saturday's 3-0 LaLiga win over Real Sociedad at Spotify Camp Nou."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Vancouver wins 1st MLS Cup title as New England loses 6th straight final",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "The Vancouver Whitecaps won their first MLS Cup title after defeating the New England Revolution 1-0 in Friday night's final."
    },
    {
     "ref": "espn_soccer#6",
     "title": "USMNT's Antonee Robinson sent off in Fulham defeat to Leeds",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "Antonee Robinson was sent off for two bookings inside the first half of Fulham's Premier League defeat against Leeds United."
    },
    {
     "ref": "espn_soccer#7",
     "title": "🎅 Rating 2026's ugliest Christmas sweaters from top soccer teams",
     "published": "2026-12-20T02:01:27+00:00",
     "summary": "It's the most wonderful time of the year! We peruse the most stylish and garish sweaters that soccer clubs have made for fans to wear over the holidays."
    },
    {
     "ref": "espn_soccer#8",
     "title": "De Zerbi slams officials in Spurs defeat: 'We're waiting for another excuse'",
     "published": "2026-12-20T02:01:26+00:00",
     "summary": "Tottenham Hotspur head coach Roberto De Zerbi has lamented the decision not to award his side a \"clear penalty\" in his team's 2-1 defeat to Liverpool."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Donnarumma backed by City boss Maresca despite error leaving him 'shaking'",
     "published": "2026-12-20T02:01:26+00:00",
     "summary": "Enzo Maresca has backed Gianluigi Donnarumma after the Manchester City goalkeeper made another error in the 2-1 win over Hull City."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Wrexham send visiting co-owner Reynolds home with 'important win'",
     "published": "2026-12-20T02:01:26+00:00",
     "summary": "Wrexham manager Phil Parkinson said he was delighted that his team were able to give owner Ryan Reynolds the Christmas present of an \"important\" victory."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Arteta opens up on 'father figure' Pochettino, how he's lasted 7 years as Arsenal boss",
     "published": "2026-12-20T02:01:24+00:00",
     "summary": "Mikel Arteta, the Premier League's longest-serving boss, began life at Arsenal in a similar situation as Mauricio Pochettino now faces at Man United."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Cody Gakpo shows he is indispensable to Liverpool as they beat Tottenham",
     "published": "2026-12-19T22:33:53+00:00",
     "summary": "Plenty of teams wanted Cody Gakpo last summer but he remained in Liverpool and showed Saturday just why he's so vital for Andoni Iraola as they defeated a resurgent Spurs."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Amid relocation threat, Whitecaps win Vancouver an emotional MLS Cup",
     "published": "2026-12-19T21:41:24+00:00",
     "summary": "There's no guarantee the Whitecaps will stay in Vancouver, but on Friday, that didn't matter."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Transfer rumors, news: Arsenal, Man United eye Watkins after striker's row with teammate",
     "published": "2026-12-19T12:15:01+00:00",
     "summary": "Al Hilal striker Ollie Watkins is being considered by Arsenal, Manchester United and Tottenham Hotspur. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#15",
     "title": "ESPN ScoutCenter: Who could Bayern sign to replace the injured Kane?",
     "published": "2026-12-19T10:05:34+00:00",
     "summary": "Bayern Munich have struggled without star striker Harry Kane up front, but who could come in to replace him in the short- and long-term?"
    },
    {
     "ref": "espn_soccer#16",
     "title": "Top 50 USMNT players, ranked by club performance: Which Americans end 2026 in form?",
     "published": "2026-12-18T15:14:08+00:00",
     "summary": "Who are the 50 best USMNT players as 2026 comes to a close? The No. 1 in our ranking may surprise you!"
    },
    {
     "ref": "espn_soccer#17",
     "title": "ESPN FC Women's Rank: The top 50 soccer players in the world",
     "published": "2026-12-18T08:50:02+00:00",
     "summary": "With just six months until the Women's World Cup, we rank the world's best players with help from an expert voting panel of renowned coaches, sporting directors and analysts."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Müller says MLS players need greater work rate and tactical awareness - Chosunbiz",
     "published": "2026-12-20T05:20:00+00:00",
     "summary": "Müller says MLS players need greater work rate and tactical awareness Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "LA Galaxy (INFERNO) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T05:06:52+00:00",
     "summary": "LA Galaxy (INFERNO) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (DIRECTOR) v New York City FC (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T05:06:50+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v New York City FC (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (DIRECTOR) v LA Galaxy (INFERNO) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T04:58:48+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v LA Galaxy (INFERNO) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi Chases 1,000 Career Goals As Ronaldo Closes In On Milestone With 991, Reigniting Soccer's Greatest Race - International Business Times Australia",
     "published": "2026-12-20T04:57:11+00:00",
     "summary": "Messi Chases 1,000 Career Goals As Ronaldo Closes In On Milestone With 991, Reigniting Soccer's Greatest Race International Business Times Australia"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi, Serena Williams, and Rafael Nadal – All the sports megastars at the Formula 1 Miami Grand Prix - Formula 1",
     "published": "2026-12-20T03:46:56+00:00",
     "summary": "Lionel Messi, Serena Williams, and Rafael Nadal – All the sports megastars at the Formula 1 Miami Grand Prix Formula 1"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "New York City FC (TEMPEST) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T03:10:32+00:00",
     "summary": "New York City FC (TEMPEST) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LA Galaxy (ASSASSIN) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T00:08:10+00:00",
     "summary": "LA Galaxy (ASSASSIN) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (VIBE) v New York City FC (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T00:08:09+00:00",
     "summary": "Inter Miami CF (VIBE) v New York City FC (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (VIBE) v LA Galaxy (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T22:11:56+00:00",
     "summary": "Inter Miami CF (VIBE) v LA Galaxy (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "New York City FC (DECIMATOR) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T22:11:55+00:00",
     "summary": "New York City FC (DECIMATOR) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times - Goal.com",
     "published": "2026-12-19T20:25:53+00:00",
     "summary": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times Goal.com"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Vancouver wins first MLS Cup as Müller helps avenge last year’s defeat - Chosunbiz",
     "published": "2026-12-19T15:30:00+00:00",
     "summary": "Vancouver wins first MLS Cup as Müller helps avenge last year’s defeat Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami learn potential dates for Lionel Messi's 2027 Champions Cup debut - Soy Futbol",
     "published": "2026-12-19T12:30:16+00:00",
     "summary": "Inter Miami learn potential dates for Lionel Messi's 2027 Champions Cup debut Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off - New Castle News",
     "published": "2026-12-19T11:45:11+00:00",
     "summary": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off New Castle News"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Beckham keeps Messi, Inter Miami prepares to extend Suarez's contract - Laodong.vn",
     "published": "2026-12-19T09:30:59+00:00",
     "summary": "Beckham keeps Messi, Inter Miami prepares to extend Suarez's contract Laodong.vn"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Whitecaps defeat Revolution to lift first MLS Cup - Miami Herald",
     "published": "2026-12-19T08:13:06+00:00",
     "summary": "Whitecaps defeat Revolution to lift first MLS Cup Miami Herald"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Whitecaps defeat Revolution to capture first MLS Cup title - bdnews24.com",
     "published": "2026-12-19T08:05:00+00:00",
     "summary": "Whitecaps defeat Revolution to capture first MLS Cup title bdnews24.com"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Vancouver wins first MLS Cup title after 1-0 victory over New England - Chosunbiz",
     "published": "2026-12-19T08:00:00+00:00",
     "summary": "Vancouver wins first MLS Cup title after 1-0 victory over New England Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Messi Eyes 1,000 Career Goals as Ronaldo Nears Historic Milestone - 조선일보",
     "published": "2026-12-19T07:19:27+00:00",
     "summary": "Messi Eyes 1,000 Career Goals as Ronaldo Nears Historic Milestone 조선일보"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi targets 1,000 career goals as Ronaldo nears milestone - Chosunbiz",
     "published": "2026-12-19T07:10:00+00:00",
     "summary": "Messi targets 1,000 career goals as Ronaldo nears milestone Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "When does the 2027 MLS season start? Vancouver Whitecaps prepare for an unusual title defense - Diario AS",
     "published": "2026-12-19T06:45:57+00:00",
     "summary": "When does the 2027 MLS season start? Vancouver Whitecaps prepare for an unusual title defense Diario AS"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "LA Galaxy (AGENT) v Inter Miami CF (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T05:40:48+00:00",
     "summary": "LA Galaxy (AGENT) v Inter Miami CF (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Vancouver Whitecaps beat New England 1-0 to win first MLS Cup - Free Malaysia Today",
     "published": "2026-12-19T04:51:48+00:00",
     "summary": "Vancouver Whitecaps beat New England 1-0 to win first MLS Cup Free Malaysia Today"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season - Yahoo Sports",
     "published": "2026-12-19T03:51:40+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season Yahoo Sports"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija got himself 16/12/9 in win over CHA - NBC Sports",
     "published": "2026-12-20T02:56:49+00:00",
     "summary": "Deni Avdija got himself 16/12/9 in win over CHA NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Trail Blazers' Deni Avdija: Flirts with triple-double - CBS Sports",
     "published": "2026-12-20T02:54:26+00:00",
     "summary": "Trail Blazers' Deni Avdija: Flirts with triple-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Scores 16 Points In Win Over Hornets - FanDuel",
     "published": "2026-12-20T02:30:59+00:00",
     "summary": "Deni Avdija Scores 16 Points In Win Over Hornets FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Toumani Camara's eight points in OT help Trail Blazers end Hornets' 4-game win streak, 119-108 - Seattle Post-Intelligencer",
     "published": "2026-12-20T02:03:41+00:00",
     "summary": "Toumani Camara's eight points in OT help Trail Blazers end Hornets' 4-game win streak, 119-108 Seattle Post-Intelligencer"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija scores and draws the foul, 12/19/2026 - Yahoo Sports",
     "published": "2026-12-20T01:47:27+00:00",
     "summary": "Deni Avdija scores and draws the foul, 12/19/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Portland vs Charlotte: Rebounds - Coinbase",
     "published": "2026-12-19T07:50:00+00:00",
     "summary": "Portland vs Charlotte: Rebounds Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season - Haaretz",
     "published": "2026-12-19T02:57:00+00:00",
     "summary": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers 119-108 Hornets (19 Dec, 2026) Final Score - ESPN",
     "published": "2026-12-19T00:12:40+00:00",
     "summary": "Trail Blazers 119-108 Hornets (19 Dec, 2026) Final Score ESPN"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "5 Burning Questions as Blazers Visit Hornets - Sports Illustrated",
     "published": "2026-12-18T23:00:01+00:00",
     "summary": "5 Burning Questions as Blazers Visit Hornets Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings - Ynetnews",
     "published": "2026-12-18T20:14:30+00:00",
     "summary": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "3 Winners, 1 Loser in Blazers Win Over Pacers - Yahoo",
     "published": "2026-12-18T17:00:03+00:00",
     "summary": "3 Winners, 1 Loser in Blazers Win Over Pacers Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Europeans in the NBA: Jokic’s 29-11-9 not enough as Hawks rally, Aldama sets season high - basketballsphere.com",
     "published": "2026-12-18T08:06:02+00:00",
     "summary": "Europeans in the NBA: Jokic’s 29-11-9 not enough as Hawks rally, Aldama sets season high basketballsphere.com"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-18T06:47:44+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples - NDTV Sports",
     "published": "2026-12-18T05:32:13+00:00",
     "summary": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T04:25:49+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "NBA: Ja Morant, Trail Blazers beat Pacers to end 4-game losing streak - Inquirer.net",
     "published": "2026-12-18T04:08:00+00:00",
     "summary": "NBA: Ja Morant, Trail Blazers beat Pacers to end 4-game losing streak Inquirer.net"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija News: Picks up another double-double - RotoWire",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Deni Avdija News: Picks up another double-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers' Deni Avdija: Picks up another double-double - CBS Sports",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Trail Blazers' Deni Avdija: Picks up another double-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers open road trip with win in Indiana, 108-100 - KATU",
     "published": "2026-12-18T04:02:26+00:00",
     "summary": "Trail Blazers open road trip with win in Indiana, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers 108–100 Pacers: Camara's sixth three halts Indiana's rally - www.razonysaber.com",
     "published": "2026-12-18T03:24:31+00:00",
     "summary": "Trail Blazers 108–100 Pacers: Camara's sixth three halts Indiana's rally www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 - USA Today",
     "published": "2026-12-18T03:22:36+00:00",
     "summary": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija’s 22 Points Lead Portland Trail Blazers Past Indiana Pacers 108-100 - NewsBreak: Local News & Alerts",
     "published": "2026-12-18T03:14:46+00:00",
     "summary": "Deni Avdija’s 22 Points Lead Portland Trail Blazers Past Indiana Pacers 108-100 NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T03:10:48+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "The Portland Trail Blazers held firm down the stretch against Indiana. - NBA.com",
     "published": "2026-12-18T03:06:16+00:00",
     "summary": "The Portland Trail Blazers held firm down the stretch against Indiana. NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 - KATU",
     "published": "2026-12-18T03:02:40+00:00",
     "summary": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 KATU"
    }
   ]
  }
 ]
}
</input>