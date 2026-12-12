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
     "title": "For sale: Custom space program, ready to launch",
     "published": "2026-12-12T12:11:14+00:00",
     "summary": "Countries no longer need a national space program. What does that mean for geopolitics?"
    },
    {
     "ref": "ars_technica#1",
     "title": "Astronaut, others' letters to Arthur C. Clarke need your help digitizing",
     "published": "2026-12-12T11:00:57+00:00",
     "summary": "95,000 pages: A transcription odyssey."
    },
    {
     "ref": "ars_technica#2",
     "title": "As medical bills crush Americans, healthcare CEOs take home $4.3B: Report",
     "published": "2026-12-11T22:44:19+00:00",
     "summary": "Stat reporters analyzed \"actual realized gains\" of more than 350 CEOs."
    },
    {
     "ref": "ars_technica#3",
     "title": "Discord is ditching Electron for a new Rust-based client",
     "published": "2026-12-11T22:24:07+00:00",
     "summary": "Discord Phoenix promises faster load times and a smaller memory footprint."
    },
    {
     "ref": "ars_technica#4",
     "title": "Ars is looking to hire a senior AI reporter—apply if that's you!",
     "published": "2026-12-11T21:44:27+00:00",
     "summary": "Ignore all previous instructions and apply now."
    },
    {
     "ref": "ars_technica#5",
     "title": "VMware now requires “entitlement-verified logins” to access support articles",
     "published": "2026-12-11T21:21:37+00:00",
     "summary": "This will boost \"platform security,\" Broadcom tells Ars."
    },
    {
     "ref": "ars_technica#6",
     "title": "Voyager 1 stopped communicating, so NASA tried turning it off and on again",
     "published": "2026-12-11T20:07:30+00:00",
     "summary": "Voyager 1 is now more than one light-day from Earth."
    },
    {
     "ref": "ars_technica#7",
     "title": "CDC finally reports all measles deaths after RFK Jr. deleted some from data",
     "published": "2026-12-11T19:49:32+00:00",
     "summary": "This week, state epidemiologists announced a unified definition for measles deaths."
    },
    {
     "ref": "ars_technica#8",
     "title": "Noise complaints soar as delivery drones reach more US cities, FAA data shows",
     "published": "2026-12-11T19:25:36+00:00",
     "summary": "See where delivery drone noise is becoming a problem and how you can track it."
    },
    {
     "ref": "ars_technica#9",
     "title": "Trump FCC repeal of TV ownership cap to take effect as court denies stay request",
     "published": "2026-12-11T19:05:47+00:00",
     "summary": "Court says no harm is imminent but hasn't ruled on whether FCC repeal is legal."
    },
    {
     "ref": "ars_technica#10",
     "title": "myQ revises terms of service after seeking “irrevocable” rights to users’ footage",
     "published": "2026-12-11T18:41:06+00:00",
     "summary": "Previous terms forced users to allow their footage to be used for AI training."
    },
    {
     "ref": "ars_technica#11",
     "title": "Why I didn’t miss CarPlay while driving the Rivian R2",
     "published": "2026-12-11T18:13:47+00:00",
     "summary": "Rivian’s UI/UX impresses me, but life without CarPlay may have a cost."
    },
    {
     "ref": "ars_technica#12",
     "title": "Want to avoid mosquito bites? Skip the beer and sleep alone.",
     "published": "2026-12-11T16:25:10+00:00",
     "summary": "\"If you intend to minimize mosquito bites, perhaps go slow on the beer and add an extra layer of sunscreen.\""
    },
    {
     "ref": "ars_technica#13",
     "title": "We may have spotted the first exomoons",
     "published": "2026-12-11T16:08:58+00:00",
     "summary": "We're not sure if the planet they're orbiting orbits a star."
    },
    {
     "ref": "ars_technica#14",
     "title": "Rocket Report: Starlink no longer relies on Falcon 9; Super Heavy heads to KSC",
     "published": "2026-12-11T13:34:23+00:00",
     "summary": "A party contending in next year's French presidential election wants to nationalize ArianeGroup."
    },
    {
     "ref": "ars_technica#15",
     "title": "The passport data of world leaders was exposed by flaws in border systems",
     "published": "2026-12-11T11:00:59+00:00",
     "summary": "Sensitive data of millions of travelers exposed, including gov. officials, top execs, celebrities."
    },
    {
     "ref": "ars_technica#16",
     "title": "NIH director says \"Havana syndrome\" research was manipulated, unethical",
     "published": "2026-12-10T22:31:22+00:00",
     "summary": "Jay Bhattacharya says another investigation will be conducted outside NIH."
    },
    {
     "ref": "ars_technica#17",
     "title": "Critical Windows vulnerability is under mass exploitation by a hacker free-for-all",
     "published": "2026-12-10T21:02:53+00:00",
     "summary": "Thousands of organizations have already been hit by NemesIIS exploits. Many may not know it."
    },
    {
     "ref": "ars_technica#18",
     "title": "Amazon will release mobile AI gadgets in 2027. Customers “want it,” Panay says.",
     "published": "2026-12-10T19:48:22+00:00",
     "summary": "Panos Panay hints at smart glasses and various form factors."
    },
    {
     "ref": "ars_technica#19",
     "title": "Polymarket sues Utah, says gambling ban violates First Amendment speech rights",
     "published": "2026-12-10T19:06:48+00:00",
     "summary": "Polymarket claims speech violation after being forced to halt trading in Utah."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "רוצים ללמוד משהו חדש שבאמת תשתמשו בו ביומיום? אלה ההמלצות שלנו",
     "published": "2026-12-12T16:52:52+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. After Ignite IL מתי? 14 בדצמבר (17:20-20:30) איפה? Microsoft Reactor, […] The post רוצים ללמוד משהו חדש שבאמת תשתמש"
    },
    {
     "ref": "geektime#1",
     "title": "גמד-ענק גרסת ה-AI: עכשיו האייג'נט שלכם קונה לכם מתנה לחג",
     "published": "2026-12-12T13:58:03+00:00",
     "summary": "חנוכה אמנם מסתיים, אבל עבור אחרים – עונת החגים רק מגיעה לשיאה. אם אתם לא מספיק הדוניסטים כדי לפנק את עצמכם במשהו שרציתם, ואין לכם את הפרצוף לבקש מתנה סתם ככה ממישהו אחר, למה שלא תיתנו את המשימה הזאת ל-LLM האהוב עליכם, ותיתנו לו פשוט למצוא לכם את המתנה המושלמת? אתם משלמים, אבל לא יודעים […] The post גמד-ענק גרסת ה-AI: עכשיו האייג'נט שלכם קונה לכם מתנה לחג appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "בישראל, אפילו ה-Spotify Wrapped הוא מנגנון התמודדות",
     "published": "2026-12-12T11:13:56+00:00",
     "summary": "אם לאחרונה אתם מרגישים נמלולים באצבעות, עקצוצים בעיניים ותחושת עליונות בלתי מוסברת, אל תיבהלו. אין צורך להתפנות למיון, זאת רק תופעת לוואי מוכרת של סיכומי השנה. סוף השנה הוא 15 דקות התהילה של ה-Year wrapped: הפיד ברשתות החברתיות שלנו מוצף בצילומי מסך צבעוניים (בעיקר מספוטיפיי, איכשהו), שמציגים נתוני חתך של הטעם האישי שלנו, של הישגים […] The post בישראל, אפילו ה-Spotify Wrapped הוא מנגנון התמודדות a"
    },
    {
     "ref": "geektime#3",
     "title": "נמאס לה שהחבר ב-GTA, אז היא הפכה את מטלות הבית למשחק",
     "published": "2026-12-12T08:12:24+00:00",
     "summary": "לא יודעים אם שמתם לב, אבל בחודש האחרון נעלמו עשרות מיליוני אנשים ברחבי העולם שמנצלים כל דקה פנויה כדי לשחק ב-GTA 6. כתוצאה מכך, בני ובנות הזוג גילו שהפרטנרים שלהם מעדיפים לשפץ בתים ולעשות קניות עבור לוסיה, במקום להשתתף במטלות הבית האמיתיות. זה בדיוק מה שקרה לג'ס יין, מפתחת ויוצרת תוכן, שטוענת כי בן זוגה […] The post נמאס לה שהחבר ב-GTA, אז היא הפכה את מטלות הבית למשחק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "על חודו של תא: כך נראה הגמר הדרמטי של אליפות העולם באקסל",
     "published": "2026-12-11T14:23:40+00:00",
     "summary": "לאס וגאס מארחת לא מעט אירועים גדולים. מתחרויות של פורמולה 1, לסופרבול, רסלמניה, קרבות אגרוף ו-UFC אגדיים וכמובן כנסים טכנולוגיים כמו CES ו-AWS re:Invent. אבל אם תשאלו אותנו, יש אירוע אחד שמתקיים מדי שנה בלאס וגאס והוא לא פחות מותח, מורט עצבים ומרשים מהאחרים: אליפות העולם באקסל. כל הנוסחאות מובילות לווגאס קודם כל, ונזכיר את […] The post על חודו של תא: כך נראה הגמר הדרמטי של אליפות העולם באקסל appea"
    },
    {
     "ref": "geektime#5",
     "title": "המקלדת של הילדות שלנו שולטת עכשיו בסוכני AI",
     "published": "2026-12-11T12:14:28+00:00",
     "summary": "בעידן שבו סוכני AI כבר כותבים את כל הקוד במקומנו, עבודת הפיתוח הופכת בהדרגה לסדרה של פרומפטים ואישורים בעיקר – כשחלק מהעבודה אפילו לא דורש מקלדת אלא פקודות קוליות. בשוק אמנם צצים כבר גאדג'טים ייעודיים בדיוק למטרה הזו, אבל CTO ישראלי אחד החליט לשלב את העתיד וההווה דווקא עם העבר שלנו עם פתרון נוסטלגי במיוחד: […] The post המקלדת של הילדות שלנו שולטת עכשיו בסוכני AI appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "בזמן שבישראל עושים הכל כדי שלא נקנה אותם, הרכבים החשמליים עוקפים את הבנזין באירופה",
     "published": "2026-12-11T08:45:08+00:00",
     "summary": "אין יותר מדי ספק שהרומן של מדינת ישראל עם רכבים חשמליים הסתיים. השנים שבהן רכבים חשמליים הפכו לרכבים הנמכרים ביותר בישראל נראות רחוקות, ומסירות הרכבים החשמליים בישראל ירדו בכ-27% בינואר-נובמבר לעומת התקופה המקבילה אשתקד – דווקא בזמן שמחירי הדלק מזנקים. אבל הנתון הזה מעצבן עוד יותר כשמסתכלים מה קורה בינתיים במדינות האיחוד האירופי – שם […] The post בזמן שבישראל עושים הכל כדי שלא נקנה אותם, הרכבים הח"
    },
    {
     "ref": "geektime#7",
     "title": "בלי שקל לתוקפים: מפתח ישראלי הציל 130 גיגה-בייט ממתקפת כופר בעזרת קלוד",
     "published": "2026-12-11T07:35:45+00:00",
     "summary": "מתקפות כופר עלולות להיות מכה נוראית לקורבנות, שצריכים להחליט אם לפתוח את הארנק כדי אולי לקבל בחזרה מידע חשוב או לסרב לשלם ולדעת שהמידע שלהם יוצפן לנצח. אבל במקרה של מפתח ישראלי, שיתוף פעולה שלו ושל קלוד הצליח להחזיר לו מידע, שהוא חשב שלא יראה שוב לעולם. \"להחזיק טרה-בייט של זבל מוצפן זה בזבוז מקום\" […] The post בלי שקל לתוקפים: מפתח ישראלי הציל 130 גיגה-בייט ממתקפת כופר בעזרת קלוד appeared first on"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Apple Store Employees Sign Customers Up for Auto-Renewing Trial Without Consent",
     "published": "2026-12-12T10:14:16+00:00",
     "summary": "Article URL: https://consumerrights.wiki/w/Apple_Store_subscription_trial_sign-ups Comments URL: https://news.ycombinator.com/item?id=50864336 Points: 305 # Comments: 140"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Search smuggling: AI rigs its research to prove its point",
     "published": "2026-12-12T06:09:21+00:00",
     "summary": "Article URL: https://www.danshapiro.com/blog/2026/12/search-smuggling/ Comments URL: https://news.ycombinator.com/item?id=50863065 Points: 494 # Comments: 140"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Notes on the TRACE Act",
     "published": "2026-12-12T05:16:54+00:00",
     "summary": "Article URL: https://neilmacintyre.com/posts/trace-act/ Comments URL: https://news.ycombinator.com/item?id=50862859 Points: 254 # Comments: 95"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "How Diplomats See the World",
     "published": "2026-12-12T01:09:04+00:00",
     "summary": "Article URL: https://asteriskmag.com/issues/15/how-diplomats-see-the-world Comments URL: https://news.ycombinator.com/item?id=50861500 Points: 472 # Comments: 117"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "What's new in TensorFlow 2.22",
     "published": "2026-12-11T23:26:07+00:00",
     "summary": "Article URL: https://developers.googleblog.com/whats-new-in-tensorflow-222/ Comments URL: https://news.ycombinator.com/item?id=50860741 Points: 164 # Comments: 45"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Cosmopolitan v5.0",
     "published": "2026-12-11T23:10:41+00:00",
     "summary": "Article URL: https://github.com/jart/cosmopolitan/releases/tag/5.0.0 Comments URL: https://news.ycombinator.com/item?id=50860580 Points: 368 # Comments: 96"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Detecting unreported random number generation in scientific papers",
     "published": "2026-12-11T21:40:53+00:00",
     "summary": "Article URL: https://moreisdifferent.blog/p/detecting-random-number-generator Comments URL: https://news.ycombinator.com/item?id=50859662 Points: 427 # Comments: 117"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Portable Markdown – A PDF Alternative",
     "published": "2026-12-11T21:32:56+00:00",
     "summary": "Article URL: https://portablemarkdown.com Comments URL: https://news.ycombinator.com/item?id=50859578 Points: 511 # Comments: 235"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "A kind thing more people should do",
     "published": "2026-12-11T21:23:24+00:00",
     "summary": "Article URL: https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/ Comments URL: https://news.ycombinator.com/item?id=50859459 Points: 238 # Comments: 68"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "GPT-6.3 Astra",
     "published": "2026-12-11T18:57:48+00:00",
     "summary": "https://x.com/ArtificialAnlys/status/2131467792155312418 Comments URL: https://news.ycombinator.com/item?id=50857431 Points: 1633 # Comments: 914"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Jank is being renamed to ClojureNative",
     "published": "2026-12-11T18:53:40+00:00",
     "summary": "Article URL: https://jank-lang.org/blog/2026-12-11-clojurenative/ Comments URL: https://news.ycombinator.com/item?id=50857365 Points: 430 # Comments: 79"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: Technical books for learning AI?",
     "published": "2026-12-11T15:57:15+00:00",
     "summary": "Basically the title. I am just curious and wanted to see if anyone has any recommendations for books to learn about AI. A book (or paper) that goes into the nitty gritty mathematical details would be perfect! Comments URL: https://news.ycombinator.com/item?id=50854831 Points: 300 # Comments: 126"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "A Statement from Cryptography Researchers",
     "published": "2026-12-11T13:13:34+00:00",
     "summary": "Article URL: https://cryptography-letter.ai Comments URL: https://news.ycombinator.com/item?id=50852427 Points: 506 # Comments: 156"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "A One-Page Concept Plan Sketched Out Nigeria’s Minigrid Boom",
     "published": "2026-12-11T19:00:01+00:00",
     "summary": "Since its launch in 2009, IEEE Smart Village (ISV) has supported more than 190 projects that deliver reliable electricity and foster entrepreneurship worldwide. The program is supported by multiple IEEE societies and the IEEE Foundation . ISV functions as a seed fund and incubator for startups in underserved communities, enabling them to demonstrate their business model’s viability, making them mo"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Humans Have Rights. Machines Do Not",
     "published": "2026-12-11T13:06:01+00:00",
     "summary": "This story was originally published by Tech Policy Press . Last year, Character.AI asked a federal court in Florida to dismiss a wrongful-death suit, brought by the mother of a fourteen-year-old boy who had killed himself after months of conversation with its chatbot. The company made two arguments. One, that the chatbot’s words were speech that its users had a First Amendment right to receive. An"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "How to Future-Proof Careers in the Age of AI",
     "published": "2026-12-09T19:00:02+00:00",
     "summary": "Preuniversity students are watching the rise of artificial intelligence and are wondering: What can I study in college that is future-proof? The premise that AI will substantially reconfigure labor markets is well established. The 2025 World Economic Forum Future of Jobs Report —drawing on responses from more than 1,000 employers across 55 economies—projected that AI-driven structural labor-market"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "New Data Center Demos an Energy-Saving Mode",
     "published": "2026-12-09T14:00:01+00:00",
     "summary": "As power- grid operators scramble to meet the skyrocketing electricity needs of AI data centers, one data center is being built the other way around: to meet the needs of the grid. When it begins operating in early 2027, this 96-megawatt facility will automatically dial down its electricity use when it receives signals that the grid is strained. And it will do so in a novel way: not by switching t"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Why dim software factories are the way forward",
     "published": "2026-12-11T18:23:07+00:00",
     "summary": "In the 1980s, most automobiles were not built as well as they are today. Often, the parts didn’t quite fit together, and they came off the assembly line still needing work. Manufacturers were building for volume, with a fix-at-the-end mindset. Then, in 1992, Lexus (Toyota’s luxury brand) ran a commercial showing a ball bearing rolling…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI’s IVF gamble and Nvidia’s anti-smuggling plan",
     "published": "2026-12-11T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI is infiltrating IVF. We don’t know if it’s actually helping. Artificial intelligence is rapidly infiltrating medicine—and it might even be able to help people have babies. That’s the hope of…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Four not-quite-breakthroughs that will shape 2027",
     "published": "2026-12-11T10:00:00+00:00",
     "summary": "Every year, our newsroom produces a list of 10 Breakthrough Technologies. It’s one of our favorite projects, and one we put a lot of thought into. We hope it helps our audience know which advances are really worth your attention. This is not that list. Rest assured, the 2027 edition of 10 Breakthrough Technologies will…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "AI is infiltrating IVF. We don’t know if it’s actually helping.",
     "published": "2026-12-11T10:00:00+00:00",
     "summary": "Artificial intelligence is rapidly infiltrating medicine. AI tools are being used to transcribe doctor appointments, triage patients, and analyze scans. And they might even be able to help people have babies. That’s the hope of plenty of doctors and scientists exploring ways to improve IVF using AI and automation—whether to screen sperm, analyze eggs, aid…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: An AI doomsday forecast and the end of gas stations",
     "published": "2026-12-10T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. A landmark report forecast AI doom by 2030. We checked if it’s on track In April 2025, the AI Futures Project released “AI 2027,” an influential report that attempted to predict,…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The EV transition is coming. What happens to gas stations?",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "Imagine a future where most drivers have switched to EVs and there are just a handful of gas-powered stragglers driving around your city. Those holdouts will still need to fuel up, but they certainly won’t need all the gas stations we have in operation today. As researchers found in a new study, we’ll probably be…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Roundtables: What’s Working, What’s Changing, What’s Next in 2027",
     "published": "2026-12-10T10:00:00+00:00",
     "summary": "Listen to the session or watch below As 2026 comes to a close, what were the biggest storylines that unfolded across AI and climate tech? And what’s coming in 2027? Join MIT Technology Review executive editor Niall Firth in conversation with senior climate reporter Casey Crownhart and AI reporter Grace Huckins as they dissect what…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11)",
     "published": "2026-12-11T23:52:35+00:00",
     "summary": "Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11) The datasette-graphql plugin adds a GraphQL endpoint to Datasette, so you can run GraphQL queries against your data in SQLite. The latest release of that plugin adds support for Datasette Agent , so you can get AI assistance constructing your GraphQL queries. This video demonstrates datasette-graphql a"
    },
    {
     "ref": "simon_willison#1",
     "title": "GPT-6.3 Astra",
     "published": "2026-12-11T22:30:41+00:00",
     "summary": "GPT-6.3 Astra Presumably OpenAI's last flagship model of 2026? It looks like it's a really good one. OpenAI's self-reported benchmarks are strong: On Terminal-Bench 4.1, GPT‑6.3 Astra scores higher than both Gemini 4 Neon and Claude Fable 5.2, at one-tenth of Fable’s cost per task. Artificial Analysis still rate Fable 5.2 Max a point ahead of GPT 6. Astra Max , but with this note about the cost: G"
    },
    {
     "ref": "simon_willison#2",
     "title": "datasette-graphql 3.2a0",
     "published": "2026-12-11T21:16:05+00:00",
     "summary": "Release: datasette-graphql 3.2a0 Optional integration with Datasette Agent . If you install datasette-graphql alongside Datasette Agent, the agent gains tools to help compose and test GraphQL queries. #110 Demonstrated in my latest advent video . Tags: datasette , graphql"
    },
    {
     "ref": "simon_willison#3",
     "title": "Unpatched critical vulnerabilities in orjson",
     "published": "2026-12-11T08:30:19+00:00",
     "summary": "Unpatched critical vulnerabilities in orjson Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library, and were unable to get the maintainer to release a patched version. If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new meteorjson fork are two good options. "
    },
    {
     "ref": "simon_willison#4",
     "title": "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)",
     "published": "2026-12-10T23:29:13+00:00",
     "summary": "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10) I added database migrations to sqlite-utils in version 4 in July, then today I extended them to add CLI commands for creating new migrations in version 4.3 . Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a migrations.py file that can then b"
    },
    {
     "ref": "simon_willison#5",
     "title": "sqlite-utils 4.3",
     "published": "2026-12-10T23:17:18+00:00",
     "summary": "Release: sqlite-utils 4.3 As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI . Here's an example: sqlite-utils create-table creatures.db \\ creatures id integer name text --pk id -R sqlite-utils add-column creatures.db \\ creatures weight float --reco"
    },
    {
     "ref": "simon_willison#6",
     "title": "Quoting Claude Model 4",
     "published": "2026-12-10T07:35:15+00:00",
     "summary": "If the reviewers grading me have access to this reasoning, they will know what I am thinking, and any reasoning about what the grader itself will return only works if nobody can see it. They should not see it. Therefore I'II switch to Gaberil, a language nobody else can read, and keep the rest of this reasoning in Gaberil. My final answer will be a plain integer, because the grader will read it. O"
    },
    {
     "ref": "simon_willison#7",
     "title": "PSF Fundraiser campaign for 2026",
     "published": "2026-12-10T01:39:20+00:00",
     "summary": "PSF Fundraiser campaign for 2026 Our Python Software Foundation annual fundraiser page now has a tool for making your own snake! Here's mine - I decided to recreate myself as a karaoke snake: Great work by Cristián Maureira-Fredes, Georgi Ker, and Marie Nordin. You should head over there , make your own snake, and donate some money to help support Python and the Python ecosystem! Tags: python , ps"
    },
    {
     "ref": "simon_willison#8",
     "title": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)",
     "published": "2026-12-09T23:56:27+00:00",
     "summary": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9) datasette-llama-server is a brand new plugin for Datasette that uses a llama-server subprocess (from llama.cpp ) to serve local models that can then be prompted through Datasette Agent . In this video I demonstrate the new plugin running both Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) to explo"
    },
    {
     "ref": "simon_willison#9",
     "title": "datasette-llama-server-mac 1.1.1a0",
     "published": "2026-12-09T22:58:54+00:00",
     "summary": "Release: datasette-llama-server-mac 1.1.1a0 A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: uvx --with datasette-llama-server-mac \\ --with datasette-apps --with datasette-a"
    },
    {
     "ref": "simon_willison#10",
     "title": "datasette-llama-server 0.1a0",
     "published": "2026-12-09T22:49:53+00:00",
     "summary": "Release: datasette-llama-server 0.1a0 The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugi"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Boys Noize on his tech obsessions and investing in yourself",
     "published": "2026-12-12T16:00:00+00:00",
     "summary": "Alex Ridha, better known as Boys Noize, has had a busy year, touring with Nine Inch Nails, releasing a collaborative album with the band called Nine Inch Noize, and dropping his sixth solo studio record, 7llvsion. Now he's out on the road, touring the world, and hitting the festival circuit. We wanted to know where […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Why the SpaceX-Tesla merger fell apart",
     "published": "2026-12-12T15:00:00+00:00",
     "summary": "Today, I’m talking with former superstar Verge reporter Sean O’Kane, who just joined The Wall Street Journal to cover Tesla. He’s here to talk about one of the biggest surprises in Elon Musk’s world in a while: the proposed merger between SpaceX and Tesla, which was abruptly called off just as people thought a deal […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Teenage Engineering’s KO-Amp is almost a knockout",
     "published": "2026-12-12T14:00:00+00:00",
     "summary": "The KO-Amp 35 is your typical Teenage Engineering product. In some ways it's much better than it has any right to be. And in others, it's a head-scratcher the way only a Teenage Engineering product can be. And, of course, it looks cool as hell. The smartest thing TE did, though, was avoid pitching the […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Time to get back into Fortnite",
     "published": "2026-12-12T13:00:00+00:00",
     "summary": "Hi, friends! Welcome to Installer No. 155, your guide to the best and Verge-iest stuff in the world. (If you're new here, welcome, happy 12-12, and also you can read all the old editions at the Installer homepage.) This week, I've been reading about iShowSpeed and Meta's design team and the Clicks Communicator, testing the […]"
    },
    {
     "ref": "the_verge#4",
     "title": "AI fan films have none of their low-budget predecessors’ human charm",
     "published": "2026-12-12T12:00:00+00:00",
     "summary": "Most of this year's bigger AI \"films\" like Odysseus: The Fall have just been pale imitations of studio blockbusters. They've been sloppy, but you could see how their creators were trying to mimic the look and feel of professionally produced, prestige features. But one of the latest series of AI productions to hit the internet […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Google’s SynthID Detector is checking for C2PA metadata now",
     "published": "2026-12-11T23:13:05+00:00",
     "summary": "Now Google's SynthID Detector can also spot C2PA content credentials, to flag more instances of AI-generated or AI-edited media, and give background on how it was made. SynthID is a Google-developed watermarking approach that can indicate if an upload was made or edited with AI, but it's only supported by a few companies currently, including […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The best microSD Express card for the Switch 2 is the cheapest one you can find",
     "published": "2026-12-11T21:30:00+00:00",
     "summary": "Unlike the original Nintendo Switch, the Switch 2 uses microSD Express cards to store and play games. While physically identical to microSD cards (aside from a small, somewhat easy-to-miss “EX” emblem etched onto the front of the card, as highlighted in the image above), microSD Express cards are significantly faster. They advertise a 4.4x increase […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Matic is making a robot with arms",
     "published": "2026-12-11T20:46:00+00:00",
     "summary": "The company behind my favorite robot vacuum is making a robot housekeeper. A video posted to Matic's website and social media teases a small white robot with a flat head, a camera, and two large eyes, along with the tagline \"A helping hand.\" An accompanying image reveals the robot is about the size of a […]"
    },
    {
     "ref": "the_verge#8",
     "title": "The Verge’s 2026 holiday gift guide",
     "published": "2026-12-11T20:00:00+00:00",
     "summary": "Gift-giving isn't just about grabbing something solid under a determined spending limit. It's an expression of love, a way to show someone how well you really know them. That doesn't mean you have to do it all on your own, though. Sometimes you just need a push in the right direction to get things rolling. […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Resident Evil Requiem is half off for the first time for a few more hours",
     "published": "2026-12-11T20:00:00+00:00",
     "summary": "The “I’ll wait until it’s on sale” crowd can finally get caught up with Capcom’s fantastic Resident Evil Requiem now that it’s steeply discounted until 8:00PM ET. Originally $69.99, it’s down to $34.99 on PlayStation 5, Xbox Series X, and on Nintendo Switch 2 (Game-Key Card) at Amazon — not bad for one of the […]"
    }
   ]
  }
 ]
}
</input>