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
   "year": 2023,
   "text": "A series of mass protests began in Belgrade, Serbia, alleging electoral irregularities in the Serbian parliament and Belgrade city assembly elections.",
   "context": [
    "On 18 December 2023, a series of mass protests began in Belgrade, the capital of Serbia, after the parliamentary and Belgrade City Assembly elections on 17 December. The protests were organised by the opposition Serbia Against Violence (SPN) coalition, the Students Against Violence youth organisation, and the ProGlas initiative."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2017,
   "text": "An Amtrak Cascades passenger train derailed near DuPont, Washington, killing three people and injuring sixty-five others.",
   "context": [
    "The Amtrak Cascades is a passenger train route in the Pacific Northwest, operated by Amtrak in partnership with the U.S. states of Washington and Oregon. It is named after the Cascade mountain range that the route parallels. The 460-mile (740 km) corridor runs from Vancouver, British Columbia, through Seattle, Washington, and Portland, Oregon, to Eugene, Oregon."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1996,
   "text": "The school board of Oakland, California, passed a controversial resolution officially declaring African-American Vernacular English to be a separate language or dialect.",
   "context": [
    "Oakland Unified School District is a public education school district in Oakland, California, United States, serving a total of 44,800 students as of 2024. It operates a total of 50 elementary schools, 17 middle schools (6–8), 17 high schools (9–12), and 8 alternative education programs, which served 34,000 students in 2024, and there are also 24 district-authorized charter schools."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1979,
   "text": "Mohammad Mofatteh, an Iranian philosopher, was assassinated by the Forqan Group.",
   "context": [
    "Mohammad Mofatteh was an Iranian philosopher, theologian, and political activist. He was a Twelver Shia ayatollah and an important figure in the 1979 Iranian revolution, leading religious and anti-monarchist activities at Javid Mosque and Qoba Mosque. Mofatteh was arrested several times by SAVAK for his activities, and performed the 1978 Eid al-Fitr prayer that led to the Black Friday mass shooting."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1969,
   "text": "On Her Majesty's Secret Service, the sixth James Bond film and the only one to star George Lazenby, premiered at the Odeon Luxe Leicester Square in London.",
   "context": [
    "On Her Majesty's Secret Service is a 1969 epic spy film and the sixth in the James Bond series produced by Eon Productions. It is based on the 1963 novel by Ian Fleming, whose title is a derivative of the term \"On Her Majesty's Service\". Following Sean Connery's decision to retire from the role after You Only Live Twice, Eon selected George Lazenby, a model with no prior acting credits, to play the part of James Bond. During filming, Lazenby announced that he would play the role of Bond only once. Connery returned to portray Bond in 1971's Diamonds Are Forever."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1966,
   "text": "Epimetheus (pictured), one of the moons of Saturn, was discovered, but was mistaken for Janus; it took twelve years to determine that they are two distinct objects sharing the same orbit.",
   "context": [
    "Epimetheus is an inner satellite of Saturn. It is named after the titan Epimetheus, the brother of Prometheus and son of Iapetus."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1963,
   "text": "Ghanaian and other African students organized a protest in Moscow's Red Square in response to the alleged murder of medical student Edmund Assare-Addo.",
   "context": [
    "On 18 December 1963, a number of students from Ghana and other African countries organized a protest on Moscow's Red Square in response to the alleged murder of the medical student Edmund Assare-Addo. The number of participants was reported at 500–700, but the Ghanaian physician Edward Na, who participated in the protests, claimed there were at most 150 protesters. The ambassador of Ghana in the Soviet Union, John Banks Elliott, requested militsiya protection of the Ghanaian embassy following the allegations of attacks by the protesters."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1958,
   "text": "The United States launched SCORE (rocket pictured), the world's first communications satellite.",
   "context": [
    "SCORE was the world's first purpose-built communications satellite. Launched on December 18,1958, SCORE provided the first broadcast of a human voice from space. It was also the first successful usage of the Atlas rocket as a launch vehicle, The satellite was popularly dubbed \"The Talking Atlas\" as well as \"Chatterbox\"."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1939,
   "text": "Second World War: The Luftwaffe won a victory over the Royal Air Force in the Battle of the Heligoland Bight, greatly influencing both sides' future aerial warfare strategy.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1932,
   "text": "Playing indoors at Chicago Stadium on a modified American football field, the Chicago Bears defeated the Portsmouth Spartans in the first playoff game of the National Football League.",
   "context": [
    "Chicago Stadium was an indoor arena in Chicago from 1929 to 1995, located at 1800 West Madison Street. When it was built, it was the largest indoor arena in the world with a maximum seating capacity of 26,000. It was the home of the National Hockey League's Chicago Blackhawks and the National Basketball Association's Chicago Bulls. It was used for numerous other sporting events, opening with a championship boxing match in March 1929. In sports, it gained the nickname, the \"Madhouse on Madison,\" and a feature during events was the playing of the largest Barton pipe organ ever built. It also hosted five United States presidential nominating conventions, including for Franklin D. Roosevelt, and for his opponents in 1932 and 1944."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1913,
   "text": "The Jew's Christmas, the first American film to include a rabbi as a character, was released.",
   "context": [
    "The Jew's Christmas is a 1913 silent film. The film was written by Lois Weber, and directed by Weber and her husband Phillips Smalley. The first American film to include a rabbi as a character, it was positively received, and novelized the year after its release. Modern analysts have described the film as encouraging Jewish assimilation and interfaith marriage in Judaism, and as incorporating prejudiced ideas about Jews."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1867,
   "text": "In Angola, New York, the last coach of a Lake Shore Railway train derailed, plunged 40 feet (12 m) down a gully, and caught fire, resulting in approximately 49 deaths.",
   "context": [
    "Angola is a village in the town of Evans in Erie County, New York, United States. Located 2 miles (3 km) east of Lake Erie, the village is 22 miles (35 km) southwest of downtown Buffalo. As of the 2020 census, Angola had a population of 2,046. An unincorporated community known as Angola on the Lake, with a population of 1,675, lies between Angola village and Lake Erie."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1792,
   "text": "Thomas Paine (depicted) was found guilty of seditious libel for the publication of the second part of his book Rights of Man.",
   "context": [
    "Thomas Paine was an English-born American Founding Father, inventor, political philosopher, and statesman. He authored Common Sense (1776) and The American Crisis (1776–1783), two of the most influential pamphlets at the start of the American Revolution, and he helped to inspire the colonial era patriots in 1776 to declare independence from Great Britain. His ideas reflected Enlightenment-era ideals of human rights."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1622,
   "text": "Portuguese forces and their Imbangala allies defeated the Kongo army at the Battle of Mbumbi.",
   "context": [
    "The Imbangala or Mbangala were groups of warriors and marauders, who worked as hired mercenaries in 17th-century Angola, and later founded the Kasanje Kingdom. They served both the Portuguese Empire and its regional enemies at different periods. The Portuguese valued them as partners in the African slave trade because their reputation as fierce warriors who practised cannibalism helped them subjugate rival groups and supply captives to slave traders."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1499,
   "text": "Muslims in Granada began a rebellion against their Castilian rulers in response to forced conversions to Catholicism.",
   "context": [
    "Granada is the capital city of the province of Granada, in the autonomous community of Andalusia, Spain. Granada is located at the foot of the Sierra Nevada mountains, at the confluence of four rivers, the Darro, the Genil, the Monachil and the Beiro. Ascribed to the Vega de Granada comarca, the city sits at an average elevation of 738 m (2,421 ft) above sea level 50 km from the Mediterranean coast, the Costa Tropical. With a population of 233,532 as of 2024, it is the 20th-largest city in Spain and is an important wine growing region. It was the last Muslim stronghold in Islamic Spain."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Cash cow (פרת מזומנים)"
 ]
}
</input>