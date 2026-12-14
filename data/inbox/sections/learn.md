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
   "year": 2025,
   "text": "Filmmakers Rob Reiner and Michele Singer Reiner are stabbed to death in their Brentwood, Los Angeles residence.",
   "context": [
    "Robert Reiner was an American filmmaker, actor, and political activist. He directed a series of acclaimed studio films in a career that spanned comedy, drama, romance, and documentary. Throughout his 6 decade career, Reiner received numerous accolades, including winning three Primetime Emmy Awards and a Hugo Award, as well as nominations for an Academy Award, a BAFTA Award, and nine Golden Globe Awards. He was honored with a star on the Hollywood Walk of Fame in 1999 and received the Chaplin Gala Tribute at the Film at Lincoln Center in 2014. Four of his films have been inducted into the National Film Registry."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2012,
   "text": "A 20-year-old gunman shot twenty children and six adult staff members in a mass shooting at Sandy Hook Elementary School in Newtown, Connecticut.",
   "context": [
    "On December 14, 2012, a mass shooting occurred at Sandy Hook Elementary School in Newtown, Connecticut, in which 20-year-old Adam Lanza killed 26 people—20 first-grade children and six staff members—before killing himself. Lanza had earlier fatally shot his mother at their home before driving to the school, where he forced entry by shooting out a window near the locked front entrance. He was armed with a semi-automatic rifle and two handguns and killed the victims within about five minutes before shooting himself as police arrived. It remains the deadliest mass shooting at a K–12 school in U.S. history, and the fourth-deadliest mass shooting by a single perpetrator in the nation."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2008,
   "text": "Iraq War: Shoes were tossed at U.S. president George W. Bush during his joint press conference with Iraqi prime minister Nouri al-Maliki in Baghdad.",
   "context": [
    "The Iraq War, also referred to as the Second Gulf War, was a protracted armed conflict in Iraq from 2003 to 2011. It began in March 2003 with the invasion by a United States–led coalition, which resulted in the overthrow of the Ba'athist government of Saddam Hussein. During the US occupation of Iraq, the conflict persisted as an insurgency that arose against coalition forces and the newly established Iraqi government. US forces were officially withdrawn in 2011. In 2014, the US became re-engaged in Iraq, leading a new coalition under Combined Joint Task Force – Operation Inherent Resolve, as the conflict evolved into the ongoing Islamic State insurgency."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1999,
   "text": "Torrential rains caused flash floods in the Venezuelan state of Vargas, resulting in tens of thousands of deaths, the destruction of thousands of homes, and the complete collapse of the state's infrastructure.",
   "context": [
    "The Vargas tragedy was a natural disaster that occurred in Vargas State, Venezuela, on 15 December 1999, when torrential rains caused flash floods and debris flows that killed tens of thousands of people, destroyed thousands of homes, and led to the complete collapse of the state's infrastructure. According to relief workers, the neighborhood of Los Corales was buried under 3 meters (9.8 ft) of mud and a high percentage of homes were simply swept into the ocean. Entire towns including Cerro Grande and Carmen de Uria completely disappeared. As much as 10% of the population of Vargas died during the event. A deadlier natural disaster would not occur until the 2003 Bam earthquake. According to Guinness World Records, it is the deadliest mudslide ever recorded."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1998,
   "text": "Kosovo War: Yugoslav forces ambushed a group of Kosovo Liberation Army militants attempting to smuggle weapons into Yugoslavia from Albania.",
   "context": [
    "The Kosovo War was an armed conflict in Kosovo that lasted from 28 February 1998 until 11 June 1999. It was fought between the forces of the Federal Republic of Yugoslavia (FRY), which controlled Kosovo before the war, and the Kosovo Albanian separatist militia known as the Kosovo Liberation Army (KLA). The conflict ended when the North Atlantic Treaty Organization (NATO) intervened by beginning air strikes in March 1999, which resulted in Yugoslav forces withdrawing from Kosovo."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1992,
   "text": "War in Abkhazia: A helicopter carrying evacuees was shot down during the siege of Tkvarcheli, resulting in at least 52 deaths and catalysing more concerted Russian military intervention on behalf of Abkhazia.",
   "context": [
    "The War in Abkhazia was fought between Georgian government and paramilitary forces, and a coalition of Abkhaz separatist forces and North Caucasian militants between 1992 and 1993. Ethnic Georgians who lived in Abkhazia fought largely on the side of Georgian government forces. Ethnic Armenians, who formed the Bagramyan Battalion and Russians within Abkhazia's population largely supported the Abkhazians and many fought on their side. The separatists received support from thousands of North Caucasian and Cossack militants and from the Russian military forces stationed in and near Abkhazia. Ukrainian volunteers fought on the Georgian side. The conflict coincided with the civil war within Georgia proper, where supporters of the ousted president Zviad Gamsakhurdia clashed with the post-coup government led by Eduard Shevardnadze."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1972,
   "text": "Upon completing the third extra-vehicular activity of Apollo 17, American astronaut Gene Cernan became the last person to date to walk on the Moon.",
   "context": [
    "Extravehicular activity (EVA) is any activity performed by an astronaut in outer space outside of a spacecraft. This includes spacewalks, lunar or planetary surface exploration, and stand-up EVAs (SEVAs) where astronauts stand through an open hatch without fully leaving the spacecraft. EVAs have been conducted by the Soviet Union/Russia, the United States, and China, with astronauts from Canada, Japan, the United Arab Emirates, and the European Space Agency also participating in EVAs conducted by those nations. Since there is no atmosphere in space, the astronaut is completely dependent on the space suit for environmental support."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1960,
   "text": "Australian cricketer Ian Meckiff was run out on the last day of the first Test match between Australia and the West Indies, resulting in the first tied Test in cricket history.",
   "context": [
    "Ian Meckiff is an Australian former cricketer who represented Australia in 18 Test matches between 1957 and 1963. A left-arm fast bowler, he is best known for two matters that were unrelated to his skill as a player: he was the batsman run out by Joe Solomon in 1960, causing the first Tied Test in cricket history; and in December 1963, his career was sensationally ended when he was called for throwing in the First Test against South Africa by Australian umpire Col Egar. During the late 1950s and early 1960s, there had been a media frenzy about the perceived prevalence of illegal bowling actions in world cricket. The controversy and speculation that dogged Meckiff in the years preceding his final match caused sections of the cricket community to believe that he had been made a scapegoat by the Australian cricket authorities to prove their intent to stamp out throwing."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1948,
   "text": "American physicists Thomas T. Goldsmith Jr. and Estle Ray Mann were awarded a patent for their cathode-ray tube amusement device, the first interactive electronic game.",
   "context": [
    "Thomas Toliver Goldsmith Jr. was an American television pioneer, the co-inventor of the cathode-ray tube amusement device, and a professor of physics at Furman University."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1925,
   "text": "Wozzeck (poster pictured) by composer Alban Berg, described as the first atonal opera, premiered at the Berlin State Opera.",
   "context": [
    "Wozzeck is the first opera by Austrian composer Alban Berg, created between 1914 and 1922 and premiered on 14 December 1925 at the Berlin State Opera. Based on Georg Büchner's play Woyzeck (1836), it depicts a soldier's tragic slide into madness and murder amid militarism and social oppression."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1918,
   "text": "Giacomo Puccini's comic opera Gianni Schicchi premiered at the Metropolitan Opera in New York City.",
   "context": [
    "Giacomo Antonio Domenico Michele Secondo Maria Puccini was an Italian composer known primarily for his operas. Widely regarded as the greatest and most successful proponent of Italian opera after Verdi, he was descended from a long line of composers, stemming from the late Baroque era. Though his early work was firmly rooted in traditional late-nineteenth-century Romantic Italian opera, it later developed in the realistic verismo style, of which he became one of the leading exponents."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1913,
   "text": "Haruna (pictured), the fourth and last Japanese battlecruiser of the Kongō class, was launched and went on to serve in both world wars.",
   "context": [
    "Haruna  was a warship of the Imperial Japanese Navy during World War I and World War II. Designed by the British naval engineer George Thurston, she was the fourth and last battlecruiser of the Kongō class, amongst the most heavily armed ships of their type in any navy when built. Laid down in 1912 at the Kawasaki Shipyards in Kobe, Haruna was formally commissioned in 1915 on the same day as her sister ship, Kirishima."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1911,
   "text": "Norwegian explorer Roald Amundsen and his team (pictured) became the first people to reach the South Pole.",
   "context": [
    "Roald Engelbregt Gravning Amundsen was a Norwegian explorer of polar regions. He was a key figure of the period known as the Heroic Age of Antarctic Exploration."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1863,
   "text": "American Civil War: The Battle of Bean's Station, the final battle of the Knoxville campaign, was fought in Grainger County, Tennessee.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1836,
   "text": "The Toledo War, a mostly bloodless territorial dispute between Ohio and the Michigan Territory, was unofficially ended with a resolution passed by the controversial \"Frostbitten Convention\".",
   "context": [
    "The Toledo War (1835–1836), also known as the Michigan–Ohio War or Ohio–Michigan War, was a boundary dispute between the state of Ohio and the adjoining Michigan Territory over the Toledo Strip. Control of the Maumee River's mouth was seen by both parties as a valuable economic asset, due to the inland shipping opportunities that it offered and the good farmland to the west."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1814,
   "text": "War of 1812: The Royal Navy seizes control of Lake Borgne, Louisiana.",
   "context": [
    "The War of 1812 was a conflict initiated by the United States against the United Kingdom and its allies fought mainly in North America and at sea during the wider Napoleonic Wars. The United States declared war on Britain on 18 June 1812. Although peace terms were agreed upon in the December 1814 Treaty of Ghent, the war did not officially end until the peace treaty was ratified by the United States Senate on 17 February 1815."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1650,
   "text": "English domestic servant Anne Greene survived being hanged for infanticide.",
   "context": [
    "Anne Greene was an English domestic servant who was accused of committing infanticide in 1650. She is known for surviving her attempted execution by hanging, being revived by physicians from the University of Oxford."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 835,
   "text": "In the Sweet Dew incident, Emperor Wenzong of the Tang dynasty conspired to kill the powerful eunuchs of the Tang court, but the plot was foiled.",
   "context": [
    "The Sweet Dew incident or Ganlu incident was a failed coup on 14 December 835 by Emperor Wenzong of the Chinese Tang dynasty to seize power from the eunuchs. The emperor planned to kill the eunuchs with the aid of the chancellor Li Xun and the general Zheng Zhu. The eunuchs learned of the plot and solidified their control with a counter-coup; Li, Zheng, many of their followers, and other officials were killed."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Betting the farm (להמר על הכל)",
  "Working Capital (הון חוזר)",
  "Pull-Forward Demand (הקדמת ביקוש)",
  "Low-Hanging Fruit (פרי בשל בהישג יד)",
  "Economic moat (חפיר כלכלי)",
  "First-mover advantage (יתרון הנע הראשון)",
  "Boil the frog (לבשל את הצפרדע)"
 ]
}
</input>