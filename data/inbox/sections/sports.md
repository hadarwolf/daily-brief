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
  "home": "Washington Wizards",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-26T18:00:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Brooklyn Nets",
  "away": "New Orleans Pelicans",
  "kickoff_utc": "2026-12-26T23:00:00.000Z"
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Sheffield Utd",
     "away": "Middlesbrough",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Aston Villa",
     "away": "Leeds United",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T12:30:00Z",
     "home": "Bolton",
     "away": "Burnley",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Stoke",
     "away": "Wrexham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Blackburn",
     "away": "Birmingham",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Everton",
     "away": "Sunderland",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Lincoln City",
     "away": "West Brom",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Wolverhampton",
     "away": "Swansea",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Fulham",
     "away": "Brighton Hove",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Charlton",
     "away": "Southampton",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Portsmouth",
     "away": "Watford",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Cardiff",
     "away": "Millwall",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Ipswich Town",
     "away": "Brentford",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "West Ham",
     "away": "Norwich",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Preston NE",
     "away": "Derby County",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "QPR",
     "away": "Bristol City",
     "status": "SCHEDULED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T15:00:00Z",
     "home": "Tottenham",
     "away": "Bournemouth",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T17:30:00Z",
     "home": "Hull City",
     "away": "Liverpool",
     "status": "TIMED",
     "score": null
    },
    {
     "competition": "Premier League",
     "kickoff_utc": "2026-12-26T20:00:00Z",
     "home": "Newcastle",
     "away": "Man City",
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
    "home": "New York Knicks",
    "away": "San Antonio Spurs",
    "score": "91-93",
    "status": "Final"
   },
   {
    "home": "Boston Celtics",
    "away": "Miami Heat",
    "score": "131-85",
    "status": "Final"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Philadelphia 76ers",
    "score": "104-126",
    "status": "Final"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Oklahoma City Thunder",
    "score": "107-112",
    "status": "4th Qtr"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-26T03:30:00Z"
   }
  ],
  "games_today": [
   {
    "home": "Washington Wizards",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-26T18:00:00Z"
   },
   {
    "home": "Atlanta Hawks",
    "away": "Charlotte Hornets",
    "score": null,
    "status": "2026-12-26T20:30:00Z"
   },
   {
    "home": "Utah Jazz",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-26T22:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-26T23:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-27T00:00:00Z"
   },
   {
    "home": "Chicago Bulls",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-27T01:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Phoenix Suns",
    "score": null,
    "status": "2026-12-27T01:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Memphis Grizzlies",
    "score": null,
    "status": "2026-12-27T03:30:00Z"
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
     "title": "66 goals in 10 games - the most remarkable day in English football history?",
     "published": "2026-12-25T12:02:24+00:00",
     "summary": "If you're on social media at this time of year, it's almost impossible to avoid a screenshot of the football results for Boxing Day 1963."
    },
    {
     "ref": "bbc_football#1",
     "title": "Who will be football's winners and losers in 2027? BBC Sport predictions",
     "published": "2026-12-24T23:02:45+00:00",
     "summary": "BBC Sport predict who will be the big winners and losers this season in the Premier League, WSL, Europe and Women's World Cup."
    },
    {
     "ref": "bbc_football#2",
     "title": "Arsenal back in for Vinicius Jr - Friday's gossip",
     "published": "2026-12-24T18:59:18+00:00",
     "summary": "Arsenal targeting January move for Vinicius Jr after failed summer deal, Roma interested in Chelsea's Jamie Gittens, Manchester United hoping to wrap up deal for Louis Page, plus more."
    },
    {
     "ref": "bbc_football#3",
     "title": "'It's all emotions' - Hampden upset clouds Edinburgh derby calls",
     "published": "2026-12-24T16:49:14+00:00",
     "summary": "Hearts are strong favourites going into Sunday's meeting with Hibernian at Tynecastle, but recent Edinburgh derbies have kept us guessing."
    },
    {
     "ref": "bbc_football#4",
     "title": "'Four years of highs and lows' - Richarlison leaves Spurs in £10m deal",
     "published": "2026-12-24T16:25:39+00:00",
     "summary": "Brazil striker Richarlison will join Trabzonspor from Tottenham in a deal worth up to £10m on 1 January."
    },
    {
     "ref": "bbc_football#5",
     "title": "Buoyant Boro, Moylan & Morrison excel - Parkin's half-term Championship report",
     "published": "2026-12-24T15:38:55+00:00",
     "summary": "Final Score pundit Sam Parkin puts together his top performers in the Championship so far this campaign."
    },
    {
     "ref": "bbc_football#6",
     "title": "The big Boxing Day Scottish Premiership questions",
     "published": "2026-12-24T15:35:15+00:00",
     "summary": "The key talking points as 10 Scottish Premiership teams feature on Boxing Day, including top two Rangers and Celtic."
    },
    {
     "ref": "bbc_football#7",
     "title": "Sutton's predictions v Everything Everything drummer Michael Spearman",
     "published": "2026-12-24T13:56:24+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on Everything Everything drummer Michael Spearman, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#8",
     "title": "Southampton have done enough talking - Scienza",
     "published": "2026-12-24T13:49:45+00:00",
     "summary": "Leo Scienza believes that Southampton have \"done enough talking\" and must knuckle down if they are to turn around their poor away form."
    },
    {
     "ref": "bbc_football#9",
     "title": "Barry to remain with England as Ipswich move off",
     "published": "2026-12-24T12:59:24+00:00",
     "summary": "Anthony Barry will remain as England assistant manager after talks for him to become the new Ipswich Town head coach were ended."
    },
    {
     "ref": "bbc_football#10",
     "title": "Quiz: Can you guess our EFL festive footballers XI?",
     "published": "2026-12-24T12:12:02+00:00",
     "summary": "Can you guess our EFL Festive Footballer XI?"
    },
    {
     "ref": "bbc_football#11",
     "title": "Liverpool favour Fajardo as new technical director",
     "published": "2026-12-24T12:01:03+00:00",
     "summary": "Real Betis sporting director Manu Fajardo is expected to become Liverpool's technical director after the January transfer window."
    },
    {
     "ref": "bbc_football#12",
     "title": "Norwich appoint Tomasson head coach in Clement's absence",
     "published": "2026-12-24T12:00:35+00:00",
     "summary": "Norwich City appoint Jon Dahl Tomasson as head coach while Philippe Clement undergoes treatment for cancer."
    },
    {
     "ref": "bbc_football#13",
     "title": "'Right place for me' - winger Gassama extends Rangers stay",
     "published": "2026-12-24T10:04:16+00:00",
     "summary": "Djeidi Gassama signs a new contract with Rangers, keeping the winger at Ibrox until the summer of 2030."
    },
    {
     "ref": "bbc_football#14",
     "title": "'Right place for me' - winger Gassama extends Rangers stay",
     "published": "2026-12-24T10:04:16+00:00",
     "summary": "Djeidi Gassama signs a new contract with Rangers, keeping the winger at Ibrox until the summer of 2030."
    },
    {
     "ref": "bbc_football#15",
     "title": "EFL preview: Boro going up? McClaren going down?",
     "published": "2026-12-24T08:26:09+00:00",
     "summary": "BBC Sport picks five key talking points from the EFL for Boxing Day."
    },
    {
     "ref": "bbc_football#16",
     "title": "Podcast: Previewing the festive fixtures",
     "published": "2026-12-24T08:00:00+00:00",
     "summary": "Can Rangers stay top? Plus Celtic's midfield dilemma and Edinburgh derby pressure."
    },
    {
     "ref": "bbc_football#17",
     "title": "Chasing Messi and solving No 9 issue - inside Raphinha's brilliant season",
     "published": "2026-12-24T07:57:18+00:00",
     "summary": "Raphinha is on track to beat Lionel Messi's record La Liga goalscoring season - how has he adapted so well to being Barcelona's striker?"
    },
    {
     "ref": "bbc_football#18",
     "title": "Triumph, heartache & towels - Welsh football's year",
     "published": "2026-12-24T07:40:37+00:00",
     "summary": "BBC Sport Wales takes a light-hearted look back at the big moments in Welsh football in 2026."
    },
    {
     "ref": "bbc_football#19",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-24T06:22:07+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#20",
     "title": "Yeboah, Asprilla, Wanchope - who is your club's cult hero?",
     "published": "2026-12-24T06:20:16+00:00",
     "summary": "Every club has a cult hero. We've remembered 10 of the Premier League's greatest, and would love to hear your stories, too."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "En vivo: Thunder y Timberwolves, en duelo muy parejo",
     "published": "2026-12-26T05:22:56+00:00",
     "summary": "La Navidad sigue en la NBA y Oaklahoma City visita a Minnesota, en un duelo entre dos equipos dentro del Top-10 del Oeste en la NBA."
    },
    {
     "ref": "espn_nba#1",
     "title": "Histórico: LeBron James enfrentó a Bronny, su hijo, en el triunfo de los 76ers contra los Lakers",
     "published": "2026-12-26T04:00:33+00:00",
     "summary": "Nunca antes en la historia de la NBA padre e hijo se habían enfrentado en un partido."
    },
    {
     "ref": "espn_nba#2",
     "title": "¿Qué pasó con los camisetas de la NBA del Día de Navidad?",
     "published": "2026-12-26T02:41:47+00:00",
     "summary": "Por un breve momento, los suéteres navideños se convirtieron en camisetas de la NBA y los equipos usaron ropa navideña especial. Recordamos dicha tendencia de moda."
    },
    {
     "ref": "espn_nba#3",
     "title": "NBA en Navidad: Juegos que cumplieron con las expectativas",
     "published": "2026-12-26T02:41:47+00:00",
     "summary": "De Kobe contra Shaq a Warriors-Lakers, repasamos algunos de los partidos de la NBA en Navidad que no decepcionaron."
    },
    {
     "ref": "espn_nba#4",
     "title": "Trent firmará con Blazers tras ser liberado por Bucks",
     "published": "2026-12-26T00:17:15+00:00",
     "summary": "Bucks y los representantes de Gary Trent Jr. han acordado su desvinculación, y Trent tiene ahora la intención de firmar un contrato con Blazers, según fuentes."
    },
    {
     "ref": "espn_nba#5",
     "title": "Knicks dan a Towns extensión de 4 años y $220M",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "Los Knicks y Karl-Anthony Towns, ha acordado una extensión de contrato de cuatro años y $220 millones de dólares que se extiende hasta 2030-31"
    },
    {
     "ref": "espn_nba#6",
     "title": "Luka Doncic (cuádriceps), baja ante 76ers",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "El enfrentamiento de Navidad entre Lakers y 76ers no contará con una de las mayores estrellas del encuentro, Luka Doncic"
    },
    {
     "ref": "espn_nba#7",
     "title": "DeRozan y Nuggets exploran posible separación",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "DeMar DeRozan permanecerá alejado de los Nuggets mientras ambas partes trabajan en una posible separación"
    },
    {
     "ref": "espn_nba#8",
     "title": "Jaylen Brown se asocia con ANTA, fuentes",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "La estrella de los 76ers, Jaylen Brown, se asoció con la empresa china ANTA para impulsar a nivel global su marca 741 Performance, según fuentes a ESPN."
    },
    {
     "ref": "espn_nba#9",
     "title": "Anthony Edwards ya entrena; volvería en enero",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "Anthony Edwards comenzó a entrenar en cancha y tiene como objetivo volver a la acción con los Timberwolvles entre mediados y finales de enero"
    },
    {
     "ref": "espn_nba#10",
     "title": "Durant espera solucionar conflicto con Nike",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "Kevin Durant afirma que su \"corazón está con Nike en todo momento\", días después de que la marca rescindiera su contrato."
    },
    {
     "ref": "espn_nba#11",
     "title": "Charter y Spectrum demandan a Lakers",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "Charter Communications, Spectrum SportsNet presentaron una demanda contra Los Angeles Lakers ante un tribunal federal."
    },
    {
     "ref": "espn_nba#12",
     "title": "LeBron finaliza participación con Futures League",
     "published": "2026-12-26T00:04:16+00:00",
     "summary": "LeBron James reafirmó su compromiso con Nike el miércoles, al anunciar que pondrá fin a su participación en la Futures League"
    },
    {
     "ref": "espn_nba#13",
     "title": "NBA: Ranking de los juegos de Navidad 2026",
     "published": "2026-12-25T18:16:16+00:00",
     "summary": "Clasificamos los cinco partidos de la NBA en Navidad, incluyendo la revancha de las Finales entre Spurs-Knicks, y el regreso de LeBron James a Lakers."
    },
    {
     "ref": "espn_nba#14",
     "title": "La NBA, a pleno antes de Navidad: décimo triunfo de Celtics y alarma por Doncic",
     "published": "2026-12-24T19:36:01+00:00",
     "summary": "Además, los Spurs ganaron en Brooklyn, Flagg brilló con 39 puntos y 15 asistencias y perdieron los Lakers, los Knicks, los Sixers y el Heat."
    },
    {
     "ref": "espn_nba#15",
     "title": "Nuggets cambian a Aaron Gordon a los Clippers: ¿Qué equipo ganó en el traspaso?",
     "published": "2026-12-24T16:08:36+00:00",
     "summary": "Analizamos el acuerdo que envió a Aaron Gordon, Zeke Nnaji y selecciones a los Clippers a cambio de Rui Hachimura, Derrick Jones Jr. y Kris Dunn."
    },
    {
     "ref": "espn_nba#16",
     "title": "Las Vegas completa el póker con la llegada de la NBA",
     "published": "2026-12-24T16:06:24+00:00",
     "summary": "El dueño de ambos equipos forma parte del grupo que llevará el basquetbol de la NBA a Las Vegas en la temporada 2029-30."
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
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Portland Thorns striker Sophia Wilson won't be returning to the club for the 2027 season, she announced Wednesday."
    },
    {
     "ref": "espn_soccer#1",
     "title": "Pochettino demands 'warriors' in Man United January transfer push",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Mauricio Pochettino only wants to sign \"warriors\" as rock-bottom Manchester United look to the January transfer window to help turn their season around."
    },
    {
     "ref": "espn_soccer#2",
     "title": "Spurs' De Zerbi on struggling Solanke: 'I hugged him many times'",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Roberto De Zerbi has acknowledged Tottenham forward Dominic Solanke is struggling for confidence after a run of one goal in nine matches."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Lammens insists Man United vs. Forest is 'most important of our lives'",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Senne Lammens says bottom-placed Manchester United must approach the Nottingham Forest clash as the \"most important game of our lives.\""
    },
    {
     "ref": "espn_soccer#4",
     "title": "Maresca: City need to recover early-season form to challenge Arsenal",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Manchester City manager Enzo Maresca admits his side need to rediscover their early-season consistency if they are to challenge for honours."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Ronaldo scores 992nd career goal as Al Nassr win Saudi Super Cup",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "Cristiano Ronaldo scored a second-half penalty as Al Nassr beat Al Ahli 3-1 to win the Saudi Super Cup on Wednesday."
    },
    {
     "ref": "espn_soccer#6",
     "title": "Lightning strike kills 6, injures 11 at South Africa soccer tournament",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "A lightning strike killed six people, including amateur soccer players, and injured at least 11 others during a tournament in northern South Africa."
    },
    {
     "ref": "espn_soccer#7",
     "title": "Morocco confirms 2023 WWC champion Jorge Vilda's exit two months after replacement",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "The Moroccan Football Federation announced on Thursday the end of Jorge Vilda's tenure as head coach of the Morocco women's national team."
    },
    {
     "ref": "espn_soccer#8",
     "title": "👕 Bah! Humbug! Rating 2026's ugliest Christmas soccer sweaters",
     "published": "2026-12-25T22:48:22+00:00",
     "summary": "It's the most wonderful time of the year! We peruse the most stylish and garish sweaters that soccer clubs have made for fans to wear over the holidays."
    },
    {
     "ref": "espn_soccer#9",
     "title": "The 50 best women's soccer players in the world for 2026, ranked!",
     "published": "2026-12-25T17:48:19+00:00",
     "summary": "With just six months until the Women's World Cup, we rank the world's best players with help from an expert voting panel of renowned coaches, sporting directors and analysts."
    },
    {
     "ref": "espn_soccer#10",
     "title": "Women's Champions League Power Rankings: Lyonnes take top spot, Arsenal fall",
     "published": "2026-12-25T17:48:19+00:00",
     "summary": "This season's Women's Champions League is headed to the knockout stages. So which teams stand a chance of lifting the trophy?"
    },
    {
     "ref": "espn_soccer#11",
     "title": "Hiring Martínez as USMNT coach is a big risk for these three reasons",
     "published": "2026-12-25T12:47:28+00:00",
     "summary": "If Martinez is going to be a successful USMNT coach, he'll need do three things we've never seen him do before."
    },
    {
     "ref": "espn_soccer#12",
     "title": "Transfer rumors, news: Arsenal eye Vinícius Júnior loan move",
     "published": "2026-12-25T08:38:12+00:00",
     "summary": "Real Madrid winger Vinícius Júnior could leave on loan in January, which has Arsenal interested again. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#13",
     "title": "Vancouver's glory, Messi MVP and Cavan Sullivan: 2026 MLS season in review",
     "published": "2026-12-25T08:30:13+00:00",
     "summary": "The 2026 MLS season ended with the Vancouver Whitecaps taking home the cup, though it has been a campaign to remember for a number of reasons."
    },
    {
     "ref": "espn_soccer#14",
     "title": "The MLS season is over. Now what? Inside the first days of the offseason",
     "published": "2026-12-25T08:30:13+00:00",
     "summary": "The 2026 MLS season just ended, but there's plenty of roster building to do before teams' front offices can leave for offseason vacations."
    },
    {
     "ref": "espn_soccer#15",
     "title": "ESPN FC's favorite home, away and third kits from Premier League clubs",
     "published": "2026-12-25T08:29:37+00:00",
     "summary": "We voted on our favorite home, away and third kits from the biggest Premier League clubs to come up with ESPN's favorite shirts."
    },
    {
     "ref": "espn_soccer#16",
     "title": "Brazil's clubs rule South America. Why is the national team so far behind Argentina?",
     "published": "2026-12-25T05:05:52+00:00",
     "summary": "Why can't Brazil translate its club-team success to international competitions like the World Cup?"
    },
    {
     "ref": "espn_soccer#17",
     "title": "Soccer's hottest teams at end of 2026: Can anyone stop Real Madrid or Barcelona?",
     "published": "2026-12-24T18:56:38+00:00",
     "summary": "Is there any team hotter in world soccer right now than Real Madrid? Bill Connelly crunches the numbers to tell us the most in-form European teams over Christmas."
    },
    {
     "ref": "espn_soccer#18",
     "title": "The Premier League has a transfer market bubble ... and it's going to pop",
     "published": "2026-12-24T14:59:28+00:00",
     "summary": "Soccer's transfer window has been fueled by player trading and fee inflation for years as teams use it to offset their spending. But now that bubble looks set to pop, and it won't be pretty when it does."
    },
    {
     "ref": "espn_soccer#19",
     "title": "January transfer needs for all 20 Premier League teams",
     "published": "2026-12-24T14:59:28+00:00",
     "summary": "The Premier League season is nearing its midway point, but what should your team be focusing on ahead of the January transfer window?"
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami Could Sign Sergio Rochet and Reconsider Dayne St. Clair’s Future for 2027 - Pasión Fútbol",
     "published": "2026-12-26T00:00:00+00:00",
     "summary": "Inter Miami Could Sign Sergio Rochet and Reconsider Dayne St. Clair’s Future for 2027 Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "New York City FC (HAYMAKER) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-25T23:09:01+00:00",
     "summary": "New York City FC (HAYMAKER) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "Lionel Messi Net Worth 2026: Inter Miami Salary, Contract and MVP Record - BBN Times",
     "published": "2026-12-25T22:58:24+00:00",
     "summary": "Lionel Messi Net Worth 2026: Inter Miami Salary, Contract and MVP Record BBN Times"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lionel Messi’s best games of 2026: Top performances with Argentina and Inter Miami - World Soccer Talk",
     "published": "2026-12-25T22:00:00+00:00",
     "summary": "Lionel Messi’s best games of 2026: Top performances with Argentina and Inter Miami World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "LA Galaxy (GRIMACE) v Inter Miami CF (RIVAL) Odds - FanDuel Sportsbook",
     "published": "2026-12-25T21:32:42+00:00",
     "summary": "LA Galaxy (GRIMACE) v Inter Miami CF (RIVAL) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Lionel Messi sets new records with Inter Miami and Argentina in 2026 - Soy Futbol",
     "published": "2026-12-25T20:52:20+00:00",
     "summary": "Lionel Messi sets new records with Inter Miami and Argentina in 2026 Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "MLS Reschedules Inter Miami Match Against Chicago Fire Due to Concacaf Champions Cup Fixtures - Soy Futbol",
     "published": "2026-12-25T20:46:19+00:00",
     "summary": "MLS Reschedules Inter Miami Match Against Chicago Fire Due to Concacaf Champions Cup Fixtures Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Lionel Messi stats 2026: goals, assists and appearances - VAVEL.com",
     "published": "2026-12-25T20:36:14+00:00",
     "summary": "Lionel Messi stats 2026: goals, assists and appearances VAVEL.com"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Records broken by Lionel Messi in 2026: His year with Inter Miami and Argentina - World Soccer Talk",
     "published": "2026-12-25T18:00:00+00:00",
     "summary": "Records broken by Lionel Messi in 2026: His year with Inter Miami and Argentina World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi’s 2026: Goals, titles, best and worst moments with Argentina and Inter Miami - Bolavip US",
     "published": "2026-12-25T17:00:00+00:00",
     "summary": "Lionel Messi’s 2026: Goals, titles, best and worst moments with Argentina and Inter Miami Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Cristiano Ronaldo is more clinical from the penalty spot in finals than Lionel Messi - Bolavip US",
     "published": "2026-12-25T15:47:47+00:00",
     "summary": "Cristiano Ronaldo is more clinical from the penalty spot in finals than Lionel Messi Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Cristiano Ronaldo vs Lionel Messi’s titles in 2026: Who finishes the year with more trophies? - World Soccer Talk",
     "published": "2026-12-25T15:08:00+00:00",
     "summary": "Cristiano Ronaldo vs Lionel Messi’s titles in 2026: Who finishes the year with more trophies? World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Billionaire Lionel Messi now owns two Spanish clubs and six hotels - Billionaires.Africa",
     "published": "2026-12-25T14:40:57+00:00",
     "summary": "Billionaire Lionel Messi now owns two Spanish clubs and six hotels Billionaires.Africa"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Neymar’s 2026: Goals, best and toughest moments with Brazil and Santos this year - Bolavip US",
     "published": "2026-12-25T14:00:00+00:00",
     "summary": "Neymar’s 2026: Goals, best and toughest moments with Brazil and Santos this year Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Los Angeles FC (crinner) vs Inter Miami CF (Smetana) on 25 Dec, 08:12 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-25T07:31:40+00:00",
     "summary": "Los Angeles FC (crinner) vs Inter Miami CF (Smetana) on 25 Dec, 08:12 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "River Plate set January 5 pre-season start ahead of Inter Miami CF friendly - 懂球帝",
     "published": "2026-12-24T22:10:00+00:00",
     "summary": "River Plate set January 5 pre-season start ahead of Inter Miami CF friendly 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer - WebWire",
     "published": "2026-12-24T19:41:28+00:00",
     "summary": "Homegrown Defender Noah Allen Joins Chicago Fire FC on a Permanent Transfer WebWire"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Lionel Messi’s Inter Miami get MLS date change for Chicago Fire game due to Concacaf Champions Cup schedule - World Soccer Talk",
     "published": "2026-12-24T18:57:52+00:00",
     "summary": "Lionel Messi’s Inter Miami get MLS date change for Chicago Fire game due to Concacaf Champions Cup schedule World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "How do Cristiano Ronaldo’s 145 Al Nassr goals compare with Lionel Messi at Inter Miami? - Bolavip US",
     "published": "2026-12-24T18:57:13+00:00",
     "summary": "How do Cristiano Ronaldo’s 145 Al Nassr goals compare with Lionel Messi at Inter Miami? Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Israel Reyes returns to action as Club América captain despite ongoing doping investigation - Pasión Fútbol",
     "published": "2026-12-24T17:49:00+00:00",
     "summary": "Israel Reyes returns to action as Club América captain despite ongoing doping investigation Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Goldman Sachs-backed firm to acquire Messi’s advertising agency - Punch Newspapers",
     "published": "2026-12-24T17:45:15+00:00",
     "summary": "Goldman Sachs-backed firm to acquire Messi’s advertising agency Punch Newspapers"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Guess The Wikipedia Footballer: Can you name these 10 Ballon d’Or winners? - AllFootball",
     "published": "2026-12-24T17:44:41+00:00",
     "summary": "Guess The Wikipedia Footballer: Can you name these 10 Ballon d’Or winners? AllFootball"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami closes in on Cristian Medina: What is missing for the Argentine to join Lionel Messi? - Pasión Fútbol",
     "published": "2026-12-24T16:50:00+00:00",
     "summary": "Inter Miami closes in on Cristian Medina: What is missing for the Argentine to join Lionel Messi? Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Cristiano Ronaldo is one trophy away from another milestone after 2026 Saudi Super Cup win with Al-Nassr - Bolavip US",
     "published": "2026-12-24T16:18:05+00:00",
     "summary": "Cristiano Ronaldo is one trophy away from another milestone after 2026 Saudi Super Cup win with Al-Nassr Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi: Adapting in Miami was easy, and I didn't wa… | Yalla Shoot - YSscores",
     "published": "2026-12-24T16:10:32+00:00",
     "summary": "Messi: Adapting in Miami was easy, and I didn't wa… | Yalla Shoot YSscores"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "High-scoring Deni Avdija leads Trail Blazers against Wizards - KMJ Now",
     "published": "2026-12-25T20:56:43+00:00",
     "summary": "High-scoring Deni Avdija leads Trail Blazers against Wizards KMJ Now"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "High-scoring Deni Avdija leads Trail Blazers against Wizards - The Daily News | Texas' Oldest Newspaper",
     "published": "2026-12-25T20:38:02+00:00",
     "summary": "High-scoring Deni Avdija leads Trail Blazers against Wizards The Daily News | Texas' Oldest Newspaper"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Ben Saraf Q&A: 'I respect everybody, but I'm not a fan of anybody' - HoopsHype",
     "published": "2026-12-25T16:13:00+00:00",
     "summary": "Ben Saraf Q&A: 'I respect everybody, but I'm not a fan of anybody' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "From the Olympics to ‘DWTS’: The top 10 Jewish sports moments of 2026 - Jewish Telegraphic Agency",
     "published": "2026-12-25T10:20:00+00:00",
     "summary": "From the Olympics to ‘DWTS’: The top 10 Jewish sports moments of 2026 Jewish Telegraphic Agency"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Ben Saraf 2026-27 Advanced Stats - ESPN",
     "published": "2026-12-25T01:54:27+00:00",
     "summary": "Ben Saraf 2026-27 Advanced Stats ESPN"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "The Portland Trail Blazers Earn the Win - NBA.com",
     "published": "2026-12-25T01:33:30+00:00",
     "summary": "The Portland Trail Blazers Earn the Win NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US - The Jerusalem Post",
     "published": "2026-12-24T18:30:00+00:00",
     "summary": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics - FantasyPros",
     "published": "2026-12-24T13:37:11+00:00",
     "summary": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija flirts with triple double in OT loss - NBC Sports",
     "published": "2026-12-24T10:45:37+00:00",
     "summary": "Deni Avdija flirts with triple double in OT loss NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Europeans in the NBA: Aday Mara sets career high, Deni Avdija nearly records triple-double - basketballsphere.com",
     "published": "2026-12-24T08:10:43+00:00",
     "summary": "Europeans in the NBA: Aday Mara sets career high, Deni Avdija nearly records triple-double basketballsphere.com"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Portland Trail Blazers at Boston Celtics - NBA Game Summary - Dec 23, 2026 - USA Today",
     "published": "2026-12-24T05:21:23+00:00",
     "summary": "Portland Trail Blazers at Boston Celtics - NBA Game Summary - Dec 23, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Trail Blazers fall to Boston in overtime, 107-104 - KATU",
     "published": "2026-12-24T04:51:19+00:00",
     "summary": "Trail Blazers fall to Boston in overtime, 107-104 KATU"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija skies for big slam dunk - ESPN",
     "published": "2026-12-24T04:13:16+00:00",
     "summary": "Deni Avdija skies for big slam dunk ESPN"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings - gadget.qoo10.co.id",
     "published": "2026-12-24T04:05:35+00:00",
     "summary": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija Records Near Triple Double Against Celtics - Demokratis.co.id",
     "published": "2026-12-24T04:00:39+00:00",
     "summary": "Deni Avdija Records Near Triple Double Against Celtics Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-24T04:00:38+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Deni Avdija Reaches 18th in Latest NBA Player Rankings - bsinews.id",
     "published": "2026-12-24T03:58:53+00:00",
     "summary": "Deni Avdija Reaches 18th in Latest NBA Player Rankings bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Nearly Records Triple Double Against Boston - bsinews.id",
     "published": "2026-12-24T03:56:58+00:00",
     "summary": "Deni Avdija Nearly Records Triple Double Against Boston bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Tech Executives Hire Witches for Business Guidance - bsinews.id",
     "published": "2026-12-24T03:53:57+00:00",
     "summary": "Tech Executives Hire Witches for Business Guidance bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play - ESPN India",
     "published": "2026-12-24T03:53:04+00:00",
     "summary": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play ESPN India"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Tatum scores 26, Celtics came alive in second half to beat Trail Blazers 107-104 in OT - Bozeman Daily Chronicle",
     "published": "2026-12-24T03:43:06+00:00",
     "summary": "Tatum scores 26, Celtics came alive in second half to beat Trail Blazers 107-104 in OT Bozeman Daily Chronicle"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers' Deni Avdija: Bounces back with near triple-double - CBS Sports",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Trail Blazers' Deni Avdija: Bounces back with near triple-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija News: Bounces back with near triple-double - RotoWire",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Deni Avdija News: Bounces back with near triple-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Portland Trail Blazers at Boston Celtics - NBA Game Summary - Dec 23, 2026 - USA Today",
     "published": "2026-12-24T03:34:27+00:00",
     "summary": "Portland Trail Blazers at Boston Celtics - NBA Game Summary - Dec 23, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Blazers Collapse Late, Lose to the Celtics in Overtime - Yahoo Sports",
     "published": "2026-12-24T03:29:00+00:00",
     "summary": "Blazers Collapse Late, Lose to the Celtics in Overtime Yahoo Sports"
    }
   ]
  }
 ]
}
</input>