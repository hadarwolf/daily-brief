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
   "year": 2006,
   "text": "War in Somalia: Transitional Federal Government forces attacked the last stronghold of the Islamic Courts Union in the town of Jilib.",
   "context": [
    "The Ethiopian invasion of Somalia, also known as the Ethiopian occupation of Somalia was an armed conflict lasting from mid-2006 to early 2009. It began when Ethiopian military forces, supported by the United States, invaded Somalia to depose the Islamic Courts Union (ICU) and install the Transitional Federal Government (TFG). The conflict evolved into a military occupation and a rapidly escalating anti-Ethiopian insurgency. By 2008, insurgents had recaptured the majority of territory lost by the ICU during the invasion. The conflict caused the second largest population displacement since 1991."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1999,
   "text": "Russian prime minister Vladimir Putin became acting president upon President Boris Yeltsin's unexpected resignation.",
   "context": [
    "Vladimir Vladimirovich Putin is a Russian politician and former intelligence officer who has served as President of Russia since 2012, having previously served from 1999 to 2008. Putin also served as Prime Minister of Russia from 1999 to 2000 and again from 2008 to 2012. He has been described as the de facto leader of Russia since 1999."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1998,
   "text": "The European Exchange Rate Mechanism froze the exchange rates of the legacy currencies in the eurozone, establishing the value of the euro.",
   "context": [
    "The European Exchange Rate Mechanism (ERM II) is a system introduced by the European Economic Community on 1 January 1999 alongside the introduction of a single currency, the euro as part of the European Monetary System (EMS), to reduce exchange rate variability and achieve monetary stability in Europe."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1993,
   "text": "Brandon Teena, an American trans man, was raped and murdered in Humboldt, Nebraska; his death led to increased lobbying for hate crime laws in the United States.",
   "context": [
    "Brandon Teena was an American transgender man who was murdered, along with Phillip DeVine and Lisa Lambert, in Humboldt, Nebraska, by John Lotter and Tom Nissen, in what would become known as the Humboldt Murders. His life and death are the subject of the films The Brandon Teena Story and Boys Don't Cry. The murders, along with that of Matthew Shepard nearly five years later, led to increased lobbying for hate crime laws in the United States."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1986,
   "text": "Disgruntled employees set fire to the Dupont Plaza Hotel in San Juan, Puerto Rico, killing more than 90 people and injuring 140 others.",
   "context": [
    "On New Year's Eve, December 31, 1986, three disgruntled employees of the Dupont Plaza Hotel in San Juan, Puerto Rico, intentionally set a fire. The employees were involved in a labor dispute with the owners. The fire killed between 96 and 98 people and injured 140 others. It is the most catastrophic hotel fire in Puerto Rican history and the second deadliest hotel fire in U.S. territory in history, after the Winecoff Hotel fire in Atlanta in 1946. This fire and other incidents of its kind gave rise to amendments to security policies to be implemented at hotels around the world."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1983,
   "text": "Two Australian biologists published an article titled \"A Synopsis of the Class Reptilia in Australia\", initiating the Wells and Wellington affair.",
   "context": [
    "\n\nThe Wells and Wellington affair was a dispute about the publication of three papers in the Australian Journal of Herpetology in 1983 and 1985. The periodical was established in 1981 as a peer-reviewed scientific journal focusing on the study of amphibians and reptiles (herpetology). Its first two issues were published under the editorship of Richard W. Wells, a first-year biology student at Australia's University of New England. Wells then ceased communicating with the journal's editorial board for two years before suddenly publishing three papers without peer review in the journal in 1983 and 1985. Coauthored by himself and high school teacher Cliff Ross Wellington, the papers reorganized the taxonomy of all of Australia's and New Zealand's amphibians and reptiles and proposed over 700 changes to the binomial nomenclature of the region's herpetofauna."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1981,
   "text": "Ghanaian president Hilla Limann and his government were overthrown and replaced by a military junta led by Flight lieutenant Jerry Rawlings.",
   "context": [
    "Hilla Limann, was a Ghanaian diplomat and politician who served as the eighth president of Ghana from 1979 to 1981. He previously served as a diplomat in Lomé and in Geneva."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1972,
   "text": "Puerto Rican baseball player Roberto Clemente (pictured) died in a plane crash en route to deliver aid to victims of that year's Nicaragua earthquake.",
   "context": [
    "Roberto Enrique Clemente Walker was a Puerto Rican professional baseball player who played 18 seasons in Major League Baseball (MLB) for the Pittsburgh Pirates, primarily as a right fielder. On December 31, 1972, Clemente was killed when his Douglas DC-7 airplane, which he had chartered for a flight to deliver emergency relief goods for the survivors of a massive earthquake in Nicaragua, crashed and plunged into the water off the coast of Isla Verde, Puerto Rico. He was 38 years old. After his death, the National Baseball Hall of Fame changed its rules so that a player who had been dead for at least six months would be eligible for entry. In 1973, Clemente was posthumously inducted, becoming the first Latino and Caribbean player and second of Hispanic descent to be honored in the Hall of Fame. He is widely referred to as \"the Great One.\""
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1965,
   "text": "Central African military officers led by Jean-Bédel Bokassa began a coup d'état against the government of President David Dacko.",
   "context": [
    "Jean-Bédel Bokassa was a Central African politician and military officer who served as the second president of the Central African Republic (CAR) and Emperor of the Central African Empire (CAE) as Bokassa I, ruling these two states from 1966 to 1979."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1960,
   "text": "The farthing (example pictured), a British coin first minted in England in the 13th century, ceased to be legal tender.",
   "context": [
    "\nThe farthing was a British coin worth a quarter of an old penny. This is the equivalent of around 1⁄10 of a new penny. It ceased to be struck after 1956 and was demonetised after 31 December 1960."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1950,
   "text": "Korean War: North Korean troops attacked United Nations forces in the first of two battles at Wonju.",
   "context": [
    "The Korean War was an armed conflict fought on the Korean Peninsula between North Korea and South Korea and their allies. North Korea was supported by China and the Soviet Union, while South Korea was supported by the United Nations led by the United States under the auspices of the United Nations Command (UNC)."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1909,
   "text": "The Manhattan Bridge, connecting Lower Manhattan to Downtown Brooklyn and considered to be the forerunner of modern suspension bridges, opened to traffic.",
   "context": [
    "The Manhattan Bridge is a suspension bridge that crosses the East River in New York City, connecting Lower Manhattan at Canal Street with Downtown Brooklyn at the Flatbush Avenue Extension. Designed by Leon Moisseiff, the bridge has a total length of 6,855 ft (2,089 m). The bridge is one of four vehicular bridges directly connecting Manhattan Island and Long Island; the nearby Brooklyn Bridge is just slightly farther west, while the Queensboro and Williamsburg bridges are to the north."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1907,
   "text": "New York City held its first annual ball drop event in Times Square as part of New Year's Eve celebrations.",
   "context": [
    "The Times Square Ball is a time ball located in New York City's Times Square. Located on the roof of One Times Square, the ball is a prominent part of a New Year's Eve celebration in Times Square commonly referred to as the ball drop, where the ball descends down a specially designed flagpole, beginning at 11:59:00 p.m. ET, and resting at 12:00:00 a.m. to signal the start of the new year."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1862,
   "text": "The Battle of Stones River in Murfreesboro, Tennessee, began with an engagement in which both sides would suffer their highest casualty rates in the American Civil War.",
   "context": [
    "The Battle of Stones River, also known as the Second Battle of Murfreesboro, was fought from December 31, 1862, to January 2, 1863, in Middle Tennessee, as the culmination of the Stones River Campaign in the Western Theater of the American Civil War. Of the major battles of the war, Stones River had the highest percentage of casualties on both sides. The battle ended in Union victory after the Confederate army's withdrawal on January 3, largely due to a series of tactical miscalculations by Confederate Gen. Braxton Bragg, but the victory was costly for the Union army. Nevertheless, it was an important victory for the Union because it provided a much-needed boost in morale after the Union's recent defeat at Fredericksburg and also reinforced President Abraham Lincoln's foundation for issuing the Emancipation Proclamation, which ultimately discouraged European powers from intervening on the Confederacy's behalf."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1857,
   "text": "Queen Victoria announced the choice of Ottawa , then a small logging town, to be the capital of the British colony of Canada.",
   "context": [
    "Victoria was Queen of the United Kingdom of Great Britain and Ireland from 20 June 1837 until her death in 1901. Her reign of 63 years and 216 days, which was longer than those of any of her predecessors, constituted the Victorian era, a period of industrial, political, scientific, and military change within the United Kingdom marked by a great expansion of the British Empire. In 1876, the British Parliament voted to grant her the additional title of Empress of India."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1775,
   "text": "American Revolutionary War: At the Battle of Quebec, British forces repulsed an attempt by the Continental Army to capture Quebec City and enlist French Canadian support.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1759,
   "text": "Arthur Guinness signed a 9,000-year lease at £45 per annum to the St. James's Gate Brewery in Dublin to begin brewing a stout, Guinness.",
   "context": [
    "Arthur Guinness was an Irish brewer, entrepreneur, and philanthropist. The inventor of Guinness stout, he founded the Guinness Brewery at St. James's Gate in 1759."
   ]
  }
 ],
 "recent_words_and_concepts": [
  "Sunk cost fallacy (כשל העלות השקועה)",
  "Playing with house money (לשחק בכסף של הבית)",
  "Cut your losses (לחתוך את ההפסדים)",
  "Bootstrapping (מימון עצמי)",
  "Build vs. buy (לבנות או לקנות)",
  "Burn the boats (לשרוף את הסירות)",
  "Working capital (הון חוזר)",
  "In the red / in the black (בגירעון / ברווח)",
  "Cutting corners (לקצץ בפינות)",
  "Basis point (bps) (נקודת בסיס)",
  "Sticky prices (מחירים דביקים)",
  "Dead cat bounce (קפיצת החתול המת)",
  "Zombie company (חברת זומבי)",
  "Golden parachute (מצנח זהב)",
  "Bite the bullet (לנשוך את הכדור)",
  "Negative externality (חיצוניות שלילית)",
  "Sweat equity (הון עבודה)",
  "Punching above your weight (להכות מעל המשקל שלך)",
  "Bellwether (מבשר מגמה)",
  "Haircut (תספורת)",
  "Caught flat-footed (נתפס לא מוכן)",
  "Sandbagging (הערכה נמוכה בכוונה)",
  "Death by a thousand cuts (מוות מאלף חתכים)",
  "Low-hanging fruit (הפרי הנמוך)",
  "Run rate (קצב שנתי משוער)",
  "Golden handshake (לחיצת יד זהובה)",
  "Moving the goalposts (להזיז את עמודי השער)",
  "Soft landing (נחיתה רכה)",
  "Mark-to-market (הערכה לפי שווי שוק)",
  "Eating someone's lunch (לאכול למישהו את ארוחת הצהריים)",
  "Flywheel effect (אפקט הגלגל התנופה)",
  "Priced in (מתומחר כבר במחיר)",
  "Throwing good money after bad (לזרוק כסף טוב אחרי רע)",
  "Hockey-stick growth (צמיחת מקל הוקי)",
  "Golden share (מניית זהב)",
  "Cash cow (פרת מזומנים)",
  "Blitzscaling (צמיחת ברק)",
  "Loss leader (מוצר מושך הפסד)",
  "Eat your own dog food (לאכול את אוכל הכלבים של עצמך)",
  "Moral hazard (סיכון מוסרי)",
  "Whisper number (מספר לחש)",
  "Buy the rumor, sell the news (לקנות על השמועה, למכור עם החדשות)",
  "Toll-booth business model (מודל עסקי של תחנת אגרה)",
  "First-mover advantage (יתרון המניע הראשון)",
  "Kicking the ladder away (לבעוט בסולם)",
  "Float (פלואט)",
  "Walled garden (גן חומות)",
  "Boiling the frog (לבשל את הצפרדע)",
  "Vesting cliff (תקופת הבשלה ראשונית)",
  "A seat at the table (מקום ליד השולחן)",
  "Pyrrhic victory (ניצחון פירוס)",
  "Headwinds (רוחות נגד)",
  "Keep the lights on (לשמור על האורות דלוקים)",
  "Lipstick on a pig (ליפסטיק על חזיר)",
  "Switching costs (עלויות מעבר)",
  "Bend the cost curve (לשנות את מגמת העלייה בעלויות)",
  "Don't fight the Fed (אל תתעקש מול הפד)",
  "Rule of 40 (כלל ה-40)",
  "Back-of-the-envelope calculation (חישוב גס)",
  "Not worth the candle (לא שווה את הנר)",
  "Clawback (החזר כספים בדיעבד)",
  "Table stakes (תנאי סף בסיסיים)",
  "Catching a falling knife (לתפוס סכין מתהפכת)",
  "Capex (הוצאת הון)",
  "Golden handcuffs (אזיקי זהב)",
  "Paper tiger (נמר של נייר)",
  "Vertical integration (אינטגרציה אנכית)",
  "Paper profits (רווחים על הנייר)",
  "Robbing Peter to pay Paul (לשדוד את פיטר כדי לשלם לפול)",
  "Net revenue retention (NRR) (שימור הכנסות נטו)",
  "Race to the bottom (מירוץ לתחתית)",
  "Skin in the game (עור במשחק)",
  "Crowding out (דחיקה)",
  "Soft-circle a round (לגייס סבב באופן לא מחייב)",
  "Throw spaghetti at the wall (לזרוק ספגטי על הקיר)",
  "Runway (זמן עד שנגמר הכסף)",
  "Greenwashing (הלבנה ירוקה)",
  "Move the needle (להזיז את המחוג)",
  "Covenant (תנאי מגן בחוזה חוב)",
  "Asset-light (מודל עסקי קל-נכסים)",
  "Too big to fail (גדול מכדי להיכשל)",
  "Dry powder (אבקה יבשה)",
  "Flight to quality (בריחה לאיכות)",
  "Kick the tires (לבדוק את הצמיגים)",
  "Down round (סבב גיוס במחיר נמוך)",
  "Pari passu (שווי מעמד)",
  "Picking up pennies in front of a steamroller (לאסוף אגורות לפני מכבש)",
  "Fiduciary duty (חובת אמון)",
  "Information asymmetry (אי-סימטריית מידע)",
  "Kicking the can down the road (לדחוף את הבעיה קדימה)"
 ]
}
</input>