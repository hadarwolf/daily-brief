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
   "text": "a psychiatric clinic was deliberately set on fire in Osaka, Japan killing 26 people.",
   "context": [
    "On 17 December 2021, a fire occurred in a psychiatric clinic located on the fourth floor of the Dojima Kita Building in Kita-ku, Osaka, Japan. The fire is suspected to have been started deliberately. It killed 26 people and injured another."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2016,
   "text": "The first victims of a mass methanol poisoning, which eventually killed more than 70 people in Irkutsk, Russia, began arriving at hospitals.",
   "context": [
    "In December 2016, over 70 people died of methanol poisoning in the Russian city of Irkutsk. Caused by the consumption of adulterated surrogate alcohol, it was the deadliest such incident in Russia's post-Soviet history."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2010,
   "text": "Arab Spring: Mohamed Bouazizi, a street vendor in Sidi Bouzid, set himself on fire in protest against police harassment, triggering the Tunisian revolution.",
   "context": [
    "The Arab Spring was a series of pro-democracy anti-government protests, uprisings, and armed rebellions that spread across much of the Arab world in the early 2010s. It began in Tunisia in response to the death of Mohamed Bouazizi by self-immolation. From Tunisia, the protests initially spread to five other countries: Libya, Egypt, Yemen, Syria and Bahrain. The rulers deposed include: Zine El Abidine Ben Ali of Tunisia, Muammar Gaddafi of Libya, and Hosni Mubarak of Egypt, all in 2011; and Ali Abdullah Saleh of Yemen in 2012. Major uprisings and social violence occurred, including riots, civil wars, or insurgencies. Sustained street demonstrations took place in Morocco, Iraq, Algeria, Lebanon, Jordan, Kuwait, Oman and Sudan. Minor protests took place in Djibouti, Mauritania, Palestine, Saudi Arabia and the Western Sahara. A major slogan of the demonstrators in the Arab world is ash-shaʻb yurīd isqāṭ an-niẓām!."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1990,
   "text": "American gay rights activist William E. Woods brought three same-sex couples to fill out marriage licenses in Honolulu.",
   "context": [
    "Lesbian, gay, bisexual, transgender and queer (LGBTQ) movements are social movements that advocate for the inclusion, recognition, and rights of LGBTQ people and other gender and sexual minorities."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1983,
   "text": "The Troubles: The Provisional Irish Republican Army detonated a car bomb outside Harrods in London, killing six people and injuring about 90 others.",
   "context": [
    "The Troubles were an ethno-nationalist conflict in Northern Ireland that lasted from the late 1960s to 1998. Also known internationally as the Northern Ireland conflict, it is usually deemed to have ended with the Good Friday Agreement of 1998. Although centred in Northern Ireland, violence at times spilled into the Republic of Ireland, England, and mainland Europe. The conflict arose from political and nationalistic disputes with a strong ethnic and sectarian dimension. Unionists and loyalists, mostly Ulster Protestants, wanted Northern Ireland to remain in the United Kingdom, while Irish nationalists and republicans, mostly Irish Catholics, wanted it to join a united Ireland. Despite the division between Protestants and Catholics, it was not a religious war."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1970,
   "text": "Polish soldiers fired at workers (memorial pictured) emerging from trains in Gdynia, beginning the government's crackdown on mass anti-communist protests across the country.",
   "context": [
    "The December 1970 protests in Poland, also known as the December 1970 events, December events, December revolution, and the Coast Massacre, occurred in northern Poland from 14–19 December 1970. The protests were sparked by a sudden increase in the prices of food and other everyday items while wages remained stagnant. Strikes were put down by the Polish People's Army and the Citizen's Militia, resulting in at least 44 people killed and more than 1,000 wounded."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1967,
   "text": "Harold Holt, the prime minister of Australia, disappeared while swimming near Portsea, Victoria; his body was never recovered.",
   "context": [
    "Harold Edward Holt was the 17th prime minister of Australia, serving from 1966 until his disappearance and presumed death in 1967. He held office as leader of the Liberal Party of Australia and held various ministerial positions from 1949 to 1966 in the governments of Robert Menzies and Arthur Fadden."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1951,
   "text": "The Civil Rights Congress presented a document to the United Nations Genocide Convention charging the United States government with genocide against African Americans.",
   "context": [
    "The Civil Rights Congress (CRC) was a United States civil rights organization, formed in 1946 at a national conference for radicals and disbanded in 1956. It succeeded the International Labor Defense, the National Federation for Constitutional Liberties, and the National Negro Congress, serving as a defense organization. Beginning about 1948, it became involved in representing African Americans sentenced to death and other highly prominent cases, in part to highlight racial injustice in the United States. After Rosa Lee Ingram and her two teenage sons were sentenced in Georgia, the CRC conducted a national appeals campaign on their behalf, their first for African Americans."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1948,
   "text": "The Finnish Security Police was established to remove communist leadership from its predecessor, the State Police.",
   "context": [
    "The Finnish Security and Intelligence Service, formerly the Finnish Security Police and Finnish Security Intelligence Service, is the security and intelligence agency of Finland in charge of national security, such as counter-intelligence and counter-terrorism, under the jurisdiction of the Ministry of the Interior. The agency had a distinct role during the Cold War in monitoring communists as well as in the balance between Finnish independence and Soviet appeasement. After the 1990s, Supo has focused more on countering terrorism and in the 2010s, on preventing hybrid operations."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1945,
   "text": "The modern flag of Kurdistan was raised for the first time in Mahabad, Iran.",
   "context": [
    "The flag of Kurdistan, also called Ala Rengin, is the flag of Kurds and was created by the Society for the Rise of Kurdistan in 1920. It would later be adopted as the national flag of different Kurdish states including Republic of Ararat, Republic of Mahabad, and most recently by Kurdistan Region in 1992. Moreover, the Kingdom of Kurdistan used a crescent flag which was also considered a Kurdish flag."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1944,
   "text": "Nazi troops under Joachim Peiper killed unarmed prisoners of war, captured during the Battle of the Bulge, with machine guns near Malmedy, Belgium.",
   "context": [
    "Joachim \"Jochen\" Peiper was a German commander and senior officier in the Waffen-SS. He was a Nazi war criminal found guilty of the Malmedy massacre of U.S. Army prisoners of war. During the Second World War in Europe, Peiper served as personal adjutant to Heinrich Himmler, leader of the SS, and as a tank commander in the Waffen-SS. Peiper fought in the Third Battle of Kharkov and in the Battle of the Bulge, from which battles his eponymous battle group—Kampfgruppe Peiper—became notorious for committing war crimes against civilians and POWs."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1939,
   "text": "World War II: After sustaining moderate damage in the Battle of the River Plate two days earlier, the German cruiser Graf Spee was scuttled by its commander, Hans Langsdorff, to avoid its internment by Uruguay.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, and Japan were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1926,
   "text": "A coup d'état by the Lithuanian military replaced the democratically elected President Kazys Grinius with Antanas Smetona (pictured).",
   "context": [
    "The 1926 Lithuanian coup d'état was a military coup d'état in Lithuania that replaced the democratically elected government with a authoritarian regime led by Antanas Smetona. The coup took place on 17 December 1926 and was largely organized by the military; Smetona's role remains the subject of debate. The coup brought the Lithuanian Nationalist Union, the most conservative party at the time, to power. Previously it had been a fairly new and insignificant nationalistic party. By 1926, its membership reached about 2,000 and it had won only three seats in the parliamentary elections. The Lithuanian Christian Democratic Party, the largest party in the Seimas at the time, collaborated with the military and provided constitutional legitimacy to the coup, but accepted no major posts in the new government and withdrew in May 1927. After the military handed power over to the civilian government, it ceased playing a direct role in political life."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1918,
   "text": "About 1,000 demonstrators marched on Government House in Darwin, Australia, where they burned an effigy of Administrator John Gilruth and demanded his resignation.",
   "context": [
    "The Darwin rebellion of 17 December 1918 was the culmination of unrest in the Australian Workers' Union which had existed between 1911 and early 1919. Led by Harold Nelson, over 1,000 demonstrators marched on Government House at Liberty Square in Darwin, Northern Territory, Australia where they burnt an effigy of the Administrator of the Northern Territory, John Gilruth, and demanded his resignation."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1862,
   "text": "American Civil War: Union General Ulysses S. Grant issued General Order No. 11, expelling Jews from Tennessee, Mississippi, and Kentucky.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1790,
   "text": "The Aztec sun stone (pictured), now a modern symbol of Mexican culture, was excavated in the Zócalo, the main square of Mexico City.",
   "context": [
    "The Aztec sun stone is a late post-classic Mexica sculpture housed in the National Anthropology Museum in Mexico City, and is perhaps the most famous work of Mexica sculpture. It measures 3.6 metres (12 ft) in diameter and 98 centimetres (39 in) thick, and weighs 24,590 kg (54,210 lb). Shortly after the Spanish conquest, the monolithic sculpture was buried in the Zócalo, the main square of Mexico City. It was rediscovered on 17 December 1790 during repairs on the Mexico City Cathedral. Following its rediscovery, the sun stone was mounted on an exterior wall of the cathedral, where it remained until 1885. Early scholars initially thought that the stone was carved in the 1470s, though modern research suggests that it was carved some time between 1502 and 1521."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1583,
   "text": "Cologne War: Forces under Ernest of Bavaria defeated Gebhard Truchsess von Waldburg's troops at the siege of Godesberg.",
   "context": [
    "The Cologne War was a conflict between Protestant and Catholic factions that devastated the Electorate of Cologne, a historical ecclesiastical principality of the Holy Roman Empire, within present-day North Rhine-Westphalia, in Germany. The war occurred within the context of the Protestant Reformation in Germany and the subsequent Counter-Reformation, and concurrently with the Dutch Revolt and the French Wars of Religion."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 942,
   "text": "William Longsword of Normandy was ambushed and assassinated by supporters of Arnulf I, Count of Flanders, while both were at a peace conference to settle their differences.",
   "context": [
    "William Longsword was the second ruler of Normandy, from 927 until his assassination in 942."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 546,
   "text": "Gothic War: Rome was sacked by the Ostrogoths led by Totila after a year-long siege.",
   "context": [
    "The Gothic War between the Byzantine Empire during the reign of Emperor Justinian I and the Ostrogoths (Goths) took place from 535 to 554 in the Italian Peninsula, Dalmatia, Sardinia, Sicily, and Corsica. It was the last of the Gothic wars against the Byzantine Empire. The war had its roots in Justinian's ambition to recover the provinces of the former Western Roman Empire, which had been lost to invading barbarian tribes during the Migration Period."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Cash cow (פרת מזומנים)",
  "Vintage (וינטג')",
  "Hockey-stick growth (צמיחת מקל הוקי)",
  "Dogfooding (אכילת מזון הכלבים של עצמך)"
 ]
}
</input>