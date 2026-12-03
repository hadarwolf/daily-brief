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
   "text": "South Korean President Yoon Suk Yeol (pictured) declares martial law.",
   "context": [
    "Yoon Suk Yeol is a South Korean politician who served as the 13th President of South Korea from 2022 until his removal from office in 2025. A member of the People Power Party during his presidency, he had the shortest presidency as an elected leader in the country's democratic history. Yoon previously served as prosecutor general from 2019 to 2021. Yoon is currently serving a life sentence in prison after being convicted of heading an insurrection and other crimes."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2009,
   "text": "A suicide bombing in Mogadishu, Somalia, killed 25 people, including three ministers of the Transitional Federal Government.",
   "context": [
    "The 2009 Hotel Shamo bombing occurred at the Hotel Shamo in Mogadishu, Somalia, on 3 December 2009. The suicide bombing killed 25 people, including three ministers of the Transitional Federal Government, and injured 60 more, making it the deadliest attack in Somalia since the Beledweyne bombing on 18 June 2009 that claimed more than 30 lives."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1999,
   "text": "NASA lost contact with the Mars Polar Lander moments before it reached the atmosphere of Mars and disappeared.",
   "context": [
    "The National Aeronautics and Space Administration is an independent agency of the U.S. federal government responsible for the United States' civil space program, as well as research in aeronautics and space. Headquartered in Washington, D.C., NASA operates ten field centers across the US and is organized into three mission directorates: Human Spaceflight, Research and Technology, and Science. Established in 1958 amid the Space Race, NASA succeeded the National Advisory Committee for Aeronautics (NACA) to give the US space program a distinct civilian orientation focused on peaceful applications. Since then, it has led most American spaceflight programs, including Project Mercury, Project Gemini, the Apollo program, Skylab, the Space Shuttle, the International Space Station (ISS), and the ongoing multinational Artemis program."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1994,
   "text": "Sony released the PlayStation, the first computer entertainment platform to ship 100 million units.",
   "context": [
    "Sony Interactive Entertainment LLC (SIE) is an American video game and digital entertainment company of Japanese conglomerate Sony Group Corporation. It primarily operates the PlayStation brand of video game consoles and products. It is also the world's largest company in the video game industry based on its equity investments and revenue."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1990,
   "text": "Mary Robinson took office as the first female president of Ireland.",
   "context": [
    "Mary Therese Winifred Robinson is an Irish politician who served as the president of Ireland from December 1990 to September 1997. She was the country's first female president. Robinson had previously served as a senator in Seanad Éireann from 1969 to 1989, and as a councillor on Dublin Corporation from 1979 to 1983. Although she had been briefly affiliated with the Labour Party during her time as a senator, she became the first independent candidate to win the presidency and the first not to have had the support of Fianna Fáil. Following her time as president, Robinson became the United Nations High Commissioner for Human Rights from 1997 to 2002."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1979,
   "text": "Following the result of a two-day referendum, the current Constitution of Iran was adopted.",
   "context": [
    "A constitutional referendum was held in Iran on 2 and 3 December 1979, in which the new Islamic constitution was approved by 99.5% of voters."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1979,
   "text": "Eleven people were crushed in a human stampede at a concert by British rock band the Who in Cincinnati, Ohio, U.S.",
   "context": [
    "The Who concert disaster was a crowd disaster that occurred on December 3, 1979, when the English rock band the Who performed at Riverfront Coliseum in Cincinnati, Ohio, United States. Amidst confusion about the concert's start time, not all entry doors to the coliseum opened; a rush of concert-goers into the few open doors resulted in the deaths of 11 people."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1976,
   "text": "Jamaican reggae musician Bob Marley survived an assassination attempt by seven gunmen in Kingston.",
   "context": [
    "Reggae is a music genre that originated in Jamaica in the late 1960s. The term also refers to the modern popular music of Jamaica and its diaspora. The 1968 single by Toots and the Maytals titled \"Do the Reggay\" was the first popular song to use the word reggae, effectively naming the genre and introducing it to a global audience."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1971,
   "text": "With the Pakistani Air Force launching the unsuccessful pre-emptive airstrikes on several forward Indian Air Force airbases and radar installations, the 1971 India-Pakistan War begins and India also joins the Bangladesh Liberation War, siding with Bangladesh.",
   "context": [
    "The Pakistan Air Force (PAF) is the aerial warfare branch of the Pakistan Armed Forces, tasked primarily with the aerial defence of Pakistan, with a secondary role of providing air support to the Pakistan Army and Pakistan Navy when required, and a tertiary role of providing strategic airlift capability to Pakistan."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1968,
   "text": "American singer Elvis Presley's first television special and first live performance in seven years, Singer Presents ... Elvis, was broadcast by NBC.",
   "context": [
    "Elvis Aaron Presley was an American singer and actor. Referred to as the \"King of Rock and Roll\", Presley's energetic and sexually provocative performance style, combined with a mixture of influences across color lines during a transformative era in race relations, brought both great success and initial controversy."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1967,
   "text": "Cardiac surgeon Christiaan Barnard (pictured) performed the first successful human heart transplant on Louis Washkansky at Groote Schuur Hospital in Cape Town, South Africa.",
   "context": [
    "Cardiothoracic (CT) surgery is the field of medicine involved in surgical treatment of organs inside the thoracic cavity — generally treatment of conditions of the heart, lungs, and other pleural or mediastinal structures."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1959,
   "text": "The current flag and coat of arms of Singapore  were adopted, six months after the island became self-governing within the British Empire.",
   "context": [
    "The flag of Singapore was adopted in 1959, the year Singapore became self-governing within the British Empire. Designed by a government committee led by deputy prime minister Toh Chin Chye, it remained as the national flag upon the country's independence from Malaysia on 9 August 1965. The design is a horizontal bicolour of red above white, overlaid in the canton by a white crescent moon facing a pentagon of five small white five-pointed stars. The elements of the flag denote a young nation on the ascendant, universal brotherhood and equality, and national ideals."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1937,
   "text": "Rupert Bruce-Mitford, the spiritus rector of research on the Sutton Hoo ship burial, joined the British Museum.",
   "context": [
    "Rupert Leo Scott Bruce-Mitford was a British archaeologist and scholar. He spent the majority of his career at the British Museum, primarily as the keeper of the Department of British and Medieval Antiquities, and was particularly known for his work on the Sutton Hoo ship-burial. Described as the guiding spirit of such research, he oversaw the production of the monumental three-volume work The Sutton Hoo Ship-Burial, termed by the president of the Society of Antiquaries as \"one of the great books of the century\"."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1927,
   "text": "Putting Pants on Philip (video featured), the first official film featuring the British-American comedy duo Laurel and Hardy, was released.",
   "context": [
    "Putting Pants On Philip is a silent short film starring comedy duo Laurel and Hardy. Made in 1927, the short is identified by Wes D. Gehring as the actors' first \"official\" film together as a team."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1910,
   "text": "Freda Du Faur became the first woman to climb Aoraki / Mount Cook, the highest peak in New Zealand.",
   "context": [
    "Emmeline Freda Du Faur was an Australian mountaineer, credited as the first woman to climb New Zealand's tallest mountain, Aoraki / Mount Cook. Du Faur was a leading amateur climber of her day. She was the first female high mountaineer known to be active in New Zealand, although she never lived there."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1904,
   "text": "Himalia, Jupiter's largest irregular moon, was discovered by Charles Dillon Perrine at the Lick Observatory in California.",
   "context": [
    "Himalia, also known as Jupiter VI, is the largest irregular satellite of Jupiter. With a diameter of around 140 km (90 mi), it is the sixth largest Jovian satellite, after the four Galilean moons and Amalthea. It was discovered by Charles Dillon Perrine at the Lick Observatory on 3 December 1904 and is named after the nymph Himalia, who bore three sons of Zeus. It is the largest member of the Himalia group, a group of moons that orbit in the prograde direction around Jupiter, likely a collisional family originating from a captured asteroid."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1800,
   "text": "War of the Second Coalition: French forces defeated Austrian and Bavarian troops at the Battle of Hohenlinden, eventually resulting in the Austrians signing the Treaty of Lunéville.",
   "context": [
    "The War of the Second Coalition (1798–1802) was the second war between revolutionary France and a coalition of European monarchies, led by Britain, Austria and Russia, and including the Ottoman Empire, Portugal, Naples and various German monarchies. Prussia did not join the coalition, while Spain supported France."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1775,
   "text": "American Revolution: USS Alfred became the first vessel to fly the Continental Union Flag (precursor to the \"Stars and Stripes\"); the flag was hoisted by John Paul Jones.",
   "context": [
    "The American Revolution (1765–1789) was a political movement in the Thirteen Colonies of Great Britain. It began as a colonial rebellion and evolved into a revolution, the result of which was the creation of the United States following the colonies' victory in the American Revolutionary War (1775–1783) and British recognition of their sovereign independence in the Treaty of Paris. The Second Continental Congress, as the provisional government, established the Continental Army and appointed George Washington as its commander-in-chief in 1775. In May 1776, Congress voted to suppress all forms of Crown authority, to be replaced by locally created authority, and each state created a constitution. The Congress passed the Lee Resolution for independence on July 2 and unanimously adopted the Declaration of Independence on July 4 arguing for the separation based on \"inalienable rights\". The individual member states together created a shared sovereignty under the Articles of Confederation to facilitate international affairs and the promulgation of the war. Throughout most of the conflict the outcome appeared uncertain, but a decisive 1781 victory by combined French and Continental Army forces commanded by Washington in the Siege of Yorktown led King George III and the Fox–North coalition in government to negotiate the cessation of British colonial rule, and the acknowledgment of American sovereignty. A more centralized federal republic was created with the passage of the Constitution of the United States that took effect in 1789, and the Bill of Rights codifying some of the rights that motivated the Revolution was ratified in 1791."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1283,
   "text": "During the First Mongol invasion of Burma, the fort at Ngasaunggyan was overrun after a two-month siege.",
   "context": [
    "The first Mongol invasion of Burma was a series of military conflicts between Kublai Khan's Yuan dynasty, a division of the Mongol Empire, and the Pagan Empire that took place between 1277 and 1287. The invasions toppled the 250-year-old Pagan Empire, and the Mongol army seized Pagan territories in present-day Dehong, Yunnan and northern Burma to Tagaung. The invasions ushered in 250 years of political fragmentation in Burma and the rise of ethnic Tai-Shan states throughout mainland Southeast Asia."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "The elephant in the room (הפיל בחדר)",
  "Creative destruction (הרס יצירתי)",
  "Ballpark figure (הערכה גסה)",
  "In the weeds (שקוע בפרטים הקטנים)",
  "Circuit breaker (מנתק מעגל)",
  "Risk-off (מצב הימנעות מסיכון)",
  "Throwing the baby out with the bathwater (לשפוך את התינוק עם המים)",
  "Net interest margin (מרווח ריבית נקי)",
  "Race to the bottom (מירוץ לתחתית)",
  "Skin in the game (עור במשחק)",
  "Take rate (שיעור נטילה)",
  "Move fast and break things (לנוע מהר ולשבור דברים)",
  "The tail wagging the dog (הזנב מכשכש בכלב)",
  "Flywheel effect (אפקט הגלגל התנופה)",
  "Table stakes (דמי כניסה למשחק)",
  "Move the needle (לחולל שינוי משמעותי)"
 ]
}
</input>