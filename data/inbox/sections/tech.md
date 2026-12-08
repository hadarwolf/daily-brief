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
    },
    {
     "ref": "ars_technica#14",
     "title": "Steam's canceled Next Fest leaves indie developers scrambling to survive",
     "published": "2026-12-06T12:15:42+00:00",
     "summary": "Waiting four more months isn't an option for developers “on the cusp of insolvency.\""
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת",
     "published": "2026-12-07T17:22:52+00:00",
     "summary": "אני בנאדם מאוד אסוציאטיבי מטבעו, המוח שלי קופץ כל הזמן בין עולמות לא קשורים ומחבר נקודות שבמבט ראשון אין ביניהן שום קשר. בגלל המערכונים שלי על ההייטק, אנשים נוטים להניח שזו פשוט \"יצירתיות\", אבל בעולם הקומדיה יש לזה שם ושיטה. יש סטוריטלינג, יש הקצנה אבסורדית, ויש קומדיה אובזרבטיבית (שאני מת על זה), לתפוס סיטואציות יומיומיות […] The post הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת app"
    },
    {
     "ref": "geektime#1",
     "title": "סטארטאפ ישראלי שעוד לא נחשף נמכר עכשיו ב-100 מיליון דולר",
     "published": "2026-12-07T14:00:41+00:00",
     "summary": "חברת Chainalysis, שמפתחת פלטפורמה למעקב אחרי תנועות כספים בבלוקצ'יין ומניעת הונאות, הודיעה היום (ב') על רכישת Gen Labs, סטארטאפ ישראלי שפעל עד עכשיו מתחת לרדאר, ופיתח תשתיות בלוקצ'יין לתשלומים של סוכני AI. סכום העסקה לא פורסם רשמית, אבל לפי הערכות בשוק מדובר בעסקת מניות שעשויה להגיע לשווי של כ-100 מיליון דולר. \"סוכני AI מתחילים להעביר […] The post סטארטאפ ישראלי שעוד לא נחשף נמכר עכשיו ב-100 מיליו"
    },
    {
     "ref": "geektime#2",
     "title": "האם הסטארטאפ הישראלי הזה ירוויח ממשבר ההצפנה שמפחיד את העולם?",
     "published": "2026-12-07T13:05:34+00:00",
     "summary": "האזהרות של ה-NSA, OpenAI ומערך הסייבר הלאומי השבוע הבהירו דבר אחד: שיטות ההצפנה שמגינות על האינטרנט נמצאות על זמן שאול. אבל בזמן שארגונים נכנסים לפאניקה ומנסים להבין מאיפה בכלל מתחילים לעדכן מערכות, סטארטאפ ישראלי שהוקם על ידי יזמים סדרתיים חושף גיוס של 19 מיליון דולר – ומסביר כיצד ניתן להיערך לתקופה המאתגרת הזו כבר עכשיו. […] The post האם הסטארטאפ הישראלי הזה ירוויח ממשבר ההצפנה שמפחיד את העולם? "
    },
    {
     "ref": "geektime#3",
     "title": "גיוס ענק 4 חודשים מההקמה: Kora גורמת לקרנות ולבכירי הסייבר לפתוח את הארנק",
     "published": "2026-12-07T13:00:00+00:00",
     "summary": "להרים היום דמו לא רע בכלל של אייג'נט AI לסקיוריטי לוקח כמה שעות וקצת קפה. הבעיה מתחילה כשצריך להכניס אותו לפרודקשן בארגון גדול, לחבר אותו למערכות הקיימות ולוודא שהוא לא קורס בעדכון הראשון. על הפער הזה רוצה לענות הסטארטאפ הישראלי Kora Security, שנחשף היום (ב') עם גיוס Seed של 20 מיליון דולר, ארבעה חודשים בלבד […] The post גיוס ענק 4 חודשים מההקמה: Kora גורמת לקרנות ולבכירי הסייבר לפתוח את הארנק app"
    },
    {
     "ref": "geektime#4",
     "title": "לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש?",
     "published": "2026-12-07T12:00:19+00:00",
     "summary": "מאת גיל כהן נניח שחזרתם אחרי כמה ימים לשיחה ישנה בקלוד, וכתבתם רק חמש מילים: \"תקן את הבאג שמצאנו קודם\". מבחינתכם זו בקשה קטנה, אבל כדי להבין אותה, המודל זקוק להקשר: ההודעות הקודמות, הקוד שכתבתם, הקבצים שצירפתם ואולי גם פלט של פקודות שהסוכן הריץ לאורך השיחה. קלוד אמנם שומר את היסטוריית השיחה, אבל מודל השפה […] The post לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו?",
     "published": "2026-12-07T11:17:56+00:00",
     "summary": "עונת הטיסות כבר מאחורינו וחופשת פסח נראית רחוקה מאי פעם, אולם חברת פלאפון הכריזה היום על כמה חבילות סלולר חדשות עם טוויסט שהחזיר אותנו ל-2018 ול-2022: החו\"ל כלול. לא צריך לרכוש חבילות או eSIM נפרד פלאפון השיקה הבוקר מספר חבילות סלולר יקרות יותר ופחות, וחלקן כוללות כבר חבילות גלישה ושיחות בחו\"ל במחיר החודשי שתשלמו. בואו […] The post חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו? appeared"
    },
    {
     "ref": "geektime#6",
     "title": "מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35?",
     "published": "2026-12-07T09:01:49+00:00",
     "summary": "מאת קובי אוחנה נניח שאתם מרוויחים 25 אלף שקל ברוטו בחודש. לא רע בכלל. אולי יש לכם גם תוכנית בונוסים, רכב או אופציות בחברה. החלטתם לעשות סדר בחשבון שלכם ואתם פותחים סוף סוף את דוח הפנסיה, שמגיע כל חודש במייל המשעמם ביקום. ואז אתם מגלים משהו מעניין: הקרן מחשבת את הפנסיה שלכם לפי משכורת של […] The post מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה",
     "published": "2026-12-07T07:49:48+00:00",
     "summary": "חודש דצמבר הגיע, וזה אומר שהגיע הזמן לסיכומי השנה. בין ה-Spotify Wrapped שלכם שמעיד על טעם מוזיקלי עילאי ויוצא דופן לתחרות פודקאסט השנה שתתחיל ממש בקרוב, יש גם את רשימת אפליקציות השנה של חברת Apple, שמדי שנה בוחרת את הזרקור על האפליקציות והמשחקים הכי טובים לדעתה. אז השנה אמנם אין אפליקציה או משחק ישראלי ברשימה […] The post אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה appeared f"
    },
    {
     "ref": "geektime#8",
     "title": "מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD",
     "published": "2026-12-07T07:00:49+00:00",
     "summary": "יש לא מעט שיקולים שמשפיעים על קבלת החלטות בחברה של 1.5 טריליון דולר. זה יכול להיות נתונים, החלטות של רגולטור, נתחי שוק, בעיות בשרשראות אספקה וכן, לפעמים זה גם יכול להיות פשוט אגו. בפגישת המשקיעים השנתית של טסלה הודה אילון מאסק כי שינה את לוחות הזמנים של אחת ההשקות הקריטיות ביותר של החברה – ולא […] The post מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#9",
     "title": "הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפית בעולם",
     "published": "2026-12-06T17:23:13+00:00",
     "summary": "אם השתמשתם במחשב בתחילת שנות ה-2000, יש סיכוי מצוין שהדבר הראשון שראיתם היה גבעה ירוקה, שמעליה שמיים כחולים יפהפיים עם עננים לבנים. על Bliss, התמונה הזו, שנחשבת לתמונה הנצפית ביותר בהיסטוריה, אחראי הצלם האמריקאי הוותיק צ'ארלס \"צ'אק\" או'ריר. עכשיו נודע שאו'ריר הלך לעולמו ב-17 בנובמבר בביתו בצפון קרוליינה בגיל 84, לאחר מאבק קצר במחלת הסרטן, […] The post הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפ"
    },
    {
     "ref": "geektime#10",
     "title": "\"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\"",
     "published": "2026-12-06T15:17:07+00:00",
     "summary": "בואו נודה על האמת, עד שנסיים לכתוב את השורות האלה, בטח כבר נוציא עוד פוש על מודל שטורף מחדש את הקלפים במחלקות ה-R&D,‏ Product,‏ BizTech,‏ DevOps,‏ Data Science ועוד. קצב העדכונים סביבנו רץ על סטרואידים, ומושגים כמו יעילות וזמן עבודה משתנים ב-180 מעלות. אז איך בכלל מפתחים במציאות כזאת, ומה קריטי לעשות כדי להישאר במשחק? […] The post \"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\" appeared fi"
    },
    {
     "ref": "geektime#11",
     "title": "138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\"",
     "published": "2026-12-06T14:52:06+00:00",
     "summary": "אם חשבתם שהשבוע שלכם בעבודה היה קשוח, כנראה שלא ישבתם בחקירה של חברי הקונגרס האמריקאי. במהלך סוף השבוע התפרסם התמליל הרשמי מעדותו של מנכ\"ל אנבידיה, ג'נסן הואנג, שהעיד בדלתיים סגורות בפני ועדת החוץ של בית הנבחרים (להבדיל מעדותו מול ועדת הבנקאות של הסנאט), והמספרים שם… איך נאמר… לא מחמיאים במיוחד. על פי הודעת הוועדה, במהלך […] The post 138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\" appeared first "
    },
    {
     "ref": "geektime#12",
     "title": "היזם של Oculus ו-Anduril: \"אני ציוני רדיקלי\"",
     "published": "2026-12-06T12:47:06+00:00",
     "summary": "בשבוע שעבר, הכריז רשמית נשיא Anduril, מת'יו סטקמן, על פתיחה של משרדים בתל אביב של חברת הדיפנס-טק האמריקאית המצליחה. \"אני נרגש להיות פה, לפתוח משרד בתל אביב ולהכות כאן שורשים, באחד המקומות הראשונים בעולם שפיתחו תעשיית דיפנס-טק עצמאית\", אמר סטקמן במהלך כנס דיפנס-טק שנערך באוניברסיטת תל אביב. הצעד הזה הציף שוב ריאיון שהעניק לפני כשנה […] The post היזם של Oculus ו-Anduril: \"אני ציוני רדיקלי\" appeared "
    },
    {
     "ref": "geektime#13",
     "title": "חברה ראשונה בישראל מציעה אינטרנט בהפסקות חשמל וכסף חזרה על תקלות",
     "published": "2026-12-06T10:32:57+00:00",
     "summary": "תקופת החורף הגיעה. הטמפרטורות צונחות. הרחובות מוצפים למרות שהרשות שלכם הבטיחה שטיפלה בכל הקולטנים, ורשמית מתחילה עונת הפסקות החשמל עם התשתיות המשובחות של אומת הסטארטאפ. היום (א') מכריזה חברת התקשורת הישראלית סלקום על פיצ'ר חדש ושירות מעניין שהיא משיקה עכשיו, שאמורים לטפל בדיוק בבעיות התקשורת הצפויות לכם בחורף. יש תקלה? קבלו כסף וגיבוי בואו נתחיל […] The post חברה ראשונה בישראל מציעה אינטרנט בהפסקו"
    },
    {
     "ref": "geektime#14",
     "title": "חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI",
     "published": "2026-12-06T09:37:41+00:00",
     "summary": "מאת עומר ניניו ארבעה מחשבים קומפקטיים על השולחן במשרד, כמה כבלים ביניהם – וזהו, יש לכם תשתית AI ארגונית. בלי להקים חדר שרתים, בלי לשלוח כל פיסת קוד לענן (ולשבור את הראש על אבטחה מורכבת) ובלי לחשוש מחשבונית שמנה בסוף החודש. נשמע קצת כמו פנטזיה? אז זהו, שזה בדיוק הרעיון מאחורי ה-Mac Studio Cluster. נניח […] The post חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI appeared first on גיקטיים "
    },
    {
     "ref": "geektime#15",
     "title": "יו! תראו איזו אפליקציה עושה קאמבק",
     "published": "2026-12-06T08:43:58+00:00",
     "summary": "בשנת 2014 קשה היה להתעלם מהתופעה הוויראלית שנקראה Yo. הרבה לפני הוייב-קודינג וכל האייג'נטים והקלודים שלכם, בנה המפתח הישראלי אור ארבל אפליקציית מובייל בתוך שמונה שעות בלבד (זמן שיא אז לבניית אפליקציה) שכל מה שהיא עשתה היה לשלוח התראת \"Yo\" לטלפון אחר. ארבל בנה את האפליקציה לבקשת משה חוגג, שהיה אז הבוס שלו ומנכ\"ל חברת […] The post יו! תראו איזו אפליקציה עושה קאמבק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#16",
     "title": "יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-OpenAI מתריעות ביחד שגילו חולשות קריטיות",
     "published": "2026-12-06T07:56:35+00:00",
     "summary": "בשבוע שעבר התפרסמה הודעה משותפת חריגה מאוד, כאשר אנת'רופיק חברה לגוגל, OpenAI, אפל, Cloudflare, אמזון, מיקרוסופט ואורקל, כדי להזהיר את העולם כולו מפני סכנה הנמצאת בדרכה אלינו. עם זאת, ההצהרה הזאת הייתה מאוד מעורפלת. כעת, OpenAI ואנת'רופיק יוצאות בהצהרה משותפת נוספת – חריגה שוב – עם קצת יותר מידע, ובישראל כבר מתחילים להיערך למשבר שעומד […] The post יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-O"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets",
     "published": "2026-12-07T21:20:41+00:00",
     "summary": "Article URL: https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/ Comments URL: https://news.ycombinator.com/item?id=50800830 Points: 179 # Comments: 52"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Unprivileged users can hijack TCP ports on Linux kernels since 4.11",
     "published": "2026-12-07T21:06:26+00:00",
     "summary": "https://agus.red/writeups/tcp-port-hijack/ Comments URL: https://news.ycombinator.com/item?id=50800677 Points: 428 # Comments: 101"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Cohere Transcribe 2: Open-Weight Speech Recognition",
     "published": "2026-12-07T19:49:54+00:00",
     "summary": "Article URL: https://cohere.com/blog/transcribe-2 Comments URL: https://news.ycombinator.com/item?id=50799662 Points: 276 # Comments: 94"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Show HN: I found a dead Microsoft URL on a $3 shirt and registered it",
     "published": "2026-12-07T19:11:24+00:00",
     "summary": "Article URL: https://defyallchallenges.com/ Comments URL: https://news.ycombinator.com/item?id=50799160 Points: 177 # Comments: 41"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Thank You HN: Six Years of Mathematics",
     "published": "2026-12-07T18:46:09+00:00",
     "summary": "Six years ago, the HN comment https://news.ycombinator.com/item?id=22407624 inspired me to sign up for a mathematics module at the Open University, Milton Keynes, United Kingdom. I had a full-time job and had been away from formal education for 15 years. I took up the study of mathematics as a hobby, without any particular plans to complete a degree. One module led to another and earlier this year"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Ask HN: Is Learning a Waste of Time?",
     "published": "2026-12-07T17:37:36+00:00",
     "summary": "I spent the last 3 years or so and ~3.1k hours building a time tracker that I always wished existed. I was proud of a small design for the timer I had put into the app, so I shared it on Reddit. Soon after, even though I had only really asked for feedback on the timer design, someone came into the thread and scoffed at the app taking me a few years to make, claiming they could \"clone it with AI\" i"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "They are vibecoding in the field",
     "published": "2026-12-07T17:00:54+00:00",
     "summary": "Article URL: https://fig.blue/posts/they-are-vibecoding-in-the-field/ Comments URL: https://news.ycombinator.com/item?id=50797510 Points: 471 # Comments: 269"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "GitHub needs collective moderation primitives",
     "published": "2026-12-07T16:54:26+00:00",
     "summary": "Article URL: https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives Comments URL: https://news.ycombinator.com/item?id=50797440 Points: 184 # Comments: 96"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Small acts of kindness matter more than you think (2023)",
     "published": "2026-12-07T16:44:34+00:00",
     "summary": "Article URL: https://www.vox.com/even-better/23670005/small-acts-kindness-matter-liking-gap Comments URL: https://news.ycombinator.com/item?id=50797321 Points: 298 # Comments: 182"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Ask HN: Is AI \"Skill\" Irrelevant?",
     "published": "2026-12-07T15:39:06+00:00",
     "summary": "Last month at work we had some sharing sessions where people talked about their AI workflows for different purposes. And I am increasingly of the opinion that AI skill is irrelevant, or doesn't really even exist. I think the user's domain knowledge and the model's ability almost fully determine the quality of the work. With the caveat of it being possible to be totally incompetent with AI tools (f"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Lawmakers Probe Data Security at ID Verification Firms",
     "published": "2026-12-07T15:19:41+00:00",
     "summary": "Article URL: https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/ Comments URL: https://news.ycombinator.com/item?id=50796259 Points: 184 # Comments: 67"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "P-256, Workhorse Elliptic Curve, Dies at 29",
     "published": "2026-12-07T13:02:00+00:00",
     "summary": "Article URL: https://www.int08h.com/post/p-256-obituary/ Comments URL: https://news.ycombinator.com/item?id=50794739 Points: 401 # Comments: 149"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Tesla and SpaceX end talks over merger",
     "published": "2026-12-07T12:12:10+00:00",
     "summary": "https://apnews.com/article/tesla-spacex-elon-musk-merger-ma-... https://www.wsj.com/livecoverage/stock-market-today-dow-sp-5... Comments URL: https://news.ycombinator.com/item?id=50794287 Points: 322 # Comments: 531"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Critical Vulnerability Chain in TeamViewer Clients",
     "published": "2026-12-07T11:35:17+00:00",
     "summary": "Article URL: https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/ Comments URL: https://news.ycombinator.com/item?id=50793983 Points: 528 # Comments: 143"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "No Internet, No Problem: LoRa for an Off-Grid Alpine Hut",
     "published": "2026-12-07T10:46:20+00:00",
     "summary": "Article URL: https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/ Comments URL: https://news.ycombinator.com/item?id=50793627 Points: 516 # Comments: 169"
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
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "AI’s cryptography scare exposed a communication problem that isn’t going away",
     "published": "2026-12-07T18:28:21+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Cryptography—which hides sensitive data like bank information and state secrets behind exceedingly difficult math—is something you rarely hear about when it’s working properly. But last week, it seemed to be all anyone…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: OpenAI’s chief scientist has an AI slowdown plan",
     "published": "2026-12-07T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. OpenAI’s chief scientist: “We must establish a stopping point” —Will Douglas Heaven Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he…"
    },
    {
     "ref": "mit_tech_review#2",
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
    },
    {
     "ref": "simon_willison#8",
     "title": "Quoting Lawrence Lessig",
     "published": "2026-12-05T06:14:18+00:00",
     "summary": "The point is that we live in a society where all sorts of important people constantly use others to do their writing and speaking and preparation for speaking. All of us have adapted to that reality by ignoring the fact that the writing is not done exclusively by the person said to have written the work. All of us understand these important people have other people working for them. So why don’t o"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Lego is beginning to ship 3D-printed parts, like this working clock gearbox",
     "published": "2026-12-08T00:40:03+00:00",
     "summary": "The Lego Smart Brick might not be the true technological marvel that The Lego Group's rolling out this year. The company's beginning to produce new Lego bricks that contain tiny working mechanisms - by 3D-printing them out of plastic reportedly fused together with lasers! Today it revealed the third 3D-printed element it's ever shipped at […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Confirmed: Acer and Best Buy’s $1,300 gaming handheld price was too good to be true",
     "published": "2026-12-07T23:51:17+00:00",
     "summary": "Were you excited by the possibility of getting today's best handheld gaming processor for $1,300 from Acer, instead of the $1,800 you'd pay for an Intel G3 Extreme-equipped MSI? I'm afraid that's not in the cards - turns out only Acer's first shipment of the Acer Predator Atlas 8, which sold out basically instantly, was […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Here are the first photos from NASA’s new Roman Space Telescope",
     "published": "2026-12-07T23:46:01+00:00",
     "summary": "NASA released the first seven images from the Nancy Grace Roman Space Telescope that launched in August to study exoplanets, dark matter, and dark energy. They include a 10-gigapixel image of the center of the Milky Way, a \"billion-pixel image\" of the Carina Nebula Complex, and the \"first-ever high-resolution, panoramic view\" of the Fornax A […]"
    },
    {
     "ref": "the_verge#3",
     "title": "The Verge’s 2026 fitness and wellness gift guide",
     "published": "2026-12-07T22:04:32+00:00",
     "summary": "We could all use a hand when it comes to being more mindful about our health and fitness. The holidays provide plenty of reasons to focus on wellness in body and mind, and a good gift can be just the thing to spur a new hobby or support healthy habits. With that in mind, we're […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The Verge’s favorite holiday gifts that cost $50 or less",
     "published": "2026-12-07T21:27:55+00:00",
     "summary": "You've got $50 to spend on a friend or loved one this shopping season, and you're not sure what to spend it on. First off, that's actually really generous of you. While this price tier can sometimes be challenging to shop for - caught between affordable accessories and big-ticket items - there's plenty of gold […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The Fitbit Edge will now automatically turn off its screen when you’re asleep",
     "published": "2026-12-07T21:06:34+00:00",
     "summary": "The Fitbit Edge will now turn off its display when it detects you're asleep, disabling calls, notifications, and its tilt-to-wake feature automatically. \"Auto bedtime mode\" first appeared with the Pixel Watch 3 and will allow you to doze off without creating a dedicated sleep schedule or adjusting any settings. This feature is rolling out as […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Amazon’s Echo Time is back down to its Black Friday price",
     "published": "2026-12-07T20:22:14+00:00",
     "summary": "Amazon has brought back many Black Friday deals on its Echo smart speakers and displays, taking up to 59 percent off the Echo Spot smart alarm clock, the latest Echo Show 8, and other Alexa-enabled devices. One of the most notable discounts is on the new Echo Time, which is once again down to its […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Kindle books are getting author commentaries",
     "published": "2026-12-07T19:58:19+00:00",
     "summary": "Amazon's new Author Notes feature shows comments from the author in your Kindle books, like their favorite quotes or their inspiration for a scene. A few books that have the notes already include Verity by Colleen Hoover, The Silent Patient by Alex Michaelides, The Alchemist by Paulo Coelho, and The Seven Husbands of Evelyn Hugo […]"
    },
    {
     "ref": "the_verge#8",
     "title": "The PlayStation 5 is back in stock",
     "published": "2026-12-07T19:04:46+00:00",
     "summary": "The monumental release of GTA VI has diminished the supply of consoles available at MSRP. Plenty of stores are happy to sell you one for hundreds more than they should cost. The digital edition console was back in stock at Sony's PS Direct site for $599.99, its current MSRP, but it's currently out of stock. […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Analogue’s gorgeous DAC finally puts Game Boy on your CRT",
     "published": "2026-12-07T18:27:31+00:00",
     "summary": "Analogue is typically known for bringing old video games to the modern era, giving you an incredible HDMI signal to play, say, Nintendo 64 on your 4K OLED TV. But it also has one little-known product that kinda sorta works the opposite way: the Analogue DAC. The company's rereleasing it on December 9th for $90, […]"
    }
   ]
  }
 ]
}
</input>