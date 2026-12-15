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
  "home": "Portland Trail Blazers",
  "away": "Denver Nuggets",
  "kickoff_utc": "2026-12-16T04:00:00.000Z"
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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-14T17:30:00Z",
     "home": "Atalanta",
     "away": "Genoa",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-14T19:45:00Z",
     "home": "Juventus",
     "away": "Monza",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-14T20:00:00Z",
     "home": "Hull City",
     "away": "Tottenham",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-14T20:00:00Z",
     "home": "Espanyol",
     "away": "Celta",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-14T20:15:00Z",
     "home": "SL Benfica",
     "away": "Braga",
     "status": "FINISHED",
     "score": "3-2"
    }
   ],
   "today": [],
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
     "team": "Hull City",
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
    "home": "Charlotte Hornets",
    "away": "Toronto Raptors",
    "score": "110-99",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Brooklyn Nets",
    "score": "106-108",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Philadelphia 76ers",
    "score": "133-101",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Washington Wizards",
    "score": "134-103",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Miami Heat",
    "score": "120-125",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Milwaukee Bucks",
    "score": "119-104",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Golden State Warriors",
    "score": "135-129",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "New York Knicks",
    "score": "107-113",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Atlanta Hawks",
    "score": "124-106",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Minnesota Timberwolves",
    "score": "115-119",
    "status": "Final"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "New Orleans Pelicans",
    "score": "111-103",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Cleveland Cavaliers",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-16T01:00:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-16T04:00:00Z"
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
     "title": "Prince William criticises football finance regulations",
     "published": "2026-12-15T20:35:36+00:00",
     "summary": "The Prince of Wales criticises football's financial regulations, saying they are \"not fit for purpose\" for all clubs."
    },
    {
     "ref": "bbc_football#1",
     "title": "What now as Dundee search for eighth manager in eight years?",
     "published": "2026-12-15T17:39:54+00:00",
     "summary": "Where does Steven Pressley’s shock resignation leave Dundee as the Dens Park club begin their search for an eighth manager in eight years?"
    },
    {
     "ref": "bbc_football#2",
     "title": "What now as Dundee search for eighth manager in eight years?",
     "published": "2026-12-15T17:39:54+00:00",
     "summary": "Where does Steven Pressley’s shock resignation leave Dundee as the Dens Park club begin their search for an eighth manager in eight years?"
    },
    {
     "ref": "bbc_football#3",
     "title": "Why Liverpool and Iraola must restore Anfield fear factor",
     "published": "2026-12-15T16:58:53+00:00",
     "summary": "Liverpool have struggled at home this season but this week gives Andoni Iraola's side the chance to end the year at Anfield on a high."
    },
    {
     "ref": "bbc_football#4",
     "title": "QPR boss wants VAR in Championship for specific scenarios",
     "published": "2026-12-15T16:34:30+00:00",
     "summary": "QPR boss Julien Stephan says he would like video assistant referees used in Championship games for \"specific situations\"."
    },
    {
     "ref": "bbc_football#5",
     "title": "Is Man City appeal the beginning of the end or just the end of the beginning?",
     "published": "2026-12-15T14:48:37+00:00",
     "summary": "It is the story that seemingly has no definitive end point - but when will we finally find out what is going to happen to Man City?"
    },
    {
     "ref": "bbc_football#6",
     "title": "The clubs that have never been relegated from Premier League",
     "published": "2026-12-15T14:04:06+00:00",
     "summary": "BBC Sport's Ask Me Anything team looks at which clubs have never been relegated from the Premier League."
    },
    {
     "ref": "bbc_football#7",
     "title": "'Liability' Fernandes among those who should not be at Man Utd - Rooney",
     "published": "2026-12-15T12:55:52+00:00",
     "summary": "Former Manchester United forward Wayne Rooney says captain Bruno Fernandes, Marcus Rashford, Luke Shaw and Harry Maguire should not still be at the club."
    },
    {
     "ref": "bbc_football#8",
     "title": "Cushing leading candidate to become Arsenal head coach",
     "published": "2026-12-15T12:29:24+00:00",
     "summary": "Nick Cushing is the leading candidate to become Arsenal Women head coach."
    },
    {
     "ref": "bbc_football#9",
     "title": "Cushing leading candidate to become Arsenal head coach",
     "published": "2026-12-15T12:29:24+00:00",
     "summary": "Nick Cushing is the leading candidate to become Arsenal Women head coach."
    },
    {
     "ref": "bbc_football#10",
     "title": "Why McBurnie got yellow card for mask celebration - and Crooks didn't",
     "published": "2026-12-15T12:08:58+00:00",
     "summary": "Why striker Oli McBurnie was shown a yellow card for celebrating with a mask of Jamie O'Hara's face on it during Hull City's win over Tottenham."
    },
    {
     "ref": "bbc_football#11",
     "title": "Watch highlights of Pressley's final game as Dundee boss",
     "published": "2026-12-15T11:09:31+00:00",
     "summary": "Watch highlights from Kilmarnock's 3-1 win over Dundee on Saturday, in what turned out to be Steven Pressley's final game in charge of the Dens Park club."
    },
    {
     "ref": "bbc_football#12",
     "title": "Iraola wants month off for players to maximise performance",
     "published": "2026-12-15T10:46:04+00:00",
     "summary": "European governing bodies say players should have three consecutive weeks of protected off-season rest as part of a new deal agreed to improve player welfare."
    },
    {
     "ref": "bbc_football#13",
     "title": "'Different voice required' as Pressley resigns as Dundee boss",
     "published": "2026-12-15T10:14:09+00:00",
     "summary": "Steven Pressley resigns as Dundee head coach with immediate effect, saying a \"different voice, fresh energy and a new perspective are required\"."
    },
    {
     "ref": "bbc_football#14",
     "title": "Which Premier League players are close to yellow-card suspensions?",
     "published": "2026-12-15T09:19:45+00:00",
     "summary": "A total of 26 players are at risk of a one-match ban in the 2026-27 Premier League."
    },
    {
     "ref": "bbc_football#15",
     "title": "The Irishman thriving in Norway after leaving Liverpool",
     "published": "2026-12-15T07:51:12+00:00",
     "summary": "Trent Kone-Doherty speaks to BBC Sport about leaving Liverpool, his move to Norway and his ambitions to play for the Republic of Ireland."
    },
    {
     "ref": "bbc_football#16",
     "title": "Celtic-linked Chiakha could make January move - gossip",
     "published": "2026-12-15T07:29:45+00:00",
     "summary": "Celtic target Amin Chiakha could leave Rosenborg in January, while Odin Thiago Holm is returning to Parkhead after an underwhelming loan spell."
    },
    {
     "ref": "bbc_football#17",
     "title": "'A lot of confusion' - why isn't Earps starting for London City?",
     "published": "2026-12-15T07:16:16+00:00",
     "summary": "Mary Earps sat on the bench as London City goalkeeper Elene Lete struggled at the weekend - so why isn't the ex-England number one starting?"
    },
    {
     "ref": "bbc_football#18",
     "title": "'A lot of confusion' - why isn't Earps starting for London City?",
     "published": "2026-12-15T07:16:16+00:00",
     "summary": "Mary Earps sat on the bench as London City goalkeeper Elene Lete struggled at the weekend - so why isn't the ex-England number one starting?"
    },
    {
     "ref": "bbc_football#19",
     "title": "The weird and wonderful phenomenon of 'positionless' players",
     "published": "2026-12-15T07:03:21+00:00",
     "summary": "BBC Sport aims to highlight the weird and wonderful phenomenon of 'positionless' players and the thinking behind this approach."
    },
    {
     "ref": "bbc_football#20",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-15T06:34:04+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#21",
     "title": "De Zerbi's January dilemma as Tottenham striker problems laid bare",
     "published": "2026-12-14T23:43:46+00:00",
     "summary": "Tottenham have been linked with signing a striker and calls from fans to bolster the forward line are increasing."
    },
    {
     "ref": "bbc_football#22",
     "title": "PSG rival Arsenal for Nusa - Tuesday's gossip",
     "published": "2026-12-14T23:25:21+00:00",
     "summary": "Arsenal will face competition from Paris St-Germain for RB Leipzig's Antonio Nusa, while Victor Osimhen is keen to join Manchester United."
    },
    {
     "ref": "bbc_football#23",
     "title": "Hull's winning streak is longest in Premier League - and sums up its unpredictability",
     "published": "2026-12-14T23:10:23+00:00",
     "summary": "Taking away Premier League leaders Arsenal, England's top flight has rarely been more unpredictable. But why?"
    },
    {
     "ref": "bbc_football#24",
     "title": "Two big mistakes cost Spurs in defeat by Hull - De Zerbi",
     "published": "2026-12-14T23:06:09+00:00",
     "summary": "Tottenham manager Roberto De Zerbi says \"two big mistakes\" gifted Hull a 2-0 Premier League win at the MKM Stadium."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi’s Inter Miami teammate voted MLS’ most underrated player, as European interest reportedly grows - World Soccer Talk",
     "published": "2026-12-15T21:40:51+00:00",
     "summary": "Lionel Messi’s Inter Miami teammate voted MLS’ most underrated player, as European interest reportedly grows World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (THREAT) v Inter Miami CF (SAINT) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T20:49:39+00:00",
     "summary": "New York City FC (THREAT) v Inter Miami CF (SAINT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi makes MLS history with third consecutive MVP award - Olympics",
     "published": "2026-12-15T20:39:00+00:00",
     "summary": "Lionel Messi makes MLS history with third consecutive MVP award Olympics"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lionel Messi named MLS Most Valuable Player for third time - The Straits Times",
     "published": "2026-12-15T20:28:00+00:00",
     "summary": "Lionel Messi named MLS Most Valuable Player for third time The Straits Times"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Lionel Messi makes history: Named MLS MVP for the third year running - https://www.transfermarkt.us/",
     "published": "2026-12-15T20:07:56+00:00",
     "summary": "Lionel Messi makes history: Named MLS MVP for the third year running https://www.transfermarkt.us/"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (SAINT) v Whitecaps FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T20:03:23+00:00",
     "summary": "Inter Miami CF (SAINT) v Whitecaps FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "SOCCER-MLS/ - Tulsa World",
     "published": "2026-12-15T19:51:58+00:00",
     "summary": "SOCCER-MLS/ Tulsa World"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Atlanta United (STORM) v Inter Miami CF (SAINT) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T19:51:22+00:00",
     "summary": "Atlanta United (STORM) v Inter Miami CF (SAINT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "The Rondo: Lionel Messi makes history with third straight MVP - but has the Inter Miami star done enough to be crowned MLS's GOAT? - Goal.com",
     "published": "2026-12-15T19:28:35+00:00",
     "summary": "The Rondo: Lionel Messi makes history with third straight MVP - but has the Inter Miami star done enough to be crowned MLS's GOAT? Goal.com"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Bittersweet joy and a defiant message: what did Messi say after winning MLS MVP? - شبكة تواصل الإخبارية",
     "published": "2026-12-15T19:22:57+00:00",
     "summary": "Bittersweet joy and a defiant message: what did Messi say after winning MLS MVP? شبكة تواصل الإخبارية"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Messi wins 2026 MLS MVP, first player to claim award three times - 懂球帝",
     "published": "2026-12-15T19:18:00+00:00",
     "summary": "Messi wins 2026 MLS MVP, first player to claim award three times 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "SOCCER-MLS/ - Press of Atlantic City",
     "published": "2026-12-15T19:14:59+00:00",
     "summary": "SOCCER-MLS/ Press of Atlantic City"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "SOCCER-MLS/ - The Missoulian",
     "published": "2026-12-15T18:58:31+00:00",
     "summary": "SOCCER-MLS/ The Missoulian"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Whitecaps FC (RIVAL) v Inter Miami CF (SAINT) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T18:52:48+00:00",
     "summary": "Whitecaps FC (RIVAL) v Inter Miami CF (SAINT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (SAINT) v New York City FC (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T18:52:45+00:00",
     "summary": "Inter Miami CF (SAINT) v New York City FC (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "SOCCER-MLS/ - Winston-Salem Journal",
     "published": "2026-12-15T18:48:08+00:00",
     "summary": "SOCCER-MLS/ Winston-Salem Journal"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Messi named MLS Most Valuable Player for third time - Yahoo Sports",
     "published": "2026-12-15T18:41:41+00:00",
     "summary": "Messi named MLS Most Valuable Player for third time Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi Named 2026 MLS MVP - beIN SPORTS",
     "published": "2026-12-15T18:14:47+00:00",
     "summary": "Lionel Messi Named 2026 MLS MVP beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off - Oskaloosa Herald",
     "published": "2026-12-15T18:11:15+00:00",
     "summary": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off Oskaloosa Herald"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Another record for Messi! Inter Miami star wins historic third MLS MVP - Diario AS",
     "published": "2026-12-15T17:57:24+00:00",
     "summary": "Another record for Messi! Inter Miami star wins historic third MLS MVP Diario AS"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi Wins Third Straight MLS MVP Award With Inter Miami - Peradaban.id",
     "published": "2026-12-15T17:47:00+00:00",
     "summary": "Messi Wins Third Straight MLS MVP Award With Inter Miami Peradaban.id"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi shows fierce mentality in MLS award speech as Argentine calls out 'inconsistency' - Yahoo Sports",
     "published": "2026-12-15T17:41:48+00:00",
     "summary": "Lionel Messi shows fierce mentality in MLS award speech as Argentine calls out 'inconsistency' Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off - Spectrum News",
     "published": "2026-12-15T17:40:00+00:00",
     "summary": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off Spectrum News"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami CF Forward Lionel Messi Voted 2026 Landon Donovan MLS MVP - MLSsoccer.com",
     "published": "2026-12-15T17:25:01+00:00",
     "summary": "Inter Miami CF Forward Lionel Messi Voted 2026 Landon Donovan MLS MVP MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro - crossroadstoday.com",
     "published": "2026-12-15T17:05:26+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro crossroadstoday.com"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Help Deni Avdija earn another NBA All-Star selection | Here's how to vote - Ynetnews",
     "published": "2026-12-15T16:54:01+00:00",
     "summary": "Help Deni Avdija earn another NBA All-Star selection | Here's how to vote Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Best NBA Prop Bets Today (Predictions for Stephon Castle, Deni Avdija and Donovan Clingan on Tuesday) - شبكة تواصل الإخبارية",
     "published": "2026-12-15T16:22:06+00:00",
     "summary": "Best NBA Prop Bets Today (Predictions for Stephon Castle, Deni Avdija and Donovan Clingan on Tuesday) شبكة تواصل الإخبارية"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Peter’s Points: NBA Best Bets Today (Predictions, Prop Bets for Spurs vs. Cavs, Deni Avdija vs. Nuggets) - Sports Illustrated",
     "published": "2026-12-15T16:08:44+00:00",
     "summary": "Peter’s Points: NBA Best Bets Today (Predictions, Prop Bets for Spurs vs. Cavs, Deni Avdija vs. Nuggets) Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-15T15:44:37+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Owe Deni Avdija More Than Another Compliment - roundtable.io",
     "published": "2026-12-15T13:07:57+00:00",
     "summary": "Trail Blazers Owe Deni Avdija More Than Another Compliment roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "\"He's showing me he's an All-Star\" – Paul Pierce explains why he wouldn't trade Paolo Banchero or Cooper Flagg for Deni Avdija - Basketball Network",
     "published": "2026-12-15T11:53:00+00:00",
     "summary": "\"He's showing me he's an All-Star\" – Paul Pierce explains why he wouldn't trade Paolo Banchero or Cooper Flagg for Deni Avdija Basketball Network"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "December 15, 2026: Portland vs Denver: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-15T09:57:02+00:00",
     "summary": "December 15, 2026: Portland vs Denver: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers Get Encouraging News About Damian Lillard's Return - roundtable.io",
     "published": "2026-12-14T21:20:30+00:00",
     "summary": "Trail Blazers Get Encouraging News About Damian Lillard's Return roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija has become Blazers' offensive engine despite his turnover problem - Rip City Project",
     "published": "2026-12-14T16:33:01+00:00",
     "summary": "Deni Avdija has become Blazers' offensive engine despite his turnover problem Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija named to NBA Cup All-Tournament Team - The Jerusalem Post",
     "published": "2026-12-14T16:20:00+00:00",
     "summary": "Deni Avdija named to NBA Cup All-Tournament Team The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija shines again, but Portland loses third in a row - The Jerusalem Post",
     "published": "2026-12-14T12:35:00+00:00",
     "summary": "Deni Avdija shines again, but Portland loses third in a row The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Avdija Makes NBA Cup All-Tournament Team - Blazer's Edge",
     "published": "2026-12-14T01:03:00+00:00",
     "summary": "Avdija Makes NBA Cup All-Tournament Team Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play - ESPN",
     "published": "2026-12-13T19:21:00+00:00",
     "summary": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 - Oregon Public Broadcasting - OPB",
     "published": "2026-12-13T15:49:06+00:00",
     "summary": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 Oregon Public Broadcasting - OPB"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija approaches triple-double in Saturday's loss - FantasyPros",
     "published": "2026-12-13T13:40:58+00:00",
     "summary": "Deni Avdija approaches triple-double in Saturday's loss FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more - HoopsHype",
     "published": "2026-12-13T13:32:00+00:00",
     "summary": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T10:19:00+00:00",
     "summary": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija with the 3-pointer - NBA.com",
     "published": "2026-12-13T09:29:16+00:00",
     "summary": "Deni Avdija with the 3-pointer NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T06:49:00+00:00",
     "summary": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Portland Trail Blazers Suffer Third Consecutive Loss Against Atlanta Hawks - roundtable.io",
     "published": "2026-12-13T06:24:21+00:00",
     "summary": "Portland Trail Blazers Suffer Third Consecutive Loss Against Atlanta Hawks roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija scores game-high 25 points vs. Hawks - NBC Sports",
     "published": "2026-12-13T05:58:00+00:00",
     "summary": "Deni Avdija scores game-high 25 points vs. Hawks NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers' Deni Avdija: Collects seventh double-double of season - CBS Sports",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Trail Blazers' Deni Avdija: Collects seventh double-double of season CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija News: Collects seventh double-double of season - RotoWire",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Deni Avdija News: Collects seventh double-double of season RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija nails it from behind the arc - Yahoo Sports",
     "published": "2026-12-13T05:42:53+00:00",
     "summary": "Deni Avdija nails it from behind the arc Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija elevates for the big-time block - ESPN",
     "published": "2026-12-13T05:27:28+00:00",
     "summary": "Deni Avdija elevates for the big-time block ESPN"
    }
   ]
  }
 ]
}
</input>