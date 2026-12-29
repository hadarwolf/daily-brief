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
   "text": "Jeju Air Flight 2216 crashed at Muan International Airport while attempting to perform a belly-landing after losing engine thrust to a flock of Baikal teal.",
   "context": [
    "Jeju Air Flight 2216 was a scheduled international passenger flight operated by Jeju Air from Suvarnabhumi Airport near Bangkok, Thailand, to Muan International Airport in Muan County, South Korea. On 29 December 2024, when the Boeing 737-800 operating the flight was approaching Muan, a bird strike occurred, with both of the engines ingesting birds, causing an apparent loss of thrust in the right engine. The pilots issued a mayday alert, performed a go-around, and on the second landing attempt, the landing gear did not deploy and the airplane belly-landed well beyond the normal touchdown zone. It overran the runway at high speed, collided with the approach lighting system, and crashed into a berm encasing a concrete structure that supported an antenna array for the instrument landing system (ILS). All 175 passengers and 4 of the 6 crew members aboard died in the crash. The surviving two cabin crew were seated in the rear of the plane, which detached from the fuselage, and were rescued with injuries."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1975,
   "text": "Planted by unknown perpetrators, a bomb exploded (aftermath pictured) at LaGuardia Airport in New York City, killing 11 people and seriously injuring 74 others.",
   "context": [
    "On December 29, 1975, a bomb detonated near the Trans World Airlines (TWA) baggage reclaim terminal at LaGuardia Airport in New York City, United States, killing 11 people and seriously injuring 74 others. Investigators theorized that it might have been committed by anti-Yugoslavia Croatians or agents of the Yugoslavian government intending to discredit the opposition, but the crime remains unsolved. The attack occurred during a four-year period of heightened terrorism within the United States, and 1975 was especially volatile, with bombings in New York City and Washington, D.C. and two assassination attempts on President Gerald Ford."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1959,
   "text": "American physicist Richard Feynman gave a speech entitled \"There's Plenty of Room at the Bottom\" at Caltech, anticipating the field of nanotechnology.",
   "context": [
    "Richard Phillips Feynman was an American theoretical physicist. He shared the 1965 Nobel Prize in Physics with Julian Schwinger and Shin'ichirō Tomonaga \"for their fundamental work in quantum electrodynamics (QED), with deep-ploughing consequences for the physics of elementary particles\".\nHe is also known for his work in the path integral formulation of quantum mechanics, the theory of the physics of the superfluidity of supercooled liquid helium, and the parton model. Feynman developed a pictorial representation scheme for the mathematical expressions describing the behavior of subatomic particles, which later became known as Feynman diagrams and remains widely used."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1940,
   "text": "Second World War: The Luftwaffe began a major night bombing raid on the British capital as part of the Blitz, beginning what was later called the Second Great Fire of London (pictured).",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1928,
   "text": "The Northern Expedition, a military campaign by the National Revolutionary Army of the Kuomintang, ended with the complete control of the Republic of China.",
   "context": [
    "The Northern Expedition was a military campaign launched by the National Revolutionary Army (NRA) of the Kuomintang (KMT) against the Beiyang government and other regional warlords in 1926. The purpose of the campaign was to reunify China, which had become fragmented in the aftermath of the 1911 Revolution. The expedition was led by Generalissimo Chiang Kai-shek, and was divided into two phases. The first phase ended in a 1927 political split between two factions of the KMT: the right-leaning Nanjing faction, led by Chiang, and the left-leaning faction in Wuhan, led by Wang Jingwei. The split was partially motivated by Chiang's Shanghai Massacre of Communists within the KMT, which marked the end of the First United Front. In an effort to mend this schism, Chiang Kai-shek stepped down as the commander of the NRA in August 1927, and went into exile in Japan."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1915,
   "text": "First World War: The French parliament passed a law granting the land occupied by British war graves as \"the free gift of the French people\".",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1913,
   "text": "Cecil B. DeMille started filming Hollywood's first feature film, The Squaw Man.",
   "context": [
    "Cecil Blount DeMille was an American movie producer, director and actor. Between 1914 and 1958, he created 70 features including silent and sound films. He is acknowledged as a founding father of American cinema and the most commercially successful producer-director in film history, with many films dominating the box office three or four at a time. His films were distinguished by their epic scale and by his cinematic showmanship. His silent films included social dramas, comedies, Westerns, farces, morality plays, and historical pageants."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1890,
   "text": "Sioux Wars: The United States Army killed 250 to 300 Lakota men, women and children at the Wounded Knee Massacre, beginning the Ghost Dance War.",
   "context": [
    "The Sioux Wars were a series of conflicts between the United States and various subgroups of the Sioux people which occurred in the later half of the 19th century. The earliest conflict came in 1854 when a fight broke out at Fort Laramie in Wyoming, when Sioux warriors killed 31 American soldiers in the Grattan Massacre, and the final came in 1890 during the Ghost Dance War."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1876,
   "text": "A railway bridge collapsed over the Ashtabula River in Ohio, killing 92 people and injuring 64 others on a Lake Shore and Michigan Southern Railway train.",
   "context": [
    "The Ashtabula River railroad disaster was caused by the collapse of a bridge over the Ashtabula River near the town of Ashtabula, Ohio, in the United States on Friday, December 29, 1876. The Pacific Express, a train of the Lake Shore and Michigan Southern Railway, was passing over the bridge as it collapsed, falling into the icy river. All but the lead locomotive plunged into the river. The train's oil lanterns and coal-fired heating stoves set the wooden cars alight. Firefighters declined to extinguish the flames, leaving individuals to try to pull survivors from the wreck. Many who survived the crash burned to death in the wreckage. The accident killed approximately 92 of the 160 people aboard. It was the worst rail accident in the U.S. in the 19th century and the worst rail accident in U.S. history until the Great Train Wreck of 1918. It remains the third-deadliest rail accident in U.S. history."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1860,
   "text": "To counter the French Navy's Gloire, the world's first ironclad warship, the Royal Navy launched HMS Warrior, the world's first iron-hulled armoured warship.",
   "context": [
    "The French Navy is the maritime arm of the French Armed Forces and one of the four military service branches of France. It is among the largest and most powerful naval forces in the world recognised as being a blue-water navy. The French Navy is capable of operating globally and conducting expeditionary missions, maintaining a significant overseas presence. The French Navy is one of eight naval forces currently operating fixed-wing aircraft carriers, with its flagship Charles de Gaulle being the only nuclear-powered aircraft carrier outside the United States Navy, and one of two non-American vessels to use catapults to launch aircraft."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1845,
   "text": "The Republic of Texas was annexed by the United States, becoming the 28th state to be admitted to the Union.",
   "context": [
    "The Republic of Texas, or simply Texas, was a short-lived sovereign country in North America from 1836 to 1846. Texas was bordered by Mexico to the west and southwest, the Gulf of Mexico to the southeast, the two U.S. states of Louisiana and Arkansas to the east and northeast, and U.S. unorganized territory encompassing parts of the current U.S. states of Oklahoma, Kansas, Colorado, and Wyoming to the north."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1812,
   "text": "War of 1812: In a three-hour single-ship action, HMS Java was captured by USS Constitution off the coast of Brazil.",
   "context": [
    "The War of 1812 was a conflict initiated by the United States against the United Kingdom and its allies fought mainly in North America and at sea during the wider Napoleonic Wars. The United States declared war on Britain on 18 June 1812. Although peace terms were agreed upon in the December 1814 Treaty of Ghent, the war did not officially end until the peace treaty was ratified by the United States Senate on 17 February 1815."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Picking up pennies in front of a steamroller (לאסוף אגורות לפני מכבש)",
  "Fiduciary duty (חובת אמון)",
  "Information asymmetry (אי-סימטריית מידע)",
  "Kicking the can down the road (לדחוף את הבעיה קדימה)",
  "Total addressable market (שוק פוטנציאלי כולל)",
  "Boil the ocean (לבשל את האוקיינוס)",
  "Kill the golden goose (להרוג את אווזת הזהב)",
  "Deferred revenue (הכנסה נדחית)",
  "Sweetheart deal (עסקת פינוק)",
  "Smoke and mirrors (עשן ומראות)"
 ]
}
</input>