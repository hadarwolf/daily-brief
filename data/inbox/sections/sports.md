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
  "home": "Brooklyn Nets",
  "away": "New Orleans Pelicans",
  "kickoff_utc": "2026-12-11T00:30:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Dallas Mavericks",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-11T01:00:00.000Z"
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
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Sl. Bratislava",
     "away": "Shaktar",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Real Betis",
     "away": "Como 1907",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-09T19:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Athletic",
     "status": "FINISHED",
     "score": "0-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Lincoln City",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Derby County",
     "away": "Bristol City",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Preston NE",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "PSV",
     "away": "Atleti",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "RC Lens",
     "away": "Bodø/Glimt",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Arsenal",
     "away": "Real Madrid",
     "status": "FINISHED",
     "score": "2-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Southampton",
     "away": "Burnley",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Stuttgart",
     "away": "Lille",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Liverpool",
     "away": "Porto",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "LASK",
     "away": "Fenerbahçe",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Dortmund",
     "away": "Inter",
     "status": "FINISHED",
     "score": "2-1"
    }
   ],
   "today": [],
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
  "games_last_night": [],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Washington Wizards",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-11T00:30:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-11T00:30:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-11T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-11T02:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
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
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-11T01:00:00Z"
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
     "title": "Sutton's predictions v The Twang frontman Phil Etheridge",
     "published": "2026-12-10T17:35:20+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on The Twang frontman Phil Etheridge, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#1",
     "title": "VAR-style manager challenges trial confirmed for EFL Trophy",
     "published": "2026-12-10T17:00:05+00:00",
     "summary": "A variation of VAR which allows managers to challenge referees' decisions will be piloted in this season's Jersey Mike's Trophy."
    },
    {
     "ref": "bbc_football#2",
     "title": "Six sides discover Women's World Cup play-off fate",
     "published": "2026-12-10T15:43:52+00:00",
     "summary": "Ghana and South Africa avoid top-ranked side Austria in the draw for the play-offs to decide the final three qualifiers for the 2027 Fifa Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#3",
     "title": "Six sides discover Women's World Cup play-off fate",
     "published": "2026-12-10T15:43:52+00:00",
     "summary": "Ghana and South Africa avoid top-ranked side Austria in the draw for the play-offs to decide the final three qualifiers for the 2027 Fifa Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#4",
     "title": "Alalshikh visits Derby in effort to revive takeover",
     "published": "2026-12-10T15:19:18+00:00",
     "summary": "Saudi Arabia government official Turki Alalshikh makes his first visit to Derby County to revive his attempt to buy the lowly Championship club."
    },
    {
     "ref": "bbc_football#5",
     "title": "Are West Ham's top-two hopes over before Christmas?",
     "published": "2026-12-10T14:09:46+00:00",
     "summary": "Scott Parker's comments after West Ham's defeat by Middlesbrough prompt the question: are the Hammers' top-two hopes already over?"
    },
    {
     "ref": "bbc_football#6",
     "title": "Galbraith 'wasn't ready' for Man United pressure",
     "published": "2026-12-10T14:08:50+00:00",
     "summary": "Northern Ireland midfielder Ethan Galbraith says he was \"really struggling\" with the weight of expectation after joining Manchester United as a teenager."
    },
    {
     "ref": "bbc_football#7",
     "title": "'We knew how to exploit their DNA' - how Mourinho undid Arsenal's press",
     "published": "2026-12-10T13:47:11+00:00",
     "summary": "Jose Mourinho's tactics pay off as Real Madrid beat Arsenal in the Champions League."
    },
    {
     "ref": "bbc_football#8",
     "title": "Man Utd unlikely to get Wilcox replacement before transfer window shuts",
     "published": "2026-12-10T13:00:11+00:00",
     "summary": "Manchester United do not expect to appoint Jason Wilcox's replacement as director of football until after the transfer window closes on 1 February."
    },
    {
     "ref": "bbc_football#9",
     "title": "Mbappe proves he is still 'king of Europe' with 'magic' display",
     "published": "2026-12-10T12:12:03+00:00",
     "summary": "Arsenal were unable to handle a Kylian Mbappe at the top of his game as both the striker and Jose Mourinho showed why they could take Real Madrid all the way in this season's Champions League."
    },
    {
     "ref": "bbc_football#10",
     "title": "Emery signs new Villa deal until 2031",
     "published": "2026-12-10T11:03:43+00:00",
     "summary": "Aston Villa manager Unai Emery signs a new contract that runs until 2031."
    },
    {
     "ref": "bbc_football#11",
     "title": "'Understated' Bannan set for 500th Sheff Wed game",
     "published": "2026-12-10T10:51:40+00:00",
     "summary": "Sheffield Wednesday boss Dave Challinor praises \"anomaly\" Barry Bannan as the Owls legend prepares to make his 500th appearance for the club."
    },
    {
     "ref": "bbc_football#12",
     "title": "'Understated' Bannan set for 500th Sheff Wed game",
     "published": "2026-12-10T10:51:40+00:00",
     "summary": "Sheffield Wednesday boss Dave Challinor praises \"anomaly\" Barry Bannan as the Owls legend prepares to make his 500th appearance for the club."
    },
    {
     "ref": "bbc_football#13",
     "title": "Bristol City sack Skubala after Derby defeat",
     "published": "2026-12-10T10:35:53+00:00",
     "summary": "Bristol City sack manager Michael Skubala after a run of just one win in 12 games."
    },
    {
     "ref": "bbc_football#14",
     "title": "How to follow the Premier League on the BBC this weekend",
     "published": "2026-12-10T10:03:41+00:00",
     "summary": "Our Ask Me Anything team explains how to follow midweek matches from gameweek 15 of the Premier League season on the BBC."
    },
    {
     "ref": "bbc_football#15",
     "title": "Who is close to a yellow-card suspension in Champions League?",
     "published": "2026-12-10T08:28:00+00:00",
     "summary": "BBC Sport's Ask Me Anything team explains what the rules are regarding yellow card suspensions in this season's Champions League"
    },
    {
     "ref": "bbc_football#16",
     "title": "Hibs seek SFA clarification over ref calls - gossip",
     "published": "2026-12-10T07:31:14+00:00",
     "summary": "Hibs seek explanations over referee calls in loss to Rangers."
    },
    {
     "ref": "bbc_football#17",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-10T06:37:53+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#18",
     "title": "Arsenal equal unwanted 63-year record as winless run goes on",
     "published": "2026-12-10T00:19:27+00:00",
     "summary": "Arsenal conceded four goals in the first half at home for the first time in 63 years, and are now winless in six games in all competitions - so what is going wrong?"
    },
    {
     "ref": "bbc_football#19",
     "title": "How Liverpool's comeback kings were dethroned",
     "published": "2026-12-10T00:18:14+00:00",
     "summary": "Liverpool were once renowned as European comeback kings - but have now been on the wrong end of two Champions League turnarounds in five weeks."
    },
    {
     "ref": "bbc_football#20",
     "title": "What went wrong for Liverpool late on against Porto?",
     "published": "2026-12-09T23:42:00+00:00",
     "summary": "Champions League analysts Stephen Warnock, Nedum Onuoha and Rory Smith look at what went wrong for Liverpool after they conceded two late goals to lose at home to Porto."
    },
    {
     "ref": "bbc_football#21",
     "title": "How 'ruthless' Real Madrid were able to beat Arsenal",
     "published": "2026-12-09T23:17:37+00:00",
     "summary": "Match of the Day Champions League analysts Nedum Onuoha, Stephen Warnock and Rory Smith analyse Real Madrid's 4-2 win over Arsenal and the role that Kylian Mbappe played in the victory."
    },
    {
     "ref": "bbc_football#22",
     "title": "Arsenal end pursuit of Vinicius Jr - Thursday gossip",
     "published": "2026-12-09T22:40:46+00:00",
     "summary": "Arsenal no longer consider Vinicius Jr a transfer target, Manchester United open-minded about offering new contracts to Harry Maguire, Lisandro Martinez and Luke Shaw, Ruben Amorim wants to beat former club United to David Raum signing, plus more."
    },
    {
     "ref": "bbc_football#23",
     "title": "Pepi nets late equaliser as PSV hold Atletico",
     "published": "2026-12-09T22:30:10+00:00",
     "summary": "PSV's Ricardo Pepi scores a late equaliser as they draw 1-1 with Atletico Madrid at the Philips Stadion in the Champions League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Liverpool stunned as Porto fight back to win at Anfield",
     "published": "2026-12-09T22:26:09+00:00",
     "summary": "Porto score two late goals to pull off a brilliant comeback and take all three points against Liverpool in the Champions League."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "International Duty Roundup: Inter Miami CF Academy Players Represent National Teams in November - Inter Miami CF",
     "published": "2026-12-10T16:45:02+00:00",
     "summary": "International Duty Roundup: Inter Miami CF Academy Players Represent National Teams in November Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "The Commercials Messi Has Appeared in Since Joining MLS - beIN SPORTS",
     "published": "2026-12-10T14:32:59+00:00",
     "summary": "The Commercials Messi Has Appeared in Since Joining MLS beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Leagues Cup 2027 schedule revealed: Inter Miami vs. Toluca headlines Liga MX vs. MLS showdown - Diario AS",
     "published": "2026-12-10T14:09:48+00:00",
     "summary": "Leagues Cup 2027 schedule revealed: Inter Miami vs. Toluca headlines Liga MX vs. MLS showdown Diario AS"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Leo Messi vs Gilberto Mora: this is how the highly anticipated clash of the \"10s\" in the Leagues Cup will unfold - MARCA",
     "published": "2026-12-10T12:39:38+00:00",
     "summary": "Leo Messi vs Gilberto Mora: this is how the highly anticipated clash of the \"10s\" in the Leagues Cup will unfold MARCA"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi to Decide Retirement 'Year by Year' After 'Six Very Difficult Months' - 懂球帝",
     "published": "2026-12-10T10:50:00+00:00",
     "summary": "Messi to Decide Retirement 'Year by Year' After 'Six Very Difficult Months' 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi admits he struggles to find desire to keep playing at 39 - 懂球帝",
     "published": "2026-12-10T09:04:00+00:00",
     "summary": "Lionel Messi admits he struggles to find desire to keep playing at 39 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-10T08:37:55+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times - Goal.com",
     "published": "2026-12-10T08:07:13+00:00",
     "summary": "Major League Soccer (MLS) TV Schedule: Upcoming games, dates and kick-off times Goal.com"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Messi's Inter Miami to face Gilberto Mora's Tijuana in Leagues Cup 2027 opener - 懂球帝",
     "published": "2026-12-10T08:05:00+00:00",
     "summary": "Messi's Inter Miami to face Gilberto Mora's Tijuana in Leagues Cup 2027 opener 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Messi's son shows off incredible skill at Inter Miami and surprises fans with his resemblance to Lionel - Tribuna.com",
     "published": "2026-12-10T07:54:37+00:00",
     "summary": "Messi's son shows off incredible skill at Inter Miami and surprises fans with his resemblance to Lionel Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Get ready for Messi vs Mora - Diario AS",
     "published": "2026-12-10T07:31:16+00:00",
     "summary": "Get ready for Messi vs Mora Diario AS"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi weighs football future after difficult six months - سانا",
     "published": "2026-12-10T06:44:17+00:00",
     "summary": "Messi weighs football future after difficult six months سانا"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Lionel Messi Makes Surprise Appearance Amid Early Offseason - Yahoo Sports",
     "published": "2026-12-10T06:06:00+00:00",
     "summary": "Lionel Messi Makes Surprise Appearance Amid Early Offseason Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "LA Galaxy (ORACLE) v Inter Miami CF (EMPEROR) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T04:54:46+00:00",
     "summary": "LA Galaxy (ORACLE) v Inter Miami CF (EMPEROR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (EMPEROR) v Whitecaps FC (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T04:54:42+00:00",
     "summary": "Inter Miami CF (EMPEROR) v Whitecaps FC (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Thiago Messi nutmeg video in Inter Miami U15 academy goes viral - 懂球帝",
     "published": "2026-12-10T04:33:00+00:00",
     "summary": "Thiago Messi nutmeg video in Inter Miami U15 academy goes viral 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Whitecaps FC (UNLEASHED) v Inter Miami CF (EMPEROR) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T03:44:23+00:00",
     "summary": "Whitecaps FC (UNLEASHED) v Inter Miami CF (EMPEROR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Thiago Messi, 14, draws praise for dribbling with Inter Miami U15 - 懂球帝",
     "published": "2026-12-10T03:18:00+00:00",
     "summary": "Thiago Messi, 14, draws praise for dribbling with Inter Miami U15 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF (EMPEROR) v LA Galaxy (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T03:06:10+00:00",
     "summary": "Inter Miami CF (EMPEROR) v LA Galaxy (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami CF (ODYSSEY) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T02:58:07+00:00",
     "summary": "Inter Miami CF (ODYSSEY) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "LA Galaxy (GHOST) v Inter Miami CF (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T02:58:07+00:00",
     "summary": "LA Galaxy (GHOST) v Inter Miami CF (ODYSSEY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Messi primed to copy Ronaldo as Inter Miami plan White House visit - Pulse Nigeria",
     "published": "2026-12-10T02:01:24+00:00",
     "summary": "Messi primed to copy Ronaldo as Inter Miami plan White House visit Pulse Nigeria"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF (ODYSSEY) v LA Galaxy (GHOST) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T01:59:56+00:00",
     "summary": "Inter Miami CF (ODYSSEY) v LA Galaxy (GHOST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami CF - DAZN",
     "published": "2026-12-10T01:54:21+00:00",
     "summary": "Inter Miami CF DAZN"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "New York City FC (NAVY) v Inter Miami CF (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T01:23:57+00:00",
     "summary": "New York City FC (NAVY) v Inter Miami CF (ODYSSEY) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks - Sports Illustrated",
     "published": "2026-12-10T17:38:29+00:00",
     "summary": "The Best, Worst and Likeliest Scenarios for Blazers vs. Mavericks Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game - Dallas Hoops Journal",
     "published": "2026-12-10T16:53:55+00:00",
     "summary": "‘All-Star Type Of Season’: Dallas Mavericks Face Deni Avdija’s Drives And Free Throws In Portland Trail Blazers Game Dallas Hoops Journal"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' - The Jerusalem Post",
     "published": "2026-12-10T15:05:00+00:00",
     "summary": "NBA star praises Deni Avdija: 'Playing at an MVP level right now' The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction - Fadeaway World",
     "published": "2026-12-10T14:59:33+00:00",
     "summary": "Cooper Flagg And Deni Avdija Headline Mavericks vs. Trail Blazers: Injury Report, X-Factors, And Prediction Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Blazers Hit the Road to Face Cooper Flagg and the Mavericks - Sports Illustrated",
     "published": "2026-12-10T14:00:00+00:00",
     "summary": "Blazers Hit the Road to Face Cooper Flagg and the Mavericks Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "December 10, 2026: Dallas vs Portland: Total 3-Pointers Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-10T10:59:49+00:00",
     "summary": "December 10, 2026: Dallas vs Portland: Total 3-Pointers Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks - WLTX",
     "published": "2026-12-10T05:06:00+00:00",
     "summary": "Analysis: Fit and Impact of the Ja Morant & Deni Avdija Duo | Damian Lillard Still Out vs. Mavericks WLTX"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Wizards continue to find out Blazers were right about Deni Avdija - Rip City Project",
     "published": "2026-12-10T04:06:00+00:00",
     "summary": "Wizards continue to find out Blazers were right about Deni Avdija Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "December 10, 2026: Dallas vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-10T01:46:02+00:00",
     "summary": "December 10, 2026: Dallas vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters - NBC Sports",
     "published": "2026-12-09T18:47:13+00:00",
     "summary": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy - 懂球帝",
     "published": "2026-12-09T02:33:00+00:00",
     "summary": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "NBA REPORT Cards Deni Avdija - Yahoo Sports",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "NBA REPORT Cards Deni Avdija - NewsBreak: Local News & Alerts",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Trail Blazers vs Warriors Best NBA Betting Picks, Prediction and Prop Bets for Friday, November 21 - BetUS",
     "published": "2026-12-08T19:51:07+00:00",
     "summary": "Trail Blazers vs Warriors Best NBA Betting Picks, Prediction and Prop Bets for Friday, November 21 BetUS"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Can the Wizards Get Deni Avdija Back? - Audacy",
     "published": "2026-12-08T17:15:57+00:00",
     "summary": "Can the Wizards Get Deni Avdija Back? Audacy"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic - Yahoo Sports",
     "published": "2026-12-08T13:00:35+00:00",
     "summary": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Scored 31. Where Was the Sixers' Adjustment? - NewsBreak: Local News & Alerts",
     "published": "2026-12-08T11:40:35+00:00",
     "summary": "Deni Avdija Scored 31. Where Was the Sixers' Adjustment? NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' - HoopsHype",
     "published": "2026-12-08T09:25:00+00:00",
     "summary": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss - 懂球帝",
     "published": "2026-12-08T08:34:00+00:00",
     "summary": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ - Blazer's Edge",
     "published": "2026-12-08T03:37:00+00:00",
     "summary": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' - OregonLive.com",
     "published": "2026-12-08T02:52:00+00:00",
     "summary": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    }
   ]
  }
 ]
}
</input>