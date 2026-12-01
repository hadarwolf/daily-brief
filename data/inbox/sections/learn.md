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
   "year": 2019,
   "text": "Vivianne Miedema scored six goals and had four assists for Arsenal W.F.C. in their 11–1 victory over Bristol City W.F.C., which broke the record for the most goals scored in a FA Women's Super League match.",
   "context": [
    "Anna Margaretha Marina Astrid \"Vivianne\" Miedema is a Dutch professional footballer who plays as a striker or attacking midfielder for Women's Super League club Manchester City and the Netherlands national team. She previously played for Arsenal, Bayern Munich, and SC Heerenveen."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1991,
   "text": "A referendum held to ratify the Act of Declaration of Independence of Ukraine passed with more than 92 percent of the vote.",
   "context": [
    "A referendum on the Act of Declaration of Independence was held in Ukraine on 1 December 1991. An overwhelming majority of 92% of voters approved the declaration of independence made by the Verkhovna Rada on 24 August 1991. The public vote was held in response to the failed August coup and the New Union Treaty not being signed."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1988,
   "text": "Five armed men hijacked a bus carrying schoolchildren and a teacher in Ordzhonikidze (now Vladikavkaz, Russia), and were later given an Ilyushin Il-76 aircraft and ransom for the release of the hostages.",
   "context": [
    "On 1 December 1988, a LAZ-697 bus carrying around thirty pupils and one teacher from school 42 in Ordzhonikidze, Soviet Union was hijacked by five-armed criminals, led by Pavel Yakshiyants."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1974,
   "text": "Two Boeing 727s, TWA Flight 514 and Northwest Orient Airlines Flight 6231, crashed in the eastern United States in unrelated circumstances, killing 95 people on board both aircraft.",
   "context": [
    "The Boeing 727 is an American narrow-body trijet that was developed and produced by Boeing Commercial Airplanes. After the heavier 707 quadjet was introduced in 1958, Boeing addressed the demand for shorter flight lengths from smaller airports. On December 5, 1960, the 727 was launched with 40 orders each from United Airlines and Eastern Air Lines. The first 727-100 rolled out on November 27, 1962, first flew on February 9, 1963, and entered service with Eastern on February 1, 1964."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1971,
   "text": "A period of political and economic reforms in the Socialist Republic of Croatia came to an end as the League of Communists of Yugoslavia decided to purge the state's reformist leadership.",
   "context": [
    "The Croatian Spring, or Maspok, was a political conflict that took place from 1967 to 1971 in the Socialist Republic of Croatia, at the time part of the Socialist Federal Republic of Yugoslavia. As one of six republics comprising Yugoslavia at the time, Croatia was ruled by the League of Communists of Croatia (SKH), nominally independent from the League of Communists of Yugoslavia (SKJ), led by President Josip Broz Tito. The 1960s in Yugoslavia were marked by a series of reforms aimed at improving the economic situation in the country and increasingly politicised efforts by the leadership of the republics to protect the economic interests of their respective republics. As part of this, political conflict occurred in Croatia when reformers within the SKH, generally aligned with the Croatian cultural society Matica hrvatska, came into conflict with conservatives."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1966,
   "text": "The Pit, now one of U.S. college basketball's premier arenas, officially opened on the campus of the University of New Mexico.",
   "context": [
    "The Pit is an indoor arena in Albuquerque, New Mexico, serving primarily as the home venue of the University of New Mexico Lobos basketball teams. The facility opened in 1966 as University Arena but gained the nickname \"The Pit\" due to its innovative subterranean design, with its playing floor 37 feet (11 m) below street level. The arena is located on the UNM South Campus and has a seating capacity of 15,411 for basketball and up to 13,480 for concerts, with 40 luxury suites and 365 club seats."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1959,
   "text": "Twelve countries signed the Antarctic Treaty, the first arms control agreement established during the Cold War, banning military activity in the Antarctic and setting the continent aside as a scientific preserve.",
   "context": [
    "The Antarctic Treaty and related agreements, collectively known as the Antarctic Treaty System (ATS), regulate international relations with respect to Antarctica, Earth's only continent without a native human population. It was the first arms control agreement established during the Cold War, designating the continent as a scientific preserve, establishing freedom of scientific investigation, and banning military activity; for the purposes of the treaty system, Antarctica is defined as all the land and ice shelves south of 60°S latitude. Since September 2004, the Antarctic Treaty Secretariat, which implements the treaty system, is headquartered in Buenos Aires, Argentina."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1958,
   "text": "The musical Flower Drum Song by Rodgers and Hammerstein premiered on Broadway.",
   "context": [
    "Flower Drum Song was the eighth musical by the team of Rodgers and Hammerstein. It is based on the 1957 novel, The Flower Drum Song, by Chinese-American author C. Y. Lee. It premiered on Broadway in 1958 and was then performed in the West End and on tour. It was adapted for a 1961 musical film."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1955,
   "text": "Rosa Parks was arrested for refusing to give up her seat on a public bus to a white man in Montgomery, Alabama, United States, sparking the Montgomery bus boycott.",
   "context": [
    "Rosa Louise McCauley Parks was an American civil rights activist. She is best known for her 1955 refusal to move from her seat on a bus in Montgomery, Alabama, in defiance of Jim Crow racial segregation laws, which sparked the Montgomery bus boycott. She is sometimes known as the \"mother of the civil rights movement\"."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1953,
   "text": "American men's magazine Playboy was founded in Chicago by Hugh Hefner and his associates.",
   "context": [
    "Playboy is an American quarterly men's erotic, lifestyle, and entertainment magazine, that covers culture and sex. Founded by Hugh Hefner and associates in 1953 and since under the control of PLBY Group. The magazine has played an important role in the sexual revolution and is one of the most well-known brands with a presence in nearly every medium. It is known for its nude and semi-nude centerfolds of female models, known as Playmates. It is also noted for its interviews with celebrities, authors, politicians and contributions from novelists such as Arthur C. Clarke, Ian Fleming, Vladimir Nabokov, P. G. Wodehouse, Roald Dahl, Haruki Murakami, and Margaret Atwood. Alongside showcasing the work of cartoonists such as Jack Cole, Eldon Dedini, Jules Feiffer, Shel Silverstein, Roy Raymonde, and Rowland B. Wilson. Since 2026, Phillip Picardi has served as editor-in-chief, previous editors include Hefner, Shane Michael Singh, and Mike Guy."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1948,
   "text": "In \"one of Australia's most profound mysteries\", the body of an unidentified man was found on Somerton beach in Adelaide, a case which remains unsolved.",
   "context": [
    "The Somerton Man is an unidentified man whose body was found on 1 December 1948 on the beach at Somerton Park, a suburb of Adelaide, South Australia. The case is also known by the Persian phrase tamám shud, meaning \"It is over\" or \"It is finished\", which was printed on a scrap of paper found months later in the fob pocket of the man's trousers. The scrap had been torn from the final page of a copy of Rubáiyát of Omar Khayyám, a poetry book."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1934,
   "text": "Soviet politician Sergei Kirov was assassinated at the Smolny Institute in Leningrad.",
   "context": [
    "Sergei Mironovich Kirov was a Russian and Soviet politician and Bolshevik revolutionary. Kirov was an early revolutionary in the Russian Empire and a member of the Bolshevik faction of the Russian Social Democratic Labour Party. Kirov became an Old Bolshevik and personal friend to Joseph Stalin, rising through the Communist Party of the Soviet Union ranks to become head of the party in Leningrad and a member of the Politburo."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1923,
   "text": "The Gleno Dam in the Italian province of Bergamo failed due to poor workmanship, flooding the downstream valley and killing at least 356 people.",
   "context": [
    "The Gleno Dam was a multiple arch buttress dam on the Gleno Creek in the Valle di Scalve, northern Province of Bergamo, Italy. The dam was built between 1916 and 1923 with the purpose of producing hydroelectric power. The middle section of the dam collapsed on 1 December 1923, forty days after the reservoir was filled, causing widespread flooding that killed at least 356 people."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1918,
   "text": "With the signing of the Act of Union, Denmark recognized the Kingdom of Iceland as a fully sovereign state in personal union through a common monarch.",
   "context": [
    "The Danish–Icelandic Act of Union, an agreement signed by Iceland and Denmark on 1 December 1918, recognized Iceland as a fully independent and sovereign state, known as the Kingdom of Iceland, which was freely associated to Denmark in a personal union with the Danish king. Iceland established its own flag, declared its neutrality and asked Denmark to represent on its behalf foreign affairs and defense interests, while maintaining full control of them. Iceland opened its first embassy in 1920. The Act would be up for revision in 1940 and could be revoked three years later if agreement was not reached."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1828,
   "text": "Returning to Buenos Aires with troops who fought in the Cisplatine War, Juan Lavalle (pictured) deposed provincial governor Manuel Dorrego, reigniting the Argentine Civil Wars.",
   "context": [
    "The Cisplatine War was an armed conflict fought in the 1820s between the Empire of Brazil and the United Provinces of the Río de la Plata over control of the Banda Oriental following its annexation by Brazil as the Cisplatina province. It was fought in the aftermath of the United Provinces' and Brazil's independence from Spain and Portugal, respectively, and resulted in the independence of Cisplatina as the Oriental State of Uruguay."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1822,
   "text": "Pedro I was crowned the first emperor of Brazil, seven weeks after his reign began on his 24th birthday.",
   "context": [
    "Dom Pedro I, known in Brazil and in Portugal as \"the Liberator\" or \"the Soldier King\" in Portugal, was the founder and first ruler of the Empire of Brazil from 1822 to 1831 and King of Portugal in 1826."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1821,
   "text": "Dominican separatists in Santo Domingo led by José Núñez de Cáceres proclaimed the establishment of the Republic of Spanish Haiti.",
   "context": [
    "Dominicans, also known as Quisqueyans, are an ethno-national people, a people of shared ancestry and culture, who have ancestral roots in the Dominican Republic."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1800,
   "text": "French Revolutionary Wars: Austrian forces, led by 18-year-old Archduke John (pictured), defeated two divisions of the French First Republic near Ampfing, Bavaria.",
   "context": [
    "The French Revolutionary Wars were a series of sweeping military conflicts resulting from the French Revolution that lasted from 1792 until 1802. They pitted France against Great Britain, Austria, Prussia, Russia, and several other countries. The wars are divided into two periods: the War of the First Coalition (1792–1797) and the War of the Second Coalition (1798–1802). Initially confined to Europe, the fighting gradually assumed a global dimension. After a decade of constant warfare and aggressive diplomacy, France had conquered territories in the Italian peninsula, the Low Countries, and the Rhineland with its very large and powerful military which had been totally mobilized for war against most of Europe with mass conscription of the vast French population. French success in these conflicts ensured military occupation and the spread of revolutionary principles over much of Europe."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Kick the tires (לבדוק מקרוב לפני החלטה)",
  "Overhang (עומס היצע תלוי)",
  "Priced in (מגולם במחיר)",
  "Asleep at the wheel (ישנו בשמירה)"
 ]
}
</input>