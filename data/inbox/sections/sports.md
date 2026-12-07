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
  "home": "Chicago Bulls",
  "away": "Brooklyn Nets",
  "kickoff_utc": "2026-12-08T01:00:00.000Z"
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
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T00:00:00Z",
     "home": "Den Haag",
     "away": "Excelsior",
     "status": "POSTPONED",
     "score": null
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T11:15:00Z",
     "home": "Heerenveen",
     "away": "Cambuur",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T11:30:00Z",
     "home": "Genoa",
     "away": "Torino",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-06T12:00:00Z",
     "home": "Burnley",
     "away": "Preston NE",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T13:00:00Z",
     "home": "Osasuna",
     "away": "Elche",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Go Ahead",
     "away": "Twente",
     "status": "FINISHED",
     "score": "3-2"
    },
    {
     "competition": "Eredivisie",
     "kickoff_utc": "2026-12-06T13:30:00Z",
     "home": "Ajax",
     "away": "Utrecht",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Lazio",
     "away": "Atalanta",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Everton",
     "away": "Fulham",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Troyes",
     "away": "Olympique Lyon",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T14:00:00Z",
     "home": "Newcastle",
     "away": "Sunderland",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T14:30:00Z",
     "home": "Schalke",
     "away": "Dortmund",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T15:15:00Z",
     "home": "Athletic",
     "away": "Real Madrid",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Amadora",
     "away": "Gil Vicente",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T15:30:00Z",
     "home": "Rio Ave",
     "away": "Casa Pia",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T16:15:00Z",
     "home": "Stade Rennais",
     "away": "Brest",
     "status": "FINISHED",
     "score": "4-3"
    },
    {
     "competition": "Bundesliga",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Elversberg",
     "away": "Stuttgart",
     "status": "FINISHED",
     "score": "5-2"
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-06T16:30:00Z",
     "home": "Tottenham",
     "away": "Arsenal",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T17:00:00Z",
     "home": "Juventus",
     "away": "Udinese",
     "status": "FINISHED",
     "score": "4-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T17:30:00Z",
     "home": "Getafe",
     "away": "Valencia",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T18:00:00Z",
     "home": "Estoril Praia",
     "away": "Vitória SC",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Milan",
     "away": "Parma",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Ligue 1",
     "kickoff_utc": "2026-12-06T19:45:00Z",
     "home": "Marseille",
     "away": "Nice",
     "status": "FINISHED",
     "score": "1-0"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-06T20:00:00Z",
     "home": "Atleti",
     "away": "Real Betis",
     "status": "FINISHED",
     "score": "5-6"
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-06T20:30:00Z",
     "home": "Famalicão",
     "away": "Acad. Viseu",
     "status": "FINISHED",
     "score": "3-1"
    }
   ],
   "today": [
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-07T17:30:00Z",
     "home": "Venezia FC",
     "away": "Sassuolo",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Serie A",
     "kickoff_utc": "2026-12-07T19:45:00Z",
     "home": "Fiorentina",
     "away": "Cagliari",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-07T20:00:00Z",
     "home": "Sevilla FC",
     "away": "Málaga",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Primeira Liga",
     "kickoff_utc": "2026-12-07T20:15:00Z",
     "home": "Alverca",
     "away": "Moreirense",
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
     "played": 14,
     "pts": 22,
     "gd": 0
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
      "kickoff_utc": "2026-11-29T15:15:00Z",
      "home": "Deportivo",
      "away": "Barça",
      "status": "FINISHED",
      "score": "1-5"
     },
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
     }
    ],
    "upcoming": [
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-08T20:00:00Z",
      "home": "Barça",
      "away": "Man City",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Primera Division",
      "kickoff_utc": "2026-12-12T17:30:00Z",
      "home": "Málaga",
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
    "home": "Houston Rockets",
    "away": "Phoenix Suns",
    "score": "121-110",
    "status": "Final"
   },
   {
    "home": "Utah Jazz",
    "away": "Milwaukee Bucks",
    "score": "136-109",
    "status": "Final"
   },
   {
    "home": "Cleveland Cavaliers",
    "away": "Orlando Magic",
    "score": "105-118",
    "status": "Final"
   },
   {
    "home": "New York Knicks",
    "away": "Washington Wizards",
    "score": "112-115",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "LA Clippers",
    "score": "105-104",
    "status": "Final"
   },
   {
    "home": "Oklahoma City Thunder",
    "away": "Los Angeles Lakers",
    "score": "113-117",
    "status": "Final"
   },
   {
    "home": "Denver Nuggets",
    "away": "Sacramento Kings",
    "score": "115-102",
    "status": "Final"
   }
  ],
  "games_today": [
   {
    "home": "Indiana Pacers",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-08T00:00:00Z"
   },
   {
    "home": "Toronto Raptors",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-08T00:30:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Brooklyn Nets",
    "score": null,
    "status": "2026-12-08T01:00:00Z"
   },
   {
    "home": "New Orleans Pelicans",
    "away": "Golden State Warriors",
    "score": null,
    "status": "2026-12-08T01:00:00Z"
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
     "title": "Scotland start and finish qualifying against Malta",
     "published": "2026-12-07T12:32:16+00:00",
     "summary": "Scotland will start and finish their Euro 2028 qualifying campaign against Malta, with the other Group J minnows, Latvia, being the first of the four opponents to visit Hampden Park on Monday, 29 March."
    },
    {
     "ref": "bbc_football#1",
     "title": "Pickford fined £86k for careless driving in Lamborghini",
     "published": "2026-12-07T12:04:07+00:00",
     "summary": "Everton and England goalkeeper Jordan Pickford has admitted driving without due care and attention."
    },
    {
     "ref": "bbc_football#2",
     "title": "Bellamy determined to lead co-hosts Wales to Euros",
     "published": "2026-12-07T11:49:36+00:00",
     "summary": "Craig Bellamy says leading Wales at a major finals remains a \"driving force\" for him in his remaining time as national team head coach."
    },
    {
     "ref": "bbc_football#3",
     "title": "Mourinho criticises VAR officials after Real red card",
     "published": "2026-12-07T11:31:46+00:00",
     "summary": "Real Madrid manager Jose Mourinho questions the consistency of VAR officials after they stepped in to send off Aurelien Tchouameni in his side's 1-1 draw with Atheltic Bilbao."
    },
    {
     "ref": "bbc_football#4",
     "title": "The England World Cup winner helping Cameroon's 'hidden' conflict zone",
     "published": "2026-12-07T11:16:18+00:00",
     "summary": "Danny Namaso won the Under-17 World Cup with England but is now playing for Cameroon and using his profile to boost youth football in a part of the country beset by conflict."
    },
    {
     "ref": "bbc_football#5",
     "title": "Bezos consortium wins approval to buy Liverpool stake",
     "published": "2026-12-07T11:09:03+00:00",
     "summary": "A consortium including Amazon founder Jeff Bezos and Facebook co-founder Eduardo Saverin wins approval from regulators to buy a stake in Liverpool."
    },
    {
     "ref": "bbc_football#6",
     "title": "Norwich boss Clement to take medical leave from club",
     "published": "2026-12-07T10:19:06+00:00",
     "summary": "Norwich City boss Philippe Clement will take a \"period of medical leave\" from his role as head coach, the Championship club have announced."
    },
    {
     "ref": "bbc_football#7",
     "title": "The young Lionesses with a point to prove before Brazil 2027",
     "published": "2026-12-07T09:56:51+00:00",
     "summary": "BBC Sport takes a look at the young Lionesses who need to impress England boss Sarina Wiegman before the 2027 Women's World Cup kicks off in June."
    },
    {
     "ref": "bbc_football#8",
     "title": "The young Lionesses with a point to prove before Brazil 2027",
     "published": "2026-12-07T09:56:51+00:00",
     "summary": "BBC Sport takes a look at the young Lionesses who need to impress England boss Sarina Wiegman before the 2027 Women's World Cup kicks off in June."
    },
    {
     "ref": "bbc_football#9",
     "title": "Which Premier League players are close to yellow-card suspensions?",
     "published": "2026-12-07T09:30:47+00:00",
     "summary": "A total of 26 players are at risk of a one-match ban in the 2026-27 Premier League."
    },
    {
     "ref": "bbc_football#10",
     "title": "The no pros - the EFL managers bucking the trend",
     "published": "2026-12-07T09:13:26+00:00",
     "summary": "BBC Sport highlights some of the head coaches in the EFL who are having success despite not having professional playing careers"
    },
    {
     "ref": "bbc_football#11",
     "title": "Denmark eye revenge over Scotland in Euro 2028 qualifying - Riemer",
     "published": "2026-12-07T08:26:52+00:00",
     "summary": "Denmark manager Brian Riemer says they will be out for revenge over Scotland, who they will face in Euro 2028 qualifying."
    },
    {
     "ref": "bbc_football#12",
     "title": "Denmark out for 'revenge' against Scotland - Riemer",
     "published": "2026-12-07T08:26:52+00:00",
     "summary": "Denmark manager Brian Riemer says they will be out for revenge over Scotland, who they will face in Euro 2028 qualifying."
    },
    {
     "ref": "bbc_football#13",
     "title": "Championship leaders Partick held - Scottish league highlights",
     "published": "2026-12-07T08:02:26+00:00",
     "summary": "Watch the goals as Partick Thistle and Dunfermline Athletic share the points at the top of the Scottish Championship, Ross County stretch their League 1 lead, while Stranraer and Clyde both win at the top of League 2."
    },
    {
     "ref": "bbc_football#14",
     "title": "Listen: What must Hibs do to halt Rangers' momentum?",
     "published": "2026-12-07T08:00:00+00:00",
     "summary": "A tactical look at Rangers, Hibs, Dundee Utd and the changing ideas of Scottish football."
    },
    {
     "ref": "bbc_football#15",
     "title": "'Barron future at Middlebrough in further doubt' - gossip",
     "published": "2026-12-07T07:41:34+00:00",
     "summary": "Connor Barron's future on loan to Middlesbrough from Rangers is cast in further doubt as Celtic place £25m price on Camilo Duran's head."
    },
    {
     "ref": "bbc_football#16",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-07T06:55:24+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#17",
     "title": "Is this the end for Wales' golden generation?",
     "published": "2026-12-07T05:28:22+00:00",
     "summary": "After the heavy defeat in the World Cup play-off final, are Wales at a changing of the guard moment with their golden generation of players?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Is this the end for Wales' golden generation?",
     "published": "2026-12-07T05:28:22+00:00",
     "summary": "After the heavy defeat in the World Cup play-off final, are Wales at a changing of the guard moment with their golden generation of players?"
    },
    {
     "ref": "bbc_football#19",
     "title": "Barnet avoid upset with extra-time victory over Plymouth Parkway",
     "published": "2026-12-07T00:12:23+00:00",
     "summary": "Charlie Lakin scored a 112th-minute winner for Barnet as the League Two leaders beat seventh-tier Plymouth Parkway 1-0 in the second round of the FA Cup."
    },
    {
     "ref": "bbc_football#20",
     "title": "Are we finally seeing the best of De Zerbi's Spurs?",
     "published": "2026-12-07T00:03:40+00:00",
     "summary": "Match of the Day's Danny Murphy speaks on how impressive Tottenham Hotspur played against Arsenal."
    },
    {
     "ref": "bbc_football#21",
     "title": "Were Sunderland 'lucky' with penalty decisions?",
     "published": "2026-12-07T00:03:34+00:00",
     "summary": "Danny Murphy analyses penalty major incidents during Sunderland's win over Newcastle United following protests from manager Matthias Jaissle."
    },
    {
     "ref": "bbc_football#22",
     "title": "Can anyone catch Arsenal in Premier League title race?",
     "published": "2026-12-06T23:45:07+00:00",
     "summary": "Danny Murphy and Toby Alderweireld discuss whether the Premier League title is \"Arsenal's to lose\" this season, with other teams unable to take advantage of their slip in form."
    },
    {
     "ref": "bbc_football#23",
     "title": "Football Daily",
     "published": "2026-12-06T23:34:00+00:00",
     "summary": "Joe Smith and Laurie Whitwell join Rick and Lloyd to discuss the Man United fan protests"
    },
    {
     "ref": "bbc_football#24",
     "title": "'We know what they're capable of now' - can Spurs push for Champions League?",
     "published": "2026-12-06T23:27:20+00:00",
     "summary": "Match of the Day pundit Danny Murphy explains why Tottenham's performance in Sunday's draw with Arsenal was so encouraging for their players and fans."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF Names American Airlines Official Airline Partner - https://safariindia.com/",
     "published": "2026-12-07T06:28:18+00:00",
     "summary": "Inter Miami CF Names American Airlines Official Airline Partner https://safariindia.com/"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Messi tops MLS salary list at €25.5m as Griezmann, Son and Embolo follow - 懂球帝",
     "published": "2026-12-07T04:03:00+00:00",
     "summary": "Messi tops MLS salary list at €25.5m as Griezmann, Son and Embolo follow 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "FC Cincinnati 3-5 Inter Miami: Messi Scores Twice - Football.com",
     "published": "2026-12-07T00:55:54+00:00",
     "summary": "FC Cincinnati 3-5 Inter Miami: Messi Scores Twice Football.com"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525 - Football.com",
     "published": "2026-12-06T22:27:58+00:00",
     "summary": "inter%2525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252525252520miami%2525 Football.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "Cristiano Ronaldo or Lionel Messi: One GOAT left out as Gianluigi Buffon names the best penalty taker he ev... - World Soccer Talk",
     "published": "2026-12-06T19:56:00+00:00",
     "summary": "Cristiano Ronaldo or Lionel Messi: One GOAT left out as Gianluigi Buffon names the best penalty taker he ev... World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Racing push to sign Rodrigo De Paul for 2027 rebuild as Milito leads talks - 懂球帝",
     "published": "2026-12-06T19:33:00+00:00",
     "summary": "Racing push to sign Rodrigo De Paul for 2027 rebuild as Milito leads talks 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Former Inter Miami teammate reveals incredible Lionel Messi anecdote: “I felt like Goku was there” - Pasión Fútbol",
     "published": "2026-12-06T17:02:00+00:00",
     "summary": "Former Inter Miami teammate reveals incredible Lionel Messi anecdote: “I felt like Goku was there” Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "A debate over Leo Messi and Cristiano Ronaldo ends in tragedy: Five young men face murder trial - MARCA",
     "published": "2026-12-06T16:24:10+00:00",
     "summary": "A debate over Leo Messi and Cristiano Ronaldo ends in tragedy: Five young men face murder trial MARCA"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Rodrigo De Paul moves closer to leaving Inter Miami as Lionel Messi could lose his key teammate in 2027 - Pasión Fútbol",
     "published": "2026-12-06T15:14:00+00:00",
     "summary": "Rodrigo De Paul moves closer to leaving Inter Miami as Lionel Messi could lose his key teammate in 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Inter Miami faces a lengthy offseason as Lionel Messi and his teammates prepare for a fresh start in 2027 - Pasión Fútbol",
     "published": "2026-12-06T15:10:00+00:00",
     "summary": "Inter Miami faces a lengthy offseason as Lionel Messi and his teammates prepare for a fresh start in 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Tevez on copying Messi's moves: \"I'd smash my face into the wall\" - LiveScore",
     "published": "2026-12-06T14:45:25+00:00",
     "summary": "Tevez on copying Messi's moves: \"I'd smash my face into the wall\" LiveScore"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Lionel Messi Net Worth Now: Inter Miami Star Hits $1.1 Billion as Billionaire Status Holds After Playoff Exit - International Business Times Australia",
     "published": "2026-12-06T13:16:01+00:00",
     "summary": "Lionel Messi Net Worth Now: Inter Miami Star Hits $1.1 Billion as Billionaire Status Holds After Playoff Exit International Business Times Australia"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "MLS Salary Figures Show Messi and Inter Miami's Lead - Football.com",
     "published": "2026-12-06T11:15:26+00:00",
     "summary": "MLS Salary Figures Show Messi and Inter Miami's Lead Football.com"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami CF Goals Stats 2023 (MLS): Over 2.5, BTTS and Clean Sheets | All Football - 懂球帝",
     "published": "2026-12-06T10:11:43+00:00",
     "summary": "Inter Miami CF Goals Stats 2023 (MLS): Over 2.5, BTTS and Clean Sheets | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "​Inter Miami coach: Messi is at peace after father's death - Bota Sot",
     "published": "2026-12-06T09:29:17+00:00",
     "summary": "​Inter Miami coach: Messi is at peace after father's death Bota Sot"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 - Tribuna.com",
     "published": "2026-12-06T06:58:29+00:00",
     "summary": "Rodrigo De Paul set to leave Inter Miami to wear the Racing shirt again in 2027 Tribuna.com"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "New England Revolution v Charlotte LIVE 12/12/2026 | Soccer - Flashscore.co.za",
     "published": "2026-12-06T06:37:40+00:00",
     "summary": "New England Revolution v Charlotte LIVE 12/12/2026 | Soccer Flashscore.co.za"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "David Beckham wanted Glazers out and gave green light for Man Utd takeover - The Mirror",
     "published": "2026-12-06T06:00:00+00:00",
     "summary": "David Beckham wanted Glazers out and gave green light for Man Utd takeover The Mirror"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Highlights Inter Miami CF vs New York City: Inter Miami CF 2-1 New York City, goals and key moments | All Football - 懂球帝",
     "published": "2026-12-06T03:37:51+00:00",
     "summary": "Highlights Inter Miami CF vs New York City: Inter Miami CF 2-1 New York City, goals and key moments | All Football 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Is he saying goodbye to Lionel Messi? Facundo Mura’s future at Inter Miami ahead of the 2027 season - Pasión Fútbol",
     "published": "2026-12-06T02:24:33+00:00",
     "summary": "Is he saying goodbye to Lionel Messi? Facundo Mura’s future at Inter Miami ahead of the 2027 season Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup - Pasión Fútbol",
     "published": "2026-12-06T00:21:06+00:00",
     "summary": "Neither Inter Miami nor Seattle Sounders: LAFC emerges as MLS’ top contender to win the 2027 Leagues Cup Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX - Pasión Fútbol",
     "published": "2026-12-06T00:18:35+00:00",
     "summary": "Leagues Cup 2027: The 18 qualified MLS teams and the biggest absences ahead of the clash against Liga MX Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami faces Rodrigo De Paul uncertainty: Three potential signings to strengthen Lionel Messi’s midfie... - Pasión Fútbol",
     "published": "2026-12-05T23:23:04+00:00",
     "summary": "Inter Miami faces Rodrigo De Paul uncertainty: Three potential signings to strengthen Lionel Messi’s midfie... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Tigre target Javier Mascherano as head coach for 2027 season - 懂球帝",
     "published": "2026-12-05T22:33:00+00:00",
     "summary": "Tigre target Javier Mascherano as head coach for 2027 season 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot - YSscores",
     "published": "2026-12-05T21:46:54+00:00",
     "summary": "Aroyo on Messi's arrival at Inter Miami: I felt li… | Yalla Shoot YSscores"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball - FantasyPros",
     "published": "2026-12-07T06:56:59+00:00",
     "summary": "Should I Trade Ben Saraf for Deni Avdija? | Fantasy Basketball FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Blazers Report Card: Staff Grades After 23 Games - Sports Illustrated",
     "published": "2026-12-06T17:00:01+00:00",
     "summary": "Blazers Report Card: Staff Grades After 23 Games Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench - ClutchPoints",
     "published": "2026-12-06T16:12:18+00:00",
     "summary": "Blazers star Deni Avdija’s NBA Cup frustrations break through in tense Damian Lillard moment on bench ClutchPoints"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss - CBS Sports",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Trail Blazers' Deni Avdija: Drops 23 in Saturday's loss CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija News: Drops 23 in Saturday's loss - RotoWire",
     "published": "2026-12-06T15:25:03+00:00",
     "summary": "Deni Avdija News: Drops 23 in Saturday's loss RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense - The Jerusalem Post",
     "published": "2026-12-06T14:42:30+00:00",
     "summary": "Deni Avdija and Portland eliminated from NBA Cup after a rough night on offense The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - NewsBreak: Local News & Alerts",
     "published": "2026-12-06T13:41:45+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies - FantasyPros",
     "published": "2026-12-06T13:29:55+00:00",
     "summary": "Deni Avdija posts near triple-double in Saturday's loss to Grizzlies FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange - AOL.com",
     "published": "2026-12-06T13:07:50+00:00",
     "summary": "‘Sign of a Good Team,’ ‘Nothing To See Here’ — Hoops Fans Refuse To Buy Into Trail Blazers Drama After Deni Avdija–Damian Lillard Bench Exchange AOL.com"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Avdija, Lillard Argue as Portland Exits NBA Cup - JFeed",
     "published": "2026-12-06T11:44:06+00:00",
     "summary": "Avdija, Lillard Argue as Portland Exits NBA Cup JFeed"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "The Jerusalem Post - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "The Jerusalem Post The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet - The Jerusalem Post",
     "published": "2026-12-06T11:36:47+00:00",
     "summary": "NBA star Jerami Grant arrives at game wearing keffiyeh, 'save Gaza' bracelet The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies - 懂球帝",
     "published": "2026-12-06T10:19:00+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exit NBA Cup to Grizzlies 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ - Ynetnews",
     "published": "2026-12-06T08:58:46+00:00",
     "summary": "Deni Avdija clashes with Damian Lillard as Portland exits NBA Cup: ‘Can he lead a title contender?’ Ynetnews"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss - NDTV Sports",
     "published": "2026-12-06T08:55:16+00:00",
     "summary": "'Make Those Damn Free Throws': Damian Lillard's Intense Exchange With Deni Avdija Catches Attention In Blazers Loss NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija gets the and-1 to fall - ESPN",
     "published": "2026-12-06T08:31:54+00:00",
     "summary": "Deni Avdija gets the and-1 to fall ESPN"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs - Click2Houston",
     "published": "2026-12-06T08:19:32+00:00",
     "summary": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs Click2Houston"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies - Rip City Project",
     "published": "2026-12-06T07:12:17+00:00",
     "summary": "Blazers need more shooting around Deni Avdija after NBA Cup loss to Grizzlies Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Portland Trail Blazers vs. Memphis Grizzlies in the NBA Cup: Dec. 5, 2026 - OregonLive.com",
     "published": "2026-12-06T06:18:11+00:00",
     "summary": "Portland Trail Blazers vs. Memphis Grizzlies in the NBA Cup: Dec. 5, 2026 OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs - KSAT",
     "published": "2026-12-06T06:17:26+00:00",
     "summary": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs KSAT"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs - Times Union",
     "published": "2026-12-06T05:38:38+00:00",
     "summary": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs Times Union"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs - WKMG",
     "published": "2026-12-06T05:31:22+00:00",
     "summary": "Grizzlies beat Trail Blazers 102-88 in NBA Cup to set up home semifinal against Spurs WKMG"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija with the hoop & harm, 12/05/2026 - Yahoo Sports",
     "published": "2026-12-06T05:27:37+00:00",
     "summary": "Deni Avdija with the hoop & harm, 12/05/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Winners and Losers From Blazers Defeat in NBA Cup Quarterfinals vs Grizzlies - Sports Illustrated",
     "published": "2026-12-06T05:27:35+00:00",
     "summary": "Winners and Losers From Blazers Defeat in NBA Cup Quarterfinals vs Grizzlies Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Grizzlies 102-88 Trail Blazers (6 Dec, 2026) Final Score - ESPN",
     "published": "2026-12-06T05:18:24+00:00",
     "summary": "Grizzlies 102-88 Trail Blazers (6 Dec, 2026) Final Score ESPN"
    }
   ]
  }
 ]
}
</input>