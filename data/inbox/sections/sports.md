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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-04T19:45:00Z",
     "home": "Bologna",
     "away": "Roma",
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-04T20:00:00Z",
     "home": "Sheffield Utd",
     "away": "West Ham",
     "status": "FINISHED",
     "score": "1-1"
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
     "home": "Watford",
     "away": "Millwall",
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
     "home": "Union Berlin",
     "away": "HSV",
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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T15:00:00Z",
     "home": "Bournemouth",
     "away": "Hull City",
     "status": "TIMED",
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
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-05T15:15:00Z",
     "home": "Rayo Vallecano",
     "away": "Levante",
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
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-05T15:30:00Z",
     "home": "CD Nacional",
     "away": "SL Benfica",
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Sittard",
     "away": "Zwolle",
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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-05T20:00:00Z",
     "home": "Brentford",
     "away": "Man City",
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
    "score": "42-46",
    "status": "2nd Qtr"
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
     "title": "MK Dons beat League One rivals Wycombe to reach FA Cup third round",
     "published": "2026-12-04T23:36:57+00:00",
     "summary": "Ben Wiles and Aaron Collins score as MK Dons beat fellow League One side Wycombe Wanderers 2-0 in the second round of the FA Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "Bradford beat seventh-tier Wimborne to book third-round spot",
     "published": "2026-12-04T23:23:04+00:00",
     "summary": "Bradford City beat seventh-tier Wimborne Town 2-0 in the second round of the FA Cup to advance to the third round."
    },
    {
     "ref": "bbc_football#2",
     "title": "European giants eye Donnarumma - Saturday's gossip",
     "published": "2026-12-04T22:51:24+00:00",
     "summary": "Manchester City look to retain Gianluigi Donnarumma amid European interest, Liverpool weigh up whether to sign Ronald Araujo permanently and Napoli eye Aston Villa's Tammy Abraham."
    },
    {
     "ref": "bbc_football#3",
     "title": "Saudi official Alalshikh to revive interest in Derby takeover",
     "published": "2026-12-04T21:58:19+00:00",
     "summary": "Saudi Arabia government official Turki Alalshikh prepares to revive his interest in completing a takeover of Championship side Derby County."
    },
    {
     "ref": "bbc_football#4",
     "title": "Livingston come from behind to beat Raith Rovers",
     "published": "2026-12-04T21:55:35+00:00",
     "summary": "Watch the goals as Livingston recover from a deficit to beat Raith Rovers in the Scottish Championship."
    },
    {
     "ref": "bbc_football#5",
     "title": "Watch the goals as Livingston come from behind to beat Raith Rovers",
     "published": "2026-12-04T21:55:35+00:00",
     "summary": "Watch the goals as Livingston recover from a deficit to beat Raith Rovers in the Scottish Championship."
    },
    {
     "ref": "bbc_football#6",
     "title": "Bristol Rovers appoint Evatt as boss",
     "published": "2026-12-04T20:48:21+00:00",
     "summary": "Bristol Rovers appoint Ian Evatt as their new head coach on a one-and-a-half-year deal."
    },
    {
     "ref": "bbc_football#7",
     "title": "Fans will start to trust me when Man Utd win games - Pochettino",
     "published": "2026-12-04T18:49:00+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino accepts that some of the club's supporters \"don't trust\" him currently but says that will change when the Red Devils start to win games."
    },
    {
     "ref": "bbc_football#8",
     "title": "Football Daily",
     "published": "2026-12-04T17:42:00+00:00",
     "summary": "The TCV team, minus John Murray, look ahead to two big derbies in the Premier League."
    },
    {
     "ref": "bbc_football#9",
     "title": "BBC to show Dundee & Aberdeen Scottish Cup ties",
     "published": "2026-12-04T17:10:22+00:00",
     "summary": "BBC Scotland will broadcast live television coverage of Brechin City v Dundee and Greenock Morton v Aberdeen in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#10",
     "title": "BBC to show Dundee & Aberdeen Scottish Cup ties",
     "published": "2026-12-04T17:10:22+00:00",
     "summary": "BBC Scotland will broadcast live television coverage of Brechin City v Dundee and Greenock Morton v Aberdeen in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#11",
     "title": "No Italian scorer in Serie A - a quirk or a warning?",
     "published": "2026-12-04T16:26:00+00:00",
     "summary": "No Italian scored in Serie A last weekend - but have the Azzurri actually found their world-class striker in Pio Esposito?"
    },
    {
     "ref": "bbc_football#12",
     "title": "Wales ready to deliver in World Cup play-off",
     "published": "2026-12-04T16:19:28+00:00",
     "summary": "Boss Rhian Wilkinson says Wales are \"ready to deliver\" in Saturday's Women's World Cup play-off semi-final second leg against Norway as they chase what would be the greatest result in their history."
    },
    {
     "ref": "bbc_football#13",
     "title": "Wales ready to deliver in World Cup play-off",
     "published": "2026-12-04T16:19:28+00:00",
     "summary": "Boss Rhian Wilkinson says Wales are \"ready to deliver\" in Saturday's Women's World Cup play-off semi-final second leg against Norway as they chase what would be the greatest result in their history."
    },
    {
     "ref": "bbc_football#14",
     "title": "'No plans' to loan out teenager Dowman - Arteta",
     "published": "2026-12-04T16:00:12+00:00",
     "summary": "Arsenal manager Mikel Arteta says \"there are no plans to do that\" when asked if the Premier League champions were looking to loan out teenage midfielder Max Dowman in the January transfer window."
    },
    {
     "ref": "bbc_football#15",
     "title": "O'Neill wants January signings to boost 'physically lightweight' Celtic",
     "published": "2026-12-04T15:37:59+00:00",
     "summary": "Manager Martin O'Neill admits Celtic are \"little bit lightweight physically\" and that he hopes to make signings to address that in January."
    },
    {
     "ref": "bbc_football#16",
     "title": "O'Neill wants January signings to boost 'physically lightweight' Celtic",
     "published": "2026-12-04T15:37:59+00:00",
     "summary": "Manager Martin O'Neill admits Celtic are \"little bit lightweight physically\" and that he hopes to make signings to address that in January."
    },
    {
     "ref": "bbc_football#17",
     "title": "How Brighton-style data helped Swans hire new boss",
     "published": "2026-12-04T15:26:14+00:00",
     "summary": "Who is Freyr Alexandersson? Swansea City's new head coach introduces himself - and the Swans explain how a Brighton-inspired data company helped them find him."
    },
    {
     "ref": "bbc_football#18",
     "title": "NI 'heading in the right direction' - McGinn",
     "published": "2026-12-04T15:25:24+00:00",
     "summary": "The memories of Euro 2016 will be difficult for Northern Ireland to top, but Niall McGinn believes there could be plenty more special moments coming up."
    },
    {
     "ref": "bbc_football#19",
     "title": "Leicester 'still need healing' after struggles - Martin",
     "published": "2026-12-04T15:16:36+00:00",
     "summary": "Leicester City manager Russell Martin says the one-time Premier League title winners are \"still healing\" in League One after back-to-back relegations."
    },
    {
     "ref": "bbc_football#20",
     "title": "Fernandes needs to show calmness and manners with officials - Pochettino",
     "published": "2026-12-04T15:14:51+00:00",
     "summary": "Manchester United manager Mauricio Pochettino calls on captain Bruno Fernandes to improve his manners and have some empathy with officials."
    },
    {
     "ref": "bbc_football#21",
     "title": "Time to bring in Bournemouth players? FPL gameweek 14 dilemmas",
     "published": "2026-12-04T14:58:17+00:00",
     "summary": "Are Bournemouth players the wise investment in your FPL team this weekend? BBC Sport FPL expert Heisenberg considers the dilemmas for gameweek 14."
    },
    {
     "ref": "bbc_football#22",
     "title": "England unthinkable without 150-cap Bronze",
     "published": "2026-12-04T13:37:14+00:00",
     "summary": "Lucy Bronze is in line to make her 150th appearance for her country as England look to confirm their place in the 2027 Women's World Cup on Saturday."
    },
    {
     "ref": "bbc_football#23",
     "title": "England unthinkable without 150-cap Bronze",
     "published": "2026-12-04T13:37:14+00:00",
     "summary": "Lucy Bronze is in line to make her 150th appearance for her country as England look to confirm their place in the 2027 Women's World Cup on Saturday."
    },
    {
     "ref": "bbc_football#24",
     "title": "What to expect in three-way Scottish title race this weekend",
     "published": "2026-12-04T13:33:18+00:00",
     "summary": "Kris Doolan's debut as Kilmarnock caretaker, Celtic's in-form Camilo Duran and Hearts danger man Claudio Braga are in the spotlight this weekend."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time - FOX One",
     "published": "2026-12-04T22:49:32+00:00",
     "summary": "Watch MLS Cup Final Live: Streaming, TV Channel & Start Time FOX One"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years - Hooligan Soccer",
     "published": "2026-12-04T22:45:00+00:00",
     "summary": "Five Things Inter Miami Must Do to Salvage Lionel Messi’s Final Years Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format - WZTV",
     "published": "2026-12-04T20:56:29+00:00",
     "summary": "Nashville SC joins Southeast Division in MLS’ new 2027-28 format WZTV"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind - Bolavip US",
     "published": "2026-12-04T20:24:06+00:00",
     "summary": "Cristiano Ronaldo hits 988 goals and 1,000 mark is closer with Lionel Messi way behind Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - Field Level Media",
     "published": "2026-12-04T20:11:46+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI Field Level Media"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi’s Inter Miami reportedly reopen talks over Matias Galarza’s situation in surprising twist - World Soccer Talk",
     "published": "2026-12-04T19:37:12+00:00",
     "summary": "Lionel Messi’s Inter Miami reportedly reopen talks over Matias Galarza’s situation in surprising twist World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Report: NWSL eyes Atlanta's NFL stadium for '27 title game - Reuters",
     "published": "2026-12-04T19:31:43+00:00",
     "summary": "Report: NWSL eyes Atlanta's NFL stadium for '27 title game Reuters"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LAFC hires former Columbus Crew coach Wilfried Nancy after early playoff exit - Los Angeles Times",
     "published": "2026-12-04T17:52:11+00:00",
     "summary": "LAFC hires former Columbus Crew coach Wilfried Nancy after early playoff exit Los Angeles Times"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Lionel Messi could be playing in Texas thanks to a change in the MLS format - https://latination.com/",
     "published": "2026-12-04T16:13:51+00:00",
     "summary": "Lionel Messi could be playing in Texas thanks to a change in the MLS format https://latination.com/"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami, Messi hope 2026 was just a blip. Will circumstances around the club allow for that? - The New York Times",
     "published": "2026-12-04T16:12:27+00:00",
     "summary": "Inter Miami, Messi hope 2026 was just a blip. Will circumstances around the club allow for that? The New York Times"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Messi tops MLS 2026 salary list at $28.33m, ahead of Lewandowski and Griezmann - 懂球帝",
     "published": "2026-12-04T16:06:00+00:00",
     "summary": "Messi tops MLS 2026 salary list at $28.33m, ahead of Lewandowski and Griezmann 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Crew face Revolution after eliminating Messi and Inter Miami - CBS Sports",
     "published": "2026-12-04T15:47:00+00:00",
     "summary": "Crew face Revolution after eliminating Messi and Inter Miami CBS Sports"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Antonela Roccuzzo posts video of Thiago Messi, now 14, in Inter Miami academy - 懂球帝",
     "published": "2026-12-04T15:37:00+00:00",
     "summary": "Antonela Roccuzzo posts video of Thiago Messi, now 14, in Inter Miami academy 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Antonela Roccuzzo shares Thiago Messi growth video as 14-year-old trains at Inter Miami - 懂球帝",
     "published": "2026-12-04T15:37:00+00:00",
     "summary": "Antonela Roccuzzo shares Thiago Messi growth video as 14-year-old trains at Inter Miami 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi's Inter Miami need rebuild after Columbus Crew playoff exit, contract runs to 2028 - 懂球帝",
     "published": "2026-12-04T14:37:00+00:00",
     "summary": "Messi's Inter Miami need rebuild after Columbus Crew playoff exit, contract runs to 2028 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "2027 CONCACAF Champions Cup draw set for December 21 in Miami - 懂球帝",
     "published": "2026-12-04T14:23:00+00:00",
     "summary": "2027 CONCACAF Champions Cup draw set for December 21 in Miami 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "All Blacks 2022/23 Season Official Child's Rugby Jersey - Comfort Fit, Elastic Cuffs, Batwing Design, Embossed Graphic - umlconnector.com",
     "published": "2026-12-04T13:33:10+00:00",
     "summary": "All Blacks 2022/23 Season Official Child's Rugby Jersey - Comfort Fit, Elastic Cuffs, Batwing Design, Embossed Graphic umlconnector.com"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Messi named to 2026 MLS Best XI for third straight year after 26-goal Golden Boot - 懂球帝",
     "published": "2026-12-04T13:06:00+00:00",
     "summary": "Messi named to 2026 MLS Best XI for third straight year after 26-goal Golden Boot 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi earns twice more than Son Heung-min at MLS - VnExpress International",
     "published": "2026-12-04T13:02:11+00:00",
     "summary": "Lionel Messi earns twice more than Son Heung-min at MLS VnExpress International"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "The Numbers Game: Columbus out to maintain giant-killing playoff run against New England - beIN SPORTS",
     "published": "2026-12-04T12:27:30+00:00",
     "summary": "The Numbers Game: Columbus out to maintain giant-killing playoff run against New England beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Thiago Messi stars in Inter Miami Academy mate video as Boca Juniors badge on thermos draws attention - 懂球帝",
     "published": "2026-12-04T12:07:00+00:00",
     "summary": "Thiago Messi stars in Inter Miami Academy mate video as Boca Juniors badge on thermos draws attention 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere - Baltimore Sun",
     "published": "2026-12-04T11:32:45+00:00",
     "summary": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere Baltimore Sun"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Beyond Messi, what is Inter Miami’s plan? Plus: INEOS’ ‘catastrophic’ Swiss club - The New York Times",
     "published": "2026-12-04T11:29:38+00:00",
     "summary": "Beyond Messi, what is Inter Miami’s plan? Plus: INEOS’ ‘catastrophic’ Swiss club The New York Times"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi's Inter Miami enter 2027 CONCACAF Champions Cup from round one - 懂球帝",
     "published": "2026-12-04T10:36:00+00:00",
     "summary": "Messi's Inter Miami enter 2027 CONCACAF Champions Cup from round one 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Global men’s football news quiz: Inter Miami exit, Man Utd woe and Hugh Jackman - The New York Times",
     "published": "2026-12-04T09:27:06+00:00",
     "summary": "Global men’s football news quiz: Inter Miami exit, Man Utd woe and Hugh Jackman The New York Times"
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
     "title": "Deni Avdija Scores 27 Points In Win Over Jazz - FanDuel",
     "published": "2026-12-04T06:30:28+00:00",
     "summary": "Deni Avdija Scores 27 Points In Win Over Jazz FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz - NBA.com",
     "published": "2026-12-04T06:08:08+00:00",
     "summary": "Deni Avdija, Scoot Henderson combine for 53 points vs. Jazz NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit - www.razonysaber.com",
     "published": "2026-12-04T05:56:52+00:00",
     "summary": "Jazz–Trail Blazers, 109–118: Avdija and Henderson erase an 18-point deficit www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-04T05:49:23+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-04T05:48:40+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers' Deni Avdija: Sniffs triple-double in win - CBS Sports",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Trail Blazers' Deni Avdija: Sniffs triple-double in win CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija News: Sniffs triple-double in win - RotoWire",
     "published": "2026-12-04T05:37:13+00:00",
     "summary": "Deni Avdija News: Sniffs triple-double in win RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija with the 2 Pt, 12/03/2026 - Yahoo Sports",
     "published": "2026-12-04T05:36:42+00:00",
     "summary": "Deni Avdija with the 2 Pt, 12/03/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers 118-109 Jazz (4 Dec, 2026) Final Score - ESPN",
     "published": "2026-12-04T05:23:06+00:00",
     "summary": "Trail Blazers 118-109 Jazz (4 Dec, 2026) Final Score ESPN"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Chandler Parsons Calls Deni Avdija 'Luka 2.0' as Trail Blazers Star's Breakout Rolls On - 懂球帝",
     "published": "2026-12-04T02:19:00+00:00",
     "summary": "Chandler Parsons Calls Deni Avdija 'Luka 2.0' as Trail Blazers Star's Breakout Rolls On 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping - Yahoo Sports",
     "published": "2026-12-04T02:15:00+00:00",
     "summary": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Ben Saraf Game Log | NBA - theScore",
     "published": "2026-12-04T02:05:15+00:00",
     "summary": "Ben Saraf Game Log | NBA theScore"
    }
   ]
  }
 ]
}
</input>