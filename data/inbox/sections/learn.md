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
   "text": "Acting president and prime minister of South Korea Han Duck-soo was impeached by the National Assembly.",
   "context": [
    "The president of the Republic of Korea, also known as the president of South Korea, is the head of state and head of government of South Korea. The president directs the executive branch of the government and is the commander-in-chief of the Republic of Korea Armed Forces."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2009,
   "text": "During protests in Tehran against the recent presidential election, Iranian security forces opened fire on demonstrators.",
   "context": [
    "After incumbent president Mahmoud Ahmadinejad declared victory in the 2009 Iranian presidential election, protests broke out in major cities across Iran in support of reformist candidates Mir-Hossein Mousavi and Mehdi Karroubi. The protests continued until 2010, and were titled the Iranian Green Movement by their proponents, reflecting Mousavi's campaign theme, and Persian Awakening, Persian Spring or Green Revolution."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2007,
   "text": "Former prime minister Benazir Bhutto was assassinated while leaving a Pakistan People's Party political rally at Liaqat National Bagh in Rawalpindi.",
   "context": [
    "Benazir Bhutto was a Pakistani stateswoman who twice served as the Prime Minister of Pakistan from 1988 to 1990 and again from 1993 to 1996. She was the first woman elected to head a democratic government in a Muslim-majority country. Ideologically a liberal and a secularist, she chaired the Pakistan People's Party (PPP) from 1982 until her assassination in 2007."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1997,
   "text": "Loyalist Volunteer Force leader Billy Wright was assassinated in HM Prison Maze by members of the Irish National Liberation Army.",
   "context": [
    "The Loyalist Volunteer Force (LVF) was an Ulster loyalist paramilitary group in Northern Ireland. It was formed by Billy Wright in 1996 when he and his unit split from the Ulster Volunteer Force (UVF) after breaking its ceasefire. Most of its members came from the UVF's Mid-Ulster Brigade, which Wright had previously commanded."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1985,
   "text": "The body of murdered American primatologist Dian Fossey was discovered inside her cabin in Volcanoes National Park, Rwanda.",
   "context": [
    "Primatology is the scientific study of primates. Unlike branches of zoology focused on specific animal groups, primatology – and the primate order — includes both human and nonhuman animals. Thus, the field entails significant overlap with anthropology, the study of humans, and related sciences."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1979,
   "text": "Soviet–Afghan War: Soviet troops stormed Tajbeg Palace outside Kabul, killing Afghan president Hafizullah Amin (pictured) and 200 others.",
   "context": [
    "The Soviet–Afghan War took place in Afghanistan from December 1979 to February 1989. Marking the beginning of the ongoing Afghan conflict, it saw the Soviet Union and the Afghan Armed Forces fight against the rebelling Afghan mujahideen. While backed by various countries and organizations, the majority of the mujahideen's external support came from Pakistan, the United States, the United Kingdom, China, Iran, and the Arab states of the Persian Gulf, in addition to a large influx of foreign fighters who came to be known as the Afghan Arabs. American and British involvement in support of the mujahideen re-escalated the Cold War by bringing an end to the brief détente period."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1939,
   "text": "A magnitude-7.8 earthquake struck central Turkey, destroying 90 per cent of the buildings in the area and causing more than 32,000 deaths.",
   "context": [
    "An earthquake struck Turkey's eastern Erzincan Province at 1:57:23 a.m. on 27 December 1939 local time with a moment magnitude (Mw) of 7.8 and maximum Mercalli intensity of XII (Extreme). It is tied with the 2023 Turkey–Syria earthquakes as the most powerful earthquake in Turkey to be recorded by instruments. However, it was less powerful than estimates of the 1668 North Anatolia earthquake. This was one of the largest in a sequence of violent shocks to affect Turkey along the North Anatolian Fault between 1939 and 1999. Surface rupturing, with a horizontal displacement of up to 3.7 meters, occurred in a 360 km long segment of the North Anatolian Fault Zone. The earthquake was the most severe natural loss of life in Turkey in the 20th century, with 32,968 dead, and some 100,000 injured."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1932,
   "text": "New York City's Radio City Music Hall (pictured) opened with the world's largest auditorium at the time.",
   "context": [
    "Radio City Music Hall is an entertainment venue and theater at 1260 Avenue of the Americas, within Rockefeller Center, in the Midtown Manhattan neighborhood of New York City. Nicknamed \"The Showplace of the Nation\", it is the headquarters for the Rockettes. Radio City Music Hall was designed by Edward Durell Stone and Donald Deskey in the Art Deco style."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1922,
   "text": "The Imperial Japanese Navy commissioned Hōshō, the world's first purpose-built aircraft carrier.",
   "context": [
    "The Imperial Japanese Navy (IJN) was the navy of the Empire of Japan from 1871 to 1945, when it was dissolved following Japan's surrender in World War II. The Japan Maritime Self-Defense Force (JMSDF) was formed between 1952 and 1954 after the dissolution of the IJN."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1831,
   "text": "HMS Beagle departed Plymouth, England, on a voyage to South America that later established Charles Darwin as a naturalist.",
   "context": [
    "HMS Beagle was a Cherokee-class 10-gun brig-sloop of the Royal Navy, one of more than 100 ships of this class. The vessel, constructed at a cost of £7,803, was launched on 11 May 1820 from the Woolwich Dockyard on the River Thames. Later reports say the ship took part in celebrations of the coronation of George IV, passing under the old London Bridge, and was the first rigged man-of-war afloat upriver of the bridge. There was no immediate need for Beagle, so she \"lay in ordinary\", moored afloat but without masts or rigging. She was then adapted as a survey barque and took part in three survey expeditions."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1657,
   "text": "Citizens of New Netherland presented the Flushing Remonstrance to Peter Stuyvesant, the director general of the colonial province, requesting an exemption to his ban on Quaker worship.",
   "context": [
    "New Netherland was a colony of the Dutch Republic located on the East Coast of what is now the United States. The claimed territories extended from the Delmarva Peninsula to Cape Cod. Settlements were established in what became the states of New York, New Jersey, Delaware, and Connecticut, with small outposts in Pennsylvania and Rhode Island."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1521,
   "text": "A period of unrest in Wittenberg following the arrival of three men of the Radical Reformation, known as the Zwickau prophets, was quelled after Martin Luther's release from custody.",
   "context": [
    "Wittenberg, officially Lutherstadt Wittenberg, is the fourth-largest town in the state of Saxony-Anhalt, Germany. It is situated on the River Elbe, 60 kilometers (37 mi) north of Leipzig and 90 kilometers (56 mi) south-west of Berlin. It has a population of 46,008 (2018)."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 537,
   "text": "The reconstructed Hagia Sophia in Constantinople was inaugurated; built as a church, it later became a mosque and a museum.",
   "context": [
    "Hagia Sophia, officially the Hagia Sophia Grand Mosque, is a mosque and a major cultural and historical site in Istanbul, Turkey. It was formerly a church (360–1453) and a museum (1935–2020). The last of three church buildings to be successively erected on the site by the Eastern Roman Empire, it was completed in AD 537, becoming the world's largest interior space and among the first to employ a fully pendentive dome. It is considered the epitome of Byzantine architecture and is said to have \"changed the history of architecture\". From its dedication in 360 until 1453, Hagia Sophia served as the cathedral of Constantinople in the Byzantine liturgical tradition, except for the period 1204–1261 when the Latin Crusaders installed their own hierarchy. After the fall of Constantinople in 1453, it served as a mosque, having its minarets added soon after. The site became a museum in 1935, and was redesignated as a mosque in 2020."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Smoke and mirrors (עשן ומראות)",
  "Carried interest (קארי / דמי ניהול מבוססי תשואה)",
  "Regulatory arbitrage (ארביטראז' רגולטורי)",
  "Shell game (משחק הקונכיות)",
  "Arm's-length transaction (עסקה בתנאי שוק)",
  "Bear hug (חיבוק דובי)",
  "A rising tide lifts all boats (גאות מרימה את כל הסירות)"
 ]
}
</input>