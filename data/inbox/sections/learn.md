Write the Learn Something Small section: 3 vocabulary cards, then one concept, then one "on this day" — 5 stories, in that order.

1. Vocabulary — 3 stories, each kind "word". Useful English business & economics terms and short phrases that build the reader's fluency in the domain — the kind of language heard in real business talk, articles and meetings. Skip anything too basic for a sharp student. Vary them across the 3 (a term, a phrase, an idiom). Don't repeat anything in recent_words_and_concepts.
   - headline: the English term or phrase, with the Hebrew equivalent in parentheses — e.g. "Burn rate (קצב שריפת מזומן)".
   - scroll: a one-line definition.
   - coffee: a plain explanation plus one natural English example sentence showing how it is used.
   - deep: 120-200 words — when to use it, common confusions, two or three more example sentences, and the Hebrew term restated.
   - source_refs: [].
2. Concept of the day (kind "concept"). One business or economics idea explained from first principles — for example economic moats, price elasticity, marginal cost, network effects, opportunity cost, unit economics, monetary-policy transmission. If today's Business story illustrates one, prefer that. Don't repeat anything in recent_words_and_concepts.
   - deep: 300-450 words with a concrete worked example.
   - source_refs: [] (or the business story's ref if you tie it to today's story).
3. On this day (kind "on_this_day").
   - Pick the most consequential or fascinating event from on_this_day_candidates.
   - The headline starts with the year.
   - coffee explains the context and why it mattered. deep is 250-400 words.
   - source_refs: the event's ref.

This section opens in English by default, so make the English version your best writing.

Output: write `drafts/learn.json` matching `schemas/learn.schema.json`.

