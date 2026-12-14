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
     "title": "Trolls exploit Xbox moderation to get players suspended over GTA VI achievement",
     "published": "2026-12-14T17:55:56+00:00",
     "summary": "Microsoft says it has fixed an issue that \"incorrectly suspended\" many players."
    },
    {
     "ref": "ars_technica#1",
     "title": "The Nissan Sentra review: Someone remembered how to make a good car",
     "published": "2026-12-14T17:20:58+00:00",
     "summary": "The sub-$30,000 sedan still exists, and this one is actually rather decent."
    },
    {
     "ref": "ars_technica#2",
     "title": "Monkeys solve the \"knapsack problem\" using approaches like algorithms",
     "published": "2026-12-14T17:10:12+00:00",
     "summary": "Evidence suggests they identify an upper bounds on the best possible result."
    },
    {
     "ref": "ars_technica#3",
     "title": "The free Gemini Agent begins rolling out in Gemini app today",
     "published": "2026-12-14T17:00:04+00:00",
     "summary": "The Gemini Agent lives in a single continuous chat across mobile, web, macOS, and Windows."
    },
    {
     "ref": "ars_technica#4",
     "title": "\"Zombie Planets\" appear to harbor life, but that may be an illusion",
     "published": "2026-12-14T15:38:29+00:00",
     "summary": "New study casts doubt on how we read atmospheric gases to find extraterrestrial life."
    },
    {
     "ref": "ars_technica#5",
     "title": "The Soviet space program was born there—now it's part of NASA's new Moon program",
     "published": "2026-12-14T14:59:03+00:00",
     "summary": "\"We look forward to working with NASA.\""
    },
    {
     "ref": "ars_technica#6",
     "title": "AI vultures devour remains of bankrupt companies and feast on employee data",
     "published": "2026-12-14T12:00:59+00:00",
     "summary": "FTC urged to stop sketchy bankruptcy sales as Google prepares to buy Spirit data."
    },
    {
     "ref": "ars_technica#7",
     "title": "El Niños can trigger disease outbreaks. Can surveillance get ahead of it?",
     "published": "2026-12-13T12:05:14+00:00",
     "summary": "As \"Super El Niño” breaks records, an early-warning model can help detect disease."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "לגוגל יש דרך חדשה להריץ אפליקציות אנדרואיד על מק",
     "published": "2026-12-14T16:30:28+00:00",
     "summary": "גוגל בונה כלי חדש בשם apksim (או droidsim), שאותו החביאה ב-Android CLI, ממשק שורת הפקודה שלה למפתחי אנדרואיד, ומאפשר להריץ אפליקציות אנדרואיד ישירות על המק – בלי שימוש באמולטור כלשהו ובלי שימוש במכונה וירטואלית. איך זה עובד? בדרך כלל, כדי להריץ אפליקציית אנדרואיד על מק, אתם צריכים להרים מכונת אנדרואיד וירטואלית ורק עליה להריץ את […] The post לגוגל יש דרך חדשה להריץ אפליקציות אנדרואיד על מק appeare"
    },
    {
     "ref": "geektime#1",
     "title": "התוכנית הזו תסדר לכם פיילוטים אצל לקוחות גלובליים",
     "published": "2026-12-14T12:33:52+00:00",
     "summary": "יזמים יכולים לבנות היום מוצר בתוך כמה שבועות בעזרת מודלי AI. אבל למצוא לו לקוחות בחו\"ל זה כבר סיפור אחר. גם אם יש לסטארטאפ כלים שחוסכים שעות עבודה לצוותי השיווק, לפעמים עוברים חודשים עד שהוא מצליח לקבוע פגישה עם מנהלת שיווק ברשת קמעונאית בארה\"ב. הפגישות האלה קריטיות – הן עשויות להוביל לפיילוט, ובהמשך גם לעסקה. […] The post התוכנית הזו תסדר לכם פיילוטים אצל לקוחות גלובליים appeared first on גיקטיים"
    },
    {
     "ref": "geektime#2",
     "title": "אחרי שסירב לאקזיט, סטארטאפ הקוונטום הישראלי חושף סבב גיוס חדש",
     "published": "2026-12-14T12:00:01+00:00",
     "summary": "הפידים שלכם כנראה היו מלאים במילה \"קוונטי\" בשבועיים האחרונים, בעיקר סביב הצפנה פוסט-קוונטית – על רקע הגילויים של מעבדות ה-AI והחשש משבירת שיטות הצפנה קריטיות. סטארטאפ ישראלי בתחום הקוונטים, שרוצה להכניס מחשבים קוונטיים קטנים למקרר, חושף היום סבב גיוס וכבר מגלה שוויתר על הצעות רכישה. איך מכניסים מיליון קיוביטים למקרר אחד? כדי שמחשב קוונטי יפתור […] The post אחרי שסירב לאקזיט, סטארטאפ הקוונטום הישרא"
    },
    {
     "ref": "geektime#3",
     "title": "אילת רוצה את הסטארטאפ שלכם, ויש לה הצעה בשווי מיליון שקל בשנה",
     "published": "2026-12-14T09:23:22+00:00",
     "summary": "כמה חודשים הסטארטאפ שלכם יכול לשרוד לפני שנגמר הכסף בקופה? זאת כנראה השאלה שהכי מלחיצה מייסדים ובכירים בהייטק, במיוחד בישראל. משך ה-Runway מושפע מגורמים רבים: חברות מגייסות בדולרים אבל משלמות שכר והוצאות מקומיות בשקלים, מה שמגדיל את ה-Burn Rate בפועל; מודלים ותשתיות AI מגדילים את ההוצאה התפעולית; מחזורי מכירה ארוכים ואישורים משפטיים עלולים לדחות את […] The post אילת רוצה את הסטארטאפ שלכם, ויש לה ה"
    },
    {
     "ref": "geektime#4",
     "title": "אנת'רופיק חשפה \"חנות אפליקציות\" לקלוד",
     "published": "2026-12-14T08:32:39+00:00",
     "summary": "בעידן ה-Vibe Coding קל מתמיד לבנות לעצמכם אפליקציות קטנות לעבודה, אבל מה אם הקולגה שלכם כבר בנה בדיוק את אותו כלי או אפילו יותר טוב? אנת'רופיק משיקה בבטא פיצ'ר חדש לקלוד שהופך את ה-Artifacts למעין \"חנות אפליקציות\" או גלריה משותפת – כזו שמאפשרת לא רק להשתמש בתוצרים של אחרים, אלא גם לשכפל ולשנות אותם לצרכים […] The post אנת'רופיק חשפה \"חנות אפליקציות\" לקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "מיקרוסופט חסמה משתמשים בגלל משימה ב-GTA 6",
     "published": "2026-12-14T07:18:58+00:00",
     "summary": "כן. אם אתם קוראים את הכתבה הזאת עכשיו ולא מבינים למה אתם לא משחקים כרגע ב-GTA 6 במקום – אני איתכם. אבל יכול להיות שאם אתם משחקים ב-Xbox, כדאי לכם לקחת הפסקה קלה מהמשחק, כי בשעות האחרונות משתמשים רבים מדווחים שהם נחסמו מהחשבון שלהם, וזאת לאחר שהשלימו משימה מאוד ספציפית. הפרס שמקבלים על השלמת משימה […] The post מיקרוסופט חסמה משתמשים בגלל משימה ב-GTA 6 appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "לא, זה לא רק אצלכם: קריסות בכל העולם של וואטסאפ, אינסטגרם ופייסבוק",
     "published": "2026-12-14T05:58:04+00:00",
     "summary": "זה לא רק אצלכם ולא יעזור אם תוציאו מהשקע ותחברו שוב. דיווחים בכל העולם על קריסה בשירותים שונים בהם אינסטגרם, וואטסאפ, פייסבוק ו-Threads. סתם, אף אחד לא באמת התלונן על Threads, אבל מה שברור הוא שמדובר בתקלה בשרתים של מטא, חברת האם של השירותים הפופולריים. על פי האתר הישראלי של שירות הניטור DownDetector, התקלות החלו […] The post לא, זה לא רק אצלכם: קריסות בכל העולם של וואטסאפ, אינסטגרם ופייסבוק appea"
    },
    {
     "ref": "geektime#7",
     "title": "שוב שרפתם את תקציב ה-AI? וובינר חדש ימנע את זה",
     "published": "2026-12-13T12:00:28+00:00",
     "summary": "יום ראשון בבוקר. ה-VP R&D מגלה שסוכן AI, שכל תפקידו היה לסכם טיקטים, נכנס ללולאה ובמהלך סוף השבוע שרף יותר טוקנים ממה שכל הצוות צורך בחודש. אף אחד לא קיבל התראה, ואף אחד לא יודע מי הפעיל אותו ולמה. זה לא באג, אלא פשוט אחד מתוצרי הלוואי של המרוץ להטמעת AI בארגונים: מחזורי הפיתוח התקצרו […] The post שוב שרפתם את תקציב ה-AI? וובינר חדש ימנע את זה appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "רשות הפרטיות מזהירה: משקפיים חכמים הם \"אסון\" שעלול להיגמר בכלא",
     "published": "2026-12-13T10:00:42+00:00",
     "summary": "אם תכננתם להתחדש בזוג משקפיים חכמים כמו Ray Ban Meta, שרק לאחרונה הושקו רשמית בישראל, שימו לב: הרשות להגנת הפרטיות במשרד המשפטים פרסמה עמדה רשמית וחריפה, ומזהירה שהגאדג'ט עלול להפוך לכלי מעקב חשאי אחרי אנשים תמימים ומזהירה מעבירות שדינן מאסר. הנורה הקטנה לא מספיקה על פי הרשות להגנת הפרטיות, הבעיה המרכזית היא שהמשקפיים החכמים האלו […] The post רשות הפרטיות מזהירה: משקפיים חכמים הם \"אסון\" שעלול להיג"
    },
    {
     "ref": "geektime#9",
     "title": "כנס ה-AI Agent Security הראשון בישראל מזמין אתכם לעלות על הבמה",
     "published": "2026-12-13T09:33:38+00:00",
     "summary": "גיקטיים גאה להציג את CONTROL: כנס ה-AI Agent Security הראשון בישראל, שיענה על השאלה: איך מעניקים לסוכנים אוטונומיה לבצע משימות במקומנו – מבלי לאבד עליהם שליטה? צוותי פיתוח מטמיעים סוכני AI ארגוניים שמתחברים למערכות אמיתיות, מקבלים החלטות ומבצעים פעולות באופן עצמאי. הם כותבים ומריצים קוד, ניגשים למאגרי מידע רגישים, מתחברים לכלי פיתוח ומפעילים תהליכים עסקיים […] The post כנס ה-AI Agent Security הראש"
    },
    {
     "ref": "geektime#10",
     "title": "הזוכה קרא על הבמה להחרים את מיקרוסופט בגלל ישראל. ואז הגיעה הכבשה שהיא כולנו",
     "published": "2026-12-13T09:01:51+00:00",
     "summary": "בסוף השבוע האחרון התקיים טקס פרסי המשחקים לשנת 2026. זה היה, כצפוי, הלילה של GTA 6, שזכה כמעט בכל קטגוריה שבה היה מועמד. אבל הוא לא יכול היה לנצח בקטגוריית Games for Impact, כי מסיבה לא ברורה משחק על מקרי שוד, רציחות וסמים לא נכנס לקטגוריית המשחקים שמעודדים התנהגות חברתית חיובית. אבל מי שכן נכלל […] The post הזוכה קרא על הבמה להחרים את מיקרוסופט בגלל ישראל. ואז הגיעה הכבשה שהיא כולנו appeared firs"
    },
    {
     "ref": "geektime#11",
     "title": "רשות התחרות דורשת צו מניעה נגד חסימת אינסטינקט בישראל",
     "published": "2026-12-13T08:44:36+00:00",
     "summary": "רשות התחרות הודיעה הבוקר (א') כי תפעל להגשת צו מניעה בהול, כדי למנוע ממטא לחסום בישראל את Instinct בוואטסאפ. נזכיר שהבוקר קיבלו משתמשים בישראל הודעה על כך שהתמיכה בוואטסאפ בחשבון שלהם תסתיים מחר, 14 בדצמבר, והציעה להם מעבר לערוצים אחרים כמו טלגרם, סיגנל, iMessage והאפליקציה החדשה של אינסטינקט. לקראת החסימה של מטא, השיקה אינסטינקט בימים […] The post רשות התחרות דורשת צו מניעה נגד חסימת אינסטינקט בי"
    },
    {
     "ref": "geektime#12",
     "title": "קיבלתם הבוקר הודעה מ-Instinct? יש לכם כמה אופציות עכשיו",
     "published": "2026-12-13T07:45:33+00:00",
     "summary": "אם אתם כמוני והתרגלתם לנהל את החיים שלכם דרך הודעות וואטסאפ לסוכן ה-AI של Instinct, למטא יש תוכניות אחרות בשבילכם. החל ממחר (ב') השאלטר יורד, אבל נראה שהמייסד הצעיר של הסטארטאפ לא ממש מתרגש מהצעד הדורסני של מטא – והוא כבר הכין למשתמשים כמה חלופות. המנכ\"ל לא מפחד \"הודעת שירות לגבי חשבון ה-Instinct שלכם: התמיכה […] The post קיבלתם הבוקר הודעה מ-Instinct? יש לכם כמה אופציות עכשיו appeared first on גי"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Service Degradation on Microsoft 365",
     "published": "2026-12-14T15:21:29+00:00",
     "summary": "Article URL: https://status.cloud.microsoft/#2026-12-14 Comments URL: https://news.ycombinator.com/item?id=50891222 Points: 176 # Comments: 72"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Ask HN: How do you deal with AI anxiety?",
     "published": "2026-12-14T14:50:12+00:00",
     "summary": "The last couple of years have been exhausting for me as I've been split between trying to convince myself that a big part of the AI hype is partly manufactured (a lot of astroturfing, lying by omission etc), since the investments are too big to fail and there's a lot of incentive to farm interactions online with it, and feeling like there's an actual massive job apocalypse coming soon as models be"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "HashiCorp HCP Terraform is still down after the weekend",
     "published": "2026-12-14T12:58:59+00:00",
     "summary": "Article URL: https://status.hashicorp.com Comments URL: https://news.ycombinator.com/item?id=50889233 Points: 361 # Comments: 212"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "DeepSeek-v4.1-Flash-1214",
     "published": "2026-12-14T12:40:17+00:00",
     "summary": "Article URL: https://api-docs.deepseek.com/zh-cn/updates/ Comments URL: https://news.ycombinator.com/item?id=50889013 Points: 1382 # Comments: 622"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "GitHub Sponsors is still not paying thousands of dollars to open source devs",
     "published": "2026-12-14T11:52:31+00:00",
     "summary": "Article URL: https://tadhglewis.dev/github-sponsors-not-paid/ Comments URL: https://news.ycombinator.com/item?id=50888574 Points: 1424 # Comments: 222"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Google Antigravity CLI: 287 GB written in ~3.5h for a 25 MB background task log",
     "published": "2026-12-14T10:40:24+00:00",
     "summary": "Article URL: https://github.com/google-antigravity/antigravity-cli/issues/1641 Comments URL: https://news.ycombinator.com/item?id=50888073 Points: 383 # Comments: 164"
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
     "title": "The AI clone economy",
     "published": "2026-12-14T18:07:49+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. In October, I had a lovely yet unsettling phone call with Brian Michel, a semi-retired nephrologist (that is, a doctor who works on kidneys), from his home in New Jersey. I was…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI clones of doctors and not-quite-breakthroughs",
     "published": "2026-12-14T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Doctors are getting paid $500 an hour to create AI clones of themselves Drug companies pay doctors billions of dollars each year for market research. But a wave of startups is…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Doctors are getting paid $500 an hour to create AI clones of themselves",
     "published": "2026-12-14T10:00:00+00:00",
     "summary": "Drug companies pay billions of dollars to doctors each year for market research, trying to understand why they prescribe the way they do, but a wave of startups is betting that they’ll try a cheaper and faster approach: paying to interview AI clones of those doctors instead of the real thing. The startups interview doctors…"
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
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Apple’s iOS 27.3 update expands Siri AI",
     "published": "2026-12-14T18:32:19+00:00",
     "summary": "Apple has just released iOS 27.3, introducing expanded capabilities for Siri AI alongside additional updates to the Safari, Health, and Apple TV apps on iPhones. It's another big software update since Apple launched its long-awaited Siri AI overhaul with iOS 27 in September, with Bloomberg reporting that even bigger multitasking-focused updates are expected for iOS […]"
    },
    {
     "ref": "the_verge#1",
     "title": "The sweat-resistant Beats 360 headphones are back to their best price",
     "published": "2026-12-14T18:17:55+00:00",
     "summary": "If you’re looking to get a head start on your fitness resolutions but prefer working out with over-ear headphones instead of earbuds, the Beats 360 have returned to their all-time low of $249 ($101 off) at Amazon, Best Buy, and Walmart. Unlike most over-ear headphones, the 360 are built to better withstand sweaty workouts (or […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Apple is delaying Siri Recap and Live Rewind",
     "published": "2026-12-14T18:16:12+00:00",
     "summary": "Apple is delaying Siri Recap and Live Rewind, two features that would've let users turn the Apple Watch Series 12 and Ultra 4 into always-listening devices. \"We are delaying the public release of Siri Recap and Live Rewind while we continue to refine them and address feedback from customers and the broader community,\" Apple spokesperson […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Apple CEO John Ternus says he uses AI ‘many times a day,’ and not just Siri",
     "published": "2026-12-14T17:37:01+00:00",
     "summary": "If you ask John Ternus, Apple isn't \"passive\" on AI - it just doesn't want to \"ship technology for technology's sake.\" Apple's sluggish roll-out of its AI features was one of the biggest problems facing Apple's new CEO when he took over for Tim Cook earlier this year, as the company continues to lag behind […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Gemini AI is getting a Muse-like agentic makeover",
     "published": "2026-12-14T17:00:00+00:00",
     "summary": "Google is giving Gemini a big revamp that makes it look and work more similarly to buzzy AI agents like Meta's Muse. Google is playing a little catch-up here. While Google arguably beat Meta to AI agents with the impressive Gemini Spark earlier this year, that was initially gated behind Google's AI Ultra plan, and […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The PlayStation 5 and PS5 Pro are back in stock (update: sold out)",
     "published": "2026-12-14T15:59:39+00:00",
     "summary": "Editor’s note: Both consoles have sold out at Amazon, so we’re hanging the sign. We’ll keep our eyes out for any other restocks ahead of the holidays. Sony’s PlayStation 5 has been very difficult to find in stock this season. You can blame RAMageddon, which was a factor in the consoles’ March price increases, or […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Publishers say Meta planned book-scanning operation to train AI on millions of titles",
     "published": "2026-12-14T15:27:04+00:00",
     "summary": "Meta aimed to avoid book piracy concerns when training its AI models by purchasing millions of physical copies and running them through industrial scanners - potentially destroying them in the process, according to a report from Politico. Internal documents revealed as part of copyright lawsuits against Meta lay out \"Project Vellum,\" an operation that at […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Stack Overflow’s boss insists it isn’t dying",
     "published": "2026-12-14T15:00:00+00:00",
     "summary": "Today, I’m talking with Stack Overflow CEO Prashanth Chandrasekar. It’s Prasanth’s third time on the show, and it’s fair to say our conversations about what Stack Overflow is and who it’s for have been radically different every time. That’s because of AI, of course; agents are now writing an enormous amount of code, and Stack […]"
    },
    {
     "ref": "the_verge#8",
     "title": "First Love is the most charming synth I’ve played in a long time",
     "published": "2026-12-14T15:00:00+00:00",
     "summary": "The first instrument from Reykjavik-based Love Synthesizers is a bit strange-looking. There's no keyboard, just a large touchscreen with a handful of knobs and oddly shaped buttons scattered almost haphazardly across the front. It seems almost friendly, which is kind of the point. The appropriately named First Love is pitched as a decent option for […]"
    },
    {
     "ref": "the_verge#9",
     "title": "The best games of 2026",
     "published": "2026-12-14T12:00:00+00:00",
     "summary": "Any discussion of video games in the year 2026 changed completely on November 19th, when a Grand Theft Auto VI-shaped shadow descended over the industry and much of pop culture. Since then, it's been nearly impossible to talk about games without also talking about GTA, which was not only the most anticipated game in recent […]"
    }
   ]
  }
 ]
}
</input>