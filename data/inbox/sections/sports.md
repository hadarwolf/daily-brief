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
  "home": "Crystal Palace",
  "away": "Arsenal",
  "kickoff_utc": "2026-12-27T19:00:00Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "New York Knicks",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-27T23:00:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Detroit Pistons",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-28T00:00:00.000Z"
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
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Aston Villa",
     "away": "Leeds United",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Sheffield Utd",
     "away": "Middlesbrough",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Bolton",
     "away": "Burnley",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Stoke",
     "away": "Wrexham",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Blackburn",
     "away": "Birmingham",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Lincoln City",
     "away": "West Brom",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Fulham",
     "away": "Brighton Hove",
     "status": "FINISHED",
     "score": "0-4"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Swansea",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Charlton",
     "away": "Southampton",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Portsmouth",
     "away": "Watford",
     "status": "FINISHED",
     "score": "4-4"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Ipswich Town",
     "away": "Brentford",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Cardiff",
     "away": "Millwall",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "West Ham",
     "away": "Norwich",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Preston NE",
     "away": "Derby County",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Tottenham",
     "away": "Bournemouth",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "QPR",
     "away": "Bristol City",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Everton",
     "away": "Sunderland",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T17:30:00Z",
     "home": "Hull City",
     "away": "Liverpool",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T20:00:00Z",
     "home": "Newcastle",
     "away": "Man City",
     "status": "FINISHED",
     "score": "1-2"
    }
   ],
   "today": [
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-27T14:00:00Z",
     "home": "Coventry City",
     "away": "Chelsea",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-27T15:30:00Z",
     "home": "Santa Clara",
     "away": "Amadora",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-27T16:30:00Z",
     "home": "Man United",
     "away": "Nottingham",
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
   ],
   "tomorrow": []
  },
  "standings_top6_plus_favorites": {
   "Premier League": [
    {
     "pos": 1,
     "team": "Arsenal",
     "played": 16,
     "pts": 37,
     "gd": 14
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 17,
     "pts": 34,
     "gd": 12
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 17,
     "pts": 33,
     "gd": 25
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 17,
     "pts": 30,
     "gd": 7
    },
    {
     "pos": 5,
     "team": "Aston Villa",
     "played": 17,
     "pts": 28,
     "gd": 8
    },
    {
     "pos": 6,
     "team": "Leeds United",
     "played": 17,
     "pts": 27,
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
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "FINISHED",
      "score": "4-1"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
      "status": "FINISHED",
      "score": "3-2"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-27T19:00:00Z",
      "home": "Crystal Palace",
      "away": "Arsenal",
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
    "home": "Washington Wizards",
    "away": "Portland Trail Blazers",
    "score": "123-113",
    "status": "Final"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Charlotte Hornets",
    "score": "107-111",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Indiana Pacers",
    "score": "114-118",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "New Orleans Pelicans",
    "score": "113-110",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Toronto Raptors",
    "score": "94-84",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Detroit Pistons",
    "score": "106-115",
    "status": "Final"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Phoenix Suns",
    "score": "117-109",
    "status": "Final"
   },
   {
    "home": "LA Clippers",
    "away": "Memphis Grizzlies",
    "score": "100-122",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Houston Rockets",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-27T20:30:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Washington Wizards",
    "score": null,
    "status": "2026-12-27T23:00:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-27T23:00:00Z"
   },
   {
    "home": "New York Knicks",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-27T23:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-27T23:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-27T23:00:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-28T00:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Atlanta Hawks",
    "score": null,
    "status": "2026-12-28T00:00:00Z"
   },
   {
    "home": "Denver Nuggets",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-28T01:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-28T01:30:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-28T02:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-28T02:00:00Z"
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
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-27T06:21:42+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#1",
     "title": "Is the injury time out law flawed?",
     "published": "2026-12-27T00:10:58+00:00",
     "summary": "Match of the Day pundits Glenn Murray and Wayne Rooney feel Joe Gomez wasn't down on the ground long enough after being fouled to have been considered as requiring to be taken off the field to receive treatment, after Liverpool conceded an equaliser against Hull City while being forced to defend with ten men."
    },
    {
     "ref": "bbc_football#2",
     "title": "Donnarumma needs to be taken out of Man City team - Rooney",
     "published": "2026-12-27T00:10:52+00:00",
     "summary": "Match of the Day pundits Wayne Rooney and Glenn Murray believe Gianluigi Donnarumma should be dropped after another \"terrible\" mistake cost Manchester City a goal in their 2-1 win over Newcastle United in the Premier League."
    },
    {
     "ref": "bbc_football#3",
     "title": "Another 'huge mistake' - even Maresca says Donnarumma may need rest",
     "published": "2026-12-26T23:41:23+00:00",
     "summary": "Manchester City boss Enzo Maresca concedes goalkeeper Gianluigi Donnarumma may need a rest after making another error against Newcastle."
    },
    {
     "ref": "bbc_football#4",
     "title": "'You have to think to change something' - Maresca on Donnarumma error",
     "published": "2026-12-26T23:02:03+00:00",
     "summary": "Enzo Maresca admits he is considering Gianluigi Donnarumma's future as Manchester City's starting goalkeeper, after the Italian made another mistake which led to a goal during his side's 2-1 win over Newcastle United in the Premier League."
    },
    {
     "ref": "bbc_football#5",
     "title": "Doku spares Donnarumma's blushes as Man City beat Newcastle",
     "published": "2026-12-26T22:37:47+00:00",
     "summary": "Jeremy Doku's brilliant curling effort cancels out another Gianluigi Donnarumma howler, as Manchester City defeat Newcastle United 2-1 to win back-to-back games in the Premier League for the first time since October."
    },
    {
     "ref": "bbc_football#6",
     "title": "Contentious Hull equaliser earns draw with Liverpool",
     "published": "2026-12-26T22:37:30+00:00",
     "summary": "Hull City come from behind to earn a 1-1 draw with Liverpool, with the equaliser coming as the visitors are momentarily forced to defend with ten men due to play being stopped for a foul on Joe Gomez."
    },
    {
     "ref": "bbc_football#7",
     "title": "Early Maddison strike gives Spurs narrow win over Bournemouth",
     "published": "2026-12-26T22:37:25+00:00",
     "summary": "James Maddison scores in back-to-back games as Tottenham leapfrog Bournemouth into 11th in the Premier League, as Marco Rose's side extend their winless run to seven games across all competitions."
    },
    {
     "ref": "bbc_football#8",
     "title": "Ipswich end four-match losing streak with goalless draw against Brentford",
     "published": "2026-12-26T22:37:20+00:00",
     "summary": "Ipswich Town begin life after Gary O'Neil by ending a run of four straight defeats in the Premier League, with a 0-0 draw against Brentford at home in caretaker head coach Sone Aluko's first game at the helm."
    },
    {
     "ref": "bbc_football#9",
     "title": "Hinshelwood stars as Brighton dominate struggling Fulham",
     "published": "2026-12-26T22:37:14+00:00",
     "summary": "Jack Hinshelwood scores twice as Brighton dispatch Fulham 4-0 at Craven Cottage to move up to second in the Premier League."
    },
    {
     "ref": "bbc_football#10",
     "title": "Sunderland win at Everton as pressure mounts on Moyes",
     "published": "2026-12-26T22:37:09+00:00",
     "summary": "Sunderland earn a 2-0 away win over Everton to move four points clear of the relegation zone, as David Moyes' side suffer a third successive defeat in the Premier League."
    },
    {
     "ref": "bbc_football#11",
     "title": "Gruev howler condemns Leeds to defeat at Villa",
     "published": "2026-12-26T22:37:06+00:00",
     "summary": "Ilia Gruev's calamitous own goal helps Aston Villa to a 2-0 win over Leeds United at Villa Park, as Unai Emery's side leapfrog their opponents into fifth place in the Premier League table."
    },
    {
     "ref": "bbc_football#12",
     "title": "Cool Haaland, hapless Donnarumma - Newcastle v Man City player ratings",
     "published": "2026-12-26T22:00:02+00:00",
     "summary": "How Newcastle and Man City players rated following their Premier League match."
    },
    {
     "ref": "bbc_football#13",
     "title": "Referee made 'lot of mistakes in a row' - Liverpool angry at Hull goal",
     "published": "2026-12-26T21:16:32+00:00",
     "summary": "Andoni Iraola says referee Darren England made \"a lot of mistakes in a row\" leading up to Hull's equaliser against Liverpool."
    },
    {
     "ref": "bbc_football#14",
     "title": "Hull assistant head coach Holden 'surprised' ref blew whistle in Gomez incident",
     "published": "2026-12-26T20:47:53+00:00",
     "summary": "Hull City's Assistant Head-Coach Dean Holden says he understand why Liverpool are unhappy with the referee's decision to force Joe Gomez off the pitch for a minute after being fouled, which led to Hull scoring their equaliser against ten men in the 1-1 draw at the MKM Stadium in the Premier League."
    },
    {
     "ref": "bbc_football#15",
     "title": "Wide open title race & Ramsey decision - Aaron McLean's EFL takeaways",
     "published": "2026-12-26T20:32:11+00:00",
     "summary": "BBC Final Score pundit Aaron McLean looks at Saturday's talking points in the EFL, including Aaron Ramsey's future at Oxford United."
    },
    {
     "ref": "bbc_football#16",
     "title": "The referee 'panicked' - Iraola critical over Hull equaliser",
     "published": "2026-12-26T20:22:07+00:00",
     "summary": "Andoni Iraola is unhappy with a decision to force Joe Gomez off the pitch after play was stopped when the Liverpool defender was fouled - with Hull then equalising as the visitors were down to 10 men."
    },
    {
     "ref": "bbc_football#17",
     "title": "Man Utd and Barcelona eye Mateta - Sunday's gossip",
     "published": "2026-12-26T20:21:21+00:00",
     "summary": "Manchester United and Barcelona are interested in Crystal Palace's Jean-Philippe Mateta, Barcelona left-back Alejandro Balde is keen joining Liverpool, Newcastle eye strikers in Germany and Croatia, plus more."
    },
    {
     "ref": "bbc_football#18",
     "title": "Gomez unsure why he was asked to leave pitch",
     "published": "2026-12-26T20:19:36+00:00",
     "summary": "Joe Gomez says he was confused as to why told to leave the pitch after play was stopped over an injury concern, which resulted in Liverpool being without him when Hull scored their equalising goal."
    },
    {
     "ref": "bbc_football#19",
     "title": "Ngumoha shines but Isak poor - player ratings for Hull v Liverpool",
     "published": "2026-12-26T19:34:43+00:00",
     "summary": "How Hull and Liverpool players rated after they played out a 1-1 draw in the Premier League."
    },
    {
     "ref": "bbc_football#20",
     "title": "Rotherham apologise after music played as fan treated",
     "published": "2026-12-26T19:27:08+00:00",
     "summary": "Rotherham apologise after Christmas music is played over the tannoy during a medical emergency in Boxing Day's defeat by Rochdale."
    },
    {
     "ref": "bbc_football#21",
     "title": "Rooney says Moyes criticism is unfair, but can he survive latest slump?",
     "published": "2026-12-26T19:22:15+00:00",
     "summary": "Boos greeted the final whistle at Everton as they lost to Sunderland, extending their winless run to seven games, but can David Moyes turn things around?"
    },
    {
     "ref": "bbc_football#22",
     "title": "Pochettino wants Man Utd players to ignore transfer rumours",
     "published": "2026-12-26T18:55:02+00:00",
     "summary": "Manchester United head coach Mauricio Pochettino tells his squad not to listen to transfer rumours, saying his \"office is open 24/7\" if players are concerned about their futures."
    },
    {
     "ref": "bbc_football#23",
     "title": "Performance made me proud - Ipswich caretaker head coach Aluko",
     "published": "2026-12-26T18:08:37+00:00",
     "summary": "Ipswich Town caretaker manager Sone Aluko feels his side \"battled really well\" in their 0-0 draw with Brentford at Portman Road in the Premier League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Everton need to find way out of run we're in - Moyes",
     "published": "2026-12-26T17:37:58+00:00",
     "summary": "David Moyes reacts to his side suffering a third-straight defeat in the Premier League, as Everton are beaten 2-0 by Sunderland at the Hill Dickinson Stadium."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Final bows and empty thrones: 24 defining sporting icons who retired in 2026 - Dailyhunt",
     "published": "2026-12-27T07:29:32+00:00",
     "summary": "Final bows and empty thrones: 24 defining sporting icons who retired in 2026 Dailyhunt"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Alberto Castellanos sees a path back to promotion in Mexico - Tu Futbolero",
     "published": "2026-12-27T06:40:48+00:00",
     "summary": "Alberto Castellanos sees a path back to promotion in Mexico Tu Futbolero"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Seattle Sounders FC (crinner) vs Inter Miami CF (Smetana) on 27 Dec, 06:38 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-27T06:26:05+00:00",
     "summary": "Seattle Sounders FC (crinner) vs Inter Miami CF (Smetana) on 27 Dec, 06:38 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Messi's $1.1bn empire: two Spanish clubs bought, $65m in new deals in 2026 - 懂球帝",
     "published": "2026-12-27T05:34:00+00:00",
     "summary": "Messi's $1.1bn empire: two Spanish clubs bought, $65m in new deals in 2026 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (ASSASSIN) v LA Galaxy (DIRECTOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T05:13:54+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v LA Galaxy (DIRECTOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "MLS Transfer news LIVE: Red Bull New York land Beavers, Rochet to Inter Miami? - https://www.transfermarkt.us/",
     "published": "2026-12-27T03:45:29+00:00",
     "summary": "MLS Transfer news LIVE: Red Bull New York land Beavers, Rochet to Inter Miami? https://www.transfermarkt.us/"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (ASSASSIN) v Atlanta United (CHASER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T03:29:46+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v Atlanta United (CHASER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LA Galaxy (DIRECTOR) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T03:17:45+00:00",
     "summary": "LA Galaxy (DIRECTOR) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Could Cruz Azul Face Inter Miami in the Round of 16? Here’s What’s on the Line! - Soy Futbol",
     "published": "2026-12-27T01:25:37+00:00",
     "summary": "Could Cruz Azul Face Inter Miami in the Round of 16? Here’s What’s on the Line! Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami CF (GREED) v Whitecaps FC (KINGSLAYER) Odds - FanDuel Sportsbook",
     "published": "2026-12-27T00:43:24+00:00",
     "summary": "Inter Miami CF (GREED) v Whitecaps FC (KINGSLAYER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Whitecaps FC (KINGSLAYER) v Inter Miami CF (GREED) Odds - FanDuel Sportsbook",
     "published": "2026-12-26T23:22:36+00:00",
     "summary": "Whitecaps FC (KINGSLAYER) v Inter Miami CF (GREED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "MLS in Review: Six Storylines That Defined the 2026 Season - LiveScore",
     "published": "2026-12-26T23:14:28+00:00",
     "summary": "MLS in Review: Six Storylines That Defined the 2026 Season LiveScore"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Whitecaps FC (KINGSLAYER) v Inter Miami CF (GREED) Odds - FanDuel Sportsbook",
     "published": "2026-12-26T22:47:11+00:00",
     "summary": "Whitecaps FC (KINGSLAYER) v Inter Miami CF (GREED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Cristiano Ronaldo outscores Lionel Messi in 2026 club goals, but remains far behind Ivan Toney - World Soccer Talk",
     "published": "2026-12-26T22:34:00+00:00",
     "summary": "Cristiano Ronaldo outscores Lionel Messi in 2026 club goals, but remains far behind Ivan Toney World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Germán Berterame may leave Inter Miami; Club América is watching - Tu Futbolero",
     "published": "2026-12-26T22:12:01+00:00",
     "summary": "Germán Berterame may leave Inter Miami; Club América is watching Tu Futbolero"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Mexican media: Club America interested in signing Inter Miami CF forward Germán Berterame - 懂球帝",
     "published": "2026-12-26T21:44:00+00:00",
     "summary": "Mexican media: Club America interested in signing Inter Miami CF forward Germán Berterame 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Lionel Messi’s Inter Miami reportedly face potential German Berterame exit as a Mexican giant shows interest - World Soccer Talk",
     "published": "2026-12-26T21:12:00+00:00",
     "summary": "Lionel Messi’s Inter Miami reportedly face potential German Berterame exit as a Mexican giant shows interest World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "How MLS will look for Lionel Messi and Co in 2027 with 'sprint season' and major conference realignment - The Sun",
     "published": "2026-12-26T18:14:31+00:00",
     "summary": "How MLS will look for Lionel Messi and Co in 2027 with 'sprint season' and major conference realignment The Sun"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "CF Montréal vs. Atlanta United: Live game updates, stats, play-by-play - Yahoo Sports",
     "published": "2026-12-26T18:00:39+00:00",
     "summary": "CF Montréal vs. Atlanta United: Live game updates, stats, play-by-play Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "LATEST MOBILE PHONES - ABP Live English",
     "published": "2026-12-26T16:29:37+00:00",
     "summary": "LATEST MOBILE PHONES ABP Live English"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Germán Berterame Flops at Inter Miami—Could a Liga MX Comeback Be on the Cards? - Soy Futbol",
     "published": "2026-12-26T16:25:26+00:00",
     "summary": "Germán Berterame Flops at Inter Miami—Could a Liga MX Comeback Be on the Cards? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "LAFC reportedly targets Cruz Azul goalkeeper Kevin Mier to replace Hugo Lloris in 2027 - Pasión Fútbol",
     "published": "2026-12-26T15:28:01+00:00",
     "summary": "LAFC reportedly targets Cruz Azul goalkeeper Kevin Mier to replace Hugo Lloris in 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Could Germán Berterame Make a Shocking Return to Liga MX with Club América or Atlas? Here’s What His Transfer Would Cost! - Soy Futbol",
     "published": "2026-12-26T15:26:05+00:00",
     "summary": "Could Germán Berterame Make a Shocking Return to Liga MX with Club América or Atlas? Here’s What His Transfer Would Cost! Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "LA Galaxy targets an experienced center back to return to MLS Cup contention in 2027 - Pasión Fútbol",
     "published": "2026-12-26T15:24:50+00:00",
     "summary": "LA Galaxy targets an experienced center back to return to MLS Cup contention in 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Inter Miami learns its first opponent in the revamped 2027 MLS season: When will Lionel Messi make his debu... - Pasión Fútbol",
     "published": "2026-12-26T15:20:51+00:00",
     "summary": "Inter Miami learns its first opponent in the revamped 2027 MLS season: When will Lionel Messi make his debu... Pasión Fútbol"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Inside Deni Avdija's recent slump: What Portland needs from him next - The Jerusalem Post",
     "published": "2026-12-27T06:48:47+00:00",
     "summary": "Inside Deni Avdija's recent slump: What Portland needs from him next The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ - Ynetnews",
     "published": "2026-12-27T05:45:24+00:00",
     "summary": "Deni Avdija reveals personal struggles after worst game of the season: ‘I have no excuses’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Avdija returns to D.C. as Wizards beat Blazers 123-113; Dybantsa hits 25 on 15-of-16 free throws - 懂球帝",
     "published": "2026-12-27T04:33:00+00:00",
     "summary": "Avdija returns to D.C. as Wizards beat Blazers 123-113; Dybantsa hits 25 on 15-of-16 free throws 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Dealing With Personal Issues for Blazers - Heavy.com",
     "published": "2026-12-27T01:19:00+00:00",
     "summary": "Deni Avdija Dealing With Personal Issues for Blazers Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic - The New York Times",
     "published": "2026-12-27T00:51:00+00:00",
     "summary": "Deni Avdija became a star in Portland. We’re still debating why it didn’t happen in D.C. - The Athletic The New York Times"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija gives concerning admission for Blazers after new loss - BasketNews.com",
     "published": "2026-12-26T23:49:00+00:00",
     "summary": "Deni Avdija gives concerning admission for Blazers after new loss BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija limited to nine points in defeat - NBC Sports",
     "published": "2026-12-26T22:39:43+00:00",
     "summary": "Deni Avdija limited to nine points in defeat NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija Scores 9 Points In Loss To Wizards - FanDuel",
     "published": "2026-12-26T21:30:29+00:00",
     "summary": "Deni Avdija Scores 9 Points In Loss To Wizards FanDuel"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Nets' Ben Saraf details how G League stint is improving his game - Yahoo Sports",
     "published": "2026-12-26T21:20:38+00:00",
     "summary": "Nets' Ben Saraf details how G League stint is improving his game Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "2 Winners, 4 Losers in Blazers Loss vs. Wizards - Yahoo",
     "published": "2026-12-26T20:43:39+00:00",
     "summary": "2 Winners, 4 Losers in Blazers Loss vs. Wizards Yahoo"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija finishes through contact, 12/26/2026 - Yahoo Sports",
     "published": "2026-12-26T20:42:23+00:00",
     "summary": "Deni Avdija finishes through contact, 12/26/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Portland vs Washington: Points - Coinbase",
     "published": "2026-12-26T19:53:00+00:00",
     "summary": "Portland vs Washington: Points Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-26T19:21:19+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija with the and-1 bucket - ESPN",
     "published": "2026-12-26T19:14:22+00:00",
     "summary": "Deni Avdija with the and-1 bucket ESPN"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Ben Saraf News: Heading to G League - RotoWire",
     "published": "2026-12-26T15:12:50+00:00",
     "summary": "Ben Saraf News: Heading to G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Experts release Trail Blazers vs. Wizards predictions: Deni Avdija faces his former team after an overtime loss in Boston - OregonLive.com",
     "published": "2026-12-26T14:00:00+00:00",
     "summary": "Experts release Trail Blazers vs. Wizards predictions: Deni Avdija faces his former team after an overtime loss in Boston OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Blazers Can Bury Deni Avdija’s Old Team With a Mismatch Washington Can’t Hide - roundtable.io",
     "published": "2026-12-26T13:00:52+00:00",
     "summary": "Blazers Can Bury Deni Avdija’s Old Team With a Mismatch Washington Can’t Hide roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Relato Nets 107-103 905 (13 de Dic., 2026) - ESPN México",
     "published": "2026-12-25T23:53:49+00:00",
     "summary": "Relato Nets 107-103 905 (13 de Dic., 2026) ESPN México"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "High-scoring Deni Avdija leads Trail Blazers against Wizards - KMJ Now",
     "published": "2026-12-25T20:56:43+00:00",
     "summary": "High-scoring Deni Avdija leads Trail Blazers against Wizards KMJ Now"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "High-scoring Deni Avdija leads Trail Blazers against Wizards - The Daily News | Texas' Oldest Newspaper",
     "published": "2026-12-25T20:38:02+00:00",
     "summary": "High-scoring Deni Avdija leads Trail Blazers against Wizards The Daily News | Texas' Oldest Newspaper"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Ben Saraf Q&A: 'I respect everybody, but I'm not a fan of anybody' - HoopsHype",
     "published": "2026-12-25T16:13:00+00:00",
     "summary": "Ben Saraf Q&A: 'I respect everybody, but I'm not a fan of anybody' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "From the Olympics to ‘DWTS’: The top 10 Jewish sports moments of 2026 - Jewish Telegraphic Agency",
     "published": "2026-12-25T10:20:00+00:00",
     "summary": "From the Olympics to ‘DWTS’: The top 10 Jewish sports moments of 2026 Jewish Telegraphic Agency"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Ben Saraf 2026-27 Advanced Stats - ESPN",
     "published": "2026-12-25T01:54:27+00:00",
     "summary": "Ben Saraf 2026-27 Advanced Stats ESPN"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US - The Jerusalem Post",
     "published": "2026-12-24T18:30:00+00:00",
     "summary": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics - FantasyPros",
     "published": "2026-12-24T13:37:11+00:00",
     "summary": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics FantasyPros"
    }
   ]
  }
 ]
}
</input>