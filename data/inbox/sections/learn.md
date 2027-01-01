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
   "text": "The NASA space probe New Horizons flew by the trans-Neptunian object Arrokoth, making it the farthest object visited by a spacecraft.",
   "context": [
    "The National Aeronautics and Space Administration is an independent agency of the U.S. federal government responsible for the United States' civil space program, as well as research in aeronautics and space. Headquartered in Washington, D.C., NASA operates ten field centers across the US and is organized into three mission directorates: Human Spaceflight, Research and Technology, and Science. Established in 1958 amid the Space Race, NASA succeeded the National Advisory Committee for Aeronautics (NACA) to give the US space program a distinct civilian orientation focused on peaceful applications. Since then, it has led most American spaceflight programs, including Project Mercury, Project Gemini, the Apollo program, Skylab, the Space Shuttle program, the International Space Station (ISS), and the ongoing multinational Artemis program."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2017,
   "text": "An attack on a nightclub in Istanbul, Turkey, during New Year's celebrations, killed 39 people and injured 79 others.",
   "context": [
    "On 1 January 2017, around 01:18 local time, a terrorist mass shooting, known as the Reina massacre in Turkey, took place in which Uzbekistan-born Abdulkadir Masharipov killed 39 people and wounded 79 others at the Reina nightclub in the Ortaköy neighborhood of Istanbul, Turkey, where hundreds had been celebrating the arrival of the New Year. Masharipov was arrested in Istanbul on 17 January 2017. Islamic State claimed credit for his actions. The first hearing in the trial of Masharipov and 51 accused accomplices was held on 11 December 2017, and the next hearing was held on 26 March 2018."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2011,
   "text": "A suicide bombing took place outside a Coptic Orthodox Church in Alexandria, Egypt, following a New Year service, killing 23 people.",
   "context": [
    "Twenty-three people were killed and another ninety-seven were injured in a bombing attack targeting Coptic Christians in Alexandria, Egypt, on New Year's Day, 1 January 2011. The attack occurred as the Christian worshipers were leaving a church. The attack was the deadliest act of violence against Egypt's Coptic Christians in a decade, since the Kosheh massacre in 2000 left 20 Copts dead. The target of the bombing was the Saints Church, a Coptic church located across the street from the Masjid Sharq El-Madina mosque."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2010,
   "text": "A suicide bomber killed 105 spectators at a volleyball game in the Lakki Marwat District of Pakistan.",
   "context": [
    "The 2010 Lakki Marwat suicide bombing occurred on 1 January 2010, in the village of Shah Hassan Khel, Lakki Marwat District, in the Khyber-Pakhtunkhwa province of Pakistan. At least 105 people died and over 100 were injured, many of them critically, when the suicide bomber blew up his sport utility vehicle filled with explosives in the middle of a crowd that had gathered to watch a volleyball game."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 2005,
   "text": "Jeanna Giese, the first known rabies survivor who did not receive the vaccine, was discharged from Children's Wisconsin.",
   "context": [
    "Jeanna Giese-Frassetto is an American rabies survivor. In 2004, when she was aged 15, she was bitten by a bat. A month later in October, she developed flu-symptoms and her physical state quickly deteriorated. After she was diagnosed with rabies, doctors at Children's Wisconsin used an experimental treatment called the Milwaukee protocol to put her in an induced coma to allow for her body to produce the antibodies needed to fend off the virus. She awoke from her coma a week later and became the first known survivor of rabies who did not take the rabies vaccine."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1998,
   "text": "Argentinian physicist Juan Maldacena published a landmark paper initiating the study of AdS/CFT correspondence, which links string theory and quantum gravity.",
   "context": [
    "Juan Martín Maldacena is an Argentine theoretical physicist and the Carl P. Feinberg Professor in the School of Natural Sciences at the Institute for Advanced Study, Princeton. He has made significant contributions to the foundations of string theory and quantum gravity. His most famous discovery is the AdS/CFT correspondence, a realization of the holographic principle in string theory. He has been described by Leonard Susskind as \"certainly the greatest theoretical physicist of his generation\"."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1995,
   "text": "The World Trade Organization, the international organization designed to supervise and liberalize international trade, came into being, replacing the General Agreement on Tariffs and Trade.",
   "context": [
    "The World Trade Organization (WTO) is an intergovernmental organization that regulates and facilitates international trade. Established on 1 January 1995, pursuant to the 1994 Marrakesh Agreement, it succeeded the General Agreement on Tariffs and Trade (GATT), which was created in 1948. As the world's largest international economic organization, the WTO has 166 members, representing over 98% of global trade and global GDP. It is headquartered in Geneva, Switzerland."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1994,
   "text": "The revolutionary leftist Zapatista Army of National Liberation initiated twelve days of armed conflict in the Mexican state of Chiapas.",
   "context": [
    "Far-left politics are politics further to the left on the political spectrum than the standard political left. The far-left encompasses a wide range of heterogeneous ideologies: broadly anarchism and socialism, including revolutionary socialism, Marxism, communism, and related ideologies. The far-left frequently advocates for anti-capitalism, anti-globalisation, anti-imperialism, environmentalism, and anti-fascism, with most of the far-left aspiring to a classless and/or stateless society."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1978,
   "text": "Air India Flight 855 (aircraft pictured) crashed into the Arabian Sea seconds after take-off, killing all 213 people.",
   "context": [
    "Air India Flight 855 was a scheduled passenger flight from Bombay, India, to Dubai, United Arab Emirates. On New Year's Day 1978, the Boeing 747 operating the flight crashed into the Arabian Sea about 1.9 mi off the coast of Bandra, less than two minutes after take-off, killing all 213 passengers and crew on board. An investigation into the crash determined the most likely probable cause was the captain becoming spatially disoriented and losing control of the aircraft after the failure of one of the flight instruments. It was Air India's deadliest air disaster until it was surpassed nearly 7 and a half years later by the bombing of Flight 182 and was the deadliest airliner accident in Indian history until it was surpassed nearly 19 years later by the 1996 Charkhi Dadri mid-air collision. It is the deadliest air disaster to occur during the New Year's Day of any year."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1965,
   "text": "The People's Democratic Party of Afghanistan, which later helped the country become a republic, was founded.",
   "context": [
    "The People's Democratic Party of Afghanistan (PDPA), known as the Homeland Party after June 1990, was a Marxist–Leninist political party in Afghanistan established on 1 January 1965. Four members of the party won seats in the 1965 Afghan parliamentary election, reduced to two seats in 1969, albeit both before the party was fully legal. For most of its existence, the party was split between the hardline Khalq and moderate Parcham factions, each of which claimed to represent the \"true\" PDPA."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1960,
   "text": "Three men were killed and two wounded in a mass shooting at a public house in Sheffield, England.",
   "context": [
    "On New Year's Day 1960, three men were shot and killed and two wounded in a mass shooting at the East House public house in Sheffield, England. The killer was Mohamed Ismail, a Somali from the colony of British Somaliland. Ismail had earlier expressed a desire to end his life but thought that suicide was not an option due to his religious beliefs. He committed the shooting in the hope that he would be arrested and sentenced to death by a British court."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1957,
   "text": "The revised Thai criminal code came into force, strengthening the law on lèse-majesté in Thailand to include insult and treating it as a crime against national security.",
   "context": [
    "In Thailand, lèse-majesté is a criminal offence under Section 112 of the Thai Criminal Code, which prohibits any act that defames, insults, or threatens the King, the Queen, the heir-apparent, or the Regent. The provision reflects the long-standing doctrine of the monarch's inviolability within Thai political culture. Modern lèse-majesté legislation has existed since 1908, first appearing in the Rattanakosin era's Criminal Code influenced by continental European legal systems. Thailand remains the only constitutional monarchy in the world that has strengthened, rather than liberalized, its lèse-majesté laws following World War II."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1948,
   "text": "British Railways came into existence when the \"Big Four\" railway companies were nationalised.",
   "context": [
    "British Railways, which traded as British Rail after 1965, was the state-owned company responsible for rail transport in Great Britain from its inception in 1948 to its privatisation in the 1990s; the organisation was dissolved in 1997. From its creation until 1952, it was the trade name of the Railway Executive, the subsidiary of the British Transport Commission (BTC) responsible for railway operations; it was then abolished in order for British Railways to fall directly under the BTC. After the Transport Act 1962, it became an independent statutory corporation when the BTC was replaced by a new organisation whose official name was the British Railways Board."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1945,
   "text": "World War II: In retaliation for the massacre of captured Americans by Waffen SS soldiers, U.S. Army personnel killed an estimated 80 Wehrmacht prisoners near Chenogne, Belgium.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1945,
   "text": "Second World War: The Luftwaffe launched Operation Bodenplatte in an attempt to cripple Allied air forces in the Low Countries.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1928,
   "text": "Joseph Stalin's personal secretary, Boris Bazhanov, crossed the Iranian border and defected from the Soviet Union.",
   "context": [
    "Joseph Vissarionovich Stalin was a Soviet politician and revolutionary who led the Soviet Union from the late 1920s until his death in 1953, holding the title of General Secretary of the Communist Party of the Soviet Union from 1922 to 1934, de facto to his death, and serving as the country's premier from 1941 to 1953. Initially part of a collective leadership within a one-party system, he ultimately consolidated personal power to become the country's de facto dictator by the 1930s. Ideologically committed to the Leninist interpretation of Marxism, Stalin helped to formalise these ideas as Marxism–Leninism, while his own policies became known as Stalinism."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1926,
   "text": "Ireland's first broadcaster, 2RN, began broadcasting.",
   "context": [
    "\n\n2RN was the first radio broadcasting station in the Irish Free State. It began broadcasting on 1 January 1926 and continued until 1933, when it was succeeded by Radio Athlone. The station was run by the Irish Post Office, under the Department of Posts and Telegraphs and first transmitted from 1 January 1926 from Little Denmark Street until 1928 when they moved to the GPO. Early broadcasters included Seamus Hughes and Sidney Gifford Czira."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1915,
   "text": "Russia withdraws from its occupation of northwestern Iran, enabling a subsequent Ottoman invasion and massacres of Assyrians and Armenians.",
   "context": [
    "The Sayfo, also known as the Seyfo or the Assyrian genocide, was the mass killing and deportation of Assyrians/Syriac Christians in southeastern Anatolia and Persia's Azerbaijan province by Ottoman forces and some Kurdish tribes during World War I."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1914,
   "text": "The St. Petersburg–Tampa Airboat Line in the U.S. state of Florida became the first scheduled airline using a winged aircraft.",
   "context": [
    "The St. Petersburg–Tampa Airboat Line was the first scheduled airline in the United States using a fixed wing aircraft. The airline provided service between St. Petersburg, Florida and neighboring Tampa across Tampa Bay, a distance of about 23 miles (37 km). It was in service from January to May 1914."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1892,
   "text": "The immigration station on Ellis Island in New York Harbor opened, and would process almost 12 million immigrants to the United States over the course of its existence.",
   "context": [
    "Ellis Island is an island in New York Harbor, within the U.S. states of New Jersey and New York. Owned by the U.S. government, Ellis Island was the busiest immigrant inspection and processing station in the United States. From 1892 to 1954, about 12 million immigrants arriving at the Port of New York and New Jersey were processed there; according to one estimate, two-fifths of Americans may be descended from these immigrants. It has been part of the Statue of Liberty National Monument since 1965 and is accessible to the public only by ferry. The north side of the island is the Ellis Island National Museum of Immigration, while the south side of the island, including the Ellis Island Immigrant Hospital, is open to the public through guided tours."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1818,
   "text": "Frankenstein; or, The Modern Prometheus, a novel by the British author Mary Shelley (pictured), was first published anonymously in London.",
   "context": [
    "Frankenstein; or, The Modern Prometheus is an 1818 Gothic novel written by English author Mary Shelley. It tells the story of Victor Frankenstein, a young scientist who creates a sapient creature from different body parts in an unorthodox scientific experiment. Shelley started writing the story when she was 18 and staying in Bath, and the first edition was published anonymously in London on 1 January 1818, when she was 20. Her name first appeared in a French translation published in Paris in 1821."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 1810,
   "text": "Lachlan Macquarie (pictured) became Governor of New South Wales, eventually playing a major role in the social, economic and architectural development of the colony in Australia.",
   "context": [
    "Major-General Lachlan Macquarie was a British Army officer and colonial administrator from Scotland. Macquarie served as the fifth Governor of New South Wales from 1810 to 1821, and had a leading role in the social, economic, and architectural development of the colony. He is considered by historians to have had a crucial influence on the transition of New South Wales from a penal colony to a free settlement and therefore to have played a major role in the shaping of Australian society in the early nineteenth century."
   ]
  },
  {
   "ref": "wikipedia#22",
   "year": 1808,
   "text": "As a result of the lobbying efforts by the abolitionist movement (emblem pictured), the importation of slaves into the United States was officially banned, although slavery itself remained permitted.",
   "context": [
    "Abolitionism, or the abolitionist movement, is the political movement to end slavery and liberate enslaved individuals around the world. It gained momentum in the western world in the late 18th and 19th centuries."
   ]
  },
  {
   "ref": "wikipedia#23",
   "year": 1801,
   "text": "Italian astronomer Giuseppe Piazzi discovered the dwarf planet Ceres, naming it after the Roman goddess of agriculture and of motherly love.",
   "context": [
    "Giuseppe Piazzi was an Italian Catholic priest of the Theatine order, mathematician, and astronomer. He established an observatory at Palermo, now the Osservatorio Astronomico di Palermo – Giuseppe S. Vaiana. He is perhaps most famous for his discovery of the first asteroid, (1) Ceres."
   ]
  },
  {
   "ref": "wikipedia#24",
   "year": 1800,
   "text": "Quasi-War: An American convoy of four merchant vessels escorted by a schooner was attacked by a squadron of armed barges manned by Haitians.",
   "context": [
    "The Quasi-War, 1798 to 1800, was an undeclared war between the United States and the French First Republic. It was fought almost entirely at sea, primarily in the Caribbean and off the East Coast of the United States, with minor actions in the Indian Ocean and Mediterranean Sea."
   ]
  },
  {
   "ref": "wikipedia#25",
   "year": 1785,
   "text": "The Times began publication in London as The Daily Universal Register.",
   "context": [
    "The Times is a British daily national newspaper based in London. It began in 1785 under the title The Daily Universal Register, adopting its modern name on 1 January 1788. The Times and its sister paper, The Sunday Times, are published by Times Media, since 1981 a subsidiary of News UK, in turn wholly owned by News Corp. The Times and The Sunday Times were founded independently and have had common ownership since 1966. It is considered a newspaper of record in the UK."
   ]
  },
  {
   "ref": "wikipedia#26",
   "year": 1776,
   "text": "American Revolutionary War: The town of Norfolk, Virginia, was burned and destroyed by the combined actions of British and Whig forces.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#27",
   "year": 1773,
   "text": "The hymn \"Amazing Grace\" was probably first used in a prayer meeting in Olney, England, without the music familiar to modern listeners.",
   "context": [
    "A hymn is a type of song, and partially synonymous with devotional song, specifically written for the purpose of adoration or prayer, and typically addressed to a deity or deities, or to a prominent figure or personification. The word hymn derives from Greek ὕμνος (hymnos), which means \"a song of praise\". A writer of hymns is known as a hymnist or hymnodist. The singing or composition of hymns is called hymnody. Collections of hymns are known as hymnals or hymn books. Hymns may or may not include instrumental accompaniment. Polyhymnia is the Greek goddess of hymns."
   ]
  },
  {
   "ref": "wikipedia#28",
   "year": 1739,
   "text": "Bouvet Island in the South Atlantic Ocean, the most remote island in the world, was discovered by French explorer Jean-Baptiste Charles Bouvet de Lozier.",
   "context": [
    "Bouvet Island is an uninhabited subantarctic volcanic island and dependency of Norway. A protected nature reserve situated in the South Atlantic Ocean at the southern end of the Mid-Atlantic Ridge, it is the world's most remote island. Located north of 60°S latitude, Bouvet Island is not part of the southern region covered by the Antarctic Treaty System."
   ]
  },
  {
   "ref": "wikipedia#29",
   "year": 1726,
   "text": "J. S. Bach led the first performance of Herr Gott, dich loben wir, BWV 16, his church cantata for New Year's Day to a libretto by Georg Christian Lehms (pictured).",
   "context": [
    "Johann Sebastian Bach was a German composer and performer of the late Baroque period. He is known for his prolific output across a variety of instruments and forms, including the orchestral Brandenburg Concertos; solo instrumental works such as the Cello Suites and Sonatas and Partitas for Solo Violin; keyboard works such as the Goldberg Variations and The Well-Tempered Clavier; organ works such as the Schübler Chorales and the Toccata and Fugue in D minor; and choral works such as the St Matthew Passion and the Mass in B minor. He is known for his mastery of counterpoint, for example in The Musical Offering and The Art of Fugue. Felix Mendelssohn precipitated the Bach revival with a performance of the St Matthew Passion in 1829. Ever since, Bach has been acclaimed as one of the greatest composers in the history of Western music."
   ]
  },
  {
   "ref": "wikipedia#30",
   "year": 1725,
   "text": "J. S. Bach led the first performance of his chorale cantata Jesu, nun sei gepreiset, BWV 41, which features trumpet fanfares at the start and end.",
   "context": [
    "Johann Sebastian Bach was a German composer and performer of the late Baroque period. He is known for his prolific output across a variety of instruments and forms, including the orchestral Brandenburg Concertos; solo instrumental works such as the Cello Suites and Sonatas and Partitas for Solo Violin; keyboard works such as the Goldberg Variations and The Well-Tempered Clavier; organ works such as the Schübler Chorales and the Toccata and Fugue in D minor; and choral works such as the St Matthew Passion and the Mass in B minor. He is known for his mastery of counterpoint, for example in The Musical Offering and The Art of Fugue. Felix Mendelssohn precipitated the Bach revival with a performance of the St Matthew Passion in 1829. Ever since, Bach has been acclaimed as one of the greatest composers in the history of Western music."
   ]
  },
  {
   "ref": "wikipedia#31",
   "year": 1068,
   "text": "Having been pardoned by Eudokia Makrembolitissa, the regent of the Byzantine Empire, for attempting to usurp the throne, Romanos IV Diogenes married her to become Byzantine emperor.",
   "context": [
    "Eudokia Makrembolitissa was a Byzantine empress by her successive marriages to Constantine X Doukas and Romanos IV Diogenes. She acted as ruler with her two sons in 1067, and resigned her rule by marriage to Romanos IV Diogenes. When he was deposed in 1071 she resumed the rule with her son Michael VII, but was soon forced to resign again."
   ]
  }
 ],
 "recent_words_and_concepts": [
  "Opex (OpEx) (הוצאות תפעול)",
  "Right-sizing (התאמת כוח אדם לצרכים)",
  "In the weeds (שקוע בפרטים הקטנים)",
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
  "Picking up pennies in front of a steamroller (לאסוף אגורות לפני מכבש)"
 ]
}
</input>