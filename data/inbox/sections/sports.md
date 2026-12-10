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
  "away": "New Orleans Pelicans",
  "kickoff_utc": "2026-12-11T00:30:00.000Z"
 },
 {
  "sport": "nba",
  "competition": "NBA",
  "home": "Dallas Mavericks",
  "away": "Portland Trail Blazers",
  "kickoff_utc": "2026-12-11T01:00:00.000Z"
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
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Real Betis",
     "away": "Como 1907",
     "status": "FINISHED",
     "score": "0-0"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T17:45:00Z",
     "home": "Sl. Bratislava",
     "away": "Shaktar",
     "status": "FINISHED",
     "score": "0-3"
    },
    {
     "competition": "Primera Division",
     "kickoff_utc": "2026-12-09T19:00:00Z",
     "home": "Rayo Vallecano",
     "away": "Athletic",
     "status": "FINISHED",
     "score": "0-5"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Derby County",
     "away": "Bristol City",
     "status": "FINISHED",
     "score": "3-0"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Preston NE",
     "away": "Portsmouth",
     "status": "FINISHED",
     "score": "0-1"
    },
    {
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T19:45:00Z",
     "home": "Lincoln City",
     "away": "Stoke",
     "status": "FINISHED",
     "score": "2-0"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Liverpool",
     "away": "Porto",
     "status": "FINISHED",
     "score": "1-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "LASK",
     "away": "Fenerbahçe",
     "status": "FINISHED",
     "score": "2-2"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Dortmund",
     "away": "Inter",
     "status": "FINISHED",
     "score": "2-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "PSV",
     "away": "Atleti",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "RC Lens",
     "away": "Bodø/Glimt",
     "status": "FINISHED",
     "score": "4-0"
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
     "competition": "Championship",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Southampton",
     "away": "Burnley",
     "status": "FINISHED",
     "score": "1-1"
    },
    {
     "competition": "UEFA Champions League",
     "kickoff_utc": "2026-12-09T20:00:00Z",
     "home": "Stuttgart",
     "away": "Lille",
     "status": "FINISHED",
     "score": "0-1"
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
     "team": "Athletic",
     "played": 15,
     "pts": 23,
     "gd": 9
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
     },
     {
      "competition": "UEFA Champions League",
      "kickoff_utc": "2026-12-09T20:00:00Z",
      "home": "Arsenal",
      "away": "Real Madrid",
      "status": "FINISHED",
      "score": "2-4"
     }
    ],
    "upcoming": [
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-13T14:00:00Z",
      "home": "Arsenal",
      "away": "Bournemouth",
      "status": "TIMED",
      "score": null
     },
     {
      "competition": "Premier League",
      "kickoff_utc": "2026-12-20T16:30:00Z",
      "home": "Arsenal",
      "away": "Man United",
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
  "games_last_night": [],
  "games_today": [
   {
    "home": "Charlotte Hornets",
    "away": "New York Knicks",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Orlando Magic",
    "away": "Chicago Bulls",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Washington Wizards",
    "away": "Indiana Pacers",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Brooklyn Nets",
    "away": "New Orleans Pelicans",
    "score": null,
    "status": "2026-12-11T00:30:00Z"
   },
   {
    "home": "Miami Heat",
    "away": "Cleveland Cavaliers",
    "score": null,
    "status": "2026-12-11T00:30:00Z"
   },
   {
    "home": "Milwaukee Bucks",
    "away": "Toronto Raptors",
    "score": null,
    "status": "2026-12-11T01:00:00Z"
   },
   {
    "home": "Phoenix Suns",
    "away": "Oklahoma City Thunder",
    "score": null,
    "status": "2026-12-11T02:00:00Z"
   },
   {
    "home": "Golden State Warriors",
    "away": "Denver Nuggets",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
   },
   {
    "home": "Los Angeles Lakers",
    "away": "Utah Jazz",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
   },
   {
    "home": "Sacramento Kings",
    "away": "Minnesota Timberwolves",
    "score": null,
    "status": "2026-12-11T03:00:00Z"
   },
   {
    "home": "LA Clippers",
    "away": "Houston Rockets",
    "score": null,
    "status": "2026-12-11T03:30:00Z"
   },
   {
    "home": "Philadelphia 76ers",
    "away": "Detroit Pistons",
    "score": null,
    "status": "2026-12-11T00:00:00Z"
   },
   {
    "home": "Dallas Mavericks",
    "away": "Portland Trail Blazers",
    "score": null,
    "status": "2026-12-11T01:00:00Z"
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
     "title": "First look: A fairy-tale comedy about a troll, a ghost and a witch",
     "published": "2026-12-25T15:36:25+00:00",
     "summary": "Unwrap the adaptation of Julia Donaldson and Axel Scheffler's story on Christmas Day"
    },
    {
     "ref": "bbc_football#1",
     "title": "Arsenal equal unwanted 63-year record as winless run goes on",
     "published": "2026-12-10T00:19:27+00:00",
     "summary": "Arsenal conceded four goals in the first half at home for the first time in 63 years, and are now winless in six games in all competitions - so what is going wrong?"
    },
    {
     "ref": "bbc_football#2",
     "title": "How Liverpool's comeback kings were dethroned",
     "published": "2026-12-10T00:18:14+00:00",
     "summary": "Liverpool were once renowned as European comeback kings - but have now been on the wrong end of two Champions League turnarounds in five weeks."
    },
    {
     "ref": "bbc_football#3",
     "title": "What went wrong for Liverpool late on against Porto?",
     "published": "2026-12-09T23:42:00+00:00",
     "summary": "Champions League analysts Stephen Warnock, Nedum Onuoha and Rory Smith look at what went wrong for Liverpool after they conceded two late goals to lose at home to Porto."
    },
    {
     "ref": "bbc_football#4",
     "title": "'King of Europe' - Mbappe stars under 'classic Mourinho'",
     "published": "2026-12-09T23:24:53+00:00",
     "summary": "Arsenal were unable to handle a Kylian Mbappe at the top of his game as both the striker and Jose Mourinho showed why they could take Real Madrid all the way in this season's Champions League."
    },
    {
     "ref": "bbc_football#5",
     "title": "Should Konsa be benched? And will Arsenal finish in the top eight?",
     "published": "2026-12-09T23:22:00+00:00",
     "summary": "Time for Saliba? And will Arsenal finish in the Top 8 after losing 4-2 v Real Madrid?"
    },
    {
     "ref": "bbc_football#6",
     "title": "How 'ruthless' Real Madrid were able to beat Arsenal",
     "published": "2026-12-09T23:17:37+00:00",
     "summary": "Match of the Day Champions League analysts Nedum Onuoha, Stephen Warnock and Rory Smith analyse Real Madrid's 4-2 win over Arsenal and the role that Kylian Mbappe played in the victory."
    },
    {
     "ref": "bbc_football#7",
     "title": "Arsenal end pursuit of Vinicius Jr - Thursday gossip",
     "published": "2026-12-09T22:40:46+00:00",
     "summary": "Arsenal no longer consider Vinicius Jr a transfer target, Manchester United open-minded about offering new contracts to Harry Maguire, Lisandro Martinez and Luke Shaw, Ruben Amorim wants to beat former club United to David Raum signing, plus more."
    },
    {
     "ref": "bbc_football#8",
     "title": "Pepi nets late equaliser as PSV hold Atletico",
     "published": "2026-12-09T22:30:10+00:00",
     "summary": "PSV's Ricardo Pepi scores a late equaliser as they draw 1-1 with Atletico Madrid at the Philips Stadion in the Champions League."
    },
    {
     "ref": "bbc_football#9",
     "title": "Liverpool stunned as Porto fight back to win at Anfield",
     "published": "2026-12-09T22:26:09+00:00",
     "summary": "Porto score two late goals to pull off a brilliant comeback and take all three points against Liverpool in the Champions League."
    },
    {
     "ref": "bbc_football#10",
     "title": "Beier scores stoppage-time winner as Dortmund beat Inter",
     "published": "2026-12-09T22:21:31+00:00",
     "summary": "Maximilian Beier scores a stoppage-time winner for Borussia Dortmund as they come from behind to beat Inter Milan 2-1 in the Champions League."
    },
    {
     "ref": "bbc_football#11",
     "title": "AEK Athens strike late to grab dramatic draw against Galatasaray",
     "published": "2026-12-09T22:19:05+00:00",
     "summary": "AEK Athens score a stoppage time equaliser to secure a 3-3 draw against Galatasaray, in a match that ends in chaos as two players are sent off after Galatasaray manager Okan Buruk is pushed over, causing a huge confrontation between the two teams."
    },
    {
     "ref": "bbc_football#12",
     "title": "Real Madrid beat Arsenal in six-goal Champions League thriller",
     "published": "2026-12-09T22:17:22+00:00",
     "summary": "Real Madrid score four first-half goals to win a Champions League thriller at Emirates Stadium as Arsenal's winless run extends to six games."
    },
    {
     "ref": "bbc_football#13",
     "title": "Hojlund and De Bruyne score as Napoli seal vital win against Brugge",
     "published": "2026-12-09T22:08:02+00:00",
     "summary": "An early goal from Rasmus Hojlund and a late penalty from Kevin de Bruyne secures a vital win for Napoli as they beat Club Brugge 2-1 to boost their chances of reaching the knockout stages of the Champions League."
    },
    {
     "ref": "bbc_football#14",
     "title": "Five-star Slavia Prague shock Bayern Munich in eight-goal thriller",
     "published": "2026-12-09T22:05:16+00:00",
     "summary": "Slavia Prague end a 19-year wait for a Champions League win as they cause a huge shock in Germany, beating Bayern Munich 5-3 at the Allianz Arena, to keep alive their hopes of progressing from the league phase."
    },
    {
     "ref": "bbc_football#15",
     "title": "Bratislava remain only winless team after defeat to Shakhtar",
     "published": "2026-12-09T22:03:55+00:00",
     "summary": "Shakhtar Donetsk moved into the Champions League play-off places with a comfortable 3-0 victory over bottom side Slovan Bratislava."
    },
    {
     "ref": "bbc_football#16",
     "title": "'Arsenal absolutely stunned!' Real Madrid score twice inside four minutes",
     "published": "2026-12-09T21:59:44+00:00",
     "summary": "Kylian Mbappe and Yan Diomande fire Real Madrid two goals up in the opening four minutes as they take on Arsenal in the Champions League."
    },
    {
     "ref": "bbc_football#17",
     "title": "Barcelona strike late to beat Manchester City",
     "published": "2026-12-09T21:59:38+00:00",
     "summary": "Raphinha scores late winner for Barcelona as they edge past Manchester City 2-1 at the Camp Nou, to make it five wins from six in the league phase of the Champions League."
    },
    {
     "ref": "bbc_football#18",
     "title": "Villa fall short of impressive win as PSG snatch late draw",
     "published": "2026-12-09T21:59:35+00:00",
     "summary": "Aston Villa fall just short of a memorable win as Paris St-Germain score an 88th minute equaliser to snatch a 1-1 draw at Villa Park to maintain their unbeaten record in the league phase of the Champions League."
    },
    {
     "ref": "bbc_football#19",
     "title": "Man Utd hang on for stuttering draw against Leipzig",
     "published": "2026-12-09T21:59:33+00:00",
     "summary": "Manchester United are held to a 1-1 draw against RB Leipzig as the German side miss a number of chances to secure victory at Old Trafford in the league phase of the Champions League."
    },
    {
     "ref": "bbc_football#20",
     "title": "Norwich City boss Clement diagnosed with cancer",
     "published": "2026-12-09T17:37:23+00:00",
     "summary": "Norwich City head coach Philippe Clement announces he has been diagnosed with pancreatic cancer and he will have an \"extended period of medical leave\" from the Championship club."
    },
    {
     "ref": "bbc_football#21",
     "title": "Former Rangers boss Clement diagnosed with cancer",
     "published": "2026-12-09T17:37:23+00:00",
     "summary": "Norwich City head coach Philippe Clement announces he has been diagnosed with pancreatic cancer and he will have an \"extended period of medical leave\" from the Championship club."
    },
    {
     "ref": "bbc_football#22",
     "title": "'Built for her' - Brighton unveil updated women's stadium plans",
     "published": "2026-12-09T17:10:14+00:00",
     "summary": "Brighton women unveil updated plans for their bespoke stadium, which is proposed to open for the 2030-31 season."
    },
    {
     "ref": "bbc_football#23",
     "title": "'Built for her' - Brighton unveil updated women's stadium plans",
     "published": "2026-12-09T17:10:14+00:00",
     "summary": "Brighton women unveil updated plans for their bespoke stadium, which is proposed to open for the 2030-31 season."
    },
    {
     "ref": "bbc_football#24",
     "title": "One in five women unpaid at recent international tournaments",
     "published": "2026-12-09T17:01:50+00:00",
     "summary": "One in five female players at recent international tournaments received no payment while fewer than half had medical screenings, according to a report by the global footballers' union."
    }
   ]
  },
  {
   "outlet": "Google News — Inter Miami",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_inter_miami#0",
     "title": "Inter Miami CF (EMPEROR) v LA Galaxy (ORACLE) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T03:06:10+00:00",
     "summary": "Inter Miami CF (EMPEROR) v LA Galaxy (ORACLE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Inter Miami CF (ODYSSEY) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T02:58:07+00:00",
     "summary": "Inter Miami CF (ODYSSEY) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "LA Galaxy (GHOST) v Inter Miami CF (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T02:58:07+00:00",
     "summary": "LA Galaxy (GHOST) v Inter Miami CF (ODYSSEY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami CF (ODYSSEY) v LA Galaxy (GHOST) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T01:59:56+00:00",
     "summary": "Inter Miami CF (ODYSSEY) v LA Galaxy (GHOST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "New York City FC (NAVY) v Inter Miami CF (ODYSSEY) Odds - FanDuel Sportsbook",
     "published": "2026-12-10T01:23:57+00:00",
     "summary": "New York City FC (NAVY) v Inter Miami CF (ODYSSEY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "Barcelona legend Lionel Messi says he uses La Masia lessons ‘now more than ever’ - Yahoo Sports",
     "published": "2026-12-10T00:00:00+00:00",
     "summary": "Barcelona legend Lionel Messi says he uses La Masia lessons ‘now more than ever’ Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (THREAT) v Whitecaps FC (SALAMANDER) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T23:51:24+00:00",
     "summary": "Inter Miami CF (THREAT) v Whitecaps FC (SALAMANDER) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "LA Galaxy (DECIMATOR) v Inter Miami CF (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T23:51:23+00:00",
     "summary": "LA Galaxy (DECIMATOR) v Inter Miami CF (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Inter Miami CF - DAZN",
     "published": "2026-12-09T22:41:03+00:00",
     "summary": "Inter Miami CF DAZN"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Lionel Messi’s Inter Miami learn Leagues Cup 2027 opponents, set for three first-time matchups - World Soccer Talk",
     "published": "2026-12-09T22:19:42+00:00",
     "summary": "Lionel Messi’s Inter Miami learn Leagues Cup 2027 opponents, set for three first-time matchups World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (THREAT) v LA Galaxy (DECIMATOR) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T22:14:59+00:00",
     "summary": "Inter Miami CF (THREAT) v LA Galaxy (DECIMATOR) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Whitecaps FC (SALAMANDER) v Inter Miami CF (THREAT) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T21:54:55+00:00",
     "summary": "Whitecaps FC (SALAMANDER) v Inter Miami CF (THREAT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Who will Lionel Messi and Inter Miami play in the Leagues Cup 2027? Liga MX looks to retain its crown - Diario AS",
     "published": "2026-12-09T21:22:16+00:00",
     "summary": "Who will Lionel Messi and Inter Miami play in the Leagues Cup 2027? Liga MX looks to retain its crown Diario AS"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (CATALYST) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T21:08:40+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (CATALYST) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Inter Miami CF (CATALYST) v Atlanta United (ENT) Odds - FanDuel Sportsbook",
     "published": "2026-12-09T20:56:36+00:00",
     "summary": "Inter Miami CF (CATALYST) v Atlanta United (ENT) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Rodrigo De Paul to stay at Inter Miami through 2028, no Racing Club talks, reporter says - 懂球帝",
     "published": "2026-12-09T20:32:00+00:00",
     "summary": "Rodrigo De Paul to stay at Inter Miami through 2028, no Racing Club talks, reporter says 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Good news for Lionel Messi as Rodrigo De Paul reportedly won’t leave Inter Miami next season - World Soccer Talk",
     "published": "2026-12-09T19:48:27+00:00",
     "summary": "Good news for Lionel Messi as Rodrigo De Paul reportedly won’t leave Inter Miami next season World Soccer Talk"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Leagues Cup 2027 schedule: Inter Miami vs Toluca on Aug 7, Messi vs Alexis Vega - 懂球帝",
     "published": "2026-12-09T19:33:00+00:00",
     "summary": "Leagues Cup 2027 schedule: Inter Miami vs Toluca on Aug 7, Messi vs Alexis Vega 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Inter Miami CF’s Leagues Cup 2027 Phase One Schedule Announced - Inter Miami CF",
     "published": "2026-12-09T19:07:58+00:00",
     "summary": "Inter Miami CF’s Leagues Cup 2027 Phase One Schedule Announced Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Messi's 26 goals, 17 assists not enough as Inter Miami exit playoffs in first round - 懂球帝",
     "published": "2026-12-09T15:35:00+00:00",
     "summary": "Messi's 26 goals, 17 assists not enough as Inter Miami exit playoffs in first round 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "'Year by year' - Five takeaways from Lionel Messi's revealing interview as Inter Miami star confronts prospect of retirement - Goal.com",
     "published": "2026-12-09T13:33:41+00:00",
     "summary": "'Year by year' - Five takeaways from Lionel Messi's revealing interview as Inter Miami star confronts prospect of retirement Goal.com"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Lionel Messi Shuts Down Newell’s Old Boys Rumors, Commits to Inter Miami for 2027 Sprint Season - Yahoo Sports",
     "published": "2026-12-09T13:20:06+00:00",
     "summary": "Lionel Messi Shuts Down Newell’s Old Boys Rumors, Commits to Inter Miami for 2027 Sprint Season Yahoo Sports"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Inter Miami's Lionel Messi has Struggled to Find Passion to Keep Playing Fútbol - Floridian Press",
     "published": "2026-12-09T13:05:48+00:00",
     "summary": "Inter Miami's Lionel Messi has Struggled to Find Passion to Keep Playing Fútbol Floridian Press"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Philadelphia Union vs Inter Miami CF highlights - 懂球帝",
     "published": "2026-12-09T11:40:07+00:00",
     "summary": "Philadelphia Union vs Inter Miami CF highlights 懂球帝"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Messi seeks break after 'extremely difficult' 2026 and confirms 2027 Inter Miami stay - 懂球帝",
     "published": "2026-12-09T10:50:00+00:00",
     "summary": "Messi seeks break after 'extremely difficult' 2026 and confirms 2027 Inter Miami stay 懂球帝"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "December 10, 2026: Dallas vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-10T01:46:02+00:00",
     "summary": "December 10, 2026: Dallas vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Who Should (and Who Shouldn't) Be on the Blazers Trade Block - Sports Illustrated",
     "published": "2026-12-09T23:00:01+00:00",
     "summary": "Who Should (and Who Shouldn't) Be on the Blazers Trade Block Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "Nets' Mo Wagner (left knee) remains out Thursday vs. Pelicans - Yahoo Sports",
     "published": "2026-12-09T22:17:29+00:00",
     "summary": "Nets' Mo Wagner (left knee) remains out Thursday vs. Pelicans Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn - NetsDaily",
     "published": "2026-12-09T19:41:29+00:00",
     "summary": "Playing well in G League, Ben Saraf hopes to bring it to Brooklyn NetsDaily"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle - Rip City Project",
     "published": "2026-12-09T19:32:29+00:00",
     "summary": "Improved free-throw shooting is the final piece of Deni Avdija’s superstar puzzle Rip City Project"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters - NBC Sports",
     "published": "2026-12-09T18:47:13+00:00",
     "summary": "Deni Avdija, Stephon Castle among the NBA’s most improved three-point shooters NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "CBS Sports Lists Portland Trail Blazers as Potential Landing Spot for Anthony Davis - Heavy.com",
     "published": "2026-12-09T17:26:16+00:00",
     "summary": "CBS Sports Lists Portland Trail Blazers as Potential Landing Spot for Anthony Davis Heavy.com"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Mavericks face the Trail Blazers on 3-game losing streak - FOX Sports",
     "published": "2026-12-09T07:03:45+00:00",
     "summary": "Mavericks face the Trail Blazers on 3-game losing streak FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks - 懂球帝",
     "published": "2026-12-09T04:49:00+00:00",
     "summary": "Blazers podcast names Avdija, Clingan, Camara untouchable in trade talks 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "Which Trail Blazers Players Should be Untouchable in Trade Talks? - Blazer's Edge",
     "published": "2026-12-09T04:36:00+00:00",
     "summary": "Which Trail Blazers Players Should be Untouchable in Trade Talks? Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy - 懂球帝",
     "published": "2026-12-09T02:33:00+00:00",
     "summary": "Avdija Calls Lillard Sideline Argument in Blazers Loss to Grizzlies Healthy 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "Trail Blazers vs. Mavericks - Live Score - December 10, 2026 - FOX Sports",
     "published": "2026-12-08T20:09:00+00:00",
     "summary": "Trail Blazers vs. Mavericks - Live Score - December 10, 2026 FOX Sports"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "NBA REPORT Cards Deni Avdija - Yahoo Sports",
     "published": "2026-12-08T19:53:21+00:00",
     "summary": "NBA REPORT Cards Deni Avdija Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Blazers’ Blockbuster Anthony Davis Trade Idea Could Swap One Damian Lillard Playoff Tormentor for Another - roundtable.io",
     "published": "2026-12-08T19:51:06+00:00",
     "summary": "Blazers’ Blockbuster Anthony Davis Trade Idea Could Swap One Damian Lillard Playoff Tormentor for Another roundtable.io"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Can the Wizards Get Deni Avdija Back? - Audacy",
     "published": "2026-12-08T17:15:57+00:00",
     "summary": "Can the Wizards Get Deni Avdija Back? Audacy"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Why The Blazers’ Conflict Has Been Blown Out Of Proportion - Last Word On Sports",
     "published": "2026-12-08T17:11:07+00:00",
     "summary": "Why The Blazers’ Conflict Has Been Blown Out Of Proportion Last Word On Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic - Yahoo Sports",
     "published": "2026-12-08T13:00:35+00:00",
     "summary": "Damian Lillard-Deni Avdija ‘Heated Exchange’ Gives Blazers Little Reason to Panic Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' - HoopsHype",
     "published": "2026-12-08T09:25:00+00:00",
     "summary": "Deni Avdija on Damian Lillard: 'We're family here. We have healthy discussions, healthy arguments sometimes' HoopsHype"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss - 懂球帝",
     "published": "2026-12-08T08:34:00+00:00",
     "summary": "Deni Avdija downplays Damian Lillard sideline clash in Portland's 102-88 NBA Cup loss 懂球帝"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers vs. Mavericks (11 Dec, 2026) Live Score - ESPN Philippines",
     "published": "2026-12-08T08:00:00+00:00",
     "summary": "Trail Blazers vs. Mavericks (11 Dec, 2026) Live Score ESPN Philippines"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ - Blazer's Edge",
     "published": "2026-12-08T03:37:00+00:00",
     "summary": "Blazers Practice After Day Off, Describe Deni/Dame Bench Argument as ‘Healthy Emotions’ Blazer's Edge"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' - OregonLive.com",
     "published": "2026-12-08T02:52:00+00:00",
     "summary": "Trail Blazers call bench argument between Avdija, Lillard 'healthy' OregonLive.com"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard - BasketNews.com",
     "published": "2026-12-08T01:53:36+00:00",
     "summary": "Deni Avdija ends silence on alarming heated exchange with Damian Lillard BasketNews.com"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard - Larry Brown Sports",
     "published": "2026-12-08T01:09:32+00:00",
     "summary": "Deni Avdija speaks out on his sideline blow-up with Damian Lillard Larry Brown Sports"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Nori aims to strengthen the connection between Morant and Avdija · BlazersArgento - Howl.Link",
     "published": "2026-12-08T00:58:23+00:00",
     "summary": "Nori aims to strengthen the connection between Morant and Avdija · BlazersArgento Howl.Link"
    }
   ]
  }
 ]
}
</input>