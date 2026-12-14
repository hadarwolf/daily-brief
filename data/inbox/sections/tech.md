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
     "title": "El Niños can trigger disease outbreaks. Can surveillance get ahead of it?",
     "published": "2026-12-13T12:05:14+00:00",
     "summary": "As \"Super El Niño” breaks records, an early-warning model can help detect disease."
    },
    {
     "ref": "ars_technica#1",
     "title": "For sale: Custom space program, ready to launch",
     "published": "2026-12-12T12:11:14+00:00",
     "summary": "Countries no longer need a national space program. What does that mean for geopolitics?"
    },
    {
     "ref": "ars_technica#2",
     "title": "Astronaut, others' letters to Arthur C. Clarke need your help digitizing",
     "published": "2026-12-12T11:00:57+00:00",
     "summary": "95,000 pages: A transcription odyssey."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "שוב שרפתם את תקציב ה-AI? וובינר חדש ימנע את זה",
     "published": "2026-12-13T12:00:28+00:00",
     "summary": "יום ראשון בבוקר. ה-VP R&D מגלה שסוכן AI, שכל תפקידו היה לסכם טיקטים, נכנס ללולאה ובמהלך סוף השבוע שרף יותר טוקנים ממה שכל הצוות צורך בחודש. אף אחד לא קיבל התראה, ואף אחד לא יודע מי הפעיל אותו ולמה. זה לא באג, אלא פשוט אחד מתוצרי הלוואי של המרוץ להטמעת AI בארגונים: מחזורי הפיתוח התקצרו […] The post שוב שרפתם את תקציב ה-AI? וובינר חדש ימנע את זה appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#1",
     "title": "רשות הפרטיות מזהירה: משקפיים חכמים הם \"אסון\" שעלול להיגמר בכלא",
     "published": "2026-12-13T10:00:42+00:00",
     "summary": "אם תכננתם להתחדש בזוג משקפיים חכמים כמו Ray Ban Meta, שרק לאחרונה הושקו רשמית בישראל, שימו לב: הרשות להגנת הפרטיות במשרד המשפטים פרסמה עמדה רשמית וחריפה, ומזהירה שהגאדג'ט עלול להפוך לכלי מעקב חשאי אחרי אנשים תמימים ומזהירה מעבירות שדינן מאסר. הנורה הקטנה לא מספיקה על פי הרשות להגנת הפרטיות, הבעיה המרכזית היא שהמשקפיים החכמים האלו […] The post רשות הפרטיות מזהירה: משקפיים חכמים הם \"אסון\" שעלול להיג"
    },
    {
     "ref": "geektime#2",
     "title": "כנס ה-AI Agent Security הראשון בישראל מזמין אתכם לעלות על הבמה",
     "published": "2026-12-13T09:33:38+00:00",
     "summary": "גיקטיים גאה להציג את CONTROL: כנס ה-AI Agent Security הראשון בישראל, שיענה על השאלה: איך מעניקים לסוכנים אוטונומיה לבצע משימות במקומנו – מבלי לאבד עליהם שליטה? צוותי פיתוח מטמיעים סוכני AI ארגוניים שמתחברים למערכות אמיתיות, מקבלים החלטות ומבצעים פעולות באופן עצמאי. הם כותבים ומריצים קוד, ניגשים למאגרי מידע רגישים, מתחברים לכלי פיתוח ומפעילים תהליכים עסקיים […] The post כנס ה-AI Agent Security הראש"
    },
    {
     "ref": "geektime#3",
     "title": "הזוכה קרא על הבמה להחרים את מיקרוסופט בגלל ישראל. ואז הגיעה הכבשה שהיא כולנו",
     "published": "2026-12-13T09:01:51+00:00",
     "summary": "בסוף השבוע האחרון התקיים טקס פרסי המשחקים לשנת 2026. זה היה, כצפוי, הלילה של GTA 6, שזכה כמעט בכל קטגוריה שבה היה מועמד. אבל הוא לא יכול היה לנצח בקטגוריית Games for Impact, כי מסיבה לא ברורה משחק על מקרי שוד, רציחות וסמים לא נכנס לקטגוריית המשחקים שמעודדים התנהגות חברתית חיובית. אבל מי שכן נכלל […] The post הזוכה קרא על הבמה להחרים את מיקרוסופט בגלל ישראל. ואז הגיעה הכבשה שהיא כולנו appeared firs"
    },
    {
     "ref": "geektime#4",
     "title": "רשות התחרות דורשת צו מניעה נגד חסימת אינסטינקט בישראל",
     "published": "2026-12-13T08:44:36+00:00",
     "summary": "רשות התחרות הודיעה הבוקר (א') כי תפעל להגשת צו מניעה בהול, כדי למנוע ממטא לחסום בישראל את Instinct בוואטסאפ. נזכיר שהבוקר קיבלו משתמשים בישראל הודעה על כך שהתמיכה בוואטסאפ בחשבון שלהם תסתיים מחר, 14 בדצמבר, והציעה להם מעבר לערוצים אחרים כמו טלגרם, סיגנל, iMessage והאפליקציה החדשה של אינסטינקט. לקראת החסימה של מטא, השיקה אינסטינקט בימים […] The post רשות התחרות דורשת צו מניעה נגד חסימת אינסטינקט בי"
    },
    {
     "ref": "geektime#5",
     "title": "קיבלתם הבוקר הודעה מ-Instinct? יש לכם כמה אופציות עכשיו",
     "published": "2026-12-13T07:45:33+00:00",
     "summary": "אם אתם כמוני והתרגלתם לנהל את החיים שלכם דרך הודעות וואטסאפ לסוכן ה-AI של Instinct, למטא יש תוכניות אחרות בשבילכם. החל ממחר (ב') השאלטר יורד, אבל נראה שהמייסד הצעיר של הסטארטאפ לא ממש מתרגש מהצעד הדורסני של מטא – והוא כבר הכין למשתמשים כמה חלופות. המנכ\"ל לא מפחד \"הודעת שירות לגבי חשבון ה-Instinct שלכם: התמיכה […] The post קיבלתם הבוקר הודעה מ-Instinct? יש לכם כמה אופציות עכשיו appeared first on גי"
    },
    {
     "ref": "geektime#6",
     "title": "רוצים ללמוד משהו חדש שבאמת תשתמשו בו ביומיום? אלה ההמלצות שלנו",
     "published": "2026-12-12T16:52:52+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. After Ignite IL מתי? 14 בדצמבר (17:20-20:30) איפה? Microsoft Reactor, […] The post רוצים ללמוד משהו חדש שבאמת תשתמש"
    },
    {
     "ref": "geektime#7",
     "title": "גמד-ענק גרסת ה-AI: עכשיו האייג'נט שלכם קונה לכם מתנה לחג",
     "published": "2026-12-12T13:58:03+00:00",
     "summary": "חנוכה אמנם מסתיים, אבל עבור אחרים – עונת החגים רק מגיעה לשיאה. אם אתם לא מספיק הדוניסטים כדי לפנק את עצמכם במשהו שרציתם, ואין לכם את הפרצוף לבקש מתנה סתם ככה ממישהו אחר, למה שלא תיתנו את המשימה הזאת ל-LLM האהוב עליכם, ותיתנו לו פשוט למצוא לכם את המתנה המושלמת? אתם משלמים, אבל לא יודעים […] The post גמד-ענק גרסת ה-AI: עכשיו האייג'נט שלכם קונה לכם מתנה לחג appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "בישראל, אפילו ה-Spotify Wrapped הוא מנגנון התמודדות",
     "published": "2026-12-12T11:13:56+00:00",
     "summary": "אם לאחרונה אתם מרגישים נמלולים באצבעות, עקצוצים בעיניים ותחושת עליונות בלתי מוסברת, אל תיבהלו. אין צורך להתפנות למיון, זאת רק תופעת לוואי מוכרת של סיכומי השנה. סוף השנה הוא 15 דקות התהילה של ה-Year wrapped: הפיד ברשתות החברתיות שלנו מוצף בצילומי מסך צבעוניים (בעיקר מספוטיפיי, איכשהו), שמציגים נתוני חתך של הטעם האישי שלנו, של הישגים […] The post בישראל, אפילו ה-Spotify Wrapped הוא מנגנון התמודדות a"
    },
    {
     "ref": "geektime#9",
     "title": "נמאס לה שהחבר ב-GTA, אז היא הפכה את מטלות הבית למשחק",
     "published": "2026-12-12T08:12:24+00:00",
     "summary": "לא יודעים אם שמתם לב, אבל בחודש האחרון נעלמו עשרות מיליוני אנשים ברחבי העולם שמנצלים כל דקה פנויה כדי לשחק ב-GTA 6. כתוצאה מכך, בני ובנות הזוג גילו שהפרטנרים שלהם מעדיפים לשפץ בתים ולעשות קניות עבור לוסיה, במקום להשתתף במטלות הבית האמיתיות. זה בדיוק מה שקרה לג'ס יין, מפתחת ויוצרת תוכן, שטוענת כי בן זוגה […] The post נמאס לה שהחבר ב-GTA, אז היא הפכה את מטלות הבית למשחק appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "I’m leaving Canonical and planning to support open source software in Namibia",
     "published": "2026-12-13T23:31:19+00:00",
     "summary": "Article URL: https://vurt.org/articles/leaving-canonical/ Comments URL: https://news.ycombinator.com/item?id=50882876 Points: 187 # Comments: 41"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Ask HN: What are you working on? (December 2026)",
     "published": "2026-12-13T19:58:37+00:00",
     "summary": "What are you working on? What have you been curious about lately? Comments URL: https://news.ycombinator.com/item?id=50880426 Points: 182 # Comments: 610"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release",
     "published": "2026-12-13T19:39:58+00:00",
     "summary": "Article URL: https://gravitylinux.org/blog/m4-release/ Comments URL: https://news.ycombinator.com/item?id=50880229 Points: 395 # Comments: 185"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "AI is writing the equivalent of the public internet every 15 days",
     "published": "2026-12-13T19:06:06+00:00",
     "summary": "Article URL: https://www.sid.ai/research/llm-output-vs-human-text Comments URL: https://news.ycombinator.com/item?id=50879862 Points: 364 # Comments: 243"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Google Fi adds Verizon as a second 5G network",
     "published": "2026-12-13T18:56:23+00:00",
     "summary": "https://www.reddit.com/r/GoogleFi/comments/1xt0uqi/fis_new_n... https://arstechnica.com/google/2026/11/google-fi-adds-suppor... Comments URL: https://news.ycombinator.com/item?id=50879762 Points: 204 # Comments: 148"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Rust Needs to Decentralize",
     "published": "2026-12-13T15:46:35+00:00",
     "summary": "Article URL: https://jyn.dev/rust-needs-to-decentralize/ Comments URL: https://news.ycombinator.com/item?id=50877748 Points: 189 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "First steps on a new server",
     "published": "2026-12-13T14:28:14+00:00",
     "summary": "Article URL: https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/ Comments URL: https://news.ycombinator.com/item?id=50876802 Points: 436 # Comments: 203"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Deterministic BitTorrent Infohashes for Open-Weight Models",
     "published": "2026-12-13T14:26:20+00:00",
     "summary": "Article URL: https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md Comments URL: https://news.ycombinator.com/item?id=50876782 Points: 267 # Comments: 41"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "I turned my hometown into a 144 km² open world by talking to an old Echo Dot",
     "published": "2026-12-13T14:14:38+00:00",
     "summary": "Article URL: https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/ Comments URL: https://news.ycombinator.com/item?id=50876644 Points: 314 # Comments: 147"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Ask HN: Best podcasts of 2026?",
     "published": "2026-12-13T13:22:22+00:00",
     "summary": "For me: - TBPN - World War II with Tom Hanks - Bear Hunt - Prof G Markets - Philosphize This! - Stratechery - Sean Carroll’s Mindscape - Cheeky Pint Comments URL: https://news.ycombinator.com/item?id=50876124 Points: 228 # Comments: 305"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Engineered fabric cools skin by up to 12°C in extreme heat",
     "published": "2026-12-13T11:30:43+00:00",
     "summary": "Article URL: https://www.kaust.edu.sa/en/news/engineered-fabric-cools-skin-by-up-to-12-degrees-celsius-in-extreme-heat Comments URL: https://news.ycombinator.com/item?id=50875205 Points: 265 # Comments: 121"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Disappearing White Christmas",
     "published": "2026-12-13T10:33:27+00:00",
     "summary": "Article URL: https://www.adriankrebs.ch/blog/white-christmas/ Comments URL: https://news.ycombinator.com/item?id=50874752 Points: 399 # Comments: 227"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors",
     "published": "2026-12-12T21:18:38+00:00",
     "summary": "Article URL: https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/ Comments URL: https://news.ycombinator.com/item?id=50869724 Points: 462 # Comments: 160"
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
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)",
     "published": "2026-12-13T23:45:15+00:00",
     "summary": "shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13) Earlier this year I added the shot-scraper video command to my shot-scraper CLI tool for taking screenshots and interacting with web pages from the terminal. shot-scraper video uses a YAML format to describe a sequence of actions to be taken against a website while recording a video. The format is designed to be"
    },
    {
     "ref": "simon_willison#1",
     "title": "GPT-6.3 Astra is a beast at video creation and 3D modeling",
     "published": "2026-12-13T22:16:51+00:00",
     "summary": "It's only been generally available for about 48 hours, but it's quickly becoming apparent that one of the most impressive capabilities of OpenAI's new GPT-6.3 Astra is its talent for 2D and 3D animation and modeling. I'll share some of my own experiments and dig into how it achieved these results. 2D animated AI mega-slop Matthew Berman shared his result for the prompt \"Make the most AI-slop video"
    },
    {
     "ref": "simon_willison#2",
     "title": "Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12)",
     "published": "2026-12-12T23:54:53+00:00",
     "summary": "Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12) This video introduces the brand new datasette-auth-atproto plugin for Datasette, which adds the ability to \"Sign in with Bluesky\", or any other AT Protocol identity, to your Datasette instance. Unlike datasette-auth-github , this plugin does not require you to first configure an OAuth provider with a "
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-auth-atproto 0.1",
     "published": "2026-12-12T23:35:39+00:00",
     "summary": "Release: datasette-auth-atproto 0.1 A new authentication plugin for Datasette, and the subject of today's advent video . It lets you sign in to any Datasette instance using a Bluesky account or other compatible AT Protocol identifier. The experience feels a lot like OpenAI, even to the point of using a URL-like identifier (my Bluesky/AT Protocol handle is simonwillison.net ) as the identity to kic"
    },
    {
     "ref": "simon_willison#4",
     "title": "Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11)",
     "published": "2026-12-11T23:52:35+00:00",
     "summary": "Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11) The datasette-graphql plugin adds a GraphQL endpoint to Datasette, so you can run GraphQL queries against your data in SQLite. The latest release of that plugin adds support for Datasette Agent , so you can get AI assistance constructing your GraphQL queries. This video demonstrates datasette-graphql a"
    },
    {
     "ref": "simon_willison#5",
     "title": "GPT-6.3 Astra",
     "published": "2026-12-11T22:30:41+00:00",
     "summary": "GPT-6.3 Astra Presumably OpenAI's last flagship model of 2026? It looks like it's a really good one. OpenAI's self-reported benchmarks are strong: On Terminal-Bench 4.1, GPT‑6.3 Astra scores higher than both Gemini 4 Neon and Claude Fable 5.2, at one-tenth of Fable’s cost per task. Artificial Analysis still rate Fable 5.2 Max a point ahead of GPT 6. Astra Max , but with this note about the cost: G"
    },
    {
     "ref": "simon_willison#6",
     "title": "datasette-graphql 3.2a0",
     "published": "2026-12-11T21:16:05+00:00",
     "summary": "Release: datasette-graphql 3.2a0 Optional integration with Datasette Agent . If you install datasette-graphql alongside Datasette Agent, the agent gains tools to help compose and test GraphQL queries. #110 Demonstrated in my latest advent video . Tags: datasette , graphql"
    },
    {
     "ref": "simon_willison#7",
     "title": "Unpatched critical vulnerabilities in orjson",
     "published": "2026-12-11T08:30:19+00:00",
     "summary": "Unpatched critical vulnerabilities in orjson Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library, and were unable to get the maintainer to release a patched version. If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new meteorjson fork are two good options. "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Justice made more music for GTA VI than the rest of their albums combined",
     "published": "2026-12-13T19:43:13+00:00",
     "summary": "Justice have already had a storied career, but now the French electronic duo can add scoring the biggest video game ever to their resume. Xavier de Rosnay and Gaspard Augé created the score for Grand Theft Auto VI, scored the biggest hit of their career, and recently sat down with the BBC to talk about […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Nintendo’s Switch 2 Sports Resort bundle is $30 off for the holidays",
     "published": "2026-12-13T15:34:23+00:00",
     "summary": "If you’re looking for last-minute deals on Nintendo games and consoles ahead of the holidays, you’re in luck. Now through December 19th, the Nintendo Switch 2 and Switch Sports Resort Bundle, which includes a three-month individual subscription to Nintendo Switch Online and a digital copy of Switch Sports Resort, is available for $499 ($30 off) […]"
    },
    {
     "ref": "the_verge#2",
     "title": "My favorite albums of 2026",
     "published": "2026-12-13T15:30:00+00:00",
     "summary": "Every year I sit down and put together a list of my personal favorite albums. It's a thing I've done pretty regularly since high school (I can't help that I love a list). So, please indulge me for my final weekend media recommendation as I present my favorite albums of 2026. The year was definitely […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Sega wants players to vote on what franchise to bring back in 2027",
     "published": "2026-12-13T15:28:44+00:00",
     "summary": "Alex Kidd? Space Harrier? D? Ecco? Sega is asking the public which classic franchise it should bring back. The company is running a poll on the Sega Universe site giving people the opportunity to vote on their favorites. The page reads: SEGA has created countless titles in its storied history. SEGA Universe brings these games […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Boox’s Picco takes the tiny e-reader crown",
     "published": "2026-12-13T15:00:00+00:00",
     "summary": "Boox’s phone-sized Palma was one of the first pocketable e-readers, and Xteink’s devices quickly became a popular alternative over the past year for being smaller and cheaper. The Picco is Boox’s attempt to compete with Xteink’s e-readers by trading Android for simplified software that focuses on reading instead of trying to replicate everything a phone […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Why I’m returning the hottest cameras of the year",
     "published": "2026-12-13T14:00:00+00:00",
     "summary": "Last weekend, I put 2026's hottest new cameras to the ultimate test - a kids' ballet recital. Can you really call yourself a techy parent until you've fought for grainy footage of tutu-wearing 6-year-olds in a poorly lit auditorium? I'd never gotten any decent video in this room with my DJI Osmo Pocket 3, since […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Dune vs. Avengers is a fight for the soul of blockbuster movies",
     "published": "2026-12-13T13:00:00+00:00",
     "summary": "This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on the constantly changing world of entertainment, follow Andrew Webster. The Stepback arrives in our subscribers' inboxes on Sunday at 8AM ET. Opt in for The Stepback here. How it started Barbenheimer was a special moment for […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Researchers derailed AI cyberattacks with video games",
     "published": "2026-12-12T19:13:02+00:00",
     "summary": "Security firm Tracebit demonstrated that, in some cases, video games could distract AI agents tasked with executing cyberattacks. In an experimental setting, researchers asked several agents to perform a security assessment of a vulnerable AWS environment. But the researchers left roadblocks in their way, in the form of games modeled on Tetris, Space Invaders, Breakout, […]"
    },
    {
     "ref": "the_verge#8",
     "title": "I tested a bunch of Switch 2 screen protectors, and these are the best",
     "published": "2026-12-12T18:00:00+00:00",
     "summary": "A glass screen protector is one of the few essentials that I strongly recommend to every Nintendo Switch 2 owner. In fact, it should be a priority to stick one onto the console’s screen as soon as possible to avoid accidental scratches. To test the candidates below, I installed and removed Switch 2 screen protectors […]"
    },
    {
     "ref": "the_verge#9",
     "title": "OpenAI’s new water and power numbers are missing the big picture",
     "published": "2026-12-12T17:24:57+00:00",
     "summary": "OpenAI is measuring its environmental impact in sesame seeds and seconds of TV watched, not the toll data centers actually take in communities. In a new technical report and blog post published this week, OpenAI revealed that a single ChatGPT query uses a median 0.33 watt-hours of energy - or roughly 15 seconds of television […]"
    }
   ]
  }
 ]
}
</input>