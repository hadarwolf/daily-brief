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
   "yesterday": [],
   "today": [
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-11T19:30:00Z",
     "home": "HSV",
     "away": "Schalke",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-11T19:45:00Z",
     "home": "Udinese",
     "away": "Frosinone",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-11T19:45:00Z",
     "home": "Auxerre",
     "away": "Toulouse",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-11T20:00:00Z",
     "home": "Bolton",
     "away": "Wrexham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-11T20:00:00Z",
     "home": "Elche",
     "away": "Sevilla FC",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-11T20:15:00Z",
     "home": "Acad. Viseu",
     "away": "Arouca",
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
     "team": "Athletic",
     "played": 15,
     "pts": 23,
     "gd": 9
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
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "FINISHED",
      "score": "2-4"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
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
    "home": "Charlotte Hornets",
    "away": "New York Knicks",
    "score": "103-114",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Chicago Bulls",
    "score": "101-106",
    "status": "Final"
   },
   {
    "home": "Washington Wizards",
    "away": "Indiana Pacers",
    "score": "106-105",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "New Orleans Pelicans",
    "score": "121-116",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Cleveland Cavaliers",
    "score": "139-89",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Toronto Raptors",
    "score": "119-130",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Oklahoma City Thunder",
    "score": "104-123",
    "status": "Final"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": "142-117",
    "status": "Final"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Utah Jazz",
    "score": "119-120",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": "109-106",
    "status": "Final"
   },
   {
    "home": "LA Clippers",
    "away": "Houston Rockets",
    "score": "113-127",
    "status": "Final"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Detroit Pistons",
    "score": "93-110",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Portland Trail Blazers",
    "score": "129-95",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Boston Celtics",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-12T01:00:00Z"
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
     "title": "England drawn with Colombia for 2027 Women's World Cup",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "England drawn with Colombia for 2027 Women's World Cup",
     "published": "2026-12-11T17:44:45+00:00",
     "summary": "England are drawn with Denmark, Colombia and Morocco in their group for the 2027 Women's World Cup."
    },
    {
     "ref": "bbc_football#2",
     "title": "Clubs reminded kicking spare balls will be punished",
     "published": "2026-12-11T17:42:04+00:00",
     "summary": "The Premier League reminds clubs that players will continue to be shown yellow cards for kicking balls off cones."
    },
    {
     "ref": "bbc_football#3",
     "title": "Rosenior, a Paris derby and the Ligue 1 title race",
     "published": "2026-12-11T16:57:15+00:00",
     "summary": "Liam Rosenior takes his Paris FC side across the road to rivals PSG on Saturday with both sides having eyes on the Ligue 1 title."
    },
    {
     "ref": "bbc_football#4",
     "title": "Man Utd in 'a race to believe' - Pochettino",
     "published": "2026-12-11T16:19:28+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino says he needs results to make his players believe in his methods."
    },
    {
     "ref": "bbc_football#5",
     "title": "Football Daily",
     "published": "2026-12-11T16:10:00+00:00",
     "summary": "John Murray, Ian Dennis and Ali Bruce-Ball chat commentator life and Premier League."
    },
    {
     "ref": "bbc_football#6",
     "title": "Hibs & Rangers investigated over pyro incidents",
     "published": "2026-12-11T16:02:01+00:00",
     "summary": "Premier Sports Cup finalists Hibernian and Rangers are facing Scottish Professional Football League disciplinary proceedings after recent instances of pyrotechnics use by supporters."
    },
    {
     "ref": "bbc_football#7",
     "title": "Hibs & Rangers investigated over pyro incidents",
     "published": "2026-12-11T16:02:01+00:00",
     "summary": "Premier Sports Cup finalists Hibernian and Rangers are facing Scottish Professional Football League disciplinary proceedings after recent instances of pyrotechnics use by supporters."
    },
    {
     "ref": "bbc_football#8",
     "title": "Coventry to file report over Man Utd delay",
     "published": "2026-12-11T15:59:58+00:00",
     "summary": "Coventry intend to submit a report to the Premier League over the delayed kick-off in last Saturday's match against Manchester United."
    },
    {
     "ref": "bbc_football#9",
     "title": "Gray guards against 'knee-jerk' January decisions",
     "published": "2026-12-11T15:47:41+00:00",
     "summary": "David Gray vows not to make any \"kneejerk\" signings in January as he looks to steer Kilmarnock away from relegation trouble."
    },
    {
     "ref": "bbc_football#10",
     "title": "Gray guards against 'knee-jerk' January decisions",
     "published": "2026-12-11T15:47:41+00:00",
     "summary": "David Gray vows not to make any \"kneejerk\" signings in January as he looks to steer Kilmarnock away from relegation trouble."
    },
    {
     "ref": "bbc_football#11",
     "title": "Hibs can 'write history' in final, says Reedijk",
     "published": "2026-12-11T14:58:46+00:00",
     "summary": "Hibernian have the opportunity to \"write history\" in Sunday's Scottish League Cup final meeting with Rangers at Hampden, says manager Marink Reedijk."
    },
    {
     "ref": "bbc_football#12",
     "title": "Hibs can 'write history' in final, says Reedijk",
     "published": "2026-12-11T14:58:46+00:00",
     "summary": "Hibernian have the opportunity to \"write history\" in Sunday's Scottish League Cup final meeting with Rangers at Hampden, says manager Marink Reedijk."
    },
    {
     "ref": "bbc_football#13",
     "title": "Mansfield-Spurs and Forest-Liverpool to air on BBC",
     "published": "2026-12-11T14:42:38+00:00",
     "summary": "BBC Sport will show two FA Cup third ties live in January, with Mansfield Town's fixture against Tottenham Hotspur and Nottingham Forest's match with Liverpool selected for broadcast."
    },
    {
     "ref": "bbc_football#14",
     "title": "Middlesbrough's Lankshear set to miss festive period",
     "published": "2026-12-11T13:53:22+00:00",
     "summary": "The Championship's leading scorer Will Lankshear will miss Middlesbrough's next few games with a hamstring injury."
    },
    {
     "ref": "bbc_football#15",
     "title": "Libya bids to host Afcon in 2031 or 2033",
     "published": "2026-12-11T13:44:45+00:00",
     "summary": "Libya submits a bid to host the Africa Cup of Nations (Afcon) in 2031 or 2033 despite the country being run by two rival governments."
    },
    {
     "ref": "bbc_football#16",
     "title": "EFL preview: Smiles and frowns among ups and downs",
     "published": "2026-12-11T13:43:47+00:00",
     "summary": "BBC Sport highlights five matches to look out for in Saturday's EFL action"
    },
    {
     "ref": "bbc_football#17",
     "title": "Aberdeen & council may sign new stadium deal - gossip",
     "published": "2026-12-11T13:26:42+00:00",
     "summary": "Latest on Aberdeen stadium move and coaching departure from Kilmarnock."
    },
    {
     "ref": "bbc_football#18",
     "title": "Resurgent Wirtz named Premier League player of month",
     "published": "2026-12-11T12:46:58+00:00",
     "summary": "Liverpool legend Steven Gerrard pinpoints the reasons for playmaker Florian Wirtz's improvement in form."
    },
    {
     "ref": "bbc_football#19",
     "title": "Fulham lose King and Sessegnon for several weeks",
     "published": "2026-12-11T12:06:00+00:00",
     "summary": "Josh King and Ryan Sessegnon are facing extended periods on the sidelines after suffering injuries in Fulham's 2-2 draw with Everton on Sunday."
    },
    {
     "ref": "bbc_football#20",
     "title": "Eidur to Andri: The Gudjohnsen propelling Blackburn's promotion bid",
     "published": "2026-12-11T10:06:21+00:00",
     "summary": "Blackburn forward Andri Gudjohnsen, one of the Championship's finest finishers this term, speaks to BBC Sport about his impressive form and father Eidur's path in English football."
    },
    {
     "ref": "bbc_football#21",
     "title": "207? 77? 42? Calculating how many points Man City could be deducted",
     "published": "2026-12-11T09:48:36+00:00",
     "summary": "What kind of punishment could Man City face if their appeal against breaches of profit and sustainability rules fails?"
    },
    {
     "ref": "bbc_football#22",
     "title": "England, Spain and Kaka - what to expect from Women's World Cup draw",
     "published": "2026-12-11T09:31:57+00:00",
     "summary": "The draw for the 2027 Women's World Cup in Brazil, full of Fifa pomp and pageantry, will take place in Rio de Janeiro on Friday."
    },
    {
     "ref": "bbc_football#23",
     "title": "Podcast: Friday fan zone - VAR mayhem & Hampden showdown",
     "published": "2026-12-11T08:00:00+00:00",
     "summary": "Rangers v Hibs: revenge or redemption at Hampden?"
    },
    {
     "ref": "bbc_football#24",
     "title": "Have Newcastle made a mistake letting Woltemade go?",
     "published": "2026-12-11T07:45:43+00:00",
     "summary": "As Newcastle struggle to convert chances into wins, Nick Woltemade is making an impression at Juventus, the club he joined on loan from the Magpies."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Grading both sides of the head-scratching Nets-Pelicans trade: Why did both teams do this deal?",
     "published": "2026-12-11T18:00:18+00:00",
     "summary": "We determine the on-court impact, financial implications and beyond as the league barrels toward the Feb. 11 trade deadline."
    },
    {
     "ref": "espn_nba#1",
     "title": "Is Trey Murphy the big winner in Pelicans-Nets deal?",
     "published": "2026-12-11T17:20:43+00:00",
     "summary": "Eric Moody thinks Trey Murphy III has the most to gain after the Brooklyn Nets-New Orleans Pelicans trade."
    },
    {
     "ref": "espn_nba#2",
     "title": "'Everybody got served': The Spurs' return to the NBA Cup Final is more than revenge",
     "published": "2026-12-11T14:26:55+00:00",
     "summary": "The Spurs are back in the NBA Cup final and they're ready to amend unfinished business."
    },
    {
     "ref": "espn_nba#3",
     "title": "Sources: Nets acquiring Murphy, Poole from Pelicans for Porter, two 1st-round picks",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "The Nets are trading Michael Porter Jr., Terance Mann, two first-rounders and two second-rounders to the Pelicans for Trey Murphy III and Jordan Poole, sources said."
    },
    {
     "ref": "espn_nba#4",
     "title": "Dwyane Wade's son Zaire charged with attempted murder after June arrest",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "Zaire Wade pleaded not guilty to four charges, including attempted murder and animal cruelty, after an indictment was unsealed this week in Los Angeles."
    },
    {
     "ref": "espn_nba#5",
     "title": "Cavs' 50-point loss sparks team meeting; Harden calls for less talk, more action",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "The struggling Cavaliers held a lengthy postgame meeting after a 139-89 loss to the Heat that tied for the third-worst defeat in franchise history."
    },
    {
     "ref": "espn_nba#6",
     "title": "Sixers booed at home in 'poorest performance of the season'",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "The Sixers tied their season low in points in the 110-93 loss to the short-handed Pistons."
    },
    {
     "ref": "espn_nba#7",
     "title": "Sources: Pistons' Cunningham (knee) set to be reevaluated in 2 weeks",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "Pistons guard Cade Cunningham is expected to miss two more weeks before his injured right knee is reevaluated, sources told ESPN."
    },
    {
     "ref": "espn_nba#8",
     "title": "Moody ramping up, Butler advancing through rehab as Dubs eye midseason return",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "Both of the Warriors' injured wings, Jimmy Butler and Moses Moody, are advancing to the later stages of their rehab process."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA fines Grizzlies' Stewart $60,000 for improper conduct",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "The NBA fined Memphis Grizzlies forward-center Isaiah Stewart $60,000 on Thursday for improper conduct toward a game official."
    },
    {
     "ref": "espn_nba#10",
     "title": "No place like home: Return to Hinkle, Butler special for Celtics' Stevens",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "Celtics president Brad Stevens said it was surreal to return to Butler's Hinkle Fieldhouse for the NBA Cup Final. \"This place continues to show up in a great way,\" he said."
    },
    {
     "ref": "espn_nba#11",
     "title": "👀 Lakers legend named 2027 Met Gala co-chair, thanks KAT",
     "published": "2026-12-11T14:25:26+00:00",
     "summary": "The Lakers' legend will make his Met Gala debut as a co-chair in May."
    },
    {
     "ref": "espn_nba#12",
     "title": "NBA trade intel: What we're hearing on AD, Zion, Herro and more top targets",
     "published": "2026-12-11T14:25:18+00:00",
     "summary": "Brian Windhorst and Tim MacMahon examine the trade markets surrounding AD, Zion and six more stars."
    },
    {
     "ref": "espn_nba#13",
     "title": "Four big questions on the 2027 NBA draft: Is the race for No. 1 already over?",
     "published": "2026-12-11T07:32:23+00:00",
     "summary": "Jeremy Woo answers the big questions surrounding the 2027 NBA draft, including early impacts of the lottery."
    },
    {
     "ref": "espn_nba#14",
     "title": "New 2027 mock draft: Who the Pelicans, Wizards take at the top",
     "published": "2026-12-11T07:32:23+00:00",
     "summary": "Which top prospects are making early waves ahead of the 2027 NBA draft, and which need more time to develop?"
    },
    {
     "ref": "espn_nba#15",
     "title": "What if Chris Paul had joined the Lakers 15 years ago? The 12 wild ripple effects on NBA stars",
     "published": "2026-12-11T07:21:03+00:00",
     "summary": "On the 15th anniversary of the Paul trade that never happened, let's examine the trajectories of 12 stars who could've had very different careers."
    },
    {
     "ref": "espn_nba#16",
     "title": "What the Lakers need from their now-unquestioned No. 2: Austin Reaves",
     "published": "2026-12-11T07:21:03+00:00",
     "summary": "With Luka Doncic on a historic pace, the Lakers and Reaves both know his role must expand."
    },
    {
     "ref": "espn_nba#17",
     "title": "Young stars, rising potential and future faces of the league",
     "published": "2026-12-10T22:16:24+00:00",
     "summary": "ESPN's 25 under 25 rankings have gotten a significant overhaul. See which young stars headline our 2026 update, and who barely makes the cut."
    },
    {
     "ref": "espn_nba#18",
     "title": "NBA Power Rankings: Lessons learned from the NBA Cup for all 30 teams",
     "published": "2026-12-10T13:24:26+00:00",
     "summary": "Contender or pretenders? Lessons learned from the NBA Cup and updated rankings for all 30 teams."
    },
    {
     "ref": "espn_nba#19",
     "title": "'It's complicated': What to make of the NBA's early-season injury wave",
     "published": "2026-12-10T13:24:26+00:00",
     "summary": "Players, coaches and league insiders offer their thoughts on the early-season injury onslaught."
    },
    {
     "ref": "espn_nba#20",
     "title": "Through grief, change and a ring, KAT knows his 'value'. Do the Knicks?",
     "published": "2026-12-10T11:41:30+00:00",
     "summary": "As contract uncertainty looms, will Karl-Anthony Towns' play propel him to a new Knicks deal? There's still a lot to figure out."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "USWNT to face familiar foe Sweden at Women's World Cup after tough draw",
     "published": "2026-12-11T18:10:45+00:00",
     "summary": "The United States will face a rematch with familiar foe Sweden in the group stage of the 2027 Women's World Cup after being handed a tough draw on Friday in Rio de Janeiro."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Draw recap: U.S. opens vs. Philippines, also faces Republic of Ireland, Sweden",
     "published": "2026-12-11T18:10:45+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#2",
     "title": "Flick suggests Barcelona leaning towards no January signings",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "Hansi Flick says Barcelona are leaning away from making January signings despite calls for them to strengthen in defence."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Arteta: Saka to return to full Arsenal training within two weeks",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "Mikel Arteta has said Bukayo Saka is set to return to full training before Christmas as he bids to overcome a quad injury."
    },
    {
     "ref": "espn_soccer#4",
     "title": "FIFA cancels in-person The Best gala, online relaunch planned for '27",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "FIFA said there will be no in-person gala for the 2026 The Best awards ceremony with an online relaunch set for 2027."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Liverpool captain Van Dijk a doubt for Leeds clash - Iraola",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "Virgil van Dijk remains a major injury doubt for Liverpool's Premier League match against Leeds after sitting out training on Thursday."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Miami still in negotiations with Suárez over new deal for 2027",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "Inter Miami CF remains in negotiations with Luis Suarez over a contract extension after his current deal expired following the end of the 2026 MLS playoffs."
    },
    {
     "ref": "espn_soccer#7",
     "title": "🦖 Ranking every Women's World Cup mascot",
     "published": "2026-12-11T17:38:45+00:00",
     "summary": "As Zanara is revealed as the face of Brazil 2027, here's our ranking of every mascot ever used for a Women's World Cup, from worst to first."
    },
    {
     "ref": "espn_soccer#8",
     "title": "AP sources: Netflix wins U.S. World Cup broadcast rights for 2030, 2034",
     "published": "2026-12-11T17:38:44+00:00",
     "summary": "Netflix has won the U.S. rights to stream the 2030 and 2034 men's World Cups, three people with knowledge of the negotiations told The Associated Press on Friday."
    },
    {
     "ref": "espn_soccer#9",
     "title": "USMNT's Brenden Aaronson out for 3 months after foot surgery",
     "published": "2026-12-11T17:38:44+00:00",
     "summary": "United States midfielder Brenden Aaronson has had foot surgery, Leeds coach Daniel Farke said Friday, and will miss three months of Premier League games."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Poch warns injured United player: Miss a meeting, buy me dinner",
     "published": "2026-12-11T17:38:44+00:00",
     "summary": "Mauricio Pochettino has playfully warned one of his injured Manchester United players that he will have to buy him dinner if he misses another team meeting."
    },
    {
     "ref": "espn_soccer#11",
     "title": "2027 Women's World Cup Power Rankings: USWNT doesn't have favorites tag",
     "published": "2026-12-11T15:12:39+00:00",
     "summary": "The 2027 Women's World Cup is a little over six months away. Ahead of Friday's draw, who are the contenders and who are the pretenders?"
    },
    {
     "ref": "espn_soccer#12",
     "title": "Ranking the Premier League managers in their first season at their clubs: From Alonso to Iraola",
     "published": "2026-12-11T10:52:14+00:00",
     "summary": "Of the eight current Premier League bosses who began their jobs in the summer, who is making their team better? And who is actively making them worse?"
    },
    {
     "ref": "espn_soccer#13",
     "title": "The pressure's on Man United to sign quality reinforcements in January",
     "published": "2026-12-11T10:52:14+00:00",
     "summary": "It's hard to do good transfer business in January, but Man United's needs and real threat of relegation mean they have to act. And the pressure is on to make the right moves."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Transfer rumors, news: Man United, Chelsea want Rüdiger",
     "published": "2026-12-11T09:30:23+00:00",
     "summary": "Manchester United and Chelsea could be set to battle it out to sign Real Madrid defender Antonio Rüdiger. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#15",
     "title": "ESPN ScoutCenter: Who is the left winger Arsenal need instead of Vinícius Júnior?",
     "published": "2026-12-11T09:29:56+00:00",
     "summary": "Arsenal are looking to sign a left winger in January, but given that Real Madrid's Vinícius Júnior is unlikely to arrive, who should the club target instead?"
    },
    {
     "ref": "espn_soccer#16",
     "title": "Soccer's main characters this week: Arsenal, Bayern Munich are in real trouble",
     "published": "2026-12-11T08:32:13+00:00",
     "summary": "Arsenal were humbled by Real Madrid, while Slavia Prague stunned a Bayern Munich side that might be facing a much tougher season than we thought. Bill Connelly takes a look at the week that was."
    },
    {
     "ref": "espn_soccer#17",
     "title": "Is Bayern Munich's season falling apart?",
     "published": "2026-12-11T08:32:13+00:00",
     "summary": "Bayern's shocking loss to Slavia Prague, plus all the other moments that mattered from Matchday 6."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Mbappé's stunning goal shows why he's the world's best, even without a Ballon d'Or",
     "published": "2026-12-10T15:50:29+00:00",
     "summary": "Kylian Mbappé's goal against Arsenal was a reminder of why we all watch soccer. When great players do things that their peers can't, it shows why they occupy a different stratosphere."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Gulf in class plain to see as Mbappé rips Arsenal apart",
     "published": "2026-12-10T15:50:29+00:00",
     "summary": "Arsenal's lack of attacking stardust was exposed on Wednesday, with Kylian Mbappé silencing the home crowd."
    },
    {
     "ref": "espn_soccer#20",
     "title": "MLS conference finals predictions: Who's going to MLS Cup?",
     "published": "2026-12-10T08:19:24+00:00",
     "summary": "MLS is down to its final four, but which will make it to the final with hopes of winning their first MLS Cup? ESPN's analysts make their predictions."
    },
    {
     "ref": "espn_soccer#21",
     "title": "Conference semifinal talking points: Final four on the verge of first MLS Cup",
     "published": "2026-12-10T08:19:24+00:00",
     "summary": "The last four standing in the MLS Cup playoffs have never lifted the trophy before. How did they get this far? ESPN looks back at the conference semis."
    },
    {
     "ref": "espn_soccer#22",
     "title": "Wirtz shines, but Liverpool's attacking dysfunction remains a concern",
     "published": "2026-12-10T08:07:12+00:00",
     "summary": "Despite Florian Wirtz's good form, Liverpool's wastefulness in attack and poor game management are cause for concern ahead of a pivotal run of matches."
    },
    {
     "ref": "espn_soccer#23",
     "title": "Rodri reminds Man City what they lost as Barcelona earn statement win",
     "published": "2026-12-10T08:07:12+00:00",
     "summary": "Man City's three big-money midfield signings weren't enough to replace Rodri, who ran the show for Barcelona in a hard-fought Champions League win."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami and Luis Suárez Would Be Making Progress on the Renewal of the Uruguayan Forward - beIN SPORTS",
     "published": "2026-12-11T16:44:07+00:00",
     "summary": "Inter Miami and Luis Suárez Would Be Making Progress on the Renewal of the Uruguayan Forward beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF Academy U-14s Set to Feature in the 2026 El Arbolito Cup in Austin, Texas - Inter Miami CF",
     "published": "2026-12-11T16:17:52+00:00",
     "summary": "Inter Miami CF Academy U-14s Set to Feature in the 2026 El Arbolito Cup in Austin, Texas Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "MLS insider reports Sir David Beckham interest in Manchester United takeover - centredevils",
     "published": "2026-12-11T15:25:40+00:00",
     "summary": "MLS insider reports Sir David Beckham interest in Manchester United takeover centredevils"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami and Levi’s Provide an Exclusive Shopping Experience for Individuals Experiencing Situational Homelessness - Inter Miami CF",
     "published": "2026-12-11T15:07:48+00:00",
     "summary": "Inter Miami and Levi’s Provide an Exclusive Shopping Experience for Individuals Experiencing Situational Homelessness Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Will Luis Suárez leave Inter Miami or will he sign a new deal? - Diario AS",
     "published": "2026-12-11T14:33:34+00:00",
     "summary": "Will Luis Suárez leave Inter Miami or will he sign a new deal? Diario AS"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami Agree to Pay $5.5 Million for Micael as Kily González Targets Defensive Rebuild - Pasión Fútbol",
     "published": "2026-12-11T13:36:05+00:00",
     "summary": "Inter Miami Agree to Pay $5.5 Million for Micael as Kily González Targets Defensive Rebuild Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "How Much Would a European Club Have to Pay Inter Miami to Sign Dayne St. Clair? - Pasión Fútbol",
     "published": "2026-12-11T13:10:00+00:00",
     "summary": "How Much Would a European Club Have to Pay Inter Miami to Sign Dayne St. Clair? Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami Open to Loaning Out Maximiliano Falcón as Colo-Colo Emerges as a Possible Destination - Pasión Fútbol",
     "published": "2026-12-11T12:40:00+00:00",
     "summary": "Inter Miami Open to Loaning Out Maximiliano Falcón as Colo-Colo Emerges as a Possible Destination Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "‘I know David Beckham well - I’m sure becoming Man Utd owner is his life goal' - The Mirror",
     "published": "2026-12-11T12:11:00+00:00",
     "summary": "‘I know David Beckham well - I’m sure becoming Man Utd owner is his life goal' The Mirror"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Park Ji-sung joins Messi and other stars for Tevez’s retirement match - Chosunbiz",
     "published": "2026-12-11T12:10:00+00:00",
     "summary": "Park Ji-sung joins Messi and other stars for Tevez’s retirement match Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "David Beckham 'intends to buy Man United' as club legend backed to restore winning culture - Manchester Evening News",
     "published": "2026-12-11T11:53:34+00:00",
     "summary": "David Beckham 'intends to buy Man United' as club legend backed to restore winning culture Manchester Evening News"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi shuts down Newell’s return rumors and commits to Inter Miami’s 2027 sprint season - Lente Desportiva",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "Messi shuts down Newell’s return rumors and commits to Inter Miami’s 2027 sprint season Lente Desportiva"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami provide MLS roster update for 5 unemployed stars including Suarez - The Sun",
     "published": "2026-12-11T08:48:43+00:00",
     "summary": "Inter Miami provide MLS roster update for 5 unemployed stars including Suarez The Sun"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami 6-4 Philadelphia Union: MLS Match Result - Football.com",
     "published": "2026-12-11T08:06:12+00:00",
     "summary": "Inter Miami 6-4 Philadelphia Union: MLS Match Result Football.com"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances - VAVEL.com",
     "published": "2026-12-11T05:57:05+00:00",
     "summary": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances VAVEL.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "LA Galaxy (HOLLYWOOD) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T04:58:46+00:00",
     "summary": "LA Galaxy (HOLLYWOOD) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (ORACLE) v Whitecaps FC (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T04:58:46+00:00",
     "summary": "Inter Miami CF (ORACLE) v Whitecaps FC (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami co-owner backs PSG to win third straight Champions League title - Geo Super",
     "published": "2026-12-11T04:47:08+00:00",
     "summary": "Inter Miami co-owner backs PSG to win third straight Champions League title Geo Super"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Cristiano Ronaldo Jr promoted to Al Nassr first-team training as Thiago Messi shines for Inter Miami U15 - 懂球帝",
     "published": "2026-12-11T04:03:00+00:00",
     "summary": "Cristiano Ronaldo Jr promoted to Al Nassr first-team training as Thiago Messi shines for Inter Miami U15 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Whitecaps FC (AGENT) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T04:00:38+00:00",
     "summary": "Whitecaps FC (AGENT) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami include Rodrigo De Paul in 2027 plans despite Racing return talk - 懂球帝",
     "published": "2026-12-11T03:31:00+00:00",
     "summary": "Inter Miami include Rodrigo De Paul in 2027 plans despite Racing return talk 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Whitecaps FC (ODYSSEY) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T03:30:35+00:00",
     "summary": "Whitecaps FC (ODYSSEY) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF (ORACLE) v LA Galaxy (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T03:30:35+00:00",
     "summary": "Inter Miami CF (ORACLE) v LA Galaxy (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "LA Galaxy (HAYMAKER) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T03:02:31+00:00",
     "summary": "LA Galaxy (HAYMAKER) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times - Goal.com",
     "published": "2026-12-11T02:45:13+00:00",
     "summary": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times Goal.com"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player - Wisevoter",
     "published": "2026-12-11T16:06:00+00:00",
     "summary": "Social Media Stat Says Kyrie Irving Has Blocked Deni Avdija More Than Any Other Player Wisevoter"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-11T11:16:17+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-11T10:07:59+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Mavericks 129-95 Trail Blazers (Dec 10, 2026) Play-by-Play - ESPN",
     "published": "2026-12-11T07:26:21+00:00",
     "summary": "Mavericks 129-95 Trail Blazers (Dec 10, 2026) Play-by-Play ESPN"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija scores 27 in blowout loss to Mavs - NBC Sports",
     "published": "2026-12-11T05:33:34+00:00",
     "summary": "Deni Avdija scores 27 in blowout loss to Mavs NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers - BVM Sports",
     "published": "2026-12-11T04:41:45+00:00",
     "summary": "Deni Avdija Highlights (27 Points, 9 Rebounds) | Dec. 10, 2026 | Portland Trail Blazers BVM Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers' Deni Avdija: Plagued by turnovers - CBS Sports",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Trail Blazers' Deni Avdija: Plagued by turnovers CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija News: Plagued by turnovers - RotoWire",
     "published": "2026-12-11T04:06:06+00:00",
     "summary": "Deni Avdija News: Plagued by turnovers RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija finishes through contact, 12/10/2026 - Yahoo Sports",
     "published": "2026-12-11T03:47:33+00:00",
     "summary": "Deni Avdija finishes through contact, 12/10/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner - Dallas Hoops Journal",
     "published": "2026-12-11T00:12:23+00:00",
     "summary": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard - roundtable.io",
     "published": "2026-12-10T20:44:18+00:00",
     "summary": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' - The Jerusalem Post",
     "published": "2026-12-10T20:00:00+00:00",
     "summary": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team - 懂球帝",
     "published": "2026-12-10T17:48:00+00:00",
     "summary": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction - Fadeaway World",
     "published": "2026-12-10T14:59:33+00:00",
     "summary": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks - WLTX",
     "published": "2026-12-10T05:06:00+00:00",
     "summary": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Wizards continue to find out Blazers were right about Deni Avdija - Rip City Project",
     "published": "2026-12-10T04:06:00+00:00",
     "summary": "Wizards continue to find out Blazers were right about Deni Avdija Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters - NBC Sports",
     "published": "2026-12-09T18:47:13+00:00",
     "summary": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star - Ynetnews",
     "published": "2026-12-09T06:59:00+00:00",
     "summary": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ - Herald and News",
     "published": "2026-12-08T21:00:00+00:00",
     "summary": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ Herald and News"
    }
   ]
  }
 ]
}
</input>