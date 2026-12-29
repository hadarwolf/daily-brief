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
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-30T03:00:00.000Z"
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
     "kickoff_utc": "2026-12-28T18:00:00Z",
     "home": "Marítimo",
     "away": "Braga",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-28T18:45:00Z",
     "home": "Gil Vicente",
     "away": "Arouca",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-28T20:45:00Z",
     "home": "Porto",
     "away": "CD Nacional",
     "status": "FINISHED",
     "score": "3-1"
    }
   ],
   "today": [
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T18:00:00Z",
     "home": "Wrexham",
     "away": "Blackburn",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-29T18:45:00Z",
     "home": "Casa Pia",
     "away": "Famalicão",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T19:30:00Z",
     "home": "Tottenham",
     "away": "Brighton Hove",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T19:30:00Z",
     "home": "Hull City",
     "away": "Leeds United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Swansea",
     "away": "QPR",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "West Brom",
     "away": "Preston NE",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Bristol City",
     "away": "Stoke",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Burnley",
     "away": "Lincoln City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Watford",
     "away": "Wolverhampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Middlesbrough",
     "away": "Bolton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Norwich",
     "away": "Charlton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Derby County",
     "away": "Sheffield Utd",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Millwall",
     "away": "Portsmouth",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T20:00:00Z",
     "home": "Birmingham",
     "away": "Cardiff",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T20:15:00Z",
     "home": "Southampton",
     "away": "West Ham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T20:15:00Z",
     "home": "Everton",
     "away": "Man City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-29T20:45:00Z",
     "home": "SL Benfica",
     "away": "Sporting CP",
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
    "home": "Toronto Raptors",
    "away": "New Orleans Pelicans",
    "score": "108-95",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Cleveland Cavaliers",
    "score": "126-114",
    "status": "4th Qtr"
   },
   {
    "home": "Phoenix Suns",
    "away": "Golden State Warriors",
    "score": "76-57",
    "status": "3rd Qtr"
   },
   {
    "home": "Denver Nuggets",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-29T03:30:00Z"
   }
  ],
  "games_today": [
   {
    "home": "Atlanta Hawks",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-30T00:00:00Z"
   },
   {
    "home": "Charlotte Hornets",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-30T00:00:00Z"
   },
   {
    "home": "Indiana Pacers",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-30T00:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-30T01:00:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-30T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-30T01:00:00Z"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-30T03:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-30T03:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-30T03:30:00Z"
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
     "title": "Football Daily",
     "published": "2026-12-28T21:55:00+00:00",
     "summary": "David Moyes is getting booed by Everton fans, but should the complaints go elsewhere?"
    },
    {
     "ref": "bbc_football#1",
     "title": "Liverpool & Chelsea eye Carreras - Tuesday's gossip",
     "published": "2026-12-28T20:08:37+00:00",
     "summary": "Chelsea and Liverpool eye Real Madrid left-back Alvaro Carreras, Manchester United winger Amad Diallo is attracting attention from AC Milan and Atletico Madrid, plus more."
    },
    {
     "ref": "bbc_football#2",
     "title": "Everton owners at heart of crisis - but Moyes must also take blame",
     "published": "2026-12-28T19:25:37+00:00",
     "summary": "Everton's absent owners are at the heart of the club's latest crisis - but manager David Moyes cannot escape responsibility, says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#3",
     "title": "EFL preview: Goodbye or good riddance to 2026?",
     "published": "2026-12-28T19:25:13+00:00",
     "summary": "BBC Sport highlights five things to look out for in the last English Football League action of 2026."
    },
    {
     "ref": "bbc_football#4",
     "title": "Scoring 1,000 goals would top winning Ballon d'Or - Ronaldo",
     "published": "2026-12-28T17:40:29+00:00",
     "summary": "Cristiano Ronaldo says scoring 1,000 competitive goals would be a greater achievement than winning the Champions League or Ballon d'Or."
    },
    {
     "ref": "bbc_football#5",
     "title": "Man Utd transfer stance could open door to Amad exit",
     "published": "2026-12-28T17:25:57+00:00",
     "summary": "Manchester United are open to the idea of selling Amad Diallo next month if it generates funds to bolster Mauricio Pochettino's squad."
    },
    {
     "ref": "bbc_football#6",
     "title": "Sutton's predictions v superstar DJ Paul Oakenfold",
     "published": "2026-12-28T16:21:26+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on superstar DJ Paul Oakenfold, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures."
    },
    {
     "ref": "bbc_football#7",
     "title": "Tomasson will not 'throw away' Clement's Norwich work",
     "published": "2026-12-28T16:11:30+00:00",
     "summary": "Norwich City head coach Jon Dahl Tomasson pledges not to \"throw anything away\" from the \"great fundamental\" he has inherited from Philippe Clement."
    },
    {
     "ref": "bbc_football#8",
     "title": "Sunderland great Kerr dies aged 79",
     "published": "2026-12-28T15:41:22+00:00",
     "summary": "Former Sunderland captain Bobby Kerr dies at the age of 79."
    },
    {
     "ref": "bbc_football#9",
     "title": "Sunderland great Kerr dies aged 79",
     "published": "2026-12-28T15:41:22+00:00",
     "summary": "Former Sunderland captain Bobby Kerr dies at the age of 79."
    },
    {
     "ref": "bbc_football#10",
     "title": "Hibs hit with double stand closure over pyrotechnics displays",
     "published": "2026-12-28T15:30:19+00:00",
     "summary": "Hibernian will have to close part of their North Stand for Scottish Premiership matches against St Mirren and Motherwell after the latest pyrotechnics displays by their supporters."
    },
    {
     "ref": "bbc_football#11",
     "title": "Hibs hit with double stand closure over pyro displays",
     "published": "2026-12-28T15:30:19+00:00",
     "summary": "Hibernian will have to close part of their North Stand for Scottish Premiership matches against St Mirren and Motherwell after the latest pyrotechnics displays by their supporters."
    },
    {
     "ref": "bbc_football#12",
     "title": "Bristol City given permission to hold talks with Ramsey",
     "published": "2026-12-28T13:18:45+00:00",
     "summary": "Bristol City are given permission to hold official talks with Oxford United boss Aaron Ramsey about becoming their new manager."
    },
    {
     "ref": "bbc_football#13",
     "title": "McNulty's Premier League half-term report: How have teams fared so far?",
     "published": "2026-12-28T12:02:20+00:00",
     "summary": "BBC Sport chief football writer Phil McNulty gives his verdict on every Premier League team so far this season."
    },
    {
     "ref": "bbc_football#14",
     "title": "Former Portadown player Ferris dies aged 25",
     "published": "2026-12-28T11:11:38+00:00",
     "summary": "Former Portadown and Ballyclare Comrades player Callum Ferris dies at the age of 25."
    },
    {
     "ref": "bbc_football#15",
     "title": "From the sublime to the ridiculous - the A to Z of Scottish football in 2026",
     "published": "2026-12-28T10:48:42+00:00",
     "summary": "BBC Scotland's chief sports writer Tom English guides us through a dramatic and event-filled 12 months in Scottish football."
    },
    {
     "ref": "bbc_football#16",
     "title": "From the sublime to the ridiculous - the A to Z of Scottish football in 2026",
     "published": "2026-12-28T10:48:42+00:00",
     "summary": "BBC Scotland's chief sports writer Tom English guides us through a dramatic and event-filled 12 months in Scottish football."
    },
    {
     "ref": "bbc_football#17",
     "title": "'Kuhn among Celtic wing targets' - gossip",
     "published": "2026-12-28T09:40:40+00:00",
     "summary": "Celtic are reportedly considering a move to bring back Nicolas Kuhn from Como, while former Rangers midfielder Ianis Hagi could sign for Europa League opponents Marseille."
    },
    {
     "ref": "bbc_football#18",
     "title": "'Player farming' and loyalty bonuses - inside football's loan market",
     "published": "2026-12-28T08:46:22+00:00",
     "summary": "Loans have become big business for clubs in the Premier League."
    },
    {
     "ref": "bbc_football#19",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-28T06:38:24+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#20",
     "title": "'Totally obsessed' Fabregas tipped for top as coach",
     "published": "2026-12-28T06:16:24+00:00",
     "summary": "Como's head of development tips Cesc Fabregas to rise to the very top of the coaching game and believes the Spaniard is already among the elite."
    },
    {
     "ref": "bbc_football#21",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-27T23:56:04+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#22",
     "title": "Two wins and no clean sheets in nine - Arsenal keep giving other clubs hope",
     "published": "2026-12-27T23:21:56+00:00",
     "summary": "Arsenal are top of the Premier League, but nine games without a clean sheet has given their title rivals hope."
    },
    {
     "ref": "bbc_football#23",
     "title": "How Rashford gave Man Utd something different in number nine role",
     "published": "2026-12-27T23:21:05+00:00",
     "summary": "Dion Dublin talks about how impressive Marcus Rashford was as he got his first goal back at Manchester United on Match of the Day."
    },
    {
     "ref": "bbc_football#24",
     "title": "'VAR needs more cameras' - Frank unhappy but was Havertz goal handball?",
     "published": "2026-12-27T23:01:46+00:00",
     "summary": "Crystal Palace boss Thomas Frank praises his side's performance against Arsenal, but feels the Premier League leaders' goal should have been ruled out for handball."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "👀Berterame and América: two accounts of his return to Mexico - Yahoo",
     "published": "2026-12-29T01:34:00+00:00",
     "summary": "👀Berterame and América: two accounts of his return to Mexico Yahoo"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi targets new milestones as Inter Miami skipper prepares for 2027 - News24Online",
     "published": "2026-12-29T01:30:00+00:00",
     "summary": "Lionel Messi targets new milestones as Inter Miami skipper prepares for 2027 News24Online"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "River opens presale to members for Messi's Inter Miami game - Tu Futbolero",
     "published": "2026-12-29T00:55:21+00:00",
     "summary": "River opens presale to members for Messi's Inter Miami game Tu Futbolero"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups - Sofascore",
     "published": "2026-12-29T00:18:02+00:00",
     "summary": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (MARS) v LA Galaxy (STORM) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T23:58:10+00:00",
     "summary": "Inter Miami CF (MARS) v LA Galaxy (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Whitecaps FC (RIVAL) v Inter Miami CF (MARS) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T23:01:45+00:00",
     "summary": "Whitecaps FC (RIVAL) v Inter Miami CF (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "River vs. Inter Miami CF - Pre-sale of tickets for members and Somos River - www.riverplate.com",
     "published": "2026-12-28T21:44:55+00:00",
     "summary": "River vs. Inter Miami CF - Pre-sale of tickets for members and Somos River www.riverplate.com"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "The football empire grows! Lionel Messi becomes owner of another club in Spain - Dailysports",
     "published": "2026-12-28T21:34:49+00:00",
     "summary": "The football empire grows! Lionel Messi becomes owner of another club in Spain Dailysports"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (MARS) v Whitecaps FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T21:11:11+00:00",
     "summary": "Inter Miami CF (MARS) v Whitecaps FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Infobae: 33-year-old Uruguay goalkeeper Sergio Rochet close to joining Inter Miami CF on a free transfer - 懂球帝",
     "published": "2026-12-28T20:41:00+00:00",
     "summary": "Infobae: 33-year-old Uruguay goalkeeper Sergio Rochet close to joining Inter Miami CF on a free transfer 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Every MLS Club Ranked By Their Wage Bill - The Difference Between 1st and 30th is Crazy - GiveMeSport",
     "published": "2026-12-28T19:39:12+00:00",
     "summary": "Every MLS Club Ranked By Their Wage Bill - The Difference Between 1st and 30th is Crazy GiveMeSport"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "New Year’s Offer: 2027 Sprint Season Special Offer - Inter Miami CF",
     "published": "2026-12-28T19:14:54+00:00",
     "summary": "New Year’s Offer: 2027 Sprint Season Special Offer Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Germán Berterame: Will He Make a Comeback to Liga MX with América or Atlas? What's Holding Him Back? - Soy Futbol",
     "published": "2026-12-28T18:25:34+00:00",
     "summary": "Germán Berterame: Will He Make a Comeback to Liga MX with América or Atlas? What's Holding Him Back? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Messi aims to break free-kick and appearance records in 2027 - The News Mill",
     "published": "2026-12-28T13:28:37+00:00",
     "summary": "Messi aims to break free-kick and appearance records in 2027 The News Mill"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 - The Tribune",
     "published": "2026-12-28T13:22:19+00:00",
     "summary": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 The Tribune"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Messi eyes multiple records in 2027 - Daily Observer",
     "published": "2026-12-28T13:16:04+00:00",
     "summary": "Messi eyes multiple records in 2027 Daily Observer"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Messi named a finalist for South American Footballer of the Year - NEWS.am Sport - Ամենը՝ սպորտի մասին",
     "published": "2026-12-28T12:35:00+00:00",
     "summary": "Messi named a finalist for South American Footballer of the Year NEWS.am Sport - Ամենը՝ սպորտի մասին"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami reshape Messi’s squad as Maxi Falcón departs and Berterame’s future emerges - Soy Futbol",
     "published": "2026-12-28T11:24:07+00:00",
     "summary": "Inter Miami reshape Messi’s squad as Maxi Falcón departs and Berterame’s future emerges Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "An exceptional year awaits Messi: five historic records and a fierce race with Cristiano Ronaldo - Goal.com",
     "published": "2026-12-28T11:22:09+00:00",
     "summary": "An exceptional year awaits Messi: five historic records and a fierce race with Cristiano Ronaldo Goal.com"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami: Lionel Messi aiming to claim the “King of America” award - Foot-Africa.com",
     "published": "2026-12-28T10:12:43+00:00",
     "summary": "Inter Miami: Lionel Messi aiming to claim the “King of America” award Foot-Africa.com"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "The Argentine is impressed: former Real Madrid player fulfils Messi's wish at lightning speed - Goal.com",
     "published": "2026-12-28T08:30:40+00:00",
     "summary": "The Argentine is impressed: former Real Madrid player fulfils Messi's wish at lightning speed Goal.com"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Whitecaps FC (ASSASSIN) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T05:32:10+00:00",
     "summary": "Whitecaps FC (ASSASSIN) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Messi and a billion-dollar business network - Laodong.vn",
     "published": "2026-12-28T03:54:58+00:00",
     "summary": "Messi and a billion-dollar business network Laodong.vn"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "New York City FC (THREAT) v Inter Miami CF (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T03:35:48+00:00",
     "summary": "New York City FC (THREAT) v Inter Miami CF (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "New York City FC (DUSK) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T03:35:48+00:00",
     "summary": "New York City FC (DUSK) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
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
     "published": "2026-12-29T02:37:39+00:00",
     "summary": "Pistons keep Deni Avdija in check on Sunday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets - WCNC",
     "published": "2026-12-28T21:43:00+00:00",
     "summary": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets WCNC"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch - Yahoo Sports",
     "published": "2026-12-28T20:30:55+00:00",
     "summary": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "David Aldridge Wonders Where the Washington Wizards Would Be If They Didn't Trade Deni Avdija - Heavy.com",
     "published": "2026-12-28T19:48:05+00:00",
     "summary": "David Aldridge Wonders Where the Washington Wizards Would Be If They Didn't Trade Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija’s Recent Shooting Slump Raises Concerns After Strong Start To The Season - Fadeaway World",
     "published": "2026-12-28T19:06:09+00:00",
     "summary": "Deni Avdija’s Recent Shooting Slump Raises Concerns After Strong Start To The Season Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution - Rip City Project",
     "published": "2026-12-28T16:00:00+00:00",
     "summary": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers' Deni Avdija: Poor efficiency continues - CBS Sports",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Trail Blazers' Deni Avdija: Poor efficiency continues CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija News: Poor efficiency continues - RotoWire",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Deni Avdija News: Poor efficiency continues RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija gets the And-1, 12/27/2026 - Yahoo Sports",
     "published": "2026-12-28T02:42:06+00:00",
     "summary": "Deni Avdija gets the And-1, 12/27/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Ben Saraf working on ‘getting back to the team’ - NetsDaily",
     "published": "2026-12-28T02:31:00+00:00",
     "summary": "Ben Saraf working on ‘getting back to the team’ NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija - Heavy.com",
     "published": "2026-12-27T23:19:09+00:00",
     "summary": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star - Rip City Project",
     "published": "2026-12-27T17:06:54+00:00",
     "summary": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George - Wiz of Awes",
     "published": "2026-12-27T14:00:00+00:00",
     "summary": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - NewsBreak: Local News & Alerts",
     "published": "2026-12-27T13:07:14+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission - Sportskeeda",
     "published": "2026-12-27T13:03:00+00:00",
     "summary": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-27T12:42:46+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic - The New York Times",
     "published": "2026-12-27T09:55:00+00:00",
     "summary": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic The New York Times"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Tallies 13 Points, 9 Rebounds in Loss at Pistons on Sunday - knup.com",
     "published": "2026-12-27T08:00:00+00:00",
     "summary": "Deni Avdija Tallies 13 Points, 9 Rebounds in Loss at Pistons on Sunday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Inside Deni Avdija's recent slump: What Portland needs from him next - The Jerusalem Post",
     "published": "2026-12-27T06:48:47+00:00",
     "summary": "Inside Deni Avdija's recent slump: What Portland needs from him next The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ - Ynetnews",
     "published": "2026-12-27T05:45:24+00:00",
     "summary": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija's 27-12-9 near triple-double leads Trail Blazers into Washington - 懂球帝",
     "published": "2026-12-27T02:32:00+00:00",
     "summary": "Deni Avdija's 27-12-9 near triple-double leads Trail Blazers into Washington 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija Dealing With Personal Issues for Blazers - Heavy.com",
     "published": "2026-12-27T01:19:00+00:00",
     "summary": "Deni Avdija Dealing With Personal Issues for Blazers Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija gives concerning admission for Blazers after new loss - BasketNews.com",
     "published": "2026-12-26T23:49:00+00:00",
     "summary": "Deni Avdija gives concerning admission for Blazers after new loss BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Nets' Ben Saraf details how G League stint is improving his game - Yahoo Sports",
     "published": "2026-12-26T21:20:38+00:00",
     "summary": "Nets' Ben Saraf details how G League stint is improving his game Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Nets' Ben Saraf details how G League stint is improving his game - AOL.co.uk",
     "published": "2026-12-26T21:20:38+00:00",
     "summary": "Nets' Ben Saraf details how G League stint is improving his game AOL.co.uk"
    }
   ]
  }
 ]
}
</input>