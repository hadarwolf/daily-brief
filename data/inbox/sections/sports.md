Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "UEFA Champions League",
  "home": "Barça",
  "away": "Man City",
  "kickoff_utc": "2026-12-08T20:00:00Z"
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
     "kickoff_utc": "2026-12-07T17:30:00Z",
     "home": "Venezia FC",
     "away": "Sassuolo",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-07T19:45:00Z",
     "home": "Fiorentina",
     "away": "Cagliari",
     "status": "FINISHED",
     "score": "3-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-07T20:00:00Z",
     "home": "Sevilla FC",
     "away": "Málaga",
     "status": "FINISHED",
     "score": "6-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-07T20:15:00Z",
     "home": "Alverca",
     "away": "Moreirense",
     "status": "FINISHED",
     "score": "4-2"
    }
   ],
   "today": [
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Villarreal",
     "away": "Sabah FK",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Viking",
     "away": "Feyenoord",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Swansea",
     "away": "Bolton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Blackburn",
     "away": "Norwich",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Wrexham",
     "away": "Charlton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "QPR",
     "away": "Wolverhampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "West Brom",
     "away": "Cardiff",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Millwall",
     "away": "Sheffield Utd",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Roma",
     "away": "Sporting CP",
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
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Birmingham",
     "away": "Watford",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "PAE AEK",
     "away": "Galatasaray",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Bayern",
     "away": "Slavia Praha",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Man United",
     "away": "RB Leipzig",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Aston Villa",
     "away": "PSG",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Napoli",
     "away": "Club Brugge",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "West Ham",
     "away": "Middlesbrough",
     "status": "SCHEDULED",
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
     "played": 14,
     "pts": 31,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 14,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 14,
     "pts": 25,
     "gd": 6
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 14,
     "pts": 24,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 14,
     "pts": 23,
     "gd": 7
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 14,
     "pts": 22,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 16,
     "pts": 45,
     "gd": 44
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 16,
     "pts": 37,
     "gd": 25
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 16,
     "pts": 34,
     "gd": 15
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 15,
     "pts": 30,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 15,
     "pts": 25,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 16,
     "pts": 22,
     "gd": -8
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 12,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 12,
     "pts": 26,
     "gd": 21
    },
    {
     "pos": 3,
     "team": "Leverkusen",
     "played": 12,
     "pts": 25,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Freiburg",
     "played": 12,
     "pts": 24,
     "gd": 11
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 12,
     "pts": 22,
     "gd": 16
    },
    {
     "pos": 6,
     "team": "Bremen",
     "played": 12,
     "pts": 19,
     "gd": 5
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 14,
     "pts": 36,
     "gd": 20
    },
    {
     "pos": 2,
     "team": "Roma",
     "played": 14,
     "pts": 33,
     "gd": 28
    },
    {
     "pos": 3,
     "team": "Inter",
     "played": 14,
     "pts": 33,
     "gd": 19
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 14,
     "pts": 33,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 14,
     "pts": 29,
     "gd": 11
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 14,
     "pts": 24,
     "gd": 8
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 13,
     "pts": 32,
     "gd": 17
    },
    {
     "pos": 2,
     "team": "Marseille",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Paris FC",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Olympique Lyon",
     "played": 13,
     "pts": 23,
     "gd": 6
    },
    {
     "pos": 5,
     "team": "Monaco",
     "played": 13,
     "pts": 23,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Lille",
     "played": 13,
     "pts": 22,
     "gd": 5
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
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
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     }
    ],
    "upcoming": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
      "status": "FINISHED",
      "score": "4-1"
     }
    ],
    "upcoming": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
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
    "home": "Indiana Pacers",
    "away": "Miami Heat",
    "score": "138-110",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "Charlotte Hornets",
    "score": "117-111",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Brooklyn Nets",
    "score": "91-118",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Golden State Warriors",
    "score": "119-120",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Atlanta Hawks",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-12-09T00:00:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-09T02:30:00Z"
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
     "title": "Man Utd fan group rules out protest before Leipzig game",
     "published": "2026-12-08T13:07:35+00:00",
     "summary": "Manchester United supporters' group RetroReds1878 said they will not demonstrate at the club's Carrington training ground on Tuesday evening but will continue to campaign against the club's ownership through peaceful protest."
    },
    {
     "ref": "bbc_football#1",
     "title": "Football's hidden climate costs - could clubs go out of business?",
     "published": "2026-12-08T12:54:30+00:00",
     "summary": "A potential future financial threat to clubs is emerging as football grapples with rising weather-related costs, insurance pressures and the challenge of adapting to a changing climate."
    },
    {
     "ref": "bbc_football#2",
     "title": "When is the Women's World Cup draw and how does it work?",
     "published": "2026-12-08T11:33:47+00:00",
     "summary": "Our Ask Me Anything team tell you all you need to know ahead of the Women's World Cup draw."
    },
    {
     "ref": "bbc_football#3",
     "title": "When is the Women's World Cup draw and how does it work?",
     "published": "2026-12-08T11:33:47+00:00",
     "summary": "Our Ask Me Anything team tell you all you need to know ahead of the Women's World Cup draw."
    },
    {
     "ref": "bbc_football#4",
     "title": "'He changed everything' - the man who had Juve adopt Notts' black & white",
     "published": "2026-12-08T11:01:45+00:00",
     "summary": "As the man responsible for Juventus playing in their iconic black and white kit is is honoured in his home city of Nottingham, BBC Sport explores the impact Tom Gordon Savage had on the Italian club."
    },
    {
     "ref": "bbc_football#5",
     "title": "Northampton name ex-York boss Maynard as manager",
     "published": "2026-12-08T10:48:43+00:00",
     "summary": "Northampton Town appoint former York City boss Stuart Maynard as their new manager."
    },
    {
     "ref": "bbc_football#6",
     "title": "How to follow the Champions League on the BBC",
     "published": "2026-12-08T09:51:36+00:00",
     "summary": "The Champions League returns this week, and you can listen to commentary and watch highlights of the best of the action on the BBC."
    },
    {
     "ref": "bbc_football#7",
     "title": "Watch: Rangers go top by beating Hibs amid controversy",
     "published": "2026-12-08T09:04:50+00:00",
     "summary": "Watch highlights and analysis on Sportscene as Rangers go back to the top of the Scottish Premiership with a controversial 2-1 win away to Hibernian."
    },
    {
     "ref": "bbc_football#8",
     "title": "Watch: Rangers go top by beating Hibs amid controversy",
     "published": "2026-12-08T09:04:50+00:00",
     "summary": "Watch highlights and analysis on Sportscene as Rangers go back to the top of the Scottish Premiership with a controversial 2-1 win away to Hibernian."
    },
    {
     "ref": "bbc_football#9",
     "title": "'I learned from Ronaldo and Nani' - now Nusa takes on Man Utd",
     "published": "2026-12-08T08:59:42+00:00",
     "summary": "Antonio Nusa is flying as RB Leipzig prepare to face Manchester United in the Champions League - the winger tells BBC Sport how he took his game to a new level."
    },
    {
     "ref": "bbc_football#10",
     "title": "Is Rodri Barca's missing piece of Champions League jigsaw?",
     "published": "2026-12-08T08:46:12+00:00",
     "summary": "Rodri's Barcelona take on his former club Manchester City as the La Liga leaders aim to translate their domestic promise into European success."
    },
    {
     "ref": "bbc_football#11",
     "title": "Speed merchant Mbaye only getting started at Villa",
     "published": "2026-12-08T08:22:28+00:00",
     "summary": "Ibrahim Mbaye has given Aston Villa a tantalising glimpse into the future, but will he be the difference against his former club Paris St-Germain in the Champions League on Tuesday?"
    },
    {
     "ref": "bbc_football#12",
     "title": "Arsenal midfielder Rice commits to new long-term contract",
     "published": "2026-12-08T08:11:06+00:00",
     "summary": "Arsenal midfielder Declan Rice signs a new long-term contract which commits him to the club until 2031."
    },
    {
     "ref": "bbc_football#13",
     "title": "Listen: Rangers win, Hibs rage while Scotland have mountain to climb",
     "published": "2026-12-08T08:00:00+00:00",
     "summary": "Penalty controversy, David Gray's Killie appointment and Scotland's Euro 2028 hopes."
    },
    {
     "ref": "bbc_football#14",
     "title": "'Celtic eye £6m-rated Hacken teen Doumbia' - gossip",
     "published": "2026-12-08T07:23:40+00:00",
     "summary": "Celtic are reportedly interested in Hacken midfielder Abdoulaye Doumbia, while Rangers' Oscar Cortes is linked with a number of clubs in South America and Europe."
    },
    {
     "ref": "bbc_football#15",
     "title": "Messi considering future 'year by year'",
     "published": "2026-12-08T07:22:25+00:00",
     "summary": "Lionel Messi says he will make a decision on his retirement on a \"year by year\" basis as he seeks to rediscover his love of the game following \"six very difficult months\"."
    },
    {
     "ref": "bbc_football#16",
     "title": "Pochettino's attacking tactics need time but early signs impressive",
     "published": "2026-12-08T06:50:32+00:00",
     "summary": "Manchester United's Premier League win against Coventry was their best performance under Mauricio Pochettino - so what did he do differently?"
    },
    {
     "ref": "bbc_football#17",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-08T06:35:17+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#18",
     "title": "Rooney's brand could 'skyrocket' after I'm a Celebrity",
     "published": "2026-12-08T06:21:47+00:00",
     "summary": "Former Manchester United and England captain Wayne Rooney has enjoyed a renaissance this year - including a successful appearance on I'm a Celebrity... Get Me Out of Here!"
    },
    {
     "ref": "bbc_football#19",
     "title": "The best goals from round two of the FA Cup",
     "published": "2026-12-07T23:59:39+00:00",
     "summary": "Watch the best goals from round two of the FA Cup."
    },
    {
     "ref": "bbc_football#20",
     "title": "VAR dominates narrative in cup final dress rehearsal",
     "published": "2026-12-07T23:37:34+00:00",
     "summary": "All eyes were on the big calls at Easter Road as Rangers edged Hibernian in the Scottish League Cup final dry run."
    },
    {
     "ref": "bbc_football#21",
     "title": "VAR dominates narrative in cup final dress rehearsal",
     "published": "2026-12-07T23:37:34+00:00",
     "summary": "All eyes were on the big calls at Easter Road as Rangers edged Hibernian in the Scottish League Cup final dry run."
    },
    {
     "ref": "bbc_football#22",
     "title": "Notts County hold off Guiseley fightback to reach FA Cup third round",
     "published": "2026-12-07T23:21:30+00:00",
     "summary": "Seventh-tier Guiseley score two second-half penalties in five minutes but were unable to overturn a 3-0 deficit as League One Notts County win 4-2 to reach the FA Cup third round."
    },
    {
     "ref": "bbc_football#23",
     "title": "Somali ref denied World Cup duty is given Conference League game",
     "published": "2026-12-07T23:04:37+00:00",
     "summary": "Somali referee Omar Artan is appointed to officiate in the Conference League in a historic moment for European club football."
    },
    {
     "ref": "bbc_football#24",
     "title": "Football Daily",
     "published": "2026-12-07T21:20:00+00:00",
     "summary": "Joe Hart, Andros Townsend, Rory Smith & Alistair Bruce Ball reflect on the weekend."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "\"The Second Half Of The Year Was Very Difficult For Me” Lionel Messi Opens Up After Tragic Year - Sportscape Magazine",
     "published": "2026-12-08T13:54:31+00:00",
     "summary": "\"The Second Half Of The Year Was Very Difficult For Me” Lionel Messi Opens Up After Tragic Year Sportscape Magazine"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi admits he is facing a harsh reality. - Vietnam.vn",
     "published": "2026-12-08T13:39:19+00:00",
     "summary": "Lionel Messi admits he is facing a harsh reality. Vietnam.vn"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi reflects on retirement: ‘I want to take a break’ - Yahoo Sports",
     "published": "2026-12-08T13:38:52+00:00",
     "summary": "Lionel Messi reflects on retirement: ‘I want to take a break’ Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lionel Messi Inter Miami Future: Star To Decide Year By Year Beyond 2028 - theopenpress.in",
     "published": "2026-12-08T13:26:14+00:00",
     "summary": "Lionel Messi Inter Miami Future: Star To Decide Year By Year Beyond 2028 theopenpress.in"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi considering future 'year by year' after Argentina retirement - beIN SPORTS",
     "published": "2026-12-08T12:52:57+00:00",
     "summary": "Messi considering future 'year by year' after Argentina retirement beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi makes honest admission about his future in football - The Independent",
     "published": "2026-12-08T12:52:00+00:00",
     "summary": "Lionel Messi makes honest admission about his future in football The Independent"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Lionel Messi admits he has struggled for motivation as he considers future - The Independent",
     "published": "2026-12-08T12:41:00+00:00",
     "summary": "Lionel Messi admits he has struggled for motivation as he considers future The Independent"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "In talking about grief and his search for ‘joy’, Lionel Messi has revealed a side we never see - The New York Times",
     "published": "2026-12-08T12:37:48+00:00",
     "summary": "In talking about grief and his search for ‘joy’, Lionel Messi has revealed a side we never see The New York Times"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Baltimore loves soccer. Why can’t it land a professional team? | ANALYSIS - Capital Gazette",
     "published": "2026-12-08T12:32:01+00:00",
     "summary": "Baltimore loves soccer. Why can’t it land a professional team? | ANALYSIS Capital Gazette"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Baltimore loves soccer. Why can’t it land a professional team? | ANALYSIS - Baltimore Sun",
     "published": "2026-12-08T12:31:41+00:00",
     "summary": "Baltimore loves soccer. Why can’t it land a professional team? | ANALYSIS Baltimore Sun"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Messi Says he Must Take Future 'Year by Year' as he Seeks to Rediscover Joy - ASHARQ AL-AWSAT English",
     "published": "2026-12-08T12:15:53+00:00",
     "summary": "Messi Says he Must Take Future 'Year by Year' as he Seeks to Rediscover Joy ASHARQ AL-AWSAT English"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi admits taking career 'year by year' and admits struggling to enjoy football - LBC",
     "published": "2026-12-08T12:15:29+00:00",
     "summary": "Lionel Messi admits taking career 'year by year' and admits struggling to enjoy football LBC"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Messi struggled to find ‘joy’ on pitch in difficult end to Miami season - Dafanews India",
     "published": "2026-12-08T12:01:04+00:00",
     "summary": "Messi struggled to find ‘joy’ on pitch in difficult end to Miami season Dafanews India"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi taking future ‘year by year’ but commits to Inter Miami for 2027 - The Guardian",
     "published": "2026-12-08T11:50:00+00:00",
     "summary": "Lionel Messi taking future ‘year by year’ but commits to Inter Miami for 2027 The Guardian"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi Says He’ll Decide Retirement ‘Year by Year’ After ‘Six Very Difficult Months’: 14 outlets compared - NewsCord",
     "published": "2026-12-08T11:25:58+00:00",
     "summary": "Lionel Messi Says He’ll Decide Retirement ‘Year by Year’ After ‘Six Very Difficult Months’: 14 outlets compared NewsCord"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "\"I Struggled to Find That Joy\": Lionel Messi Opens Up on Grief, Burnout, and His Future at Inter Miami - 365Scores",
     "published": "2026-12-08T11:19:06+00:00",
     "summary": "\"I Struggled to Find That Joy\": Lionel Messi Opens Up on Grief, Burnout, and His Future at Inter Miami 365Scores"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi confirms Inter Miami future amid retirement uncertainty - Khel Now",
     "published": "2026-12-08T11:10:00+00:00",
     "summary": "Lionel Messi confirms Inter Miami future amid retirement uncertainty Khel Now"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi responds when asked if he could stay at Inter Miami beyond his current contract - HITC",
     "published": "2026-12-08T11:03:00+00:00",
     "summary": "Lionel Messi responds when asked if he could stay at Inter Miami beyond his current contract HITC"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Messi reaffirms Inter Miami commitment, weighs football future - سانا",
     "published": "2026-12-08T10:52:51+00:00",
     "summary": "Messi reaffirms Inter Miami commitment, weighs football future سانا"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi confirms he will stay at Inter Miami for shortened 14-match MLS season - 懂球帝",
     "published": "2026-12-08T10:50:00+00:00",
     "summary": "Lionel Messi confirms he will stay at Inter Miami for shortened 14-match MLS season 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi: \"Without Dad it's hard to find motivation again. Right now I just want to switch off\" - La Gazzetta dello Sport",
     "published": "2026-12-08T10:49:21+00:00",
     "summary": "Messi: \"Without Dad it's hard to find motivation again. Right now I just want to switch off\" La Gazzetta dello Sport"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi to consider football future ‘year by year’ after difficult period - Al Jazeera",
     "published": "2026-12-08T10:37:30+00:00",
     "summary": "Messi to consider football future ‘year by year’ after difficult period Al Jazeera"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Messi says he could not find joy or full fitness after father Jorge's death - 懂球帝",
     "published": "2026-12-08T10:36:00+00:00",
     "summary": "Messi says he could not find joy or full fitness after father Jorge's death 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi: 'Very hard to find happiness' on pitch after death of father - TNT Sports",
     "published": "2026-12-08T10:26:00+00:00",
     "summary": "Messi: 'Very hard to find happiness' on pitch after death of father TNT Sports"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "I Lost Joy For Football After Father’s Death — Messi - OsunDefender",
     "published": "2026-12-08T10:22:04+00:00",
     "summary": "I Lost Joy For Football After Father’s Death — Messi OsunDefender"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic - Yahoo Sports",
     "published": "2026-12-08T13:00:35+00:00",
     "summary": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' - HoopsHype",
     "published": "2026-12-08T09:25:00+00:00",
     "summary": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss - 懂球帝",
     "published": "2026-12-08T08:34:00+00:00",
     "summary": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' - OregonLive.com",
     "published": "2026-12-08T02:52:00+00:00",
     "summary": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' - HoopsHype",
     "published": "2026-12-08T00:43:00+00:00",
     "summary": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard - Heavy.com",
     "published": "2026-12-07T23:02:45+00:00",
     "summary": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-07T21:43:55+00:00",
     "summary": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Israel’s First NBA All-Star: Can Avdija Repeat? - The Times of Israel",
     "published": "2026-12-07T16:40:00+00:00",
     "summary": "Israel’s First NBA All-Star: Can Avdija Repeat? The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T06:56:59+00:00",
     "summary": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T01:55:04+00:00",
     "summary": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis - 懂球帝",
     "published": "2026-12-06T18:02:00+00:00",
     "summary": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench - ClutchPoints",
     "published": "2026-12-06T16:12:18+00:00",
     "summary": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss - CBS Sports",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija News: Drops 23 in Saturday's loss - RotoWire",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Deni Avdija News: Drops 23 in Saturday's loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense - The Jerusalem Post",
     "published": "2026-12-06T14:42:30+00:00",
     "summary": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - NewsBreak: Local News & Alerts",
     "published": "2026-12-06T13:41:45+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - FantasyPros",
     "published": "2026-12-06T13:29:55+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange - AOL.com",
     "published": "2026-12-06T13:07:50+00:00",
     "summary": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Avdija, Lillard Argue as Portland Exits NBA Cup - JFeed",
     "published": "2026-12-06T11:44:06+00:00",
     "summary": "Avdija, Lillard Argue as Portland Exits NBA Cup JFeed"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies - 懂球帝",
     "published": "2026-12-06T10:19:00+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ - Ynetnews",
     "published": "2026-12-06T08:58:46+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss - NDTV Sports",
     "published": "2026-12-06T08:55:16+00:00",
     "summary": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss NDTV Sports"
    }
   ]
  }
 ]
}
</input>