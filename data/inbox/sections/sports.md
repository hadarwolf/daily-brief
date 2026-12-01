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
     "home": "SL Benfica",
     "away": "Famalicão",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-11-30T20:15:00Z",
     "home": "Casa Pia",
     "away": "Braga",
     "status": "FINISHED",
     "score": "1-1"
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
     "title": "Manager ins and outs - 2026-27",
     "published": "2026-12-01T18:16:46+00:00",
     "summary": "BBC Sport tracks all the manager ins and outs in the Premier League, Scottish Premiership, Women's Super League, English Football League and National League."
    },
    {
     "ref": "bbc_football#1",
     "title": "Former Man Utd coach Binnion named Blackpool boss",
     "published": "2026-12-01T18:08:58+00:00",
     "summary": "The 40-year-old, who also coached at Sheffield United's academy, replaces Ian Evatt who was sacked last month."
    },
    {
     "ref": "bbc_football#2",
     "title": "'Bellingham would never lie' - Mourinho defends red card",
     "published": "2026-12-01T17:21:50+00:00",
     "summary": "Jose Mourinho says Jude Bellingham \"would never lie\" to him as Real Madrid hope to have his red card against Alaves overturned."
    },
    {
     "ref": "bbc_football#3",
     "title": "Chelsea fans 'entitled' to boo Fofana, says boss Alonso",
     "published": "2026-12-01T17:19:10+00:00",
     "summary": "Chelsea manager Xabi Alonso says their fans are \"entitled to those reactions\" after booing Wesley Fofana during Friday's loss at Nottingham Forest."
    },
    {
     "ref": "bbc_football#4",
     "title": "Rodgers fostered division at Celtic for own ends, claims Desmond",
     "published": "2026-12-01T17:12:13+00:00",
     "summary": "Ross Desmond claims Brendan Rodgers was in talks over a move to Saudi Arabia before resigning as Celtic manager and deliberately sowing division between fans and the board to hasten his departure last year."
    },
    {
     "ref": "bbc_football#5",
     "title": "Man Utd director of football Wilcox leaves club",
     "published": "2026-12-01T16:32:47+00:00",
     "summary": "Manchester United director of football Jason Wilcox leaves the club after two and a half years with the Premier League strugglers."
    },
    {
     "ref": "bbc_football#6",
     "title": "Arsenal 'owed a lot' by VAR - Arteta",
     "published": "2026-12-01T16:26:36+00:00",
     "summary": "Mikel Arteta has said that Arsenal are \"still owed a lot\" of decisions in their favour after backlash against the Viktor Gyokeres handball incident."
    },
    {
     "ref": "bbc_football#7",
     "title": "Why will Arteta not be on touchline for Brentford v Arsenal?",
     "published": "2026-12-01T16:09:22+00:00",
     "summary": "Our Ask Me Anything team explain how manager touchline bans work."
    },
    {
     "ref": "bbc_football#8",
     "title": "Kenya part company with McCarthy seven months before Afcon",
     "published": "2026-12-01T16:01:05+00:00",
     "summary": "Kenya part company with head coach Benni McCarthy just seven months before the start of the 2027 Africa Cup of Nations, which the East African nation will co-host."
    },
    {
     "ref": "bbc_football#9",
     "title": "Littler would pick Man Utd staying up over third world title",
     "published": "2026-12-01T13:21:28+00:00",
     "summary": "Luke Littler says he would prefer Manchester United avoiding Premier League relegation to winning a third world darts title in a row."
    },
    {
     "ref": "bbc_football#10",
     "title": "Entire world needs VAR explanation - Maresca",
     "published": "2026-12-01T11:39:46+00:00",
     "summary": "Manchester City manager Enzo Maresca says the \"entire world\" needs an explanation about the descisions made during his side's 2-2 draw with Arsenal."
    },
    {
     "ref": "bbc_football#11",
     "title": "'Entire world' needs to see answers from VAR - Maresca",
     "published": "2026-12-01T10:48:48+00:00",
     "summary": "Manchester City manager Enzo Maresca says the \"entire world\" needs to see an explanation following his side's controversial draw at Arsenal on Sunday but the Italian says the club still \"trust\" the video assistant referee (VAR)."
    },
    {
     "ref": "bbc_football#12",
     "title": "What next for Arsenal after Slegers' departure?",
     "published": "2026-12-01T10:30:36+00:00",
     "summary": "Arsenal have no manager and are 12 points off the top of the Women's Super League. Where do they go from here?"
    },
    {
     "ref": "bbc_football#13",
     "title": "What next for Arsenal after Slegers' departure?",
     "published": "2026-12-01T10:30:36+00:00",
     "summary": "Arsenal have no manager and are 12 points off the top of the Women's Super League. Where do they go from here?"
    },
    {
     "ref": "bbc_football#14",
     "title": "Rangers set new asking price for Cortes - gossip",
     "published": "2026-12-01T09:37:16+00:00",
     "summary": "Rangers players attract interest as Hearts duo play down transfer talk."
    },
    {
     "ref": "bbc_football#15",
     "title": "Man City's guilty verdict and the growing concerns of their players",
     "published": "2026-12-01T09:20:30+00:00",
     "summary": "BBC Sport speaks to a number of sources connected to the Manchester City squad in an attempt to build a picture of what players are feeling about the club's guilty verdict."
    },
    {
     "ref": "bbc_football#16",
     "title": "Play or play-off? Conflicting priorities in Ward household",
     "published": "2026-12-01T08:59:01+00:00",
     "summary": "Republic of Ireland manager Carla Ward speaks of her daughter's dilemma and her hopes that her side can focus on themselves in the two legs of their World Cup play-off against Poland."
    },
    {
     "ref": "bbc_football#17",
     "title": "'I have team-mates whose families are on the front line'",
     "published": "2026-12-01T07:20:44+00:00",
     "summary": "Injured Ukraine striker Nicola Kozlova tells BBC Sport what reaching the Women's World Cup for the first team would mean to her country."
    },
    {
     "ref": "bbc_football#18",
     "title": "'I have team-mates whose families are on the front line'",
     "published": "2026-12-01T07:20:44+00:00",
     "summary": "Injured Ukraine striker Nicola Kozlova tells BBC Sport what reaching the Women's World Cup for the first team would mean to her country."
    },
    {
     "ref": "bbc_football#19",
     "title": "After yet more VAR controversy - is a challenge system the answer?",
     "published": "2026-12-01T06:47:55+00:00",
     "summary": "After yet more VAR controversy, the EFL Trophy might be about to offer a solution - manager challenges. Could it be the answer?"
    },
    {
     "ref": "bbc_football#20",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-01T06:15:39+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#21",
     "title": "Palace & Sunderland eye Richarlison - Tuesday's gossip",
     "published": "2026-11-30T22:31:20+00:00",
     "summary": "Tottenham forward Richarlison is the subject of more interest from Premier League clubs, Brighton eye two rising stars from Barcelona, Brentford are keen on Polish striker Wiktor Nowak, plus more."
    },
    {
     "ref": "bbc_football#22",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    },
    {
     "ref": "bbc_football#23",
     "title": "Nicholson denies Desmond has 'undue influence' at Celtic",
     "published": "2026-11-30T20:06:34+00:00",
     "summary": "Celtic chief executive Michael Nicholson refutes claims that principal shareholder Dermot Desmond has \"undue influence\" on the day-to-day running of the club and claims comments by the principal shareholder's son at last year's annual general meeting were \"twisted\"."
    },
    {
     "ref": "bbc_football#24",
     "title": "Millwall release Baker-Boaitey after social media posts",
     "published": "2026-11-30T19:00:59+00:00",
     "summary": "Millwall terminate the contract of forward Benicio Baker-Boaitey after social media posts critical of senior figures at the club."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats - World Soccer Talk",
     "published": "2026-12-01T18:42:52+00:00",
     "summary": "Lionel Messi’s third straight MLS Best XI selection puts him alongside some of the league’s all-time greats World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami - Bolavip US",
     "published": "2026-12-01T17:56:47+00:00",
     "summary": "Cristiano Ronaldo faces Al Nassr contract decision while Lionel Messi’s deal locks him up with Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years - Goal.com",
     "published": "2026-12-01T17:41:55+00:00",
     "summary": "Lionel Messi can no longer paper over Inter Miami's cracks - it's time for the Herons to rebuild or risk wasting his final years Goal.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - Reuters",
     "published": "2026-12-01T17:35:43+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI Reuters"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Leo Messi named to the 2026 MLS Best XI - beIN SPORTS",
     "published": "2026-12-01T17:34:30+00:00",
     "summary": "Leo Messi named to the 2026 MLS Best XI beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Messi's Contract Runs Through 2028 Amid MLS Shift - Wisevoter",
     "published": "2026-12-01T17:10:15+00:00",
     "summary": "Messi's Contract Runs Through 2028 Amid MLS Shift Wisevoter"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami F Lionel Messi leads 2026 MLS Best XI - The Lufkin Daily News",
     "published": "2026-12-01T16:57:07+00:00",
     "summary": "Inter Miami F Lionel Messi leads 2026 MLS Best XI The Lufkin Daily News"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Lionel Messi’s contract gives Inter Miami two chances at elusive back-to-back MLS titles - World Soccer Talk",
     "published": "2026-12-01T16:24:08+00:00",
     "summary": "Lionel Messi’s contract gives Inter Miami two chances at elusive back-to-back MLS titles World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Leo Messi Named to 2026 MLS Best XI - Inter Miami CF",
     "published": "2026-12-01T16:05:58+00:00",
     "summary": "Leo Messi Named to 2026 MLS Best XI Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami on the Hunt for a New Striker—Is Germán Berterame’s Future Up in the Air? - Soy Futbol",
     "published": "2026-12-01T15:25:31+00:00",
     "summary": "Inter Miami on the Hunt for a New Striker—Is Germán Berterame’s Future Up in the Air? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Lionel Messi’s Last Big Dream with Inter Miami: The Challenge He Wants to Conquer in MLS 2027 - Soy Futbol",
     "published": "2026-12-01T15:25:21+00:00",
     "summary": "Lionel Messi’s Last Big Dream with Inter Miami: The Challenge He Wants to Conquer in MLS 2027 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Philip Zinckernagel explains why he has the bragging rights over Lionel Messi - SPORF",
     "published": "2026-12-01T13:10:02+00:00",
     "summary": "Philip Zinckernagel explains why he has the bragging rights over Lionel Messi SPORF"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "South Florida 2027 CFO Awards Honorees Announced - Hoodline",
     "published": "2026-12-01T12:39:34+00:00",
     "summary": "South Florida 2027 CFO Awards Honorees Announced Hoodline"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "What’s Next for Lionel Messi After Inter Miami’s Shocking Playoff Exit? - Yahoo Sports",
     "published": "2026-12-01T11:13:38+00:00",
     "summary": "What’s Next for Lionel Messi After Inter Miami’s Shocking Playoff Exit? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF Columbus Crew Soccer - chronicleonline.com",
     "published": "2026-12-01T03:55:33+00:00",
     "summary": "Inter Miami CF Columbus Crew Soccer chronicleonline.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Luis Suárez May Have Played His Last Game Alongside Messi - beIN SPORTS",
     "published": "2026-12-01T02:00:00+00:00",
     "summary": "Luis Suárez May Have Played His Last Game Alongside Messi beIN SPORTS"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Leo Messi may consider retirement from MLS following embarrassing Inter Miami exit in playoffs - Audacy",
     "published": "2026-12-01T00:08:03+00:00",
     "summary": "Leo Messi may consider retirement from MLS following embarrassing Inter Miami exit in playoffs Audacy"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi closes 2026 with 41 goals despite Inter Miami’s MLS heartbreak: When will he play again? - World Soccer Talk",
     "published": "2026-11-30T23:41:19+00:00",
     "summary": "Lionel Messi closes 2026 with 41 goals despite Inter Miami’s MLS heartbreak: When will he play again? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami Hits the Reset Button After Playoff Exit: What’s Next for Luis Suárez? - Soy Futbol",
     "published": "2026-11-30T22:26:13+00:00",
     "summary": "Inter Miami Hits the Reset Button After Playoff Exit: What’s Next for Luis Suárez? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "What dilemma does Inter Miami face in building a team around Lionel Messi? - Yahoo Sports",
     "published": "2026-11-30T21:48:01+00:00",
     "summary": "What dilemma does Inter Miami face in building a team around Lionel Messi? Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Messi and Miami Exit in Stunning MLS Playoff Upsets - Yahoo Sports",
     "published": "2026-11-30T18:20:23+00:00",
     "summary": "Messi and Miami Exit in Stunning MLS Playoff Upsets Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF Tickets - Inter Miami CF",
     "published": "2026-11-30T17:01:10+00:00",
     "summary": "Inter Miami CF Tickets Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami CF Academy U-13s Crowned Newell’s Cup Champions in Argentina - Inter Miami CF",
     "published": "2026-11-30T16:49:03+00:00",
     "summary": "Inter Miami CF Academy U-13s Crowned Newell’s Cup Champions in Argentina Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami Hits the Reset Button After Messi’s Exit: 5 New Signings on the Horizon and Big Questions About Luis Suárez—What’s Next? - Soy Futbol",
     "published": "2026-11-30T16:25:48+00:00",
     "summary": "Inter Miami Hits the Reset Button After Messi’s Exit: 5 New Signings on the Horizon and Big Questions About Luis Suárez—What’s Next? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "What's next for Lionel Messi? On Inter Miami star's possible retirement plans after MLS playoff elimination - Sporting News",
     "published": "2026-11-30T15:53:09+00:00",
     "summary": "What's next for Lionel Messi? On Inter Miami star's possible retirement plans after MLS playoff elimination Sporting News"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? - roundtable.io",
     "published": "2026-12-01T18:34:50+00:00",
     "summary": "Blazers Without Damian Lillard, Possibly Deni Avdija: Who Helps Ja Morant Carry the Offense? roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through - Yahoo Sports",
     "published": "2026-12-01T18:00:41+00:00",
     "summary": "Nets’ Ben Saraf, Drake Powell Still Have Time to Break Through Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing - Wiz of Awes",
     "published": "2026-12-01T17:30:59+00:00",
     "summary": "Wizards' Deni Avdija trade grows worse with Bub Carrington not contributing Wiz of Awes"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance - Yahoo Sports",
     "published": "2026-12-01T16:13:07+00:00",
     "summary": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance - ClutchPoints",
     "published": "2026-12-01T15:39:04+00:00",
     "summary": "Timberwolves vs. Blazers injury report: LaMelo Ball still out, but Deni Avdija has a chance ClutchPoints"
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
     "title": "Ben Saraf News: Shuffled to G League - RotoWire",
     "published": "2026-12-01T04:56:27+00:00",
     "summary": "Ben Saraf News: Shuffled to G League RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Deni Avdija (thigh) questionable Tuesday vs. MIN - NBC Sports",
     "published": "2026-12-01T02:48:54+00:00",
     "summary": "Deni Avdija (thigh) questionable Tuesday vs. MIN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija: stats, news, and records - BasketNews.com",
     "published": "2026-12-01T02:36:59+00:00",
     "summary": "Deni Avdija: stats, news, and records BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "How Deni Avdija's Potential Absence Could Affect Blazers - Sports Illustrated",
     "published": "2026-12-01T02:00:00+00:00",
     "summary": "How Deni Avdija's Potential Absence Could Affect Blazers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Blazers say Deni Avdija (Quad Contusion) is … - NewsBreak: Local News & Alerts",
     "published": "2026-12-01T01:29:31+00:00",
     "summary": "Blazers say Deni Avdija (Quad Contusion) is … NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Blazers say Deni Avdija (Quad Contusion) is … - Yahoo Sports",
     "published": "2026-12-01T01:15:00+00:00",
     "summary": "Blazers say Deni Avdija (Quad Contusion) is … Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija (thigh) listed questionable Tuesday - FantasyPros",
     "published": "2026-12-01T01:01:00+00:00",
     "summary": "Deni Avdija (thigh) listed questionable Tuesday FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit - Heavy.com",
     "published": "2026-12-01T00:33:00+00:00",
     "summary": "Portland Trail Blazers Reveal Deni Avdija’s Official Injury Status After Scary Exit Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed - BasketNews.com",
     "published": "2026-12-01T00:23:00+00:00",
     "summary": "Deni Avdija, Damian Lillard playing status for Blazers vs. Timberwolves revealed BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Trail Blazers' Deni Avdija: Questionable for Tuesday - CBS Sports",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Trail Blazers' Deni Avdija: Questionable for Tuesday CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija Injury: Questionable for Tuesday - RotoWire",
     "published": "2026-12-01T00:19:35+00:00",
     "summary": "Deni Avdija Injury: Questionable for Tuesday RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post - UA.NEWS",
     "published": "2026-11-30T22:24:40+00:00",
     "summary": "Deni Avdija injures right quadriceps in NBA game — Jerusalem Post UA.NEWS"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Deni Avdija suffers quadriceps injury in Portland Trail Blazers victory - The Jerusalem Post",
     "published": "2026-11-30T19:46:29+00:00",
     "summary": "Deni Avdija suffers quadriceps injury in Portland Trail Blazers victory The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers Get Major Deni Avdija Injury Update, Possible Return Timeline - Yahoo Sports",
     "published": "2026-11-30T14:00:23+00:00",
     "summary": "Trail Blazers Get Major Deni Avdija Injury Update, Possible Return Timeline Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija Injury Comes at Awkward Time for Blazers - Sports Illustrated",
     "published": "2026-11-30T14:00:00+00:00",
     "summary": "Deni Avdija Injury Comes at Awkward Time for Blazers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija beats out Jokic and Doncic for exclusive NBA feat - The Jerusalem Post",
     "published": "2026-11-30T10:29:54+00:00",
     "summary": "Deni Avdija beats out Jokic and Doncic for exclusive NBA feat The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Deni Avdija goes down in pain as Portland stages stunning comeback against New Orleans - Ynetnews",
     "published": "2026-11-30T07:06:17+00:00",
     "summary": "Deni Avdija goes down in pain as Portland stages stunning comeback against New Orleans Ynetnews"
    }
   ]
  }
 ]
}
</input>