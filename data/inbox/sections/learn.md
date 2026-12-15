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
   "year": 2019,
   "text": "Citizenship Amendment Act protests: 10 to 15 local women blockaded a major road in Delhi, India, to protest the exclusion of Muslims from the amended Citizenship Act.",
   "context": [
    "Protests occurred after the Citizenship Amendment Act (CAA) was enacted by the Government of India on 12 December 2019. The move sparked widespread national and overseas ongoing protests against the act and its associated proposals of the National Register of Citizens (NRC). The protests first began in Assam and spread swiftly to other states such as Delhi, Meghalaya, Arunachal Pradesh, and Tripura on 4 December 2019. Protests broke out rapidly across the country, although the concerns of the protesters in various regions varied."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2013,
   "text": "The South Sudanese Civil War began when three opposition leaders voted to boycott the meeting of the National Liberation Council in Juba.",
   "context": [
    "The South Sudanese Civil War was a multi-sided civil war in South Sudan fought from 2013 to 2018 between government and opposition forces. The civil war caused rampant human rights abuses, including forced displacement, ethnic massacres, and killings of journalists by various parties. Since the war's end, South Sudan has been governed by a coalition formed by leaders of the former warring factions, Salva Kiir and Riek Machar. The country continues to recover from the war while experiencing ongoing and systemic ethnic violence."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1981,
   "text": "The Iraqi Shia Islamist group al-Dawa carried out one of the first modern suicide bombings, targeting the Iraqi embassy in Beirut, Lebanon, resulting in 61 deaths and at least 100 injuries.",
   "context": [
    "Shia Islam is the second-largest branch of Islam. It is rooted in the belief that the Islamic prophet Muhammad explicitly designated his cousin and son-in-law Ali ibn Abi Talib as his rightful political successor (caliph) and the divinely guided spiritual leader of the Muslim community (imam). Shia Muslims maintain that Ali's divine right to leadership was unjustly usurped at the meeting of Saqifa, where certain companions of Muhammad apparently acted against the Prophet's mandate to appoint Abu Bakr as caliph. While Sunni Muslims accept the rule of Abu Bakr, Umar, and Uthman, Shia Muslims honour what they perceive to be the Prophet's wishes, recognizing Ali alone as Muhammad's true and legitimate successor."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1970,
   "text": "The Soviet spacecraft Venera 7 touched down on the surface of Venus, making the first successful landing of a spacecraft on another planet.",
   "context": [
    "Venera 7 was a Soviet spacecraft, part of the Venera series of probes to Venus. When it landed on the Venusian surface on 15 December 1970, it became the first spacecraft to execute a successful soft landing on another planet and the first to transmit data from there back to Earth."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1961,
   "text": "Former Nazi leader Adolf Eichmann was sentenced to death after being found guilty on fifteen criminal charges, including war crimes and crimes against humanity.",
   "context": [
    "Otto Adolf Eichmann was a German-Austrian official of the Nazi Party, an officer of the Schutzstaffel (SS), a convicted war criminal, and one of the major organizers of the Holocaust. He participated in the January 1942 Wannsee Conference, at which the implementation of the genocidal Final Solution to the Jewish Question was planned. Following this, he was tasked by SS-Obergruppenführer Reinhard Heydrich with facilitating and managing the logistics involved in the mass deportation of millions of Jews to Nazi ghettos and Nazi extermination camps across German-occupied Europe. He was captured and detained by the Allies in 1945, but he escaped and eventually settled in Argentina. In May 1960, he was tracked down and abducted by Israel's Mossad intelligence agency and put on trial before a special tribunal of the Jerusalem District Court. The highly publicised Eichmann trial resulted in his conviction in Jerusalem, following which he was executed by hanging in 1962."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1945,
   "text": "The US-led occupying forces ordered the government of Japan to cease state support for Shinto.",
   "context": [
    "The Supreme Commander for the Allied Powers, or SCAP, was the title held by General Douglas MacArthur during the United States–led Allied occupation of Japan following World War II. It issued SCAP Directives to the Japanese government, aiming to suppress its \"militaristic nationalism\". The position was created at the start of the occupation of Japan on August 14, 1945. It was originally styled the Supreme Commander of the Allied Powers."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1943,
   "text": "World War II: Australian and American forces (pictured) began the Battle of Arawe against Japanese forces on New Britain as a diversion before a larger landing at Cape Gloucester.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, and Japan were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1939,
   "text": "The American historical epic film Gone With the Wind, adapted from Margaret Mitchell's Pulitzer Prize–winning novel of the same name, premiered in Atlanta, Georgia.",
   "context": [
    "Epic films are films which have large scale, sweeping scope, and spectacle. The term is slightly ambiguous, sometimes designating a film genre and at other times simply big-budget films. Like epics in the classical literary sense, an epic film is often focused on a heroic character. An epic's ambitious nature helps to set it apart from other genres such as the period piece or adventure film."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1906,
   "text": "The Great Northern, Piccadilly and Brompton Railway (promotional poster pictured), a 14.17-kilometre-long (8.80 mi) deep-level underground tube railway connecting Hammersmith and Finsbury Park, London, opened.",
   "context": [
    "The Great Northern, Piccadilly and Brompton Railway (GNP&BR), also known as the Piccadilly tube, was a railway company established in 1902 that constructed a deep-level underground \"tube\" railway in London, England. The GNP&BR was formed through a merger of two older companies, the Brompton and Piccadilly Circus Railway (B&PCR) and the Great Northern and Strand Railway (GN&SR). It also incorporated part of a tube route planned by a third company, the District Railway (DR). The combined company was a subsidiary of the Underground Electric Railways Company of London (UERL)."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1871,
   "text": "Sixteen-year-old Ella Stewart sent the first telegraphed message from Arizona Territory.",
   "context": [
    "Eliza Luella \"Ella\" Stewart Udall was an American telegraphist and entrepreneur. Recruited by Brigham Young in 1870 and stationed at the Deseret Telegraph Company office in Pipe Spring in 1871, Udall was the first telegraph operator in Arizona Territory."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1864,
   "text": "American Civil War: Union troops defeated the Army of Tennessee, one of the largest Confederate forces, at the Battle of Nashville.",
   "context": [
    "The American Civil War was fought in the United States between the Union and the Confederacy, which was formed in 1861 by Southern states that had seceded from the Union to preserve the institution of slavery. The South saw slavery as threatened because of the election of Abraham Lincoln as president in 1860, the abolitionist movement, and the growing electoral power of the North. The war ended with a Union victory, dissolution of the Confederacy and the national abolition of slavery, freeing four million African Americans."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1796,
   "text": "War of the First Coalition: The French navy launched an expedition to Ireland to assist the Society of United Irishmen in a rebellion against the British.",
   "context": [
    "The War of the First Coalition was a set of wars between a coalition of several European powers and France fought from 1792 to 1797. The coalition was only loosely allied and fought without much coordination; each power wanted to annex a different part of France should they defeat the French, something that never occurred."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1791,
   "text": "The first ten amendments to the United States Constitution, collectively known as the Bill of Rights, were ratified.",
   "context": [
    "Thirty-three amendments to the Constitution of the United States have been proposed by the United States Congress and sent to the states for ratification since the Constitution was put into operation on March 4, 1789. Twenty-seven of those, having been ratified by the requisite number of states, are now part of the Constitution."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1778,
   "text": "American Revolutionary War: At the Battle of St. Lucia, the Royal Navy prevented French Navy ships from reaching their garrison on Saint Lucia in the West Indies.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1025,
   "text": "Constantine VIII (depicted) became the sole Byzantine emperor, 63 years after being crowned co-emperor.",
   "context": [
    "Constantine VIII was de jure Byzantine emperor from 962 until his death. He was the younger son of Emperor Romanos II and Empress Theophano. He was nominal co-emperor from 962, successively with his father; his stepfather, Nikephoros II Phokas; his uncle, John I Tzimiskes; and his brother, Basil II. Basil's death in 1025 left Constantine as the sole emperor. He occupied the throne for 66 years in total, making him de jure the longest-reigning amongst all Roman emperors since Augustus."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 687,
   "text": "Sergius was elected pope, ending the last disputed period of sede vacante during the Byzantine Papacy.",
   "context": [
    "Pope Sergius I was the bishop of Rome from 15 December 687 to his death on 8 September 701, and is revered as a saint by the Roman Catholic Church. He was elected at a time when two rivals, Paschal and Theodore, were locked in a dispute about which of them should become pope. His papacy was dominated by his response to the Quinisext Council, the canons of which he steadfastly refused to accept. Thereupon Emperor Justinian II ordered Sergius's arrest, but the Roman people and the Italian militia of the exarch of Ravenna refused to allow the exarch to bring Sergius to Constantinople."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 533,
   "text": "Byzantines led by Belisarius defeated the Vandal King Gelimer at the Battle of Tricamarum, completing the \"Reconquest of North Africa\" under Byzantine Emperor Justinian I.",
   "context": [
    "Flavius Belisarius was a military commander of the Byzantine Empire under Emperor Justinian I. Belisarius was instrumental in the reconquest of much of the Mediterranean territory belonging to the former Western Roman Empire, which had been lost less than a century prior. He is considered one of the greatest military commanders of Byzantium and in history generally."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Dogfooding (אכילת מזון הכלבים של עצמך)",
  "Moral hazard (סיכון מוסרי)",
  "Melt-up (עלייה קדחתנית)",
  "Betting the farm (להמר על הכל)",
  "Working Capital (הון חוזר)",
  "Pull-Forward Demand (הקדמת ביקוש)",
  "Low-Hanging Fruit (פרי בשל בהישג יד)"
 ]
}
</input>