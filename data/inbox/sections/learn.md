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
   "year": 2014,
   "text": "A hostage crisis in a Lindt chocolate café in Martin Place, Sydney, Australia, ended with police storming the building, killing the perpetrator and one of the hostages.",
   "context": [
    "The Lindt Café siege was a terrorist hostage-taking that occurred on 15–16 December 2014 when a lone gunman, Man Haron Monis, held ten customers and eight employees of a Lindt Chocolate Café hostage in the APA Building in Martin Place, Sydney, Australia."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2012,
   "text": "A woman was gang-raped and fatally assaulted on a bus in Delhi, generating protests across India against inadequate security for women.",
   "context": [
    "The 2012 Delhi gang rape and murder, commonly known as the Nirbhaya case, involved the gang rape and murder of a 22-year-old woman, Jyoti Singh, in a moving bus on 16 December 2012 in Munirka, a neighbourhood in Delhi, India. The assault took place when Jyoti, a physical therapy intern, was beaten, gang raped, and tortured in a private bus in which she was travelling with her friend, Avnindra Pratap Pandey. There were six other men in the bus, including the driver, all of whom raped the woman and beat her friend. She was rushed to Safdarjung Hospital in Delhi for treatment and, as the public outrage mounted, the government had her transferred to Mount Elizabeth Hospital in Singapore eleven days after the assault, where she died from her injuries two days later. The incident generated widespread national and international coverage and was widely condemned, both in India and abroad. Subsequently, public protests against the Government of Delhi and the Government of India for failing to provide adequate security for women took place in New Delhi, where thousands of protesters clashed with security forces. Similar protests took place in major cities throughout the country. Since Indian law does not allow the press to publish a rape victim's name, the victim was widely known as Nirbhaya, meaning \"fearless\", and her struggle and death became a symbol of women's resistance to rape around the world."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2011,
   "text": "Striking oil workers and protesters clashed with police before planned Independence Day celebrations in Zhanaozen, Kazakhstan, leading to at least 14 deaths and dozens of injuries.",
   "context": [
    "The Zhanaozen massacre took place in Kazakhstan's western Mangystau Region over the weekend of 16–17 December 2011. At least 14 protesters were killed by police in the oil town of Zhanaozen as they clashed with police on the country's Independence Day, with unrest spreading to other towns in the oil-rich oblys, or region. According to Amnesty International, the massacre was a stark illustration of the country's poor human rights record under President Nursultan Nazarbayev."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1997,
   "text": "Amid an outbreak of bovine spongiform encephalopathy, the British government banned the sale of beef on the bone for human consumption.",
   "context": [
    "The United Kingdom was afflicted with an outbreak of bovine spongiform encephalopathy, and its human equivalent variant Creutzfeldt–Jakob disease (vCJD), in the 1980s and 1990s. Over four million head of cattle were slaughtered in an effort to contain the outbreak, and 178 people died after contracting vCJD through eating infected beef. A political and public health crisis resulted, and British beef was banned from export to numerous countries around the world, with some bans remaining in place until as late as 2019."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1997,
   "text": "\"Dennō Senshi Porygon\", an episode of the Japanese television series Pokémon, induced epileptic seizures in 685 children.",
   "context": [
    "\"Dennō Senshi Porygon\" is the 38th episode of the Pokémon anime's first season. During its sole broadcast in Japan on December 16, 1997, multiple scenes with flashing lights induced photosensitive epileptic seizures in children across the country. Over 600 people, mostly children, were taken to hospitals; many others experienced milder symptoms that did not necessitate hospitalization. Furthermore, it is estimated that the total number of children who were affected in some way, even if they were not taken to the hospital, reached several thousand. The incident is referred to in Japan as the \"Pokémon Shock\" ."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1938,
   "text": "Adolf Hitler instituted the Cross of Honour of the German Mother, an order of merit for German mothers with at least four children.",
   "context": [
    "Adolf Hitler was an Austrian-born German politician who was dictator of Germany in the Nazi era from 1933 until his suicide in 1945. He rose to power as the leader of the Nazi Party, becoming the chancellor of Germany in 1933 and then taking the title of Führer und Reichskanzler in 1934. Germany's invasion of Poland on 1 September 1939 under his leadership marked the outbreak of World War II. Throughout the ensuing conflict, Hitler was closely involved in the direction of German military operations and was central to the perpetration of the genocide of about six million Jews in the Holocaust as well as the deaths of millions of other victims."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1930,
   "text": "German-American gangster Herman Lamm killed himself during a botched robbery attempt in Clinton, Indiana, to avoid being captured by police.",
   "context": [
    "Herman Karl Lamm, known as Baron Lamm, was a German-American bank robber. A former Prussian Army soldier who emigrated to the United States, Lamm believed a heist required all the planning of a military operation. He pioneered the concepts of \"casing\" a bank and developing escape routes before conducting the robbery. Using a meticulous planning system called \"The Lamm Technique\", he conducted dozens of successful bank robberies from the end of World War I."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1922,
   "text": "Gabriel Narutowicz (pictured), the first president of Poland, was assassinated only five days after having taken office.",
   "context": [
    "Gabriel Józef Narutowicz was a Polish engineer and politician who served as the first president of Poland from 11 December 1922 until his assassination five days after assuming office. He previously served as the minister of public works from 1920 to 1922 and briefly as the minister of foreign affairs in 1922. A non-partisan and an engineer by profession, Narutowicz was the first elected head of state following Poland's regained sovereignty from partitioning powers."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1920,
   "text": "A magnitude-7.9 earthquake struck Haiyuan County, China, killing more than 250,000 people.",
   "context": [
    "The 1920 Haiyuan earthquake occurred in Haiyuan County, Ningxia Province, Republic of China at 19:05:53 (UTC+8) on 16 December 1920. It was also called the 1920 Gansu earthquake because Ningxia was a part of Gansu Province when the earthquake occurred. It caused destruction in the Lijunbu-Haiyuan-Ganyanchi area and was assigned the maximum intensity on the Mercalli intensity scale. Estimates of the death toll range from 258,707 to 273,407, making it one of the deadliest earthquakes in China and disasters in China by death toll."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1918,
   "text": "Vincas Mickevičius-Kapsukas declared the formation of the Lithuanian Soviet Socialist Republic, a puppet state created by Soviet Russia to justify the Lithuanian–Soviet War.",
   "context": [
    "Vincas Mickevičius, known under his pen name Kapsukas, was a Lithuanian communist political activist, publicist, and revolutionary."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1914,
   "text": "First World War: The Imperial German Navy attacked ports in northern England, resulting in hundreds of civilian casualties.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1901,
   "text": "English writer Beatrix Potter (pictured) privately published 250 copies of The Tale of Peter Rabbit after several publishers' rejections.",
   "context": [
    "Helen Beatrix Heelis, usually known as Beatrix Potter, was an English writer, illustrator, natural scientist, and conservationist. She is best known for her children's books featuring animals, such as The Tale of Peter Rabbit, which was her first commercially published work in 1902. Her books, including The Tale of Jemima Puddle Duck and The Tale of Tom Kitten, have sold more than 250 million copies. An entrepreneur, Potter was a pioneer of character merchandising. In 1903, Peter Rabbit was the first fictional character to be made into a patented stuffed toy, making him the oldest licensed character."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1899,
   "text": "Thousand Days' War: Columbian Liberal rebels repelled a Conservative government attack at the Battle of Peralonso.",
   "context": [
    "The Thousand Days' War was a civil war fought in Colombia from 17 October 1899 to 21 November 1902, at first between the Liberal Party and the government led by the National Party, and later – after the Conservative Party had ousted the National Party – between the liberals and the conservative government. Caused by the longstanding ideological tug-of-war of federalism versus centralism between the liberals, conservatives, and nationalists of Colombia following the implementation of the Constitution of 1886 and the political process known as the Regeneración, tensions ran high after the presidential election of 1898, and on 17 October 1899, official insurrection against the national government was announced by members of the Liberal Party in the Department of Santander. Hostilities did not begin until 11 November, when liberal factions attempted to take over the city of Bucaramanga, leading to active warfare. It would end three years later with the signing of the Treaty of Neerlandia and the Treaty of Wisconsin. The war resulted in a Conservative victory, and ensured the continued dominance of the Conservative Party in Colombian politics for another 28 years. Colombia's political structure as a unitary state has not been challenged since."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1893,
   "text": "Czech composer Antonín Dvořák's New World Symphony (audio featured) premiered at Carnegie Hall in New York City.",
   "context": [
    "Antonín Leopold Dvořák was a Czech composer. He frequently employed rhythms and other aspects of the folk music of Moravia and his native Bohemia, following the Romantic era nationalist example of his predecessor Bedřich Smetana. Dvořák's style has been described as \"the fullest recreation of a national idiom with that of the symphonic tradition, absorbing folk influences and finding effective ways of using them\", and Dvořák has been described as \"arguably the most versatile... composer of his time\"."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1850,
   "text": "Settlers of the Canterbury Association aboard Randolph and Charlotte Jane arrived to establish a colony at Christchurch, New Zealand.",
   "context": [
    "The Canterbury Association was formed in 1848 in England by members of parliament, peers, and Anglican church leaders, to establish a colony in New Zealand. The settlement was to be called Canterbury, with its capital to be known as Christchurch. Organised emigration started in 1850 and the colony was established on the South Island. The First Four Ships took out approximately 750 settlers. The Association was not a financial success for the founding members and the organisation was wound up in 1855."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1811,
   "text": "The first two in a series of four severe earthquakes struck the Midwestern United States and made the Mississippi River appear to run backward.",
   "context": [
    "The 1811–1812 New Madrid earthquakes were a series of intense intraplate earthquakes beginning with an initial earthquake of moment magnitude 7.2–8.2 on December 16, 1811, followed by a moment magnitude 7.4 aftershock on the same day. Two additional earthquakes of similar magnitude followed in January and February 1812. They remain the most powerful earthquakes to hit the contiguous United States east of the Rocky Mountains in recorded history. The earthquakes, as well as the seismic zone of their occurrence, were named for the Mississippi River town of New Madrid, then part of the Louisiana Territory and now within the U.S. state of Missouri."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1761,
   "text": "Seven Years' War: After a four-month siege, Russian forces captured Kolberg, the last major Prussian port on the Baltic Sea.",
   "context": [
    "The Seven Years' War, 1756 to 1763, was a global conflict fought by numerous great powers, primarily in Europe, with significant subsidiary campaigns in North America and the Indian subcontinent. The primary warring states were Great Britain and Prussia fighting against France and Austria, with other countries joining these coalitions: Portugal, Spain, Sweden, and Russia, plus Saxony and many other minor states of the Holy Roman Empire. Related conflicts include the Third Silesian War, French and Indian War, Third Carnatic War, Anglo-Spanish War (1762–1763), and Spanish–Portuguese War."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1740,
   "text": "Prussian forces, led by Frederick the Great, moved into the Habsburg region of Silesia, starting the First Silesian War.",
   "context": [
    "Frederick II was the monarch of Prussia from 1740 until his death in 1786. He was the last Hohenzollern monarch titled King in Prussia, declaring himself King of Prussia after annexing Royal Prussia from the Polish–Lithuanian Commonwealth in 1772. His most significant accomplishments include military successes in the Silesian wars, reorganisation of the Prussian Army, the First Partition of Poland, and patronage of the arts and the Enlightenment. Prussia greatly increased its territories and became a major military power in Europe under his rule. He became known as Frederick the Great and was nicknamed \"Old Fritz\"."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1707,
   "text": "The last recorded eruption of Japan's Mount Fuji released some 800 million m3 (28 billion cu ft) of volcanic ash.",
   "context": [
    "The Hōei eruption  of Mount Fuji started on December 16, 1707 and ended on February 24, 1708. It was the last confirmed eruption of Mount Fuji, with three unconfirmed eruptions reported from 1708 to 1854. The eruption took place during the reign of Emperor Higashiyama and the Shogun was Tokugawa Tsunayoshi. It is well known for the immense ash-fall it produced over eastern Japan and subsequent landslides and starvation across the country. Hokusai's One Hundred Views of Mount Fuji includes an image of the small crater at a secondary eruption site on the southwestern slope. The area where the eruption occurred is called Mount Hōei because it occurred in the fourth year of the Hōei era. Today, the crater of the main eruption can be visited from the Fujinomiya or Gotemba Trails on Mount Fuji."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1689,
   "text": "The Parliament of England enacted the Bill of Rights, setting out basic civil rights and later influencing other documents such as the U.S. Bill of Rights and the Universal Declaration of Human Rights.",
   "context": [
    "The Parliament of England was the legislature of the Kingdom of England from the 13th century until 1707 when it was replaced by the Parliament of Great Britain as a result of the Treaty of Union 1707 which merged the parliament with the Parliament of Scotland. Parliament evolved from the great council of bishops and peers that advised the English monarch. Great councils were first called Parliaments during the reign of Henry III. By this time, the king required Parliament's consent to levy taxation."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1653,
   "text": "Oliver Cromwell became Lord Protector of the Commonwealth of England.",
   "context": [
    "Oliver Cromwell was an English statesman and soldier, widely regarded as one of the most important figures in British history. He came to prominence during the Wars of the Three Kingdoms, initially as a senior commander in the Parliamentarian army and later as a republican politician. A leading advocate of the execution of Charles I in January 1649, which led to the establishment of the Commonwealth of England, Cromwell ruled as Lord Protector from December 1653 until his death in September 1658."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 1598,
   "text": "Led by Admiral Yi Sun-sin, the Korean navy were victorious at Battle of Noryang, ending the Japanese invasions of Korea.",
   "context": [
    "Yi Sun-sin was a Korean admiral and military general known for his victories against the Japanese navy during the Imjin War in the Joseon period. Yi's courtesy name was Yŏhae (여해), and he was posthumously honored with the title Lord of Loyal Valor."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Betting the farm (להמר על הכל)"
 ]
}
</input>