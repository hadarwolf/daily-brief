Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "Premier League",
  "home": "Brentford",
  "away": "Arsenal",
  "kickoff_utc": "2026-12-02T20:15:00Z"
 },
 {
  "sport": "soccer",
  "competition": "Primera Division",
  "home": "Barça",
  "away": "Atleti",
  "kickoff_utc": "2026-12-02T20:30:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Oklahoma City Thunder",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-03T01:00:00.000Z"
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
     "competition": "Premier League",
     "kickoff_utc": "2026-12-01T20:00:00Z",
     "home": "Coventry City",
     "away": "Ipswich Town",
     "status": "FINISHED",
     "score": "2-0"
    }
   ],
   "today": [
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-02T18:00:00Z",
     "home": "Real Sociedad",
     "away": "Real Madrid",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Hull City",
     "away": "Nottingham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Liverpool",
     "away": "Sunderland",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Man City",
     "away": "Leeds United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T19:30:00Z",
     "home": "Chelsea",
     "away": "Crystal Palace",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Newcastle",
     "away": "Man United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Aston Villa",
     "away": "Everton",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Brentford",
     "away": "Arsenal",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-02T20:15:00Z",
     "home": "Bournemouth",
     "away": "Brighton Hove",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-02T20:30:00Z",
     "home": "Barça",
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
     "played": 12,
     "pts": 29,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 12,
     "pts": 23,
     "gd": 8
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 12,
     "pts": 22,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 12,
     "pts": 22,
     "gd": 8
    },
    {
     "pos": 5,
     "team": "Bournemouth",
     "played": 12,
     "pts": 21,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 12,
     "pts": 20,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 14,
     "pts": 39,
     "gd": 40
    },
    {
     "pos": 2,
     "team": "Atleti",
     "played": 14,
     "pts": 34,
     "gd": 17
    },
    {
     "pos": 3,
     "team": "Real Madrid",
     "played": 14,
     "pts": 33,
     "gd": 21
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
     "played": 14,
     "pts": 22,
     "gd": -2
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
      "competition": "Premier League",
      "kickoff_utc": "2026-11-21T17:30:00Z",
      "home": "Newcastle",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "2-2"
     },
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
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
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
      "kickoff_utc": "2026-11-22T13:00:00Z",
      "home": "Barça",
      "away": "Villarreal",
      "status": "FINISHED",
      "score": "3-2"
     },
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
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-05T20:00:00Z",
      "home": "Barça",
      "away": "Celta",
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
    "away": "Indiana Pacers",
    "score": "107-124",
    "status": "Final"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Memphis Grizzlies",
    "score": "103-97",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Atlanta Hawks",
    "score": "105-100",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "New York Knicks",
    "score": "123-117",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "Toronto Raptors",
    "score": "99-96",
    "status": "4th Qtr"
   },
   {
    "home": "Phoenix Suns",
    "away": "LA Clippers",
    "score": "57-69",
    "status": "3rd Qtr"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-02T04:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Utah Jazz",
    "score": "34-18",
    "status": "2nd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Detroit Pistons",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-03T00:00:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-03T00:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-03T00:30:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-03T02:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-03T03:30:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-03T01:00:00Z"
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
     "title": "Neymar 'never wanted to leave' PSG after Mbappe fallout",
     "published": "2026-12-02T00:07:32+00:00",
     "summary": "Neymar says he never wanted to leave Paris St-Germain and that his deteriorating relationship with Kylian Mbappe contributed to his exit in 2023."
    },
    {
     "ref": "bbc_football#1",
     "title": "From non-league to Premier League - Thomas-Asante relishes fairytale rise",
     "published": "2026-12-01T23:44:40+00:00",
     "summary": "Coventry City striker Brandon Thomas-Asante scores his first Premier League goals against Ipswich to complete fairytale rise from non-league."
    },
    {
     "ref": "bbc_football#2",
     "title": "Lampard praises 'invaluable' match-winner Thomas-Asante",
     "published": "2026-12-01T23:08:31+00:00",
     "summary": "Coventry City manager Frank Lampard praises Brandon Thomas-Asante's \"invaluable\" contribution after his two goals secure a \"big three points\" for the Sky Blues against Ipswich Town."
    },
    {
     "ref": "bbc_football#3",
     "title": "Thomas-Asante double earns Coventry win over Ipswich",
     "published": "2026-12-01T22:54:12+00:00",
     "summary": "Brandon Thomas-Asante's double secures a vital win for Coventry City over Ipswich Town in the Premier League. The Sky Blues move up to 14th place and six points clear of the relegation zone after the 2-0 victory."
    },
    {
     "ref": "bbc_football#4",
     "title": "Bayern still want Ngumoha deal - Wednesday's gossip",
     "published": "2026-12-01T22:51:38+00:00",
     "summary": "Bayern Munich remain keen on Rio Ngumoha, Manchester United interested in Spain striker and Getafe would consider Alejandro Garnacho return."
    },
    {
     "ref": "bbc_football#5",
     "title": "What did we learn from NI's friendlies against Greece?",
     "published": "2026-12-01T22:47:03+00:00",
     "summary": "BBC Sport NI explores some of the main talking points following Northern Ireland's double-header against Greece."
    },
    {
     "ref": "bbc_football#6",
     "title": "Bullish Wilkinson says Wales can still reach World Cup",
     "published": "2026-12-01T22:35:45+00:00",
     "summary": "Rhian Wilkinson insists Wales remain right in the hunt for a place at next year's Women's World Cup despite a home defeat by Norway in their play-off final first leg."
    },
    {
     "ref": "bbc_football#7",
     "title": "Highlights: Scotland 0-2 Sweden",
     "published": "2026-12-01T22:21:46+00:00",
     "summary": "Scotland face an uphill task in their Women's World Cup play-off after losing the first leg at home to Sweden."
    },
    {
     "ref": "bbc_football#8",
     "title": "Norway comeback sinks Wales in World Cup play-off",
     "published": "2026-12-01T21:39:47+00:00",
     "summary": "Watch highlights as Norway hit back to beat Wales in World Cup qualification in Cardiff."
    },
    {
     "ref": "bbc_football#9",
     "title": "Have England made most of lengthy World Cup qualification?",
     "published": "2026-12-01T21:38:17+00:00",
     "summary": "England have one foot in the 2027 Women's World Cup finals having beaten Ukraine 4-0 in the first leg of their play-off final."
    },
    {
     "ref": "bbc_football#10",
     "title": "Have England made most of lengthy World Cup qualification?",
     "published": "2026-12-01T21:38:17+00:00",
     "summary": "England have one foot in the 2027 Women's World Cup finals having beaten Ukraine 4-0 in the first leg of their play-off final."
    },
    {
     "ref": "bbc_football#11",
     "title": "Republic of Ireland's first-leg display 'deserves credit' - Ward",
     "published": "2026-12-01T21:24:15+00:00",
     "summary": "Republic of Ireland boss Carla Ward says her side \"dug deep and stuck together\" in their 1-0 Women's World Cup play-off first leg victory against Poland."
    },
    {
     "ref": "bbc_football#12",
     "title": "Republic of Ireland's first-leg display 'deserves credit' - Ward",
     "published": "2026-12-01T21:24:15+00:00",
     "summary": "Republic of Ireland boss Carla Ward says her side \"dug deep and stuck together\" in their 1-0 Women's World Cup play-off first leg victory against Poland."
    },
    {
     "ref": "bbc_football#13",
     "title": "Freedman in talks over Forest sporting director job",
     "published": "2026-12-01T20:55:47+00:00",
     "summary": "Nottingham Forest are in talks with Dougie Freedman over becoming the club's new sporting director."
    },
    {
     "ref": "bbc_football#14",
     "title": "Football Daily",
     "published": "2026-12-01T20:11:00+00:00",
     "summary": "Reaction to Jason Wilcox's sacking from Manchester United."
    },
    {
     "ref": "bbc_football#15",
     "title": "Wilcox out, anyone else? What does it mean for Pochettino and Man Utd?",
     "published": "2026-12-01T19:34:05+00:00",
     "summary": "Manchester United director of football Jason Wilcox has followed head coach Michael Carrick out of the club. What is going on at Old Trafford?"
    },
    {
     "ref": "bbc_football#16",
     "title": "Highlights: Northern Ireland beat Greece in friendly",
     "published": "2026-12-01T18:56:56+00:00",
     "summary": "Watch highlights as Northern Ireland beat Greece 4-1 in a friendly international at Inver Park."
    },
    {
     "ref": "bbc_football#17",
     "title": "Manager ins and outs - 2026-27",
     "published": "2026-12-01T18:16:46+00:00",
     "summary": "BBC Sport tracks all the manager ins and outs in the Premier League, Scottish Premiership, Women's Super League, English Football League and National League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Former Man Utd coach Binnion named Blackpool boss",
     "published": "2026-12-01T18:08:58+00:00",
     "summary": "The 40-year-old, who also coached at Sheffield United's academy, replaces Ian Evatt who was sacked last month."
    },
    {
     "ref": "bbc_football#19",
     "title": "'Bellingham would never lie' - Mourinho defends red card",
     "published": "2026-12-01T17:21:50+00:00",
     "summary": "Jose Mourinho says Jude Bellingham \"would never lie\" to him as Real Madrid hope to have his red card against Alaves overturned."
    },
    {
     "ref": "bbc_football#20",
     "title": "Chelsea fans 'entitled' to boo Fofana, says boss Alonso",
     "published": "2026-12-01T17:19:10+00:00",
     "summary": "Chelsea manager Xabi Alonso says their fans are \"entitled to those reactions\" after booing Wesley Fofana during Friday's loss at Nottingham Forest."
    },
    {
     "ref": "bbc_football#21",
     "title": "Rodgers fostered division at Celtic for own ends, claims Desmond",
     "published": "2026-12-01T17:12:13+00:00",
     "summary": "Ross Desmond claims Brendan Rodgers was in talks over a move to Saudi Arabia before resigning as Celtic manager and deliberately sowing division between fans and the board to hasten his departure last year."
    },
    {
     "ref": "bbc_football#22",
     "title": "Man Utd director of football Wilcox leaves club",
     "published": "2026-12-01T16:32:47+00:00",
     "summary": "Manchester United director of football Jason Wilcox leaves the club after two and a half years with the Premier League strugglers."
    },
    {
     "ref": "bbc_football#23",
     "title": "Arsenal 'owed a lot' by VAR - Arteta",
     "published": "2026-12-01T16:26:36+00:00",
     "summary": "Mikel Arteta has said that Arsenal are \"still owed a lot\" of decisions in their favour after backlash against the Viktor Gyokeres handball incident."
    },
    {
     "ref": "bbc_football#24",
     "title": "Why will Arteta not be on touchline for Brentford v Arsenal?",
     "published": "2026-12-01T16:09:22+00:00",
     "summary": "Our Ask Me Anything team explain how manager touchline bans work."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - New Castle News",
     "published": "2026-12-02T00:12:54+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez New Castle News"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi earns 3rd consecutive Best XI selection after high-octane scoring season with Inter Miami - WSVN",
     "published": "2026-12-01T23:52:15+00:00",
     "summary": "Messi earns 3rd consecutive Best XI selection after high-octane scoring season with Inter Miami WSVN"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Major League Soccer - Goal.com",
     "published": "2026-12-01T23:30:56+00:00",
     "summary": "Major League Soccer Goal.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "\"A corrective revolution to help Messi\": seven players on the verge of leaving Inter Miami after a disappointing season - Goal.com",
     "published": "2026-12-01T22:33:25+00:00",
     "summary": "\"A corrective revolution to help Messi\": seven players on the verge of leaving Inter Miami after a disappointing season Goal.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "What’s Next for Robert Lewandowski After Shocking Trophyless MLS Playoff Exit? - Yahoo Sports",
     "published": "2026-12-01T22:01:00+00:00",
     "summary": "What’s Next for Robert Lewandowski After Shocking Trophyless MLS Playoff Exit? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "SOCCER-USA-MIA-CLB/ - SCNow",
     "published": "2026-12-01T21:35:13+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ SCNow"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami Lionel Messi leads 2026 MLS Best XI - ARYnews.tv",
     "published": "2026-12-01T20:49:16+00:00",
     "summary": "Inter Miami Lionel Messi leads 2026 MLS Best XI ARYnews.tv"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "SOCCER-USA-MIA-CLB/ - Press of Atlantic City",
     "published": "2026-12-01T20:40:03+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Press of Atlantic City"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Lionel Messi’s Inter Miami lose their Concacaf Champions Cup bye as Round One window for 2027 is revealed - World Soccer Talk",
     "published": "2026-12-01T20:35:48+00:00",
     "summary": "Lionel Messi’s Inter Miami lose their Concacaf Champions Cup bye as Round One window for 2027 is revealed World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Messi heads MLS Best XI despite first round exit - Pulse Nigeria",
     "published": "2026-12-01T20:21:52+00:00",
     "summary": "Messi heads MLS Best XI despite first round exit Pulse Nigeria"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "SOCCER-USA-MIA-CLB/ - Wisconsin State Journal",
     "published": "2026-12-01T20:17:32+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Wisconsin State Journal"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "SOCCER-USA-MIA-CLB/ - Arizona Daily Star",
     "published": "2026-12-01T20:13:10+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Arizona Daily Star"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Columbus boots Messi’s Miami from MLS playoffs with a 92nd-minute winner - Digg",
     "published": "2026-12-01T20:01:03+00:00",
     "summary": "Columbus boots Messi’s Miami from MLS playoffs with a 92nd-minute winner Digg"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "SOCCER-USA-MIA-CLB/ - Tulsa World",
     "published": "2026-12-01T19:57:11+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Tulsa World"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "SOCCER-USA-MIA-CLB/ - Winston-Salem Journal",
     "published": "2026-12-01T19:53:08+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Winston-Salem Journal"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "SOCCER-USA-MIA-CLB/ - Roanoke Times",
     "published": "2026-12-01T19:51:43+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Roanoke Times"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon - Bolavip US",
     "published": "2026-12-01T18:56:40+00:00",
     "summary": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats - World Soccer Talk",
     "published": "2026-12-01T18:42:52+00:00",
     "summary": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Messi leads MLS Best XI for 2026 for third consecutive season - Elbotola",
     "published": "2026-12-01T18:40:00+00:00",
     "summary": "Messi leads MLS Best XI for 2026 for third consecutive season Elbotola"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms - HotNewHipHop",
     "published": "2026-12-01T18:24:10+00:00",
     "summary": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms HotNewHipHop"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi in MLS best XI for third straight season; Full list of players - Sportstar",
     "published": "2026-12-01T17:57:22+00:00",
     "summary": "Messi in MLS best XI for third straight season; Full list of players Sportstar"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami - Bolavip US",
     "published": "2026-12-01T17:56:47+00:00",
     "summary": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years - Goal.com",
     "published": "2026-12-01T17:41:55+00:00",
     "summary": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years Goal.com"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Leo Messi named to the 2026 MLS Best XI - beIN SPORTS",
     "published": "2026-12-01T17:34:30+00:00",
     "summary": "Leo Messi named to the 2026 MLS Best XI beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Third time in a row! Lionel Messi makes MLS Best XI again after record-setting season - The Times of India",
     "published": "2026-12-01T17:23:00+00:00",
     "summary": "Third time in a row! Lionel Messi makes MLS Best XI again after record-setting season The Times of India"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Minnesota Timberwolves @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-02T02:53:41+00:00",
     "summary": "Minnesota Timberwolves @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija (thigh) available Tuesday - FantasyPros",
     "published": "2026-12-02T02:43:00+00:00",
     "summary": "Deni Avdija (thigh) available Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball - RotoBaller",
     "published": "2026-12-02T02:39:24+00:00",
     "summary": "Deni Avdija Cleared to Face Minnesota - NBA News | Fantasy Basketball RotoBaller"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija (thigh) upgraded to available Tuesday - NBC Sports",
     "published": "2026-12-02T02:31:30+00:00",
     "summary": "Deni Avdija (thigh) upgraded to available Tuesday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed - BasketNews.com",
     "published": "2026-12-02T02:22:00+00:00",
     "summary": "Deni Avdija huge final injury status for Blazers vs Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers' Deni Avdija: Available versus Minnesota - CBS Sports",
     "published": "2026-12-02T02:19:41+00:00",
     "summary": "Trail Blazers' Deni Avdija: Available versus Minnesota CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija’s Star Continues to Rise Nationally - Blazer's Edge",
     "published": "2026-12-01T20:50:51+00:00",
     "summary": "Deni Avdija’s Star Continues to Rise Nationally Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance - ClutchPoints",
     "published": "2026-12-01T19:41:52+00:00",
     "summary": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming - FanSided",
     "published": "2026-12-01T19:38:42+00:00",
     "summary": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming FanSided"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - roundtable.io",
     "published": "2026-12-01T18:34:50+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - Yahoo Sports",
     "published": "2026-12-01T18:32:49+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through - roundtable.io",
     "published": "2026-12-01T18:32:49+00:00",
     "summary": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing - Wiz of Awes",
     "published": "2026-12-01T17:30:59+00:00",
     "summary": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Portland Trail Blazers Release Injury Report vs. Minnesota Timberwolves (Dec. 1) - Heavy.com",
     "published": "2026-12-01T12:25:24+00:00",
     "summary": "Portland Trail Blazers Release Injury Report vs. Minnesota Timberwolves (Dec. 1) Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija (thigh) questionable Tuesday vs. MIN - NBC Sports",
     "published": "2026-12-01T09:43:12+00:00",
     "summary": "Deni Avdija (thigh) questionable Tuesday vs. MIN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija injury update ahead of Timberwolves - TalkBasket.net",
     "published": "2026-12-01T09:13:11+00:00",
     "summary": "Deni Avdija injury update ahead of Timberwolves TalkBasket.net"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija: stats, news, and records - BasketNews.com",
     "published": "2026-12-01T02:36:59+00:00",
     "summary": "Deni Avdija: stats, news, and records BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "How Deni Avdija's Potential Absence Could Affect Blazers - Sports Illustrated",
     "published": "2026-12-01T02:00:00+00:00",
     "summary": "How Deni Avdija's Potential Absence Could Affect Blazers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Blazers say Deni Avdija (Quad Contusion) is … - Yahoo Sports",
     "published": "2026-12-01T01:15:00+00:00",
     "summary": "Blazers say Deni Avdija (Quad Contusion) is … Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit - Heavy.com",
     "published": "2026-12-01T00:33:00+00:00",
     "summary": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed - BasketNews.com",
     "published": "2026-12-01T00:23:00+00:00",
     "summary": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers' Deni Avdija: Questionable for Tuesday - CBS Sports",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Trail Blazers' Deni Avdija: Questionable for Tuesday CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija Injury: Questionable for Tuesday - RotoWire",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Deni Avdija Injury: Questionable for Tuesday RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija Injury Update: Trail Blazers Star Exits Pelicans Game - NewsBreak: Local News & Alerts",
     "published": "2026-11-30T22:25:04+00:00",
     "summary": "Deni Avdija Injury Update: Trail Blazers Star Exits Pelicans Game NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post - UA.NEWS",
     "published": "2026-11-30T22:24:40+00:00",
     "summary": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post UA.NEWS"
    }
   ]
  }
 ]
}
</input>