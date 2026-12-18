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
     "title": "OpenAI reportedly delays smart speaker as it mulls potential business use",
     "published": "2026-12-17T21:45:45+00:00",
     "summary": "OpenAI canceled plans to unveil the gadget this year."
    },
    {
     "ref": "ars_technica#1",
     "title": "Celebrate the holidays with this nanoscale Christmas tree",
     "published": "2026-12-17T20:51:14+00:00",
     "summary": "The microstructure consists of 39 carbon atoms arranged in a Christmas tree shape."
    },
    {
     "ref": "ars_technica#2",
     "title": "Apple and Micron announce $8.5 billion deal for American-made memory",
     "published": "2026-12-17T19:51:27+00:00",
     "summary": "Memory production for Apple's in-house modems is expected to begin in 2028."
    },
    {
     "ref": "ars_technica#3",
     "title": "LG announces \"AI sidekick\" software for its 2027 monitors",
     "published": "2026-12-17T19:18:22+00:00",
     "summary": "With AIbyME, the new monitors can have an area dedicated to a chatbot."
    },
    {
     "ref": "ars_technica#4",
     "title": "TikTok fined $2 billion—largest yet under strict EU tech law",
     "published": "2026-12-17T18:46:25+00:00",
     "summary": "TikTok plans to appeal the Digital Services Act ruling."
    },
    {
     "ref": "ars_technica#5",
     "title": "Gazelle's Ultimate C380+: A eurobike meets Class 3",
     "published": "2026-12-17T17:57:09+00:00",
     "summary": "Is it worth putting some extra power into a standard commuter bike package?"
    },
    {
     "ref": "ars_technica#6",
     "title": "Caution: That typeface could be hazardous to your driving",
     "published": "2026-12-17T17:03:13+00:00",
     "summary": "One ISO15008 typeface increased errors by 18 percent compared to another."
    },
    {
     "ref": "ars_technica#7",
     "title": "California cops arrest cargo thieves accused of stealing Nvidia chips worth $200M",
     "published": "2026-12-17T16:51:38+00:00",
     "summary": "Nvidia got the chips back, but the US smuggling probe comes amid intense scrutiny."
    },
    {
     "ref": "ars_technica#8",
     "title": "Hands-on with Microsoft’s faster, lighter, Rust-based Xbox PC app",
     "published": "2026-12-17T14:10:45+00:00",
     "summary": "Microsoft’s Rust-based Xbox app cuts startup times by nearly 80 percent in our tests."
    },
    {
     "ref": "ars_technica#9",
     "title": "Science Corp. is making a \"living\" brain implant",
     "published": "2026-12-17T13:00:01+00:00",
     "summary": "Company is working on device to treat Parkinson’s with living brain cells, electronic components."
    },
    {
     "ref": "ars_technica#10",
     "title": "ESA member states approve 1% of funding required for human spaceflight program",
     "published": "2026-12-17T12:15:24+00:00",
     "summary": "The real decision on whether Europe will pursue its own human spaceflight program will come in 2028."
    },
    {
     "ref": "ars_technica#11",
     "title": "Open models had a moment this year: Here's what you need to know about them.",
     "published": "2026-12-17T12:00:05+00:00",
     "summary": "Experts explain why open models don’t work quite like open source software."
    },
    {
     "ref": "ars_technica#12",
     "title": "LG TV firmware suggests performance tuned for reviews site, not real-life content",
     "published": "2026-12-16T19:46:55+00:00",
     "summary": "LG explains why its TV firmware mentions reviews-site \"RTINGS.\""
    },
    {
     "ref": "ars_technica#13",
     "title": "Russia lured foreigners to fight in Ukraine using Silicon Valley's AI tools",
     "published": "2026-12-16T18:47:34+00:00",
     "summary": "US tech firms found Russian recruiters using their AI and social media tools."
    },
    {
     "ref": "ars_technica#14",
     "title": "Google’s hard stance on AI search in schools just cost it $1 billion",
     "published": "2026-12-16T17:49:10+00:00",
     "summary": "FTC gets Google to cave to parents’ demands on AI search in schools."
    },
    {
     "ref": "ars_technica#15",
     "title": "China says Donald Trump and Xi Jinping agreed to \"cooperate\" on chips",
     "published": "2026-12-16T15:14:56+00:00",
     "summary": "US president offered to export more semiconductors despite scrutiny over Nvidia scandal."
    },
    {
     "ref": "ars_technica#16",
     "title": "Everyone's pivoting to military space—except this deep space startup",
     "published": "2026-12-16T14:43:16+00:00",
     "summary": "Can one build a profitable space company whose primary purpose is space exploration?"
    },
    {
     "ref": "ars_technica#17",
     "title": "ChatGPT helped a man fight Airbnb. But his use of AI could cost him.",
     "published": "2026-12-16T12:15:53+00:00",
     "summary": "Kansas man fighting Airbnb faces sanctions over his AI use."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "בוט וואטסאפ ישראלי חדש צד קופונים שגוגל וה-AI לא מכירים",
     "published": "2026-12-18T07:47:40+00:00",
     "summary": "גם לכם יצא להגיע למסך התשלום על איזו הזמנה, ואז לחפש קוד קופון ברגע האחרון בגוגל, וליפול על אותם אתרי קופונים גנריים שהקודים בהם לא באמת עובדים? אז אם אתם כמוני, אתם בטח משלימים עם גורלכם המר, ממשיכים לתשלום כמו פראיירים טובים, ולא יודעים שיש עולם שלם של קודי הנחה אקסקלוסיביים שמתחבאים אצל משפיעניות (ומשפיענים?) […] The post בוט וואטסאפ ישראלי חדש צד קופונים שגוגל וה-AI לא מכירים appeared first on"
    },
    {
     "ref": "geektime#1",
     "title": "התקנתם את Muse? אחלה. עכשיו תשנו את ההגדרה הזאת",
     "published": "2026-12-17T16:49:09+00:00",
     "summary": "חודשים ספורים לאחר ההשקה שלו בארצות הברית, הבוקר (ה') הושק בישראל Muse, סוכן ה-AI של מטא. לפחות לפי כמות התגובות שלכם עם קוד ה-Referral שנותן מיליארד טוקנים, נראה שרבים מכם כבר הורידו אותו והתחילו לשחק איתו. אבל לפני שאתם מאכילים אותו בכל המידע שלכם, אנחנו ממליצים לכם לעצור לכמה שניות ולשנות הגדרה חשובה. לפני שאתם […] The post התקנתם את Muse? אחלה. עכשיו תשנו את ההגדרה הזאת appeared first on גיקטי"
    },
    {
     "ref": "geektime#2",
     "title": "פאלו אלטו תשלם חצי מיליארד דולר על סטארטאפ ישראלי שהוקם לפני 3 שנים",
     "published": "2026-12-17T15:05:33+00:00",
     "summary": "מסע השופינג של פאלו אלטו נטוורקס לא עוצר, ואחרי שבשבוע שעבר דווח כי רכשה 3 סטארטאפים ישראליים, עכשיו יש לנו הודעה רשמית ראשונה על רכישה נוספת. הפעם מדובר ב-Clutch Security. הסטארטאפ, שהוקם לפני כ-3 שנים, עומד להצטרף לענקית הסייבר תמורת מאות מיליוני דולרים. אקזיט של פי 17.5 מסך הגיוסים הדיווחים על העסקה המתגבשת בין Palo […] The post פאלו אלטו תשלם חצי מיליארד דולר על סטארטאפ ישראלי שהוקם לפני 3 שני"
    },
    {
     "ref": "geektime#3",
     "title": "\"כמו מכונת מזל\": טיקטוק חוטפת קנס עתק של 1.91 מיליארד אירו",
     "published": "2026-12-17T14:05:16+00:00",
     "summary": "אם מצאתם את עצמכם פעם גוללים בטיקטוק בשתיים בלילה ולא מבינים לאן נעלמו שלוש השעות האחרונות, בנציבות האירופית חושבים שזה לא מקרי, אלא מדיניות מכוונת של הענקית הסינית, מדיניות שהפרה לכאורה את חוקי האיחוד. היום (ה') הטיל האיחוד האירופי קנס תקדימי של 1.91 מיליארד אירו על טיקטוק, במסגרת חוק השירותים הדיגיטליים או בקיצור ה-DSA. מדובר […] The post \"כמו מכונת מזל\": טיקטוק חוטפת קנס עתק של 1.91 מיליארד איר"
    },
    {
     "ref": "geektime#4",
     "title": "כן, כן, Instinct ישנה לכם את החיים. אבל ראיתם מה הוא עושה עם המידע שלכם?",
     "published": "2026-12-17T12:12:51+00:00",
     "summary": "\"Instinct שינה לי את החיים\". את המשפט הזה קראתי בתגובה לפוסט על אינסטינקט, סוכן ה-AI שכולם מדברים עליו. עכשיו מדברים עליו עוד יותר: מטא חסמה את Instinct בוואטסאפ, ורשויות התחרות לא נשארו אדישות. בבריטניה הוציאה רשות התחרות צו זמני המחייב את מטא לאפשר לסוכני בינה מלאכותית מתחרים להמשיך לפעול בפלטפורמה כל עוד החקירה נמשכת, ואתמול (ד') […] The post כן, כן, Instinct ישנה לכם את החיים. אבל ראיתם מה הוא"
    },
    {
     "ref": "geektime#5",
     "title": "גם בלי שותף טכנולוגי: התוכנית הזאת הופכת רעיונות ל-MVP ותחבר אתכם למשקיעים",
     "published": "2026-12-17T09:55:57+00:00",
     "summary": "\"4 מיליון דולר מכירות בלי איש מכירות אחד\", \"30 מיליון דולר כדי לפתור את הכאוס בבתי החולים\", \"הסטארטאפ הישראלי שגייס 10 מיליון דולר\": ההייטק הישראלי מלא בסיפורי הצלחה מטורפים, ואלה רק כמה דוגמאות מהשבוע האחרון. אבל הכותרות האלה לא תמיד מספרות את כל הסיפור. ידוע שהדרך מרעיון לגיוס הראשון הוא מסע ארוך ומאתגר, אבל זה […] The post גם בלי שותף טכנולוגי: התוכנית הזאת הופכת רעיונות ל-MVP ותחבר אתכם למשקיע"
    },
    {
     "ref": "geektime#6",
     "title": "הסטארטאפ הישראלי-אמריקאי Deel משיק שירות פיטורים חדש",
     "published": "2026-12-17T09:15:46+00:00",
     "summary": "חברת ה-HR-Tech הישראלית-אמריקאית Deel השיקה שירות חדש בשם Deel Termination Service, שמיועד לחברות שמעסיקות דרכה עובדים מרחוק. השירות החדש נועד לטפל בחלק היותר מורכב ופחות צפוי של סיום העסקה של עובדים מעבר לים: המשא ומתן, העלויות המשפטיות והסיכון לתביעות מצד העובדים שפוטרו. בפועל, תמורת תשלום שנתי קבוע, Deel למעשה לוקחת על עצמה את ניהול כל […] The post הסטארטאפ הישראלי-אמריקאי Deel משיק שירות פיטור"
    },
    {
     "ref": "geektime#7",
     "title": "זמין עכשיו בישראל: Muse, סוכן ה-AI המצוין של מטא",
     "published": "2026-12-17T06:02:21+00:00",
     "summary": "מלחמת האייג'נטים עולה מדרגה בישראל, וכפי שפורסם לראשונה בגיקטיים, היום (ה') הושק בישראל Muse, סוכן ה-AI החכם של חברת Meta. אז מה הוא יודע לעשות? העוזר שחי בענן בניגוד לכלים כמו הצ'אטבוטים הבסיסיים של ChatGPT או Gemini שכולם משתמשים בהם, מיוז הוא סוכן AI שחי בענן משלו, שם יש לו \"מכונה וירטואלית\" שהיא בעצם מחשב […] The post זמין עכשיו בישראל: Muse, סוכן ה-AI המצוין של מטא appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "אקזיט בגיל 26: הסטארטאפ שהוקם בטיול שחרור בתאילנד נמכר עכשיו ב-60 מיליון דולר",
     "published": "2026-12-16T13:44:17+00:00",
     "summary": "חברת הסייבר והפורנזיקה הדיגיטלית סלברייט הכריזה היום (ד') על הרכישה של סטארטאפ ישראלי בשם Vetric בעסקה בשווי 60 מיליון דולר. אקזיט מבלי לגייס ממשקיעים הסטארטאפ הנרכש, Vetric, מפתח תשתית לאיסוף ועיבוד של מידע פומבי מהרשת, בדגש על רשתות חברתיות. הפלטפורמה של החברה מציעה גישה למידע גלוי מרחבי הרשת והופכת אותו למידע מובנה שארגוני ביטחון והגנה […] The post אקזיט בגיל 26: הסטארטאפ שהוקם בטיול שחרור בתאי"
    },
    {
     "ref": "geektime#9",
     "title": "מטא תוקפת את צו המניעה בישראל: \"אין שום סיבה להתערבות\"",
     "published": "2026-12-16T13:15:42+00:00",
     "summary": "לאחר שבית המשפט המחוזי בירושלים הטיל הבוקר (ד') פצצה בדמות צו מניעה זמני האוסר על מטא לחסום סוכני AI חיצוניים ב-WhatsApp בישראל, ענקית הטכנולוגיה משיבה אש. בתגובה לפניית גיקטיים, מטא תוקפת ישירות את המהלך של רשות התחרות וטוענת כי אין לו הצדקה. \"אין שום סיבה להתערבות של רשות התחרות\" \"בשורה התחתונה, אין שום סיבה להתערבות […] The post מטא תוקפת את צו המניעה בישראל: \"אין שום סיבה להתערבות\" appeared fi"
    },
    {
     "ref": "geektime#10",
     "title": "מחפשים תפקיד שווה בסייבר? החברות האלה מגייסות עכשיו",
     "published": "2026-12-16T12:00:13+00:00",
     "summary": "מאת אופיר לביא, רכזת סורסינג בקבוצת SQlink לפרק מערכות כדי להבין איך הן עובדות, למצוא חולשות ולפתור בעיות שמישהו התאמץ להסתיר: תחום הסייבר מציע אתגר טכנולוגי ייחודי שקשה למצוא במחלקות אחרות. השימוש הגובר ב-AI, התפתחות תשתיות הענן והשתכללות שיטות התקיפה הופכים את העבודה בסייבר למגוונת ומרתקת במיוחד. קבוצת SQlink, המספקת שירותים ופתרונות טכנולוגיים מגוונים לארגונים, […] The post מחפשים תפקיד שווה בס"
    },
    {
     "ref": "geektime#11",
     "title": "עוקפת את וויז בסבב: Cyera גייסה מיליארד דולר לפי שווי של 20 מיליארד דולר",
     "published": "2026-12-16T11:30:47+00:00",
     "summary": "הסטארטאפ הישראלי Cyera לא עוצר: היום (ד'), חצי שנה בלבד אחרי שהכפיל את השווי שלו והשלים גיוס ענק, הוא מודיע שוב על השלמת סבב גיוס נוסף בהיקף אדיר של מיליארד דולר. הסבב הנוכחי בוצע על פי הערכת שווי של 20 מיליארד דולר – זינוק של כ-67% בהשוואה לשווי הקודם, שעמד על 12 מיליארד דולר. השווי כיום […] The post עוקפת את וויז בסבב: Cyera גייסה מיליארד דולר לפי שווי של 20 מיליארד דולר appeared first on גיקטיי"
    },
    {
     "ref": "geektime#12",
     "title": "ביקורת: ד\"ר דום מאיים להשמיד את היקום הקולנועי של מארוול, אבל התסריט מקדים אותו",
     "published": "2026-12-16T10:59:25+00:00",
     "summary": "כולנו כבר נפרדנו מרוברט דאוני ג'וניור ב-2019 כשטוני סטארק הקיש באצבעותיו בפעם האחרונה והציל את היקום מת'אנוס, ויש אפילו מי שהזילו דמעה כש\"ההוכחה שלטוני סטארק יש לב\" צפה לה על המים בסוף \"אנדגיים\". חמש שנים אחרי, כשה-MCU נמצא מרחק שנות אור מהשיא שלו – דיסני החזירה את דאוני לחיינו בהפתעה: הוא יהיה ד\"ר דום בסרט […] The post ביקורת: ד\"ר דום מאיים להשמיד את היקום הקולנועי של מארוול, אבל התסריט מקדים אות"
    },
    {
     "ref": "geektime#13",
     "title": "תוך דקות, מספר ההרשמות שלנו זינק פי 35. חשבנו שזו מתקפה",
     "published": "2026-12-16T08:51:14+00:00",
     "summary": "מאת דין שוב ועידן הראל נסו לדמיין יום רגיל, בלי השקה גדולה או קמפיין פרסומי חדש במיליונים, שבו מספר ההרשמות למוצר שלכם במדינה אחת פתאום מזנק פי 35, ממש תוך דקות. מי שמנהל מערכות בסקייל ישאל קודם כל: מי תוקף אותנו? זה מה שקרה לנו בספטמבר 2025. ממשלת נפאל הורתה לחסום 26 פלטפורמות של רשתות […] The post תוך דקות, מספר ההרשמות שלנו זינק פי 35. חשבנו שזו מתקפה appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "The Hacker News community in your city",
     "published": "2026-12-18T04:55:30+00:00",
     "summary": "Previously: Show HN: Meet.hn – Meet the Hacker News community in your city - https://news.ycombinator.com/item?id=41539125 - Sept 2024 (372 comments) Comments URL: https://news.ycombinator.com/item?id=50947153 Points: 249 # Comments: 61"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Pangram Bounty Claimed",
     "published": "2026-12-17T22:46:08+00:00",
     "summary": "Article URL: https://www.pangram.com/blog/false-positive-bounty-update-2026 Comments URL: https://news.ycombinator.com/item?id=50944080 Points: 192 # Comments: 141"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Keycloak authentication bypass/account takeover vulnerability",
     "published": "2026-12-17T20:44:55+00:00",
     "summary": "https://cert.europa.eu/publications/security-advisories/2026... Comments URL: https://news.ycombinator.com/item?id=50942394 Points: 356 # Comments: 103"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Magnolia, a free post-quantum CA operated in Europe",
     "published": "2026-12-17T20:30:57+00:00",
     "summary": "Article URL: https://blog.magnolia-ca.eu/hello/ Comments URL: https://news.ycombinator.com/item?id=50942178 Points: 287 # Comments: 42"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Mistral 5 Nano and Flash",
     "published": "2026-12-17T18:33:57+00:00",
     "summary": "Article URL: https://mistral.ai/news/mistral-5/ Comments URL: https://news.ycombinator.com/item?id=50940325 Points: 1286 # Comments: 330"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "1Password autofill leaked name, email and partial card numbers",
     "published": "2026-12-17T17:43:42+00:00",
     "summary": "Article URL: https://www.terra.security/blog/1leak-1password-autofill-leak Comments URL: https://news.ycombinator.com/item?id=50939439 Points: 446 # Comments: 217"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Go 1.28 Release Candidate is released",
     "published": "2026-12-17T17:08:18+00:00",
     "summary": "Article URL: https://go.dev/doc/go1.28 Comments URL: https://news.ycombinator.com/item?id=50938897 Points: 201 # Comments: 79"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Claude Conjectures",
     "published": "2026-12-17T17:05:34+00:00",
     "summary": "Article URL: https://www.anthropic.com/conjectures Comments URL: https://news.ycombinator.com/item?id=50938868 Points: 567 # Comments: 339"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Goodbye Electron: Native desktop and web on Rune",
     "published": "2026-12-17T15:01:06+00:00",
     "summary": "Article URL: https://opencode.ai/changelog/v2.6.0 Comments URL: https://news.ycombinator.com/item?id=50936753 Points: 907 # Comments: 527"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Bill C-22's passage is a generational mistake",
     "published": "2026-12-17T14:24:52+00:00",
     "summary": "See also https://www.michaelgeist.ca/2026/12/lawful-access-vs-cyber-s... Related ongoing threads: Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving - https://news.ycombinator.com/item?id=50927980 Windscribe Is Leaving Canada - https://news.ycombinator.com/item?id=50926931 Comments URL: https://news.ycombinator.com/item?id=50936183 Points: 1462 # Comments: 399"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Ask HN: Google disabled my company's billing mail out of the blue",
     "published": "2026-12-17T14:24:41+00:00",
     "summary": "Hey, Long time lurker here. I simply don't know where to ask for advice. My company's billing email, where ALL subscriptions and bills land, got disabled out of the blue by google. I can't login because of the broken SMS loop so I can't appeal. Called google one from my recovery email and it didn't work. Already filed a BBB complaint but they give me copy paste answers to use the recovery tool. I "
    },
    {
     "ref": "hn_frontpage#11",
     "title": "BX3D Engine for NES",
     "published": "2026-12-17T14:05:39+00:00",
     "summary": "https://x.com/benjedwards/status/2133306912720486587 Comments URL: https://news.ycombinator.com/item?id=50935913 Points: 178 # Comments: 27"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "UK House of Lords to be scrapped in Burnham's 10-year plan",
     "published": "2026-12-17T12:12:01+00:00",
     "summary": "Article URL: https://www.bbc.co.uk/news/live/c6n4e8gd77yrt Comments URL: https://news.ycombinator.com/item?id=50934614 Points: 349 # Comments: 373"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Gmail \"Send as\" for third-party accounts is staying",
     "published": "2026-12-17T06:42:36+00:00",
     "summary": "Article URL: https://support.google.com/mail/answer/17101213?hl=en Comments URL: https://news.ycombinator.com/item?id=50931799 Points: 263 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Unshredding the Epstein Files",
     "published": "2026-12-17T04:44:07+00:00",
     "summary": "https://jmail.world/jshred Comments URL: https://news.ycombinator.com/item?id=50930817 Points: 615 # Comments: 231"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "Google Search now forcing login after 30 results",
     "published": "2026-12-17T00:17:40+00:00",
     "summary": "Article URL: https://www.seroundtable.com/google-search-login-30-results-42783.html Comments URL: https://news.ycombinator.com/item?id=50928360 Points: 472 # Comments: 267"
    },
    {
     "ref": "hn_frontpage#16",
     "title": "Evolving a Coding Font for Astigmatism",
     "published": "2026-12-16T21:03:11+00:00",
     "summary": "Article URL: https://healeycodes.com/evolving-a-coding-font-for-astigmatism Comments URL: https://news.ycombinator.com/item?id=50926093 Points: 226 # Comments: 59"
    },
    {
     "ref": "hn_frontpage#17",
     "title": "Own Your Phone",
     "published": "2026-12-16T19:58:25+00:00",
     "summary": "Article URL: https://www.ownyourphone.org/ Comments URL: https://news.ycombinator.com/item?id=50925154 Points: 1803 # Comments: 514"
    },
    {
     "ref": "hn_frontpage#18",
     "title": "Internet Friends",
     "published": "2026-12-16T18:53:47+00:00",
     "summary": "Related: Reflections on xkcd's “Internet Friends” - https://news.ycombinator.com/item?id=50931374 Comments URL: https://news.ycombinator.com/item?id=50924121 Points: 2627 # Comments: 541"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Celebrating the IEEE Future Tech Explorers Challenge Champions",
     "published": "2026-12-16T19:00:01+00:00",
     "summary": "What’s an engaging way to motivate IEEE’s global community to develop innovative educational programs for youngsters, sparking their interest in engineering and inspiring them to solve real-world problems? Hold a challenge to solicit their ideas. That is the aim of the IEEE Future Tech Explorers Challenge , which debuted this year. It sought hands-on, accessible, interactive learning resources des"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "How TARSBOT Is Moving Embodied AI From Demonstrations to Factory Floors",
     "published": "2026-12-15T09:00:02+00:00",
     "summary": "This article is brought to you by TARSBOT . For the past few years, embodied AI has often been discussed through high-profile demonstrations: humanoid robots performing on the stage, dexterous hands manipulating objects, or an embodied AI model learning household tasks. However, a more consequential transition is now underway elsewhere: on real production lines. TARSBOT contends that embodied inte"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "IEEE TryEngineering At 20 Continues to Inspire Future Engineers",
     "published": "2026-12-14T19:00:01+00:00",
     "summary": "IEEE launched TryEngineering in 2006, administered by IEEE Educational Activities , with a simple but ambitious goal: make engineering more accessible, understandable, and engaging for preuniversity students and educators. What began as a website featuring 22 lesson plans has grown into a global ecosystem of educational resources, volunteer programs, student experiences, and professional developme"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "A One-Page Concept Plan Sketched Out Nigeria’s Minigrid Boom",
     "published": "2026-12-11T19:00:01+00:00",
     "summary": "Since its launch in 2009, IEEE Smart Village (ISV) has supported more than 190 projects that deliver reliable electricity and foster entrepreneurship worldwide. The program is supported by multiple IEEE societies and the IEEE Foundation . ISV functions as a seed fund and incubator for startups in underserved communities, enabling them to demonstrate their business model’s viability, making them mo"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Humans Have Rights. Machines Do Not.",
     "published": "2026-12-11T13:06:01+00:00",
     "summary": "This story was originally published by Tech Policy Press . Last year, Character.AI asked a federal court in Florida to dismiss a wrongful-death suit, brought by the mother of a fourteen-year-old boy who had killed himself after months of conversation with its chatbot. The company made two arguments. One, that the chatbot’s words were speech that its users had a First Amendment right to receive. An"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Longevity seekers are usually the bad guys. One couple wants to flip the script.",
     "published": "2026-12-17T18:30:17+00:00",
     "summary": "Poor Demi Moore. Or, rather, her middle-aged character in The Substance, who went to desperate, gruesome lengths to recapture the beauty and vitality of her youth. The lead characters of Death Becomes Her met an equally awful fate. So did more evidently evil longevity seekers like Harry Potter’s Voldemort. If you think about it, pretty…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI’s year in 10 charts and China’s grip on rare earths",
     "published": "2026-12-17T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. These 10 charts show what changed in AI in 2026 It’s been a crazy year for AI. The technology is being used to launch massive cyberattacks around the world, solve some…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Why is the world so worried about China’s control of rare earths?",
     "published": "2026-12-17T11:00:00+00:00",
     "summary": "Leaders from the world’s largest economies met this week at the G20 summit, where they discussed huge topics like the war in Ukraine and how to govern artificial intelligence. Also on the agenda? Dysprosium. That’s right, the international political order hinges in part on lanthanide metals—did you have that on your 2026 bingo card? (Lanthanides…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "These 10 charts show what changed in AI in 2026",
     "published": "2026-12-17T09:40:09+00:00",
     "summary": "It’s been a crazy year for AI. The technology is being used to launch massive cyberattacks around the world, solve some of the hardest problems in mathematics, and even improve itself. At the same time, the AI boom continues to concentrate power among a handful of countries and companies, with China quickly catching up to…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: The internet’s bot takeover and introducing AI @ Work",
     "published": "2026-12-16T14:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Bots have taken over the internet. The data confirms it. The internet has never been busier, but at the same time it feels awfully lonely out there. That might be because…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "Bots have taken over the internet. The data confirms it",
     "published": "2026-12-16T14:00:00+00:00",
     "summary": "The internet has never been busier, but at the same time it feels awfully lonely out there. That might be because bots now outnumber humans for the first time. That’s the headline finding from the latest yearly review pulled together by the global internet company Cloudflare, a kind of Spotify Wrapped for the entire world’s…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Modernizing enterprise infrastructure for AI",
     "published": "2026-12-16T13:30:00+00:00",
     "summary": "For 15 years, cloud-first was the prevailing approach for enterprise IT. The presumption was that new workloads belonged in the cloud, unless there was a compelling exception. But today, IT leaders are reassessing that strategy, with many seeking to keep key business-critical systems closer to home. Gartner has named hybrid computing the top trend reshaping…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "Making data security an advantage in the AI era",
     "published": "2026-12-16T13:00:00+00:00",
     "summary": "From accelerating analytics to training more capable models, artificial intelligence promises to help enterprises extract new value from their data. But as organizations look to expand their use of AI alongside looming post-quantum cryptography mandates, they face a fundamental challenge in how to make more data accessible without increasing the risk of exposing sensitive information.…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Introducing AI @ Work",
     "published": "2026-12-16T10:00:00+00:00",
     "summary": "For more than 125 years, we’ve been writing about the ways technology is changing the world. In recent years that has meant we have concentrated much of our attention on AI. Our journalism has dug into how the technology is being developed, who is building it, how it works, and what effects it is having…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "The Download: Teaching robots to move and the AI clone economy",
     "published": "2026-12-15T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI taught robots to think. Now they need to learn to move. —Pulkit Agrawal, director of the Improbable AI Lab at MIT CSAIL and cofounder of Eka Robotics Today’s robots are…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Quoting Hang Xu",
     "published": "2026-12-18T08:03:51+00:00",
     "summary": "Unlike previous methods of building products from simple MVPs to big and complex products, Al design tools go broad and complex first, thus requiring the designer to actively scale it back down. [...] Instead of deciding what to build, designers will make decisions on which features generated by the Al tool to remove. Designers ironically will become de-constructors instead of 'builders'. — Hang X"
    },
    {
     "ref": "simon_willison#1",
     "title": "llm-openai-via-codex 0.1a1",
     "published": "2026-12-18T07:10:13+00:00",
     "summary": "Release: llm-openai-via-codex 0.1a1 I fixed this plugin for compatibility with the latest LLM releases. It uses your existing OpenAI Codex/ChatGPT session to provide access to models that are then billed to your existing subscription. Tags: openai , llm"
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Gilad Edelman",
     "published": "2026-12-18T00:27:27+00:00",
     "summary": "The victims here are the writers who don’t cheat, the ones who choose their own words the old-fashioned way—which is to say, at excruciating emotional cost—and set them down, one after the other, until finally, maybe, they’ve got something good enough to send out into the world … only to lose their shot at an audience, recognition, their big break, to someone who prompted ChatGPT for some hollow p"
    },
    {
     "ref": "simon_willison#3",
     "title": "UK mountains in the Grand Canyon",
     "published": "2026-12-17T22:32:19+00:00",
     "summary": "Tool: UK mountains in the Grand Canyon When I visited the Grand Canyon in Arizona a few years ago and looked down into the South Rim one of my first thoughts was to ponder if the Brecon Beacons in Wales - the largest mountain range near where I grew up in Gloucestershire - would fit into the hole. Thanks to GPT-6.3 Astra and a whole lot of prompting I now have an answer! It does... if you flip it "
    },
    {
     "ref": "simon_willison#4",
     "title": "Datasette Paper, collaborative markdown documents inside of Datasette (Datasette Advent Day 17)",
     "published": "2026-12-17T21:14:21+00:00",
     "summary": "Datasette Paper, collaborative markdown documents inside of Datasette (Datasette Advent Day 17) Today's Datasette Advent video is the first by a guest presenter: frequent collaborator Alex Garcia demonstrates his collaborative document editing plugin for Datasette, Datasette Paper . This is a really neat plugin! You can edit markdown documents (with multiple authors active at the same time), and y"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette-enrichments-re2 0.2a0",
     "published": "2026-12-17T01:02:01+00:00",
     "summary": "Release: datasette-enrichments-re2 0.2a0 Enrichment plugin for running regular expression transformations against data stored in SQLite, using Google's re2 library. This version adds hints for Datasette Agent (see recent video ), a preview of the expected edits, and uses my new re2-pyodide library when running in Pyodide/WebAssembly, which means I can link to this demo of the plugin running in Dat"
    },
    {
     "ref": "simon_willison#6",
     "title": "re2-pyodide v1.1.20261208",
     "published": "2026-12-17T00:42:42+00:00",
     "summary": "Release: re2-pyodide v1.1.20261208 Google's re2 library provides a fast and safe regular expression implementation, designed to handle regular expressions from untrusted sources (user-provided expressions, for example) without risk of catastrophic performance edge-cases. It's published as wheels on PyPI for almost every platform, but was missing the Emscripten/Pyodide/WebAssembly build. I shipped "
    },
    {
     "ref": "simon_willison#7",
     "title": "Datasette Enrichments (Datasette Advent Day 16)",
     "published": "2026-12-16T23:54:15+00:00",
     "summary": "Datasette Enrichments (Datasette Advent Day 16) Datasette Enrichments provides a way to apply row-by-row transformations to a table, for things like Geocoding or extracting data using regular expressions. The latest release adds support for Datasette Agent, so your agent can now suggest and configure enrichments for you to run against your data. Tags: youtube , datasette , enrichments , datasette-"
    },
    {
     "ref": "simon_willison#8",
     "title": "datasette-enrichments 0.7a0",
     "published": "2026-12-16T22:37:40+00:00",
     "summary": "Release: datasette-enrichments 0.7a0 Datasette Enrichments provides a platform for enriching tables in Datasette - by performing actions that work against every row in a table or filtered table, such as geocoding. This new release of the base plugin upgrades enrichments for Datasette's new design, in particular by moving the enrichments interface into a modal dialog similar to how insert/update an"
    },
    {
     "ref": "simon_willison#9",
     "title": "xkcd 3338: Internet Friends",
     "published": "2026-12-16T22:17:40+00:00",
     "summary": "xkcd 3338: Internet Friends Today's xkcd is beautiful, and worth spending some time with (it's a long one). Via Lobste.rs Tags: internet-history , xkcd , ai , generative-ai , llms"
    },
    {
     "ref": "simon_willison#10",
     "title": "California Brown Pelican",
     "published": "2026-12-16T16:35:00+00:00",
     "summary": "California Brown Pelican, in Pillar Point Harbor, CA, US It's bad news that we still have these glorious pelicans on our local beaches at this time of year. Ocean conditions mean food is scarce, and these birds should have returned to the south end of their range for breeding season. International Bird Rescue wrote about this in A Tough Winter for Brown Pelicans Amid an Already Difficult Year for "
    },
    {
     "ref": "simon_willison#11",
     "title": "datasette 1.0a49",
     "published": "2026-12-16T05:30:37+00:00",
     "summary": "Release: datasette 1.0a49 I covered the biggest feature in this release in this advent video a couple of days ago: column extraction, allowing you to select one or more columns in a table and extract them out to another table, referenced by a foreign key. The release also features a new API explorer - try that out here - as well as an improved system for tracking and then debugging permission chec"
    },
    {
     "ref": "simon_willison#12",
     "title": "Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)",
     "published": "2026-12-15T23:54:07+00:00",
     "summary": "Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15) Fly.io released Sprites 2.0 today - the upgraded version of their Sprites sandboxing product, which I first wrote about back in January . I've been looking for ways to add sandboxed code execution to Datasette Agent , to support things like importing arbitrary data and running data cleanup operations th"
    },
    {
     "ref": "simon_willison#13",
     "title": "datasette-agent-sandbox-sprites 0.1a0",
     "published": "2026-12-15T22:58:14+00:00",
     "summary": "Release: datasette-agent-sandbox-sprites 0.1a0 A new plugin for Datasette Agent that lets your agent sessions execute code in a sandbox powered by Fly's new Sprites 2.0 . See today's video demo for details. Tags: datasette-agent , datasette , fly , sandboxing"
    },
    {
     "ref": "simon_willison#14",
     "title": "datasette-agent-sandbox 0.1a0",
     "published": "2026-12-15T22:50:58+00:00",
     "summary": "Release: datasette-agent-sandbox 0.1a0 An underlying abstraction that currently powers just datasette-agent-sandbox-sprites . Tags: datasette-agent , sandboxing , datasette"
    },
    {
     "ref": "simon_willison#15",
     "title": "datasette-secrets 0.3a1",
     "published": "2026-12-15T22:27:05+00:00",
     "summary": "Release: datasette-secrets 0.3a1 This plugin allows you to manage secrets (API keys and suchlike) directly in the Datasette instance, storing them as encrypted values in your internal.db database. The new release fixes one minor bug and upgrades the UI. Tags: datasette"
    },
    {
     "ref": "simon_willison#16",
     "title": "Ask HN: How do I stop getting dumber",
     "published": "2026-12-15T15:58:40+00:00",
     "summary": "My comment on Ask HN: How do I stop getting dumber — Hacker News. Stay curious. One of the most impactful pieces of programming advice I ever picked up was from Brad Fitzpatrick, who built LiveJournal (and memcached and much more). In an interview in the \"Coders at Work\" book he said (paraphrasing) that he kept on finding that learning new, lower layers of the stack paid off. At LiveJournal unders"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Meta’s massive AI data center is putting Congress’ new permitting law to the test",
     "published": "2026-12-18T02:01:55+00:00",
     "summary": "To power Meta's planned data center in rural Louisiana, local utility Entergy wants to build seven new gas-fired power plants. It's an egregious example of how energy-hungry AI could saddle nearby residents with higher electricity bills when utilities try to recoup the costs of building new infrastructure. The Louisiana Public Service Commission (LPSC) approved Entergy's […]"
    },
    {
     "ref": "the_verge#1",
     "title": "NYC passes Delivery Protection Act that would limit Amazon’s third-party deliveries",
     "published": "2026-12-17T23:52:44+00:00",
     "summary": "The New York City Council approved the Delivery Protection Act on Thursday, which the New York Times says makes it the first city in the US to regulate \"last mile deliveries\" by Amazon and other companies. Amazon has been opposing the bill for weeks, with shipping labels, website banners, and push notifications claiming it will […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Dreame drops out of CES 2027 amid signs of financial trouble",
     "published": "2026-12-17T23:05:35+00:00",
     "summary": "At CES this year, a Dreame PR representative told me the company had just signed the agreement for CES 2027 and would have the biggest booth in CES history. Fast forward 11 months, and the robot vacuum company, which has much grander aspirations, confirmed it has pulled out of the show, despite publicizing its attendance […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Netflix will stream the World Cup in 2030 and 2034",
     "published": "2026-12-17T23:04:20+00:00",
     "summary": "Netflix is the official home of the next two World Cups. The company announced today that it has landed the exclusive English and Spanish broadcast rights in the US for the 2030 and 2034 men's World Cup events. As part of the deal, all 104 matches of both World Cups will stream on Netflix on […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Googlebooks are getting a new Apps Lab for running Linux apps",
     "published": "2026-12-17T22:00:03+00:00",
     "summary": "Googlebooks just got an early preview of a new Apps Lab feature that lets you run Linux apps in their own windows alongside native Android apps, rather than going through the Terminal app. When we tested several Googlebooks earlier this year, I found running Linux apps in the Terminal app awkward and laggy. Apps Lab […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Congress found a guy they’re madder at than Jensen Huang",
     "published": "2026-12-17T21:56:23+00:00",
     "summary": "Commerce Secretary Howard Lutnick confronted a skeptical - and often openly contemptuous - bipartisan panel of senators with \"LFG\" energy. But over three hours, his attempt to redirect blame for the suspected smuggling of advanced Nvidia chips into China mostly fell flat. Senators on both sides of the aisle questioned his fitness for the job, […]"
    },
    {
     "ref": "the_verge#6",
     "title": "I’ve tested many Switch 2 controllers, and these are the best",
     "published": "2026-12-17T21:00:00+00:00",
     "summary": "If you choose to get an extra controller for your Nintendo Switch 2, you can spend a lot — and get a lot in return. Buying Nintendo’s own $89 Switch 2 Pro Controller, for instance, will net you the console’s only wireless controller with a 3.5mm headphone jack for private listening, not to mention great-feeling […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Hoto’s electric PixelDrive screwdriver is matching its lowest price to date",
     "published": "2026-12-17T20:15:00+00:00",
     "summary": "If you’re looking to expand your toolbox and tackle some projects over the holidays, Hoto’s rechargeable tools are discounted by up to 40 percent until December 24th. This includes the company’s excellent PixelDrive Cordless Screwdriver, which is currently matching its all-time low of $59.99 ($20 off) at Amazon and Hoto’s online storefront, where it normally […]"
    },
    {
     "ref": "the_verge#8",
     "title": "The latest MacBook Air is now as cheap as it was on Black Friday",
     "published": "2026-12-17T19:15:00+00:00",
     "summary": "Apple’s MacBook Neo might be tempting now that it’s on sale for $629 ($70 off), but if you need a little more power for the occasional photo or video editing project, now might be a good time to invest in the MacBook Air. Thankfully, the 13-inch M5 MacBook Air with 16GB of RAM and 512GB […]"
    },
    {
     "ref": "the_verge#9",
     "title": "People are going viral turning GPT-6.3 Astra into a surveillance machine",
     "published": "2026-12-17T18:53:08+00:00",
     "summary": "From guessing PINs and reading lips to reconstructing shredded documents and deciphering handwriting from the movement of a pen, OpenAI's latest flagship model appears to have an uncanny ability to uncover information many people would probably rather stay private. Or so an explosion of viral clips would have you believe. Just days after the release […]"
    }
   ]
  }
 ]
}
</input>