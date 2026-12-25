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
   "year": 2024,
   "text": "After the loss of aircraft systems, Azerbaijan Airlines Flight 8243 crashed near Aktau International Airport while attempting to perform an emergency landing after being hit by a Russian defense missile.",
   "context": [
    "Aircraft systems are those required to operate an aircraft efficiently and safely. Their complexity varies with the type of aircraft."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2016,
   "text": "A Tupolev Tu-154 of the Russian Ministry of Defence crashed into the Black Sea shortly after taking off from Sochi International Airport, killing all 92 people on board.",
   "context": [
    "The Tupolev Tu-154 is a three-engined, medium-range, narrow-body airliner designed in the mid-1960s and manufactured by Tupolev. A workhorse of Soviet and (subsequently) Russian airlines for several decades, it carried half of all passengers flown by Aeroflot and its subsidiaries, remaining the standard domestic-route airliner of Russia and former Soviet states until the mid-2000s. It was exported to 17 non-Russian airlines and used as a head-of-state transport by the air forces of several countries."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2009,
   "text": "Aboard Northwest Airlines Flight 253, Umar Farouk Abdulmutallab attempted to detonate plastic explosives hidden in his underwear.",
   "context": [
    "The attempted bombing of Northwest Airlines Flight 253 occurred on December 25, 2009, aboard an Airbus A330 as it prepared to land at Detroit Metropolitan Airport following a transatlantic flight from Amsterdam. Attributed to the terrorist organization al-Qaeda in the Arabian Peninsula (AQAP), the act was undertaken by 23-year-old Nigerian national Umar Farouk Abdulmutallab using chemical explosives sewn to his underwear. These circumstances, including the date, led to Abdulmutallab being commonly nicknamed either the \"Underwear bomber\" or \"Christmas Day bomber\" by American media outlets. If successful, it could have been the deadliest plane crash in the history of Michigan, surpassing Northwest Airlines Flight 255."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2009,
   "text": "A fire destroyed Longford's 19th-century St Mel's Cathedral, considered the \"flagship cathedral\" of the Irish midlands.",
   "context": [
    "Longford is the county town of County Longford in Ireland. It had a population of 10,952 at the 2022 census. It is the biggest town in the county and about one third of the county's population lives there. Longford lies at the meeting of Ireland's N4 and N5 roads, which means that traffic travelling between Dublin and County Mayo, or north County Roscommon passes around the town. Longford railway station, on the Dublin-Sligo line, is used heavily by commuters."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 2007,
   "text": "A tiger at the San Francisco Zoo escaped from its enclosure and attacked three patrons before it was shot and killed.",
   "context": [
    "The San Francisco Zoo and Gardens is a 100-acre (40 ha) zoo located on the West Side of San Francisco, in the southwestern corner of the city between Lake Merced and the Pacific Ocean along the Great Highway. The zoo's main entrance is to the west, on the ocean side. The SF Zoo is owned by the San Francisco Recreation & Parks Department, and managed by the San Francisco Zoological Society, a non-profit 501(c)(3) organization. under a public-private partnership since 1993, receives $4.2 million annually from the city."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 2000,
   "text": "Russian president Vladimir Putin signed into law a bill officially adopting a new national anthem, with music by Alexander Vasilyevich Alexandrov originally composed for the anthem of the Soviet Union.",
   "context": [
    "Vladimir Vladimirovich Putin is a Russian politician and former intelligence officer who has served as President of Russia since 2012, having previously served from 1999 to 2008. Putin also served as Prime Minister of Russia from 1999 to 2000 and again from 2008 to 2012. He has been described as the de facto leader of Russia since 1999."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1991,
   "text": "In a nationally televised speech, Mikhail Gorbachev resigned as President of the Soviet Union.",
   "context": [
    "Mikhail Sergeyevich Gorbachev was a Soviet and Russian politician who was the last leader of the Soviet Union from 1985 until the country's dissolution in 1991. He served as General Secretary of the Communist Party from 1985, and additionally as head of state from 1988. Ideologically, he initially adhered to Marxism–Leninism, but moved towards social democracy by the 1980s."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1990,
   "text": "British computer programmer Tim Berners-Lee introduced WorldWideWeb, the world's first web browser and WYSIWYG HTML editor.",
   "context": [
    "Sir Timothy John Berners-Lee, also known as TimBL, is an English computer scientist best known as the inventor of the World Wide Web, HTML, the URL system, and HTTP. He is a professorial research fellow at the University of Oxford and a professor emeritus at the Massachusetts Institute of Technology (MIT)."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1989,
   "text": "Romanian Revolution: Communist dictator Nicolae Ceaușescu and his wife Elena were condemned to death on a wide range of charges and executed.",
   "context": [
    "The Romanian Revolution, also known as the Christmas Revolution, was a period of violent civil unrest in the Socialist Republic of Romania during December 1989 as a part of the revolutions of 1989 that occurred in several countries around the world, primarily within the Eastern Bloc. The Romanian revolution started in the city of Timișoara and soon spread throughout the country, ultimately culminating in the drumhead trial and execution of longtime Romanian Communist Party (PCR) General Secretary Nicolae Ceaușescu and his wife Elena, and the end of 42 years of Communist rule in Romania. It was also the last removal of a Marxist–Leninist government in a Warsaw Pact country during the events of 1989, and the only one that violently overthrew a country's leadership and executed its leader; according to estimates, over one thousand people died and thousands more were injured."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1968,
   "text": "Families of striking Dalit workers were massacred by a gang in Kilvenmani, India, allegedly led by their landlords.",
   "context": [
    "Dalit, also called Harijans, is a term used for untouchables and outcasts, who represent the lowest stratum of the castes in the Indian subcontinent. Dalits were excluded from the fourfold varna of the caste hierarchy in Hinduism and were seen as forming a fifth varna, also known by the name of Panchama."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1927,
   "text": "The Việt Nam Quốc Dân Đảng, a revolutionary socialist political party that sought Vietnamese independence from French colonial rule, was formed in Hanoi.",
   "context": [
    "The Việt Nam Quốc Dân Đảng, also known as the Vietnamese Nationalist Party and abbreviated VNQDĐ, was a nationalist and democratic socialist political group that sought independence from French colonial rule in Vietnam during the early 20th century. Its origins lie in a group of young Hanoi-based intellectuals who began publishing revolutionary material in the mid-1920s. In 1927, after the publishing house failed because of French harassment and censorship, the VNQDĐ was formed under the leadership of Nguyễn Thái Học. Modelling itself on the Kuomintang of Nationalist China the VNQDĐ gained a small following among northerners, particularly teachers and intellectuals. The party, which was less successful among peasants and industrial workers, was organised in small clandestine cells."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1914,
   "text": "The Royal Navy armed trawler Night Hawk sank after striking a mine, with the loss of six of her crew.",
   "context": [
    "Night Hawk was an armed trawler of the Royal Navy that served in the First World War. She was built in 1911 as a fishing trawler but was requisitioned by the Navy at the start of the war. While working to clear a minefield laid by the Germans during the raid on Scarborough, Hartlepool and Whitby Night Hawk struck a mine and sank on Christmas Day 1914, with the loss of six of her crew."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1831,
   "text": "Samuel Sharpe, a Baptist preacher, began an unsuccessful eleven-day slave revolt in Jamaica.",
   "context": [
    "Samuel Sharpe, or Sharp, also known as Sam Sharpe, was an enslaved Jamaican who was the leader of the widespread 1831–32 Baptist War slave rebellion in Jamaica."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1809,
   "text": "American physician Ephraim McDowell performed the world's first removal of an ovarian tumor.",
   "context": [
    "Ephraim McDowell was an American medical doctor and pioneer surgeon. The first person to successfully remove an ovarian tumor, he has been called \"the father of ovariotomy\" as well as founding father of abdominal surgery."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1758,
   "text": "Based on predictions by Edmond Halley in 1705, Johann Georg Palitzsch observed a comet that was later named Halley's Comet.",
   "context": [
    "Edmond Halley was an English astronomer, mathematician and physicist. He was the second astronomer royal in Britain, succeeding John Flamsteed in 1720."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1725,
   "text": "J. S. Bach led the first performance of the Christmas cantata Unser Mund sei voll Lachens, BWV 110, making laughter audible in singing.",
   "context": [
    "Johann Sebastian Bach was a German composer and musician of the late Baroque period. He is known for his prolific output across a variety of instruments and forms, including the orchestral Brandenburg Concertos; solo instrumental works such as the Cello Suites and Sonatas and Partitas for Solo Violin; keyboard works such as the Goldberg Variations and The Well-Tempered Clavier; organ works such as the Schübler Chorales and the Toccata and Fugue in D minor; and choral works such as the St Matthew Passion and the Mass in B minor. He is known for his mastery of counterpoint, as heard in The Musical Offering and The Art of Fugue. Felix Mendelssohn precipitated the Bach Revival with a performance of the St Matthew Passion in 1829. Ever since, Bach has been acclaimed as one of the greatest composers in the history of Western music."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1724,
   "text": "Johann Sebastian Bach led the first performance of Gelobet seist du, Jesu Christ, based on the Christmas hymn written by Martin Luther in 1524.",
   "context": [
    "Johann Sebastian Bach was a German composer and musician of the late Baroque period. He is known for his prolific output across a variety of instruments and forms, including the orchestral Brandenburg Concertos; solo instrumental works such as the Cello Suites and Sonatas and Partitas for Solo Violin; keyboard works such as the Goldberg Variations and The Well-Tempered Clavier; organ works such as the Schübler Chorales and the Toccata and Fugue in D minor; and choral works such as the St Matthew Passion and the Mass in B minor. He is known for his mastery of counterpoint, as heard in The Musical Offering and The Art of Fugue. Felix Mendelssohn precipitated the Bach Revival with a performance of the St Matthew Passion in 1829. Ever since, Bach has been acclaimed as one of the greatest composers in the history of Western music."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1100,
   "text": "Baldwin I was crowned the first king of Jerusalem (depicted) in the Church of the Nativity in Bethlehem.",
   "context": [
    "Baldwin I was the first count of Edessa from 1098 to 1100 and king of Jerusalem from 1100 to his death in 1118. He was the youngest son of Count Eustace II of Boulogne and Ida of Lorraine and married a Norman noblewoman, Godehilde of Tosny. He received the County of Verdun in 1096, but he soon joined the crusader army of his brother Godfrey of Bouillon and became one of the most successful commanders of the First Crusade."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1066,
   "text": "Norman Conquest: William the Conqueror (pictured) was crowned King of England at Westminster Abbey, but continued to face rebellions over the following years and was not secure on the throne until after 1072.",
   "context": [
    "The Norman Conquest of England was an 11th-century invasion by an army made up of thousands of Norman, French, Flemish, and Breton troops, all led by the Duke of Normandy, later styled William the Conqueror."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1046,
   "text": "Henry III was crowned Holy Roman Emperor by Pope Clement II.",
   "context": [
    "Henry III, called Heinrich the Pious, was Holy Roman Emperor from 1046 until his death in 1056. A member of the Salian dynasty, he was the eldest son of Conrad II and Gisela of Swabia."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 800,
   "text": "In Rome's St. Peter's Basilica, Frankish King Charlemagne was crowned Imperator Augustus by Pope Leo III} as a rival of the Byzantine Emperor in Constantinople.",
   "context": [
    "Rome is the capital and largest city of Italy. It is also the administrative centre of the Lazio region and of the Metropolitan City of Rome. A special municipality named Roma Capitale with a population of 2.7 million in an area of 1,287.36 km2 (497.1 mi2), Rome is the third most populous city in the European Union by population within city limits. The Metropolitan City of Rome Capital, with a population of 4.2 million, is the most populous metropolitan city in Italy. Its metropolitan area is the third-most populous within Italy. Rome is located in the central-western portion of the Italian Peninsula, within Lazio (Latium), along the shores of the Tiber Valley. Vatican City—the smallest country in the world and headquarters of the worldwide Catholic Church under the governance of the Holy See—is an independent country within Rome's municipal boundaries, the only existing example of a country within a city. Rome is often referred to as the \"City of Seven Hills\" due to its geography, and also as the \"Eternal City\". Rome is generally considered to be one of the cradles of Western civilization and Western Christian culture."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 36,
   "text": "After the death of Emperor Gongsun Shu of Chengjia, the empire was conquered by the Eastern Han dynasty.",
   "context": [
    "The 30s decade ran from January 1, AD 30, to December 31, AD 39."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Shell game (משחק הקונכיות)",
  "Arm's-length transaction (עסקה בתנאי שוק)",
  "Bear hug (חיבוק דובי)",
  "A rising tide lifts all boats (גאות מרימה את כל הסירות)",
  "Poison pill (גלולת רעל)",
  "War chest (קופת מלחמה)",
  "Herding cats (לרכז חתולים)",
  "Shrinkflation (כיווץ אינפלציוני)",
  "Due diligence (בדיקת נאותות)",
  "Scorched-earth strategy (אסטרטגיית אדמה חרוכה)"
 ]
}
</input>