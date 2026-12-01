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
    "score": "105-113",
    "status": "Final"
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
     "title": "Wilcox out, anyone else? What does it mean for Pochettino and Man Utd?",
     "published": "2026-12-01T19:34:05+00:00",
     "summary": "Manchester United director of football Jason Wilcox has followed head coach Michael Carrick out of the club. What is going on at Old Trafford?"
    },
    {
     "ref": "bbc_football#1",
     "title": "Highlights: Northern Ireland beat Greece in friendly",
     "published": "2026-12-01T18:56:56+00:00",
     "summary": "Watch highlights as Northern Ireland beat Greece 4-1 in a friendly international at Inver Park."
    },
    {
     "ref": "bbc_football#2",
     "title": "Manager ins and outs - 2026-27",
     "published": "2026-12-01T18:16:46+00:00",
     "summary": "BBC Sport tracks all the manager ins and outs in the Premier League, Scottish Premiership, Women's Super League, English Football League and National League."
    },
    {
     "ref": "bbc_football#3",
     "title": "Former Man Utd coach Binnion named Blackpool boss",
     "published": "2026-12-01T18:08:58+00:00",
     "summary": "The 40-year-old, who also coached at Sheffield United's academy, replaces Ian Evatt who was sacked last month."
    },
    {
     "ref": "bbc_football#4",
     "title": "'Bellingham would never lie' - Mourinho defends red card",
     "published": "2026-12-01T17:21:50+00:00",
     "summary": "Jose Mourinho says Jude Bellingham \"would never lie\" to him as Real Madrid hope to have his red card against Alaves overturned."
    },
    {
     "ref": "bbc_football#5",
     "title": "Chelsea fans 'entitled' to boo Fofana, says boss Alonso",
     "published": "2026-12-01T17:19:10+00:00",
     "summary": "Chelsea manager Xabi Alonso says their fans are \"entitled to those reactions\" after booing Wesley Fofana during Friday's loss at Nottingham Forest."
    },
    {
     "ref": "bbc_football#6",
     "title": "Rodgers fostered division at Celtic for own ends, claims Desmond",
     "published": "2026-12-01T17:12:13+00:00",
     "summary": "Ross Desmond claims Brendan Rodgers was in talks over a move to Saudi Arabia before resigning as Celtic manager and deliberately sowing division between fans and the board to hasten his departure last year."
    },
    {
     "ref": "bbc_football#7",
     "title": "Man Utd director of football Wilcox leaves club",
     "published": "2026-12-01T16:32:47+00:00",
     "summary": "Manchester United director of football Jason Wilcox leaves the club after two and a half years with the Premier League strugglers."
    },
    {
     "ref": "bbc_football#8",
     "title": "Arsenal 'owed a lot' by VAR - Arteta",
     "published": "2026-12-01T16:26:36+00:00",
     "summary": "Mikel Arteta has said that Arsenal are \"still owed a lot\" of decisions in their favour after backlash against the Viktor Gyokeres handball incident."
    },
    {
     "ref": "bbc_football#9",
     "title": "Why will Arteta not be on touchline for Brentford v Arsenal?",
     "published": "2026-12-01T16:09:22+00:00",
     "summary": "Our Ask Me Anything team explain how manager touchline bans work."
    },
    {
     "ref": "bbc_football#10",
     "title": "Kenya part company with McCarthy seven months before Afcon",
     "published": "2026-12-01T16:01:05+00:00",
     "summary": "Kenya part company with head coach Benni McCarthy just seven months before the start of the 2027 Africa Cup of Nations, which the East African nation will co-host."
    },
    {
     "ref": "bbc_football#11",
     "title": "Littler would pick Man Utd staying up over third world title",
     "published": "2026-12-01T13:21:28+00:00",
     "summary": "Luke Littler says he would prefer Manchester United avoiding Premier League relegation to winning a third world darts title in a row."
    },
    {
     "ref": "bbc_football#12",
     "title": "Entire world needs VAR explanation - Maresca",
     "published": "2026-12-01T11:39:46+00:00",
     "summary": "Manchester City manager Enzo Maresca says the \"entire world\" needs an explanation about the descisions made during his side's 2-2 draw with Arsenal."
    },
    {
     "ref": "bbc_football#13",
     "title": "'Entire world' needs to see answers from VAR - Maresca",
     "published": "2026-12-01T10:48:48+00:00",
     "summary": "Manchester City manager Enzo Maresca says the \"entire world\" needs to see an explanation following his side's controversial draw at Arsenal on Sunday but the Italian says the club still \"trust\" the video assistant referee (VAR)."
    },
    {
     "ref": "bbc_football#14",
     "title": "What next for Arsenal after Slegers' departure?",
     "published": "2026-12-01T10:30:36+00:00",
     "summary": "Arsenal have no manager and are 12 points off the top of the Women's Super League. Where do they go from here?"
    },
    {
     "ref": "bbc_football#15",
     "title": "What next for Arsenal after Slegers' departure?",
     "published": "2026-12-01T10:30:36+00:00",
     "summary": "Arsenal have no manager and are 12 points off the top of the Women's Super League. Where do they go from here?"
    },
    {
     "ref": "bbc_football#16",
     "title": "Rangers set new asking price for Cortes - gossip",
     "published": "2026-12-01T09:37:16+00:00",
     "summary": "Rangers players attract interest as Hearts duo play down transfer talk."
    },
    {
     "ref": "bbc_football#17",
     "title": "Man City's guilty verdict and the growing concerns of their players",
     "published": "2026-12-01T09:20:30+00:00",
     "summary": "BBC Sport speaks to a number of sources connected to the Manchester City squad in an attempt to build a picture of what players are feeling about the club's guilty verdict."
    },
    {
     "ref": "bbc_football#18",
     "title": "'I have team-mates whose families are on the front line'",
     "published": "2026-12-01T07:20:44+00:00",
     "summary": "Injured Ukraine striker Nicola Kozlova tells BBC Sport what reaching the Women's World Cup for the first team would mean to her country."
    },
    {
     "ref": "bbc_football#19",
     "title": "'I have team-mates whose families are on the front line'",
     "published": "2026-12-01T07:20:44+00:00",
     "summary": "Injured Ukraine striker Nicola Kozlova tells BBC Sport what reaching the Women's World Cup for the first team would mean to her country."
    },
    {
     "ref": "bbc_football#20",
     "title": "After yet more VAR controversy - is a challenge system the answer?",
     "published": "2026-12-01T06:47:55+00:00",
     "summary": "After yet more VAR controversy, the EFL Trophy might be about to offer a solution - manager challenges. Could it be the answer?"
    },
    {
     "ref": "bbc_football#21",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-01T06:15:39+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#22",
     "title": "Palace & Sunderland eye Richarlison - Tuesday's gossip",
     "published": "2026-11-30T22:31:20+00:00",
     "summary": "Tottenham forward Richarlison is the subject of more interest from Premier League clubs, Brighton eye two rising stars from Barcelona, Brentford are keen on Polish striker Wiktor Nowak, plus more."
    },
    {
     "ref": "bbc_football#23",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    },
    {
     "ref": "bbc_football#24",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Nurse defends Embiid, rejects narrative that Sixers star is ducking Jokic",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "76ers coach Nick Nurse dismissed the narrative that center Joel Embiid has been avoiding matchups against Nuggets center Nikola Jokic ahead of Wednesday night's game versus Denver."
    },
    {
     "ref": "espn_nba#1",
     "title": "Redick: Luka being reffed by 'football rules'",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "Lakers coach JJ Redick said he intends to reach out to the league office to discuss how MVP candidate Luka Doncic is being officiated."
    },
    {
     "ref": "espn_nba#2",
     "title": "Sources: Luka contacted Spurs fan, urged NBA not to ban him for shove",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "Luka Doncic urged the NBA league office not to discipline the Spurs fan who shoved him following a confrontation and personally contracted the fan Monday."
    },
    {
     "ref": "espn_nba#3",
     "title": "Wizards interim Caporn encouraged by effort despite losing debut",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "One game into his tenure as interim Wizards coach, Adam Caporn remained encouraged by his team's effort despite the loss to Charlotte on Monday night."
    },
    {
     "ref": "espn_nba#4",
     "title": "In hopes of limiting injuries, Silver 'open-minded' to shortening NBA games",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "NBA commissioner Adam Silver told ESPN on Monday that he's \"open-minded\" about shortening the length of games in hopes of reducing the amount of injuries to star players, but questions remain about how it would take place."
    },
    {
     "ref": "espn_nba#5",
     "title": "Defending champion Knicks won't visit White House, sources say",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "The NBA champion Knicks do not plan to visit the White House, sources told ESPN, confirming a report by The Athletic."
    },
    {
     "ref": "espn_nba#6",
     "title": "Wolves rule PG Ball (ankle) out for third straight game",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "The Timberwolves ruled out LaMelo Ball for his third consecutive game due to a left ankle sprain ahead of Tuesday's matchup against the Trail Blazers."
    },
    {
     "ref": "espn_nba#7",
     "title": "Pacers' Haliburton (hamstring) set to return after 16-game absence",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "Pacers star Tyrese Haliburton, who has been sidelined since Oct. 26 with a left hamstring injury, will return on Tuesday against the Cavaliers."
    },
    {
     "ref": "espn_nba#8",
     "title": "🏆 Cup bracket: The field is set for the Knockout Rounds",
     "published": "2026-12-01T19:17:37+00:00",
     "summary": "null"
    },
    {
     "ref": "espn_nba#9",
     "title": "Make these NBA trades -- right now: AD-Embiid swap headlines five blockbusters",
     "published": "2026-12-01T19:05:28+00:00",
     "summary": "NBA trade season is fast approaching. Let's examine five major moves that shouldn't wait until February's deadline."
    },
    {
     "ref": "espn_nba#10",
     "title": "NBA buzz: Latest news, updates and intel for the season",
     "published": "2026-12-01T19:05:28+00:00",
     "summary": "News, rumblings and analysis from ESPN's insiders on the latest happenings in the NBA."
    },
    {
     "ref": "espn_nba#11",
     "title": "Enough of the Nikola Jokic bust talk; Is Kel'el Ware a must-add?",
     "published": "2026-12-01T19:04:03+00:00",
     "summary": "Eric Karabell empties out the notebook with all that he's noticing around the NBA and what it means for fantasy."
    },
    {
     "ref": "espn_nba#12",
     "title": "Why Wemby might be the greatest defender the NBA has ever seen",
     "published": "2026-12-01T12:00:51+00:00",
     "summary": "There's a reasonable argument that Victor Wembanyama is playing at a higher level on defense now than anyone in NBA history. These numbers prove it."
    },
    {
     "ref": "espn_nba#13",
     "title": "The seven biggest surprises from the NBA season so far: Grizzlies' surge, veteran woes",
     "published": "2026-12-01T04:11:08+00:00",
     "summary": "The Grizzlies' hot start, Thunder's injuries and prominent veteran players struggling are some of the early surprises this season."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Will Man United get relegated? What the data and history tell us",
     "published": "2026-12-01T19:10:36+00:00",
     "summary": "Let's crunch the numbers on Man United's season to see if relegation out of the Premier League is as likely as it feels."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Ian Darke's 10 Premier League breakouts, from Gross to Ngumoha",
     "published": "2026-12-01T19:10:36+00:00",
     "summary": "We're obsessed with superstars in world soccer, but Ian Darke has picked out 10 breakout players this season."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Concacaf W Championship: How USWNT qualified for World Cup, matchups, format",
     "published": "2026-12-01T18:53:35+00:00",
     "summary": "The United States sealed its place at the 2027 Women's World Cup with a victory at the Concacaf W Championship. Here's everything you need to know."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Transfer rumors, news: AC Milan eye swoop for Van Dijk, Fernandes",
     "published": "2026-12-01T18:53:35+00:00",
     "summary": "Liverpool defender Virgil van Dijk and Manchester United midfielder Bruno Fernandes are on the radar of AC Milan. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Sources: VAR alternative? Managers can challenge referees in new EFL Trophy test",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "The English Football League plans to implement a pilot scheme where managers will have two challenges per game on refereeing calls, sources told ESPN."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Wilcox leaves Man United director of football role",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Jason Wilcox has left his role as Manchester United's director of football, the club have confirmed."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Arteta: 'Not true' that referees favor Arsenal after Man City VAR row",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Mikel Arteta has rejected any suggestion Arsenal are unduly favoured by refereeing decisions and insisted the officials \"owe us a lot.\""
    },
    {
     "ref": "espn_soccer#7",
     "title": "Bayern's Kimmich gets three-game Bundesliga ban for pulling rival's hair",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Bayern Munich captain Joshua Kimmich has been banned for three Bundesliga games for pulling an opponent's hair against Hamburg SV last weekend."
    },
    {
     "ref": "espn_soccer#8",
     "title": "Mourinho: Madrid want 'justice' for Bellingham over second yellow",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Real Madrid manager José Mourinho has called for \"justice\" to be done over Jude Bellingham's sending off."
    },
    {
     "ref": "espn_soccer#9",
     "title": "Sources: Mexico's Reyes under review for possible doping after failed 'A' test",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Mexico international Israel Reyes is under review for possible doping after failing to pass a FIFA drug test during an international window, sources told ESPN."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Sources: Espanyol striker Fernández among Man United options in January",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Espanyol striker Roberto Fernández is one of a number of options being considered by Manchester United as they look to bolster their squad in January, sources have told ESPN."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Flick: De Jong injury a 'bitter pill to swallow' for Barça",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Barcelona coach Hansi Flick said it's a \"bitter pill to swallow\" after losing Frenkie de Jong for upcoming games against Atlético Madrid and Manchester City."
    },
    {
     "ref": "espn_soccer#12",
     "title": "👀 Erling in orange: Haaland, Man City officially release new fourth kit",
     "published": "2026-12-01T18:52:39+00:00",
     "summary": "Manchester City raised eyebrows last week when, unannounced, they ran out against Napoli clad in a new, bright orange kit. Now it's officially released."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Inside Renee Slegers' Arsenal exit: How players reacted, what happens now",
     "published": "2026-12-01T17:01:40+00:00",
     "summary": "Head coach Renee Slegers departed Arsenal last week, leaving behind a dressing room still searching for answers."
    },
    {
     "ref": "espn_soccer#14",
     "title": "It's official: Manchester United's defense is the worst in Europe",
     "published": "2026-12-01T16:07:28+00:00",
     "summary": "After 18 matches this season in all competitions, Manchester United have conceded 40 goals. No other team in Europe's top five leagues can match that."
    },
    {
     "ref": "espn_soccer#15",
     "title": "January transfer window preview: What do Europe's big clubs need?",
     "published": "2026-12-01T14:52:46+00:00",
     "summary": "The winter transfer window is set to open across Europe in January, so what are the top clubs planning? Who comes in? Who will go?"
    },
    {
     "ref": "espn_soccer#16",
     "title": "Arsenal-Man City was a tipping point: The Premier League's reputation is in shreds",
     "published": "2026-12-01T00:08:28+00:00",
     "summary": "The 2026-27 Premier League season is threatening to wreck the reputation of the biggest and most exciting league in the world because nobody can believe what they see anymore."
    },
    {
     "ref": "espn_soccer#17",
     "title": "How Man City (almost) beat Arsenal by embracing the modern Premier League style",
     "published": "2026-12-01T00:08:28+00:00",
     "summary": "Man City can take great encouragement from matching Arsenal's physicality, finally using Erling Haaland as a target man and pressing Arsenal at home."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Progress for Man United despite another heavy loss? VAR lets Arsenal, Man City down",
     "published": "2026-11-30T15:48:36+00:00",
     "summary": "Yes, Man United lost 4-0 again this weekend, but there is faint progress under Mauricio Pochettino. Also: Arsenal's draw with Man City was let down by the officiating, and things are going from bad to worse for Bayern."
    },
    {
     "ref": "espn_soccer#19",
     "title": "Draw at Everton was reality check for Liverpool title ambitions",
     "published": "2026-11-30T15:06:45+00:00",
     "summary": "Perhaps it was a bridge too far to expect that Liverpool would cap off a dream week with a Premier League win at Everton in the 249th Merseyside derby."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "SOCCER-USA-MIA-CLB/ - Roanoke Times",
     "published": "2026-12-01T19:51:43+00:00",
     "summary": "SOCCER-USA-MIA-CLB/ Roanoke Times"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon - Bolavip US",
     "published": "2026-12-01T18:56:40+00:00",
     "summary": "Lionel Messi earns MLS recognition despite Inter Miami’s year and could win another award soon Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats - World Soccer Talk",
     "published": "2026-12-01T18:42:52+00:00",
     "summary": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms - HotNewHipHop",
     "published": "2026-12-01T18:24:10+00:00",
     "summary": "Lil Durk's Bail Request Conditionally Granted, Judge Demands Revised Bond Package And Strict House Arrest Terms HotNewHipHop"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami - Bolavip US",
     "published": "2026-12-01T17:56:47+00:00",
     "summary": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years - Goal.com",
     "published": "2026-12-01T17:41:55+00:00",
     "summary": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years Goal.com"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Leo Messi named to the 2026 MLS Best XI - beIN SPORTS",
     "published": "2026-12-01T17:34:30+00:00",
     "summary": "Leo Messi named to the 2026 MLS Best XI beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi's Contract Runs Through 2028 Amid MLS Shift - Wisevoter",
     "published": "2026-12-01T17:10:15+00:00",
     "summary": "Messi's Contract Runs Through 2028 Amid MLS Shift Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - Tacoma News Tribune",
     "published": "2026-12-01T17:09:12+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI Tacoma News Tribune"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - The Lufkin Daily News",
     "published": "2026-12-01T16:57:07+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI The Lufkin Daily News"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - The Daily News | Texas' Oldest Newspaper",
     "published": "2026-12-01T16:57:07+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI The Daily News | Texas' Oldest Newspaper"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi’s contract gives Inter Miami two chances at elusive back-to-back MLS titles - World Soccer Talk",
     "published": "2026-12-01T16:24:08+00:00",
     "summary": "Lionel Messi’s contract gives Inter Miami two chances at elusive back-to-back MLS titles World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Leo Messi Named to 2026 MLS Best XI - Inter Miami CF",
     "published": "2026-12-01T16:05:58+00:00",
     "summary": "Leo Messi Named to 2026 MLS Best XI Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami on the Hunt for a New Striker—Is Germán Berterame’s Future Up in the Air? - Soy Futbol",
     "published": "2026-12-01T15:25:31+00:00",
     "summary": "Inter Miami on the Hunt for a New Striker—Is Germán Berterame’s Future Up in the Air? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Lionel Messi’s Last Big Dream with Inter Miami: The Challenge He Wants to Conquer in MLS 2027 - Soy Futbol",
     "published": "2026-12-01T15:25:21+00:00",
     "summary": "Lionel Messi’s Last Big Dream with Inter Miami: The Challenge He Wants to Conquer in MLS 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Philip Zinckernagel explains why he has the bragging rights over Lionel Messi - SPORF",
     "published": "2026-12-01T13:10:02+00:00",
     "summary": "Philip Zinckernagel explains why he has the bragging rights over Lionel Messi SPORF"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "South Florida 2027 CFO Awards Honorees Announced - Hoodline",
     "published": "2026-12-01T12:39:34+00:00",
     "summary": "South Florida 2027 CFO Awards Honorees Announced Hoodline"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Messi has decided to return to Inter Miami - Radar.am",
     "published": "2026-12-01T11:26:35+00:00",
     "summary": "Messi has decided to return to Inter Miami Radar.am"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "What’s Next for Lionel Messi After Inter Miami’s Shocking Playoff Exit? - Yahoo Sports",
     "published": "2026-12-01T11:13:38+00:00",
     "summary": "What’s Next for Lionel Messi After Inter Miami’s Shocking Playoff Exit? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez - Oskaloosa Herald",
     "published": "2026-12-01T08:03:46+00:00",
     "summary": "Crew oust Lionel Messi and defending champion Inter Miami with 1-0 victory behind Schulte, Rodríguez Oskaloosa Herald"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Suárez May Have Played Last Game With Messi as Inter Miami Exit Playoffs - 懂球帝",
     "published": "2026-12-01T04:02:00+00:00",
     "summary": "Suárez May Have Played Last Game With Messi as Inter Miami Exit Playoffs 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF Columbus Crew Soccer - chronicleonline.com",
     "published": "2026-12-01T03:55:39+00:00",
     "summary": "Inter Miami CF Columbus Crew Soccer chronicleonline.com"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Messi and lessons from his first Golden Ball title - Laodong.vn",
     "published": "2026-12-01T03:15:00+00:00",
     "summary": "Messi and lessons from his first Golden Ball title Laodong.vn"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Columbus boots Messi’s Miami from MLS playoffs with a 92nd-minute winner - Digg",
     "published": "2026-12-01T03:02:32+00:00",
     "summary": "Columbus boots Messi’s Miami from MLS playoffs with a 92nd-minute winner Digg"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Are UPSETS good for the MLS Playoff? - Morning Footy Stream of Soccer - CBS Sports",
     "published": "2026-12-01T02:49:33+00:00",
     "summary": "Are UPSETS good for the MLS Playoff? - Morning Footy Stream of Soccer CBS Sports"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming - FanSided",
     "published": "2026-12-01T19:38:42+00:00",
     "summary": "Alperen Sengun, Deni Avdija and 3 more NBA MVP candidates no one saw coming FanSided"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - roundtable.io",
     "published": "2026-12-01T18:34:50+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through - roundtable.io",
     "published": "2026-12-01T18:32:49+00:00",
     "summary": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing - Wiz of Awes",
     "published": "2026-12-01T17:30:59+00:00",
     "summary": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance - Yahoo Sports",
     "published": "2026-12-01T16:13:07+00:00",
     "summary": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Portland Trail Blazers Release Injury Report vs. Minnesota Timberwolves (Dec. 1) - Heavy.com",
     "published": "2026-12-01T12:25:24+00:00",
     "summary": "Portland Trail Blazers Release Injury Report vs. Minnesota Timberwolves (Dec. 1) Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Minnesota Timberwolves @ Portland Trail Blazers Odds - FanDuel Sportsbook",
     "published": "2026-12-01T11:03:52+00:00",
     "summary": "Minnesota Timberwolves @ Portland Trail Blazers Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija injury update ahead of Timberwolves - TalkBasket.net",
     "published": "2026-12-01T09:13:11+00:00",
     "summary": "Deni Avdija injury update ahead of Timberwolves TalkBasket.net"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija: stats, news, and records - BasketNews.com",
     "published": "2026-12-01T02:36:59+00:00",
     "summary": "Deni Avdija: stats, news, and records BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Nori: Deni Avdija (thigh) to be re-evaluated - NBC Sports",
     "published": "2026-12-01T02:05:04+00:00",
     "summary": "Nori: Deni Avdija (thigh) to be re-evaluated NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "How Deni Avdija's Potential Absence Could Affect Blazers - Sports Illustrated",
     "published": "2026-12-01T02:00:00+00:00",
     "summary": "How Deni Avdija's Potential Absence Could Affect Blazers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Blazers say Deni Avdija (Quad Contusion) is … - Yahoo Sports",
     "published": "2026-12-01T01:15:00+00:00",
     "summary": "Blazers say Deni Avdija (Quad Contusion) is … Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija (thigh) listed questionable Tuesday - FantasyPros",
     "published": "2026-12-01T01:01:00+00:00",
     "summary": "Deni Avdija (thigh) listed questionable Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit - Heavy.com",
     "published": "2026-12-01T00:33:00+00:00",
     "summary": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed - BasketNews.com",
     "published": "2026-12-01T00:23:00+00:00",
     "summary": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Trail Blazers' Deni Avdija: Questionable for Tuesday - CBS Sports",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Trail Blazers' Deni Avdija: Questionable for Tuesday CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija Injury: Questionable for Tuesday - RotoWire",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Deni Avdija Injury: Questionable for Tuesday RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post - UA.NEWS",
     "published": "2026-11-30T22:24:40+00:00",
     "summary": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post UA.NEWS"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija suffers thigh injury as Portland Trail Blazers extend winning streak to four games - The Jerusalem Post",
     "published": "2026-11-30T19:46:29+00:00",
     "summary": "Deni Avdija suffers thigh injury as Portland Trail Blazers extend winning streak to four games The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers Get Major Deni Avdija Injury Update, Possible Return Timeline - Yahoo Sports",
     "published": "2026-11-30T14:00:23+00:00",
     "summary": "Trail Blazers Get Major Deni Avdija Injury Update, Possible Return Timeline Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija Injury Comes at Awkward Time for Blazers - Sports Illustrated",
     "published": "2026-11-30T14:00:00+00:00",
     "summary": "Deni Avdija Injury Comes at Awkward Time for Blazers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Deni Avdija beats out Jokic and Doncic for exclusive NBA feat - The Jerusalem Post",
     "published": "2026-11-30T10:29:54+00:00",
     "summary": "Deni Avdija beats out Jokic and Doncic for exclusive NBA feat The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija goes down in pain as Portland stages stunning comeback against New Orleans - Ynetnews",
     "published": "2026-11-30T07:06:17+00:00",
     "summary": "Deni Avdija goes down in pain as Portland stages stunning comeback against New Orleans Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija (quad) will not return Sunday - NBC Sports",
     "published": "2026-11-30T05:15:55+00:00",
     "summary": "Deni Avdija (quad) will not return Sunday NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija injury update: Expert weighs in on potential return timeline - Hoops Wire",
     "published": "2026-11-30T05:01:15+00:00",
     "summary": "Deni Avdija injury update: Expert weighs in on potential return timeline Hoops Wire"
    }
   ]
  }
 ]
}
</input>