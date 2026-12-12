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
   "year": 2012,
   "text": "North Korea made its first successful satellite launch, as Kwangmyŏngsŏng-3 Unit 2 reached orbit.",
   "context": [
    "Kwangmyŏngsŏng-3 Unit 2 was the first satellite successfully launched from North Korea, an Earth observation spacecraft that was launched on 12 December 2012, 00:49 UTC, in order to replace the original Kwangmyŏngsŏng-3, which failed to reach orbit on 13 April 2012. The United Nations Security Council condemned the satellite launch, regarding it as a violation of the ban on North Korean ballistic missile tests, as the rocket technology is the same."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2000,
   "text": "The U.S. Supreme Court halted the recount of ballots cast in Florida for the presidential election, effectively making George W. Bush the winner against Al Gore.",
   "context": [
    "The Supreme Court of the United States (SCOTUS) is the highest court in the federal judiciary of the United States. It has ultimate appellate jurisdiction over all U.S. federal court cases, and over state court cases that turn on questions of U.S. constitutional or federal law. It also has original jurisdiction over a narrow range of cases, specifically \"all Cases affecting Ambassadors, other public Ministers and Consuls, and those in which a State shall be Party\". In 1803, the court asserted the power of judicial review, the ability to invalidate a statute for violating a provision of the Constitution. It is also able to strike down presidential directives for violating either the Constitution or statutory law."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1988,
   "text": "Three trains collided near Clapham Junction railway station in London, killing 35 people and injuring 484 others.",
   "context": [
    "The Clapham Junction rail crash occurred on the morning of 12 December 1988, when a crowded British Rail passenger train crashed into the rear of another train that had stopped at a signal just south of Clapham Junction railway station in London, England, and subsequently sideswiped an empty train travelling in the opposite direction. A total of 35 people died in the collision, while 484 were injured in what is Britain's seventh worst rail disaster in terms of death toll."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1979,
   "text": "A magnitude-8.2 earthquake struck just off the shore of Tumaco, Colombia, causing at least 300 deaths, mostly by the resulting tsunami.",
   "context": [
    "An earthquake occurred at 02:59 local time on 12 December 1979, with the epicenter just offshore from the border between Ecuador and Colombia, near the port city of Tumaco. With a moment magnitude of 8.2 and a maximum Mercalli intensity of IX (Violent), it triggered a major tsunami, which was responsible for most of the estimated 300–600 deaths. The hardest hit area was Colombia's Nariño Department."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1969,
   "text": "The Greek junta announced its withdrawal from the Council of Europe after the junta was found guilty of torture and other human-rights violations by the European Commission of Human Rights.",
   "context": [
    "The Greek junta or Regime of the Colonels was a right-wing military junta that ruled Greece from 1967 to 1974. On 21 April 1967, a group of colonels overthrew a caretaker government a month before scheduled elections which Georgios Papandreou's Centre Union was favoured to win."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1964,
   "text": "Jomo Kenyatta became the first president of the Republic of Kenya.",
   "context": [
    "Jomo Kenyatta was a Kenyan anti-colonial activist and politician who governed Kenya as its Prime Minister from 1963 to 1964 and then as its first President from 1964 to his death in 1978. He played a significant role in the transformation of Kenya from a colony of the British Empire into an independent republic. Ideologically an African nationalist and a conservative, he led the Kenya African National Union (KANU) party from 1961 until his death."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1942,
   "text": "World War II: German troops began Operation Winter Storm, an attempt to relieve encircled Axis forces during the Battle of Stalingrad.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1941,
   "text": "The Holocaust: At a Nazi Party meeting in the Reich Chancellery, Adolf Hitler declared the imminent destruction of the Jewish people.",
   "context": [
    "The Holocaust, known in Hebrew as the Shoah, was the genocide of European Jews during World War II. From 1941 to 1945, Nazi Germany and its collaborators systematically murdered around six million Jews across German-occupied Europe, approximately two-thirds of Europe's Jewish population. The murders were committed primarily through mass shootings across Eastern Europe and poison gas chambers in extermination camps, chiefly Auschwitz-Birkenau, Treblinka, Belzec, Sobibor, Chełmno and Majdanek death camps in occupied Poland. Concurrent Nazi persecutions killed millions of other non-Jewish civilians and prisoners of war (POWs); the term Holocaust is sometimes used to include the murder and persecution of non-Jewish groups, such as the Romani and Soviet POWs."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1939,
   "text": "The Royal Navy destroyer HMS Duchess (pictured) collided with HMS Barham, the battleship she was escorting, and Duchess sank with heavy loss of life.",
   "context": [
    "The Royal Navy (RN) is the naval warfare force of the United Kingdom, responsible for defending the country, the Crown Dependencies, and the Overseas Territories from naval attack or invasion. It is a component of His Majesty's Naval Service, and its officers hold their commissions from the King. Although warships were used by English and Scottish kings from the early medieval period, the first major maritime engagements were fought in the Hundred Years' War against France. The modern Royal Navy traces its origins to the English Navy of the early 16th century, making it the oldest of the United Kingdom's armed services. It is consequently known as the Senior Service."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1936,
   "text": "Republic of China leader Chiang Kai-shek (pictured) was kidnapped by Marshal Chang Hsueh-liang, a former warlord of Manchuria.",
   "context": [
    "The Republic of China established its governance over mainland China on 1 January 1912 following the Xinhai Revolution, which overthrew the Manchu-led Qing dynasty and ended China's imperial history. The Beiyang government in Beijing was the internationally recognized government of the ROC from 1912 to 1928, with regional warlords occupying parts of the country after the death of Beiyang leader Yuan Shikai in 1916. In 1926, the Kuomintang (KMT) launched the Northern Expedition, which eventually reunified the country in 1928. The KMT established the Nationalist government and governed the ROC as a one-party state with Nanjing as the capital. In 1949, the KMT was defeated in the Chinese Civil War by the Chinese Communist Party (CCP) and the ROC government retreated to Taiwan, where it remains to date. The ROC is recorded as a founding member of both the League of Nations and the United Nations. It claimed 11.4 million km2 (4.4 million sq mi) of territory, and its population of 541 million in 1949 made it the most populous country in the world."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1911,
   "text": "The final Delhi Durbar, a mass assembly at Coronation Park to mark the succession of an emperor or empress of India, was held.",
   "context": [
    "The Delhi Durbar was the imperial mass assembly organized by the British Raj at Coronation Park, Delhi, India, to mark the accession of an emperor or empress of India. The ceremonial name was derived from the Persian term, durbar. Also known as the Imperial Durbar, it was held three times, in 1877, 1903, and 1911, at the height of the British Empire. The 1911 Durbar was the only one that a sovereign, George V, attended; at the earlier Durbars, the monarch was represented by their viceroy. A Durbar was contemplated in 1937 or 1938 for George VI, the last emperor, but was deferred, primarily on account of the burgeoning independence movement growing in the British Raj. The Durbar was rendered obsolete by the emergence of India and Pakistan as independent nations following World War II."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1866,
   "text": "A series of explosions caused by flammable gases ripped through a coal mine in South Yorkshire, killing 361 people in England's worst mining disaster.",
   "context": [
    "The Oaks explosion, which happened at a coal mine in South Yorkshire on 12 December 1866, remains the worst mining disaster in England. A series of explosions caused by firedamp ripped through the underground workings at the Oaks Colliery at Hoyle Mill near Stairfoot in Barnsley killing 361 miners and rescuers. It was the worst mining disaster in the United Kingdom until the 1913 Senghenydd explosion in Wales."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1388,
   "text": "Unable to defend her possessions, Maria of Enghien sold the lordship of Argos and Nauplia to the Republic of Venice.",
   "context": [
    "Mary of Enghien, also known as Maria d'Enghien, was ruling Countess of Lecce from 1384 to 1446 and Queen of Naples and titular Queen of Sicily, Jerusalem and Hungary from 1406 to 1414 by marriage to Ladislaus of Naples."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 627,
   "text": "At the Battle of Nineveh, the Byzantine army under Emperor Heraclius defeated the forces of Sasanian emperor Khosrow II, commanded by Rhahzadh, near present-day Mosul, Iraq.",
   "context": [
    "The Battle of Nineveh was the climactic battle of the Byzantine–Sasanian War of 602–628."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Boil the frog (לבשל את הצפרדע)",
  "Loss leader (מוצר מכירת הפסד)",
  "Earnout (תשלום מותנה בתוצאות)",
  "Move the goalposts (להזיז את קווי השער)",
  "Blended rate (שיעור ממוצע משוקלל)",
  "Growing into your valuation (לצמוח לתוך השווי)",
  "When the music stops (כשהמוזיקה נפסקת)"
 ]
}
</input>