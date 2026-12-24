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
   "text": "Burmese military forces killed at least 40 civilians during the Mo So massacre in Kayah State, Myanmar.",
   "context": [
    "Tatmadaw, officially the Defence Services, is the combined military of Myanmar, comprising the three main branches of Army, Navy and Air Force. The 2008 Constitution requires all the armed forces of Myanmar to be under the command of the Defence Services. Auxiliary services include the Myanmar Police Force, the Border Guard Forces, the Myanmar Coast Guard, and the People's Militia Units. From 1960s to 1990s, the full official name was the Pyithu Tatmadaw or People's Defence Services. The neutral term for military without the royal connotation is Sit-Tat, and the general term for armed forces is Letnetkai-Tat."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2008,
   "text": "The Lord's Resistance Army, a Ugandan rebel group, began attacks on several villages in the north of the Democratic Republic of the Congo, killing hundreds and committing numerous atrocities.",
   "context": [
    "The Lord's Resistance Army (LRA) is a Christian extremist and Acholi nationalist organization operating in Central and East Africa. Its origins were in the Ugandan insurgency (1986–1994) against Yoweri Museveni, during which Joseph Kony founded the LRA in 1987. The group relied heavily on the abduction of pre-teens to fill its ranks, utilizing child soldiers as both frontline combatants and forced porters."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1999,
   "text": "Jihadists linked to al-Qaeda hijacked Indian Airlines Flight 814 to force the release of Islamist figures held in prison in India.",
   "context": [
    "Jihadism is the ideology of modern, armed militant Islamic movements that seek to establish states based on Islamic principles. In a narrower sense, it refers to the idea that armed confrontation is an efficient and theologically legitimate method of sociopolitical change towards an Islamic system of governance. The term \"jihadism\" has been applied to various Islamic extremist and/or Islamist individuals and organizations with militant ideologies based on the classical Islamic notion of lesser jihad."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1979,
   "text": "The Soviet government deployed troops in Afghanistan, starting the Soviet–Afghan War.",
   "context": [
    "The Soviet–Afghan War took place in Afghanistan from December 1979 to February 1989. Marking the beginning of the ongoing Afghan conflict, it saw the Soviet Union and the Afghan Armed Forces fight against the rebelling Afghan mujahideen. While backed by various countries and organizations, the majority of the mujahideen's external support came from Pakistan, the United States, the United Kingdom, China, Iran, and the Arab states of the Persian Gulf, in addition to a large influx of foreign fighters who came to be known as the Afghan Arabs. American and British involvement in support of the mujahideen re-escalated the Cold War by bringing an end to the brief détente period."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1973,
   "text": "The U.S. Congress granted home rule to Washington, D.C., allowing the residents to elect their own mayor and a city council.",
   "context": [
    "The United States Congress is the legislative branch of the federal government of the United States. It is a bicameral legislature, including a lower body, the U.S. House of Representatives, and an upper body, the U.S. Senate. They both meet in the United States Capitol in Washington, D.C."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1968,
   "text": "Apollo 8, with the astronauts Jim Lovell, William Anders and Frank Borman on board, became the first human spaceflight to reach and orbit the Moon (Earthrise pictured).",
   "context": [
    "Apollo 8 was the first crewed spacecraft to leave Earth's gravitational sphere of influence, and the first human spaceflight to reach the Moon. The crew orbited the Moon ten times without landing and then returned to Earth. The three astronauts—Frank Borman, Jim Lovell, and William Anders—were the first humans to see and photograph the far side of the Moon and an Earthrise."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1964,
   "text": "The Viet Cong bombed the Brinks Hotel in Saigon, killing two U.S. Army officers and raising fears of an escalation of the Vietnam War.",
   "context": [
    "The Viet Cong (VC) was an epithet and umbrella term to refer to the communist-led armed movement and united front organization in South Vietnam. In 1960, it was formally organized as the National Liberation Front of South Vietnam, and conducted military operations under the name of the Liberation Army of South Vietnam (LASV). The movement fought under the direction of North Vietnam against the South Vietnamese and United States governments during the Vietnam War. The organization had guerrilla and regular army units, as well as a network of cadres who organized and mobilized peasants in the territory the VC controlled. During the war, communist fighters and some anti-war activists claimed that the VC was an insurgency indigenous to the South that represented the legitimate rights of people in South Vietnam, while the U.S. and South Vietnamese governments portrayed the group as a tool of North Vietnam. It was later conceded by the Vietnamese communist leadership that the movement was actually under the North Vietnamese political and military leadership, aiming to unify Vietnam under communist rule."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1955,
   "text": "According to legend, the NORAD Tracks Santa program began after children began calling the Continental Air Defense Command Center to inquire about Santa Claus's whereabouts due to a misprinted phone number in an advertisement.",
   "context": [
    "NORAD Tracks Santa, also called NORAD Santa Tracker, is an annual program in which the North American Aerospace Defense Command (NORAD) purports to track Santa Claus as he leaves the North Pole and travels around the world on his mission to deliver presents to children on Christmas Eve. The program starts on December 1, but the actual Santa-tracking starts at midnight annually on December 24. It is a community outreach function of NORAD, and has been held annually since 1955. Although NORAD claims to use radar and other technologies to track Santa, the website merely simulates the tracking of Santa."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1953,
   "text": "A railway bridge at Tangiwai on New Zealand's North Island was damaged by a lahar and collapsed beneath a passenger train (wreckage pictured), killing 151 people.",
   "context": [
    "The North Island is one of the two main islands of New Zealand, separated from the larger but less populous South Island by Cook Strait. With an area of 113,729 km2 (43,911 sq mi), it is the world's 14th-largest island, constituting 43% of New Zealand's land area. It has a population of 4,095,100, which is 76% of New Zealand's residents, making it the most populous island in Polynesia and the 28th-most-populous island in the world."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1925,
   "text": "Winnie-the-Pooh first appeared by name in a children's story in the London Evening News.",
   "context": [
    "Winnie-the-Pooh is a fictional anthropomorphic teddy bear created by the English author A. A. Milne and the English illustrator E. H. Shepard. Winnie-the-Pooh first appeared by name in a children's story commissioned by London's Evening News for Christmas Eve 1925. The character is inspired by a stuffed toy that Milne had bought for his son Christopher Robin in Harrods department store, and a bear named Winnie they had viewed at London Zoo."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1918,
   "text": "Forces united in the Kingdom of Serbs, Croats and Slovenes defeated Hungarian forces to end the occupation of Međimurje.",
   "context": [
    "The Kingdom of Yugoslavia was a country in Southeast and Central Europe that existed from 1918 until 1941. From 1918 to 1929, it was officially called the Kingdom of Serbs, Croats, and Slovenes and was colloquially known as Yugoslavia due to its origins."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1914,
   "text": "World War I: British and German soldiers interrupted fighting to celebrate Christmas, beginning the Christmas truce.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1913,
   "text": "Seventy-three people were crushed to death in a stampede after someone falsely yelled \"fire\" at a crowded Christmas party in Calumet, Michigan, U.S.",
   "context": [
    "The Italian Hall disaster was a tragedy that occurred on Wednesday, December 24, 1913, at Italian Hall in Calumet, Michigan, United States. Seventy-three people—mostly striking mine workers and their families—were crushed to death in a stampede when someone falsely shouted \"fire\" at a crowded Christmas party."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1871,
   "text": "Aida, an opera by Giuseppe Verdi, made its debut in Cairo, Egypt.",
   "context": [
    "Aida is a tragic opera in four acts by Giuseppe Verdi to an Italian libretto by Antonio Ghislanzoni. Set in the Old Kingdom of Egypt, it was commissioned by Cairo's Khedivial Opera House and had its première there on 24 December 1871, in a performance conducted by Giovanni Bottesini. Today the work holds a central place in the operatic canon, receiving performances every year around the world. At New York's Metropolitan Opera alone, Aida has been sung more than 1,100 times since 1886. Ghislanzoni's scheme follows a scenario often attributed to the French Egyptologist Auguste Mariette, but Verdi biographer Mary Jane Phillips-Matz argues that the source is actually Temistocle Solera."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1865,
   "text": "Six Confederate veterans of the American Civil War founded a social club they named the Ku Klux Klan, which later became a white supremacist group.",
   "context": [
    "The Confederate States Army (CSA), also called the Confederate army or the Southern army, was the military land force of the Confederate States of America during the American Civil War (1861–1865), fighting against the United States forces to support the rebellion of the Southern states. On February 28, 1861, the Provisional Confederate Congress established a provisional volunteer army and gave control over military operations and authority for mustering state forces and volunteers to the newly chosen Confederate States president, Jefferson Davis (1808–1889). Davis was a graduate of the United States Military Academy, on the Hudson River at West Point, New York, and colonel of a volunteer regiment during the Mexican–American War (1846–1848). He had also been a United States senator from Mississippi and served as U.S. Secretary of War under 14th president Franklin Pierce. On March 1, 1861, on behalf of the new Confederate States government, Davis assumed control of the military situation at Charleston Harbor in Charleston, South Carolina, where South Carolina state militia had besieged the longtime Federal Fort Sumter in Charleston harbor, held by a small U.S. Army garrison under the command of Major Robert Anderson (1805–1871). By March 1861, the Provisional Congress of the Confederate States meeting in the temporary capital of Montgomery, Alabama, expanded the provisional military forces and established a more permanent regular Confederate States Army."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1846,
   "text": "The Sultanate of Brunei ceded the island of Labuan to the British Empire.",
   "context": [
    "The Sultanate of Brunei or simply Brunei, also known as the Bruneian Empire, was a Malay sultanate centred around Brunei on the northern coast of Borneo in Southeast Asia. Brunei became a sovereign state around the 15th century, when it substantially expanded after the fall of Malacca to the Portuguese, extending throughout coastal areas of Borneo and the Philippines, before it declined in the 17th and 18th centuries. It became a British protectorate in the 19th century."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1826,
   "text": "U.S. Military Academy cadets in West Point, New York, rioted after consuming eggnog with whiskey during a Christmas party.",
   "context": [
    "The United States Military Academy (USMA), commonly known as West Point, is a United States service academy in West Point, New York, that educates cadets for service as commissioned officers in the United States Army. The academy was founded in 1802, and it is the oldest of the five American service academies. The Army has occupied the site since establishing a fort there in 1780 during the American Revolutionary War, as it sits on strategic high ground overlooking the Hudson River 50 miles (80 km) north of New York City."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1818,
   "text": "The Christmas carol \"Silent Night\" (audio featured) by Joseph Mohr and Franz Gruber was first performed in a church in Oberndorf bei Salzburg, Austria.",
   "context": [
    "A Christmas carol is a carol (a song or hymn) on the theme of Christmas, traditionally sung at Christmas itself or during the surrounding Christmas and holiday season. The term noel has sometimes been used, especially for carols of French origin. Christmas carols may be regarded as a subset of the broader category of Christmas music."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1814,
   "text": "The United Kingdom and the United States signed a peace treaty in Ghent, present-day Belgium, ending the War of 1812.",
   "context": [
    "The Treaty of Ghent was the peace treaty that ended the War of 1812 between the United States and the United Kingdom. It took effect in February 1815. Both sides signed it on December 24, 1814, in the city of Ghent, United Netherlands. The treaty restored relations between the two parties to status quo ante bellum by restoring the pre-war borders of June 1812. Both sides were eager to end the war. It ended when the treaty arrived in Washington and was immediately ratified unanimously by the United States Senate and exchanged with British officials the next day."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Punching above your weight (להילחם מעל המשקל שלך)"
 ]
}
</input>