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
   "year": 2022,
   "text": "Protests and civil unrest broke out in Kazakhstan over the surging price of liquefied petroleum gas, leading to 238 deaths and thousands of injuries across the country in the ensuing days.",
   "context": [
    "The 2022 Kazakh unrest, also known as January Events, Bloody January, or the January Tragedy, was a series of mass protests and civil unrest that began in Kazakhstan on 2 January 2022 after a sudden sharp increase in liquefied petroleum gas prices following the lifting of a government-enforced price cap on 1 January. The protests began peacefully in the oil-producing city of Zhanaozen and quickly spread to other cities in the country, especially the nation's largest city, Almaty, which saw its demonstrations turn into violent riots, fueled by rising dissatisfaction with the government and widespread poverty. During the week-long violent unrest and crackdowns, 227 people were killed and over 9,900 were arrested, according to Kazakh officials."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2016,
   "text": "Nimr al-Nimr, a prominent Shia cleric in Saudi Arabia, was executed by the Saudi government along with 46 other people.",
   "context": [
    "Ayatollah Sheikh Nimr Baqir al-Nimr, commonly referred to as Sheikh Nimr, was a Saudi Shia sheikh from Al-Awamiyah in Saudi Arabia's Eastern Province. His arrest and execution were widely condemned by various governments and human rights organizations."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2009,
   "text": "Sri Lankan civil war: The Sri Lankan army captured the town of Kilinochchi from the Liberation Tigers of Tamil Eelam, concluding the Battle of Kilinochchi.",
   "context": [
    "The Sri Lankan civil war was fought from 1983 to 2009. Beginning on 23 July 1983, it was an intermittent insurgency against the government by the Liberation Tigers of Tamil Eelam led by Velupillai Prabhakaran. The LTTE fought to create an independent Tamil state called Tamil Eelam in the north-east of the island in response to continuous discrimination and violent persecution against Sri Lankan Tamils by the predominantly Sinhalese government of Sri Lanka."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2004,
   "text": "The Stardust space probe flew by the comet Wild 2 and collected particle samples from its coma, which were later returned to Earth.",
   "context": [
    "Stardust was a 385-kilogram robotic space probe launched by NASA on 7 February 1999. Its primary mission was to collect dust samples from the coma of comet Wild 2, as well as samples of cosmic dust, and return them to Earth for analysis. It was the first sample return mission of its kind. En route to Comet Wild 2, it also flew by and studied the asteroid 5535 Annefrank. The primary mission was successfully completed on 15 January 2006 when the sample return capsule returned to Earth."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1991,
   "text": "Sharon Pratt Dixon was sworn in as the mayor of Washington, D.C., becoming the first African-American woman to hold the position.",
   "context": [
    "Sharon Pratt, formerly Sharon Pratt Dixon and Sharon Pratt Kelly, is an American attorney and politician who was the mayor of the District of Columbia from 1991 to 1995, the first mayor born in the District of Columbia since Richard Wallach who took office in 1861 and the first woman in that position."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1976,
   "text": "An extratropical cyclone began affecting parts of western Europe, resulting in coastal flooding around the southern portions of the North Sea and leading to at least 82 deaths.",
   "context": [
    "The Gale of January 1976, widely known as the \"Capella\" storm in Germany and the Ruisbroek flood in Belgium, was one in a series of extratropical cyclones and storm surges, which occurred over January 1976. The gale of 2–5 January 1976 resulted in severe wind damage across Western Europe and Central Europe, and coastal flooding around the southern North Sea coasts. At the time, this was the most severe storm of the century over the British Isles. The total fatalities reached 82 across Europe, although a figure of 100 is given by the World Meteorological Organization. Of these 24 were reported in Great Britain and 4 in Ireland. Overall losses of US$1.3 billion were incurred, with insured losses standing at US$500 million (1976)."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1967,
   "text": "Ronald Reagan  began his career in government when he was sworn in as the 33rd governor of California.",
   "context": [
    "Ronald Wilson Reagan was an American politician and actor who was the 40th president of the United States from 1981 to 1989. A member of the Republican Party, he became an important figure in the American conservative movement. The period encompassing his presidency is known as the Reagan era."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1963,
   "text": "Vietnam War: The Viet Cong won its first major victory at the Battle of Ấp Bắc.",
   "context": [
    "The Vietnam War was an armed conflict in Vietnam, Laos, and Cambodia fought between North Vietnam and South Vietnam and their allies. North Vietnam was supported by China and the Soviet Union, while South Vietnam was supported by the United States and other anti-communist nations. The second of the Indochina wars, the Vietnam War was a postcolonial war of national liberation, a theater in the Cold War, and a civil war, with civil warfare a defining feature from the outset. Direct US military involvement escalated from 1965, peaked in 1969, and subsequently declined until the complete withdrawal of US forces in 1973. The fighting spilled into the Laotian and Cambodian civil wars, which ended with all three countries becoming communist in 1975."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1959,
   "text": "Luna 1 (replica pictured), the first spacecraft to reach the vicinity of the Moon, was launched by a Vostok rocket from the Baikonur Cosmodrome in the Soviet Union.",
   "context": [
    "Luna 1, also known as Mechta, E-1 No.4 and First Lunar Rover, was the first spacecraft to reach the vicinity of Earth's Moon, the first spacecraft to leave Earth's orbit, and the first to be placed in heliocentric orbit. Luna 1 was launched as part of the Soviet Luna programme in 1959."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1944,
   "text": "World War II: American and Australian forces successfully landed at Saidor in the Territory of New Guinea in an attempt to cut off a Japanese retreat.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1941,
   "text": "Second World War: Llandaff Cathedral (pictured) in Cardiff, Wales, was severely damaged by German bombing during the Cardiff Blitz.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1920,
   "text": "Under the leadership of Attorney General A. Mitchell Palmer (pictured), U.S. Department of Justice agents launched a series of raids against radical leftists and anarchists in more than 30 cities and towns across 23 states.",
   "context": [
    "Alexander Mitchell Palmer was an American attorney and politician who served as the 50th United States attorney general from 1919 to 1921. He is best known for overseeing the Palmer Raids during the Red Scare of 1919–20."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1865,
   "text": "Uruguayan War: Brazilian and Colorado Party forces captured the city of Paysandú from its Uruguayan defenders.",
   "context": [
    "The Uruguayan War was fought between Uruguay's governing Blanco Party and an alliance consisting of the Empire of Brazil and the Uruguayan Colorado Party, covertly supported by Argentina. Since its independence, Uruguay had been ravaged by intermittent struggles between the Colorado and Blanco factions, each attempting to seize and maintain power in turn. The Colorado leader Venancio Flores launched the Liberating Crusade in 1863, an insurrection aimed at toppling Bernardo Berro, who presided over a Colorado–Blanco coalition (fusionist) government. Flores was aided by Argentina, whose president Bartolomé Mitre provided him with supplies, Argentine volunteers and river transport for troops."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1860,
   "text": "The putative discovery of the planet Vulcan was announced at a meeting at the French Academy of Sciences in Paris.",
   "context": [
    "Vulcan was a proposed planet that some pre-20th-century astronomers thought existed in an orbit between Mercury and the Sun. Speculation about, and even purported observations of, intermercurial bodies or planets date back to the beginning of the 17th century."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1777,
   "text": "American Revolutionary War: American forces under the command of George Washington repulsed a British attack at the Battle of the Assunpink Creek near Trenton, New Jersey.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1680,
   "text": "Trunajaya rebellion: Amangkurat II of Mataram of Java and his courtiers stabbed Trunajaya to death a week after the rebel leader surrendered to VOC forces.",
   "context": [
    "The Trunajaya Rebellion or Trunajaya War was a conflict in the 1670s led by the Madurese prince Trunajaya and Makassarese fighters against the Mataram Sultanate and the Dutch East India Company (VOC) in Java."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 533,
   "text": "Mercurius, a Roman priest, was elected Pope John II; he was likely the first pope to adopt a new name upon elevation to the papacy.",
   "context": [
    "Pope John II, born Mercurius, was the Bishop of Rome from 2 January 533 to his death on 8 May 535. As a priest at St. Clement's Basilica, he endowed that church with gifts and commissioned stone carvings for it. Mercurius became the first pope to adopt a new papal name upon his elevation to the office. During his pontificate, John II notably removed Bishop Contumeliosus of Riez from his office, convened a council on the readmission of Arian clergy, and approved an edict of emperor Justinian, promulgating doctrine opposed by his predecessor, Pope Hormisdas."
   ]
  }
 ],
 "recent_words_and_concepts": [
  "Deadweight loss (אובדן משקל מת)",
  "Sticker shock (הלם מחיר)",
  "Pass the buck (להעביר את האחריות הלאה)",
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
  "Kick the tires (לבדוק את הצמיגים)"
 ]
}
</input>