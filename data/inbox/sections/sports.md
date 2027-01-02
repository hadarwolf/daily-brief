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
     "title": "Who am I? Plus today's other quizzes",
     "published": "2027-01-02T06:37:08+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#1",
     "title": "'I'm a dreamer' - Fabregas' rise from Arsenal teenager to exciting coach",
     "published": "2027-01-02T06:33:31+00:00",
     "summary": "Cesc Fabregas was 16 when he joined Arsenal at the start of a glittering playing career. Now he is one of Europe's best young coaches."
    },
    {
     "ref": "bbc_football#2",
     "title": "Moyes 'knows Everton DNA' - but can he stop their slump?",
     "published": "2027-01-01T23:51:39+00:00",
     "summary": "Defeat by Leeds United on Friday leaves Everton winless in nine games and fans venting their fury - can manager David Moyes turn things around?"
    },
    {
     "ref": "bbc_football#3",
     "title": "Moyes 'knows Everton DNA' - but can he stop their slump?",
     "published": "2027-01-01T23:51:39+00:00",
     "summary": "Defeat by Leeds United on Friday leaves Everton winless in nine games and fans venting their fury - can manager David Moyes turn things around?"
    },
    {
     "ref": "bbc_football#4",
     "title": "Key man Rice is Arsenal's 'thermostat', says Arteta",
     "published": "2027-01-01T23:17:56+00:00",
     "summary": "Arsenal manager Mikel Arteta says midfielder Declan Rice is the \"thermostat\" of the team."
    },
    {
     "ref": "bbc_football#5",
     "title": "My family received death threats - Calvert-Lewin",
     "published": "2027-01-01T23:00:55+00:00",
     "summary": "Leeds United striker Dominic Calvert-Lewin says that his family received death threats when he left Everton in 2025."
    },
    {
     "ref": "bbc_football#6",
     "title": "Everton have been in more difficult positions before - Moyes",
     "published": "2027-01-01T22:55:23+00:00",
     "summary": "Everton manager David Moyes maintains his club have a fighting chance of staying in the Premier League, believing both himself and Everton have overcome tougher positions in the past."
    },
    {
     "ref": "bbc_football#7",
     "title": "I'm happy to have Calvert-Lewin - Farke",
     "published": "2027-01-01T22:46:49+00:00",
     "summary": "Leeds United manager Daniel Farke praises the performance of Dominic Calvert-Lewin, who scored and assisted in a win against the striker's former club Everton."
    },
    {
     "ref": "bbc_football#8",
     "title": "Leeds beat struggling Everton to jump into top four",
     "published": "2027-01-01T22:39:12+00:00",
     "summary": "Dominic Calvert-Lewin scores against his former side as Leeds United cruise past struggling Everton to go fourth in the Premier League and pile more pressure on David Moyes."
    },
    {
     "ref": "bbc_football#9",
     "title": "Man Utd's Quansah interest dismissed - Saturday's gossip",
     "published": "2027-01-01T20:17:58+00:00",
     "summary": "England defender Jarell Quansah is on Manchester United's radar, Rayan Ait-Nouri is set to leave Manchester City and Harvey Elliott could move to Hull."
    },
    {
     "ref": "bbc_football#10",
     "title": "Brazilian striker Sales, 24, dies after suffering head injury in training",
     "published": "2027-01-01T19:08:26+00:00",
     "summary": "Brazilian striker Arthur Sales dies at the age of 24 after suffering a serious head injury during a training session last month."
    },
    {
     "ref": "bbc_football#11",
     "title": "Eyeing top six & facing relegation at same time - the Premiership paradox",
     "published": "2027-01-01T16:52:59+00:00",
     "summary": "New year, new hope and dreams, but the same enjoyably chaotic Scottish Premiership."
    },
    {
     "ref": "bbc_football#12",
     "title": "Eyeing top six & facing relegation at same time - the Premiership paradox",
     "published": "2027-01-01T16:52:59+00:00",
     "summary": "New year, new hope and dreams, but the same enjoyably chaotic Scottish Premiership."
    },
    {
     "ref": "bbc_football#13",
     "title": "Now not the time for Shaw and Maguire contract talks - Pochettino",
     "published": "2027-01-01T15:44:39+00:00",
     "summary": "Manchester United boss Mauricio Pochettino praises Harry Maguire and Luke Shaw, but says contract talks are not a priority at the moment."
    },
    {
     "ref": "bbc_football#14",
     "title": "Charlton sign former Brighton winger March",
     "published": "2027-01-01T13:16:30+00:00",
     "summary": "Charlton Athletic sign former Brighton winger Solly March on a short-term deal."
    },
    {
     "ref": "bbc_football#15",
     "title": "We discussed following legends - Maresca on Moyes chat",
     "published": "2027-01-01T12:50:54+00:00",
     "summary": "Manchester City manager Enzo Maresca says he spoke to Everton counterpart David Moyes about the challenge of succeeding a club legend , admitting it is \"very difficult to do better\" than predecessor Pep Guardiola."
    },
    {
     "ref": "bbc_football#16",
     "title": "All done deals from January 2027",
     "published": "2027-01-01T11:35:03+00:00",
     "summary": "Check out the significant signings and departures in the Premier League, Scottish Premiership, EFL and Women's Super League."
    },
    {
     "ref": "bbc_football#17",
     "title": "The surprise contenders in Europe's top leagues",
     "published": "2027-01-01T09:50:10+00:00",
     "summary": "Lazio, Paris FC, Bayer Leverkusen and Sevilla are hunting titles or Champions League places, but some would say they are overperformers. Will they keep it going into 2027?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Everton to open talks with Espanyol striker Fernandez",
     "published": "2026-12-31T20:03:49+00:00",
     "summary": "Espanyol have granted Everton permission to speak with striker Roberto Fernandez about a transfer in January."
    },
    {
     "ref": "bbc_football#19",
     "title": "Black football pioneer Stacey dies aged 82",
     "published": "2026-12-31T19:48:17+00:00",
     "summary": "Steve Stacey, became the first footballer of African-American heritage to play in the English football league, when he appeared for Wrexham in 1966."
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
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Dunleavy: Porzingis' no-show was 'lowbrow move,' put Warriors in tough spot",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "Warriors GM Mike Dunleavy said center Kristaps Porzingis' preseason disappearance was a \"lowbrow move\" that put the Warriors in a difficult spot."
    },
    {
     "ref": "espn_nba#1",
     "title": "Steph 'still a little numb' after Warriors' trade of Draymond",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "Steph Curry and coach Steve Kerr both made it clear Friday evening that they were not part of the decision to trade Draymond Green for Anthony Davis."
    },
    {
     "ref": "espn_nba#2",
     "title": "Without Tatum, George nets 33, keeps Celtics surging in 14th straight victory",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "Veteran Paul George scored 33 points and kept the Celtics surging, as Boston, playing without star forward Jayson Tatum, defeated the Utah Jazz 121-107 on Friday night at the Delta Center to run their winning streak to 14 games."
    },
    {
     "ref": "espn_nba#3",
     "title": "LeBron opens new year by breaking own record for oldest with triple-double",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "LeBron James, in his first game as a 42-year-old, broke his own record as the oldest player with a triple-double."
    },
    {
     "ref": "espn_nba#4",
     "title": "Driven Durant challenges Rockets to win next game as skid reaches four",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "After Houston dropped a 114-104 decision to depleted Dallas, Kevin Durant described the Rockets' next outing as their most important game of the season."
    },
    {
     "ref": "espn_nba#5",
     "title": "New Warrior Davis hoping to pull off 'something special' with Golden State",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "Anthony Davis says he \"can't wait\" for Saturday's debut with the Warriors and is excited to do \"something special\" with Golden State."
    },
    {
     "ref": "espn_nba#6",
     "title": "Lingering arm injury keeps Flagg out of Mavericks' win over Rockets",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "The Mavericks ruled out star forward Cooper Flagg from Friday night's matchup against the Rockets due to a right arm contusion."
    },
    {
     "ref": "espn_nba#7",
     "title": "Nuggets' Dunn suspended one game after flagrant on Wolves' Gobert",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "The NBA on Friday suspended Nuggets guard Kris Dunn for one game without pay for what it said was \"forcibly shoving\" Wolves center Rudy Gobert in the face."
    },
    {
     "ref": "espn_nba#8",
     "title": "📈 Power Rankings: Where all 30 teams stand entering 2027",
     "published": "2027-01-02T06:34:27+00:00",
     "summary": "As the dust settles on the AD-Draymond Green blockbuster trade, here's where all 30 team stack up this week."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA season reset: Everything you've missed, plus awards, lottery and standings",
     "published": "2027-01-02T05:35:49+00:00",
     "summary": "Our experts catch you up on everything you missed in the first two months of the season, as well as All-Star projections, award races and the final projected standings."
    },
    {
     "ref": "espn_nba#10",
     "title": "Warriors-Wizards trade grades: Why one team gets the edge ... barely",
     "published": "2027-01-01T19:43:44+00:00",
     "summary": "Breaking down the stunning blockbuster that sent Davis to the Warriors for Green, Kristaps Porzingis, Moses Moody and a 2032 first rounder."
    },
    {
     "ref": "espn_nba#11",
     "title": "The Warriors just went all-in for another title: Why they traded for AD",
     "published": "2027-01-01T19:43:44+00:00",
     "summary": "Davis is headed to Golden State and Green is going to Washington. Are the Warriors much improved?"
    },
    {
     "ref": "espn_nba#12",
     "title": "Seven big questions that will shape the NBA season in 2027",
     "published": "2027-01-01T13:11:58+00:00",
     "summary": "Wemby's rise to the top of the NBA is nearly complete, but Cooper Flagg is coming up fast. And will the Celtics stand in the way?"
    },
    {
     "ref": "espn_nba#13",
     "title": "Kram: 7 intriguing storylines I'm monitoring, including Kevin Durant's usage",
     "published": "2027-01-01T13:11:58+00:00",
     "summary": "As the calendar turns to 2027, let's examine seven trends that could impact the trade deadline and NBA title race."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "ESPN's Premier League midseason awards: Best players, worst signings, more",
     "published": "2027-01-01T23:30:56+00:00",
     "summary": "With Man United in a relegation scrap, it really has been a Premier League season like no other. So who's thriving, who's flopping and who's rewriting expectations? Bill Connelly hands out ESPN's midseason awards."
    },
    {
     "ref": "espn_soccer#1",
     "title": "VAR review: Why was Newcastle's Burn sent off with two balls on the pitch?",
     "published": "2027-01-01T23:30:56+00:00",
     "summary": "Newcastle's Dan Burn was sent off for a serious foul play challenge on Nottingham Forest's Ryan Yates, but was the ball out of play?"
    },
    {
     "ref": "espn_soccer#2",
     "title": "Transfer needs for the Premier League's Big Six, ranked by urgency",
     "published": "2027-01-01T23:00:48+00:00",
     "summary": "Some of the Big Six richest Premier League clubs need to make a January transfer more than the others. We rank who needs a move the most."
    },
    {
     "ref": "espn_soccer#3",
     "title": "What Lewis-Skelly's case says about Arteta's trust in Arsenal's young players",
     "published": "2027-01-01T23:00:48+00:00",
     "summary": "Mikel Arteta has handed Premier League debuts to just five players aged 21 or under."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Early contenders for 2027 Puskás, Marta awards",
     "published": "2027-01-01T23:00:45+00:00",
     "summary": "We're still waiting for last season's FIFA goal of the year nominees. So instead, here are some amazing goals that could be up for the 2027 awards."
    },
    {
     "ref": "espn_soccer#5",
     "title": "30 wishes for soccer in 2027: Transparency, Man City justice, United normality",
     "published": "2027-01-01T23:00:44+00:00",
     "summary": "To celebrate the new year, Gab Marcotti shares his 30 wishes for world soccer that he'd like to become reality in 2027."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Bolton spoil Phil Parkinson's 1000th match with 2-1 win at Wrexham",
     "published": "2027-01-01T19:53:09+00:00",
     "summary": "Phil Parkinson's 1,000th match in management ended in a frustrating defeat to one of his former clubs as Wrexham went down 2-1 to Bolton."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Montréal rescind contract of Alexis Sánchez amid U of Chile reports",
     "published": "2027-01-01T19:53:09+00:00",
     "summary": "CF Montréal said on Friday that it has mutually agreed to terminate the contract of Alexis Sánchez amid reports that he will sign with Universidad de Chile."
    },
    {
     "ref": "espn_soccer#8",
     "title": "Flick confirms Lamine Yamal fit for Barcelona vs. Espanyol",
     "published": "2027-01-01T19:53:09+00:00",
     "summary": "Barcelona manager Hansi Flick has confirmed that Lamine Yamal is available to start in Saturday's LaLiga derby match against Espanyol."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Chiesa could still leave Liverpool despite key goal - Iraola",
     "published": "2027-01-01T19:53:09+00:00",
     "summary": "Andoni Iraola has revealed forward Federico Chiesa could still leave Liverpool despite his match-winning cameo against Aston Villa."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Sundowns striker Sales dies aged 24 after head injury in training",
     "published": "2027-01-01T19:53:08+00:00",
     "summary": "Mamelodi Sundowns announced on Friday that Brazilian forward Arthur Sales has died aged 24, 13 days after sustaining a head injury in a collision during training."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Ronaldo, Al Nassr suffer title setback with Al Hilal loss; star subbed off",
     "published": "2027-01-01T19:53:08+00:00",
     "summary": "Cristiano Ronaldo endured a frustrating start to 2027 as he was substituted late on in Al Nassr's 1-0 defeat to Saudi Pro League title rivals Al Hilal on Friday."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Pochettino: Man United must accept criticism from club's former stars",
     "published": "2027-01-01T19:53:08+00:00",
     "summary": "Mauricio Pochettino has said the Manchester United squad must accept criticism from the club's former stars."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Ashley Hatch joins Utah Royals after eight seasons with Washington Spirit",
     "published": "2027-01-01T19:53:08+00:00",
     "summary": "The Utah Royals on Friday announced they have signed forward Ashley Hatch through 2029 from the Washington Spirit in exchange for an international roster spot."
    },
    {
     "ref": "espn_soccer#14",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2027-01-01T16:16:59+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#15",
     "title": "Transfer rumors, news: Barcelona, Man United eye Benfica's Vangelis Pavlidis",
     "published": "2027-01-01T16:16:58+00:00",
     "summary": "Manchester United are reportedly monitoring Myles Lewis-Skelly's situation at Arsenal. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#16",
     "title": "As JJ Gabriel joins Real Madrid, how have other rising teen stars fared at Bernabéu?",
     "published": "2027-01-01T15:39:07+00:00",
     "summary": "Real Madrid's high-profile teen signings have produced stars, flops and everything in between. How will JJ Gabriel cope on his arrival from Man United?"
    },
    {
     "ref": "espn_soccer#17",
     "title": "Why Real Madrid wanted Man United's 16-year-old wonderkid JJ Gabriel",
     "published": "2027-01-01T15:39:07+00:00",
     "summary": "JJ Gabriel's push to leave Man United earned him a move to Real Madrid. What makes him so highly rated?"
    },
    {
     "ref": "espn_soccer#18",
     "title": "USMNT's 2026 in review: A World Cup at home, Pochettino departs, new wave arrives",
     "published": "2027-01-01T10:33:03+00:00",
     "summary": "A World Cup on home soil, a coaching change, and the arrival of a new generational talent: The USMNT had a lot to look back on in 2026."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Key transfer questions Man United must answer this January",
     "published": "2026-12-31T15:25:14+00:00",
     "summary": "Kobbie Mainoo to go? Sign Robert Lewandowski? With relegation still a risk, what do Man United need?"
    },
    {
     "ref": "espn_soccer#20",
     "title": "After a frustrating year, Man United finally have reason for hope in 2027",
     "published": "2026-12-31T15:25:14+00:00",
     "summary": "Manchester United's second straight Premier League win suggests the bumps in the road might be flattening out."
    },
    {
     "ref": "espn_soccer#21",
     "title": "4 innovations to alter soccer's future: Set piece focus, a movement equation, turning stats",
     "published": "2026-12-31T12:50:49+00:00",
     "summary": "More set piece goal research? An equation to measure movement? The end of physical data? Here's what the future could hold, according to the latest Hudl conference."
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
     "title": "Whitecaps FC (ASHE) v Inter Miami CF (STORM) Odds - FanDuel Sportsbook",
     "published": "2027-01-02T00:48:06+00:00",
     "summary": "Whitecaps FC (ASHE) v Inter Miami CF (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Watch Inter Miami CF vs Orlando City SC - Fubo",
     "published": "2027-01-01T23:31:25+00:00",
     "summary": "Watch Inter Miami CF vs Orlando City SC Fubo"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T23:05:48+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (EDEN) v LA Galaxy (MARS) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T23:05:46+00:00",
     "summary": "Inter Miami CF (EDEN) v LA Galaxy (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "What titles can Cristiano Ronaldo and Lionel Messi win for the first time in 2027? - Bolavip US",
     "published": "2027-01-01T22:00:00+00:00",
     "summary": "What titles can Cristiano Ronaldo and Lionel Messi win for the first time in 2027? Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "LA Galaxy (MARS) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T21:33:25+00:00",
     "summary": "LA Galaxy (MARS) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami Signs Elias Baez From Atlanta For $1.5M - Yahoo Sports",
     "published": "2027-01-01T20:02:20+00:00",
     "summary": "Inter Miami Signs Elias Baez From Atlanta For $1.5M Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Is Lionel Messi Leaving Inter Miami? New Photo Explained - Heavy.com",
     "published": "2027-01-01T19:55:18+00:00",
     "summary": "Is Lionel Messi Leaving Inter Miami? New Photo Explained Heavy.com"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Cristiano Ronaldo begins 2027 scoreless, but 1,000-goal chase remains far ahead of Lionel Messi’s - World Soccer Talk",
     "published": "2027-01-01T18:47:30+00:00",
     "summary": "Cristiano Ronaldo begins 2027 scoreless, but 1,000-goal chase remains far ahead of Lionel Messi’s World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Casemiro's Inter Miami deal expires in spring as Messi's teammate faces 2029 option decision - 懂球帝",
     "published": "2027-01-01T18:47:00+00:00",
     "summary": "Casemiro's Inter Miami deal expires in spring as Messi's teammate faces 2029 option decision 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi and Inter Miami Face Four Competitions in Historic 2027 Calendar - Soy Futbol",
     "published": "2027-01-01T18:45:30+00:00",
     "summary": "Lionel Messi and Inter Miami Face Four Competitions in Historic 2027 Calendar Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami Evaluates Casemiro's Future Ahead of Contract Expiration in 2027 - Soy Futbol",
     "published": "2027-01-01T18:42:20+00:00",
     "summary": "Inter Miami Evaluates Casemiro's Future Ahead of Contract Expiration in 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi Trains with Family Club Leones de Rosario Ahead of MLS Return - Soy Futbol",
     "published": "2027-01-01T18:35:17+00:00",
     "summary": "Lionel Messi Trains with Family Club Leones de Rosario Ahead of MLS Return Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi could lose star teammate in June as Casemiro starts 2027 with expiring Inter Miami contract - World Soccer Talk",
     "published": "2027-01-01T18:30:00+00:00",
     "summary": "Lionel Messi could lose star teammate in June as Casemiro starts 2027 with expiring Inter Miami contract World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi makes history with third straight MLS MVP award and Golden Boot - 懂球帝",
     "published": "2027-01-01T18:18:00+00:00",
     "summary": "Lionel Messi makes history with third straight MLS MVP award and Golden Boot 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi trains at Leones FC, his family’s fourth-tier club near Rosario, before Inter Miami return on January 5 - Sports Tiger",
     "published": "2027-01-01T17:46:16+00:00",
     "summary": "Lionel Messi trains at Leones FC, his family’s fourth-tier club near Rosario, before Inter Miami return on January 5 Sports Tiger"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups - Sofascore",
     "published": "2027-01-01T17:32:54+00:00",
     "summary": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Significant records Lionel Messi can break in 2027 - World Soccer Talk",
     "published": "2027-01-01T17:10:00+00:00",
     "summary": "Significant records Lionel Messi can break in 2027 World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "River Plate sells out Monumental for Messi and Inter Miami - jadwallive.com",
     "published": "2027-01-01T15:40:27+00:00",
     "summary": "River Plate sells out Monumental for Messi and Inter Miami jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi's Inter Miami to face Cartagines, Cruz Azul and three Liga MX sides in 2027 - 懂球帝",
     "published": "2027-01-01T15:34:00+00:00",
     "summary": "Messi's Inter Miami to face Cartagines, Cruz Azul and three Liga MX sides in 2027 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi Shows the Way as MLS Becomes a Magnet for Stars - jadwallive.com",
     "published": "2027-01-01T15:12:57+00:00",
     "summary": "Messi Shows the Way as MLS Becomes a Magnet for Stars jadwallive.com"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Boston puts road win streak on the line against Portland - FOX Sports",
     "published": "2027-01-02T07:03:26+00:00",
     "summary": "Boston puts road win streak on the line against Portland FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Full Nets injury report for Saturday's game at Anthony Davis, Warriors - Yahoo Sports",
     "published": "2027-01-02T02:01:00+00:00",
     "summary": "Full Nets injury report for Saturday's game at Anthony Davis, Warriors Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Trail Blazers Have an Interesting Problem With Ja Morant and Deni Avdija - Yahoo Sports",
     "published": "2027-01-01T20:21:05+00:00",
     "summary": "Trail Blazers Have an Interesting Problem With Ja Morant and Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Jewish Group Demands NBA Condemn ‘Blood Libel’ Against Israeli Star Deni Avdija - 5 Towns Central",
     "published": "2027-01-01T14:48:50+00:00",
     "summary": "Jewish Group Demands NBA Condemn ‘Blood Libel’ Against Israeli Star Deni Avdija 5 Towns Central"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem - Rip City Project",
     "published": "2027-01-01T07:30:48+00:00",
     "summary": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "The week Deni Avdija discovered the ugly side of NBA stardom - Ynetnews",
     "published": "2027-01-01T05:49:07+00:00",
     "summary": "The week Deni Avdija discovered the ugly side of NBA stardom Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "The Blazers’ Potential $49 Million Anthony Davis Fallback Could Be a Trap - roundtable.io",
     "published": "2027-01-01T03:04:12+00:00",
     "summary": "The Blazers’ Potential $49 Million Anthony Davis Fallback Could Be a Trap roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija - VINnews",
     "published": "2027-01-01T01:49:37+00:00",
     "summary": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija VINnews"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers' Final 7 Baskets Against Brooklyn Revealed Something Fans Should Love - roundtable.io",
     "published": "2026-12-31T20:30:57+00:00",
     "summary": "Trail Blazers' Final 7 Baskets Against Brooklyn Revealed Something Fans Should Love roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "HR on X: Our Top X Posts for December 2026 - Honest Reporting",
     "published": "2026-12-31T19:08:58+00:00",
     "summary": "HR on X: Our Top X Posts for December 2026 Honest Reporting"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' - Haaretz",
     "published": "2026-12-31T17:05:00+00:00",
     "summary": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Jewish advocacy group urges NBA, Golden State Warriors to condemn ‘blood libel’ against Israeli star Avdija - Christian Post",
     "published": "2026-12-31T15:17:37+00:00",
     "summary": "Jewish advocacy group urges NBA, Golden State Warriors to condemn ‘blood libel’ against Israeli star Avdija Christian Post"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Morant & Avdija’s Dynamic Is Not The Blazers’ Problem - Yahoo Sports",
     "published": "2026-12-31T13:11:35+00:00",
     "summary": "Morant & Avdija’s Dynamic Is Not The Blazers’ Problem Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "The complete guide to 2027: Trump 'hits the wall,' darkness at noon, and the fate of AI - Israel Hayom",
     "published": "2026-12-31T12:33:18+00:00",
     "summary": "The complete guide to 2027: Trump 'hits the wall,' darkness at noon, and the fate of AI Israel Hayom"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija - Ynetnews",
     "published": "2026-12-31T11:28:30+00:00",
     "summary": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-31T07:44:08+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Full Nets injury report for Thursday's game at Darius Acuff Jr., Kings - Yahoo Sports",
     "published": "2026-12-31T04:44:00+00:00",
     "summary": "Full Nets injury report for Thursday's game at Darius Acuff Jr., Kings Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets - fox61.com",
     "published": "2026-12-31T02:27:00+00:00",
     "summary": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets fox61.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Micah Nori Media Availability | Dec. 30, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-30T21:56:05+00:00",
     "summary": "Micah Nori Media Availability | Dec. 30, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "It sure looks like Deni Avdija is back to his All-Star form for Blazers - Rip City Project",
     "published": "2026-12-30T20:01:58+00:00",
     "summary": "It sure looks like Deni Avdija is back to his All-Star form for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Ben Saraf News: Records triple-double in G League - RotoWire",
     "published": "2026-12-30T18:55:11+00:00",
     "summary": "Ben Saraf News: Records triple-double in G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "3 Nets takeaways from 132-118 loss to Damian Lillard, Trail Blazers - Nets Wire",
     "published": "2026-12-30T17:55:00+00:00",
     "summary": "3 Nets takeaways from 132-118 loss to Damian Lillard, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Blazers defeat Nets as Deni Avdija makes 34-point outburst - The Jerusalem Post",
     "published": "2026-12-30T17:32:58+00:00",
     "summary": "Blazers defeat Nets as Deni Avdija makes 34-point outburst The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Damian Lillard returns with 24 points as Trail Blazers end 4-game skid, beat Nets 132-118 - 懂球帝",
     "published": "2026-12-30T16:53:00+00:00",
     "summary": "Damian Lillard returns with 24 points as Trail Blazers end 4-game skid, beat Nets 132-118 懂球帝"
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