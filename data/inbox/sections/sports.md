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
     "home": "Hull City",
     "away": "Leeds United",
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
     "home": "Burnley",
     "away": "Lincoln City",
     "status": "SCHEDULED",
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
     "kickoff_utc": "2026-12-29T20:00:00Z",
     "home": "Birmingham",
     "away": "Cardiff",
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T20:15:00Z",
     "home": "Southampton",
     "away": "West Ham",
     "status": "SCHEDULED",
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
    "score": "134-120",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Golden State Warriors",
    "score": "110-107",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Minnesota Timberwolves",
    "score": "101-113",
    "status": "Final"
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
     "title": "Konate on Liverpool exit and wanting to become best in the world",
     "published": "2026-12-29T10:11:39+00:00",
     "summary": "Ibrahima Konate says his Liverpool departure was \"not what the fans think\" as he aims to become the best centre-back in the world at Real Madrid."
    },
    {
     "ref": "bbc_football#1",
     "title": "'Hibs eye Tottenham centre-back Dorrington' - gossip",
     "published": "2026-12-29T09:12:12+00:00",
     "summary": "Hibernian are linked with Alfie Dorrington with the centre-back reportedly poised to leave Tottenham Hotspur, while Besiktas are said to still be interested in Nicolas Raskin while wanting to offload Vaclav Cerny."
    },
    {
     "ref": "bbc_football#2",
     "title": "The potential striker signings that could save a club's season",
     "published": "2026-12-29T08:21:46+00:00",
     "summary": "BBC Sport looks at some of the strikers who could be available this January."
    },
    {
     "ref": "bbc_football#3",
     "title": "Listen: Why do Celtic's numbers not add up? And what now for Hibs?",
     "published": "2026-12-29T08:00:00+00:00",
     "summary": "Scottish Footbal Debrief - Celtic's statistical puzzle and Hibs' struggle for goals."
    },
    {
     "ref": "bbc_football#4",
     "title": "The amateur goalkeepers with millions of online fans",
     "published": "2026-12-29T07:32:00+00:00",
     "summary": "In years gone by, most amateur players would play to a crowd of three men and a dog. Now, some have global audiences in the millions."
    },
    {
     "ref": "bbc_football#5",
     "title": "Youth, exits and a left-side issue - Arsenal's transfer dilemmas",
     "published": "2026-12-29T06:53:11+00:00",
     "summary": "BBC Sport analyses the circumstances that might dictate Arsenal's transfer business next month and in future windows."
    },
    {
     "ref": "bbc_football#6",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-29T06:35:48+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#7",
     "title": "The Welshman trying to improve world's second-worst team",
     "published": "2026-12-29T04:45:25+00:00",
     "summary": "After working at numerous academies in the UK, 30-year-old Ewan Gunter is trying to develop football on the Caribbean island of Anguilla."
    },
    {
     "ref": "bbc_football#8",
     "title": "Football Daily",
     "published": "2026-12-28T21:55:00+00:00",
     "summary": "David Moyes is getting booed by Everton fans, but should the complaints go elsewhere?"
    },
    {
     "ref": "bbc_football#9",
     "title": "Liverpool & Chelsea eye Carreras - Tuesday's gossip",
     "published": "2026-12-28T20:08:37+00:00",
     "summary": "Chelsea and Liverpool eye Real Madrid left-back Alvaro Carreras, Manchester United winger Amad Diallo is attracting attention from AC Milan and Atletico Madrid, plus more."
    },
    {
     "ref": "bbc_football#10",
     "title": "Celtic prioritise winger amid Hassan and Tounekti doubts",
     "published": "2026-12-28T19:27:16+00:00",
     "summary": "Celtic are prioritising signing a wide player in the January transfer window after it emerged over the weekend that Haissem Hassan has \"a couple of disciplinary issues that he has to resolve\" while Sebastian Tounekti could be sidelined for the remainder of the season."
    },
    {
     "ref": "bbc_football#11",
     "title": "Celtic prioritise winger amid Hassan and Tounekti doubts",
     "published": "2026-12-28T19:27:16+00:00",
     "summary": "Celtic are prioritising signing a wide player in the January transfer window after it emerged over the weekend that Haissem Hassan has \"a couple of disciplinary issues that he has to resolve\" while Sebastian Tounekti could be sidelined for the remainder of the season."
    },
    {
     "ref": "bbc_football#12",
     "title": "Everton owners at heart of crisis - but Moyes must also take blame",
     "published": "2026-12-28T19:25:37+00:00",
     "summary": "Everton's absent owners are at the heart of the club's latest crisis - but manager David Moyes cannot escape responsibility, says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#13",
     "title": "Everton owners at heart of crisis - but Moyes must also take blame",
     "published": "2026-12-28T19:25:37+00:00",
     "summary": "Everton's absent owners are at the heart of the club's latest crisis - but manager David Moyes cannot escape responsibility, says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#14",
     "title": "EFL preview: Goodbye or good riddance to 2026?",
     "published": "2026-12-28T19:25:13+00:00",
     "summary": "BBC Sport highlights five things to look out for in the last English Football League action of 2026."
    },
    {
     "ref": "bbc_football#15",
     "title": "Scoring 1,000 goals would top winning Ballon d'Or - Ronaldo",
     "published": "2026-12-28T17:40:29+00:00",
     "summary": "Cristiano Ronaldo says scoring 1,000 competitive goals would be a greater achievement than winning the Champions League or Ballon d'Or."
    },
    {
     "ref": "bbc_football#16",
     "title": "Man Utd transfer stance could open door to Amad exit",
     "published": "2026-12-28T17:25:57+00:00",
     "summary": "Manchester United are open to the idea of selling Amad Diallo next month if it generates funds to bolster Mauricio Pochettino's squad."
    },
    {
     "ref": "bbc_football#17",
     "title": "Sutton's predictions v superstar DJ Paul Oakenfold",
     "published": "2026-12-28T16:21:26+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on superstar DJ Paul Oakenfold, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures."
    },
    {
     "ref": "bbc_football#18",
     "title": "Tomasson will not 'throw away' Clement's Norwich work",
     "published": "2026-12-28T16:11:30+00:00",
     "summary": "Norwich City head coach Jon Dahl Tomasson pledges not to \"throw anything away\" from the \"great fundamental\" he has inherited from Philippe Clement."
    },
    {
     "ref": "bbc_football#19",
     "title": "Sunderland great Kerr dies aged 79",
     "published": "2026-12-28T15:41:22+00:00",
     "summary": "Former Sunderland captain Bobby Kerr dies at the age of 79."
    },
    {
     "ref": "bbc_football#20",
     "title": "Sunderland great Kerr dies aged 79",
     "published": "2026-12-28T15:41:22+00:00",
     "summary": "Former Sunderland captain Bobby Kerr dies at the age of 79."
    },
    {
     "ref": "bbc_football#21",
     "title": "Hibs hit with double stand closure over pyrotechnics displays",
     "published": "2026-12-28T15:30:19+00:00",
     "summary": "Hibernian will have to close part of their North Stand for Scottish Premiership matches against St Mirren and Motherwell after the latest pyrotechnics displays by their supporters."
    },
    {
     "ref": "bbc_football#22",
     "title": "Hibs hit with double stand closure over pyro displays",
     "published": "2026-12-28T15:30:19+00:00",
     "summary": "Hibernian will have to close part of their North Stand for Scottish Premiership matches against St Mirren and Motherwell after the latest pyrotechnics displays by their supporters."
    },
    {
     "ref": "bbc_football#23",
     "title": "Bristol City given permission to hold talks with Ramsey",
     "published": "2026-12-28T13:18:45+00:00",
     "summary": "Bristol City are given permission to hold official talks with Oxford United boss Aaron Ramsey about becoming their new manager."
    },
    {
     "ref": "bbc_football#24",
     "title": "McNulty's Premier League half-term report: How have teams fared so far?",
     "published": "2026-12-28T12:02:20+00:00",
     "summary": "BBC Sport chief football writer Phil McNulty gives his verdict on every Premier League team so far this season."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "The one trophy missing? Messi to compete for King of America title - Dailysports",
     "published": "2026-12-29T10:30:00+00:00",
     "summary": "The one trophy missing? Messi to compete for King of America title Dailysports"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi outperforms Ronaldo, Mbappe, Yamal, Haaland in 2026 goal contributions | Raphinha recorded 57 goal contributions in 2026 | Inshorts - Inshorts",
     "published": "2026-12-29T09:19:34+00:00",
     "summary": "Messi outperforms Ronaldo, Mbappe, Yamal, Haaland in 2026 goal contributions | Raphinha recorded 57 goal contributions in 2026 | Inshorts Inshorts"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Messi Becomes New Owner of Futsal Club Nueva Eldense - Telecom Asia Sport",
     "published": "2026-12-29T08:31:34+00:00",
     "summary": "Messi Becomes New Owner of Futsal Club Nueva Eldense Telecom Asia Sport"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Messi relaxes in Rosario before Inter Miami training on January 5 - jadwallive.com",
     "published": "2026-12-29T07:31:06+00:00",
     "summary": "Messi relaxes in Rosario before Inter Miami training on January 5 jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi becomes owner of Spanish futsal club - NEWS.am Sport - Ամենը՝ սպորտի մասին",
     "published": "2026-12-29T07:28:41+00:00",
     "summary": "Messi becomes owner of Spanish futsal club NEWS.am Sport - Ամենը՝ սպորտի մասին"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (DUSK) v New York City FC (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T05:49:06+00:00",
     "summary": "Inter Miami CF (DUSK) v New York City FC (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Messi brace buoys Miami in 2-1 MLS victory over New England - New Age BD",
     "published": "2026-12-29T04:52:30+00:00",
     "summary": "Messi brace buoys Miami in 2-1 MLS victory over New England New Age BD"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "New York City FC (AGENT) v Inter Miami CF (DUSK) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T03:52:37+00:00",
     "summary": "New York City FC (AGENT) v Inter Miami CF (DUSK) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "👀Berterame and América: two accounts of his return to Mexico - Yahoo",
     "published": "2026-12-29T01:34:00+00:00",
     "summary": "👀Berterame and América: two accounts of his return to Mexico Yahoo"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi targets new milestones as Inter Miami skipper prepares for 2027 - News24Online",
     "published": "2026-12-29T01:30:00+00:00",
     "summary": "Lionel Messi targets new milestones as Inter Miami skipper prepares for 2027 News24Online"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "River opens presale to members for Messi's Inter Miami game - Tu Futbolero",
     "published": "2026-12-29T00:55:21+00:00",
     "summary": "River opens presale to members for Messi's Inter Miami game Tu Futbolero"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups - Sofascore",
     "published": "2026-12-29T00:18:02+00:00",
     "summary": "Inter Miami CF vs CS Cartaginés live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (MARS) v LA Galaxy (STORM) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T23:58:10+00:00",
     "summary": "Inter Miami CF (MARS) v LA Galaxy (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Whitecaps FC (RIVAL) v Inter Miami CF (MARS) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T23:01:45+00:00",
     "summary": "Whitecaps FC (RIVAL) v Inter Miami CF (MARS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "River vs. Inter Miami CF - Pre-sale of tickets for members and Somos River - www.riverplate.com",
     "published": "2026-12-28T21:44:55+00:00",
     "summary": "River vs. Inter Miami CF - Pre-sale of tickets for members and Somos River www.riverplate.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "The football empire grows! Lionel Messi becomes owner of another club in Spain - Dailysports",
     "published": "2026-12-28T21:34:49+00:00",
     "summary": "The football empire grows! Lionel Messi becomes owner of another club in Spain Dailysports"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (MARS) v Whitecaps FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-28T21:11:11+00:00",
     "summary": "Inter Miami CF (MARS) v Whitecaps FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award - LiveScore",
     "published": "2026-12-28T21:07:27+00:00",
     "summary": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award LiveScore"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Infobae: 33-year-old Uruguay goalkeeper Sergio Rochet close to joining Inter Miami CF on a free transfer - 懂球帝",
     "published": "2026-12-28T20:41:00+00:00",
     "summary": "Infobae: 33-year-old Uruguay goalkeeper Sergio Rochet close to joining Inter Miami CF on a free transfer 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 - India's News.Net",
     "published": "2026-12-28T20:18:00+00:00",
     "summary": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 India's News.Net"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "New Year’s Offer: 2027 Sprint Season Special Offer - WebWire",
     "published": "2026-12-28T19:57:32+00:00",
     "summary": "New Year’s Offer: 2027 Sprint Season Special Offer WebWire"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Every MLS Club Ranked By Their Wage Bill - The Difference Between 1st and 30th is Crazy - GiveMeSport",
     "published": "2026-12-28T19:39:12+00:00",
     "summary": "Every MLS Club Ranked By Their Wage Bill - The Difference Between 1st and 30th is Crazy GiveMeSport"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Germán Berterame: Will He Make a Comeback to Liga MX with América or Atlas? What's Holding Him Back? - Soy Futbol",
     "published": "2026-12-28T18:25:34+00:00",
     "summary": "Germán Berterame: Will He Make a Comeback to Liga MX with América or Atlas? What's Holding Him Back? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi aims to break free-kick and appearance records in 2027 - The News Mill",
     "published": "2026-12-28T13:28:37+00:00",
     "summary": "Messi aims to break free-kick and appearance records in 2027 The News Mill"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 - The Tribune",
     "published": "2026-12-28T13:22:19+00:00",
     "summary": "Lionel Messi eyes multiple records as Inter Miami captain heads into 2027 The Tribune"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "NBA Star Deni Avdija: Guilty of Being Israeli - HonestReporting",
     "published": "2026-12-29T10:04:34+00:00",
     "summary": "NBA Star Deni Avdija: Guilty of Being Israeli HonestReporting"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Pistons keep Deni Avdija in check on Sunday - NBC Sports",
     "published": "2026-12-29T02:37:39+00:00",
     "summary": "Pistons keep Deni Avdija in check on Sunday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets - WCNC",
     "published": "2026-12-28T21:43:00+00:00",
     "summary": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets WCNC"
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
     "title": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch - Heavy.com",
     "published": "2026-12-28T17:30:55+00:00",
     "summary": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution - Rip City Project",
     "published": "2026-12-28T16:00:00+00:00",
     "summary": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers' Deni Avdija: Poor efficiency continues - CBS Sports",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Trail Blazers' Deni Avdija: Poor efficiency continues CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija News: Poor efficiency continues - RotoWire",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Deni Avdija News: Poor efficiency continues RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija gets the And-1, 12/27/2026 - Yahoo Sports",
     "published": "2026-12-28T02:42:06+00:00",
     "summary": "Deni Avdija gets the And-1, 12/27/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Ben Saraf working on ‘getting back to the team’ - NetsDaily",
     "published": "2026-12-28T02:31:00+00:00",
     "summary": "Ben Saraf working on ‘getting back to the team’ NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija - Heavy.com",
     "published": "2026-12-27T23:19:09+00:00",
     "summary": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star - Rip City Project",
     "published": "2026-12-27T17:06:54+00:00",
     "summary": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George - Wiz of Awes",
     "published": "2026-12-27T14:00:00+00:00",
     "summary": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - NewsBreak: Local News & Alerts",
     "published": "2026-12-27T13:07:14+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission - Sportskeeda",
     "published": "2026-12-27T13:03:00+00:00",
     "summary": "Al Horford's Sister Fires Another Shot at Deni Avdija After His 'more personal matters' Admission Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-27T12:42:46+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic - The New York Times",
     "published": "2026-12-27T09:55:00+00:00",
     "summary": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic The New York Times"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Tallies 13 Points, 9 Rebounds in Loss at Pistons on Sunday - knup.com",
     "published": "2026-12-27T08:00:00+00:00",
     "summary": "Deni Avdija Tallies 13 Points, 9 Rebounds in Loss at Pistons on Sunday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Inside Deni Avdija's recent slump: What Portland needs from him next - The Jerusalem Post",
     "published": "2026-12-27T06:48:47+00:00",
     "summary": "Inside Deni Avdija's recent slump: What Portland needs from him next The Jerusalem Post"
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