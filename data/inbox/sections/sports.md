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
  "home": "Detroit Pistons",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-15T00:00:00.000Z"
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
     "home": "Groningen",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "6-5"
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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Inter",
     "away": "Torino",
     "status": "FINISHED",
     "score": "3-3"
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
     "home": "Brighton Hove",
     "away": "Everton",
     "status": "FINISHED",
     "score": "2-1"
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
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T14:00:00Z",
     "home": "Lorient",
     "away": "Lille",
     "status": "FINISHED",
     "score": "2-0"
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
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Moreirense",
     "away": "Famalicão",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T15:30:00Z",
     "home": "Casa Pia",
     "away": "CD Nacional",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T15:45:00Z",
     "home": "AZ",
     "away": "NEC",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Monaco",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Hoffenheim",
     "away": "Bayern",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T16:30:00Z",
     "home": "Coventry City",
     "away": "Aston Villa",
     "status": "FINISHED",
     "score": "0-6"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T17:00:00Z",
     "home": "Parma",
     "away": "Fiorentina",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T17:30:00Z",
     "home": "Real Sociedad",
     "away": "Getafe",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T18:00:00Z",
     "home": "Vitória SC",
     "away": "Alverca",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-13T18:30:00Z",
     "home": "Bremen",
     "away": "Leverkusen",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-13T19:00:00Z",
     "home": "Ajax",
     "away": "Cambuur",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-13T19:00:00Z",
     "home": "Crystal Palace",
     "away": "Man United",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-13T19:45:00Z",
     "home": "Napoli",
     "away": "Milan",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-13T19:45:00Z",
     "home": "Olympique Lyon",
     "away": "Marseille",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-13T20:00:00Z",
     "home": "Real Madrid",
     "away": "Osasuna",
     "status": "FINISHED",
     "score": "5-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-13T20:30:00Z",
     "home": "Porto",
     "away": "Amadora",
     "status": "FINISHED",
     "score": "3-2"
    }
   ],
   "today": [
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-14T17:30:00Z",
     "home": "Atalanta",
     "away": "Genoa",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-14T19:45:00Z",
     "home": "Juventus",
     "away": "Monza",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-14T20:00:00Z",
     "home": "Espanyol",
     "away": "Celta",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-14T20:00:00Z",
     "home": "Hull City",
     "away": "Tottenham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-14T20:15:00Z",
     "home": "SL Benfica",
     "away": "Braga",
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
     "played": 16,
     "pts": 26,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 17,
     "pts": 25,
     "gd": -6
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
     "team": "Leverkusen",
     "played": 13,
     "pts": 28,
     "gd": 13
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
     "team": "Bayern",
     "played": 13,
     "pts": 26,
     "gd": 19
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
     "team": "Milan",
     "played": 15,
     "pts": 34,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Roma",
     "played": 15,
     "pts": 33,
     "gd": 27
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
    "home": "Brooklyn Nets",
    "away": "Boston Celtics",
    "score": "105-115",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Toronto Raptors",
    "score": "116-110",
    "status": "Final"
   },
   {
    "home": "Indiana Pacers",
    "away": "Detroit Pistons",
    "score": "122-108",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Houston Rockets",
    "score": "115-107",
    "status": "Final"
   },
   {
    "home": "San Antonio Spurs",
    "away": "LA Clippers",
    "score": "111-106",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "New Orleans Pelicans",
    "score": "63-72",
    "status": "3rd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-15T00:00:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-15T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-15T00:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-15T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-15T01:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-15T01:00:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-15T01:00:00Z"
   },
   {
    "home": "Houston Rockets",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-15T01:30:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-12-15T02:00:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-15T02:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-15T03:00:00Z"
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
     "title": "'They're in a relegation fight' - Rooney's warning to Man Utd",
     "published": "2026-12-13T23:42:53+00:00",
     "summary": "Former Manchester United striker Wayne Rooney says the club have \"problems at both ends of the pitch\" and \"are in a relegation fight\"."
    },
    {
     "ref": "bbc_football#1",
     "title": "Defensive shambles and missed chances - Man Utd survival in serious doubt",
     "published": "2026-12-13T23:23:53+00:00",
     "summary": "Manchester United are facing up to the real prospect of being bottom of the Premier League on Christmas Day."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Inconsistent but electric' - why future looks bright for Emery's new Villa",
     "published": "2026-12-13T23:19:04+00:00",
     "summary": "Match of the Day pundit Danny Murphy explains why he is confident Aston Villa's new-look team will improve dramatically as the season continues."
    },
    {
     "ref": "bbc_football#3",
     "title": "Bayern finally beaten in Bundesliga after shock loss at Hoffenheim",
     "published": "2026-12-13T23:12:07+00:00",
     "summary": "Bayern Munich drop to fourth in German Bundesliga as they lose in the league for the first time this season, beaten 3-1 at Hoffenheim."
    },
    {
     "ref": "bbc_football#4",
     "title": "Pochettino 'not surprised' by Man Utd issues after defeat at Palace",
     "published": "2026-12-13T22:16:16+00:00",
     "summary": "Head coach Mauricio Pochettino says he is not surprised by what he has seen at Manchester United and insists they will keep working to improve after a 2-1 defeat at Crystal Palace in the Premier League."
    },
    {
     "ref": "bbc_football#5",
     "title": "You can't beat winning feeling - Palace boss Frank",
     "published": "2026-12-13T22:07:59+00:00",
     "summary": "Thomas Frank shows his relief after getting his first win as Crystal Palace manager with a 2-1 victory over Manchester United."
    },
    {
     "ref": "bbc_football#6",
     "title": "Premiership progress the priority after cup glory eludes Hibs",
     "published": "2026-12-13T21:58:25+00:00",
     "summary": "After Sunday's 3-1 defeat by Rangers in the Premier Sports Cup final, Hibernian must shake off their disappointment quickly if they are to avoid a Scottish Premiership relegation battle."
    },
    {
     "ref": "bbc_football#7",
     "title": "Premiership progress the priority after cup glory eludes Hibs",
     "published": "2026-12-13T21:58:25+00:00",
     "summary": "After Sunday's 3-1 defeat by Rangers in the Premier Sports Cup final, Hibernian must shake off their disappointment quickly if they are to avoid a Scottish Premiership relegation battle."
    },
    {
     "ref": "bbc_football#8",
     "title": "Man Utd stay in relegation zone after defeat by bottom side Palace",
     "published": "2026-12-13T21:37:00+00:00",
     "summary": "Manchester United remain in the Premier League relegation zone after Jean-Philippe Mateta's double secures a priceless victory for bottom club Crystal Palace."
    },
    {
     "ref": "bbc_football#9",
     "title": "Arsenal thrash Bournemouth to extend lead at top of table",
     "published": "2026-12-13T21:29:13+00:00",
     "summary": "Martin Odegaard scores twice as Arsenal get their Premier League title defence back on track with an emphatic win against Bournemouth at Emirates Stadium."
    },
    {
     "ref": "bbc_football#10",
     "title": "Jackson hits hat-trick as Aston Villa demolish Coventry",
     "published": "2026-12-13T21:28:12+00:00",
     "summary": "Nicolas Jackson scores a hat-trick as Aston Villa thrash Coventry City in the first Premier League game between the clubs for 25 years."
    },
    {
     "ref": "bbc_football#11",
     "title": "Brighton end winless run with victory against Everton",
     "published": "2026-12-13T21:28:04+00:00",
     "summary": "Pascal Gross and Charalampos Kostoulas were on target as Brighton ende a four-match winless run in the Premier League with a deserved victory over a tepid Everton."
    },
    {
     "ref": "bbc_football#12",
     "title": "O'Nien gets first Premier League goal as Sunderland draw with Forest",
     "published": "2026-12-13T21:27:54+00:00",
     "summary": "Centre-back Luke O'Nien pops up with a rare strike to earn Sunderland a draw in an entertaining four-goal encounter with fellow strugglers Nottingham Forest."
    },
    {
     "ref": "bbc_football#13",
     "title": "Who 'blended into the bleakness'? Player ratings for Crystal Palace v Man Utd",
     "published": "2026-12-13T21:01:31+00:00",
     "summary": "Crystal Palace beat Man Utd in the battle of the Premier League's bottom two - player ratings"
    },
    {
     "ref": "bbc_football#14",
     "title": "Burnham rejects claims his Man City dealings look 'dodgy'",
     "published": "2026-12-13T21:00:24+00:00",
     "summary": "The PM says he has acted with \"full transparency\" in declaring the events he attended during his time as Mayor of Greater Manchester."
    },
    {
     "ref": "bbc_football#15",
     "title": "Bayern want Spurs winger Moore - Monday's gossip",
     "published": "2026-12-13T20:40:15+00:00",
     "summary": "Bayern Munich are planning a move for Tottenham Hotspur's Mikey Moore, Real Madrid's Trent Alexander-Arnold is not for sale and Liverpool rule out a potential January exit for Ryan Gravenberch."
    },
    {
     "ref": "bbc_football#16",
     "title": "Kane wins inaugural Men's Footballer of the Year award",
     "published": "2026-12-13T20:21:25+00:00",
     "summary": "After an incredible year for England and Bayern Munich, Harry Kane wins the inaugural Men's Footballer of the Year at 2026 BBC Sports Personality of the Year awards."
    },
    {
     "ref": "bbc_football#17",
     "title": "Kane is crowned BBC's Sports Personality of the Year",
     "published": "2026-12-13T20:11:30+00:00",
     "summary": "England captain Harry Kane ends the year with another award, as he's crowned BBC Sports Personality of the Year 2026, with British sprinter Amy Hunt in second and Team GB's skeleton racer Matt Weston in third."
    },
    {
     "ref": "bbc_football#18",
     "title": "Olsson scores four in 16 minutes as Liverpool beat Birmingham",
     "published": "2026-12-13T19:59:55+00:00",
     "summary": "Beata Olsson scores four goals in 16 remarkable first-half minutes as Liverpool blew Birmingham City away with a statement victory."
    },
    {
     "ref": "bbc_football#19",
     "title": "McInnes hopes Rangers' cup final win is 'start of something'",
     "published": "2026-12-13T19:57:05+00:00",
     "summary": "Rangers manager Derek McInnes hopes Sunday's League Cup triumph is \"the start of something\" for the Ibrox outfit."
    },
    {
     "ref": "bbc_football#20",
     "title": "McInnes hopes Rangers' cup final win is 'start of something'",
     "published": "2026-12-13T19:57:05+00:00",
     "summary": "Rangers manager Derek McInnes hopes Sunday's League Cup triumph is \"the start of something\" for the Ibrox outfit."
    },
    {
     "ref": "bbc_football#21",
     "title": "Villa thrashing can't define Coventry - Lampard",
     "published": "2026-12-13T19:44:02+00:00",
     "summary": "Coventry City head coach Frank Lampard says he side's 6-0 loss to Aston Villa can't define the rest of the season."
    },
    {
     "ref": "bbc_football#22",
     "title": "Kane wins BBC Sports Personality of the Year 2026",
     "published": "2026-12-13T19:42:44+00:00",
     "summary": "England captain Harry Kane is named BBC Sports Personality of the Year and Men's Footballer of the Year 2026."
    },
    {
     "ref": "bbc_football#23",
     "title": "Resilient Rangers end trophy famine - now they hope feast will follow",
     "published": "2026-12-13T19:35:00+00:00",
     "summary": "It wasn't easy, but Rangers ended their three-year trophy drought by showing their personality, writes Tom English."
    },
    {
     "ref": "bbc_football#24",
     "title": "Resilient Rangers end trophy famine - now they hope feast will follow",
     "published": "2026-12-13T19:35:00+00:00",
     "summary": "It wasn't easy, but Rangers ended their three-year trophy drought by showing their personality, writes Tom English."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Atlanta United (PILLAR) v Inter Miami CF (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T02:57:48+00:00",
     "summary": "Atlanta United (PILLAR) v Inter Miami CF (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Whitecaps FC (HAYMAKER) v Inter Miami CF (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T02:57:48+00:00",
     "summary": "Whitecaps FC (HAYMAKER) v Inter Miami CF (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (DECIMATOR) v Whitecaps FC (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T02:57:48+00:00",
     "summary": "Inter Miami CF (DECIMATOR) v Whitecaps FC (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (DECIMATOR) v Atlanta United (PILLAR) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T01:01:35+00:00",
     "summary": "Inter Miami CF (DECIMATOR) v Atlanta United (PILLAR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "USAvsJAM 12-13-2026 | MLS Match Recap - MLSsoccer.com",
     "published": "2026-12-14T00:50:54+00:00",
     "summary": "USAvsJAM 12-13-2026 | MLS Match Recap MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Speid backs homegrown firepower to give USA a Miami fight - Caribbean National Weekly",
     "published": "2026-12-14T00:18:57+00:00",
     "summary": "Speid backs homegrown firepower to give USA a Miami fight Caribbean National Weekly"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (VIBE) v Atlanta United (ZOMBIE) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T23:25:19+00:00",
     "summary": "Inter Miami CF (VIBE) v Atlanta United (ZOMBIE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "New York City FC (SILENCE) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T23:05:15+00:00",
     "summary": "New York City FC (SILENCE) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (VIBE) v Whitecaps FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T23:05:14+00:00",
     "summary": "Inter Miami CF (VIBE) v Whitecaps FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (VIBE) v New York City FC (SILENCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-13T21:36:59+00:00",
     "summary": "Inter Miami CF (VIBE) v New York City FC (SILENCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Man United set unwanted Premier League record after conceding at Crystal Palace - LiveScore",
     "published": "2026-12-13T20:27:28+00:00",
     "summary": "Man United set unwanted Premier League record after conceding at Crystal Palace LiveScore"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Vancouver Whitecaps and New England Revolution Advance to MLS Cup Final to Decide First-Time Champion - Soy Futbol",
     "published": "2026-12-13T16:19:46+00:00",
     "summary": "Vancouver Whitecaps and New England Revolution Advance to MLS Cup Final to Decide First-Time Champion Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "\"I warned them in MLS and they didn't believe me\": Messi's bodyguard reveals details of his difficult job - Goal.com",
     "published": "2026-12-13T16:03:14+00:00",
     "summary": "\"I warned them in MLS and they didn't believe me\": Messi's bodyguard reveals details of his difficult job Goal.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi Emerges as Strong Frontrunner for Historic Third Consecutive MLS MVP Award - Soy Futbol",
     "published": "2026-12-13T15:59:52+00:00",
     "summary": "Lionel Messi Emerges as Strong Frontrunner for Historic Third Consecutive MLS MVP Award Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "'I warned them in MLS and they didn't believe me': Messi's bodyguard reveals details of his extraordinary mission - Goal.com",
     "published": "2026-12-13T15:53:26+00:00",
     "summary": "'I warned them in MLS and they didn't believe me': Messi's bodyguard reveals details of his extraordinary mission Goal.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Sorensen: Whitecaps have 'unbelievable' chance to win MLS Cup - beIN SPORTS",
     "published": "2026-12-13T15:40:17+00:00",
     "summary": "Sorensen: Whitecaps have 'unbelievable' chance to win MLS Cup beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami opens negotiations with River Plate to keep Matías Galarza Fonda alongside Lionel Messi in 2027 - Soy Futbol",
     "published": "2026-12-13T15:39:04+00:00",
     "summary": "Inter Miami opens negotiations with River Plate to keep Matías Galarza Fonda alongside Lionel Messi in 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi Evaluates His Professional Future at Inter Miami Following the 2026 Campaign - Soy Futbol",
     "published": "2026-12-13T15:31:37+00:00",
     "summary": "Lionel Messi Evaluates His Professional Future at Inter Miami Following the 2026 Campaign Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "USA vs. Jamaica friendly prediction, start time, how to watch - Yahoo",
     "published": "2026-12-13T12:02:05+00:00",
     "summary": "USA vs. Jamaica friendly prediction, start time, how to watch Yahoo"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Vancouver Whitecaps 2-0 St. Louis City SC: White double seals MLS Cup return - FotMob",
     "published": "2026-12-13T10:41:48+00:00",
     "summary": "Vancouver Whitecaps 2-0 St. Louis City SC: White double seals MLS Cup return FotMob"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Wayne Rooney’s Prediction About Lionel Messi and Major League Soccer Looks Interesting Now - GiveMeSport",
     "published": "2026-12-13T10:40:58+00:00",
     "summary": "Wayne Rooney’s Prediction About Lionel Messi and Major League Soccer Looks Interesting Now GiveMeSport"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "How Many MLS Cups Have the Vancouver Whitecaps Won? - PopTV Culture",
     "published": "2026-12-13T10:25:06+00:00",
     "summary": "How Many MLS Cups Have the Vancouver Whitecaps Won? PopTV Culture"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Messi furore after Columbus thrash Miami in MLS Cup - New Age BD",
     "published": "2026-12-13T10:06:00+00:00",
     "summary": "Messi furore after Columbus thrash Miami in MLS Cup New Age BD"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Luis Suarez in talks to extend Miami stay as Enzo González eyes Atlanta loan - ReadFootball",
     "published": "2026-12-13T09:35:00+00:00",
     "summary": "Luis Suarez in talks to extend Miami stay as Enzo González eyes Atlanta loan ReadFootball"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "The Whitecaps and the Revolution advance to the MLS final - voz.us",
     "published": "2026-12-13T09:08:13+00:00",
     "summary": "The Whitecaps and the Revolution advance to the MLS final voz.us"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Avdija Makes NBA Cup All-Tournament Team - Blazer's Edge",
     "published": "2026-12-14T01:03:00+00:00",
     "summary": "Avdija Makes NBA Cup All-Tournament Team Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play - ESPN",
     "published": "2026-12-13T19:21:00+00:00",
     "summary": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija approaches triple-double in Saturday's loss - FantasyPros",
     "published": "2026-12-13T13:40:58+00:00",
     "summary": "Deni Avdija approaches triple-double in Saturday's loss FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more - HoopsHype",
     "published": "2026-12-13T13:32:00+00:00",
     "summary": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T10:19:00+00:00",
     "summary": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija with the 3-pointer - NBA.com",
     "published": "2026-12-13T09:29:16+00:00",
     "summary": "Deni Avdija with the 3-pointer NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T06:49:00+00:00",
     "summary": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 - Greenwich Time",
     "published": "2026-12-13T06:14:56+00:00",
     "summary": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 Greenwich Time"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers' Deni Avdija: Collects seventh double-double of season - CBS Sports",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Trail Blazers' Deni Avdija: Collects seventh double-double of season CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija News: Collects seventh double-double of season - RotoWire",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Deni Avdija News: Collects seventh double-double of season RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija nails it from behind the arc, 12/12/2026 - Yahoo Sports",
     "published": "2026-12-13T05:42:53+00:00",
     "summary": "Deni Avdija nails it from behind the arc, 12/12/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija elevates for the big-time block - ESPN",
     "published": "2026-12-13T05:27:28+00:00",
     "summary": "Deni Avdija elevates for the big-time block ESPN"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-13T05:22:46+00:00",
     "summary": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija gets the hoop and the harm - ESPN",
     "published": "2026-12-13T04:15:35+00:00",
     "summary": "Deni Avdija gets the hoop and the harm ESPN"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija nails the triple vs. Atlanta Hawks - ESPN",
     "published": "2026-12-13T03:45:55+00:00",
     "summary": "Deni Avdija nails the triple vs. Atlanta Hawks ESPN"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team - 懂球帝",
     "published": "2026-12-12T20:47:00+00:00",
     "summary": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim - ClutchPoints",
     "published": "2026-12-12T20:15:36+00:00",
     "summary": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-12T15:44:21+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 - Sports Illustrated",
     "published": "2026-12-12T15:30:00+00:00",
     "summary": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market - Robinhood",
     "published": "2026-12-12T14:05:15+00:00",
     "summary": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Atlanta vs Portland: Points - Coinbase",
     "published": "2026-12-12T04:50:00+00:00",
     "summary": "Atlanta vs Portland: Points Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "905 122-111 Nets (12 Dec, 2026) Play-by-Play - ESPN Philippines",
     "published": "2026-12-12T04:23:10+00:00",
     "summary": "905 122-111 Nets (12 Dec, 2026) Play-by-Play ESPN Philippines"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings - Haaretz",
     "published": "2026-12-12T01:11:00+00:00",
     "summary": "Deni Avdija Climbs to Eighth Place in NBA's Weekly MVP Rankings Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Final Score - ESPN India",
     "published": "2026-12-11T07:37:57+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (11 Dec, 2026) Final Score ESPN India"
    }
   ]
  }
 ]
}
</input>