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
   "year": 2022,
   "text": "Members of the European Parliament, including Vice President Eva Kaili (pictured), and their associates were arrested in connection with the Qatar corruption scandal.",
   "context": [
    "A member of the European Parliament (MEP) is a person who has been elected to serve as a popular representative in the European Parliament."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2017,
   "text": "Same-sex marriage in Australia became legal as the Marriage Amendment (Definition and Religious Freedoms) Act 2017 came into effect.",
   "context": [
    "Same-sex marriage has been legal in Australia since 9 December 2017. Legislation permitting same-sex marriage, the Marriage Amendment Act 2017, became law on 8 December 2017 and came into effect the next day. This immediately recognised overseas same-sex marriages. The first same-sex wedding under Australian law was held on 15 December 2017. The passage of the law followed a voluntary postal survey of all Australians, in which 61.6% of respondents supported the legalisation of same-sex marriage. Australia was the second country in Oceania, after New Zealand, and the 23rd in the world to allow same-sex couples to marry nationwide. Prior to legalisation, 22 bills to allow same-sex marriage were introduced to Parliament between September 2004 and May 2017. These failed attempts came after the Howard government amended the Marriage Act 1961 in 2004 to codify the then-exclusively heterosexual common law definition of marriage. The Australian Capital Territory passed a same-sex marriage law in December 2013 that was struck down by the High Court for inconsistency with federal law."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 2016,
   "text": "Park Geun-hye (pictured), the president of South Korea, was impeached, marking the culmination of a political scandal in the country.",
   "context": [
    "Park Geun-hye is a South Korean politician who served as the 11th President of South Korea from 2013 until her removal from office in 2017. A member of the Grand National, Saenuri and Liberty Korea parties and the eldest daughter of the third president, Park Chung Hee, she was the first woman in the country and in East Asia to be elected as head of state. Park previously served as the acting first lady of South Korea under her father's presidency from 1974 until her father's assassination in 1979."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 2008,
   "text": "Rod Blagojevich, the governor of Illinois, was arrested on corruption charges, including for attempting to sell the U.S. Senate seat being vacated by president-elect Barack Obama.",
   "context": [
    "Rod R. Blagojevich, often referred to by his nickname \"Blago\", is an American politician who served as the 40th governor of Illinois from 2003 to 2009. A member of the Democratic Party, Blagojevich previously worked in both the state and federal legislatures. He served as an Illinois state representative from 1993 to 1997, and the U.S. representative from Illinois's 5th district from 1997 to 2003."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1990,
   "text": "In Serbia's first multi-party election, Slobodan Milošević won the presidential election and the Socialist Party of Serbia won the majority of seats in the National Assembly.",
   "context": [
    "General elections were held in Serbia, a constituent federal unit of SFR Yugoslavia, in December 1990 to elect the president of Serbia and members of the National Assembly. The presidential election and the first round of the parliamentary elections were held on 9 December, with the second round of the parliamentary elections taking place on 23 December. The elections were scheduled after the ratification of a new constitution on 28 September, which was approved by voters in a referendum held in July. These were Serbia's first multi-party elections, and the only parliamentary election to be held using a two-round voting system with single-member constituencies; all future elections used proportional representation."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1990,
   "text": "Lech Wałęsa became the first president of Poland to be elected in a direct presidential election after the collapse of communism across Eastern Europe.",
   "context": [
    "Lech Wałęsa is a Polish statesman, anti-communist dissident and Nobel Peace Prize laureate who served as the president of Poland between 1990 and 1995. After winning the 1990 election, Wałęsa became the first democratically elected president of Poland since 1922 and the first-ever Polish president elected by popular vote. An electrician by trade, Wałęsa became the leader of the opposition Solidarity movement and led a successful pro-democratic effort, which in 1989 ended Communist rule in Poland and ushered in the end of the Cold War."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1981,
   "text": "Mumia Abu-Jamal was arrested for the murder of Philadelphia police officer Daniel Faulkner; his subsequent conviction and death sentence generated controversy in the United States.",
   "context": [
    "Mumia Abu-Jamal is an American political activist, journalist and author who was convicted of murder and sentenced to death in 1982 for the 1981 murder of Philadelphia police officer Daniel Faulkner. While on death row, he wrote and commented on the criminal justice system in the United States. After numerous appeals, his death sentence was overturned by a federal court. In 2011, the prosecution agreed to a sentence of life imprisonment without parole. He entered the general prison population early the following year."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1979,
   "text": "A World Health Organization commission of scientists certified the global eradication of smallpox, making it the only human infectious disease to date to have been completely eradicated.",
   "context": [
    "The World Health Organization (WHO) is a specialized agency of the United Nations (UN) which coordinates responses to international public health issues and emergencies. It is headquartered in Geneva, Switzerland, and has six regional offices and 150 field offices worldwide. Only sovereign states are eligible to join, and it is the largest intergovernmental health organization at the international level."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1969,
   "text": "U.S. secretary of state William P. Rogers proposed a plan, later called the Rogers Plan, for a ceasefire in the War of Attrition; Egypt's and Jordan's acceptance of the plan over Palestine Liberation Organization objections led to civil war in Jordan in September 1970.",
   "context": [
    "William Pierce Rogers was an American politician, diplomat, and attorney. A member of the Republican Party, he served as Attorney General in the administration of Dwight D. Eisenhower and as U.S. Secretary of State in the administration of Richard Nixon."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1968,
   "text": "Douglas Engelbart gave what became known as \"The Mother of All Demos\", publicly debuting the computer mouse (pictured), hypertext, and the bit-mapped graphical user interface using the computer system NLS.",
   "context": [
    "Douglas Carl Engelbart was an American engineer, inventor, and a pioneer in many aspects of computer science. He is best known for his work on founding the field of human–computer interaction, particularly while at his Augmentation Research Center Lab in SRI International, which resulted in creation of the computer mouse, and the development of hypertext, networked computers, and precursors to graphical user interfaces. These were demonstrated at The Mother of All Demos in 1968. Engelbart's law, the observation that the intrinsic rate of human performance is exponential, is named after him."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1965,
   "text": "A large, brilliant fireball was seen by thousands in midwestern North America before landing in Kecksburg, Pennsylvania.",
   "context": [
    "The Kecksburg UFO incident occurred on December 9, 1965, at Kecksburg, Pennsylvania, United States, when a fireball was reported by citizens of six U.S. states and Canada over Detroit, Michigan, and Windsor, Ontario. Astronomer John Balafoutas said it was likely to have been a meteor bolide burning up in the atmosphere and descending at a steep angle. NASA released a statement in 2005 reporting that experts had examined fragments from the area and determined they were from a Soviet satellite, but those original records were lost in 1987. NASA responded to court orders and Freedom of Information Act requests to search for the records. The incident gained wide notoriety in popular culture and ufology, with speculation ranging from extraterrestrial craft to debris from the Soviet space probe Kosmos 96, and is often called \"Pennsylvania's Roswell\"."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1961,
   "text": "Tanganyika Territory gained independence from Britain before becoming part of Tanzania three years later.",
   "context": [
    "Tanganyika was a colonial territory in East Africa which was administered by the United Kingdom in many forms from 1916 until 1961. It was initially administered under military occupation. From 20 July 1922, it was formalised into a League of Nations mandate under British rule. From 1946, it was administered by the UK as a United Nations trust territory. It bordered British East Africa to the northeast."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1960,
   "text": "Coronation Street, the longest-running television soap opera in the United Kingdom, was first broadcast on ITV.",
   "context": [
    "Coronation Street is a British television soap opera created by Granada Television and shown on ITV since 9 December 1960. The programme centres on a cobbled, terraced street in the fictional town of Weatherfield in Greater Manchester. The location was itself based on Salford, the hometown of the show's first screenwriter and creator, Tony Warren."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1948,
   "text": "The United Nations General Assembly adopted the Genocide Convention, which defines genocide in legal terms and obligates its signatories to pursue the enforcement of its prohibition.",
   "context": [
    "The United Nations General Assembly is one of the six principal organs of the United Nations (UN), serving as its main deliberative, policymaking, and representative organ. Currently in its 81st session, its powers, composition, functions, and procedures are set out in Chapter IV of the United Nations Charter."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1940,
   "text": "Second World War: British and Commonwealth forces began Operation Compass, the first major Allied military operation of the Western Desert campaign.",
   "context": [
    "World War II, or the Second World War, was a global conflict between two coalitions: the Allies and the Axis powers. Nearly all of the world's countries were involved, with many engaging in total war on an unprecedented scale. World War II was the deadliest conflict in history, causing the deaths of 60 to 75 million people, a majority of whom were civilians. Millions died as a result of massacres, starvation, disease and genocides. After the Allied victory, Germany, Austria, Japan and Korea were occupied, and German and Japanese leaders were tried for war crimes."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1917,
   "text": "First World War: Hussein al-Husayni, the Ottoman mayor of Jerusalem, surrendered the city to British forces.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1911,
   "text": "A mine explosion near Briceville, Tennessee, killed 84 miners despite a well-organized rescue effort led by the United States Bureau of Mines.",
   "context": [
    "The Cross Mountain Mine disaster was a coal mine explosion that occurred on December 9, 1911, near the community of Briceville, Tennessee, in the southeastern United States. In spite of a well-organized rescue effort led by the newly created Bureau of Mines, 84 miners died in the disaster. The cause of the explosion was the ignition of dust and methane gas released by a roof fall. Miners would use open oil lamps to provide a light source down in the mines."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1897,
   "text": "French actress, journalist and leading suffragette Marguerite Durand founded the feminist newspaper La Fronde.",
   "context": [
    "Marguerite Durand was a French stage actress, journalist, and a leading suffragette. She founded her own newspaper, and ran for election. She is also known for having a pet lion. The Bibliothèque Marguerite Durand was named in her honour for her contributions to the women's suffrage movement in France."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1882,
   "text": "The first edition of the magazine Argosy was published under the title The Golden Argosy as a children's weekly.",
   "context": [
    "Argosy was an American magazine, founded in 1882 as The Golden Argosy, a children's weekly, edited by Frank Munsey and published by E. G. Rideout. Munsey took over as publisher when Rideout went bankrupt in 1883, and after many struggles made the magazine profitable. He shortened the title to The Argosy in 1888 and targeted an audience of men and boys with adventure stories. In 1894 he switched it to a monthly schedule and in 1896 he eliminated all non-fiction and started using cheap pulp paper, making it the first pulp magazine. Circulation had reached half a million by 1907, and remained strong until the 1930s. The name was changed to Argosy All-Story Weekly in 1920 after the magazine merged with All-Story Weekly, another Munsey pulp, and from 1929 it became just Argosy."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1822,
   "text": "In a memoir read to the French Academy of Sciences, Augustin-Jean Fresnel coined the terms linear, circular, and elliptical polarization, and reported a direct refraction experiment verifying his theory that optical rotation is a form of birefringence.",
   "context": [
    "The French Academy of Sciences is a learned society, founded in 1666 by Louis XIV at the suggestion of Jean-Baptiste Colbert, to encourage and protect the spirit of French scientific research. It was at the forefront of scientific developments in Europe in the 17th and 18th centuries, and is one of the earliest Academies of Sciences."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1775,
   "text": "American Revolutionary War: After their loss in the Battle of Great Bridge, British authorities were forced to evacuate from the Colony of Virginia.",
   "context": [
    "The American Revolutionary War, also known as the Revolutionary War or American War of Independence or simply the American Revolution, was the armed conflict that comprised the final eight years of the broader American Revolution, in which American Patriot forces organized as the Continental Army and, commanded by George Washington, defeated the British Army. The conflict was fought in North America, the Caribbean, and the Atlantic Ocean. The war's outcome seemed uncertain for most of the war, but Washington and the Continental Army's decisive victory in the Siege of Yorktown in 1781 led King George III and the Kingdom of Great Britain to negotiate an end to the war. In 1783, in the Treaty of Paris, the British Crown acknowledged the independence of the Thirteen Colonies, leading to the establishment of the United States as an independent and sovereign nation."
   ]
  },
  {
   "ref": "wikipedia#21",
   "year": 1688,
   "text": "In one of two substantial military actions in England during the Glorious Revolution, forces loyal to William of Orange were decisively victorious at the Battle of Reading.",
   "context": [
    "The Glorious Revolution was the deposition of King James II of England in November 1688. He was replaced by his daughter Mary II and her Dutch husband, James's nephew William III of Orange. The two reigned as joint monarchs of England, Scotland, and Ireland until Mary's death in 1694, after which William continued to reign alone. Jacobitism, the political movement that aimed to restore the exiled James or his descendants of the House of Stuart to the throne, persisted into the late 18th century. William's invasion has been described as the last successful invasion of England."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "Drinking the Kool-Aid (לאמץ נרטיב בעיניים עצומות)",
  "Soft landing (נחיתה רכה)",
  "Base effect (אפקט בסיס)",
  "Kitchen-sinking (לרוקן את כל הבעיות בבת אחת)",
  "Natural hedge (גידור טבעי)",
  "Beat-and-raise (רבעון של עקיפת תחזיות והעלאת תחזית)",
  "Catching a falling knife (לתפוס סכין נופל)"
 ]
}
</input>