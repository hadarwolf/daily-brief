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
  "home": "Arsenal",
  "away": "Real Madrid",
  "kickoff_utc": "2026-12-09T20:00:00Z"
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
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Villarreal",
     "away": "Sabah FK",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Viking",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Wrexham",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Swansea",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Blackburn",
     "away": "Norwich",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Millwall",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "QPR",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "West Brom",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "1-1"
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
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "PAE AEK",
     "away": "Galatasaray",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Bayern",
     "away": "Slavia Praha",
     "status": "FINISHED",
     "score": "3-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Birmingham",
     "away": "Watford",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Roma",
     "away": "Sporting CP",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Man United",
     "away": "RB Leipzig",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Aston Villa",
     "away": "PSG",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "West Ham",
     "away": "Middlesbrough",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Napoli",
     "away": "Club Brugge",
     "status": "FINISHED",
     "score": "2-1"
    }
   ],
   "today": [
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Sl. Bratislava",
     "away": "Shaktar",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Real Betis",
     "away": "Como 1907",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-09T19:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Athletic",
     "status": "TIMED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Preston NE",
     "away": "Portsmouth",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Derby County",
     "away": "Bristol City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Lincoln City",
     "away": "Stoke",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "LASK",
     "away": "Fenerbahçe",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Dortmund",
     "away": "Inter",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Liverpool",
     "away": "Porto",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Southampton",
     "away": "Burnley",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "RC Lens",
     "away": "Bodø/Glimt",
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
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Stuttgart",
     "away": "Lille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "PSV",
     "away": "Atleti",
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
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
      "status": "TIMED",
      "score": null
     },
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
    "home": "Atlanta Hawks",
    "away": "Boston Celtics",
    "score": "97-111",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "San Antonio Spurs",
    "score": "23-30",
    "status": "2nd Qtr"
   }
  ],
  "games_today": [],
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
     "title": "Loss to Barca shows how Man City have fallen behind - and they could fall further",
     "published": "2026-12-09T00:07:34+00:00",
     "summary": "Manchester City's Champions League defeat at Barcelona highlights how they have fallen behind Europe's elite and that gap could widen depending on the outcome of their financial breaches appeal."
    },
    {
     "ref": "bbc_football#1",
     "title": "Football Daily",
     "published": "2026-12-08T23:56:00+00:00",
     "summary": "Kelly Cates hosts reaction to Tuesday’s Champions League games."
    },
    {
     "ref": "bbc_football#2",
     "title": "No protests, but no win - Man Utd continue with baby steps",
     "published": "2026-12-08T23:51:39+00:00",
     "summary": "Manchester United's Champions League game passes off without incident but they are unable to claim a victory against RB Leipzig at Old Trafford."
    },
    {
     "ref": "bbc_football#3",
     "title": "Greedy Wrexham take nothing for granted amid upturn",
     "published": "2026-12-08T22:48:02+00:00",
     "summary": "\"Greedy\" Wrexham are taking nothing for granted amid their resurgence in the Championship, according to first team coach David Jones."
    },
    {
     "ref": "bbc_football#4",
     "title": "Man Utd keen on Spurs' Udogie - Wednesday's gossip",
     "published": "2026-12-08T21:06:21+00:00",
     "summary": "Destiny Udogie is on Man Utd's radar, Brighton's hopes of landing Alphadjo Cisse look doomed, Enzo Maresca's contract does not contain any clauses about Man City sanctions, plus more."
    },
    {
     "ref": "bbc_football#5",
     "title": "Keane in talks over New York City FC head coach job",
     "published": "2026-12-08T18:38:32+00:00",
     "summary": "Robbie Keane is in talks with Major League Soccer side New York City FC over their vacant head coach's position."
    },
    {
     "ref": "bbc_football#6",
     "title": "Why is Crystal Palace v Man United at 7pm on Sunday?",
     "published": "2026-12-08T16:52:06+00:00",
     "summary": "Crystal Palace host Manchester United on Sunday in a meeting between the Premier League's current bottom two"
    },
    {
     "ref": "bbc_football#7",
     "title": "Swindon appoint Woodman as new manager",
     "published": "2026-12-08T16:21:08+00:00",
     "summary": "Swindon Town appoint former Bromley boss Andy Woodman as their new manager on a deal until 2028."
    },
    {
     "ref": "bbc_football#8",
     "title": "Manchester City say their defence is irrefutable - this is their argument",
     "published": "2026-12-08T16:11:05+00:00",
     "summary": "BBC Sport looks at Manchester City's arguments as the club prepare to appeal against the Premier League's decision to charge them with breaking more than 100 financial rules."
    },
    {
     "ref": "bbc_football#9",
     "title": "Manager ins and outs - 2026-27",
     "published": "2026-12-08T16:07:51+00:00",
     "summary": "BBC Sport tracks all the manager ins and outs in the Premier League, Scottish Premiership, Women's Super League, English Football League and National League."
    },
    {
     "ref": "bbc_football#10",
     "title": "A Gray choice or the right tune for Bowie's Kilmarnock?",
     "published": "2026-12-08T15:51:56+00:00",
     "summary": "Kilmarnock took only four days to choose for David Gray as their new manager, but what does the former Hibernian head coach bring to Rugby Park and why has he been chosen?"
    },
    {
     "ref": "bbc_football#11",
     "title": "A Gray choice or the right tune for Bowie's Kilmarnock?",
     "published": "2026-12-08T15:51:56+00:00",
     "summary": "Kilmarnock took only four days to choose for David Gray as their new manager, but what does the former Hibernian head coach bring to Rugby Park and why has he been chosen?"
    },
    {
     "ref": "bbc_football#12",
     "title": "Football's hidden climate costs - could clubs go out of business?",
     "published": "2026-12-08T12:54:30+00:00",
     "summary": "A potential future financial threat to clubs is emerging as football grapples with rising weather-related costs, insurance pressures and the challenge of adapting to a changing climate."
    },
    {
     "ref": "bbc_football#13",
     "title": "When is the Women's World Cup draw and how does it work?",
     "published": "2026-12-08T11:33:47+00:00",
     "summary": "Our Ask Me Anything team tell you all you need to know ahead of the Women's World Cup draw."
    },
    {
     "ref": "bbc_football#14",
     "title": "When is the Women's World Cup draw and how does it work?",
     "published": "2026-12-08T11:33:47+00:00",
     "summary": "Our Ask Me Anything team tell you all you need to know ahead of the Women's World Cup draw."
    },
    {
     "ref": "bbc_football#15",
     "title": "'He changed everything' - the man who had Juve adopt Notts' black & white",
     "published": "2026-12-08T11:01:45+00:00",
     "summary": "As the man responsible for Juventus playing in their iconic black and white kit is is honoured in his home city of Nottingham, BBC Sport explores the impact Tom Gordon Savage had on the Italian club."
    },
    {
     "ref": "bbc_football#16",
     "title": "Premier League",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "We examine the 958-page judgement that reveals the details behind Man City's charges."
    },
    {
     "ref": "bbc_football#17",
     "title": "Northampton name ex-York boss Maynard as manager",
     "published": "2026-12-08T10:48:43+00:00",
     "summary": "Northampton Town appoint former York City boss Stuart Maynard as their new manager."
    },
    {
     "ref": "bbc_football#18",
     "title": "Watch: Rangers go top by beating Hibs amid controversy",
     "published": "2026-12-08T09:04:50+00:00",
     "summary": "Watch highlights and analysis on Sportscene as Rangers go back to the top of the Scottish Premiership with a controversial 2-1 win away to Hibernian."
    },
    {
     "ref": "bbc_football#19",
     "title": "Watch: Rangers go top by beating Hibs amid controversy",
     "published": "2026-12-08T09:04:50+00:00",
     "summary": "Watch highlights and analysis on Sportscene as Rangers go back to the top of the Scottish Premiership with a controversial 2-1 win away to Hibernian."
    },
    {
     "ref": "bbc_football#20",
     "title": "Is Rodri Barca's missing piece of Champions League jigsaw?",
     "published": "2026-12-08T08:46:12+00:00",
     "summary": "Rodri's Barcelona take on his former club Manchester City as the La Liga leaders aim to translate their domestic promise into European success."
    },
    {
     "ref": "bbc_football#21",
     "title": "Arsenal midfielder Rice commits to new long-term contract",
     "published": "2026-12-08T08:11:06+00:00",
     "summary": "Arsenal midfielder Declan Rice signs a new long-term contract which commits him to the club until 2031."
    },
    {
     "ref": "bbc_football#22",
     "title": "Listen: Rangers win, Hibs rage while Scotland have mountain to climb",
     "published": "2026-12-08T08:00:00+00:00",
     "summary": "Penalty controversy, David Gray's Killie appointment and Scotland's Euro 2028 hopes."
    },
    {
     "ref": "bbc_football#23",
     "title": "'Celtic eye £6m-rated Hacken teen Doumbia' - gossip",
     "published": "2026-12-08T07:23:40+00:00",
     "summary": "Celtic are reportedly interested in Hacken midfielder Abdoulaye Doumbia, while Rangers' Oscar Cortes is linked with a number of clubs in South America and Europe."
    },
    {
     "ref": "bbc_football#24",
     "title": "Messi considering future 'year by year'",
     "published": "2026-12-08T07:22:25+00:00",
     "summary": "Lionel Messi says he will make a decision on his retirement on a \"year by year\" basis as he seeks to rediscover his love of the game following \"six very difficult months\"."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Celtics beat Hawks to reach NBA Cup final behind Tatum's season-high 7 3s",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "Jayson Tatum scored 33 points, making a season-high seven 3-pointers, and the Boston Celtics beat the Atlanta Hawks 111-97 on Tuesday night to advance to the NBA Cup final."
    },
    {
     "ref": "espn_nba#1",
     "title": "Sources: Walmart heiress favorite to win bid for NBA's Vegas team at $10.5B",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "Nancy Walton Laurie and Bill Laurie have emerged as the leaders to win the bid for ownership of the NBA's Las Vegas expansion franchise, sources told ESPN on Tuesday."
    },
    {
     "ref": "espn_nba#2",
     "title": "Raptors' Kawhi: 'Frustrating' to be sidelined with knee swelling",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "Kawhi Leonard (knee) says it's frustrating not to be able to help Toronto win, but he's crediting his teammates for playing well without him."
    },
    {
     "ref": "espn_nba#3",
     "title": "Continuance in Jeanie Buss lawsuit against siblings in Lakers sale",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "On Tuesday morning, Judge Lynn Healey Scaduto of the Superior Court of Los Angeles County ordered a continuance of hearing for Jeanie Buss' lawsuit against her siblings for voting to sell the Buss family trust's interest in the team without her consent."
    },
    {
     "ref": "espn_nba#4",
     "title": "Fever hiring Magic executive Becky Bonner to be new GM",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "The Fever have hired Magic executive Becky Bonner to be the team's new general manager."
    },
    {
     "ref": "espn_nba#5",
     "title": "After postgame hug with Poole, Draymond admits 'I was the immature one' in situation",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "Former Warriors teammates Draymond Green and Jordan Poole shared a postgame hug Monday night, with Green later acknowledging the \"hurt\" he still feels about the disintegration of their relationship after he punched Poole during a 2022 practice."
    },
    {
     "ref": "espn_nba#6",
     "title": "Porter's claims NBA knew about gambling addiction 'not accurate,' league says",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "The NBA disputes Jontay Porter's claims that it knew about his gambling addiction before he participated in a prop-fixing scheme, with a league spokesperson telling ESPN that Porter \"violated the NBA's most fundamental integrity rule.\""
    },
    {
     "ref": "espn_nba#7",
     "title": "🏀 New 2027 mock draft: Predicting all 60 picks",
     "published": "2026-12-09T03:18:10+00:00",
     "summary": "Which top prospects are making early waves ahead of the 2027 NBA draft, and which need more time to develop?"
    },
    {
     "ref": "espn_nba#8",
     "title": "Follow live: Wemby imposing his will early, extends Spurs' lead over Grizzlies",
     "published": "2026-12-09T03:14:00+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_nba#9",
     "title": "Shams' NBA buzz: What we're hearing on AD, expansion and more",
     "published": "2026-12-08T20:45:39+00:00",
     "summary": "As the NBA trade season nears, the future of Anthony Davis is in focus again. Here's everything Shams is hearing."
    },
    {
     "ref": "espn_nba#10",
     "title": "NBA buzz: Latest news, updates and intel for the season",
     "published": "2026-12-08T20:45:19+00:00",
     "summary": "News, rumblings and analysis from ESPN's insiders on the latest happenings in the NBA."
    },
    {
     "ref": "espn_nba#11",
     "title": "What if Chris Paul had joined the Lakers 15 years ago? The 12 wild ripple effects on NBA stars",
     "published": "2026-12-08T19:23:04+00:00",
     "summary": "On the 15th anniversary of the Paul trade that never happened, let's examine the trajectories of 12 stars who could've had very different careers."
    },
    {
     "ref": "espn_nba#12",
     "title": "What the Lakers need from their now-unquestioned No. 2: Austin Reaves",
     "published": "2026-12-08T19:23:03+00:00",
     "summary": "With Luka Doncic on a historic pace, the Lakers and Reaves both know his role must expand."
    },
    {
     "ref": "espn_nba#13",
     "title": "Eric Karabell on what's going on in OKC? Plus Domantas Sabonis, Zach Edey and more",
     "published": "2026-12-08T18:14:15+00:00",
     "summary": "Eric Karabell empties out the notebook with all that he's noticing around the NBA and what it means for fantasy."
    },
    {
     "ref": "espn_nba#14",
     "title": "Five NBA blockbusters that shouldn't wait for February",
     "published": "2026-12-07T10:29:43+00:00",
     "summary": "NBA trade season is fast approaching. Let's examine five major moves that shouldn't wait until February's deadline."
    },
    {
     "ref": "espn_nba#15",
     "title": "Grading the Murray-Green trade: Why the Pelicans get a C",
     "published": "2026-12-07T10:29:43+00:00",
     "summary": "We're grading the biggest NBA trades of the season, including the deal that sent Jalen Green to New Orleans and Dejounte Murray to Phoenix."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Højlund appears to shush manager Allegri after scoring in Napoli win",
     "published": "2026-12-09T00:32:39+00:00",
     "summary": "Rasmus Højlund appeared to issue a rebuke to his coach after opening the scoring for Napoli against Club Brugge in the Champions League on Tuesday."
    },
    {
     "ref": "espn_soccer#1",
     "title": "'Greedy' Wrexham eager for more after closing in on Championship playoff places",
     "published": "2026-12-09T00:32:39+00:00",
     "summary": "Wrexham coach David Jones said his side are \"greedy\" and want more after George Thomason's spectacular strike and a late header from Jacques Ekomie gave the Dragons a 2-0 victory over Charlton at the Racecourse Ground."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Man City chief issues defiant response to damning report on financial breaches",
     "published": "2026-12-09T00:32:39+00:00",
     "summary": "Manchester City CEO Ferran Soriano said he is not concerned about potential sanctions after the release of a full report on alleged financial rule-breaking."
    },
    {
     "ref": "espn_soccer#3",
     "title": "'All good kid': Ronaldo forgives teammate who denied star 989th goal",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "Cristiano Ronaldo went without a goal on Tuesday in Qatar, but Al Nassr still beat Al-Gharafa 3-1 in the AFC Champions League Elite clash."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Rodri calls Barça win over former team Man City 'special' and 'emotional'",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#5",
     "title": "'Adapt to circumstances': Man United arrive early for UCL draw after fan protests",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "Manchester United changed their pre-match preparations for the Champions League draw against RB Leipzig after fan protests disrupted the build-up to their win over Coventry."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Home humiliation: Bayern lose historic UCL marks in 5-3 shocker to Slavia",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "Bayern Munich's Champions League home unbeaten record ended Tuesday after Slavia Prague stunned the European powerhouse 5-3 at the Allianz Arena."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Sources: Ex-Galaxy, Ireland star Keane top candidate for NYCFC coach job",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "Former LA Galaxy and Republic of Ireland star Robbie Keane is the leading candidate to become New York City FC's new head coach, sources confirmed to ESPN."
    },
    {
     "ref": "espn_soccer#8",
     "title": "🤯 Lionel Messi has his own Barbie",
     "published": "2026-12-09T00:32:38+00:00",
     "summary": "You've watched Lionel Messi for years, but now you can bring him home with you in a brand-new way: as a Barbie doll."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Rodri reminds Man City what they lost as Barcelona earn statement win",
     "published": "2026-12-09T00:28:14+00:00",
     "summary": "Man City's three big-money midfield signings weren't enough to replace Rodri, who ran the show for Barcelona in a hard-fought Champions League win."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Man United's relegation scrap takes precedence over Champions League draw",
     "published": "2026-12-09T00:28:14+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#11",
     "title": "Transfer rumors, news: Man United, Chelsea keen on Como's Baturina",
     "published": "2026-12-08T22:32:24+00:00",
     "summary": "Two Premier League giants are looking to boost their midfield by signing Como's Martin Baturina. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Welcome to Manchester: The Premier League's capital of chaos",
     "published": "2026-12-08T09:21:55+00:00",
     "summary": "\"Madchester United\" and \"Shamchester City\" are living through a period that has tarnished their reputations. They are two completely different stories, but both are rooted in money and the actions of their senior officials and owners."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Messi struggled to find 'joy' on pitch after father's death",
     "published": "2026-12-08T09:13:24+00:00",
     "summary": "Lionel Messi said Monday he struggled to find happiness playing football following the death of his father, Jorge Messi, in August, as he looked back on a difficult 2026 campaign with Inter Miami CF."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Ranking every Women's World Cup mascot: From Brazil 2027's Zanara to USA '99's Nutmeg",
     "published": "2026-12-08T09:03:29+00:00",
     "summary": "As Zanara is revealed as the face of Brazil 2027, here's our ranking of every mascot ever used for a Women's World Cup, from worst to first."
    },
    {
     "ref": "espn_soccer#15",
     "title": "Women's World Cup draw: How it works, why U.S. could face Spain in semifinals",
     "published": "2026-12-08T08:46:45+00:00",
     "summary": "Here's everything you need to know about Friday's draw, from seedings to what U.S. fans should be watching for."
    },
    {
     "ref": "espn_soccer#16",
     "title": "What the Premier League's 958-page report tells us, and what it doesn't",
     "published": "2026-12-08T08:36:39+00:00",
     "summary": "On Sunday, the Premier League released the full report of the case that resulted in Man City being found guilty of hundreds of financial charges."
    },
    {
     "ref": "espn_soccer#17",
     "title": "Conference semifinal talking points: Final four on the verge of first MLS Cup",
     "published": "2026-12-08T08:36:29+00:00",
     "summary": "The last four standing in the MLS Cup playoffs have never lifted the trophy before. How did they get this far? ESPN looks back at the conference semis."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Every eliminated team: What worked and what didn't in 2026, what needs improving in 2027?",
     "published": "2026-12-08T08:36:29+00:00",
     "summary": "After every team is eliminated from postseason contention, we detail the best and worst of their seasons."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Spurs rising, Arsenal waning after derby draw? Man United win after fan protests",
     "published": "2026-12-08T01:40:36+00:00",
     "summary": "Arsenal are still overwhelming title favorites again this season, but Tottenham showed they are very much on the way back up. Plus: An 11-goal LaLiga thriller and a Man United fan protest."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "New York City FC (INFERNO) v Inter Miami CF (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T03:27:24+00:00",
     "summary": "New York City FC (INFERNO) v Inter Miami CF (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T03:27:23+00:00",
     "summary": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T01:26:59+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (DANTE) v LA Galaxy (GLORY) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T01:26:54+00:00",
     "summary": "Inter Miami CF (DANTE) v LA Galaxy (GLORY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Whitecaps FC (FAITH) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T00:14:39+00:00",
     "summary": "Whitecaps FC (FAITH) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi and Inter Miami accused of getting special treatment as two MLS rivals make explosive refereei... - World Soccer Talk",
     "published": "2026-12-09T00:02:18+00:00",
     "summary": "Lionel Messi and Inter Miami accused of getting special treatment as two MLS rivals make explosive refereei... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Lionel Messi taking future ‘year by year’ but commits to Inter Miami for 2027 - The Guardian",
     "published": "2026-12-08T23:57:00+00:00",
     "summary": "Lionel Messi taking future ‘year by year’ but commits to Inter Miami for 2027 The Guardian"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (EXECUTIONER) v New York City FC (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T23:34:21+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v New York City FC (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (EXECUTIONER) v Atlanta United (SALAMANDER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:10+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v Atlanta United (SALAMANDER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "New York City FC (EDEN) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:09+00:00",
     "summary": "New York City FC (EDEN) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "LA Galaxy (THREAT) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:09+00:00",
     "summary": "LA Galaxy (THREAT) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi reflects on Inter Miami’s mistakes in disappointing 2026 season, sets goals for 2027 sprint se... - World Soccer Talk",
     "published": "2026-12-08T22:14:52+00:00",
     "summary": "Lionel Messi reflects on Inter Miami’s mistakes in disappointing 2026 season, sets goals for 2027 sprint se... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Messi says his father's death hurt his performance for Inter Miami and Argentina - Click2Houston",
     "published": "2026-12-08T22:14:50+00:00",
     "summary": "Messi says his father's death hurt his performance for Inter Miami and Argentina Click2Houston"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Messi will play for Miami in 2027 - NST Online",
     "published": "2026-12-08T22:00:19+00:00",
     "summary": "Messi will play for Miami in 2027 NST Online"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi has his own Barbie: Inter Miami star joins Kenbassador Collection - ESPN La Crosse 105.5",
     "published": "2026-12-08T21:51:43+00:00",
     "summary": "Lionel Messi has his own Barbie: Inter Miami star joins Kenbassador Collection ESPN La Crosse 105.5"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "‘Honestly’—Lionel Messi Drops Telling Hint on Inter Miami Future As Retirement Looms - LiveScore",
     "published": "2026-12-08T21:14:27+00:00",
     "summary": "‘Honestly’—Lionel Messi Drops Telling Hint on Inter Miami Future As Retirement Looms LiveScore"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami Launches Holiday Tours of Its New Stadium - beIN SPORTS",
     "published": "2026-12-08T20:56:00+00:00",
     "summary": "Inter Miami Launches Holiday Tours of Its New Stadium beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Messi shows sympathy for referees with a direct message and hails the impact of La Masia - Goal.com",
     "published": "2026-12-08T20:34:15+00:00",
     "summary": "Messi shows sympathy for referees with a direct message and hails the impact of La Masia Goal.com"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Lionel Messi has his own Barbie: Inter Miami star joins Kenbassador Collection - ESPN",
     "published": "2026-12-08T20:06:00+00:00",
     "summary": "Lionel Messi has his own Barbie: Inter Miami star joins Kenbassador Collection ESPN"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "\"The Second Half Of The Year Was Very Difficult For Me” Lionel Messi Opens Up After Tragic Year - Sportscape Magazine",
     "published": "2026-12-08T19:28:52+00:00",
     "summary": "\"The Second Half Of The Year Was Very Difficult For Me” Lionel Messi Opens Up After Tragic Year Sportscape Magazine"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami open Nu Stadium behind-the-scenes tours from December 16 - 懂球帝",
     "published": "2026-12-08T18:48:00+00:00",
     "summary": "Inter Miami open Nu Stadium behind-the-scenes tours from December 16 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi to stay at Inter Miami next season, Romano reports - Digg",
     "published": "2026-12-08T18:39:53+00:00",
     "summary": "Messi to stay at Inter Miami next season, Romano reports Digg"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi Says Father's Death Hurt Performance For Inter Miami, Argentina - FOX Sports",
     "published": "2026-12-08T18:16:22+00:00",
     "summary": "Lionel Messi Says Father's Death Hurt Performance For Inter Miami, Argentina FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami CF forward Leo Messi (10) walks upfield during Game 2 of the MLS Cup Playoffs first round against the Columbus Crew - Lake Geneva News",
     "published": "2026-12-08T18:12:55+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) walks upfield during Game 2 of the MLS Cup Playoffs first round against the Columbus Crew Lake Geneva News"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF forward Leo Messi (10) walks upfield during Game 2 of the MLS Cup Playoffs first round against the Columbus Crew - Arizona Daily Star",
     "published": "2026-12-08T17:50:25+00:00",
     "summary": "Inter Miami CF forward Leo Messi (10) walks upfield during Game 2 of the MLS Cup Playoffs first round against the Columbus Crew Arizona Daily Star"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "NBA REPORT Cards Deni Avdija - Yahoo Sports",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Can the Wizards Get Deni Avdija Back? - Audacy",
     "published": "2026-12-08T17:15:57+00:00",
     "summary": "Can the Wizards Get Deni Avdija Back? Audacy"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic - Yahoo Sports",
     "published": "2026-12-08T13:00:35+00:00",
     "summary": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' - HoopsHype",
     "published": "2026-12-08T09:25:00+00:00",
     "summary": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss - 懂球帝",
     "published": "2026-12-08T08:34:00+00:00",
     "summary": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ - Blazer's Edge",
     "published": "2026-12-08T03:37:00+00:00",
     "summary": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' - OregonLive.com",
     "published": "2026-12-08T02:52:00+00:00",
     "summary": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' - HoopsHype",
     "published": "2026-12-08T00:43:00+00:00",
     "summary": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard - Heavy.com",
     "published": "2026-12-07T23:02:45+00:00",
     "summary": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-07T21:43:55+00:00",
     "summary": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Israel’s First NBA All-Star: Can Avdija Repeat? - The Times of Israel",
     "published": "2026-12-07T16:40:00+00:00",
     "summary": "Israel’s First NBA All-Star: Can Avdija Repeat? The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T06:56:59+00:00",
     "summary": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T01:55:04+00:00",
     "summary": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis - 懂球帝",
     "published": "2026-12-06T18:02:00+00:00",
     "summary": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Blazers Report Card: Staff Grades After 23 Games - Sports Illustrated",
     "published": "2026-12-06T17:00:01+00:00",
     "summary": "Blazers Report Card: Staff Grades After 23 Games Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench - ClutchPoints",
     "published": "2026-12-06T16:12:18+00:00",
     "summary": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss - CBS Sports",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija News: Drops 23 in Saturday's loss - RotoWire",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Deni Avdija News: Drops 23 in Saturday's loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense - The Jerusalem Post",
     "published": "2026-12-06T14:42:30+00:00",
     "summary": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - NewsBreak: Local News & Alerts",
     "published": "2026-12-06T13:41:45+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - FantasyPros",
     "published": "2026-12-06T13:29:55+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange - AOL.com",
     "published": "2026-12-06T13:07:50+00:00",
     "summary": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Avdija, Lillard Argue as Portland Exits NBA Cup - JFeed",
     "published": "2026-12-06T11:44:06+00:00",
     "summary": "Avdija, Lillard Argue as Portland Exits NBA Cup JFeed"
    }
   ]
  }
 ]
}
</input>