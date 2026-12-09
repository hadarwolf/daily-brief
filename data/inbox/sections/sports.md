Write the Sports section: 3-5 stories.

- Draw on European soccer (big-5 leagues, Champions League), Inter Miami / MLS, international soccer and the NBA.
- Arsenal and Barcelona always get a story if they played yesterday, play today or tomorrow, or have real news. Even on a quiet day, one story can cover where they stand: table, form and next fixture.
- Other clubs and leagues earn a slot only when their storyline is genuinely big.
- Include an NBA story only if there is meaningful NBA news. It may be the offseason.
- Results, fixtures and tables come from the structured data. Storylines come from the news feeds. Cite "football_data", "balldontlie" or "thesportsdb" as a source_ref when you use their data.
- Today is a match day for the reader's teams: [
 {
  "sport": "soccer",
  "competition": "UEFA Champions League",
  "home": "Arsenal",
  "away": "Real Madrid",
  "kickoff_utc": "2026-12-09T20:00:00Z"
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
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Viking",
     "away": "Feyenoord",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T17:45:00Z",
     "home": "Villarreal",
     "away": "Sabah FK",
     "status": "FINISHED",
     "score": "4-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Millwall",
     "away": "Sheffield Utd",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "QPR",
     "away": "Wolverhampton",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "West Brom",
     "away": "Cardiff",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Swansea",
     "away": "Bolton",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Blackburn",
     "away": "Norwich",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T19:45:00Z",
     "home": "Wrexham",
     "away": "Charlton",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Man United",
     "away": "RB Leipzig",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Aston Villa",
     "away": "PSG",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "West Ham",
     "away": "Middlesbrough",
     "status": "FINISHED",
     "score": "0-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Napoli",
     "away": "Club Brugge",
     "status": "FINISHED",
     "score": "2-1"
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
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "PAE AEK",
     "away": "Galatasaray",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Bayern",
     "away": "Slavia Praha",
     "status": "FINISHED",
     "score": "3-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Birmingham",
     "away": "Watford",
     "status": "FINISHED",
     "score": "3-3"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-08T20:00:00Z",
     "home": "Roma",
     "away": "Sporting CP",
     "status": "FINISHED",
     "score": "0-0"
    }
   ],
   "today": [
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Real Betis",
     "away": "Como 1907",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Sl. Bratislava",
     "away": "Shaktar",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-09T19:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Athletic",
     "status": "CANCELLED",
     "score": "0-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Lincoln City",
     "away": "Stoke",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Preston NE",
     "away": "Portsmouth",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Derby County",
     "away": "Bristol City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Arsenal",
     "away": "Real Madrid",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Stuttgart",
     "away": "Lille",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "PSV",
     "away": "Atleti",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Southampton",
     "away": "Burnley",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "RC Lens",
     "away": "Bodø/Glimt",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "LASK",
     "away": "Fenerbahçe",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Dortmund",
     "away": "Inter",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Liverpool",
     "away": "Porto",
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
     "played": 14,
     "pts": 31,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Man City",
     "played": 14,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Liverpool",
     "played": 14,
     "pts": 25,
     "gd": 6
    },
    {
     "pos": 4,
     "team": "Brighton Hove",
     "played": 14,
     "pts": 24,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Leeds United",
     "played": 14,
     "pts": 23,
     "gd": 7
    },
    {
     "pos": 6,
     "team": "Brentford",
     "played": 14,
     "pts": 22,
     "gd": 13
    }
   ],
   "Primera Division": [
    {
     "pos": 1,
     "team": "Barça",
     "played": 16,
     "pts": 45,
     "gd": 44
    },
    {
     "pos": 2,
     "team": "Real Madrid",
     "played": 16,
     "pts": 37,
     "gd": 25
    },
    {
     "pos": 3,
     "team": "Atleti",
     "played": 16,
     "pts": 34,
     "gd": 15
    },
    {
     "pos": 4,
     "team": "Real Betis",
     "played": 15,
     "pts": 30,
     "gd": 5
    },
    {
     "pos": 5,
     "team": "Sevilla FC",
     "played": 15,
     "pts": 25,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Real Sociedad",
     "played": 16,
     "pts": 22,
     "gd": -8
    }
   ],
   "Bundesliga": [
    {
     "pos": 1,
     "team": "Dortmund",
     "played": 12,
     "pts": 27,
     "gd": 10
    },
    {
     "pos": 2,
     "team": "Bayern",
     "played": 12,
     "pts": 26,
     "gd": 21
    },
    {
     "pos": 3,
     "team": "Leverkusen",
     "played": 12,
     "pts": 25,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Freiburg",
     "played": 12,
     "pts": 24,
     "gd": 11
    },
    {
     "pos": 5,
     "team": "RB Leipzig",
     "played": 12,
     "pts": 22,
     "gd": 16
    },
    {
     "pos": 6,
     "team": "Bremen",
     "played": 12,
     "pts": 19,
     "gd": 5
    }
   ],
   "Serie A": [
    {
     "pos": 1,
     "team": "Lazio",
     "played": 14,
     "pts": 36,
     "gd": 20
    },
    {
     "pos": 2,
     "team": "Roma",
     "played": 14,
     "pts": 33,
     "gd": 28
    },
    {
     "pos": 3,
     "team": "Inter",
     "played": 14,
     "pts": 33,
     "gd": 19
    },
    {
     "pos": 4,
     "team": "Milan",
     "played": 14,
     "pts": 33,
     "gd": 16
    },
    {
     "pos": 5,
     "team": "Como 1907",
     "played": 14,
     "pts": 29,
     "gd": 11
    },
    {
     "pos": 6,
     "team": "Frosinone",
     "played": 14,
     "pts": 24,
     "gd": 8
    }
   ],
   "Ligue 1": [
    {
     "pos": 1,
     "team": "PSG",
     "played": 13,
     "pts": 32,
     "gd": 17
    },
    {
     "pos": 2,
     "team": "Marseille",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 3,
     "team": "Paris FC",
     "played": 13,
     "pts": 24,
     "gd": 10
    },
    {
     "pos": 4,
     "team": "Olympique Lyon",
     "played": 13,
     "pts": 23,
     "gd": 6
    },
    {
     "pos": 5,
     "team": "Monaco",
     "played": 13,
     "pts": 23,
     "gd": 5
    },
    {
     "pos": 6,
     "team": "Lille",
     "played": 13,
     "pts": 22,
     "gd": 5
    }
   ]
  },
  "favorite_teams": {
   "arsenal": {
    "recent": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-11-29T16:30:00Z",
      "home": "Arsenal",
      "away": "Man City",
      "status": "FINISHED",
      "score": "2-2"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-02T20:15:00Z",
      "home": "Brentford",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-06T16:30:00Z",
      "home": "Tottenham",
      "away": "Arsenal",
      "status": "FINISHED",
      "score": "1-1"
     }
    ],
    "upcoming": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "TIMED",
      "score": null
     }
    ]
   },
   "barcelona": {
    "recent": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-02T20:30:00Z",
      "home": "Barça",
      "away": "Atleti",
      "status": "FINISHED",
      "score": "2-1"
     },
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
     }
    ],
    "upcoming": [
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
      "away": "Barça",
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
     }
    ]
   }
  }
 },
 "nba_data": {
  "games_last_night": [
   {
    "home": "Atlanta Hawks",
    "away": "Boston Celtics",
    "score": "97-111",
    "status": "Final"
   },
   {
    "home": "Memphis Grizzlies",
    "away": "San Antonio Spurs",
    "score": "91-109",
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
     "title": "First look: A fairy-tale comedy about a troll, a ghost and a witch",
     "published": "2026-12-25T15:36:04+00:00",
     "summary": "Unwrap the adaptation of Julia Donaldson and Axel Scheffler's story on Christmas Day"
    },
    {
     "ref": "bbc_football#1",
     "title": "Widow of Jota pays tribute at Anfield",
     "published": "2026-12-09T14:34:52+00:00",
     "summary": "Rute Cardoso lays a wreath to late Liverpool FC player Diogo Jota and his brother André Silva."
    },
    {
     "ref": "bbc_football#2",
     "title": "Spanish Supreme Court upholds Alves' rape acquittal",
     "published": "2026-12-09T14:21:07+00:00",
     "summary": "The acquittal of former Barcelona and Brazil right-back Dani Alves over a sexual assault charge is upheld by Spain's Supreme Court."
    },
    {
     "ref": "bbc_football#3",
     "title": "Concern or defiance? Man City fans' verdict on the club they love",
     "published": "2026-12-09T13:36:11+00:00",
     "summary": "How Manchester City fans view their club following the release of the full report into the 114 charges of financial irregularities."
    },
    {
     "ref": "bbc_football#4",
     "title": "Ex-Villa keeper Martinez says Birmingham is 'ugly' and like a 'cemetery'",
     "published": "2026-12-09T13:17:52+00:00",
     "summary": "Former Aston Villa goalkeeper Emi Martinez describes Birmingham as a \"cemetery\" as he compares the city to London."
    },
    {
     "ref": "bbc_football#5",
     "title": "Eriksen retires months after second collapse on pitch",
     "published": "2026-12-09T12:31:18+00:00",
     "summary": "Former Tottenham, Brentford and Manchester United midfielder Christian Eriksen retires from professional football at the age of 34."
    },
    {
     "ref": "bbc_football#6",
     "title": "Wycombe condemn 'misogynistic abuse' of referee",
     "published": "2026-12-09T11:22:34+00:00",
     "summary": "Wycombe Wanderers say they are \"disappointed\" to have to report an incident of \"misogynistic abuse\" of a match official."
    },
    {
     "ref": "bbc_football#7",
     "title": "Clement's absence 'a cloud' over Norwich - McLean",
     "published": "2026-12-09T11:06:36+00:00",
     "summary": "Norwich City captain says boss Philippe Clement's absence on medical grounds is a \"cloud hanging over everybody\" at the club."
    },
    {
     "ref": "bbc_football#8",
     "title": "England, Spain and Kaka - what to expect from Women's World Cup draw",
     "published": "2026-12-09T10:24:41+00:00",
     "summary": "The draw for the 2027 Women's World Cup in Brazil, full of Fifa pomp and pageantry, will take place in Rio de Janeiro on Friday."
    },
    {
     "ref": "bbc_football#9",
     "title": "Arsenal equaliser v Man City among VAR errors - Premier League panel",
     "published": "2026-12-09T10:22:54+00:00",
     "summary": "Arsenal's late equaliser at home to Manchester City should have been ruled out for a foul on Gianluigi Donnarumma, the KMI Panel has ruled."
    },
    {
     "ref": "bbc_football#10",
     "title": "How Bellingham is building a brand beyond the game",
     "published": "2026-12-09T08:26:17+00:00",
     "summary": "Jude Bellingham is developing a commercial identity that is becoming almost as significant as his footballing reputation. So just how big could his brand Bellingham become?"
    },
    {
     "ref": "bbc_football#11",
     "title": "What xG tells us about how well Premier League teams are playing",
     "published": "2026-12-09T08:24:05+00:00",
     "summary": "Which teams are actually playing well and who is in relegation trouble? BBC Sport examines xG in the Premier League to find out."
    },
    {
     "ref": "bbc_football#12",
     "title": "Podcast: Thistle's title test & the unstoppable Ross County",
     "published": "2026-12-09T08:00:00+00:00",
     "summary": "Ferocious Friday nights at Gayfield and Conor Sammon's plot to upset Ross County"
    },
    {
     "ref": "bbc_football#13",
     "title": "Dundee United prepare for possible Cameron recall to Rangers - gossip",
     "published": "2026-12-09T07:37:47+00:00",
     "summary": "Dundee United ponder possible January exit, former Celtic boss weighs in on transfers and St Johnstone attacker backed."
    },
    {
     "ref": "bbc_football#14",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-09T07:06:53+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#15",
     "title": "Loss to Barca shows how Man City have fallen behind - and they could fall further",
     "published": "2026-12-09T00:07:34+00:00",
     "summary": "Manchester City's Champions League defeat at Barcelona highlights how they have fallen behind Europe's elite and that gap could widen depending on the outcome of their financial breaches appeal."
    },
    {
     "ref": "bbc_football#16",
     "title": "Football Daily",
     "published": "2026-12-08T23:56:00+00:00",
     "summary": "Kelly Cates hosts reaction to Tuesday’s Champions League games."
    },
    {
     "ref": "bbc_football#17",
     "title": "No protests, but no win - Man Utd take precautions after fan unrest",
     "published": "2026-12-08T23:51:39+00:00",
     "summary": "Manchester United players were told to make their own way to Old Trafford for their Champions League draw with RB Leipzig, and to arrive four hours before kick-off."
    },
    {
     "ref": "bbc_football#18",
     "title": "Greedy Wrexham take nothing for granted amid upturn",
     "published": "2026-12-08T22:48:02+00:00",
     "summary": "\"Greedy\" Wrexham are taking nothing for granted amid their resurgence in the Championship, according to first team coach David Jones."
    },
    {
     "ref": "bbc_football#19",
     "title": "Man Utd keen on Spurs' Udogie - Wednesday's gossip",
     "published": "2026-12-08T21:06:21+00:00",
     "summary": "Destiny Udogie is on Man Utd's radar, Brighton's hopes of landing Alphadjo Cisse look doomed, Enzo Maresca's contract does not contain any clauses about Man City sanctions, plus more."
    },
    {
     "ref": "bbc_football#20",
     "title": "Why is Crystal Palace v Man United at 7pm on Sunday?",
     "published": "2026-12-08T16:52:06+00:00",
     "summary": "Crystal Palace host Manchester United on Sunday in a meeting between the Premier League's current bottom two"
    },
    {
     "ref": "bbc_football#21",
     "title": "Manchester City say their defence is irrefutable - this is their argument",
     "published": "2026-12-08T16:11:05+00:00",
     "summary": "BBC Sport looks at Manchester City's arguments as the club prepare to appeal against the Premier League's decision to charge them with breaking more than 100 financial rules."
    },
    {
     "ref": "bbc_football#22",
     "title": "Manager ins and outs - 2026-27",
     "published": "2026-12-08T16:07:51+00:00",
     "summary": "BBC Sport tracks all the manager ins and outs in the Premier League, Scottish Premiership, Women's Super League, English Football League and National League."
    },
    {
     "ref": "bbc_football#23",
     "title": "A Gray choice or the right tune for Bowie's Kilmarnock?",
     "published": "2026-12-08T15:51:56+00:00",
     "summary": "Kilmarnock took only four days to choose for David Gray as their new manager, but what does the former Hibernian head coach bring to Rugby Park and why has he been chosen?"
    },
    {
     "ref": "bbc_football#24",
     "title": "Football's hidden climate costs - could clubs go out of business?",
     "published": "2026-12-08T12:54:30+00:00",
     "summary": "A potential future financial threat to clubs is emerging as football grapples with rising weather-related costs, insurance pressures and the challenge of adapting to a changing climate."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Lionel Messi Joins LeBron James in Exclusive Club With Just Four Members - Sports Illustrated",
     "published": "2026-12-09T14:35:00+00:00",
     "summary": "Lionel Messi Joins LeBron James in Exclusive Club With Just Four Members Sports Illustrated"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "'Year by year' - Five takeaways from Lionel Messi's revealing interview as Inter Miami star confronts prospect of retirement - Goal.com",
     "published": "2026-12-09T13:33:41+00:00",
     "summary": "'Year by year' - Five takeaways from Lionel Messi's revealing interview as Inter Miami star confronts prospect of retirement Goal.com"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi Shuts Down Newell’s Old Boys Rumors, Commits to Inter Miami for 2027 Sprint Season - Yahoo Sports",
     "published": "2026-12-09T13:20:06+00:00",
     "summary": "Lionel Messi Shuts Down Newell’s Old Boys Rumors, Commits to Inter Miami for 2027 Sprint Season Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami's Lionel Messi has Struggled to Find Passion to Keep Playing Fútbol - Floridian Press",
     "published": "2026-12-09T13:05:48+00:00",
     "summary": "Inter Miami's Lionel Messi has Struggled to Find Passion to Keep Playing Fútbol Floridian Press"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Lionel Messi ready for break after 'extremely difficult' six months - The National",
     "published": "2026-12-09T11:24:17+00:00",
     "summary": "Lionel Messi ready for break after 'extremely difficult' six months The National"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Messi seeks break after 'extremely difficult' 2026 and confirms 2027 Inter Miami stay - 懂球帝",
     "published": "2026-12-09T10:50:00+00:00",
     "summary": "Messi seeks break after 'extremely difficult' 2026 and confirms 2027 Inter Miami stay 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Messi to remain with Inter Miami for 2027 season | The Guardian - newspaper - Magzter",
     "published": "2026-12-09T08:36:31+00:00",
     "summary": "Messi to remain with Inter Miami for 2027 season | The Guardian - newspaper Magzter"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Messi says 2026 was mediocre with Inter Miami, admits grief over father's death - 懂球帝",
     "published": "2026-12-09T07:50:00+00:00",
     "summary": "Messi says 2026 was mediocre with Inter Miami, admits grief over father's death 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "LA Galaxy (EMPEROR) v Inter Miami CF (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T05:23:46+00:00",
     "summary": "LA Galaxy (EMPEROR) v Inter Miami CF (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi on his father's death and his MLS season - KarloBag.eu",
     "published": "2026-12-09T05:02:10+00:00",
     "summary": "Lionel Messi on his father's death and his MLS season KarloBag.eu"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (HOLLYWOOD) v LA Galaxy (EMPEROR) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T04:25:30+00:00",
     "summary": "Inter Miami CF (HOLLYWOOD) v LA Galaxy (EMPEROR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "New York City FC (INFERNO) v Inter Miami CF (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T03:27:24+00:00",
     "summary": "New York City FC (INFERNO) v Inter Miami CF (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T03:27:23+00:00",
     "summary": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Messi to Stay in MLS Next Year, Cautious on Contract Extension - 조선일보",
     "published": "2026-12-09T03:08:37+00:00",
     "summary": "Messi to Stay in MLS Next Year, Cautious on Contract Extension 조선일보"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Messi Says He Takes Inter Miami Future \"Year by Year\" With Contract to 2028 - 懂球帝",
     "published": "2026-12-09T02:48:00+00:00",
     "summary": "Messi Says He Takes Inter Miami Future \"Year by Year\" With Contract to 2028 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T01:26:59+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Inter Miami CF (DANTE) v LA Galaxy (GLORY) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T01:26:54+00:00",
     "summary": "Inter Miami CF (DANTE) v LA Galaxy (GLORY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Alex Bono and Tim Parker accuse Inter Miami of receiving referee favouritism - 懂球帝",
     "published": "2026-12-09T01:02:00+00:00",
     "summary": "Alex Bono and Tim Parker accuse Inter Miami of receiving referee favouritism 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Whitecaps FC (FAITH) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T00:14:39+00:00",
     "summary": "Whitecaps FC (FAITH) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Lionel Messi and Inter Miami accused of getting special treatment as two MLS rivals make explosive refereei... - World Soccer Talk",
     "published": "2026-12-09T00:02:18+00:00",
     "summary": "Lionel Messi and Inter Miami accused of getting special treatment as two MLS rivals make explosive refereei... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Inter Miami CF (EXECUTIONER) v New York City FC (EDEN) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T23:34:21+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v New York City FC (EDEN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Inter Miami CF (EXECUTIONER) v Atlanta United (SALAMANDER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:10+00:00",
     "summary": "Inter Miami CF (EXECUTIONER) v Atlanta United (SALAMANDER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "New York City FC (EDEN) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:09+00:00",
     "summary": "New York City FC (EDEN) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "LA Galaxy (THREAT) v Inter Miami CF (EXECUTIONER) Odds - FanDuel Sportsbook",
     "published": "2026-12-08T22:48:09+00:00",
     "summary": "LA Galaxy (THREAT) v Inter Miami CF (EXECUTIONER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Lionel Messi reflects on Inter Miami’s mistakes in disappointing 2026 season, sets goals for 2027 sprint se... - World Soccer Talk",
     "published": "2026-12-08T22:14:52+00:00",
     "summary": "Lionel Messi reflects on Inter Miami’s mistakes in disappointing 2026 season, sets goals for 2027 sprint se... World Soccer Talk"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Mavericks face the Trail Blazers on 3-game losing streak - FOX Sports",
     "published": "2026-12-09T07:03:45+00:00",
     "summary": "Mavericks face the Trail Blazers on 3-game losing streak FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks - 懂球帝",
     "published": "2026-12-09T04:49:00+00:00",
     "summary": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Which Trail Blazers Players Should be Untouchable in Trade Talks? - Blazer's Edge",
     "published": "2026-12-09T04:36:00+00:00",
     "summary": "Which Trail Blazers Players Should be Untouchable in Trade Talks? Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy - 懂球帝",
     "published": "2026-12-09T02:33:00+00:00",
     "summary": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers vs. Mavericks - Live Score - December 10, 2026 - FOX Sports",
     "published": "2026-12-08T20:09:00+00:00",
     "summary": "Trail Blazers vs. Mavericks - Live Score - December 10, 2026 FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "NBA REPORT Cards Deni Avdija - Yahoo Sports",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Blazers’ Blockbuster Anthony Davis Trade Idea Could Swap One Damian Lillard Playoff Tormentor for Another - roundtable.io",
     "published": "2026-12-08T19:51:06+00:00",
     "summary": "Blazers’ Blockbuster Anthony Davis Trade Idea Could Swap One Damian Lillard Playoff Tormentor for Another roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Can the Wizards Get Deni Avdija Back? - Audacy",
     "published": "2026-12-08T17:15:57+00:00",
     "summary": "Can the Wizards Get Deni Avdija Back? Audacy"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Why The Blazers’ Conflict Has Been Blown Out Of Proportion - Yahoo Sports",
     "published": "2026-12-08T17:11:07+00:00",
     "summary": "Why The Blazers’ Conflict Has Been Blown Out Of Proportion Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic - Yahoo Sports",
     "published": "2026-12-08T13:00:35+00:00",
     "summary": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' - HoopsHype",
     "published": "2026-12-08T09:25:00+00:00",
     "summary": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss - 懂球帝",
     "published": "2026-12-08T08:34:00+00:00",
     "summary": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ - Blazer's Edge",
     "published": "2026-12-08T03:37:00+00:00",
     "summary": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' - OregonLive.com",
     "published": "2026-12-08T02:52:00+00:00",
     "summary": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Nori aims to strengthen the connection between Morant and Avdija · BlazersArgento - Howl.Link",
     "published": "2026-12-08T00:58:23+00:00",
     "summary": "Nori aims to strengthen the connection between Morant and Avdija · BlazersArgento Howl.Link"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' - HoopsHype",
     "published": "2026-12-08T00:43:00+00:00",
     "summary": "Deni Avdija on heated timeout exchange with Damian Lillard: 'I think it's very healthy' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard - Heavy.com",
     "published": "2026-12-07T23:02:45+00:00",
     "summary": "Trail Blazers Star Deni Avdija Explains Heated Exchange with Damian Lillard Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers - NBA.com",
     "published": "2026-12-07T21:43:55+00:00",
     "summary": "Deni Avdija Media Availability | Dec. 7, 2026 | Portland Trail Blazers NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Sengun, Wagner named NBA Players of the Week for Week 7 - 懂球帝",
     "published": "2026-12-07T20:47:00+00:00",
     "summary": "Sengun, Wagner named NBA Players of the Week for Week 7 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "What First-Quarter Grade Do You Give the Blazers? - Blazer's Edge",
     "published": "2026-12-07T19:22:40+00:00",
     "summary": "What First-Quarter Grade Do You Give the Blazers? Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Israel’s First NBA All-Star: Can Avdija Repeat? - The Times of Israel",
     "published": "2026-12-07T16:40:00+00:00",
     "summary": "Israel’s First NBA All-Star: Can Avdija Repeat? The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "NBA MVP Ladder 2026-27: Weekly MVP Race Rankings - TalkBasket.net",
     "published": "2026-12-07T08:00:00+00:00",
     "summary": "NBA MVP Ladder 2026-27: Weekly MVP Race Rankings TalkBasket.net"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T06:56:59+00:00",
     "summary": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball FantasyPros"
    }
   ]
  }
 ]
}
</input>