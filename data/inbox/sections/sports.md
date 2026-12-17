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
  "home": "Indiana Pacers",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-18T00:00:00.000Z"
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
   "yesterday": [],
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
    "home": "Boston Celtics",
    "away": "Washington Wizards",
    "score": "119-114",
    "status": "Final"
   },
   {
    "home": "Charlotte Hornets",
    "away": "LA Clippers",
    "score": "109-86",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Phoenix Suns",
    "score": "108-120",
    "status": "Final"
   },
   {
    "home": "Indiana Pacers",
    "away": "Golden State Warriors",
    "score": "129-106",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Cleveland Cavaliers",
    "score": "112-130",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Dallas Mavericks",
    "score": "118-124",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "San Antonio Spurs",
    "score": "93-106",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Utah Jazz",
    "score": "131-96",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Miami Heat",
    "score": "113-106",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "New York Knicks",
    "score": "113-114",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Sacramento Kings",
    "score": "113-102",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "Milwaukee Bucks",
    "score": "122-111",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Los Angeles Lakers",
    "score": "118-121",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Indiana Pacers",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-18T00:00:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2026-12-18T00:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-12-18T02:00:00Z"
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
     "title": "The Spurs player who returned four months after brain surgery",
     "published": "2026-12-17T07:59:07+00:00",
     "summary": "Lenna Gunning-Williams had major surgery to remove part of her skull - but recovered within four months to play for Tottenham."
    },
    {
     "ref": "bbc_football#1",
     "title": "The Spurs player who returned four months after brain surgery",
     "published": "2026-12-17T07:59:07+00:00",
     "summary": "Lenna Gunning-Williams had major surgery to remove part of her skull - but recovered within four months to play for Tottenham."
    },
    {
     "ref": "bbc_football#2",
     "title": "Tahirovic 'rejected Old Firm' to join Genk - gossip",
     "published": "2026-12-17T07:32:19+00:00",
     "summary": "Genk's Benjamin Tahirovic says he turned down Celtic and Rangers this summer, while the Ibrox club are linked with Lech Poznan's Terry Yegbe."
    },
    {
     "ref": "bbc_football#3",
     "title": "Can Palmer salvage his season with Chelsea?",
     "published": "2026-12-17T07:13:29+00:00",
     "summary": "Can Chelsea's Cole Palmer salvage his disappointing season after showing signs of a return to form, asks chief football writer Phil McNulty?"
    },
    {
     "ref": "bbc_football#4",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-17T06:28:04+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#5",
     "title": "'We moved our Christmas do' - now Cod Army aim to spoil Everton's party",
     "published": "2026-12-17T06:24:11+00:00",
     "summary": "Fleetwood have never reached the Carabao Cup quarter-finals before."
    },
    {
     "ref": "bbc_football#6",
     "title": "Why Arsenal & Man City enter play-offs without fear",
     "published": "2026-12-17T00:20:59+00:00",
     "summary": "Manchester City and Arsenal will have expected better campaigns in the Women's Champions League, but they will go into the knockout play-offs confident of progressing further."
    },
    {
     "ref": "bbc_football#7",
     "title": "Why Arsenal & Man City enter play-offs without fear",
     "published": "2026-12-17T00:20:59+00:00",
     "summary": "Manchester City and Arsenal will have expected better campaigns in the Women's Champions League, but they will go into the knockout play-offs confident of progressing further."
    },
    {
     "ref": "bbc_football#8",
     "title": "'Special' Nyoni impresses as youngsters bring excitement back to Anfield",
     "published": "2026-12-16T23:56:54+00:00",
     "summary": "Teenager Trey Nyoni's breakout season continues as he scores a special individual goal to put Liverpool into the EFL Cup semi-finals."
    },
    {
     "ref": "bbc_football#9",
     "title": "Man Utd target Schlotterbeck move - Thursday's gossip",
     "published": "2026-12-16T23:24:15+00:00",
     "summary": "Manchester United targeting move for Borussia Dortmund defender Nico Schlotterbeck, Arsenal yet to start contract talks with Kai Havertz and Martin Odegaard, plus more."
    },
    {
     "ref": "bbc_football#10",
     "title": "Vrancken demands 'top level' as Hearts enter defining four days",
     "published": "2026-12-16T19:54:15+00:00",
     "summary": "Wouter Vrancken urges Hearts to deliver their best performance of the season in their must-win Conference League decider against Pafos as they enter a potentially season-defining four-day spell."
    },
    {
     "ref": "bbc_football#11",
     "title": "Vrancken demands 'top level' as Hearts enter defining four days",
     "published": "2026-12-16T19:54:15+00:00",
     "summary": "Wouter Vrancken urges Hearts to deliver their best performance of the season in their must-win Conference League decider against Pafos as they enter a potentially season-defining four-day spell."
    },
    {
     "ref": "bbc_football#12",
     "title": "'Nonsense' - clubs frustrated by potential Man City January transfers",
     "published": "2026-12-16T19:05:54+00:00",
     "summary": "Other Premier League clubs express frustration that Manchester City will be able to do business in this January transfer window."
    },
    {
     "ref": "bbc_football#13",
     "title": "Watford owner Pozzo in talks to sell Championship club",
     "published": "2026-12-16T17:59:05+00:00",
     "summary": "Watford owner Gino Pozzo is in advanced talks over a takeover that would see his family's 14-year ownership come to an end."
    },
    {
     "ref": "bbc_football#14",
     "title": "'Injustice' and safety behind Senegal's Afcon final walk-off - Thiaw",
     "published": "2026-12-16T17:57:44+00:00",
     "summary": "Former Senegal boss Pape Thiaw says a sense of \"injustice\" and safety concerns for his players were the reasons he called his side off the pitch in the Afcon 2025 final."
    },
    {
     "ref": "bbc_football#15",
     "title": "Clubs set to agree £220m Scottish Premiership TV rights deal",
     "published": "2026-12-16T17:52:08+00:00",
     "summary": "Clubs could agree to the proposed six-year agreement with Sky Sports and Premier Sports in the coming days."
    },
    {
     "ref": "bbc_football#16",
     "title": "Clubs set to agree £220m Scottish Premiership TV rights deal",
     "published": "2026-12-16T17:52:08+00:00",
     "summary": "Clubs could agree to the proposed six-year agreement with Sky Sports and Premier Sports in the coming days."
    },
    {
     "ref": "bbc_football#17",
     "title": "Arsenal agree deal to appoint Cushing as manager",
     "published": "2026-12-16T17:22:44+00:00",
     "summary": "Arsenal have agreed a deal to appoint Denver Summit boss Nick Cushing as their new manager."
    },
    {
     "ref": "bbc_football#18",
     "title": "Does being bottom of Premiership at Christmas mean you're doomed?",
     "published": "2026-12-16T16:40:52+00:00",
     "summary": "Three quarters of the Scottish Premiership are in the fight for Europe and the one to avoid relegation. But how do they stand as Christmas looms?"
    },
    {
     "ref": "bbc_football#19",
     "title": "Fifa to revamp Peace Prize after Trump controversy",
     "published": "2026-12-16T16:06:39+00:00",
     "summary": "The Fifa Peace Prize will not be awarded this year and it is to be reimagined after being controversially given to US President Donald Trump 12 months ago."
    },
    {
     "ref": "bbc_football#20",
     "title": "O'Neill cited by SFA over criticism of referee in Hearts defeat",
     "published": "2026-12-16T16:05:17+00:00",
     "summary": "Celtic manager Martin O'Neill faces a potential touchline ban after being cited by the Scottish FA for comments he made following his side's Scottish Premiership defeat at Hearts last month."
    },
    {
     "ref": "bbc_football#21",
     "title": "O'Neill cited by SFA over criticism of referee in Hearts defeat",
     "published": "2026-12-16T16:05:17+00:00",
     "summary": "Celtic manager Martin O'Neill faces a potential touchline ban after being cited by the Scottish FA for comments he made following his side's Scottish Premiership defeat at Hearts last month."
    },
    {
     "ref": "bbc_football#22",
     "title": "Dundee won't rush finding Pressley's successor - Longwell",
     "published": "2026-12-16T15:54:07+00:00",
     "summary": "Dundee interim boss David Longwell says it could take weeks to appoint Steven Pressley's successor and confirms he will be involved in the search for a new head coach."
    },
    {
     "ref": "bbc_football#23",
     "title": "Dundee won't rush finding Pressley's successor - Longwell",
     "published": "2026-12-16T15:54:07+00:00",
     "summary": "Dundee interim boss David Longwell says it could take weeks to appoint Steven Pressley's successor and confirms he will be involved in the search for a new head coach."
    },
    {
     "ref": "bbc_football#24",
     "title": "Arsenal won title despite most injuries in Europe",
     "published": "2026-12-16T15:00:09+00:00",
     "summary": "Arsenal won the Premier League title last season despite having more injuries than any other team in Europe's top-five leagues."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Luis Suárez drops a hint about his Inter Miami future - Diario AS",
     "published": "2026-12-17T07:54:34+00:00",
     "summary": "Luis Suárez drops a hint about his Inter Miami future Diario AS"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (DANTE) v LA Galaxy (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T06:01:34+00:00",
     "summary": "Inter Miami CF (DANTE) v LA Galaxy (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi has 'two or three years' left as Cristiano Ronaldo rivalry drives 'two animals' - The National",
     "published": "2026-12-17T05:19:15+00:00",
     "summary": "Lionel Messi has 'two or three years' left as Cristiano Ronaldo rivalry drives 'two animals' The National"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T05:03:21+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T04:05:10+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T03:06:53+00:00",
     "summary": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (DANTE) v New York City FC (GRIMACE) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T03:06:53+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (GRIMACE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi claims third straight MVP - China.org.cn",
     "published": "2026-12-17T02:49:26+00:00",
     "summary": "Messi claims third straight MVP China.org.cn"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "LA Galaxy (ADEPT) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T02:08:39+00:00",
     "summary": "LA Galaxy (ADEPT) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (RIVAL) v Atlanta United (GHOST) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T02:08:39+00:00",
     "summary": "Inter Miami CF (RIVAL) v Atlanta United (GHOST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "New York City FC (NAVY) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T01:28:26+00:00",
     "summary": "New York City FC (NAVY) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami CF vs. Nashville SC - Live Score - March 06, 2027 - FOX Sports",
     "published": "2026-12-17T01:11:16+00:00",
     "summary": "Inter Miami CF vs. Nashville SC - Live Score - March 06, 2027 FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Whitecaps FC (RESISTANCE) v Inter Miami CF (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T00:12:05+00:00",
     "summary": "Whitecaps FC (RESISTANCE) v Inter Miami CF (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (THREAT) v New York City FC (MARS) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T23:07:37+00:00",
     "summary": "Inter Miami CF (THREAT) v New York City FC (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (THREAT) v Whitecaps FC (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T23:07:35+00:00",
     "summary": "Inter Miami CF (THREAT) v Whitecaps FC (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Suárez: I'm not ready to retire and will continue playing alongside Lionel Messi - AllFootball",
     "published": "2026-12-16T22:21:14+00:00",
     "summary": "Suárez: I'm not ready to retire and will continue playing alongside Lionel Messi AllFootball"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (THREAT) v Atlanta United (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T22:09:19+00:00",
     "summary": "Inter Miami CF (THREAT) v Atlanta United (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "New York City FC (MARS) v Inter Miami CF (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T21:21:08+00:00",
     "summary": "New York City FC (MARS) v Inter Miami CF (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF: Top Academy Moments in 2026 - Inter Miami CF",
     "published": "2026-12-16T20:39:06+00:00",
     "summary": "Inter Miami CF: Top Academy Moments in 2026 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami CF vs. D.C. United - Live Score - March 31, 2027 - FOX Sports",
     "published": "2026-12-16T19:53:27+00:00",
     "summary": "Inter Miami CF vs. D.C. United - Live Score - March 31, 2027 FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Deck the Halls in Pink & Black: Give the Gift of Inter Miami this Holiday Season - Inter Miami CF",
     "published": "2026-12-16T19:18:04+00:00",
     "summary": "Deck the Halls in Pink & Black: Give the Gift of Inter Miami this Holiday Season Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi Becomes First MLS Player to Win MVP Three Straight Years - 조선일보",
     "published": "2026-12-16T19:00:28+00:00",
     "summary": "Messi Becomes First MLS Player to Win MVP Three Straight Years 조선일보"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Luis Suárez addresses retiring alongside Lionel Messi with Inter Miami star’s future uncertain - Yahoo Sports",
     "published": "2026-12-16T18:56:58+00:00",
     "summary": "Luis Suárez addresses retiring alongside Lionel Messi with Inter Miami star’s future uncertain Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Luis Suarez rules out plan to retire alongside Lionel Messi while suggesting 2027 return - Bolavip US",
     "published": "2026-12-16T18:45:33+00:00",
     "summary": "Luis Suarez rules out plan to retire alongside Lionel Messi while suggesting 2027 return Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Where Inter Miami’s 2027 Roster Stands With Luis Suárez Still in Talks - Full Access Magazine",
     "published": "2026-12-16T17:17:49+00:00",
     "summary": "Where Inter Miami’s 2027 Roster Stands With Luis Suárez Still in Talks Full Access Magazine"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija Prop Picks & Prediction - 12/17/26 - Picks and Parlays",
     "published": "2026-12-17T06:52:00+00:00",
     "summary": "Deni Avdija Prop Picks & Prediction - 12/17/26 Picks and Parlays"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Portland Trail Blazers at Denver Nuggets - NBA Game Summary - Nov 02, 2026 - USA Today",
     "published": "2026-12-17T05:45:37+00:00",
     "summary": "Portland Trail Blazers at Denver Nuggets - NBA Game Summary - Nov 02, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-17T02:43:59+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Nets 128-117 Knicks (Dec 16, 2026) Play-by-Play - ESPN",
     "published": "2026-12-17T00:08:59+00:00",
     "summary": "Nets 128-117 Knicks (Dec 16, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija scores team-high 25 points vs. DEN - NBC Sports",
     "published": "2026-12-16T19:05:08+00:00",
     "summary": "Deni Avdija scores team-high 25 points vs. DEN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers vs. Pacers - Live Score - December 17, 2026 - FOX Sports",
     "published": "2026-12-16T17:55:24+00:00",
     "summary": "Trail Blazers vs. Pacers - Live Score - December 17, 2026 FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija scores 25 in Tuesday's loss - NewsBreak: Local News & Alerts",
     "published": "2026-12-16T16:27:24+00:00",
     "summary": "Deni Avdija scores 25 in Tuesday's loss NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija scores 25 in Tuesday's loss - FantasyPros",
     "published": "2026-12-16T15:29:41+00:00",
     "summary": "Deni Avdija scores 25 in Tuesday's loss FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Why James Wiseman is worth a little more to the Knicks every day - New York Daily News",
     "published": "2026-12-16T14:27:14+00:00",
     "summary": "Why James Wiseman is worth a little more to the Knicks every day New York Daily News"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija Scores 25 in Trail Blazers' Loss to Nuggets on Tuesday - knup.com",
     "published": "2026-12-16T11:14:33+00:00",
     "summary": "Deni Avdija Scores 25 in Trail Blazers' Loss to Nuggets on Tuesday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Nuggets 120 - Trail Blazers 111 (12/15/2026): Jokić Drops 30 Points In Win - knup.com",
     "published": "2026-12-16T11:14:32+00:00",
     "summary": "Nuggets 120 - Trail Blazers 111 (12/15/2026): Jokić Drops 30 Points In Win knup.com"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija Scores 25 Points In Loss To Nuggets - FanDuel",
     "published": "2026-12-16T08:30:37+00:00",
     "summary": "Deni Avdija Scores 25 Points In Loss To Nuggets FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "The Denver Nuggets pull away with fourth-quarter execution - NBA.com",
     "published": "2026-12-16T07:58:12+00:00",
     "summary": "The Denver Nuggets pull away with fourth-quarter execution NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Highlights From Deni Avdija 25-Point Game - NBA.com",
     "published": "2026-12-16T07:54:39+00:00",
     "summary": "Highlights From Deni Avdija 25-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Game Highlights: Portland Trail Blazers 111, Denver Nuggets 120 | Dec. 15, 2026 - NBA.com",
     "published": "2026-12-16T07:27:29+00:00",
     "summary": "Game Highlights: Portland Trail Blazers 111, Denver Nuggets 120 | Dec. 15, 2026 NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Blazers Fall to Nuggets in Physical, High Emotion Game - roundtable.io",
     "published": "2026-12-16T07:22:51+00:00",
     "summary": "Blazers Fall to Nuggets in Physical, High Emotion Game roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Nikola Jokic scores 30 points before getting ejected from Nuggets' 120-111 win over Trail Blazers - WRAL",
     "published": "2026-12-16T07:22:30+00:00",
     "summary": "Nikola Jokic scores 30 points before getting ejected from Nuggets' 120-111 win over Trail Blazers WRAL"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers' Deni Avdija: Takes 19 free-throw attempts in loss - CBS Sports",
     "published": "2026-12-16T07:19:15+00:00",
     "summary": "Trail Blazers' Deni Avdija: Takes 19 free-throw attempts in loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija News: Puts up 19 free-throw attempts in loss - RotoWire",
     "published": "2026-12-16T07:19:15+00:00",
     "summary": "Deni Avdija News: Puts up 19 free-throw attempts in loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Nikola Jokic goes for 30 points as Nuggets extend Blazers' skid - Wichita Eagle",
     "published": "2026-12-16T07:17:00+00:00",
     "summary": "Nikola Jokic goes for 30 points as Nuggets extend Blazers' skid Wichita Eagle"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers Expand Deni Avdija’s Offensive Role After Career Season - gadget.qoo10.co.id",
     "published": "2026-12-16T05:12:36+00:00",
     "summary": "Trail Blazers Expand Deni Avdija’s Offensive Role After Career Season gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers Expand Deni Avdija Role After Career Season - Demokratis.co.id",
     "published": "2026-12-16T05:11:40+00:00",
     "summary": "Trail Blazers Expand Deni Avdija Role After Career Season Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Live: Blazers Look to Snap Recent Losing Streak vs. Jokic, Nuggets - Sports Illustrated",
     "published": "2026-12-16T03:02:43+00:00",
     "summary": "Live: Blazers Look to Snap Recent Losing Streak vs. Jokic, Nuggets Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Nuggets vs. Trail Blazers Best NBA Player Prop Bets, Predictions & Odds for Dec. 15 - Hard Rock Bet",
     "published": "2026-12-15T23:00:00+00:00",
     "summary": "Nuggets vs. Trail Blazers Best NBA Player Prop Bets, Predictions & Odds for Dec. 15 Hard Rock Bet"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Nuggets Gain Advantage Over Trail Blazers With Lopsided Injury Report - Sports Illustrated",
     "published": "2026-12-15T20:15:58+00:00",
     "summary": "Nuggets Gain Advantage Over Trail Blazers With Lopsided Injury Report Sports Illustrated"
    }
   ]
  }
 ]
}
</input>