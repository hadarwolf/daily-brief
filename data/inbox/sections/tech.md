Write the Tech & AI section: 2-3 stories.

- The reader studies Computer Science and Electrical Engineering. Choose what a sharp CS/EE student should know about: AI models and research, chips and hardware, software and security, big-tech strategy, and Israeli tech (startups, funding, exits).
- Prefer substance over gadgets. Skip product reviews, deals and phone rumors unless they signal something bigger.
- Hacker News points show what engineers find interesting, not how important a story is.
- Explain the technical idea behind each story in plain terms: what it is, how it works, and why it matters, the way a good senior engineer would explain it to a student. Define a technical term the first time you use it.
- Use kind "news" for straight news and "analysis" when the story is about what a development means.
- Leave pure stock moves and earnings to the Business section unless the technology itself is the story.

This section opens in English by default, so make the English version your best writing.

Output: write `drafts/tech.json` matching `schemas/tech.schema.json`.

<input>
{
 "news_feeds": [
  {
   "outlet": "Ars Technica",
   "lang": "en",
   "items": [
    {
     "ref": "ars_technica#0",
     "title": "Exotic quantum vortexes can be modeled with soap bubbles",
     "published": "2027-01-01T19:01:50+00:00",
     "summary": "Math describing a soap solution flowing past an obstacle matches quantum behavior."
    },
    {
     "ref": "ars_technica#1",
     "title": "Bacterial debris can reset cells' internal clocks",
     "published": "2027-01-01T17:01:02+00:00",
     "summary": "Different cells respond differently, and we don't know what mediates the effect."
    },
    {
     "ref": "ars_technica#2",
     "title": "Meet the NSA's top secret hidden figures: the Queens of Code",
     "published": "2027-01-01T16:21:15+00:00",
     "summary": "Eileen Buckholtz's new book tells the stories of NSA's computing women from the '60s, '70s, and '80s"
    },
    {
     "ref": "ars_technica#3",
     "title": "Disney rings in the new year with full trailer for Ahsoka S2",
     "published": "2027-01-01T14:11:07+00:00",
     "summary": "\"I had a vision. I saw gods, wars, and the dark side.\""
    },
    {
     "ref": "ars_technica#4",
     "title": "Strange prehistoric squid was the chunkiest of its kind",
     "published": "2027-01-01T13:00:00+00:00",
     "summary": "A \"relict branch\" of the squid family tree bulked up in a new environment."
    },
    {
     "ref": "ars_technica#5",
     "title": "Physical AI’s big year came with warning signs of a possible slowdown",
     "published": "2027-01-01T12:00:59+00:00",
     "summary": "Physical AI trends to watch are remaking work, war, and robotics supply chains."
    },
    {
     "ref": "ars_technica#6",
     "title": "Amazon's “indigenous breads,” thought to be a fungus, were actually bread",
     "published": "2026-12-31T13:00:55+00:00",
     "summary": "Misidentified as fungus, humans apparently prepared them and stored them in the soil."
    },
    {
     "ref": "ars_technica#7",
     "title": "The best cars Ars Technica drove in 2026",
     "published": "2026-12-31T12:00:03+00:00",
     "summary": "Here are the vehicles that pushed our buttons this year—in a good way."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "מבצע \"ברית אמת\": מערך הסייבר מזהיר משיא במתקפות AI",
     "published": "2027-01-02T09:11:41+00:00",
     "summary": "על רקע מבצע \"ברית אמת\" וההכרזה הלילה (ש') על מצב מיוחד בעורף, מערך הסייבר הלאומי מבהיר שהמערכה הנוכחית בזירת הסייבר לא תיראה כמו המבצעים הקודמים שהכרנו (\"עם כלביא\", \"שאגת הארי\"), והסיבה המרכזית, איך לא, היא ה-AI. מתקפות על סטרואידים בניגוד לסבבים קודמים שבהם הטכנולוגיה הזו הייתה פחות רלוונטית ולא נמצאה אצל יותר מדי גופים, בחודשים […] The post מבצע \"ברית אמת\": מערך הסייבר מזהיר משיא במתקפות AI appe"
    },
    {
     "ref": "geektime#1",
     "title": "אקזיט לסטארטאפ עם 5 עובדים וכלב והדלפה מיותרת בלינקדאין",
     "published": "2027-01-01T12:31:17+00:00",
     "summary": "סטארטאפ בן 5 חודשים שנמכר בעשרות מיליוני דולרים, מנכ\"ל שפרש כי הוא לא מבין מספיק ב-AI, ודירוג אחד שטלטל את פסגת ההייטק המקומי. רגע לפני שאנחנו סוגרים שנה, חזרנו לסיפורים, לגיוסים, לאקזיטים ולצערנו גם למהלכי הפיטורים שהכי עניינו אתכם השנה. חד קרן, גיוס ענק ודקירה קטנה הקטגוריה הראשונה שמשכה את תשומת הלב שלכם היא גיוסי […] The post אקזיט לסטארטאפ עם 5 עובדים וכלב והדלפה מיותרת בלינקדאין appeared fir"
    },
    {
     "ref": "geektime#2",
     "title": "מסיבה לא ברורה מכונות קפה ומעברי חצייה עושים לכם את זה",
     "published": "2027-01-01T08:45:13+00:00",
     "summary": "זהו. עוד שנה הסתיימה לה, וסליחה על הקלישאה, אבל איזו שנה זו הייתה. שנה שבה מקצוע התכנות השתנה מקצה לקצה; שנה שבה לכל אחד מאיתנו באמת יכול להיות אייג'נט משלו; שנה שבה כל הגאדג'טים שלנו התייקרו; ושנה שבה כל אחד יכול היה להפוך ל\"בילדר\" (והאינבוקס שלנו יעיד על זה). אז רגע לפני שאתם נכנסים למכון […] The post מסיבה לא ברורה מכונות קפה ומעברי חצייה עושים לכם את זה appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "פרשת ההונאות בפייסבוק: בנק לאומי לוקח את מטא לבית המשפט העליון",
     "published": "2026-12-31T17:12:35+00:00",
     "summary": "לא כך ציפו לבלות את סוף השנה האזרחית במחלקה המשפטית של מטא… רק לפני שבועיים הוציא בית הדין לתחרות צו מניעה ארעי נגד מטא, לאחר שזו חסמה את הפעילות של Instinct, סוכן ה-AI הסופר-פופולרי בישראל, בוואטסאפ. בהמשך הגיעה מטא להסכמות עם רשות התחרות והסוכן חזר לפעילות. אבל אם נדמה לכם שכאן הסתיימו כאבי הראש של […] The post פרשת ההונאות בפייסבוק: בנק לאומי לוקח את מטא לבית המשפט העליון appeared first on גיקט"
    },
    {
     "ref": "geektime#4",
     "title": "לא שוב! חוקר גילה עוד כלי מעקב בקלוד",
     "published": "2026-12-31T15:39:31+00:00",
     "summary": "אחרי שבוע סוער במיוחד והתנצלות פומבית על איסוף מידע ממחשבי המשתמשים, באנת'רופיק רק רצו לסגור את 2026 בשקט. אלא שהסערה שלחה חוקר AI לחטט בקובצי ה-cache של קלוד על המק שלו – ושם הוא גילה שחברה חיצונית קיבלה מידע שהעדיף לשמור לעצמו. מה הקשר בין ויטמין B12 להונאות ברשת? \"כבר הפסקתי להשתמש בקלוד, אבל עכשיו […] The post לא שוב! חוקר גילה עוד כלי מעקב בקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "הישראלים אמרו השנה ביי לפלסטיק ושלום לקלוד",
     "published": "2026-12-31T11:00:20+00:00",
     "summary": "כמה כלי AI יושבים לכם היום על כרטיס האשראי? אם התשובה היא \"יותר מאחד\", אתם כנראה חלק מהמגמה שהקפיצה השנה את ההוצאות של הישראלים פי שלושה. נתונים חדשים על הוצאות האשראי של הישראלים ב-2026 חושף מהפך מפתיע בקרב בין ChatGPT לקלוד, וגם מגלה למה כשאנחנו כבר שולפים את הפלסטיק בקופה – זה עולה לנו יותר. […] The post הישראלים אמרו השנה ביי לפלסטיק ושלום לקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "אחרי הבוקר הזה אתם תתחילו לחשוב מחדש על SDLC",
     "published": "2026-12-31T09:39:10+00:00",
     "summary": "כבר השקעתם בכלי AI לצוותי הפיתוח, אבל האם אתם יודעים לומר מה השתנה בעקבותיהם? האם המשימות באמת מתקדמות מהר יותר, האם צווארי הבקבוק נעלמו או פשוט עברו למקום אחר, והאם התפוקה הנוספת שווה משהו בשורה התחתונה? לצד ההתלהבות מהיכולות החדשות, ארגוני פיתוח נדרשים לבחון מחדש לא רק את הכלים שהם מאמצים, אלא גם את הדרך […] The post אחרי הבוקר הזה אתם תתחילו לחשוב מחדש על SDLC appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "StarCraft Ghost Full Game Restored (Mostly)",
     "published": "2027-01-02T04:13:42+00:00",
     "summary": "Article URL: https://ghost.hack.build Comments URL: https://news.ycombinator.com/item?id=51156201 Points: 152 # Comments: 47"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Stewart Brand has died",
     "published": "2027-01-02T02:42:33+00:00",
     "summary": "https://unwall.app/www.nytimes.com/2027/01/01/us/stewart-bra... , https://archive.ph/U14RQ http://oldvcr.blogspot.com/2027/01/stewart-brand-has-died.ht... Comments URL: https://news.ycombinator.com/item?id=51155532 Points: 476 # Comments: 80"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "174 new Polymarket accounts bet 18.6x normal before the Iran strike",
     "published": "2027-01-02T01:59:26+00:00",
     "summary": "Article URL: https://www.petervijeh.com/projects/iran-strike Comments URL: https://news.ycombinator.com/item?id=51155182 Points: 277 # Comments: 157"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "2026 in LLMs: The year of tools in a loop",
     "published": "2027-01-02T01:14:47+00:00",
     "summary": "Article URL: https://simonwillison.net/2027/Jan/1/2026-in-llms/ Comments URL: https://news.ycombinator.com/item?id=51154827 Points: 234 # Comments: 111"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Detecting speech without AI in just 18 KiB of C",
     "published": "2027-01-01T20:54:03+00:00",
     "summary": "Article URL: https://arxiv.org/abs/2612.49265 Comments URL: https://news.ycombinator.com/item?id=51152038 Points: 226 # Comments: 34"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "The 1931 Joy of Cooking’s ePub is ready for your phone or e-reader",
     "published": "2027-01-01T20:14:16+00:00",
     "summary": "Article URL: https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/ Comments URL: https://news.ycombinator.com/item?id=51151577 Points: 221 # Comments: 73"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Tell HN: Travis CI shutting down by July 2027",
     "published": "2027-01-01T18:48:35+00:00",
     "summary": "I've been using Travis CI for a while now. Yesterday I got this notification: Dear Customer, First, thank you for your continued support over the years. The Travis CI team has cherished the opportunity to work with our developer community and deliver innovative CI/CD solutions. The competitive landscape has changed significantly, and we have made the difficult decision to discontinue the Travis CI"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "TRELLIS.3",
     "published": "2027-01-01T17:06:58+00:00",
     "summary": "Article URL: https://microsoft.github.io/TRELLIS.3/ Comments URL: https://news.ycombinator.com/item?id=51148915 Points: 792 # Comments: 251"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Newer Claude seems more willing to implement user tracking",
     "published": "2027-01-01T16:38:30+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking Comments URL: https://news.ycombinator.com/item?id=51148557 Points: 302 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "What if the bottleneck is software demand, not supply?",
     "published": "2027-01-01T15:43:02+00:00",
     "summary": "Article URL: https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/ Comments URL: https://news.ycombinator.com/item?id=51147917 Points: 589 # Comments: 510"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "The frustrations of Show HN in the AI age",
     "published": "2027-01-01T15:42:20+00:00",
     "summary": "Article URL: https://timjansen.id/p/feed/post/21 Comments URL: https://news.ycombinator.com/item?id=51147905 Points: 377 # Comments: 225"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: What tools are you using to avoid AI lock in?",
     "published": "2027-01-01T14:12:19+00:00",
     "summary": "If 2026 has taught us anything, it's that AI coding agents have become an irreplaceable critical piece of business infrastructure and that they will only become more important moving forward. With Anthropic's recent fall from grace people are also re-learning that relying on a single vendor for critical business functions is a recipe for disaster. Furthermore, there is also a tremendous amount of "
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer",
     "published": "2027-01-01T13:29:19+00:00",
     "summary": "A visualiser for all the cool things that CPUs do, and a large selection of different types of CPUs to experiment with. The culmination of my \"retirement plan\" except I was able to do it before I retired... AI Disclaimer: site was written with heavy AI assistance ( https://xania.org/202701/introducing-ooopsie has more details) Comments URL: https://news.ycombinator.com/item?id=51146566 Points: 236"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Ask HN: What hidden gems did you ship in 2026?",
     "published": "2027-01-01T10:08:26+00:00",
     "summary": "Some projects get more attention than others. In 2026 I found it harder than previous years to generate interest in stuff I shipped. That's unsurprising given the circumstances and totally fine, of course. But it does make me wonder what treasures I might have missed from everyone else in the last 12 months. So this thread is for people to shout about any lesser-known projects that sunk off /newes"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "River-1-Base: 2.66T-parameter open-weight model",
     "published": "2026-12-31T18:35:42+00:00",
     "summary": "https://x.com/river_ai_inc/status/2138699338805301254 Comments URL: https://news.ycombinator.com/item?id=51136885 Points: 1112 # Comments: 267"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "The Trillion-Dollar Dead Heat in R&D Spending",
     "published": "2027-01-01T14:00:02+00:00",
     "summary": "The two largest economies in the world are those of the United States and China, whose economy overtook Japan’s around 2010. Not surprisingly, the U.S. and China are the two largest spenders on research and development. In fact, the two spent almost the exact same amount on R&D in 2024, if you correct for purchasing power parity (PPP). China spent US $859 billion while the U.S. anted up $848 billi"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Engineer Turns Basic Computer Science Into a Family Board Game",
     "published": "2026-12-31T19:00:02+00:00",
     "summary": "Around 2002, Allan Pincus wanted to play a computer game with his young son, Jared . The family PC would allow only one person to play at a time, though, so Pincus made an offhand wish. ALLAN PINCUS EMPLOYER: Bank of America in Hopewell, N.J. JOB TITLE: Vice president of global technology MEMBER GRADE: Member ALMA MATERS: Drexel University, Philadelphia National Technological University, Fort Coll"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Here’s to a Year of Innovating Interestingly",
     "published": "2026-12-31T14:00:03+00:00",
     "summary": "I’ve been seeing a lot of live comedy lately. By “a lot,” I mean three shows in the last two months, which is more than the sum total in my life up to now. Why comedy? Because these are weird, often troubling times, and I’m choosing to laugh instead of cry, or collapse, or binge-watch whatever. At last night’s show, generational rifts were a rich source of humor. Alpha, Z, millennials, X. As a lat"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "11 Engineering Milestones to Expect in 2027",
     "published": "2026-12-30T15:00:03+00:00",
     "summary": "Sunlike Fusion Reactors Practical fusion reactors have been an elusive goal for decades. But in 2027, two test facilities may finally demonstrate net energy generation. In Devens, Mass., Commonwealth Fusion Systems plans to switch on its Sparc test reactor. If successful, it will be the first fusion reactor from a commercial company to reach this milestone. Meanwhile, the Chinese Academy of Scienc"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Top Tech 2027",
     "published": "2026-12-30T13:51:35+00:00",
     "summary": "2026 will go down as one of the weirder years in tech. On the doorstep of 2027, nobody is quite sure what to expect. But let’s make a few predictions nonetheless. Much of the activity this year will revolve around either keeping the AI boom going—like power-grid-aware data centers and faster and cheaper AI models—or countering flagrant AI abuse, such as California’s rules to thwart deepfakes. Expe"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "AI Speeds Up Fab Investigations, but Engineers Still Determine the Root Cause",
     "published": "2026-12-29T23:09:36+00:00",
     "summary": "This article is brought to you by Spotfire . Root-cause analysis (RCA) of a yield excursion costs more the longer the investigation runs. Fabs usually detect an excursion quickly and contain the suspect lots or tools, but containment is not diagnosis. While the cause remains unconfirmed, containment stays broad, more wafers are at risk, suspect equipment stays idle, and recovery is delayed. A typi"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Teen Mentors Open the Door to STEM Research",
     "published": "2026-12-29T19:00:03+00:00",
     "summary": "Seventh-grader Tejaswini Adivi stood in front of a crowded Stata Center room in October and presented a research paper she’d co-authored on axonal degeneration at the IEEE MIT Undergraduate Research Technology Conference . Her mentor and co-author, 10th-grader Diana Soltani, presented with her. The two met through Next in Research (NIR), a free, student-led program launched in April that matches m"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "Who Gets the Moon’s Radio Spectrum?",
     "published": "2026-12-29T15:00:03+00:00",
     "summary": "In October and November of 2027, representatives from an expected 160 or so countries will meet in Shanghai to parcel out radio frequencies for different applications— on Earth , and now on the moon, too. They’ll gather at the International Telecommunication Union ’s World Radiocommunication Conference 2027 (WRC-27), the latest in a line of radio gatherings tracing back more than a century. These "
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#9",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#10",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Until breathing feels good",
     "published": "2027-01-01T10:00:00+00:00",
     "summary": "“Potential homicide on a farm,” Huxley says from the wallscreen. “Three suspects, all of them still on site. Come on, Cu. The fresh air will do you good.” He signs it simultaneously, either to butter her up or because he has his daughter this week and his hands are in the habit. Cu’s lost track…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "How Copenhagen charts a path forward for clean shipping",
     "published": "2026-12-31T10:00:00+00:00",
     "summary": "Denmark ranks among the top five countries in the Climate Change Performance Index, which tracks nations’ efforts to mitigate warming. But international transport—including shipping—is one of the Scandinavian nation’s largest industries, and it’s a notoriously dirty sector, accounting for 57% of the country’s emissions. Waves spray up the sides of the banana-yellow electric ferry as…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Job titles of the future: Neural implant trainer",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "One morning in the summer of 2023, Nicholas Card sat down for the first of 84 training sessions with Casey Harrell, a climate activist whose speech was greatly impaired by amyotrophic lateral sclerosis (ALS). Days earlier, surgeons had implanted four microelectrode arrays in Harrell’s speech motor cortex, positioned to record commands his body could no…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Here are the climate highs and lows of 2026",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Covering climate change in any given year requires making sense of a mishmash of advances and setbacks. We’re constantly bombarded with news of technological breakthroughs, market stumbles, policy progress, and worsening climate impacts. But 2026 was a particularly whiplash-inducing year. Renewable power smashed records around the world, and support for climate action is growing in…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Roundtables: Unveiling the 10 Breakthrough Technologies of 2027",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Tuesday, January 12, 2027 Each year, MIT Technology Review publishes an annual list of the top ten breakthrough technologies that will have the greatest impact on how we live and work in the future. Join editor in chief Mat Honan, executive editor Amy Nordrum, and senior editorial director Corinne Iozzio for a first look at…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "No more trivial problems",
     "published": "2027-01-02T09:01:52+00:00",
     "summary": "I used to joke that if a programmer said something was \"trivial\" it meant they knew how to build it, and \"non-trivial\" meant they did not know how to build it. Sadly that joke doesn't work so well any more, because imagination-class models make almost everything \"trivial\" by that definition. Tags: programming , coding-agents"
    },
    {
     "ref": "simon_willison#1",
     "title": "2026 in LLMs: The year of tools in a loop",
     "published": "2027-01-01T23:58:18+00:00",
     "summary": "2026 was an extraordinary year for LLMs. The AI labs found a business model which scored Anthropic a trillion dollar IPO. Agents are a useful category of software now. The practice of software development has been transformed almost beyond recognition - saying that 95% of your code was written by AI is no longer surprising. Deep Blue came for mathematics, cryptography, and game development. We're "
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Ben Collins",
     "published": "2027-01-01T01:39:12+00:00",
     "summary": "The best New Years Resolution I ever had was the year when I vowed if an article, song, joke, painting, TV show, movie, or anything moved me in some new or real way, I'd make a real effort to reach out to that person and let them know it made my life better. Many responded. It always made their day. A lot of people assume people making stuff are constantly getting drowned in compliments. It's actu"
    },
    {
     "ref": "simon_willison#3",
     "title": "unkernel",
     "published": "2026-12-31T23:47:39+00:00",
     "summary": "unkernel unkernel describes itself as \"a real Linux kernel, compiled to WebAssembly\". It's a new project from Pooya Parsa , who has serious open source credentials as maintainer/creator of Nitro , H3 , and UnJS . I've previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer where unkernel offers a smaller and faster mechanism where syscalls ar"
    },
    {
     "ref": "simon_willison#4",
     "title": "Grok 5 and River-1-Base",
     "published": "2026-12-31T23:33:36+00:00",
     "summary": "It's the last day of 2026 and two separate labs are rushing out one last model. SpaceX Super Intelligence (they embraced the \"SI\" embarrassment by renaming from SpaceXSI earlier this year - the name switched in their Terms of Service on October 12th ) just announced Grok 5 . Their internal benchmarks rank it highly: On real world SpaceX and Tesla engineering benchmarks, Grok 5 exceeds all publicly"
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Helen Toner",
     "published": "2026-12-30T12:44:22+00:00",
     "summary": "If Google's model weights were not stolen, they should make that crystal clear immediately. The current announcement makes it sound like the weights might indeed have been taken, which would be the first known case of this happening to a leading AI company. — Helen Toner , responding to Google's frustratingly vague announcement Unauthorized exfiltration from a testing environment Tags: ai-ethics ,"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Plaud says a hacker may have accessed your private recordings and conversations",
     "published": "2027-01-01T21:08:31+00:00",
     "summary": "Has someone ever recorded you with a Plaud AI voice recorder? It's possible that a hacker now has a complete recording, transcription, and / or AI summary of things you said. Plaud just announced a data breach, one where a hacker actually accessed the data. Plaud is one of the most popular brands of standalone […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Google raises Pixel 11 prices by up to $350",
     "published": "2027-01-01T18:03:32+00:00",
     "summary": "Google has raised prices across its Pixel 11 lineup, with the 512GB model going from $1,019 to $1,099, as spotted earlier by Tom's Guide and Droid Life. The price increases impact the Pixel 11 Pro models the most, as the price of the base Pixel 11 Pro with 256GB of storage has jumped from $1,099 […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Anthropic says it ‘unintentionally’ sent chat and location data to a third party",
     "published": "2027-01-01T16:56:47+00:00",
     "summary": "Anthropic said it \"unintentionally\" sent Claude chat titles and location data to the third-party fraud prevention platform, Sift, for more than two years. In an update on Friday, Anthropic wrote that \"Sift doesn't need all this data, and we shouldn't have sent it,\" as reported earlier by Axios and Business Insider. Sift's website says it […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Bela Lugosi’s Dracula and Boris Karloff’s Frankenstein are now in the public domain",
     "published": "2027-01-01T14:00:00+00:00",
     "summary": "The new year marks a new beginning - not only for you and me, but also for the trove of copyrighted works entering the public domain. This year, several notable films, books, songs, and artworks from 1931, in addition to sound recordings from 1926, are free to reuse and repurpose in the US. 2027 is […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Meet the new tech laws of 2027",
     "published": "2027-01-01T13:00:00+00:00",
     "summary": "As of today, AI and social media users in many states are living under new rules meant to limit online mental health hazards, rising energy costs, undisclosed AI deepfakes, and more. The laws include bans on algorithmic social media feeds for kids, demands for transparency for frontier AI model companies, and restrictions on how AI […]"
    },
    {
     "ref": "the_verge#5",
     "title": "What to expect at CES 2027",
     "published": "2027-01-01T13:00:00+00:00",
     "summary": "The biggest tech show of the year gets rolling next week, bringing the main players in the industry to Las Vegas. We'll be on-site to catch the best product demos, the most unique new gadgets, and the most confounding flops. It's the best place you can be to preview the technology these companies (mostly) hope […]"
    }
   ]
  }
 ]
}
</input>