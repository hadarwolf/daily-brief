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
  "away": "Ipswich Town",
  "kickoff_utc": "2027-01-02T15:00:00Z"
 },
 {
  "sport": "soccer",
  "competition": "Primera Division",
  "home": "Espanyol",
  "away": "Barça",
  "kickoff_utc": "2027-01-02T20:00:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Golden State Warriors",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2027-01-03T01:30:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Portland Trail Blazers",
  "away": "Boston Celtics",
  "kickoff_utc": "2027-01-03T03:00:00.000Z"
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
     "kickoff_utc": "2027-01-01T12:30:00Z",
     "home": "Millwall",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Middlesbrough",
     "away": "Preston NE",
     "status": "FINISHED",
     "score": "7-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "West Brom",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Watford",
     "away": "QPR",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Swansea",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Derby County",
     "away": "Blackburn",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Birmingham",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Southampton",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Bristol City",
     "away": "West Ham",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Norwich",
     "away": "Lincoln City",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Wrexham",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T17:30:00Z",
     "home": "Burnley",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-01T20:00:00Z",
     "home": "Leeds United",
     "away": "Everton",
     "status": "FINISHED",
     "score": "3-1"
    }
   ],
   "today": [
    {
     "competition": "Serie A",
     "kickoff_utc": "2027-01-02T11:30:00Z",
     "home": "Cagliari",
     "away": "Genoa",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T12:30:00Z",
     "home": "Brighton Hove",
     "away": "Man United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2027-01-02T13:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Atleti",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2027-01-02T14:00:00Z",
     "home": "Torino",
     "away": "Venezia FC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2027-01-02T14:00:00Z",
     "home": "Fiorentina",
     "away": "Lazio",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T15:00:00Z",
     "home": "Nottingham",
     "away": "Fulham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T15:00:00Z",
     "home": "Sunderland",
     "away": "Hull City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T15:00:00Z",
     "home": "Arsenal",
     "away": "Ipswich Town",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T15:00:00Z",
     "home": "Liverpool",
     "away": "Coventry City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T15:00:00Z",
     "home": "Brentford",
     "away": "Crystal Palace",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2027-01-02T15:15:00Z",
     "home": "Levante",
     "away": "Valencia",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2027-01-02T16:00:00Z",
     "home": "Brest",
     "away": "Marseille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2027-01-02T17:00:00Z",
     "home": "Roma",
     "away": "Frosinone",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-02T17:30:00Z",
     "home": "Bournemouth",
     "away": "Aston Villa",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2027-01-02T17:30:00Z",
     "home": "Real Sociedad",
     "away": "Osasuna",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2027-01-02T19:45:00Z",
     "home": "Monza",
     "away": "Milan",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2027-01-02T20:00:00Z",
     "home": "Troyes",
     "away": "Stade Rennais",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2027-01-02T20:00:00Z",
     "home": "Monaco",
     "away": "Nice",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2027-01-02T20:00:00Z",
     "home": "Toulouse",
     "away": "Angers SCO",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2027-01-02T20:00:00Z",
     "home": "Espanyol",
     "away": "Barça",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2027-01-02T20:00:00Z",
     "home": "Lorient",
     "away": "Auxerre",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2027-01-02T20:30:00Z",
     "home": "Sporting CP",
     "away": "Santa Clara",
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
     "played": 18,
     "pts": 41,
     "gd": 15
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 18,
     "pts": 35,
     "gd": 12
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 18,
     "pts": 34,
     "gd": 25
    },
    {
     "pos": 4,
     "team": "Leeds United",
     "played": 19,
     "pts": 33,
     "gd": 15
    },
    {
     "pos": 5,
     "team": "Liverpool",
     "played": 18,
     "pts": 33,
     "gd": 10
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 18,
     "pts": 29,
     "gd": 14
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
     "played": 18,
     "pts": 43,
     "gd": 33
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 18,
     "pts": 38,
     "gd": 17
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 17,
     "pts": 31,
     "gd": 4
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
     "team": "Athletic",
     "played": 17,
     "pts": 27,
     "gd": 10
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
     "team": "Freiburg",
     "played": 14,
     "pts": 30,
     "gd": 15
    },
    {
     "pos": 3,
     "team": "Dortmund",
     "played": 14,
     "pts": 30,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Bayern",
     "played": 14,
     "pts": 29,
     "gd": 21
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
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
      "status": "FINISHED",
      "score": "3-2"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-27T19:00:00Z",
      "home": "Crystal Palace",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-30T19:30:00Z",
      "home": "Fulham",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-2"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2027-01-02T15:00:00Z",
      "home": "Arsenal",
      "away": "Ipswich Town",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2027-01-05T19:30:00Z",
      "home": "Arsenal",
      "away": "Brentford",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2027-01-10T20:00:00Z",
      "home": "Osasuna",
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
    "home": "Washington Wizards",
    "away": "San Antonio Spurs",
    "score": "101-120",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Orlando Magic",
    "score": "119-104",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "LA Clippers",
    "score": "130-95",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Philadelphia 76ers",
    "score": "101-113",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "Dallas Mavericks",
    "score": "104-114",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Boston Celtics",
    "score": "107-121",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2027-01-02T18:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "New York Knicks",
    "score": null,
    "status": "2027-01-02T22:00:00Z"
   },
   {
    "home": "Indiana Pacers",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2027-01-03T00:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Miami Heat",
    "score": null,
    "status": "2027-01-03T00:00:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2027-01-03T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2027-01-03T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Utah Jazz",
    "score": null,
    "status": "2027-01-03T01:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2027-01-03T01:30:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2027-01-03T02:00:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Boston Celtics",
    "score": null,
    "status": "2027-01-03T03:00:00Z"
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
     "title": "'He is encouraged to ask to leave' - the disruption when clubs target your star player",
     "published": "2027-01-02T09:26:07+00:00",
     "summary": "Tony Pulis explains how everyone is unsettled at your club when other teams target your key players in January, even if you don't want to sell."
    },
    {
     "ref": "bbc_football#1",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2027-01-02T06:37:08+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#2",
     "title": "'I'm a dreamer' - Fabregas' rise from Arsenal teenager to exciting coach",
     "published": "2027-01-02T06:33:31+00:00",
     "summary": "Cesc Fabregas was 16 when he joined Arsenal at the start of a glittering playing career. Now he is one of Europe's best young coaches."
    },
    {
     "ref": "bbc_football#3",
     "title": "Moyes 'knows Everton DNA' - but can he stop their slump?",
     "published": "2027-01-01T23:51:39+00:00",
     "summary": "Defeat by Leeds United on Friday leaves Everton winless in nine games and fans venting their fury - can manager David Moyes turn things around?"
    },
    {
     "ref": "bbc_football#4",
     "title": "Moyes 'knows Everton DNA' - but can he stop their slump?",
     "published": "2027-01-01T23:51:39+00:00",
     "summary": "Defeat by Leeds United on Friday leaves Everton winless in nine games and fans venting their fury - can manager David Moyes turn things around?"
    },
    {
     "ref": "bbc_football#5",
     "title": "Key man Rice is Arsenal's 'thermostat', says Arteta",
     "published": "2027-01-01T23:17:56+00:00",
     "summary": "Arsenal manager Mikel Arteta says midfielder Declan Rice is the \"thermostat\" of the team."
    },
    {
     "ref": "bbc_football#6",
     "title": "My family received death threats - Calvert-Lewin",
     "published": "2027-01-01T23:00:55+00:00",
     "summary": "Leeds United striker Dominic Calvert-Lewin says that his family received death threats when he left Everton in 2025."
    },
    {
     "ref": "bbc_football#7",
     "title": "Everton have been in more difficult positions before - Moyes",
     "published": "2027-01-01T22:55:23+00:00",
     "summary": "Everton manager David Moyes maintains his club have a fighting chance of staying in the Premier League, believing both himself and Everton have overcome tougher positions in the past."
    },
    {
     "ref": "bbc_football#8",
     "title": "I'm happy to have Calvert-Lewin - Farke",
     "published": "2027-01-01T22:46:49+00:00",
     "summary": "Leeds United manager Daniel Farke praises the performance of Dominic Calvert-Lewin, who scored and assisted in a win against the striker's former club Everton."
    },
    {
     "ref": "bbc_football#9",
     "title": "Leeds beat struggling Everton to jump into top four",
     "published": "2027-01-01T22:39:12+00:00",
     "summary": "Dominic Calvert-Lewin scores against his former side as Leeds United cruise past struggling Everton to go fourth in the Premier League and pile more pressure on David Moyes."
    },
    {
     "ref": "bbc_football#10",
     "title": "Man Utd's Quansah interest dismissed - Saturday's gossip",
     "published": "2027-01-01T20:17:58+00:00",
     "summary": "England defender Jarell Quansah is on Manchester United's radar, Rayan Ait-Nouri is set to leave Manchester City and Harvey Elliott could move to Hull."
    },
    {
     "ref": "bbc_football#11",
     "title": "Brazilian striker Sales, 24, dies after suffering head injury in training",
     "published": "2027-01-01T19:08:26+00:00",
     "summary": "Brazilian striker Arthur Sales dies at the age of 24 after suffering a serious head injury during a training session last month."
    },
    {
     "ref": "bbc_football#12",
     "title": "Eyeing top six & facing relegation at same time - the Premiership paradox",
     "published": "2027-01-01T16:52:59+00:00",
     "summary": "New year, new hope and dreams, but the same enjoyably chaotic Scottish Premiership."
    },
    {
     "ref": "bbc_football#13",
     "title": "Eyeing top six & facing relegation at same time - the Premiership paradox",
     "published": "2027-01-01T16:52:59+00:00",
     "summary": "New year, new hope and dreams, but the same enjoyably chaotic Scottish Premiership."
    },
    {
     "ref": "bbc_football#14",
     "title": "Now not the time for Shaw and Maguire contract talks - Pochettino",
     "published": "2027-01-01T15:44:39+00:00",
     "summary": "Manchester United boss Mauricio Pochettino praises Harry Maguire and Luke Shaw, but says contract talks are not a priority at the moment."
    },
    {
     "ref": "bbc_football#15",
     "title": "Charlton sign former Brighton winger March",
     "published": "2027-01-01T13:16:30+00:00",
     "summary": "Charlton Athletic sign former Brighton winger Solly March on a short-term deal."
    },
    {
     "ref": "bbc_football#16",
     "title": "We discussed following legends - Maresca on Moyes chat",
     "published": "2027-01-01T12:50:54+00:00",
     "summary": "Manchester City manager Enzo Maresca says he spoke to Everton counterpart David Moyes about the challenge of succeeding a club legend , admitting it is \"very difficult to do better\" than predecessor Pep Guardiola."
    },
    {
     "ref": "bbc_football#17",
     "title": "All done deals from January 2027",
     "published": "2027-01-01T11:35:03+00:00",
     "summary": "Check out the significant signings and departures in the Premier League, Scottish Premiership, EFL and Women's Super League."
    },
    {
     "ref": "bbc_football#18",
     "title": "The surprise contenders in Europe's top leagues",
     "published": "2027-01-01T09:50:10+00:00",
     "summary": "Lazio, Paris FC, Bayer Leverkusen and Sevilla are hunting titles or Champions League places, but some would say they are overperformers. Will they keep it going into 2027?"
    },
    {
     "ref": "bbc_football#19",
     "title": "Everton to open talks with Espanyol striker Fernandez",
     "published": "2026-12-31T20:03:49+00:00",
     "summary": "Espanyol have granted Everton permission to speak with striker Roberto Fernandez about a transfer in January."
    },
    {
     "ref": "bbc_football#20",
     "title": "The men's footballers who could be on the move in January",
     "published": "2026-12-31T19:07:30+00:00",
     "summary": "BBC Sport looks at some of the star men's footballers who could be on the move in the winter transfer window."
    },
    {
     "ref": "bbc_football#21",
     "title": "When Scotland Met Boston",
     "published": "2026-12-31T19:00:00+00:00",
     "summary": "Tartan Army tales from the World Cup. Cheers, beers and a match made in Massachusetts"
    },
    {
     "ref": "bbc_football#22",
     "title": "Real Madrid agree to sign Gabriel, 16, on three-year deal",
     "published": "2026-12-31T16:28:02+00:00",
     "summary": "Real Madrid agree to sign Manchester United's highly rated forward JJ Gabriel on a three-year contract."
    },
    {
     "ref": "bbc_football#23",
     "title": "Sutton's predictions v singer-songwriter & Spurs fan Nippa",
     "published": "2026-12-31T15:32:45+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on singer-songwriter and Spurs fan Nippa, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures."
    },
    {
     "ref": "bbc_football#24",
     "title": "'Make or break' - Championship transfer window preview",
     "published": "2026-12-31T12:49:00+00:00",
     "summary": "BBC Sport correspondents covering all 24 clubs in the Championships discuss their hopes and fears leading into the January transfer window."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Team comparison Inter Miami CF vs Chicago Fire: which team is stronger? Trophies, squad value and form - 懂球帝",
     "published": "2027-01-02T06:30:56+00:00",
     "summary": "Team comparison Inter Miami CF vs Chicago Fire: which team is stronger? Trophies, squad value and form 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "CONFIRMED: Rodrigo De Paul signs for Inter Miami CF - www.footballtransfers.com",
     "published": "2027-01-02T06:19:48+00:00",
     "summary": "CONFIRMED: Rodrigo De Paul signs for Inter Miami CF www.footballtransfers.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (STORM) v Whitecaps FC (ASHE) Odds - FanDuel Sportsbook",
     "published": "2027-01-02T02:58:31+00:00",
     "summary": "Inter Miami CF (STORM) v Whitecaps FC (ASHE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (STORM) v LA Galaxy (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2027-01-02T02:58:28+00:00",
     "summary": "Inter Miami CF (STORM) v LA Galaxy (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Columbus Crew fans march toward Inter Miami playoff showdown - USA Today",
     "published": "2027-01-02T01:16:23+00:00",
     "summary": "Columbus Crew fans march toward Inter Miami playoff showdown USA Today"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Whitecaps FC (ASHE) v Inter Miami CF (STORM) Odds - FanDuel Sportsbook",
     "published": "2027-01-02T00:48:06+00:00",
     "summary": "Whitecaps FC (ASHE) v Inter Miami CF (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "MLS Imposes Fine on Messi Following Head Contact With Philadelphia Midfielder During Contentious Draw - Industry Odisha",
     "published": "2027-01-02T00:00:05+00:00",
     "summary": "MLS Imposes Fine on Messi Following Head Contact With Philadelphia Midfielder During Contentious Draw Industry Odisha"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T23:05:48+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (EDEN) v LA Galaxy (MARS) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T23:05:46+00:00",
     "summary": "Inter Miami CF (EDEN) v LA Galaxy (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "What titles can Cristiano Ronaldo and Lionel Messi win for the first time in 2027? - Bolavip US",
     "published": "2027-01-01T22:00:00+00:00",
     "summary": "What titles can Cristiano Ronaldo and Lionel Messi win for the first time in 2027? Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "LA Galaxy (MARS) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T21:33:25+00:00",
     "summary": "LA Galaxy (MARS) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami Signs Elias Baez From Atlanta For $1.5M - Yahoo Sports",
     "published": "2027-01-01T20:02:20+00:00",
     "summary": "Inter Miami Signs Elias Baez From Atlanta For $1.5M Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Is Lionel Messi Leaving Inter Miami? New Photo Explained - Heavy.com",
     "published": "2027-01-01T19:55:18+00:00",
     "summary": "Is Lionel Messi Leaving Inter Miami? New Photo Explained Heavy.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Kily González Closes His First Inter Miami Season With a 41.7% Win Rate as 2027 Challenges Await - Pasión Fútbol",
     "published": "2027-01-01T19:25:56+00:00",
     "summary": "Kily González Closes His First Inter Miami Season With a 41.7% Win Rate as 2027 Challenges Await Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Cristiano Ronaldo begins 2027 scoreless, but 1,000-goal chase remains far ahead of Lionel Messi’s - World Soccer Talk",
     "published": "2027-01-01T18:47:30+00:00",
     "summary": "Cristiano Ronaldo begins 2027 scoreless, but 1,000-goal chase remains far ahead of Lionel Messi’s World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Casemiro's Inter Miami deal expires in spring as Messi's teammate faces 2029 option decision - 懂球帝",
     "published": "2027-01-01T18:47:00+00:00",
     "summary": "Casemiro's Inter Miami deal expires in spring as Messi's teammate faces 2029 option decision 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi and Inter Miami Face Four Competitions in Historic 2027 Calendar - Soy Futbol",
     "published": "2027-01-01T18:45:30+00:00",
     "summary": "Lionel Messi and Inter Miami Face Four Competitions in Historic 2027 Calendar Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami Evaluates Casemiro's Future Ahead of Contract Expiration in 2027 - Soy Futbol",
     "published": "2027-01-01T18:42:20+00:00",
     "summary": "Inter Miami Evaluates Casemiro's Future Ahead of Contract Expiration in 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi Trains with Family Club Leones de Rosario Ahead of MLS Return - Soy Futbol",
     "published": "2027-01-01T18:35:17+00:00",
     "summary": "Lionel Messi Trains with Family Club Leones de Rosario Ahead of MLS Return Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi could lose star teammate in June as Casemiro starts 2027 with expiring Inter Miami contract - World Soccer Talk",
     "published": "2027-01-01T18:30:00+00:00",
     "summary": "Lionel Messi could lose star teammate in June as Casemiro starts 2027 with expiring Inter Miami contract World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lionel Messi makes history with third straight MLS MVP award and Golden Boot - 懂球帝",
     "published": "2027-01-01T18:18:00+00:00",
     "summary": "Lionel Messi makes history with third straight MLS MVP award and Golden Boot 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi trains at Leones FC, his family’s fourth-tier club near Rosario, before Inter Miami return on January 5 - Sports Tiger",
     "published": "2027-01-01T17:46:16+00:00",
     "summary": "Lionel Messi trains at Leones FC, his family’s fourth-tier club near Rosario, before Inter Miami return on January 5 Sports Tiger"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups - Sofascore",
     "published": "2027-01-01T17:32:54+00:00",
     "summary": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Significant records Lionel Messi can break in 2027 - World Soccer Talk",
     "published": "2027-01-01T17:10:00+00:00",
     "summary": "Significant records Lionel Messi can break in 2027 World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "River Plate sells out Monumental for Messi and Inter Miami - jadwallive.com",
     "published": "2027-01-01T15:40:27+00:00",
     "summary": "River Plate sells out Monumental for Messi and Inter Miami jadwallive.com"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "January 2, 2027: Portland vs Boston: Total Rebounds Prediction Market - Robinhood",
     "published": "2027-01-02T08:09:45+00:00",
     "summary": "January 2, 2027: Portland vs Boston: Total Rebounds Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Boston Celtics @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2027-01-02T07:30:29+00:00",
     "summary": "Boston Celtics @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Boston puts road win streak on the line against Portland - FOX Sports",
     "published": "2027-01-02T07:03:26+00:00",
     "summary": "Boston puts road win streak on the line against Portland FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Full Nets injury report for Saturday's game at Anthony Davis, Warriors - Yahoo Sports",
     "published": "2027-01-02T02:01:00+00:00",
     "summary": "Full Nets injury report for Saturday's game at Anthony Davis, Warriors Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Have an Interesting Problem With Ja Morant and Deni Avdija - Yahoo Sports",
     "published": "2027-01-01T20:21:05+00:00",
     "summary": "Trail Blazers Have an Interesting Problem With Ja Morant and Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Jewish Group Demands NBA Condemn ‘Blood Libel’ Against Israeli Star Deni Avdija - 5 Towns Central",
     "published": "2027-01-01T14:48:50+00:00",
     "summary": "Jewish Group Demands NBA Condemn ‘Blood Libel’ Against Israeli Star Deni Avdija 5 Towns Central"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem - Rip City Project",
     "published": "2027-01-01T07:30:48+00:00",
     "summary": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "The week Deni Avdija discovered the ugly side of NBA stardom - Ynetnews",
     "published": "2027-01-01T05:49:07+00:00",
     "summary": "The week Deni Avdija discovered the ugly side of NBA stardom Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "The Blazers’ Potential $49 Million Anthony Davis Fallback Could Be a Trap - roundtable.io",
     "published": "2027-01-01T03:04:12+00:00",
     "summary": "The Blazers’ Potential $49 Million Anthony Davis Fallback Could Be a Trap roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija - VINnews",
     "published": "2027-01-01T01:49:37+00:00",
     "summary": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija VINnews"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "HR on X: Our Top X Posts for December 2026 - Honest Reporting",
     "published": "2026-12-31T19:08:58+00:00",
     "summary": "HR on X: Our Top X Posts for December 2026 Honest Reporting"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' - Haaretz",
     "published": "2026-12-31T17:05:00+00:00",
     "summary": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Jewish advocacy group urges NBA, Golden State Warriors to condemn ‘blood libel’ against Israeli star Avdija - Christian Post",
     "published": "2026-12-31T15:17:37+00:00",
     "summary": "Jewish advocacy group urges NBA, Golden State Warriors to condemn ‘blood libel’ against Israeli star Avdija Christian Post"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Morant & Avdija’s Dynamic Is Not The Blazers’ Problem - Yahoo Sports",
     "published": "2026-12-31T13:11:35+00:00",
     "summary": "Morant & Avdija’s Dynamic Is Not The Blazers’ Problem Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "The complete guide to 2027: Trump 'hits the wall,' darkness at noon, and the fate of AI - Israel Hayom",
     "published": "2026-12-31T12:33:18+00:00",
     "summary": "The complete guide to 2027: Trump 'hits the wall,' darkness at noon, and the fate of AI Israel Hayom"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija - Ynetnews",
     "published": "2026-12-31T11:28:30+00:00",
     "summary": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-31T07:44:08+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Full Nets injury report for Thursday's game at Darius Acuff Jr., Kings - Yahoo Sports",
     "published": "2026-12-31T04:44:00+00:00",
     "summary": "Full Nets injury report for Thursday's game at Darius Acuff Jr., Kings Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets - fox61.com",
     "published": "2026-12-31T02:27:00+00:00",
     "summary": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets fox61.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Micah Nori Media Availability | Dec. 30, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-30T21:56:05+00:00",
     "summary": "Micah Nori Media Availability | Dec. 30, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "It sure looks like Deni Avdija is back to his All-Star form for Blazers - Rip City Project",
     "published": "2026-12-30T20:01:58+00:00",
     "summary": "It sure looks like Deni Avdija is back to his All-Star form for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Ben Saraf News: Records triple-double in G League - RotoWire",
     "published": "2026-12-30T18:55:11+00:00",
     "summary": "Ben Saraf News: Records triple-double in G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "3 Nets takeaways from 132-118 loss to Damian Lillard, Trail Blazers - Nets Wire",
     "published": "2026-12-30T17:55:00+00:00",
     "summary": "3 Nets takeaways from 132-118 loss to Damian Lillard, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Blazers defeat Nets as Deni Avdija makes 34-point outburst - The Jerusalem Post",
     "published": "2026-12-30T17:32:58+00:00",
     "summary": "Blazers defeat Nets as Deni Avdija makes 34-point outburst The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets - 懂球帝",
     "published": "2026-12-30T16:49:00+00:00",
     "summary": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets 懂球帝"
    }
   ]
  }
 ]
}
</input>