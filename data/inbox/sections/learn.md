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
   "text": "Netflix released Black Mirror: Bandersnatch, its first interactive content for adults.",
   "context": [
    "Netflix is an American subscription video on-demand over-the-top streaming media service. The service primarily distributes original and acquired films and television shows from various genres. It is available internationally in multiple languages."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2014,
   "text": "Indonesia AirAsia Flight 8501 crashed into the Java Sea after the pilots mishandled a non-critical error in the cockpit, which resulted in all 162 people on board being killed in the crash.",
   "context": [
    "Indonesia AirAsia Flight 8501 was a scheduled international passenger flight operated by Indonesia AirAsia from Surabaya, Indonesia, to Singapore. On 28 December 2014, the Airbus A320 flying the route crashed into the Java Sea, killing all 162 of the people on board. When search operations ended in March 2015, only 116 bodies had been recovered. As of 2026, this is the only fatal accident involving AirAsia and its affiliates."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2014,
   "text": "The passenger ferry Norman Atlantic  caught fire in the Adriatic Sea, killing an estimated 28 people.",
   "context": [
    "MS Norman Atlantic was a roll-on/roll-off passenger (ROPAX) ferry owned by the Italian ferry company Visemar di Navigazione. The ferry was chartered by ANEK Lines from December 2014. On 28 December 2014, she caught fire in the Strait of Otranto, in the Adriatic Sea."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2011,
   "text": "Kurdish–Turkish conflict: Acting on information that Kurdish militants were crossing the border from Iraqi territory, two Turkish F-16 jets fired at a group of villagers, killing 34 people.",
   "context": [
    "From 1978 until 2025, the Republic of Turkey was in an armed conflict with the Kurdistan Workers' Party (PKK) as well as its allied insurgent groups, both Kurdish and non-Kurdish. The initial core demand of the PKK was its separation from Turkey to create an independent Kurdistan. In 2010, the PKK abandoned separatism in favor of autonomy and/or greater political and cultural rights for Kurds inside the Republic of Turkey."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 2009,
   "text": "A suicide bomber attacked a Shia procession commemorating the day of Ashura in Karachi, Pakistan, causing 43 deaths.",
   "context": [
    "The 2009 Karachi bombing or Ashura attack took place on 28 December 2009 inside a Shia procession commemorating the day of Ashura, at Muhammad Ali Jinnah Road, Karachi, Pakistan. Ashura is the holiest of days for followers of Shia Islam and marks the anniversary of the death of Imam Hussain, grandson of the Islamic prophet Muhammad, who was killed at the Battle of Karbala in 680. At least 30 people were initially reported to have been killed, later figures revealed even more deaths while dozens were left injured in the wake of the attack. The attacker marched amongst the procession with tens of thousands of people attending the march. There is some speculation amongst officials as to whether the nature of the blast was that of a suicide attack or a remotely detonated or planted bomb."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 2009,
   "text": "Tibetan dissident filmmaker Dhondup Wangchen was imprisoned for subversion by Chinese authorities after a secret trial.",
   "context": [
    "Dhondup Wangchen is a Tibetan filmmaker who had been imprisoned by the Chinese government in 2008 on charges related to his documentary Leaving Fear Behind. Made with senior Tibetan monk Jigme Gyatso, the documentary consists of interviews with ordinary Tibetan people discussing the 14th Dalai Lama, the Chinese government, the 2008 Beijing Olympics, and Han Chinese migrants to the region. After smuggling the tapes of the interviews out of Tibet, however, Dhondup Wangchen and Jigme Gyatso were detained during the 2008 Tibetan unrest."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1991,
   "text": "An unidentified body, later identified as Vivianne Ruiz, was found in garbage bags.",
   "context": [
    "The murder of Vivianne Ruiz occurred in Sydney, Australia. Her body was discovered in garbage bags on 28 December 1991 without any identification. A postmortem found strangulation to be the likely cause of death. Animal hairs were found on the body, and newspaper was stuffed inside her mouth."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1967,
   "text": "American businesswoman Muriel Siebert became the first woman to own a seat on the New York Stock Exchange.",
   "context": [
    "Muriel Faye Siebert was an American businesswoman who was the first woman to own a seat on the New York Stock Exchange (NYSE), and the first woman to head one of the NYSE's member firms. She joined the 1,365 male members of the exchange on December 28, 1967. Siebert is sometimes known as the \"first woman of finance\", despite being preceded in owning a brokerage by Victoria Woodhull."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1964,
   "text": "Vietnam War: Viet Cong regiments penetrated the eastern perimeters of the village of Bình Giã, beginning the Battle of Binh Gia.",
   "context": [
    "The Vietnam War was an armed conflict in Vietnam, Laos, and Cambodia fought between North Vietnam and South Vietnam and their allies. North Vietnam was supported by China and the Soviet Union, while South Vietnam was supported by the United States and other anti-communist nations. The second of the Indochina wars, the Vietnam War was a postcolonial war of national liberation, a theater in the Cold War, and a civil war, with civil warfare a defining feature from the outset. Direct US military involvement escalated from 1965, peaked in 1969, and subsequently declined until the complete withdrawal of US forces in 1973. The fighting spilled into the Laotian and Cambodian civil wars, which ended with all three countries becoming communist in 1975."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1943,
   "text": "World War II: After eight days of brutal house-to-house fighting, the 1st Canadian Infantry Division captured the Italian town of Ortona (pictured).",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1926,
   "text": "Niamey was selected as the capital of the Colony of Niger, replacing Zinder.",
   "context": [
    "Niamey is the capital and largest city of Niger. It is in the western part of the country, surrounded by the Tillabéri Region. Niamey lies on the Niger River, primarily situated on the river's left bank. The capital of Niger since the colonial era, Niamey is an ethnically diverse city and the country's main economic centre."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1925,
   "text": "The Tokyo Grand Sumo Association became the All Japan Sumo Association at the instigation of Prince-Regent Hirohito, laying the foundations for the world's sole professional sumo association.",
   "context": [
    "The Japan Sumo Association , officially the Public Interest Incorporated Foundation Japan Sumo Association  ; sometimes abbreviated JSA or NSK, and more usually called Sumo Kyōkai, is the governing body that operates and controls professional sumo wrestling, called ōzumō (大相撲), in Japan under the jurisdiction of the Japanese Ministry of Education, Culture, Sports, Science and Technology (MEXT)."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1918,
   "text": "At the general election in Ireland, Constance Markievicz (pictured) was elected to the House of Commons of the United Kingdom as the first female member of Parliament, although she never took her seat.",
   "context": [
    "The Irish component of the 1918 United Kingdom general election took place on 14 December 1918. It was the final United Kingdom general election to be held throughout Ireland, as the next election would happen following Irish independence. It is a key moment in modern Irish history, seeing the overwhelming defeat of the moderate nationalist Irish Parliamentary Party (IPP), which had dominated the Irish political landscape since the 1880s, and a landslide victory for the radical Sinn Féin party. Sinn Féin had never previously stood in a general election, but had won six seats in by-elections in 1917–1918. The party had vowed in its manifesto to establish an independent Irish Republic. In Ulster, however, the Unionist Party was the most successful party."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1916,
   "text": "Up to 1,000 lumber workers initiated a labor strike against the Virginia and Rainy Lake Lumber Company in Minnesota, United States, which lasted over a month.",
   "context": [
    "The 1916–1917 northern Minnesota lumber strike was a labor strike involving several thousand sawmill workers and lumberjacks in the northern part of the U.S. state of Minnesota, primarily along the Mesabi Range. The lumber workers were organized by the Industrial Workers of the World (IWW) and primarily worked for the Virginia and Rainy Lake Lumber Company, whose sawmill plant was located in Virginia, Minnesota. Additional lumberjacks and mill workers from the International Lumber Company were also involved. The strike first began with the Virginia and Rainy Lake mill workers on December 28, 1916, and among the lumberjacks on January 1, 1917. The strike lasted for a little over a month before it was officially called off by the union on February 1, 1917. Though the strike faltered by late January and had resulted in many arrests and the suppression of the IWW's local union in the region, the union claimed a partial victory, as the lumber companies instituted some improvements for the lumberjacks' working conditions."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1908,
   "text": "An earthquake registering 7.1 Mw struck near Messina, which, along with the subsequent tsunami, killed at least 75,000 people in southern Italy.",
   "context": [
    "A devastating earthquake occurred on 28 December 1908 in Sicily and Calabria, southern Italy, with a moment magnitude of 7.1 and a maximum Mercalli intensity of XI (Extreme). The epicentre was in the Strait of Messina which separates Sicily from the Italian mainland. The cities of Messina and Reggio Calabria were nearly destroyed and around 120,000 people died, making it the deadliest earthquake in the history of Europe."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1907,
   "text": "The last confirmed sighting of the now-extinct huia occurred in the Tararua Range on New Zealand's North Island.",
   "context": [
    "The huia is an extinct species of New Zealand wattlebird, endemic to the North Island of New Zealand. The last confirmed sighting of a huia was in 1907, although there was another credible sighting in 1924."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1895,
   "text": "Portuguese conquest of the Gaza Empire: Portuguese cavalry officer Mouzinho de Albuquerque captured and deposed emperor Gungunhana, in what is now Mozambique.",
   "context": [
    "The Portuguese conquest of the Gaza Empire was an armed conflict that took place in 1895 in territory that is now part of Mozambique. It was part of the Portuguese Campaigns of Pacification and Occupation and Joaquim Augusto Mouzinho de Albuquerque distinguished himself by capturing the Vatua emperor, Gungunhana."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1862,
   "text": "American Civil War: Union forces defeated a Confederate cavalry unit in the Van Buren raid, capturing three steamboats, Confederate troops, and various supplies.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1767,
   "text": "Taksin the Great was crowned king of the newly established Thonburi Kingdom at the new capital of Thonburi in present-day Thailand.",
   "context": [
    "Taksin the Great or the King of Thonburi was a Thai general who became the only King of Thonburi that ruled Siam from 1767 to 1782."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1612,
   "text": "Galileo Galilei became the first person to observe the planet Neptune (pictured), although he mistakenly catalogued it as a fixed star.",
   "context": [
    "Galileo di Vincenzo Bonaiuti de' Galilei, commonly referred to as Galileo Galilei or mononymously as Galileo, was an Italian astronomer, physicist, engineer and polymath. He was born in Pisa, then part of the Duchy of Florence. Galileo has been called the father of observational astronomy, classical physics, the scientific method, and modern science."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1065,
   "text": "Westminster Abbey, built by Edward the Confessor as the first Romanesque church in England, was first consecrated.",
   "context": [
    "Westminster Abbey, formally titled the Collegiate Church of Saint Peter at Westminster, is an Anglican church in the City of Westminster, London, England. Since 1066, it has been the location of the coronations of 40 English and British monarchs and a burial site for 18 English, Scottish, and British monarchs. At least 16 royal weddings have taken place at the abbey since 1100."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 893,
   "text": "An earthquake destroyed the city of Dvin, Armenia, resulting in about 30,000 casualties.",
   "context": [
    "The 893 Dvin earthquake occurred on 28 December 893 at around midnight. It had a magnitude of approximately 6 and a maximum intensity of approximately IX (Violent) on the Mercalli intensity scale. It destroyed the city of Dvin in Armenia, causing approximately 30,000 casualties."
   ]
  },
  {
   "ref": "wikipedia#22",
   "year": 484,
   "text": "Alaric II (depicted) succeeded his father Euric as King of the Visigoths.",
   "context": [
    "Alaric II was the King of the Visigoths from 484 until his death. He succeeded his father Euric as King of the Visigoths in Toulouse on 28 December 484; he was the great-grandson of the more famous Alaric I, who sacked Rome in 410. He established his capital at Aire-sur-l'Adour in Aquitaine. His dominions included not only the majority of Hispania but also Gallia Aquitania and the greater part of Gallia Narbonensis."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Kicking the can down the road (לדחוף את הבעיה קדימה)",
  "Total addressable market (שוק פוטנציאלי כולל)",
  "Boil the ocean (לבשל את האוקיינוס)",
  "Kill the golden goose (להרוג את אווזת הזהב)",
  "Deferred revenue (הכנסה נדחית)",
  "Sweetheart deal (עסקת פינוק)",
  "Smoke and mirrors (עשן ומראות)",
  "Carried interest (קארי / דמי ניהול מבוססי תשואה)",
  "Regulatory arbitrage (ארביטראז' רגולטורי)",
  "Shell game (משחק הקונכיות)"
 ]
}
</input>