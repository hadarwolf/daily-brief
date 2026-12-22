Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- No favorite team plays today.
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
     "kickoff_utc": "2026-12-21T18:45:00Z",
     "home": "Rio Ave",
     "away": "SL Benfica",
     "status": "FINISHED",
     "score": "2-5"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-21T20:00:00Z",
     "home": "Athletic",
     "away": "Real Betis",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-21T20:00:00Z",
     "home": "Chelsea",
     "away": "Aston Villa",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-21T20:45:00Z",
     "home": "Famalicão",
     "away": "Porto",
     "status": "FINISHED",
     "score": "3-4"
    }
   ],
   "today": [
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-22T18:45:00Z",
     "home": "Braga",
     "away": "Acad. Viseu",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-22T20:45:00Z",
     "home": "Sporting CP",
     "away": "Estoril Praia",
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
    "home": "Charlotte Hornets",
    "away": "Philadelphia 76ers",
    "score": "107-96",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "New York Knicks",
    "score": "107-100",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Sacramento Kings",
    "score": "136-103",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Portland Trail Blazers",
    "score": "112-95",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Chicago Bulls",
    "score": "128-122",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Phoenix Suns",
    "score": "113-119",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Memphis Grizzlies",
    "score": "90-102",
    "status": "Final"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Milwaukee Bucks",
    "score": "118-103",
    "status": "Final"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Indiana Pacers",
    "score": "109-108",
    "status": "Final"
   },
   {
    "home": "LA Clippers",
    "away": "Denver Nuggets",
    "score": "88-126",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Washington Wizards",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-23T00:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-23T01:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2026-12-23T03:30:00Z"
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
     "title": "Neymar extends contract with Santos",
     "published": "2026-12-22T08:34:53+00:00",
     "summary": "Neymar ends speculation about his future by signing a new contract until December 2027 with Brazilian club Santos."
    },
    {
     "ref": "bbc_football#1",
     "title": "Rangers rule out Raskin sale in January - gossip",
     "published": "2026-12-22T08:04:15+00:00",
     "summary": "Rangers to keep star who was close to summer exit as former Aberdeen boss prepares to return to management..."
    },
    {
     "ref": "bbc_football#2",
     "title": "Rooney to star in new BBC football quiz show",
     "published": "2026-12-22T08:00:07+00:00",
     "summary": "Former England and Manchester United captain Wayne Rooney is to feature in a new BBC football quiz show called Can You Beat Wayne Rooney?"
    },
    {
     "ref": "bbc_football#3",
     "title": "Podcast: Unsung Heroes to Superstars - the 2026 awards",
     "published": "2026-12-22T08:00:00+00:00",
     "summary": "Who deserves an award? Celebrating the best of Scotland's lower league legends in 2026."
    },
    {
     "ref": "bbc_football#4",
     "title": "The teenager capped by three countries and tipped to replace Kane",
     "published": "2026-12-22T07:31:03+00:00",
     "summary": "Thomas Tuchel must find a long-term replacement for England striker Harry Kane. The solution could be an 18-year-old playing in France who has already represented Portugal and Venezuela."
    },
    {
     "ref": "bbc_football#5",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-22T07:18:25+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#6",
     "title": "Alysson outshines Estevao as Villa's £10m Brazilian find impresses again",
     "published": "2026-12-22T00:07:19+00:00",
     "summary": "A young, talented Brazilian winger was expected to make the headlines when Chelsea took on Aston Villa - and that's what happened, but not in the way many at Stamford Bridge would have hoped."
    },
    {
     "ref": "bbc_football#7",
     "title": "One rushed and one overturned - Aston Villa's red-card chaos",
     "published": "2026-12-22T00:06:14+00:00",
     "summary": "They had one red card overturned - but were Aston Villa still unlucky to finish Monday's 2-0 win at Chelsea with 10 men?"
    },
    {
     "ref": "bbc_football#8",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-21T23:59:48+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#9",
     "title": "'Resilient' and 'cool' - Emery praises Villa spirit after Chelsea win",
     "published": "2026-12-21T23:30:04+00:00",
     "summary": "Premier League: Chelsea 0-2 Aston Villa - Unai Emery interview"
    },
    {
     "ref": "bbc_football#10",
     "title": "'We could have done better' - Alonso on Chelsea defeat to Villa",
     "published": "2026-12-21T23:11:28+00:00",
     "summary": "Chelsea manager Xabi Alonso believes his side \"could have done better\" in their 2-0 loss to Aston Villa, after second-half goals from Danny Welbeck and Joao Pedro were both ruled out for offside against Unai Emery's ten-man team."
    },
    {
     "ref": "bbc_football#11",
     "title": "Alysson double helps 10-man Villa beat Chelsea to extend unbeaten run",
     "published": "2026-12-21T22:52:40+00:00",
     "summary": "Alysson scores twice as 10-man Aston Villa extend their unbeaten run to 12 Premier League games with victory over Chelsea in a dramatic match at Stamford Bridge."
    },
    {
     "ref": "bbc_football#12",
     "title": "Football Daily",
     "published": "2026-12-21T21:12:00+00:00",
     "summary": "Are United improving or were Arsenal just bad? And does bottom at Christmas matter?"
    },
    {
     "ref": "bbc_football#13",
     "title": "Man City appeal hearing concludes with outcome expected in January",
     "published": "2026-12-21T21:09:37+00:00",
     "summary": "Manchester City's appeal hearing against an independent commission's verdict that they breached Premier League financial rules concludes, with the outcome expected by the end of January."
    },
    {
     "ref": "bbc_football#14",
     "title": "Man Utd want Espanyol's Fernandez - Tuesday's gossip",
     "published": "2026-12-21T20:47:06+00:00",
     "summary": "Manchester United are interested in Espanyol striker Roberto Fernandez, Liverpool will not sell Rio Ngumoha and Arsenal want Danish midfielder Victor Froholdt."
    },
    {
     "ref": "bbc_football#15",
     "title": "Burnley under transfer embargo for late accounts",
     "published": "2026-12-21T19:03:41+00:00",
     "summary": "Burnley are placed under a transfer embargo for filing their annual accounts late."
    },
    {
     "ref": "bbc_football#16",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-21T18:34:00+00:00",
     "summary": "Why did Arsenal spend £850k to make Nick Cushing their new head coach?"
    },
    {
     "ref": "bbc_football#17",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-21T18:34:00+00:00",
     "summary": "Why did Arsenal spend £850k to make Nick Cushing their new head coach?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Swansea agree fee for winger Ronald's Mexico move",
     "published": "2026-12-21T18:02:51+00:00",
     "summary": "The Brazilian bids farewell on social media to Swansea City ahead of move to Mexican side Club Necaxa."
    },
    {
     "ref": "bbc_football#19",
     "title": "Watch: Partick, County & Clyde stay top of SPFL divisions",
     "published": "2026-12-21T15:18:02+00:00",
     "summary": "Watch the best of the action from the weekend's action in the Scottish Championship, League 1 and League 2."
    },
    {
     "ref": "bbc_football#20",
     "title": "Watch: Partick, County & Clyde stay top of SPFL divisions",
     "published": "2026-12-21T15:18:02+00:00",
     "summary": "Watch the best of the action from the weekend's action in the Scottish Championship, League 1 and League 2."
    },
    {
     "ref": "bbc_football#21",
     "title": "No doubt Celtic still need McGregor, says Jackson",
     "published": "2026-12-21T15:06:43+00:00",
     "summary": "Celtic still need captain Callum McGregor, says former player Darren Jackson."
    },
    {
     "ref": "bbc_football#22",
     "title": "No doubt Celtic still need McGregor, says Jackson",
     "published": "2026-12-21T15:06:43+00:00",
     "summary": "Celtic still need captain Callum McGregor, says former player Darren Jackson."
    },
    {
     "ref": "bbc_football#23",
     "title": "Martinez confirmed as new USA manager",
     "published": "2026-12-21T14:52:15+00:00",
     "summary": "Former Portugal boss Roberto Martinez confirmed as the new USA national team manager."
    },
    {
     "ref": "bbc_football#24",
     "title": "Striker, centre-back and left-back - rock-bottom Man Utd's January transfer plan",
     "published": "2026-12-21T14:14:15+00:00",
     "summary": "Manchester United need to buy their way out of trouble at the bottom of the Premier League. It might not be easy"
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Messi's Miami to open CONCACAF Champions Cup against Cartagines - Business Recorder",
     "published": "2026-12-22T08:10:04+00:00",
     "summary": "Messi's Miami to open CONCACAF Champions Cup against Cartagines Business Recorder"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Historic double in Buenos Aires! Messi and Paredes share Argentina's footballer of the year award - Dailysports",
     "published": "2026-12-22T08:10:00+00:00",
     "summary": "Historic double in Buenos Aires! Messi and Paredes share Argentina's footballer of the year award Dailysports"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Umunyarwanda agiye gukina mu ikipe imwe na Lionel Messi - Umunota.com",
     "published": "2026-12-22T07:38:43+00:00",
     "summary": "Umunyarwanda agiye gukina mu ikipe imwe na Lionel Messi Umunota.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "New York Red Bulls vs. FC Cincinnati: Live game updates, stats, play-by-play - Yahoo Sports",
     "published": "2026-12-22T07:36:39+00:00",
     "summary": "New York Red Bulls vs. FC Cincinnati: Live game updates, stats, play-by-play Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi in Mexico? How Inter Miami vs Cruz Azul could happen - Diario AS",
     "published": "2026-12-22T06:43:34+00:00",
     "summary": "Messi in Mexico? How Inter Miami vs Cruz Azul could happen Diario AS"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Messi’s Inter Miami Drawn Against Costa Rica’s Cartaginés in 2027 CONCACAF Champions Cup - Hindusthan Samachar English",
     "published": "2026-12-22T06:42:55+00:00",
     "summary": "Messi’s Inter Miami Drawn Against Costa Rica’s Cartaginés in 2027 CONCACAF Champions Cup Hindusthan Samachar English"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Myugariro w'Amavubi, Uwimana Noe yatoranyijwe n’ikipe ya Lionel Messi - IGIHE",
     "published": "2026-12-22T05:33:28+00:00",
     "summary": "Myugariro w'Amavubi, Uwimana Noe yatoranyijwe n’ikipe ya Lionel Messi IGIHE"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi reveals the possibility of long-term attachment to Inter Miami and the United States - Laodong.vn",
     "published": "2026-12-22T05:03:28+00:00",
     "summary": "Messi reveals the possibility of long-term attachment to Inter Miami and the United States Laodong.vn"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "LA Galaxy (INFERNO) v Inter Miami CF (CASTLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T04:41:48+00:00",
     "summary": "LA Galaxy (INFERNO) v Inter Miami CF (CASTLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "CONCACAF Champions Cup bracket is set for 2027 tournament - Hooligan Soccer",
     "published": "2026-12-22T04:30:00+00:00",
     "summary": "CONCACAF Champions Cup bracket is set for 2027 tournament Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami vs Nashville SC Box Score - March 06, 2027 - The Athletic - The New York Times",
     "published": "2026-12-22T04:27:48+00:00",
     "summary": "Inter Miami vs Nashville SC Box Score - March 06, 2027 - The Athletic The New York Times"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Atlanta United (DUSK) v Inter Miami CF (CASTLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T04:26:04+00:00",
     "summary": "Atlanta United (DUSK) v Inter Miami CF (CASTLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Whitecaps FC (FORCE) v Inter Miami CF (CASTLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T03:43:41+00:00",
     "summary": "Whitecaps FC (FORCE) v Inter Miami CF (CASTLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (CASTLE) v LA Galaxy (INFERNO) Odds - FanDuel Sportsbook",
     "published": "2026-12-22T03:03:36+00:00",
     "summary": "Inter Miami CF (CASTLE) v LA Galaxy (INFERNO) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi's Inter Miami drawn against Cartagines in 2027 CONCACAF Champions Cup - en.bd-pratidin.com",
     "published": "2026-12-22T03:01:11+00:00",
     "summary": "Messi's Inter Miami drawn against Cartagines in 2027 CONCACAF Champions Cup en.bd-pratidin.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Messi at the Azteca? 2027 Concacaf Champions Cup draw creates anticipation - USA Today",
     "published": "2026-12-22T02:54:00+00:00",
     "summary": "Messi at the Azteca? 2027 Concacaf Champions Cup draw creates anticipation USA Today"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami face Cartaginés in 2027 Concacaf Champions Cup with Cruz Azul awaiting winner - السعودية نيوز",
     "published": "2026-12-22T02:47:48+00:00",
     "summary": "Inter Miami face Cartaginés in 2027 Concacaf Champions Cup with Cruz Azul awaiting winner السعودية نيوز"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Mount Pleasant could face Messi’s Inter Miami in Concacaf Champions Cup - Jamaica Observer",
     "published": "2026-12-22T02:34:16+00:00",
     "summary": "Mount Pleasant could face Messi’s Inter Miami in Concacaf Champions Cup Jamaica Observer"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi and Co. to face Cartagines in CONCACAF Champions Cup 2027 - Sportstar",
     "published": "2026-12-22T02:30:32+00:00",
     "summary": "Lionel Messi and Co. to face Cartagines in CONCACAF Champions Cup 2027 Sportstar"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "2027 Concacaf Champions Cup draw: Mexican champ Cruz Azul looms early for Messi’s Miami - The Athletic - The New York Times",
     "published": "2026-12-22T02:14:55+00:00",
     "summary": "2027 Concacaf Champions Cup draw: Mexican champ Cruz Azul looms early for Messi’s Miami - The Athletic The New York Times"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami to face Costa Rica's Cartaginés in 2027 CCC debut - ESPN",
     "published": "2026-12-22T01:58:00+00:00",
     "summary": "Inter Miami to face Costa Rica's Cartaginés in 2027 CCC debut ESPN"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Virginia Tech Defender Noe Uwimana Drafted by Inter Miami at No. 21 - BVM Sports",
     "published": "2026-12-22T01:52:56+00:00",
     "summary": "Virginia Tech Defender Noe Uwimana Drafted by Inter Miami at No. 21 BVM Sports"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Concacaf Champions Cup draw results: MLS powers clash in first round, Cruz Azul may meet Inter Miami, Messi - CBS Sports",
     "published": "2026-12-22T01:38:08+00:00",
     "summary": "Concacaf Champions Cup draw results: MLS powers clash in first round, Cruz Azul may meet Inter Miami, Messi CBS Sports"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Revolution to face Nashville SC in Round One of 2027 Concacaf Champions Cup - revolutionsoccer.net",
     "published": "2026-12-22T01:25:40+00:00",
     "summary": "Revolution to face Nashville SC in Round One of 2027 Concacaf Champions Cup revolutionsoccer.net"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi Says Father’s Death Diminished His Love For Football - LEADERSHIP Newspapers",
     "published": "2026-12-22T01:20:13+00:00",
     "summary": "Messi Says Father’s Death Diminished His Love For Football LEADERSHIP Newspapers"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "How Deni Avdija turned Brooklyn into an Israeli home court - Ynetnews",
     "published": "2026-12-22T07:49:24+00:00",
     "summary": "How Deni Avdija turned Brooklyn into an Israeli home court Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija ascends for the slam! - NBA.com",
     "published": "2026-12-22T04:32:37+00:00",
     "summary": "Deni Avdija ascends for the slam! NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers - Nets Wire",
     "published": "2026-12-22T03:34:00+00:00",
     "summary": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Nets showcase their depth in impressive 112-95 win over Trail Blazers - New York Daily News",
     "published": "2026-12-22T03:20:41+00:00",
     "summary": "Nets showcase their depth in impressive 112-95 win over Trail Blazers New York Daily News"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija rises up and throws it down, 12/21/2026 - Yahoo Sports",
     "published": "2026-12-22T03:11:21+00:00",
     "summary": "Deni Avdija rises up and throws it down, 12/21/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets - ESPN",
     "published": "2026-12-22T02:54:00+00:00",
     "summary": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets ESPN"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets - ESPN",
     "published": "2026-12-22T02:51:28+00:00",
     "summary": "Deni Avdija throws down powerful slam dunk vs. Brooklyn Nets ESPN"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Micah Nori on Deni Avdija: “I think he’s definitely established himself as one of those top 15 players in the NBA when you talk about the Al - Yahoo",
     "published": "2026-12-22T01:40:00+00:00",
     "summary": "Micah Nori on Deni Avdija: “I think he’s definitely established himself as one of those top 15 players in the NBA when you talk about the Al Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija ‘shook the basket’ with a slam, NBA says - Digg",
     "published": "2026-12-22T00:59:12+00:00",
     "summary": "Deni Avdija ‘shook the basket’ with a slam, NBA says Digg"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Nets 112-95 Trail Blazers (22 Dec, 2026) Final Score - ESPN Philippines",
     "published": "2026-12-22T00:57:08+00:00",
     "summary": "Nets 112-95 Trail Blazers (22 Dec, 2026) Final Score ESPN Philippines"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija elevates for jam - ESPN",
     "published": "2026-12-22T00:50:31+00:00",
     "summary": "Deni Avdija elevates for jam ESPN"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija gets up for vicious one-handed jam - ESPN",
     "published": "2026-12-22T00:50:31+00:00",
     "summary": "Deni Avdija gets up for vicious one-handed jam ESPN"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Nets vs. Trail Blazers game preview: How to watch, injuries, lineups - Yahoo Sports",
     "published": "2026-12-21T18:56:29+00:00",
     "summary": "Nets vs. Trail Blazers game preview: How to watch, injuries, lineups Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - BetMGM US",
     "published": "2026-12-21T14:57:05+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines BetMGM US"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Should I Trade Ben Saraf for Doug McDermott? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-21T11:10:43+00:00",
     "summary": "Should I Trade Ben Saraf for Doug McDermott? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "December 21, 2026: Brooklyn vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-21T08:14:42+00:00",
     "summary": "December 21, 2026: Brooklyn vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "From rock bottom to a late turnaround: Deni Avdija lifts Portland - The Jerusalem Post",
     "published": "2026-12-21T07:25:07+00:00",
     "summary": "From rock bottom to a late turnaround: Deni Avdija lifts Portland The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "December 21, 2026: Brooklyn vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-21T07:14:30+00:00",
     "summary": "December 21, 2026: Brooklyn vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - KSDK",
     "published": "2026-12-21T04:48:21+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks KSDK"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - WHAS11",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks WHAS11"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - KREM",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks KREM"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - WLTX",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - 11Alive.com",
     "published": "2026-12-21T04:45:00+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks 11Alive.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Trail Blazers Should Not Mistake Deni Avdija’s Lower Scoring for Lesser Impact - Yahoo Sports",
     "published": "2026-12-21T03:07:00+00:00",
     "summary": "Trail Blazers Should Not Mistake Deni Avdija’s Lower Scoring for Lesser Impact Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Nets 114-96 Vipers (Dec 20, 2026) Play-by-Play - ESPN",
     "published": "2026-12-21T00:02:44+00:00",
     "summary": "Nets 114-96 Vipers (Dec 20, 2026) Play-by-Play ESPN"
    }
   ]
  }
 ]
}
</input>