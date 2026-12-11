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
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-11T19:45:00Z",
     "home": "Auxerre",
     "away": "Toulouse",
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
    "score": "66-66",
    "status": "3rd Qtr"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": "35-26",
    "status": "1st Qtr"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Utah Jazz",
    "score": "31-25",
    "status": "1st Qtr"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": "26-24",
    "status": "2nd Qtr"
   },
   {
    "home": "LA Clippers",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-11T03:30:00Z"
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
    "status": "4th Qtr"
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
     "title": "Professional footballers face 'double the risk' of motor neurone disease",
     "published": "2026-12-11T00:18:04+00:00",
     "summary": "Most athletes never develop the condition, but a theory is that people capable of playing at a professional level could be more susceptible to it."
    },
    {
     "ref": "bbc_football#1",
     "title": "San Siro day out turns into nightmare, but Sunderland 'still growing'",
     "published": "2026-12-10T23:55:41+00:00",
     "summary": "Regis Le Bris says he Sunderland players will learn from Thursday's defeat to AC Milan which ended in disappointed after thousands of Black Cats fans flooded into the Italian city."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Non-negotiable' - Frank rules out January Palace exit for Mateta",
     "published": "2026-12-10T23:39:26+00:00",
     "summary": "Crystal Palace manager Thomas Frank has given a guarantee that striker Jean-Philippe Mateta will not leave the club in January."
    },
    {
     "ref": "bbc_football#3",
     "title": "Chelsea in race for Nusa - Friday's gossip",
     "published": "2026-12-10T22:25:55+00:00",
     "summary": "Chelsea are keen on Antonio Nusa but RB Leipzig do not plan to sell the winger, Richarlison would welcome switching Tottenham for Manchester United, Liverpool open talks for Monaco midfielder Lamine Camara, plus more."
    },
    {
     "ref": "bbc_football#4",
     "title": "Will Celtic take Europa League chance after another late winner?",
     "published": "2026-12-10T22:11:50+00:00",
     "summary": "After another dramatic Europa League away win, Celtic give themselves a chance to progress - but will they take it?"
    },
    {
     "ref": "bbc_football#5",
     "title": "Will Celtic take Europa League chance after another late winner?",
     "published": "2026-12-10T22:11:50+00:00",
     "summary": "After another dramatic Europa League away win, Celtic give themselves a chance to progress - but will they take it?"
    },
    {
     "ref": "bbc_football#6",
     "title": "Euro Leagues",
     "published": "2026-12-10T22:08:00+00:00",
     "summary": "Why are Premier League teams struggling in this season’s Champions League?"
    },
    {
     "ref": "bbc_football#7",
     "title": "Sutton's predictions v The Twang frontman Phil Etheridge",
     "published": "2026-12-10T17:35:20+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on The Twang frontman Phil Etheridge, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#8",
     "title": "VAR-style manager challenges trial confirmed for EFL Trophy",
     "published": "2026-12-10T17:00:05+00:00",
     "summary": "A variation of VAR which allows managers to challenge referees' decisions will be piloted in this season's Jersey Mike's Trophy."
    },
    {
     "ref": "bbc_football#9",
     "title": "Football Daily",
     "published": "2026-12-10T16:00:00+00:00",
     "summary": "Rick & Lloyd are joined by ex-Villa captain Stiliyan Petrov to react to Emery’s new deal."
    },
    {
     "ref": "bbc_football#10",
     "title": "Six sides discover Women's World Cup play-off fate",
     "published": "2026-12-10T15:43:52+00:00",
     "summary": "Ghana and South Africa avoid top-ranked side Austria in the draw for the play-offs to decide the final three qualifiers for the 2027 Fifa Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#11",
     "title": "Six sides discover Women's World Cup play-off fate",
     "published": "2026-12-10T15:43:52+00:00",
     "summary": "Ghana and South Africa avoid top-ranked side Austria in the draw for the play-offs to decide the final three qualifiers for the 2027 Fifa Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#12",
     "title": "Alalshikh visits Derby in effort to revive takeover",
     "published": "2026-12-10T15:19:18+00:00",
     "summary": "Saudi Arabia government official Turki Alalshikh makes his first visit to Derby County to revive his attempt to buy the lowly Championship club."
    },
    {
     "ref": "bbc_football#13",
     "title": "Are West Ham's top-two hopes over before Christmas?",
     "published": "2026-12-10T14:09:46+00:00",
     "summary": "Scott Parker's comments after West Ham's defeat by Middlesbrough prompt the question: are the Hammers' top-two hopes already over?"
    },
    {
     "ref": "bbc_football#14",
     "title": "Galbraith 'wasn't ready' for Man Utd pressure",
     "published": "2026-12-10T14:08:50+00:00",
     "summary": "Northern Ireland midfielder Ethan Galbraith says he was \"really struggling\" with the weight of expectation after joining Manchester United as a teenager."
    },
    {
     "ref": "bbc_football#15",
     "title": "'We knew how to exploit their DNA' - how Mourinho undid Arsenal's press",
     "published": "2026-12-10T13:47:11+00:00",
     "summary": "Jose Mourinho's tactics pay off as Real Madrid beat Arsenal in the Champions League."
    },
    {
     "ref": "bbc_football#16",
     "title": "Man Utd unlikely to get Wilcox replacement before transfer window shuts",
     "published": "2026-12-10T13:00:11+00:00",
     "summary": "Manchester United do not expect to appoint Jason Wilcox's replacement as director of football until after the transfer window closes on 1 February."
    },
    {
     "ref": "bbc_football#17",
     "title": "Mbappe proves he is still 'king of Europe' with 'magic' display",
     "published": "2026-12-10T12:12:03+00:00",
     "summary": "Arsenal were unable to handle a Kylian Mbappe at the top of his game as both the striker and Jose Mourinho showed why they could take Real Madrid all the way in this season's Champions League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Emery signs new Villa deal until 2031",
     "published": "2026-12-10T11:03:43+00:00",
     "summary": "Aston Villa manager Unai Emery signs a new contract that runs until 2031."
    },
    {
     "ref": "bbc_football#19",
     "title": "'Understated' Bannan set for 500th Sheff Wed game",
     "published": "2026-12-10T10:51:40+00:00",
     "summary": "Sheffield Wednesday boss Dave Challinor praises \"anomaly\" Barry Bannan as the Owls legend prepares to make his 500th appearance for the club."
    },
    {
     "ref": "bbc_football#20",
     "title": "Bristol City sack Skubala after Derby defeat",
     "published": "2026-12-10T10:35:53+00:00",
     "summary": "Bristol City sack manager Michael Skubala after a run of just one win in 12 games."
    },
    {
     "ref": "bbc_football#21",
     "title": "How to follow the Premier League on the BBC this weekend",
     "published": "2026-12-10T10:03:41+00:00",
     "summary": "Our Ask Me Anything team explains how to follow midweek matches from gameweek 15 of the Premier League season on the BBC."
    },
    {
     "ref": "bbc_football#22",
     "title": "Who is close to a yellow-card suspension in Champions League?",
     "published": "2026-12-10T08:28:00+00:00",
     "summary": "BBC Sport's Ask Me Anything team explains what the rules are regarding yellow card suspensions in this season's Champions League"
    },
    {
     "ref": "bbc_football#23",
     "title": "Hibs seek SFA clarification over ref calls - gossip",
     "published": "2026-12-10T07:31:14+00:00",
     "summary": "Hibs seek explanations over referee calls in loss to Rangers."
    },
    {
     "ref": "bbc_football#24",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-10T06:37:53+00:00",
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
     "title": "Whitecaps FC (ODYSSEY) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T03:30:35+00:00",
     "summary": "Whitecaps FC (ODYSSEY) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (ORACLE) v LA Galaxy (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T03:30:35+00:00",
     "summary": "Inter Miami CF (ORACLE) v LA Galaxy (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "LA Galaxy (HAYMAKER) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T02:04:18+00:00",
     "summary": "LA Galaxy (HAYMAKER) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (RESISTANCE) v Whitecaps FC (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T02:04:17+00:00",
     "summary": "Inter Miami CF (RESISTANCE) v Whitecaps FC (ODYSSEY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Miami still in negotiations with Suárez over new deal for 2027 - ESPN",
     "published": "2026-12-11T01:05:44+00:00",
     "summary": "Miami still in negotiations with Suárez over new deal for 2027 ESPN"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (RESISTANCE) v LA Galaxy (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-11T01:05:19+00:00",
     "summary": "Inter Miami CF (RESISTANCE) v LA Galaxy (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami Discusses 2027 Returns for Luis Suárez and Micael dos Santos - Wisevoter",
     "published": "2026-12-11T00:39:00+00:00",
     "summary": "Inter Miami Discusses 2027 Returns for Luis Suárez and Micael dos Santos Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami roster update: Luis Suárez, Micael in negotiations - MLSsoccer.com",
     "published": "2026-12-11T00:04:07+00:00",
     "summary": "Inter Miami roster update: Luis Suárez, Micael in negotiations MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T23:08:54+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Whitecaps FC (CHASER) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T23:08:54+00:00",
     "summary": "Whitecaps FC (CHASER) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Ricardo Arjona Is Bringing His Biggest Stories to 18 U.S. Arenas and His First Miami Stadium Show in 2027 - That Eric Alper",
     "published": "2026-12-10T22:20:34+00:00",
     "summary": "Ricardo Arjona Is Bringing His Biggest Stories to 18 U.S. Arenas and His First Miami Stadium Show in 2027 That Eric Alper"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "LA Galaxy (CATALYST) v Inter Miami CF (GRIMACE) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T21:32:34+00:00",
     "summary": "LA Galaxy (CATALYST) v Inter Miami CF (GRIMACE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (DANTE) v Whitecaps FC (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T21:32:33+00:00",
     "summary": "Inter Miami CF (DANTE) v Whitecaps FC (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (DANTE) v LA Galaxy (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T21:32:33+00:00",
     "summary": "Inter Miami CF (DANTE) v LA Galaxy (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (GRIMACE) v Atlanta United (ZEUS) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T21:12:26+00:00",
     "summary": "Inter Miami CF (GRIMACE) v Atlanta United (ZEUS) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF Announces 2026 Roster Decisions - Inter Miami CF",
     "published": "2026-12-10T18:05:07+00:00",
     "summary": "Inter Miami CF Announces 2026 Roster Decisions Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "International Duty Roundup: Inter Miami CF Academy Players Represent National Teams in November - Inter Miami CF",
     "published": "2026-12-10T16:45:02+00:00",
     "summary": "International Duty Roundup: Inter Miami CF Academy Players Represent National Teams in November Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami to Host Xolos de Tijuana in Leagues Cup Opener Pitting Messi Against Mora - Wisevoter",
     "published": "2026-12-10T16:27:00+00:00",
     "summary": "Inter Miami to Host Xolos de Tijuana in Leagues Cup Opener Pitting Messi Against Mora Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "OTF Jam Claims Lil Durk Wanted To Shoot His Shot With Jayda Cheaves - HotNewHipHop",
     "published": "2026-12-10T16:22:10+00:00",
     "summary": "OTF Jam Claims Lil Durk Wanted To Shoot His Shot With Jayda Cheaves HotNewHipHop"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Messi's son shows off incredible skill at Inter Miami and surprises fans with his resemblance to Lionel - Tribuna.com",
     "published": "2026-12-10T14:54:05+00:00",
     "summary": "Messi's son shows off incredible skill at Inter Miami and surprises fans with his resemblance to Lionel Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "The Commercials Messi Has Appeared in Since Joining MLS - beIN SPORTS",
     "published": "2026-12-10T14:32:59+00:00",
     "summary": "The Commercials Messi Has Appeared in Since Joining MLS beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Leagues Cup 2027 schedule revealed: Inter Miami vs. Toluca headlines Liga MX vs. MLS showdown - Diario AS",
     "published": "2026-12-10T14:09:48+00:00",
     "summary": "Leagues Cup 2027 schedule revealed: Inter Miami vs. Toluca headlines Liga MX vs. MLS showdown Diario AS"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Leo Messi vs Gilberto Mora: this is how the highly anticipated clash of the \"10s\" in the Leagues Cup will unfold - MARCA",
     "published": "2026-12-10T12:39:38+00:00",
     "summary": "Leo Messi vs Gilberto Mora: this is how the highly anticipated clash of the \"10s\" in the Leagues Cup will unfold MARCA"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "MLS switches to five divisions from 2027-28; Messi and Griezmann in Southeast - 懂球帝",
     "published": "2026-12-10T11:50:00+00:00",
     "summary": "MLS switches to five divisions from 2027-28; Messi and Griezmann in Southeast 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi to Decide Retirement 'Year by Year' After 'Six Very Difficult Months' - 懂球帝",
     "published": "2026-12-10T10:50:00+00:00",
     "summary": "Messi to Decide Retirement 'Year by Year' After 'Six Very Difficult Months' 懂球帝"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T03:14:44+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-11T02:08:04+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Trail Blazers vs. Mavericks (11 Dec, 2026) Play-by-Play - ESPN Philippines",
     "published": "2026-12-11T01:35:59+00:00",
     "summary": "Trail Blazers vs. Mavericks (11 Dec, 2026) Play-by-Play ESPN Philippines"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Portland Trail Blazers 7 - Dallas Mavericks 13: 1st 8:47 - Yahoo Sports",
     "published": "2026-12-11T01:16:59+00:00",
     "summary": "Portland Trail Blazers 7 - Dallas Mavericks 13: 1st 8:47 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner - Dallas Hoops Journal",
     "published": "2026-12-11T00:12:23+00:00",
     "summary": "Mavericks’ Dusty May Compares Deni Avdija To Franz Wagner Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard - roundtable.io",
     "published": "2026-12-10T20:44:18+00:00",
     "summary": "Trail Blazers Have Something to Lose Against Mavericks Even Without Damian Lillard roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' - The Jerusalem Post",
     "published": "2026-12-10T20:00:00+00:00",
     "summary": "Will Ben Saraf make his way back to the NBA? 'Fighting for minutes' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team - 懂球帝",
     "published": "2026-12-10T17:48:00+00:00",
     "summary": "Draymond Green picks Alperen Sengun over Deni Avdija for All-NBA First Team 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks - Sports Illustrated",
     "published": "2026-12-10T17:38:29+00:00",
     "summary": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction - Fadeaway World",
     "published": "2026-12-10T14:59:33+00:00",
     "summary": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Blazers Hit the Road to Face Cooper Flagg and the Mavericks - Sports Illustrated",
     "published": "2026-12-10T14:00:00+00:00",
     "summary": "Blazers Hit the Road to Face Cooper Flagg and the Mavericks Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "December 10, 2026: Dallas vs Portland: Total 3-Pointers Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-10T10:59:49+00:00",
     "summary": "December 10, 2026: Dallas vs Portland: Total 3-Pointers Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks - WLTX",
     "published": "2026-12-10T05:06:00+00:00",
     "summary": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Wizards continue to find out Blazers were right about Deni Avdija - Rip City Project",
     "published": "2026-12-10T04:06:00+00:00",
     "summary": "Wizards continue to find out Blazers were right about Deni Avdija Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "December 10, 2026: Dallas vs Portland: Double-doubles Prediction Market - Robinhood",
     "published": "2026-12-10T01:46:02+00:00",
     "summary": "December 10, 2026: Dallas vs Portland: Double-doubles Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters - NBC Sports",
     "published": "2026-12-09T18:47:13+00:00",
     "summary": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star - Ynetnews",
     "published": "2026-12-09T06:59:00+00:00",
     "summary": "‘I try to show the good side of Israel’: Deni Avdija opens up on life as an NBA star Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks - 懂球帝",
     "published": "2026-12-09T04:49:00+00:00",
     "summary": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy - 懂球帝",
     "published": "2026-12-09T02:33:00+00:00",
     "summary": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ - Herald and News",
     "published": "2026-12-08T21:00:00+00:00",
     "summary": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ Herald and News"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "NBA REPORT Cards Deni Avdija - Yahoo Sports",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija Yahoo Sports"
    }
   ]
  }
 ]
}
</input>