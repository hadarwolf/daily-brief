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
   "text": "Jo Swinson (pictured) steps down as Leader of the Liberal Democrats after losing her seat in the 2019 general election making her tenure the shortest in the party's history.",
   "context": [
    "Joanne Kate Swinson is a Scottish former politician who was Leader of the Liberal Democrats from July to December 2019. Swinson was Member of Parliament (MP) for East Dunbartonshire from 2005 to 2015 and 2017 to 2019. In September 2020, Swinson became Director of Partners for a New Economy (P4NE)."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2013,
   "text": "Beyoncé (pictured) released her fifth studio album without any prior announcement or promotion; it sold 2.3 million copies before the end of the year.",
   "context": [
    "Beyoncé Giselle Knowles-Carter is an American singer, songwriter, actress, and businesswoman. Known for her vocal ability, artistic reinventions, and live performances, she is widely regarded as one of the most culturally significant figures of the 21st century. Credited with shaping popular music, Beyoncé is often deemed one of the greatest entertainers of all time."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2011,
   "text": "A man threw grenades and fired a rifle at crowds in Liège, Belgium, causing 6 deaths and injuring more than 120 others, before killing himself.",
   "context": [
    "On 13 December 2011, a murder–suicide attack took place in the city of Liège in the Wallonia region of Belgium."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2001,
   "text": "Armed militants from Lashkar-e-Taiba and Jaish-e-Mohammed attacked the Old Parliament House in New Delhi, India.",
   "context": [
    "Lashkar-e-Taiba (LeT) is a Pakistani Islamist Jihadist militant organisation driven by a Salafi jihadist ideology. The organisation's primary stated objective is to merge the whole of Kashmir with Pakistan. It also seeks the destruction of India, Hinduism, and Judaism through jihad. It was founded in 1985–1986 by Hafiz Saeed, Zafar Iqbal Shehbaz, Abdullah Azzam and several other Islamist mujahideen with funding from Osama bin Laden during the Soviet–Afghan War. It has been designated as a terrorist group by the United Nations and numerous other countries and been responsible for terrorist attacks on civilians in India, such as the 2000 Red Fort attack, 2005 Delhi bombings, 2006 Mumbai train bombings, 2008 Mumbai attacks, 2025 Pahalgam attack and the 2026 Kulgam attack."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1991,
   "text": "Croatian War of Independence: The Croatian Army retreated after the failure of Operation Whirlwind, destroying their tanks to avoid their capture.",
   "context": [
    "The Croatian War of Independence was an armed conflict fought in Croatia from 1991 to 1995 between Croat forces loyal to the Government of Croatia—which had declared independence from the Socialist Federal Republic of Yugoslavia (SFRY)—and the Serb-controlled Yugoslav People's Army (JNA) and local Serb forces, with the JNA ending its combat operations by 1992."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1989,
   "text": "The Troubles: The Provisional Irish Republican Army engaged in a fierce firefight with the King's Own Scottish Borderers at a vehicle checkpoint complex in County Fermanagh, Northern Ireland.",
   "context": [
    "The Troubles were an ethno-nationalist conflict in Northern Ireland that lasted from the late 1960s to 1998. Also known internationally as the Northern Ireland conflict, it is usually deemed to have ended with the Good Friday Agreement of 1998. Although centred in Northern Ireland, violence at times spilled into the Republic of Ireland, England, and mainland Europe. The conflict arose from political and nationalistic disputes with a strong ethnic and sectarian dimension. Unionists and loyalists, mostly Ulster Protestants, wanted Northern Ireland to remain in the United Kingdom, while Irish nationalists and republicans, mostly Irish Catholics, wanted it to join a united Ireland. Despite the division between Protestants and Catholics, it was not a religious war."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1981,
   "text": "Polish prime minister Wojciech Jaruzelski (pictured) declared martial law.",
   "context": [
    "Wojciech Witold Jaruzelski was a Polish military general, politician and de facto leader of the Polish People's Republic from 1981 until 1989, serving as a military dictator from 13 December 1981 until 22 July 1983. He was the First Secretary of the Polish United Workers' Party between 1981 and 1989, making him the last leader of the Polish People's Republic. Jaruzelski served as Prime Minister from 1981 to 1985, the Chairman of the Council of State from 1985 to 1989 and briefly as President of Poland from 1989 to 1990, when the office of President was restored after 37 years. He was also the last commander-in-chief of the Polish People's Army, which in 1990 became the Polish Armed Forces."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1960,
   "text": "With Haile Selassie (pictured), Emperor of Ethiopia, out of the country, four conspirators staged a coup attempt to install Crown Prince Asfaw Wossen on the throne.",
   "context": [
    "Haile Selassie I was Emperor of Ethiopia from 1930 to 1974. He rose to power as the Regent Plenipotentiary of Ethiopia under Empress Zewditu between 1916 and 1930."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1957,
   "text": "A 6.5 magnitude earthquake struck the Iranian Hamadan province, killing at least 1,130 people.",
   "context": [
    "An earthquake struck Hamadan province, Iran on 13 December 1957 at 05:15. The moment magnitude 6.8 earthquake struck at a depth of 15 km (9.3 mi). The epicenter of the earthquake was located in the seismically active Zagros Mountains. The mountain range was also the location for several historic earthquakes. The earthquake occurred near two segments of the active strike-slip Main Recent Fault. At least 1,130 people died, including over 700 in the village of Farsinaj. Additional deaths also occurred in Dehasiyab, Sarab, and other villages. The earthquake left an estimated 15,000 homeless; poor weather conditions including a winter storm on 21 December killed another 20 people. Several deadly and damaging aftershocks in that month killed a total of 38 people."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1937,
   "text": "Second Sino-Japanese War: Japanese forces, capturing the Chinese city of Nanjing, began committing numerous atrocities over the next several weeks, including looting, rape and the execution of prisoners of war and civilians.",
   "context": [
    "The Second Sino-Japanese War was fought between the Republic of China and the Empire of Japan and its puppet states between 1937 and 1945, following a period of conflict that started in 1931. It is often regarded as the beginning of World War II in Asia, as the wars became heavily intertwined after Japan attacked the United States. It was the largest Asian war in the 20th century."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1928,
   "text": "An American in Paris, a jazz-influenced orchestral piece by George Gershwin, premiered at Carnegie Hall in New York.",
   "context": [
    "An American in Paris is a jazz-influenced symphonic poem for orchestra by American composer George Gershwin first performed in 1928. It was inspired by the time that Gershwin had spent in Paris and evokes the sights and energy of the French capital during the Années folles."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1862,
   "text": "American Civil War: Union forces under Ambrose Burnside suffered severe casualties against entrenched Confederate defenders at the Battle of Fredericksburg in Virginia.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1809,
   "text": "Napoleonic Wars: A French naval squadron, en route to the Caribbean to deliver supplies to Guadeloupe, captured the British frigate HMS Junon.",
   "context": [
    "The Napoleonic Wars (1803–1815) were a global series of conflicts fought by shared European coalitions against the French First Republic (1803–1804) under the First Consul followed by the First French Empire (1804–1815) under the Emperor of the French, Napoleon I. The wars originated in political forces arising from the French Revolution (1789–1799) and French Revolutionary Wars (1792–1802) and produced a period of French domination over continental Europe. The wars are categorised as seven conflicts, five named after the coalitions that fought Napoleon, plus two named for their respective theatres : the War of the Third Coalition, War of the Fourth Coalition, War of the Fifth Coalition, War of the Sixth Coalition, War of the Seventh Coalition, the Peninsular War, and the French invasion of Russia."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1769,
   "text": "Dartmouth College (campus pictured) was established by royal charter in present-day Hanover, New Hampshire.",
   "context": [
    "Dartmouth College is a private Ivy League research university in Hanover, New Hampshire, United States. Established in 1769 by Eleazar Wheelock and Samson Occom to train Native American Christian missionaries, Dartmouth is one of the nine colonial colleges chartered before the American Revolution."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1643,
   "text": "First English Civil War: Roundhead forces under Sir William Waller led a successful surprise attack in Hampshire on a winter garrison of Cavalier infantry and cavalry.",
   "context": [
    "The First English Civil War took place in England and Wales from 1642 to 1646, and forms part of the 1639 to 1653 Wars of the Three Kingdoms. An estimated 15% to 20% of adult males in England and Wales served in the military at some point between 1639 and 1653, while around 4% of the total population died from war-related causes. These figures illustrate the widespread impact of the conflict on society, and the bitterness it engendered as a result."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1577,
   "text": "Francis Drake set sail from Plymouth, England, on his round-the-world voyage.",
   "context": [
    "Sir Francis Drake was an English explorer and privateer known for making the second circumnavigation of the world in a single expedition between 1577 and 1580. He is also known for participating in the early English slaving voyages of his cousin, John Hawkins, and John Lovell. Having started as a simple seaman, in 1588 he was part of the fight against the Spanish Armada as a vice admiral."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1294,
   "text": "Saint Celestine V resigned the papacy after only five months to return to his previous life as an ascetic hermit.",
   "context": [
    "Pope Celestine V, born Pietro Angelerio, also known as Pietro da Morrone, Peter of Morrone, and Peter Celestine, was head of the Catholic Church and ruler of the Papal States for five months from 5 July to 13 December 1294, when he abdicated. He was also a monk and hermit who founded the order of the Celestines as a branch of the Benedictine order."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Move the goalposts (להזיז את קווי השער)"
 ]
}
</input>