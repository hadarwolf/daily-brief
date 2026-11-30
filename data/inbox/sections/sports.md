Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Brooklyn Nets",
  "away": "Oklahoma City Thunder",
  "kickoff_utc": "2026-12-01T00:30:00.000Z"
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
     "status": "FINISHED",
     "score": "3-4"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T11:30:00Z",
     "home": "Udinese",
     "away": "Fiorentina",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-11-29T12:00:00Z",
     "home": "Swansea",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T12:00:00Z",
     "home": "Everton",
     "away": "Liverpool",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T13:00:00Z",
     "home": "Valencia",
     "away": "Osasuna",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T13:30:00Z",
     "home": "Sittard",
     "away": "Heerenveen",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T13:30:00Z",
     "home": "Feyenoord",
     "away": "Ajax",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T14:00:00Z",
     "home": "Sassuolo",
     "away": "Napoli",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T14:00:00Z",
     "home": "Auxerre",
     "away": "Marseille",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Sunderland",
     "away": "Tottenham",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Fulham",
     "away": "Bournemouth",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Brighton Hove",
     "away": "Newcastle",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-11-29T14:05:00Z",
     "home": "Crystal Palace",
     "away": "Hull City",
     "status": "FINISHED",
     "score": "2-3"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T14:30:00Z",
     "home": "Freiburg",
     "away": "RB Leipzig",
     "status": "FINISHED",
     "score": "2-2"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T15:45:00Z",
     "home": "Zwolle",
     "away": "AZ",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T16:15:00Z",
     "home": "Toulouse",
     "away": "Stade Rennais",
     "status": "FINISHED",
     "score": "3-2"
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
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T16:30:00Z",
     "home": "Hoffenheim",
     "away": "Augsburg",
     "status": "FINISHED",
     "score": "0-4"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T17:00:00Z",
     "home": "Roma",
     "away": "Monza",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T17:30:00Z",
     "home": "Celta",
     "away": "Villarreal",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-29T18:00:00Z",
     "home": "Gil Vicente",
     "away": "Estoril Praia",
     "status": "FINISHED",
     "score": "4-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-11-29T18:30:00Z",
     "home": "Dortmund",
     "away": "Leverkusen",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "Coritiba",
     "away": "Flamengo",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "Vitória",
     "away": "Santos",
     "status": "FINISHED",
     "score": "2-3"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-11-29T19:00:00Z",
     "home": "NEC",
     "away": "Twente",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-11-29T19:45:00Z",
     "home": "Olympique Lyon",
     "away": "Monaco",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-29T19:45:00Z",
     "home": "Como 1907",
     "away": "Juventus",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-29T20:00:00Z",
     "home": "Real Sociedad",
     "away": "Sevilla FC",
     "status": "FINISHED",
     "score": "2-4"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-29T20:30:00Z",
     "home": "Porto",
     "away": "Sporting CP",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Mirassol",
     "away": "Paranaense",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Corinthians",
     "away": "Grêmio",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T21:30:00Z",
     "home": "Internacional",
     "away": "Bragantino",
     "status": "FINISHED",
     "score": "1-0"
    }
   ],
   "today": [
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-11-29T22:30:00Z",
     "home": "Mineiro",
     "away": "Vasco da Gama",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-30T17:30:00Z",
     "home": "Lecce",
     "away": "Atalanta",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-30T19:45:00Z",
     "home": "Cagliari",
     "away": "Milan",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-30T20:00:00Z",
     "home": "Espanyol",
     "away": "Getafe",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-30T20:15:00Z",
     "home": "Casa Pia",
     "away": "Braga",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-30T20:15:00Z",
     "home": "SL Benfica",
     "away": "Famalicão",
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
     "played": 12,
     "pts": 29,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 12,
     "pts": 23,
     "gd": 8
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 12,
     "pts": 22,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 12,
     "pts": 22,
     "gd": 8
    },
    {
     "pos": 5,
     "team": "Bournemouth",
     "played": 12,
     "pts": 21,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 12,
     "pts": 20,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 14,
     "pts": 39,
     "gd": 40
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
     "team": "Sevilla FC",
     "played": 14,
     "pts": 22,
     "gd": 0
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 14,
     "pts": 22,
     "gd": -2
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 11,
     "pts": 24,
     "gd": 9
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
     "played": 13,
     "pts": 33,
     "gd": 29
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
     "team": "Como 1907",
     "played": 13,
     "pts": 29,
     "gd": 13
    },
    {
     "pos": 5,
     "team": "Milan",
     "played": 12,
     "pts": 27,
     "gd": 14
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
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-11-29T16:30:00Z",
      "home": "Arsenal",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-2"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-11-29T15:15:00Z",
      "home": "Deportivo",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-5"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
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
     }
    ]
   }
  }
 },
 "nba_data": {
  "games_last_night": [
   {
    "home": "Memphis Grizzlies",
    "away": "Los Angeles Lakers",
    "score": "95-103",
    "status": "Final"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Boston Celtics",
    "score": "126-105",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Phoenix Suns",
    "score": "112-105",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Miami Heat",
    "score": "119-124",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Orlando Magic",
    "score": "101-108",
    "status": "Final"
   },
   {
    "home": "New York Knicks",
    "away": "Atlanta Hawks",
    "score": "108-132",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "Denver Nuggets",
    "score": "118-105",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "New Orleans Pelicans",
    "score": "112-109",
    "status": "Final"
   },
   {
    "home": "Golden State Warriors",
    "away": "LA Clippers",
    "score": "103-103",
    "status": "4th Qtr"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": "54-68",
    "status": "3rd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-01T00:00:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-01T00:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-01T00:30:00Z"
   },
   {
    "home": "Houston Rockets",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-01T00:30:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-12-01T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-01T01:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-01T03:00:00Z"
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
     "title": "Did 'brilliant' Maddison mean to score direct from corner?",
     "published": "2026-11-30T00:21:19+00:00",
     "summary": "Match of the Day's Shay Given analyses James Maddison's performance for Tottenham in their 2-0 win against Sunderland, as the midfielder found the net twice, including a magnificent strike directly from a corner."
    },
    {
     "ref": "bbc_football#1",
     "title": "Did Gabriel foul Donnarumma on Arsenal equaliser?",
     "published": "2026-11-30T00:05:05+00:00",
     "summary": "Match of the Day's Shay Given believes that Arsenal's second goal should not have stood, as he says Gabriel fouled Man City goalkeeper Gianluigi Donnarumma in an incident that was checked by VAR."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Clear as day!' - pundits baffled by Gyokeres handball call",
     "published": "2026-11-30T00:05:03+00:00",
     "summary": "Match of the Day's Gabby Logan, Conor Coady and Shay Given question the decision not to award a penalty for handball by Viktor Gyokeres in Arsenal's draw with Man City."
    },
    {
     "ref": "bbc_football#3",
     "title": "Has Scotland got another three-team title race on its hands?",
     "published": "2026-11-29T23:16:23+00:00",
     "summary": "Heart of Midlothian's 3-1 win over reigning champions Celtic leaves Rangers top of the Scottish Premiership, so do we have a three-team title race for a second year running?"
    },
    {
     "ref": "bbc_football#4",
     "title": "Has Scotland got another three-team title race on its hands?",
     "published": "2026-11-29T23:16:23+00:00",
     "summary": "Heart of Midlothian's 3-1 win over reigning champions Celtic leaves Rangers top of the Scottish Premiership, so do we have a three-team title race for a second year running?"
    },
    {
     "ref": "bbc_football#5",
     "title": "109-year-old Sirius win Swedish title for first time on dramatic final day",
     "published": "2026-11-29T21:46:15+00:00",
     "summary": "Swedish club Sirius win the country's top flight league, Allsvenskan, for the first time in their 119-year history."
    },
    {
     "ref": "bbc_football#6",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-11-29T21:32:07+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#7",
     "title": "Watch highlights as Hearts beat Celtic in Scottish Premiership",
     "published": "2026-11-29T21:20:47+00:00",
     "summary": "Watch highlights as Heart of Midlothian defeat Celtic 3-1 to move into third place in the Scottish Premiership, with the visitors left trailing leaders Rangers by two points."
    },
    {
     "ref": "bbc_football#8",
     "title": "Watch highlights as Hearts beat Celtic in Scottish Premiership",
     "published": "2026-11-29T21:20:47+00:00",
     "summary": "Watch highlights as Heart of Midlothian defeat Celtic 3-1 to move into third place in the Scottish Premiership, with the visitors left trailing leaders Rangers by two points."
    },
    {
     "ref": "bbc_football#9",
     "title": "Richarlison on Man Utd's radar for January - Monday's gossip",
     "published": "2026-11-29T21:16:24+00:00",
     "summary": "Manchester United target Richarlison in January, Chelsea do not want Alejandro Garnacho to return from Aston Villa and three Serie A clubs are eyeing Joshua Zirkzee."
    },
    {
     "ref": "bbc_football#10",
     "title": "Blatant handball? Foul? Hair pull? - Man City fury in Arsenal draw",
     "published": "2026-11-29T20:44:18+00:00",
     "summary": "Manchester City will make an official complaint about a number of key decisions in the loss to Arsenal. Were they right?"
    },
    {
     "ref": "bbc_football#11",
     "title": "Arsenal not at their best - but do they have realistic title rivals?",
     "published": "2026-11-29T20:30:23+00:00",
     "summary": "BBC Sport looks at if there is still a title race following Arsenal's draw with Manchester City."
    },
    {
     "ref": "bbc_football#12",
     "title": "Holders Celtic drawn with Motherwell in Scottish Cup",
     "published": "2026-11-29T20:20:27+00:00",
     "summary": "Holders Celtic are drawn away to Motherwell in one of two all-Premiership ties in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#13",
     "title": "Holders Celtic drawn with Motherwell in Scottish Cup",
     "published": "2026-11-29T20:20:27+00:00",
     "summary": "Holders Celtic are drawn away to Motherwell in one of two all-Premiership ties in the fourth round of the Scottish Cup."
    },
    {
     "ref": "bbc_football#14",
     "title": "Raphinha scores hat-trick in five-star Barcelona win",
     "published": "2026-11-29T20:12:13+00:00",
     "summary": "Raphinha stars for Barcelona as they thrash Deportivo in their La Liga clash, leaving Hansi Flick's side five points clear at the top of the table following Real Madrid's loss to Alaves."
    },
    {
     "ref": "bbc_football#15",
     "title": "Impressive Bournemouth emerging as Champions League contenders",
     "published": "2026-11-29T20:00:30+00:00",
     "summary": "After beating Fulham to earn a sixth straight win in the Premier League, will Bournemouth disrupt the established order and qualify for the Champions League this season?"
    },
    {
     "ref": "bbc_football#16",
     "title": "Everton hold Liverpool in entertaining Merseyside derby",
     "published": "2026-11-29T20:00:29+00:00",
     "summary": "Everton fight back after Dominik Szoboszlai gives Liverpool an early lead, putting on an impressive display at the Hill Dickinson Stadium to claim a well-earned point in another Merseyside derby spectacle."
    },
    {
     "ref": "bbc_football#17",
     "title": "Arsenal and Man City play out controversy-filled draw",
     "published": "2026-11-29T20:00:10+00:00",
     "summary": "Jurrien Timber grabs a late equaliser for Arsenal as they share the spoils with Man City in match featuring VAR involvement in several key decisions."
    },
    {
     "ref": "bbc_football#18",
     "title": "Maddison stars in Spurs victory over 10-man Sunderland",
     "published": "2026-11-29T20:00:07+00:00",
     "summary": "James Maddison scores twice, including a goal directly from a corner, as Spurs defeat a struggling Sunderland were down to10 men for much of the game following Thomas Meunier's straight red card."
    },
    {
     "ref": "bbc_football#19",
     "title": "Bournemouth continue incredible run with win at Fulham",
     "published": "2026-11-29T20:00:05+00:00",
     "summary": "Bournemouth extend their Premier League win streak to six games following tight affair against Fulham, with substitute Justin Kluivert scoring the winner before seeing red."
    },
    {
     "ref": "bbc_football#20",
     "title": "Hull hold off late Palace push for back-to-back wins",
     "published": "2026-11-29T20:00:02+00:00",
     "summary": "Hull City survive a late scare from Crystal Palace to earn back-to-back league wins and spoil Thomas Frank's first home league game in charge."
    },
    {
     "ref": "bbc_football#21",
     "title": "Newcastle earn needed win against high-flying Brighton",
     "published": "2026-11-29T19:59:57+00:00",
     "summary": "Newcastle earn their first victory in four games in a resolute performance against Brighton, inflicting the Seagulls' first home defeat of the season and their second league loss in a row."
    },
    {
     "ref": "bbc_football#22",
     "title": "'We made life very difficult for ourselves' - Arteta",
     "published": "2026-11-29T19:46:05+00:00",
     "summary": "Arsenal manager Mikel Arteta is left to rue mistakes his side made in their draw with Man City, both on the ball and in front of goal, saying he doesn't know why they occured."
    },
    {
     "ref": "bbc_football#23",
     "title": "Police charge Hearts fan over alleged hate crime at Celtic match",
     "published": "2026-11-29T19:02:26+00:00",
     "summary": "Police Scotland said a 36-year-old man has been arrested and charged with a hate crime."
    },
    {
     "ref": "bbc_football#24",
     "title": "Police charge Hearts fan over alleged hate crime at Celtic match",
     "published": "2026-11-29T19:02:26+00:00",
     "summary": "Police Scotland said a 36-year-old man has been arrested and charged with a hate crime."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "MLS Playoffs Eastern Conference: Inter Miami and Nashville ousted - Soccer America",
     "published": "2026-11-30T02:48:20+00:00",
     "summary": "MLS Playoffs Eastern Conference: Inter Miami and Nashville ousted Soccer America"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi facing lengthy layoff after Argentina retirement and MLS exit - AOL.com",
     "published": "2026-11-29T23:57:02+00:00",
     "summary": "Lionel Messi facing lengthy layoff after Argentina retirement and MLS exit AOL.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Columbus oust Miami, Cincinnati eliminate Nashville & Son keeps LAFC alive - MLSsoccer.com",
     "published": "2026-11-29T23:19:28+00:00",
     "summary": "Columbus oust Miami, Cincinnati eliminate Nashville & Son keeps LAFC alive MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "MLS Winners and Losers: Lionel Messi's Inter Miami crash out, Son Heung-Min rescues LAFC and Nashville's record-breaking season ends in heartbreak - Goal.com",
     "published": "2026-11-29T22:32:07+00:00",
     "summary": "MLS Winners and Losers: Lionel Messi's Inter Miami crash out, Son Heung-Min rescues LAFC and Nashville's record-breaking season ends in heartbreak Goal.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Nashville SC and Inter Miami Swept Out of MLS Cup Playoffs in First Round - 懂球帝",
     "published": "2026-11-29T21:33:00+00:00",
     "summary": "Nashville SC and Inter Miami Swept Out of MLS Cup Playoffs in First Round 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi’s 2026 finishes but Cristiano Ronaldo can still reach 1,000 career goals this year - Bolavip US",
     "published": "2026-11-29T20:41:41+00:00",
     "summary": "Lionel Messi’s 2026 finishes but Cristiano Ronaldo can still reach 1,000 career goals this year Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "MLS Playoff Format Means Risk for Superteams and Megastars - Front Office Sports",
     "published": "2026-11-29T20:24:15+00:00",
     "summary": "MLS Playoff Format Means Risk for Superteams and Megastars Front Office Sports"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "USMNT MLS Recap (November 27-28): Columbus Crew sweep Inter Miami, three clubs force Game 3 - LiveScore",
     "published": "2026-11-29T19:45:42+00:00",
     "summary": "USMNT MLS Recap (November 27-28): Columbus Crew sweep Inter Miami, three clubs force Game 3 LiveScore"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF - JournalArta",
     "published": "2026-11-29T18:36:11+00:00",
     "summary": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF JournalArta"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi’s next chapter after the playoff exit: Carlos Tevez testimonial and an Inter Miami deal through 2028 - Livemint",
     "published": "2026-11-29T17:50:25+00:00",
     "summary": "Lionel Messi’s next chapter after the playoff exit: Carlos Tevez testimonial and an Inter Miami deal through 2028 Livemint"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Columbus Crew Eliminate Inter Miami With Late Rodríguez Goal - JournalArta",
     "published": "2026-11-29T17:36:31+00:00",
     "summary": "Columbus Crew Eliminate Inter Miami With Late Rodríguez Goal JournalArta"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Can Lionel Messi win the 2026 MLS MVP award after Inter Miami’s elimination? Who are the finalists? - Diario AS",
     "published": "2026-11-29T16:51:41+00:00",
     "summary": "Can Lionel Messi win the 2026 MLS MVP award after Inter Miami’s elimination? Who are the finalists? Diario AS"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "MLS Cup Playoffs: Nashville SC, Inter Miami among latest clubs eliminated - x - SBI Soccer",
     "published": "2026-11-29T16:28:31+00:00",
     "summary": "MLS Cup Playoffs: Nashville SC, Inter Miami among latest clubs eliminated - x SBI Soccer"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Why Lionel Messi, Inter Miami’s Title Defense Fell Apart and What Must Change in 2027 - Sports Illustrated",
     "published": "2026-11-29T16:00:01+00:00",
     "summary": "Why Lionel Messi, Inter Miami’s Title Defense Fell Apart and What Must Change in 2027 Sports Illustrated"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi and Inter Miami Fall Short: Columbus Crew Advances in Dramatic Fashion - Yahoo Sports",
     "published": "2026-11-29T12:48:42+00:00",
     "summary": "Messi and Inter Miami Fall Short: Columbus Crew Advances in Dramatic Fashion Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Columbus knock Messi's Inter Miami out of MLS playoffs · SNA - Sport News Africa",
     "published": "2026-11-29T09:15:33+00:00",
     "summary": "Columbus knock Messi's Inter Miami out of MLS playoffs · SNA Sport News Africa"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Defying Father Time: Inside Lionel Messi’s Extraordinary 2026 Campaign - 365Scores",
     "published": "2026-11-29T08:17:38+00:00",
     "summary": "Defying Father Time: Inside Lionel Messi’s Extraordinary 2026 Campaign 365Scores"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami Give Lionel Messi Time After His Return - Football.com",
     "published": "2026-11-29T04:05:33+00:00",
     "summary": "Inter Miami Give Lionel Messi Time After His Return Football.com"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-11-29T04:00:10+00:00",
     "summary": "Inter Miami CF 0 - 3 Columbus Crew: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF - Forbes",
     "published": "2026-11-29T01:39:32+00:00",
     "summary": "2026 MLS Season Was One Of Failure For Lionel Messi, Inter Miami CF Forbes"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats - Yahoo Sports",
     "published": "2026-11-29T01:07:34+00:00",
     "summary": "Columbus Crew 1 - 0 Inter Miami CF: Final score, results, recap, box score, stats Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi’s defending champion Inter Miami knocked out of MLS Cup playoffs - Soccer America",
     "published": "2026-11-28T22:52:21+00:00",
     "summary": "Messi’s defending champion Inter Miami knocked out of MLS Cup playoffs Soccer America"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Crew Coverage pres. by Medical Mutual | Courtois: ‘Unbelievable’ win over Messi, Inter Miami - Columbus Crew",
     "published": "2026-11-28T22:41:31+00:00",
     "summary": "Crew Coverage pres. by Medical Mutual | Courtois: ‘Unbelievable’ win over Messi, Inter Miami Columbus Crew"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi and Inter Miami dumped out of MLS Playoffs in the first round - Daily Mail",
     "published": "2026-11-28T20:11:13+00:00",
     "summary": "Messi and Inter Miami dumped out of MLS Playoffs in the first round Daily Mail"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Photos: Crew Washes Out Inter Miami 1-0 - Columbus Underground",
     "published": "2026-11-28T19:55:20+00:00",
     "summary": "Photos: Crew Washes Out Inter Miami 1-0 Columbus Underground"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Is Deni Avdija Hurt? Blazers Star Exits Game With Quad Contusion - Around Prague",
     "published": "2026-11-30T03:11:28+00:00",
     "summary": "Is Deni Avdija Hurt? Blazers Star Exits Game With Quad Contusion Around Prague"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Nori: Deni Avdija (thigh) to be re-evaluated - NBC Sports",
     "published": "2026-11-30T02:48:45+00:00",
     "summary": "Nori: Deni Avdija (thigh) to be re-evaluated NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "BLAZERS POSTCAST | Blazers SURVIVE Without Deni Avdija! Portland Beats Pelicans in a THRILLER - WCNC",
     "published": "2026-11-30T02:32:00+00:00",
     "summary": "BLAZERS POSTCAST | Blazers SURVIVE Without Deni Avdija! Portland Beats Pelicans in a THRILLER WCNC"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Blazers coach gives important Deni Avdija injury update after Pelicans game exit - BasketNews.com",
     "published": "2026-11-30T02:25:00+00:00",
     "summary": "Blazers coach gives important Deni Avdija injury update after Pelicans game exit BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija with the first basket of the game, 11/29/2026 - Yahoo Sports",
     "published": "2026-11-30T02:01:47+00:00",
     "summary": "Deni Avdija with the first basket of the game, 11/29/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Ja Morant returns to Trail Blazers' lineup; Deni Avdija leaves comeback win over Pelicans with quad injury - Yahoo",
     "published": "2026-11-30T01:58:00+00:00",
     "summary": "Ja Morant returns to Trail Blazers' lineup; Deni Avdija leaves comeback win over Pelicans with quad injury Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija (R Quad Contusion) will not return to … - Yahoo",
     "published": "2026-11-30T01:37:56+00:00",
     "summary": "Deni Avdija (R Quad Contusion) will not return to … Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Ja Morant returns to Trail Blazers' lineup, but Deni Avdija leaves matchup with Pelicans with quad injury - AOL.co.uk",
     "published": "2026-11-30T01:22:00+00:00",
     "summary": "Ja Morant returns to Trail Blazers' lineup, but Deni Avdija leaves matchup with Pelicans with quad injury AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija (leg) leaves game vs. Pelicans - NBA.com",
     "published": "2026-11-30T01:18:29+00:00",
     "summary": "Deni Avdija (leg) leaves game vs. Pelicans NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija departs Portland Trail Blazers' game against New Orleans Pelicans with injury - TSN",
     "published": "2026-11-30T01:09:00+00:00",
     "summary": "Deni Avdija departs Portland Trail Blazers' game against New Orleans Pelicans with injury TSN"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija Exits Blazers Game With Right Quad Injury - Limapagi",
     "published": "2026-11-30T01:07:25+00:00",
     "summary": "Deni Avdija Exits Blazers Game With Right Quad Injury Limapagi"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija Exits Blazers Game With Right Quad Contusion - cwibc.co.id",
     "published": "2026-11-30T01:06:12+00:00",
     "summary": "Deni Avdija Exits Blazers Game With Right Quad Contusion cwibc.co.id"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija Injury Update: Trail Blazers Star Exits Pelicans Game - Heavy.com",
     "published": "2026-11-30T01:00:00+00:00",
     "summary": "Deni Avdija Injury Update: Trail Blazers Star Exits Pelicans Game Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Leaves Blazers Game With Thigh Injury - Demokratis.co.id",
     "published": "2026-11-30T00:59:50+00:00",
     "summary": "Deni Avdija Leaves Blazers Game With Thigh Injury Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija Leaves Blazers Game With Thigh Injury - SuaraGarut.ID",
     "published": "2026-11-30T00:59:20+00:00",
     "summary": "Deni Avdija Leaves Blazers Game With Thigh Injury SuaraGarut.ID"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Injury: Won't return Sunday - RotoWire",
     "published": "2026-11-30T00:56:58+00:00",
     "summary": "Deni Avdija Injury: Won't return Sunday RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Trail Blazers' Deni Avdija: Won't return Sunday - CBS Sports",
     "published": "2026-11-30T00:56:58+00:00",
     "summary": "Trail Blazers' Deni Avdija: Won't return Sunday CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Injury: Exits Before Halftime With Right Leg Issue - شبكة تواصل الإخبارية",
     "published": "2026-11-30T00:55:53+00:00",
     "summary": "Deni Avdija Injury: Exits Before Halftime With Right Leg Issue شبكة تواصل الإخبارية"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Leaves Blazers-Pelicans Game with Quad Contusion - Blazer's Edge",
     "published": "2026-11-30T00:55:00+00:00",
     "summary": "Deni Avdija Leaves Blazers-Pelicans Game with Quad Contusion Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "What happened to Deni Avdija? Live injury updates for Trail Blazers vs. Pelicans on Sunday 11/29/26 - DraftKings Network",
     "published": "2026-11-30T00:54:36+00:00",
     "summary": "What happened to Deni Avdija? Live injury updates for Trail Blazers vs. Pelicans on Sunday 11/29/26 DraftKings Network"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija just came out for second-half warmups and … - HoopsHype",
     "published": "2026-11-30T00:49:00+00:00",
     "summary": "Deni Avdija just came out for second-half warmups and … HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers' Deni Avdija: Exits early Sunday - CBS Sports",
     "published": "2026-11-30T00:44:36+00:00",
     "summary": "Trail Blazers' Deni Avdija: Exits early Sunday CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "What happened to Deni Avdija? Blazers star suffers alarming injury vs Pelicans - BasketNews.com",
     "published": "2026-11-30T00:29:00+00:00",
     "summary": "What happened to Deni Avdija? Blazers star suffers alarming injury vs Pelicans BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija Has Ascended and Is Taking the Blazers With Him - Sports Illustrated",
     "published": "2026-11-29T20:00:00+00:00",
     "summary": "Deni Avdija Has Ascended and Is Taking the Blazers With Him Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-11-29T14:58:38+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    }
   ]
  }
 ]
}
</input>