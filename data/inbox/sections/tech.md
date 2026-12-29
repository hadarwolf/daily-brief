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
     "title": "Trump's attempts to prop up coal aren't working",
     "published": "2026-12-28T21:06:04+00:00",
     "summary": "Coal is down over 6% from a year ago, with wind and solar still expanding."
    },
    {
     "ref": "ars_technica#1",
     "title": "Scientists turned fish cells into lasers",
     "published": "2026-12-28T19:35:02+00:00",
     "summary": "No word on whether the fish were ill-tempered, before or after the lasers."
    },
    {
     "ref": "ars_technica#2",
     "title": "Why zombie-ant corpses linger longer",
     "published": "2026-12-28T17:05:07+00:00",
     "summary": "Infected ant cadavers lasted months longer than other infected arthropod remains."
    },
    {
     "ref": "ars_technica#3",
     "title": "Big scientific publisher down for five days due to cybersecurity incident",
     "published": "2026-12-28T15:13:05+00:00",
     "summary": "So far, no details on what's gone wrong, or schedule for restoring access."
    },
    {
     "ref": "ars_technica#4",
     "title": "Pigeons in mo-cap gear show how attention spreads predator alerts",
     "published": "2026-12-28T14:00:34+00:00",
     "summary": "Awareness of predators seems to spread like a contagion through gaze networks."
    },
    {
     "ref": "ars_technica#5",
     "title": "2026 was the year that AI changed security forever",
     "published": "2026-12-28T13:00:38+00:00",
     "summary": "The good, the bad, and the hype of AI's role in today's security regimens."
    },
    {
     "ref": "ars_technica#6",
     "title": "TV Technica: Our picks for best 2026 shows",
     "published": "2026-12-28T12:00:05+00:00",
     "summary": "Streaming television still reigns supreme, with Netflix and Prime Video dominating this year's selection."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "\"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות שלו בחינם",
     "published": "2026-12-29T10:16:28+00:00",
     "summary": "נראה שהתחום הראשון שהשתנה מקצה לקצה בעקבות מהפכת ה-AI הוא תחום התכנות. דווקא מי שהחזיקו בידע שבנה את המערכות המתוחכמות ביותר גילו שהם כבר לא המחזיקים הבלעדיים בו, והתפקיד של המתכנת הקלאסי נאלץ לעבור אבולוציה מהירה מאוד – לא פעם לבייביסיטרים של קלוד קוד או Cursor ולמאשרים אוטומטיים לאמיצים ביניהם. אם אתם מחפשים עוד עדות […] The post \"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות של"
    },
    {
     "ref": "geektime#1",
     "title": "פיצ'ר חדש של OpenAI מקל על בניית אפליקציות לאייפון, ולא בטוח שאפל תאהב את זה",
     "published": "2026-12-29T08:42:35+00:00",
     "summary": "מפתחי iOS יודעים שכדי לבדוק איך האפליקציה שלהם באמת מתנהגת באייפון, הם צריכים לפתוח את המק ולהכין את Xcode. עכשיו OpenAI מנסה לשחרר אותם – ואת כל מי שרוצה לפתח אפליקציה לאייפון – עם פיצ'ר חדש ל-Codex Cloud שמאפשר לבנות ולבדוק אפליקציות ישירות מהאייפון. אז מתי בכל זאת תצטרכו מק, ומה אפל חושבת על המהלך? […] The post פיצ'ר חדש של OpenAI מקל על בניית אפליקציות לאייפון, ולא בטוח שאפל תאהב את זה appeare"
    },
    {
     "ref": "geektime#2",
     "title": "מיליון רחפנים ועשרות אלפי רובוטים: צה\"ל חושף את זרוע הרובוטיקה החדשה",
     "published": "2026-12-29T08:06:51+00:00",
     "summary": "צה\"ל הכריז אתמול (ב') על הקמת הזרוע הרביעית שלו: זרוע הרובוטיקה, האוטונומיה והעומק או רא\"מ, כי צה\"ל אז חייבים קיצור. מי שיעמוד בראש הזרוע החדשה היא לא סקיינט אלא אלוף דן גולדפוס, והחיילים תחתיו יסתובבו עם \"כומתת מיינקראפט\" בצבע טורקיז בהיר מפוקסל. אבל גם אם נתעלם רגע מהכומתה ה… \"מיוחדת\" נקרא לזה… מסתתר יעד שאפתני […] The post מיליון רחפנים ועשרות אלפי רובוטים: צה\"ל חושף את זרוע הרובוטיקה החדשה app"
    },
    {
     "ref": "geektime#3",
     "title": "ישראכרט תרכוש את ONE ZERO ב-750 מיליון שקל",
     "published": "2026-12-29T06:56:40+00:00",
     "summary": "בחודש שעבר הכחיש אמנון שעשוע את הדיווחים על כך שהוא מחפש רוכש לבנק הדיגיטלי ONE ZERO, ואף טען אז כי \"המידע לא נכון. יש שיחות על השקעות על white label וכדומה\". אבל עכשיו מתברר שבמקביל, ישראכרט חתמה על מזכר הבנות לרכישת הבנק תמורת 750 מיליון שקל, בעסקה שעשויה להגיע ל-870 מיליון שקל. 300 מיליון במזומן […] The post ישראכרט תרכוש את ONE ZERO ב-750 מיליון שקל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "80 אלף עסקים, מיליון וחצי משתמשים וגג אחד עם שקיעה שווה בתל אביב",
     "published": "2026-12-28T16:00:35+00:00",
     "summary": "אנחנו אולי רגילים ליום-יום שלנו מול הלפטופ והמסכים הרחבים, אבל בתכלס 80% מהעובדים בעולם בכלל לא יושבים במשרד מסודר. עובדי לוגיסטיקה, ייצור ומסעדות מנהלים את כל השוטף שלהם מהמובייל – אבל מי שבונים להם את פלטפורמת ה-SaaS שעושה סדר בבלגן יושבים דווקא בלב תל אביב. קפצנו לביקור אצל כ-300 העובדים של Connecteam בישראל, כדי לראות […] The post 80 אלף עסקים, מיליון וחצי משתמשים וגג אחד עם שקיעה שווה בתל אבי"
    },
    {
     "ref": "geektime#5",
     "title": "מיטל שירן-הראל מונתה למנכ\"לית לאומיטק",
     "published": "2026-12-28T13:28:48+00:00",
     "summary": "בנק לאומי הודיע היום (ב') על מינויה של מיטל שירן-הראל למנכ\"לית LeumiTech, זרוע בנקאות ההייטק של הבנק. במקביל תמלא שירן-הראל את תפקיד סמנכ\"לית השיווק של לאומי וחברה בהנהלת הבנק. היא תחליף בתפקיד את מיה אייזן-צפריר, שביקשה לפרוש ולצאת לדרך חדשה בתום הקדנציה שלה. בשבועות הקרובים תמשיך אייזן-צפריר להוביל את הפרויקטים האסטרטגיים של לאומיטק עד להשלמת […] The post מיטל שירן-הראל מונתה למנכ\"לית לאומיטק ap"
    },
    {
     "ref": "geektime#6",
     "title": "בשורה לענקיות הטק בישראל: אושרו תקנות פילאר 2",
     "published": "2026-12-28T12:55:29+00:00",
     "summary": "ועדת הכספים של הכנסת אישרה היום (ב') את התקנות המשלימות לחוק מס חברות מזערי בקבוצה רב-לאומית, או בשמו המוכר יותר, פילאר 2. המהלך, שמגיע אחרי שהחוק עצמו נכנס לתוקף בתחילת ינואר 2026, נועד לעשות סדר בבלגן הבירוקרטי של חברות הענק הפועלות כאן ובעיקר למנוע מצב שבו כספי מסים ישראליים פשוט זולגים לקופות של מדינות זרות. […] The post בשורה לענקיות הטק בישראל: אושרו תקנות פילאר 2 appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "אנת'רופיק מודה שהסתירה כלי מעקב בקלוד",
     "published": "2026-12-28T11:43:45+00:00",
     "summary": "אפליקציית הדסקטופ של קלוד אמורה לעזור לכם לכתוב קוד או לסכם מסמכים, אבל מתברר שבחצי הדקה הראשונה אחרי ההתחברות היא הייתה עסוקה בדברים אחרים לגמרי. מפתחים שחפרו בקוד גילו קובץ מוצפן שאסף נתונים על המחשב שלכם – בלי אפשרות כיבוי. מה קורה חצי דקה אחרי שאתם מתחברים לקלוד? בסוף השבוע פרסמו המפתחים שמאחורי LiteLoaderCC, פרויקט […] The post אנת'רופיק מודה שהסתירה כלי מעקב בקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל",
     "published": "2026-12-28T10:19:29+00:00",
     "summary": "לפעמים ההנחות שנראות לנו הכי הגיוניות בישיבות מוצר, הן דווקא אלה שעלולות לגרום לנו לפספס חלק גדול מהמשתמשים. קחו לדוגמה את המקרה של מוביט (Moovit). מבחינתה, חישוב זמן ההליכה לתחנת האוטובוס היה עניין די פשוט: לכל אזור יש קצב הליכה ממוצע, ועל בסיסו אפשר להעריך כמה זמן ייקח להגיע לתחנה. בתל אביב, למשל, אפשר להניח […] The post מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל appeared first on "
    },
    {
     "ref": "geektime#9",
     "title": "האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם?",
     "published": "2026-12-28T10:19:07+00:00",
     "summary": "ה-AI משבש את עולם התעסוקה, ועוד מוקדם לקבוע אם זה דבר טוב או רע. מה שבטוח – זה שונה. אחת התובנות שמתחדדות היא שבמקום לחפש עבודה לפני ניסיון, הגיע הזמן לחפש עבודה לפי כישורים – וזה נכון גם למעסיקים שמגייסים. אז איך מוצאים את העובדים המתאימים ביותר לתפקיד, גם כשהם בכלל לא מחפשים עבודה בתחום […] The post האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#10",
     "title": "שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס",
     "published": "2026-12-28T10:18:36+00:00",
     "summary": "התמונה הזאת חזרה על עצמה בכל בוקר: תור קטן של אנשים מבוגרים מגיעים לקופת חולים כללית מושלם מתוסכלים, עם טפסים ביד, אחרי שלא הצליחו להשלים באופן דיגיטלי את תהליך הגשת התביעה לכללית מושלם. חלקם ניסו להיעזר במוקד הטלפוני, אחרים שלחו פקסים, אבל הדרך לקבל החזר כספי על ביקור אצל רופא מומחה או אורתופד עדיין עברה […] The post שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס appeared firs"
    },
    {
     "ref": "geektime#11",
     "title": "האקזיט הפחות מדובר של עולם הטכנולוגיה",
     "published": "2026-12-28T10:09:01+00:00",
     "summary": "יזמות חברתית-טכנולוגית נשמעת כמו החיבור האידיאלי: לוקחים טכנולוגיה מתקדמת, פותרים בעזרתה בעיה אמיתית ומייצרים שינוי בחיים של אנשים. זה רעיון יפה, ואפילו מתבקש, אבל מאחוריו מסתתר עולם שלם של אתגרים, והם שונים לגמרי מאלה של יזמים בהייטק. כדי להצליח עם מיזם חברתי, לא מספיק לפתח מוצר טוב. אז איך מודדים הצלחה של מוצר כזה, וכיצד […] The post האקזיט הפחות מדובר של עולם הטכנולוגיה appeared first on גיקטיי"
    },
    {
     "ref": "geektime#12",
     "title": "ה-AI של מס הכנסה יסרוק 100% מהדוחות: מה זה אומר לכיס שלכם?",
     "published": "2026-12-28T09:28:27+00:00",
     "summary": "אחת ההבטחות הגדולות ביותר שענקיות ה-AI מפמפמות יומם וליל היא שבזכות הפיתוחים שלהן, אנחנו נצטרך להתעסק פחות בעבודה השחורה של היומיום. אתם יודעים, פורנו בירוקרטי כמו איסוף קבלות ומסמכים, קטלוג, מילוי טפסים וכדומה. אבל לא רק אנחנו מקבלים את היכולות הללו, אלא גם רשויות החוק והמדינה. כעת, נראה שזה עומד להתחיל להגיע לכיס שלנו דרך […] The post ה-AI של מס הכנסה יסרוק 100% מהדוחות: מה זה אומר לכיס שלכם? ap"
    },
    {
     "ref": "geektime#13",
     "title": "מאחורי הקלעים של הדרמה: כך אמזון זרקה לפח את הסרט שכבר הפיקה על סם אלטמן",
     "published": "2026-12-28T07:51:17+00:00",
     "summary": "תארו לעצמכם להוציא 45 מיליון דולר על סרט, לקבל עליו מחמאות ושבחים בהקרנות מוקדמות – ואז פשוט למסור אותו למתחרים בחינם. נשמע לא הגיוני? ובכן, זה בדיוק מה שאמזון עשתה עם Artificial, הסרט החדש על סם אלטמן ו-OpenAI. עכשיו, רגע לפני שהוא נוחת בבתי הקולנוע בישראל, נחשף מה באמת קרה מאחורי הקלעים של ההחלטה המוזרה […] The post מאחורי הקלעים של הדרמה: כך אמזון זרקה לפח את הסרט שכבר הפיקה על סם אלטמן appeare"
    },
    {
     "ref": "geektime#14",
     "title": "טסלה תציע לראשונה טרייד-אין ישיר בישראל",
     "published": "2026-12-27T17:02:48+00:00",
     "summary": "בתחילת שנת 2021 טסלה נכנסה באופן רשמי לישראל, ושינתה את שוק הרכב מקצה לקצה. אבל רק בסוף 2026, טסלה מיישרת קו עם כל יבואני הרכב הגדולים ותציע לישראלים לעשות טרייד-אין ישירות מולה. טסלה תקנה מכם את הטסלה שלכם עסקאות טרייד-אין נפוצות מאוד בענף הרכב, והן חוסכות למוכרים את כל כאבי הראש שמלווים את מכירת הרכב […] The post טסלה תציע לראשונה טרייד-אין ישיר בישראל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#15",
     "title": "יותר מ-100 אפליקציות Vibe Coding ישראליות הדליפו מספרי זהות, דרכונים ושמות",
     "published": "2026-12-27T15:00:14+00:00",
     "summary": "בניתם אפליקציה קטנה לעסק או לבית הספר בעזרת כלי Vibe Coding? מחקר חדש בדק אלפי אפליקציות בעברית ומצא שבעשרות מהן \"מסך הסיסמה\" הוא… ובכן, סוג של קישוט. התוצאה: מאות תעודות זהות, דרכונים, הערות על מועמדים לעבודה ואפילו יומן רחפנים שנשארו חשופים לכל גולש. רוצים להיכנס? הנה הסיסמה \"יש מסך כניסה, יש סיסמה והכול נראה תקין. […] The post יותר מ-100 אפליקציות Vibe Coding ישראליות הדליפו מספרי זהות, דרכונים"
    },
    {
     "ref": "geektime#16",
     "title": "כתב אישום חמור: קצין מילואים בחיל האוויר הרוויח 52 אלף דולר בפולימרקט עם מידע מסווג",
     "published": "2026-12-27T14:09:17+00:00",
     "summary": "אתרי ההימורים (כלומר \"שוקי חיזוי\") כמו Polymarket ו-Kalshi הפכו בשנתיים האחרונות למקום שבו אפשר להמר כמעט על כל אירוע בעולם, אבל עכשיו בפעם המי יודע כמה הן מתגלות כמו מלכודת קלה לכאורה לאנשים עם מידע פנים, שלא מהססים להשתמש בו כדי לגרוף כסף קל. לכאורה כמובן. 52 אלף דולר פרקליטות המדינה הגישה לבית משפט השלום […] The post כתב אישום חמור: קצין מילואים בחיל האוויר הרוויח 52 אלף דולר בפולימרקט עם מידע "
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "OpenRouter for Uncensored Models",
     "published": "2026-12-29T01:30:04+00:00",
     "summary": "Article URL: https://openuncensored.com Comments URL: https://news.ycombinator.com/item?id=51097527 Points: 335 # Comments: 121"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Removing a fraud prevention test from Claude",
     "published": "2026-12-29T01:18:53+00:00",
     "summary": "Article URL: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude Comments URL: https://news.ycombinator.com/item?id=51097445 Points: 681 # Comments: 473"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Humane",
     "published": "2026-12-29T01:13:50+00:00",
     "summary": "Article URL: https://www.yanirnulman.com/humane Comments URL: https://news.ycombinator.com/item?id=51097400 Points: 232 # Comments: 84"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "The recovery of the Morris Worm's original source code, after 38 years",
     "published": "2026-12-28T22:13:22+00:00",
     "summary": "Article URL: https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm Comments URL: https://news.ycombinator.com/item?id=51095312 Points: 232 # Comments: 46"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Check if Claude Desktop's hidden device check ran on your computer",
     "published": "2026-12-28T20:36:56+00:00",
     "summary": "Article URL: https://github.com/LayoutXML/Umber-Finch-check Comments URL: https://news.ycombinator.com/item?id=51093851 Points: 962 # Comments: 331"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Time to DeClaude",
     "published": "2026-12-28T20:36:07+00:00",
     "summary": "Article URL: https://de-claude.net/ Comments URL: https://news.ycombinator.com/item?id=51093837 Points: 1737 # Comments: 405"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Linux man-pages are no longer maintained due to lack of funding",
     "published": "2026-12-28T20:16:25+00:00",
     "summary": "Article URL: https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/ Comments URL: https://news.ycombinator.com/item?id=51093501 Points: 826 # Comments: 372"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "The Mind of a DeepSeek Engineer",
     "published": "2026-12-28T19:51:59+00:00",
     "summary": "Article URL: https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer Comments URL: https://news.ycombinator.com/item?id=51093131 Points: 629 # Comments: 299"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "What will enter the public domain in 2027?",
     "published": "2026-12-28T19:39:32+00:00",
     "summary": "Article URL: https://publicdomainreview.org/features/entering-the-public-domain/2027/ Comments URL: https://news.ycombinator.com/item?id=51092981 Points: 468 # Comments: 151"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Mosquito biting preferences at a large music festival",
     "published": "2026-12-28T19:36:56+00:00",
     "summary": "Article URL: https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875 Comments URL: https://news.ycombinator.com/item?id=51092939 Points: 198 # Comments: 111"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Major breach of Ansible's official registry",
     "published": "2026-12-28T17:00:54+00:00",
     "summary": "Article URL: https://lava.security/blog/ansible-galaxy-compromise Comments URL: https://news.ycombinator.com/item?id=51090466 Points: 571 # Comments: 154"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Claymation with Three.js",
     "published": "2026-12-28T16:52:49+00:00",
     "summary": "Article URL: https://github.com/fournarin/claymation Comments URL: https://news.ycombinator.com/item?id=51090336 Points: 849 # Comments: 146"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "QBasically",
     "published": "2026-12-28T15:40:59+00:00",
     "summary": "Article URL: https://www.qbasically.com/ Comments URL: https://news.ycombinator.com/item?id=51089265 Points: 267 # Comments: 100"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "US launches airstrikes on Cuba",
     "published": "2026-12-28T07:39:31+00:00",
     "summary": "https://www.reuters.com/live/live-trump-says-us-has-launched... https://www.nytimes.com/live/2026/12/28/world/cuba-us-strike... https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-tr... Comments URL: https://news.ycombinator.com/item?id=51083354 Points: 1079 # Comments: 2193"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "How will we know when we’ve found life beyond Earth?",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. Fifty years ago, an ungainly robot stood alone on the cold dry plains of Mars’s Chryse Planitia, extended its sampler arm, and scooped up a…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Four predictions for cybersecurity in 2027",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "In the final stretch of 2026, it seemed like every day brought news of another outage, breach, vulnerability, or cyberattack. Not even the world’s biggest companies or government agencies were immune. Over a single week in November, outages related to software updates—some rushed out to fix AI-discovered flaws—hit Microsoft, Amazon Web Services, JPMorgan Chase, Apple,…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "This invisible light could make indoor air safer",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "Hitching a ride on a microscopic respiratory particle, an influenza virus ventures from an infected person’s lungs. Before anyone else breathes it in, an air filter might capture it, ventilation might carry it outside, or—if new disease-zapping lamps catch on—a beam of invisible ultraviolet light could kill it. These lamps, which use a light called…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "What’s next in space for 2027",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "In 2027 the world will mark 70 years since the dawn of the space age. It was in October 1957 that the Soviet Union launched Sputnik 1, the first human-made satellite. The USSR had dashed plans for a more sophisticated satellite in lieu of the simple, beachball-size Sputnik, which survived in Earth’s orbit for only…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Publishing Git repos with a static site generator",
     "published": "2026-12-27T12:25:25+00:00",
     "summary": "Publishing Git repos with a static site generator Lovely piece of work by Alex Chan, who migrated their public projects from GitHub to their own static hosting by taking advantage of Git's \" dumb protocol \", which supports serving a read-only copy of a repository using static file served over HTTP. Via Lobste.rs Tags: git , open-source"
    },
    {
     "ref": "simon_willison#1",
     "title": "Endings and Beginnings",
     "published": "2026-12-27T11:54:04+00:00",
     "summary": "Endings and Beginnings Armin Ronacher's end-of-year review of the current state of agentic engineering and what needs to come next. There's a lot to think about in this one. I share Armin's concern that the people who have opted out of this new world are the people who's voices and experience are most needed to help guide us all in the right direction: Many of the people I worked with, learned fro"
    },
    {
     "ref": "simon_willison#2",
     "title": "You Can't Force People to Fix Things: An Interview with Colin Percival",
     "published": "2026-12-27T10:05:56+00:00",
     "summary": "My comment on You Can't Force People to Fix Things: An Interview with Colin Percival — Hacker News. Since I started leaning hard into coding agents, I have noticed that my tolerance for technical debt has gone WAY down. It used to be that taking on technical debt was a development time trade off: the whole point of accumulating it was for a short term advantage in exchange for paying it down later"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The Apple Watch Series 12 is back to its best price ahead of the new year",
     "published": "2026-12-28T17:16:06+00:00",
     "summary": "If you didn’t get the Apple Watch you were hoping for this Christmas, you can still treat yourself to one for considerably less ahead of the new year. Right now, Amazon, Best Buy, and Target are once again selling the 42mm, GPS-enabled Apple Watch Series 12 for $299 ($100 off), which is its best price […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Springer Nature’s websites have been offline for days after a cyberattack",
     "published": "2026-12-28T15:46:39+00:00",
     "summary": "Nature, BioMed Central, and other websites from Springer Nature have been unavailable for three days after the publisher detected a cyberattack on December 24th, Bleeping Computer reports. Springer Nature said in a LinkedIn post on Friday that it had \"proactively suspended some systems\" while it investigated the cybersecurity incident, noting that \"there is currently no […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Trump refuses to sign tougher AI export control bill — but will let it become law",
     "published": "2026-12-28T15:13:10+00:00",
     "summary": "President Donald Trump says he won't sign an export control bill limiting China's access to advanced AI chips, but will allow it to become law, as reported earlier by CNBC. In a Truth Social post on Sunday, Trump writes that the new legislation is \"misguided\" and will do \"serious damage to our relationship with China.\" […]"
    },
    {
     "ref": "the_verge#3",
     "title": "With the Echo Show 16, Amazon finally put a computer in my kitchen",
     "published": "2026-12-28T14:00:00+00:00",
     "summary": "Amazon's new Echo Show 16 shows just what you can do with a family computer in your kitchen. The newest smart display is better at helping keep my family organized, serving as a smart home control panel, showing my photos, and giving me access to a smarter, more conversational voice assistant with Alexa Plus. But […]"
    },
    {
     "ref": "the_verge#4",
     "title": "I’m ready to hand my inbox over to AI",
     "published": "2026-12-28T13:00:00+00:00",
     "summary": "I never want to look directly into my email inbox ever again. I delete the emails, then they come right back the next day. I unsubscribe from a list, and then somehow I'm signed right back up. Managing an inbox is a chore that's rarely worth the effort. But I think the time is near […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The year AI broke our faith in the written world",
     "published": "2026-12-28T12:30:00+00:00",
     "summary": "AI writing is everywhere: on fanfiction websites and the opinion pages of major newspapers, in small literary journals you've never heard of, and magazines you have. Publishers are pulling books whose authors have been credibly accused of using AI; literary prizes are being awarded to stories likely generated, or perhaps assisted, by large language models. […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The Pixel Tag is almost the best Android tracker around",
     "published": "2026-12-28T12:00:00+00:00",
     "summary": "Google has always been late to smart trackers. It didn't launch its tracking network, now called Find Hub, until April 2024 - three years after Apple released the AirTag, and over a decade after the first Tile. It took it another two and a half years to release its own hardware: the Pixel Tag. Was […]"
    },
    {
     "ref": "the_verge#7",
     "title": "The AI race to where?",
     "published": "2026-12-28T12:00:00+00:00",
     "summary": "Whatever it is we're trying to achieve with AI, it feels like we're not doing it fast enough. We hear so much about the great AI race - the wonderfully versatile excuse for everything from spending extraordinary sums of money on compute and unleashing torrents of slop to relaxing safety standards and accelerating the development […]"
    }
   ]
  }
 ]
}
</input>