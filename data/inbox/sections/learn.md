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
   "year": 2015,
   "text": "The JAXA space probe Akatsuki  entered into orbit around Venus to study the planet's atmosphere, five years after its first attempt failed.",
   "context": [
    "The Japan Aerospace Exploration Agency (JAXA) is the operator of the Japanese space program and Japan's national aeronautics research agency. It was formed in 2003 through the merger of the Institute of Space and Astronautical Science, the National Aerospace Laboratory of Japan, and the National Space Development Agency of Japan."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2014,
   "text": "The annual furry convention Midwest FurFest was targeted in an unsolved chlorine gas attack.",
   "context": [
    "A furry convention is a formal gathering of members of the furry fandom – people who are interested in the concept of fictional non-human animal characters with human characteristics. These conventions provide a place for fans to meet, exchange ideas, transact business and engage in entertainment and recreation centered on this concept. Originating in California during the mid-1980s, as of 2016 there are over 50 furry conventions worldwide each year."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2011,
   "text": "Iraq War: The last American base in the Al Anbar Governorate was transferred to the Iraqi government, ending the Anbar campaign against insurgents.",
   "context": [
    "The Iraq War, also referred to as the Second Gulf War, was a protracted armed conflict in Iraq from 2003 to 2011. It began in March 2003 with the invasion by a United States–led coalition, which resulted in the overthrow of the Ba'athist government of Saddam Hussein. During the US occupation of Iraq, the conflict persisted as an insurgency that arose against coalition forces and the newly established Iraqi government. US forces were officially withdrawn in 2011. In 2014, the US became re-engaged in Iraq, leading a new coalition under Combined Joint Task Force – Operation Inherent Resolve, as the conflict evolved into the ongoing Islamic State insurgency."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1995,
   "text": "The Galileo spacecraft arrived at Jupiter, a little more than six years after it was launched by Space Shuttle Atlantis during Mission STS-34.",
   "context": [
    "Galileo was an American robotic space probe that studied the planet Jupiter and its moons, as well as the asteroids Gaspra and Ida. Named after the Italian astronomer Galileo Galilei, it consisted of an orbiter and an entry probe. It was delivered into Earth orbit on October 18, 1989, by Space Shuttle Atlantis, during STS-34. Galileo arrived at Jupiter on December 7, 1995, after gravitational assist flybys of Venus and Earth, and became the first spacecraft to orbit an outer planet."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1988,
   "text": "A magnitude-6.8 earthquake struck the Spitak region of Armenia, killing at least 25,000 people.",
   "context": [
    "An earthquake occurred in northern Armenia on 7 December 1988, at 11:41 local time with a surface-wave magnitude of 6.8 and a maximum MSK intensity of X (Devastating). The region is vulnerable to large and destructive earthquakes and is part of a larger active seismic belt that stretches from the Alps to the Himalayas. Activity in the area is associated with tectonic plate boundary interaction and the source of the event was slip on a thrust fault just to the north of Spitak. The complex incident ruptured multiple faults, with a strike-slip event occurring shortly after the initiation of the mainshock. Between 25,000 and 50,000 people were killed and up to 130,000 were injured."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1975,
   "text": "The Indonesian military began a lengthy occupation of East Timor under the pretext of anti-colonialism.",
   "context": [
    "The Indonesian occupation of East Timor began in December 1975 and lasted until October 1999. After centuries of Portuguese colonial rule in East Timor, the 1974 Carnation Revolution in Portugal led to the decolonisation of its former colonies, creating instability in East Timor and leaving its future uncertain. After a small-scale civil war, the pro-independence Fretilin declared victory in the capital city of Dili and declared an independent East Timor on 28 November 1975."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1972,
   "text": "Construction workers found the remains of Martin Bormann near Lehrter Station in Berlin, ending a decades-long search after his conviction in absentia at the Nuremberg trials.",
   "context": [
    "Martin Ludwig Bormann was a German Nazi Party official, head of the Nazi Party Chancellery, and private secretary to Adolf Hitler. Bormann gained immense power by using his position as Hitler's private secretary to control the flow of information and access to Hitler. He used his position to create an extensive bureaucracy and involve himself as much as possible in decision-making."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1943,
   "text": "Article 5 of the Constitution of Lebanon was adopted, establishing the design of the flag of Lebanon.",
   "context": [
    "The Constitution of Lebanon was adopted on 23 May 1926. Initiated during the French Mandate, it established a governance model based on confessionalism to accommodate Lebanon's religious communities."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1942,
   "text": "Second World War: A small unit of Royal Marines launched Operation Frankton, in which they damaged six ships in the port of Bordeaux in German-occupied France.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1936,
   "text": "Australian cricketer Jack Fingleton became the first player to score centuries in four consecutive Test innings.",
   "context": [
    "Cricket is a bat-and-ball game that is played between two teams of eleven players on a field, at the centre of which is a 22-yard pitch with a wicket at each end, each comprising two bails balanced on three stumps. Two players from the batting team, the striker and nonstriker, stand in front of either wicket holding bats, while one player from the fielding team, the bowler, bowls the ball toward the striker's wicket from the opposite end of the pitch. The striker's goal is to hit the bowled ball with the bat and then switch places with the nonstriker, with the batting team scoring one run for each of these swaps. Runs are also scored when the ball reaches the boundary of the field or when the ball is bowled illegally."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1862,
   "text": "American Civil War: The Battle of Prairie Grove ended a Confederate attempt to regain control of northwestern Arkansas.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1837,
   "text": "British troops swiftly defeated rebels led by William Lyon Mackenzie and Anthony Van Egmond at the Battle of Montgomery's Tavern, the only major confrontation of the Upper Canada Rebellion.",
   "context": [
    "William Lyon Mackenzie was a Scottish-born Canadian-American journalist and politician. He founded newspapers critical of the Family Compact, a term used to identify the establishment of Upper Canada. He represented York County in the Legislative Assembly of Upper Canada and aligned with Reformers. He led the rebels in the Upper Canada Rebellion; after its defeat, he unsuccessfully rallied American support for an invasion of Upper Canada as part of the Patriot War. Although popular for criticising government officials, he failed to implement most of his policy objectives. He is one of the most recognizable Reformers of the early 19th century."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 574,
   "text": "Suffering from mental illness, Eastern Roman emperor Justin II had his general Tiberius proclaimed Caesar, adopting him as his own son.",
   "context": [
    "Justin II was Eastern Roman emperor from 565 until 578. He was the nephew of Justinian I and the husband of Sophia, the niece of Justinian's wife Theodora."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": -43,
   "text": "Cicero (bust pictured), widely considered one of ancient Rome's greatest orators and prose stylists, was killed after having been proscribed as an enemy of the state.",
   "context": [
    "Marcus Tullius Cicero was a Roman statesman, lawyer, scholar, philosopher, orator, and writer who tried to uphold optimate principles during the political crises of the Roman Republic that led to the establishment of the Roman Empire. The extensive writings of Cicero include treatises on rhetoric, philosophy, and politics. He is considered one of Rome's greatest orators and prose stylists and the innovator of what became known as \"Ciceronian rhetoric\". Cicero was educated in Rome and in Greece. He came from a wealthy municipal family of the Roman equestrian order, and served as consul in 63 BC."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Kitchen-sinking (לרוקן את כל הבעיות בבת אחת)",
  "Natural hedge (גידור טבעי)",
  "Beat-and-raise (רבעון של עקיפת תחזיות והעלאת תחזית)",
  "Catching a falling knife (לתפוס סכין נופל)",
  "Run rate (קצב שנתי)",
  "Golden handcuffs (אזיקי זהב)",
  "The elephant in the room (הפיל בחדר)",
  "Creative destruction (הרס יצירתי)",
  "Ballpark figure (הערכה גסה)",
  "In the weeds (שקוע בפרטים הקטנים)"
 ]
}
</input>