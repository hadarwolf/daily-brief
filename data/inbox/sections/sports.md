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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-27T14:00:00Z",
     "home": "Coventry City",
     "away": "Chelsea",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-27T15:30:00Z",
     "home": "Santa Clara",
     "away": "Amadora",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-27T16:30:00Z",
     "home": "Man United",
     "away": "Nottingham",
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
   ],
   "today": [
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-28T18:00:00Z",
     "home": "Marítimo",
     "away": "Braga",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-28T18:45:00Z",
     "home": "Gil Vicente",
     "away": "Arouca",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-28T20:45:00Z",
     "home": "Porto",
     "away": "CD Nacional",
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
     "played": 17,
     "pts": 38,
     "gd": 14
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 17,
     "pts": 34,
     "gd": 12
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 17,
     "pts": 33,
     "gd": 25
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 17,
     "pts": 30,
     "gd": 7
    },
    {
     "pos": 5,
     "team": "Aston Villa",
     "played": 17,
     "pts": 28,
     "gd": 8
    },
    {
     "pos": 6,
     "team": "Leeds United",
     "played": 17,
     "pts": 27,
     "gd": 8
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
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-30T19:30:00Z",
      "home": "Fulham",
      "away": "Arsenal",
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
    "home": "Houston Rockets",
    "away": "Oklahoma City Thunder",
    "score": "102-119",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Washington Wizards",
    "score": "123-104",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Charlotte Hornets",
    "score": "123-129",
    "status": "Final"
   },
   {
    "home": "New York Knicks",
    "away": "Brooklyn Nets",
    "score": "115-106",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Milwaukee Bucks",
    "score": "113-92",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "Utah Jazz",
    "score": "117-122",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Portland Trail Blazers",
    "score": "104-97",
    "status": "Final"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Atlanta Hawks",
    "score": "132-96",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Indiana Pacers",
    "score": "125-102",
    "status": "Final"
   },
   {
    "home": "Golden State Warriors",
    "away": "Minnesota Timberwolves",
    "score": "90-93",
    "status": "4th Qtr"
   },
   {
    "home": "LA Clippers",
    "away": "Philadelphia 76ers",
    "score": "71-79",
    "status": "3rd Qtr"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Memphis Grizzlies",
    "score": "59-62",
    "status": "3rd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Toronto Raptors",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-29T00:30:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-29T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-29T02:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-29T03:30:00Z"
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
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-27T23:56:04+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#1",
     "title": "Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope",
     "published": "2026-12-27T23:21:56+00:00",
     "summary": "Arsenal are top of the Premier League, but nine games without a clean sheet has given their title rivals hope."
    },
    {
     "ref": "bbc_football#2",
     "title": "How Rashford gave Man Utd something different in number nine role",
     "published": "2026-12-27T23:21:05+00:00",
     "summary": "Dion Dublin talks about how impressive Marcus Rashford was as he got his first goal back at Manchester United on Match of the Day."
    },
    {
     "ref": "bbc_football#3",
     "title": "'VAR needs more cameras' - Frank unhappy but was Havertz goal handball?",
     "published": "2026-12-27T23:01:46+00:00",
     "summary": "Crystal Palace boss Thomas Frank praises his side's performance against Arsenal, but feels the Premier League leaders' goal should have been ruled out for handball."
    },
    {
     "ref": "bbc_football#4",
     "title": "Should Arsenal's goal have been ruled out for handball?",
     "published": "2026-12-27T23:01:18+00:00",
     "summary": "Match of the Day pundits Dion Dublin and Martin Keown dissect the controversy in the build up to Kyle Havertz's goal for Arsenal at Crystal Palace."
    },
    {
     "ref": "bbc_football#5",
     "title": "Arsenal goal was handball - Frank",
     "published": "2026-12-27T21:50:12+00:00",
     "summary": "Crystal Palace head coach Thomas Frank says it was \"clear\" Arsenal's goal came after a handball and is pleased after side fought back to claim a draw at Selhurst Park."
    },
    {
     "ref": "bbc_football#6",
     "title": "Arteta unhappy with 'messy' Arsenal performance",
     "published": "2026-12-27T21:50:09+00:00",
     "summary": "Arsenal head coach Mikel Arteta says he is unhappy with the \"messy\" performance of his side as they drew 1-1 with Crystal Palace at Selhurst Park."
    },
    {
     "ref": "bbc_football#7",
     "title": "Disasi header earns Palace deserved draw against Arsenal",
     "published": "2026-12-27T21:32:28+00:00",
     "summary": "Arsenal are held to a frustrating draw by struggling Crystal Palace at Selhurst Park, meaning their advantage at the top of the Premier League is down to four points."
    },
    {
     "ref": "bbc_football#8",
     "title": "Rashford scores stunner as Man Utd beat Forest",
     "published": "2026-12-27T21:32:23+00:00",
     "summary": "Manchester United climb out of the relegation zone after picking up just their third win of the season at the expense of Nottingham Forest at Old Trafford."
    },
    {
     "ref": "bbc_football#9",
     "title": "Joao Pedro scores hat-trick as Chelsea win at Coventry",
     "published": "2026-12-27T21:32:14+00:00",
     "summary": "Joao Pedro's hat-trick fires Chelsea to a deserved win at Coventry to close the gap on the Premier League's top four."
    },
    {
     "ref": "bbc_football#10",
     "title": "'Lethal' Joao Pedro returns in style - did Rogers predict it with FPL reveal?",
     "published": "2026-12-27T21:32:06+00:00",
     "summary": "Joao Pedro marked his Chelsea return after two months out with a goal - did Morgan Rogers give him a Fantasy Premier League boost beforehand?"
    },
    {
     "ref": "bbc_football#11",
     "title": "'I hate myself today' - Glasner 'upset' at Man Utd goals",
     "published": "2026-12-27T21:30:29+00:00",
     "summary": "Nottingham Forest boss Oliver Glasner says he is to blame for Manchester United's goals in Sunday's 2-0 defeat at Old Trafford."
    },
    {
     "ref": "bbc_football#12",
     "title": "A rare win - but who rated highest for Man Utd against Nottm Forest?",
     "published": "2026-12-27T21:30:23+00:00",
     "summary": "Youri Tielemans and Marcus Rashford scored in Manchester United's win against Nottingham Forest - here's how the players rated at Old Trafford."
    },
    {
     "ref": "bbc_football#13",
     "title": "Rashford ends two-year wait for Man Utd goal - but no corner turned yet",
     "published": "2026-12-27T21:11:37+00:00",
     "summary": "Marcus Rashford ends his 756-day wait for a Manchester United goal - but no corners have been turned just yet, writes Simon Stone."
    },
    {
     "ref": "bbc_football#14",
     "title": "Disasi defiant, Tzolis struggles - Palace v Arsenal ratings",
     "published": "2026-12-27T21:09:17+00:00",
     "summary": "How Crystal Palace and Arsenal's players rated following their Premier League draw at Selhurst Park."
    },
    {
     "ref": "bbc_football#15",
     "title": "Inter weigh up Donnarumma move - Monday's gossip",
     "published": "2026-12-27T20:48:13+00:00",
     "summary": "Manchester City goalkeeper Gianluigi Donnarumma a target for Inter Milan, Arsenal revive interest in Juventus winger Kenan Yildiz, Liverpool cool enthusiasm for Milan centre-back Koni de Winter, plus more."
    },
    {
     "ref": "bbc_football#16",
     "title": "Pochettino 'so happy' with win over Forest",
     "published": "2026-12-27T19:14:52+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino says he is \"so happy\" after his side take \"one step forward\" following a 2-0 win over Nottingham Forest at Old Trafford."
    },
    {
     "ref": "bbc_football#17",
     "title": "Set up 'not good enough' - Glasner takes blame for Man Utd defeat",
     "published": "2026-12-27T19:13:56+00:00",
     "summary": "Nottingham Forest head coach Oliver Glasner admits his side's set was \"not good enough\" during their 2-0 defeat against Manchester United at Old Trafford."
    },
    {
     "ref": "bbc_football#18",
     "title": "Hearts find a way amid derby bedlam as Hibs' troubles laid bare",
     "published": "2026-12-27T16:20:12+00:00",
     "summary": "An X-factor moment from Jordi Altena highlights the gulf between Hearts and Hibernian in the Edinburgh derby, writes Tom English."
    },
    {
     "ref": "bbc_football#19",
     "title": "Hearts find a way amid derby bedlam as Hibs' troubles laid bare",
     "published": "2026-12-27T16:20:12+00:00",
     "summary": "An X-factor moment from Jordi Altena highlights the gulf between Hearts and Hibernian in the Edinburgh derby, writes Tom English."
    },
    {
     "ref": "bbc_football#20",
     "title": "Reaction as Hearts edge by Hibs in Edinburgh derby",
     "published": "2026-12-27T15:31:00+00:00",
     "summary": "Richard Gordon and the team review Hearts 1-0 Hibs in the Scottish Premiership"
    },
    {
     "ref": "bbc_football#21",
     "title": "Chiakha ready for move amid links to Celtic - gossip",
     "published": "2026-12-27T08:40:07+00:00",
     "summary": "Injury issues for Celtic as linked striker says he is ready to move away from Norway..."
    },
    {
     "ref": "bbc_football#22",
     "title": "Five WSL players we should all know about for 2027",
     "published": "2026-12-27T08:35:14+00:00",
     "summary": "BBC Sport takes a look at five under-the-radar players in the Women's Super League."
    },
    {
     "ref": "bbc_football#23",
     "title": "Five WSL players we should all know about for 2027",
     "published": "2026-12-27T08:35:14+00:00",
     "summary": "BBC Sport takes a look at five under-the-radar players in the Women's Super League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-27T06:21:42+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Los Angeles FC (Loka) vs Inter Miami CF (dirowe) on 28 Dec, 06:02 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-28T03:01:13+00:00",
     "summary": "Los Angeles FC (Loka) vs Inter Miami CF (dirowe) on 28 Dec, 06:02 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (dirowe) vs Atlanta United (crinner) on 28 Dec, 05:50 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-28T03:01:13+00:00",
     "summary": "Inter Miami CF (dirowe) vs Atlanta United (crinner) on 28 Dec, 05:50 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "New York City FC (THREAT) vs Inter Miami CF (DIRECTOR) on 28 Dec, 03:42 in EA Sports FC Esoccer H2H GG League | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-28T03:01:13+00:00",
     "summary": "New York City FC (THREAT) vs Inter Miami CF (DIRECTOR) on 28 Dec, 03:42 in EA Sports FC Esoccer H2H GG League | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (DIRECTOR) v New York City FC (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T02:37:40+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v New York City FC (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (DIRECTOR) v Atlanta United (GREED) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T00:40:34+00:00",
     "summary": "Inter Miami CF (DIRECTOR) v Atlanta United (GREED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "New York City FC (THREAT) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T00:40:33+00:00",
     "summary": "New York City FC (THREAT) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "2027 Concacaf Champions Cup Bracket, From Round One to the June Final - Hiptoro",
     "published": "2026-12-28T00:15:00+00:00",
     "summary": "2027 Concacaf Champions Cup Bracket, From Round One to the June Final Hiptoro"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Atlanta United (MARS) v Inter Miami CF (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T23:04:15+00:00",
     "summary": "Atlanta United (MARS) v Inter Miami CF (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Whitecaps FC (NAVY) v Inter Miami CF (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T22:44:14+00:00",
     "summary": "Whitecaps FC (NAVY) v Inter Miami CF (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "America Won’t Shell Out $10 Million for Germán Berterame and Atlas Hits a Wall—Will He Return to Liga MX? - Soy Futbol",
     "published": "2026-12-27T22:25:32+00:00",
     "summary": "America Won’t Shell Out $10 Million for Germán Berterame and Atlas Hits a Wall—Will He Return to Liga MX? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (CHASER) v Whitecaps FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T21:46:05+00:00",
     "summary": "Inter Miami CF (CHASER) v Whitecaps FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi and Inter Miami prepare for 2027 and Concacaf - jadwallive.com",
     "published": "2026-12-27T21:35:00+00:00",
     "summary": "Messi and Inter Miami prepare for 2027 and Concacaf jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "LA Galaxy (HAYMAKER) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T21:07:53+00:00",
     "summary": "LA Galaxy (HAYMAKER) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (RIVAL) v New York City FC (TROOPER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T20:47:02+00:00",
     "summary": "Inter Miami CF (RIVAL) v New York City FC (TROOPER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "New York City FC (TROOPER) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T19:48:52+00:00",
     "summary": "New York City FC (TROOPER) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (RIVAL) v LA Galaxy (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T19:10:45+00:00",
     "summary": "Inter Miami CF (RIVAL) v LA Galaxy (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi named finalist for prestigious South American award that has eluded him - Yahoo",
     "published": "2026-12-27T18:31:51+00:00",
     "summary": "Lionel Messi named finalist for prestigious South American award that has eluded him Yahoo"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi faces 2027 squad changes as Maxi Falcon leaves Inter Miami after German Berterame’s future bec... - World Soccer Talk",
     "published": "2026-12-27T17:54:04+00:00",
     "summary": "Lionel Messi faces 2027 squad changes as Maxi Falcon leaves Inter Miami after German Berterame’s future bec... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Sergio Rochet closes in on MLS move as Inter Miami advances talks to reunite him with Luis Suárez - Pasión Fútbol",
     "published": "2026-12-27T17:47:00+00:00",
     "summary": "Sergio Rochet closes in on MLS move as Inter Miami advances talks to reunite him with Luis Suárez Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Cristiano Ronaldo’s annual hat-trick streak returns after impressive 15-year run, but Lionel Messi outscore... - World Soccer Talk",
     "published": "2026-12-27T17:28:14+00:00",
     "summary": "Cristiano Ronaldo’s annual hat-trick streak returns after impressive 15-year run, but Lionel Messi outscore... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Confirmed Transfer: Everton signs Maximiliano Falcón. - OneFootball",
     "published": "2026-12-27T16:33:22+00:00",
     "summary": "Confirmed Transfer: Everton signs Maximiliano Falcón. OneFootball"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Kily González puts pressure on Inter Miami to secure new signings before 2027 preseason friendlies - Pasión Fútbol",
     "published": "2026-12-27T15:59:00+00:00",
     "summary": "Kily González puts pressure on Inter Miami to secure new signings before 2027 preseason friendlies Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Luis Suárez defies his age as Inter Miami star remains among Uruguay’s leading goalscorers in 2026 - Pasión Fútbol",
     "published": "2026-12-27T15:51:00+00:00",
     "summary": "Luis Suárez defies his age as Inter Miami star remains among Uruguay’s leading goalscorers in 2026 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Matías Galarza refuses to give up on Inter Miami return as Lionel Messi could welcome him back in 2027 - Pasión Fútbol",
     "published": "2026-12-27T15:44:00+00:00",
     "summary": "Matías Galarza refuses to give up on Inter Miami return as Lionel Messi could welcome him back in 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Germán Berterame edges closer to Liga MX return as two Mexican clubs target the Inter Miami striker - Pasión Fútbol",
     "published": "2026-12-27T14:47:00+00:00",
     "summary": "Germán Berterame edges closer to Liga MX return as two Mexican clubs target the Inter Miami striker Pasión Fútbol"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Pistons keep Deni Avdija in check on Sunday - NBC Sports",
     "published": "2026-12-28T02:44:41+00:00",
     "summary": "Pistons keep Deni Avdija in check on Sunday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija gets the And-1, 12/27/2026 - Yahoo Sports",
     "published": "2026-12-28T02:42:06+00:00",
     "summary": "Deni Avdija gets the And-1, 12/27/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Ben Saraf working on ‘getting back to the team’ - NetsDaily",
     "published": "2026-12-28T02:31:00+00:00",
     "summary": "Ben Saraf working on ‘getting back to the team’ NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija - Heavy.com",
     "published": "2026-12-27T23:19:09+00:00",
     "summary": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star - Rip City Project",
     "published": "2026-12-27T17:06:54+00:00",
     "summary": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George - Wiz of Awes",
     "published": "2026-12-27T14:00:00+00:00",
     "summary": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission - Sportskeeda",
     "published": "2026-12-27T13:03:00+00:00",
     "summary": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-27T12:42:46+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic - The New York Times",
     "published": "2026-12-27T09:55:00+00:00",
     "summary": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic The New York Times"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Inside Deni Avdija's recent slump: What Portland needs from him next - The Jerusalem Post",
     "published": "2026-12-27T06:48:47+00:00",
     "summary": "Inside Deni Avdija's recent slump: What Portland needs from him next The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ - Ynetnews",
     "published": "2026-12-27T05:45:24+00:00",
     "summary": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija's 27-12-9 near triple-double leads Trail Blazers into Washington - 懂球帝",
     "published": "2026-12-27T02:32:00+00:00",
     "summary": "Deni Avdija's 27-12-9 near triple-double leads Trail Blazers into Washington 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija Dealing With Personal Issues for Blazers - Heavy.com",
     "published": "2026-12-27T01:19:00+00:00",
     "summary": "Deni Avdija Dealing With Personal Issues for Blazers Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija gives concerning admission for Blazers after new loss - BasketNews.com",
     "published": "2026-12-26T23:49:00+00:00",
     "summary": "Deni Avdija gives concerning admission for Blazers after new loss BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Nets' Ben Saraf details how G League stint is improving his game - AOL.co.uk",
     "published": "2026-12-26T21:20:38+00:00",
     "summary": "Nets' Ben Saraf details how G League stint is improving his game AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Nets' Ben Saraf details how G League stint is improving his game - Nets Wire",
     "published": "2026-12-26T21:20:00+00:00",
     "summary": "Nets' Ben Saraf details how G League stint is improving his game Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija finishes through contact, 12/26/2026 - Yahoo Sports",
     "published": "2026-12-26T20:42:23+00:00",
     "summary": "Deni Avdija finishes through contact, 12/26/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija opens up about personal struggles after sitting out key minutes - Israel National News",
     "published": "2026-12-26T20:36:00+00:00",
     "summary": "Deni Avdija opens up about personal struggles after sitting out key minutes Israel National News"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-26T19:53:21+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-26T19:14:22+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Ben Saraf News: Heading to G League - RotoWire",
     "published": "2026-12-26T15:12:50+00:00",
     "summary": "Ben Saraf News: Heading to G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Experts release Trail Blazers vs. Wizards predictions: Deni Avdija faces his former team after an overtime loss in Boston - OregonLive.com",
     "published": "2026-12-26T14:00:00+00:00",
     "summary": "Experts release Trail Blazers vs. Wizards predictions: Deni Avdija faces his former team after an overtime loss in Boston OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Blazers Can Bury Deni Avdija’s Old Team With a Mismatch Washington Can’t Hide - roundtable.io",
     "published": "2026-12-26T13:00:52+00:00",
     "summary": "Blazers Can Bury Deni Avdija’s Old Team With a Mismatch Washington Can’t Hide roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija Scores 9 Points in Trail Blazers' Loss at Wizards on Saturday - knup.com",
     "published": "2026-12-26T08:00:00+00:00",
     "summary": "Deni Avdija Scores 9 Points in Trail Blazers' Loss at Wizards on Saturday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Relato Nets 107-103 905 (13 de Dic., 2026) - ESPN México",
     "published": "2026-12-25T23:53:49+00:00",
     "summary": "Relato Nets 107-103 905 (13 de Dic., 2026) ESPN México"
    }
   ]
  }
 ]
}
</input>