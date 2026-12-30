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
  "home": "Fulham",
  "away": "Arsenal",
  "kickoff_utc": "2026-12-30T19:30:00Z"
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T18:00:00Z",
     "home": "Wrexham",
     "away": "Blackburn",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-29T18:45:00Z",
     "home": "Casa Pia",
     "away": "Famalicão",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T19:30:00Z",
     "home": "Tottenham",
     "away": "Brighton Hove",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T19:30:00Z",
     "home": "Hull City",
     "away": "Leeds United",
     "status": "FINISHED",
     "score": "0-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "West Brom",
     "away": "Preston NE",
     "status": "FINISHED",
     "score": "0-6"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Bristol City",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Burnley",
     "away": "Lincoln City",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Swansea",
     "away": "QPR",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Middlesbrough",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Norwich",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Derby County",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Millwall",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T19:45:00Z",
     "home": "Watford",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T20:00:00Z",
     "home": "Birmingham",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "3-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-29T20:15:00Z",
     "home": "Southampton",
     "away": "West Ham",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-29T20:15:00Z",
     "home": "Everton",
     "away": "Man City",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-29T20:45:00Z",
     "home": "SL Benfica",
     "away": "Sporting CP",
     "status": "FINISHED",
     "score": "3-1"
    }
   ],
   "today": [
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Newcastle",
     "away": "Nottingham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Crystal Palace",
     "away": "Bournemouth",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Man United",
     "away": "Sunderland",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Coventry City",
     "away": "Brentford",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Fulham",
     "away": "Arsenal",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Estoril Praia",
     "away": "Alverca",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Ipswich Town",
     "away": "Chelsea",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Aston Villa",
     "away": "Liverpool",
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
     "played": 18,
     "pts": 35,
     "gd": 12
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 18,
     "pts": 34,
     "gd": 25
    },
    {
     "pos": 4,
     "team": "Leeds United",
     "played": 18,
     "pts": 30,
     "gd": 13
    },
    {
     "pos": 5,
     "team": "Liverpool",
     "played": 17,
     "pts": 30,
     "gd": 7
    },
    {
     "pos": 6,
     "team": "Aston Villa",
     "played": 17,
     "pts": 28,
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
    "home": "Atlanta Hawks",
    "away": "Chicago Bulls",
    "score": "112-111",
    "status": "Final"
   },
   {
    "home": "Charlotte Hornets",
    "away": "Orlando Magic",
    "score": "102-79",
    "status": "Final"
   },
   {
    "home": "Indiana Pacers",
    "away": "LA Clippers",
    "score": "120-118",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Miami Heat",
    "score": "105-97",
    "status": "4th Qtr"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "San Antonio Spurs",
    "score": "104-123",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Milwaukee Bucks",
    "score": "116-104",
    "status": "Final"
   },
   {
    "home": "Portland Trail Blazers",
    "away": "Brooklyn Nets",
    "score": "20-18",
    "status": "1st Qtr"
   },
   {
    "home": "Sacramento Kings",
    "away": "Philadelphia 76ers",
    "score": "9-24",
    "status": "1st Qtr"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-30T03:30:00Z"
   }
  ],
  "games_today": [
   {
    "home": "Detroit Pistons",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-31T00:00:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-31T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Boston Celtics",
    "score": null,
    "status": "2026-12-31T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-31T02:00:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-31T02:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-31T03:00:00Z"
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
     "title": "'Be careful what you wish for' - Moyes warns fans",
     "published": "2026-12-29T23:54:57+00:00",
     "summary": "Everton boss David Moyes warns fans to be \"careful what you wish for\" after they voiced their frustration at the club's recent poor run of form."
    },
    {
     "ref": "bbc_football#1",
     "title": "Spurs on the up but De Zerbi must fix obvious striker flaw",
     "published": "2026-12-29T23:23:18+00:00",
     "summary": "Tottenham Hotspur's clear improvement under Roberto de Zerbi risks stalling unless they sign a capable striker in January, says chief football writer Phil McNulty."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Passports out for Farke' - why Leeds fans are dreaming of Europe",
     "published": "2026-12-29T23:12:26+00:00",
     "summary": "Leeds United are up to fourth in the Premier League, their best position at this stage of a season since 2002."
    },
    {
     "ref": "bbc_football#3",
     "title": "Donnarumma dropped & Leeds move into top four",
     "published": "2026-12-29T23:03:00+00:00",
     "summary": "Donnarumma dropped as City drop points, & Leeds smash Hull 5-0 to move into the Top 4!"
    },
    {
     "ref": "bbc_football#4",
     "title": "Everton left to rue missed chances in goalless draw against Man City",
     "published": "2026-12-29T22:58:30+00:00",
     "summary": "Geronimo Rulli enjoys a clean sheet on his Premier League debut, as the Manchester City goalkeeper frustrates Everton at the Hill Dickinson Stadium, as the Premier League match between the two sides finishes goalless."
    },
    {
     "ref": "bbc_football#5",
     "title": "Chelsea open to selling Fofana - Wednesday's gossip",
     "published": "2026-12-29T22:32:54+00:00",
     "summary": "Chelsea are open to selling Wesley Fofana, Manchester United's Amad Diallo is in demand, and Everton lead the race to sign Espanyol striker Roberto Fernandez."
    },
    {
     "ref": "bbc_football#6",
     "title": "Wrexham didn't need to lose our cool - Parkinson on Blackburn defeat",
     "published": "2026-12-29T22:32:16+00:00",
     "summary": "Phil Parkinson is disappointed that Wrexham lost their cool in a narrow 1-0 defeat to Blackburn Rovers that ends their six-game home unbeaten run."
    },
    {
     "ref": "bbc_football#7",
     "title": "Arsenal must use 'special talent' Dowman - Arteta",
     "published": "2026-12-29T22:31:51+00:00",
     "summary": "Arsenal manager Mikel Arteta says teenager Max Dowman is a \"special talent\" which the Gunners \"need to use\" in their bid to retain the Premier League."
    },
    {
     "ref": "bbc_football#8",
     "title": "Five-star Leeds thrash Hull to move into top four",
     "published": "2026-12-29T22:29:08+00:00",
     "summary": "Leeds United end Hull City's unbeaten home league record this season in emphatic style as the away side win 5-0 to move into the Premier League top four."
    },
    {
     "ref": "bbc_football#9",
     "title": "Marmoush scores but Tottenham held at home by Brighton",
     "published": "2026-12-29T22:29:05+00:00",
     "summary": "Omar Marmoush responds to recent criticism from his manager Roberto De Zerbi by scoring for Tottenham, but it's not enough for victory, as the home side are held to a 1-1 draw with Brighton in the Premier League."
    },
    {
     "ref": "bbc_football#10",
     "title": "'Class act' Garner, Cherki struggles - player ratings for Everton v Man City",
     "published": "2026-12-29T22:12:39+00:00",
     "summary": "How Everton and Man City players rated in their Premier League match."
    },
    {
     "ref": "bbc_football#11",
     "title": "Is O'Neill losing his magic touch? Scottish Premiership key questions",
     "published": "2026-12-29T22:01:57+00:00",
     "summary": "What should we look out for in Wednesday's six Scottish Premiership fixtures?"
    },
    {
     "ref": "bbc_football#12",
     "title": "Key questions for Wednesday's Scottish Premiership",
     "published": "2026-12-29T22:01:57+00:00",
     "summary": "What should we look out for in Wednesday's six Scottish Premiership fixtures?"
    },
    {
     "ref": "bbc_football#13",
     "title": "'A phenomenal career' - Republic of Ireland stalwart McClean retires",
     "published": "2026-12-29T20:36:54+00:00",
     "summary": "McClean had played for Derry City, Sunderland, West Brom, Stoke City, Wigan Athletic and Wrexham."
    },
    {
     "ref": "bbc_football#14",
     "title": "Rulli justifies Donnarumma call but Man City fail to put pressure on Arsenal",
     "published": "2026-12-29T20:00:14+00:00",
     "summary": "Geronimo Rulli justified Manchester City manager Enzo Maresca's decision to drop number one Gianluigi Donnarumma by keeping a clean sheet in Tuesday's goalless draw at Everton."
    },
    {
     "ref": "bbc_football#15",
     "title": "Oxford to appoint Appleton as interim head coach",
     "published": "2026-12-29T19:18:47+00:00",
     "summary": "Oxford United will appoint former boss Michael Appleton as their interim head coach, BBC Radio Oxford report."
    },
    {
     "ref": "bbc_football#16",
     "title": "Why did Scottish clubs fail to vote through youth football changes in 2026?",
     "published": "2026-12-29T17:30:56+00:00",
     "summary": "Plans were put forward aimed at developing home-grown talent, so what were the stumbling blocks?"
    },
    {
     "ref": "bbc_football#17",
     "title": "Why did clubs fail to vote through youth football changes in 2026?",
     "published": "2026-12-29T17:30:56+00:00",
     "summary": "Plans were put forward aimed at developing home-grown talent, so what were the stumbling blocks?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Aluko likely to lead Ipswich in next two games",
     "published": "2026-12-29T17:20:53+00:00",
     "summary": "Sone Aluko is likely to stay in charge of Ipswich Town for their next two Premier League games as they search for a replacement for Gary O'Neil."
    },
    {
     "ref": "bbc_football#19",
     "title": "Celtic not in 'bad shape' for title run-in - Forrest",
     "published": "2026-12-29T16:47:20+00:00",
     "summary": "Celtic are not in the \"bad shape\" they were at this time last season before going on to win the Scottish title, winger James Forrest has insisted despite falling further behind Rangers."
    },
    {
     "ref": "bbc_football#20",
     "title": "Celtic not in 'bad shape' for title run-in - Forrest",
     "published": "2026-12-29T16:47:20+00:00",
     "summary": "Celtic are not in the \"bad shape\" they were at this time last season before going on to win the Scottish title, winger James Forrest has insisted despite falling further behind Rangers."
    },
    {
     "ref": "bbc_football#21",
     "title": "'Mistake to stay quiet' - Fofana apologises to Chelsea fans",
     "published": "2026-12-29T14:17:07+00:00",
     "summary": "Chelsea defender Wesley Fofana apologises to fans, saying it was a \"mistake to stay quiet\" following a controversial interview with a YouTuber last month."
    },
    {
     "ref": "bbc_football#22",
     "title": "McInnes warns of Dundee threat to Premiership leaders",
     "published": "2026-12-29T14:03:29+00:00",
     "summary": "Derek McInnes tells his Rangers players that their 2-2 draw at Dens Park in October means the Scottish Premiership leaders cannot take victory for granted when Dundee visit on Wednesday."
    },
    {
     "ref": "bbc_football#23",
     "title": "Pogba urges legends to stop 'killing' Man Utd in media",
     "published": "2026-12-29T11:39:58+00:00",
     "summary": "Former Manchester United midfielder Paul Pogba urges ex-players to stop \"killing\" the current squad in the media amid the club's struggles this season."
    },
    {
     "ref": "bbc_football#24",
     "title": "Konate on Liverpool exit and wanting to become best in the world",
     "published": "2026-12-29T10:11:39+00:00",
     "summary": "Ibrahima Konate says his Liverpool departure was \"not what the fans think\" as he aims to become the best centre-back in the world at Real Madrid."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Atlanta United (UNLEASHED) v Inter Miami CF (DOMINATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T03:15:32+00:00",
     "summary": "Atlanta United (UNLEASHED) v Inter Miami CF (DOMINATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi Says Father’s Death Diminished His Love For Football - LEADERSHIP Newspapers",
     "published": "2026-12-30T00:32:45+00:00",
     "summary": "Messi Says Father’s Death Diminished His Love For Football LEADERSHIP Newspapers"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Whitecaps FC (PILLAR) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T23:56:57+00:00",
     "summary": "Whitecaps FC (PILLAR) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "The Viral Lionel Messi “Ownership” Hoax That Fooled Everyone—And Why Fans Bought It - Yahoo Sports",
     "published": "2026-12-29T23:17:00+00:00",
     "summary": "The Viral Lionel Messi “Ownership” Hoax That Fooled Everyone—And Why Fans Bought It Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "New York City FC (THREAT) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T23:16:50+00:00",
     "summary": "New York City FC (THREAT) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (EXECUTIONER) v Whitecaps FC (PILLAR) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T23:16:50+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v Whitecaps FC (PILLAR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "South Florida Pro Soccer Looks Ahead to 2027 - The Boca Raton Tribune",
     "published": "2026-12-29T22:50:35+00:00",
     "summary": "South Florida Pro Soccer Looks Ahead to 2027 The Boca Raton Tribune"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Lionel Messi could be a decisive factor in MLS collective bargaining talks next year - Bolavip US",
     "published": "2026-12-29T22:32:34+00:00",
     "summary": "Lionel Messi could be a decisive factor in MLS collective bargaining talks next year Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Could a financial dispute end Messi's career? MLS faces potential shutdown in 2028 - Dailysports",
     "published": "2026-12-29T21:26:59+00:00",
     "summary": "Could a financial dispute end Messi's career? MLS faces potential shutdown in 2028 Dailysports"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Saviola: We will never see another player like Messi - Operativ Məlumat Mərkəzi",
     "published": "2026-12-29T21:23:13+00:00",
     "summary": "Saviola: We will never see another player like Messi Operativ Məlumat Mərkəzi"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (EXECUTIONER) v New York City FC (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T21:20:37+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v New York City FC (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "New York City FC (HAYMAKER) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T21:20:36+00:00",
     "summary": "New York City FC (HAYMAKER) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Whitecaps FC (TROOPER) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T20:22:25+00:00",
     "summary": "Whitecaps FC (TROOPER) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Former Eastern Florida State Titan Emmanuel Mukisa of Uganda Was Drafted in MLS SuperDraft - Space Coast Daily",
     "published": "2026-12-29T19:03:57+00:00",
     "summary": "Former Eastern Florida State Titan Emmanuel Mukisa of Uganda Was Drafted in MLS SuperDraft Space Coast Daily"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (EDEN) v New York City FC (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T18:48:20+00:00",
     "summary": "Inter Miami CF (EDEN) v New York City FC (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Atlanta United (SAINT) v Inter Miami CF (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T18:48:17+00:00",
     "summary": "Atlanta United (SAINT) v Inter Miami CF (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Messi named futsal club owner – but there’s a catch - Qazinform",
     "published": "2026-12-29T18:44:38+00:00",
     "summary": "Messi named futsal club owner – but there’s a catch Qazinform"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami CF (EDEN) v Whitecaps FC (TROOPER) Odds - FanDuel Sportsbook",
     "published": "2026-12-29T18:26:11+00:00",
     "summary": "Inter Miami CF (EDEN) v Whitecaps FC (TROOPER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Record-breaking year ahead? Inter Miami captain Lionel Messi enters 2027 with several historic milestones in sight - Livemint",
     "published": "2026-12-29T16:55:15+00:00",
     "summary": "Record-breaking year ahead? Inter Miami captain Lionel Messi enters 2027 with several historic milestones in sight Livemint"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Difference between Messi and Ronaldo's transfer values revealed - Zamin.uz",
     "published": "2026-12-29T16:46:00+00:00",
     "summary": "Difference between Messi and Ronaldo's transfer values revealed Zamin.uz"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Official announcement turns out to be a hoax: what's the truth behind Messi's new deal? - Goal.com",
     "published": "2026-12-29T16:27:26+00:00",
     "summary": "Official announcement turns out to be a hoax: what's the truth behind Messi's new deal? Goal.com"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Official: The GOAT has been named! Messi or Ronaldo? - Dailysports",
     "published": "2026-12-29T15:08:54+00:00",
     "summary": "Official: The GOAT has been named! Messi or Ronaldo? Dailysports"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Cristiano Ronaldo and Lionel Messi Set Their Comeback Dates: When Will They Return for Al-Nassr and Inter Miami? - Soy Futbol",
     "published": "2026-12-29T14:25:45+00:00",
     "summary": "Cristiano Ronaldo and Lionel Messi Set Their Comeback Dates: When Will They Return for Al-Nassr and Inter Miami? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Messi’s Inter Miami set to bolster goalkeeping options with Uruguay international - Diario AS",
     "published": "2026-12-29T12:34:32+00:00",
     "summary": "Messi’s Inter Miami set to bolster goalkeeping options with Uruguay international Diario AS"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Cristiano Ronaldo vs Lionel Messi – Who had a better 2026? Goals, assists & trophies compared - Khel Now",
     "published": "2026-12-29T11:05:00+00:00",
     "summary": "Cristiano Ronaldo vs Lionel Messi – Who had a better 2026? Goals, assists & trophies compared Khel Now"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "NBA veteran’s sister accuses Israeli NBA star Deni Avdija of killing children - World Israel News",
     "published": "2026-12-29T20:13:18+00:00",
     "summary": "NBA veteran’s sister accuses Israeli NBA star Deni Avdija of killing children World Israel News"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Pistons keep Deni Avdija in check on Sunday - NBC Sports",
     "published": "2026-12-29T18:36:36+00:00",
     "summary": "Pistons keep Deni Avdija in check on Sunday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "\"I Don’t Work for the NBA\": Anna Horford Doubles Down After Jewish Advocacy CEO Demands League Action Over Her Deni Avdija Remark - Sportskeeda",
     "published": "2026-12-29T18:34:00+00:00",
     "summary": "\"I Don’t Work for the NBA\": Anna Horford Doubles Down After Jewish Advocacy CEO Demands League Action Over Her Deni Avdija Remark Sportskeeda"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Jewish Advocacy Leader Urges Warriors to Intervene After Al Horford’s Sister Makes Hurtful Deni Avdija Comments - EssentiallySports",
     "published": "2026-12-29T17:11:00+00:00",
     "summary": "Jewish Advocacy Leader Urges Warriors to Intervene After Al Horford’s Sister Makes Hurtful Deni Avdija Comments EssentiallySports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "NBA, Golden State Warriors Urged to Denounce ‘Blood Libel’ Targeting Israeli All-Star Deni Avdija - Algemeiner.com",
     "published": "2026-12-29T17:01:00+00:00",
     "summary": "NBA, Golden State Warriors Urged to Denounce ‘Blood Libel’ Targeting Israeli All-Star Deni Avdija Algemeiner.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "NBA player’s sister sparks outrage with fresh antisemitic jab at Deni Avdija - The Times of Israel",
     "published": "2026-12-29T16:44:00+00:00",
     "summary": "NBA player’s sister sparks outrage with fresh antisemitic jab at Deni Avdija The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Warriors Star’s Sister Calls Out Israel’s Deni Avdija in Stunning Outburst - Heavy.com",
     "published": "2026-12-29T15:56:44+00:00",
     "summary": "Warriors Star’s Sister Calls Out Israel’s Deni Avdija in Stunning Outburst Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija's Free-Throw Struggles Are Becoming a Concerning Problem for the Trail Blazers - roundtable.io",
     "published": "2026-12-29T13:00:43+00:00",
     "summary": "Deni Avdija's Free-Throw Struggles Are Becoming a Concerning Problem for the Trail Blazers roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "'This is a blood libel': NBA urged to condemn Anna Horford's attack on Deni Avdija - Ynetnews",
     "published": "2026-12-29T11:28:49+00:00",
     "summary": "'This is a blood libel': NBA urged to condemn Anna Horford's attack on Deni Avdija Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "NBA Star Deni Avdija: Guilty of Being Israeli - HonestReporting",
     "published": "2026-12-29T10:04:34+00:00",
     "summary": "NBA Star Deni Avdija: Guilty of Being Israeli HonestReporting"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Brooklyn Nets @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-29T07:08:10+00:00",
     "summary": "Brooklyn Nets @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets - WCNC",
     "published": "2026-12-28T21:43:00+00:00",
     "summary": "Deni Avdija Ranks 392nd in 9-Cat. I’m Buying | 6 Fantasy Basketball Trade Targets WCNC"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-28T19:48:27+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "David Aldridge Wonders Where the Washington Wizards Would Be If They Didn't Trade Deni Avdija - Heavy.com",
     "published": "2026-12-28T19:48:05+00:00",
     "summary": "David Aldridge Wonders Where the Washington Wizards Would Be If They Didn't Trade Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija’s Recent Shooting Slump Raises Concerns After Strong Start To The Season - Fadeaway World",
     "published": "2026-12-28T19:06:09+00:00",
     "summary": "Deni Avdija’s Recent Shooting Slump Raises Concerns After Strong Start To The Season Fadeaway World"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch - Heavy.com",
     "published": "2026-12-28T17:30:55+00:00",
     "summary": "Portland Trail Blazers Star Deni Avdija Sends Personal Message Amid Difficult Stretch Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution - Rip City Project",
     "published": "2026-12-28T16:00:00+00:00",
     "summary": "Deni Avdija's shooting slump gives Blazers an obvious New Year's resolution Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers' Deni Avdija: Poor efficiency continues - CBS Sports",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Trail Blazers' Deni Avdija: Poor efficiency continues CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija News: Poor efficiency continues - RotoWire",
     "published": "2026-12-28T03:34:04+00:00",
     "summary": "Deni Avdija News: Poor efficiency continues RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija gets the And-1, 12/27/2026 - Yahoo Sports",
     "published": "2026-12-28T02:42:06+00:00",
     "summary": "Deni Avdija gets the And-1, 12/27/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Ben Saraf working on ‘getting back to the team’ - NetsDaily",
     "published": "2026-12-28T02:31:00+00:00",
     "summary": "Ben Saraf working on ‘getting back to the team’ NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija - Heavy.com",
     "published": "2026-12-27T23:19:09+00:00",
     "summary": "Hall Of Famer Says Wizards Shouldn’t Regret Trading Deni Avdija Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star - Rip City Project",
     "published": "2026-12-27T17:06:54+00:00",
     "summary": "Deni Avdija's classy response to recent struggles prove he is Blazers' true star Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George - Wiz of Awes",
     "published": "2026-12-27T14:00:00+00:00",
     "summary": "Wizards need to avoid repeating Deni Avdija mistake with Kyshawn George Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - NewsBreak: Local News & Alerts",
     "published": "2026-12-27T13:07:14+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons NewsBreak: Local News & Alerts"
    }
   ]
  }
 ]
}
</input>