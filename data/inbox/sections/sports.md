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
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T12:30:00Z",
     "home": "Millwall",
     "away": "Wolverhampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Southampton",
     "away": "Cardiff",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Bristol City",
     "away": "West Ham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Norwich",
     "away": "Lincoln City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Wrexham",
     "away": "Bolton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Birmingham",
     "away": "Portsmouth",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "West Brom",
     "away": "Stoke",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Watford",
     "away": "QPR",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Swansea",
     "away": "Charlton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Derby County",
     "away": "Blackburn",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T15:00:00Z",
     "home": "Middlesbrough",
     "away": "Preston NE",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2027-01-01T17:30:00Z",
     "home": "Burnley",
     "away": "Sheffield Utd",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2027-01-01T20:00:00Z",
     "home": "Leeds United",
     "away": "Everton",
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
     "played": 18,
     "pts": 41,
     "gd": 15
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
     "team": "Liverpool",
     "played": 18,
     "pts": 33,
     "gd": 10
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 18,
     "pts": 30,
     "gd": 13
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 18,
     "pts": 29,
     "gd": 14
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
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-30T19:30:00Z",
      "home": "Fulham",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-2"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2027-01-02T15:00:00Z",
      "home": "Arsenal",
      "away": "Ipswich Town",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2027-01-05T19:30:00Z",
      "home": "Arsenal",
      "away": "Brentford",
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
    "home": "Charlotte Hornets",
    "away": "San Antonio Spurs",
    "score": "93-115",
    "status": "Final"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Milwaukee Bucks",
    "score": "128-111",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "LA Clippers",
    "score": "135-123",
    "status": "Final"
   },
   {
    "home": "Indiana Pacers",
    "away": "Orlando Magic",
    "score": "110-135",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Denver Nuggets",
    "score": "114-123",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "Brooklyn Nets",
    "score": "105-129",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Los Angeles Lakers",
    "score": "111-116",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Miami Heat",
    "score": "114-109",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "New York Knicks",
    "score": "121-102",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Washington Wizards",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2027-01-01T22:00:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Orlando Magic",
    "score": null,
    "status": "2027-01-02T00:30:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "LA Clippers",
    "score": null,
    "status": "2027-01-02T00:30:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2027-01-02T01:00:00Z"
   },
   {
    "home": "Houston Rockets",
    "away": "Dallas Mavericks",
    "score": null,
    "status": "2027-01-02T01:30:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Boston Celtics",
    "score": null,
    "status": "2027-01-02T02:30:00Z"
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
     "title": "All done deals from January 2027",
     "published": "2027-01-01T10:33:06+00:00",
     "summary": "Check out the significant signings and departures in the Premier League, Scottish Premiership, EFL and Women's Super League."
    },
    {
     "ref": "bbc_football#1",
     "title": "The surprise contenders in Europe's top leagues",
     "published": "2027-01-01T09:50:10+00:00",
     "summary": "Lazio, Paris FC, Bayer Leverkusen and Sevilla are hunting titles or Champions League places, but some would say they are overperformers. Will they keep it going into 2027?"
    },
    {
     "ref": "bbc_football#2",
     "title": "Which striker is top priority? FPL gameweek 19 dilemmas",
     "published": "2027-01-01T08:50:27+00:00",
     "summary": "BBC Sport FPL expert Holly Shand looks at some of the biggest dilemmas facing Fantasy Premier League managers heading into gameweek 19."
    },
    {
     "ref": "bbc_football#3",
     "title": "The key player who never gets Wrexham headlines",
     "published": "2027-01-01T08:25:39+00:00",
     "summary": "Ben Whiteman loving life as one of Wrexham's most-selected players this season."
    },
    {
     "ref": "bbc_football#4",
     "title": "Arsenal to rival Chelsea for Scott - Friday's gossip",
     "published": "2026-12-31T20:39:11+00:00",
     "summary": "Arsenal to rival Chelsea for Alex Scott, RB Leipzig up asking price for Antonio Nusa and Bayern Munich officially inform Liverpool of Rio Ngumoha interest, plus more."
    },
    {
     "ref": "bbc_football#5",
     "title": "Everton to open talks with Espanyol striker Fernandez",
     "published": "2026-12-31T20:03:49+00:00",
     "summary": "Espanyol have granted Everton permission to speak with striker Roberto Fernandez about a transfer in January."
    },
    {
     "ref": "bbc_football#6",
     "title": "Black football pioneer Stacey dies aged 82",
     "published": "2026-12-31T19:48:17+00:00",
     "summary": "Steve Stacey, became the first footballer of African-American heritage to play in the English football league, when he appeared for Wrexham in 1966."
    },
    {
     "ref": "bbc_football#7",
     "title": "The men's footballers who could be on the move in January",
     "published": "2026-12-31T19:07:30+00:00",
     "summary": "BBC Sport looks at some of the star men's footballers who could be on the move in the winter transfer window."
    },
    {
     "ref": "bbc_football#8",
     "title": "Football Daily",
     "published": "2026-12-31T17:26:00+00:00",
     "summary": "Rick & Lloyd ask an ex-player, a journalist, and a tactics analyst for their predictions."
    },
    {
     "ref": "bbc_football#9",
     "title": "Everton aiming to have new owners by summer 2027",
     "published": "2026-12-31T17:01:59+00:00",
     "summary": "Everton are optimistic they will have new owners by summer 2027 as talks over a sale progress."
    },
    {
     "ref": "bbc_football#10",
     "title": "Real Madrid agree to sign Gabriel, 16, on three-year deal",
     "published": "2026-12-31T16:28:02+00:00",
     "summary": "Real Madrid agree to sign Manchester United's highly rated forward JJ Gabriel on a three-year contract."
    },
    {
     "ref": "bbc_football#11",
     "title": "Jersey sign homegrown ex-Bournemouth striker Pitman",
     "published": "2026-12-31T16:07:04+00:00",
     "summary": "Jersey Bulls sign veteran striker Brett Pitman on a short-term basis."
    },
    {
     "ref": "bbc_football#12",
     "title": "New boss Ramsey excited by quality in Bristol City ranks",
     "published": "2026-12-31T15:53:48+00:00",
     "summary": "New Bristol City head coach Aaron Ramsey on City's quality, reconnecting with fans and getting stuck into his challenge."
    },
    {
     "ref": "bbc_football#13",
     "title": "Sutton's predictions v singer-songwriter & Spurs fan Nippa",
     "published": "2026-12-31T15:32:45+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on singer-songwriter and Spurs fan Nippa, plus the BBC readers and AI, with his predictions for the midweek Premier League fixtures."
    },
    {
     "ref": "bbc_football#14",
     "title": "EFL preview: New year, new beginnings?",
     "published": "2026-12-31T15:05:56+00:00",
     "summary": "BBC Sport highlights five things to look out for in the first round of EFL fixtures in 2027."
    },
    {
     "ref": "bbc_football#15",
     "title": "Farke signs new Leeds deal until 2029",
     "published": "2026-12-31T13:59:50+00:00",
     "summary": "Leeds United manager Daniel Farke signs a new deal with the club to extend his stay until 2029."
    },
    {
     "ref": "bbc_football#16",
     "title": "Mackay brought belief back to Blackburn",
     "published": "2026-12-31T13:25:23+00:00",
     "summary": "BBC Radio Lancashire's Andy Bayes reflects on the life of ex-Blackburn Rovers manager Don Mackay, who has died aged 86."
    },
    {
     "ref": "bbc_football#17",
     "title": "How late Scottish manager Mackay brought belief back to Blackburn",
     "published": "2026-12-31T13:25:23+00:00",
     "summary": "BBC Radio Lancashire's Andy Bayes reflects on the life of ex-Blackburn Rovers manager Don Mackay, who has died aged 86."
    },
    {
     "ref": "bbc_football#18",
     "title": "'Make or break' - Championship transfer window preview",
     "published": "2026-12-31T12:49:00+00:00",
     "summary": "BBC Sport correspondents covering all 24 clubs in the Championships discuss their hopes and fears leading into the January transfer window."
    },
    {
     "ref": "bbc_football#19",
     "title": "Parkinson set for LMA Hall of Fame 1,000 Club",
     "published": "2026-12-31T12:12:49+00:00",
     "summary": "Wrexham's Phil Parkinson is to be inducted into the League Managers Association Hall of Fame 1,000 Club after Friday's game against Bolton."
    },
    {
     "ref": "bbc_football#20",
     "title": "Arsenal's Dowman signs first professional contract",
     "published": "2026-12-31T12:01:21+00:00",
     "summary": "Max Dowman signs his first professional contract at Arsenal with the deal running until 2029."
    },
    {
     "ref": "bbc_football#21",
     "title": "Man Utd have clicked under Pochettino - Mainoo",
     "published": "2026-12-31T12:00:37+00:00",
     "summary": "It has taken 10 games, but Kobbie Mainoo feels head coach Mauricio Pochettino's methods have finally \"clicked\"."
    },
    {
     "ref": "bbc_football#22",
     "title": "What were the most-read Scottish sport stories of 2026?",
     "published": "2026-12-31T11:04:13+00:00",
     "summary": "With a packed year for Scottish sport coming to an end, BBC Scotland looks back at our most-read stories of 2026."
    },
    {
     "ref": "bbc_football#23",
     "title": "Maguire penalty award at Arsenal was incorrect - panel",
     "published": "2026-12-31T10:02:13+00:00",
     "summary": "Manchester United should not have been awarded a penalty in their 3-2 defeat at Arsenal on 2 December, the Premier League's Key Match Incidents Panel rules."
    },
    {
     "ref": "bbc_football#24",
     "title": "Oxford appoint Appleton as interim head coach",
     "published": "2026-12-31T09:37:39+00:00",
     "summary": "Oxford United appoint former boss Michael Appleton as their interim head coach."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Sources: Porzingis to forgo nearly $20M in buyout; Green in limbo with Wizards",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Kristaps Porzingis is expected to forgo nearly $20 million in a Wizards buyout, sources told ESPN, while several contenders are monitoring Draymond Green's availability."
    },
    {
     "ref": "espn_nba#1",
     "title": "'Forever grateful' Warriors plan to retire Green's No. 23",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "The Warriors will retire Draymond Green's No. 23 jersey, with majority owner Joe Lacob saying he's \"forever grateful for his contributions.\""
    },
    {
     "ref": "espn_nba#2",
     "title": "Sources: Kushner, Iger sign Lakers purchase agreement for full $12.5 billion",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Businessmen Josh Kushner and Bob Iger signed a definitive purchase agreement for the Lakers with outgoing owner Mark Walter, sources told ESPN."
    },
    {
     "ref": "espn_nba#3",
     "title": "Sixers' Maxey defends response to flagrant foul against teammate",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Sixers guard Tyrese Maxey took to social media to defend himself after receiving criticism for a lack of response to Devin Booker's flagrant foul on VJ Edgecombe."
    },
    {
     "ref": "espn_nba#4",
     "title": "'Disrespected': Knicks coach Brown restrained by team after ejection",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Knicks coach Mike Brown was ejected with 6:55 left in the third quarter of New York's 115-111 victory over the Jazz on Wednesday night after arguing a non-call."
    },
    {
     "ref": "espn_nba#5",
     "title": "Jaylen Brown rues Sixers' tame response to Booker's hard foul on Edgecombe",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Jaylen Brown took issue with Suns guard Devin Booker's hard foul on VJ Edgecombe, saying the Sixers failed to respond more forcefully."
    },
    {
     "ref": "espn_nba#6",
     "title": "AD takes over Green's locker; Warriors expect Saturday debut, sources say",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "The Warriors expect Anthony Davis to debut Saturday against the Nets, team sources told ESPN, and Stephen Curry could also return from a knee injury."
    },
    {
     "ref": "espn_nba#7",
     "title": "Beasley, awaiting sentencing in sports betting case, sued over unpaid debt",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "Former NBA player Malik Beasley, who is awaiting sentencing next year after pleading guilty to wire fraud conspiracy, has been sued by a sports finance company over an unpaid debt."
    },
    {
     "ref": "espn_nba#8",
     "title": "👀 AD-Draymond blockbuster trade sends sports world into frenzy",
     "published": "2026-12-31T23:41:33+00:00",
     "summary": "The NBA wasn't done delivering surprises in 2026, and its latest blockbuster trade had athletes buzzing."
    },
    {
     "ref": "espn_nba#9",
     "title": "Kram: 7 intriguing storylines I'm monitoring, including Kevin Durant's usage",
     "published": "2026-12-31T20:38:50+00:00",
     "summary": "As the calendar turns to 2027, let's examine seven trends that could impact the trade deadline and NBA title race."
    },
    {
     "ref": "espn_nba#10",
     "title": "Power Rankings: Where all 30 teams stand entering 2027",
     "published": "2026-12-31T20:38:50+00:00",
     "summary": "As the dust settles on the AD-Draymond Green blockbuster trade, here's where all 30 teams stack up."
    },
    {
     "ref": "espn_nba#11",
     "title": "NBA season reset: Everything you've missed, plus awards, lottery and standings",
     "published": "2026-12-31T16:11:21+00:00",
     "summary": "Our experts catch you up on everything you missed in the first two months of the season, as well as All-Star projections, award races and the final projected standings."
    },
    {
     "ref": "espn_nba#12",
     "title": "Points rankings: Where Anthony Davis lands after the trade",
     "published": "2026-12-30T23:34:50+00:00",
     "summary": "Updated fantasy basketball rankings for points leagues following Tuesday's Anthony Davis trade to Golden State."
    },
    {
     "ref": "espn_nba#13",
     "title": "Fantasy basketball Category and Roto rankings: Where Davis, Sarr, Dybantsa land",
     "published": "2026-12-30T23:34:50+00:00",
     "summary": "Updated fantasy basketball rankings for H2H category and roto leagues following the latest NBA moves."
    },
    {
     "ref": "espn_nba#14",
     "title": "'SpongeBo?': Kings mistakenly give away misspelled merch to fans, issues apology",
     "published": "2026-12-30T18:16:25+00:00",
     "summary": "The Kings will issue correctly spelled merch of the giveaway to fans."
    },
    {
     "ref": "espn_nba#15",
     "title": "Warriors-Wizards trade grades: Why one team gets the edge ... barely",
     "published": "2026-12-30T15:54:08+00:00",
     "summary": "Breaking down the stunning blockbuster that sent Davis to the Warriors for Green, Kristaps Porzingis, Moses Moody and a 2032 first rounder."
    },
    {
     "ref": "espn_nba#16",
     "title": "The Warriors just went all-in for another title: Why they traded for AD",
     "published": "2026-12-30T15:54:08+00:00",
     "summary": "Davis is headed to Golden State and Green is going to Washington. Are the Warriors much improved?"
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "USMNT's 2026 in review: A World Cup at home, Pochettino departs, new wave arrives",
     "published": "2027-01-01T10:33:03+00:00",
     "summary": "A World Cup on home soil, a coaching change, and the arrival of a new generational talent: The USMNT had a lot to look back on in 2026."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Was this 2026's biggest GK howler or worst ref mistake?",
     "published": "2027-01-01T10:32:33+00:00",
     "summary": "One of the year's most bizarre incidents in the soccer world happened right at the end of December. But was the goalkeeper or the referee to blame?"
    },
    {
     "ref": "espn_soccer#2",
     "title": "Transfer rumors, news: Barcelona, Man United eye Benfica's Vangelis Pavlidis",
     "published": "2027-01-01T10:19:32+00:00",
     "summary": "Benfica striker Vangelis Pavlidis is being monitored by Barcelona, Manchester United and Tottenham Hotspur. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#3",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2027-01-01T10:19:32+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#4",
     "title": "Real Madrid and Man United agree deal for JJ Gabriel",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Real Madrid and Manchester United have agreed a deal for JJ Gabriel, both clubs have confirmed."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Haaland: I gave Beckham a Man City shirt, 'he wasn't too happy'",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Erling Haaland has revealed that he met David Beckham and presented him with a Manchester City shirt -- but that it wasn't welcomed by the Manchester United legend."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Madrid say Endrick set for surgery after breaking foot in training",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Real Madrid's Brazilian forward Endrick has sustained a fracture in his left foot -- an injury suffered during Wednesday's training session -- which will require surgery."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Pochettino: Man United still need signings despite easing relegation fears",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Mauricio Pochettino said Manchester United still need signings in the January transfer window despite ending the year with back-to-back wins."
    },
    {
     "ref": "espn_soccer#8",
     "title": "United wrongly given penalty at Arsenal after 'exaggerated fall,' panel rules",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Manchester United should not have been awarded a penalty in their defeat at Arsenal, the Premier League Key Match Incidents (KMI) Panel has unanimously ruled."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Arsenal wonderkid Dowman celebrates 17th birthday with first pro deal",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Max Dowman celebrated his 17th birthday on Thursday by signing his first professional contract with Arsenal, the club have confirmed."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Wrexham's Parkinson to join Fergie, Guardiola, Mourinho, Klopp in LMA 1,000 Club",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Wrexham manager Phil Parkinson will join Sir Alex Ferguson, Pep Guardiola and Carlo Ancelotti in the League Managers' Association (LMA) Hall of Fame 1,000 Club."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Sources: Real Madrid's Courtois out 3 weeks with ankle injury",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "Real Madrid's Thibaut Courtois sprained his ankle in training on Thursday and sources said he will miss at least three weeks."
    },
    {
     "ref": "espn_soccer#12",
     "title": "⚽ Are these the season's best goals so far? Early Puskás, Marta award contenders",
     "published": "2027-01-01T10:12:26+00:00",
     "summary": "We're still waiting for last season's FIFA goal of the year nominees. So instead, here are some amazing goals that could be up for the 2027 awards."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Why Real Madrid wanted Man United's 16-year-old wonderkid JJ Gabriel",
     "published": "2027-01-01T10:09:06+00:00",
     "summary": "JJ Gabriel's push to leave Man United earned him a move to Real Madrid. What makes him so highly rated?"
    },
    {
     "ref": "espn_soccer#14",
     "title": "Transfer needs for the Premier League's Big Six, ranked by urgency",
     "published": "2027-01-01T09:22:37+00:00",
     "summary": "Some of the Big Six richest Premier League clubs need to make a January transfer more than the others. We rank who needs a move the most."
    },
    {
     "ref": "espn_soccer#15",
     "title": "What Lewis-Skelly's case says about Arteta's trust in Arsenal's young players",
     "published": "2027-01-01T09:22:37+00:00",
     "summary": "In seven years as Arsenal manager, Mikel Arteta has handed Premier League debuts to just five players aged 21 or under. Should he have more faith in youth?"
    },
    {
     "ref": "espn_soccer#16",
     "title": "As JJ Gabriel joins Real Madrid, how have other rising teen stars fared at Bernabéu?",
     "published": "2027-01-01T09:13:31+00:00",
     "summary": "Real Madrid's high-profile teen signings have produced stars, flops and everything in between. How will JJ Gabriel cope on his arrival from Man United?"
    },
    {
     "ref": "espn_soccer#17",
     "title": "ESPN's Premier League midseason awards: Best players, worst signings, more",
     "published": "2026-12-31T23:00:50+00:00",
     "summary": "With Man United in a relegation scrap, it really has been a Premier League season like no other. So who's thriving, who's flopping and who's rewriting expectations? Bill Connelly hands out ESPN's midseason awards."
    },
    {
     "ref": "espn_soccer#18",
     "title": "VAR review: Why was Newcastle's Burn sent off with two balls on the pitch?",
     "published": "2026-12-31T23:00:50+00:00",
     "summary": "Newcastle's Dan Burn was sent off for a serious foul play challenge on Nottingham Forest's Ryan Yates, but was the ball out of play?"
    },
    {
     "ref": "espn_soccer#19",
     "title": "Key transfer questions Man United must answer this January",
     "published": "2026-12-31T15:25:14+00:00",
     "summary": "Kobbie Mainoo to go? Sign Robert Lewandowski? With relegation still a risk, what do Man United need?"
    },
    {
     "ref": "espn_soccer#20",
     "title": "After a frustrating year, Man United finally have reason for hope in 2027",
     "published": "2026-12-31T15:25:14+00:00",
     "summary": "Manchester United's second straight Premier League win suggests the bumps in the road might be flattening out."
    },
    {
     "ref": "espn_soccer#21",
     "title": "4 innovations to alter soccer's future: Set piece focus, a movement equation, turning stats",
     "published": "2026-12-31T12:50:49+00:00",
     "summary": "More set piece goal research? An equation to measure movement? The end of physical data? Here's what the future could hold, according to the latest Hudl conference."
    },
    {
     "ref": "espn_soccer#22",
     "title": "Five South American U21 stars who could transfer in January",
     "published": "2026-12-31T09:13:07+00:00",
     "summary": "South America continues to be a destination to find some of the world's best young talent and here are five U21 players who could be leaving the continent soon."
    },
    {
     "ref": "espn_soccer#23",
     "title": "ESPN ScoutCenter: Which midfielder should Chelsea sign to replace Fernández?",
     "published": "2026-12-31T09:13:07+00:00",
     "summary": "After Fernández's summer departure, Chelsea are looking for a new midfielder in January. What options are available, and who should the club target?"
    },
    {
     "ref": "espn_soccer#24",
     "title": "Liverpool's forgotten man Chiesa shows what they've been missing",
     "published": "2026-12-31T00:36:31+00:00",
     "summary": "Federico Chiesa has had precious few opportunities to shine at Liverpool, but he made the most of his chance in a stunning comeback win at Aston Villa."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Atlanta United Trade for Yannick Bright From Inter Miami - TechnoSports Media Group",
     "published": "2027-01-01T09:46:31+00:00",
     "summary": "Atlanta United Trade for Yannick Bright From Inter Miami TechnoSports Media Group"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "‘He wasn't too happy!’ - Erling Haaland reveals David Beckham’s HILARIOUS reaction to receiving a Manchester City shirt as a gift - Goal.com",
     "published": "2027-01-01T09:19:37+00:00",
     "summary": "‘He wasn't too happy!’ - Erling Haaland reveals David Beckham’s HILARIOUS reaction to receiving a Manchester City shirt as a gift Goal.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami sign Argentine footballer Elias Báez - TodayPress.tv",
     "published": "2027-01-01T07:43:00+00:00",
     "summary": "Inter Miami sign Argentine footballer Elias Báez TodayPress.tv"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award - LiveScore",
     "published": "2027-01-01T06:40:02+00:00",
     "summary": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award LiveScore"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (ORACLE) v LA Galaxy (DOMINATOR) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T04:39:51+00:00",
     "summary": "Inter Miami CF (ORACLE) v LA Galaxy (DOMINATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Whitecaps FC (TEMPEST) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T04:39:47+00:00",
     "summary": "Whitecaps FC (TEMPEST) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (ORACLE) v Atlanta United (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T04:39:46+00:00",
     "summary": "Inter Miami CF (ORACLE) v Atlanta United (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (ORACLE) v Whitecaps FC (TEMPEST) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T03:05:31+00:00",
     "summary": "Inter Miami CF (ORACLE) v Whitecaps FC (TEMPEST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "LA Galaxy (DOMINATOR) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2027-01-01T03:05:30+00:00",
     "summary": "LA Galaxy (DOMINATOR) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (ramzes) vs Atlanta United (crinner) on 01 Jan, 05:50 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2027-01-01T01:38:45+00:00",
     "summary": "Inter Miami CF (ramzes) vs Atlanta United (crinner) on 01 Jan, 05:50 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "When you have a dream, nothing can stop you - the greatest video about Lionel Messi ever! - AllFootball",
     "published": "2027-01-01T00:28:02+00:00",
     "summary": "When you have a dream, nothing can stop you - the greatest video about Lionel Messi ever! AllFootball"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups - Sofascore",
     "published": "2027-01-01T00:14:04+00:00",
     "summary": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Whitecaps FC (THREAT) v Inter Miami CF (GREED) Odds - FanDuel Sportsbook",
     "published": "2026-12-31T23:12:41+00:00",
     "summary": "Whitecaps FC (THREAT) v Inter Miami CF (GREED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Lionel Messi trains at family-founded Leones de Rosario during break from Inter Miami - AfricaSoccer.com",
     "published": "2026-12-31T22:14:21+00:00",
     "summary": "Lionel Messi trains at family-founded Leones de Rosario during break from Inter Miami AfricaSoccer.com"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Robert Taylor recalls his unforgettable spell at Inter Miami: Playing with Lionel Messi was a dream come tr... - Pasión Fútbol",
     "published": "2026-12-31T21:17:00+00:00",
     "summary": "Robert Taylor recalls his unforgettable spell at Inter Miami: Playing with Lionel Messi was a dream come tr... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Historic records broken by Cristiano Ronaldo and Lionel Messi in 2026 - Bolavip US",
     "published": "2026-12-31T21:04:51+00:00",
     "summary": "Historic records broken by Cristiano Ronaldo and Lionel Messi in 2026 Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami pays $1.5 million for Báez - Full Access Magazine",
     "published": "2026-12-31T17:17:17+00:00",
     "summary": "Inter Miami pays $1.5 million for Báez Full Access Magazine"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Atlas Set to Snag Matías Pellegrini for Free—Inter Miami Once Paid $12 Million! Is Crespo Bringing Him Along? - Soy Futbol",
     "published": "2026-12-31T16:25:45+00:00",
     "summary": "Atlas Set to Snag Matías Pellegrini for Free—Inter Miami Once Paid $12 Million! Is Crespo Bringing Him Along? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "River Plate host Messi's Inter Miami in busy January schedule - jadwallive.com",
     "published": "2026-12-31T16:22:40+00:00",
     "summary": "River Plate host Messi's Inter Miami in busy January schedule jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami Report: Luis Suárez agrees to stay as the club reshapes its squad for 2027 - Hooligan Soccer",
     "published": "2026-12-31T15:00:00+00:00",
     "summary": "Inter Miami Report: Luis Suárez agrees to stay as the club reshapes its squad for 2027 Hooligan Soccer"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Lionel Messi Net Worth 2026: Inter Miami Salary, Contract and MVP Record - BBN Times",
     "published": "2026-12-31T14:30:54+00:00",
     "summary": "Lionel Messi Net Worth 2026: Inter Miami Salary, Contract and MVP Record BBN Times"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Atlanta United Sign Inter Miami Midfielder Yannick Bright in $3m Deal - Soy Futbol",
     "published": "2026-12-31T14:30:22+00:00",
     "summary": "Atlanta United Sign Inter Miami Midfielder Yannick Bright in $3m Deal Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Lionel Messi enjoys his vacation in Rosario: Family time, padel and training before returning to Inter Miam... - Pasión Fútbol",
     "published": "2026-12-31T14:28:00+00:00",
     "summary": "Lionel Messi enjoys his vacation in Rosario: Family time, padel and training before returning to Inter Miam... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "River Plate vs Inter Miami LIVE | Minute by minute - riverplate.com",
     "published": "2026-12-31T14:25:31+00:00",
     "summary": "River Plate vs Inter Miami LIVE | Minute by minute riverplate.com"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Club América backs away from Germán Berterame signing as Inter Miami demands a massive transfer fee - Pasión Fútbol",
     "published": "2026-12-31T14:15:00+00:00",
     "summary": "Club América backs away from Germán Berterame signing as Inter Miami demands a massive transfer fee Pasión Fútbol"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem - Rip City Project",
     "published": "2027-01-01T07:30:48+00:00",
     "summary": "Damian Lillard's return gives the Blazers a fix for Deni Avdija's turnover problem Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "The week Deni Avdija discovered the ugly side of NBA stardom - Ynetnews",
     "published": "2027-01-01T05:49:07+00:00",
     "summary": "The week Deni Avdija discovered the ugly side of NBA stardom Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija - VINnews",
     "published": "2027-01-01T01:49:37+00:00",
     "summary": "Outrage Grows Over Antisemitic Social Media Attack On Israeli NBA Star Deni Avdija VINnews"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' - Haaretz",
     "published": "2026-12-31T17:05:00+00:00",
     "summary": "NBA Player's Sister Shares Post About Deni Avdija With 'Killing Kids Is Hard' Haaretz"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija - Ynetnews",
     "published": "2026-12-31T11:28:30+00:00",
     "summary": "‘Just let the Jew play basketball’: outrage grows over 'vile' antisemitic attack on Deni Avdija Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-31T07:44:08+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets - fox61.com",
     "published": "2026-12-31T02:27:00+00:00",
     "summary": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets fox61.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "It sure looks like Deni Avdija is back to his All-Star form for Blazers - Rip City Project",
     "published": "2026-12-30T20:01:58+00:00",
     "summary": "It sure looks like Deni Avdija is back to his All-Star form for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Ben Saraf News: Records triple-double in G League - RotoWire",
     "published": "2026-12-30T18:55:11+00:00",
     "summary": "Ben Saraf News: Records triple-double in G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Blazers defeat Nets as Deni Avdija makes 34-point outburst - The Jerusalem Post",
     "published": "2026-12-30T17:32:58+00:00",
     "summary": "Blazers defeat Nets as Deni Avdija makes 34-point outburst The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets - 懂球帝",
     "published": "2026-12-30T16:49:00+00:00",
     "summary": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Ja Morant 'Conspiracy' Addressed by Deni Avdija in New Blazers Video - Bleacher Report",
     "published": "2026-12-30T16:45:21+00:00",
     "summary": "Ja Morant 'Conspiracy' Addressed by Deni Avdija in New Blazers Video Bleacher Report"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Blazers Star Deni Avdija Opens Up About Personal Struggles - Heavy.com",
     "published": "2026-12-30T16:20:12+00:00",
     "summary": "Blazers Star Deni Avdija Opens Up About Personal Struggles Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Jewish group CEO calls on NBA to defend Deni Avdija following online abuse - JNS",
     "published": "2026-12-30T14:05:30+00:00",
     "summary": "Jewish group CEO calls on NBA to defend Deni Avdija following online abuse JNS"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Nets player grades after 132-118 loss to Deni Avdija, Trail Blazers - Nets Wire",
     "published": "2026-12-30T13:54:00+00:00",
     "summary": "Nets player grades after 132-118 loss to Deni Avdija, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija drops 34 points in win over Nets - NBC Sports",
     "published": "2026-12-30T12:03:31+00:00",
     "summary": "Deni Avdija drops 34 points in win over Nets NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Highlights From Deni Avdija 34-Point Game - NBA.com",
     "published": "2026-12-30T10:05:34+00:00",
     "summary": "Highlights From Deni Avdija 34-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Israeli NBA Star Deni Avdija Branded With 'Killing Kids' Dig by Al Horford's Sister Before Deleting Post - International Business Times UK",
     "published": "2026-12-30T09:42:39+00:00",
     "summary": "Israeli NBA Star Deni Avdija Branded With 'Killing Kids' Dig by Al Horford's Sister Before Deleting Post International Business Times UK"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija drops 34 points Tuesday - FantasyPros",
     "published": "2026-12-30T08:12:34+00:00",
     "summary": "Deni Avdija drops 34 points Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Why Damian Lillard Return 'Ignited' Deni Avdija For 34 Points In Portland Trail Blazers Win - NDTV Sports",
     "published": "2026-12-30T07:25:38+00:00",
     "summary": "Why Damian Lillard Return 'Ignited' Deni Avdija For 34 Points In Portland Trail Blazers Win NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija’s season-high 34 points boost Trail Blazers past Nets - NewsBreak: Local News & Alerts",
     "published": "2026-12-30T06:47:22+00:00",
     "summary": "Deni Avdija’s season-high 34 points boost Trail Blazers past Nets NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija drops 34 in Trail Blazers win, sits 10th in West All-Star fan voting with 370,541 - 懂球帝",
     "published": "2026-12-30T06:19:00+00:00",
     "summary": "Deni Avdija drops 34 in Trail Blazers win, sits 10th in West All-Star fan voting with 370,541 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets - Reuters",
     "published": "2026-12-30T06:18:31+00:00",
     "summary": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets Reuters"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Damian Lillard's return is already making Deni Avdija look like an All-Star again - Rip City Project",
     "published": "2026-12-30T06:10:37+00:00",
     "summary": "Damian Lillard's return is already making Deni Avdija look like an All-Star again Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Highlights (34 PTS, 9 REB) | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 - NBA.com",
     "published": "2026-12-30T06:10:08+00:00",
     "summary": "Deni Avdija Highlights (34 PTS, 9 REB) | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 NBA.com"
    }
   ]
  }
 ]
}
</input>