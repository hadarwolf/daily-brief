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
  "away": "Minnesota Timberwolves",
  "kickoff_utc": "2026-12-02T04:00:00.000Z"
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
     "kickoff_utc": "2026-11-30T17:30:00Z",
     "home": "Lecce",
     "away": "Atalanta",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-11-30T19:45:00Z",
     "home": "Cagliari",
     "away": "Milan",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-11-30T20:00:00Z",
     "home": "Espanyol",
     "away": "Getafe",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-30T20:15:00Z",
     "home": "Casa Pia",
     "away": "Braga",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-30T20:15:00Z",
     "home": "SL Benfica",
     "away": "Famalicão",
     "status": "FINISHED",
     "score": "4-0"
    }
   ],
   "today": [
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-01T20:00:00Z",
     "home": "Coventry City",
     "away": "Ipswich Town",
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
    "home": "Charlotte Hornets",
    "away": "Washington Wizards",
    "score": "115-103",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Denver Nuggets",
    "score": "112-99",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Oklahoma City Thunder",
    "score": "101-109",
    "status": "Final"
   },
   {
    "home": "Houston Rockets",
    "away": "Los Angeles Lakers",
    "score": "110-105",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Boston Celtics",
    "score": "101-125",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "San Antonio Spurs",
    "score": "132-125",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "New Orleans Pelicans",
    "score": "22-33",
    "status": "2nd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Cleveland Cavaliers",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-02T00:00:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-02T00:00:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-12-02T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-02T01:00:00Z"
   },
   {
    "home": "Houston Rockets",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-02T01:30:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-02T02:00:00Z"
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
    "score": null,
    "status": "2026-12-02T03:00:00Z"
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
     "title": "Palace & Sunderland eye Richarlison - Tuesday's gossip",
     "published": "2026-11-30T22:31:20+00:00",
     "summary": "Tottenham forward Richarlison is the subject of more interest from Premier League clubs, Brighton eye two rising stars from Barcelona, Brentford are keen on Polish striker Wiktor Nowak, plus more."
    },
    {
     "ref": "bbc_football#1",
     "title": "Football Daily",
     "published": "2026-11-30T21:23:00+00:00",
     "summary": "Mark Chapman is joined by Chris Sutton, Andros Townsend and Rory Smith."
    },
    {
     "ref": "bbc_football#2",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    },
    {
     "ref": "bbc_football#3",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    },
    {
     "ref": "bbc_football#4",
     "title": "BBC Women's Football Weekly",
     "published": "2026-11-30T19:14:00+00:00",
     "summary": "Ben Haines, Fran Kirby, Lisa Evans & Nia Jones preview a big week of World Cup play-offs!"
    },
    {
     "ref": "bbc_football#5",
     "title": "BBC Women's Football Weekly",
     "published": "2026-11-30T19:14:00+00:00",
     "summary": "Ben Haines, Fran Kirby, Lisa Evans & Nia Jones preview a big week of World Cup play-offs!"
    },
    {
     "ref": "bbc_football#6",
     "title": "Millwall release Baker-Boaitey after social media posts",
     "published": "2026-11-30T19:00:59+00:00",
     "summary": "Millwall terminate the contract of forward Benicio Baker-Boaitey after social media posts critical of senior figures at the club."
    },
    {
     "ref": "bbc_football#7",
     "title": "VAR-style manager challenges set for EFL Trophy trial",
     "published": "2026-11-30T18:59:27+00:00",
     "summary": "A variation of VAR which allows managers to challenge referees' decisions will be piloted in this season's Jersey Mike's Trophy."
    },
    {
     "ref": "bbc_football#8",
     "title": "Tactics, January spending and financial fears as Man Utd face relegation fight",
     "published": "2026-11-30T18:28:53+00:00",
     "summary": "Manchester United are second bottom of the Premier League and haven't won since August - it is time to start thinking about what would happen if they went down?"
    },
    {
     "ref": "bbc_football#9",
     "title": "Man City contact Pro Ref over five incidents in Arsenal draw",
     "published": "2026-11-30T18:08:40+00:00",
     "summary": "Manchester City ask for an explanation over five incidents during Sunday's draw with Arsenal in a letter to the Premier League referees' body."
    },
    {
     "ref": "bbc_football#10",
     "title": "How to follow Women's World Cup play-off qualifiers on BBC",
     "published": "2026-11-30T17:54:33+00:00",
     "summary": "Our Ask Me Anything team tell you how to follow the Women's World Cup play-off qualifiers on the BBC."
    },
    {
     "ref": "bbc_football#11",
     "title": "How to follow Women's World Cup play-off qualifiers on BBC",
     "published": "2026-11-30T17:54:33+00:00",
     "summary": "Our Ask Me Anything team tell you how to follow the Women's World Cup play-off qualifiers on the BBC."
    },
    {
     "ref": "bbc_football#12",
     "title": "New football project set up in honour of Diogo Jota",
     "published": "2026-11-30T16:42:30+00:00",
     "summary": "The project has been funded by the money raised by football fans after Jota's death."
    },
    {
     "ref": "bbc_football#13",
     "title": "Returning Grainger aims to prolong Wales' World Cup wait",
     "published": "2026-11-30T16:42:14+00:00",
     "summary": "Gemma Grainger came agonisingly close to taking Wales to their first Women's World Cup but now wants to end their hopes as Norway boss."
    },
    {
     "ref": "bbc_football#14",
     "title": "Returning Grainger aims to prolong Wales' World Cup wait",
     "published": "2026-11-30T16:42:14+00:00",
     "summary": "Gemma Grainger came agonisingly close to taking Wales to their first Women's World Cup but now wants to end their hopes as Norway boss."
    },
    {
     "ref": "bbc_football#15",
     "title": "Why Chelsea are backing Alonso despite another difficult run",
     "published": "2026-11-30T16:33:34+00:00",
     "summary": "Xabi Alonso's start at Chelsea has drawn comparisons to predecessor Liam Rosenior, but despite some concerns over performances and tactics, the club's hierarchy remain firmly behind their manager."
    },
    {
     "ref": "bbc_football#16",
     "title": "Attempted murder investigation into Marseille violence",
     "published": "2026-11-30T14:48:06+00:00",
     "summary": "Bulgarian prosecutors open an attempted murder investigation after violence at a Europa League match between Levski Sofia and Marseille in France."
    },
    {
     "ref": "bbc_football#17",
     "title": "Sutton's predictions v Radio 1 DJ Jack Saunders",
     "published": "2026-11-30T13:47:22+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on Radio 1 DJ Jack Saunders, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures."
    },
    {
     "ref": "bbc_football#18",
     "title": "West Ham's Bowen might face lengthy injury lay-off",
     "published": "2026-11-30T13:35:18+00:00",
     "summary": "West Ham captain Jarrod Bowen will have further scans on the injury sustained against Stoke, amid fears of an extended absence."
    },
    {
     "ref": "bbc_football#19",
     "title": "Morocco and Senegal face off again at African football awards",
     "published": "2026-11-30T12:40:53+00:00",
     "summary": "Morocco and Senegal dominate the men's categories at the 2026 Confederation of African Football awards, which will be held in Lagos on Wednesday."
    },
    {
     "ref": "bbc_football#20",
     "title": "Cuthbert seeks golf with Murray & relishing Scotland's underdog status",
     "published": "2026-11-30T11:30:21+00:00",
     "summary": "Erin Cuthbert has ambitions to reach the Women's World Cup with Scotland - and to play golf with Andy Murray."
    },
    {
     "ref": "bbc_football#21",
     "title": "Cuthbert seeks golf with Murray & relishing Scotland's underdog status",
     "published": "2026-11-30T11:30:21+00:00",
     "summary": "Erin Cuthbert has ambitions to reach the Women's World Cup with Scotland - and to play golf with Andy Murray."
    },
    {
     "ref": "bbc_football#22",
     "title": "Cuthbert seeks golf with Murray & relishing Scotland's underdog status",
     "published": "2026-11-30T11:30:21+00:00",
     "summary": "Erin Cuthbert has ambitions to reach the Women's World Cup with Scotland - and to play golf with Andy Murray."
    },
    {
     "ref": "bbc_football#23",
     "title": "Which Premier League players are close to yellow-card suspensions?",
     "published": "2026-11-30T10:18:41+00:00",
     "summary": "Seventeen players are on the brink of a one-match ban in the 2026-27 Premier League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Police charge Hearts fan over alleged hate crime at Celtic match",
     "published": "2026-11-30T09:57:40+00:00",
     "summary": "Police Scotland said a 36-year-old man has been arrested and charged with a hate crime."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Sources: Luka contacted Spurs fan, urged NBA not to ban him for shove",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "Luka Doncic urged the NBA league office not to discipline the Spurs fan who shoved him following a confrontation and personally contracted the fan Monday."
    },
    {
     "ref": "espn_nba#1",
     "title": "In hopes of limiting injuries, Silver 'open-minded' to shortening NBA games",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "NBA commissioner Adam Silver told ESPN on Monday that he's \"open-minded\" about shortening the length of games in hopes of reducing the amount of injuries to star players, but questions remain about how it would take place."
    },
    {
     "ref": "espn_nba#2",
     "title": "Defending champion Knicks won't visit White House, sources say",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "The NBA champion Knicks do not plan to visit the White House, sources told ESPN, confirming a report by The Athletic."
    },
    {
     "ref": "espn_nba#3",
     "title": "Sources: Wiz pres. called players soft, critiqued team week before Keefe fired",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "Wizards president Michael Winger called out coaches and players -- including Anthony Davis and Trae Young -- at shootaround one week before the team's decision to fire coach Brian Keefe."
    },
    {
     "ref": "espn_nba#4",
     "title": "Wolves rule PG Ball (ankle) out for third straight game",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "The Timberwolves ruled out LaMelo Ball for his third consecutive game due to a left ankle sprain ahead of Tuesday's matchup against the Trail Blazers."
    },
    {
     "ref": "espn_nba#5",
     "title": "Pacers' Haliburton (hamstring) set to return after 16-game absence",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "Pacers star Tyrese Haliburton, who has been sidelined since Oct. 26 with a left hamstring injury, will return on Tuesday against the Cavaliers."
    },
    {
     "ref": "espn_nba#6",
     "title": "🏀 Luka Doncic's 'The Simpsons' cameo includes jersey retirement",
     "published": "2026-12-01T02:35:51+00:00",
     "summary": "The Los Angeles Lakers star voiced himself and donned a purple Lakers jersey in Sunday's episode."
    },
    {
     "ref": "espn_nba#7",
     "title": "The seven biggest surprises from the NBA season so far: Grizzlies' surge, veteran woes",
     "published": "2026-11-30T14:24:50+00:00",
     "summary": "The Grizzlies' hot start, Thunder's injuries and prominent veteran players struggling are some of the early surprises this season."
    },
    {
     "ref": "espn_nba#8",
     "title": "NBA buzz: Latest news, updates and intel for the season",
     "published": "2026-11-30T12:56:49+00:00",
     "summary": "The NBA is back. The buzz never left. Bookmark this page for the latest news, rumblings and analysis from ESPN's insiders."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Arsenal-Man City was a tipping point: The Premier League's reputation is in shreds",
     "published": "2026-12-01T00:08:28+00:00",
     "summary": "The 2026-27 Premier League season is threatening to wreck the reputation of the biggest and most exciting league in the world because nobody can believe what they see anymore."
    },
    {
     "ref": "espn_soccer#1",
     "title": "How Man City (almost) beat Arsenal by embracing the modern Premier League style",
     "published": "2026-12-01T00:08:28+00:00",
     "summary": "Man City can take great encouragement from matching Arsenal's physicality, finally using Erling Haaland as a target man and pressing Arsenal at home."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Pochettino warns Man United cannot spend their way out of trouble",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "Mauricio Pochettino expects to be involved in Manchester United's January transfer activity but insists the club cannot simply recruit their way out of trouble."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Sources: Man City unhappy with lack of Pro Ref apology, outline grievances in Arsenal game",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "Manchester City are unhappy that Pro Ref have not issued a public statement following Sunday's 2-2 draw with Arsenal, sources have told ESPN."
    },
    {
     "ref": "espn_soccer#4",
     "title": "FIFA to begin first phase of Women's World Cup ticket sales Dec. 1",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "FIFA said its received over 1 million \"expressions of interest\" in purchasing tickets for the 2027 Women's World Cup, with sales set to begin on Dec. 1 for next year's tournament in Brazil."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Ronaldo trains alongside son Cristiano Jr. for first time at Al Nassr",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "Cristiano Ronaldo Júnior trained alongside his father, Cristiano Ronaldo, for the first time with Al Nassr's first team on Monday morning."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Amorós out as Gotham FC coach after four trophy-filled seasons",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_soccer#7",
     "title": "Bayern hope Olise, Díaz can ease injury crisis - Kompany",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "Vincent Kompany is hoping Michael Olise and Luis Díaz are both available for Tuesday night's round of 16 German Cup tie against Hertha Berlin at Allianz Arena."
    },
    {
     "ref": "espn_soccer#8",
     "title": "✨ Maddison joins U.S. stars Rapinoe, Pulisic in 'Olimpico' club",
     "published": "2026-11-30T22:16:15+00:00",
     "summary": "Tottenham's James Maddison joined an elite list by scoring a goal direct from a corner. Known in soccer as an Olimpico, here are some of the very best."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Pulisic kept in check over 90 minutes as GK gaffe gifts Milan win",
     "published": "2026-11-30T22:16:14+00:00",
     "summary": "AC Milan are back up to fourth in Serie A as a glaring mistake from Cagliari goalkeeper Elia Caprile allowed the Ruben Amorim's side to claim a 1-0 win at the Unipol Domus on Monday."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Sources: Chicago Stars hire Milan Ivanovic as new head coach",
     "published": "2026-11-30T22:16:14+00:00",
     "summary": "Chicago Stars has hired Milan Ivanovic as the team's head coach, reuniting him with new sporting director Vlatko Andonovski, sources told ESPN."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Transfer rumors, news: Is Spurs' Richarlison the answer to Man United woes?",
     "published": "2026-11-30T21:45:22+00:00",
     "summary": "Tottenham Hotspur striker Richarlison may be out of favor at his club, but Manchester United are considering a January swoop. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Progress for Man United despite another heavy loss? VAR lets Arsenal, Man City down",
     "published": "2026-11-30T15:48:36+00:00",
     "summary": "Yes, Man United lost 4-0 again this weekend, but there is faint progress under Mauricio Pochettino. Also: Arsenal's draw with Man City was let down by the officiating, and things are going from bad to worse for Bayern."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Draw at Everton was reality check for Liverpool title ambitions",
     "published": "2026-11-30T15:06:45+00:00",
     "summary": "Perhaps it was a bridge too far to expect that Liverpool would cap off a dream week with a Premier League win at Everton in the 249th Merseyside derby."
    }
   ]
  }
 ]
}
</input>