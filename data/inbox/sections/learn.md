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
   "year": 2017,
   "text": "\"Il Canto degli Italiani\", a patriotic song written by Goffredo Mameli and set to music by Michele Novaro in 1847, officially became the national anthem of Italy.",
   "context": [
    "\"Il Canto degli italiani\" is a patriotic song written by Goffredo Mameli and set to music by Michele Novaro in 1847, currently used as the national anthem of Italy. It is known among Italians as the \"Inno di Mameli\"—after the author of the lyrics—or as \"Fratelli d'Italia\"—from the song's opening line. The piece, in 44 time signature and B-flat major key, has six strophes, and a refrain sung after each. The sixth group of verses, almost never performed, recalls the text of the first strophe."
   ]
  },
  {
   "ref": "wikipedia#1",
   "year": 2006,
   "text": "Six black teenagers assaulted a white student in Jena, Louisiana; the subsequent court cases became a cause célèbre for perceived racial injustice in the United States.",
   "context": [
    "The Jena Six were six black teenagers in Jena, Louisiana, United States, convicted in the 2006 beating of Justin Barker, a white student at the local Jena High School, which they also attended. Barker was injured on December 4, 2006, by the members of the Jena Six, and received treatment at an emergency room. While the case was pending, it was often cited by some media commentators as an example of racial injustice in the United States. Some commentators believed that the defendants had been charged initially with too-serious offenses and had been treated unfairly."
   ]
  },
  {
   "ref": "wikipedia#2",
   "year": 1992,
   "text": "U.S. president George H. W. Bush ordered American troops into Somalia to help provide humanitarian aid and restore order during the ongoing Somali Civil War.",
   "context": [
    "George Herbert Walker Bush was the 41st president of the United States from 1989 to 1993. A member of the Republican Party, he also served as the 43rd vice president under President Ronald Reagan from 1981 to 1989. A pragmatist with myriad political experience, having previously held the offices of Director of Central Intelligence, Chair of the Republican National Committee, and U.S. Ambassador to China and the United Nations, Bush was the father of the 43rd president of the United States, George W. Bush."
   ]
  },
  {
   "ref": "wikipedia#3",
   "year": 1992,
   "text": "U.S. president George H. W. Bush ordered American troops into Somalia to help provide humanitarian aid and restore order during the ongoing Somali Civil War.",
   "context": [
    "George Herbert Walker Bush was the 41st president of the United States from 1989 to 1993. A member of the Republican Party, he also served as the 43rd vice president under President Ronald Reagan from 1981 to 1989. A pragmatist with myriad political experience, having previously held the offices of Director of Central Intelligence, Chair of the Republican National Committee, and U.S. Ambassador to China and the United Nations, Bush was the father of the 43rd president of the United States, George W. Bush."
   ]
  },
  {
   "ref": "wikipedia#4",
   "year": 1986,
   "text": "The MV Amazon Venture oil tanker starts leaking while at the port of Savannah, resulting in an oil spill of approximately 500,000 US gallons (1,900,000 L).",
   "context": [
    "The Port of Savannah is a major U.S. seaport located at Savannah, Georgia. Its facilities for oceangoing vessels line both sides of the Savannah River and are approximately 18 miles (29 km) from the Atlantic Ocean. Operated by the Georgia Ports Authority (GPA), the Port of Savannah competes primarily with the Port of Charleston in Charleston, South Carolina to the northeast, and the Port of Jacksonville in Jacksonville, Florida to the south. The GPA operates one other Atlantic seaport in Georgia, the Port of Brunswick. The state also manages three interior ports linked to the Gulf of Mexico: Port Bainbridge, Port Columbus, and a facility at Cordele, Georgia linked by rail to the Port of Savannah. In the 1950s, the Port of Savannah was the only facility to see an increase in trade while the country experienced a decline in trade of 5%. It was chaired and led by engineer Dr. Blake Van Leer."
   ]
  },
  {
   "ref": "wikipedia#5",
   "year": 1980,
   "text": "The English rock group Led Zeppelin officially disbanded.",
   "context": [
    "Led Zeppelin were an English rock band formed in London in 1968. The band comprised vocalist Robert Plant, guitarist Jimmy Page, bass-guitarist and keyboardist John Paul Jones and drummer John Bonham. Their combination of a heavy electric-guitar sound with elements of blues and folk music popularised album-oriented rock and stadium rock and established them as the progenitor of hard rock and heavy metal. They are amongst the best-selling music artists of all time, with an estimated 200 to 300 million records sold worldwide."
   ]
  },
  {
   "ref": "wikipedia#6",
   "year": 1978,
   "text": "Following the murder of Mayor George Moscone, Dianne Feinstein became San Francisco's first female mayor.",
   "context": [
    "On November 27, 1978, George Moscone, the 37th mayor of San Francisco, and Harvey Milk, a member of the San Francisco Board of Supervisors, were both shot and killed inside San Francisco City Hall by former supervisor Dan White. On the morning of that day, Moscone intended to announce that the Supervisor position from which White had previously resigned would be given to someone else. White, angered, entered City Hall before the scheduled announcement and first shot Moscone in the Mayor's office, then Milk in White's former office space, before escaping the building. Board of Supervisors president Dianne Feinstein first announced Moscone and Milk's deaths to the media, and because of Moscone's death, succeeded him as acting mayor."
   ]
  },
  {
   "ref": "wikipedia#7",
   "year": 1971,
   "text": "Indo-Pakistani War: The Indian Navy launched a successful attack against the Pakistan Navy at Karachi, sinking three ships with no Indian casualties.",
   "context": [
    "The India–Pakistan war of 1971, also known as the third Indo-Pakistani war, was a military confrontation between India and Pakistan that occurred during the Bangladesh Liberation War in East Pakistan from 3 December 1971 until the Pakistani capitulation in Dhaka on 16 December 1971. The war began with Pakistan's Operation Chengiz Khan, consisting of preemptive aerial strikes on eight Indian air stations. The strikes led to India declaring war on Pakistan, marking their entry into the war for East Pakistan's independence, on the side of Bengali nationalist forces. India's entry expanded the existing conflict with Indian and Pakistani forces engaging on both the eastern and western fronts."
   ]
  },
  {
   "ref": "wikipedia#8",
   "year": 1971,
   "text": "The Troubles: The Ulster Volunteer Force, an Ulster-loyalist paramilitary group, detonated a bomb at a Catholic-owned pub in Belfast, Northern Ireland, killing 15 people.",
   "context": [
    "The Troubles were an ethno-nationalist conflict in Northern Ireland that lasted from the late 1960s to 1998. Also known internationally as the Northern Ireland conflict, it is usually deemed to have ended with the Good Friday Agreement of 1998. Although centred in Northern Ireland, violence at times spilled into the Republic of Ireland, England, and mainland Europe. The conflict arose from political and nationalistic disputes with a strong ethnic and sectarian dimension. Unionists and loyalists, mostly Ulster Protestants, wanted Northern Ireland to remain in the United Kingdom, while Irish nationalists and republicans, mostly Irish Catholics, wanted it to join a united Ireland. Despite the division between Protestants and Catholics, it was not a religious war."
   ]
  },
  {
   "ref": "wikipedia#9",
   "year": 1969,
   "text": "Fred Hampton, the leader of the Illinois chapter of the Black Panther Party, and Mark Clark were killed in a raid by Chicago police officers in what many scholars consider an illegal assassination.",
   "context": [
    "Fredrick Allen Hampton Sr. was an African American revolutionary and political activist who served as deputy chairman of the Black Panther Party, a Marxist–Leninist and black power political and militant organization from 1966 until his assassination in 1969. He was also chair of the Illinois chapter and founded the anti-racist, anti-classist Rainbow Coalition, a prominent multicultural political organization that combined Black Panthers, Young Patriots, and the Young Lords, which were all leftist political organizations that included African Americans, White Southerners, and Puerto Ricans. Hampton also formed an alliance among major Chicago street gangs to help them end infighting and work for social change. Hampton began his activism in the National Association for the Advancement of Colored People (NAACP), serving as the Youth Council President of the West Suburban branch in the Chicago area."
   ]
  },
  {
   "ref": "wikipedia#10",
   "year": 1928,
   "text": "Cosmo Gordon Lang was enthroned as the Archbishop of Canterbury, the first bachelor to be appointed in 150 years.",
   "context": [
    "William Cosmo Gordon Lang, 1st Baron Lang of Lambeth, was a Scottish Anglican clergyman who served as Archbishop of York (1908–1928) and Archbishop of Canterbury (1928–1942). His elevation to Archbishop of York, within 18 years of his ordination, was the most rapid in modern Church of England history. As Archbishop of Canterbury during the abdication crisis of 1936, he took a strong moral stance, his comments in a subsequent broadcast being widely condemned as uncharitable towards the departed king."
   ]
  },
  {
   "ref": "wikipedia#11",
   "year": 1915,
   "text": "World War I: Senior British and French figures, including prime ministers H. H. Asquith and Aristide Briand, met at Calais to discuss the future of the Salonika Front.",
   "context": [
    "World War I, or the First World War, also known as the Great War, was a global conflict between two coalitions: the Allies and the Central Powers. One of the deadliest conflicts in history, World War I caused 15 to 22 million deaths, including those resulting from war crimes and genocides. The war also contributed to the spread of the Spanish flu pandemic. The conflict saw important developments in weaponry, including machine guns, artillery, aircraft, chemical weapons and tanks."
   ]
  },
  {
   "ref": "wikipedia#12",
   "year": 1909,
   "text": "The Montreal Canadiens, the oldest professional ice hockey club in the world, were founded as a charter member of the National Hockey Association.",
   "context": [
    "The Montreal Canadiens, officially Club de hockey Canadien and colloquially known as the Habs, are a professional ice hockey team based in Montreal. The Canadiens compete in the National Hockey League (NHL) as a member of the Atlantic Division in the Eastern Conference. Since 1996, the team has played its home games at the Bell Centre, originally known as the Molson Centre. The Canadiens previously played at the Montreal Forum, which housed the team for seven decades and all but their first two Stanley Cup championships."
   ]
  },
  {
   "ref": "wikipedia#13",
   "year": 1909,
   "text": "The first Grey Cup, the championship game of the Canadian Football League, was held in Toronto.",
   "context": [
    "The 1st Grey Cup was an inter-league championship game played on December 4, 1909, between the Intercollegiate Rugby Football Union champion Toronto Varsity and the Ontario Rugby Football Union champion Toronto Parkdale Canoe Club. The University of Toronto won the game, 26–6."
   ]
  },
  {
   "ref": "wikipedia#14",
   "year": 1905,
   "text": "The Great Seimas of Vilnius met to discuss national concerns within Lithuania: they decided to demand wide political autonomy within the Russian Empire.",
   "context": [
    "The Great Seimas of Vilnius, also known as the Great Assembly of Vilnius or the Great Diet of Vilnius, was a major assembly held on December 4 and 5, 1905, in Vilnius, Lithuania—then part of the Russian Empire. Largely inspired by the Russian Revolution of 1905, it was the first modern national congress in Lithuania and dealt primarily not with the social issues that sparked the revolution, but with national concerns. Over 2,000 participants took part in the Seimas. The assembly made the decision to demand wide political autonomy within the Russian Empire and achieve this by peaceful means. It is considered an important step towards the Act of Independence of Lithuania, adopted on February 16, 1918, by the Council of Lithuania, as the Seimas laid the groundwork for the establishment of an independent Lithuanian state."
   ]
  },
  {
   "ref": "wikipedia#15",
   "year": 1893,
   "text": "First Matabele War: A patrol of 34 British South Africa Company soldiers was ambushed and annihilated by more than 3,000 Matabele warriors.",
   "context": [
    "The First Matabele War was fought between 1893 and 1894 in modern-day Zimbabwe. It pitted the British South Africa Company against the Ndebele kingdom of Mthwakazi. Lobengula, king of Mthwakazi, had tried to avoid outright war with the company's pioneers because he and his advisors were mindful of the destructive power of European-produced weapons on traditional Matabele impis attacking in massed ranks. Lobengula reportedly could muster 80,000 spearmen and 20,000 riflemen, armed with Martini-Henry rifles, which were modern arms at that time. However, poor training may have resulted in the weapons not being used effectively."
   ]
  },
  {
   "ref": "wikipedia#16",
   "year": 1872,
   "text": "The American brigantine Mary Celeste (depicted) was found apparently abandoned under circumstances that remain unknown.",
   "context": [
    "A brigantine is a two-masted sailing vessel with a fully square-rigged foremast and at least two sails on the main mast: a square topsail and a gaff mainsail. The main mast is the second and taller of the two masts."
   ]
  },
  {
   "ref": "wikipedia#17",
   "year": 1829,
   "text": "Sati, the Hindu funeral custom of a widow's self-immolation on her husband's pyre, was prohibited by Lord William Bentinck  in parts of British India after years of campaigning by Ram Mohan Roy.",
   "context": [
    "Sati or suttee is a chiefly historical Hindu practice in which a widow burns alive on her deceased husband's funeral pyre, either voluntarily, by coercion, or by a perception of the lack of satisfactory options for continuing to live. Although it is debated whether it received scriptural mention in early Hinduism, it has been linked to related Hindu practices in the Indo-Aryan-speaking regions of India, which have diminished the rights of women, especially those to the inheritance of property. A cold form of sati, or the neglect and casting out of Hindu widows, has been prevalent from ancient times."
   ]
  },
  {
   "ref": "wikipedia#18",
   "year": 1674,
   "text": "Jesuit missionary Jacques Marquette founded a mission on the shores of Lake Michigan to minister to the Illiniwek; the mission later grew into Chicago, Illinois.",
   "context": [
    "The Society of Jesus, also known as the Jesuit Order or the Jesuits, is a religious order of clerics regular of pontifical right for men in the Catholic Church. Headquartered in Rome, it was founded in 1540 by Ignatius of Loyola and six companions, with the approval of Pope Paul III. The Society of Jesus is the largest Catholic religious male order and it has played a significant role in education, charity, humanitarian acts and global policies. Jesuits are engaged in evangelization and apostolic ministry in 112 countries, including education, research, and cultural pursuits. They also conduct retreats, minister in hospitals and parishes, sponsor direct social and humanitarian works, and promote ecumenical dialogue."
   ]
  },
  {
   "ref": "wikipedia#19",
   "year": 1639,
   "text": "Jeremiah Horrocks and William Crabtree made the first successful observation  of a transit of Venus (example pictured) from Earth.",
   "context": [
    "Jeremiah Horrocks, sometimes given as Jeremiah Horrox, was an English astronomer. He was the first person to demonstrate that the Moon moved around the Earth in an elliptical orbit; and he was the only person to predict the transit of Venus of 1639, an event which he and his friend William Crabtree were the only two people to observe and record. Most remarkably, Horrocks correctly asserted that Jupiter was accelerating in its orbit while Saturn was slowing and interpreted this as due to mutual gravitational interaction, thereby demonstrating that gravity's actions were not limited to the Earth, Sun, and Moon."
   ]
  },
  {
   "ref": "wikipedia#20",
   "year": 1370,
   "text": "Hundred Years' War: In two separate engagements in the Battle of Pontvallain (depicted), French forces wiped out an English army which had split up because of a dispute between the commanders.",
   "context": [
    "The Hundred Years' War was a series of conflicts between the kingdoms of England and France, and a civil war in France during the late Middle Ages. It emerged from feudal disputes over the Duchy of Aquitaine and was triggered by a claim to the French throne made by Edward III of England. The war grew into a broader military, economic, and political struggle involving various factions from across Western Europe, fueled by emerging nationalism on both sides. The periodization of the war typically charts it as taking place over 116 years. However, it was an intermittent conflict which was frequently interrupted by external factors, such as the Black Death, and several years of truces."
   ]
  }
 ],
 "recent_words_and_concepts": [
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
  "The tail wagging the dog (הזנב מכשכש בכלב)"
 ]
}
</input>