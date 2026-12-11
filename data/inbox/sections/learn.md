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
   "text": "Urfan Sharif and Beinash Batool were found guilty of the murder of Sara Sharif, and were sentenced to life imprisonment.",
   "context": [
    "Sara Sharif, aged 10, was murdered by her father Urfan Sharif and stepmother Beinash Batool on 8 August 2023. Her body was discovered in her family's residence in Woking, Surrey, England, two days later. An autopsy revealed that she had been regularly and severely abused. Urfan and Beinash, and Urfan's brother, Faisal Malik, fled to Pakistan on 9 August. Upon arriving, Urfan called Surrey police and reported Sara's death. After an international manhunt was launched, the three were arrested on 13 September at Gatwick Airport after voluntarily flying back to the UK."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2008,
   "text": "American stockbroker Bernie Madoff was arrested and charged with securities fraud in a $64.8 billion Ponzi scheme, the largest in history.",
   "context": [
    "Bernard Lawrence Madoff was an American financier, stock broker, and con artist who was the admitted mastermind of the largest-known Ponzi scheme in history, worth an estimated $65 billion. He was at one time chairman of the Nasdaq stock exchange. Madoff's firm had two basic units: a stock brokerage and an asset management business; the Ponzi scheme was centered in the asset management business."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2006,
   "text": "Criticized worldwide as a \"meeting of Holocaust deniers\", the International Conference to Review the Global Vision of the Holocaust opened in Tehran.",
   "context": [
    "Holocaust denial is the negationist and antisemitic fringe claim that Nazi Germany and its collaborators did not commit genocide against European Jews during World War II, ignoring overwhelming historical evidence to the contrary. Deniers assert that the Holocaust is a fabrication or exaggeration, making one or more of the following false claims: that Nazi Germany's \"Final Solution\" was aimed only at deporting Jews from the Third Reich and did not include their extermination; that Nazi authorities did not use extermination camps and gas chambers for the mass murder of Jews; that the actual number of Jews murdered is significantly lower than the accepted figure of approximately six million; and that the Holocaust is a hoax perpetrated by the Allies, Jews, or the Soviet Union."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2005,
   "text": "Demonstrations in Cronulla, a suburb of Sydney, against recent violence towards locals turned into a series of race riots.",
   "context": [
    "Cronulla is the southernmost coastal suburb of Sydney, Australia, and sits at the mouth of the Hacking River. It has surf beaches, swimming spots and reef breaks, which attract both tourists and Greater Sydney residents. Located 26 km south of the Sydney central business district, the suburb is in the local government area of the Sutherland Shire."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1972,
   "text": "Apollo 17 (Lunar Roving Vehicle pictured), the last Apollo mission, landed on the Moon.",
   "context": [
    "Apollo 17 was the eleventh and final crewed mission of NASA's Apollo program, the sixth and most recent time humans have set foot on the Moon. Commander Gene Cernan and Lunar Module Pilot Harrison Schmitt walked on the Moon, while Command Module Pilot Ronald Evans orbited above. Schmitt was the only professional geologist to land on the Moon; he was selected in place of Joe Engle, as NASA had been under pressure to send a scientist to the Moon. The mission's heavy emphasis on science meant the inclusion of a number of new experiments, including a biological experiment containing five mice that stayed in orbit with Evans."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1925,
   "text": "Pope Pius XI promulgated the encyclical Quas primas, establishing the Feast of Christ the King.",
   "context": [
    "Pope Pius XI was head of the Catholic Church from 6 February 1922 until his death in February 1939. He was also the first sovereign of Vatican City upon its creation on 11 February 1929."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1920,
   "text": "Irish War of Independence: Following an Irish Republican Army ambush of an Auxiliary patrol, British forces burned and looted numerous buildings in Cork (aftermath pictured).",
   "context": [
    "The Irish War of Independence, also known as the Anglo-Irish War or the Tan War, was a guerrilla war fought in Ireland from 1919 to 1921 between the Irish Republican Army and British forces: the British Army, along with the quasi-military Royal Irish Constabulary (RIC) and its paramilitary forces the Auxiliaries and Ulster Special Constabulary (USC). It was part of the Irish revolutionary period."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1907,
   "text": "The original Parliament House in Wellington, New Zealand, was destroyed by fire (pictured).",
   "context": [
    "Parliament House on Lambton Quay, Wellington, is the main building of the New Zealand Parliament Buildings. It contains the Parliament's debating chamber, speaker's office, visitors' centre, and committee rooms. It was built between 1914 and 1922, replacing an earlier building that burned down in 1907. Parliament started using the yet to be completed building from 1918. Parliament House was extensively earthquake strengthened and refurbished between 1991 and 1995. It is open for visitors almost every day of the year, and is one of Wellington's major visitor attractions. Parliament House is a Category 1 historic building registered by Heritage New Zealand."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1899,
   "text": "Second Boer War: In the Battle of Magersfontein, Boers defeated British forces trying to relieve the Siege of Kimberley.",
   "context": [
    "The Second Boer War was a conflict fought between 1899 and 1902 between the British Empire and the Boer republics, triggered by the discovery of gold in the Transvaal, specifically the Witwatersrand gold fields, and the ensuing political dispute over the voting rights of British expatriates (Uitlanders)."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1886,
   "text": "The London-based football club Arsenal, then known as Dial Square, played their first match on the Isle of Dogs.",
   "context": [
    "Association football, commonly known as football or soccer, is a team sport played between two teams of 11 players each who mostly use their feet to kick an inflated ball around a pitch."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1789,
   "text": "The University of North Carolina at Chapel Hill, one of the oldest public universities in the United States and the only one to award degrees in the 18th century, was chartered.",
   "context": [
    "The University of North Carolina at Chapel Hill is a public research university in Chapel Hill, North Carolina, United States. Chartered in 1789, the university began enrolling students in 1795, making it one of the oldest public universities in the United States."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1640,
   "text": "A crowd of 1,500 people presented the Root and Branch petition to the Long Parliament, calling for abolishing the episcopacy of the Church of England.",
   "context": [
    "The Root and Branch Petition was a petition presented to the Long Parliament on 11 December 1640. The petition had been signed by 15,000 Londoners and was presented to the English Parliament by a crowd of 1,500. The petition called on Parliament to abolish episcopacy from the 'roots' and in all its 'branches'."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 861,
   "text": "The Abbasid caliph al-Mutawakkil was assassinated by his guards, beginning the Anarchy at Samarra.",
   "context": [
    "The Abbasid Caliphate or Abbasid Empire was the third Islamic caliphate, ruled by the Abbasid dynasty. The dynasty was descended from Muhammad's uncle, Abbas ibn Abd al-Muttalib, after whom it is named. The Abbasids rose to power in 750, when the Abbasid revolution overthrew the preceding Umayyad Caliphate. They ruled as caliphs from their base in Iraq until 1258, with Baghdad as their capital for most of their history."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Drinking the Kool-Aid (לאמץ נרטיב בעיניים עצומות)"
 ]
}
</input>