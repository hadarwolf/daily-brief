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
  "games_last_night": [],
  "games_today": [
   {
    "home": "New York Knicks",
    "away": "San Antonio Spurs",
    "score": null,
    "status": "2026-12-25T17:00:00Z"
   },
   {
    "home": "Boston Celtics",
    "away": "Miami Heat",
    "score": null,
    "status": "2026-12-25T19:30:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Philadelphia 76ers",
    "score": null,
    "status": "2026-12-25T22:00:00Z"
   },
   {
    "home": "Minnesota Timberwolves",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-26T01:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-26T03:30:00Z"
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
     "title": "Who will be football's winners and losers in 2027? BBC Sport predictions",
     "published": "2026-12-24T23:02:45+00:00",
     "summary": "BBC Sport predict who will be the big winners and losers this season in the Premier League, WSL, Europe and Women's World Cup."
    },
    {
     "ref": "bbc_football#1",
     "title": "Arsenal back in for Vinicius Jr - Friday's gossip",
     "published": "2026-12-24T18:59:18+00:00",
     "summary": "Arsenal targeting January move for Vinicius Jr after failed summer deal, Roma interested in Chelsea's Jamie Gittens, Manchester United hoping to wrap up deal for Louis Page, plus more."
    },
    {
     "ref": "bbc_football#2",
     "title": "'It's all emotions' - Hampden upset clouds Edinburgh derby calls",
     "published": "2026-12-24T16:49:14+00:00",
     "summary": "Hearts are strong favourites going into Sunday's meeting with Hibernian at Tynecastle, but recent Edinburgh derbies have kept us guessing."
    },
    {
     "ref": "bbc_football#3",
     "title": "'Four years of highs and lows' - Richarlison leaves Spurs in £10m deal",
     "published": "2026-12-24T16:25:39+00:00",
     "summary": "Brazil striker Richarlison will join Trabzonspor from Tottenham in a deal worth up to £10m on 1 January."
    },
    {
     "ref": "bbc_football#4",
     "title": "Buoyant Boro, Moylan & Morrison excel - Parkin's half-term Championship report",
     "published": "2026-12-24T15:38:55+00:00",
     "summary": "Final Score pundit Sam Parkin puts together his top performers in the Championship so far this campaign."
    },
    {
     "ref": "bbc_football#5",
     "title": "The big Boxing Day Scottish Premiership questions",
     "published": "2026-12-24T15:35:15+00:00",
     "summary": "The key talking points as 10 Scottish Premiership teams feature on Boxing Day, including top two Rangers and Celtic."
    },
    {
     "ref": "bbc_football#6",
     "title": "Sutton's predictions v Everything Everything drummer Michael Spearman",
     "published": "2026-12-24T13:56:24+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on Everything Everything drummer Michael Spearman, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#7",
     "title": "Southampton have done enough talking - Scienza",
     "published": "2026-12-24T13:49:45+00:00",
     "summary": "Leo Scienza believes that Southampton have \"done enough talking\" and must knuckle down if they are to turn around their poor away form."
    },
    {
     "ref": "bbc_football#8",
     "title": "Barry to remain with England as Ipswich move off",
     "published": "2026-12-24T12:59:24+00:00",
     "summary": "Anthony Barry will remain as England assistant manager after talks for him to become the new Ipswich Town head coach were ended."
    },
    {
     "ref": "bbc_football#9",
     "title": "Quiz: Can you guess our EFL festive footballers XI?",
     "published": "2026-12-24T12:12:02+00:00",
     "summary": "Can you guess our EFL Festive Footballer XI?"
    },
    {
     "ref": "bbc_football#10",
     "title": "Liverpool favour Fajardo as new technical director",
     "published": "2026-12-24T12:01:03+00:00",
     "summary": "Real Betis sporting director Manu Fajardo is expected to become Liverpool's technical director after the January transfer window."
    },
    {
     "ref": "bbc_football#11",
     "title": "Norwich appoint Tomasson head coach in Clement's absence",
     "published": "2026-12-24T12:00:35+00:00",
     "summary": "Norwich City appoint Jon Dahl Tomasson as head coach while Philippe Clement undergoes treatment for cancer."
    },
    {
     "ref": "bbc_football#12",
     "title": "'Right place for me' - winger Gassama extends Rangers stay",
     "published": "2026-12-24T10:04:16+00:00",
     "summary": "Djeidi Gassama signs a new contract with Rangers, keeping the winger at Ibrox until the summer of 2030."
    },
    {
     "ref": "bbc_football#13",
     "title": "'Right place for me' - winger Gassama extends Rangers stay",
     "published": "2026-12-24T10:04:16+00:00",
     "summary": "Djeidi Gassama signs a new contract with Rangers, keeping the winger at Ibrox until the summer of 2030."
    },
    {
     "ref": "bbc_football#14",
     "title": "EFL preview: Boro going up? McClaren going down?",
     "published": "2026-12-24T08:26:09+00:00",
     "summary": "BBC Sport picks five key talking points from the EFL for Boxing Day."
    },
    {
     "ref": "bbc_football#15",
     "title": "Podcast: Previewing the festive fixtures",
     "published": "2026-12-24T08:00:00+00:00",
     "summary": "Can Rangers stay top? Plus Celtic's midfield dilemma and Edinburgh derby pressure."
    },
    {
     "ref": "bbc_football#16",
     "title": "Chasing Messi and solving No 9 issue - inside Raphinha's brilliant season",
     "published": "2026-12-24T07:57:18+00:00",
     "summary": "Raphinha is on track to beat Lionel Messi's record La Liga goalscoring season - how has he adapted so well to being Barcelona's striker?"
    },
    {
     "ref": "bbc_football#17",
     "title": "Triumph, heartache & towels - Welsh football's year",
     "published": "2026-12-24T07:40:37+00:00",
     "summary": "BBC Sport Wales takes a light-hearted look back at the big moments in Welsh football in 2026."
    },
    {
     "ref": "bbc_football#18",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-24T06:22:07+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#19",
     "title": "Yeboah, Asprilla, Wanchope - who is your club's cult hero?",
     "published": "2026-12-24T06:20:16+00:00",
     "summary": "Every club has a cult hero. We've remembered 10 of the Premier League's greatest, and would love to hear your stories, too."
    },
    {
     "ref": "bbc_football#20",
     "title": "Rogers joins Bellingham in receiving council's highest honour",
     "published": "2026-12-23T21:40:37+00:00",
     "summary": "Dudley Borough Council awards its highest honour to Halesowen-born footballer Morgan Rogers."
    },
    {
     "ref": "bbc_football#21",
     "title": "West Brom 'great escape' hero Hoult dies aged 54",
     "published": "2026-12-23T21:14:42+00:00",
     "summary": "West Bromwich Albion confirm that former goalkeeper Russell Hoult - who starred in their 'great escape' season - has died at the age of 54."
    },
    {
     "ref": "bbc_football#22",
     "title": "Ronaldo scores 992nd goal as Al-Nassr win Super Cup",
     "published": "2026-12-23T19:20:34+00:00",
     "summary": "Cristiano Ronaldo scores his 992nd goal to close in on 1,000 competitive goals as Al-Nassr beat Al-Ahli 3–1 in the final of the Saudi Super Cup."
    },
    {
     "ref": "bbc_football#23",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    },
    {
     "ref": "bbc_football#24",
     "title": "Who is in Ballon d'Or contention at halfway point?",
     "published": "2026-12-23T17:45:27+00:00",
     "summary": "We are only halfway through the season but some are wondering who might be in the running for the 2027 Ballon d'Or. BBC Sport looks at the contenders."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Los Angeles FC (crinner) vs Inter Miami CF (Smetana) on 25 Dec, 08:12 in ESportsBattle MLS | Football.com Ghana Live Betting - Football.com",
     "published": "2026-12-25T07:31:40+00:00",
     "summary": "Los Angeles FC (crinner) vs Inter Miami CF (Smetana) on 25 Dec, 08:12 in ESportsBattle MLS | Football.com Ghana Live Betting Football.com"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Lionel Messi targets Noah Allen's historic Inter Miami record after the defender's departure to Chicago Fir... - Pasión Fútbol",
     "published": "2026-12-24T23:32:00+00:00",
     "summary": "Lionel Messi targets Noah Allen's historic Inter Miami record after the defender's departure to Chicago Fir... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "River Plate set January 5 pre-season start ahead of Inter Miami CF friendly - 懂球帝",
     "published": "2026-12-24T22:10:00+00:00",
     "summary": "River Plate set January 5 pre-season start ahead of Inter Miami CF friendly 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Lionel Messi’s Inter Miami get MLS date change for Chicago Fire game due to Concacaf Champions Cup schedule - World Soccer Talk",
     "published": "2026-12-24T18:57:52+00:00",
     "summary": "Lionel Messi’s Inter Miami get MLS date change for Chicago Fire game due to Concacaf Champions Cup schedule World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "How do Cristiano Ronaldo’s 145 Al Nassr goals compare with Lionel Messi at Inter Miami? - Bolavip US",
     "published": "2026-12-24T18:57:13+00:00",
     "summary": "How do Cristiano Ronaldo’s 145 Al Nassr goals compare with Lionel Messi at Inter Miami? Bolavip US"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Inter Miami closes in on Cristian Medina: What is missing for the Argentine to join Lionel Messi? - Pasión Fútbol",
     "published": "2026-12-24T16:50:00+00:00",
     "summary": "Inter Miami closes in on Cristian Medina: What is missing for the Argentine to join Lionel Messi? Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Messi: Adapting in Miami was easy, and I didn't wa… | Yalla Shoot - YSscores",
     "published": "2026-12-24T16:10:32+00:00",
     "summary": "Messi: Adapting in Miami was easy, and I didn't wa… | Yalla Shoot YSscores"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami vs. Cartaginés: dates, times and tickets for the 2027 Champions Cup - nu.com",
     "published": "2026-12-24T15:53:19+00:00",
     "summary": "Inter Miami vs. Cartaginés: dates, times and tickets for the 2027 Champions Cup nu.com"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Nu Stadium and Nubank Parque: two stadiums, one name - nu.com",
     "published": "2026-12-24T15:53:13+00:00",
     "summary": "Nu Stadium and Nubank Parque: two stadiums, one name nu.com"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Nu Stadium guide: 2027 events, parking, bags, transit - nu.com",
     "published": "2026-12-24T15:53:06+00:00",
     "summary": "Nu Stadium guide: 2027 events, parking, bags, transit nu.com"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Defoe: Probably no one can stop Messi from winning MLS mvp, his mentality is too top-notch - AllFootball",
     "published": "2026-12-24T15:29:19+00:00",
     "summary": "Defoe: Probably no one can stop Messi from winning MLS mvp, his mentality is too top-notch AllFootball"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Could Cruz Azul Miss Out on Messi at Azteca Because of a Kanye West Concert? Will They Have to Move the Game? - Soy Futbol",
     "published": "2026-12-24T15:25:49+00:00",
     "summary": "Could Cruz Azul Miss Out on Messi at Azteca Because of a Kanye West Concert? Will They Have to Move the Game? Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Lionel Messi surprises fans with a special Christmas message and an unexpected jersey - Pasión Fútbol",
     "published": "2026-12-24T15:15:00+00:00",
     "summary": "Lionel Messi surprises fans with a special Christmas message and an unexpected jersey Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "Inter Miami's Christmas wish list: The three gifts Kily González needs to build a championship team around ... - Pasión Fútbol",
     "published": "2026-12-24T15:05:00+00:00",
     "summary": "Inter Miami's Christmas wish list: The three gifts Kily González needs to build a championship team around ... Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Cartagines vs. Inter Miami CF - Live Score - February 10, 2027 - FOX Sports",
     "published": "2026-12-24T14:58:24+00:00",
     "summary": "Cartagines vs. Inter Miami CF - Live Score - February 10, 2027 FOX Sports"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Can anyone stop Lionel Messi winning MVP awards in MLS? Jermain Defoe explains why Inter Miami’s record-shattering GOAT captain remains ‘elite’ - Goal.com",
     "published": "2026-12-24T14:00:01+00:00",
     "summary": "Can anyone stop Lionel Messi winning MVP awards in MLS? Jermain Defoe explains why Inter Miami’s record-shattering GOAT captain remains ‘elite’ Goal.com"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Chicago Fire officially signs Noah Allen in a $3.3 million deal as Inter Miami loses a historic player - Pasión Fútbol",
     "published": "2026-12-24T13:31:00+00:00",
     "summary": "Chicago Fire officially signs Noah Allen in a $3.3 million deal as Inter Miami loses a historic player Pasión Fútbol"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Messi’s Miami to open CONCACAF Champions Cup against Cartagines - SportsDesk",
     "published": "2026-12-24T13:02:29+00:00",
     "summary": "Messi’s Miami to open CONCACAF Champions Cup against Cartagines SportsDesk"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Cristiano Ronaldo reaches 145 Al Nassr goals as Messi's Inter Miami tally draws attention - Soy Futbol",
     "published": "2026-12-24T12:48:48+00:00",
     "summary": "Cristiano Ronaldo reaches 145 Al Nassr goals as Messi's Inter Miami tally draws attention Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "How much does it cost to see Messi? Inter-River ticket prices - NewsBreak: Local News & Alerts",
     "published": "2026-12-24T11:16:24+00:00",
     "summary": "How much does it cost to see Messi? Inter-River ticket prices NewsBreak: Local News & Alerts"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Why Messi is making MLS and Liga MX look bad - ESPN",
     "published": "2026-12-24T07:32:38+00:00",
     "summary": "Why Messi is making MLS and Liga MX look bad ESPN"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Compare: Inter Miami CF and Xolos - Diario AS",
     "published": "2026-12-24T03:49:59+00:00",
     "summary": "Compare: Inter Miami CF and Xolos Diario AS"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:39+00:00",
     "summary": "New York City FC (ORACLE) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T23:30:38+00:00",
     "summary": "Inter Miami CF (ASSASSIN) v Whitecaps FC (HOLLYWOOD) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds - FanDuel Sportsbook",
     "published": "2026-12-23T22:49:56+00:00",
     "summary": "LA Galaxy (GLORY) v Inter Miami CF (ASSASSIN) Odds FanDuel Sportsbook"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US - The Jerusalem Post",
     "published": "2026-12-24T18:30:00+00:00",
     "summary": "Ben Saraf recalled by Brooklyn Nets, earning praise in the US The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics - FantasyPros",
     "published": "2026-12-24T13:37:11+00:00",
     "summary": "Deni Avdija flirts with triple-double in Wednesday's loss to Celtics FantasyPros"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Deni Avdija flirts with triple double in OT loss - NBC Sports",
     "published": "2026-12-24T10:45:37+00:00",
     "summary": "Deni Avdija flirts with triple double in OT loss NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Deni Avdija skies for big slam dunk - ESPN",
     "published": "2026-12-24T04:13:16+00:00",
     "summary": "Deni Avdija skies for big slam dunk ESPN"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings - gadget.qoo10.co.id",
     "published": "2026-12-24T04:05:35+00:00",
     "summary": "Deni Avdija Rises to No. 18 in The Ringer’s Latest NBA Player Rankings gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija Records Near Triple Double Against Celtics - Demokratis.co.id",
     "published": "2026-12-24T04:00:39+00:00",
     "summary": "Deni Avdija Records Near Triple Double Against Celtics Demokratis.co.id"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Highlights From Deni Avdija 27-Point Game - NBA.com",
     "published": "2026-12-24T04:00:38+00:00",
     "summary": "Highlights From Deni Avdija 27-Point Game NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Deni Avdija Reaches 18th in Latest NBA Player Rankings - bsinews.id",
     "published": "2026-12-24T03:58:53+00:00",
     "summary": "Deni Avdija Reaches 18th in Latest NBA Player Rankings bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Deni Avdija Nearly Records Triple Double Against Boston - bsinews.id",
     "published": "2026-12-24T03:56:58+00:00",
     "summary": "Deni Avdija Nearly Records Triple Double Against Boston bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Tech Executives Hire Witches for Business Guidance - bsinews.id",
     "published": "2026-12-24T03:53:57+00:00",
     "summary": "Tech Executives Hire Witches for Business Guidance bsinews.id"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play - ESPN India",
     "published": "2026-12-24T03:53:04+00:00",
     "summary": "Celtics 107-104 Trail Blazers (24 Dec, 2026) Play-by-Play ESPN India"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Trail Blazers' Deni Avdija: Bounces back with near triple-double - CBS Sports",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Trail Blazers' Deni Avdija: Bounces back with near triple-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija News: Bounces back with near triple-double - RotoWire",
     "published": "2026-12-24T03:36:48+00:00",
     "summary": "Deni Avdija News: Bounces back with near triple-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Deni Avdija with the big dunk, 12/23/2026 - Yahoo Sports",
     "published": "2026-12-24T03:26:30+00:00",
     "summary": "Deni Avdija with the big dunk, 12/23/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija Earns All-Value Honors as Portland Benefits From Bargain Deal - gadget.qoo10.co.id",
     "published": "2026-12-24T03:24:37+00:00",
     "summary": "Deni Avdija Earns All-Value Honors as Portland Benefits From Bargain Deal gadget.qoo10.co.id"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija Fantasy Outlook & Stats - FantasySP",
     "published": "2026-12-24T00:03:37+00:00",
     "summary": "Deni Avdija Fantasy Outlook & Stats FantasySP"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Portland Trail Blazers @ Boston Celtics Odds - FanDuel Sportsbook",
     "published": "2026-12-23T09:25:04+00:00",
     "summary": "Portland Trail Blazers @ Boston Celtics Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija Scores 27 in Trail Blazers' Loss at Celtics on Wednesday - knup.com",
     "published": "2026-12-23T08:00:00+00:00",
     "summary": "Deni Avdija Scores 27 in Trail Blazers' Loss at Celtics on Wednesday knup.com"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "'His worst game of the season': Portland concerned over Avdija - The Jerusalem Post",
     "published": "2026-12-23T07:24:04+00:00",
     "summary": "'His worst game of the season': Portland concerned over Avdija The Jerusalem Post"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-23T03:15:52+00:00",
     "summary": "December 23, 2026: Boston vs Portland: Total Assists Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Trail Blazers Outlook: Finding Balance with Ja Morant and Deni Avdija + Trade Season Beckons - Central Oregon Daily",
     "published": "2026-12-23T00:31:43+00:00",
     "summary": "Trail Blazers Outlook: Finding Balance with Ja Morant and Deni Avdija + Trade Season Beckons Central Oregon Daily"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - kens5.com",
     "published": "2026-12-22T22:13:39+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles kens5.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - firstcoastnews.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles firstcoastnews.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles - localmemphis.com",
     "published": "2026-12-22T22:06:00+00:00",
     "summary": "Trail Blazers Get Bullied in Brooklyn | A Simple Solution for Deni Avdija's Recent Struggles localmemphis.com"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "ESPN ranks Deni Avdija among the NBA’s most underpaid players - Ynetnews",
     "published": "2026-12-22T19:37:00+00:00",
     "summary": "ESPN ranks Deni Avdija among the NBA’s most underpaid players Ynetnews"
    }
   ]
  }
 ]
}
</input>