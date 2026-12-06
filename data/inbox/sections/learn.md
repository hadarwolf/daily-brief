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
   "year": 2017,
   "text": "Under President Donald Trump, the United States government officially recognized Jerusalem as the capital of Israel.",
   "context": [
    "Donald John Trump is an American politician, media personality, and businessman who is the 47th president of the United States. A member of the Republican Party, he served as the 45th president from 2017 to 2021."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1999,
   "text": "The Recording Industry Association of America filed a lawsuit against the peer-to-peer file sharing network Napster, alleging that the service facilitated widespread copyright infringement.",
   "context": [
    "The Recording Industry Association of America (RIAA) is a trade organization representing the United States recording industry. Its members include major record labels and distributors, which the RIAA states \"create, manufacture, and/or distribute approximately 85 percent of all legally sold recorded music in the United States\". The RIAA is headquartered in Washington, D.C."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1992,
   "text": "The Babri Masjid in Ayodhya, India, was demolished by Hindu Kar Sevaks, who believed that it was built on the birthplace of Rama.",
   "context": [
    "The Babri Masjid was a mosque located in Ayodhya, in the state of Uttar Pradesh, India. According to the mosque's inscriptions, it was built in 935 AH (1528/1529 CE) by Mir Baqi, a commander of the Mughal emperor Babur. The mosque was attacked and demolished by a Hindu nationalist mob in 1992, which ignited communal violence across the Indian subcontinent."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1990,
   "text": "An Italian Air Force military jet, abandoned by its pilot after an on-board fire, crashed into a high school near Bologna, killing 12 students and injuring 88 other people.",
   "context": [
    "The Italian Air Force is the air force of the Italian Republic. The Italian Air Force was founded as an independent service arm on 28 March 1923 by King Victor Emmanuel III as the Regia Aeronautica. After World War II, when Italy became a republic following a referendum, the Regia Aeronautica was given its current name. Since its formation, the service has held a prominent role in modern Italian military history. The acrobatic display team is the Frecce Tricolori."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1989,
   "text": "25-year-old Marc Lépine, claiming to be \"fighting feminism\", killed fourteen women before committing suicide at the École Polytechnique in Montreal, Canada.",
   "context": [
    "Marc Lépine was a Canadian mass murderer who perpetrated the École Polytechnique massacre, where he murdered 14 women and wounded another 10 women and four men at École Polytechnique de Montréal, on December 6, 1989."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1988,
   "text": "Self-government was granted to the Australian Capital Territory.",
   "context": [
    "The history of the Australian Capital Territory (ACT) as a separate administrative division began in 1911, when the land that would comprise the Territory was transferred from New South Wales to the Australian federal government. The territory contains Australia's capital city Canberra and various smaller settlements. Until 1989, it also administered the Jervis Bay Territory, a small coastal region."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1982,
   "text": "The Irish National Liberation Army exploded a time bomb in Ballykelly, Northern Ireland, killing eleven British Army soldiers and six civilians.",
   "context": [
    "The Irish National Liberation Army is an Irish republican socialist paramilitary group formed on 8 December 1974, during the 30-year period of conflict known as \"the Troubles\". The group seeks to remove Northern Ireland from the United Kingdom and create a socialist republic encompassing all of Ireland. With membership estimated at 80–100 at their peak, it is the paramilitary wing of the Irish Republican Socialist Party (IRSP)."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1975,
   "text": "Four members of the Provisional Irish Republican Army took two people hostage in a house on Balcombe Street in London, surrendering six days later.",
   "context": [
    "The Provisional Irish Republican Army, officially known as the Irish Republican Army and informally known as the Provos, was an Irish republican paramilitary force that sought to end British rule in Northern Ireland, facilitate Irish reunification and bring about an independent socialist republic, which would encompass all of Ireland. It was the most active republican paramilitary group during the Troubles. It argued that the all-island Irish Republic continued to exist, and it saw itself as that state's army, the sole legitimate successor to the original IRA from the Irish War of Independence. It was designated a terrorist organisation in the United Kingdom and an unlawful organisation in the Republic of Ireland, both of whose authority it rejected."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1967,
   "text": "American physician Adrian Kantrowitz and his team performed the world's first pediatric heart transplant at Maimonides Medical Center in New York City.",
   "context": [
    "Adrian Kantrowitz was an American cardiac surgeon whose team performed the world's second heart transplant attempt at Maimonides Medical Center in Brooklyn, New York on December 6, 1967. The infant lived for only six hours. At a press conference afterwards, Kantrowitz emphasized that he considered the operation to have been a failure."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1957,
   "text": "The first U.S. attempt to launch a satellite failed with an explosion on the launch pad at Cape Canaveral.",
   "context": [
    "Vanguard TV-3, was the first attempt of the United States to launch a satellite into orbit around the Earth, after the successful Soviet launches of Sputnik 1 and Sputnik 2. Vanguard TV-3 was a small satellite designed to test the launch capabilities of the three-stage Vanguard and study the effects of the environment on a satellite and its systems in Earth orbit. It was also to be used to obtain geodetic measurements through orbit analysis. Solar cells on Vanguard TV-3 were manufactured by Bell Laboratories."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1956,
   "text": "At the Melbourne Olympics, 14-year-old swimmer Sandra Morgan became the youngest Australian to win an Olympic gold medal.",
   "context": [
    "The 1956 Summer Olympics, officially the Games of the XVI Olympiad and officially branded as Melbourne 1956, were an international multi-sport event held in Melbourne, Victoria, Australia, from 22 November to 8 December 1956, with the exception of the equestrian events, which were held in Stockholm, Sweden, in June 1956. The Soviet Union won the most gold and overall medals at these Games."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1956,
   "text": "In what became known as the Blood in the Water match at the Melbourne Olympics, the Hungarian water polo team defeated the Soviet Union 4–0 against the background of the Hungarian Revolution.",
   "context": [
    "\n\nThe \"Blood in the Water\" match was a water polo match between Hungary and the USSR at the 1956 Melbourne Olympics. The semi-final match took place on 6 December 1956 against the background of the recent Hungarian Revolution, and saw Hungary defeat the USSR 4–0. The name was coined after Hungarian player Ervin Zádor emerged during the last two minutes with blood pouring from above his eye after being punched by Soviet player Valentin Prokopov."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1942,
   "text": "The Holocaust: Members of the German Ordnungspolizei massacred 31 people in Stary Ciepielów and Rekówka within occupied Poland for helping Jews.",
   "context": [
    "The Holocaust, known in Hebrew as the Shoah, was the genocide of European Jews during World War II. From 1941 to 1945, Nazi Germany and its collaborators systematically murdered around six million Jews across German-occupied Europe, approximately two-thirds of Europe's Jewish population. The murders were committed primarily through mass shootings across Eastern Europe and poison gas chambers in extermination camps, chiefly Auschwitz-Birkenau, Treblinka, Belzec, Sobibor, Chełmno and Majdanek death camps in occupied Poland. Concurrent Nazi persecutions killed millions of other non-Jewish civilians and prisoners of war (POWs); the term Holocaust is sometimes used to include the murder and persecution of non-Jewish groups, such as the Romani and Soviet POWs."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1941,
   "text": "The British Secret Intelligence Service established a facility known as Camp X (pictured) in Ontario, Canada, to train covert agents in clandestine operations.",
   "context": [
    "The Secret Intelligence Service (SIS), commonly known as MI6, is the foreign intelligence service of the United Kingdom, tasked mainly with the covert overseas collection and analysis of human intelligence on foreign nationals in support of its Five Eyes partners. SIS is one of the British intelligence agencies and the chief of the Secret Intelligence Service is directly accountable to the foreign secretary."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1933,
   "text": "In United States v. One Book Called Ulysses  Judge John M. Woolsey ruled that James Joyce's novel Ulysses was not obscene, allowing it to be imported into the United States.",
   "context": [
    "\n\n\nUnited States v. One Book Called Ulysses, 5 F. Supp. 182, affirmed in United States v. One Book Entitled Ulysses by James Joyce , 72 F. 705 (1934) is a landmark decision of the United States District Court for the Southern District of New York in a case dealing with freedom of expression. At issue was whether James Joyce's 1922 novel Ulysses was obscene. In deciding it was not, District Court Judge John Munro Woolsey opened the door to importation and publication of serious works of literature that used coarse language or involved sexual subjects."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1917,
   "text": "A ship carrying TNT and picric acid in Halifax Harbour, Canada, caught fire after a collision and caused one of the largest accidental explosions in history (pictured).",
   "context": [
    "Trinitrotoluene, more commonly known as TNT, is a chemical compound with the formula C6H2(NO2)3CH3. TNT is occasionally used as a reagent in chemical synthesis, but it is best known as an explosive material with convenient handling properties. The explosive yield of TNT is a standard comparative convention of bombs and asteroid impacts. In chemistry, TNT is used to generate charge transfer salts. TNT has contaminated ecosystems, and been found in fish."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1917,
   "text": "World War I: USS Jacob Jones became the first American destroyer to be sunk by enemy action when it was torpedoed by German submarine SM U-53.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1912,
   "text": "The Nefertiti Bust, listed among the \"Top 10 Plundered Artifacts\" by Time, was found in Amarna, Egypt, before being taken to Germany.",
   "context": [
    "The Nefertiti Bust is a painted stucco-coated limestone bust of Nefertiti, the Great Royal Wife of Egyptian pharaoh Akhenaten. It is on display in the Neues Museum of Berlin."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1907,
   "text": "A mine explosion in Monongah, West Virginia, killed 362 people and led to the establishment of the United States Bureau of Mines.",
   "context": [
    "The Monongah mining disaster was a coal mine explosion on December 6, 1907, at Fairmont Coal Company's Nos. 6 and 8 mines in Monongah, West Virginia, which killed 362 miners. It has been described as \"the worst mining disaster in American history\" and was one of the contributing events that led to the creation of the United States Bureau of Mines."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1904,
   "text": "President Theodore Roosevelt announced the Roosevelt Corollary to the Monroe Doctrine, justifying the exercise of \"international police power\" by the U.S. in the Western Hemisphere.",
   "context": [
    "Theodore Roosevelt Jr. was the 26th president of the United States, serving from 1901 to 1909. A member of the Republican Party and the 25th vice president, he assumed the presidency after President William McKinley was assassinated. Roosevelt was the youngest person to be president, at 42 years old."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1865,
   "text": "Slavery in the United States was officially abolished with the ratification of the Thirteenth Amendment to the U.S. Constitution.",
   "context": [
    "The legal institution of chattel slavery, comprising the enslavement primarily of Africans and African Americans, was prevalent in the United States from its founding in 1776 until 1865, predominantly in the South. Slavery was found throughout European colonization in the Americas. From 1526, during the early colonial period, it was practiced in what became Britain's colonies, including the Thirteen Colonies that formed the United States. Under the law, children were born into slavery, and an enslaved person was treated as property that could be bought, sold, or given away. Slavery persisted in about half of the U.S. states until its abolition after the civil war between the North and the South in 1865. Issues involving slavery seeped into every aspect of national politics, economics, and social customs. In the decades after Reconstruction ended in 1877, many of slavery's economic and social functions continued through segregation, sharecropping, and convict leasing. Involuntary servitude as a punishment for crime remains legal."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 1846,
   "text": "Mexican–American War: American and Mexican forces clashed at the Battle of San Pasqual, a series of skirmishes near San Diego, California.",
   "context": [
    "The Mexican–American War, also known in the United States as the Mexican War and in Mexico as the United States intervention in Mexico, was an invasion of Mexico by the United States. It followed the 1845 American annexation of Texas, which Mexico still considered its territory because it refused to recognize the Treaties of Velasco, signed by then-general Antonio López de Santa Anna when he was held captive by the Texian Army during the 1836 Texas Revolution. The Republic of Texas was de facto an independent country, but most of its Anglo-American citizens who had moved from the United States to Texas after 1822 wanted to be annexed by the United States."
   ]
  },
  {
   "ref": "wikipedia#22",
   "year": 1803,
   "text": "Haitian Revolution: Nearly all the final French ships in Haiti were captured by the Royal Navy when they attempted to evade the blockade of Saint-Domingue.",
   "context": [
    "The Haitian Revolution, also known as the Haitian War of Independence, was an armed conflict and insurrection by enslaved Black Africans against French colonial rule in Saint-Domingue, now the sovereign state of Haiti. The revolution is one of the only known slave rebellions in human history that led to the founding of a state which was both free from slavery and ruled by former enslaved captives."
   ]
  },
  {
   "ref": "wikipedia#23",
   "year": 1240,
   "text": "After days of bombardment, Mongol invaders under Batu Khan breached the walls of Kiev and sacked the city.",
   "context": [
    "The Mongol Empire invaded and conquered much of the Kievan Rus' in the mid-13th century, sacking numerous cities such as Ryazan, Yaroslavl, Pereyaslavl and Vladimir, including the largest: Kiev and Chernigov. The siege of Kiev in 1240 by the Mongols is generally held to mark the end of the state of Kievan Rus', which had already been undergoing fragmentation. Many other principalities and urban centres in the northwest and southwest escaped complete destruction or suffered little to no damage from the Mongol invasion, including Galicia–Volhynia, Pskov, Smolensk, Polotsk, Vitebsk, and probably Rostov and Uglich."
   ]
  },
  {
   "ref": "wikipedia#24",
   "year": 1060,
   "text": "Béla I (pictured) was crowned King of Hungary in Székesfehérvár.",
   "context": [
    "Béla I the Boxer or the Wisent was King of Hungary from 1060 until his death. He descended from a younger branch of the Árpád dynasty. Béla's baptismal name was Adalbert. He left Hungary in 1031, together with his brothers, Levente and Andrew, after the execution of their father, Vazul. Béla settled in Poland and married Richeza, daughter of Polish king Mieszko II Lambert."
   ]
  },
  {
   "ref": "wikipedia#25",
   "year": 963,
   "text": "Leo VIII was ordained a bishop, claiming the Holy See as an antipope supported by Otto the Great.",
   "context": [
    "Pope Leo VIII was a Roman prelate who claimed the Holy See from 963 until 964 in opposition to John XII and Benedict V and again from 23 June 964 to his death. Today, he is considered by the Catholic Church to have been an antipope during the first period and the legitimate pope during the second. An appointee of Holy Roman Emperor Otto I, Leo VIII's pontificate occurred after the period known as the saeculum obscurum."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Throwing the baby out with the bathwater (לשפוך את התינוק עם המים)"
 ]
}
</input>