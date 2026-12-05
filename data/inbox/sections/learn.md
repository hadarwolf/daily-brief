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
   "year": 2013,
   "text": "Militants attacked a Defense Ministry compound in Sanaa, Yemen, killing at least 56 people and injuring 200 others.",
   "context": [
    "On 5 December 2013, a coordinated terrorist attack occurred targeting the Ministry of Defense complex in Sanaa, Yemen. Heavily armed militants utilized a car bomb to breach the gates of the complex before storming it and occupying a hospital within it. The attack, which killed 52 people and injured 167, was claimed by Ansar al-Sharia, an affiliate of al-Qaeda in the Arabian Peninsula (AQAP). AQAP later issued an apology for the attack after footage from within the hospital was broadcast showing the gunmen murdering medical personnel."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2007,
   "text": "A gunman killed nine people at a shopping mall in Omaha, Nebraska.",
   "context": [
    "On December 5, 2007, 19-year-old Robert Arthur Hawkins fatally shot eight people and injured four others in a Von Maur department store at Westroads Mall in Omaha, Nebraska, United States, before dying by suicide. It was the deadliest shooting rampage in Nebraska since the rampage of Charles Starkweather in 1958."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1972,
   "text": "Gough Whitlam took office as the 21st Prime Minister of Australia and formed a duumvirate with his deputy Lance Barnard, ending 23 years of Liberal–Country Party government.",
   "context": [
    "Edward Gough Whitlam was the 21st prime minister of Australia, serving from December 1972 to November 1975. To date the longest-serving federal leader of the Australian Labor Party (ALP), he was notable for being the head of a reformist and socially progressive government that ended with his controversial dismissal by the then governor-general of Australia, Sir John Kerr, at the climax of the 1975 constitutional crisis. Whitlam remains the only Australian prime minister to have been removed from office by a governor-general."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1965,
   "text": "The \"glasnost meeting\" took place in Moscow, becoming the first demonstration in the Soviet Union after World War II and marking the beginning of the civil rights movement in the country.",
   "context": [
    "The glasnost meeting, also known as the glasnost rally, was the first spontaneous public political demonstration in the Soviet Union after the Second World War. It took place in Moscow on 5 December 1965 as a response to the trial of writers Andrei Sinyavsky and Yuli Daniel. The demonstration is considered to mark the beginning of a movement for civil rights in the Soviet Union."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1958,
   "text": "Britain's first motorway, the Preston Bypass, opened to the public.",
   "context": [
    "A controlled-access highway is a type of highway that has been designed for high-speed vehicular traffic, with all traffic flow—ingress and egress—regulated. Common English terms are freeway, motorway, and expressway. Other similar terms include throughway or thruway and parkway. Some of these may be limited-access highways, although this term can also refer to a class of highways with somewhat less isolation from other traffic."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1952,
   "text": "The \"Great Smog of London\" (pictured) began and lasted for five days, causing 12,000 deaths and leading to the Clean Air Act 1956.",
   "context": [
    "The Great Smog was a severe air pollution event that affected London, England, in December 1952. A period of unusually cold weather, combined with an anticyclone and windless conditions, collected airborne pollutants—mostly arising from the use of coal—to form a thick layer of smog over the city. It lasted from Friday, 5 December, to Tuesday, 9 December 1952, then dispersed quickly when the weather changed."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1936,
   "text": "The 1936 Soviet constitution, also known as the \"Stalin constitution\", was adopted.",
   "context": [
    "The 1936 Constitution of the Soviet Union, also known as the Stalin Constitution, was the basic law of the USSR adopted on 5 December 1936."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1936,
   "text": "The 1936 Soviet constitution, also known as the \"Stalin constitution\", was adopted.",
   "context": [
    "The 1936 Constitution of the Soviet Union, also known as the Stalin Constitution, was the basic law of the USSR adopted on 5 December 1936."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1918,
   "text": "National Guards and Sokol volunteers protested in Zagreb, leading to an armed clash with regiments of the Home Guard and former Common Army.",
   "context": [
    "The Sokol movement is an all-age gymnastics organization founded in Prague in the Czech lands of Austria-Hungary in 1862 by Miroslav Tyrš and Jindřich Fügner. It was based upon the principle of \"a strong mind in a sound body\". Sokol, through lectures, discussions, and group outings, provided what Tyrš viewed as physical, moral, and intellectual training for the nation. This training extended to men of all ages and classes, and eventually to women."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1914,
   "text": "The Imperial Trans-Antarctic Expedition began in an attempt to make the first land crossing of Antarctica.",
   "context": [
    "The Imperial Trans-Antarctic Expedition of 1914–1917 is considered to be the last major expedition of the Heroic Age of Antarctic Exploration. Conceived by Sir Ernest Shackleton, the expedition was an attempt to make the first land crossing of the Antarctic continent. After Roald Amundsen's South Pole expedition in 1911, this crossing remained, in Shackleton's words, the \"one great main object of Antarctic journeyings\". Shackleton's expedition failed to accomplish this objective but became recognised instead as an epic feat of endurance."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1914,
   "text": "The Imperial Trans-Antarctic Expedition began in an attempt to make the first land crossing of Antarctica.",
   "context": [
    "The Imperial Trans-Antarctic Expedition of 1914–1917 is considered to be the last major expedition of the Heroic Age of Antarctic Exploration. Conceived by Sir Ernest Shackleton, the expedition was an attempt to make the first land crossing of the Antarctic continent. After Roald Amundsen's South Pole expedition in 1911, this crossing remained, in Shackleton's words, the \"one great main object of Antarctic journeyings\". Shackleton's expedition failed to accomplish this objective but became recognised instead as an epic feat of endurance."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1807,
   "text": "Napoleonic Wars: British ships began a raid on Griessie after the Dutch captain refused a British demand for surrender.",
   "context": [
    "The Napoleonic Wars (1803–1815) were a global series of conflicts fought by shared European coalitions against the French First Republic (1803–1804) under the First Consul followed by the First French Empire (1804–1815) under the Emperor of the French, Napoleon I. The wars originated in political forces arising from the French Revolution (1789–1799) and French Revolutionary Wars (1792–1802) and produced a period of French domination over continental Europe. The wars are categorised as seven conflicts, five named after the coalitions that fought Napoleon, plus two named for their respective theatres : the War of the Third Coalition, War of the Fourth Coalition, War of the Fifth Coalition, War of the Sixth Coalition, War of the Seventh Coalition, the Peninsular War, and the French invasion of Russia."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1775,
   "text": "American Revolutionary War: Continental Army colonel Henry Knox arrived at Fort Ticonderoga in New York to arrange the transport of 60 tons of artillery (depicted) to support the siege of Boston.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1775,
   "text": "American Revolutionary War: Continental Army colonel Henry Knox arrived at Fort Ticonderoga in New York to arrange the transport of 60 tons of artillery (depicted) to support the siege of Boston.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1757,
   "text": "Seven Years' War: Prussian troops under Frederick the Great defeated Austrian forces at the Battle of Leuthen (pictured).",
   "context": [
    "The Seven Years' War, 1756 to 1763, was a global conflict fought by numerous great powers, primarily in Europe, with significant subsidiary campaigns in North America and the Indian subcontinent. The primary warring states were Great Britain and Prussia fighting against France and Austria, with other countries joining these coalitions: Portugal, Spain, Sweden, and Russia, plus Saxony and many other minor states of the Holy Roman Empire. Related conflicts include the Third Silesian War, French and Indian War, Third Carnatic War, Anglo-Spanish War (1762–1763), and Spanish–Portuguese War."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1484,
   "text": "Pope Innocent VIII issued the papal bull Summis desiderantes affectibus, which gave the Dominican inquisitor Heinrich Kramer the explicit authority to prosecute witchcraft in Germany.",
   "context": [
    "Pope Innocent VIII, born Giovanni Battista Cybo, was head of the Catholic Church and leader of the Papal States from 29 August 1484 to his death, in July 1492. Son of the viceroy of Naples, Cybo spent his early years at the Neapolitan court. He became a priest in the retinue of Cardinal Calandrini, half-brother to Pope Nicholas V (1447–55); Bishop of Savona under Pope Paul II; and with the support of Cardinal Giuliano Della Rovere he was made a cardinal by Pope Sixtus IV. After intense politicking by Della Rovere, Cybo was elected pope in 1484. King Ferdinand I of Naples had supported Cybo's competitor, Rodrigo Borgia. The following year, Pope Innocent supported the barons in their failed revolt."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1456,
   "text": "The first of two major earthquakes struck the Kingdom of Naples, killing up to 70,000 people.",
   "context": [
    "On December 5, 1456, the largest earthquake to occur on the Italian Peninsula in historical times struck the Kingdom of Naples. The earthquake had an estimated moment magnitude of Mw 7.19–7.4, and was centred near the town of Pontelandolfo in the present-day Province of Benevento, southern Italy. Earning a level of XI (Extreme) on the Modified Mercalli intensity scale, the earthquake caused widespread destruction in central and southern Italy. Estimates of the death toll range greatly with up to 70,000 deaths reported. It was followed by two strong Mw 7.0 and 6.0 earthquakes to the north on December 30. The earthquake sequence is considered the largest in Italian history, and one of the most studied."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1456,
   "text": "The first of two major earthquakes struck the Kingdom of Naples, killing up to 70,000 people.",
   "context": [
    "On December 5, 1456, the largest earthquake to occur on the Italian Peninsula in historical times struck the Kingdom of Naples. The earthquake had an estimated moment magnitude of Mw 7.19–7.4, and was centred near the town of Pontelandolfo in the present-day Province of Benevento, southern Italy. Earning a level of XI (Extreme) on the Modified Mercalli intensity scale, the earthquake caused widespread destruction in central and southern Italy. Estimates of the death toll range greatly with up to 70,000 deaths reported. It was followed by two strong Mw 7.0 and 6.0 earthquakes to the north on December 30. The earthquake sequence is considered the largest in Italian history, and one of the most studied."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Skin in the game (עור במשחק)"
 ]
}
</input>