<input>
{
 "on_this_day_candidates": [
  {
   "ref": "wikipedia#0",
   "year": 2016,
   "text": "A fire broke out at an illegally converted warehouse in Oakland, California, killing 36 people.",
   "context": [
    "On December 2, 2016, at about 11:20 p.m. PST, a fire started in a former warehouse that had been unlawfully converted into an artist collective with living spaces in Oakland, California, which was hosting a concert with 80–100 attendees. The building, located in the Fruitvale neighborhood, was zoned for only industrial purposes; residential and entertainment uses were prohibited. The blaze killed 36 people, making it the deadliest fire in the history of Oakland. It was also the deadliest building fire in the United States since The Station nightclub fire in 2003, the deadliest in California since the 1906 San Francisco earthquake and the deadliest mass-casualty event in Oakland since the 1989 Loma Prieta earthquake."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2015,
   "text": "In San Bernardino, California, a married couple carried out a mass shooting at a Christmas party before fleeing and dying in a shootout with police.",
   "context": [
    "San Bernardino is a city in and the county seat of San Bernardino County, California, United States. Located in the Inland Empire region of Southern California, the city had a population of 222,101 in the 2020 census, making it the 18th–most populous city in California. The Riverside–San Bernardino metropolitan area at 4.74 million residents is the 12th-largest metropolitan area in the nation. San Bernardino is the economic, cultural, and political hub of the San Bernardino Valley, sharing that distinction for the wider Inland Empire with its twin city of Riverside."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1989,
   "text": "The Malayan Communist Party and the Malaysian government signed a peace accord to end a 21-year communist insurgency.",
   "context": [
    "The Malayan Communist Party (MCP), officially the Communist Party of Malaya (CPM), was a Marxist–Leninist and anti-imperialist communist party which was active in British Malaya and later, the modern states of Malaysia and Singapore from 1930 to 1989. It was responsible for the creation of both the Malayan Peoples' Anti-Japanese Army and the Malayan National Liberation Army."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1988,
   "text": "Benazir Bhutto (pictured) took office as Prime Minister of Pakistan, becoming the first woman to head the government of a Muslim-majority state.",
   "context": [
    "Benazir Bhutto was a Pakistani stateswoman who twice served as the Prime Minister of Pakistan from 1988 to 1990 and again from 1993 to 1996. She was the first woman elected to head a democratic government in a Muslim-majority country. Ideologically a liberal and a secularist, she chaired the Pakistan People's Party (PPP) from 1982 until her assassination in 2007."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1971,
   "text": "The union and independence of the United Arab Emirates was formally proclaimed at Union House in Dubai, with Sheikh Zayed Al Nahyan (pictured) taking office as the inaugural president.",
   "context": [
    "The United Arab Emirates (UAE), also known simply as the Emirates, is a country in West Asia, situated at the eastern end of the Arabian Peninsula. It is a federal semi-constitutional monarchy made up of seven emirates, with Abu Dhabi serving as its national capital. The UAE borders Oman to the east and northeast, and Saudi Arabia to the south and southwest. It shares maritime borders with Saudi Arabia, Qatar, and Iran in the Persian Gulf, and with Oman in the Gulf of Oman. In 2024, the UAE had an estimated population of over 11 million. Dubai is the country's largest city. Islam is the state religion. Arabic is the official language while English remains the most spoken language and the language of business."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1962,
   "text": "Returning from a fact-finding mission, U.S. senator Mike Mansfield became the first American official to comment adversely on the progress of the Vietnam War.",
   "context": [
    "Michael Joseph Mansfield was an American Democratic Party politician and diplomat who represented Montana in the United States House of Representatives from 1943 to 1953 and United States Senate from 1953 to 1977. As the leader of the Senate Democratic Caucus from 1961 to 1977, Mansfield shepherded Great Society programs through the Senate; his tenure of exactly sixteen years was the longest of any party leader in Senate history, until the record was broken by Mitch McConnell in 2023."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1956,
   "text": "Cuban Revolution: With Fidel Castro, Che Guevara and 80 other members of the 26th of July Movement on board, the yacht Granma reached the shores of Cuba.",
   "context": [
    "The Cuban Revolution was the military and political movement that overthrew the dictatorship of Fulgencio Batista, who had ruled Cuba from 1952 to 1959. The revolution began after the 1952 Cuban coup d'état, in which Batista overthrew the emerging Cuban democracy and consolidated power. Among those who opposed the coup was Fidel Castro, then a young lawyer, who initially tried to challenge the takeover through legal means in the Cuban courts. When these efforts failed, Fidel Castro and his brother Raúl led an armed assault on the Moncada Barracks, a Cuban military post, on 26 July 1953."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1954,
   "text": "The United States Senate voted of 67 to 22 to approve a resolution condemning Senator Joseph McCarthy who continued to serve in the Senate until his death two and a half years later.",
   "context": [
    "The United States Senate is a chamber of the bicameral United States Congress; it is the upper house, and the U.S. House of Representatives is the lower house. Together, the Senate and House have the authority under Article One of the Constitution to make and pass or defeat federal legislation."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1950,
   "text": "Korean War: UN forces began a retreat from North Korea following defeat at the Battle of the Ch'ongch'on River.",
   "context": [
    "The Korean War was an armed conflict fought on the Korean Peninsula between North Korea and South Korea and their allies. North Korea was supported by China and the Soviet Union, while South Korea was supported by the United Nations led by the United States under the auspices of the United Nations Command (UNC)."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1943,
   "text": "World War II: The Luftwaffe conducted a surprise air raid on Allied ships in Bari, Italy, sinking twenty-eight vessels and releasing one ship's secret cargo of mustard gas.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1942,
   "text": "Manhattan Project scientists led by Enrico Fermi initiated the first self-sustaining chain reaction in the experimental nuclear reactor Chicago Pile-1.",
   "context": [
    "The Manhattan Project was a research and development program undertaken during World War II to produce the first nuclear weapons. It was led by the United States in collaboration with the United Kingdom and Canada. The Manhattan Project employed nearly 130,000 people at its peak and cost nearly US$2 billion."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1927,
   "text": "The Ford Motor Company introduced the second version of the Model A (pictured), its first new model in 18 years.",
   "context": [
    "The Ford Motor Company is an American multinational automobile manufacturer headquartered in Dearborn, Michigan, United States. It was founded by Henry Ford and incorporated on June 16, 1903. The company sells automobiles and commercial vehicles under the Ford brand, and luxury cars under its Lincoln brand. It is listed on the New York Stock Exchange under the single-letter ticker symbol F. The Ford family holds a minority stake but, through special Class B shares, retains 40 percent of the voting rights."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1919,
   "text": "Ukrainian Bolsheviks led by Mykhailo Polonsky, as part of the Polonsky conspiracy, attempted to assassinate Nestor Makhno.",
   "context": [
    "Mykhailo Lavrentiyovych Polonsky was a Ukrainian soldier in the Red Army and the leader of a Bolshevik conspiracy to overthrow the Makhnovshchina."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1899,
   "text": "Philippine–American War: A 60-man Filipino rearguard was defeated at the Battle of Tirad Pass, but delayed the American advance long enough to ensure President Emilio Aguinaldo's escape.",
   "context": [
    "The Philippine–American War, known alternatively as the Philippine Insurrection, Filipino–American War, or Tagalog Insurgency, was a conflict from 1898 to 1902 between the United States and the Philippine Republic after the Spanish–American War. The United States ultimately prevailed, and maintained control of the Philippines until independence in 1946, other than a period of Japanese occupation between 1941 and 1945."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1823,
   "text": "U.S. president James Monroe issued the Monroe Doctrine, a proclamation of opposition to European colonialism in the New World.",
   "context": [
    "James Monroe was a Founding Father and the fifth president of the United States, serving from 1817 to 1825. He was the last Founding Father to serve as president. A member of the Democratic-Republican Party, his presidency coincided with the Era of Good Feelings, in which the First Party System of American politics ended with the collapse of the Federalist Party. He also issued the Monroe Doctrine, which deemed any form of foreign interference in the Western Hemisphere as a hostile act against the United States, and his doctrine continues to be denounced, reinstated, and reinterpreted into the 21st century."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1766,
   "text": "The Swedish Freedom of the Press Act, the world's first law supporting the freedom of the press and freedom of information, took effect.",
   "context": [
    "The Freedom of the Press Act is one of four Fundamental Laws of the Realm and thus forms part of the Swedish Constitution. The Act regulates matters regarding freedom of press and principle of public access to official records. The Freedom of the Press Act as well as the Fundamental Law on Freedom of Expression is one of the two \"basic media acts\" in Sweden. The Freedom of the Press Act is derived from the Freedom of the Press Act of 1766; the legislation is regarded as the world's first law supporting the freedom of the press and freedom of information."
   ]
  }
 ],
 "recent_words_and_concepts": [
  "Fiduciary duty (חובת אמון)",
  "Information asymmetry (אי-סימטריית מידע)",
  "Kicking the can down the road (לדחוף את הבעיה קדימה)",
  "Total addressable market (שוק פוטנציאלי כולל)",
  "Boil the ocean (לבשל את האוקיינוס)",
  "Kill the golden goose (להרוג את אווזת הזהב)",
  "Deferred revenue (הכנסה נדחית)",
  "Sweetheart deal (עסקת פינוק)",
  "Smoke and mirrors (עשן ומראות)",
  "Carried interest (קארי / דמי ניהול מבוססי תשואה)",
  "Regulatory arbitrage (ארביטראז' רגולטורי)",
  "Shell game (משחק הקונכיות)",
  "Arm's-length transaction (עסקה בתנאי שוק)",
  "Bear hug (חיבוק דובי)",
  "A rising tide lifts all boats (גאות מרימה את כל הסירות)",
  "Poison pill (גלולת רעל)",
  "War chest (קופת מלחמה)",
  "Herding cats (לרכז חתולים)",
  "Shrinkflation (כיווץ אינפלציוני)",
  "Due diligence (בדיקת נאותות)",
  "Scorched-earth strategy (אסטרטגיית אדמה חרוכה)",
  "Bootstrapping (מיזם ממומן בכוחות עצמיים)",
  "Dead cat bounce (קפיצת החתול המת)",
  "Punching above your weight (להילחם מעל המשקל שלך)",
  "Zombie company (חברת זומבי)",
  "Sweat equity (הון יזע)",
  "Burn the boats (לשרוף את הסירות)",
  "Haircut (תספורת)",
  "Death by a thousand cuts (מיתה באלף חתכים)",
  "Playing with house money (לשחק בכסף של הבית)",
  "Golden parachute (מצנח זהב)",
  "Sandbagging (הערכה שמרנית מכוונת)",
  "Bake-off (תחרות ספקים)",
  "Churn rate (שיעור נטישה)",
  "Bleeding edge (חוד החרב הטכנולוגי)",
  "Jump the shark (לקפוץ מעל הכריש)",
  "Hurdle rate (שיעור תשואה נדרש)",
  "Land and expand (לנחות ולהתרחב)",
  "Throwing good money after bad (להשקיע כסף טוב אחרי כסף רע)",
  "Bellwether (מדד מקדים)",
  "Sticker shock (תדהמת מחיר)",
  "Cash cow (פרת מזומנים)",
  "Vintage (וינטג')",
  "Hockey-stick growth (צמיחת מקל הוקי)",
  "Dogfooding (אכילת מזון הכלבים של עצמך)",
  "Moral hazard (סיכון מוסרי)",
  "Melt-up (עלייה קדחתנית)",
  "Betting the farm (להמר על הכל)",
  "Working Capital (הון חוזר)",
  "Pull-Forward Demand (הקדמת ביקוש)",
  "Low-Hanging Fruit (פרי בשל בהישג יד)",
  "Economic moat (חפיר כלכלי)",
  "First-mover advantage (יתרון הנע הראשון)",
  "Boil the frog (לבשל את הצפרדע)",
  "Loss leader (מוצר מכירת הפסד)",
  "Earnout (תשלום מותנה בתוצאות)",
  "Move the goalposts (להזיז את קווי השער)",
  "Blended rate (שיעור ממוצע משוקלל)",
  "Growing into your valuation (לצמוח לתוך השווי)",
  "When the music stops (כשהמוזיקה נפסקת)",
  "Vesting cliff (צוק הבשלה)",
  "Mark-to-market (הערכה לפי שווי שוק)",
  "Drinking the Kool-Aid (לאמץ נרטיב בעיניים עצומות)",
  "Soft landing (נחיתה רכה)",
  "Base effect (אפקט בסיס)",
  "Kitchen-sinking (לרוקן את כל הבעיות בבת אחת)",
  "Natural hedge (גידור טבעי)",
  "Beat-and-raise (רבעון של עקיפת תחזיות והעלאת תחזית)",
  "Catching a falling knife (לתפוס סכין נופל)",
  "Run rate (קצב שנתי)",
  "Golden handcuffs (אזיקי זהב)",
  "The elephant in the room (הפיל בחדר)",
  "Creative destruction (הרס יצירתי)",
  "Ballpark figure (הערכה גסה)",
  "In the weeds (שקוע בפרטים הקטנים)",
  "Circuit breaker (מנתק מעגל)",
  "Risk-off (מצב הימנעות מסיכון)",
  "Throwing the baby out with the bathwater (לשפוך את התינוק עם המים)",
  "Net interest margin (מרווח ריבית נקי)",
  "Race to the bottom (מירוץ לתחתית)",
  "Skin in the game (עור במשחק)",
  "Take rate (שיעור נטילה)",
  "Move fast and break things (לנוע מהר ולשבור דברים)",
  "The tail wagging the dog (הזנב מכשכש בכלב)",
  "Flywheel effect (אפקט הגלגל התנופה)",
  "Table stakes (דמי כניסה למשחק)",
  "Move the needle (לחולל שינוי משמעותי)",
  "Runway (מסלול מזומנים)",
  "Flight to quality (מעבר לנכסים בטוחים)",
  "Kick the tires (לבדוק מקרוב לפני החלטה)"
 ]
}
</input>