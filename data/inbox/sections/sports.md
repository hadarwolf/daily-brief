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
  "home": "Sacramento Kings",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-31T23:00:00.000Z"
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
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Crystal Palace",
     "away": "Bournemouth",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Man United",
     "away": "Sunderland",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Fulham",
     "away": "Arsenal",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Coventry City",
     "away": "Brentford",
     "status": "FINISHED",
     "score": "1-3"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T19:30:00Z",
     "home": "Newcastle",
     "away": "Nottingham",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Aston Villa",
     "away": "Liverpool",
     "status": "FINISHED",
     "score": "2-5"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Estoril Praia",
     "away": "Alverca",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-30T20:15:00Z",
     "home": "Ipswich Town",
     "away": "Chelsea",
     "status": "FINISHED",
     "score": "0-4"
    }
   ],
   "today": [],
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
    "home": "Detroit Pistons",
    "away": "New Orleans Pelicans",
    "score": "115-97",
    "status": "Final"
   },
   {
    "home": "Toronto Raptors",
    "away": "Washington Wizards",
    "score": "113-100",
    "status": "Final"
   },
   {
    "home": "Chicago Bulls",
    "away": "Boston Celtics",
    "score": "100-115",
    "status": "Final"
   },
   {
    "home": "Phoenix Suns",
    "away": "Philadelphia 76ers",
    "score": "123-117",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "New York Knicks",
    "score": "111-115",
    "status": "Final"
   },
   {
    "home": "Golden State Warriors",
    "away": "Houston Rockets",
    "score": "106-105",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-31T18:00:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Milwaukee Bucks",
    "score": null,
    "status": "2026-12-31T20:00:00Z"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "LA Clippers",
    "score": null,
    "status": "2026-12-31T20:00:00Z"
   },
   {
    "home": "Indiana Pacers",
    "away": "Orlando Magic",
    "score": null,
    "status": "2026-12-31T20:00:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-31T21:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-31T23:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Los Angeles Lakers",
    "score": null,
    "status": "2027-01-01T01:00:00Z"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Miami Heat",
    "score": null,
    "status": "2027-01-01T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "New York Knicks",
    "score": null,
    "status": "2027-01-01T02:00:00Z"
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
     "title": "Maguire penalty award at Arsenal was incorrect - panel",
     "published": "2026-12-31T10:02:13+00:00",
     "summary": "Manchester United should not have been awarded a penalty in their 3-2 defeat at Arsenal on 2 December, the Premier League's Key Match Incidents Panel rules."
    },
    {
     "ref": "bbc_football#1",
     "title": "Oxford appoint Appleton as interim head coach",
     "published": "2026-12-31T09:37:39+00:00",
     "summary": "Oxford United appoint former boss Michael Appleton as their interim head coach."
    },
    {
     "ref": "bbc_football#2",
     "title": "Hibs' Elding linked with Bologna - gossip",
     "published": "2026-12-31T09:18:11+00:00",
     "summary": "Hibs forward linked with Italian club as Scottish Premiership clubs agree new TV deal."
    },
    {
     "ref": "bbc_football#3",
     "title": "Transfer sagas and wonder kids - young players to watch in 2027",
     "published": "2026-12-31T08:05:56+00:00",
     "summary": "From wonder kids to transfer sagas, BBC Sport takes a look at the young players to keep an eye on in 2027."
    },
    {
     "ref": "bbc_football#4",
     "title": "Mexico, Madrid and Macclesfield - BBC Sport's 2026 football highlights",
     "published": "2026-12-31T07:56:20+00:00",
     "summary": "What a year of football 2026 has been. We have asked BBC pundits for their highlights of the past 12 months."
    },
    {
     "ref": "bbc_football#5",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-31T06:29:03+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#6",
     "title": "A sliding doors moment - so will the real Liverpool now stand up?",
     "published": "2026-12-31T00:58:09+00:00",
     "summary": "Tyrone Mings' red card helps Liverpool to an improbable 5-2 comeback win at Aston Villa - but concerns remain over their persistent flaws."
    },
    {
     "ref": "bbc_football#7",
     "title": "Who has made Troy's Premier League team of the week?",
     "published": "2026-12-31T00:09:06+00:00",
     "summary": "After every round of Premier League matches this season, Troy Deeney gives us his team of the week. Do you agree with his choices?"
    },
    {
     "ref": "bbc_football#8",
     "title": "Why Man Utd's January agenda hangs on Rashford's future",
     "published": "2026-12-31T00:08:49+00:00",
     "summary": "Marcus Rashford's recent form has changed the mood around him - and whether he stays at Manchester United will dictate their January strategy."
    },
    {
     "ref": "bbc_football#9",
     "title": "Coventry can't afford defensive errors - Warnock",
     "published": "2026-12-31T00:08:36+00:00",
     "summary": "Match of the Day pundit Stephen Warnock highlights \"error after error\" in the Coventry City defence as Frank Lampard's side suffer a 3-1 home defeat to Brentford in the Premier League."
    },
    {
     "ref": "bbc_football#10",
     "title": "Goalkeeper howler or referee being unclear - unpicking Dundee's bizarre red card",
     "published": "2026-12-31T00:06:24+00:00",
     "summary": "Dundee goalkeeper Owen Goodman was sent off in bizarre circumstances at Ibrox on Wednesday, but was he a victim of miscommunication?"
    },
    {
     "ref": "bbc_football#11",
     "title": "Goalkeeper howler or referee being unclear - unpicking Dundee's bizarre red card",
     "published": "2026-12-31T00:06:24+00:00",
     "summary": "Dundee goalkeeper Owen Goodman was sent off in bizarre circumstances at Ibrox on Wednesday, but was he a victim of miscommunication?"
    },
    {
     "ref": "bbc_football#12",
     "title": "How Alisson and Nyoni inspired Liverpool's comeback win over Villa",
     "published": "2026-12-30T23:59:26+00:00",
     "summary": "Match of the Day pundits Joe Hart and Stephen Warnock praise Alisson's \"never give up\" mentality and Trey Nyoni's ability to \"learn on the job\" as the duo inspire Liverpool to come from two goals down to beat Aston Villa 5-2 at Villa Park in the Premier League."
    },
    {
     "ref": "bbc_football#13",
     "title": "Arsenal top, Spurs 15th again - how a 2026 Premier League table would look",
     "published": "2026-12-30T23:56:42+00:00",
     "summary": "The Premier League is done for 2026 - but what would a league table for the calendar year look like?"
    },
    {
     "ref": "bbc_football#14",
     "title": "Man Utd starting to play like a Pochettino team - Hart",
     "published": "2026-12-30T23:56:18+00:00",
     "summary": "Match of the Day pundit Joe Hart believes Manchester United are starting to implement Mauricio Pochettino's style of play, highlighting their running and pressing in the 2-0 win over Sunderland at Old Trafford."
    },
    {
     "ref": "bbc_football#15",
     "title": "How Arsenal keep finding different ways to win",
     "published": "2026-12-30T23:55:58+00:00",
     "summary": "Match of the Day pundit Stephen Warnock breaks down how Arsenal keep finding different ways to win in the Premier League, including in their 2-1 victory over Fulham at Craven Cottage."
    },
    {
     "ref": "bbc_football#16",
     "title": "'He's a player I love' - Arteta rules out Lewis-Skelly move",
     "published": "2026-12-30T23:45:38+00:00",
     "summary": "Mikel Arteta says leaving Myles Lewis-Skelly out of the Arsenal matchday squad has been \"extremely painful\" - but he is still a player he \"loves\"."
    },
    {
     "ref": "bbc_football#17",
     "title": "'I don't agree' - VAR frustrates Emery after Mings red card",
     "published": "2026-12-30T23:32:50+00:00",
     "summary": "Aston Villa manager Unai Emery bemoans the role of VAR after Tyrone Mings is sent off in the first half of their 5-2 defeat to Liverpool in the Premier League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Man Utd beat Sunderland for back-to-back wins",
     "published": "2026-12-30T23:23:00+00:00",
     "summary": "Arsenal go six points clear & Liverpool produce stunning comeback"
    },
    {
     "ref": "bbc_football#19",
     "title": "Picked ahead of Welbeck and Estevao - who is Chelsea teenager Ezenwata?",
     "published": "2026-12-30T23:21:24+00:00",
     "summary": "With Joao Pedro only fit enough for the bench against Ipswich, who is Chizaram Ezenwata, the 18-year-old Chelsea boss Xabi Alonso turned to?"
    },
    {
     "ref": "bbc_football#20",
     "title": "'I was furious' - Jaissle criticises fourth official over throw-in decision",
     "published": "2026-12-30T23:15:21+00:00",
     "summary": "Newcastle United head coach Matthias Jaissle believes the fourth official made the \"wrong\" decision not to award his side a throw-in, with play continuing before Dan Burn was sent off for a high challenge on Nottingham Forest's Ryan Yates in the third minute of added time."
    },
    {
     "ref": "bbc_football#21",
     "title": "Liverpool score five as they fight back to beat 10-man Villa",
     "published": "2026-12-30T23:10:31+00:00",
     "summary": "Liverpool come from 2-0 down to beat Aston Villa 5-2 after Tyrone Mings is sent off in the first half."
    },
    {
     "ref": "bbc_football#22",
     "title": "'I'm so happy' - Pochettino praises Man Utd after Sunderland win",
     "published": "2026-12-30T23:08:07+00:00",
     "summary": "Mauricio Pochettino expresses his happiness at Manchester United completing back-to-back wins in the Premier League, following a 2-0 victory over Sunderland in the Premier League."
    },
    {
     "ref": "bbc_football#23",
     "title": "VAR is being ruined by the 'human' element - Lampard",
     "published": "2026-12-30T22:54:06+00:00",
     "summary": "Coventry City manager Frank Lampard criticises the decision to award Brentford a penalty for a grab by Matt Grimes on Kevin Schade, arguing that VAR \"could be a good thing\" but that \"the human side of it isn't working correctly,\" as his side are beaten 3-1 at home in the Premier League."
    },
    {
     "ref": "bbc_football#24",
     "title": "Nottingham Forest fight back to snatch draw against Newcastle",
     "published": "2026-12-30T22:42:19+00:00",
     "summary": "Nottingham Forest come from 2-0 behind to draw with Newcastle United in a four-goal thriller at St James' Park."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "AD takes over Green's locker; Warriors expect Saturday debut, sources say",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "The Warriors expect Anthony Davis to debut Saturday against the Nets, team sources told ESPN, and Stephen Curry could also return from a knee injury."
    },
    {
     "ref": "espn_nba#1",
     "title": "'Disrespected': Knicks coach Brown restrained by team after ejection",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "Knicks coach Mike Brown was ejected with 6:55 left in the third quarter of New York's 115-111 victory over the Jazz on Wednesday night after arguing a non-call."
    },
    {
     "ref": "espn_nba#2",
     "title": "Jaylen Brown rues Sixers' tame response to Booker's hard foul on Edgecombe",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "Jaylen Brown took issue with Suns guard Devin Booker's hard foul on VJ Edgecombe, saying the Sixers failed to respond more forcefully."
    },
    {
     "ref": "espn_nba#3",
     "title": "Celtics breeze past Bulls to cap second undefeated month in franchise history",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "The Celtics capped a perfect December (12-0) by defeating the Bulls 115-100 on Wednesday night."
    },
    {
     "ref": "espn_nba#4",
     "title": "Pistons center Duren returns vs. Pelicans after 6-game absence",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "Pistons center Jalen Duren returned from a six-game absence to play 16 minutes in Wednesday night's 115-97 win over the New Orleans Pelicans."
    },
    {
     "ref": "espn_nba#5",
     "title": "Rockets' Durant, VanVleet sit out Wednesday's loss to Warriors",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "The Rockets ruled out Kevin Durant (rest) and Fred VanVleet (right knee injury management) didn't play in Wednesday's loss to the Warriors."
    },
    {
     "ref": "espn_nba#6",
     "title": "Beasley, awaiting sentencing in sports betting case, sued over unpaid debt",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "Former NBA player Malik Beasley, who is awaiting sentencing next year after pleading guilty to wire fraud conspiracy, has been sued by a sports finance company over an unpaid debt."
    },
    {
     "ref": "espn_nba#7",
     "title": "Feds: Ex-NBA player Jones sought to replace Billups as 'face' of poker scheme",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "Damon Jones offered to replace Chauncey Billups as the celebrity \"face\" to lure wealthy players to rigged poker games, according to a federal sentencing memo."
    },
    {
     "ref": "espn_nba#8",
     "title": "👀 AD-Draymond blockbuster trade sends sports world into frenzy",
     "published": "2026-12-31T07:27:00+00:00",
     "summary": "The NBA wasn't done delivering surprises in 2026, and its latest blockbuster trade had athletes buzzing."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA season reset: Everything you've missed, plus awards, lottery and standings",
     "published": "2026-12-31T07:11:15+00:00",
     "summary": "Our experts catch you up on everything you missed in the first two months of the season, as well as All-Star projections, award races and the final projected standings."
    },
    {
     "ref": "espn_nba#10",
     "title": "Points rankings: Where Anthony Davis lands after the trade",
     "published": "2026-12-30T23:34:50+00:00",
     "summary": "Updated fantasy basketball rankings for points leagues following Tuesday's Anthony Davis trade to Golden State."
    },
    {
     "ref": "espn_nba#11",
     "title": "Fantasy basketball Category and Roto rankings: Where Davis, Sarr, Dybantsa land",
     "published": "2026-12-30T23:34:50+00:00",
     "summary": "Updated fantasy basketball rankings for H2H category and roto leagues following the latest NBA moves."
    },
    {
     "ref": "espn_nba#12",
     "title": "NBA Power Rankings: Where all 30 teams stand entering 2027",
     "published": "2026-12-30T21:31:57+00:00",
     "summary": "As the dust settles on the AD-Draymond Green blockbuster trade, here's where all 30 teams stack up this week."
    },
    {
     "ref": "espn_nba#13",
     "title": "'SpongeBo?': Kings mistakenly give away misspelled merch to fans, issues apology",
     "published": "2026-12-30T18:16:25+00:00",
     "summary": "The Kings will issue correctly spelled merch of the giveaway to fans."
    },
    {
     "ref": "espn_nba#14",
     "title": "Warriors-Wizards trade grades: Why one team gets the edge ... barely",
     "published": "2026-12-30T15:54:08+00:00",
     "summary": "Breaking down the stunning blockbuster that sent Davis to the Warriors for Green, Kristaps Porzingis, Moses Moody and a 2032 first rounder."
    },
    {
     "ref": "espn_nba#15",
     "title": "The Warriors just went all-in for another title: Why they traded for AD",
     "published": "2026-12-30T15:54:08+00:00",
     "summary": "Davis is headed to Golden State and Green is going to Washington. Are the Warriors much improved?"
    },
    {
     "ref": "espn_nba#16",
     "title": "What's wrong with the Knicks? We answered seven questions on what could be next",
     "published": "2026-12-29T15:19:15+00:00",
     "summary": "The Knicks have started 16-16 and struggled on both ends of the court. Do they have any flexibility to improve before the trade deadline?"
    },
    {
     "ref": "espn_nba#17",
     "title": "Goodwill's guide to the MVP race: What coaches, execs are saying about eight players",
     "published": "2026-12-29T14:58:22+00:00",
     "summary": "Let's evaluate the NBA's MVP race, tiering eight stars based on where they stand heading into the new year. Are Luka and Wemby separating themselves?"
    },
    {
     "ref": "espn_nba#18",
     "title": "The biggest lesson from the Bucks' salary cap scandal",
     "published": "2026-12-29T14:41:53+00:00",
     "summary": "After years of increasing desperation in trying to keep Giannis Antetokounmpo in Milwaukee, the Bucks made one final promise they simply couldn't keep."
    },
    {
     "ref": "espn_nba#19",
     "title": "Two lost picks, a $15M fine and the GM suspended: Why NBA was hard on Bucks",
     "published": "2026-12-29T14:41:53+00:00",
     "summary": "How does this compare to Kawhi? Our insiders answer the biggest questions about Gary Trent Jr and the Bucks."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Pochettino: Man United still need signings despite easing relegation fears",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Mauricio Pochettino said Manchester United still need signings in the January transfer window despite ending the year with back-to-back wins."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Fernandes: Rashford 'always had joy, people misunderstand'",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Bruno Fernandes has said that Marcus Rashford \"always had joy\" amid his resurgence to goalscoring form."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Arteta after Lewis-Skelly chants: We 'need to go for form' in Arsenal squad",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Mikel Arteta has said that Myles Lewis-Skelly's continued absence from the Arsenal squad is related to \"form\" after Gunners fans sang the player's name during the 2-1 win at Fulham."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Chiesa supplies 'energy' for Liverpool's historic 5-goal comeback win at Villa",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Head coach Andoni Iraola has heaped praise on forward Federico Chiesa after his goal helped Liverpool come from 2-0 down at Aston Villa to win 5-2."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Alonso praises 'massive impact' of Rogers after goal in Chelsea rout",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Xabi Alonso has hailed the \"massive impact\" Morgan Rogers has made since his £117 million summer move from Aston Villa."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Santos GK Diógenes dies after boating accident that killed 3 others",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Fire and rescue services have recovered the body of Santos goalkeeper Diógenes, who went missing following a boating accident on Tuesday that also killed his mother and infant son."
    },
    {
     "ref": "espn_soccer#6",
     "title": "LA Galaxy axe GM Kuntz after external review of struggling MLS club",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "The LA Galaxy has announced the findings of a third-party audit of the club's soccer operations, with Will Kuntz exiting his role as general manager."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Inter Miami lands Elías Baez in $1.5M deal; Atlanta United gets Yannick Bright",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "Inter Miami signed Argentine defender Elías Baez from Atlanta United and sent midfielder Yannick Bright to Atlanta in a separate move."
    },
    {
     "ref": "espn_soccer#8",
     "title": "🧐 Vini Jr. to Barca? Why story isn't what it seems",
     "published": "2026-12-31T10:05:03+00:00",
     "summary": "One sensational transfer story in the Catalan press appears to claim that Vinícius Júnior has been offered to Real Madrid's bitter rivals, Barcelona. Surely it's too good to be true?"
    },
    {
     "ref": "espn_soccer#9",
     "title": "4 innovations to alter soccer's future: Set-piece focus, a movement equation, turning stats",
     "published": "2026-12-31T10:00:04+00:00",
     "summary": "More set-piece goal research? An equation to measure movement? The end of physical data? Here's what the future could hold, according to the latest Hudl conference."
    },
    {
     "ref": "espn_soccer#10",
     "title": "USMNT's 2026 in review: A World Cup at home, Pochettino departs, new wave arrives",
     "published": "2026-12-31T09:49:05+00:00",
     "summary": "A World Cup on home soil, a coaching change, and the arrival of a new generational talent: The USMNT had a lot to look back on in 2026."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Transfer rumors, news: Man United want Besiktas striker Vlahovic",
     "published": "2026-12-31T09:48:52+00:00",
     "summary": "Manchester United have ask about the availability of Besiktas striker Dusan Vlahovic. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#12",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2026-12-31T09:48:52+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#13",
     "title": "VAR review: Why was Newcastle's Burn sent off with two balls on the pitch?",
     "published": "2026-12-31T09:33:40+00:00",
     "summary": "Newcastle's Dan Burn was sent off for a serious foul play challenge on Nottingham Forest's Ryan Yates, but was the ball out of play?"
    },
    {
     "ref": "espn_soccer#14",
     "title": "Man United's January transfers: What do they need, and which players will leave?",
     "published": "2026-12-31T09:15:45+00:00",
     "summary": "Kobbie Mainoo to go? Sign Robert Lewandowski? With relegation still a risk, what do Man United need?"
    },
    {
     "ref": "espn_soccer#15",
     "title": "Five South American U21 stars who could transfer in January",
     "published": "2026-12-31T09:13:07+00:00",
     "summary": "South America continues to be a destination to find some of the world's best young talent and here are five U21 players who could be leaving the continent soon."
    },
    {
     "ref": "espn_soccer#16",
     "title": "ESPN ScoutCenter: Which midfielder should Chelsea sign to replace Fernández?",
     "published": "2026-12-31T09:13:07+00:00",
     "summary": "After Fernández's summer departure, Chelsea are looking for a new midfielder in January. What options are available, and who should the club target?"
    },
    {
     "ref": "espn_soccer#17",
     "title": "After a frustrating year, Man United finally have reason for hope in 2027",
     "published": "2026-12-31T09:11:18+00:00",
     "summary": "Manchester United's 2026 has been full of ups and downs, but their second straight Premier League win suggests the bumps in the road might be flattening out."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Liverpool's forgotten man Chiesa shows what they've been missing",
     "published": "2026-12-31T00:36:31+00:00",
     "summary": "Federico Chiesa has had precious few opportunities to shine at Liverpool, but he made the most of his chance in a stunning comeback win at Aston Villa."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Manchester City need a January fix, but who would join them now?",
     "published": "2026-12-30T15:11:11+00:00",
     "summary": "With Manchester City's future uncertain, Enzo Maresca may have to get more from his squad to sustain a title challenge without January signings."
    },
    {
     "ref": "espn_soccer#20",
     "title": "Ranked: All 35 national teams that can win the 2027 Women's World Cup",
     "published": "2026-12-30T13:03:13+00:00",
     "summary": "There are 35 national teams that can still win the 2027 Women's World Cup. We rank them all!"
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Messi plays padel right-handed during his holiday in Argentina - jadwallive.com",
     "published": "2026-12-31T08:06:06+00:00",
     "summary": "Messi plays padel right-handed during his holiday in Argentina jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award - LiveScore",
     "published": "2026-12-31T07:46:53+00:00",
     "summary": "Picture: Messi responds in his own way after Ronaldo wins 'Greatest' award LiveScore"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Atlanta United acquires midfielder Yannick Bright - Atlanta United FC",
     "published": "2026-12-31T07:41:15+00:00",
     "summary": "Atlanta United acquires midfielder Yannick Bright Atlanta United FC"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami continues to snap up South American talent - Diario AS",
     "published": "2026-12-31T07:29:42+00:00",
     "summary": "Inter Miami continues to snap up South American talent Diario AS"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Luis Suarez agrees new Inter Miami deal for the 2027 season - jadwallive.com",
     "published": "2026-12-31T07:25:59+00:00",
     "summary": "Luis Suarez agrees new Inter Miami deal for the 2027 season jadwallive.com"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Luis Suarez postpones his retirement and will renew for one more year with Messi’s Inter Miami - Tribuna.com",
     "published": "2026-12-31T06:34:00+00:00",
     "summary": "Luis Suarez postpones his retirement and will renew for one more year with Messi’s Inter Miami Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "LA Galaxy (DOMINATOR) v Inter Miami CF (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-31T04:45:54+00:00",
     "summary": "LA Galaxy (DOMINATOR) v Inter Miami CF (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi Says Father’s Death Diminished His Love For Football - LEADERSHIP Newspapers",
     "published": "2026-12-31T04:13:57+00:00",
     "summary": "Messi Says Father’s Death Diminished His Love For Football LEADERSHIP Newspapers"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Columbus Crew knock Messi and Inter Miami out of MLS playoffs with stoppage-time strike - 懂球帝",
     "published": "2026-12-31T03:32:00+00:00",
     "summary": "Columbus Crew knock Messi and Inter Miami out of MLS playoffs with stoppage-time strike 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "MLS Transfer news LIVE: Cincinnati want Juan from Göztepe - Balogun to Fenerbahce? - https://www.transfermarkt.us/",
     "published": "2026-12-31T02:51:38+00:00",
     "summary": "MLS Transfer news LIVE: Cincinnati want Juan from Göztepe - Balogun to Fenerbahce? https://www.transfermarkt.us/"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Whitecaps FC (ZOMBIE) - Football.com",
     "published": "2026-12-30T23:51:49+00:00",
     "summary": "Whitecaps FC (ZOMBIE) Football.com"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Whitecaps FC (ZOMBIE) v Inter Miami CF (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T23:32:48+00:00",
     "summary": "Whitecaps FC (ZOMBIE) v Inter Miami CF (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Cristiano Ronaldo, Sadio Mane, Joao Felix, and soccer stars whose contracts expire in June - Bolavip US",
     "published": "2026-12-30T22:52:28+00:00",
     "summary": "Cristiano Ronaldo, Sadio Mane, Joao Felix, and soccer stars whose contracts expire in June Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "New York City FC (MARS) v Inter Miami CF (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T22:40:17+00:00",
     "summary": "New York City FC (MARS) v Inter Miami CF (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Ronaldo hits 992 career goals as Messi wins third straight MLS MVP in 2026 - 懂球帝",
     "published": "2026-12-30T22:32:00+00:00",
     "summary": "Ronaldo hits 992 career goals as Messi wins third straight MLS MVP in 2026 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (NAVY) v Whitecaps FC (ZOMBIE) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T21:35:14+00:00",
     "summary": "Inter Miami CF (NAVY) v Whitecaps FC (ZOMBIE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "MLS Transfer Tracker Live: Inter Miami acquire Báez, Atlanta United add Bright for $3m - https://www.transfermarkt.us/",
     "published": "2026-12-30T21:30:31+00:00",
     "summary": "MLS Transfer Tracker Live: Inter Miami acquire Báez, Atlanta United add Bright for $3m https://www.transfermarkt.us/"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi’s Inter Miami sign Atlanta United defender Elias Baez as club reshapes back line for 2027 - World Soccer Talk",
     "published": "2026-12-30T21:16:04+00:00",
     "summary": "Lionel Messi’s Inter Miami sign Atlanta United defender Elias Baez as club reshapes back line for 2027 World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Atlanta United acquire Yannick Bright from Inter Miami - MLSsoccer.com",
     "published": "2026-12-30T21:11:04+00:00",
     "summary": "Atlanta United acquire Yannick Bright from Inter Miami MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "David Beckham’s Miami: Restaurants, Tudor and the Inter Miami VIP Experience - Pursuitist",
     "published": "2026-12-30T21:07:20+00:00",
     "summary": "David Beckham’s Miami: Restaurants, Tudor and the Inter Miami VIP Experience Pursuitist"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Atlanta United acquire midfielder Yannick Bright from Inter Miami for $3 million in GAM - Scarves and Spikes",
     "published": "2026-12-30T21:01:42+00:00",
     "summary": "Atlanta United acquire midfielder Yannick Bright from Inter Miami for $3 million in GAM Scarves and Spikes"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF Trades Yannick Bright to Atlanta United FC for General Allocation Money - Inter Miami CF",
     "published": "2026-12-30T21:01:12+00:00",
     "summary": "Inter Miami CF Trades Yannick Bright to Atlanta United FC for General Allocation Money Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF (STORM) v New York City FC (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T20:43:05+00:00",
     "summary": "Inter Miami CF (STORM) v New York City FC (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Whitecaps FC (HAYMAKER) v Inter Miami CF (STORM) Odds - FanDuel Sportsbook",
     "published": "2026-12-30T20:43:04+00:00",
     "summary": "Whitecaps FC (HAYMAKER) v Inter Miami CF (STORM) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "How does Cristiano Ronaldo’s 2026 compare with Lionel Messi? Goals, titles, and more - Bolavip US",
     "published": "2026-12-30T20:35:53+00:00",
     "summary": "How does Cristiano Ronaldo’s 2026 compare with Lionel Messi? Goals, titles, and more Bolavip US"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Deni Avdija, Trail Blazers strive to find range vs. Pistons - Field Level Media",
     "published": "2026-12-31T07:44:08+00:00",
     "summary": "Deni Avdija, Trail Blazers strive to find range vs. Pistons Field Level Media"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets - fox61.com",
     "published": "2026-12-31T02:27:00+00:00",
     "summary": "Damian Lillard Returns, Deni Avdija Does Too as Trail Blazers Cut Down the Brooklyn Nets fox61.com"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "It sure looks like Deni Avdija is back to his All-Star form for Blazers - Rip City Project",
     "published": "2026-12-30T20:01:58+00:00",
     "summary": "It sure looks like Deni Avdija is back to his All-Star form for Blazers Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Blazers Star Deni Avdija Opens Up About Personal Struggles - Yahoo Sports",
     "published": "2026-12-30T19:20:12+00:00",
     "summary": "Blazers Star Deni Avdija Opens Up About Personal Struggles Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Ben Saraf News: Records triple-double in G League - RotoWire",
     "published": "2026-12-30T18:55:11+00:00",
     "summary": "Ben Saraf News: Records triple-double in G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Blazers defeat Nets as Deni Avdija makes 34-point outburst - The Jerusalem Post",
     "published": "2026-12-30T17:32:58+00:00",
     "summary": "Blazers defeat Nets as Deni Avdija makes 34-point outburst The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets - 懂球帝",
     "published": "2026-12-30T16:49:00+00:00",
     "summary": "Deni Avdija Denies Ja Morant 'Conspiracy' After 34-Point Night vs Nets 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Ja Morant 'Conspiracy' Addressed by Deni Avdija in New Blazers Video - Bleacher Report",
     "published": "2026-12-30T16:45:21+00:00",
     "summary": "Ja Morant 'Conspiracy' Addressed by Deni Avdija in New Blazers Video Bleacher Report"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Jewish group CEO calls on NBA to defend Deni Avdija following online abuse - JNS",
     "published": "2026-12-30T14:05:30+00:00",
     "summary": "Jewish group CEO calls on NBA to defend Deni Avdija following online abuse JNS"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Nets player grades after 132-118 loss to Deni Avdija, Trail Blazers - Nets Wire",
     "published": "2026-12-30T13:54:00+00:00",
     "summary": "Nets player grades after 132-118 loss to Deni Avdija, Trail Blazers Nets Wire"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija drops 34 points in win over Nets - NBC Sports",
     "published": "2026-12-30T12:03:31+00:00",
     "summary": "Deni Avdija drops 34 points in win over Nets NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Highlights From Deni Avdija 34-Point Game - NBA.com",
     "published": "2026-12-30T10:05:34+00:00",
     "summary": "Highlights From Deni Avdija 34-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Israeli NBA Star Deni Avdija Branded With 'Killing Kids' Dig by Al Horford's Sister Before Deleting Post - International Business Times UK",
     "published": "2026-12-30T09:42:39+00:00",
     "summary": "Israeli NBA Star Deni Avdija Branded With 'Killing Kids' Dig by Al Horford's Sister Before Deleting Post International Business Times UK"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija drops 34 points Tuesday - FantasyPros",
     "published": "2026-12-30T08:12:34+00:00",
     "summary": "Deni Avdija drops 34 points Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija Highlights (34 PTS, 9 REB) | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 - NBA.com",
     "published": "2026-12-30T07:55:09+00:00",
     "summary": "Deni Avdija Highlights (34 PTS, 9 REB) | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Scores 34 as Trail Blazers Defeat Brooklyn Nets 132-118 - gadget.qoo10.co.id",
     "published": "2026-12-30T07:26:37+00:00",
     "summary": "Deni Avdija Scores 34 as Trail Blazers Defeat Brooklyn Nets 132-118 gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Why Damian Lillard Return 'Ignited' Deni Avdija For 34 Points In Portland Trail Blazers Win - NDTV Sports",
     "published": "2026-12-30T07:25:38+00:00",
     "summary": "Why Damian Lillard Return 'Ignited' Deni Avdija For 34 Points In Portland Trail Blazers Win NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Postgame Interview | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 - NBA.com",
     "published": "2026-12-30T07:15:15+00:00",
     "summary": "Deni Avdija Postgame Interview | Trail Blazers 132, Brooklyn Nets 118 | Dec. 29, 2026 NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija drops 34 in Trail Blazers win, sits 10th in West All-Star fan voting with 370,541 - 懂球帝",
     "published": "2026-12-30T06:19:00+00:00",
     "summary": "Deni Avdija drops 34 in Trail Blazers win, sits 10th in West All-Star fan voting with 370,541 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets - Reuters",
     "published": "2026-12-30T06:18:31+00:00",
     "summary": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets Reuters"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija | SF | POR | Fantasy Projections, Stats & News - Fantasy Alarm",
     "published": "2026-12-30T06:12:29+00:00",
     "summary": "Deni Avdija | SF | POR | Fantasy Projections, Stats & News Fantasy Alarm"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Damian Lillard's return is already making Deni Avdija look like an All-Star again - Rip City Project",
     "published": "2026-12-30T06:10:37+00:00",
     "summary": "Damian Lillard's return is already making Deni Avdija look like an All-Star again Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "What Is Deni Avdija's Net Worth In 2026? Salary And Contract Breakdown - NDTV Sports",
     "published": "2026-12-30T06:05:27+00:00",
     "summary": "What Is Deni Avdija's Net Worth In 2026? Salary And Contract Breakdown NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets - The Daily News | Texas' Oldest Newspaper",
     "published": "2026-12-30T05:52:02+00:00",
     "summary": "Deni Avdija's season-high 34 points boost Trail Blazers past Nets The Daily News | Texas' Oldest Newspaper"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Trail Blazers' Deni Avdija: Matches season high with 34 points - CBS Sports",
     "published": "2026-12-30T05:45:00+00:00",
     "summary": "Trail Blazers' Deni Avdija: Matches season high with 34 points CBS Sports"
    }
   ]
  }
 ]
}
</input>