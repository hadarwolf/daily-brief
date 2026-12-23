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
  "home": "Boston Celtics",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-24T00:30:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Brooklyn Nets",
  "away": "San Antonio Spurs",
  "kickoff_utc": "2026-12-24T00:30:00.000Z"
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
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-22T18:45:00Z",
     "home": "Braga",
     "away": "Acad. Viseu",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-22T20:45:00Z",
     "home": "Sporting CP",
     "away": "Estoril Praia",
     "status": "FINISHED",
     "score": "3-1"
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
    "home": "Washington Wizards",
    "away": "Toronto Raptors",
    "score": "109-102",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Detroit Pistons",
    "score": "117-127",
    "status": "Final"
   },
   {
    "home": "Golden State Warriors",
    "away": "Dallas Mavericks",
    "score": "118-128",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Atlanta Hawks",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-24T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-24T00:00:00Z"
   },
   {
    "home": "Washington Wizards",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-24T00:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-24T00:30:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-24T00:30:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-24T00:30:00Z"
   },
   {
    "home": "New York Knicks",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-24T00:30:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-24T00:30:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-24T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-24T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-24T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-24T02:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-24T03:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2026-12-24T03:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-24T03:30:00Z"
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
     "published": "2026-12-23T07:07:41+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#1",
     "title": "'What happened to us can happen today' - Man Utd's relegation warning",
     "published": "2026-12-23T06:57:24+00:00",
     "summary": "Sammy McIlroy, a veteran of Manchester United's 1973-74 relegation campaign, recalls what it was like to go down 53 years ago."
    },
    {
     "ref": "bbc_football#2",
     "title": "Ruiz leaves Brighton after only four months",
     "published": "2026-12-23T00:14:21+00:00",
     "summary": "Arturo Ruiz leaves his position as Brighton manager just four months after joining on the eve of the Women's Super League season."
    },
    {
     "ref": "bbc_football#3",
     "title": "Ruiz leaves Brighton after only four months",
     "published": "2026-12-23T00:14:21+00:00",
     "summary": "Arturo Ruiz leaves his position as Brighton manager just four months after joining on the eve of the Women's Super League season."
    },
    {
     "ref": "bbc_football#4",
     "title": "Arsenal and Palace last U21 sides to exit EFL Trophy",
     "published": "2026-12-22T21:29:19+00:00",
     "summary": "Arsenal and Crystal Palace are knocked out of the Jersey Mike's Trophy, meaning no Premier League under-21s sides remain in the competition."
    },
    {
     "ref": "bbc_football#5",
     "title": "Sunderland want Amad return - Wednesday's gossip",
     "published": "2026-12-22T21:18:22+00:00",
     "summary": "Sunderland want to re-sign Amad Diallo, Victor Osimhen is interested in joining Manchester United, Johan Manzambi is attracting clubs across Europe, plus more."
    },
    {
     "ref": "bbc_football#6",
     "title": "Ipswich close to appointing England assistant Barry",
     "published": "2026-12-22T20:19:51+00:00",
     "summary": "Ipswich Town are moving closer to appointing England assistant manager Anthony Barry as head coach."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man Utd consider move for England striker Toney",
     "published": "2026-12-22T19:46:42+00:00",
     "summary": "England striker Ivan Toney is one of the forwards Manchester United are looking at as they decide how to strengthen their squad in the January transfer window."
    },
    {
     "ref": "bbc_football#8",
     "title": "Kerr to rejoin Chelsea - just six months after leaving",
     "published": "2026-12-22T19:28:20+00:00",
     "summary": "Chelsea re-sign Australia striker Sam Kerr from Gotham FC on a three-and-a-half year deal - just six months after she left the club."
    },
    {
     "ref": "bbc_football#9",
     "title": "Kerr to rejoin Chelsea - just six months after leaving",
     "published": "2026-12-22T19:28:20+00:00",
     "summary": "Chelsea re-sign Australia striker Sam Kerr from Gotham FC on a three-and-a-half year deal - just six months after she left the club."
    },
    {
     "ref": "bbc_football#10",
     "title": "Six members of Maradona's medical team guilty of contributing to his death",
     "published": "2026-12-22T17:58:06+00:00",
     "summary": "Maradona died while recovering at home from brain surgery to remove a blood clot."
    },
    {
     "ref": "bbc_football#11",
     "title": "Bellingham takes nan as he is honoured by hometown",
     "published": "2026-12-22T17:29:46+00:00",
     "summary": "The England star receives the freedom of Dudley at the Black Country Living Museum."
    },
    {
     "ref": "bbc_football#12",
     "title": "Court upholds Rubiales conviction over World Cup kiss",
     "published": "2026-12-22T16:41:08+00:00",
     "summary": "Spain's Supreme Court upholds the conviction of former football federation president Luis Rubiales who was found guilty of sexually assaulting national team captain Jenni Hermoso."
    },
    {
     "ref": "bbc_football#13",
     "title": "Spain's Supreme Court upholds Luis Rubiales conviction over World Cup kiss",
     "published": "2026-12-22T16:41:08+00:00",
     "summary": "Rubiales was convicted for kissing captain Jenni Hermoso without her consent after the 2023 World Cup final."
    },
    {
     "ref": "bbc_football#14",
     "title": "Southampton fined £80K over 'inflammatory' behaviour in Boro match",
     "published": "2026-12-22T16:23:49+00:00",
     "summary": "Southampton's behaviour in last month's win over Middlesbrough is described as \"inflammatory\", with Saints fined £80,000 by the FA."
    },
    {
     "ref": "bbc_football#15",
     "title": "Rangers hit with ticket sanctions over fans' pyro use",
     "published": "2026-12-22T15:42:35+00:00",
     "summary": "Rangers' allocation at St Johnstone is reduced by 1,250 following the use of pyrotechnics by some of the Ibrox club's fans."
    },
    {
     "ref": "bbc_football#16",
     "title": "Rangers hit with ticket sanctions over fans' pyro use",
     "published": "2026-12-22T15:42:35+00:00",
     "summary": "Rangers' allocation at St Johnstone is reduced by 1,250 following the use of pyrotechnics by some of the Ibrox club's fans."
    },
    {
     "ref": "bbc_football#17",
     "title": "It's four years since a winter World Cup in Qatar - what will Saudi Arabia be like?",
     "published": "2026-12-22T15:33:06+00:00",
     "summary": "The 2022 World Cup was different to those that went before - but what can we expect in 2034?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Blackburn post loss of £15.8m despite player sales",
     "published": "2026-12-22T15:06:09+00:00",
     "summary": "Blackburn Rovers post a loss of £15.8m for the financial year ending March 31 despite a £9.1m profit on player sales."
    },
    {
     "ref": "bbc_football#19",
     "title": "Scotland forward Davidson to join Tottenham",
     "published": "2026-12-22T14:43:21+00:00",
     "summary": "Scotland forward Lauren Davidson will join Tottenham from Norwegian champions SK Brann in January."
    },
    {
     "ref": "bbc_football#20",
     "title": "Scotland forward Davidson to join Tottenham",
     "published": "2026-12-22T14:43:21+00:00",
     "summary": "Scotland forward Lauren Davidson will join Tottenham from Norwegian champions SK Brann in January."
    },
    {
     "ref": "bbc_football#21",
     "title": "Scotland forward Davidson to join Tottenham",
     "published": "2026-12-22T14:43:21+00:00",
     "summary": "Scotland forward Lauren Davidson will join Tottenham from Norwegian champions SK Brann in January."
    },
    {
     "ref": "bbc_football#22",
     "title": "Richarlison agrees to join Trabzonspor from Tottenham",
     "published": "2026-12-22T13:27:14+00:00",
     "summary": "Richarlison is set to join Trabzonspor from Tottenham after agreeing personal terms with the Turkish side."
    },
    {
     "ref": "bbc_football#23",
     "title": "Legia Warsaw fans sentenced over Villa clashes",
     "published": "2026-12-22T12:59:55+00:00",
     "summary": "The eight were given suspended prison terms over clashes in 2023 in Birmingham."
    },
    {
     "ref": "bbc_football#24",
     "title": "Imps lost £1.9m in League One title-winning season",
     "published": "2026-12-22T11:21:29+00:00",
     "summary": "Lincoln report that they made an operating loss of £1.9m in the season that they won the League One title."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Chicago Fire vs Inter Miami - beIN SPORTS",
     "published": "2026-12-23T08:11:26+00:00",
     "summary": "Chicago Fire vs Inter Miami beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Shall Lionel Messi Go Back to Barcelona? 39-YO Opens Up Upon His Plans with Inter Miami - MensXP",
     "published": "2026-12-23T06:13:17+00:00",
     "summary": "Shall Lionel Messi Go Back to Barcelona? 39-YO Opens Up Upon His Plans with Inter Miami MensXP"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "MLS Cup ratings dip in U.S., but Whitecaps' win drives big Canadian audience - Miami Herald",
     "published": "2026-12-23T05:25:06+00:00",
     "summary": "MLS Cup ratings dip in U.S., but Whitecaps' win drives big Canadian audience Miami Herald"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Messi and Inter Miami cause a sensation in the first round of the CONCACAF Champions Cup: Opponents hope to rake in big money. - Vietnam.vn",
     "published": "2026-12-23T04:13:55+00:00",
     "summary": "Messi and Inter Miami cause a sensation in the first round of the CONCACAF Champions Cup: Opponents hope to rake in big money. Vietnam.vn"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "New York City FC (GLORY) v Inter Miami CF (FORCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T02:18:31+00:00",
     "summary": "New York City FC (GLORY) v Inter Miami CF (FORCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "LA Galaxy (UNLEASHED) v Inter Miami CF (FORCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T02:06:30+00:00",
     "summary": "LA Galaxy (UNLEASHED) v Inter Miami CF (FORCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "MLS Cup averages nearly 1.3M viewers in U.S. and Canada, highest in 4 years - NBC New York",
     "published": "2026-12-23T01:52:58+00:00",
     "summary": "MLS Cup averages nearly 1.3M viewers in U.S. and Canada, highest in 4 years NBC New York"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Vancouver Lifts Their First MLS Cup with Müller: What’s Next for the League? - Soy Futbol",
     "published": "2026-12-23T00:25:07+00:00",
     "summary": "Vancouver Lifts Their First MLS Cup with Müller: What’s Next for the League? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (EXECUTIONER) v LA Galaxy (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T00:10:12+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v LA Galaxy (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Atlanta United (DANTE) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T00:10:11+00:00",
     "summary": "Atlanta United (DANTE) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "MLS Cup linear viewership dips on Fox, up big in Canada for Vancouver win - Yahoo Sports",
     "published": "2026-12-23T00:00:00+00:00",
     "summary": "MLS Cup linear viewership dips on Fox, up big in Canada for Vancouver win Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "💸How much does it cost to see Messi? Inter-River ticket prices - OneFootball",
     "published": "2026-12-22T23:36:26+00:00",
     "summary": "💸How much does it cost to see Messi? Inter-River ticket prices OneFootball"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "💸How much does it cost to see Messi? Inter-River ticket prices - Yahoo Sports",
     "published": "2026-12-22T23:33:00+00:00",
     "summary": "💸How much does it cost to see Messi? Inter-River ticket prices Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Whitecaps FC (CROWN) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T23:12:02+00:00",
     "summary": "Whitecaps FC (CROWN) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi’s Inter Miami get dates for Concacaf Champions Cup opener and possible Cruz Azul rematch - World Soccer Talk",
     "published": "2026-12-22T22:53:43+00:00",
     "summary": "Lionel Messi’s Inter Miami get dates for Concacaf Champions Cup opener and possible Cruz Azul rematch World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (EXECUTIONER) v Whitecaps FC (CROWN) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T21:33:57+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v Whitecaps FC (CROWN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi’s Barcelona Return Plans in Serious Doubt After Miami Admission - Sports Illustrated",
     "published": "2026-12-22T21:00:01+00:00",
     "summary": "Lionel Messi’s Barcelona Return Plans in Serious Doubt After Miami Admission Sports Illustrated"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami CF: Messi's free kick against Columbus named club's Goal of the Year - 懂球帝",
     "published": "2026-12-22T20:25:00+00:00",
     "summary": "Inter Miami CF: Messi's free kick against Columbus named club's Goal of the Year 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami and Messi set to lose a teammate - Diario AS",
     "published": "2026-12-22T18:46:47+00:00",
     "summary": "Inter Miami and Messi set to lose a teammate Diario AS"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi forced to rule out 2027 reunion with Neymar at Inter Miami - Bolavip US",
     "published": "2026-12-22T17:56:32+00:00",
     "summary": "Lionel Messi forced to rule out 2027 reunion with Neymar at Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Concachampions 2027: Could Messi’s Inter Miami Face Cruz Azul in Mexico City? - Soy Futbol",
     "published": "2026-12-22T17:25:56+00:00",
     "summary": "Concachampions 2027: Could Messi’s Inter Miami Face Cruz Azul in Mexico City? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi’s Inter Miami Will Play in Costa Rica in February - The Tico Times",
     "published": "2026-12-22T17:15:00+00:00",
     "summary": "Messi’s Inter Miami Will Play in Costa Rica in February The Tico Times"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Neymar officially ends possibility of 2027 reunion with Lionel Messi at Inter Miami - World Soccer Talk",
     "published": "2026-12-22T16:57:28+00:00",
     "summary": "Neymar officially ends possibility of 2027 reunion with Lionel Messi at Inter Miami World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami add three international talents to Messi's squad through 2027 SuperDraft - Soy Futbol",
     "published": "2026-12-22T16:51:51+00:00",
     "summary": "Inter Miami add three international talents to Messi's squad through 2027 SuperDraft Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi faces tough road to win elusive Concacaf Champions Cup with Inter Miami - Soy Futbol",
     "published": "2026-12-22T16:43:34+00:00",
     "summary": "Messi faces tough road to win elusive Concacaf Champions Cup with Inter Miami Soy Futbol"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "'His worst game of the season': Portland concerned over Avdija - The Jerusalem Post",
     "published": "2026-12-23T07:24:04+00:00",
     "summary": "'His worst game of the season': Portland concerned over Avdija The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "ESPN ranks Deni Avdija among the NBA’s most underpaid players - Ynetnews",
     "published": "2026-12-23T05:37:19+00:00",
     "summary": "ESPN ranks Deni Avdija among the NBA’s most underpaid players Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-23T03:15:52+00:00",
     "summary": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - kens5.com",
     "published": "2026-12-22T22:13:39+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles kens5.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - firstcoastnews.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles firstcoastnews.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - localmemphis.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles localmemphis.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Remains a Huge Value in the NBA - Blazer's Edge",
     "published": "2026-12-22T18:45:36+00:00",
     "summary": "Deni Avdija Remains a Huge Value in the NBA Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers - AOL.co.uk",
     "published": "2026-12-22T17:22:24+00:00",
     "summary": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Despite recent slump, Deni Avdija climbs in NBA player rankings - Israel National News",
     "published": "2026-12-22T16:19:00+00:00",
     "summary": "Despite recent slump, Deni Avdija climbs in NBA player rankings Israel National News"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - Central Oregon Daily",
     "published": "2026-12-22T15:59:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Nets' Ben Saraf: Summoned by Brooklyn - CBS Sports",
     "published": "2026-12-22T15:46:35+00:00",
     "summary": "Nets' Ben Saraf: Summoned by Brooklyn CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Ben Saraf News: Summoned by Brooklyn - RotoWire",
     "published": "2026-12-22T15:46:35+00:00",
     "summary": "Ben Saraf News: Summoned by Brooklyn RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija inefficient in loss Monday - FantasyPros",
     "published": "2026-12-22T14:58:48+00:00",
     "summary": "Deni Avdija inefficient in loss Monday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day - AOL.com",
     "published": "2026-12-22T14:25:59+00:00",
     "summary": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day - AOL.co.uk",
     "published": "2026-12-22T14:25:59+00:00",
     "summary": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Ben Saraf finding balance between aggressiveness and control on Long Island - NetsDaily",
     "published": "2026-12-22T13:21:55+00:00",
     "summary": "Ben Saraf finding balance between aggressiveness and control on Long Island NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Trail Blazers' Deni Avdija: Poor outing in defeat - CBS Sports",
     "published": "2026-12-22T12:09:31+00:00",
     "summary": "Trail Blazers' Deni Avdija: Poor outing in defeat CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija News: Poor outing in defeat - RotoWire",
     "published": "2026-12-22T12:09:31+00:00",
     "summary": "Deni Avdija News: Poor outing in defeat RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "The Trail Blazers’ Problem With Deni Avdija’s Performances - Last Word On Sports",
     "published": "2026-12-22T11:00:36+00:00",
     "summary": "The Trail Blazers’ Problem With Deni Avdija’s Performances Last Word On Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "How Deni Avdija turned Brooklyn into an Israeli home court - Ynetnews",
     "published": "2026-12-22T07:49:24+00:00",
     "summary": "How Deni Avdija turned Brooklyn into an Israeli home court Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-22T06:28:48+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija ascends for the slam! - NBA.com",
     "published": "2026-12-22T04:32:37+00:00",
     "summary": "Deni Avdija ascends for the slam! NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers - Nets Wire",
     "published": "2026-12-22T03:34:00+00:00",
     "summary": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija rises up and throws it down, 12/21/2026 - Yahoo Sports",
     "published": "2026-12-22T03:11:21+00:00",
     "summary": "Deni Avdija rises up and throws it down, 12/21/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets - ESPN",
     "published": "2026-12-22T02:54:00+00:00",
     "summary": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets ESPN"
    }
   ]
  }
 ]
}
</input>