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
     "home": "Millwall",
     "away": "Sheffield Utd",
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
    "score": "116-116",
    "status": "4th Qtr"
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
     "title": "The best goals from round two of the FA Cup",
     "published": "2026-12-07T23:59:39+00:00",
     "summary": "Watch the best goals from round two of the FA Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "VAR dominates narrative in cup final dress rehearsal",
     "published": "2026-12-07T23:37:34+00:00",
     "summary": "All eyes were on the big calls at Easter Road as Rangers edged Hibernian in the Scottish League Cup final dry run."
    },
    {
     "ref": "bbc_football#2",
     "title": "VAR dominates narrative in cup final dress rehearsal",
     "published": "2026-12-07T23:37:34+00:00",
     "summary": "All eyes were on the big calls at Easter Road as Rangers edged Hibernian in the Scottish League Cup final dry run."
    },
    {
     "ref": "bbc_football#3",
     "title": "Notts County hold off Guiseley fightback to reach FA Cup third round",
     "published": "2026-12-07T23:21:30+00:00",
     "summary": "Seventh-tier Guiseley score two second-half penalties in five minutes but were unable to overturn a 3-0 deficit as League One Notts County win 4-2 to reach the FA Cup third round."
    },
    {
     "ref": "bbc_football#4",
     "title": "Somali ref denied World Cup duty is given Conference League game",
     "published": "2026-12-07T23:04:37+00:00",
     "summary": "Somali referee Omar Artan is appointed to officiate in the Conference League in a historic moment for European club football."
    },
    {
     "ref": "bbc_football#5",
     "title": "I'm A Celebrity winner crowned in series final featuring Rooney",
     "published": "2026-12-07T22:47:03+00:00",
     "summary": "Leigh Francis, Chloe Burrows and Wayne Rooney did battle to be crowned king or queen of the jungle."
    },
    {
     "ref": "bbc_football#6",
     "title": "Podcast: Rangers back on top after dramatic night at Hibs",
     "published": "2026-12-07T22:43:00+00:00",
     "summary": "Rangers beat Hibs in an action packed night of Scottish Premiership football."
    },
    {
     "ref": "bbc_football#7",
     "title": "Football Daily",
     "published": "2026-12-07T21:20:00+00:00",
     "summary": "Joe Hart, Andros Townsend, Rory Smith & Alistair Bruce Ball reflect on the weekend."
    },
    {
     "ref": "bbc_football#8",
     "title": "Haaland wants to join Barcelona - Tuesday's gossip",
     "published": "2026-12-07T21:16:15+00:00",
     "summary": "Erling Haaland has his heart set on a move to Barcelona, Arsenal and Brighton eye AC Milan's Alphadjo Cisse, plus more."
    },
    {
     "ref": "bbc_football#9",
     "title": "Birmingham keeper Beadle to serve extra suspension",
     "published": "2026-12-07T19:57:34+00:00",
     "summary": "Birmingham City goalkeeper James Beadle is to serve an extra game's ban for dissent after his red card against Bolton."
    },
    {
     "ref": "bbc_football#10",
     "title": "Man Utd drawn away to Chelsea in FA Cup third round",
     "published": "2026-12-07T19:31:34+00:00",
     "summary": "Manchester United drawn away to Chelsea in the third round of the FA Cup - one of six all-Premier League ties."
    },
    {
     "ref": "bbc_football#11",
     "title": "The unexpected and surprising details in the 958-page Man City document",
     "published": "2026-12-07T18:37:10+00:00",
     "summary": "The independent commission's report into Manchester City's financial breaches stretched over 958 pages - and hidden within it are some startling details."
    },
    {
     "ref": "bbc_football#12",
     "title": "Kilmarnock appoint ex-Hibs boss Gray as manager",
     "published": "2026-12-07T18:23:54+00:00",
     "summary": "Kilmarnock appoint David Gray as their new manager, three months on from his sacking as Hibernian head coach."
    },
    {
     "ref": "bbc_football#13",
     "title": "Kilmarnock appoint ex-Hibs boss Gray as manager",
     "published": "2026-12-07T18:23:54+00:00",
     "summary": "Kilmarnock appoint David Gray as their new manager, three months on from his sacking as Hibernian head coach."
    },
    {
     "ref": "bbc_football#14",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-07T18:22:00+00:00",
     "summary": "What changes are we seeing in the Lionesses squad as the 2027 World Cup approaches?"
    },
    {
     "ref": "bbc_football#15",
     "title": "BBC Women's Football Weekly",
     "published": "2026-12-07T18:22:00+00:00",
     "summary": "What changes are we seeing in the Lionesses squad as the 2027 World Cup approaches?"
    },
    {
     "ref": "bbc_football#16",
     "title": "Sheff Utd win appeal against Tanganga red card",
     "published": "2026-12-07T17:31:57+00:00",
     "summary": "Sheffield United successfully appeal against the red card shown to defender Japhet Tanganga in Friday's draw with West Ham."
    },
    {
     "ref": "bbc_football#17",
     "title": "Former South Africa footballer found murdered in Johannesburg",
     "published": "2026-12-07T17:16:57+00:00",
     "summary": "Mngomeni's wife raised the alarm on his disappearance after she was unable to reach him."
    },
    {
     "ref": "bbc_football#18",
     "title": "Norwich boss Clement to take medical leave from club",
     "published": "2026-12-07T16:34:55+00:00",
     "summary": "Norwich City boss Philippe Clement will take a \"period of medical leave\" from his role as head coach, the Championship club have announced."
    },
    {
     "ref": "bbc_football#19",
     "title": "Wales memories led Coleman to shock Lithuania role",
     "published": "2026-12-07T16:02:00+00:00",
     "summary": "New Lithuania boss Chris Coleman says fond memories of his Wales tenure spurred his return to international management."
    },
    {
     "ref": "bbc_football#20",
     "title": "Pochettino criticises Premier League over Yoro injury",
     "published": "2026-12-07T15:56:57+00:00",
     "summary": "Manchester United believe the Premier League's refusal to allow them more time to warm-up before the delayed clash with Coventry was to blame for the muscle injury suffered by Leny Yoro."
    },
    {
     "ref": "bbc_football#21",
     "title": "Tiverton Town seek funding as fears for future grow",
     "published": "2026-12-07T15:15:18+00:00",
     "summary": "Two-time FA Vase winners Tiverton Town could go out of business unless they can raise £40,000 to keep going until the end of the season."
    },
    {
     "ref": "bbc_football#22",
     "title": "Maresca 'did not speak' about charges when joining Man City",
     "published": "2026-12-07T15:07:05+00:00",
     "summary": "Manchester City manager Enzo Maresca says he \"did not speak\" to the club about its financial charges when he replaced Pep Guardiola and \"fully trusts\" those in charge."
    },
    {
     "ref": "bbc_football#23",
     "title": "England to host Nations League finals if Three Lions beat Norway",
     "published": "2026-12-07T14:26:13+00:00",
     "summary": "England will host next summer's Nations League finals - but only if the Three Lions beat Norway in their quarter-final in March."
    },
    {
     "ref": "bbc_football#24",
     "title": "Who are the Man City officials in 'sham' funding 'circle of trust'?",
     "published": "2026-12-07T13:57:30+00:00",
     "summary": "BBC Sport looks at the nine Manchester City officials who the independent commission found played a central role in the club's financial breaches."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi confirms he will play for Inter Miami in 2027 - Field Level Media",
     "published": "2026-12-08T03:25:50+00:00",
     "summary": "Lionel Messi confirms he will play for Inter Miami in 2027 Field Level Media"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi commits to Inter Miami’s MLS Sprint Season amid possible move reports - ESPN La Crosse 105.5",
     "published": "2026-12-08T03:06:55+00:00",
     "summary": "Messi commits to Inter Miami’s MLS Sprint Season amid possible move reports ESPN La Crosse 105.5"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Messi speaks out about his new contract with Inter Miami, revealing the difficult times. - Vietnam.vn",
     "published": "2026-12-08T02:37:45+00:00",
     "summary": "Messi speaks out about his new contract with Inter Miami, revealing the difficult times. Vietnam.vn"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lionel Messi says he must take future ‘year by year’ as he seeks to rediscover joy - The Straits Times",
     "published": "2026-12-08T02:05:00+00:00",
     "summary": "Lionel Messi says he must take future ‘year by year’ as he seeks to rediscover joy The Straits Times"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Messi Says Contract Is Year-to-Year - Wisevoter",
     "published": "2026-12-08T02:04:00+00:00",
     "summary": "Messi Says Contract Is Year-to-Year Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi Addresses Possible Inter Miami Contract Extension in New Video After MLS Playoff Loss - Bleacher Report",
     "published": "2026-12-08T01:55:15+00:00",
     "summary": "Lionel Messi Addresses Possible Inter Miami Contract Extension in New Video After MLS Playoff Loss Bleacher Report"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "💔 Messi: I could never focus 100% on playing football - OneFootball",
     "published": "2026-12-08T01:54:48+00:00",
     "summary": "💔 Messi: I could never focus 100% on playing football OneFootball"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "💔 Messi: I could never focus 100% on playing football - Yahoo Sports",
     "published": "2026-12-08T01:51:00+00:00",
     "summary": "💔 Messi: I could never focus 100% on playing football Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Messi excited about 2027 MLS Sprint Season amid possible move reports - ESPN",
     "published": "2026-12-08T01:20:00+00:00",
     "summary": "Messi excited about 2027 MLS Sprint Season amid possible move reports ESPN"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi ready to go for MLS Sprint Season - ESPN",
     "published": "2026-12-08T01:09:04+00:00",
     "summary": "Lionel Messi ready to go for MLS Sprint Season ESPN"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Messi struggled to find ‘joy’ on pitch in difficult end to Miami season - ESPN La Crosse 105.5",
     "published": "2026-12-08T01:07:05+00:00",
     "summary": "Messi struggled to find ‘joy’ on pitch in difficult end to Miami season ESPN La Crosse 105.5"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi says father’s death affected his second-half form - Operativ Məlumat Mərkəzi",
     "published": "2026-12-08T01:01:29+00:00",
     "summary": "Messi says father’s death affected his second-half form Operativ Məlumat Mərkəzi"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Is Lionel Messi Retiring? Inter Miami Star Opens Up About His Future - Heavy.com",
     "published": "2026-12-08T00:41:00+00:00",
     "summary": "Is Lionel Messi Retiring? Inter Miami Star Opens Up About His Future Heavy.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi Gets Emotional About Personal Struggles After World Cup - Heavy.com",
     "published": "2026-12-08T00:35:00+00:00",
     "summary": "Lionel Messi Gets Emotional About Personal Struggles After World Cup Heavy.com"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi struggled to find 'joy' on pitch in difficult end to Miami season - ESPN",
     "published": "2026-12-08T00:32:00+00:00",
     "summary": "Messi struggled to find 'joy' on pitch in difficult end to Miami season ESPN"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (DECIMATOR) v LA Galaxy (ENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T00:10:58+00:00",
     "summary": "Inter Miami CF (DECIMATOR) v LA Galaxy (ENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (DECIMATOR) v New York City FC (HAYMAKER) Odds - FanDuel Sportsbook",
     "published": "2026-12-07T23:12:46+00:00",
     "summary": "Inter Miami CF (DECIMATOR) v New York City FC (HAYMAKER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Dixon Arroyo Reveals What It Was Like to Share an Inter Miami Locker Room With Lionel Messi: “I Felt Like G... - Pasión Fútbol",
     "published": "2026-12-07T20:05:26+00:00",
     "summary": "Dixon Arroyo Reveals What It Was Like to Share an Inter Miami Locker Room With Lionel Messi: “I Felt Like G... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Rui Vitoria Faces Al-Ittihad Hoodoo Again as Al-Wasl Seek AFC Champions League Win - SSBCrack",
     "published": "2026-12-07T17:13:12+00:00",
     "summary": "Rui Vitoria Faces Al-Ittihad Hoodoo Again as Al-Wasl Seek AFC Champions League Win SSBCrack"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "MIAvsNSH 09-12-2026 - Inter Miami CF",
     "published": "2026-12-07T16:48:44+00:00",
     "summary": "MIAvsNSH 09-12-2026 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "What’s Next for Inter Miami? - Yahoo Sports",
     "published": "2026-12-07T16:26:00+00:00",
     "summary": "What’s Next for Inter Miami? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi Gets MVP Update After Record-Breaking Inter Miami Campaign - Athlon Sports",
     "published": "2026-12-07T14:39:00+00:00",
     "summary": "Lionel Messi Gets MVP Update After Record-Breaking Inter Miami Campaign Athlon Sports"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-07T06:28:18+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances - VAVEL.com",
     "published": "2026-12-07T04:45:34+00:00",
     "summary": "Carlos Henrique Casemiro stats 2026: assists, goals and appearances VAVEL.com"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi tops MLS salary list at €25.5m as Griezmann, Son and Embolo follow - 懂球帝",
     "published": "2026-12-07T04:03:00+00:00",
     "summary": "Messi tops MLS salary list at €25.5m as Griezmann, Son and Embolo follow 懂球帝"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' - HoopsHype",
     "published": "2026-12-08T00:43:00+00:00",
     "summary": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ - OregonLive.com",
     "published": "2026-12-07T23:59:00+00:00",
     "summary": "Trail Blazers say Deni Avdija-Damian Lillard bench argument is healthy and common: ‘We’re family here’ OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard - Heavy.com",
     "published": "2026-12-07T23:02:45+00:00",
     "summary": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-07T21:43:55+00:00",
     "summary": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Israel’s First NBA All-Star: Can Avdija Repeat? - The Times of Israel",
     "published": "2026-12-07T16:40:00+00:00",
     "summary": "Israel’s First NBA All-Star: Can Avdija Repeat? The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T01:55:04+00:00",
     "summary": "Should I Trade Asa Newell for Ben Saraf? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis - 懂球帝",
     "published": "2026-12-06T18:02:00+00:00",
     "summary": "Deni Avdija scores 23 in Trail Blazers' 102-88 loss to Memphis 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Blazers Report Card: Staff Grades After 23 Games - Sports Illustrated",
     "published": "2026-12-06T17:00:01+00:00",
     "summary": "Blazers Report Card: Staff Grades After 23 Games Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench - ClutchPoints",
     "published": "2026-12-06T16:12:18+00:00",
     "summary": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss - CBS Sports",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija News: Drops 23 in Saturday's loss - RotoWire",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Deni Avdija News: Drops 23 in Saturday's loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense - The Jerusalem Post",
     "published": "2026-12-06T14:42:30+00:00",
     "summary": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - NewsBreak: Local News & Alerts",
     "published": "2026-12-06T13:41:45+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - FantasyPros",
     "published": "2026-12-06T13:29:55+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange - AOL.com",
     "published": "2026-12-06T13:07:50+00:00",
     "summary": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Avdija, Lillard Argue as Portland Exits NBA Cup - JFeed",
     "published": "2026-12-06T11:44:06+00:00",
     "summary": "Avdija, Lillard Argue as Portland Exits NBA Cup JFeed"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "The Jerusalem Post - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "The Jerusalem Post The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies - 懂球帝",
     "published": "2026-12-06T10:19:00+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ - Ynetnews",
     "published": "2026-12-06T08:58:46+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss - NDTV Sports",
     "published": "2026-12-06T08:55:16+00:00",
     "summary": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija gets the and-1 to fall - ESPN",
     "published": "2026-12-06T08:31:54+00:00",
     "summary": "Deni Avdija gets the and-1 to fall ESPN"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies - Rip City Project",
     "published": "2026-12-06T07:12:17+00:00",
     "summary": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies Rip City Project"
    }
   ]
  }
 ]
}
</input>