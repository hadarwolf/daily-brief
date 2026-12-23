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
   "year": 2008,
   "text": "The Guinean military engineered a coup d'état, announcing that it planned to rule the country for two years prior to a new presidential election.",
   "context": [
    "The  Guinean Armed Forces are the armed forces of Guinea. They are responsible for the territorial security of Guinea's border and the defence of the country against external attack and aggression."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 1997,
   "text": "The Pioneer Helmet, one of only six Anglo-Saxon helmets to be discovered, was first placed on public display.",
   "context": [
    "The Pioneer Helmet, is an Anglo-Saxon helmet from the late seventh century found in Wollaston, Northamptonshire, United Kingdom. The boar-crested helmet was discovered during a March 1997 excavation before the land was to be mined for gravel and was part of the grave of a young man. Other objects in the grave, such as a hanging bowl and a pattern welded sword, suggest that it was the burial mound of a high-status warrior."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1990,
   "text": "About 88 percent of eligible voters in Slovenia voted to secede from the Socialist Federal Republic of Yugoslavia.",
   "context": [
    "An independence referendum was held in the Republic of Slovenia on 23 December 1990. Both the ruling center-right coalition and the left-wing opposition supported the referendum and called on voters to support Slovenian independence."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1984,
   "text": "An engine fire caused Aeroflot Flight 3519 to crash shortly after takeoff from Krasnoyarsk, USSR, killing all but one of the 111 people on board.",
   "context": [
    "Aeroflot Flight 3519 was a scheduled flight operated by a Tupolev Tu-154 from Krasnoyarsk Airport in Krasnoyarsk, Soviet Union, to Irkutsk Airport in Irkutsk, Soviet Union. On December 23, 1984, the aircraft flying this route crashed due to an engine failure. 110 occupants died; one passenger survived the accident."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1958,
   "text": "Tokyo Tower, then the world's tallest freestanding tower, opened.",
   "context": [
    "Tokyo Tower , also known by its official name Japan Radio Tower is a communications and observation tower in the district of Shiba-koen in Minato, Tokyo, Japan, completed in 1958. At 332.9 meters, it was the tallest tower in Japan until the construction of Tokyo Skytree in 2012. It is a lattice tower inspired by the Eiffel Tower, and is painted white and international orange to comply with air safety regulations."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1957,
   "text": "Leading the Australia national cricket team, Ian Craig became the youngest-ever Test cricket captain at the time.",
   "context": [
    "The Australia men's national cricket team represents Australia in international cricket. Along with England, it is the joint oldest team in Test cricket history, playing and winning the first ever Test match in 1877; the team also plays One-Day International and Twenty20 International cricket, participating in both the first ODI, against England in the 1970–71 season and the first T20I, against New Zealand in the 2004–05 season, winning both games. The team draws its players from teams playing in the Australian domestic competitions – the Sheffield Shield, the Australian domestic limited-overs cricket tournament and the Big Bash League. Australia are the current ICC Cricket World Cup champions. They are generally regarded as the most successful national team in the history of cricket."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1954,
   "text": "Drs. Joseph E. Murray, J. Hartwell Harrison and others at the  Peter Bent Brigham Hospital in Boston performed the first successful case of kidney transplantation.",
   "context": [
    "Joseph Edward Murray was an American plastic surgeon who was awarded the Nobel Prize in Physiology or Medicine in 1990 with E. Donnall Thomas for \"their discoveries concerning organ and cell transplantation in the treatment of human disease.\""
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1919,
   "text": "The Sex Disqualification (Removal) Act was enacted, lifting most of the existing common-law restrictions on women in the United Kingdom.",
   "context": [
    "The Sex Disqualification (Removal) Act 1919 was an act of the Parliament of the United Kingdom. It became law when it received royal assent on 23 December 1919. The act enabled women to join the professions and professional bodies, to sit on juries and be awarded degrees. It was a government compromise, a replacement for a more radical private members' bill, the Women's Emancipation Bill."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1916,
   "text": "First World War: Allied forces gained a strategic victory at the Battle of Magdhaba on the Sinai Peninsula.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1888,
   "text": "Dutch painter Vincent van Gogh (pictured), during a bout of mental illness, severed part of his left ear and gave it to a woman in a brothel in Arles, France.",
   "context": [
    "Vincent Willem van Gogh was a Dutch Post-Impressionist painter who is among the most famous and influential figures in the history of Western art. In just over a decade he created about 2,100 artworks, including around 860 oil paintings, most of them in the last two years of his life. They include landscapes, still lifes, portraits and self-portraits, and are characterised by bold colours and dramatic, impulsive and expressive brushwork that contributed to the foundations of modern art. His suicide at age 37 followed years of mental illness and poverty."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1823,
   "text": "A Visit from St. Nicholas, also known as The Night Before Christmas, was first published anonymously; authorship was later attributed to Clement Clarke Moore.",
   "context": [
    "\"A Visit from St. Nicholas\" is a poem, first published anonymously under the title \"Account of a Visit from St. Nicholas\", in 1823. Authorship has been attributed to Clement Clarke Moore, who claimed authorship in 1837; but it has also been suggested that Henry Livingston Jr. wrote it."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1815,
   "text": "Jane Austen's novel Emma was first published, the last novel released during her lifetime.",
   "context": [
    "Jane Austen was an English writer known primarily for her six novels, which implicitly interpret, critique, and comment on the English landed gentry at the end of the 18th century."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1783,
   "text": "George Washington resigned as commander-in-chief of the Continental Army at the Maryland State House in Annapolis (painting shown).",
   "context": [
    "George Washington was a Founding Father and the first president of the United States, serving from 1789 to 1797. As commander of the Continental Army, Washington led Patriot forces to victory in the American Revolutionary War against the British Empire. He is commonly known as the Father of His Country for his role in bringing about American independence."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1776,
   "text": "American Revolutionary War: American troops, overwhelmed by British reinforcements, retreated from the Battle of Iron Works Hill.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 583,
   "text": "Yohl Ikʼnal (signature pictured) acceded to the throne of the Maya city-state of Palenque.",
   "context": [
    "Yohl Ikʼnal, also known as Lady Kan Ik, Lady Kʼanal Ikʼnal, and sometimes rendered as Ix Yohl Ikʼnal, was queen regnant of the Maya city-state of Palenque. She acceded to the throne on 23 December 583 CE and ruled until her death in 604."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Burn the boats (לשרוף את הסירות)"
 ]
}
</input>