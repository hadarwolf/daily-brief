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
  "away": "Dallas Mavericks",
  "kickoff_utc": "2026-12-17T00:30:00.000Z"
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
    "home": "Cleveland Cavaliers",
    "away": "San Antonio Spurs",
    "score": "113-117",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Denver Nuggets",
    "score": "111-120",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Boston Celtics",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-17T00:00:00Z"
   },
   {
    "home": "Charlotte Hornets",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-17T00:00:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-17T00:00:00Z"
   },
   {
    "home": "Indiana Pacers",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-17T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-17T00:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2026-12-17T00:30:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-17T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-17T01:00:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-17T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-17T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-17T01:00:00Z"
   },
   {
    "home": "Houston Rockets",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-17T01:30:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-17T02:30:00Z"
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
     "title": "Newcastle United announce plan to build new stadium",
     "published": "2026-12-16T13:03:29+00:00",
     "summary": "Newcastle United announce that building a new stadium is the club's \"preferred direction\" for the future."
    },
    {
     "ref": "bbc_football#1",
     "title": "'It still feels like the beginning' - Timber extends Arsenal deal",
     "published": "2026-12-16T12:18:16+00:00",
     "summary": "Defender Jurrien Timber sign a new long-term contract with Arsenal until 2031."
    },
    {
     "ref": "bbc_football#2",
     "title": "Everton to stage gigs at Hill Dickinson Stadium",
     "published": "2026-12-16T12:08:37+00:00",
     "summary": "Stadium shows and summer concerts are part of plans revealed by Everton FC."
    },
    {
     "ref": "bbc_football#3",
     "title": "'Nonsense' - clubs frustrated by potential Man City January transfers",
     "published": "2026-12-16T11:31:58+00:00",
     "summary": "Other Premier League clubs express frustration that Manchester City will be able to do business in this January transfer window."
    },
    {
     "ref": "bbc_football#4",
     "title": "No win in nine - can O'Neil save big-spending Ipswich?",
     "published": "2026-12-16T08:23:02+00:00",
     "summary": "Ipswich are 18th in the Premier League and winless in their past nine games - can boss Gary O'Neil turn things around?"
    },
    {
     "ref": "bbc_football#5",
     "title": "Elvis quits Dundee: Who could replace him?",
     "published": "2026-12-16T08:00:00+00:00",
     "summary": "Steven Pressley quits Dundee, but which Scottish Premiership boss is next?"
    },
    {
     "ref": "bbc_football#6",
     "title": "How Man Utd youngsters can help first-team situation",
     "published": "2026-12-16T07:52:48+00:00",
     "summary": "Manchester United U21s boss Adam Lawrence wants the club's youngsters to prove they are ready for a first-team chance."
    },
    {
     "ref": "bbc_football#7",
     "title": "Rangers midfielder Neil set for two months out - gossip",
     "published": "2026-12-16T07:45:30+00:00",
     "summary": "Rangers midfielder Dan Neil is set for a spell on the sidelines after his cup final injury, while Leeds United continue to track Celtic star Camilo Duran."
    },
    {
     "ref": "bbc_football#8",
     "title": "From Man Utd exit to a 'good moment' - what Amorim did next",
     "published": "2026-12-16T07:28:27+00:00",
     "summary": "Almost a year after being sacked by Manchester United, BBC Sport looks at the challenge Ruben Amorim faces reviving the fortunes of AC Milan."
    },
    {
     "ref": "bbc_football#9",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-16T06:44:05+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#10",
     "title": "Cherki's perfect response serves as reminder of magical talent",
     "published": "2026-12-15T23:20:06+00:00",
     "summary": "After a spell on the sidelines, Rayan Cherki showcased his talent as holders Manchester City swept Bradford City aside to reach the Carabao Cup semi-finals."
    },
    {
     "ref": "bbc_football#11",
     "title": "Liverpool eye Newcastle's Willock - Wednesday's gossip",
     "published": "2026-12-15T22:28:00+00:00",
     "summary": "Newcastle midfielder Joe Willock is on Liverpool's radar, Arsenal are told the asking price for RB Leipzig's Antonio Nusa, Spurs consider forward options, plus more."
    },
    {
     "ref": "bbc_football#12",
     "title": "West Ham co-owner Sullivan faces new sexual misconduct claims",
     "published": "2026-12-15T22:00:03+00:00",
     "summary": "The women accuse the billionaire businessman of sexual abuse and predatory behaviour - claims he denies."
    },
    {
     "ref": "bbc_football#13",
     "title": "Swansea City stronger after Matos exit - Gorringe",
     "published": "2026-12-15T21:57:54+00:00",
     "summary": "Swansea City chief executive Tom Gorringe believes the Championship club has emerged stronger from the departure of former head coach Vitor Matos"
    },
    {
     "ref": "bbc_football#14",
     "title": "Prince William criticises football finance regulations",
     "published": "2026-12-15T20:35:36+00:00",
     "summary": "The Prince of Wales criticises football's financial regulations, saying they are \"not fit for purpose\" for all clubs."
    },
    {
     "ref": "bbc_football#15",
     "title": "What now as Dundee search for eighth manager in eight years?",
     "published": "2026-12-15T17:39:54+00:00",
     "summary": "Where does Steven Pressley’s shock resignation leave Dundee as the Dens Park club begin their search for an eighth manager in eight years?"
    },
    {
     "ref": "bbc_football#16",
     "title": "What now as Dundee search for eighth manager in eight years?",
     "published": "2026-12-15T17:39:54+00:00",
     "summary": "Where does Steven Pressley’s shock resignation leave Dundee as the Dens Park club begin their search for an eighth manager in eight years?"
    },
    {
     "ref": "bbc_football#17",
     "title": "Why Liverpool and Iraola must restore Anfield fear factor",
     "published": "2026-12-15T16:58:53+00:00",
     "summary": "Liverpool have struggled at home this season but this week gives Andoni Iraola's side the chance to end the year at Anfield on a high."
    },
    {
     "ref": "bbc_football#18",
     "title": "QPR boss wants VAR in Championship for specific scenarios",
     "published": "2026-12-15T16:34:30+00:00",
     "summary": "QPR boss Julien Stephan says he would like video assistant referees used in Championship games for \"specific situations\"."
    },
    {
     "ref": "bbc_football#19",
     "title": "Is Man City appeal the beginning of the end or just the end of the beginning?",
     "published": "2026-12-15T14:48:37+00:00",
     "summary": "It is the story that seemingly has no definitive end point - but when will we finally find out what is going to happen to Man City?"
    },
    {
     "ref": "bbc_football#20",
     "title": "'Liability' Fernandes among those who should not be at Man Utd - Rooney",
     "published": "2026-12-15T12:55:52+00:00",
     "summary": "Former Manchester United forward Wayne Rooney says captain Bruno Fernandes, Marcus Rashford, Luke Shaw and Harry Maguire should not still be at the club."
    },
    {
     "ref": "bbc_football#21",
     "title": "Cushing leading candidate to become Arsenal head coach",
     "published": "2026-12-15T12:29:24+00:00",
     "summary": "Nick Cushing is the leading candidate to become Arsenal Women head coach."
    },
    {
     "ref": "bbc_football#22",
     "title": "Why McBurnie got yellow card for mask celebration - and Crooks didn't",
     "published": "2026-12-15T12:08:58+00:00",
     "summary": "Why striker Oli McBurnie was shown a yellow card for celebrating with a mask of Jamie O'Hara's face on it during Hull City's win over Tottenham."
    },
    {
     "ref": "bbc_football#23",
     "title": "Watch highlights of Pressley's final game as Dundee boss",
     "published": "2026-12-15T11:09:31+00:00",
     "summary": "Watch highlights from Kilmarnock's 3-1 win over Dundee on Saturday, in what turned out to be Steven Pressley's final game in charge of the Dens Park club."
    },
    {
     "ref": "bbc_football#24",
     "title": "Iraola wants month off for players to maximise performance",
     "published": "2026-12-15T10:46:04+00:00",
     "summary": "European governing bodies say players should have three consecutive weeks of protected off-season rest as part of a new deal agreed to improve player welfare."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami Begins Preparations for 2027 - beIN SPORTS",
     "published": "2026-12-16T12:53:07+00:00",
     "summary": "Inter Miami Begins Preparations for 2027 beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi wins historic third straight MLS MVP award with Inter Miami - Plataforma Media",
     "published": "2026-12-16T12:21:40+00:00",
     "summary": "Lionel Messi wins historic third straight MLS MVP award with Inter Miami Plataforma Media"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami forward Messi makes history as first 3-time MLS MVP - BusinessWorld",
     "published": "2026-12-16T11:09:02+00:00",
     "summary": "Inter Miami forward Messi makes history as first 3-time MLS MVP BusinessWorld"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Messi Wins MLS Most Valuable Player Award For Third Consecutive Season - Arise News",
     "published": "2026-12-16T10:43:12+00:00",
     "summary": "Messi Wins MLS Most Valuable Player Award For Third Consecutive Season Arise News"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Lionel Messi names biggest regret of 2026 season after breaking MLS record with MVP award landslide for Inter Miami - TNT Sports",
     "published": "2026-12-16T10:27:00+00:00",
     "summary": "Lionel Messi names biggest regret of 2026 season after breaking MLS record with MVP award landslide for Inter Miami TNT Sports"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami captain Messi wins record third MLS MVP award - TNT Sports",
     "published": "2026-12-16T10:26:00+00:00",
     "summary": "Inter Miami captain Messi wins record third MLS MVP award TNT Sports"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami 2027 roster: New signings, departures and Lionel Messi’s future - Diario AS",
     "published": "2026-12-16T10:05:57+00:00",
     "summary": "Inter Miami 2027 roster: New signings, departures and Lionel Messi’s future Diario AS"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi wins record 3rd straight MLS MVP and claims Golden Boot - Chosunbiz",
     "published": "2026-12-16T09:01:00+00:00",
     "summary": "Messi wins record 3rd straight MLS MVP and claims Golden Boot Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Messi wins MLS MVP award for third consecutive time - Realnews Magazine",
     "published": "2026-12-16T07:54:33+00:00",
     "summary": "Messi wins MLS MVP award for third consecutive time Realnews Magazine"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "LA Galaxy (GLORY) v Inter Miami CF (TIGER) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T06:00:25+00:00",
     "summary": "LA Galaxy (GLORY) v Inter Miami CF (TIGER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off - Columbia Missourian",
     "published": "2026-12-16T05:57:00+00:00",
     "summary": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off Columbia Missourian"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "New York City FC (INFERNO) v Inter Miami CF (TIGER) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T05:34:16+00:00",
     "summary": "New York City FC (INFERNO) v Inter Miami CF (TIGER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (TIGER) v LA Galaxy (GLORY) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T04:48:04+00:00",
     "summary": "Inter Miami CF (TIGER) v LA Galaxy (GLORY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (TIGER) v Atlanta United (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T04:48:04+00:00",
     "summary": "Inter Miami CF (TIGER) v Atlanta United (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF Academy U-14s Complete El Arbolito Cup in Austin, Texas - WebWire",
     "published": "2026-12-16T04:28:10+00:00",
     "summary": "Inter Miami CF Academy U-14s Complete El Arbolito Cup in Austin, Texas WebWire"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Messi wins MLS MVP for third straight year with 79.11% of the vote - 懂球帝",
     "published": "2026-12-16T03:48:00+00:00",
     "summary": "Messi wins MLS MVP for third straight year with 79.11% of the vote 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (TIGER) v New York City FC (INFERNO) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T03:37:48+00:00",
     "summary": "Inter Miami CF (TIGER) v New York City FC (INFERNO) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Atlanta United (UNLEASHED) v Inter Miami CF (TIGER) Odds - FanDuel Sportsbook",
     "published": "2026-12-16T02:51:37+00:00",
     "summary": "Atlanta United (UNLEASHED) v Inter Miami CF (TIGER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Messi's sons Thiago, Mateo and Ciro play for Inter Miami youth teams - 懂球帝",
     "published": "2026-12-16T02:47:00+00:00",
     "summary": "Messi's sons Thiago, Mateo and Ciro play for Inter Miami youth teams 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Messi named MLS’ most valuable player for third time - The Japan Times",
     "published": "2026-12-16T02:23:00+00:00",
     "summary": "Messi named MLS’ most valuable player for third time The Japan Times"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off - TribLIVE.com",
     "published": "2026-12-16T01:19:35+00:00",
     "summary": "Lionel Messi win MLS MVP award for 3rd consecutive year, the 1st player to pull that off TribLIVE.com"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi wins MLS MVP award for third consecutive year, a league first - The Korea Herald",
     "published": "2026-12-16T00:57:37+00:00",
     "summary": "Lionel Messi wins MLS MVP award for third consecutive year, a league first The Korea Herald"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Messi Becomes First MLS Player to Win MVP Three Consecutive Seasons - 조선일보",
     "published": "2026-12-16T00:48:06+00:00",
     "summary": "Messi Becomes First MLS Player to Win MVP Three Consecutive Seasons 조선일보"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Lionel Messi could leave Inter Miami for one last chapter in Argentina as Newell’s Old Boys’ plan emerges - World Soccer Talk",
     "published": "2026-12-15T23:39:55+00:00",
     "summary": "Lionel Messi could leave Inter Miami for one last chapter in Argentina as Newell’s Old Boys’ plan emerges World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF (CROWN) v New York City FC (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T22:58:24+00:00",
     "summary": "Inter Miami CF (CROWN) v New York City FC (EDEN) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija Scores 25 in Trail Blazers' Loss to Nuggets on Tuesday - knup.com",
     "published": "2026-12-16T11:14:33+00:00",
     "summary": "Deni Avdija Scores 25 in Trail Blazers' Loss to Nuggets on Tuesday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Nuggets 120 - Trail Blazers 111 (12/15/2026): Jokić Drops 30 Points In Win - knup.com",
     "published": "2026-12-16T11:14:32+00:00",
     "summary": "Nuggets 120 - Trail Blazers 111 (12/15/2026): Jokić Drops 30 Points In Win knup.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "NUGGETS at TRAIL BLAZERS | FULL GAME HIGHLIGHTS | December 15, 2026 - FOX Sports",
     "published": "2026-12-16T11:12:48+00:00",
     "summary": "NUGGETS at TRAIL BLAZERS | FULL GAME HIGHLIGHTS | December 15, 2026 FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija scores team-high 25 points vs. DEN - NBC Sports",
     "published": "2026-12-16T08:32:07+00:00",
     "summary": "Deni Avdija scores team-high 25 points vs. DEN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija Scores 25 Points In Loss To Nuggets - FanDuel",
     "published": "2026-12-16T08:30:37+00:00",
     "summary": "Deni Avdija Scores 25 Points In Loss To Nuggets FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "NBA: Nikola Jokic goes for 30 points as Nuggets extend Blazers' skid - GMA Network",
     "published": "2026-12-16T07:58:16+00:00",
     "summary": "NBA: Nikola Jokic goes for 30 points as Nuggets extend Blazers' skid GMA Network"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "The Denver Nuggets pull away with fourth-quarter execution - NBA.com",
     "published": "2026-12-16T07:58:12+00:00",
     "summary": "The Denver Nuggets pull away with fourth-quarter execution NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Highlights From Deni Avdija 25-Point Game - NBA.com",
     "published": "2026-12-16T07:54:39+00:00",
     "summary": "Highlights From Deni Avdija 25-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Blazers Fall to Nuggets in Physical, High Emotion Game - roundtable.io",
     "published": "2026-12-16T07:22:51+00:00",
     "summary": "Blazers Fall to Nuggets in Physical, High Emotion Game roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Trail Blazers' Deni Avdija: Takes 19 free-throw attempts in loss - CBS Sports",
     "published": "2026-12-16T07:19:15+00:00",
     "summary": "Trail Blazers' Deni Avdija: Takes 19 free-throw attempts in loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija News: Takes 19 free-throw attempts in loss - RotoWire",
     "published": "2026-12-16T07:19:15+00:00",
     "summary": "Deni Avdija News: Takes 19 free-throw attempts in loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Nikola Jokic scores 30 points before getting ejected from Nuggets' 120-111 win over Trail Blazers - FOX Sports",
     "published": "2026-12-16T07:13:45+00:00",
     "summary": "Nikola Jokic scores 30 points before getting ejected from Nuggets' 120-111 win over Trail Blazers FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Ja Morant Highlights (21 Points, 7 Rebounds) | Dec. 15, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-16T07:13:31+00:00",
     "summary": "Ja Morant Highlights (21 Points, 7 Rebounds) | Dec. 15, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-16T06:25:43+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers Expand Deni Avdija’s Offensive Role After Career Season - gadget.qoo10.co.id",
     "published": "2026-12-16T05:12:36+00:00",
     "summary": "Trail Blazers Expand Deni Avdija’s Offensive Role After Career Season gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Trail Blazers Expand Deni Avdija Role After Career Season - Demokratis.co.id",
     "published": "2026-12-16T05:11:40+00:00",
     "summary": "Trail Blazers Expand Deni Avdija Role After Career Season Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Live: Blazers Look to Snap Recent Losing Streak vs. Jokic, Nuggets - Sports Illustrated",
     "published": "2026-12-16T03:02:43+00:00",
     "summary": "Live: Blazers Look to Snap Recent Losing Streak vs. Jokic, Nuggets Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Nuggets vs. Trail Blazers Best NBA Player Prop Bets, Predictions & Odds for Dec. 15 - Hard Rock Bet",
     "published": "2026-12-15T23:00:00+00:00",
     "summary": "Nuggets vs. Trail Blazers Best NBA Player Prop Bets, Predictions & Odds for Dec. 15 Hard Rock Bet"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers vs. Pacers - Live Score - December 17, 2026 - FOX Sports",
     "published": "2026-12-15T21:31:34+00:00",
     "summary": "Trail Blazers vs. Pacers - Live Score - December 17, 2026 FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Nuggets Gain Advantage Over Trail Blazers With Lopsided Injury Report - Sports Illustrated",
     "published": "2026-12-15T20:15:58+00:00",
     "summary": "Nuggets Gain Advantage Over Trail Blazers With Lopsided Injury Report Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "How & Where to Watch Nuggets vs. Trail Blazers (Dec. 15) - NBC TV",
     "published": "2026-12-15T17:16:58+00:00",
     "summary": "How & Where to Watch Nuggets vs. Trail Blazers (Dec. 15) NBC TV"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Help Deni Avdija earn another NBA All-Star selection | Here's how to vote - Ynetnews",
     "published": "2026-12-15T16:54:01+00:00",
     "summary": "Help Deni Avdija earn another NBA All-Star selection | Here's how to vote Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Nets 123-112 Blue Coats (19 Nov, 2026) Play-by-Play - ESPN",
     "published": "2026-12-15T16:41:13+00:00",
     "summary": "Nets 123-112 Blue Coats (19 Nov, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Best NBA Prop Bets Today (Predictions for Stephon Castle, Deni Avdija and Donovan Clingan on Tuesday) - Sports Illustrated",
     "published": "2026-12-15T16:18:26+00:00",
     "summary": "Best NBA Prop Bets Today (Predictions for Stephon Castle, Deni Avdija and Donovan Clingan on Tuesday) Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Peter’s Points: NBA Best Bets Today (Predictions, Prop Bets for Spurs vs. Cavs, Deni Avdija vs. Nuggets) - Sports Illustrated",
     "published": "2026-12-15T16:08:44+00:00",
     "summary": "Peter’s Points: NBA Best Bets Today (Predictions, Prop Bets for Spurs vs. Cavs, Deni Avdija vs. Nuggets) Sports Illustrated"
    }
   ]
  }
 ]
}
</input>