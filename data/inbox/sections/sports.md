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
   "today": [],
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
     "played": 16,
     "pts": 31,
     "gd": 11
    },
    {
     "pos": 3,
     "team": "Brighton Hove",
     "played": 16,
     "pts": 30,
     "gd": 21
    },
    {
     "pos": 4,
     "team": "Liverpool",
     "played": 16,
     "pts": 29,
     "gd": 7
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 16,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 16,
     "pts": 25,
     "gd": 12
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
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
      "status": "FINISHED",
      "score": "0-6"
     },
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
     }
    ]
   }
  }
 },
 "nba_data": {
  "games_last_night": [
   {
    "home": "Atlanta Hawks",
    "away": "Detroit Pistons",
    "score": "129-102",
    "status": "Final"
   },
   {
    "home": "Orlando Magic",
    "away": "Charlotte Hornets",
    "score": "114-129",
    "status": "Final"
   },
   {
    "home": "Washington Wizards",
    "away": "Cleveland Cavaliers",
    "score": "112-125",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Portland Trail Blazers",
    "score": "107-104",
    "status": "Final"
   },
   {
    "home": "Brooklyn Nets",
    "away": "San Antonio Spurs",
    "score": "90-94",
    "status": "Final"
   },
   {
    "home": "Miami Heat",
    "away": "Chicago Bulls",
    "score": "110-143",
    "status": "Final"
   },
   {
    "home": "New York Knicks",
    "away": "Utah Jazz",
    "score": "114-127",
    "status": "Final"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Houston Rockets",
    "score": "97-124",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Toronto Raptors",
    "score": "141-104",
    "status": "Final"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Minnesota Timberwolves",
    "score": "96-104",
    "status": "Final"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Oklahoma City Thunder",
    "score": "98-108",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Indiana Pacers",
    "score": "82-111",
    "status": "Final"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Denver Nuggets",
    "score": "110-132",
    "status": "Final"
   },
   {
    "home": "Sacramento Kings",
    "away": "Dallas Mavericks",
    "score": "111-117",
    "status": "Final"
   },
   {
    "home": "LA Clippers",
    "away": "Golden State Warriors",
    "score": "114-109",
    "status": "Final"
   }
  ],
  "games_today": [],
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
     "title": "Chasing Messi and solving No 9 issue - inside Raphinha's brilliant season",
     "published": "2026-12-24T07:57:18+00:00",
     "summary": "Raphinha is on track to beat Lionel Messi's record La Liga goalscoring season - how has he adapted so well to being Barcelona's striker?"
    },
    {
     "ref": "bbc_football#1",
     "title": "Triumph, heartache & towels - Welsh football's year",
     "published": "2026-12-24T07:40:37+00:00",
     "summary": "BBC Sport Wales takes a light-hearted look back at the big moments in Welsh football in 2026."
    },
    {
     "ref": "bbc_football#2",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-24T06:22:07+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#3",
     "title": "Premier League cult heroes - tell us your stories",
     "published": "2026-12-24T06:20:16+00:00",
     "summary": "Every club has a cult hero. We've remembered 10 of the Premier League's greatest, and would love to hear your stories, too."
    },
    {
     "ref": "bbc_football#4",
     "title": "Rogers joins Bellingham in receiving council's highest honour",
     "published": "2026-12-23T21:40:37+00:00",
     "summary": "Dudley Borough Council awards its highest honour to Halesowen-born footballer Morgan Rogers."
    },
    {
     "ref": "bbc_football#5",
     "title": "Man Utd push for January Nunez deal - Thursday's gossip",
     "published": "2026-12-23T21:39:20+00:00",
     "summary": "Manchester United boss Mauricio Pochettino pushing to sign Darwin Nunez, Everton not prepared to sell Michael Keane despite Crystal Palace interest, Liverpool closely monitoring Lamine Camara, plus more."
    },
    {
     "ref": "bbc_football#6",
     "title": "West Brom 'great escape' hero Hoult dies aged 54",
     "published": "2026-12-23T21:14:42+00:00",
     "summary": "West Bromwich Albion confirm that former goalkeeper Russell Hoult - who starred in their 'great escape' season - has died at the age of 54."
    },
    {
     "ref": "bbc_football#7",
     "title": "Ronaldo scores 992nd goal as Al-Nassr win Super Cup",
     "published": "2026-12-23T19:20:34+00:00",
     "summary": "Cristiano Ronaldo scores his 992nd goal to close in on 1,000 competitive goals as Al-Nassr beat Al-Ahli 3–1 in the final of the Saudi Super Cup."
    },
    {
     "ref": "bbc_football#8",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    },
    {
     "ref": "bbc_football#9",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    },
    {
     "ref": "bbc_football#10",
     "title": "Oxford given January transfer fee restriction",
     "published": "2026-12-23T16:07:33+00:00",
     "summary": "Oxford United are given a transfer restriction by the English Football League (EFL) that will prevent them from paying fees for new signings in January."
    },
    {
     "ref": "bbc_football#11",
     "title": "O'Neill expects McGregor to be fit for Old Firm & wants Trusty to stay",
     "published": "2026-12-23T16:00:36+00:00",
     "summary": "Martin O'Neill says \"there's no reason to suggest\" Callum McGregor will not be fit to face Rangers as the manager states his desire for Auston Trusty to stay."
    },
    {
     "ref": "bbc_football#12",
     "title": "Arsenal must 'minimise risk' to Saka - Arteta",
     "published": "2026-12-23T15:59:43+00:00",
     "summary": "Mikel Arteta says Arsenal have to \"minimise every risk\" as Bukayo Saka gets closer to a return to first team action."
    },
    {
     "ref": "bbc_football#13",
     "title": "Palmer's mansion burgled as Chelsea played Villa",
     "published": "2026-12-23T15:58:56+00:00",
     "summary": "Police say an item of jewellery and a watch were reported stolen from a property in Cobham, Surrey."
    },
    {
     "ref": "bbc_football#14",
     "title": "Sunderland's Brobbey suffers 'significant' injury setback",
     "published": "2026-12-23T15:53:52+00:00",
     "summary": "Sunderland manager Regis le Bris says forward Brian Brobbey has suffered a \"significant\" new injury that will delay his return to action."
    },
    {
     "ref": "bbc_football#15",
     "title": "Ekitike, Bradley recovery 'slower than expected' - Iraola",
     "published": "2026-12-23T15:34:40+00:00",
     "summary": "Andoni Iraola confirms Giovanni Leoni is set to return for Liverpool but both Conor Bradley and Hugo Ekitike have suffered minor setbacks."
    },
    {
     "ref": "bbc_football#16",
     "title": "Promes drug smuggling sentence extended",
     "published": "2026-12-23T15:32:59+00:00",
     "summary": "Former Netherlands international Quincy Promes has his prison sentence for drug smuggling and aggravated assault extended to eight years - a six-month increase."
    },
    {
     "ref": "bbc_football#17",
     "title": "Celtic to 'robustly' defend O'Neill over 'misjudged' SFA charge",
     "published": "2026-12-23T15:07:09+00:00",
     "summary": "Celtic will \"robustly\" defend manager Martin O'Neill against a \"misjudged\" charge for comments made following their defeat at Hearts."
    },
    {
     "ref": "bbc_football#18",
     "title": "Celtic to 'robustly' defend O'Neill over SFA charge",
     "published": "2026-12-23T15:07:09+00:00",
     "summary": "Celtic will \"robustly\" defend manager Martin O'Neill against a \"misjudged\" charge for comments made following their defeat at Hearts."
    },
    {
     "ref": "bbc_football#19",
     "title": "Northampton sign son of former Arsenal midfielder Edu",
     "published": "2026-12-23T15:02:17+00:00",
     "summary": "Northampton Town sign midfielder Luigi Gaspar, the son of former Arsenal player and technical director Edu, on a contract until the end of the season."
    },
    {
     "ref": "bbc_football#20",
     "title": "'I won't be a Grinch' - will struggling sides be able to enjoy Christmas?",
     "published": "2026-12-23T13:37:35+00:00",
     "summary": "What does a relegation fight mean for Christmas? Championship bosses shed light on what demands will be on their players."
    },
    {
     "ref": "bbc_football#21",
     "title": "Maresca happy with Donnarumma despite mistakes",
     "published": "2026-12-23T13:06:21+00:00",
     "summary": "Manchester City manager Enzo Maresca reiterates his support of goalkeeper Gianluigi Donnarumma and insists back-up Geronimo Rulli is \"good enough\" to play."
    },
    {
     "ref": "bbc_football#22",
     "title": "Bolton defender Taylor charged with rape",
     "published": "2026-12-23T12:40:52+00:00",
     "summary": "Defender Richard Taylor, 26, has been suspended by the club while an investigation continues."
    },
    {
     "ref": "bbc_football#23",
     "title": "Ex-midfielder Barton in prison for Christmas as bail refused",
     "published": "2026-12-23T11:26:55+00:00",
     "summary": "The 44-year-old is due to stand trial next year accused of causing grievous bodily harm with intent."
    },
    {
     "ref": "bbc_football#24",
     "title": "McInnes 'pretty sure' of Penrice deal & hints at Bouanani talks",
     "published": "2026-12-23T11:14:22+00:00",
     "summary": "Manager Derek McInnes expects left-back James Penrice to stay at Rangers after his loan deal from AEK Athens finishes."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Durant, sporting KD19s, open to reconciliation with Nike",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "Kevin Durant expressed a desire Wednesday to work toward a reconciliation with Nike after it terminated its partnership with him."
    },
    {
     "ref": "espn_nba#1",
     "title": "Lakers sued in preemptive move by Charter, Spectrum SportsNet",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "Charter Communications, Spectrum SportsNet and two affiliated companies sued the Lakers in federal court Wednesday."
    },
    {
     "ref": "espn_nba#2",
     "title": "Hart says Knicks all need to look in mirror as N.Y. falls to .500 and Spurs loom",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "The Knicks are 15-15 and at square one in myriad ways ahead of a rematch with the league-leading Spurs on Christmas Day."
    },
    {
     "ref": "espn_nba#3",
     "title": "LeBron dissolving interest in youth circuit: 'Nothing is changing with Nike and me'",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "LeBron James reaffirmed his commitment to Nike on Wednesday night, announcing he is dissolving his interest in the Futures League."
    },
    {
     "ref": "espn_nba#4",
     "title": "Lakers' Doncic exits with quad contusion, status unknown for Christmas",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "Lakers star Luka Doncic sustained a right quad contusion against the Nuggets that ended his night prematurely Wednesday, the team said."
    },
    {
     "ref": "espn_nba#5",
     "title": "Heat dancer taken off via stretcher after suffering medical emergency",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "A Miami Heat dancer suffered a medical emergency during Wednesday's halftime performance. She is awake and alert and under evaluation, according to the team."
    },
    {
     "ref": "espn_nba#6",
     "title": "👟 Two decades of shoes: Kevin Durant's signature Nike kicks through the years",
     "published": "2026-12-24T07:54:40+00:00",
     "summary": "Here's a look back at the 19 signature kicks the now-concluded partnership between the star forward and Nike produced."
    },
    {
     "ref": "espn_nba#7",
     "title": "'We don't get handouts like that': Why Philly's embrace of LeBron differs from L.A.'s",
     "published": "2026-12-24T02:39:06+00:00",
     "summary": "Philly's embrace of LeBron James has been immediate -- a stark contrast to his lukewarm relationship to L.A."
    },
    {
     "ref": "espn_nba#8",
     "title": "NBA All-Value Team: Why Luka and LeBron headline our 15-player roster",
     "published": "2026-12-24T01:07:12+00:00",
     "summary": "Bobby Marks selects a roster made exclusively of players producing far beyond their contract numbers."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA Power Rankings: The holiday wish list for each of the 30 teams",
     "published": "2026-12-24T01:07:04+00:00",
     "summary": "What does your favorite team have on its wish list this holiday season? Our NBA Insiders cover it in this week's Power Rankings."
    },
    {
     "ref": "espn_nba#10",
     "title": "Out with the old: Clippers create holiday stockings out of fans' jerseys",
     "published": "2026-12-23T14:14:00+00:00",
     "summary": "The LA Clippers created over 5,000 holiday stockings out of old jerseys that fans turned in at two games this season."
    },
    {
     "ref": "espn_nba#11",
     "title": "Where to watch 2026 NBA 'Dunk the Halls' Christmas game",
     "published": "2026-12-23T00:08:32+00:00",
     "summary": "Here's what to know about the animated showdown between the Knicks and Spurs."
    },
    {
     "ref": "espn_nba#12",
     "title": "Karabell on where Cooper Flagg will be drafted next season",
     "published": "2026-12-22T18:12:52+00:00",
     "summary": "Eric Karabell empties out the notebook with all that he's noticing around the NBA and what it means for fantasy."
    },
    {
     "ref": "espn_nba#13",
     "title": "The NBA's most fearsome duo? It might be Wemby and the backboard",
     "published": "2026-12-22T14:01:44+00:00",
     "summary": "San Antonio's 7-foot-4 superstar has found a new way to torment NBA defenses."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "USWNT star Wilson leaving Portland after 7 years: Time to say goodbye",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Portland Thorns striker Sophia Wilson won't be returning to the club for the 2027 season, she announced Wednesday."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Ronaldo scores 992nd career goal as Al Nassr win Saudi Super Cup",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Cristiano Ronaldo scored a second-half penalty as Al Nassr beat Al Ahli 3-1 to win the Saudi Super Cup on Wednesday."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Scholes: Man United should sign Lewandowski to avoid relegation",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Former Manchester United midfielder Paul Scholes has suggested that the club should attempt to sign Robert Lewandowski in the January transfer window."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Sources: Palmer's home burgled during Chelsea defeat to Aston Villa",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Cole Palmer's home was burgled while the midfielder was playing for Chelsea against Aston Villa on Monday night, sources have told ESPN."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Iconic N.Y. Cosmos cease operations, seventh team to fold in USL pyramid",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "USL League One side the New York Cosmos have ceased operations, and won't play in the division during the 2027 campaign"
    },
    {
     "ref": "espn_soccer#5",
     "title": "Arteta: Saka's recovery progressing but Arsenal cautious",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Mikel Arteta has said Arsenal will not \"rush back\" Bukayo Saka from his latest injury setback and insisted the club have no long-term concerns over his fitness."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Sources: Reign in talks to sign USWNT's Cooper from KC Current",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Seattle Reign is in talks with the Kansas City to sign USWNT's Michelle Cooper for what could be an NWSL intra-league record transfer, sources told ESPN."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Hincapié joins Rice, Timber by signing long-term Arsenal deal",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "Piero Hincapié has signed a new long-term contract with Arsenal, the club confirmed on Wednesday."
    },
    {
     "ref": "espn_soccer#8",
     "title": "📈The 50 best women's soccer players in the world for 2026, ranked!",
     "published": "2026-12-24T01:57:41+00:00",
     "summary": "With just six months until the Women's World Cup, we rank the world's best players with help from an expert voting panel of renowned coaches, sporting directors and analysts."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Six months into José Mourinho's new reign: Are Real Madrid any better?",
     "published": "2026-12-23T20:21:34+00:00",
     "summary": "Real Madrid's decision to bring back Mourinho was a controversial one. So, how has it worked out so far?"
    },
    {
     "ref": "espn_soccer#10",
     "title": "Transfer rumors, news: Monaco open to January exit for Man United target Balogun",
     "published": "2026-12-23T17:26:05+00:00",
     "summary": "Liverpool are closely monitoring Lamine Camara. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#11",
     "title": "January transfer needs for all 20 Premier League teams",
     "published": "2026-12-23T16:27:27+00:00",
     "summary": "The Premier League season is nearing its midway point, but what should your team be focusing on ahead of the January transfer window?"
    },
    {
     "ref": "espn_soccer#12",
     "title": "January transfer needs for all 14 women's Super League teams",
     "published": "2026-12-23T16:27:27+00:00",
     "summary": "The WSL season is at its winter break. What should each team focus on ahead of the January transfer window?"
    },
    {
     "ref": "espn_soccer#13",
     "title": "Fewer stars, lots of mediocrity: Is the English Premier League still the best around?",
     "published": "2026-12-23T16:15:21+00:00",
     "summary": "On paper, the Premier League is healthier and more competitive than ever, with an unmatched depth up and down the table. Yet is it fun to watch? And are we enjoying it? Gab Marcotti and Mark Ogden debate."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Are refs trying to help certain Premier League teams win? What the data says",
     "published": "2026-12-23T16:15:21+00:00",
     "summary": "The referees in the Premier League are biased against certain teams and try to help other teams. Uh, right?"
    },
    {
     "ref": "espn_soccer#15",
     "title": "Women's Champions League Power Rankings: Lyonnes take top spot, Arsenal fall",
     "published": "2026-12-23T13:44:14+00:00",
     "summary": "This season's Women's Champions League is headed to the knockout stages. So which teams stand a chance of lifting the trophy?"
    },
    {
     "ref": "espn_soccer#16",
     "title": "The MLS season is over. Now what? Inside the first days of the offseason",
     "published": "2026-12-23T09:30:29+00:00",
     "summary": "The 2026 MLS season just ended, but there's plenty of roster building to do before teams' front offices can leave for offseason vacations."
    },
    {
     "ref": "espn_soccer#17",
     "title": "Vancouver's glory, Messi MVP and Cavan Sullivan: 2026 MLS season in review",
     "published": "2026-12-23T09:30:28+00:00",
     "summary": "The 2026 MLS season ended with the Vancouver Whitecaps taking home the cup, though it has been a campaign to remember for a number of reasons."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Ranking USWNT players: The top 50 Americans in the player pool for the 2027 World Cup",
     "published": "2026-12-23T09:06:39+00:00",
     "summary": "As Women's World Cup gets close, we look deep into the USWNT's player pool and rank the top 50 Americans."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Ratcliffe's Man United dream has become a nightmare, and it could get worse",
     "published": "2026-12-23T05:12:10+00:00",
     "summary": "Sir Jim Ratcliffe only has three years of decline, misery and acrimony to show for his time at Old Trafford."
    },
    {
     "ref": "espn_soccer#20",
     "title": "Chelsea desperately need help in winter transfer window as loss to Aston Villa serves as a warning",
     "published": "2026-12-22T16:59:28+00:00",
     "summary": "If Chelsea are going to transform into Premier League contenders in the transfer window, they should copy Aston Villa."
    },
    {
     "ref": "espn_soccer#21",
     "title": "VAR review: Why João Gomes shouldn't have been sent off vs. Chelsea",
     "published": "2026-12-22T16:59:28+00:00",
     "summary": "Aston Villa walked away with a win, but it was a difficult night for referee John Brooks and VAR Paul Howard."
    },
    {
     "ref": "espn_soccer#22",
     "title": "Welcome to the world's smallest soccer league, where the same two teams play every single week",
     "published": "2026-12-22T10:41:26+00:00",
     "summary": "The Isles of Scilly, 30 miles off England's southwest coast, is proudly home to a league comprising two teams that play each other 24 times a season."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Messi Career Stats by Team and How His Goals Break Down - Hiptoro",
     "published": "2026-12-24T00:00:00+00:00",
     "summary": "Messi Career Stats by Team and How His Goals Break Down Hiptoro"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:39+00:00",
     "summary": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:38+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T22:49:56+00:00",
     "summary": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Chicago Fire fully acquire Noah Allen from Inter Miami - MLSsoccer.com",
     "published": "2026-12-23T22:46:01+00:00",
     "summary": "Chicago Fire fully acquire Noah Allen from Inter Miami MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami unveils its 2027 schedule: Lionel Messi faces a demanding calendar with international glory at ... - Pasión Fútbol",
     "published": "2026-12-23T22:07:00+00:00",
     "summary": "Inter Miami unveils its 2027 schedule: Lionel Messi faces a demanding calendar with international glory at ... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Cristiano Ronaldo surpasses Lionel Messi in 2026 club goals while winning Saudi Super Cup for Al Nassr - Bolavip US",
     "published": "2026-12-23T22:01:03+00:00",
     "summary": "Cristiano Ronaldo surpasses Lionel Messi in 2026 club goals while winning Saudi Super Cup for Al Nassr Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T21:32:15+00:00",
     "summary": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? - Football Addict",
     "published": "2026-12-23T21:24:34+00:00",
     "summary": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? Football Addict"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Noah Allen joins Chicago Fire permanently from Inter Miami for $3.3 million - السعودية نيوز",
     "published": "2026-12-23T21:15:35+00:00",
     "summary": "Noah Allen joins Chicago Fire permanently from Inter Miami for $3.3 million السعودية نيوز"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? - World Soccer Talk",
     "published": "2026-12-23T21:10:15+00:00",
     "summary": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Chicago Fire FC Acquires Defender Noah Allen on a Permanent Transfer from Inter Miami CF - Chicago Fire",
     "published": "2026-12-23T21:05:18+00:00",
     "summary": "Chicago Fire FC Acquires Defender Noah Allen on a Permanent Transfer from Inter Miami CF Chicago Fire"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer - Inter Miami CF",
     "published": "2026-12-23T21:03:58+00:00",
     "summary": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF (RESISTANCE) v Atlanta United (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T20:52:06+00:00",
     "summary": "Inter Miami CF (RESISTANCE) v Atlanta United (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "LA Galaxy (STORM) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T20:51:50+00:00",
     "summary": "LA Galaxy (STORM) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Chicago Fire FC officially sign Noah Allen to permanent transfer from Inter Miami - On Tap Sports Net",
     "published": "2026-12-23T20:44:59+00:00",
     "summary": "Chicago Fire FC officially sign Noah Allen to permanent transfer from Inter Miami On Tap Sports Net"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Concacaf Confirms 2027 Champions Cup Schedule for Inter Miami and Potential Cruz Azul Clash - Soy Futbol",
     "published": "2026-12-23T20:21:33+00:00",
     "summary": "Concacaf Confirms 2027 Champions Cup Schedule for Inter Miami and Potential Cruz Azul Clash Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami’s 2027 Concacaf Champions Cup schedule revealed - Diario AS",
     "published": "2026-12-23T20:07:01+00:00",
     "summary": "Inter Miami’s 2027 Concacaf Champions Cup schedule revealed Diario AS"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Match Date Change: Inter Miami CF to Visit Chicago Fire FC on March 21 - Inter Miami CF",
     "published": "2026-12-23T19:03:45+00:00",
     "summary": "Match Date Change: Inter Miami CF to Visit Chicago Fire FC on March 21 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Chicago Fire FC Match Against Inter Miami CF Rescheduled - Chicago Fire",
     "published": "2026-12-23T19:01:36+00:00",
     "summary": "Chicago Fire FC Match Against Inter Miami CF Rescheduled Chicago Fire"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Luis Suárez’s future at Inter Miami: What is holding up his contract renewal for 2027? - Pasión Fútbol",
     "published": "2026-12-23T18:39:00+00:00",
     "summary": "Luis Suárez’s future at Inter Miami: What is holding up his contract renewal for 2027? Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "The Messi effect: MLS Cup faces an audience challenge after Inter Miami’s playoff elimination - Pasión Fútbol",
     "published": "2026-12-23T18:32:00+00:00",
     "summary": "The Messi effect: MLS Cup faces an audience challenge after Inter Miami’s playoff elimination Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami vs Montréal - beIN SPORTS",
     "published": "2026-12-23T17:57:11+00:00",
     "summary": "Inter Miami vs Montréal beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Al Nassr lift 2026 Saudi Super Cup: How many titles has Cristiano Ronaldo won this year compared to Lionel ... - Bolavip US",
     "published": "2026-12-23T17:56:56+00:00",
     "summary": "Al Nassr lift 2026 Saudi Super Cup: How many titles has Cristiano Ronaldo won this year compared to Lionel ... Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "How do Cristiano Ronaldo’s Al-Nassr titles compare to Lionel Messi with Inter Miami after 2026 Saudi Super ... - World Soccer Talk",
     "published": "2026-12-23T17:55:04+00:00",
     "summary": "How do Cristiano Ronaldo’s Al-Nassr titles compare to Lionel Messi with Inter Miami after 2026 Saudi Super ... World Soccer Talk"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija flirts with triple double in OT loss - NBC Sports",
     "published": "2026-12-24T06:16:35+00:00",
     "summary": "Deni Avdija flirts with triple double in OT loss NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija ascends for the slam! - NBA.com",
     "published": "2026-12-24T05:14:35+00:00",
     "summary": "Deni Avdija ascends for the slam! NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings - gadget.qoo10.co.id",
     "published": "2026-12-24T04:05:35+00:00",
     "summary": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija Records Near Triple Double Against Celtics - Demokratis.co.id",
     "published": "2026-12-24T04:00:39+00:00",
     "summary": "Deni Avdija Records Near Triple Double Against Celtics Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija Reaches 18th in Latest NBA Player Rankings - bsinews.id",
     "published": "2026-12-24T03:58:53+00:00",
     "summary": "Deni Avdija Reaches 18th in Latest NBA Player Rankings bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Nearly Records Triple Double Against Boston - bsinews.id",
     "published": "2026-12-24T03:56:58+00:00",
     "summary": "Deni Avdija Nearly Records Triple Double Against Boston bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Tech Executives Hire Witches for Business Guidance - bsinews.id",
     "published": "2026-12-24T03:53:57+00:00",
     "summary": "Tech Executives Hire Witches for Business Guidance bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play - ESPN India",
     "published": "2026-12-24T03:53:04+00:00",
     "summary": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play ESPN India"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers' Deni Avdija: Bounces back with near triple-double - CBS Sports",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Trail Blazers' Deni Avdija: Bounces back with near triple-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija News: Bounces back with near triple-double - RotoWire",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Deni Avdija News: Bounces back with near triple-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija with the big dunk, 12/23/2026 - Yahoo Sports",
     "published": "2026-12-24T03:26:30+00:00",
     "summary": "Deni Avdija with the big dunk, 12/23/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija skies for big slam dunk - ESPN",
     "published": "2026-12-24T03:13:22+00:00",
     "summary": "Deni Avdija skies for big slam dunk ESPN"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-24T00:03:37+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Portland Trail Blazers @ Boston Celtics Odds - FanDuel Sportsbook",
     "published": "2026-12-23T09:25:04+00:00",
     "summary": "Portland Trail Blazers @ Boston Celtics Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "'His worst game of the season': Portland concerned over Avdija - The Jerusalem Post",
     "published": "2026-12-23T07:24:04+00:00",
     "summary": "'His worst game of the season': Portland concerned over Avdija The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-23T03:15:52+00:00",
     "summary": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks - Central Oregon Daily",
     "published": "2026-12-23T00:31:43+00:00",
     "summary": "Trail Blazers Get Past Hornets in OT | The Ja Morant, Deni Avdija Balancing Act | NBA Punishes Bucks Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - kens5.com",
     "published": "2026-12-22T22:13:39+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles kens5.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - firstcoastnews.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles firstcoastnews.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - localmemphis.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles localmemphis.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "ESPN ranks Deni Avdija among the NBA’s most underpaid players - Ynetnews",
     "published": "2026-12-22T19:37:00+00:00",
     "summary": "ESPN ranks Deni Avdija among the NBA’s most underpaid players Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija Remains a Huge Value in the NBA - Blazer's Edge",
     "published": "2026-12-22T18:45:36+00:00",
     "summary": "Deni Avdija Remains a Huge Value in the NBA Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers - AOL.co.uk",
     "published": "2026-12-22T17:22:24+00:00",
     "summary": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - Central Oregon Daily",
     "published": "2026-12-22T15:59:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Nets' Ben Saraf: Summoned by Brooklyn - CBS Sports",
     "published": "2026-12-22T15:46:35+00:00",
     "summary": "Nets' Ben Saraf: Summoned by Brooklyn CBS Sports"
    }
   ]
  }
 ]
}
</input>