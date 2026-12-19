Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "Primera Division",
  "home": "Barça",
  "away": "Real Sociedad",
  "kickoff_utc": "2026-12-19T20:00:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Charlotte Hornets",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-19T23:00:00.000Z"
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
     "kickoff_utc": "2026-12-18T17:30:00Z",
     "home": "Frosinone",
     "away": "Lazio",
     "status": "FINISHED",
     "score": "2-6"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-18T19:00:00Z",
     "home": "Telstar",
     "away": "Willem II",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-18T19:30:00Z",
     "home": "Bayern",
     "away": "Bremen",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-18T19:45:00Z",
     "home": "Lecce",
     "away": "Inter",
     "status": "FINISHED",
     "score": "1-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-18T20:00:00Z",
     "home": "West Brom",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "2-0"
    }
   ],
   "today": [
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Watford",
     "away": "Bolton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Millwall",
     "away": "Charlton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Birmingham",
     "away": "West Ham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Bristol City",
     "away": "Cardiff",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Swansea",
     "away": "Preston NE",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T12:30:00Z",
     "home": "Brentford",
     "away": "Newcastle",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T13:00:00Z",
     "home": "Sevilla FC",
     "away": "Santander",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T14:00:00Z",
     "home": "Sassuolo",
     "away": "Parma",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Leverkusen",
     "away": "Frankfurt",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Mainz",
     "away": "1. FC Köln",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Augsburg",
     "away": "SC Paderborn",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T14:30:00Z",
     "home": "Elversberg",
     "away": "HSV",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Man City",
     "away": "Hull City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Southampton",
     "away": "Blackburn",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Leeds United",
     "away": "Fulham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Derby County",
     "away": "Lincoln City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Wrexham",
     "away": "QPR",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Norwich",
     "away": "Wolverhampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Bournemouth",
     "away": "Coventry City",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Burnley",
     "away": "Stoke",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-19T15:00:00Z",
     "home": "Middlesbrough",
     "away": "Portsmouth",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T15:15:00Z",
     "home": "Valencia",
     "away": "Espanyol",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T15:30:00Z",
     "home": "Excelsior",
     "away": "AZ",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T17:00:00Z",
     "home": "Milan",
     "away": "Como 1907",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "Osasuna",
     "away": "Villarreal",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "Liverpool",
     "away": "Tottenham",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-19T17:30:00Z",
     "home": "RB Leipzig",
     "away": "Dortmund",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T17:45:00Z",
     "home": "Sittard",
     "away": "Sparta",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-19T18:00:00Z",
     "home": "Alverca",
     "away": "Gil Vicente",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-19T19:45:00Z",
     "home": "Roma",
     "away": "Juventus",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-19T20:00:00Z",
     "home": "Utrecht",
     "away": "Heerenveen",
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
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-19T20:30:00Z",
     "home": "Arouca",
     "away": "Casa Pia",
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
     "played": 15,
     "pts": 34,
     "gd": 13
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 15,
     "pts": 28,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 15,
     "pts": 27,
     "gd": 17
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 15,
     "pts": 26,
     "gd": 6
    },
    {
     "pos": 5,
     "team": "Brentford",
     "played": 15,
     "pts": 25,
     "gd": 15
    },
    {
     "pos": 6,
     "team": "Hull City",
     "played": 15,
     "pts": 24,
     "gd": 7
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 17,
     "pts": 48,
     "gd": 50
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 17,
     "pts": 40,
     "gd": 30
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 17,
     "pts": 35,
     "gd": 15
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 16,
     "pts": 31,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 16,
     "pts": 26,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 17,
     "pts": 25,
     "gd": -6
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 13,
     "pts": 30,
     "gd": 12
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 14,
     "pts": 29,
     "gd": 21
    },
    {
     "pos": 3,
     "team": "Leverkusen",
     "played": 13,
     "pts": 28,
     "gd": 13
    },
    {
     "pos": 4,
     "team": "Freiburg",
     "played": 13,
     "pts": 27,
     "gd": 14
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 13,
     "pts": 22,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Frankfurt",
     "played": 13,
     "pts": 20,
     "gd": -3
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
     "played": 15,
     "pts": 34,
     "gd": 16
    },
    {
     "pos": 4,
     "team": "Roma",
     "played": 15,
     "pts": 33,
     "gd": 27
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 15,
     "pts": 32,
     "gd": 12
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 16,
     "pts": 27,
     "gd": 5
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
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "FINISHED",
      "score": "4-1"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-27T19:00:00Z",
      "home": "Crystal Palace",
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
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
      "status": "FINISHED",
      "score": "0-6"
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-19T20:00:00Z",
      "home": "Barça",
      "away": "Real Sociedad",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2027-01-02T20:00:00Z",
      "home": "Espanyol",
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
    "home": "Charlotte Hornets",
    "away": "Oklahoma City Thunder",
    "score": "121-109",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "LA Clippers",
    "score": "117-106",
    "status": "Final"
   },
   {
    "home": "Washington Wizards",
    "away": "New York Knicks",
    "score": "108-105",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Utah Jazz",
    "score": "144-129",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Orlando Magic",
    "score": "97-101",
    "status": "Final"
   },
   {
    "home": "Detroit Pistons",
    "away": "Cleveland Cavaliers",
    "score": "118-109",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "Golden State Warriors",
    "score": "115-112",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Houston Rockets",
    "score": "104-131",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Phoenix Suns",
    "score": "113-119",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Los Angeles Lakers",
    "score": "116-131",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Sacramento Kings",
    "score": "112-123",
    "status": "Final"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Chicago Bulls",
    "score": "107-111",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-19T23:00:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-20T00:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-20T01:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-20T02:00:00Z"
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
     "title": "Fernandez v Cherki - Man City's revolving door at number 10",
     "published": "2026-12-19T07:39:44+00:00",
     "summary": "BBC Sport analyses the evolution of Manchester City’s midfield, focusing on the differing profiles of Enzo Fernandez and Rayan Cherki."
    },
    {
     "ref": "bbc_football#1",
     "title": "Muller helps Vancouver Whitecaps win first MLS Cup",
     "published": "2026-12-19T07:34:41+00:00",
     "summary": "Former Germany forward Thomas Muller helps Vancouver Whitecaps claim their first MLS Cup with a 1-0 win against New England Revolution."
    },
    {
     "ref": "bbc_football#2",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-19T06:30:52+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#3",
     "title": "The people in football with a mission to save lives",
     "published": "2026-12-19T06:18:18+00:00",
     "summary": "This season all 20 teams are taking part in the Premier League's Together Against Suicide campaign."
    },
    {
     "ref": "bbc_football#4",
     "title": "Diaz and Upamecano earn Bayern win over Werder Bremen",
     "published": "2026-12-18T21:46:09+00:00",
     "summary": "Watch highlights as Bayern Munich end 2026 with a comfortable home win over Werder Bremen in the Bundesliga."
    },
    {
     "ref": "bbc_football#5",
     "title": "Plymouth boss Cleverley on brink of leaving for Rosenborg",
     "published": "2026-12-18T21:17:26+00:00",
     "summary": "Plymouth Argyle boss Tom Cleverley on brink of joining Norwegian club Rosenborg."
    },
    {
     "ref": "bbc_football#6",
     "title": "Chiesa seeking Liverpool exit - Saturday's gossip",
     "published": "2026-12-18T20:53:24+00:00",
     "summary": "Federico Chiesa wants Serie A return, Real Madrid hope to complete JJ Gabriel signing, and Bruno Fernandes is wanted by European trio."
    },
    {
     "ref": "bbc_football#7",
     "title": "The future is now? Breaking down Netflix's £3.1bn World Cup swoop",
     "published": "2026-12-18T20:14:31+00:00",
     "summary": "BBC Sport looks at Netflix's £3.1bn deal to show the 2030 and 2034 men's World Cups in the United States."
    },
    {
     "ref": "bbc_football#8",
     "title": "Montrose 'extremely disappointed' at 10-match Lyons ban",
     "published": "2026-12-18T17:40:10+00:00",
     "summary": "Montrose express \"extreme disappointment\" after Blair Lyons was banned for 10 matches for alleged use of offensive, abusive and insulting language."
    },
    {
     "ref": "bbc_football#9",
     "title": "Nyoni - the teenage midfielder who saved Liverpool a fortune",
     "published": "2026-12-18T17:19:03+00:00",
     "summary": "Liverpool's teenage midfielder Trey Nyoni discusses how he has exceeded his own expectations this season, scoring the \"perfect goal\" and working under Andoni Iraola."
    },
    {
     "ref": "bbc_football#10",
     "title": "Curtis' new Rangers deal 'means everything'",
     "published": "2026-12-18T17:13:49+00:00",
     "summary": "Findlay Curtis says his new contract at Rangers \"means everything\" after agreeing to stay until the summer of 2029."
    },
    {
     "ref": "bbc_football#11",
     "title": "Ipswich boss O'Neil feels supported despite uncertainty over future",
     "published": "2026-12-18T17:02:26+00:00",
     "summary": "Ipswich Town head coach Gary O'Neil says he feels \"supported\" despite growing speculation over his future at the club."
    },
    {
     "ref": "bbc_football#12",
     "title": "Why Arsenal spent £850k to make Cushing head coach",
     "published": "2026-12-18T17:00:07+00:00",
     "summary": "Arsenal Women appoint Nick Cushing as their new head coach after buying out his contract at Denver Summit for £850,000."
    },
    {
     "ref": "bbc_football#13",
     "title": "Why Arsenal spent £850k to make Cushing head coach",
     "published": "2026-12-18T17:00:07+00:00",
     "summary": "Arsenal Women appoint Nick Cushing as their new head coach after buying out his contract at Denver Summit for £850,000."
    },
    {
     "ref": "bbc_football#14",
     "title": "Football regulator opens investigation into Hull City",
     "published": "2026-12-18T16:40:25+00:00",
     "summary": "The independent football regulator begins an investigation into a potential breach of the Football Governance Act at Hull City."
    },
    {
     "ref": "bbc_football#15",
     "title": "'Irritated and angry' - Frank's notes reveal player welfare worries",
     "published": "2026-12-18T16:35:49+00:00",
     "summary": "Crystal Palace manager Thomas Frank says he got \"irritated and angry\" when seeing his side's fixture schedule after they reached the semi-finals of the EFL Cup, bringing notes to highlight the issue of player welfare."
    },
    {
     "ref": "bbc_football#16",
     "title": "Frank 'irritated and angry' as Palace face 14 matches in 45 days",
     "published": "2026-12-18T16:30:08+00:00",
     "summary": "Thomas Frank says he is \"irritated and angry\" about Crystal Palace's upcoming schedule as the manager arrives at Friday's news conference armed with sheets of A4 paper to highlight player welfare issues."
    },
    {
     "ref": "bbc_football#17",
     "title": "Eustace wants openness and honesty around Derby takeover",
     "published": "2026-12-18T15:53:47+00:00",
     "summary": "Derby County head coach John Eustace says he wants openness and honesty around the latest takeover attempt at the club."
    },
    {
     "ref": "bbc_football#18",
     "title": "NIFL 'concerned' by planned protest before Linfield v Cliftonville",
     "published": "2026-12-18T15:27:04+00:00",
     "summary": "The Northern Ireland Football League (NIFL) says it will do \"everything within in its power to protect public safety\" and ensure there is no disorder surrounding Saturday's Irish Premiership game between Linfield and Cliftonville."
    },
    {
     "ref": "bbc_football#19",
     "title": "Rays of hope in difficult times - what to look out for in the EFL",
     "published": "2026-12-18T14:51:08+00:00",
     "summary": "Here are five things to look out for across the EFL, including Norwich's show of support for Philippe Clement."
    },
    {
     "ref": "bbc_football#20",
     "title": "Arsenal to face PSG in Champions League play-off",
     "published": "2026-12-18T12:57:18+00:00",
     "summary": "Arsenal will face Paris St-Germain in the knockout stage play-offs of the Women's Champions League."
    },
    {
     "ref": "bbc_football#21",
     "title": "Arsenal to face PSG in Champions League play-off",
     "published": "2026-12-18T12:57:18+00:00",
     "summary": "Arsenal will face Paris St-Germain in the knockout stage play-offs of the Women's Champions League."
    },
    {
     "ref": "bbc_football#22",
     "title": "Players will be happy to join Man City - Maresca",
     "published": "2026-12-18T12:29:26+00:00",
     "summary": "Manchester City are not planning on making signings in January but players will be \"very happy\" to join despite potential sanctions hanging over the club for breaching the Premier League's financial rules, says manager Enzo Maresca."
    },
    {
     "ref": "bbc_football#23",
     "title": "Swindon leave 'mediocre' training ground",
     "published": "2026-12-18T12:21:48+00:00",
     "summary": "Swindon Town head coach Andy Woodman tells BBC Radio Wiltshire the Robins' training ground was not up to standard."
    },
    {
     "ref": "bbc_football#24",
     "title": "Man Utd boss Pochettino happy with Rashford talks",
     "published": "2026-12-18T11:52:33+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino says he has had a good conversation with striker Marcus Rashford."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Messi Eyes 1,000 Career Goals as Ronaldo Nears Historic Milestone - 조선일보",
     "published": "2026-12-19T07:19:27+00:00",
     "summary": "Messi Eyes 1,000 Career Goals as Ronaldo Nears Historic Milestone 조선일보"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi targets 1,000 career goals as Ronaldo nears milestone - Chosunbiz",
     "published": "2026-12-19T07:10:00+00:00",
     "summary": "Messi targets 1,000 career goals as Ronaldo nears milestone Chosunbiz"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "When does the 2027 MLS season start? Vancouver Whitecaps prepare for an unusual title defense - Diario AS",
     "published": "2026-12-19T06:45:57+00:00",
     "summary": "When does the 2027 MLS season start? Vancouver Whitecaps prepare for an unusual title defense Diario AS"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "LA Galaxy (AGENT) v Inter Miami CF (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T05:40:48+00:00",
     "summary": "LA Galaxy (AGENT) v Inter Miami CF (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (TEMPEST) v LA Galaxy (AGENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T03:51:08+00:00",
     "summary": "Inter Miami CF (TEMPEST) v LA Galaxy (AGENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "New York City FC (INFERNO) v Inter Miami CF (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T03:43:08+00:00",
     "summary": "New York City FC (INFERNO) v Inter Miami CF (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "New York City FC (GRIMACE) v Inter Miami CF (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T02:53:00+00:00",
     "summary": "New York City FC (GRIMACE) v Inter Miami CF (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LA Galaxy (DIRECTOR) v Inter Miami CF (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T01:54:52+00:00",
     "summary": "LA Galaxy (DIRECTOR) v Inter Miami CF (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (UNLEASHED) v Whitecaps FC (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T01:24:17+00:00",
     "summary": "Inter Miami CF (UNLEASHED) v Whitecaps FC (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (UNLEASHED) v New York City FC (GRIMACE) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T01:02:11+00:00",
     "summary": "Inter Miami CF (UNLEASHED) v New York City FC (GRIMACE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (UNLEASHED) v LA Galaxy (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-19T00:48:08+00:00",
     "summary": "Inter Miami CF (UNLEASHED) v LA Galaxy (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Messi becomes first player to win three straight Most Valuable Player awards in MLS - Flashscore.com",
     "published": "2026-12-19T00:31:45+00:00",
     "summary": "Messi becomes first player to win three straight Most Valuable Player awards in MLS Flashscore.com"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (DANTE) v New York City FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T23:57:53+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T23:57:51+00:00",
     "summary": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF vs. FC Cincinnati - Live Score - February 19, 2027 - FOX Sports",
     "published": "2026-12-18T23:56:37+00:00",
     "summary": "Inter Miami CF vs. FC Cincinnati - Live Score - February 19, 2027 FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Rodrigo De Paul beats Lionel Messi as best trash talker in MLS player survey - USA Today",
     "published": "2026-12-18T23:09:00+00:00",
     "summary": "Rodrigo De Paul beats Lionel Messi as best trash talker in MLS player survey USA Today"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "LA Galaxy (CROWN) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T22:51:42+00:00",
     "summary": "LA Galaxy (CROWN) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "New York City FC (RIVAL) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T22:51:41+00:00",
     "summary": "New York City FC (RIVAL) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami’s Postseason Exit Sharpens Focus on Messi’s 2027 Reset - Yahoo Sports",
     "published": "2026-12-18T22:30:00+00:00",
     "summary": "Inter Miami’s Postseason Exit Sharpens Focus on Messi’s 2027 Reset Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi’s Inter Miami reportedly lead race for Cristian Medina after Botafogo relegation - World Soccer Talk",
     "published": "2026-12-18T22:12:50+00:00",
     "summary": "Lionel Messi’s Inter Miami reportedly lead race for Cristian Medina after Botafogo relegation World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi also sets sights on historic 1,000-goal milestone - BeSoccer Livescore",
     "published": "2026-12-18T22:08:01+00:00",
     "summary": "Messi also sets sights on historic 1,000-goal milestone BeSoccer Livescore"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi’s Inter Miami learn potential dates for Concacaf Champions Cup debut ahead of the draw - World Soccer Talk",
     "published": "2026-12-18T21:37:18+00:00",
     "summary": "Lionel Messi’s Inter Miami learn potential dates for Concacaf Champions Cup debut ahead of the draw World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Whitecaps FC (PILLAR) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T20:54:48+00:00",
     "summary": "Whitecaps FC (PILLAR) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "New York City FC (DECIMATOR) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T20:54:48+00:00",
     "summary": "New York City FC (DECIMATOR) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami CF (ASSASSIN) v New York City FC (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T19:56:32+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v New York City FC (DECIMATOR) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "December 19, 2026: Charlotte vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-19T06:20:23+00:00",
     "summary": "December 19, 2026: Charlotte vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season - Haaretz",
     "published": "2026-12-19T02:57:00+00:00",
     "summary": "Deni Avdija Slips to 11th in NBA MVP Rankings Despite Stellar Season Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-18T23:03:25+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "5 Burning Questions as Blazers Visit Hornets - Sports Illustrated",
     "published": "2026-12-18T23:00:01+00:00",
     "summary": "5 Burning Questions as Blazers Visit Hornets Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings - Ynetnews",
     "published": "2026-12-18T20:14:30+00:00",
     "summary": "Deni Avdija’s MVP hopes: Israeli star drops three spots in NBA rankings Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Portland Trail Blazers 114-121 Atlanta Hawks: results and summary | NBA 2026/2027 - Diario AS",
     "published": "2026-12-18T18:15:50+00:00",
     "summary": "Portland Trail Blazers 114-121 Atlanta Hawks: results and summary | NBA 2026/2027 Diario AS"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "3 Winners, 1 Loser in Blazers Win Over Pacers - Yahoo",
     "published": "2026-12-18T17:00:03+00:00",
     "summary": "3 Winners, 1 Loser in Blazers Win Over Pacers Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-18T14:49:20+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Europeans in the NBA: Jokic’s 29-11-9 not enough as Hawks rally, Aldama sets season high - basketballsphere.com",
     "published": "2026-12-18T08:06:02+00:00",
     "summary": "Europeans in the NBA: Jokic’s 29-11-9 not enough as Hawks rally, Aldama sets season high basketballsphere.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-18T06:47:44+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples - NDTV Sports",
     "published": "2026-12-18T05:32:13+00:00",
     "summary": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T04:25:49+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Trail Blazers' Deni Avdija: Picks up another double-double - CBS Sports",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Trail Blazers' Deni Avdija: Picks up another double-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija News: Picks up another double-double - RotoWire",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Deni Avdija News: Picks up another double-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers open road trip with win in Indiana, 108-100 - KATU",
     "published": "2026-12-18T04:02:26+00:00",
     "summary": "Trail Blazers open road trip with win in Indiana, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija’s 22 Points Lead Portland Trail Blazers Past Indiana Pacers 108-100 - NewsBreak: Local News & Alerts",
     "published": "2026-12-18T04:00:17+00:00",
     "summary": "Deni Avdija’s 22 Points Lead Portland Trail Blazers Past Indiana Pacers 108-100 NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Trail Blazers 108–100 Pacers: Camara's sixth three halts Indiana's rally - www.razonysaber.com",
     "published": "2026-12-18T03:24:31+00:00",
     "summary": "Trail Blazers 108–100 Pacers: Camara's sixth three halts Indiana's rally www.razonysaber.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 - USA Today",
     "published": "2026-12-18T03:22:36+00:00",
     "summary": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T03:10:48+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "The Portland Trail Blazers held firm down the stretch against Indiana. - NBA.com",
     "published": "2026-12-18T03:06:16+00:00",
     "summary": "The Portland Trail Blazers held firm down the stretch against Indiana. NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers 108-100 Pacers (Dec 17, 2026) Game Recap - ESPN",
     "published": "2026-12-18T03:02:31+00:00",
     "summary": "Trail Blazers 108-100 Pacers (Dec 17, 2026) Game Recap ESPN"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 - KATU",
     "published": "2026-12-18T03:01:46+00:00",
     "summary": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "See photos of the Indiana Pacers game against the Portland Trail Blazers - IndyStar",
     "published": "2026-12-18T03:01:00+00:00",
     "summary": "See photos of the Indiana Pacers game against the Portland Trail Blazers IndyStar"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-18T02:55:18+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Trail Blazers beat the Pacers 108-100 to end a 4-game losing streak - Bozeman Daily Chronicle",
     "published": "2026-12-18T02:50:47+00:00",
     "summary": "Trail Blazers beat the Pacers 108-100 to end a 4-game losing streak Bozeman Daily Chronicle"
    }
   ]
  }
 ]
}
</input>