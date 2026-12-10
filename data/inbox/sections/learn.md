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
   "year": 2021,
   "text": "A tornado struck an Amazon warehouse in Edwardsville, Illinois, US, during a period of increased holiday demand, killing six sheltering workers.",
   "context": [
    "On the evening of December 10, 2021, the Amazon Logistics DLI4 delivery facility in Edwardsville, Illinois collapsed after being struck by an EF3 tornado, killing 6 workers in the facility and injuring 4. The building was constructed with a storm shelter, but its location was not properly communicated to workers, and workers sheltering in a different part of the building were killed in the collapse."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1993,
   "text": "The video game Doom, later considered the \"father\" of the first-person shooter genre, is released.",
   "context": [
    "Doom is a 1993 first-person shooter game developed and published by id Software for MS-DOS. It is the first installment in the Doom franchise. The player assumes the role of a space marine, later unofficially referred to as Doomguy, fighting through hordes of undead humans and invading demons. The game begins on the moons of Mars and finishes in hell, with the player traversing each level to find its exit or defeat its final boss. It is an early example of 3D graphics in video games, and has enemies and objects as 2D images, a technique sometimes referred to as 2.5D graphics."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1992,
   "text": "Sheikh Zayed bin Sultan Al Nahyan establishes the Marriage Fund in the United Arab Emirates in response to rising wedding prices.",
   "context": [
    "Sheikh Zayed bin Sultan Al Nahyan was an Emirati politician, philanthropist, and the founding father of the United Arab Emirates. Zayed served as the governor of Eastern Region from 1946 until he became the ruler of Abu Dhabi in 1966, and served as the first president of the United Arab Emirates from its independence on 2 December 1971 until his death in 2004. He is referred in the United Arab Emirates as the Father of the Nation for being the principal driving force behind the unification of the United Arab Emirates."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1989,
   "text": "At the first open pro-democracy demonstration in Mongolia, journalist Tsakhiagiin Elbegdorj announced the formation of the Mongolian Democratic Union, which would be instrumental in ending communist rule four months later.",
   "context": [
    "Tsakhiagiin Elbegdorj, known internationally as Elbegdorj Tsakhia, is a Mongolian politician and journalist who served as the president of Mongolia from 2009 to 2017. He previously served as prime minister in 1998 and again from 2004 to 2006."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1983,
   "text": "Raúl Alfonsín (pictured) became the first democratically elected president of Argentina to take office after more than seven years of military dictatorship.",
   "context": [
    "Raúl Ricardo Alfonsín was an Argentine lawyer and statesman who served as president of Argentina from 10 December 1983 to 8 July 1989. He was the first democratically elected president after the National Reorganization Process. Ideologically, he identified as a radical and a social democrat, serving as the leader of the Radical Civic Union from 1983 to 1991, 1993 to 1995, 1999 to 2001. His political approach was known as \"Alfonsinism\"."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1970,
   "text": "Around the northern Thai village of Mae Salong, remnants of Chinese anti-communist forces now fighting on behalf of the Thai government launched a five-year campaign against local communist insurgents.",
   "context": [
    "Mae Salong, officially known as Santikhiri, is a village in the Thai highlands on Doi Mae Salong mountain of the Daen Lao Range, in Mae Fa Luang District, Chiang Rai Province, the northernmost province of Thailand. The area has an alpine-like landscape and climate, and is known for its hill tribe villages, tea plantations, and cherry blossoms."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1967,
   "text": "Soul and blues singer, Otis Redding, along with members of his back-up group, The Bar-Kays, are killed when their helicopter crashes in Lake Monona in Madison, Wisconsin.",
   "context": [
    "Otis Ray Redding Jr. was an American singer and songwriter. He is regarded as one of the greatest singers in the history of American popular music and an influential artist in soul music and rhythm and blues. Nicknamed the \"King of Soul\", Redding's style of singing drew inspiration from the gospel music that preceded the genre. His vocal style influenced many other soul artists of the 1960s."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1942,
   "text": "Edward Raczyński of the Polish government-in-exile issued a note that was the first official report on the Holocaust.",
   "context": [
    "Count Edward Bernard Raczyński was a Polish diplomat, writer, and politician who served as President of Poland-in-exile."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1941,
   "text": "Second World War: The Royal Navy capital ships HMS Prince of Wales and HMS Repulse were sunk by Imperial Japanese Navy torpedo bombers east of Malaya.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1936,
   "text": "Edward VIII, desiring to marry the American socialite Wallis Simpson against widespread British opposition, signed the instrument of abdication to renounce the throne in favour of his brother George VI.",
   "context": [
    "Edward VIII, later known as the Duke of Windsor, was King of the United Kingdom and the British Dominions, and Emperor of India, from 20 January 1936 until his abdication in December of the same year."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1932,
   "text": "The conclusion of the Emu War, after the Australian Government ordered the withdrawal of all Australian forces from the conflict.",
   "context": [
    "The Emu War was a nuisance wildlife management operation undertaken by the Australian Army in late 1932."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1911,
   "text": "Calbraith Perry Rodgers completed the first transcontinental flight across the United States.",
   "context": [
    "Calbraith Perry Rodgers Jr. was an American aviation pioneer. He made the first transcontinental airplane flight across the U.S. from September 17, 1911, to November 5, 1911, with dozens of stops, both intentional and accidental. The feat made him a national celebrity, but he was killed in a crash a few months later at an exhibition in California."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1907,
   "text": "During the Brown Dog affair, protesters marched through London and clashed with police officers in Trafalgar Square over the existence of a memorial  for animals that had been vivisected.",
   "context": [
    "The Brown Dog affair was a political controversy about vivisection that raged in Britain from 1903 until 1910. It involved the infiltration of University of London medical lectures by Swedish feminists, battles between medical students and the police, police protection for the statue of a dog, a libel trial at the Royal Courts of Justice, and the establishment of a Royal Commission to investigate the use of animals in experiments. The affair became a cause célèbre that divided the country."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1901,
   "text": "On the fifth anniversary of the death of their founder, Swedish chemist and industrialist Alfred Nobel (pictured), the first Nobel Prizes were awarded in Stockholm.",
   "context": [
    "Alfred Bernhard Nobel was a Swedish chemist, inventor, engineer, and businessman. Nobel is known for inventing dynamite, as well as having bequeathed his fortune to establish the Nobel Prizes. He worked on various important contributions and inventions to science, holding 355 patents during his life."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1890,
   "text": "The New York World Building, the then-tallest building in the United States at a height of 110 meters, was completed in New York City.",
   "context": [
    "The New York World Building was a building in the Civic Center of Manhattan in New York City, United States, along Park Row between Frankfort Street and the Brooklyn Bridge. Part of Lower Manhattan's former \"Newspaper Row\", it was designed by George B. Post in the Renaissance Revival style, serving as the headquarters of the New York World after its completion in 1890. The New York World Building was the tallest building in New York City upon completion, becoming the first to overtop Trinity Church, and was by some accounts the world's tallest building at the time of its construction."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1884,
   "text": "Adventures of Huckleberry Finn (Finn depicted) by American author Mark Twain was first published in the United Kingdom and Canada, two months earlier than in the US.",
   "context": [
    "Adventures of Huckleberry Finn is a picaresque novel by American author Mark Twain that was first published in the United Kingdom in December 1884 and in the United States in February 1885. It is commonly named among the Great American Novels, and it is among the first in major American literature to be written throughout in vernacular English, characterized by local color regionalism. Being the direct sequel to The Adventures of Tom Sawyer, it is told in the first person by Huckleberry \"Huck\" Finn, the narrator of two other later Twain novels and a friend of Tom Sawyer."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1861,
   "text": "Militia forces led by Nguyễn Trung Trực, an anti-colonial leader in southern Vietnam, sank the French lorcha L'Esperance.",
   "context": [
    "Nguyễn Trung Trực, born Nguyễn Văn Lịch, was a Vietnamese fisherman who organized and led village militia forces which fought against French colonial forces in the Mekong Delta in southern Vietnam in the 1860s. He was active in Tân An and Rạch Giá from the initial French invasion until he was captured and executed."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1848,
   "text": "Louis-Napoleon Bonaparte won France's first presidential election, and was elected as the first and only president of the French Second Republic.",
   "context": [
    "Napoleon III was the first president of France from 1848 to 1852 and then Emperor of the French from 1852 until his deposition in 1870. He was the first elected president, second emperor, and the last monarch of France. He established the Second French Empire in 1852, which began a period of rapid industrialization and expansion of infrastructure in France and saw the rise of French influence in geopolitics after several decades of instability. As head of state of France for 22 years, he was the longest-reigning French head of state since the end of the Ancien régime."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1768,
   "text": "The first edition of the Encyclopædia Britannica was released in Edinburgh.",
   "context": [
    "The first edition of the Encyclopædia Britannica (1768–1771) was a work of reference published in three volumes in quarto. It was founded by Colin Macfarquhar and Andrew Bell, in Edinburgh, Scotland, and was initially sold unbound in installments over the course of three years. Almost all of the articles were compiled by William Smellie, while Macfarquhar handled printing and Bell the copperplates."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1684,
   "text": "Edmond Halley presented the paper De motu corporum in gyrum, containing Isaac Newton's derivation of Kepler's laws from his theory of gravity, to the Royal Society.",
   "context": [
    "Edmond Halley was an English astronomer, mathematician and physicist. He was the second astronomer royal in Britain, succeeding John Flamsteed in 1720."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1508,
   "text": "The Papal States, France, Aragon and the Holy Roman Empire formed the League of Cambrai, an alliance against the Republic of Venice.",
   "context": [
    "The Papal States, officially the State of the Church, were a conglomeration of territories on the Italian Peninsula under the direct sovereign rule of the pope from 756 to 1870. They were among the major Italian states from the 8th century until the unification of Italy, which took place between 1859 and 1870, culminating in their incorporation into the Kingdom of Italy."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Move the goalposts (להזיז את קווי השער)",
  "Blended rate (שיעור ממוצע משוקלל)",
  "Growing into your valuation (לצמוח לתוך השווי)",
  "When the music stops (כשהמוזיקה נפסקת)",
  "Vesting cliff (צוק הבשלה)",
  "Mark-to-market (הערכה לפי שווי שוק)",
  "Drinking the Kool-Aid (לאמץ נרטיב בעיניים עצומות)",
  "Soft landing (נחיתה רכה)",
  "Base effect (אפקט בסיס)",
  "Kitchen-sinking (לרוקן את כל הבעיות בבת אחת)"
 ]
}
</input>