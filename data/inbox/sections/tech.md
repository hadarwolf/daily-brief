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
     "title": "After 15 months with GrapheneOS, I won't go back to stock Android",
     "published": "2026-11-30T12:00:18+00:00",
     "summary": "It's not for everyone, but GrapheneOS isn't as much of a compromise as you might think."
    },
    {
     "ref": "ars_technica#1",
     "title": "Review: VisionQuest is a satisfying end to WandaVision trilogy",
     "published": "2026-11-29T18:23:27+00:00",
     "summary": "Clever production design, wry humor, and stellar performances make this a worthy MCU addition."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנון",
     "published": "2026-11-30T12:00:08+00:00",
     "summary": "למרות הקשיים הרבים, תחום הדיפנסטק הישראלי לא עוצר וממשיך להציג פיתוחים חדשים שעשויים לשנות את שדה הקרב הבא. הפעם, מדובר בסטארטאפ חדש מבית היוצר של מפקד יחידה 81 לשעבר ומפקד מערך המבצעים המיוחדים באגף המודיעין אשר, למרבה ההפתעה, המערכת שלו כבר נפרסה מבצעית בגבול לבנון. רואים את מה שאחרים לא רואים Oraqon Labs מפתחת מערכת […] The post עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנו"
    },
    {
     "ref": "geektime#1",
     "title": "אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה זה המפתח",
     "published": "2026-11-30T10:00:09+00:00",
     "summary": "מאת טל מוסקוביץ' ואדיר קנדל מי שחשבו שה-AI יחליש את המפתחים המנוסים, עשויים לגלות שהוא דווקא מעניק להם יתרון חדש. למעשה, לא רק שהמודלים לא מייתרים את תפקידי הפיתוח, אלא שבמקרים מסוימים הם דווקא מאפשרים למפתחים ותיקים לחזור למרכז העשייה. אנשים שהתרחקו מכתיבת קוד במשך שנים, אבל צברו ניסיון בתכנון מערכות, קבלת החלטות וריוויו, יכולים […] The post אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה "
    },
    {
     "ref": "geektime#2",
     "title": "אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס",
     "published": "2026-11-30T09:04:40+00:00",
     "summary": "רשימת ה\"30 מתחת ל-30\" של פורבס עדיין נחשבת להישג שהחברים בה מדגישים בפרופילי הלינקדאין שלהם, ויש שיאמרו שהתואר הזה מסליל אתכם אל עבר ההצלחה. אבל מה קורה כשיש כמה וכמה נבחרי עבר שסיימו את חייהם המקצועיים בכלא? ובכן, באופן מפתיע, בכלי התקשורת הכלכלי והוותיק לא ברחו מכך – והחליטו לפרסם רשימה חדשה שתעלה את אותם […] The post אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "גוגל מודה שחסמה חשבון של משתמש בטעות, ומשנה את הנהלים שלה",
     "published": "2026-11-30T08:03:12+00:00",
     "summary": "בואו נודה בזה. בין אם אנחנו רוצים או לא, חלק נכבד מהחיים שלנו מופקד בידי גוגל. המיילים, הקבצים וכמובן התמונות שלנו – רובם מקושרים לחשבון הגוגל שלנו, ואתם יודעים מה אומרים על ביצים וכמה כדאי לשים אותן בסל אחד. עצרתם פעם לחשוב מה יקרה ביום שבו חשבון הגוגל שלכם פשוט ייחסם ואתם תאבדו את הגישה […] The post גוגל מודה שחסמה חשבון של משתמש בטעות, ומשנה את הנהלים שלה appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "האם זה הסוף של ההודעה המעצבנת מחברת האשראי והבנקים?",
     "published": "2026-11-29T17:15:33+00:00",
     "summary": "תעצרו אותי אם זה נשמע לכם מוכר: אתם רוצים להזמין משהו באינטרנט, מסיימים למלא את העגלה, ממלאים את כל הפרטים הנדרשים, מוצאים את המיקוד שלכם, מוסיפים את כל פרטי האשראי, לוחצים על אישור וחושבים שסופסוף הגעתם לסוף ו… העסקה נכשלה. למה? אולי הקלדתם משהו לא נכון? אולי זה הקוד בגב הכרטיס? אה, לא. צריך לחכות […] The post האם זה הסוף של ההודעה המעצבנת מחברת האשראי והבנקים? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "למה טלגרם קוראת לכם לעדכן את האייפון בדחיפות?",
     "published": "2026-11-29T15:31:12+00:00",
     "summary": "אם אתם מאלה שדוחים שוב ושוב את עדכון התוכנה באייפון, ייתכן שבסוף השבוע קיבלתם תזכורת גם מטלגרם. לא, אנחנו לא על עדכונים מערוץ הטלגרם הרשמי של גיקטיים. אנחנו מדברים על הודעות שהגיעו למשתמשים שמריצים גרסאות ישנות של iOS. בהודעה, שנשלחת מהחשבון הרשמי של טלגרם באפליקציה, נכתב שגרסת המערכת שמותקנת במכשיר כוללת חולשות אבטחה שמסכנות את […] The post למה טלגרם קוראת לכם לעדכן את האייפון בדחיפות? appeared f"
    },
    {
     "ref": "geektime#6",
     "title": "דוח ממשלתי חדש: 60% מהמשרות בהייטק הישראלי נמצאות בסיכון בגלל AI",
     "published": "2026-11-29T10:08:40+00:00",
     "summary": "אם אתם עובדים בפיתוח תוכנה, ברשתות או באבטחת מידע, במשרד העבודה מעריכים שה-AI עלול לפגוע משמעותית בביקוש לתפקידים שלכם. אבל זה לא עוצר רק בהייטק הישראלי, וההשפעה עלולה להתרחב הרבה מעבר לכך. פחות משרות פתוחות, וגם השכר עלול להיפגע דוח חדש של משרד העבודה טוען כי כ-290 אלף מתוך 476 אלף המשרות במקצועות ההייטק בישראל […] The post דוח ממשלתי חדש: 60% מהמשרות בהייטק הישראלי נמצאות בסיכון בגלל AI appeared"
    },
    {
     "ref": "geektime#7",
     "title": "מרגישים שקלוד מפשל בכוונה? לאנת'רופיק יש תשובה בשבילכם",
     "published": "2026-11-29T08:35:12+00:00",
     "summary": "אתם שולחים את קלוד לעבוד, חוזרים למחשב מהפסקת הצהריים ומגלים שהוא החליט לבד אילו חלקים מהבקשה שלכם לבצע, במקום לבצע את כולה. כשאתם מעמתים אותו עם מה שקרה, הוא אפילו מודה שזו הייתה טעות. עכשיו כמה משתמשים טוענים שהטעויות האלו קורות באופן שיטתי, בעיקר כשהם מבקשים ממנו לעזור בפיתוח מודלי AI, כשאלו טוענים שהמודל \"מחבל\" […] The post מרגישים שקלוד מפשל בכוונה? לאנת'רופיק יש תשובה בשבילכם appeared first "
    },
    {
     "ref": "geektime#8",
     "title": "לא רק תל אביב: 17 ערים ישלחו לכם דוחות על צפירות בצמתים בעזרת מצלמות חכמות",
     "published": "2026-11-29T07:47:26+00:00",
     "summary": "הידעתם? אם אתם צופרים ברכב שלכם שלא לשם מניעת סכנה, אתם עוברים על החוק ועלולים לחטוף קנס מפנק. לא ידעתם? בקרוב כנראה תדעו כי כעת מתברר שהמצלמות שעומדות לעשות את זה באופן כמעט אוטומטי נמצאות בדרך לרחבי הארץ. כמעט 20 רשויות יתקינו את המצלמות בתחילת החודש הודיעה עיריית תל אביב-יפו כי היא בחרה ב-11 מיקומים […] The post לא רק תל אביב: 17 ערים ישלחו לכם דוחות על צפירות בצמתים בעזרת מצלמות חכמות appeared"
    },
    {
     "ref": "geektime#9",
     "title": "להביא סוכנים לפרודקשן ואז לתקוף אותם בעצמכם: האירועים המומלצים של השבוע",
     "published": "2026-11-28T17:00:58+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Agents at Work: Delegate, Automate, Stay in Control מתי? 7 […] The post להביא סוכנים לפרודקשן ואז לתקוף אותם בעצמכם"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Ask HN: Apple suspended my dev account 69 days ago and no human will respond",
     "published": "2026-11-30T09:28:41+00:00",
     "summary": "I'm an independent iOS developer. On September 22, 2026, 44 minutes after an update of my app finished processing, Apple suspended my Apple Developer Program membership. The email said my business \"might involve dealing with or transacting with digital assets\" because I'm \"located in the Russian Federation or the Republic of Belarus\". Both points are wrong: - My app shows public exchange rates (in"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Sudoku's Hidden Rule",
     "published": "2026-11-30T03:49:48+00:00",
     "summary": "Article URL: https://cyrusjavan.com/posts/solving-with-uniqueness/ Comments URL: https://news.ycombinator.com/item?id=50695539 Points: 298 # Comments: 135"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4",
     "published": "2026-11-30T00:53:27+00:00",
     "summary": "Article URL: https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4 Comments URL: https://news.ycombinator.com/item?id=50694304 Points: 223 # Comments: 173"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Ozempic indirectly boosts fertility, causing surprise pregnancies",
     "published": "2026-11-29T23:42:42+00:00",
     "summary": "Article URL: https://health.clevelandclinic.org/ozempic-babies Comments URL: https://news.ycombinator.com/item?id=50693701 Points: 279 # Comments: 253"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Claude and I found a dwarf planet candidate",
     "published": "2026-11-29T23:39:37+00:00",
     "summary": "https://www.scientificamerican.com/article/amateur-astronome... Comments URL: https://news.ycombinator.com/item?id=50693649 Points: 409 # Comments: 152"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Self-hosted software development factory",
     "published": "2026-11-29T23:36:19+00:00",
     "summary": "Article URL: https://kudmitry.com/articles/self-hosted-software-development-factory/ Comments URL: https://news.ycombinator.com/item?id=50693617 Points: 213 # Comments: 100"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Post-quantum encryption adoption",
     "published": "2026-11-29T23:31:48+00:00",
     "summary": "Article URL: https://radar.cloudflare.com/post-quantum Comments URL: https://news.ycombinator.com/item?id=50693569 Points: 316 # Comments: 167"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Banned from Google?",
     "published": "2026-11-29T23:02:27+00:00",
     "summary": "Article URL: https://bannedfromgoogle.com/ Comments URL: https://news.ycombinator.com/item?id=50693315 Points: 658 # Comments: 320"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Anthropic has made a major breakthrough in theoretical cryptanalysis",
     "published": "2026-11-29T19:54:02+00:00",
     "summary": "Article URL: https://twitter.com/AndrewCurran_/status/2127127873802911864 Comments URL: https://news.ycombinator.com/item?id=50691466 Points: 490 # Comments: 414"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Why I can't sell you a €1 email inbox",
     "published": "2026-11-29T18:35:02+00:00",
     "summary": "Article URL: https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/ Comments URL: https://news.ycombinator.com/item?id=50690685 Points: 883 # Comments: 405"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Underrated reasons to be thankful VI",
     "published": "2026-11-29T18:03:47+00:00",
     "summary": "Article URL: https://dynomight.net/thanks-6/ Comments URL: https://news.ycombinator.com/item?id=50690404 Points: 202 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Nearly 2B credentials exposed in a publicly accessible database",
     "published": "2026-11-29T17:26:09+00:00",
     "summary": "Article URL: https://www.expressvpn.com/research/2billion-credentials-exposed Comments URL: https://news.ycombinator.com/item?id=50690043 Points: 261 # Comments: 141"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "TrojanMaxxing: One-shotting VLM backdoors with weight-space programming",
     "published": "2026-11-29T17:12:02+00:00",
     "summary": "Article URL: https://arxiv.org/abs/2611.27425 Comments URL: https://news.ycombinator.com/item?id=50689903 Points: 237 # Comments: 74"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "If you want failover to work well, use it often",
     "published": "2026-11-29T17:02:54+00:00",
     "summary": "Article URL: https://bencane.com/posts/2026-11-25-failover-often/ Comments URL: https://news.ycombinator.com/item?id=50689816 Points: 444 # Comments: 119"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Borland's DOS compilers, rebuilt from their own binaries",
     "published": "2026-11-29T12:51:39+00:00",
     "summary": "Article URL: https://github.com/abedegno/borland-reborn Comments URL: https://news.ycombinator.com/item?id=50687448 Points: 244 # Comments: 84"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "\"This message has been on the screen for almost two hours now.\"",
     "published": "2026-11-28T18:57:47+00:00",
     "summary": "Article URL: https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/ Comments URL: https://news.ycombinator.com/item?id=50680841 Points: 296 # Comments: 175"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "How Engineers Designed a Mission to One of Jupiter’s Icy Moons",
     "published": "2026-11-26T14:00:02+00:00",
     "summary": "On 3 December 2026, a 30.5-meter-wide space probe will slingshot past Earth, picking up the speed it needs to reach Jupiter in 2030. The Europa Clipper is designed to investigate Jupiter’s enigmatic moon Europa and look for places that could support life in the ocean beneath the moon’s thick shell of ice. Tim Larson is the project manager for the mission at the Jet Propulsion Laboratory, and he sp"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Mitsubishi Electric Research Lab CEO on How He Reached the C-Suite",
     "published": "2026-11-24T19:00:01+00:00",
     "summary": "The trajectory from researcher to top executive at a leading R&D organization doesn’t happen overnight. It took Anthony Vetro nearly 30 years to climb the corporate ladder at Mitsubishi Electric Research Laboratories , in Cambridge, Mass. He joined MERL in 1996, right out of college, and he has worked there ever since. Vetro probably is best known for his research in multimedia signal processing, "
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Learn How 5G NTN Architecture, Mobility, and Testing Shape 6G",
     "published": "2026-11-23T14:08:53+00:00",
     "summary": "What you will learn about: How 3GPP standards from Release 15 to Release 19 built the foundation of NR-NTN, and why NTN extends 5G coverage to oceans, rural regions, and disaster zones. How transparent and regenerative satellite payload architectures differ, and what each choice means for round trip time, link budget, and hardware complexity. Why long distances, fast-moving satellites, and Doppler"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "AI learns from us. How can we learn from AI?",
     "published": "2026-11-30T10:00:00+00:00",
     "summary": "“Is data failing us?” That was the question AI reporter Grace Huckins set out to answer in their award-winning book proposal, which explored how AI was fundamentally changing science. The resulting book, The Prediction Revolution: AI and the Future of Science is coming out on December 3 in the US. In this excerpt, Huckins explores…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: Innovators Under 35 nominations are open, and a bionic window into the mind",
     "published": "2026-11-27T13:00:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Our 2027 Innovators Under 35 competition is now open Every year, MIT Technology Review honors 35 of the world’s brightest young scientists, entrepreneurs, and inventors in our Innovators Under 35 list.…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison",
     "published": "2026-11-29T23:58:09+00:00",
     "summary": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison I made my second appearance on Lenny Rachitsky's podcast this morning (recorded on the 16th of November), a follow-up to our conversation back in April . We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents. At one point Lenny asked me if I think we w"
    },
    {
     "ref": "simon_willison#1",
     "title": "sqlite-utils 4.2.2",
     "published": "2026-11-29T22:28:22+00:00",
     "summary": "Release: sqlite-utils 4.2.2 A pretty sizable bugfix release for sqlite-utils , featuring contributions from Sanidhya Saluja, Caldera, Ilya Khalafi, Syed Ahnaf Raza, Pengyi Peng, Agustin Saiz, Yewan Moon, Zihan Dai, Tanbir Hossain Ramim, Peter Olkhovets, and LucioLiu. Tags: sqlite-utils , sqlite"
    },
    {
     "ref": "simon_willison#2",
     "title": "Code-driven AI illustrations are more useful than images from dedicated image models",
     "published": "2026-11-28T17:45:40+00:00",
     "summary": "An interesting trend in frontier LLMs released in the second half of 2026 is that they tend to be much better at visual reasoning and creative \"design\" than their predecessors. If you ask these text-output models to create a 2D image (or a 3D model, as discussed here previously ), you're very likely to get a useful result, and you may even get one that's aesthetically impressive. Most importantly,"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-charts-pie 0.1a0",
     "published": "2026-11-28T06:28:23+00:00",
     "summary": "Release: datasette-charts-pie 0.1a0 I don't like pie charts or donut charts, so I left them out of datasette-charts - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are! Here are live demos (in Datasette Lite) of Pie , Donut , Sunburst , Rose . Tags: datasette-charts , datasette , visualization"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-charts 0.5a0",
     "published": "2026-11-28T02:50:55+00:00",
     "summary": "Release: datasette-charts 0.5a0 After some extensive prototyping, I added three new chart types to Datasette Charts: Calendar heatmaps , where density of dates over a year is represented as a heatmap calendar. Box plots , capturing the variance of a numeric value by representing the quartiles, median, minimum and maximum values. Active over time , which detects start / end date pairs and uses them"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette-charts 0.4a0",
     "published": "2026-11-27T23:57:17+00:00",
     "summary": "Release: datasette-charts 0.4a0 The new datasette-charts plugin has its own plugin hook to allow other plugins to define new chart types, but I hadn't actually used it for anything yet. I had Claude Opus 5.5 build an experimental plugins just to try out the hook and it came up with a bunch of friction points in the design. This release addresses those, which should make building additional chart p"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The very fun Nex Playground is 30 percent off during Cyber Monday",
     "published": "2026-11-30T12:15:00+00:00",
     "summary": "The Nex Playground motion-controlled game console made for kids is on sale for $209 during Cyber Monday at Amazon, Best Buy, and Target, a $90 discount from its usual price, and the lowest we’ve seen since the price went up from $250 in April. For $60 more, you can pick up a price-reduced bundle from […]"
    },
    {
     "ref": "the_verge#1",
     "title": "The best Cyber Monday deals we’ve found so far",
     "published": "2026-11-30T11:27:20+00:00",
     "summary": "Cyber Monday is here, capping off the weekend full of holiday deals and discounts with one final round of offers. Only a few of the best deals expired over the course of the last few days, though in most cases, it’s simply a case of one retailer no longer offering a deal while others still […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Apple’s trusty USB-C EarPods are half off during Cyber Monday",
     "published": "2026-11-30T11:15:00+00:00",
     "summary": "Not all great gifts cost a ton of money. If you know someone constantly plagued by dead (or misplaced) wireless earbuds, snag them a pair of wired USB-C Apple EarPods while they’re down to just $9.99 (originally $19.99) at Best Buy. Already one of the best values in audio thanks to their pretty solid sound […]"
    },
    {
     "ref": "the_verge#3",
     "title": "US county court is now paper-only following cybersecurity incident",
     "published": "2026-11-30T10:35:46+00:00",
     "summary": "The Cook County Circuit Court clerk's office is temporarily switching to paper-only operations after a cybersecurity incident knocked its case management system offline. The move to manually process \"all case types\" is in effect from Monday November 30th, according to a notice released by the court, and will continue until the database issues are resolved. […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The best Cyber Monday deals you can already shop",
     "published": "2026-11-29T22:21:43+00:00",
     "summary": "Editor’s note: Cyber Monday is now happening, but we’re not celebrating on this page. We’ve moved location to a new post where we’re adding and subtracting deals live, so head over there to keep up with the latest. We’ll no longer update this page. Cyber Monday is just around the corner, giving you one last […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Jensen Huang scheduled to testify before Congress this week",
     "published": "2026-11-29T21:43:48+00:00",
     "summary": "Nvidia's on-again, off-again CEO is scheduled to testify before both houses of Congress this week. Nvidia General Counsel Tim Teter will also face questioning from members of select House committees in a closed-door session on Wednesday. On Tuesday, members of three different House committees, including the intelligence and foreign affairs committees, will sit Huang down […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Lip Critic’s Theft World is a thrilling blast of electro-punk",
     "published": "2026-11-29T21:01:01+00:00",
     "summary": "I won't lie, I do feel like this weekend's pick is cheating. I did recommend it when it dropped in May in a Bandcamp Friday thread. But for those who missed it - go listen to Theft World by Lip Critic. Their 2024 album, Hex Dealer, is a chaotic mashup of dance music, hardcore noise […]"
    },
    {
     "ref": "the_verge#7",
     "title": "My Frame TV died on Black Friday, so I bought a Hisense instead",
     "published": "2026-11-29T20:30:00+00:00",
     "summary": "It was 4PM on Black Friday. I’d just prepped two towering plates of Thanksgiving leftovers for me and my husband, Brian, and was about to sit down on the couch to watch Florida and Florida State battle it out at the start of college football rivalry weekend. Only the TV wouldn’t turn on. This isn’t […]"
    },
    {
     "ref": "the_verge#8",
     "title": "RuneScape breached, dev says change your password ASAP",
     "published": "2026-11-29T20:02:26+00:00",
     "summary": "RuneScape and Old School RuneScape went offline Saturday after developer Jagex detected unauthorized access to its systems. It later confirmed a breach that exposed millions of player email addresses and potentially hashed passwords and authenticator information. Service has been restored, and Jagex is recommending that all players immediately change their passwords. While it's very difficult […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Qobuz is my streaming service of choice, and it’s on sale during Cyber Monday",
     "published": "2026-11-29T20:00:00+00:00",
     "summary": "Every audio review I do, I stream music with Qobuz. And for Cyber Monday, there are deals for up to 20 percent off on streaming gift cards and up to 60 percent off on selected album downloads. As always, you can also try out the streaming service free for 30 days. So what is Qobuz, […]"
    }
   ]
  }
 ]
}
</input>