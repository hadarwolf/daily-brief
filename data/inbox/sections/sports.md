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
    "score": "115-122",
    "status": "Final"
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
     "title": "Vignal eyes Dundee head coach job - gossip",
     "published": "2026-12-18T07:28:42+00:00",
     "summary": "Gregory Vignal wants to be Dundee head coach, while Neil Lennon would never rule out another Celtic return as Aalborg are linked with St Mirren's Eseosa Sule."
    },
    {
     "ref": "bbc_football#1",
     "title": "Time to buy Chelsea attackers? FPL gameweek 16 dilemmas",
     "published": "2026-12-18T07:11:21+00:00",
     "summary": "BBC Sport FPL expert Gianni Buttice looks at some of the biggest dilemmas facing Fantasy Premier League managers heading into gameweek 16."
    },
    {
     "ref": "bbc_football#2",
     "title": "Who am I? Plus today's other quizzes",
     "published": "2026-12-18T06:31:14+00:00",
     "summary": "Test your ball knowledge against today's Who Am I?, Five in Five and Brainteaser."
    },
    {
     "ref": "bbc_football#3",
     "title": "Vrancken's Hearts keep believing to secure landmark win",
     "published": "2026-12-17T23:14:55+00:00",
     "summary": "Wouter Vrancken lavishes praise on his Hearts players for their belief as they secure a Conference League play-off tie in February."
    },
    {
     "ref": "bbc_football#4",
     "title": "Vrancken's side keep believing to secure landmark win",
     "published": "2026-12-17T23:14:55+00:00",
     "summary": "Wouter Vrancken lavishes praise on his Hearts players for their belief as they secure a Conference League play-off tie in February."
    },
    {
     "ref": "bbc_football#5",
     "title": "Netflix wins US rights for 2030 & 2034 World Cups",
     "published": "2026-12-17T23:09:32+00:00",
     "summary": "Netflix wins the rights to show the 2030 and 2034 men's World Cups in the United States."
    },
    {
     "ref": "bbc_football#6",
     "title": "Man City to face Everton, Liverpool land Palace in EFL Cup semis",
     "published": "2026-12-17T22:30:26+00:00",
     "summary": "Holders Manchester City will face Everton in the semi-finals of the Carabao Cup, with Liverpool taking on Crystal Palace."
    },
    {
     "ref": "bbc_football#7",
     "title": "Former Spartans manager charged over alleged sexual offences",
     "published": "2026-12-17T21:29:23+00:00",
     "summary": "Dougie Samuel left his role at Edinburgh-based club Spartans in September following \"allegations of misconduct\"."
    },
    {
     "ref": "bbc_football#8",
     "title": "Man Utd target defender Simakan - Friday's gossip",
     "published": "2026-12-17T21:24:52+00:00",
     "summary": "Manchester United target defender Mohamed Simakan, but are likely to miss out on Jean-Philippe Mateta, while Juventus are also keen on Mateta, and Mateo Kovacic is on AC Milan's radar."
    },
    {
     "ref": "bbc_football#9",
     "title": "Two men charged as Spurs' Udogie allegedly threatened with gun",
     "published": "2026-12-17T19:24:16+00:00",
     "summary": "A football agent is one of two men to be charged by police after Tottenham defender Destiny Udogie is allegedly threatened with an imitation gun."
    },
    {
     "ref": "bbc_football#10",
     "title": "Sutton's predictions v Mr Blobby & The Wild Things",
     "published": "2026-12-17T17:35:39+00:00",
     "summary": "BBC Sport football expert Chris Sutton takes on Mr Blobby and rock band The Wild Things, plus the BBC readers and AI, with his predictions for this weekend's Premier League fixtures."
    },
    {
     "ref": "bbc_football#11",
     "title": "Football Daily",
     "published": "2026-12-17T16:37:00+00:00",
     "summary": "This window could be chaotic. Miguel Delaney & Tom Allnutt join Rick & Lloyd to explain."
    },
    {
     "ref": "bbc_football#12",
     "title": "Fan protests, relegation fears - Lazio are Serie A's surprise leaders",
     "published": "2026-12-17T16:29:22+00:00",
     "summary": "With fans boycotting their home matches and the team suffering a humiliating cup exit, Lazio were a team in crisis. Now they are top of Serie A and aiming for their first title since 2000."
    },
    {
     "ref": "bbc_football#13",
     "title": "Ex-England star Ince charged with assaulting police officer",
     "published": "2026-12-17T15:31:35+00:00",
     "summary": "The ex-Manchester United and Liverpool star was allegedly seen driving above the speed limit."
    },
    {
     "ref": "bbc_football#14",
     "title": "Edwards in Norwich frame as Canaries assess options",
     "published": "2026-12-17T14:54:53+00:00",
     "summary": "Former Wolves boss Rob Edwards is an option to become interim Norwich City head coach following Philippe Clement's cancer diagnosis."
    },
    {
     "ref": "bbc_football#15",
     "title": "Rangers' Neil out for two months after operation",
     "published": "2026-12-17T14:20:42+00:00",
     "summary": "Rangers vice-captain Dan Neil faces around eight weeks after having an operation on a broken collarbone."
    },
    {
     "ref": "bbc_football#16",
     "title": "Rangers' Neil out for two months after collarbone operation",
     "published": "2026-12-17T14:20:42+00:00",
     "summary": "Rangers vice-captain Dan Neil faces around eight weeks after having an operation on a broken collarbone."
    },
    {
     "ref": "bbc_football#17",
     "title": "England's World Cup group stage TV picks revealed",
     "published": "2026-12-17T13:00:10+00:00",
     "summary": "The BBC will show England's final two group-stage matches at next summer's Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#18",
     "title": "England's World Cup group stage TV picks revealed",
     "published": "2026-12-17T13:00:10+00:00",
     "summary": "The BBC will show England's final two group-stage matches at next summer's Women's World Cup in Brazil."
    },
    {
     "ref": "bbc_football#19",
     "title": "Euro Leagues",
     "published": "2026-12-17T12:56:00+00:00",
     "summary": "The first red card of Scott McTominay’s career - plus can Lazio stay on top in Serie A?"
    },
    {
     "ref": "bbc_football#20",
     "title": "Ipswich boss O'Neil's future uncertain before Brighton match",
     "published": "2026-12-17T12:50:33+00:00",
     "summary": "Sources tell BBC Sport that Ipswich Town boss Gary O'Neil's future is under substantial scrutiny heading into the weekend."
    },
    {
     "ref": "bbc_football#21",
     "title": "Fletcher has 'lot of potential' despite lack of Man Utd minutes",
     "published": "2026-12-17T12:03:43+00:00",
     "summary": "Tyler Fletcher has potential but must keep pushing to impress new manager Mauricio Pochettino after a frustrating few months since travelling with Scotland to the World Cup, Manchester United Under-21 coach Adam Lawrence has stated."
    },
    {
     "ref": "bbc_football#22",
     "title": "Fletcher has 'lot of potential' despite lack of Man Utd minutes",
     "published": "2026-12-17T12:03:43+00:00",
     "summary": "Tyler Fletcher has potential but must keep pushing to impress new manager Mauricio Pochettino after a frustrating few months since travelling with Scotland to the World Cup, Manchester United Under-21 coach Adam Lawrence has stated."
    },
    {
     "ref": "bbc_football#23",
     "title": "Russo scores hat-trick as Arsenal thrash Inter",
     "published": "2026-12-17T11:53:02+00:00",
     "summary": "Alessia Russo scores a hat-trick as Arsenal thrash Inter Milan in Italy - but they still have to settle for a place in the Women's Champions League knockout play-offs."
    },
    {
     "ref": "bbc_football#24",
     "title": "Belgian FA considers legal action against Fifa over Balogun",
     "published": "2026-12-17T11:05:43+00:00",
     "summary": "The Belgian FA says it will \"seek external legal expertise\" after failing to receive answers over the suspended ban for US striker Folarin Balogun at the World Cup."
    }
   ]
  },
  {
   "outlet": "ESPN NBA",
   "lang": "en",
   "items": [
    {
     "ref": "espn_nba#0",
     "title": "Nuggets' Adelman feels sting of Gordon trade: 'Going to miss coaching him'",
     "published": "2026-12-18T05:56:29+00:00",
     "summary": "Nuggets coach David Adelman was still a little shaken a day after Aaron Gordon, who helped Denver win its first and only NBA title, was traded to the LA Clippers on Wednesday night."
    },
    {
     "ref": "espn_nba#1",
     "title": "👀 Marks' trade season preview: Players, picks, deals to watch",
     "published": "2026-12-18T05:56:29+00:00",
     "summary": "Happy NBA trade season! To celebrate, we're examining the top priorities, targets and draft assets -- and ESPN Trade Lab proposals -- for all 30 teams."
    },
    {
     "ref": "espn_nba#2",
     "title": "Embiid shines with 30, declares 'I'm not getting traded' after Sixers' win",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "Sixers star Joel Embiid shrugged off reports that he might be traded and scored 30 points in Thursday's 111-108 win over the Mavericks."
    },
    {
     "ref": "espn_nba#3",
     "title": "Sources: NBA floats plan for teams to protect full rosters in expansion draft",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "Under a new proposal, NBA teams would be able to offer three second-round draft picks to protect their entire roster from an expansion draft, sources told ESPN."
    },
    {
     "ref": "espn_nba#4",
     "title": "NBA to hold annual preseason game in Doha amid Europe league ambitions",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "The NBA has announced plans to hold an annual preseason game in Doha as part of a collaboration with Qatar Sports Investments that could have a wider impact on a proposed European league."
    },
    {
     "ref": "espn_nba#5",
     "title": "Raptors lose Kawhi for at least 2 months after knee procedure",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "Raptors star Kawhi Leonard underwent an arthroscopic procedure to address his swelling left knee and will miss at least two months, the team announced Thursday."
    },
    {
     "ref": "espn_nba#6",
     "title": "Celtics re-sign president of basketball ops Stevens to multiyear extension",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "The Celtics have re-signed president of basketball operations Brad Stevens to a multiyear extension, continuing his ties to the franchise for a 15th season and beyond."
    },
    {
     "ref": "espn_nba#7",
     "title": "Nuggets' Jokic, Blazers' Morant fined $25K each for late-game scuffle",
     "published": "2026-12-18T05:56:28+00:00",
     "summary": "Nuggets center Nikola Jokic and Trail Blazers guard Ja Morant were each fined $25,000 by the NBA for their roles in a late-game scuffle Tuesday night."
    },
    {
     "ref": "espn_nba#8",
     "title": "Inside the NBA's deal with Kawhi Leonard that iced out Steve Ballmer and the Clippers",
     "published": "2026-12-17T23:06:41+00:00",
     "summary": "The secretly negotiated agreement not only blindsided the Clippers but eliminated Steve Ballmer's best line of defense, effectively ending the NBA's yearlong investigation once and for all."
    },
    {
     "ref": "espn_nba#9",
     "title": "NBA expansion is coming to Las Vegas and Seattle: Everything we know right now",
     "published": "2026-12-17T22:43:16+00:00",
     "summary": "The NBA is expected to approve ownership groups for Las Vegas and Seattle expansion. Here's what that means for the league and cities involved."
    },
    {
     "ref": "espn_nba#10",
     "title": "Grades for the Nuggets-Clippers trade: How much does Aaron Gordon have left?",
     "published": "2026-12-17T19:29:34+00:00",
     "summary": "We're grading the biggest NBA trades of the season, including the deal that sent Gordon, Nnaji and picks to the Clippers for Hachimura, Jones and Dunn."
    },
    {
     "ref": "espn_nba#11",
     "title": "Is Keaton Wagler the biggest winner of the Aaron Gordon trade?",
     "published": "2026-12-17T16:11:24+00:00",
     "summary": "Eric Moody outlines the fantasy impact on both the Nuggets and Clippers following their trade."
    },
    {
     "ref": "espn_nba#12",
     "title": "Is Jeff Teague the same coach his players hear on the podcast?",
     "published": "2026-12-17T14:33:54+00:00",
     "summary": "The former NBA All-Star has found a second act as a podcast star and high school basketball coach, but how much of his unfiltered on-air personality carries over to the court?"
    },
    {
     "ref": "espn_nba#13",
     "title": "2027 NBA draft rankings: Updated top 100 prospects",
     "published": "2026-12-17T10:32:53+00:00",
     "summary": "Jeremy Woo ranks the top 100 prospects in the 2027 draft class. Which players moved up or got bumped down?"
    },
    {
     "ref": "espn_nba#14",
     "title": "NBA Power Rankings: Who is the most impactful bench player on all 30 teams?",
     "published": "2026-12-17T06:43:23+00:00",
     "summary": "Our NBA insiders crown the most important reserves on every roster in a season where depth is paramount."
    },
    {
     "ref": "espn_nba#15",
     "title": "Draft lottery projections: Which teams are likely to get the No. 1 pick?",
     "published": "2026-12-17T06:43:22+00:00",
     "summary": "The NBA's new 3-2-1 lottery will take place in May, with 16 teams in the running for the No. 1 pick. Here are the details."
    },
    {
     "ref": "espn_nba#16",
     "title": "The fight life of Celtics coach Joe Mazzulla",
     "published": "2026-12-16T23:46:59+00:00",
     "summary": "Mazzulla's dedication to MMA is the perfect window into his quest to get better as an NBA coach."
    },
    {
     "ref": "espn_nba#17",
     "title": "What's next for Damian Lillard? Here's everything we know so far",
     "published": "2026-12-16T20:43:36+00:00",
     "summary": "Here's what our insiders are hearing about Lillard's condition, what it means for the Blazers and how it might impact the rest of the future Hall of Famer's career."
    }
   ]
  },
  {
   "outlet": "ESPN FC",
   "lang": "en",
   "items": [
    {
     "ref": "espn_soccer#0",
     "title": "Endrick asks for January exit from Madrid: 'I want to leave, to get minutes'",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Endrick has confirmed that he wants to leave Real Madrid this January, with the young forward saying he wants \"to get minutes\" and has \"faith\" that his situation will be resolved in the upcoming transfer window."
    },
    {
     "ref": "espn_soccer#1",
     "title": "USWNT's Swanson signs 'landmark' high impact player deal with Chicago",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Forward Mallory Swanson signed a new contract with the Chicago Stars FC through 2029 to become the team's first signing under the NWSL's High Impact Player rule."
    },
    {
     "ref": "espn_soccer#2",
     "title": "FIFA confirms Netflix U.S. broadcast rights for 2030, '34 World Cups",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "FIFA officially announced Thursday that Netflix won the U.S. rights to stream the 2030 and 2034 men's World Cups."
    },
    {
     "ref": "espn_soccer#3",
     "title": "Mitrovic downplays Revolution's past finals heartbreak ahead of MLS Cup",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "New England Revolution coach Marko Mitrovic said every club exists to win MLS Cup as his team looks to claim the trophy for the first time Friday against the Vancouver Whitecaps after falling short in its five previous finals appearances."
    },
    {
     "ref": "espn_soccer#4",
     "title": "Sorensen defends Whitecaps' turf, predicts 'electric' final with Revs",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Vancouver Whitecaps manager Jesper Sorensen defended his home venue's use of an artificial surface, saying, \"things are different for a reason,\" before predicting an electric atmosphere for the final on Friday."
    },
    {
     "ref": "espn_soccer#5",
     "title": "Liverpool draw Palace, Man City to face Everton in Carabao Cup semis",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Record 10-time winners Liverpool will take on Crystal Palace in the semifinals of the Carabao Cup, while holders Man City will face Everton."
    },
    {
     "ref": "espn_soccer#6",
     "title": "RB Leipzig rule out January transfer for Arsenal-linked Nusa",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Arsenal have been dealt a blow ahead of any potential pursuit of Antonio Nusa in January after RB Leipzig made it clear they want to keep the winger for the rest of the season"
    },
    {
     "ref": "espn_soccer#7",
     "title": "FIFA 'surprised' by Belgium weighing legal action over Balogun case",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "FIFA said it was \"surprised\" by the Belgium FA's statement that it was considering legal action as it continues to push for answers over the Folarin Balogun case."
    },
    {
     "ref": "espn_soccer#8",
     "title": "🎅Haaland teases Man United fan while dressed as Santa",
     "published": "2026-12-18T01:16:52+00:00",
     "summary": "Manchester City striker Erling Haaland got into the festive spirit by dressing up as Santa Claus -- and couldn't resist taking a cheeky dig at Manchester United."
    },
    {
     "ref": "espn_soccer#9",
     "title": "ESPN ScoutCenter: Who could Bayern sign to replace the injured Kane?",
     "published": "2026-12-17T23:01:00+00:00",
     "summary": "Bayern Munich have struggled without star striker Harry Kane up front, but who could come in to replace him in the short- and long-term?"
    },
    {
     "ref": "espn_soccer#10",
     "title": "MLS Cup predictions: Will Vancouver's revenge tour extend Revs' winless run?",
     "published": "2026-12-17T19:53:14+00:00",
     "summary": "Vancouver is on a mission after losing last year's MLS Cup, but New England has lost five straight finals. Who will win? We make our predictions."
    },
    {
     "ref": "espn_soccer#11",
     "title": "Meet Will Lankshear: Hyped as 'the next Kane,' and with more goals than Haaland",
     "published": "2026-12-17T16:32:30+00:00",
     "summary": "Middlesbrough striker Will Lankshear is the name on everyone's lips ahead of the January transfer window. But could he step up to the Premier League?"
    },
    {
     "ref": "espn_soccer#12",
     "title": "Transfer rumors, news: Man United eye Dortmund defender Schlotterbeck",
     "published": "2026-12-17T16:32:29+00:00",
     "summary": "Manchester United are exploring a loan deal for center back Mohamed Simakan. Transfer Talk has the latest."
    },
    {
     "ref": "espn_soccer#13",
     "title": "ESPN FC Women's Rank: The top 50 soccer players in the world",
     "published": "2026-12-17T13:22:13+00:00",
     "summary": "With just six months until the Women's World Cup, we rank the world's best players with help from an expert voting panel of renowned coaches, sporting directors and analysts."
    },
    {
     "ref": "espn_soccer#14",
     "title": "Bah! Humbug! Rating 2026's ugliest Christmas sweaters from top soccer teams",
     "published": "2026-12-17T13:19:44+00:00",
     "summary": "It's the most wonderful time of the year! We peruse the most stylish and garish sweaters that soccer clubs have made for fans to wear over the holidays."
    },
    {
     "ref": "espn_soccer#15",
     "title": "Liverpool flex the strength in depth they'll need for holiday fixtures",
     "published": "2026-12-17T08:44:43+00:00",
     "summary": "Liverpool will need their fringe players to step up over the festive period, and Wednesday's Carabao Cup quarterfinal win showed what they're capable of."
    },
    {
     "ref": "espn_soccer#16",
     "title": "Man City reach Carabao Cup semifinals and it might mean more than any PL result",
     "published": "2026-12-17T08:44:43+00:00",
     "summary": "Lifting the Carabao Cup might mean more for Man City than winning the Premier League."
    },
    {
     "ref": "espn_soccer#17",
     "title": "UWCL grades for all 18 teams: Bayern get A+ after surprise 4-2 win vs. Barça",
     "published": "2026-12-17T08:44:20+00:00",
     "summary": "The 2026-27 UEFA Women's Champions League league phase is over. Here are the grades for all 18 teams."
    },
    {
     "ref": "espn_soccer#18",
     "title": "Women's Champions League permutations: Which teams qualified for knockouts?",
     "published": "2026-12-17T08:44:20+00:00",
     "summary": "The UEFA Women's Champions League group stage concluded Wednesday, so who has qualified and how does the knockout draw work?"
    },
    {
     "ref": "espn_soccer#19",
     "title": "What next for the Glazers at Man United? Will they sell amid relegation battle, or wait until February?",
     "published": "2026-12-16T08:59:08+00:00",
     "summary": "Would the Glazer family sell Manchester United amid their battle against Premier League relegation? And why is Feb. 20 such an important date?"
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
     "published": "2026-12-18T06:15:48+00:00",
     "summary": "Lionel Messi has 'two or three years' left as Cristiano Ronaldo rivalry drives 'two animals' The National"
    },
    {
     "ref": "gnews_inter_miami#1",
     "title": "Buzzinho Turned FC 27 Hours Into a Trip to Miami - DANAMIC",
     "published": "2026-12-18T06:02:35+00:00",
     "summary": "Buzzinho Turned FC 27 Hours Into a Trip to Miami DANAMIC"
    },
    {
     "ref": "gnews_inter_miami#2",
     "title": "LA Galaxy (AGENT) v Inter Miami CF (FORCE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T04:24:20+00:00",
     "summary": "LA Galaxy (AGENT) v Inter Miami CF (FORCE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#3",
     "title": "Inter Miami’s Lionel Messi wins historic third Landon Donovan MLS MVP award - MLSsoccer.com",
     "published": "2026-12-18T03:47:15+00:00",
     "summary": "Inter Miami’s Lionel Messi wins historic third Landon Donovan MLS MVP award MLSsoccer.com"
    },
    {
     "ref": "gnews_inter_miami#4",
     "title": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T02:48:02+00:00",
     "summary": "New York City FC (UNLEASHED) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#5",
     "title": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:49:44+00:00",
     "summary": "LA Galaxy (EXECUTIONER) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#6",
     "title": "Inter Miami CF (DANTE) v Whitecaps FC (GRIMACE) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:25:40+00:00",
     "summary": "Inter Miami CF (DANTE) v Whitecaps FC (GRIMACE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#7",
     "title": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds - FanDuel Sportsbook",
     "published": "2026-12-18T01:25:40+00:00",
     "summary": "Inter Miami CF (DANTE) v New York City FC (UNLEASHED) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#8",
     "title": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups - Sofascore",
     "published": "2026-12-18T00:32:00+00:00",
     "summary": "Juventus ZC vs Inter Miami ZC live score, H2H and lineups Sofascore"
    },
    {
     "ref": "gnews_inter_miami#9",
     "title": "Whitecaps FC (GRIMACE) v Inter Miami CF (DANTE) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T23:51:01+00:00",
     "summary": "Whitecaps FC (GRIMACE) v Inter Miami CF (DANTE) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#10",
     "title": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds - FanDuel Sportsbook",
     "published": "2026-12-17T21:36:21+00:00",
     "summary": "Inter Miami CF (RIVAL) v New York City FC (NAVY) Odds FanDuel Sportsbook"
    },
    {
     "ref": "gnews_inter_miami#11",
     "title": "Columbus Crew's Brais Mendez talks matchup vs Messi, Inter Miami CF - USA Today",
     "published": "2026-12-17T21:19:40+00:00",
     "summary": "Columbus Crew's Brais Mendez talks matchup vs Messi, Inter Miami CF USA Today"
    },
    {
     "ref": "gnews_inter_miami#12",
     "title": "Lionel Messi makes MLS history with third consecutive MVP award - Soy Futbol",
     "published": "2026-12-17T20:08:40+00:00",
     "summary": "Lionel Messi makes MLS history with third consecutive MVP award Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#13",
     "title": "On Sale Now: Group Tickets for Inter Miami CF 2027 Sprint Season - Inter Miami CF",
     "published": "2026-12-17T20:06:42+00:00",
     "summary": "On Sale Now: Group Tickets for Inter Miami CF 2027 Sprint Season Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#14",
     "title": "Thomas Müller leads Vancouver Whitecaps back to MLS Cup - Soy Futbol",
     "published": "2026-12-17T20:02:36+00:00",
     "summary": "Thomas Müller leads Vancouver Whitecaps back to MLS Cup Soy Futbol"
    },
    {
     "ref": "gnews_inter_miami#15",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T19:52:30+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#16",
     "title": "Season in Review: Your 2026 Inter Miami CF Team - Inter Miami CF",
     "published": "2026-12-17T19:24:36+00:00",
     "summary": "Season in Review: Your 2026 Inter Miami CF Team Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#17",
     "title": "Inter Miami CF Academy Product Lesther García Joins Real Club Deportivo España - Inter Miami CF",
     "published": "2026-12-17T18:11:40+00:00",
     "summary": "Inter Miami CF Academy Product Lesther García Joins Real Club Deportivo España Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#18",
     "title": "Crew on Messi, Inter Miami matchup: 'Job's not done' - USA Today",
     "published": "2026-12-17T16:54:02+00:00",
     "summary": "Crew on Messi, Inter Miami matchup: 'Job's not done' USA Today"
    },
    {
     "ref": "gnews_inter_miami#19",
     "title": "Inter Miami CF Teams Up with Baptist Health for a Special Holiday Celebration for Pediatric Cancer Patients - Inter Miami CF",
     "published": "2026-12-17T16:06:24+00:00",
     "summary": "Inter Miami CF Teams Up with Baptist Health for a Special Holiday Celebration for Pediatric Cancer Patients Inter Miami CF"
    },
    {
     "ref": "gnews_inter_miami#20",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season, Major League Soccer - Forza Football",
     "published": "2026-12-17T15:16:56+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season, Major League Soccer Forza Football"
    },
    {
     "ref": "gnews_inter_miami#21",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season, Major League Soccer - Forza Football",
     "published": "2026-12-17T15:16:54+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season, Major League Soccer Forza Football"
    },
    {
     "ref": "gnews_inter_miami#22",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:46:05+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#23",
     "title": "Every Suárez goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:41:20+00:00",
     "summary": "Every Suárez goal for Inter Miami in the 2026 MLS season OneFootball"
    },
    {
     "ref": "gnews_inter_miami#24",
     "title": "Every Casemiro goal for Inter Miami in the 2026 MLS season - OneFootball",
     "published": "2026-12-17T14:41:02+00:00",
     "summary": "Every Casemiro goal for Inter Miami in the 2026 MLS season OneFootball"
    }
   ]
  },
  {
   "outlet": "Google News — Deni Avdija / Ben Saraf",
   "lang": "en",
   "items": [
    {
     "ref": "gnews_israeli_nba#0",
     "title": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 - KATU",
     "published": "2026-12-18T06:08:51+00:00",
     "summary": "Rip City Wrap-Up: Blazers beat the Pacers, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#1",
     "title": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples - NDTV Sports",
     "published": "2026-12-18T05:32:13+00:00",
     "summary": "Shorthanded Portland Trail Blazers Crush Indiana Pacers 108-100 Behind Deni Avdija, Ja Morant, And Toumani Camara’s Six Triples NDTV Sports"
    },
    {
     "ref": "gnews_israeli_nba#2",
     "title": "NBA Most Improved Player Odds & Favorites for 2027 - sports.betmgm.com",
     "published": "2026-12-18T05:13:47+00:00",
     "summary": "NBA Most Improved Player Odds & Favorites for 2027 sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#3",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T04:25:49+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#4",
     "title": "Trail Blazers' Deni Avdija: Picks up another double-double - CBS Sports",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Trail Blazers' Deni Avdija: Picks up another double-double CBS Sports"
    },
    {
     "ref": "gnews_israeli_nba#5",
     "title": "Deni Avdija News: Picks up another double-double - RotoWire",
     "published": "2026-12-18T04:07:29+00:00",
     "summary": "Deni Avdija News: Picks up another double-double RotoWire"
    },
    {
     "ref": "gnews_israeli_nba#6",
     "title": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 - USA Today",
     "published": "2026-12-18T03:22:36+00:00",
     "summary": "Portland Trail Blazers at Indiana Pacers - NBA Game Summary - Dec 17, 2026 USA Today"
    },
    {
     "ref": "gnews_israeli_nba#7",
     "title": "Trail Blazers open road trip with win in Indiana, 108-100 - KATU",
     "published": "2026-12-18T03:15:39+00:00",
     "summary": "Trail Blazers open road trip with win in Indiana, 108-100 KATU"
    },
    {
     "ref": "gnews_israeli_nba#8",
     "title": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers - The Times of Israel",
     "published": "2026-12-18T03:10:48+00:00",
     "summary": "Israeli NBA player Deni Avdija stars in Trail Blazers’ 108-100 win over Pacers The Times of Israel"
    },
    {
     "ref": "gnews_israeli_nba#9",
     "title": "The Portland Trail Blazers held firm down the stretch against Indiana. - NBA.com",
     "published": "2026-12-18T03:06:16+00:00",
     "summary": "The Portland Trail Blazers held firm down the stretch against Indiana. NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#10",
     "title": "Trail Blazers 108-100 Pacers (Dec 17, 2026) Game Recap - ESPN",
     "published": "2026-12-18T03:02:31+00:00",
     "summary": "Trail Blazers 108-100 Pacers (Dec 17, 2026) Game Recap ESPN"
    },
    {
     "ref": "gnews_israeli_nba#11",
     "title": "See photos of the Indiana Pacers game against the Portland Trail Blazers - IndyStar",
     "published": "2026-12-18T03:01:00+00:00",
     "summary": "See photos of the Indiana Pacers game against the Portland Trail Blazers IndyStar"
    },
    {
     "ref": "gnews_israeli_nba#12",
     "title": "Deni Avdija Props Today: Live Odds, Trends, & Lines - sports.betmgm.com",
     "published": "2026-12-18T02:55:18+00:00",
     "summary": "Deni Avdija Props Today: Live Odds, Trends, & Lines sports.betmgm.com"
    },
    {
     "ref": "gnews_israeli_nba#13",
     "title": "Trail Blazers beat the Pacers 108-100 to end a 4-game losing streak - Bozeman Daily Chronicle",
     "published": "2026-12-18T02:50:47+00:00",
     "summary": "Trail Blazers beat the Pacers 108-100 to end a 4-game losing streak Bozeman Daily Chronicle"
    },
    {
     "ref": "gnews_israeli_nba#14",
     "title": "Deni Avdija throws it down - NBA.com",
     "published": "2026-12-18T02:45:34+00:00",
     "summary": "Deni Avdija throws it down NBA.com"
    },
    {
     "ref": "gnews_israeli_nba#15",
     "title": "Deni Avdija with the flush, 12/17/2026 - Yahoo Sports",
     "published": "2026-12-18T02:42:13+00:00",
     "summary": "Deni Avdija with the flush, 12/17/2026 Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#16",
     "title": "December 17, 2026: Indiana vs Portland: Total Rebounds Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-17T23:54:34+00:00",
     "summary": "December 17, 2026: Indiana vs Portland: Total Rebounds Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#17",
     "title": "December 17, 2026: Indiana vs Portland: Double-doubles Men's Pro Basketball Prediction Market - Robinhood",
     "published": "2026-12-17T23:24:24+00:00",
     "summary": "December 17, 2026: Indiana vs Portland: Double-doubles Men's Pro Basketball Prediction Market Robinhood"
    },
    {
     "ref": "gnews_israeli_nba#18",
     "title": "3 Trade Targets Who Won't Break the Bank for the Blazers - Yahoo Sports",
     "published": "2026-12-17T17:00:05+00:00",
     "summary": "3 Trade Targets Who Won't Break the Bank for the Blazers Yahoo Sports"
    },
    {
     "ref": "gnews_israeli_nba#19",
     "title": "Trail Blazers vs. Pacers Prediction, Odds and Best NBA Prop Bets for Thursday, Dec. 17 - Sports Illustrated",
     "published": "2026-12-17T15:20:00+00:00",
     "summary": "Trail Blazers vs. Pacers Prediction, Odds and Best NBA Prop Bets for Thursday, Dec. 17 Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#20",
     "title": "Best NBA Prop Bets Today (Predictions for Cooper Flagg, Deni Avdija, Dyson Daniels on Thursday) - Sports Illustrated",
     "published": "2026-12-17T15:03:34+00:00",
     "summary": "Best NBA Prop Bets Today (Predictions for Cooper Flagg, Deni Avdija, Dyson Daniels on Thursday) Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#21",
     "title": "Blazers Kick Off Road Trip vs. Tyrese Haliburton, Red-Hot Pacers - Sports Illustrated",
     "published": "2026-12-17T14:00:00+00:00",
     "summary": "Blazers Kick Off Road Trip vs. Tyrese Haliburton, Red-Hot Pacers Sports Illustrated"
    },
    {
     "ref": "gnews_israeli_nba#22",
     "title": "Deni Avdija scores team-high 25 points vs. DEN - NBC Sports",
     "published": "2026-12-17T07:15:47+00:00",
     "summary": "Deni Avdija scores team-high 25 points vs. DEN NBC Sports"
    },
    {
     "ref": "gnews_israeli_nba#23",
     "title": "Deni Avdija Prop Picks & Prediction - 12/17/26 - Picks and Parlays",
     "published": "2026-12-17T06:52:00+00:00",
     "summary": "Deni Avdija Prop Picks & Prediction - 12/17/26 Picks and Parlays"
    },
    {
     "ref": "gnews_israeli_nba#24",
     "title": "Portland vs Indiana: Points - Coinbase",
     "published": "2026-12-17T05:10:00+00:00",
     "summary": "Portland vs Indiana: Points Coinbase"
    }
   ]
  }
 ]
}
</input>