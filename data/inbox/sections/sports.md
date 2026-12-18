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
  "away": "Orlando Magic",
  "kickoff_utc": "2026-12-19T00:30:00.000Z"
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
   "yesterday": [],
   "today": [
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-18T17:30:00Z",
     "home": "Frosinone",
     "away": "Lazio",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-18T19:00:00Z",
     "home": "Telstar",
     "away": "Willem II",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-18T19:30:00Z",
     "home": "Bayern",
     "away": "Bremen",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-18T19:45:00Z",
     "home": "Lecce",
     "away": "Inter",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-18T20:00:00Z",
     "home": "West Brom",
     "away": "Sheffield Utd",
     "status": "SCHEDULED",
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
     "team": "Leverkusen",
     "played": 13,
     "pts": 28,
     "gd": 13
    },
    {
     "pos": 3,
     "team": "Freiburg",
     "played": 13,
     "pts": 27,
     "gd": 14
    },
    {
     "pos": 4,
     "team": "Bayern",
     "played": 13,
     "pts": 26,
     "gd": 19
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
     "played": 15,
     "pts": 39,
     "gd": 21
    },
    {
     "pos": 2,
     "team": "Inter",
     "played": 15,
     "pts": 34,
     "gd": 19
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
     "played": 15,
     "pts": 27,
     "gd": 9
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
     }
    ]
   }
  }
 },
 "nba_data": {
  "games_last_night": [
   {
    "home": "Indiana Pacers",
    "away": "Portland Trail Blazers",
    "score": "100-108",
    "status": "Final"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Dallas Mavericks",
    "score": "111-108",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Atlanta Hawks",
    "score": "79-70",
    "status": "3rd Qtr"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-19T00:00:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
   },
   {
    "home": "Washington Wizards",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-19T00:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-19T00:30:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-19T00:30:00Z"
   },
   {
    "home": "Detroit Pistons",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-19T00:30:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-19T00:00:00Z"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Sacramento Kings",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
   },
   {
    "home": "San Antonio Spurs",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-19T01:00:00Z"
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
     "title": "Vrancken's Hearts keep believing to secure landmark win",
     "published": "2026-12-17T23:14:55+00:00",
     "summary": "Wouter Vrancken lavishes praise on his Hearts players for their belief as they secure a Conference League play-off tie in February."
    },
    {
     "ref": "bbc_football#1",
     "title": "Vrancken's side keep believing to secure landmark win",
     "published": "2026-12-17T23:14:55+00:00",
     "summary": "Wouter Vrancken lavishes praise on his Hearts players for their belief as they secure a Conference League play-off tie in February."
    },
    {
     "ref": "bbc_football#2",
     "title": "Netflix wins US rights for 2030 & 2034 World Cups",
     "published": "2026-12-17T23:09:32+00:00",
     "summary": "Netflix wins the rights to show the 2030 and 2034 men's World Cups in the United States."
    },
    {
     "ref": "bbc_football#3",
     "title": "Man City to face Everton, Liverpool land Palace in EFL Cup semis",
     "published": "2026-12-17T22:30:26+00:00",
     "summary": "Holders Manchester City will face Everton in the semi-finals of the Carabao Cup, with Liverpool taking on Crystal Palace."
    },
    {
     "ref": "bbc_football#4",
     "title": "Former Spartans manager charged over alleged sexual offences",
     "published": "2026-12-17T21:29:23+00:00",
     "summary": "Dougie Samuel left his role at Edinburgh-based club Spartans in September following \"allegations of misconduct\"."
    },
    {
     "ref": "bbc_football#5",
     "title": "Man Utd target defender Simakan - Friday's gossip",
     "published": "2026-12-17T21:24:52+00:00",
     "summary": "Manchester United target defender Mohamed Simakan, but are likely to miss out on Jean-Philippe Mateta, while Juventus are also keen on Mateta, and Mateo Kovacic is on AC Milan's radar."
    },
    {
     "ref": "bbc_football#6",
     "title": "Two men charged as Spurs' Udogie allegedly threatened with gun",
     "published": "2026-12-17T19:24:16+00:00",
     "summary": "A football agent is one of two men to be charged by police after Tottenham defender Destiny Udogie is allegedly threatened with an imitation gun."
    },
    {
     "ref": "bbc_football#7",
     "title": "Sutton's predictions v Mr Blobby & The Wild Things",
     "published": "2026-12-17T17:35:39+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on Mr Blobby and rock band The Wild Things, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#8",
     "title": "Football Daily",
     "published": "2026-12-17T16:37:00+00:00",
     "summary": "This window could be chaotic. Miguel Delaney & Tom Allnutt join Rick & Lloyd to explain."
    },
    {
     "ref": "bbc_football#9",
     "title": "Fan protests, relegation fears - Lazio are Serie A's surprise leaders",
     "published": "2026-12-17T16:29:22+00:00",
     "summary": "With fans boycotting their home matches and the team suffering a humiliating cup exit, Lazio were a team in crisis. Now they are top of Serie A and aiming for their first title since 2000."
    },
    {
     "ref": "bbc_football#10",
     "title": "Ex-England star Ince charged with assaulting police officer",
     "published": "2026-12-17T15:31:35+00:00",
     "summary": "The ex-Manchester United and Liverpool star was allegedly seen driving above the speed limit."
    },
    {
     "ref": "bbc_football#11",
     "title": "Edwards in Norwich frame as Canaries assess options",
     "published": "2026-12-17T14:54:53+00:00",
     "summary": "Former Wolves boss Rob Edwards is an option to become interim Norwich City head coach following Philippe Clement's cancer diagnosis."
    },
    {
     "ref": "bbc_football#12",
     "title": "Rangers' Neil out for two months after operation",
     "published": "2026-12-17T14:20:42+00:00",
     "summary": "Rangers vice-captain Dan Neil faces around eight weeks after having an operation on a broken collarbone."
    },
    {
     "ref": "bbc_football#13",
     "title": "Rangers' Neil out for two months after collarbone operation",
     "published": "2026-12-17T14:20:42+00:00",
     "summary": "Rangers vice-captain Dan Neil faces around eight weeks after having an operation on a broken collarbone."
    },
    {
     "ref": "bbc_football#14",
     "title": "England's World Cup group stage TV picks revealed",
     "published": "2026-12-17T13:00:10+00:00",
     "summary": "The BBC will show England's final two group-stage matches at next summer's Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#15",
     "title": "England's World Cup group stage TV picks revealed",
     "published": "2026-12-17T13:00:10+00:00",
     "summary": "The BBC will show England's final two group-stage matches at next summer's Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#16",
     "title": "Euro Leagues",
     "published": "2026-12-17T12:56:00+00:00",
     "summary": "The first red card of Scott McTominay’s career - plus can Lazio stay on top in Serie A?"
    },
    {
     "ref": "bbc_football#17",
     "title": "Ipswich boss O'Neil's future uncertain before Brighton match",
     "published": "2026-12-17T12:50:33+00:00",
     "summary": "Sources tell BBC Sport that Ipswich Town boss Gary O'Neil's future is under substantial scrutiny heading into the weekend."
    },
    {
     "ref": "bbc_football#18",
     "title": "Fletcher has 'lot of potential' despite lack of Man Utd minutes",
     "published": "2026-12-17T12:03:43+00:00",
     "summary": "Tyler Fletcher has potential but must keep pushing to impress new manager Mauricio Pochettino after a frustrating few months since travelling with Scotland to the World Cup, Manchester United Under-21 coach Adam Lawrence has stated."
    },
    {
     "ref": "bbc_football#19",
     "title": "Fletcher has 'lot of potential' despite lack of Man Utd minutes",
     "published": "2026-12-17T12:03:43+00:00",
     "summary": "Tyler Fletcher has potential but must keep pushing to impress new manager Mauricio Pochettino after a frustrating few months since travelling with Scotland to the World Cup, Manchester United Under-21 coach Adam Lawrence has stated."
    },
    {
     "ref": "bbc_football#20",
     "title": "Russo scores hat-trick as Arsenal thrash Inter",
     "published": "2026-12-17T11:53:02+00:00",
     "summary": "Alessia Russo scores a hat-trick as Arsenal thrash Inter Milan in Italy - but they still have to settle for a place in the Women's Champions League knockout play-offs."
    },
    {
     "ref": "bbc_football#21",
     "title": "Belgian FA considers legal action against Fifa over Balogun",
     "published": "2026-12-17T11:05:43+00:00",
     "summary": "The Belgian FA says it will \"seek external legal expertise\" after failing to receive answers over the suspended ban for US striker Folarin Balogun at the World Cup."
    },
    {
     "ref": "bbc_football#22",
     "title": "Earps saves five penalties in London City shootout win",
     "published": "2026-12-17T10:06:15+00:00",
     "summary": "Former England goalkeeper Mary Earps saves five penalties in a shootout to help London City Lionesses beat Bristol City in the Women's Players Cup."
    },
    {
     "ref": "bbc_football#23",
     "title": "Earps saves five penalties in London City shootout win",
     "published": "2026-12-17T10:06:15+00:00",
     "summary": "Former England goalkeeper Mary Earps saves five penalties in a shootout to help London City Lionesses beat Bristol City in the Women's Players Cup."
    },
    {
     "ref": "bbc_football#24",
     "title": "Man City put three past Austria Vienna but miss out on top four",
     "published": "2026-12-17T10:02:11+00:00",
     "summary": "Manchester City beat Austria Vienna 3-0 in their final fixture of the league phase, but results elsewhere mean they fail to reach the Champions League quarter-finals automatically, instead now facing a two-legged play-off to reach the last eight."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi has 'two or three years' left as Cristiano Ronaldo rivalry drives 'two animals' - The National",
     "published": "2026-12-18T03:14:27+00:00",
     "summary": "Lionel Messi has 'two or three years' left as Cristiano Ronaldo rivalry drives 'two animals' The National"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T02:48:02+00:00",
     "summary": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Inter Miami’s Lionel Messi wins historic third Landon Donovan MLS MVP award - MLSsoccer.com",
     "published": "2026-12-18T02:36:40+00:00",
     "summary": "Inter Miami’s Lionel Messi wins historic third Landon Donovan MLS MVP award MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:49:44+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Inter Miami CF (DANTE) v Whitecaps FC (GRIMACE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:25:40+00:00",
     "summary": "Inter Miami CF (DANTE) v Whitecaps FC (GRIMACE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:25:40+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups - Sofascore",
     "published": "2026-12-18T00:32:00+00:00",
     "summary": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Whitecaps FC (GRIMACE) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T23:51:01+00:00",
     "summary": "Whitecaps FC (GRIMACE) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T21:36:21+00:00",
     "summary": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Columbus Crew's Brais Mendez talks matchup vs Messi, Inter Miami CF - USA Today",
     "published": "2026-12-17T21:19:40+00:00",
     "summary": "Columbus Crew's Brais Mendez talks matchup vs Messi, Inter Miami CF USA Today"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi makes MLS history with third consecutive MVP award - Soy Futbol",
     "published": "2026-12-17T20:08:40+00:00",
     "summary": "Lionel Messi makes MLS history with third consecutive MVP award Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "On Sale Now: Group Tickets for Inter Miami CF 2027 Sprint Season - Inter Miami CF",
     "published": "2026-12-17T20:06:42+00:00",
     "summary": "On Sale Now: Group Tickets for Inter Miami CF 2027 Sprint Season Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Thomas Müller leads Vancouver Whitecaps back to MLS Cup - Soy Futbol",
     "published": "2026-12-17T20:02:36+00:00",
     "summary": "Thomas Müller leads Vancouver Whitecaps back to MLS Cup Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T19:52:30+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Season in Review: Your 2026 Inter Miami CF Team - Inter Miami CF",
     "published": "2026-12-17T19:24:36+00:00",
     "summary": "Season in Review: Your 2026 Inter Miami CF Team Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF Academy Product Lesther García Joins Real Club Deportivo España - Inter Miami CF",
     "published": "2026-12-17T18:11:40+00:00",
     "summary": "Inter Miami CF Academy Product Lesther García Joins Real Club Deportivo España Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Crew on Messi, Inter Miami matchup: 'Job's not done' - USA Today",
     "published": "2026-12-17T16:54:02+00:00",
     "summary": "Crew on Messi, Inter Miami matchup: 'Job's not done' USA Today"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami CF Teams Up with Baptist Health for a Special Holiday Celebration for Pediatric Cancer Patients - Inter Miami CF",
     "published": "2026-12-17T16:06:24+00:00",
     "summary": "Inter Miami CF Teams Up with Baptist Health for a Special Holiday Celebration for Pediatric Cancer Patients Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season, Major League Soccer - Forza Football",
     "published": "2026-12-17T15:16:56+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season, Major League Soccer Forza Football"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season, Major League Soccer - Forza Football",
     "published": "2026-12-17T15:16:54+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season, Major League Soccer Forza Football"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:46:05+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:41:20+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:41:02+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season - Yahoo Sports",
     "published": "2026-12-17T14:40:59+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - Yahoo Sports",
     "published": "2026-12-17T14:40:41+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season Yahoo Sports"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 - USA Today",
     "published": "2026-12-18T03:22:36+00:00",
     "summary": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Trail Blazers open road trip with win in Indiana, 108-100 - KATU",
     "published": "2026-12-18T03:11:29+00:00",
     "summary": "Trail Blazers open road trip with win in Indiana, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T03:10:48+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "The Portland Trail Blazers held firm down the stretch against Indiana. - NBA.com",
     "published": "2026-12-18T03:06:16+00:00",
     "summary": "The Portland Trail Blazers held firm down the stretch against Indiana. NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Game Highlights: Portland Trail Blazers 108, Indiana Pacers 100 | Dec. 17, 2026 - NBA.com",
     "published": "2026-12-18T03:04:24+00:00",
     "summary": "Game Highlights: Portland Trail Blazers 108, Indiana Pacers 100 | Dec. 17, 2026 NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 - KATU",
     "published": "2026-12-18T03:01:46+00:00",
     "summary": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-18T02:55:18+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija with the flush, 12/17/2026 - Yahoo Sports",
     "published": "2026-12-18T02:42:13+00:00",
     "summary": "Deni Avdija with the flush, 12/17/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "INDIANA PACERS AND PORTLAND TRAIL BLAZERS TO PLAY TWO PRESEASON GAMES IN MACAO IN OCTOBER - Taiwan News",
     "published": "2026-12-18T02:08:00+00:00",
     "summary": "INDIANA PACERS AND PORTLAND TRAIL BLAZERS TO PLAY TWO PRESEASON GAMES IN MACAO IN OCTOBER Taiwan News"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "See photos of the Indiana Pacers game against the Portland Trail Blazers - IndyStar",
     "published": "2026-12-18T01:19:00+00:00",
     "summary": "See photos of the Indiana Pacers game against the Portland Trail Blazers IndyStar"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "December 17, 2026: Indiana vs Portland: Total Rebounds Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-17T23:54:34+00:00",
     "summary": "December 17, 2026: Indiana vs Portland: Total Rebounds Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "December 17, 2026: Indiana vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-17T23:24:24+00:00",
     "summary": "December 17, 2026: Indiana vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Inside The Game: Postgame Blueprint - NBA.com",
     "published": "2026-12-17T21:54:25+00:00",
     "summary": "Inside The Game: Postgame Blueprint NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "3 Trade Targets Who Won't Break the Bank for the Blazers - Yahoo Sports",
     "published": "2026-12-17T17:00:05+00:00",
     "summary": "3 Trade Targets Who Won't Break the Bank for the Blazers Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Trail Blazers vs. Pacers Prediction, Odds and Best NBA Prop Bets for Thursday, Dec. 17 - Sports Illustrated",
     "published": "2026-12-17T15:20:00+00:00",
     "summary": "Trail Blazers vs. Pacers Prediction, Odds and Best NBA Prop Bets for Thursday, Dec. 17 Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija gets the basket plus the foul - ESPN",
     "published": "2026-12-17T15:09:06+00:00",
     "summary": "Deni Avdija gets the basket plus the foul ESPN"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Best NBA Prop Bets Today (Predictions for Cooper Flagg, Deni Avdija, Dyson Daniels on Thursday) - Sports Illustrated",
     "published": "2026-12-17T15:03:34+00:00",
     "summary": "Best NBA Prop Bets Today (Predictions for Cooper Flagg, Deni Avdija, Dyson Daniels on Thursday) Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Blazers Kick Off Road Trip vs. Tyrese Haliburton, Red-Hot Pacers - Sports Illustrated",
     "published": "2026-12-17T14:00:00+00:00",
     "summary": "Blazers Kick Off Road Trip vs. Tyrese Haliburton, Red-Hot Pacers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Wembanyama takes control in 4th quarter as Spurs rally past Cavaliers - PressReader",
     "published": "2026-12-17T13:13:37+00:00",
     "summary": "Wembanyama takes control in 4th quarter as Spurs rally past Cavaliers PressReader"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers vs. Pacers Injury Report – Dec. 17 - Rip City Radio 620 Portland",
     "published": "2026-12-17T09:24:02+00:00",
     "summary": "Trail Blazers vs. Pacers Injury Report – Dec. 17 Rip City Radio 620 Portland"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija scores team-high 25 points vs. DEN - NBC Sports",
     "published": "2026-12-17T07:15:47+00:00",
     "summary": "Deni Avdija scores team-high 25 points vs. DEN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija Prop Picks & Prediction - 12/17/26 - Picks and Parlays",
     "published": "2026-12-17T06:52:00+00:00",
     "summary": "Deni Avdija Prop Picks & Prediction - 12/17/26 Picks and Parlays"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Portland Trail Blazers at Denver Nuggets - NBA Game Summary - Nov 02, 2026 - USA Today",
     "published": "2026-12-17T05:45:37+00:00",
     "summary": "Portland Trail Blazers at Denver Nuggets - NBA Game Summary - Nov 02, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Portland vs Indiana: Points - Coinbase",
     "published": "2026-12-17T05:10:00+00:00",
     "summary": "Portland vs Indiana: Points Coinbase"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-17T02:43:59+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    }
   ]
  }
 ]
}
</input>