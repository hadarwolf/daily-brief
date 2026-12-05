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
  "home": "Barça",
  "away": "Celta",
  "kickoff_utc": "2026-12-05T20:00:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Portland Trail Blazers",
  "away": "Memphis Grizzlies",
  "kickoff_utc": "2026-12-06T03:00:00.000Z"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-04T19:00:00Z",
     "home": "Telstar",
     "away": "Groningen",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-04T19:30:00Z",
     "home": "Bayern",
     "away": "SC Paderborn",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-04T19:45:00Z",
     "home": "Toulouse",
     "away": "PSG",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-04T19:45:00Z",
     "home": "Bologna",
     "away": "Roma",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-04T20:00:00Z",
     "home": "Alavés",
     "away": "Espanyol",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-04T20:00:00Z",
     "home": "Sheffield Utd",
     "away": "West Ham",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-04T20:15:00Z",
     "home": "Sporting CP",
     "away": "Marítimo",
     "status": "FINISHED",
     "score": "3-2"
    }
   ],
   "today": [
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Watford",
     "away": "Millwall",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Chelsea",
     "away": "Liverpool",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Bristol City",
     "away": "Swansea",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Middlesbrough",
     "away": "Derby County",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T12:30:00Z",
     "home": "Bolton",
     "away": "Blackburn",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T13:00:00Z",
     "home": "Santander",
     "away": "Deportivo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T14:00:00Z",
     "home": "Monza",
     "away": "Como 1907",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Leverkusen",
     "away": "M'gladbach",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "RB Leipzig",
     "away": "Mainz",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Augsburg",
     "away": "1. FC Köln",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Freiburg",
     "away": "Hoffenheim",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T14:30:00Z",
     "home": "Union Berlin",
     "away": "HSV",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Aston Villa",
     "away": "Crystal Palace",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Leeds United",
     "away": "Ipswich Town",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Norwich",
     "away": "Wrexham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Stoke",
     "away": "QPR",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Southampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Cardiff",
     "away": "Lincoln City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Man United",
     "away": "Coventry City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Portsmouth",
     "away": "West Brom",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Charlton",
     "away": "Birmingham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Bournemouth",
     "away": "Hull City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T15:15:00Z",
     "home": "Rayo Vallecano",
     "away": "Levante",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "CD Nacional",
     "away": "SL Benfica",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "Willem II",
     "away": "Feyenoord",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T16:15:00Z",
     "home": "Lille",
     "away": "Auxerre",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T17:00:00Z",
     "home": "Frosinone",
     "away": "Inter",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Villarreal",
     "away": "Real Sociedad",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Nottingham",
     "away": "Brighton Hove",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-05T17:30:00Z",
     "home": "Frankfurt",
     "away": "Bremen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T17:45:00Z",
     "home": "Sparta",
     "away": "NEC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T18:00:00Z",
     "home": "Santa Clara",
     "away": "Porto",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T19:00:00Z",
     "home": "AZ",
     "away": "PSV",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Paris FC",
     "away": "Le Mans",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "RC Lens",
     "away": "Le Havre",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Strasbourg",
     "away": "Lorient",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Napoli",
     "away": "Lecce",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-05T19:45:00Z",
     "home": "Monaco",
     "away": "Angers SCO",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Brentford",
     "away": "Man City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Barça",
     "away": "Celta",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Sittard",
     "away": "Zwolle",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T20:30:00Z",
     "home": "Braga",
     "away": "Arouca",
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
     "team": "Bayern",
     "played": 12,
     "pts": 26,
     "gd": 21
    },
    {
     "pos": 2,
     "team": "Dortmund",
     "played": 11,
     "pts": 24,
     "gd": 9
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
     "played": 14,
     "pts": 33,
     "gd": 28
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
     "played": 13,
     "pts": 32,
     "gd": 17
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
    "home": "Atlanta Hawks",
    "away": "Philadelphia 76ers",
    "score": "107-98",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "San Antonio Spurs",
    "score": "122-129",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Detroit Pistons",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-12-06T00:30:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-06T03:00:00Z"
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
     "title": "One game from Brazil - can Republic of Ireland reach World Cup?",
     "published": "2026-12-05T10:09:37+00:00",
     "summary": "Captain Katie McCabe said it would be \"right up there\" if the Republic of Ireland can reach consecutive World Cups with a play-off victory over Poland on Saturday."
    },
    {
     "ref": "bbc_football#1",
     "title": "One game from Brazil - can Republic of Ireland reach World Cup?",
     "published": "2026-12-05T10:09:37+00:00",
     "summary": "Captain Katie McCabe said it would be \"right up there\" if the Republic of Ireland can reach consecutive World Cups with a play-off victory over Poland on Saturday."
    },
    {
     "ref": "bbc_football#2",
     "title": "Kilmarnock consider Bruce as next boss - gossip",
     "published": "2026-12-05T08:49:50+00:00",
     "summary": "Veteran English manager linked with Kilmarnock, while Hearts have no worries about losing star player..."
    },
    {
     "ref": "bbc_football#3",
     "title": "Toone's England comeback a show of character",
     "published": "2026-12-05T08:00:37+00:00",
     "summary": "Ella Toone's character was tested when she was left out of the England's squad for the Women's World Cup play-offs against Greece in October - but she is back, and thriving."
    },
    {
     "ref": "bbc_football#4",
     "title": "Toone's England comeback a show of character",
     "published": "2026-12-05T08:00:37+00:00",
     "summary": "Ella Toone's character was tested when she was left out of the England's squad for the Women's World Cup play-offs against Greece in October - but she is back, and thriving."
    },
    {
     "ref": "bbc_football#5",
     "title": "Who am I? Guess WSL star No 14",
     "published": "2026-12-05T07:31:09+00:00",
     "summary": "Work out the identity of today's player in as few attempts as possible."
    },
    {
     "ref": "bbc_football#6",
     "title": "Who am I? Guess WSL star No 14",
     "published": "2026-12-05T07:31:09+00:00",
     "summary": "Work out the identity of today's player in as few attempts as possible."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man-management is harder without full control of your club - Pulis",
     "published": "2026-12-05T07:12:34+00:00",
     "summary": "BBC Sport columnist Tony Pulis explains why psychology and man-management is still a big part of being a manager, but is more difficult in the modern game."
    },
    {
     "ref": "bbc_football#8",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-05T06:53:35+00:00",
     "summary": "Test your football knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#9",
     "title": "From Anfield to Harvard: Origi on Liverpool and life after football",
     "published": "2026-12-05T06:47:58+00:00",
     "summary": "Divock Origi has swapped football for Harvard. BBC Sport sits down with the former Liverpool forward."
    },
    {
     "ref": "bbc_football#10",
     "title": "'I drove 4,000 miles to every club that signed me in football game'",
     "published": "2026-12-05T06:30:58+00:00",
     "summary": "Toby Raison's virtual career becomes reality during a trip to six European stadiums."
    },
    {
     "ref": "bbc_football#11",
     "title": "MK Dons beat League One rivals Wycombe to reach FA Cup third round",
     "published": "2026-12-04T23:36:57+00:00",
     "summary": "Ben Wiles and Aaron Collins score as MK Dons beat fellow League One side Wycombe Wanderers 2-0 in the second round of the FA Cup."
    },
    {
     "ref": "bbc_football#12",
     "title": "Bradford beat seventh-tier Wimborne to book third-round spot",
     "published": "2026-12-04T23:23:04+00:00",
     "summary": "Bradford City beat seventh-tier Wimborne Town 2-0 in the second round of the FA Cup to advance to the third round."
    },
    {
     "ref": "bbc_football#13",
     "title": "European giants eye Donnarumma - Saturday's gossip",
     "published": "2026-12-04T22:51:24+00:00",
     "summary": "Manchester City look to retain Gianluigi Donnarumma amid European interest, Liverpool weigh up whether to sign Ronald Araujo permanently and Napoli eye Aston Villa's Tammy Abraham."
    },
    {
     "ref": "bbc_football#14",
     "title": "Saudi official Alalshikh to revive interest in Derby takeover",
     "published": "2026-12-04T21:58:19+00:00",
     "summary": "Saudi Arabia government official Turki Alalshikh prepares to revive his interest in completing a takeover of Championship side Derby County."
    },
    {
     "ref": "bbc_football#15",
     "title": "Livingston come from behind to beat Raith Rovers",
     "published": "2026-12-04T21:55:35+00:00",
     "summary": "Watch the goals as Livingston recover from a deficit to beat Raith Rovers in the Scottish Championship."
    },
    {
     "ref": "bbc_football#16",
     "title": "Watch the goals as Livingston come from behind to beat Raith Rovers",
     "published": "2026-12-04T21:55:35+00:00",
     "summary": "Watch the goals as Livingston recover from a deficit to beat Raith Rovers in the Scottish Championship."
    },
    {
     "ref": "bbc_football#17",
     "title": "Bristol Rovers appoint Evatt as boss",
     "published": "2026-12-04T20:48:21+00:00",
     "summary": "Bristol Rovers appoint Ian Evatt as their new head coach on a one-and-a-half-year deal."
    },
    {
     "ref": "bbc_football#18",
     "title": "Fans will start to trust me when Man Utd win games - Pochettino",
     "published": "2026-12-04T18:49:00+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino accepts that some of the club's supporters \"don't trust\" him currently but says that will change when the Red Devils start to win games."
    },
    {
     "ref": "bbc_football#19",
     "title": "BBC to show Dundee & Aberdeen Scottish Cup ties",
     "published": "2026-12-04T17:10:22+00:00",
     "summary": "BBC Scotland will broadcast live television coverage of Brechin City v Dundee and Greenock Morton v Aberdeen in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#20",
     "title": "BBC to show Dundee & Aberdeen Scottish Cup ties",
     "published": "2026-12-04T17:10:22+00:00",
     "summary": "BBC Scotland will broadcast live television coverage of Brechin City v Dundee and Greenock Morton v Aberdeen in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#21",
     "title": "No Italian scorer in Serie A - a quirk or a warning?",
     "published": "2026-12-04T16:26:00+00:00",
     "summary": "No Italian scored in Serie A last weekend - but have the Azzurri actually found their world-class striker in Pio Esposito?"
    },
    {
     "ref": "bbc_football#22",
     "title": "Wales ready to deliver in World Cup play-off",
     "published": "2026-12-04T16:19:28+00:00",
     "summary": "Boss Rhian Wilkinson says Wales are \"ready to deliver\" in Saturday's Women's World Cup play-off semi-final second leg against Norway as they chase what would be the greatest result in their history."
    },
    {
     "ref": "bbc_football#23",
     "title": "Wales ready to deliver in World Cup play-off",
     "published": "2026-12-04T16:19:28+00:00",
     "summary": "Boss Rhian Wilkinson says Wales are \"ready to deliver\" in Saturday's Women's World Cup play-off semi-final second leg against Norway as they chase what would be the greatest result in their history."
    },
    {
     "ref": "bbc_football#24",
     "title": "'No plans' to loan out teenager Dowman - Arteta",
     "published": "2026-12-04T16:00:12+00:00",
     "summary": "Arsenal manager Mikel Arteta says \"there are no plans to do that\" when asked if the Premier League champions were looking to loan out teenage midfielder Max Dowman in the January transfer window."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Wemby calls Spurs' starting five NBA's best after powering team to Cup semis",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Victor Wembanyama believes the Spurs have \"the best lineup in the NBA\" after he scored 40 points in Friday night's 129-122 win in the NBA Cup quarterfinals."
    },
    {
     "ref": "espn_nba#1",
     "title": "Hawks end Sixers' perfect run in clutch games, advance to NBA Cup semifinals",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "The Hawks rode 18 fourth-quarter points from Aaron Wiggins to hand the Sixers their first loss of the season in a clutch game Friday night to advance to the NBA Cup semifinals."
    },
    {
     "ref": "espn_nba#2",
     "title": "Tight ankle kept Kings G Monk from entering Christie's penultimate game as coach",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "In speaking with reporters Friday, Kings guard Malik Monk credited a tight ankle for his not entering Monday's game against the Pelicans when Doug Christie asked him to, a scene that occurred the same week the coach was fired."
    },
    {
     "ref": "espn_nba#3",
     "title": "Curry back at Warriors practice; nears return from oblique injury",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Stephen Curry was back at practice with the Warriors on Friday as he targets next week to make his return from a torn right oblique muscle."
    },
    {
     "ref": "espn_nba#4",
     "title": "Dort injures shoulder in Hawks' NBA Cup quarterfinal win",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Hawks guard Lu Dort suffered a left shoulder contusion in the first quarter of Atlanta's win over Philadelphia in the NBA Cup quarterfinals Friday night."
    },
    {
     "ref": "espn_nba#5",
     "title": "Pistons' Cunningham out for NBA Cup game vs. Celtics",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Pistons guard Cade Cunningham will miss Saturday night's NBA Cup game against the Celtics because of right knee tendinopathy."
    },
    {
     "ref": "espn_nba#6",
     "title": "76ers' Embiid: Injury-plagued seasons tested his love for basketball",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "76ers center Joel Embiid admitted Friday that injury-plagued seasons have tested his love for basketball over \"the last couple years.\""
    },
    {
     "ref": "espn_nba#7",
     "title": "Pacers G Jackson out 10-12 weeks with foot fracture",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Pacers guard Quenton Jackson is expected to miss 10-12 weeks after suffering a Jones fracture in his left foot."
    },
    {
     "ref": "espn_nba#8",
     "title": "🏀 New 2027 mock draft: Predicting all 60 picks",
     "published": "2026-12-05T07:51:21+00:00",
     "summary": "Which top prospects are making early waves ahead of the 2027 NBA draft, and which need more time to develop?"
    },
    {
     "ref": "espn_nba#9",
     "title": "Klay Thompson's impressive journey up the NBA's 3-point list",
     "published": "2026-12-05T05:51:32+00:00",
     "summary": "The most dangerous off-ball shooter in NBA history just passed Ray Allen for third on the all-time 3s list."
    },
    {
     "ref": "espn_nba#10",
     "title": "'This is his team': Why a team of champions and MVPs defers to Tyrese Maxey",
     "published": "2026-12-04T20:49:14+00:00",
     "summary": "LeBron James, Joel Embiid and Jaylen Brown, a pair of MVPs and a Finals MVP, know the Sixers are Maxey's team."
    },
    {
     "ref": "espn_nba#11",
     "title": "Inside the Sacramento Kings' mess of their own creation",
     "published": "2026-12-04T18:12:05+00:00",
     "summary": "The end of Doug Christie's tenure as coach of the Kings can be tied directly back to the circumstances surrounding its beginnings."
    },
    {
     "ref": "espn_nba#12",
     "title": "NBA coaching carousel: What's next for the Kings and Wizards?",
     "published": "2026-12-04T18:12:05+00:00",
     "summary": "Sacramento (Christie) and Washington (Brian Keefe) have already made early season coaching changes."
    },
    {
     "ref": "espn_nba#13",
     "title": "NBA pays tribute to Hinkle Fieldhouse with 2026 Cup final court design",
     "published": "2026-12-04T17:10:27+00:00",
     "summary": "The 2026 NBA Cup final will be held at Butler University's Hinkle Fieldhouse, one of the country's oldest arenas."
    },
    {
     "ref": "espn_nba#14",
     "title": "How Jingle Ball could impact the NBA Cup semifinal schedule",
     "published": "2026-12-04T17:10:27+00:00",
     "summary": "If the Pistons advance to the NBA Cup semifinals, a scheduling conflict with Channel 95.5's annual holiday concert pushes their game to another day."
    },
    {
     "ref": "espn_nba#15",
     "title": "McDaniels, Dosunmu have been two of fantasy's best, but how long will it last?",
     "published": "2026-12-04T12:24:45+00:00",
     "summary": "Jaden McDaniels and Ayo Dosunmu are both having star seasons, but it won't last. Andre explains what to do."
    },
    {
     "ref": "espn_nba#16",
     "title": "Why Dejounte Murray benefits in the Pelicans-Suns trade",
     "published": "2026-12-04T12:24:45+00:00",
     "summary": "Eric Moody thinks Dejounte Murray will benefit from having been traded, but the jury is out on Jalen Green."
    },
    {
     "ref": "espn_nba#17",
     "title": "Five NBA blockbusters that shouldn't wait for February",
     "published": "2026-12-04T02:18:32+00:00",
     "summary": "NBA trade season is fast approaching. Let's examine five major moves that shouldn't wait until February's deadline."
    },
    {
     "ref": "espn_nba#18",
     "title": "Grading the Murray-Green trade: Why the Pelicans get a C",
     "published": "2026-12-04T02:18:32+00:00",
     "summary": "We're grading the biggest NBA trades of the season, including the deal that sent Jalen Green to New Orleans and Dejounte Murray to Phoenix."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Emma Hayes says developing USWNT ready to rebound after Jamaica shock",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "U.S. women's national team coach Emma Hayes said her team needs to show resilience against Mexico on Saturday to put the historic 1-0 loss to Jamaica behind them."
    },
    {
     "ref": "espn_soccer#1",
     "title": "USL team Oakland Roots ceases operations, won't compete in 2027 season",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "USL Championship side Oakland Roots has ceased operations the league and team announced on Friday."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Ronaldo scores Al Nassr winner, moves closer to 1000-goal mark",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Cristiano Ronaldo scored the only goal of the game as Al-Nassr earned a 1-0 win over Saudi Pro League title rivals Al Qadsiah."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Pochettino says he doesn't have 'magic touch' to turn Man United around",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Mauricio Pochettino has said he doesn't have a \"magic touch\" and insists it will take time to turn things around at Manchester United."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Third-choice keeper Ulreich's heroics send depleted Bayern top of Bundesliga",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Third-choice goalkeeper Sven Ulreich delivered a man-of-the-match performance on a rare start as Bayern Munich earned a hard-fought 1-0 victory against promoted Paderborn on Friday."
    },
    {
     "ref": "espn_soccer#5",
     "title": "LAFC names Wilfried Nancy manager after MLS playoffs exit",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Los Angeles FC has named Wilfried Nancy as its new manager the club announced on Friday."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Neymar \"much more at ease\" after World Cup without Brazil selection tension",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Neymar has said feels \"much more at ease\" after the World Cup with the anxiety around not being selected for Brazil no longer present."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Senegal formally protest Morocco's wins at awards ceremony",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Football officials of Africa men's champions Senegal said on Friday they filed a formal protest about Morocco's wins at the continent's annual awards ceremony"
    },
    {
     "ref": "espn_soccer#8",
     "title": "🤔Why the 200th Arsenal vs. Spurs clash is only the 192nd North London derby",
     "published": "2026-12-05T04:21:16+00:00",
     "summary": "Tottenham Hotspur host Arsenal on Sunday in the 200th competitive match between the two clubs. So why isn't it the 200th North London derby?"
    },
    {
     "ref": "espn_soccer#9",
     "title": "Man United's January transfer targets assessed: Who could help avoid relegation?",
     "published": "2026-12-05T02:05:14+00:00",
     "summary": "Manchester United are battling against relegation and need to use the January transfer window to land a center back, left back and forward. But which of those linked could work out?"
    },
    {
     "ref": "espn_soccer#10",
     "title": "Pochettino's Manchester United nightmare is only getting worse",
     "published": "2026-12-05T02:05:14+00:00",
     "summary": "Mauricio Pochettino's poor start has compounded United's relegation fears."
    },
    {
     "ref": "espn_soccer#11",
     "title": "MLS conference semifinals predictions: Who will make the playoffs' final four?",
     "published": "2026-12-05T01:08:46+00:00",
     "summary": "With the conference semifinals upon us, MLS will soon be down to its final four. ESPN analysts predict who's moving on to the conference finals."
    },
    {
     "ref": "espn_soccer#12",
     "title": "MLS Round 1 talking points: Nashville, Miami exits make playoffs wide open",
     "published": "2026-12-05T01:08:46+00:00",
     "summary": "The two favorites of MLS Cup playoffs are already out, but there was plenty more to talk about in a dramatic Round 1."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Transfer rumors: Premier League trio line up for Paz",
     "published": "2026-12-04T16:42:23+00:00",
     "summary": "Manchester United, Manchester City and Arsenal are in regular contact with the representatives of Como midfielder Nico Paz. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Grading Premier League summer transfers: Which clubs, players have been hits?",
     "published": "2026-12-04T16:41:39+00:00",
     "summary": "With the midseason point ahead, Bill Connelly assesses which Premier League team has benefited the most from summer transfers, who has suffered far more than expected and how the top players have performed."
    },
    {
     "ref": "espn_soccer#15",
     "title": "From Chile to South Korea, inside Wimborne Town's remarkable FA Cup run. Next stop, Old Trafford?",
     "published": "2026-12-04T08:57:52+00:00",
     "summary": "A South Korean television sensation, Chilean starlets and a captain-stroke-electrician. Meet Wimborne Town, the seventh-tier club dreaming of an FA Cup tie against Manchester United."
    },
    {
     "ref": "espn_soccer#16",
     "title": "Were Liverpool right to pick Iraola over Alonso? A win over Chelsea would confirm it",
     "published": "2026-12-04T08:51:56+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#17",
     "title": "Every Premier League team ranked by how much they run: Does it predict the best teams?",
     "published": "2026-12-04T08:34:38+00:00",
     "summary": "How much distance does every Premier League team run? All 20 teams ranked -- but does it really mean anything?"
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi set to lose key ally: When will Rodrigo De Paul leave Inter Miami? - Diario AS",
     "published": "2026-12-05T06:51:43+00:00",
     "summary": "Lionel Messi set to lose key ally: When will Rodrigo De Paul leave Inter Miami? Diario AS"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami Eliminated by Columbus Crew as Messi's Final Years Slip Away - 懂球帝",
     "published": "2026-12-05T03:33:00+00:00",
     "summary": "Inter Miami Eliminated by Columbus Crew as Messi's Final Years Slip Away 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Berhalter backs Messi for historic third straight MLS MVP - 懂球帝",
     "published": "2026-12-05T03:33:00+00:00",
     "summary": "Berhalter backs Messi for historic third straight MLS MVP 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Neymar Reportedly Set to Renew With Santos, Ending Hopes of Reuniting With Lionel Messi at Inter Miami - Pasión Fútbol",
     "published": "2026-12-05T01:00:55+00:00",
     "summary": "Neymar Reportedly Set to Renew With Santos, Ending Hopes of Reuniting With Lionel Messi at Inter Miami Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time - FOX One",
     "published": "2026-12-04T22:49:32+00:00",
     "summary": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time FOX One"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years - Hooligan Soccer",
     "published": "2026-12-04T22:45:00+00:00",
     "summary": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format - WZTV",
     "published": "2026-12-04T20:56:29+00:00",
     "summary": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format WZTV"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind - Bolavip US",
     "published": "2026-12-04T20:24:06+00:00",
     "summary": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Lionel Messi’s Inter Miami reportedly reopen talks over Matias Galarza’s situation in surprising twist - World Soccer Talk",
     "published": "2026-12-04T19:37:12+00:00",
     "summary": "Lionel Messi’s Inter Miami reportedly reopen talks over Matias Galarza’s situation in surprising twist World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Report: NWSL eyes Atlanta's NFL stadium for '27 title game - Reuters",
     "published": "2026-12-04T19:31:43+00:00",
     "summary": "Report: NWSL eyes Atlanta's NFL stadium for '27 title game Reuters"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "LAFC hires former Columbus Crew coach Wilfried Nancy after early playoff exit - Los Angeles Times",
     "published": "2026-12-04T17:52:11+00:00",
     "summary": "LAFC hires former Columbus Crew coach Wilfried Nancy after early playoff exit Los Angeles Times"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi could be playing in Texas thanks to a change in the MLS format - https://latination.com/",
     "published": "2026-12-04T16:13:51+00:00",
     "summary": "Lionel Messi could be playing in Texas thanks to a change in the MLS format https://latination.com/"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami, Messi hope 2026 was just a blip. Will circumstances around the club allow for that? - The New York Times",
     "published": "2026-12-04T16:12:27+00:00",
     "summary": "Inter Miami, Messi hope 2026 was just a blip. Will circumstances around the club allow for that? The New York Times"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Messi tops MLS 2026 salary list at $28.33m, ahead of Lewandowski and Griezmann - 懂球帝",
     "published": "2026-12-04T16:06:00+00:00",
     "summary": "Messi tops MLS 2026 salary list at $28.33m, ahead of Lewandowski and Griezmann 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Crew face Revolution after eliminating Messi and Inter Miami - CBS Sports",
     "published": "2026-12-04T15:47:00+00:00",
     "summary": "Crew face Revolution after eliminating Messi and Inter Miami CBS Sports"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Antonela Roccuzzo posts video of Thiago Messi, now 14, in Inter Miami academy - 懂球帝",
     "published": "2026-12-04T15:37:00+00:00",
     "summary": "Antonela Roccuzzo posts video of Thiago Messi, now 14, in Inter Miami academy 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Antonela Roccuzzo shares Thiago Messi growth video as 14-year-old trains at Inter Miami - 懂球帝",
     "published": "2026-12-04T15:37:00+00:00",
     "summary": "Antonela Roccuzzo shares Thiago Messi growth video as 14-year-old trains at Inter Miami 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Messi's Inter Miami need rebuild after Columbus Crew playoff exit, contract runs to 2028 - 懂球帝",
     "published": "2026-12-04T14:37:00+00:00",
     "summary": "Messi's Inter Miami need rebuild after Columbus Crew playoff exit, contract runs to 2028 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "2027 CONCACAF Champions Cup draw set for December 21 in Miami - 懂球帝",
     "published": "2026-12-04T14:23:00+00:00",
     "summary": "2027 CONCACAF Champions Cup draw set for December 21 in Miami 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Messi named to 2026 MLS Best XI for third straight year after 26-goal Golden Boot - 懂球帝",
     "published": "2026-12-04T13:06:00+00:00",
     "summary": "Messi named to 2026 MLS Best XI for third straight year after 26-goal Golden Boot 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lionel Messi earns twice more than Son Heung-min at MLS - VnExpress International",
     "published": "2026-12-04T13:02:11+00:00",
     "summary": "Lionel Messi earns twice more than Son Heung-min at MLS VnExpress International"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "The Numbers Game: Columbus out to maintain giant-killing playoff run against New England - beIN SPORTS",
     "published": "2026-12-04T12:27:30+00:00",
     "summary": "The Numbers Game: Columbus out to maintain giant-killing playoff run against New England beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Thiago Messi stars in Inter Miami Academy mate video as Boca Juniors badge on thermos draws attention - 懂球帝",
     "published": "2026-12-04T12:07:00+00:00",
     "summary": "Thiago Messi stars in Inter Miami Academy mate video as Boca Juniors badge on thermos draws attention 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Beyond Messi, what is Inter Miami’s plan? Plus: INEOS’ ‘catastrophic’ Swiss club - The New York Times",
     "published": "2026-12-04T11:35:19+00:00",
     "summary": "Beyond Messi, what is Inter Miami’s plan? Plus: INEOS’ ‘catastrophic’ Swiss club The New York Times"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere - Baltimore Sun",
     "published": "2026-12-04T11:32:45+00:00",
     "summary": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere Baltimore Sun"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time - Haaretz",
     "published": "2026-12-05T02:19:00+00:00",
     "summary": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Avdija getting higher usage with Portland injuries - NBC Sports",
     "published": "2026-12-04T19:06:36+00:00",
     "summary": "Avdija getting higher usage with Portland injuries NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers - Rip City Project",
     "published": "2026-12-04T18:30:36+00:00",
     "summary": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings - The Times of Israel",
     "published": "2026-12-04T17:43:00+00:00",
     "summary": "Israeli NBA star Deni Avdija cracks top 10 in league’s MVP rankings The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija turns in 27/8/10 line vs. Utah - NBC Sports",
     "published": "2026-12-04T17:37:38+00:00",
     "summary": "Deni Avdija turns in 27/8/10 line vs. Utah NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists - Yardbarker",
     "published": "2026-12-04T15:18:19+00:00",
     "summary": "Trail Blazers Beat Jazz As Deni Avdija Posts 27 Points, 10 Assists Yardbarker"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz - FantasyPros",
     "published": "2026-12-04T13:38:18+00:00",
     "summary": "Deni Avdija flirts with triple-double in Thursday’s win over Jazz FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win - Al Jazeera",
     "published": "2026-12-04T09:32:51+00:00",
     "summary": "Blazers rally from 18 down to beat Jazz in NBA; Heat and Cavaliers also win Al Jazeera"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 - PhilNews",
     "published": "2026-12-04T09:22:53+00:00",
     "summary": "Deni Avdija Posts 27 As Trail Blazers Rally Past Jazz 118-109 PhilNews"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Nets Assign Ben Saraf, Drake Powell, Joshua Jefferson to G League on Same Day - Yahoo Sports",
     "published": "2026-12-04T07:27:07+00:00",
     "summary": "Nets Assign Ben Saraf, Drake Powell, Joshua Jefferson to G League on Same Day Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz - KPTV",
     "published": "2026-12-04T07:16:00+00:00",
     "summary": "Avdija and Henderson lead the Trail Blazers to a 118-109 victory over the Jazz KPTV"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 - 懂球帝",
     "published": "2026-12-04T06:51:00+00:00",
     "summary": "Deni Avdija posts 27 points, 8 rebounds, 10 assists as Trail Blazers beat Jazz 118-109 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah - Livemint",
     "published": "2026-12-04T06:47:14+00:00",
     "summary": "Trail Blazers vs Jazz: Deni Avdija, Scoot Henderson lead Portland to 118-109 NBA win over Utah Livemint"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz - NBA.com",
     "published": "2026-12-04T06:08:08+00:00",
     "summary": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit - www.razonysaber.com",
     "published": "2026-12-04T05:56:52+00:00",
     "summary": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-04T05:49:23+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-04T05:48:40+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers' Deni Avdija: Sniffs triple-double in win - CBS Sports",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Trail Blazers' Deni Avdija: Sniffs triple-double in win CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija News: Sniffs triple-double in win - RotoWire",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Deni Avdija News: Sniffs triple-double in win RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija with the 2 Pt, 12/03/2026 - Yahoo Sports",
     "published": "2026-12-04T05:36:42+00:00",
     "summary": "Deni Avdija with the 2 Pt, 12/03/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers 118-109 Jazz (4 Dec, 2026) Final Score - ESPN",
     "published": "2026-12-04T05:23:06+00:00",
     "summary": "Trail Blazers 118-109 Jazz (4 Dec, 2026) Final Score ESPN"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Chandler Parsons Calls Deni Avdija 'Luka 2.0' as Trail Blazers Star's Breakout Rolls On - 懂球帝",
     "published": "2026-12-04T02:19:00+00:00",
     "summary": "Chandler Parsons Calls Deni Avdija 'Luka 2.0' as Trail Blazers Star's Breakout Rolls On 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping - Yahoo Sports",
     "published": "2026-12-04T02:15:00+00:00",
     "summary": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Ben Saraf Game Log | NBA - theScore",
     "published": "2026-12-04T02:05:15+00:00",
     "summary": "Ben Saraf Game Log | NBA theScore"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-04T02:00:50+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    }
   ]
  }
 ]
}
</input>