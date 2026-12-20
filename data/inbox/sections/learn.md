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
   "year": 2007,
   "text": "Pablo Picasso's Portrait of Suzanne Bloch was stolen from the São Paulo Museum of Art before being recovered about three weeks later.",
   "context": [
    "Pablo Ruiz Picasso was a Spanish painter, sculptor, printmaker, and ceramicist who spent most of his adult life in France. As one of the most influential artists of the 20th century, he is known for co-founding the Cubist movement, the invention of constructed sculpture, the co-invention of collage, producing 50,000 artworks across diverse mediums, and for the wide variety of styles that he helped develop and explore. Among his most famous works are the proto-Cubist Les Demoiselles d'Avignon (1907) and the anti-war painting Guernica (1937), a dramatic portrayal of the bombing of Guernica by German and Italian air forces during the Spanish Civil War. His career spanned more than 76 years, from his late teens to his death in 1973."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2004,
   "text": "£26.5 million in cash was stolen from the headquarters of Northern Bank in Belfast, Northern Ireland, in one of the largest bank robberies in British history.",
   "context": [
    "On 20 December 2004, £26.5 million in cash was stolen from the headquarters of Northern Bank on Donegall Square West in Belfast, Northern Ireland. Having taken family members of two bank officials hostage, an armed gang forced the workers to help them steal both used and unused pound sterling banknotes. The money was then loaded into a van and driven away in two trips. This was one of the largest bank robberies in the history of the United Kingdom."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1999,
   "text": "Portugal transferred the sovereignty over Macau, which it had administered since the mid–16th century, to China.",
   "context": [
    "The handover of Macau from the Portuguese Republic to the People's Republic of China (PRC) officially occurred at midnight on 20 December 1999. This event ended 442 years of Portuguese rule in the former settlement, which began in 1557."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1995,
   "text": "American Airlines Flight 965 crashed into a mountain in Buga, Colombia, killing 159 of the 163 people on board.",
   "context": [
    "American Airlines Flight 965 was a regularly scheduled flight from Miami International Airport in Miami, Florida, to Alfonso Bonilla Aragón International Airport in Cali, Colombia. On December 20, 1995, the Boeing 757 flying this route crashed into a mountain in Buga, Colombia, around 9:40 pm local time killing 151 of the 155 passengers and all 8 crew members."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1995,
   "text": "Mandated by the Dayton Agreement that ended the Bosnian War, the NATO-led Implementation Force began peacekeeping operations in Bosnia and Herzegovina.",
   "context": [
    "The General Framework Agreement for Peace in Bosnia and Herzegovina, also known as the Dayton Agreement or the Dayton Accords, and colloquially known as the Dayton, is the peace agreement ending the three-and-a-half-year-long Bosnian War, an armed conflict part of the larger Yugoslav Wars. It was signed on 21 November 1995 in Dayton, Ohio, United States, at Wright-Patterson Air Force Base. It was re-signed ceremonially in Paris, France, on 14 December 1995."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1987,
   "text": "The deadliest peacetime maritime disaster in history occurred when the MV Doña Paz (pictured) sank after colliding with an oil tanker in the Tablas Strait in the Philippines, resulting in an estimated 4,385 deaths.",
   "context": [
    "The list of maritime disasters is a link page for maritime disasters by century."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1984,
   "text": "Twelve-year-old Jonelle Matthews disappeared from her home in Greeley, Colorado; her body was not discovered until 2019.",
   "context": [
    "Jonelle Renee Matthews was a 12-year-old American girl who disappeared near Greeley, Colorado, on December 20, 1984. Her remains were discovered on July 24, 2019, by construction workers installing a new pipeline 15 miles (24 km) from her home. Steven Pankey was sentenced to life imprisonment on October 31, 2022, after his arrest and trial for Matthews' murder."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1980,
   "text": "NBC aired the American football match between the New York Jets and the Miami Dolphins without announcers.",
   "context": [
    "The National Broadcasting Company (NBC) is an American commercial broadcast television network, serving as the flagship property of NBC Entertainment, a division of NBCUniversal, which is a subsidiary of Comcast. It is one of NBCUniversal's two flagship namesake properties, alongside Universal Studios. It is the first and oldest major broadcast network in the United States."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1951,
   "text": "Experimental Breeder Reactor I (EBR-I) near Arco, Idaho, U.S., became the world's first operating nuclear power plant, generating electricity to turn on four 200-watt light bulbs (pictured).",
   "context": [
    "Experimental Breeder Reactor I (EBR-I) is a decommissioned research reactor and U.S. National Historic Landmark located in the desert about 18 miles (29 km) southeast of Arco, Idaho. It was the world's first breeder reactor. At 1:50 p.m. on December 20, 1951, it became one of the world's first electricity-generating nuclear power plants when it produced sufficient electricity to illuminate four 200-watt light bulbs. EBR-I soon generated sufficient electricity to power its building and continued to be used for experimental research until it was decommissioned in 1964. The museum is open for visitors from Memorial Day weekend through Labor Day weekend."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1940,
   "text": "The superhero Captain America made his first published appearance in the comic book Captain America Comics #1.",
   "context": [
    "Captain America is a superhero created by Joe Simon and Jack Kirby who appears in American comic books published by Marvel Comics. The character first appeared in Captain America Comics #1, published on December 20, 1940, by Timely Publications, a corporate predecessor to Marvel. Captain America's civilian identity is Steven \"Steve\" Rogers, a frail man rejected by the United States Army for physical unfitness who is enhanced to the peak of human physical perfection by an experimental \"super-soldier serum\". Equipped with an American flag–inspired costume and a virtually indestructible shield, Captain America and his sidekick Bucky Barnes clashed frequently with the villainous Red Skull and other agents of the Axis powers amid World War II. In the war's final days, an accident left Captain America frozen in a state of suspended animation until he was revived in modern times. He resumes his exploits as a costumed hero and becomes a leader of the superhero team the Avengers, while frequently struggling as a \"man out of time\" to adjust to the new era."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1852,
   "text": "Led by George Cathcart, British troops defeated Basuto and Taung forces at the Battle of Berea in present-day Lesotho, leading to an offer of peace from King Moshoeshoe I.",
   "context": [
    "Major-General Sir George Cathcart was a Scottish general of the British Army and diplomat."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1334,
   "text": "Cardinal Jacques Fournier, a Cistercian monk, was elected Pope Benedict XII.",
   "context": [
    "A cardinal is a senior member of the clergy of the Catholic Church. As titular members of the clergy of the Diocese of Rome, they serve as advisors to the pope, who is the bishop of Rome and the visible head of the worldwide Catholic Church. Cardinals are chosen and formally created by the pope, and typically hold the title for life. Collectively, they constitute the College of Cardinals. The most solemn responsibility of the cardinals is to elect a new pope in a conclave when the Holy See is vacant. With a few historical exceptions, popes are elected from among the College of Cardinals."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1248,
   "text": "Attempting to form an alliance with the Mongol Empire, Louis IX of France met with two of their envoys while en route to the Seventh Crusade.",
   "context": [
    "Several attempts at a military alliance between the Frankish Crusaders and the Mongol Empire against the Islamic caliphates, their common enemy, were made by various leaders among them during the 13th century. Such an alliance might have seemed an obvious choice: the Mongols were already sympathetic to Christianity, given the presence of many influential Nestorian Christians in the Mongol court. The Franks in both Western Europe and the Levantine Crusader states were open to the idea of support from the East, in part owing to the long-running legend of Prester John, an Eastern king in an Eastern kingdom who many believed would one day come to the assistance of the Crusaders in the Holy Land. The Franks and Mongols also shared a common enemy in the caliphates. However, despite many messages, gifts, and emissaries over the course of several decades, the often-proposed alliance never came to fruition."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Jump the shark (לקפוץ מעל הכריש)"
 ]
}
</input>