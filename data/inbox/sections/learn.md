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
   "year": 2012,
   "text": "In resolution 67/19, the United Nations General Assembly voted to accord the status of a non-member observer state to Palestine.",
   "context": [
    "United Nations General Assembly resolution 67/19 was a resolution accepting Palestine as a non-member observer state in the United Nations General Assembly. It was adopted by the sixty-seventh session of the United Nations General Assembly on 29 November 2012, the date of the International Day of Solidarity with the Palestinian People and the 65th anniversary of the adoption by the General Assembly of Resolution 181(II) on the future government of Palestine. The draft resolution was proposed by Palestine's representative at the United Nations. It, however, maintains the status of the Palestine Liberation Organization as the representative of the Palestinian people within the United Nations System. Though strongly contested by the United States and the government of Israel, former Israeli prime minister Ehud Olmert expressed support for the measure. The motion was seen as largely symbolic, though it could allow Palestine to start proceedings at the International Criminal Court against Israel. Its timing, following a year in which Palestine obtained membership of UNESCO and the UN Security Council was unable \"to make a unanimous recommendation\" on their application for full UN membership, and coming several days after the completion of Operation Pillar of Defense, was also noted. The new status equates Palestine with that of the Holy See within the United Nations System and implicitly recognises Palestinian sovereignty."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2007,
   "text": "During their trial for the 2003 Oakwood mutiny, Philippine soldiers led by Senator Antonio Trillanes mutinied and seized a conference room at The Peninsula Manila in Makati.",
   "context": [
    "On July 27, 2003, the Oakwood mutiny was led by a group of about 300 armed defectors from the Armed Forces of the Philippines (AFP) and the Philippine National Police (PNP) led by Army Capt. Gerardo Gambala and Navy Lt. Senior Grade Antonio Trillanes IV against the Arroyo administration. The group forcibly seized and occupied Oakwood Premier Ayala Center, an apartment complex in Glorietta, Makati, for almost 20 hours. They expressed grievances against the government's supervision of the military, and demanded the resignation of Defense Secretary Angelo Reyes, PNP Chief Hermogenes Ebdane, and AFP Chief of Intelligence Service Victor Corpus; they also aired their grievances against the military establishment and anomalies on the AFP. The mutiny was covered heavily by the local press, with ABS-CBN News writer Joel Saracho dubbing the group \"Magdalo\" in reference to their insignia, mistakenly assuming it referred to the Magdalo faction of the Katipunan during the Philippine Revolution, despite the group officially calling themselves \"Bagong Katipuneros\". The mutiny ended after the government successfully negotiated with the group. Several prominent participants of the mutiny, including Trillanes and Gambala, were later charged."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1987,
   "text": "A time bomb planted by North Korean agents on Korean Air Flight 858 detonated over the Andaman Sea, killing all 115 people on board.",
   "context": [
    "A time bomb is a bomb whose detonation is triggered by a timer. The use or attempted use of time bombs has been for various purposes including insurance fraud, terrorism, assassination, sabotage and warfare. They are a frequent plot device in thriller and action films as they offer a way of imparting a dramatic sense of urgency."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1982,
   "text": "Michael Jackson's Thriller, the best-selling album of all time, was released.",
   "context": [
    "Michael Joseph Jackson was an American singer, songwriter, dancer, and philanthropist. Dubbed the \"King of Pop\", he is widely regarded as one of the most significant cultural figures of the 20th century. His musical achievements broke American racial barriers and made him a dominant figure worldwide. Through his songs, music videos, concerts, and fashion, he transformed visual performance in popular music, popularizing street dance moves such as the moonwalk, the robot, and the anti-gravity lean. Jackson is often deemed the greatest entertainer of all time."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1979,
   "text": "The Tellico Dam project was completed by the Tennessee Valley Authority despite being ordered to shut down from the Supreme Court of the United States' decision in Tennessee Valley Authority v. Hill.",
   "context": [
    "Tellico Dam is a concrete gravity and earthen embankment dam on the Little Tennessee River that was built by the Tennessee Valley Authority (TVA) in Loudon County, Tennessee. Planning for a dam structure on the Little Tennessee was reported as early as 1936 but was deferred for development until 1942. Completed in 1979, the dam created the Tellico Reservoir and is the last dam to be built by the Tennessee Valley Authority."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1972,
   "text": "Atari announced the release of Pong (screenshot pictured), one of the first video games to achieve widespread popularity in both the arcade and home-console markets.",
   "context": [
    "Atari, Inc. was an American video game developer and home computer company founded in 1972 by Nolan Bushnell and Ted Dabney. Atari was a key player in the formation of the video arcade and video game industry."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1963,
   "text": "Five minutes after taking off from Montréal–Dorval, Trans-Canada Air Lines Flight 831 crashed in bad weather, killing all 118 people on board.",
   "context": [
    "Montréal–Trudeau International Airport or Montréal–Trudeau, formerly known and still commonly referred to as Montréal–Dorval International Airport, is an international airport straddling the border of Dorval and Montreal, Quebec, Canada. It is the only Transport Canada designated international airport serving Montreal and is situated 15 km (9.3 mi) west of Downtown Montreal. The airport terminals are located entirely in the suburb of Dorval, while one runway is located in the Montreal borough of Saint-Laurent. Air Canada, the country's flag carrier, also has its corporate headquarters complex on the Saint-Laurent side of the airport. It also serves Greater Montreal and adjacent regions in Quebec and eastern Ontario, as well as the states of Vermont and northern New York in the United States. The airport is named in honour of Pierre Trudeau (1919–2000), the 15th Prime Minister of Canada."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1961,
   "text": "Aboard Mercury-Atlas 5, Enos (pictured) became the first chimpanzee to orbit Earth.",
   "context": [
    "Mercury-Atlas 5 was an American spaceflight of the Mercury program. It was launched on November 29, 1961, with Enos, a chimpanzee, aboard. The craft orbited the Earth twice and splashed down about 200 miles (320 km) south of Bermuda, and Enos became the first primate from the United States and the third great ape to orbit the Earth."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1947,
   "text": "The United Nations General Assembly voted to approve the Partition Plan for Palestine, a plan to resolve the Arab–Israeli conflict in Mandatory Palestine by separating the territory into Jewish and Arab states.",
   "context": [
    "The United Nations General Assembly is one of the six principal organs of the United Nations (UN), serving as its main deliberative, policymaking, and representative organ. Currently in its 81st session, its powers, composition, functions, and procedures are set out in Chapter IV of the United Nations Charter."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1924,
   "text": "The Bronx County Bird Club was formed and would go on to lead the Audubon Society's Christmas Bird Count in the eastern US for three years in a row.",
   "context": [
    "The Bronx County Bird Club (BCBC) was a small informal club of birders based in the Bronx, New York, active between 1924 and 1956, with residual activity through 1978. The club was a major participant in the Audubon Society's Christmas census, observing more species in the eastern US than any other team for three consecutive years. Club members Roger Tory Peterson, Joseph Hickey, Allan Cruickshank, and William Vogt became well-known ornithologists and authors."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1899,
   "text": "FC Barcelona, one of the most successful clubs in Spanish football, was founded by Swiss football pioneer Joan Gamper.",
   "context": [
    "Futbol Club Barcelona, commonly known as FC Barcelona and colloquially as Barça, is a professional football club based in Barcelona, Catalonia, Spain, that competes in La Liga, the top division of Spanish football."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1890,
   "text": "The National Diet of Japan, a bicameral legislature modelled after both the German Reichstag and the British Westminster system, first met in Tokyo.",
   "context": [
    "The National Diet  is the national legislature of Japan. It is composed of a lower house, called the House of Representatives , and an upper house, the Senate . Both houses are directly elected under a parallel voting system. In addition to passing laws, the Diet is formally responsible for nominating the prime minister. The Diet was first established as the Imperial Diet in 1890 under the Meiji Constitution, and took its current form in 1947 upon the adoption of the post-war constitution. Both houses meet in the National Diet Building  in Nagatachō, Chiyoda, Tokyo."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1854,
   "text": "An estimated crowd of more than 10,000 demonstrators swore allegiance to the Eureka Flag (pictured) as a symbol of defiance in advance of the Eureka Rebellion in Ballarat, Australia.",
   "context": [
    "The Eureka Flag was flown at the Battle of the Eureka Stockade, which took place on 3 December 1854 at Ballarat in Victoria, Australia on Bakers Hill. It was the culmination of the 1851 to 1854 Eureka Rebellion on the Victorian goldfields. Gold miners protested the cost of mining permits, the officious way the colonial authorities enforced the system, and other grievances. An estimated crowd of over 10,000 demonstrators swore allegiance to the flag as a symbol of defiance at Bakery Hill on 29 November 1854. It was then flown over the Eureka Stockade during the battle that resulted in at least 27 deaths. Around 120 miners were arrested, and many others were badly wounded, including five soldiers."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1810,
   "text": "Napoleonic Wars: British troops rendezvoused at Grand Baie to launch an invasion of Isle de France, now known as Mauritius.",
   "context": [
    "The Napoleonic Wars (1803–1815) were a global series of conflicts fought by shared European coalitions against the French First Republic (1803–1804) under the First Consul followed by the First French Empire (1804–1815) under the Emperor of the French, Napoleon I. The wars originated in political forces arising from the French Revolution (1789–1799) and French Revolutionary Wars (1792–1802) and produced a period of French domination over continental Europe. The wars are categorised as seven conflicts, five named after the coalitions that fought Napoleon, plus two named for their respective theatres : the War of the Third Coalition, War of the Fourth Coalition, War of the Fifth Coalition, War of the Sixth Coalition, War of the Seventh Coalition, the Peninsular War, and the French invasion of Russia."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1781,
   "text": "The crew of the British slave ship Zong, running low on water, began the killing of more than 130 enslaved African people by throwing them into the sea to claim insurance.",
   "context": [
    "Slave ships were large cargo ships specially built or converted from the 17th to the 19th century for transporting slaves. Such ships were also known as \"Guineamen\" because the trade involved human trafficking to and from the Guinea coast in West Africa."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1776,
   "text": "American Revolutionary War: British reinforcements brought an end to the Patriots' attempt to capture Fort Cumberland in Nova Scotia.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 903,
   "text": "The Abbasid Caliphate captured the Qarmatian leadership at the Battle of Hama in Syria, opening the way for the reconquest of Tulunid Egypt.",
   "context": [
    "The Abbasid Caliphate or Abbasid Empire was the third Islamic caliphate, ruled by the Abbasid dynasty. The dynasty was descended from Muhammad's uncle, Abbas ibn Abd al-Muttalib, after whom it is named. The Abbasids rose to power in 750, when the Abbasid revolution overthrew the preceding Umayyad Caliphate. They ruled as caliphs from their base in Iraq until 1258, with Baghdad as their capital for most of their history."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "White knight (אביר לבן)",
  "Dry Powder (אבק שריפה)",
  "Boil the Ocean (להרתיח את האוקיינוס)",
  "Kill the Goose That Lays the Golden Eggs (לשחוט את האווזה שמטילה ביצי זהב)"
 ]
}
</input>