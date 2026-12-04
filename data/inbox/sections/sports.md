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
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Bragantino",
     "away": "Fluminense",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Santos",
     "away": "Botafogo",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Flamengo",
     "away": "Chapecoense",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Paranaense",
     "away": "São Paulo",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Palmeiras",
     "away": "Coritiba",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Clube do Remo",
     "away": "Corinthians",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Cruzeiro",
     "away": "Internacional",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Vasco da Gama",
     "away": "Vitória",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Grêmio",
     "away": "Mirassol",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Campeonato Brasileiro Série A",
     "kickoff_utc": "2026-12-03T00:30:00Z",
     "home": "Bahia",
     "away": "Mineiro",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-03T20:00:00Z",
     "home": "Tottenham",
     "away": "Fulham",
     "status": "FINISHED",
     "score": "1-1"
    }
   ],
   "today": [
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-04T19:00:00Z",
     "home": "Telstar",
     "away": "Groningen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-04T19:30:00Z",
     "home": "Bayern",
     "away": "SC Paderborn",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-04T19:45:00Z",
     "home": "Bologna",
     "away": "Roma",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-04T19:45:00Z",
     "home": "Toulouse",
     "away": "PSG",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-04T20:00:00Z",
     "home": "Sheffield Utd",
     "away": "West Ham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-04T20:00:00Z",
     "home": "Alavés",
     "away": "Espanyol",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-04T20:15:00Z",
     "home": "Sporting CP",
     "away": "Marítimo",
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
     "played": 13,
     "pts": 30,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 13,
     "pts": 26,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 13,
     "pts": 25,
     "gd": 9
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 13,
     "pts": 23,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Bournemouth",
     "played": 13,
     "pts": 22,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 13,
     "pts": 21,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 15,
     "pts": 42,
     "gd": 41
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 15,
     "pts": 36,
     "gd": 25
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 15,
     "pts": 34,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 14,
     "pts": 27,
     "gd": 4
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 14,
     "pts": 22,
     "gd": 0
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 15,
     "pts": 22,
     "gd": -6
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 11,
     "pts": 24,
     "gd": 9
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 11,
     "pts": 23,
     "gd": 20
    },
    {
     "pos": 3,
     "team": "Freiburg",
     "played": 11,
     "pts": 23,
     "gd": 11
    },
    {
     "pos": 4,
     "team": "RB Leipzig",
     "played": 11,
     "pts": 22,
     "gd": 18
    },
    {
     "pos": 5,
     "team": "Leverkusen",
     "played": 11,
     "pts": 22,
     "gd": 8
    },
    {
     "pos": 6,
     "team": "Bremen",
     "played": 11,
     "pts": 19,
     "gd": 6
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 13,
     "pts": 35,
     "gd": 20
    },
    {
     "pos": 2,
     "team": "Roma",
     "played": 13,
     "pts": 33,
     "gd": 29
    },
    {
     "pos": 3,
     "team": "Inter",
     "played": 13,
     "pts": 32,
     "gd": 19
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 13,
     "pts": 30,
     "gd": 15
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 13,
     "pts": 29,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 13,
     "pts": 23,
     "gd": 8
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 12,
     "pts": 29,
     "gd": 15
    },
    {
     "pos": 2,
     "team": "Paris FC",
     "played": 12,
     "pts": 23,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Marseille",
     "played": 12,
     "pts": 21,
     "gd": 9
    },
    {
     "pos": 4,
     "team": "Brest",
     "played": 12,
     "pts": 21,
     "gd": 8
    },
    {
     "pos": 5,
     "team": "Lille",
     "played": 12,
     "pts": 21,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Nice",
     "played": 12,
     "pts": 20,
     "gd": 5
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-24T20:00:00Z",
      "home": "Arsenal",
      "away": "Dortmund",
      "status": "FINISHED",
      "score": "1-1"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-11-29T16:30:00Z",
      "home": "Arsenal",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-2"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
      "away": "Arsenal",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-11-25T17:45:00Z",
      "home": "Sabah FK",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-4"
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-11-29T15:15:00Z",
      "home": "Deportivo",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-5"
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
      "status": "FINISHED",
      "score": "2-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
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
    "home": "Miami Heat",
    "away": "Washington Wizards",
    "score": "125-121",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Cleveland Cavaliers",
    "score": "104-116",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Utah Jazz",
    "score": "10-20",
    "status": "1st Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Atlanta Hawks",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-05T00:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-05T02:30:00Z"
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
   "upcoming": []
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
     "published": "2026-12-04T00:04:54+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#1",
     "title": "Who is talking rubbish? Sutton's predictions v Count Binface",
     "published": "2026-12-03T22:53:08+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on intergalactic space warrior Count Binface, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#2",
     "title": "Missing the Maddison X-factor - tinkerman De Zerbi struggles for Spurs fix",
     "published": "2026-12-03T22:46:44+00:00",
     "summary": "Seeking a response after a poor first half against Fulham, Spurs manager Roberto de Zerbi made a triple substitution and changed his formation. Unfortunately for him, the man he really needed was in the stands."
    },
    {
     "ref": "bbc_football#3",
     "title": "Bergvall rescues a point for Spurs against Fulham",
     "published": "2026-12-03T22:34:40+00:00",
     "summary": "In-form striker Rodrigo Muniz gives Fulham the lead in the first half, before three changes at the break by Roberto De Zerbi inspire Spurs to fight back for a draw through Lukas Bergvall's deflected effort."
    },
    {
     "ref": "bbc_football#4",
     "title": "Liverpool opener included mistake, Pro Ref tells Sunderland",
     "published": "2026-12-03T22:13:20+00:00",
     "summary": "Sunderland say Pro Ref has admitted there was a \"mistake\" in the build-up to Liverpool's opening goal in the Black Cats' 2-1 defeat at Anfield."
    },
    {
     "ref": "bbc_football#5",
     "title": "Euro Leagues",
     "published": "2026-12-03T22:07:00+00:00",
     "summary": "Could Bayern lose the Bundesliga title this season, and who are the 'French Wrexham'?"
    },
    {
     "ref": "bbc_football#6",
     "title": "Endrick asks to leave Real Madrid - Friday's gossip",
     "published": "2026-12-03T21:46:13+00:00",
     "summary": "Endrick asks to leave Real Madrid amid interest from AC Milan, Manchester United expect at least three departures in January and Chelsea are set to offer Alex Scott a long-term contract."
    },
    {
     "ref": "bbc_football#7",
     "title": "A bad month for VAR - but has it actually got worse?",
     "published": "2026-12-03T19:02:55+00:00",
     "summary": "It has been a month of VAR controversy in the Premier League, topped by the Viktor Gyokeres saga. Is it getting worse?"
    },
    {
     "ref": "bbc_football#8",
     "title": "Cardiff boss sickened by racist abuse of Cabango",
     "published": "2026-12-03T16:15:58+00:00",
     "summary": "Cardiff City head coach Brian Barry-Murphy condemns racist abuse of Swansea City defender Ben Cabango following Sunday's south Wales derby."
    },
    {
     "ref": "bbc_football#9",
     "title": "New Swansea boss offers Williams coaching role",
     "published": "2026-12-03T16:14:38+00:00",
     "summary": "New Swansea City head coach Freyr Alexandersson has held talks with ex-interim boss Ashley Williams to join his staff."
    },
    {
     "ref": "bbc_football#10",
     "title": "From plastic pitch to PSG - Askou's transformational year",
     "published": "2026-12-03T15:42:26+00:00",
     "summary": "A year on from a stalemate at Falkirk, Toulouse boss Jens Berthel Askou faces PSG in Ligue 1. The Dane tells BBC Scotland about a transformational 12 months."
    },
    {
     "ref": "bbc_football#11",
     "title": "From plastic pitch to PSG - Askou's transformational year",
     "published": "2026-12-03T15:42:26+00:00",
     "summary": "A year on from a stalemate at Falkirk, Toulouse boss Jens Berthel Askou faces PSG in Ligue 1. The Dane tells BBC Scotland about a transformational 12 months."
    },
    {
     "ref": "bbc_football#12",
     "title": "Lamine Yamal out for a month with hamstring injury",
     "published": "2026-12-03T14:27:23+00:00",
     "summary": "Barcelona forward Lamine Yamal is ruled out until at least the new year with a hamstring injury."
    },
    {
     "ref": "bbc_football#13",
     "title": "£65 for seven matches - Women's World Cup praised for not pricing out fans",
     "published": "2026-12-03T14:24:16+00:00",
     "summary": "With tickets working out at under £10 per game, Fifa's ticket pricing for next year's Women's World Cup in Brazil is receiving plaudits."
    },
    {
     "ref": "bbc_football#14",
     "title": "£65 for seven matches - Women's World Cup praised for not pricing out fans",
     "published": "2026-12-03T14:24:16+00:00",
     "summary": "With tickets working out at under £10 per game, Fifa's ticket pricing for next year's Women's World Cup in Brazil is receiving plaudits."
    },
    {
     "ref": "bbc_football#15",
     "title": "Kilmarnock sack manager McCann - reaction, analysis & have your say",
     "published": "2026-12-03T14:12:17+00:00",
     "summary": "Kilmarnock sack manager Neil McCann after less than a year in charge with the club rooted to the bottom of the Scottish Premiership."
    },
    {
     "ref": "bbc_football#16",
     "title": "Kilmarnock sack manager McCann - reaction, analysis & have your say",
     "published": "2026-12-03T14:12:17+00:00",
     "summary": "Kilmarnock sack manager Neil McCann after less than a year in charge with the club rooted to the bottom of the Scottish Premiership."
    },
    {
     "ref": "bbc_football#17",
     "title": "How Genk goalkeepers became envy of Europe",
     "published": "2026-12-03T13:16:31+00:00",
     "summary": "Europe's top clubs all want to know how Genk have become so prolific in producing impressive young goalkeepers."
    },
    {
     "ref": "bbc_football#18",
     "title": "Players call for voting rights on Fifa Council",
     "published": "2026-12-03T12:40:59+00:00",
     "summary": "More than 40 current and former footballers call for a Players' Council to have permanent voting rights within the Fifa Council to allow the \"voices of players and fans\" to help shape the future of football."
    },
    {
     "ref": "bbc_football#19",
     "title": "How to follow the FA Cup on the BBC this weekend",
     "published": "2026-12-03T11:19:44+00:00",
     "summary": "Our Ask Me Anything experts explain how to follow the FA Cup second round on TV and radio this weekend."
    },
    {
     "ref": "bbc_football#20",
     "title": "Pro Ref admits VAR error over Gyokeres handball",
     "published": "2026-12-03T11:08:51+00:00",
     "summary": "Referees' body Pro Ref tells Manchester City there should have been an on-field VAR penalty review for handball by Arsenal's Viktor Gyokeres on Sunday."
    },
    {
     "ref": "bbc_football#21",
     "title": "What are the latest comeback wins in Premier League history?",
     "published": "2026-12-03T10:38:12+00:00",
     "summary": "Chelsea's dramatic win over Crystal Palace saw them produce one of the latest comebacks in Premier League history."
    },
    {
     "ref": "bbc_football#22",
     "title": "Clarke 'one phone call away' from return to management",
     "published": "2026-12-03T10:20:25+00:00",
     "summary": "Steve Clarke has no regrets about stepping down as Scotland head coach and is \"enjoying my time out\" but admits he is \"one phone call away\" from a return to football management."
    },
    {
     "ref": "bbc_football#23",
     "title": "Clarke 'one phone call away' from return to management",
     "published": "2026-12-03T10:20:25+00:00",
     "summary": "Steve Clarke has no regrets about stepping down as Scotland head coach and is \"enjoying my time out\" but admits he is \"one phone call away\" from a return to football management."
    },
    {
     "ref": "bbc_football#24",
     "title": "Duran going nowhere, says Celtic's O'Neill - gossip",
     "published": "2026-12-03T08:31:06+00:00",
     "summary": "Celtic manager Martin O'Neill rejects any suggestion Camilo Duran could be sold in January, while Rangers-linked Oskar Fallenius will be a free agent this month."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "No. 3 in 3s: Heat's Thompson passes Allen",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "Klay Thompson passed Ray Allen for third place on the NBA's career 3-pointers list Thursday night."
    },
    {
     "ref": "espn_nba#1",
     "title": "Kings GM Perry on Christie firing: We are better than a 2-19 team",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "Sacramento general manager Scott Perry fired coach Doug Christie amid the Kings' NBA-worst start to the season."
    },
    {
     "ref": "espn_nba#2",
     "title": "Sources: Suns trading Green to Pelicans for Murray",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "The Suns are trading Jalen Green to the Pelicans for Dejounte Murray, a second-round pick and a second-round swap, sources told ESPN."
    },
    {
     "ref": "espn_nba#3",
     "title": "Doncic makes NBA history with 45-point triple-double as Lakers rally to win",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "Lakers star Luka Doncic became the first player in NBA history to have more than one career game in which he had at least 45 points, 10 rebounds, 10 assists and five steals."
    },
    {
     "ref": "espn_nba#4",
     "title": "Maxey uses dustup with Nuggets' Gordon to jumpstart blowout win",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "Tyrese Maxey said a confrontation with Nuggets forward Aaron Gordon helped fuel the start of a blowout win for a 76ers team missing several key players."
    },
    {
     "ref": "espn_nba#5",
     "title": "Raptors' Rajakovic fined $25K for postgame rant over officiating",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "Raptors coach Darko Rajakovic was hit with a $25,000 fine by the NBA following his rant after Tuesday's loss in which he called the officiating \"complete B.S.\""
    },
    {
     "ref": "espn_nba#6",
     "title": "Spencer fined $25K for booting water bottle into stands after Grizzlies' loss",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "The NBA fined Grizzlies guard Cam Spencer $25,000 after he kicked a water bottle into the stands following Tuesday's 103-97 road loss to the Sixers."
    },
    {
     "ref": "espn_nba#7",
     "title": "Pistons' Duren sprains ankle while rehabbing hamstring, out another week",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "The Pistons' Jalen Duren, who was rehabbing his hamstring, sprained his ankle during a workout Monday and is out at least another week."
    },
    {
     "ref": "espn_nba#8",
     "title": "🏆 Cup bracket: The field is set for the Knockout Rounds",
     "published": "2026-12-04T03:09:05+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_nba#9",
     "title": "Klay Thompson's impressive journey up the NBA's 3-point list",
     "published": "2026-12-04T02:37:22+00:00",
     "summary": "The most dangerous off-ball shooter in NBA history just passed Ray Allen for third on the all-time 3s list."
    },
    {
     "ref": "espn_nba#10",
     "title": "Five NBA blockbusters that shouldn't wait for February",
     "published": "2026-12-04T02:18:32+00:00",
     "summary": "NBA trade season is fast approaching. Let's examine five major moves that shouldn't wait until February's deadline."
    },
    {
     "ref": "espn_nba#11",
     "title": "Grading the Murray-Green trade: Why the Pelicans get a C",
     "published": "2026-12-04T02:18:32+00:00",
     "summary": "We're grading the biggest NBA trades of the season, including the deal that sent Jalen Green to New Orleans and Dejounte Murray to Phoenix."
    },
    {
     "ref": "espn_nba#12",
     "title": "Why Wemby might be the greatest defender the NBA has ever seen",
     "published": "2026-12-03T21:39:24+00:00",
     "summary": "There's a reasonable argument that Victor Wembanyama is playing at a higher level on defense now than anyone in NBA history. These numbers prove it."
    },
    {
     "ref": "espn_nba#13",
     "title": "New 2027 NBA mock draft: Who the Pelicans, Wizards take at the top",
     "published": "2026-12-03T21:26:42+00:00",
     "summary": "Which top prospects are making early waves ahead of the 2027 NBA draft, and which need more time to develop?"
    },
    {
     "ref": "espn_nba#14",
     "title": "Why Dejounte Murray benefits more than Jalen Green in the Pelicans-Suns trade",
     "published": "2026-12-03T17:40:10+00:00",
     "summary": "Eric Moody thinks Dejounte Murray will benefit from having been traded, but the jury is out on Jalen Green."
    },
    {
     "ref": "espn_nba#15",
     "title": "Enough of the Nikola Jokic bust talk; Is Kel'el Ware a must-add?",
     "published": "2026-12-03T17:40:10+00:00",
     "summary": "Eric Karabell empties out the notebook with all that he's noticing around the NBA and what it means for fantasy."
    },
    {
     "ref": "espn_nba#16",
     "title": "NBA Power Rankings: Our new 1-30 list, plus every team's big weakness",
     "published": "2026-12-02T14:56:59+00:00",
     "summary": "ESPN NBA insiders examine what's plaguing all 30 teams in our latest rankings update."
    },
    {
     "ref": "espn_nba#17",
     "title": "Nikola Jokic, the struggling Nuggets and the 'elephant in the room'",
     "published": "2026-12-02T14:56:59+00:00",
     "summary": "The 2023 NBA champs are off to a slow start after not making any big changes in the offseason."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "⚽ Ian Darke's Premier League breakouts, from Gross to Ngumoha",
     "published": "2026-12-04T00:28:06+00:00",
     "summary": "We're obsessed with superstars in world soccer, but Ian Darke has picked out 10 breakout players this season."
    },
    {
     "ref": "espn_soccer#1",
     "title": "MLS reveals new format, five-division lineup for 2027-28 season",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Major League Soccer announced its competition format for the 2027-28 season on Thursday, the first campaign under the new fall-spring calendar."
    },
    {
     "ref": "espn_soccer#2",
     "title": "De Zerbi demands more from Marmoush after shot-shy Spurs held to draw",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Tottenham coach Roberto De Zerbi said forward Omar Marmoush must find more belief in himself after his side again struggled in attack during a 1-1 draw with Fulham."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Sources: Pro Ref admits VAR error over Gyökeres handball vs. Man City",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Pro Ref has accepted that Viktor Gyökeres' handball should have been sent for an on-field review by the VAR team, sources have told ESPN."
    },
    {
     "ref": "espn_soccer#4",
     "title": "419 uninterrupted passes: Brazilian relegation battle comes to bizarre end",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "The battle to avoid relegation from Brazil's top tier came to a controversial end on Wednesday as Mirassol completed 419 interrupted passes against Gremio."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Sunderland: Refs' body acknowledged 'mistake' in allowing Liverpool goal",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Sunderland say Pro Ref has accepted it was a mistake to allow Liverpool's contentious opening goal in the north-east club's 2-1 loss at Anfield."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Pochettino: United players getting 'microdoses' of preseason training",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Mauricio Pochettino is giving Manchester United players a crash course of \"micro-doses\" of preseason training to halt their slide towards relegation."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Yamal (hamstring) out for LaLiga leaders Barcelona until January",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Lamine Yamal will be out until January after injuring his hamstring in Barcelona's 2-1 win over Atlético Madrid on Wednesday."
    },
    {
     "ref": "espn_soccer#8",
     "title": "Sources: Endrick tells Real Madrid he wants to leave in January",
     "published": "2026-12-04T00:28:05+00:00",
     "summary": "Brazilian forward Endrick has informed Real Madrid of his wish to leave the club in the winter transfer window, sources told ESPN."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Liverpool, Chelsea win late; Man United lose again: Premier League reaction",
     "published": "2026-12-03T21:51:32+00:00",
     "summary": "Last-gasp goals, seismic results, and another defeat for Manchester United. The ESPN team breaks down all the action from a near-full slate of midweek Premier League action."
    },
    {
     "ref": "espn_soccer#10",
     "title": "VAR review: Why did Liverpool's goal stand after ball appeared to go out of play?",
     "published": "2026-12-03T21:51:32+00:00",
     "summary": "Liverpool's Dominik Szoboszlai appeared to run the ball out of play in the buildup to Liverpool's opener."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Tombides' legacy lives on at U17 World Cup",
     "published": "2026-12-03T21:50:54+00:00",
     "summary": "As part of this year's U17 World Cup, nearly every player has been offered the chance to learn who Dylan Tombides is and the legacy his family has forged in his honour since his death."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Pochettino's Manchester United nightmare is only getting worse",
     "published": "2026-12-03T21:49:06+00:00",
     "summary": "Manchester United's crisis has only deepened under head coach Mauricio Pochettino, whose historically poor start has compounded the club's relegation fears."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Relegation scraps are every player's nightmare -- and Man United are living it",
     "published": "2026-12-03T21:49:06+00:00",
     "summary": "Man United's players are finally coming to terms with the fact that they truly could be relegated."
    },
    {
     "ref": "espn_soccer#14",
     "title": "MLS Round 1 talking points: Nashville, Miami exits make playoffs wide open",
     "published": "2026-12-03T18:01:45+00:00",
     "summary": "The two favorites of MLS Cup playoffs are already out, but there was plenty more to talk about in a dramatic Round 1."
    },
    {
     "ref": "espn_soccer#15",
     "title": "Grading Premier League summer transfers: Which clubs, players have been hits?",
     "published": "2026-12-03T17:18:02+00:00",
     "summary": "With the midseason point ahead, Bill Connelly assesses which Premier League team has benefited the most from summer transfers, who has suffered far more than expected and how the top players have performed."
    },
    {
     "ref": "espn_soccer#16",
     "title": "Were Liverpool right to pick Iraola over Alonso? A win over Chelsea would confirm it",
     "published": "2026-12-03T17:18:02+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#17",
     "title": "Transfer rumors, news: Chelsea, Liverpool chase midfielder Camara",
     "published": "2026-12-03T17:14:22+00:00",
     "summary": "Liverpool are reportedly taking their time to offer captain Virgil van Dijk a new contract. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#18",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2026-12-03T17:14:22+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#19",
     "title": "How Pascal Gross, 35, became the Premier League's best player this season",
     "published": "2026-12-03T13:27:13+00:00",
     "summary": "He's among the Premier League's oldest players, had re-joined Brighton in an under-the-radar transfer, but is now one of the league's best performers. ESPN speaks to Gross himself to find out why."
    },
    {
     "ref": "espn_soccer#20",
     "title": "How losing to Jamaica has radically shifted the USWNT's World Cup path",
     "published": "2026-12-03T08:53:30+00:00",
     "summary": "The United States had already qualified for the World Cup, but Tuesday's shock defeat to Jamaica will have ramifications that will ring through well into next year's tournament."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "How will the MLS format change affect Messi and Inter Miami? - Vietnam.vn",
     "published": "2026-12-04T01:38:32+00:00",
     "summary": "How will the MLS format change affect Messi and Inter Miami? Vietnam.vn"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New MLS scheduling format could have Lionel Messi visiting Austin - Austin American-Statesman",
     "published": "2026-12-04T00:27:17+00:00",
     "summary": "New MLS scheduling format could have Lionel Messi visiting Austin Austin American-Statesman"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere - Baltimore Sun",
     "published": "2026-12-03T23:05:43+00:00",
     "summary": "Baltimore soccer stadium plans uncertain as D.C. United looks elsewhere Baltimore Sun"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "ASN article: MLS Playoff thoughts: Revs, Cincy, Crew, & Caps impress. Miami, LAFC, & Nashville out - American Soccer Now",
     "published": "2026-12-03T22:57:20+00:00",
     "summary": "ASN article: MLS Playoff thoughts: Revs, Cincy, Crew, & Caps impress. Miami, LAFC, & Nashville out American Soccer Now"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Lionel Messi's Inter Miami Sent Packing As MLS Cup Playoff Conference Semifinals Take Shape - Gooner Daily",
     "published": "2026-12-03T22:55:41+00:00",
     "summary": "Lionel Messi's Inter Miami Sent Packing As MLS Cup Playoff Conference Semifinals Take Shape Gooner Daily"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "New England Revolution To Win It All? Predicting MLS Cup Bracket Through The Final - FOX Sports",
     "published": "2026-12-03T22:45:05+00:00",
     "summary": "New England Revolution To Win It All? Predicting MLS Cup Bracket Through The Final FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami Declines Galarza Purchase Option - Wisevoter",
     "published": "2026-12-03T20:54:49+00:00",
     "summary": "Inter Miami Declines Galarza Purchase Option Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "New MLS format to bring changes for Lionel Messi, Inter Miami in 2027-28 season - World Soccer Talk",
     "published": "2026-12-03T20:47:56+00:00",
     "summary": "New MLS format to bring changes for Lionel Messi, Inter Miami in 2027-28 season World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Ranking the Conference Semifinalists: Who are MLS Cup favorites? - Yahoo Sports",
     "published": "2026-12-03T20:38:06+00:00",
     "summary": "Ranking the Conference Semifinalists: Who are MLS Cup favorites? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi, Inter Miami involved in new six-team division as MLS changes format for 2027-28 - Bolavip US",
     "published": "2026-12-03T20:15:09+00:00",
     "summary": "Lionel Messi, Inter Miami involved in new six-team division as MLS changes format for 2027-28 Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi’s Inter Miami reportedly begin rebuild with first departure of the offseason - World Soccer Talk",
     "published": "2026-12-03T20:12:51+00:00",
     "summary": "Lionel Messi’s Inter Miami reportedly begin rebuild with first departure of the offseason World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Columbus Inter Miami Soccer - Columbia Missourian",
     "published": "2026-12-03T20:08:30+00:00",
     "summary": "Columbus Inter Miami Soccer Columbia Missourian"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "MLS Announces New Competition Format for the 2027-28 MLS Season - Inter Miami CF",
     "published": "2026-12-03T19:05:32+00:00",
     "summary": "MLS Announces New Competition Format for the 2027-28 MLS Season Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "The 2026 MLS champion is getting closer: Here's how the conference semifinals stand - voz.us",
     "published": "2026-12-03T18:17:08+00:00",
     "summary": "The 2026 MLS champion is getting closer: Here's how the conference semifinals stand voz.us"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "MLS Round 1 talking points: Nashville, Miami exits make playoffs wide open - ESPN",
     "published": "2026-12-03T17:29:00+00:00",
     "summary": "MLS Round 1 talking points: Nashville, Miami exits make playoffs wide open ESPN"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Even With Lionel Messi Carrying the Load, Inter Miami’s 2026 Roster Fell Short - Yahoo Sports",
     "published": "2026-12-03T17:15:11+00:00",
     "summary": "Even With Lionel Messi Carrying the Load, Inter Miami’s 2026 Roster Fell Short Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Is Lionel Messi's influence actually derailing Inter Miami's progress? - Yahoo Sports",
     "published": "2026-12-03T17:00:00+00:00",
     "summary": "Is Lionel Messi's influence actually derailing Inter Miami's progress? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "David Beckham told Man United takeover would be 'statement' as he sends message to club - Manchester Evening News",
     "published": "2026-12-03T16:52:00+00:00",
     "summary": "David Beckham told Man United takeover would be 'statement' as he sends message to club Manchester Evening News"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami transfer plans: The positions Lionel Messi’s team wants to strengthen for 2027 - Diario AS",
     "published": "2026-12-03T16:32:36+00:00",
     "summary": "Inter Miami transfer plans: The positions Lionel Messi’s team wants to strengthen for 2027 Diario AS"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Neymar Won’t Join Messi at Inter Miami: Likely to Re-Sign with Santos Until 2027—What’s Missing? - Soy Futbol",
     "published": "2026-12-03T15:25:22+00:00",
     "summary": "Neymar Won’t Join Messi at Inter Miami: Likely to Re-Sign with Santos Until 2027—What’s Missing? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-03T09:41:28+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF Official Team Store Brings Fans Exciting Black Friday Deals! - Inter Miami CF",
     "published": "2026-12-03T09:08:53+00:00",
     "summary": "Inter Miami CF Official Team Store Brings Fans Exciting Black Friday Deals! Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Highlights Toronto vs Inter Miami CF: Toronto 2-1 Inter Miami CF, goals and key moments | All Football - 懂球帝",
     "published": "2026-12-02T22:24:13+00:00",
     "summary": "Highlights Toronto vs Inter Miami CF: Toronto 2-1 Inter Miami CF, goals and key moments | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami Opens Champions Cup Play Feb. 2 - Wisevoter",
     "published": "2026-12-02T18:22:25+00:00",
     "summary": "Inter Miami Opens Champions Cup Play Feb. 2 Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back - Inter Miami CF",
     "published": "2026-12-02T17:35:28+00:00",
     "summary": "Bid for Good: Inter Miami CF Foundation Signed Memorabilia Online Auction is Back Inter Miami CF"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping - Yahoo Sports",
     "published": "2026-12-04T02:15:00+00:00",
     "summary": "Blazers’ Deni Avdija Pushes Back After Chris Finch Accuses Him of Flopping Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-04T02:00:50+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija: Player Profile & Stats - bet365",
     "published": "2026-12-03T23:18:01+00:00",
     "summary": "Deni Avdija: Player Profile & Stats bet365"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija And Trail Blazers Take On Jazz On Dec. 3 - FanDuel",
     "published": "2026-12-03T23:10:22+00:00",
     "summary": "Deni Avdija And Trail Blazers Take On Jazz On Dec. 3 FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Should Let Deni Avdija’s Game Answer Chris Finch - roundtable.io",
     "published": "2026-12-03T20:20:12+00:00",
     "summary": "Trail Blazers Should Let Deni Avdija’s Game Answer Chris Finch roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Waiting for his chance: Why Brooklyn still believes in Ben Saraf - The Jerusalem Post",
     "published": "2026-12-03T18:40:00+00:00",
     "summary": "Waiting for his chance: Why Brooklyn still believes in Ben Saraf The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Nets Need to Give Ben Saraf a Chance in the Rotation - Yahoo Sports",
     "published": "2026-12-03T18:00:53+00:00",
     "summary": "Nets Need to Give Ben Saraf a Chance in the Rotation Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "‘Toda raba’: ESPN host surprises Deni Avdija with Hebrew on live TV - Ynetnews",
     "published": "2026-12-03T16:30:34+00:00",
     "summary": "‘Toda raba’: ESPN host surprises Deni Avdija with Hebrew on live TV Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija denies flopping after Chris Finch criticism: 'I'm seeking contact' - 懂球帝",
     "published": "2026-12-03T15:52:00+00:00",
     "summary": "Deni Avdija denies flopping after Chris Finch criticism: 'I'm seeking contact' 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "‘I’m having fun’ – Deni Avdija addresses Timberwolves HC calling him a flopper - Yahoo",
     "published": "2026-12-03T14:40:00+00:00",
     "summary": "‘I’m having fun’ – Deni Avdija addresses Timberwolves HC calling him a flopper Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija's Trail Blazers host Keyonte George's Jazz; Portland won last meeting 112-90 - 懂球帝",
     "published": "2026-12-03T13:23:00+00:00",
     "summary": "Deni Avdija's Trail Blazers host Keyonte George's Jazz; Portland won last meeting 112-90 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija posts 20 points, 15 rebounds as Trail Blazers lose to Timberwolves - 懂球帝",
     "published": "2026-12-03T13:23:00+00:00",
     "summary": "Deni Avdija posts 20 points, 15 rebounds as Trail Blazers lose to Timberwolves 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija denies Chris Finch's flopper claim after 20-15-7 in Blazers loss - 懂球帝",
     "published": "2026-12-03T12:07:00+00:00",
     "summary": "Deni Avdija denies Chris Finch's flopper claim after 20-15-7 in Blazers loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "NBA Player Props Today: Trae Young and Deni Avdija Best Bets - Lineups",
     "published": "2026-12-03T10:55:21+00:00",
     "summary": "NBA Player Props Today: Trae Young and Deni Avdija Best Bets Lineups"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Should I Trade Deni Avdija for Tyrese Proctor? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-03T10:24:54+00:00",
     "summary": "Should I Trade Deni Avdija for Tyrese Proctor? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija on Chris Finch's flopping comment: 'I won't call it flopping' - HoopsHype",
     "published": "2026-12-03T09:42:00+00:00",
     "summary": "Deni Avdija on Chris Finch's flopping comment: 'I won't call it flopping' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija Pushes Back on Chris Finch’s Flopping Criticism - BVM Sports",
     "published": "2026-12-03T07:02:26+00:00",
     "summary": "Deni Avdija Pushes Back on Chris Finch’s Flopping Criticism BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Blazers’ Deni Avdija fires back at Timberwolves coach Chris Finch: ‘I won’t call it flopping’ - Hoops Wire",
     "published": "2026-12-03T06:47:54+00:00",
     "summary": "Blazers’ Deni Avdija fires back at Timberwolves coach Chris Finch: ‘I won’t call it flopping’ Hoops Wire"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "“I won’t call it flopping” – Deni Avdija fires back at Chris Finch’s criticism of his playing style - Basketball Network",
     "published": "2026-12-03T05:16:54+00:00",
     "summary": "“I won’t call it flopping” – Deni Avdija fires back at Chris Finch’s criticism of his playing style Basketball Network"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "\"He Even Harps at the Refs Like Luka\": Chandler Parsons Sees Striking Similarities Between Luka Doncic and Deni Avdija - Sportskeeda",
     "published": "2026-12-03T05:11:00+00:00",
     "summary": "\"He Even Harps at the Refs Like Luka\": Chandler Parsons Sees Striking Similarities Between Luka Doncic and Deni Avdija Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "‘This Dude Is a Luka (Dončić) 2.0,’ ‘He Even Harps at the Refs’ — Ex-Mavericks Wing Sees Shades of Lakers Superstar in Deni Avdija - Yahoo Sports",
     "published": "2026-12-03T04:10:00+00:00",
     "summary": "‘This Dude Is a Luka (Dončić) 2.0,’ ‘He Even Harps at the Refs’ — Ex-Mavericks Wing Sees Shades of Lakers Superstar in Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Memphis Grizzlies @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-03T03:42:39+00:00",
     "summary": "Memphis Grizzlies @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija Brushes Off Chris Finch's Flopping Comment - NDTV Sports",
     "published": "2026-12-03T03:33:45+00:00",
     "summary": "Deni Avdija Brushes Off Chris Finch's Flopping Comment NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Blazers forward Deni Avdija claps back at Chris Finch calling him a flopper - Yahoo Sports",
     "published": "2026-12-03T02:13:00+00:00",
     "summary": "Blazers forward Deni Avdija claps back at Chris Finch calling him a flopper Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija (thigh) upgraded to available Tuesday - NBC Sports",
     "published": "2026-12-03T02:04:42+00:00",
     "summary": "Deni Avdija (thigh) upgraded to available Tuesday NBC Sports"
    }
   ]
  }
 ]
}
</input>