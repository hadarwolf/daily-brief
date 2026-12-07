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
  "home": "Chicago Bulls",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-08T01:00:00.000Z"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T00:00:00Z",
     "home": "Den Haag",
     "away": "Excelsior",
     "status": "POSTPONED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T11:15:00Z",
     "home": "Heerenveen",
     "away": "Cambuur",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T11:30:00Z",
     "home": "Genoa",
     "away": "Torino",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-06T12:00:00Z",
     "home": "Burnley",
     "away": "Preston NE",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T13:00:00Z",
     "home": "Osasuna",
     "away": "Elche",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Go Ahead",
     "away": "Twente",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Ajax",
     "away": "Utrecht",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Newcastle",
     "away": "Sunderland",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Lazio",
     "away": "Atalanta",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Everton",
     "away": "Fulham",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Troyes",
     "away": "Olympique Lyon",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T14:30:00Z",
     "home": "Schalke",
     "away": "Dortmund",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T15:15:00Z",
     "home": "Athletic",
     "away": "Real Madrid",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Rio Ave",
     "away": "Casa Pia",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Amadora",
     "away": "Gil Vicente",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Brest",
     "status": "FINISHED",
     "score": "4-3"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Elversberg",
     "away": "Stuttgart",
     "status": "FINISHED",
     "score": "5-2"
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
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T17:00:00Z",
     "home": "Juventus",
     "away": "Udinese",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T17:30:00Z",
     "home": "Getafe",
     "away": "Valencia",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T18:00:00Z",
     "home": "Estoril Praia",
     "away": "Vitória SC",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Milan",
     "away": "Parma",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Marseille",
     "away": "Nice",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T20:00:00Z",
     "home": "Atleti",
     "away": "Real Betis",
     "status": "FINISHED",
     "score": "5-6"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T20:30:00Z",
     "home": "Famalicão",
     "away": "Acad. Viseu",
     "status": "FINISHED",
     "score": "3-1"
    }
   ],
   "today": [
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-07T17:30:00Z",
     "home": "Venezia FC",
     "away": "Sassuolo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-07T19:45:00Z",
     "home": "Fiorentina",
     "away": "Cagliari",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-07T20:00:00Z",
     "home": "Sevilla FC",
     "away": "Málaga",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-07T20:15:00Z",
     "home": "Alverca",
     "away": "Moreirense",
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
     "played": 14,
     "pts": 22,
     "gd": 0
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
    "home": "Houston Rockets",
    "away": "Phoenix Suns",
    "score": "121-110",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Milwaukee Bucks",
    "score": "136-109",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Orlando Magic",
    "score": "105-118",
    "status": "Final"
   },
   {
    "home": "New York Knicks",
    "away": "Washington Wizards",
    "score": "112-115",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "LA Clippers",
    "score": "105-104",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Los Angeles Lakers",
    "score": "113-117",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Sacramento Kings",
    "score": "82-70",
    "status": "3rd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Indiana Pacers",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-08T00:00:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-08T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-08T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-08T01:00:00Z"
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
     "title": "Barnet avoid upset with extra-time victory over Plymouth Parkway",
     "published": "2026-12-07T00:12:23+00:00",
     "summary": "Charlie Lakin scored a 112th-minute for Barnet as the League Two leaders beat seventh-tier Plymouth Parkway 1-0 in the second round of the FA Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "Are we finally seeing the best of De Zerbi's Spurs?",
     "published": "2026-12-07T00:03:40+00:00",
     "summary": "Match of the Day's Danny Murphy speaks on how impressive Tottenham Hotspur played against Arsenal."
    },
    {
     "ref": "bbc_football#2",
     "title": "Were Sunderland 'lucky' with penalty decisions?",
     "published": "2026-12-07T00:03:34+00:00",
     "summary": "Danny Murphy analyses penalty major incidents during Sunderland's win over Newcastle United following protests from manager Matthias Jaissle."
    },
    {
     "ref": "bbc_football#3",
     "title": "Can anyone catch Arsenal in Premier League title race?",
     "published": "2026-12-06T23:45:07+00:00",
     "summary": "Danny Murphy and Toby Alderweireld discuss whether the Premier League title is \"Arsenal's to lose\" this season, with other teams unable to take advantage of their slip in form."
    },
    {
     "ref": "bbc_football#4",
     "title": "Football Daily",
     "published": "2026-12-06T23:34:00+00:00",
     "summary": "Joe Smith and Laurie Whitwell join Rick and Lloyd to discuss the Man United fan protests"
    },
    {
     "ref": "bbc_football#5",
     "title": "'We know what they're capable of now' - can Spurs push for Champions League?",
     "published": "2026-12-06T23:27:20+00:00",
     "summary": "Match of the Day pundit Danny Murphy explains why Tottenham's performance in Sunday's draw with Arsenal was so encouraging for their players and fans."
    },
    {
     "ref": "bbc_football#6",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-06T22:06:07+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#7",
     "title": "Kroupi on Arsenal's radar - Monday's gossip",
     "published": "2026-12-06T21:38:23+00:00",
     "summary": "Arsenal have Eli Junior Kroupi and Antonio Nusa on their radar, Bayern Munich are leading the race for Phil Foden, Chelsea want to keep hold of Estevao, plus more."
    },
    {
     "ref": "bbc_football#8",
     "title": "Extraordinary era is over - but Arsenal set pace in throwback season",
     "published": "2026-12-06T21:31:26+00:00",
     "summary": "An element of normality is returning to the Premier League after an extraordinary era of entertainment - but Arsenal's draw at Tottenham proves the Gunners remain the team to beat."
    },
    {
     "ref": "bbc_football#9",
     "title": "Lincoln name ex-Swansea boss Sheehan as head coach",
     "published": "2026-12-06T21:16:34+00:00",
     "summary": "Lincoln City name ex-Swansea City boss Alan Sheehan as their head coach on a contract until the end of the 2029-30 season."
    },
    {
     "ref": "bbc_football#10",
     "title": "Belgium or Germany await Wales in Euro 2028 qualifying",
     "published": "2026-12-06T21:05:30+00:00",
     "summary": "Co-hosts Wales will face the winner of the Nations League quarter-final between Belgium and Germany in Euro 2028 qualifying."
    },
    {
     "ref": "bbc_football#11",
     "title": "Hibs & Rangers ready for dry run before Hampden final",
     "published": "2026-12-06T20:19:00+00:00",
     "summary": "Hibernian and Rangers meet at Ibrox in the Scottish Premiership on Monday in a dress rehearsal for Sunday's Premier Sports Cup final."
    },
    {
     "ref": "bbc_football#12",
     "title": "Hibs & Rangers ready for dry run before Hampden final",
     "published": "2026-12-06T20:19:00+00:00",
     "summary": "Hibernian and Rangers meet at Ibrox in the Scottish Premiership on Monday in a dress rehearsal for Sunday's Premier Sports Cup final."
    },
    {
     "ref": "bbc_football#13",
     "title": "Hallgrimsson pleased by four-team qualifying group",
     "published": "2026-12-06T20:16:47+00:00",
     "summary": "Republic of Ireland manager Heimir Hallgrimsson said that a four-team group is what he wanted in Euro 2028 qualifying."
    },
    {
     "ref": "bbc_football#14",
     "title": "Hume penalty earns Sunderland Tyne-Wear derby victory",
     "published": "2026-12-06T20:00:18+00:00",
     "summary": "Trai Hume's first-half penalty gives Sunderland a 1-0 win over Newcastle United in a dramatic Tyne-Wear derby."
    },
    {
     "ref": "bbc_football#15",
     "title": "Fulham twice come from behind to draw with Everton",
     "published": "2026-12-06T20:00:15+00:00",
     "summary": "Fulham twice come from behind through goals from Hugo Larsson and Kenny Tete to draw 2-2 with Everton at the Hill Dickinson Stadium."
    },
    {
     "ref": "bbc_football#16",
     "title": "Late Gabriel header rescues point for Arsenal against Spurs",
     "published": "2026-12-06T20:00:11+00:00",
     "summary": "Gabriel's 74th-minute header from a superb Declan Rice delivery earns Arsenal a draw in the north London derby at Tottenham."
    },
    {
     "ref": "bbc_football#17",
     "title": "Crewe earn extra-time victory over nine-man Plymouth",
     "published": "2026-12-06T19:55:59+00:00",
     "summary": "League Two Crewe advance to the third round of the FA Cup as they beat nine-man Plymouth of League One 3-2 after extra-time."
    },
    {
     "ref": "bbc_football#18",
     "title": "Players are 'disappointed' and 'frustrated' after Arsenal draw - De Zerbi",
     "published": "2026-12-06T19:46:28+00:00",
     "summary": "Tottenham Hotspur head coach Roberto De Zerbi says he is \"disappointed\" his side did not \"win the game\" after a late goal from Arsenal's Gabriel denied Spurs a first north London derby victory since 2022."
    },
    {
     "ref": "bbc_football#19",
     "title": "Arsenal performance 'incredible' but team must 'improve' - Arteta",
     "published": "2026-12-06T19:30:57+00:00",
     "summary": "Arsenal manager Mikel Arteta praises his sides \"incredible\" performance after their 1-1 draw away to Tottenham extends their lead at the top of the Premier League to four points."
    },
    {
     "ref": "bbc_football#20",
     "title": "'Brainless and unprofessional' - Dedic sorry for 154 seconds of chaos",
     "published": "2026-12-06T19:26:15+00:00",
     "summary": "Amar Dedic endured a nightmare first Tyne-Wear derby after the Newcastle full-back came on as a substitute and conceded a penalty before being sent off."
    },
    {
     "ref": "bbc_football#21",
     "title": "O'Neill content with NI's Euro 2028 qualifying group",
     "published": "2026-12-06T19:25:38+00:00",
     "summary": "Northern Ireland boss Michael O'Neill says he is \"relatively pleased\" with their five-team Euro 2028 qualifying group that will contain either Netherlands or Portugal."
    },
    {
     "ref": "bbc_football#22",
     "title": "Man City spent £420m on players after learning of charges verdict",
     "published": "2026-12-06T19:23:54+00:00",
     "summary": "Manchester City completed the signing of five players worth £420m in the summer after being sent a draft verdict of the Premier League charges against them, new documents show."
    },
    {
     "ref": "bbc_football#23",
     "title": "Sweden or Serbia? England learn Euro 2028 qualifying opponents",
     "published": "2026-12-06T18:56:29+00:00",
     "summary": "England will face Sweden, Romania and Belarus in Group E of their Euro 2028 qualifying group if they beat Norway in the Nations League quarter-finals in March."
    },
    {
     "ref": "bbc_football#24",
     "title": "The powerful figures and detail behind Man City deception - over 958 pages",
     "published": "2026-12-06T18:46:09+00:00",
     "summary": "BBC Sport looks at the key points from the 958-page judgement of an independent commission into Man City's financial breaches."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF Corners & Cards Stats 2026 (MLS): Corners per Game, Yellow Cards, Shots | All Football - 懂球帝",
     "published": "2026-12-06T20:50:20+00:00",
     "summary": "Inter Miami CF Corners & Cards Stats 2026 (MLS): Corners per Game, Yellow Cards, Shots | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "inter%25252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%252525252525 - Football.com",
     "published": "2026-12-06T20:44:12+00:00",
     "summary": "inter%25252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Cristiano Ronaldo or Lionel Messi: One GOAT left out as Gianluigi Buffon names the best penalty taker he ev... - World Soccer Talk",
     "published": "2026-12-06T19:56:00+00:00",
     "summary": "Cristiano Ronaldo or Lionel Messi: One GOAT left out as Gianluigi Buffon names the best penalty taker he ev... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Charlotte FC - FC Cincinnati 2 - 0 | RED CARD - Julián Malatini - Yahoo Sports",
     "published": "2026-12-06T19:14:25+00:00",
     "summary": "Charlotte FC - FC Cincinnati 2 - 0 | RED CARD - Julián Malatini Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Melbourne Pro Mark Zakhary to represent Australia at Red Bull Wings Cup World Final in Miami - Esports Kingdom",
     "published": "2026-12-06T18:05:01+00:00",
     "summary": "Melbourne Pro Mark Zakhary to represent Australia at Red Bull Wings Cup World Final in Miami Esports Kingdom"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Former Inter Miami teammate reveals incredible Lionel Messi anecdote: “I felt like Goku was there” - Pasión Fútbol",
     "published": "2026-12-06T17:02:00+00:00",
     "summary": "Former Inter Miami teammate reveals incredible Lionel Messi anecdote: “I felt like Goku was there” Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "inter%252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%25252525252525252525252525 - Football.com",
     "published": "2026-12-06T16:59:31+00:00",
     "summary": "inter%252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%25252525252525252525252525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "A debate over Leo Messi and Cristiano Ronaldo ends in tragedy: Five young men face murder trial - MARCA",
     "published": "2026-12-06T16:24:10+00:00",
     "summary": "A debate over Leo Messi and Cristiano Ronaldo ends in tragedy: Five young men face murder trial MARCA"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Tevez on copying Messi's moves: \"I'd smash my face into the wall\" - LiveScore",
     "published": "2026-12-06T14:45:25+00:00",
     "summary": "Tevez on copying Messi's moves: \"I'd smash my face into the wall\" LiveScore"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "MLS Announces New Competition Format for the 2027-28 MLS Season - Inter Miami CF",
     "published": "2026-12-06T13:57:18+00:00",
     "summary": "MLS Announces New Competition Format for the 2027-28 MLS Season Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "How to Watch FC Dallas vs. St. Louis City SC: TV Channel, Live Stream, Time - FOX Sports",
     "published": "2026-12-06T13:38:00+00:00",
     "summary": "How to Watch FC Dallas vs. St. Louis City SC: TV Channel, Live Stream, Time FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Columbus Crew gutted by 'cruel' end to memorable season on late penalty - The Columbus Dispatch",
     "published": "2026-12-06T13:31:00+00:00",
     "summary": "Columbus Crew gutted by 'cruel' end to memorable season on late penalty The Columbus Dispatch"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Lionel Messi Net Worth Now: Inter Miami Star Hits $1.1 Billion as Billionaire Status Holds After Playoff Exit - International Business Times Australia",
     "published": "2026-12-06T13:16:01+00:00",
     "summary": "Lionel Messi Net Worth Now: Inter Miami Star Hits $1.1 Billion as Billionaire Status Holds After Playoff Exit International Business Times Australia"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "MLS Salary Figures Show Messi and Inter Miami's Lead - Football.com",
     "published": "2026-12-06T11:15:26+00:00",
     "summary": "MLS Salary Figures Show Messi and Inter Miami's Lead Football.com"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 - Tribuna.com",
     "published": "2026-12-06T06:58:29+00:00",
     "summary": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "David Beckham wanted Glazers out and gave green light for Man Utd takeover - The Mirror",
     "published": "2026-12-06T06:00:00+00:00",
     "summary": "David Beckham wanted Glazers out and gave green light for Man Utd takeover The Mirror"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - New Castle News",
     "published": "2026-12-06T04:34:46+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez New Castle News"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Highlights Inter Miami CF vs DC United: Inter Miami CF 4-0 DC United, goals and key moments | All Football - 懂球帝",
     "published": "2026-12-06T03:37:58+00:00",
     "summary": "Highlights Inter Miami CF vs DC United: Inter Miami CF 4-0 DC United, goals and key moments | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Leagues Cup 2027: América, Chivas and Cruz Azul headline the Liga MX teams looking to conquer the tournamen... - Pasión Fútbol",
     "published": "2026-12-06T00:24:19+00:00",
     "summary": "Leagues Cup 2027: América, Chivas and Cruz Azul headline the Liga MX teams looking to conquer the tournamen... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Crew Face Revolution in MLS Cup Conference Semifinal - Wisevoter",
     "published": "2026-12-06T00:24:00+00:00",
     "summary": "Crew Face Revolution in MLS Cup Conference Semifinal Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup - Pasión Fútbol",
     "published": "2026-12-06T00:21:06+00:00",
     "summary": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX - Pasión Fútbol",
     "published": "2026-12-06T00:18:35+00:00",
     "summary": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami faces Rodrigo De Paul uncertainty: Three potential signings to strengthen Lionel Messi’s midfie... - Pasión Fútbol",
     "published": "2026-12-05T23:23:04+00:00",
     "summary": "Inter Miami faces Rodrigo De Paul uncertainty: Three potential signings to strengthen Lionel Messi’s midfie... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Tigre target Javier Mascherano as head coach for 2027 season - 懂球帝",
     "published": "2026-12-05T22:33:00+00:00",
     "summary": "Tigre target Javier Mascherano as head coach for 2027 season 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot - YSscores",
     "published": "2026-12-05T21:46:54+00:00",
     "summary": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot YSscores"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench - ClutchPoints",
     "published": "2026-12-06T16:12:18+00:00",
     "summary": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss - CBS Sports",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija News: Drops 23 in Saturday's loss - RotoWire",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Deni Avdija News: Drops 23 in Saturday's loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense - The Jerusalem Post",
     "published": "2026-12-06T14:42:30+00:00",
     "summary": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - NewsBreak: Local News & Alerts",
     "published": "2026-12-06T13:41:45+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - FantasyPros",
     "published": "2026-12-06T13:29:55+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange - AOL.com",
     "published": "2026-12-06T13:07:50+00:00",
     "summary": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Avdija, Lillard Argue as Portland Exits NBA Cup - JFeed",
     "published": "2026-12-06T11:44:06+00:00",
     "summary": "Avdija, Lillard Argue as Portland Exits NBA Cup JFeed"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "The Jerusalem Post - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "The Jerusalem Post The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies - 懂球帝",
     "published": "2026-12-06T10:19:00+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ - Ynetnews",
     "published": "2026-12-06T08:58:46+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss - NDTV Sports",
     "published": "2026-12-06T08:55:16+00:00",
     "summary": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija gets the and-1 to fall - ESPN",
     "published": "2026-12-06T08:31:54+00:00",
     "summary": "Deni Avdija gets the and-1 to fall ESPN"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies - Rip City Project",
     "published": "2026-12-06T07:12:17+00:00",
     "summary": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Scores 23 Points In Loss To Grizzlies - FanDuel",
     "published": "2026-12-06T06:30:28+00:00",
     "summary": "Deni Avdija Scores 23 Points In Loss To Grizzlies FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija with the hoop & harm, 12/05/2026 - Yahoo Sports",
     "published": "2026-12-06T05:27:37+00:00",
     "summary": "Deni Avdija with the hoop & harm, 12/05/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "The new-look Blazers are proving Deni Avdija is more than a regular star - Rip City Project",
     "published": "2026-12-06T01:00:00+00:00",
     "summary": "The new-look Blazers are proving Deni Avdija is more than a regular star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-05T22:42:34+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija Ranks 10th on Kia MVP Ladder After 23.9-Point Start for Trail Blazers - 懂球帝",
     "published": "2026-12-05T21:02:00+00:00",
     "summary": "Deni Avdija Ranks 10th on Kia MVP Ladder After 23.9-Point Start for Trail Blazers 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Makes NBA MVP List - Blazer's Edge",
     "published": "2026-12-05T20:39:41+00:00",
     "summary": "Deni Avdija Makes NBA MVP List Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel - 재경일보",
     "published": "2026-12-05T17:50:00+00:00",
     "summary": "Portland vs. Memphis matchup on the 6th… focus on Deni Avdija and Ty Jerome scoring duel 재경일보"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time - Haaretz",
     "published": "2026-12-05T02:19:00+00:00",
     "summary": "Deni Avdija Makes NBA MVP Ladder's Top 10 for the First Time Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Avdija getting higher usage with Portland injuries - NBC Sports",
     "published": "2026-12-04T19:06:36+00:00",
     "summary": "Avdija getting higher usage with Portland injuries NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers - Rip City Project",
     "published": "2026-12-04T18:30:36+00:00",
     "summary": "Deni Avdija has moved past All-Star and into All-NBA territory for Blazers Rip City Project"
    }
   ]
  }
 ]
}
</input>