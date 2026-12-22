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
   "text": "A tsunami, triggered by the partial collapse of Anak Krakatoa, killed 426 people and injured over 14,000 in coastal areas of Indonesia.",
   "context": [
    "The 2018 Sunda Strait tsunami occurred on 22 December 2018 at around 21:38 local time after large parts of the southwestern side of Anak Krakatoa collapsed onto its caldera. The landslide spawned a tsunami wave that struck multiple coastal regions in Banten and Lampung, including the tourist destination of Anyer."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2014,
   "text": "The United States Copyright Office stated that works lacking human authorship, such as a photograph taken by a monkey, could not be registered for copyright in the United States.",
   "context": [
    "The United States Copyright Office (USCO) is a United States federal government agency within the executive branch. The office registers copyright claims, records information about copyright ownership, provides information to the public, and assists Congress and other parts of the government on a wide range of copyright issues. It maintains online records of copyright registration and recorded documents within the copyright catalog, which is used by copyright title researchers who are attempting to clear a chain of title for copyrighted works."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2010,
   "text": "The United States repealed its \"don't ask, don't tell\" policy on gay, lesbian and bisexual people in the military (signing pictured).",
   "context": [
    "The Don't Ask, Don't Tell Repeal Act of 2010 is a landmark United States federal statute enacted in December 2010 that established a process for ending the \"don't ask, don't tell\" (DADT) policy, thus allowing gay, lesbian, and bisexual people to serve openly in the United States Armed Forces. It ended the policy in place since 1993 that allowed them to serve only if they kept their sexual orientation secret and the military did not learn of their sexual orientation, which was controversial."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2008,
   "text": "A dike ruptured at a waste containment area for a coal-fired power plant in Kingston, Tennessee, releasing 1.1 billion gallons (4.2 million m3) of coal fly ash slurry in the largest industrial spill in US history.",
   "context": [
    "The Kingston Fossil Plant Spill was an environmental and industrial disaster that occurred on December 22, 2008, when a dike ruptured at a coal ash pond at the Tennessee Valley Authority's Kingston Fossil Plant in Roane County, Tennessee, releasing 1.2 billion US gallons of coal fly ash slurry. The coal-fired power plant, located across the Clinch River from the city of Kingston, used a series of ponds to store and dewater the fly ash, a byproduct of coal combustion. The spill released a slurry of fly ash and water which traveled across the Emory River and its Swan Pond embayment onto the opposite shore, covering up to 300 acres (1.2 km2) of the surrounding land. The spill damaged multiple homes and flowed into nearby waterways including the Emory River and Clinch River, both tributaries of the Tennessee River. It was the largest industrial spill in United States history."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 2001,
   "text": "Burhanuddin Rabbani of the Northern Alliance handed over power in Afghanistan to the interim government headed by Hamid Karzai.",
   "context": [
    "Burhanuddin Rabbani was an Afghan politician and teacher who served as the sixth president of Afghanistan from 1992 to 1996, and again from November to December 2001."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 2001,
   "text": "British Islamic terrorist Richard Reid unsuccessfully attempted to detonate explosives hidden inside his shoes (pictured) on a transatlantic flight from Paris to Miami.",
   "context": [
    "Islamic terrorism, or Islamic political violence, is a form of religious terrorism, or religion-based political violence or militancy, carried out by fundamentalist militant Islamists and Islamic extremists with the aim of achieving various political or religious objectives, such as jihad and caliphate."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1997,
   "text": "Hussein Farrah Aidid relinquished the disputed title of President of Somalia.",
   "context": [
    "Hussein Mohamed Farrah Aidid is a Somali politician."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1988,
   "text": "Brazilian unionist and environmental activist Chico Mendes was murdered at his home in Xapuri.",
   "context": [
    "A trade union or labor/labour union, often simply referred to as a union, is an organization of workers whose purpose is to maintain or improve the conditions of their employment, such as attaining better wages and benefits, improving working conditions and safety standards, establishing complaint procedures, developing rules governing the status of employees, and protecting and increasing the bargaining power of workers."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1984,
   "text": "While riding a New York City Subway train, Bernhard Goetz shot four African-American youths who had attempted to rob him, sparking a nationwide debate on vigilantism, racism, and the legal limits of self-defense.",
   "context": [
    "The New York City Subway is a rapid transit system in New York City, serving four of the city's five boroughs: Manhattan, Brooklyn, Queens, and the Bronx. It is owned by the government of New York City and leased to the New York City Transit Authority, an affiliate agency of the state-run Metropolitan Transportation Authority (MTA). Opened on October 27, 1904, the New York City Subway is one of the world's oldest public transit systems, and the one with the most stations, with 423 stations in operation."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1948,
   "text": "Chaired by Sjafruddin Prawiranegara, the Emergency Government of the Republic of Indonesia was established to counter Dutch attempts to re-assert colonial control.",
   "context": [
    "Sjafruddin Prawiranegara was an Indonesian statesman and economist. He served in various roles during his career, including as head of government in the Emergency Government of the Republic of Indonesia, as Minister of Finance in several cabinets, and as the first Governor of Bank Indonesia. Sjafruddin later became the prime minister of the Revolutionary Government of the Republic of Indonesia, a shadow government set up in opposition to the country's central government."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1939,
   "text": "Members of the All-India Muslim League observed a \"Day of Deliverance\" to celebrate the resignations of members of the Indian National Congress over the decision to enter the Second World War at the request of the United Kingdom.",
   "context": [
    "The All-India Muslim League was a political party in British India active between 1906 and 1947 that advocated for Muslim interests. The party emerged from the Aligarh Movement and the broader Islamic modernist and communalist traditions, which sought to preserve the distinct social and political identity of Muslims against the more secular policies of the Indian National Congress. In December 1906, following the successful Simla Deputation in October, the All-India Muslim League was founded in the 20th session of the All-India Muhammadan Educational Conference in Dacca. It created and spearheaded the movement for the creation of Pakistan based upon the two-nation theory of the Indian scholar Syed Ahmad Khan."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1937,
   "text": "The Lincoln Tunnel, connecting New York City to Weehawken, New Jersey, opened.",
   "context": [
    "The Lincoln Tunnel is an approximately 1.5-mile-long (2.4 km) tunnel under the Hudson River, connecting Weehawken, New Jersey, to the west with Midtown Manhattan in New York City to the east. It carries New Jersey Route 495 on the New Jersey side and the unsigned New York State Route 495 on the New York side. It was designed by Ole Singstad and named after Abraham Lincoln. The tunnel consists of three vehicular tubes of varying lengths, with two traffic lanes in each tube. The center tube contains reversible lanes, while the northern and southern tubes exclusively carry westbound and eastbound traffic, respectively."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1920,
   "text": "The Congress of Soviets approved the GOELRO plan, the first Soviet plan for national economic recovery and development.",
   "context": [
    "The Congress of Soviets was the supreme governing body of the Russian Soviet Federative Socialist Republic and several other Soviet republics and national autonomies in the Russian SFSR and the Soviet Union from 1917 to 1936 and a somewhat similar Congress of People's Deputies from 1989 to 1991. After the creation of the Soviet Union, the Congress of Soviets of the Soviet Union functioned as its legislative branch until its dissolution in 1936. Its initial full name was the \"Congress of Soviets of Workers', Soldiers' and Peasants' Deputies\". It was also sometimes known as the \"Congress of People's Deputies.\" A similar name also applied in communist-held China in the Republican era."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1885,
   "text": "Itō Hirobumi, a samurai from Chōshū, became the first prime minister of Japan.",
   "context": [
    "Prince Itō Hirobumi was a Japanese statesman who served as the first prime minister of Japan from 1885 to 1888. Itō held office again as prime minister three times between 1892 and 1901. He was also a member of the genrō, a group of senior statesmen who effectively dictated policy for the Empire of Japan during the Meiji era. A key figure in the making of modern Japan, Itō played a central role in the drafting of the 1889 Meiji Constitution as well as the establishment of the National Diet and Japanese cabinet system."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1807,
   "text": "In an effort to avoid engaging in the Napoleonic Wars, the United States Congress passed the Embargo Act, forbidding American ships from engaging in trade with foreign nations.",
   "context": [
    "The Napoleonic Wars (1803–1815) were a global series of conflicts fought by shared European coalitions against the French First Republic (1803–1804) under the First Consul followed by the First French Empire (1804–1815) under the Emperor of the French, Napoleon I. The wars originated in political forces arising from the French Revolution (1789–1799) and French Revolutionary Wars (1792–1802) and produced a period of French domination over continental Europe. The wars are categorised as seven conflicts, five named after the coalitions that fought Napoleon, plus two named for their respective theatres : the War of the Third Coalition, War of the Fourth Coalition, War of the Fifth Coalition, War of the Sixth Coalition, War of the Seventh Coalition, the Peninsular War, and the French invasion of Russia."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 856,
   "text": "An earthquake with an estimated magnitude of 7.9 struck the eastern Alborz mountains in Persia, causing an estimated 200,000 deaths.",
   "context": [
    "The Damghan earthquake or the Qumis earthquake occurred on 22 December 856 in Khorasan province, then in the Abbasid Caliphate. The earthquake had an estimated magnitude of 7.9, and a maximum intensity of X (Extreme) on the Mercalli intensity scale. The meizoseismal area extended for about 350 kilometres (220 mi) along the southern edge of the eastern Alborz mountains of present-day Iran including parts of Tabaristan and Gorgan. The earthquake's epicenter is estimated to be close to the city of Damghan, which was then the capital of the Persian province of Qumis. It caused approximately 200,000 deaths and is listed by the United States Geological Survey as the sixth deadliest earthquake in recorded history. This death toll has been debated."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 401,
   "text": "Pope Innocent I began his papacy, succeeding Anastasius I.",
   "context": [
    "Pope Innocent I was the bishop of Rome from 401 to his death on 12 March 417. From the beginning of his papacy, he was seen as the general arbitrator of ecclesiastical disputes in both the East and the West. He confirmed the prerogatives of the Archbishop of Thessalonica, and issued a decretal on disciplinary matters referred to him by the Bishop of Rouen. He defended the exiled John Chrysostom and consulted with the bishops of Africa concerning the Pelagian controversy, confirming the decisions of the African synods."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Punching above your weight (להילחם מעל המשקל שלך)",
  "Zombie company (חברת זומבי)",
  "Sweat equity (הון יזע)",
  "Burn the boats (לשרוף את הסירות)",
  "Haircut (תספורת)",
  "Death by a thousand cuts (מיתה באלף חתכים)",
  "Playing with house money (לשחק בכסף של הבית)"
 ]
}
</input>