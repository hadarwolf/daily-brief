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
  "home": "Málaga",
  "away": "Barça",
  "kickoff_utc": "2026-12-12T17:30:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Portland Trail Blazers",
  "away": "Atlanta Hawks",
  "kickoff_utc": "2026-12-13T03:00:00.000Z"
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
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-11T19:30:00Z",
     "home": "HSV",
     "away": "Schalke",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-11T19:45:00Z",
     "home": "Udinese",
     "away": "Frosinone",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-11T19:45:00Z",
     "home": "Auxerre",
     "away": "Toulouse",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-11T20:00:00Z",
     "home": "Bolton",
     "away": "Wrexham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-11T20:00:00Z",
     "home": "Elche",
     "away": "Sevilla FC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-11T20:15:00Z",
     "home": "Acad. Viseu",
     "away": "Arouca",
     "status": "TIMED",
     "score": null
    }
   ],
   "today": [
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "QPR",
     "away": "Watford",
     "status": "FINISHED",
     "score": "3-2"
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
     "home": "Stuttgart",
     "away": "Union Berlin",
     "status": "FINISHED",
     "score": "2-1"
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
     "home": "SC Paderborn",
     "away": "Elversberg",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Ipswich Town",
     "away": "Newcastle",
     "status": "IN_PLAY",
     "score": "0-3"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Sheffield Utd",
     "away": "Burnley",
     "status": "LIVE",
     "score": "3-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Liverpool",
     "away": "Leeds United",
     "status": "IN_PLAY",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Charlton",
     "away": "Swansea",
     "status": "LIVE",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Cardiff",
     "away": "Southampton",
     "status": "LIVE",
     "score": "3-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Blackburn",
     "away": "Derby County",
     "status": "LIVE",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Portsmouth",
     "away": "Birmingham",
     "status": "LIVE",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Millwall",
     "status": "LIVE",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Fulham",
     "away": "Brentford",
     "status": "IN_PLAY",
     "score": "0-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "West Ham",
     "away": "Bristol City",
     "status": "LIVE",
     "score": "2-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T15:15:00Z",
     "home": "Villarreal",
     "away": "Rayo Vallecano",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Utrecht",
     "away": "Sittard",
     "status": "PAUSED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Estoril Praia",
     "away": "Santa Clara",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T16:15:00Z",
     "home": "PSG",
     "away": "Paris FC",
     "status": "IN_PLAY",
     "score": "1-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T17:00:00Z",
     "home": "Lecce",
     "away": "Sassuolo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T17:30:00Z",
     "home": "M'gladbach",
     "away": "Frankfurt",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T17:30:00Z",
     "home": "Man City",
     "away": "Chelsea",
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
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T17:45:00Z",
     "home": "Heerenveen",
     "away": "Go Ahead",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T18:00:00Z",
     "home": "Marítimo",
     "away": "Rio Ave",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Le Havre",
     "away": "Le Mans",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Nice",
     "away": "RC Lens",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Angers SCO",
     "away": "Strasbourg",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Brest",
     "away": "Troyes",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T19:45:00Z",
     "home": "Como 1907",
     "away": "Bologna",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T20:00:00Z",
     "home": "Real Betis",
     "away": "Santander",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T20:00:00Z",
     "home": "Zwolle",
     "away": "Excelsior",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T20:30:00Z",
     "home": "Gil Vicente",
     "away": "Sporting CP",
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
     "played": 14,
     "pts": 27,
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
     "played": 16,
     "pts": 45,
     "gd": 44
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
     "played": 15,
     "pts": 30,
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
     "gd": 5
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
     "played": 14,
     "pts": 29,
     "gd": 11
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
     "gd": 18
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
     "gd": 9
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
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
      "status": "TIMED",
      "score": null
     },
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
    "home": "Boston Celtics",
    "away": "San Antonio Spurs",
    "score": "94-84",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Memphis Grizzlies",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-12T22:00:00Z"
   },
   {
    "home": "Washington Wizards",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-13T00:00:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-13T00:30:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-13T01:00:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-13T01:30:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-13T02:00:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-13T02:30:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-12-13T03:00:00Z"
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
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    },
    {
     "ref": "bbc_football#1",
     "title": "Chelsea ensure London remains royal blue",
     "published": "2026-12-12T16:36:17+00:00",
     "summary": "Chelsea teach London City Lionesses a bruising lesson about the top of the Women's Super League to keep bragging rights in the capital."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Every team wants to beat us' - Bronze praises Chelsea spirit",
     "published": "2026-12-12T15:45:29+00:00",
     "summary": "Lucy Bronze says Chelsea must maintain high standards as a 5-1 win against London City Lionesses puts them five points clear in the Women's Super League."
    },
    {
     "ref": "bbc_football#3",
     "title": "Chelsea's five-star statement win against London City",
     "published": "2026-12-12T15:28:40+00:00",
     "summary": "Chelsea tighten their grip on top spot in the Women's Super League with a statement victory over high-flying London City Lionesses at Stamford Bridge."
    },
    {
     "ref": "bbc_football#4",
     "title": "Celtic keep eye on striker Chiakha - gossip",
     "published": "2026-12-12T09:19:38+00:00",
     "summary": "Celtic linked with January moves for forwards in Norway and Israel..."
    },
    {
     "ref": "bbc_football#5",
     "title": "Is teenage superstar Lamine Yamal at risk of burnout?",
     "published": "2026-12-12T08:31:45+00:00",
     "summary": "Barcelona and Spain have a generational talent in Lamine Yamal, but a growing list of fitness problems and a huge workload are raising questions about how carefully his career is being managed."
    },
    {
     "ref": "bbc_football#6",
     "title": "Burnham releases list of 54 events showing dealings with Manchester City",
     "published": "2026-12-12T08:06:20+00:00",
     "summary": "The prime minister has insisted details of his dealings with the club will show he \"acted in the right way\"."
    },
    {
     "ref": "bbc_football#7",
     "title": "Maresca faces Chelsea reunion after bitter separation",
     "published": "2026-12-12T07:54:23+00:00",
     "summary": "Manchester City manager Enzo Maresca says he is \"very happy\" with his Chelsea experience but will celebrate if he beats his former club on Saturday."
    },
    {
     "ref": "bbc_football#8",
     "title": "Busy schedule exposes Liverpool squad - will they act in January?",
     "published": "2026-12-12T07:33:23+00:00",
     "summary": "The past two weeks have highlighted the shallow nature of Liverpool's squad - and the weaknesses that must be addressed."
    },
    {
     "ref": "bbc_football#9",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-12T07:01:02+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#10",
     "title": "Tottenham boost European hopes with narrow win over Charlton",
     "published": "2026-12-12T06:21:26+00:00",
     "summary": "Tottenham moved level on points with London City Lionesses in the Champions League qualification spots with a needlessly narrow home win over Women's Super League bottom side Charlton."
    },
    {
     "ref": "bbc_football#11",
     "title": "Arsenal hit four in win over Everton",
     "published": "2026-12-12T06:18:26+00:00",
     "summary": "Taylor Hinds scored a stunning individual goal before Alessia Russo hit a double as Arsenal began life after Renee Slegers with an impressive Women's Super League victory at Everton."
    },
    {
     "ref": "bbc_football#12",
     "title": "Parkinson criticises referee in Wrexham defeat by Bolton",
     "published": "2026-12-11T23:08:22+00:00",
     "summary": "Phil Parkinson delivered a scathing assessment of referee Gavin Ward's performance in Wrexham's 1-0 loss to Bolton Wanderers at Toughsheet Community Stadium."
    },
    {
     "ref": "bbc_football#13",
     "title": "Man City & Liverpool eye Kayode - Saturday's gossip",
     "published": "2026-12-11T22:11:22+00:00",
     "summary": "Brentford defender Michael Kayode a target for Liverpool and Manchester City, Barcelona are getting cold feet over a move for City striker Erling Haaland, Newcastle ready to offload forward Yoane Wissa, plus more."
    },
    {
     "ref": "bbc_football#14",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-11T22:08:00+00:00",
     "summary": "Ellen White and Ben Haines react to the Brazil 2027 World Cup draw!"
    },
    {
     "ref": "bbc_football#15",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-11T22:08:00+00:00",
     "summary": "Ellen White and Ben Haines react to the Brazil 2027 World Cup draw!"
    },
    {
     "ref": "bbc_football#16",
     "title": "Former France and Spurs keeper Lloris retires at 39",
     "published": "2026-12-11T22:03:32+00:00",
     "summary": "Former France and Tottenham goalkeeper Hugo Lloris announces his retirement from playing aged 39."
    },
    {
     "ref": "bbc_football#17",
     "title": "Fox loses World Cup rights amid Netflix deal reports",
     "published": "2026-12-11T21:20:47+00:00",
     "summary": "US broadcaster Fox loses the rights to show the next two men's World Cups amid reports Fifa agrees a deal with streaming service Netflix."
    },
    {
     "ref": "bbc_football#18",
     "title": "Man City auditor investigated by finance regulator",
     "published": "2026-12-11T20:17:01+00:00",
     "summary": "The auditors of Manchester City's accounts during the period the club was found guilty of breaching Premier League financial rules is under investigation by a financial regulator."
    },
    {
     "ref": "bbc_football#19",
     "title": "Malta fail in request to switch Scotland date",
     "published": "2026-12-11T19:27:27+00:00",
     "summary": "Malta fail with their request to have their Euro 2028 qualifier at home to Scotland switched away from Good Friday."
    },
    {
     "ref": "bbc_football#20",
     "title": "England to face Colombia and Denmark - full World Cup draw & Lionesses' route to final",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#21",
     "title": "England drawn with Colombia for 2027 Women's World Cup",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#22",
     "title": "Clubs reminded kicking spare balls will be punished",
     "published": "2026-12-11T17:42:04+00:00",
     "summary": "The Premier League reminds clubs that players will continue to be shown yellow cards for kicking balls off cones."
    },
    {
     "ref": "bbc_football#23",
     "title": "Rosenior, a Paris derby and the Ligue 1 title race",
     "published": "2026-12-11T16:57:15+00:00",
     "summary": "Liam Rosenior takes his Paris FC side across the road to rivals PSG on Saturday with both teams having eyes on the Ligue 1 title."
    },
    {
     "ref": "bbc_football#24",
     "title": "Man Utd in 'a race to believe' - Pochettino",
     "published": "2026-12-11T16:19:28+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino says he needs results to make his players believe in his methods."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "USAvsJAM 12-13-2026 | MLS Match Recap - MLSsoccer.com",
     "published": "2026-12-12T12:50:44+00:00",
     "summary": "USAvsJAM 12-13-2026 | MLS Match Recap MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami Still Negotiating New Deal With Luis Suarez After Contract Expiry - Wisevoter",
     "published": "2026-12-12T11:08:00+00:00",
     "summary": "Inter Miami Still Negotiating New Deal With Luis Suarez After Contract Expiry Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "2027 Inter Miami CF Roster Decisions & Offseason Guide - Spotrac",
     "published": "2026-12-12T10:45:25+00:00",
     "summary": "2027 Inter Miami CF Roster Decisions & Offseason Guide Spotrac"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami remain in talks with Luis Suarez over new deal for 2027 - reports - Tribuna.com",
     "published": "2026-12-12T10:43:00+00:00",
     "summary": "Inter Miami remain in talks with Luis Suarez over new deal for 2027 - reports Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Lionel Messi earns more than double an entire MLS team's payroll as new salary figures are revealed - Lente Desportiva",
     "published": "2026-12-12T08:00:00+00:00",
     "summary": "Lionel Messi earns more than double an entire MLS team's payroll as new salary figures are revealed Lente Desportiva"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Miami vs. Tijuana (4 Aug, 2027) Live Score - ESPN",
     "published": "2026-12-12T05:45:06+00:00",
     "summary": "Miami vs. Tijuana (4 Aug, 2027) Live Score ESPN"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (AGENT) v Whitecaps FC (FORCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T05:28:12+00:00",
     "summary": "Inter Miami CF (AGENT) v Whitecaps FC (FORCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LA Galaxy (INFERNO) v Inter Miami CF (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T05:28:10+00:00",
     "summary": "LA Galaxy (INFERNO) v Inter Miami CF (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Ex-USMNT Star Brek Shea Delivers Brutally Honest Take on CONCACAF Champions Cup - Yahoo Sports",
     "published": "2026-12-12T04:24:00+00:00",
     "summary": "Ex-USMNT Star Brek Shea Delivers Brutally Honest Take on CONCACAF Champions Cup Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Whitecaps FC (FORCE) v Inter Miami CF (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T04:17:55+00:00",
     "summary": "Whitecaps FC (FORCE) v Inter Miami CF (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Atlanta United (HOLLYWOOD) v Inter Miami CF (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T04:17:52+00:00",
     "summary": "Atlanta United (HOLLYWOOD) v Inter Miami CF (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi says father Jorge's death stopped him playing at his best for Inter Miami - 懂球帝",
     "published": "2026-12-12T04:04:00+00:00",
     "summary": "Messi says father Jorge's death stopped him playing at his best for Inter Miami 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (AGENT) v LA Galaxy (INFERNO) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T03:31:49+00:00",
     "summary": "Inter Miami CF (AGENT) v LA Galaxy (INFERNO) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "A Barrier That Even Son Heung-min and Messi Couldn't Overcome... MLS Favored the 'Team'... LAFC and Inter Miami, Both Boasting Stars, Eliminated from Playoffs - 재경일보",
     "published": "2026-12-12T03:25:04+00:00",
     "summary": "A Barrier That Even Son Heung-min and Messi Couldn't Overcome... MLS Favored the 'Team'... LAFC and Inter Miami, Both Boasting Stars, Eliminated from Playoffs 재경일보"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (ASHE) v LA Galaxy (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T03:19:48+00:00",
     "summary": "Inter Miami CF (ASHE) v LA Galaxy (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (ASHE) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T02:21:42+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (ASHE) v Whitecaps FC (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T02:21:42+00:00",
     "summary": "Inter Miami CF (ASHE) v Whitecaps FC (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "LA Galaxy (TEMPEST) v Inter Miami CF (ASHE) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T01:35:34+00:00",
     "summary": "LA Galaxy (TEMPEST) v Inter Miami CF (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF (DIRECTOR) v Whitecaps FC (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T00:25:26+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v Whitecaps FC (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami buy Palmeiras defender Micael permanently after loan spell - 懂球帝",
     "published": "2026-12-11T23:02:00+00:00",
     "summary": "Inter Miami buy Palmeiras defender Micael permanently after loan spell 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Whitecaps FC (CHASER) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T22:57:00+00:00",
     "summary": "Whitecaps FC (CHASER) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Whitecaps out to turn experience into advantage vs. St. Louis City - Miami Herald",
     "published": "2026-12-11T22:28:05+00:00",
     "summary": "Whitecaps out to turn experience into advantage vs. St. Louis City Miami Herald"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Trump honors Lionel Messi and MLS Cup champion Inter Miami teammates - www.standardmedia.co.ke",
     "published": "2026-12-11T22:11:37+00:00",
     "summary": "Trump honors Lionel Messi and MLS Cup champion Inter Miami teammates www.standardmedia.co.ke"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Tomás Avilés Returns to Inter Miami With a Key Role in Kily González’s Plans for 2027 - Pasión Fútbol",
     "published": "2026-12-11T22:00:21+00:00",
     "summary": "Tomás Avilés Returns to Inter Miami With a Key Role in Kily González’s Plans for 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Atlanta United (BOUNTY) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T21:30:38+00:00",
     "summary": "Atlanta United (BOUNTY) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Atlanta Hawks @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-12T09:07:58+00:00",
     "summary": "Atlanta Hawks @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings - Haaretz",
     "published": "2026-12-12T01:11:00+00:00",
     "summary": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-11T11:16:17+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija scores 27 in blowout loss to Mavs - NBC Sports",
     "published": "2026-12-11T10:26:57+00:00",
     "summary": "Deni Avdija scores 27 in blowout loss to Mavs NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-11T10:07:59+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - BVM Sports",
     "published": "2026-12-11T04:41:45+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers fall flat in Dallas - KATU",
     "published": "2026-12-11T04:23:07+00:00",
     "summary": "Trail Blazers fall flat in Dallas KATU"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers' Deni Avdija: Plagued by turnovers - CBS Sports",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Trail Blazers' Deni Avdija: Plagued by turnovers CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija News: Plagued by turnovers - RotoWire",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Deni Avdija News: Plagued by turnovers RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play - ESPN",
     "published": "2026-12-11T03:53:57+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija finishes through contact, 12/10/2026 - Yahoo Sports",
     "published": "2026-12-11T03:47:33+00:00",
     "summary": "Deni Avdija finishes through contact, 12/10/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner - Dallas Hoops Journal",
     "published": "2026-12-11T00:12:23+00:00",
     "summary": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard - roundtable.io",
     "published": "2026-12-10T20:44:18+00:00",
     "summary": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' - The Jerusalem Post",
     "published": "2026-12-10T20:00:00+00:00",
     "summary": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team - 懂球帝",
     "published": "2026-12-10T17:48:00+00:00",
     "summary": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Mavericks’ First Job vs. Blazers Is Stopping Deni Avdija - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "Mavericks’ First Job vs. Blazers Is Stopping Deni Avdija Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction - Fadeaway World",
     "published": "2026-12-10T14:59:33+00:00",
     "summary": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Mavericks 129-95 Trail Blazers (Dec 10, 2026) Final Score - ESPN",
     "published": "2026-12-10T08:00:00+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (Dec 10, 2026) Final Score ESPN"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks - WLTX",
     "published": "2026-12-10T05:06:00+00:00",
     "summary": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Wizards continue to find out Blazers were right about Deni Avdija - Rip City Project",
     "published": "2026-12-10T04:06:00+00:00",
     "summary": "Wizards continue to find out Blazers were right about Deni Avdija Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    }
   ]
  }
 ]
}
</input>