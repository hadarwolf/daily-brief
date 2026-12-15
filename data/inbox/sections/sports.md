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
    "score": "131-123",
    "status": "4th Qtr"
   },
   {
    "home": "Houston Rockets",
    "away": "New York Knicks",
    "score": "79-92",
    "status": "4th Qtr"
   },
   {
    "home": "Phoenix Suns",
    "away": "Atlanta Hawks",
    "score": "73-65",
    "status": "3rd Qtr"
   },
   {
    "home": "Utah Jazz",
    "away": "Minnesota Timberwolves",
    "score": "59-69",
    "status": "3rd Qtr"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "New Orleans Pelicans",
    "score": "28-27",
    "status": "1st Qtr"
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
     "title": "De Zerbi's January dilemma as Tottenham striker problems laid bare",
     "published": "2026-12-14T23:43:46+00:00",
     "summary": "Tottenham have been linked with signing a striker and calls from fans to bolster the forward line are increasing."
    },
    {
     "ref": "bbc_football#1",
     "title": "PSG rival Arsenal for Nusa - Tuesday's gossip",
     "published": "2026-12-14T23:25:21+00:00",
     "summary": "Arsenal will face competition from Paris St-Germain for RB Leipzig's Antonio Nusa, while Victor Osimhen is keen to join Manchester United."
    },
    {
     "ref": "bbc_football#2",
     "title": "A 'weird' and 'chaotic' Premier League - low quality or harder than ever?",
     "published": "2026-12-14T23:10:23+00:00",
     "summary": "Taking away Premier League leaders Arsenal, England's top-flight has rarely been more unpredictable. But why?"
    },
    {
     "ref": "bbc_football#3",
     "title": "Two big mistakes cost Spurs in defeat by Hull - De Zerbi",
     "published": "2026-12-14T23:06:09+00:00",
     "summary": "Tottenham manager Roberto De Zerbi says \"two big mistakes\" gifted Hull a 2-0 Premier League win at the MKM Stadium."
    },
    {
     "ref": "bbc_football#4",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-14T23:05:20+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#5",
     "title": "Scottish Women's Football reported to Uefa over handling of bullying claims at club",
     "published": "2026-12-14T22:50:52+00:00",
     "summary": "The accusations relate to the actions of coaches at Gartcairn Women FC."
    },
    {
     "ref": "bbc_football#6",
     "title": "Scottish Women's Football reported to Uefa over handling of bullying claims at club",
     "published": "2026-12-14T22:50:52+00:00",
     "summary": "The accusations relate to the actions of coaches at Gartcairn Women FC."
    },
    {
     "ref": "bbc_football#7",
     "title": "Scottish Women's Football reported to Uefa over handling of bullying claims at club",
     "published": "2026-12-14T22:50:52+00:00",
     "summary": "The accusations relate to the actions of coaches at Gartcairn Women FC."
    },
    {
     "ref": "bbc_football#8",
     "title": "Hull punish Spurs' early errors to extend unbeaten run",
     "published": "2026-12-14T22:32:57+00:00",
     "summary": "Hull climb to sixth in the Premier League after capitalising on two first-half errors to beat Tottenham 2-0, extending their unbeaten run to five matches. Goalkeeper Antonin Kinsky's 10th-minute own goal was followed by an Oli McBurnie penalty after a Mohammed Kudus handball."
    },
    {
     "ref": "bbc_football#9",
     "title": "Hull punish Spurs' early errors to extend unbeaten run",
     "published": "2026-12-14T22:32:57+00:00",
     "summary": "Hull climb to sixth in the Premier League after capitalising on two first-half errors to beat Tottenham 2-0, extending their unbeaten run to five matches. Goalkeeper Antonin Kinsky's 10th-minute own goal was followed by an Oli McBurnie penalty after a Mohammed Kudus handball."
    },
    {
     "ref": "bbc_football#10",
     "title": "'Brain team & the professor' - how Hull City are defying the odds",
     "published": "2026-12-14T22:00:38+00:00",
     "summary": "After Hull City beat Tottenham to move sixth, BBC Sport looks at how the Tigers have defied the odds since winning promotion to the Premier League."
    },
    {
     "ref": "bbc_football#11",
     "title": "Charity renews calls for temporary concussion subs",
     "published": "2026-12-14T18:33:28+00:00",
     "summary": "Head injury charity Headway reiterates its call for football to introduce temporary concussion substitutes."
    },
    {
     "ref": "bbc_football#12",
     "title": "Champions League jeopardy - Women's Football Weekly podcast",
     "published": "2026-12-14T18:09:00+00:00",
     "summary": "Was WSL rivalry between Chelsea and London City Lionesses built up too soon?"
    },
    {
     "ref": "bbc_football#13",
     "title": "Champions League jeopardy - Women's Football Weekly podcast",
     "published": "2026-12-14T18:09:00+00:00",
     "summary": "Was WSL rivalry between Chelsea and London City Lionesses built up too soon?"
    },
    {
     "ref": "bbc_football#14",
     "title": "Rangers and Hibs face sanctions over use of flares",
     "published": "2026-12-14T15:02:39+00:00",
     "summary": "Fans of both clubs were warned not to use pyrotechnics ahead of the Premier Sports Cup final at Hampden."
    },
    {
     "ref": "bbc_football#15",
     "title": "Rangers and Hibs face pyro sanctions as SPFL aware of sectarian chants",
     "published": "2026-12-14T15:02:39+00:00",
     "summary": "Fans of both clubs were warned not to use pyrotechnics ahead of the Premier Sports Cup final at Hampden."
    },
    {
     "ref": "bbc_football#16",
     "title": "Rangers lose £14.7m despite profit on player sales",
     "published": "2026-12-14T13:55:11+00:00",
     "summary": "Rangers post a loss of £14.7m to the year ending in June - almost identical to the previous year - despite enjoying a £10.9m profit on player sales."
    },
    {
     "ref": "bbc_football#17",
     "title": "Rangers lose £14.7m despite profit on player sales",
     "published": "2026-12-14T13:55:11+00:00",
     "summary": "Rangers post a loss of £14.7m to the year ending in June - almost identical to the previous year - despite enjoying a £10.9m profit on player sales."
    },
    {
     "ref": "bbc_football#18",
     "title": "Rangers great Johnston, hero of Cup Winners' Cup final, dies aged 79",
     "published": "2026-12-14T13:07:47+00:00",
     "summary": "Former Rangers, West Bromwich Albion and Scotland forward Willie Johnston has died aged 79."
    },
    {
     "ref": "bbc_football#19",
     "title": "'A force of nature' - Rangers & Scotland winger Johnston dies",
     "published": "2026-12-14T13:07:47+00:00",
     "summary": "Former Rangers, West Bromwich Albion and Scotland forward Willie Johnston has died aged 79."
    },
    {
     "ref": "bbc_football#20",
     "title": "How Man Utd defence has got worse - and a dilemma for January",
     "published": "2026-12-14T13:07:01+00:00",
     "summary": "Manchester United can't stop conceding goals and it risks costing them their place in the Premier League."
    },
    {
     "ref": "bbc_football#21",
     "title": "Man City lawyer Pannick 'confident' as appeal begins",
     "published": "2026-12-14T12:46:18+00:00",
     "summary": "Manchester City's appeal against an independent commission's verdict that they breached Premier League financial rules begins in central London."
    },
    {
     "ref": "bbc_football#22",
     "title": "Ipswich rue 'harsh' red card after Women's FA Cup exit",
     "published": "2026-12-14T11:12:28+00:00",
     "summary": "Ipswich boss David Wright believes the \"special bond\" among his squad will enable them to bounce back quickly from a heartbreaking Women's FA Cup loss."
    },
    {
     "ref": "bbc_football#23",
     "title": "Is Johansson already in danger at Motherwell?",
     "published": "2026-12-14T09:15:36+00:00",
     "summary": "Problems at both ends of the pitch are making life difficult for Motherwell, with manager Alfred Johansson under increasing scrutiny, writes Amy Canavan."
    },
    {
     "ref": "bbc_football#24",
     "title": "The English coaches set to battle the Lionesses in Brazil",
     "published": "2026-12-14T08:00:26+00:00",
     "summary": "When the Lionesses head to the 2027 Women's World Cup next summer, there will be four Englishwomen hoping to beat them to the title."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF (FAITH) v Atlanta United (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T02:47:13+00:00",
     "summary": "Inter Miami CF (FAITH) v Atlanta United (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (FAITH) v LA Galaxy (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T01:48:49+00:00",
     "summary": "Inter Miami CF (FAITH) v LA Galaxy (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (FAITH) v New York City FC (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-15T01:22:45+00:00",
     "summary": "Inter Miami CF (FAITH) v New York City FC (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Midfielder Wilder Cartagena leaving Orlando City after 5 seasons - Orlando Sentinel",
     "published": "2026-12-15T00:31:36+00:00",
     "summary": "Midfielder Wilder Cartagena leaving Orlando City after 5 seasons Orlando Sentinel"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Atlanta United (SAINT) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T23:44:17+00:00",
     "summary": "Atlanta United (SAINT) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (FAITH) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T23:44:17+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (FAITH) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "New York City FC (MARS) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T23:26:11+00:00",
     "summary": "New York City FC (MARS) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (VIBE) v LA Galaxy (CROWN) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T22:54:04+00:00",
     "summary": "Inter Miami CF (VIBE) v LA Galaxy (CROWN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (VIBE) v Atlanta United (SAINT) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T22:27:56+00:00",
     "summary": "Inter Miami CF (VIBE) v Atlanta United (SAINT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (VIBE) v New York City FC (MARS) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T21:55:49+00:00",
     "summary": "Inter Miami CF (VIBE) v New York City FC (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner - The Rome News-Tribune",
     "published": "2026-12-14T21:00:13+00:00",
     "summary": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner The Rome News-Tribune"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner - The Killeen Daily Herald",
     "published": "2026-12-14T21:00:13+00:00",
     "summary": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner The Killeen Daily Herald"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner - Gwinnett Daily Post",
     "published": "2026-12-14T21:00:13+00:00",
     "summary": "Don Garber reflects on his time with MLS as he prepares to wrap up lengthy tenure as commissioner Gwinnett Daily Post"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (STORM) v Whitecaps FC (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T20:57:45+00:00",
     "summary": "Inter Miami CF (STORM) v Whitecaps FC (ODYSSEY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "LA Galaxy (CROWN) v Inter Miami CF (VIBE) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T20:57:43+00:00",
     "summary": "LA Galaxy (CROWN) v Inter Miami CF (VIBE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (STORM) v New York City FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T20:57:43+00:00",
     "summary": "Inter Miami CF (STORM) v New York City FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF to Host Season/Part Time Job Fair at Nu Stadium on Saturday, January 9 - Inter Miami CF",
     "published": "2026-12-14T20:04:32+00:00",
     "summary": "Inter Miami CF to Host Season/Part Time Job Fair at Nu Stadium on Saturday, January 9 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Garber’’s Last MLS Cup - Corsicana Daily Sun",
     "published": "2026-12-14T19:50:50+00:00",
     "summary": "Garber’’s Last MLS Cup Corsicana Daily Sun"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Whitecaps FC (ODYSSEY) v Inter Miami CF (STORM) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T19:29:39+00:00",
     "summary": "Whitecaps FC (ODYSSEY) v Inter Miami CF (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "New York City FC (RIVAL) v Inter Miami CF (STORM) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T19:01:38+00:00",
     "summary": "New York City FC (RIVAL) v Inter Miami CF (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami CF (STORM) v LA Galaxy (GHOST) Odds - FanDuel Sportsbook",
     "published": "2026-12-14T19:01:37+00:00",
     "summary": "Inter Miami CF (STORM) v LA Galaxy (GHOST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro - Press of Atlantic City",
     "published": "2026-12-14T18:25:34+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro Press of Atlantic City"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro - Wisconsin State Journal",
     "published": "2026-12-14T18:11:09+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro Wisconsin State Journal"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Lionel Messi gets clear path to Inter Miami all-time record in 2027 after Noah Allen’s Chicago Fire move - World Soccer Talk",
     "published": "2026-12-14T18:06:45+00:00",
     "summary": "Lionel Messi gets clear path to Inter Miami all-time record in 2027 after Noah Allen’s Chicago Fire move World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro - Channel 3000",
     "published": "2026-12-14T17:32:00+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) takes the field prior to the MLS match against the Columbus Crew at ScottsMiracle-Gro Channel 3000"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Rip City Wrap-Up: Trail Blazers drop three in a row, losing to Atlanta Hawks 121-114 - KATU",
     "published": "2026-12-14T19:57:02+00:00",
     "summary": "Rip City Wrap-Up: Trail Blazers drop three in a row, losing to Atlanta Hawks 121-114 KATU"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija has become Blazers' offensive engine despite his turnover problem - Rip City Project",
     "published": "2026-12-14T16:33:01+00:00",
     "summary": "Deni Avdija has become Blazers' offensive engine despite his turnover problem Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija named to NBA Cup All-Tournament Team - The Jerusalem Post",
     "published": "2026-12-14T16:20:00+00:00",
     "summary": "Deni Avdija named to NBA Cup All-Tournament Team The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija shines again, but Portland loses third in a row - The Jerusalem Post",
     "published": "2026-12-14T12:35:00+00:00",
     "summary": "Deni Avdija shines again, but Portland loses third in a row The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Avdija Makes NBA Cup All-Tournament Team - Blazer's Edge",
     "published": "2026-12-14T01:03:00+00:00",
     "summary": "Avdija Makes NBA Cup All-Tournament Team Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-13T20:51:40+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play - ESPN",
     "published": "2026-12-13T19:21:00+00:00",
     "summary": "Nets 107-103 905 (Dec 13, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 - Oregon Public Broadcasting - OPB",
     "published": "2026-12-13T15:49:06+00:00",
     "summary": "Hawks overcome a 16-point deficit to beat the Trail Blazers 121-114 Oregon Public Broadcasting - OPB"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija approaches triple-double in Saturday's loss - FantasyPros",
     "published": "2026-12-13T13:40:58+00:00",
     "summary": "Deni Avdija approaches triple-double in Saturday's loss FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more - HoopsHype",
     "published": "2026-12-13T13:32:00+00:00",
     "summary": "The NBA's biggest bargains: LeBron James, Deni Avdija, Cam Spencer and more HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T10:19:00+00:00",
     "summary": "Deni Avdija posts 25-11-8 as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija with the 3-pointer - NBA.com",
     "published": "2026-12-13T09:29:16+00:00",
     "summary": "Deni Avdija with the 3-pointer NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks - 懂球帝",
     "published": "2026-12-13T06:49:00+00:00",
     "summary": "Deni Avdija posts 25 points, 11 assists as Trail Blazers fall 121-114 to Hawks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Trail Blazers' Deni Avdija: Collects seventh double-double of season - CBS Sports",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Trail Blazers' Deni Avdija: Collects seventh double-double of season CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija News: Collects seventh double-double of season - RotoWire",
     "published": "2026-12-13T05:53:11+00:00",
     "summary": "Deni Avdija News: Collects seventh double-double of season RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija nails it from behind the arc - Yahoo Sports",
     "published": "2026-12-13T05:42:53+00:00",
     "summary": "Deni Avdija nails it from behind the arc Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija elevates for the big-time block - ESPN",
     "published": "2026-12-13T05:27:28+00:00",
     "summary": "Deni Avdija elevates for the big-time block ESPN"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-13T05:22:46+00:00",
     "summary": "Should I Trade Ben Saraf for Kyle Kuzma? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija gets the hoop and the harm - ESPN",
     "published": "2026-12-13T04:15:35+00:00",
     "summary": "Deni Avdija gets the hoop and the harm ESPN"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija nails the triple vs. Atlanta Hawks - ESPN",
     "published": "2026-12-13T03:45:55+00:00",
     "summary": "Deni Avdija nails the triple vs. Atlanta Hawks ESPN"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team - 懂球帝",
     "published": "2026-12-12T20:47:00+00:00",
     "summary": "Deni Avdija Named to Emirates NBA Cup 2026 All-Tournament Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim - ClutchPoints",
     "published": "2026-12-12T20:15:36+00:00",
     "summary": "Ex-star grabs attention with Blazers’ Deni Avdija-Cooper Flagg claim ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 - Sports Illustrated",
     "published": "2026-12-12T15:30:00+00:00",
     "summary": "Hawks vs. Trail Blazers Prediction, Odds and Best NBA Prop Bets for Saturday, Dec. 12 Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market - Robinhood",
     "published": "2026-12-12T14:05:15+00:00",
     "summary": "December 12, 2026: Portland vs Atlanta: Total Blocks Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-12T08:00:00+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    }
   ]
  }
 ]
}
</input>