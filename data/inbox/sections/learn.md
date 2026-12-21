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
   "year": 2018,
   "text": "Operatives of the British Special Boat Service boarded the container ship Grande Tema in the Thames Estuary to detain four stowaways who had threatened the crew.",
   "context": [
    "The Special Boat Service (SBS) is the special forces unit of the United Kingdom's Royal Navy. The SBS can trace its origins back to the Second World War when the Army Special Boat Section was formed in 1940. After the Second World War, the Royal Navy formed special forces with several name changes—Special Boat Company was adopted in 1951 and re-designated as the Special Boat Squadron in 1974—until on 28 July 1987 when the unit was renamed as the Special Boat Service after assuming responsibility for maritime counter-terrorism. Most of the operations conducted by the SBS are highly classified, and are rarely commented on by the British government or the Ministry of Defence, owing to their sensitive nature."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2012,
   "text": "Countries that were part of the Maya civilization celebrated the end-date of a 5,126-year-long cycle in the Mesoamerican Long Count calendar.",
   "context": [
    "The Maya civilization was a Mesoamerican civilization that existed from antiquity to the early modern period. Known by its ancient temples and glyphs (script), the civilization is also noted for its art, architecture, mathematics, calendar, and astronomical system. The Maya script is the most sophisticated and highly developed writing system in the pre-Columbian Americas."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1995,
   "text": "In accordance with the Oslo II Accord, Israeli troops withdrew from Bethlehem in preparation for the transfer of control to the Palestinian National Authority.",
   "context": [
    "The Interim Agreement on the West Bank and the Gaza Strip, commonly known as Oslo II or Oslo 2, was a key and complex agreement in the Israeli–Palestinian peace process. Because it was signed in Taba, Egypt, it is sometimes called the Taba Agreement. The Oslo Accords envisioned the establishment of a Palestinian interim self-government in the Palestinian territories. Oslo II created the Areas A, B and C in the West Bank. The Palestinian Authority was given some limited powers and responsibilities in the Areas A and B and a prospect of negotiations on a final settlement based on Security Council Resolutions 242 and 338. The Accord was officially signed on 28 September 1995."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1994,
   "text": "Mexico's Popocatépetl volcano, dormant for 47 years, began erupting, and is now one of the nation's most active volcanoes.",
   "context": [
    "Popocatépetl is an active stratovolcano located in the states of Puebla, Morelos, and Mexico in central Mexico. It lies in the eastern half of the Trans-Mexican Volcanic Belt. At 5,393 m (17,694 ft) it is the second highest peak in Mexico, after Citlaltépetl at 5,636 m (18,491 ft). Popocatépetl is ranked 89th by prominence."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1988,
   "text": "A bomb on board Pan Am Flight 103 detonated over Lockerbie, Scotland, killing 270 people.",
   "context": [
    "Pan Am Flight 103 was a regularly scheduled Pan Am flight from Frankfurt to Detroit, with stopovers in London and New York City. Shortly after 19:00 GMT on 21 December 1988, the Boeing 747 Clipper Maid of the Seas operating the transatlantic leg of the flight was destroyed by a bomb while flying over the Scottish town of Lockerbie. The attack killed 270 people: all 243 passengers, the 16 crew members, and 11 residents of Lockerbie who were killed by fire and falling debris. The Lockerbie Bombing is the deadliest terrorist attack in the history of the United Kingdom and one of the deadliest terrorist attacks in European history."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1988,
   "text": "The world's heaviest aircraft, the Antonov An-225 Mriya, made its first flight.",
   "context": [
    "The Antonov An-225 Mriya was a large strategic airlift cargo aircraft designed and produced by the Antonov Design Bureau in the Soviet Union."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1976,
   "text": "The sale of the Year-end Jumbo Lottery in Japan caused widespread unrest in major cities, resulting in two deaths and more than 40 injuries.",
   "context": [
    "On December 21, 1976, the sale of the Year-end Jumbo Lottery in Japan caused widespread unrest and chaos in major cities such as Tokyo, Osaka, Fukuoka and Matsumoto, resulting in two deaths and more than 40 injuries."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1968,
   "text": "Apollo 8 launched from Kennedy Space Center in Florida on a trajectory to the Moon; its crew (pictured) became the first humans to visit another celestial body.",
   "context": [
    "Apollo 8 was the first crewed spacecraft to leave Earth's gravitational sphere of influence, and the first human spaceflight to reach the Moon. The crew orbited the Moon ten times without landing and then returned to Earth. The three astronauts—Frank Borman, Jim Lovell, and William Anders—were the first humans to see and photograph the far side of the Moon and an Earthrise."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1965,
   "text": "The United Nations adopted the International Convention on the Elimination of All Forms of Racial Discrimination.",
   "context": [
    "The United Nations (UN) is an international intergovernmental organization established by the signing of the Charter of the United Nations on 26 June 1945 with the articulated mission of maintaining international peace and security, developing friendly relations among nations, achieving international cooperation, promoting respect for fundamental human rights and freedoms for all, and serving as a center for harmonizing the actions of states in achieving these common goals. With 193 member states, the UN is the largest international organization in the world."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1963,
   "text": "An attempt by Greek Cypriot police to search certain Turkish Cypriot women in Nicosia escalated into island-wide violence, leading to 538 deaths and the displacement of nearly 27,000 people.",
   "context": [
    "Greek Cypriots are the ethnic Greek population of Cyprus, forming the island's largest ethnolinguistic community. According to the 2023 census, 719,252 respondents recorded their ethnicity as Greek, forming almost 99% of the 737,196 Cypriot citizens and over 77.9% of the 923,381 total residents of the area controlled by the Republic of Cyprus. These figures do not include the 29,321 citizens of Greece residing in Cyprus, ethnic Greeks recorded as citizens of other countries, or the population of the occupied Northern Cyprus."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1937,
   "text": "Snow White and the Seven Dwarfs, the first full-length cel-animated feature in film history, premiered at the Carthay Circle Theatre in Los Angeles.",
   "context": [
    "Snow White and the Seven Dwarfs is a 1937 American animated musical fantasy film produced by Walt Disney and released by RKO Radio Pictures, based on the 1812 German fairy tale \"Snow White\" by the Brothers Grimm. The film was supervised by David Hand and a team of five sequence directors: Perce Pearce, William Cottrell, Larry Morey, Wilfred Jackson, and Ben Sharpsteen. It is the first animated feature film produced in the United States and the first cel animated feature film."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1934,
   "text": "Lieutenant Kijé, the first film composition by Sergei Prokofiev (pictured), premiered.",
   "context": [
    "Sergei Prokofiev's Lieutenant Kijé music was originally written to accompany the film of the same name, produced by the Belgoskino film studios in Leningrad in 1933–34 and released in March 1934. It was Prokofiev's first attempt at film music, and his first commission."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1923,
   "text": "Nepal and the United Kingdom signed the first treaty that defined the international status of Nepal as an independent and a sovereign nation.",
   "context": [
    "The Nepal–Britain Treaty was first discussed in 1921 and the final treaty was signed on 21 December 1923 in Singha Durbar. The 1923 Treaty of Friendship between Nepal and Great Britain formally affirmed the independent status of both countries. Article 1 stated that “the two Governments agree mutually to acknowledge and respect each other's independence, both internal and external.” Although the treaty is often described as Britain’s reaffirmation of Nepalese independence, its wording was explicitly reciprocal, with both governments acknowledging and respecting each other’s internal and external independence.The treaty was recorded in 1925 in the League of Nations."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1919,
   "text": "After serving two years in prison for encouraging people to resist military conscription, anarchist Emma Goldman was deported from the United States to Russia.",
   "context": [
    "Draft evasion or conscription evasion is avoiding a government-imposed obligation to serve in the military forces. Sometimes draft evasion involves refusing to comply with the military draft laws. Illegal draft evasion is said to have characterized every military conflict of the 20th and 21st centuries, in which at least one party of such conflict has enforced conscription. Such evasion is generally considered to be a criminal offense, and laws against it go back thousands of years."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1911,
   "text": "Moscow's Cathedral of the Immaculate Conception was consecrated.",
   "context": [
    "The Cathedral of the Immaculate Conception of the Holy Virgin Mary is a neo-Gothic Catholic church in the center of Moscow, Russia. It serves as the cathedral of the Archdiocese of Moscow. Located in the Central Administrative Okrug, it is one of three Catholic churches in Moscow and the largest in Russia."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1879,
   "text": "Henrik Ibsen's play A Doll's House premiered at the Royal Danish Theatre in Copenhagen, Denmark, with Betty Hennings in the role of Nora Helmer (pictured).",
   "context": [
    "Henrik Johan Ibsen was a Norwegian playwright. He is considered one of the world's pre-eminent writers of the 19th century and is often referred to as \"the father of modern drama\". He pioneered theatrical realism but also wrote lyrical epic works. His major works include Brand, Peer Gynt, Emperor and Galilean, A Doll's House, Ghosts, An Enemy of the People, The Wild Duck, Rosmersholm, Hedda Gabler, The Master Builder, and When We Dead Awaken. In 2014, Ibsen was considered the most frequently performed dramatist in the world after Shakespeare. Store norske leksikon describes him as \"the center of the Norwegian literary canon\"."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1872,
   "text": "HMS Challenger departed Portsmouth on a scientific expedition that laid the foundations of oceanography.",
   "context": [
    "HMS Challenger was a Pearl-class corvette of the Royal Navy, launched on 13 February 1858 at Woolwich Dockyard. She carried the first global marine survey, organised by the Royal Society in the 1870s."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1844,
   "text": "The Rochdale Pioneers opened their store (pictured) in Rochdale, England, forming the basis for the modern co-operative movement.",
   "context": [
    "\nThe Rochdale Society of Equitable Pioneers, founded in 1844, was an early consumers' co-operative, and one of the first to pay a patronage dividend, forming the basis for the modern co-operative movement.\nAlthough other co-operatives preceded it, the Rochdale Pioneers co-operative became the prototype for societies in Great Britain. The Rochdale Pioneers are most famous for designing the Rochdale Principles, a set of principles of co-operation, which provide the foundation for the principles on which co-ops around the world operate to this day. The model the Rochdale Pioneers used is a focus of study within co-operative economics."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1826,
   "text": "Settlers from the United States in Mexican Texas made the first attempt to secede from Mexico, establishing the short-lived Republic of Fredonia.",
   "context": [
    "Mexican Texas is the historiographical name used to refer to the era of Texan history between 1821 and 1836, when it was part of Mexico. Mexico gained independence in 1821 after winning its war against Spain, which began in 1810. Initially, Mexican Texas operated similarly to Spanish Texas. Ratification of the 1824 Constitution of Mexico created a federal structure, and what is now Texas was joined with the province of Coahuila to form the state of Coahuila y Tejas."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1620,
   "text": "The Pilgrims aboard the Mayflower landed at present-day Plymouth, Massachusetts, to establish the Plymouth Colony.",
   "context": [
    "The Pilgrims, also known as the Pilgrim Fathers, were the English colonists who traveled to North America on the ship Mayflower and established the Plymouth Colony at what now is Plymouth, Massachusetts, United States. John Smith named this territory New Plymouth in 1614, sharing the name of the Pilgrims' final departure port of Plymouth, Devon, England. The Pilgrims' leadership came from religious congregations of Separatist Puritans who had fled religious persecution in England for the tolerance of 17th-century Holland in the Netherlands."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1124,
   "text": "Lamberto Scannabecchi was elected pope, taking the name Honorius II.",
   "context": [
    "A papal election was held from 16 to 21 December 1124, after the death of Pope Callixtus II on 13 December 1124. The election was characterised by a power struggle between Italian cardinals supported by the Pierleoni family and northern cardinals supported by the Frangipani family. On 16 December the cardinals elected Theobaldo Boccapecci, the cardinal-priest of Sant'Anastasia. He chose the name Celestine II. Before his consecration, however, an armed party of the Frangipani attacked and wounded the newly elected pope. In the following confusion, Lamberto Scannabecchi was proclaimed pope under the name Honorius II. After several days of factional fighting Celestine was abandoned by his supporters. However, Honorius would not accept the throne in this manner and resigned as well. He was immediately re-elected and consecrated on 21 December 1124."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Bake-off (תחרות ספקים)"
 ]
}
</input>