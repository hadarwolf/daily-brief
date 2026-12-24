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
    "score": "53-63",
    "status": "3rd Qtr"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Denver Nuggets",
    "score": "23-27",
    "status": "1st Qtr"
   },
   {
    "home": "Sacramento Kings",
    "away": "Dallas Mavericks",
    "score": "14-24",
    "status": "1st Qtr"
   },
   {
    "home": "LA Clippers",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-24T03:30:00Z"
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
     "title": "Rogers joins Bellingham in receiving council's highest honour",
     "published": "2026-12-23T21:40:37+00:00",
     "summary": "Dudley Borough Council awards its highest honour to Halesowen-born footballer Morgan Rogers."
    },
    {
     "ref": "bbc_football#1",
     "title": "Man Utd push for January Nunez deal - Thursday's gossip",
     "published": "2026-12-23T21:39:20+00:00",
     "summary": "Manchester United boss Mauricio Pochettino pushing to sign Darwin Nunez, Everton not prepared to sell Michael Keane despite Crystal Palace interest, Liverpool closely monitoring Lamine Camara, plus more."
    },
    {
     "ref": "bbc_football#2",
     "title": "West Brom 'great escape' hero Hoult dies aged 54",
     "published": "2026-12-23T21:14:42+00:00",
     "summary": "West Bromwich Albion confirm that former goalkeeper Russell Hoult - who starred in their 'great escape' season - has died at the age of 54."
    },
    {
     "ref": "bbc_football#3",
     "title": "Ronaldo scores 992nd goal as Al-Nassr win Super Cup",
     "published": "2026-12-23T19:20:34+00:00",
     "summary": "Cristiano Ronaldo scores his 992nd goal to close in on 1,000 competitive goals as Al-Nassr beat Al-Ahli 3–1 in the final of the Saudi Super Cup."
    },
    {
     "ref": "bbc_football#4",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    },
    {
     "ref": "bbc_football#5",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    },
    {
     "ref": "bbc_football#6",
     "title": "Oxford given January transfer fee restriction",
     "published": "2026-12-23T16:07:33+00:00",
     "summary": "Oxford United are given a transfer restriction by the English Football League (EFL) that will prevent them from paying fees for new signings in January."
    },
    {
     "ref": "bbc_football#7",
     "title": "O'Neill expects McGregor to be fit for Old Firm & wants Trusty to stay",
     "published": "2026-12-23T16:00:36+00:00",
     "summary": "Martin O'Neill says \"there's no reason to suggest\" Callum McGregor will not be fit to face Rangers as the manager states his desire for Auston Trusty to stay."
    },
    {
     "ref": "bbc_football#8",
     "title": "Arsenal must 'minimise risk' to Saka - Arteta",
     "published": "2026-12-23T15:59:43+00:00",
     "summary": "Mikel Arteta says Arsenal have to \"minimise every risk\" as Bukayo Saka gets closer to a return to first team action."
    },
    {
     "ref": "bbc_football#9",
     "title": "Palmer's mansion burgled as Chelsea played Villa",
     "published": "2026-12-23T15:58:56+00:00",
     "summary": "Police say an item of jewellery and a watch were reported stolen from a property in Cobham, Surrey."
    },
    {
     "ref": "bbc_football#10",
     "title": "Sunderland's Brobbey suffers 'significant' injury setback",
     "published": "2026-12-23T15:53:52+00:00",
     "summary": "Sunderland manager Regis le Bris says forward Brian Brobbey has suffered a \"significant\" new injury that will delay his return to action."
    },
    {
     "ref": "bbc_football#11",
     "title": "Ekitike, Bradley recovery 'slower than expected' - Iraola",
     "published": "2026-12-23T15:34:40+00:00",
     "summary": "Andoni Iraola confirms Giovanni Leoni is set to return for Liverpool but both Conor Bradley and Hugo Ekitike have suffered minor setbacks."
    },
    {
     "ref": "bbc_football#12",
     "title": "Promes drug smuggling sentence extended",
     "published": "2026-12-23T15:32:59+00:00",
     "summary": "Former Netherlands international Quincy Promes has his prison sentence for drug smuggling and aggravated assault extended to eight years - a six-month increase."
    },
    {
     "ref": "bbc_football#13",
     "title": "Celtic to 'robustly' defend O'Neill over 'misjudged' SFA charge",
     "published": "2026-12-23T15:07:09+00:00",
     "summary": "Celtic will \"robustly\" defend manager Martin O'Neill against a \"misjudged\" charge for comments made following their defeat at Hearts."
    },
    {
     "ref": "bbc_football#14",
     "title": "Celtic to 'robustly' defend O'Neill over SFA charge",
     "published": "2026-12-23T15:07:09+00:00",
     "summary": "Celtic will \"robustly\" defend manager Martin O'Neill against a \"misjudged\" charge for comments made following their defeat at Hearts."
    },
    {
     "ref": "bbc_football#15",
     "title": "Northampton sign son of former Arsenal midfielder Edu",
     "published": "2026-12-23T15:02:17+00:00",
     "summary": "Northampton Town sign midfielder Luigi Gaspar, the son of former Arsenal player and technical director Edu, on a contract until the end of the season."
    },
    {
     "ref": "bbc_football#16",
     "title": "'I won't be a Grinch' - will struggling sides be able to enjoy Christmas?",
     "published": "2026-12-23T13:37:35+00:00",
     "summary": "What does a relegation fight mean for Christmas? Championship bosses shed light on what demands will be on their players."
    },
    {
     "ref": "bbc_football#17",
     "title": "Maresca happy with Donnarumma despite mistakes",
     "published": "2026-12-23T13:06:21+00:00",
     "summary": "Manchester City manager Enzo Maresca reiterates his support of goalkeeper Gianluigi Donnarumma and insists back-up Geronimo Rulli is \"good enough\" to play."
    },
    {
     "ref": "bbc_football#18",
     "title": "Bolton defender Taylor charged with rape",
     "published": "2026-12-23T12:40:52+00:00",
     "summary": "Defender Richard Taylor, 26, has been suspended by the club while an investigation continues."
    },
    {
     "ref": "bbc_football#19",
     "title": "Ex-midfielder Barton in prison for Christmas as bail refused",
     "published": "2026-12-23T11:26:55+00:00",
     "summary": "The 44-year-old is due to stand trial next year accused of causing grievous bodily harm with intent."
    },
    {
     "ref": "bbc_football#20",
     "title": "McInnes 'pretty sure' of Penrice deal & hints at Bouanani talks",
     "published": "2026-12-23T11:14:22+00:00",
     "summary": "Manager Derek McInnes expects left-back James Penrice to stay at Rangers after his loan deal from AEK Athens finishes."
    },
    {
     "ref": "bbc_football#21",
     "title": "McInnes 'pretty sure' of Penrice deal & hints at Bouanani talks",
     "published": "2026-12-23T11:14:22+00:00",
     "summary": "Manager Derek McInnes expects left-back James Penrice to stay at Rangers after his loan deal from AEK Athens finishes."
    },
    {
     "ref": "bbc_football#22",
     "title": "Celtic's Trusty attracting MLS interest - gossip",
     "published": "2026-12-23T09:08:01+00:00",
     "summary": "Celtic defender attracting American interest as wait for new Dundee manager goes on."
    },
    {
     "ref": "bbc_football#23",
     "title": "Why a manager isn't just for Christmas",
     "published": "2026-12-23T08:00:00+00:00",
     "summary": "Hired, Fired and Under Pressure: management in the Scottish Premiership."
    },
    {
     "ref": "bbc_football#24",
     "title": "The lost art of nicknames, and why Brazilians are dropping them",
     "published": "2026-12-23T07:20:22+00:00",
     "summary": "Where once we had Ricardo 'Harry Potter' Quaresma and the 'Eighth King of Rome', it now seems the art of a good nickname in football is dying out."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:39+00:00",
     "summary": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:38+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T22:49:56+00:00",
     "summary": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Chicago Fire fully acquire Noah Allen from Inter Miami - MLSsoccer.com",
     "published": "2026-12-23T22:46:01+00:00",
     "summary": "Chicago Fire fully acquire Noah Allen from Inter Miami MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami unveils its 2027 schedule: Lionel Messi faces a demanding calendar with international glory at ... - Pasión Fútbol",
     "published": "2026-12-23T22:07:00+00:00",
     "summary": "Inter Miami unveils its 2027 schedule: Lionel Messi faces a demanding calendar with international glory at ... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Cristiano Ronaldo surpasses Lionel Messi in 2026 club goals while winning Saudi Super Cup for Al Nassr - Bolavip US",
     "published": "2026-12-23T22:01:03+00:00",
     "summary": "Cristiano Ronaldo surpasses Lionel Messi in 2026 club goals while winning Saudi Super Cup for Al Nassr Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T21:32:15+00:00",
     "summary": "Whitecaps FC (HOLLYWOOD) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Noah Allen joins Chicago Fire permanently from Inter Miami for $3.3 million - السعودية نيوز",
     "published": "2026-12-23T21:15:35+00:00",
     "summary": "Noah Allen joins Chicago Fire permanently from Inter Miami for $3.3 million السعودية نيوز"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? - World Soccer Talk",
     "published": "2026-12-23T21:10:15+00:00",
     "summary": "Cristiano Ronaldo reaches 145 goals for Al Nassr: How many has Lionel Messi scored for Inter Miami? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Chicago Fire FC Acquires Defender Noah Allen on a Permanent Transfer from Inter Miami CF - Chicago Fire",
     "published": "2026-12-23T21:05:18+00:00",
     "summary": "Chicago Fire FC Acquires Defender Noah Allen on a Permanent Transfer from Inter Miami CF Chicago Fire"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer - Inter Miami CF",
     "published": "2026-12-23T21:03:58+00:00",
     "summary": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Chicago Fire FC officially sign Noah Allen to permanent transfer from Inter Miami - On Tap Sports Net",
     "published": "2026-12-23T21:03:33+00:00",
     "summary": "Chicago Fire FC officially sign Noah Allen to permanent transfer from Inter Miami On Tap Sports Net"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Inter Miami CF (RESISTANCE) v Atlanta United (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T20:52:06+00:00",
     "summary": "Inter Miami CF (RESISTANCE) v Atlanta United (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "LA Galaxy (STORM) v Inter Miami CF (RESISTANCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T20:51:50+00:00",
     "summary": "LA Galaxy (STORM) v Inter Miami CF (RESISTANCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Concacaf Confirms 2027 Champions Cup Schedule for Inter Miami and Potential Cruz Azul Clash - Soy Futbol",
     "published": "2026-12-23T20:21:33+00:00",
     "summary": "Concacaf Confirms 2027 Champions Cup Schedule for Inter Miami and Potential Cruz Azul Clash Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami’s 2027 Concacaf Champions Cup schedule revealed - Diario AS",
     "published": "2026-12-23T20:07:01+00:00",
     "summary": "Inter Miami’s 2027 Concacaf Champions Cup schedule revealed Diario AS"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Match Date Change: Inter Miami CF to Visit Chicago Fire FC on March 21 - Inter Miami CF",
     "published": "2026-12-23T19:03:45+00:00",
     "summary": "Match Date Change: Inter Miami CF to Visit Chicago Fire FC on March 21 Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Chicago Fire FC Match Against Inter Miami CF Rescheduled - Chicago Fire",
     "published": "2026-12-23T19:01:36+00:00",
     "summary": "Chicago Fire FC Match Against Inter Miami CF Rescheduled Chicago Fire"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Luis Suárez’s future at Inter Miami: What is holding up his contract renewal for 2027? - Pasión Fútbol",
     "published": "2026-12-23T18:39:00+00:00",
     "summary": "Luis Suárez’s future at Inter Miami: What is holding up his contract renewal for 2027? Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "The Messi effect: MLS Cup faces an audience challenge after Inter Miami’s playoff elimination - Pasión Fútbol",
     "published": "2026-12-23T18:32:00+00:00",
     "summary": "The Messi effect: MLS Cup faces an audience challenge after Inter Miami’s playoff elimination Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami vs Montréal - beIN SPORTS",
     "published": "2026-12-23T17:57:11+00:00",
     "summary": "Inter Miami vs Montréal beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Al Nassr lift 2026 Saudi Super Cup: How many titles has Cristiano Ronaldo won this year compared to Lionel ... - Bolavip US",
     "published": "2026-12-23T17:56:56+00:00",
     "summary": "Al Nassr lift 2026 Saudi Super Cup: How many titles has Cristiano Ronaldo won this year compared to Lionel ... Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "How do Cristiano Ronaldo’s Al-Nassr titles compare to Lionel Messi with Inter Miami after 2026 Saudi Super ... - World Soccer Talk",
     "published": "2026-12-23T17:55:04+00:00",
     "summary": "How do Cristiano Ronaldo’s Al-Nassr titles compare to Lionel Messi with Inter Miami after 2026 Saudi Super ... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "\"See you soon\": Messi's cryptic hint sparks speculation in Spain - Goal.com",
     "published": "2026-12-23T17:17:16+00:00",
     "summary": "\"See you soon\": Messi's cryptic hint sparks speculation in Spain Goal.com"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Can you name all 28 players who have played alongside both Messi & Ronaldo? - AllFootball",
     "published": "2026-12-23T17:13:24+00:00",
     "summary": "Can you name all 28 players who have played alongside both Messi & Ronaldo? AllFootball"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija skies for big slam dunk - ESPN",
     "published": "2026-12-24T03:13:22+00:00",
     "summary": "Deni Avdija skies for big slam dunk ESPN"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-24T00:03:37+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Portland Trail Blazers @ Boston Celtics Odds - FanDuel Sportsbook",
     "published": "2026-12-23T09:25:04+00:00",
     "summary": "Portland Trail Blazers @ Boston Celtics Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "'His worst game of the season': Portland concerned over Avdija - The Jerusalem Post",
     "published": "2026-12-23T07:24:04+00:00",
     "summary": "'His worst game of the season': Portland concerned over Avdija The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "ESPN ranks Deni Avdija among the NBA’s most underpaid players - Ynetnews",
     "published": "2026-12-23T05:37:19+00:00",
     "summary": "ESPN ranks Deni Avdija among the NBA’s most underpaid players Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-23T03:15:52+00:00",
     "summary": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Trail Blazers Outlook: Finding Balance with Ja Morant and Deni Avdija + Trade Season Beckons - Central Oregon Daily",
     "published": "2026-12-23T00:31:43+00:00",
     "summary": "Trail Blazers Outlook: Finding Balance with Ja Morant and Deni Avdija + Trade Season Beckons Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - kens5.com",
     "published": "2026-12-22T22:13:39+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles kens5.com"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - firstcoastnews.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles firstcoastnews.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - localmemphis.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles localmemphis.com"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija Remains a Huge Value in the NBA - Blazer's Edge",
     "published": "2026-12-22T18:45:36+00:00",
     "summary": "Deni Avdija Remains a Huge Value in the NBA Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers - AOL.co.uk",
     "published": "2026-12-22T17:22:24+00:00",
     "summary": "3 Nets takeaways from 112-95 win over Deni Avdija, Trail Blazers AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Nets' Ben Saraf: Summoned by Brooklyn - CBS Sports",
     "published": "2026-12-22T15:46:35+00:00",
     "summary": "Nets' Ben Saraf: Summoned by Brooklyn CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Ben Saraf News: Summoned by Brooklyn - RotoWire",
     "published": "2026-12-22T15:46:35+00:00",
     "summary": "Ben Saraf News: Summoned by Brooklyn RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija inefficient in loss Monday - FantasyPros",
     "published": "2026-12-22T14:58:48+00:00",
     "summary": "Deni Avdija inefficient in loss Monday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day - AOL.com",
     "published": "2026-12-22T14:25:59+00:00",
     "summary": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day - AOL.co.uk",
     "published": "2026-12-22T14:25:59+00:00",
     "summary": "Nets Recall Drake Powell and Ben Saraf From G League on Same Day AOL.co.uk"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Ben Saraf finding balance between aggressiveness and control on Long Island - NetsDaily",
     "published": "2026-12-22T13:21:55+00:00",
     "summary": "Ben Saraf finding balance between aggressiveness and control on Long Island NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers' Deni Avdija: Poor outing in defeat - CBS Sports",
     "published": "2026-12-22T12:09:31+00:00",
     "summary": "Trail Blazers' Deni Avdija: Poor outing in defeat CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija News: Poor outing in defeat - RotoWire",
     "published": "2026-12-22T12:09:31+00:00",
     "summary": "Deni Avdija News: Poor outing in defeat RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "The Trail Blazers’ Problem With Deni Avdija’s Performances - Last Word On Sports",
     "published": "2026-12-22T11:00:36+00:00",
     "summary": "The Trail Blazers’ Problem With Deni Avdija’s Performances Last Word On Sports"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "How Deni Avdija turned Brooklyn into an Israeli home court - Ynetnews",
     "published": "2026-12-22T07:49:24+00:00",
     "summary": "How Deni Avdija turned Brooklyn into an Israeli home court Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija ascends for the slam! - NBA.com",
     "published": "2026-12-22T04:32:37+00:00",
     "summary": "Deni Avdija ascends for the slam! NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers - Nets Wire",
     "published": "2026-12-22T03:34:00+00:00",
     "summary": "Nets player grades after 112-95 win over Deni Avdija, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija rises up and throws it down, 12/21/2026 - Yahoo Sports",
     "published": "2026-12-22T03:11:21+00:00",
     "summary": "Deni Avdija rises up and throws it down, 12/21/2026 Yahoo Sports"
    }
   ]
  }
 ]
}
</input>