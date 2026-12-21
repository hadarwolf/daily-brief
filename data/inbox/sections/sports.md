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
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-22T00:30:00.000Z"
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
     "kickoff_utc": "2026-12-20T11:15:00Z",
     "home": "NEC",
     "away": "Den Haag",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T11:30:00Z",
     "home": "Fiorentina",
     "away": "Bologna",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T13:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Málaga",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T13:30:00Z",
     "home": "Cambuur",
     "away": "Groningen",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T13:30:00Z",
     "home": "Feyenoord",
     "away": "Twente",
     "status": "FINISHED",
     "score": "1-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Sunderland",
     "away": "Crystal Palace",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Torino",
     "away": "Cagliari",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Brighton Hove",
     "away": "Ipswich Town",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Nottingham",
     "away": "Everton",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T14:00:00Z",
     "home": "Venezia FC",
     "away": "Monza",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T14:30:00Z",
     "home": "Freiburg",
     "away": "Stuttgart",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T15:15:00Z",
     "home": "Celta",
     "away": "Atleti",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T15:30:00Z",
     "home": "CD Nacional",
     "away": "Moreirense",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T15:45:00Z",
     "home": "Go Ahead",
     "away": "Ajax",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-20T16:30:00Z",
     "home": "Arsenal",
     "away": "Man United",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T16:30:00Z",
     "home": "Union Berlin",
     "away": "Hoffenheim",
     "status": "FINISHED",
     "score": "1-5"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T17:00:00Z",
     "home": "Genoa",
     "away": "Udinese",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T17:30:00Z",
     "home": "Alavés",
     "away": "Elche",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T17:30:00Z",
     "home": "Getafe",
     "away": "Levante",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T18:00:00Z",
     "home": "Amadora",
     "away": "Marítimo",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-20T18:30:00Z",
     "home": "Schalke",
     "away": "M'gladbach",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-20T19:00:00Z",
     "home": "PSV",
     "away": "Zwolle",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-20T19:45:00Z",
     "home": "Atalanta",
     "away": "Napoli",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-20T20:00:00Z",
     "home": "Deportivo",
     "away": "Real Madrid",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-20T20:30:00Z",
     "home": "Santa Clara",
     "away": "Vitória SC",
     "status": "FINISHED",
     "score": "1-1"
    }
   ],
   "today": [
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-21T18:45:00Z",
     "home": "Rio Ave",
     "away": "SL Benfica",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-21T20:00:00Z",
     "home": "Athletic",
     "away": "Real Betis",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-21T20:00:00Z",
     "home": "Chelsea",
     "away": "Aston Villa",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-21T20:45:00Z",
     "home": "Famalicão",
     "away": "Porto",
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
     "played": 16,
     "pts": 37,
     "gd": 14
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
     "team": "Brighton Hove",
     "played": 16,
     "pts": 30,
     "gd": 21
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 16,
     "pts": 29,
     "gd": 7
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
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
      "status": "FINISHED",
      "score": "3-2"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-27T19:00:00Z",
      "home": "Crystal Palace",
      "away": "Arsenal",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-30T19:30:00Z",
      "home": "Fulham",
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
    "home": "Brooklyn Nets",
    "away": "Washington Wizards",
    "score": "105-102",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "Houston Rockets",
    "score": "108-106",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Phoenix Suns",
    "score": "96-105",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Utah Jazz",
    "score": "119-115",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Sacramento Kings",
    "score": "119-107",
    "status": "Final"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Oklahoma City Thunder",
    "score": "110-120",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "San Antonio Spurs",
    "score": "96-109",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Detroit Pistons",
    "score": "118-115",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Golden State Warriors",
    "score": "101-116",
    "status": "Final"
   },
   {
    "home": "LA Clippers",
    "away": "Indiana Pacers",
    "score": "124-132",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-22T00:00:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-22T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-22T00:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-22T00:30:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-22T00:30:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-22T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-22T01:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-22T01:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-22T03:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-22T03:30:00Z"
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
     "title": "Pocognoli on love for 'a good project' and not being 'rigid' with tactics",
     "published": "2026-12-21T09:20:06+00:00",
     "summary": "Scotland head coach Sebastien Pocognoli comes across as a man who utterly believes in what he's doing, writes Tom English."
    },
    {
     "ref": "bbc_football#1",
     "title": "Podcast: Weekend debrief - Rangers run riot, Celtic sharpen up & Hibs’ late collapse",
     "published": "2026-12-21T08:00:00+00:00",
     "summary": "Celtic ease past Aberdeen, Rangers rip through Hearts, and what happened to Hibs?"
    },
    {
     "ref": "bbc_football#2",
     "title": "O'Neill plays down McGregor injury fears - gossip",
     "published": "2026-12-21T07:51:59+00:00",
     "summary": "Celtic manager plays down injury fears over captain as Dinamo Bucharest winger retains Scotland hopes."
    },
    {
     "ref": "bbc_football#3",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-21T07:18:55+00:00",
     "summary": "Test your ball knowledge with today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#4",
     "title": "'I felt I was representing all girls' - life as a female Premier League official",
     "published": "2026-12-21T06:49:31+00:00",
     "summary": "Natalie Aspinall opens up about family life, the challenges she faced in football and the legacy she hopes to leave."
    },
    {
     "ref": "bbc_football#5",
     "title": "'I felt I was representing all girls' - life as a female Premier League official",
     "published": "2026-12-21T06:49:31+00:00",
     "summary": "Natalie Aspinall opens up about family life, the challenges she faced in football and the legacy she hopes to leave."
    },
    {
     "ref": "bbc_football#6",
     "title": "'What have we got VAR for?' - Shearer and Rooney criticise Maguire penalty decision",
     "published": "2026-12-21T00:00:44+00:00",
     "summary": "Match of the Day pundits Alan Shearer and Wayne Rooney disagree with VAR for upholding the referee's on-field decision to award a penalty for Gabriel's grab on Harry Maguire, as the Manchester United defender was looking to go to ground in anticipation of the contact from the Arsenal centre half."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man Utd players need to acknowledge relegation battle - Rooney",
     "published": "2026-12-20T23:17:20+00:00",
     "summary": "Match of the Day pundits Alan Shearer and Wayne Rooney believe Manchester United's players need to accept they are at risk of being relegated from the Premier League before they can start to turn things around under Mauricio Pochettino at Old Trafford."
    },
    {
     "ref": "bbc_football#8",
     "title": "Ipswich sack manager O'Neil after just six months",
     "published": "2026-12-20T22:54:58+00:00",
     "summary": "Ipswich Town sack head coach Gary O'Neil after just six months in charge with the club sitting second bottom in the Premier League."
    },
    {
     "ref": "bbc_football#9",
     "title": "Bayern confident of Ngumoha deal - Monday's gossip",
     "published": "2026-12-20T22:48:41+00:00",
     "summary": "Bayern Munich believe they can convince Rio Ngumoha to leave Liverpool, Juventus want a permanent Nick Woltemade deal, Atletico Madrid are eyeing Amad Diallo, plus more."
    },
    {
     "ref": "bbc_football#10",
     "title": "'Beautifully made, calmly finished' - all the goals from WSL matchweek 13",
     "published": "2026-12-20T22:21:59+00:00",
     "summary": "Manchester City's Beth Mead and Arsenal's Alessia Russo are among the goalscorers in matchweek 13, as the Women's Super League signs off for the winter break."
    },
    {
     "ref": "bbc_football#11",
     "title": "State of play as European football enters winter break",
     "published": "2026-12-20T22:18:55+00:00",
     "summary": "As many of Europe's top leagues pause for a winter break, BBC Sport looks at the state of play across the continent."
    },
    {
     "ref": "bbc_football#12",
     "title": "Arsenal eye winger Nusa as Arteta bids to boost attack",
     "published": "2026-12-20T21:30:14+00:00",
     "summary": "Norway winger Antonio Nusa is on Arsenal's January wishlist as the Premier League leaders keep pushing for improvement."
    },
    {
     "ref": "bbc_football#13",
     "title": "Man Utd hit rock bottom but Pochettino sure 'disaster' only temporary",
     "published": "2026-12-20T21:04:39+00:00",
     "summary": "Head coach Mauricio Pochettino and skipper Bruno Fernandes are convinced Manchester United will not be relegated even though they will spend Christmas Day bottom of the top flight for the first time since 1936."
    },
    {
     "ref": "bbc_football#14",
     "title": "'It became a basketball game' - Arteta dissatisfied despite Arsenal win",
     "published": "2026-12-20T20:49:44+00:00",
     "summary": "Arsenal manager Mikel Arteta feels his side were \"too open\" and \"missed huge chances\" in their 3-2 win over Manchester United, which restores Arsenal's six-point lead at the top of the Premier League."
    },
    {
     "ref": "bbc_football#15",
     "title": "'The team is alive' - Pochettino on Arsenal defeat",
     "published": "2026-12-20T20:40:39+00:00",
     "summary": "Manchester United manager Mauricio Pochettino says there were \"a lot of positives\" and believes \"the team is alive\" despite their 3-2 defeat to Arsenal leaving them bottom of the Premier League at Christmas."
    },
    {
     "ref": "bbc_football#16",
     "title": "Forest withstand nervy finish to earn win over Everton",
     "published": "2026-12-20T20:30:09+00:00",
     "summary": "Liam Delap gets on the scoresheet as Nottingham Forest hang on to claim a deserved 2-1 win over Everton at the City Ground to move five points clear of the Premier League relegation zone."
    },
    {
     "ref": "bbc_football#17",
     "title": "Birmingham beat West Ham to end five-game losing run",
     "published": "2026-12-20T20:17:05+00:00",
     "summary": "Chancelle Effa Effa scores the pick of the goals to help Birmingham City end their five-match losing streak, with a 2-1 win over West Ham United in the Women's Super League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Palace earn draw at Liverpool but drop into relegation play-off spot",
     "published": "2026-12-20T20:05:15+00:00",
     "summary": "Crystal Palace come from behind to earn a point in an entertaining 1-1 draw away to Liverpool, but drop into the Women's Super League relegation play-off zone."
    },
    {
     "ref": "bbc_football#19",
     "title": "Arsenal edge five-goal contest to leave Man Utd bottom at Christmas",
     "published": "2026-12-20T20:03:21+00:00",
     "summary": "Reigning champions Arsenal hold on for a 3-2 win over Manchester United to restore their six-point lead at the top of the Premier League and leave Mauricio Pochettino's side bottom at Christmas."
    },
    {
     "ref": "bbc_football#20",
     "title": "Palace squander two-goal lead as Sunderland leave it late to earn point",
     "published": "2026-12-20T20:03:18+00:00",
     "summary": "Kevin Danso's dramatic late equaliser helps Sunderland battle back from two goals down to earn a crucial point against Premier League relegation rivals Crystal Palace at the Stadium of Light."
    },
    {
     "ref": "bbc_football#21",
     "title": "Brighton dismantle Ipswich to bring O'Neil's reign to an end",
     "published": "2026-12-20T20:02:26+00:00",
     "summary": "A Diego Gomez double powers Brighton to a 4-0 win which leaves Fabian Hurzeler's side sitting third in the Premier League table at Christmas, while a tenth game without a win ends Gary O'Neil's time in charge at Ipswich Town."
    },
    {
     "ref": "bbc_football#22",
     "title": "Another collapse and a worrying injury - Palace rue latest costly finale",
     "published": "2026-12-20T19:13:16+00:00",
     "summary": "Crystal Palace suffer yet another late blow in their fight for survival, conceding a late equaliser at Sunderland and losing striker Jean-Philippe Mateta to injury."
    },
    {
     "ref": "bbc_football#23",
     "title": "Man Utd bottom of the table at Christmas - what does history tell us?",
     "published": "2026-12-20T18:53:52+00:00",
     "summary": "Manchester United are bottom of the Premier League at Christmas - but what does history tell us about the significance of the festive table?"
    },
    {
     "ref": "bbc_football#24",
     "title": "Top at Christmas - are McInnes' Rangers finally the real deal?",
     "published": "2026-12-20T18:43:07+00:00",
     "summary": "Rangers dismantled Hearts at Ibrox for a 17th win in 19 games - are they the team to beat in the Scottish Premiership title race?"
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "'Absolutely stunning' - Lionel Messi's wife Antonela goes braless as she stuns in plunging dress - The Irish Sun",
     "published": "2026-12-21T08:54:03+00:00",
     "summary": "'Absolutely stunning' - Lionel Messi's wife Antonela goes braless as she stuns in plunging dress The Irish Sun"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Thomas Müller rubbishes MLS days after Messi's MVP triumph - Pulse Nigeria",
     "published": "2026-12-21T08:26:41+00:00",
     "summary": "Thomas Müller rubbishes MLS days after Messi's MVP triumph Pulse Nigeria"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi admits he will miss Argentina national team but remains 'convinced' retirement was the right time - Goal.com",
     "published": "2026-12-21T07:00:04+00:00",
     "summary": "Lionel Messi admits he will miss Argentina national team but remains 'convinced' retirement was the right time Goal.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "When is Messi's next game? Inter Miami face River Plate on January 19, then open MLS on February 19 - Nacionale",
     "published": "2026-12-21T05:35:51+00:00",
     "summary": "When is Messi's next game? Inter Miami face River Plate on January 19, then open MLS on February 19 Nacionale"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (TEMPEST) v LA Galaxy (DUSK) Odds - FanDuel Sportsbook",
     "published": "2026-12-21T05:19:50+00:00",
     "summary": "Inter Miami CF (TEMPEST) v LA Galaxy (DUSK) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Messi hits hat-trick as Carlos Tevez signs off in style with star-studded farewell match in Buenos Aires - Times of Oman",
     "published": "2026-12-21T04:58:00+00:00",
     "summary": "Messi hits hat-trick as Carlos Tevez signs off in style with star-studded farewell match in Buenos Aires Times of Oman"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "LA Galaxy (DUSK) v Inter Miami CF (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-21T04:39:48+00:00",
     "summary": "LA Galaxy (DUSK) v Inter Miami CF (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (TEMPEST) v New York City FC (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-21T04:39:47+00:00",
     "summary": "Inter Miami CF (TEMPEST) v New York City FC (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "New York City FC vs. Columbus Crew: Live game updates, stats, play-by-play - Yahoo Sports",
     "published": "2026-12-21T02:55:09+00:00",
     "summary": "New York City FC vs. Columbus Crew: Live game updates, stats, play-by-play Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "New York City FC (ORACLE) v Inter Miami CF (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-21T02:43:40+00:00",
     "summary": "New York City FC (ORACLE) v Inter Miami CF (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Is Messi retired from Argentina? Yes, and he talked about it before Tevez's farewell match - Nacionale",
     "published": "2026-12-21T01:02:00+00:00",
     "summary": "Is Messi retired from Argentina? Yes, and he talked about it before Tevez's farewell match Nacionale"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami CF (HAYMAKER) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-21T00:45:35+00:00",
     "summary": "Inter Miami CF (HAYMAKER) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Lionel Messi assists his Inter Miami manager in Tevez farewell - ESPN",
     "published": "2026-12-21T00:23:48+00:00",
     "summary": "Lionel Messi assists his Inter Miami manager in Tevez farewell ESPN"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi assists his Inter Miami manager in Tevez farewell - ESPN",
     "published": "2026-12-21T00:23:48+00:00",
     "summary": "Lionel Messi assists his Inter Miami manager in Tevez farewell ESPN"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi’s Inter Miami land in Pot 1 for Concacaf Champions Cup draw: Who could they face in the first ... - World Soccer Talk",
     "published": "2026-12-20T23:44:56+00:00",
     "summary": "Lionel Messi’s Inter Miami land in Pot 1 for Concacaf Champions Cup draw: Who could they face in the first ... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "LA Galaxy (TROOPER) v Inter Miami CF (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T23:25:30+00:00",
     "summary": "LA Galaxy (TROOPER) v Inter Miami CF (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi opens up on life without Argentina after retirement: ‘That’s something I will always miss’ - World Soccer Talk",
     "published": "2026-12-20T23:19:58+00:00",
     "summary": "Lionel Messi opens up on life without Argentina after retirement: ‘That’s something I will always miss’ World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "New York City FC (NAVY) v Inter Miami CF (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-20T22:35:28+00:00",
     "summary": "New York City FC (NAVY) v Inter Miami CF (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Cristiano Ronaldo reaches fifth final with Al Nassr: How many has Lionel Messi played with Inter Miami? - World Soccer Talk",
     "published": "2026-12-20T21:24:34+00:00",
     "summary": "Cristiano Ronaldo reaches fifth final with Al Nassr: How many has Lionel Messi played with Inter Miami? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Toronto FC vs. Inter Miami CF: Live game updates, stats, play-by-play - Yahoo Sports",
     "published": "2026-12-20T20:40:36+00:00",
     "summary": "Toronto FC vs. Inter Miami CF: Live game updates, stats, play-by-play Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lionel Messi, Serena Williams, and Rafael Nadal – All the sports megastars at the Formula 1 Miami Grand Prix - Formula 1",
     "published": "2026-12-20T20:23:17+00:00",
     "summary": "Lionel Messi, Serena Williams, and Rafael Nadal – All the sports megastars at the Formula 1 Miami Grand Prix Formula 1"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Beckham Emerges as Potential Figurehead in Man Utd Takeover - BeritaJejaring.co.id",
     "published": "2026-12-20T17:42:00+00:00",
     "summary": "Beckham Emerges as Potential Figurehead in Man Utd Takeover BeritaJejaring.co.id"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi makes the podium of MLS’ best trash talkers, with Inter Miami teammate Rodrigo De Paul on top - World Soccer Talk",
     "published": "2026-12-20T17:41:29+00:00",
     "summary": "Lionel Messi makes the podium of MLS’ best trash talkers, with Inter Miami teammate Rodrigo De Paul on top World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Who is Diego Gómez? Brighton's Paraguayan midfielder scores twice in 4-0 win over Ipswich - Nacionale",
     "published": "2026-12-20T16:27:41+00:00",
     "summary": "Who is Diego Gómez? Brighton's Paraguayan midfielder scores twice in 4-0 win over Ipswich Nacionale"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "2026 Panini Flawless FIFA World Cup Soccer: Premium World Cup Chases - Sports Illustrated",
     "published": "2026-12-20T16:15:00+00:00",
     "summary": "2026 Panini Flawless FIFA World Cup Soccer: Premium World Cup Chases Sports Illustrated"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "December 21, 2026: Brooklyn vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-21T08:14:42+00:00",
     "summary": "December 21, 2026: Brooklyn vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "From rock bottom to a late turnaround: Deni Avdija lifts Portland - The Jerusalem Post",
     "published": "2026-12-21T07:25:07+00:00",
     "summary": "From rock bottom to a late turnaround: Deni Avdija lifts Portland The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "December 21, 2026: Brooklyn vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-21T07:14:30+00:00",
     "summary": "December 21, 2026: Brooklyn vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - KSDK",
     "published": "2026-12-21T04:48:21+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks KSDK"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - WUSA9",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks WUSA9"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - WLTX",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers Should Not Mistake Deni Avdija’s Lower Scoring for Lesser Impact - roundtable.io",
     "published": "2026-12-21T03:36:29+00:00",
     "summary": "Trail Blazers Should Not Mistake Deni Avdija’s Lower Scoring for Lesser Impact roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Nets 114-96 Vipers (Dec 20, 2026) Play-by-Play - ESPN",
     "published": "2026-12-21T00:02:44+00:00",
     "summary": "Nets 114-96 Vipers (Dec 20, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - Central Oregon Daily",
     "published": "2026-12-20T23:45:31+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija over Cooper Flagg a spicy and correct take by Paul Pierce - Rip City Project",
     "published": "2026-12-20T21:43:01+00:00",
     "summary": "Deni Avdija over Cooper Flagg a spicy and correct take by Paul Pierce Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Should I Trade Ben Saraf for Collin Murray-Boyles? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-20T03:04:07+00:00",
     "summary": "Should I Trade Ben Saraf for Collin Murray-Boyles? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija got himself 16/12/9 in win over CHA - NBC Sports",
     "published": "2026-12-20T02:56:49+00:00",
     "summary": "Deni Avdija got himself 16/12/9 in win over CHA NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Trail Blazers' Deni Avdija: Flirts with triple-double - CBS Sports",
     "published": "2026-12-20T02:54:26+00:00",
     "summary": "Trail Blazers' Deni Avdija: Flirts with triple-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija News: Flirts with triple-double - RotoWire",
     "published": "2026-12-20T02:54:26+00:00",
     "summary": "Deni Avdija News: Flirts with triple-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Toumani Camara's eight points in OT help Trail Blazers end Hornets' 4-game win streak, 119-108 - Bozeman Daily Chronicle",
     "published": "2026-12-20T02:00:37+00:00",
     "summary": "Toumani Camara's eight points in OT help Trail Blazers end Hornets' 4-game win streak, 119-108 Bozeman Daily Chronicle"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija scores and draws the foul, 12/19/2026 - Yahoo Sports",
     "published": "2026-12-20T01:47:27+00:00",
     "summary": "Deni Avdija scores and draws the foul, 12/19/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Portland Trail Blazers 119 - Charlotte Hornets 108: Final score, results, recap, box score, stats - Yahoo",
     "published": "2026-12-19T23:00:00+00:00",
     "summary": "Portland Trail Blazers 119 - Charlotte Hornets 108: Final score, results, recap, box score, stats Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Posts 16 Points in Trail Blazers' Win at Hornets on Saturday - knup.com",
     "published": "2026-12-19T08:00:00+00:00",
     "summary": "Deni Avdija Posts 16 Points in Trail Blazers' Win at Hornets on Saturday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Portland vs Charlotte: Points - Coinbase",
     "published": "2026-12-19T07:10:00+00:00",
     "summary": "Portland vs Charlotte: Points Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season - Haaretz",
     "published": "2026-12-19T02:57:00+00:00",
     "summary": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers 119-108 Hornets (19 Dec, 2026) Final Score - ESPN",
     "published": "2026-12-19T00:12:40+00:00",
     "summary": "Trail Blazers 119-108 Hornets (19 Dec, 2026) Final Score ESPN"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-18T23:03:25+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "5 Burning Questions as Blazers Visit Hornets - Sports Illustrated",
     "published": "2026-12-18T23:00:01+00:00",
     "summary": "5 Burning Questions as Blazers Visit Hornets Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings - Ynetnews",
     "published": "2026-12-18T20:14:30+00:00",
     "summary": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "3 Winners, 1 Loser in Blazers Win Over Pacers - Sports Illustrated",
     "published": "2026-12-18T17:00:01+00:00",
     "summary": "3 Winners, 1 Loser in Blazers Win Over Pacers Sports Illustrated"
    }
   ]
  }
 ]
}
</input>