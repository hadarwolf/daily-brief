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
   "text": "The Syrian civil war ended when Bashar al-Assad's party, the Syrian Ba'ath Party, surrendered to the Syrian opposition.",
   "context": [
    "The Syrian civil war was an armed conflict that began with the Syrian revolution in March 2011, when popular discontent with the Ba'athist regime ruled by Bashar al-Assad triggered large-scale protests and pro-democracy rallies across Syria, as part of the wider Arab Spring. The Assad regime responded to the protests with lethal force, which led to a series of defections, the emergence of armed opposition groups, and the civilian uprising descending into a civil war. The war lasted almost 14 years and culminated in the fall of the Assad regime in December 2024. Many sources regard this as the end of the civil war even though clashes have continued into 2026."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2013,
   "text": "After a fatal bus accident in the Little India subzone of Singapore, angry mobs of workers attacked the bus involved and emergency vehicles, the first riot in the country in over 40 years.",
   "context": [
    "Little India is an ethnic enclave in Singapore located east of the Singapore River, across from Chinatown, and north of Kampong Glam. Little India is commonly known as Tekka among the Indian Singaporean community. The precinct is notable for its markets, including the Tekka Market, and the festivals it hosts throughout the year, such as Deepavali and Thaipusam."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2013,
   "text": "Metallica (pictured) played a concert in Antarctica, becoming the first band to perform on all seven continents.",
   "context": [
    "Metallica is an American heavy metal band. It was formed in Los Angeles in 1981 by vocalist/guitarist James Hetfield and drummer Lars Ulrich, and has been based in San Francisco for most of its career. The band's fast tempos, instrumentals, progressive song structures and aggressive musicianship made them one of the founding \"big four\" bands of thrash metal, alongside Megadeth, Anthrax and Slayer. Metallica's current lineup comprises founding members and primary songwriters Hetfield and Ulrich, longtime lead guitarist Kirk Hammett and bassist Robert Trujillo. Former members of the band are bassists Ron McGovney, Cliff Burton and Jason Newsted, as well as guitarist Dave Mustaine, who formed Megadeth after being fired from Metallica in 1983."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2010,
   "text": "The Japanese experimental spacecraft IKAROS flew by Venus at a distance of 80,800 km (50,200 mi), completing its planned mission to demonstrate solar-sail technology.",
   "context": [
    "IKAROS is a Japan Aerospace Exploration Agency (JAXA) experimental spacecraft. The spacecraft was launched on 20 May 2010, aboard an H-IIA rocket, together with the Akatsuki probe and four other small spacecraft. IKAROS is the first spacecraft to successfully demonstrate solar sail technology in interplanetary space. The craft's name is an allusion to the legendary Icarus, who flew close to the Sun on wings made of bird-feathers and wax."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 2009,
   "text": "Bombings in Baghdad carried out by the Islamic State of Iraq killed at least 127 people and injured at least 448 others.",
   "context": [
    "The December 2009 Baghdad bombings were attacks in Baghdad, Iraq, which resulted in the deaths of at least 127 people and injuries to at least 448 more. The attacks have been condemned internationally as acts of terrorism. Opposition parties within Iraqi politics have suggested that the attacks were aided by corruption within the Iraqi security forces and that the Iraqi Prime Minister, Nouri al-Maliki, was incompetent in managing the incident."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 2004,
   "text": "Guitarist Dimebag Darrell was shot and killed while performing on stage with his band Damageplan in a nightclub in Columbus, Ohio, U.S.",
   "context": [
    "Darrell Lance Abbott, known professionally as Dimebag Darrell, was an American musician. He was the guitarist of the heavy metal bands Pantera and Damageplan, both of which he co-founded with his brother Vinnie Paul. He is considered one of the greatest heavy metal guitarists of all time."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1998,
   "text": "The Australian Cricket Board's cover-up of Shane Warne and Mark Waugh's involvement with bookmakers was revealed.",
   "context": [
    "Cricket Australia  (CA) is a company which operates some professional and amateur cricket competitions and teams in Australia. It had its origins in the 'Australian Board of Control for International Cricket', formed in 1905. The company was incorporated in 1982, with members' liability limited by guarantee."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1991,
   "text": "Belarusian, Russian and Ukrainian leaders signed the Belovezha Accords (signing pictured), agreeing to dissolve the Soviet Union and establish the Commonwealth of Independent States.",
   "context": [
    "The Agreement on the creation of the Commonwealth of Independent States (officially), or unofficially the Minsk Agreement and best known as the Belovezha Accords, is the agreement declaring that the Soviet Union (USSR) had effectively ceased to exist and establishing the Commonwealth of Independent States (CIS) in its place as an organization created by the same Union Republics. The documentation was signed at the state dacha near Viskuli in Belovezhskaya Pushcha, Belarus on 8 December 1991, by leaders of three of the four republics which had signed the 1922 Treaty on the Creation of the USSR:Belarusian Parliament chairman Stanislav Shushkevich and Prime Minister of Belarus Vyacheslav Kebich\nRussian president Boris Yeltsin and First Deputy Prime Minister of the RSFSR/Russian Federation Gennady Burbulis\nUkrainian president Leonid Kravchuk and Ukrainian prime minister Vitold Fokin"
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1987,
   "text": "Arab–Israeli conflict: An Israeli army tank transporter killed four Palestinian refugees and injured seven others during a traffic accident at the Erez Crossing on the Israel–Gaza Strip border, sparking the First Intifada.",
   "context": [
    "Since the declaration of Israel's establishment in 1948, conflict has existed between Israel and the surrounding Arab countries, rooted in the Israeli–Palestinian conflict. Zionists viewed the region of Palestine as the Jewish ancestral homeland and sought to establish a Jewish state or homeland there through colonization, while Arabs generally opposed Zionism, envisioning Palestine as Arab Palestinian land and an essential part of the Arab world."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1987,
   "text": "A man shot and killed eight people at the Australia Post building in Melbourne, before jumping to his death.",
   "context": [
    "The Queen Street massacre was a mass shooting that occurred on 8 December 1987 at Australia Post offices on 191 Queen Street in Melbourne, Victoria, when 22-year-old Frank Vitkovic, a former tennis player and law school withdrawee, entered the building on the pretext of visiting a friend, and opened fire on office workers at random with an illegally modified M1 carbine, killing eight and injuring five. After being disarmed, he crawled from an 11th-floor window and died on impact."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1980,
   "text": "English musician John Lennon  was murdered at the entrance of the Dakota, where he resided in New York City.",
   "context": [
    "John Winston Ono Lennon was an English musician, songwriter and activist. He gained global fame as the founder of the Beatles, in which he was the co-lead vocalist and played rhythm guitar, later adopting lead and bass guitar, keyboards and other instruments. Lennon's songwriting partnership with Paul McCartney remains the most successful in history."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1963,
   "text": "Pan Am Flight 214 was struck by lightning while in a holding pattern and crashed near Elkton, Maryland, U.S. killing all 81 people on board.",
   "context": [
    "Pan Am Flight 214 was a scheduled flight of Pan American World Airways from San Juan, Puerto Rico, to Baltimore, and then to Philadelphia in the United States. On December 8, 1963, while flying from Baltimore to Philadelphia, the Boeing 707 crashed near Elkton, Maryland. All 81 passengers and crew on the plane were killed. The crash was Pan Am's first fatal accident with the 707, which it had introduced to its fleet five years earlier."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1941,
   "text": "The Holocaust: The Chełmno extermination camp in occupied Poland, the first such Nazi camp to kill Jews, began operations.",
   "context": [
    "The Holocaust, known in Hebrew as the Shoah, was the genocide of European Jews during World War II. From 1941 to 1945, Nazi Germany and its collaborators systematically murdered around six million Jews across German-occupied Europe, approximately two-thirds of Europe's Jewish population. The murders were committed primarily through mass shootings across Eastern Europe and poison gas chambers in extermination camps, chiefly Auschwitz-Birkenau, Treblinka, Belzec, Sobibor, Chełmno and Majdanek death camps in occupied Poland. Concurrent Nazi persecutions killed millions of other non-Jewish civilians and prisoners of war (POWs); the term Holocaust is sometimes used to include the murder and persecution of non-Jewish groups, such as the Romani and Soviet POWs."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1880,
   "text": "At an assembly of 10,000 Boers, Paul Kruger announced the fulfilment of the decision to restore the government and volksraad of the South African Republic.",
   "context": [
    "Boers are the descendants of the proto Afrikaans-speaking Free Burghers of the eastern Cape frontier in Southern Africa during the 17th, 18th, and 19th centuries. From 1652 to 1795, the Dutch East India Company controlled the Dutch Cape Colony, which the United Kingdom incorporated into the British Empire in 1806. The name of the group is derived from Trekbœr then later \"boer\", which means \"farmer\" in Dutch and Afrikaans."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1854,
   "text": "Pope Pius IX promulgated the apostolic constitution Ineffabilis Deus, proclaiming the dogmatic definition of the Immaculate Conception, which holds that the Virgin Mary was conceived free of original sin.",
   "context": [
    "Pope Pius IX was head of the Catholic Church from 16 June 1846 until his death in February 1878."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1777,
   "text": "American Revolutionary War: British commander-in-chief Sir William Howe withdrew his troops from the Battle of White Marsh to Philadelphia.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1660,
   "text": "Margaret Hughes (pictured) appeared professionally on the English stage; she is thought to have been the first woman to do so.",
   "context": [
    "Margaret Hughes, also Peg Hughes or Margaret Hewes, was an English actress who is often credited as the first professional actress on the English stage, as a result of her appearance on 8 December 1660. \nHughes was the mistress of the Royalist English Civil War general Prince Rupert of the Rhine."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1504,
   "text": "Ahmad ibn Abi Jum'ah wrote the Oran fatwa, arguing for the relaxation of Islamic law for forcibly converted Muslims in Spain.",
   "context": [
    "Abu al-Abbas Ahmad ibn Abi Jum'ah al-Maghrawi al-Wahrani was an Algerian Maliki scholar of Islamic law, active in North Africa from the end of the fifteenth century until his death. He was identified as the author of the 1504 fatwa commonly named the Oran fatwa, instructing the Muslims in Spain about how to secretly practice Islam, and granting comprehensive dispensations for them to publicly conform to Christianity and performing acts normally forbidden in Islam when necessary to survive. Because of his authorship of the fatwa he is often referred to as \"the Mufti of Oran\", although he likely issued the fatwa in Fez, not in Oran and he did not have any official capacity in either city."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Kitchen-sinking (לרוקן את כל הבעיות בבת אחת)",
  "Natural hedge (גידור טבעי)",
  "Beat-and-raise (רבעון של עקיפת תחזיות והעלאת תחזית)",
  "Catching a falling knife (לתפוס סכין נופל)",
  "Run rate (קצב שנתי)",
  "Golden handcuffs (אזיקי זהב)",
  "The elephant in the room (הפיל בחדר)"
 ]
}
</input>