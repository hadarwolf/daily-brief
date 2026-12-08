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
     "title": "NASA's Roman telescope opens its eyes to an infinitude of galactic wonders",
     "published": "2026-12-08T02:25:21+00:00",
     "summary": "\"I think you'll just be left in a state of wonder at what is out there.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "Recovered files expose years of bar exam tampering in Arkansas",
     "published": "2026-12-07T22:30:19+00:00",
     "summary": "Alleged tampering went on for 5 years."
    },
    {
     "ref": "ars_technica#2",
     "title": "New obesity drug, retatrutide, confirmed as most powerful yet in head-to-head",
     "published": "2026-12-07T22:07:54+00:00",
     "summary": "People on retatrutide lost up to 29% of weight, while those on tirzepatide lost up 23.5%."
    },
    {
     "ref": "ars_technica#3",
     "title": "California orders wireless carriers to publish accurate signal strength maps",
     "published": "2026-12-07T21:41:12+00:00",
     "summary": "AT&T, Verizon, and T-Mobile want to keep their internal coverage data secret."
    },
    {
     "ref": "ars_technica#4",
     "title": "Iran claims it captured US drone boat that rescued F-16 pilot near Strait of Hormuz",
     "published": "2026-12-07T19:02:43+00:00",
     "summary": "Iran posted photos and video of a beached US Saronic Corsair drone boat."
    },
    {
     "ref": "ars_technica#5",
     "title": "Paradox admits to AI-assisted writing after Crusader Kings 3 fans get suspicious",
     "published": "2026-12-07T17:52:54+00:00",
     "summary": "Admission highlights how Steam's AI disclosure rules can be insufficient."
    },
    {
     "ref": "ars_technica#6",
     "title": "F1 in Abu Dhabi: Now no one has to drive these cars again",
     "published": "2026-12-07T17:17:43+00:00",
     "summary": "The 2026 season delivered some good racing despite flawed technical regulations."
    },
    {
     "ref": "ars_technica#7",
     "title": "Ars Live: How to make sure AI benefits society",
     "published": "2026-12-07T16:00:39+00:00",
     "summary": "Join us for a talk with Alondra Nelson, who helped develop an AI Bill of Rights."
    },
    {
     "ref": "ars_technica#8",
     "title": "2027 Lucid Gravity GT-S first drive: another 1,000 hp electric SUV",
     "published": "2026-12-07T15:15:45+00:00",
     "summary": "The new GT-S is more performance-focused than the Grand Touring."
    },
    {
     "ref": "ars_technica#9",
     "title": "A love letter to arcades: How I helped make Arcade Dreams",
     "published": "2026-12-07T14:37:31+00:00",
     "summary": "Arcade Dreams explores arcade history, from early mechanical amusements to modern games."
    },
    {
     "ref": "ars_technica#10",
     "title": "Tidal is getting rid of 29 million AI songs nobody asked for",
     "published": "2026-12-07T14:27:44+00:00",
     "summary": "About 85,000 AI songs hit Tidal daily, and 96% never get a single listen."
    },
    {
     "ref": "ars_technica#11",
     "title": "SpaceX and Tesla abandon merger, can't agree on how much Tesla is worth",
     "published": "2026-12-07T13:20:40+00:00",
     "summary": "Musk thinks merger \"would be a good idea,\" but Tesla's shareholders might not."
    },
    {
     "ref": "ars_technica#12",
     "title": "It's been a long wait, but here's the Beyond the Spider-Verse trailer",
     "published": "2026-12-07T12:18:49+00:00",
     "summary": "“You always gotta make a choice, Miles, or the choice will make you.”"
    },
    {
     "ref": "ars_technica#13",
     "title": "Prime Video drops Vought Rising trailer at CCXP Brazil",
     "published": "2026-12-06T17:29:12+00:00",
     "summary": "\"We will transform you from tools of the military into symbols of prosperity.\""
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו",
     "published": "2026-12-08T13:05:01+00:00",
     "summary": "תחום הסייבר הישראלי מראה שהוא כנראה משחק בליגה משל עצמו. לפי דוח State of the Cyber Nation של קרן ההון סיכון YL Ventures שמתפרסם היום (ג'), חברות הסייבר הישראליות גייסו מתחילת 2026 סכום של 5.1 מיליארד דולר. מדובר בנתון זהה לזה של 2025 כולה – למרות שהשנה עוד לא נגמרה, כך שהוא יכול עוד לצמוח, […] The post עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו a"
    },
    {
     "ref": "geektime#1",
     "title": "הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים",
     "published": "2026-12-08T13:00:05+00:00",
     "summary": "רבים מכירים את התחושה של המתנה אינסופית במסדרון של בית החולים, בזמן שברקע לוח הזמנים של המחלקה קורס בגלל בלת\"מ של הרגע האחרון או עומס צפוי-לא-צפוי. הסטארטאפ הישראלי Opmed.ai מגייס עכשיו 30 מיליון דולר כדי להכניס סוכני AI למרכז העצבים של בתי החולים – ולנהל את הכאוס בזמן אמת בלי להחליף את המערכות הקיימות. איש […] The post הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים appeared first"
    },
    {
     "ref": "geektime#2",
     "title": "בואו לפגוש את הישראלים שאחראים על הפיתוחים החשובים ביותר של מיקרוסופט",
     "published": "2026-12-08T12:59:02+00:00",
     "summary": "הנה משהו שלא ידעתם: כמה מההכרזות המרכזיות בכנס Ignite האחרון של מיקרוסופט נבנו בישראל: Microsoft IQ, שמעניקה לסוכני AI את ההקשר הארגוני; Perception, מערכת אבטחת סייבר מבוססת סוכני AI; והיכולות החדשות בענן הריבוני, שמאפשרות להריץ מודלי AI וסוכנים גם בלי חיבור לאינטרנט. כולן פותחו במרכז המחקר והפיתוח של מיקרוסופט בישראל, יחד עם צוותי החברה בעולם. […] The post בואו לפגוש את הישראלים שאחראים על הפיתוח"
    },
    {
     "ref": "geektime#3",
     "title": "חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב",
     "published": "2026-12-08T12:00:17+00:00",
     "summary": "\"יש לי סטארטאפ, אבל אגיע ל-ARR של חצי מיליון דולר – ורק אז אתפטר מהעבודה\". המשפט הזה אולי נשמע אחראי, נשמע בוגר, נשמע כמו תוכנית, אבל בפועל, זו אחת מההחלטות היקרות ביותר שמייסד יכול לקבל. בשנים האחרונות אנחנו נחשפים לטרנד חדש – יותר ויותר יזמים ישראלים בוחרים להמשיך לעבוד במשרה מלאה בזמן שהם מקימים את […] The post חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב appeared first on ג"
    },
    {
     "ref": "geektime#4",
     "title": "מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם",
     "published": "2026-12-08T09:38:02+00:00",
     "summary": "ארגונים רבים גילו בשנה האחרונה מכשול מרכזי בדרך לפרודקשן: הפער בין דמו מוצלח של סוכן AI לבין מערכת שבאמת מחוברת לדאטה העסקי, ופועלת בצורה מאובטחת. זאת כבר לא אפשרות תיאורטית, אלא דרישה עסקית מיידית למערכת סוכנים שמבינה את ההקשר הארגוני, משתמשת בכלים מותאמים אישית ושומרת על חיבוריות מאובטחת. כדי לגשר על הפער הזה, חברת Commit […] The post מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם "
    },
    {
     "ref": "geektime#5",
     "title": "חצי שנה אחרי שנחשף: A Security רוכש סטארטאפ ישראלי",
     "published": "2026-12-08T09:12:23+00:00",
     "summary": "חברת הסייבר הישראלית A Security, שיצאה מ-Stealth רק ביוני האחרון, מודיעה על רכישת Kritt. סכום העסקה לא פורסם רשמית, אך מוערך במיליוני דולרים בודדים במזומן ובמניות בעסקת acquihire. הטכנולוגיה של Kritt נועדה לפתור בעיה מוכרת בעולמות אבטחת המידע: כלי AI יודעים למצוא המון חולשות בקוד מקור ובקוד בינארי, אבל מציפים את צוותי האבטחה ב-False positives, […] The post חצי שנה אחרי שנחשף: A Security רוכש סטארט"
    },
    {
     "ref": "geektime#6",
     "title": "\"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA",
     "published": "2026-12-08T08:15:10+00:00",
     "summary": "בשבועות האחרונים NVIDIA היתה במוקד של הכותרות בעולם סביב שערוריות ג'נסן הואנג וקשריו עם אליס הואנג, החשודה לכאורה בריגול עבור סין. במקביל לשערוריות הללו, הגיעו החקירות של הממשל האמריקאי, וכעת גם מתחילים להיחשף סודות נוספים של החברה, כשהפעם גם הפעילות הישראלית של החברה נמצאת על המוקד. ההסכם הסודי של NVIDIA סביב ישראל ב-CBS News פרסמו […] The post \"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA appea"
    },
    {
     "ref": "geektime#7",
     "title": "וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות",
     "published": "2026-12-08T07:26:39+00:00",
     "summary": "כולנו מכירים את ההודעות האלו: \"החבילה שלך ממתינה במכס\" או הצעה מפתה להכנסה פסיבית מהבית ממספר לא מוכר. וואטסאפ החליטה לשים לזה סוף ומשיקה כלי הגנה חדש שיזהה ניסיונות עוקץ בזמן אמת. החלק המעניין? החברה מבטיחה לעשות את זה בלי לשבור את ההצפנה מקצה לקצה שלה. וואטסאפ הודיעה היום (ג') כי השיקה כלי חדש בשם […] The post וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר",
     "published": "2026-12-08T07:01:47+00:00",
     "summary": "כדי לנהל קשרים עם הלקוחות שלהן, חברות מחזיקות היום ערימה של מערכות נפרדות שלא ממש מדברות אחת עם השנייה – אחת לניהול הדאטה, כלומר CDP, אחת לבנייה של user journeys, אחת לשליחת מיילים והודעות כמו Klaviyo או Braze, ולאחרונה גם תוספי AI לכתיבת טקסטים או מודעות פרסומת. התוצאה היא צוותים ששורפים זמן על הגדרת חוקים […] The post 4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר a"
    },
    {
     "ref": "geektime#9",
     "title": "הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת",
     "published": "2026-12-07T17:22:52+00:00",
     "summary": "אני בנאדם מאוד אסוציאטיבי מטבעו, המוח שלי קופץ כל הזמן בין עולמות לא קשורים ומחבר נקודות שבמבט ראשון אין ביניהן שום קשר. בגלל המערכונים שלי על ההייטק, אנשים נוטים להניח שזו פשוט \"יצירתיות\", אבל בעולם הקומדיה יש לזה שם ושיטה. יש סטוריטלינג, יש הקצנה אבסורדית, ויש קומדיה אובזרבטיבית (שאני מת על זה), לתפוס סיטואציות יומיומיות […] The post הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת app"
    },
    {
     "ref": "geektime#10",
     "title": "סטארטאפ ישראלי שעוד לא נחשף נמכר עכשיו ב-100 מיליון דולר",
     "published": "2026-12-07T14:00:41+00:00",
     "summary": "חברת Chainalysis, שמפתחת פלטפורמה למעקב אחרי תנועות כספים בבלוקצ'יין ומניעת הונאות, הודיעה היום (ב') על רכישת Gen Labs, סטארטאפ ישראלי שפעל עד עכשיו מתחת לרדאר, ופיתח תשתיות בלוקצ'יין לתשלומים של סוכני AI. סכום העסקה לא פורסם רשמית, אבל לפי הערכות בשוק מדובר בעסקת מניות שעשויה להגיע לשווי של כ-100 מיליון דולר. \"סוכני AI מתחילים להעביר […] The post סטארטאפ ישראלי שעוד לא נחשף נמכר עכשיו ב-100 מיליו"
    },
    {
     "ref": "geektime#11",
     "title": "האם הסטארטאפ הישראלי הזה ירוויח ממשבר ההצפנה שמפחיד את העולם?",
     "published": "2026-12-07T13:05:34+00:00",
     "summary": "האזהרות של ה-NSA, OpenAI ומערך הסייבר הלאומי השבוע הבהירו דבר אחד: שיטות ההצפנה שמגינות על האינטרנט נמצאות על זמן שאול. אבל בזמן שארגונים נכנסים לפאניקה ומנסים להבין מאיפה בכלל מתחילים לעדכן מערכות, סטארטאפ ישראלי שהוקם על ידי יזמים סדרתיים חושף גיוס של 19 מיליון דולר – ומסביר כיצד ניתן להיערך לתקופה המאתגרת הזו כבר עכשיו. […] The post האם הסטארטאפ הישראלי הזה ירוויח ממשבר ההצפנה שמפחיד את העולם? "
    },
    {
     "ref": "geektime#12",
     "title": "גיוס ענק 4 חודשים מההקמה: Kora גורמת לקרנות ולבכירי הסייבר לפתוח את הארנק",
     "published": "2026-12-07T13:00:00+00:00",
     "summary": "להרים היום דמו לא רע בכלל של אייג'נט AI לסקיוריטי לוקח כמה שעות וקצת קפה. הבעיה מתחילה כשצריך להכניס אותו לפרודקשן בארגון גדול, לחבר אותו למערכות הקיימות ולוודא שהוא לא קורס בעדכון הראשון. על הפער הזה רוצה לענות הסטארטאפ הישראלי Kora Security, שנחשף היום (ב') עם גיוס Seed של 20 מיליון דולר, ארבעה חודשים בלבד […] The post גיוס ענק 4 חודשים מההקמה: Kora גורמת לקרנות ולבכירי הסייבר לפתוח את הארנק app"
    },
    {
     "ref": "geektime#13",
     "title": "לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש?",
     "published": "2026-12-07T12:00:19+00:00",
     "summary": "מאת גיל כהן נניח שחזרתם אחרי כמה ימים לשיחה ישנה בקלוד, וכתבתם רק חמש מילים: \"תקן את הבאג שמצאנו קודם\". מבחינתכם זו בקשה קטנה, אבל כדי להבין אותה, המודל זקוק להקשר: ההודעות הקודמות, הקוד שכתבתם, הקבצים שצירפתם ואולי גם פלט של פקודות שהסוכן הריץ לאורך השיחה. קלוד אמנם שומר את היסטוריית השיחה, אבל מודל השפה […] The post לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#14",
     "title": "חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו?",
     "published": "2026-12-07T11:17:56+00:00",
     "summary": "עונת הטיסות כבר מאחורינו וחופשת פסח נראית רחוקה מאי פעם, אולם חברת פלאפון הכריזה היום על כמה חבילות סלולר חדשות עם טוויסט שהחזיר אותנו ל-2018 ול-2022: החו\"ל כלול. לא צריך לרכוש חבילות או eSIM נפרד פלאפון השיקה הבוקר מספר חבילות סלולר יקרות יותר ופחות, וחלקן כוללות כבר חבילות גלישה ושיחות בחו\"ל במחיר החודשי שתשלמו. בואו […] The post חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו? appeared"
    },
    {
     "ref": "geektime#15",
     "title": "מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35?",
     "published": "2026-12-07T09:01:49+00:00",
     "summary": "מאת קובי אוחנה נניח שאתם מרוויחים 25 אלף שקל ברוטו בחודש. לא רע בכלל. אולי יש לכם גם תוכנית בונוסים, רכב או אופציות בחברה. החלטתם לעשות סדר בחשבון שלכם ואתם פותחים סוף סוף את דוח הפנסיה, שמגיע כל חודש במייל המשעמם ביקום. ואז אתם מגלים משהו מעניין: הקרן מחשבת את הפנסיה שלכם לפי משכורת של […] The post מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#16",
     "title": "אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה",
     "published": "2026-12-07T07:49:48+00:00",
     "summary": "חודש דצמבר הגיע, וזה אומר שהגיע הזמן לסיכומי השנה. בין ה-Spotify Wrapped שלכם שמעיד על טעם מוזיקלי עילאי ויוצא דופן לתחרות פודקאסט השנה שתתחיל ממש בקרוב, יש גם את רשימת אפליקציות השנה של חברת Apple, שמדי שנה בוחרת את הזרקור על האפליקציות והמשחקים הכי טובים לדעתה. אז השנה אמנם אין אפליקציה או משחק ישראלי ברשימה […] The post אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה appeared f"
    },
    {
     "ref": "geektime#17",
     "title": "מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD",
     "published": "2026-12-07T07:00:49+00:00",
     "summary": "יש לא מעט שיקולים שמשפיעים על קבלת החלטות בחברה של 1.5 טריליון דולר. זה יכול להיות נתונים, החלטות של רגולטור, נתחי שוק, בעיות בשרשראות אספקה וכן, לפעמים זה גם יכול להיות פשוט אגו. בפגישת המשקיעים השנתית של טסלה הודה אילון מאסק כי שינה את לוחות הזמנים של אחת ההשקות הקריטיות ביותר של החברה – ולא […] The post מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#18",
     "title": "הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפית בעולם",
     "published": "2026-12-06T17:23:13+00:00",
     "summary": "אם השתמשתם במחשב בתחילת שנות ה-2000, יש סיכוי מצוין שהדבר הראשון שראיתם היה גבעה ירוקה, שמעליה שמיים כחולים יפהפיים עם עננים לבנים. על Bliss, התמונה הזו, שנחשבת לתמונה הנצפית ביותר בהיסטוריה, אחראי הצלם האמריקאי הוותיק צ'ארלס \"צ'אק\" או'ריר. עכשיו נודע שאו'ריר הלך לעולמו ב-17 בנובמבר בביתו בצפון קרוליינה בגיל 84, לאחר מאבק קצר במחלת הסרטן, […] The post הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפ"
    },
    {
     "ref": "geektime#19",
     "title": "\"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\"",
     "published": "2026-12-06T15:17:07+00:00",
     "summary": "בואו נודה על האמת, עד שנסיים לכתוב את השורות האלה, בטח כבר נוציא עוד פוש על מודל שטורף מחדש את הקלפים במחלקות ה-R&D,‏ Product,‏ BizTech,‏ DevOps,‏ Data Science ועוד. קצב העדכונים סביבנו רץ על סטרואידים, ומושגים כמו יעילות וזמן עבודה משתנים ב-180 מעלות. אז איך בכלל מפתחים במציאות כזאת, ומה קריטי לעשות כדי להישאר במשחק? […] The post \"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\" appeared fi"
    },
    {
     "ref": "geektime#20",
     "title": "138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\"",
     "published": "2026-12-06T14:52:06+00:00",
     "summary": "אם חשבתם שהשבוע שלכם בעבודה היה קשוח, כנראה שלא ישבתם בחקירה של חברי הקונגרס האמריקאי. במהלך סוף השבוע התפרסם התמליל הרשמי מעדותו של מנכ\"ל אנבידיה, ג'נסן הואנג, שהעיד בדלתיים סגורות בפני ועדת החוץ של בית הנבחרים (להבדיל מעדותו מול ועדת הבנקאות של הסנאט), והמספרים שם… איך נאמר… לא מחמיאים במיוחד. על פי הודעת הוועדה, במהלך […] The post 138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\" appeared first "
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "HashiCorp Has Been Breached",
     "published": "2026-12-08T12:57:15+00:00",
     "summary": "Article URL: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844 Comments URL: https://news.ycombinator.com/item?id=50807594 Points: 206 # Comments: 46"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Ten years ago I asked HN for help",
     "published": "2026-12-08T08:17:34+00:00",
     "summary": "2016: https://news.ycombinator.com/item?id=13134183 2018: https://news.ycombinator.com/item?id=17745688 10 years ago today, I posted on here because I didn't know what else to do. I graduated with a software engineering degree 3 months earlier and was back living with my parents. At first I mostly applied to jobs in fields where I wanted to work, and within a couple of months I was applying to any"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'",
     "published": "2026-12-08T01:43:08+00:00",
     "summary": "Article URL: https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/ Comments URL: https://news.ycombinator.com/item?id=50803268 Points: 295 # Comments: 162"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Finding a zero-day RCE in Zoom's custom video codec",
     "published": "2026-12-08T01:32:55+00:00",
     "summary": "Article URL: https://mrbruh.com/zoom/ Comments URL: https://news.ycombinator.com/item?id=50803168 Points: 263 # Comments: 44"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Alpöge claims proofs for ABC, Vojta, and other major number theory conjectures",
     "published": "2026-12-07T23:34:06+00:00",
     "summary": "Article URL: https://twitter.com/__alpoge__/status/2130080183470411888 Comments URL: https://news.ycombinator.com/item?id=50802204 Points: 446 # Comments: 401"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets",
     "published": "2026-12-07T21:20:41+00:00",
     "summary": "Article URL: https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/ Comments URL: https://news.ycombinator.com/item?id=50800830 Points: 315 # Comments: 108"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Unprivileged users can hijack TCP ports on Linux kernels since 4.11",
     "published": "2026-12-07T21:06:26+00:00",
     "summary": "https://agus.red/writeups/tcp-port-hijack/ Comments URL: https://news.ycombinator.com/item?id=50800677 Points: 675 # Comments: 155"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Cohere Transcribe 2: Open-Weight Speech Recognition",
     "published": "2026-12-07T19:49:54+00:00",
     "summary": "Article URL: https://cohere.com/blog/transcribe-2 Comments URL: https://news.ycombinator.com/item?id=50799662 Points: 388 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Show HN: I found a dead Microsoft URL on a $3 shirt and registered it",
     "published": "2026-12-07T19:11:24+00:00",
     "summary": "Article URL: https://defyallchallenges.com/ Comments URL: https://news.ycombinator.com/item?id=50799160 Points: 418 # Comments: 89"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Thank You HN: Six Years of Mathematics",
     "published": "2026-12-07T18:46:09+00:00",
     "summary": "Six years ago, the HN comment https://news.ycombinator.com/item?id=22407624 inspired me to sign up for a mathematics module at the Open University, Milton Keynes, United Kingdom. I had a full-time job and had been away from formal education for 15 years. I took up the study of mathematics as a hobby, without any particular plans to complete a degree. One module led to another and earlier this year"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Ask HN: Is learning a waste of time?",
     "published": "2026-12-07T17:37:36+00:00",
     "summary": "I spent the last 3 years or so and ~3.1k hours building a time tracker that I always wished existed. I was proud of a small design for the timer I had put into the app, so I shared it on Reddit. Soon after, even though I had only really asked for feedback on the timer design, someone came into the thread and scoffed at the app taking me a few years to make, claiming they could \"clone it with AI\" i"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "They are vibecoding in the field",
     "published": "2026-12-07T17:00:54+00:00",
     "summary": "Article URL: https://fig.blue/posts/they-are-vibecoding-in-the-field/ Comments URL: https://news.ycombinator.com/item?id=50797510 Points: 615 # Comments: 327"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Small acts of kindness matter more than you think (2023)",
     "published": "2026-12-07T16:44:34+00:00",
     "summary": "Article URL: https://www.vox.com/even-better/23670005/small-acts-kindness-matter-liking-gap Comments URL: https://news.ycombinator.com/item?id=50797321 Points: 405 # Comments: 236"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Ask HN: Is AI \"Skill\" Irrelevant?",
     "published": "2026-12-07T15:39:06+00:00",
     "summary": "Last month at work we had some sharing sessions where people talked about their AI workflows for different purposes. And I am increasingly of the opinion that AI skill is irrelevant, or doesn't really even exist. I think the user's domain knowledge and the model's ability almost fully determine the quality of the work. With the caveat of it being possible to be totally incompetent with AI tools (f"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Critical Vulnerability Chain in TeamViewer Clients",
     "published": "2026-12-07T11:35:17+00:00",
     "summary": "Article URL: https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/ Comments URL: https://news.ycombinator.com/item?id=50793983 Points: 564 # Comments: 152"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "IEEE President’s Note: A Global Enterprise, A Shared Mission",
     "published": "2026-12-01T19:00:01+00:00",
     "summary": "IEEE is the world’s largest technical professional organization, yet that distinction understates the breadth of what this community accomplishes. Serving as your 2026 president has been one of the greatest honors of my professional life, and it has offered a rare vantage point to witness the full reach of IEEE’s mission. Over the course of this year, I have seen IEEE not as a set of independent p"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The Download: The retro tech revival and AI’s communication problem",
     "published": "2026-12-08T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Why nostalgia and retro tech went mainstream this year Engaging with throwback tech used to be a niche pursuit that would get you branded a Luddite, but over the past year,…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Why nostalgia and retro tech went mainstream this year",
     "published": "2026-12-08T09:40:15+00:00",
     "summary": "Kari Lawler isn’t your typical twentysomething. Talk of the latest smartphone is not her vibe. But mention the Commodore Amiga A500, a computer released in 1987, and her eyes light up. Lawler, a YouTuber, has amassed 100,000 followers by tinkering with old technology, from Game Boys to early-1980s speech synthesizers. As befits a streamer whose…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "AI’s cryptography scare exposed a communication problem that isn’t going away",
     "published": "2026-12-07T18:28:21+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Cryptography—which hides sensitive data like bank information and state secrets behind exceedingly difficult math—is something you rarely hear about when it’s working properly. But last week, it seemed to be all anyone…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The Download: OpenAI’s chief scientist has an AI slowdown plan",
     "published": "2026-12-07T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. OpenAI’s chief scientist: “We must establish a stopping point” —Will Douglas Heaven Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "OpenAI’s chief scientist: “We must establish a stopping point”",
     "published": "2026-12-07T11:21:08+00:00",
     "summary": "Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he did the time before. “The scenario I am most concerned about is that we will enter an arms race on AI,” he told me last Tuesday. “I’m worried that unchecked development could lead to systems that…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)",
     "published": "2026-12-07T23:57:32+00:00",
     "summary": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) I've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM . I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August . The first is reasoning support: LLM can now display "
    },
    {
     "ref": "simon_willison#1",
     "title": "A web app for running live transcription through Cohere Transcribe 2",
     "published": "2026-12-07T21:46:56+00:00",
     "summary": "Cohere released their new Transcribe 2 family of speech-to-text models this morning - two models, one full-sized and one \"nano\" variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription. The new models score well on the Hugging Face OpenASR leaderboard . The full model is 4.32GB while the Nano m"
    },
    {
     "ref": "simon_willison#2",
     "title": "datasette-llm 0.3a0",
     "published": "2026-12-07T07:03:41+00:00",
     "summary": "Release: datasette-llm 0.3a0 Users with the new manage-llm-models permission can choose the default model for each purpose, and which models are allowed or blocked, at /-/llm . Settings in datasette.yaml take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what. #14 Today's advent calendar video includes a demo of this feature at 4m26s . I"
    },
    {
     "ref": "simon_willison#3",
     "title": "LLM UI Smells & How to Avoid Them",
     "published": "2026-12-07T05:33:18+00:00",
     "summary": "LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - \"worth naming\", \"No X, no Y\", \"that's why X mattered\", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in m"
    },
    {
     "ref": "simon_willison#4",
     "title": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)",
     "published": "2026-12-06T21:40:29+00:00",
     "summary": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6) Datasette Apps are HTML+JavaScript applications that live inside Datasette, running in a sandbox that allows them controlled access to run queries against attached databases. In this video demo I use Datasette Apps to build a custom dashboard app against iNaturalist pelican sightings data. Read more "
    },
    {
     "ref": "simon_willison#5",
     "title": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 5)",
     "published": "2026-12-05T23:57:34+00:00",
     "summary": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 5) A video introduction to Datasette Agent , the AI assistant for Datasette that can help analyze and explore data held in a SQLite database. This demo also shows Datasette Agent's integration with Datasette Charts , including asking the agent to add annotations to a chart to explain a gap in the visualized data. "
    },
    {
     "ref": "simon_willison#6",
     "title": "datasette-llm 0.2a0",
     "published": "2026-12-05T23:12:52+00:00",
     "summary": "Release: datasette-llm 0.2a0 Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM . datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: datasette llm keys set openai # Paste key here Previously you needed to use LLM directly, but "
    },
    {
     "ref": "simon_willison#7",
     "title": "Quoting Joint statement from OpenAI and Anthropic",
     "published": "2026-12-05T18:13:53+00:00",
     "summary": "In recent months, while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public. [...] We strongly support the government’s ca"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Roblox’s AI game-making tool is rolling out in the US",
     "published": "2026-12-08T14:00:00+00:00",
     "summary": "Roblox's Build feature, which lets users create games on their mobile phones with AI prompts, is rolling out in the US starting today. Players aged nine or older who have had their age verified will be eligible to use the tool, according to spokesperson Sophie Jennings. Roblox announced Build earlier this year, initially making it […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Life360’s new Apple Watch app tracks kids who don’t have a smartphone",
     "published": "2026-12-08T14:00:00+00:00",
     "summary": "Life360 is launching an Apple Watch app in the US, allowing parents to track their kids if they don't have a smartphone. With the new app, users can view the location of the Apple Watch on the Life360 Map, in addition to the other people or pets in their Circle. The new app works on […]"
    },
    {
     "ref": "the_verge#2",
     "title": "The Verge’s 2026 in review",
     "published": "2026-12-08T13:35:49+00:00",
     "summary": "2026 was a year worth remembering, for better or worse. Over the next month, The Verge will once again be publishing our reporters’ reflections on the last 12 months of tech, political, and cultural trends. If you’ve struggled to keep straight the AI breakthroughs from the AI security disasters, the CEO scandals from the RAM […]"
    },
    {
     "ref": "the_verge#3",
     "title": "The year the techlash came to city council",
     "published": "2026-12-08T13:00:00+00:00",
     "summary": "In town meetings across the country this year, citizens got angry - and creative. In Huntington, West Virginia, residents appeared to make enough of a ruckus in an overflow room that it shook the livestream camera. In San Diego, Darth Vader showed up to mock support for Flock surveillance cameras. At a fiscal court meeting […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Laptops in 2026 are all about the haves and the have-nots",
     "published": "2026-12-08T12:00:00+00:00",
     "summary": "It's been a weird year for laptops. On one hand, there are incredible levels of competition among manufacturers and chipmakers alike - with a greater wealth of excellent choices than we've seen before. On the other hand, RAMageddon has devastated the personal computing space with steeply raised costs - asking people to pay more for […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Instagram will alert parents when teens interact with likely sextortion scammers",
     "published": "2026-12-08T12:00:00+00:00",
     "summary": "Instagram already warns teen users when they're interacting with accounts that could belong to sextortion scammers, and now it will begin informing parents too. The alerts are designed to let parents know what's happened, provide support resources, and help teens learn to recognize the signs of potential scammers. New parent alerts will now be sent […]"
    },
    {
     "ref": "the_verge#6",
     "title": "New York Times sues SpaceX over Grok copyright infringement",
     "published": "2026-12-08T11:35:34+00:00",
     "summary": "The New York Times is suing Elon Musk's SpaceX for copyright infringement, claiming the company unlawfully used its news articles to train and run its AI chatbot Grok. The lawsuit, filed in a San Francisco federal court on Monday, says SpaceX promotes Grok as a source of news and claims the chatbot regurgitates or \"closely […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Lego is beginning to ship 3D-printed parts, like this working clock gearbox",
     "published": "2026-12-08T00:40:03+00:00",
     "summary": "The Lego Smart Brick might not be the true technological marvel that The Lego Group's rolling out this year. The company's beginning to produce new Lego bricks that contain tiny working mechanisms - by 3D-printing them out of plastic reportedly fused together with lasers! Today it revealed the third 3D-printed element it's ever shipped at […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Confirmed: Acer and Best Buy’s $1,300 gaming handheld price was too good to be true",
     "published": "2026-12-07T23:51:17+00:00",
     "summary": "Were you excited by the possibility of getting today's best handheld gaming processor for $1,300 from Acer, instead of the $1,800 you'd pay for an Intel G3 Extreme-equipped MSI? I'm afraid that's not in the cards - turns out only Acer's first shipment of the Acer Predator Atlas 8, which sold out basically instantly, was […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Here are the first photos from NASA’s new Roman Space Telescope",
     "published": "2026-12-07T23:46:01+00:00",
     "summary": "NASA released the first seven images from the Nancy Grace Roman Space Telescope that launched in August to study exoplanets, dark matter, and dark energy. They include a 10-gigapixel image of the center of the Milky Way, a \"billion-pixel image\" of the Carina Nebula Complex, and the \"first-ever high-resolution, panoramic view\" of the Fornax A […]"
    }
   ]
  }
 ]
}
</input>