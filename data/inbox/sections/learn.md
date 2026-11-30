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
   "year": 2021,
   "text": "Barbados, a Commonwealth realm for 55 years since gaining independence on this day in 1966, became a republic, with Sandra Mason (pictured) taking office as the inaugural President of Barbados.",
   "context": [
    "Barbados is an island country in the Atlantic Ocean. It is part of the Lesser Antilles of the West Indies and is the southernmost and easternmost island of the Caribbean region. It lies on the boundary of the South American and Caribbean tectonic plates. Its capital and largest city is Bridgetown."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2018,
   "text": "A magnitude-7.1 earthquake (aftermath pictured) hit Anchorage, Alaska, causing 117 injuries.",
   "context": [
    "On November 30, 2018, at 8:29 a.m. AKST (17:29 UTC), a magnitude 7.1 earthquake hit Anchorage in Southcentral Alaska. The earthquake's epicenter was near Point Mackenzie, about 10 miles (16 km) north of Anchorage, and occurred at a depth of 29 miles (47 km). It was followed six minutes later by a magnitude 5.7 aftershock centered 2.5 miles (4.0 km) north-northwest of the municipality. The earthquake could be felt as far away as Fairbanks."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1979,
   "text": "The Wall, a rock opera and concept album by the English band Pink Floyd, was first released.",
   "context": [
    "The Wall is the eleventh studio album by the English rock band Pink Floyd, released on 30 November 1979 by Harvest/EMI and Columbia/CBS Records. It is the last album to include all four post-Barrett–era band members. A double album rock opera, it follows the story of \"Pink\", a jaded rock star, as he builds a psychological \"wall\" of isolation around himself. The Wall topped the US charts for 15 weeks and reached number three in the UK. It initially received mixed reviews from critics, many of whom found it overblown and pretentious, but later received accolades as one of the greatest albums of all time."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1957,
   "text": "President Sukarno of Indonesia escapes a grenade attack that kills multiple bystanders.",
   "context": [
    "Sukarno was an Indonesian politician, activist, and revolutionary who served as the first president of Indonesia from 1945 to 1967."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1954,
   "text": "A meteorite crashed through a roof in Sylacauga, Alabama, and hit a sleeping woman in the first verified case of a human being injured by an extraterrestrial object.",
   "context": [
    "The Sylacauga meteorite fell on November 30, 1954, at 12:46 p.m. local time in Oak Grove, Alabama, near Sylacauga, in the United States. It is also commonly called the Hodges meteorite because a fragment of it struck Ann Elizabeth Fowler Hodges (1920–1972)."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1947,
   "text": "After the United Nations voted to adopt a partition plan for Palestine, a civil war broke out between the region's Jewish and Arab communities.",
   "context": [
    "The United Nations Partition Plan for Palestine was a proposal developed by the United Nations for the future government of Mandatory Palestine following the termination of the British Mandate. Drafted by the UN Special Committee on Palestine (UNSCOP) on 3 September 1947, the Plan was adopted by the UN General Assembly on 29 November 1947 as Resolution 181 (II). The resolution recommended the partition of Mandatory Palestine into independent but economically linked Arab and Jewish states, together with an extraterritorial \"Special International Regime\" for the city of Jerusalem and its surroundings."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1942,
   "text": "World War II: Japanese warships defeated the U.S. Navy in a nighttime naval battle off Tassafaronga, Guadalcanal.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1936,
   "text": "English mathematician Alan Turing published the first details of the Turing machine, an abstract device that can simulate the logic of any computer algorithm by manipulating symbols.",
   "context": [
    "Alan Mathison Turing was an English mathematician and logician widely regarded as the father of theoretical computer science. He formalised the concepts of algorithm and computation with the Turing machine, a model of a general-purpose computer, and his contributions to cryptanalysis helped the Allies of World War II decipher messages encrypted by the German Enigma machine. He also contributed the Turing test to philosophy of artificial intelligence and the Turing pattern concept to mathematical and theoretical biology."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1935,
   "text": "A college football game between the SMU Mustangs and the TCU Horned Frogs became the first game in Texas to be broadcast nationally on radio.",
   "context": [
    "The 1935 SMU vs. TCU football game was a regular season college football game between the SMU Mustangs and the TCU Horned Frogs on November 30, 1935, at Amon G. Carter Stadium in Fort Worth, Texas. The two teams were undefeated and untied heading into the game. Both Southern Methodist University and Texas Christian University were members of the Southwest Conference, and a win in this game was necessary for either team to secure the conference championship. The game also held national championship implications, as the winner was expected to receive an invitation to compete in the Rose Bowl. As a result, the game is commonly considered the \"Game of the Century\", a moniker which noted sportswriter Grantland Rice, among others, used to describe the game. The buildup attracted a great deal of national attention, and it was the first football game in Texas to be broadcast nationwide on radio."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1934,
   "text": "Flying Scotsman became the first steam locomotive officially to exceed 100 miles per hour (161 km/h).",
   "context": [
    "No. 4472 Flying Scotsman is an LNER Class A3 4-6-2 \"Pacific\" type steam locomotive built in 1923 for the London and North Eastern Railway (LNER) at Doncaster Works to a design by Sir Nigel Gresley. It was employed on long-distance express passenger trains on the East Coast Main Line, notably on the Flying Scotsman service between London King's Cross and Edinburgh Waverley, after which it was named."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1872,
   "text": "The first international football match (pictured) took place at Hamilton Crescent, Glasgow, between Scotland and England.",
   "context": [
    "The 1872 association football match between the national teams of Scotland and England is officially recognised by FIFA as the first international. It took place on 30 November 1872 at Hamilton Crescent, the West of Scotland Cricket Club's ground in Partick, Glasgow. The match was watched by 4,000 spectators and finished as a 0–0 draw."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1853,
   "text": "Russian warships led by Pavel Nakhimov destroyed an Ottoman fleet of frigates at the Battle of Sinop, prompting France and the United Kingdom to enter the Crimean War.",
   "context": [
    "Pavel Stepanovich Nakhimov was a Russian admiral in the Imperial Russian Navy known for his victory in the Battle of Sinop and his leadership in the Siege of Sevastopol (1854–1855) during the Crimean War."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1803,
   "text": "An expedition led by Francisco Javier de Balmis departed A Coruña, Spain, with the aim of vaccinating millions in South America and Asia against smallpox.",
   "context": [
    "The Royal Philanthropic Vaccine Expedition, commonly referred to as the Balmis Expedition, was a Spanish healthcare mission that lasted from 1803 to 1806, led by Dr Francisco Javier de Balmis, which vaccinated hundreds of thousands against smallpox in Spanish America, the Philippines, and China. The vaccine was transported through children: orphaned boys who sailed with the expedition and, for part of the journey, three enslaved girls from Cuba."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1700,
   "text": "Great Northern War: Swedish forces led by King Charles XII defeated the Russian army at the Battle of Narva.",
   "context": [
    "In the Great Northern War (1700–1721), a coalition led by Russia successfully contested the supremacy of Sweden in Northern, Central and Eastern Europe. The initial leaders of the anti-Swedish alliance were Peter I of Russia, Frederick IV of Denmark–Norway and Augustus II the Strong of Saxony-Poland-Lithuania. Frederick IV and Augustus II were defeated by Sweden, under Charles XII, and forced out of the alliance in 1700 and 1706, respectively, but rejoined it in 1709 after the defeat of Charles XII at the Battle of Poltava. George I of Great Britain and the Electorate of Hanover joined the coalition in 1714 for Hanover and in 1717 for Britain, and Frederick William I of Brandenburg-Prussia joined it in 1715."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 883,
   "text": "Abu al-'Abbas celebrated the Abbasid victory over the Zanj Rebellion with a parade in Baghdad.",
   "context": [
    "Abū al-ʿAbbās Aḥmad ibn Ṭalḥa ibn Jaʿfar ibn Muḥammad ibn Hārūn, better known by his regnal name al-Muʿtaḍid bi-llāh, was the caliph of the Abbasid Caliphate from 892 until his death in 902."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Asleep at the wheel (ישנו בשמירה)",
  "Greenshoe option (אופציית גרינשו)",
  "Kick the can down the road (לגלגל את הבעיה קדימה)",
  "White knight (אביר לבן)"
 ]
}
</input>