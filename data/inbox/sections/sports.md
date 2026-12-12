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
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "Stoke",
     "away": "West Brom",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T12:30:00Z",
     "home": "QPR",
     "away": "Watford",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T13:00:00Z",
     "home": "Levante",
     "away": "Alavés",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-12T14:00:00Z",
     "home": "Cagliari",
     "away": "Venezia FC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "Stuttgart",
     "away": "Union Berlin",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "Dortmund",
     "away": "Augsburg",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "1. FC Köln",
     "away": "RB Leipzig",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-12T14:30:00Z",
     "home": "SC Paderborn",
     "away": "Elversberg",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Sheffield Utd",
     "away": "Burnley",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Liverpool",
     "away": "Leeds United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Charlton",
     "away": "Swansea",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Cardiff",
     "away": "Southampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Blackburn",
     "away": "Derby County",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Ipswich Town",
     "away": "Newcastle",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Portsmouth",
     "away": "Birmingham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Millwall",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "Fulham",
     "away": "Brentford",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-12T15:00:00Z",
     "home": "West Ham",
     "away": "Bristol City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-12T15:15:00Z",
     "home": "Villarreal",
     "away": "Rayo Vallecano",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Utrecht",
     "away": "Sittard",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-12T15:30:00Z",
     "home": "Estoril Praia",
     "away": "Santa Clara",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-12T16:15:00Z",
     "home": "PSG",
     "away": "Paris FC",
     "status": "TIMED",
     "score": null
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
     "team": "Athletic",
     "played": 15,
     "pts": 23,
     "gd": 9
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 12,
     "pts": 27,
     "gd": 10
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
     "played": 13,
     "pts": 32,
     "gd": 17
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
     "played": 13,
     "pts": 24,
     "gd": 10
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
    "score": "92-84",
    "status": "4th Qtr"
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
     "title": "Burnham releases list of 54 events showing dealings with Manchester City",
     "published": "2026-12-12T03:07:50+00:00",
     "summary": "The prime minister has insisted details of his dealings with the club will show he \"acted in the right way\"."
    },
    {
     "ref": "bbc_football#1",
     "title": "Parkinson criticises referee in Wrexham loss by Bolton",
     "published": "2026-12-11T23:08:22+00:00",
     "summary": "Phil Parkinson delivered a scathing assessment of referee Gavin Ward's performance in Wrexham's 1-0 loss to Bolton Wanderers at Toughsheet Community Stadium."
    },
    {
     "ref": "bbc_football#2",
     "title": "Man City & Liverpool eye Kayode - Saturday's gossip",
     "published": "2026-12-11T22:11:22+00:00",
     "summary": "Brentford defender Michael Kayode a target for Liverpool and Manchester City, Barcelona are getting cold feet over a move for City striker Erling Haaland, Newcastle ready to offload forward Yoane Wissa, plus more."
    },
    {
     "ref": "bbc_football#3",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-11T22:08:00+00:00",
     "summary": "Ellen White and Ben Haines react to the Brazil 2027 World Cup draw!"
    },
    {
     "ref": "bbc_football#4",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-11T22:08:00+00:00",
     "summary": "Ellen White and Ben Haines react to the Brazil 2027 World Cup draw!"
    },
    {
     "ref": "bbc_football#5",
     "title": "Former France and Spurs keeper Lloris retires at 39",
     "published": "2026-12-11T22:03:32+00:00",
     "summary": "Former France and Tottenham goalkeeper Hugo Lloris announces his retirement from playing aged 39."
    },
    {
     "ref": "bbc_football#6",
     "title": "Fox loses World Cup rights amid Netflix deal reports",
     "published": "2026-12-11T21:20:47+00:00",
     "summary": "US broadcaster Fox loses the rights to show the next two men's World Cups amid reports Fifa agrees a deal with streaming service Netflix."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man City auditor investigated by finance regulator",
     "published": "2026-12-11T20:17:01+00:00",
     "summary": "The auditors of Manchester City's accounts during the period the club was found guilty of breaching Premier League financial rules is under investigation by a financial regulator."
    },
    {
     "ref": "bbc_football#8",
     "title": "Malta fail in request to switch Scotland date",
     "published": "2026-12-11T19:27:27+00:00",
     "summary": "Malta fail with their request to have their Euro 2028 qualifier at home to Scotland switched away from Good Friday."
    },
    {
     "ref": "bbc_football#9",
     "title": "How quiet man Morrison put the boing back in the Baggies",
     "published": "2026-12-11T19:03:27+00:00",
     "summary": "What are the qualities that have so far made management seem comparatively simple for West Bromwich Albion's James Morrison? BBC Sport has taken a look."
    },
    {
     "ref": "bbc_football#10",
     "title": "England to face Colombia and Denmark - full World Cup draw & Lionesses' route to final",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#11",
     "title": "England drawn with Colombia for 2027 Women's World Cup",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#12",
     "title": "Clubs reminded kicking spare balls will be punished",
     "published": "2026-12-11T17:42:04+00:00",
     "summary": "The Premier League reminds clubs that players will continue to be shown yellow cards for kicking balls off cones."
    },
    {
     "ref": "bbc_football#13",
     "title": "Rosenior, a Paris derby and the Ligue 1 title race",
     "published": "2026-12-11T16:57:15+00:00",
     "summary": "Liam Rosenior takes his Paris FC side across the road to rivals PSG on Saturday with both sides having eyes on the Ligue 1 title."
    },
    {
     "ref": "bbc_football#14",
     "title": "Man Utd in 'a race to believe' - Pochettino",
     "published": "2026-12-11T16:19:28+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino says he needs results to make his players believe in his methods."
    },
    {
     "ref": "bbc_football#15",
     "title": "Football Daily",
     "published": "2026-12-11T16:10:00+00:00",
     "summary": "John Murray, Ian Dennis and Ali Bruce-Ball chat commentator life and Premier League."
    },
    {
     "ref": "bbc_football#16",
     "title": "Hibs & Rangers investigated over pyro incidents",
     "published": "2026-12-11T16:02:01+00:00",
     "summary": "Premier Sports Cup finalists Hibernian and Rangers are facing Scottish Professional Football League disciplinary proceedings after recent instances of pyrotechnics use by supporters."
    },
    {
     "ref": "bbc_football#17",
     "title": "Hibs & Rangers investigated over pyro incidents",
     "published": "2026-12-11T16:02:01+00:00",
     "summary": "Premier Sports Cup finalists Hibernian and Rangers are facing Scottish Professional Football League disciplinary proceedings after recent instances of pyrotechnics use by supporters."
    },
    {
     "ref": "bbc_football#18",
     "title": "Coventry to file report over Man Utd delay",
     "published": "2026-12-11T15:59:58+00:00",
     "summary": "Coventry intend to submit a report to the Premier League over the delayed kick-off in last Saturday's match against Manchester United."
    },
    {
     "ref": "bbc_football#19",
     "title": "Gray guards against 'knee-jerk' Kilmarnock decisions in January",
     "published": "2026-12-11T15:47:41+00:00",
     "summary": "David Gray vows not to make any \"kneejerk\" signings in January as he looks to steer Kilmarnock away from relegation trouble."
    },
    {
     "ref": "bbc_football#20",
     "title": "Gray guards against 'knee-jerk' January decisions",
     "published": "2026-12-11T15:47:41+00:00",
     "summary": "David Gray vows not to make any \"kneejerk\" signings in January as he looks to steer Kilmarnock away from relegation trouble."
    },
    {
     "ref": "bbc_football#21",
     "title": "Hibs can 'write history' in final against Rangers, says Reedijk",
     "published": "2026-12-11T14:58:46+00:00",
     "summary": "Hibernian have the opportunity to \"write history\" in Sunday's Scottish League Cup final meeting with Rangers at Hampden, says manager Marink Reedijk."
    },
    {
     "ref": "bbc_football#22",
     "title": "Hibs can 'write history' in final, says Reedijk",
     "published": "2026-12-11T14:58:46+00:00",
     "summary": "Hibernian have the opportunity to \"write history\" in Sunday's Scottish League Cup final meeting with Rangers at Hampden, says manager Marink Reedijk."
    },
    {
     "ref": "bbc_football#23",
     "title": "Mansfield-Spurs and Forest-Liverpool to air on BBC",
     "published": "2026-12-11T14:42:38+00:00",
     "summary": "BBC Sport will show two FA Cup third ties live in January, with Mansfield Town's fixture against Tottenham Hotspur and Nottingham Forest's match with Liverpool selected for broadcast."
    },
    {
     "ref": "bbc_football#24",
     "title": "Judges reject appeal for rapist Goodwillie to face private prosecution",
     "published": "2026-12-11T13:46:44+00:00",
     "summary": "A civil action previously found the former Scotland footballer raped Denise Clair at a flat in Armadale in January 2011."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF (AGENT) v LA Galaxy (INFERNO) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T03:31:49+00:00",
     "summary": "Inter Miami CF (AGENT) v LA Galaxy (INFERNO) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (ASHE) v LA Galaxy (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T03:19:48+00:00",
     "summary": "Inter Miami CF (ASHE) v LA Galaxy (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (ASHE) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T02:21:42+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (ASHE) v Whitecaps FC (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T02:21:42+00:00",
     "summary": "Inter Miami CF (ASHE) v Whitecaps FC (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "LA Galaxy (TEMPEST) v Inter Miami CF (ASHE) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T01:35:34+00:00",
     "summary": "LA Galaxy (TEMPEST) v Inter Miami CF (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Ex-USMNT Star Brek Shea Delivers Brutally Honest Take on CONCACAF Champions Cup - Heavy.com",
     "published": "2026-12-12T01:24:00+00:00",
     "summary": "Ex-USMNT Star Brek Shea Delivers Brutally Honest Take on CONCACAF Champions Cup Heavy.com"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Miami vs. Tijuana (5 Aug, 2027) Live Score - ESPN Philippines",
     "published": "2026-12-12T01:04:08+00:00",
     "summary": "Miami vs. Tijuana (5 Aug, 2027) Live Score ESPN Philippines"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "USAvsJAM 12-13-2026 | MLS Match Recap - MLSsoccer.com",
     "published": "2026-12-12T00:50:43+00:00",
     "summary": "USAvsJAM 12-13-2026 | MLS Match Recap MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (DIRECTOR) v Whitecaps FC (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-12T00:25:26+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v Whitecaps FC (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami buy Palmeiras defender Micael permanently after loan spell - 懂球帝",
     "published": "2026-12-11T23:02:00+00:00",
     "summary": "Inter Miami buy Palmeiras defender Micael permanently after loan spell 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Whitecaps FC (CHASER) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T22:57:00+00:00",
     "summary": "Whitecaps FC (CHASER) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Whitecaps out to turn experience into advantage vs. St. Louis City - Miami Herald",
     "published": "2026-12-11T22:28:05+00:00",
     "summary": "Whitecaps out to turn experience into advantage vs. St. Louis City Miami Herald"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Atlanta United (BOUNTY) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T21:30:38+00:00",
     "summary": "Atlanta United (BOUNTY) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami in talks to re-sign Luis Suárez after 2026 contract expiry - 懂球帝",
     "published": "2026-12-11T21:21:00+00:00",
     "summary": "Inter Miami in talks to re-sign Luis Suárez after 2026 contract expiry 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "USMNT to Host Jamaica in Friendly at Inter Miami Stadium on Dec. 13 - Wisevoter",
     "published": "2026-12-11T21:02:00+00:00",
     "summary": "USMNT to Host Jamaica in Friendly at Inter Miami Stadium on Dec. 13 Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Pep Biel Has Already Beaten Lionel Messi in One MLS Category Now He Could Deny Him the MLS Cup - Pasión Fútbol",
     "published": "2026-12-11T20:01:15+00:00",
     "summary": "Pep Biel Has Already Beaten Lionel Messi in One MLS Category Now He Could Deny Him the MLS Cup Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Three Inter Miami CF Academy Teams in Action at MLS NEXT Fest 2026 - Inter Miami CF",
     "published": "2026-12-11T19:23:04+00:00",
     "summary": "Three Inter Miami CF Academy Teams in Action at MLS NEXT Fest 2026 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Luis Suárez Set to Extend Inter Miami Contract for Another Season With a Pay Cut - Pasión Fútbol",
     "published": "2026-12-11T19:21:22+00:00",
     "summary": "Luis Suárez Set to Extend Inter Miami Contract for Another Season With a Pay Cut Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Messi, Not Just Soccer: Leo Becomes Ken and Enters the World of Harry Potter - jiji press",
     "published": "2026-12-11T18:36:45+00:00",
     "summary": "Messi, Not Just Soccer: Leo Becomes Ken and Enters the World of Harry Potter jiji press"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami and Luis Suárez Would Be Making Progress on the Renewal of the Uruguayan Forward - beIN SPORTS",
     "published": "2026-12-11T16:44:07+00:00",
     "summary": "Inter Miami and Luis Suárez Would Be Making Progress on the Renewal of the Uruguayan Forward beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami CF Academy U-14s Set to Feature in the 2026 El Arbolito Cup in Austin, Texas - Inter Miami CF",
     "published": "2026-12-11T16:17:52+00:00",
     "summary": "Inter Miami CF Academy U-14s Set to Feature in the 2026 El Arbolito Cup in Austin, Texas Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "MLS insider reports Sir David Beckham interest in Manchester United takeover - centredevils",
     "published": "2026-12-11T15:25:40+00:00",
     "summary": "MLS insider reports Sir David Beckham interest in Manchester United takeover centredevils"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami and Levi’s Provide an Exclusive Shopping Experience for Individuals Experiencing Situational Homelessness - Inter Miami CF",
     "published": "2026-12-11T15:07:48+00:00",
     "summary": "Inter Miami and Levi’s Provide an Exclusive Shopping Experience for Individuals Experiencing Situational Homelessness Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "David Beckham backed to save Man Utd with 'intention to buy club' made public - AOL.co.uk",
     "published": "2026-12-11T15:01:08+00:00",
     "summary": "David Beckham backed to save Man Utd with 'intention to buy club' made public AOL.co.uk"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Will Luis Suárez leave Inter Miami or will he sign a new deal? - Diario AS",
     "published": "2026-12-11T14:33:34+00:00",
     "summary": "Will Luis Suárez leave Inter Miami or will he sign a new deal? Diario AS"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings - Haaretz",
     "published": "2026-12-12T01:11:00+00:00",
     "summary": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-11T11:16:17+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-11T10:07:59+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija scores 27 in blowout loss to Mavs - NBC Sports",
     "published": "2026-12-11T05:33:34+00:00",
     "summary": "Deni Avdija scores 27 in blowout loss to Mavs NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - BVM Sports",
     "published": "2026-12-11T04:41:45+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers fall flat in Dallas - KATU",
     "published": "2026-12-11T04:23:07+00:00",
     "summary": "Trail Blazers fall flat in Dallas KATU"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers' Deni Avdija: Plagued by turnovers - CBS Sports",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Trail Blazers' Deni Avdija: Plagued by turnovers CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija News: Plagued by turnovers - RotoWire",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Deni Avdija News: Plagued by turnovers RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play - ESPN",
     "published": "2026-12-11T03:53:57+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija finishes through contact, 12/10/2026 - Yahoo Sports",
     "published": "2026-12-11T03:47:33+00:00",
     "summary": "Deni Avdija finishes through contact, 12/10/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner - Dallas Hoops Journal",
     "published": "2026-12-11T00:12:23+00:00",
     "summary": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard - roundtable.io",
     "published": "2026-12-10T20:44:18+00:00",
     "summary": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' - The Jerusalem Post",
     "published": "2026-12-10T20:00:00+00:00",
     "summary": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team - 懂球帝",
     "published": "2026-12-10T17:48:00+00:00",
     "summary": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction - Fadeaway World",
     "published": "2026-12-10T14:59:33+00:00",
     "summary": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks - WLTX",
     "published": "2026-12-10T05:06:00+00:00",
     "summary": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Wizards continue to find out Blazers were right about Deni Avdija - Rip City Project",
     "published": "2026-12-10T04:06:00+00:00",
     "summary": "Wizards continue to find out Blazers were right about Deni Avdija Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters - NBC Sports",
     "published": "2026-12-09T18:47:13+00:00",
     "summary": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star - Ynetnews",
     "published": "2026-12-09T06:59:00+00:00",
     "summary": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star Ynetnews"
    }
   ]
  }
 ]
}
</input>