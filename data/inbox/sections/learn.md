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
   "year": 2016,
   "text": "Andrei Karlov, Russia's ambassador to Turkey, was assassinated at an art gallery in Ankara.",
   "context": [
    "Andrei Gennadyevich Karlov was a Russian diplomat who served as the Russian ambassador to Turkey and earlier as the Russian ambassador to North Korea."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2013,
   "text": "The European Space Agency's spacecraft Gaia was launched with the goal of constructing the largest and most precise star catalogue ever made.",
   "context": [
    "The European Space Agency is a 23-member international organisation devoted to space exploration. It has its headquarters in Paris and a staff of around 3,000 people globally as of 2025. ESA was founded in 1975 in the context of European integration. Its 2026 annual budget was around €8.3 billion."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1997,
   "text": "Titanic, the fourth-highest-grossing film of all time with a worldwide total of more than US$2.2 billion, was released in the United States.",
   "context": [
    "Titanic is a 1997 American historical romance film written and directed by James Cameron. Incorporating both historical and fictional aspects, it is based on accounts of the sinking of RMS Titanic in 1912. Leonardo DiCaprio and Kate Winslet star as members of different social classes who fall in love during the ship's ill-fated maiden voyage. The ensemble cast includes Billy Zane, Kathy Bates, Frances Fisher, Bernard Hill, Jonathan Hyde, Danny Nucci, David Warner and Bill Paxton."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1997,
   "text": "SilkAir Flight 185 crashed into the Musi River in Indonesia, killing 104 people.",
   "context": [
    "SilkAir Flight 185 was a scheduled international passenger flight operated by a Boeing 737-300 from Soekarno–Hatta International Airport in Jakarta, Indonesia to Changi Airport in Singapore that crashed into the Musi River near Palembang, Sumatra, on 19 December 1997, killing all 97 passengers and 7 crew members on board."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1985,
   "text": "Aeroflot Flight 101/435 was hijacked by its co-pilot; it landed in a cow pasture in China, where he was apprehended.",
   "context": [
    "Aeroflot Flight 101/435 was a Soviet domestic passenger flight that was hijacked by its co-pilot, Shamil Alimuradov, on 19 December 1985, en route from Takhtamygda to Chita. Armed with a hatchet, Alimuradov demanded that captain Vyacheslav Abramyan divert the Antonov An-24 aircraft to China. Soviet officials authorized the crew to land in China, and gave Abramyan the radio frequency of Qiqihar Airport, but Alimuradov demanded that Abramayan fly to Hailar instead. The aircraft ran out of fuel, and landed in a cow pasture. Alimuradov was apprehended by the Chinese, and the passengers were allowed to travel to Hailar and Harbin. On 21 December, the crew and all 46 passengers returned safely to the Soviet Union."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1984,
   "text": "China and the United Kingdom signed the Sino-British Joint Declaration, agreeing to the transfer of sovereignty of Hong Kong to China on 1 July 1997.",
   "context": [
    "The Sino-British Joint Declaration was a bilateral treaty signed in 1984 between the governments of China and the United Kingdom on the Hong Kong handover to be taken place on 1 July 1997."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1983,
   "text": "The Jules Rimet Trophy (replica pictured), awarded to the winner of the FIFA World Cup, was stolen from the offices of the Brazilian Football Confederation.",
   "context": [
    "The FIFA World Cup is a trophy made primarily of gold that is awarded to the winners of the FIFA World Cup association football tournament, which takes place every olympiad. Since the advent of the World Cup in 1930, two different trophies have been used: the Jules Rimet Trophy from 1930 to 1970, and thereafter the FIFA World Cup Trophy from 1974 to the present day. As of June 2026, the material cost of the current trophy is estimated at US$713,000."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1964,
   "text": "The ruling junta of South Vietnam, led by Nguyễn Khánh, initiated a coup, dissolving the High National Council, a civilian advisory body.",
   "context": [
    "The Republic of Vietnam, commonly known as South Vietnam, was a country in Southeast Asia that existed from 1955 to 1975. It first garnered recognition in 1949 as the associated State of Vietnam within the French Union, with its capital at Saigon. Since 1950, it was a member of the Western Bloc during the Cold War. Following the 1954 partition of Vietnam, it became known as South Vietnam and was established as a republic in 1955. Although South Vietnam failed to gain admission into the United Nations as a result of a Soviet veto in 1957, its sovereignty was recognized by 95 countries as of January 1975. It was succeeded by the communist-controlled Republic of South Vietnam in 1975. In 1976, North Vietnam and the Republic of South Vietnam merged to form the Socialist Republic of Vietnam."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1956,
   "text": "British physician and suspected serial killer John Bodkin Adams was arrested in connection with the death of Edith Alice Morrell.",
   "context": [
    "John Bodkin Adams was a British general practitioner, convicted fraudster, and suspected serial killer. He was born to Samuel and Ellen Adams. The family were listed as ‘Christian Brethren’. Between 1946 and 1956, 163 of his patients died while in comas, which was deemed to be worthy of investigation. In addition, 132 out of 310 patients had left Adams money or items in their wills."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1843,
   "text": "A Christmas Carol, a novella by Charles Dickens about the miser Ebenezer Scrooge and his transformation after being visited by ghosts, was published.",
   "context": [
    "A Christmas Carol. In Prose. Being a Ghost Story of Christmas, commonly known as A Christmas Carol, is a novella by Charles Dickens, first published in London by Chapman & Hall in 1843 and illustrated by John Leech. It recounts the story of Ebenezer Scrooge, an elderly miser who is visited by the ghost of his former business partner Jacob Marley and the spirits of Christmas Past, Present and Yet to Come. In the process, Scrooge is transformed into a kinder, gentler man."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1828,
   "text": "Nullification crisis: American vice president John C. Calhoun's South Carolina Exposition and Protest, written to protest the Tariff of Abominations, was presented to the South Carolina House of Representatives.",
   "context": [
    "The nullification crisis was a sectional political crisis in the United States in 1832 and 1833, during the presidency of Andrew Jackson, that involved a confrontation between the state of South Carolina and the federal government. It occurred after South Carolina declared the federal Tariffs of 1828 and 1832 unconstitutional and therefore null and void within the sovereign boundaries of the state."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1776,
   "text": "Thomas Paine published the first of a series of pamphlets titled The American Crisis, opening with the line: \"These are the times that try men's souls.\"",
   "context": [
    "Thomas Paine was an English-born American Founding Father, inventor, political philosopher, and statesman. He authored Common Sense (1776) and The American Crisis (1776–1783), two of the most influential pamphlets at the start of the American Revolution, and he helped to inspire the colonial era patriots in 1776 to declare independence from Great Britain. His ideas reflected Enlightenment-era ideals of human rights."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1154,
   "text": "Henry II (depicted) was crowned king of England in Westminster Abbey, London.",
   "context": [
    "Henry II was King of England from 1154 until his death in 1189. During his reign, he controlled England, limited parts of Wales and Ireland, and much of France, an area that was later called the Angevin Empire, and also held power over Scotland for a time and the Duchy of Brittany."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Playing with house money (לשחק בכסף של הבית)",
  "Golden parachute (מצנח זהב)",
  "Sandbagging (הערכה שמרנית מכוונת)",
  "Bake-off (תחרות ספקים)",
  "Churn rate (שיעור נטישה)",
  "Bleeding edge (חוד החרב הטכנולוגי)",
  "Jump the shark (לקפוץ מעל הכריש)",
  "Hurdle rate (שיעור תשואה נדרש)",
  "Land and expand (לנחות ולהתרחב)",
  "Throwing good money after bad (להשקיע כסף טוב אחרי כסף רע)"
 ]
}
</input>