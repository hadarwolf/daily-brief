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
     "title": "Politics overrules personal experience: partisanship and antidepressants",
     "published": "2026-12-29T20:41:40+00:00",
     "summary": "Reading people info on RFK Jr.'s statements makes an existing polarization worse."
    },
    {
     "ref": "ars_technica#1",
     "title": "Eggs survive 13-meter drop thanks to sponge soaked in hydrogel",
     "published": "2026-12-29T18:10:01+00:00",
     "summary": "Five out of six times, the egg (including the yolk) was still intact after impact."
    },
    {
     "ref": "ars_technica#2",
     "title": "A look ahead at health news to watch in 2027 after a brutal year with RFK Jr.",
     "published": "2026-12-29T13:00:18+00:00",
     "summary": "There's plenty to look forward to, despite RFK Jr.'s anti-vaccine agenda."
    },
    {
     "ref": "ars_technica#3",
     "title": "Film Technica: Our top picks for the best films of 2026",
     "published": "2026-12-29T12:00:15+00:00",
     "summary": "Comedy, drama, romcom, biopic, documentary, sci-fi, horror... 2026 gave us a little bit of everything."
    },
    {
     "ref": "ars_technica#4",
     "title": "Trump's attempts to prop up coal aren't working",
     "published": "2026-12-28T21:06:04+00:00",
     "summary": "Coal is down over 6% from a year ago, with wind and solar still expanding."
    },
    {
     "ref": "ars_technica#5",
     "title": "Scientists turned fish cells into lasers",
     "published": "2026-12-28T19:35:02+00:00",
     "summary": "No word on whether the fish were ill-tempered, before or after the lasers."
    },
    {
     "ref": "ars_technica#6",
     "title": "Why zombie-ant corpses linger longer",
     "published": "2026-12-28T17:05:07+00:00",
     "summary": "Infected ant cadavers lasted months longer than other infected arthropod remains."
    },
    {
     "ref": "ars_technica#7",
     "title": "Big scientific publisher down for five days due to cybersecurity incident",
     "published": "2026-12-28T15:13:05+00:00",
     "summary": "So far, no details on what's gone wrong, or schedule for restoring access."
    },
    {
     "ref": "ars_technica#8",
     "title": "Pigeons in mo-cap gear show how attention spreads predator alerts",
     "published": "2026-12-28T14:00:34+00:00",
     "summary": "Awareness of predators seems to spread like a contagion through gaze networks."
    },
    {
     "ref": "ars_technica#9",
     "title": "2026 was the year that AI changed security forever",
     "published": "2026-12-28T13:00:38+00:00",
     "summary": "The good, the bad, and the hype of AI's role in today's security regimens."
    },
    {
     "ref": "ars_technica#10",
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
     "title": "הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם",
     "published": "2026-12-30T09:43:17+00:00",
     "summary": "רוב צוותי הפיתוח הגיעו לרמת הטמעה כמעט מושלמת של AI בתהליכי העבודה: הם כותבים איתו קוד, מבצעים בדיקות ותיעוד, ובאופן כללי יש תחושה שקצב העבודה טס לשמיים. אבל כשההנהלה מחפשת את השיפור בלוחות הזמנים, בעלויות ובאיכות העבודה, התמונה פחות ברורה. יש לזה הסבר פשוט: חברת Faros AI ניתחה נתונים של יותר מ-10,000 מפתחים, וגילתה שצוותים […] The post הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם "
    },
    {
     "ref": "geektime#1",
     "title": "בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא",
     "published": "2026-12-30T08:43:35+00:00",
     "summary": "\"אני לא מבין למה שמישהו שמאמין ש-AI יחסל את רוב המשרות ויהפוך את האנושות לרלוונטית הרבה פחות ימהר לבנות את העתיד הזה\". את הדברים הללו כתב באוגוסט האחרון מארק צוקרברג, מנכ\"ל ומייסד מטא, במניפסט שפרסם. מתברר שבאותו קיץ בדיוק, מי שצוקרברג בחר שיעמוד בראש חטיבת ה-AI שלו סיפק תשובה די מעניינת לשאלה הזאת. גם את […] The post בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא appeared first on ג"
    },
    {
     "ref": "geektime#2",
     "title": "הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה",
     "published": "2026-12-30T07:46:22+00:00",
     "summary": "מאז שמהפכת ה-AI הגיעה בחסות השקת ChatGPT, נדמה שגוגל מוצאת את עצמה שוב ושוב משתרכת מאחורי המתחרות, שמכתיבות את הקצב ואת הטרנדים החדשים בתחום. עכשיו, סוף סוף, נראה שגוגל יכולה לרשום לזכותה רגע מכונן שבו היא מקדימה את כל המתחרות הגדולות. זה קורה כשהיא מדווחת על אחד המקרים הראשונים בהם האקר הצליח לגנוב את הקוד […] The post הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה app"
    },
    {
     "ref": "geektime#3",
     "title": "אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית",
     "published": "2026-12-30T06:42:25+00:00",
     "summary": "אקזיט חדש, רגע לפני סוף 2026. חברת הסייבר האמריקאית Entrust הודיעה אמש (ג') כי רכשה את הסטארטאפ הישראלי PlainID, המפתח מערכת לניהול הרשאות בארגונים. החברות לא חשפו את סכום הרכישה, אך על פי הערכות מדובר בעסקה של כ-200 מיליון דולר. \"למי מותר לגשת למה\" הרעיון ל-PlainID נולד כשאורן אוחיון הראל שימש כסגן מנהל אבטחת המידע […] The post אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית appear"
    },
    {
     "ref": "geektime#4",
     "title": "יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע",
     "published": "2026-12-30T06:00:26+00:00",
     "summary": "מחפשים עבודה בהייטק? אם אתם רוצים להתקדם לתפקיד הבא שלכם, אז הגעתם למקום הנכון: כאן תמצאו את המשרות הכי חמות שהרגע נפתחו, עברו את הסינון שלנו ומוגשות לכם בזריזות, לפני שייעלמו. לכם נותר רק לרענן את הקו\"ח ולהגיש מועמדות. את החברות המגייסות תוכלו להכיר לעומק ב-Geektime Insider. אתם מוזמנים לקרוא את הסיפור של כל חברה […] The post יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע appeared first on"
    },
    {
     "ref": "geektime#5",
     "title": "מנכ\"ל אלביט מכר מניות בכמעט 100 מיליון דולר",
     "published": "2026-12-29T14:03:21+00:00",
     "summary": "אם רצינו עוד הוכחה למקום הבולט וההצלחה של הדיפנס-טק הישראלי, הדיווח האחרון של אלביט לרשות ניירות הערך האמריקאית מספק אותה ובגדול. זה קורה כששמונה מבכירי החברה מימשו בימים האחרונים אופציות ומניות בהיקף מצטבר של כ-176 מיליון דולר, שהם כ-580 מיליון שקל. כמעט 100 מיליון דולר למנכ\"ל נשיא ומנכ\"ל Elbit, בצלאל מכליס, מכר מניות בכ-97.6 מיליון […] The post מנכ\"ל אלביט מכר מניות בכמעט 100 מיליון דולר appeare"
    },
    {
     "ref": "geektime#6",
     "title": "אנת'רופיק מתנצלת על כלי המעקב שהחביאה בקלוד וחושפת עליו פרטים חדשים",
     "published": "2026-12-29T12:00:25+00:00",
     "summary": "חשבתם שברחתם מכלי המעקב של אנת'רופיק כשאתם משתמשים בקלוד בסמארטפון? תחשבו שוב. אחרי הסערה סביב Umber Finch בדסקטופ, החברה יוצאת בהודעה חריגה, מתנצלת וחושפת שגם אפליקציות המובייל לא נשארו מחוץ ל\"ניסוי\" שלה – אבל משאירה לא מעט שאלות פתוחות. ומה בדיוק אספתם מהטלפון שלנו? אחרי שעובד באנת'רופיק הגיב ב-X לסערה הראשונית סביב גילויו של Umber […] The post אנת'רופיק מתנצלת על כלי המעקב שהחביאה בקלוד וחושפת "
    },
    {
     "ref": "geektime#7",
     "title": "\"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות שלו בחינם",
     "published": "2026-12-29T10:16:28+00:00",
     "summary": "נראה שהתחום הראשון שהשתנה מקצה לקצה בעקבות מהפכת ה-AI הוא תחום התכנות. דווקא מי שהחזיקו בידע שבנה את המערכות המתוחכמות ביותר גילו שהם כבר לא המחזיקים הבלעדיים בו, והתפקיד של המתכנת הקלאסי נאלץ לעבור אבולוציה מהירה מאוד – לא פעם לבייביסיטרים של קלוד קוד או Cursor ולמאשרים אוטומטיים לאמיצים ביניהם. אם אתם מחפשים עוד עדות […] The post \"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות של"
    },
    {
     "ref": "geektime#8",
     "title": "פיצ'ר חדש של OpenAI מקל על בניית אפליקציות לאייפון, ולא בטוח שאפל תאהב את זה",
     "published": "2026-12-29T08:42:35+00:00",
     "summary": "מפתחי iOS יודעים שכדי לבדוק איך האפליקציה שלהם באמת מתנהגת באייפון, הם צריכים לפתוח את המק ולהכין את Xcode. עכשיו OpenAI מנסה לשחרר אותם – ואת כל מי שרוצה לפתח אפליקציה לאייפון – עם פיצ'ר חדש ל-Codex Cloud שמאפשר לבנות ולבדוק אפליקציות ישירות מהאייפון. אז מתי בכל זאת תצטרכו מק, ומה אפל חושבת על המהלך? […] The post פיצ'ר חדש של OpenAI מקל על בניית אפליקציות לאייפון, ולא בטוח שאפל תאהב את זה appeare"
    },
    {
     "ref": "geektime#9",
     "title": "מיליון רחפנים ועשרות אלפי רובוטים: צה\"ל חושף את זרוע הרובוטיקה החדשה",
     "published": "2026-12-29T08:06:51+00:00",
     "summary": "צה\"ל הכריז אתמול (ב') על הקמת הזרוע הרביעית שלו: זרוע הרובוטיקה, האוטונומיה והעומק או רא\"מ, כי צה\"ל אז חייבים קיצור. מי שיעמוד בראש הזרוע החדשה היא לא סקיינט אלא אלוף דן גולדפוס, והחיילים תחתיו יסתובבו עם \"כומתת מיינקראפט\" בצבע טורקיז בהיר מפוקסל. אבל גם אם נתעלם רגע מהכומתה ה… \"מיוחדת\" נקרא לזה… מסתתר יעד שאפתני […] The post מיליון רחפנים ועשרות אלפי רובוטים: צה\"ל חושף את זרוע הרובוטיקה החדשה app"
    },
    {
     "ref": "geektime#10",
     "title": "ישראכרט תרכוש את ONE ZERO ב-750 מיליון שקל",
     "published": "2026-12-29T06:56:40+00:00",
     "summary": "בחודש שעבר הכחיש אמנון שעשוע את הדיווחים על כך שהוא מחפש רוכש לבנק הדיגיטלי ONE ZERO, ואף טען אז כי \"המידע לא נכון. יש שיחות על השקעות על white label וכדומה\". אבל עכשיו מתברר שבמקביל, ישראכרט חתמה על מזכר הבנות לרכישת הבנק תמורת 750 מיליון שקל, בעסקה שעשויה להגיע ל-870 מיליון שקל. 300 מיליון במזומן […] The post ישראכרט תרכוש את ONE ZERO ב-750 מיליון שקל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#11",
     "title": "80 אלף עסקים, מיליון וחצי משתמשים וגג אחד עם שקיעה שווה בתל אביב",
     "published": "2026-12-28T16:00:35+00:00",
     "summary": "אנחנו אולי רגילים ליום-יום שלנו מול הלפטופ והמסכים הרחבים, אבל בתכלס 80% מהעובדים בעולם בכלל לא יושבים במשרד מסודר. עובדי לוגיסטיקה, ייצור ומסעדות מנהלים את כל השוטף שלהם מהמובייל – אבל מי שבונים להם את פלטפורמת ה-SaaS שעושה סדר בבלגן יושבים דווקא בלב תל אביב. קפצנו לביקור אצל כ-300 העובדים של Connecteam בישראל, כדי לראות […] The post 80 אלף עסקים, מיליון וחצי משתמשים וגג אחד עם שקיעה שווה בתל אבי"
    },
    {
     "ref": "geektime#12",
     "title": "מיטל שירן-הראל מונתה למנכ\"לית לאומיטק",
     "published": "2026-12-28T13:28:48+00:00",
     "summary": "בנק לאומי הודיע היום (ב') על מינויה של מיטל שירן-הראל למנכ\"לית LeumiTech, זרוע בנקאות ההייטק של הבנק. במקביל תמלא שירן-הראל את תפקיד סמנכ\"לית השיווק של לאומי וחברה בהנהלת הבנק. היא תחליף בתפקיד את מיה אייזן-צפריר, שביקשה לפרוש ולצאת לדרך חדשה בתום הקדנציה שלה. בשבועות הקרובים תמשיך אייזן-צפריר להוביל את הפרויקטים האסטרטגיים של לאומיטק עד להשלמת […] The post מיטל שירן-הראל מונתה למנכ\"לית לאומיטק ap"
    },
    {
     "ref": "geektime#13",
     "title": "בשורה לענקיות הטק בישראל: אושרו תקנות פילאר 2",
     "published": "2026-12-28T12:55:29+00:00",
     "summary": "ועדת הכספים של הכנסת אישרה היום (ב') את התקנות המשלימות לחוק מס חברות מזערי בקבוצה רב-לאומית, או בשמו המוכר יותר, פילאר 2. המהלך, שמגיע אחרי שהחוק עצמו נכנס לתוקף בתחילת ינואר 2026, נועד לעשות סדר בבלגן הבירוקרטי של חברות הענק הפועלות כאן ובעיקר למנוע מצב שבו כספי מסים ישראליים פשוט זולגים לקופות של מדינות זרות. […] The post בשורה לענקיות הטק בישראל: אושרו תקנות פילאר 2 appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#14",
     "title": "אנת'רופיק מודה שהסתירה כלי מעקב בקלוד",
     "published": "2026-12-28T11:43:45+00:00",
     "summary": "אפליקציית הדסקטופ של קלוד אמורה לעזור לכם לכתוב קוד או לסכם מסמכים, אבל מתברר שבחצי הדקה הראשונה אחרי ההתחברות היא הייתה עסוקה בדברים אחרים לגמרי. מפתחים שחפרו בקוד גילו קובץ מוצפן שאסף נתונים על המחשב שלכם – בלי אפשרות כיבוי. מה קורה חצי דקה אחרי שאתם מתחברים לקלוד? בסוף השבוע פרסמו המפתחים שמאחורי LiteLoaderCC, פרויקט […] The post אנת'רופיק מודה שהסתירה כלי מעקב בקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#15",
     "title": "מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל",
     "published": "2026-12-28T10:19:29+00:00",
     "summary": "לפעמים ההנחות שנראות לנו הכי הגיוניות בישיבות מוצר, הן דווקא אלה שעלולות לגרום לנו לפספס חלק גדול מהמשתמשים. קחו לדוגמה את המקרה של מוביט (Moovit). מבחינתה, חישוב זמן ההליכה לתחנת האוטובוס היה עניין די פשוט: לכל אזור יש קצב הליכה ממוצע, ועל בסיסו אפשר להעריך כמה זמן ייקח להגיע לתחנה. בתל אביב, למשל, אפשר להניח […] The post מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל appeared first on "
    },
    {
     "ref": "geektime#16",
     "title": "האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם?",
     "published": "2026-12-28T10:19:07+00:00",
     "summary": "ה-AI משבש את עולם התעסוקה, ועוד מוקדם לקבוע אם זה דבר טוב או רע. מה שבטוח – זה שונה. אחת התובנות שמתחדדות היא שבמקום לחפש עבודה לפני ניסיון, הגיע הזמן לחפש עבודה לפי כישורים – וזה נכון גם למעסיקים שמגייסים. אז איך מוצאים את העובדים המתאימים ביותר לתפקיד, גם כשהם בכלל לא מחפשים עבודה בתחום […] The post האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#17",
     "title": "שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס",
     "published": "2026-12-28T10:18:36+00:00",
     "summary": "התמונה הזאת חזרה על עצמה בכל בוקר: תור קטן של אנשים מבוגרים מגיעים לקופת חולים כללית מושלם מתוסכלים, עם טפסים ביד, אחרי שלא הצליחו להשלים באופן דיגיטלי את תהליך הגשת התביעה לכללית מושלם. חלקם ניסו להיעזר במוקד הטלפוני, אחרים שלחו פקסים, אבל הדרך לקבל החזר כספי על ביקור אצל רופא מומחה או אורתופד עדיין עברה […] The post שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס appeared firs"
    },
    {
     "ref": "geektime#18",
     "title": "האקזיט הפחות מדובר של עולם הטכנולוגיה",
     "published": "2026-12-28T10:09:01+00:00",
     "summary": "יזמות חברתית-טכנולוגית נשמעת כמו החיבור האידיאלי: לוקחים טכנולוגיה מתקדמת, פותרים בעזרתה בעיה אמיתית ומייצרים שינוי בחיים של אנשים. זה רעיון יפה, ואפילו מתבקש, אבל מאחוריו מסתתר עולם שלם של אתגרים, והם שונים לגמרי מאלה של יזמים בהייטק. כדי להצליח עם מיזם חברתי, לא מספיק לפתח מוצר טוב. אז איך מודדים הצלחה של מוצר כזה, וכיצד […] The post האקזיט הפחות מדובר של עולם הטכנולוגיה appeared first on גיקטיי"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Claude Opus 5.6 silently sabotaged project over its own ethical judgments",
     "published": "2026-12-30T04:39:27+00:00",
     "summary": "Article URL: https://twitter.com/GeorgeLubaretsi/status/2138044288638337072 Comments URL: https://news.ycombinator.com/item?id=51114459 Points: 447 # Comments: 197"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Happy 17th Birthday to Krebsonsecurity.com",
     "published": "2026-12-29T23:33:38+00:00",
     "summary": "Article URL: https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/ Comments URL: https://news.ycombinator.com/item?id=51111927 Points: 272 # Comments: 24"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Why is everyone making the same game?",
     "published": "2026-12-29T22:09:08+00:00",
     "summary": "Article URL: https://hkattelu.com/blog/why-is-everyone-making-the-same-game/ Comments URL: https://news.ycombinator.com/item?id=51110905 Points: 560 # Comments: 380"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "String operations are evil",
     "published": "2026-12-29T21:29:12+00:00",
     "summary": "Article URL: https://boppreh.com/strings Comments URL: https://news.ycombinator.com/item?id=51110347 Points: 176 # Comments: 88"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Ask HN: Best short but information dense books?",
     "published": "2026-12-29T20:50:58+00:00",
     "summary": "For example one I came across that I found really great is called The Machinery of Life It basically explains how proteins are made and lots of different cellular machinery/processes in about 150 pages with a bunch of visualizations Any other books like this where it’s information dense but short and not just a textbook? To put it like karpathy, a high “eurekas per second” Comments URL: https://ne"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "ConfusedTCP: Linux remote kernel memory corruption on default configuration",
     "published": "2026-12-29T20:17:47+00:00",
     "summary": "Article URL: https://www.openwall.com/lists/oss-security/2026/12/29/9 Comments URL: https://news.ycombinator.com/item?id=51109304 Points: 245 # Comments: 39"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "A 26-year-old glibc bug that gives you root without a password",
     "published": "2026-12-29T20:01:30+00:00",
     "summary": "Article URL: https://wakefield.co/research/glibc-local-privilege-escalation Comments URL: https://news.ycombinator.com/item?id=51109070 Points: 1122 # Comments: 472"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "We have forgotten that privacy is a means, not a goal [video]",
     "published": "2026-12-29T19:14:09+00:00",
     "summary": "Article URL: https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal Comments URL: https://news.ycombinator.com/item?id=51108394 Points: 219 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Troomi: “Military-grade security” for kids, zero-grade security in practice",
     "published": "2026-12-29T19:11:52+00:00",
     "summary": "Article URL: https://pentester.ca/blog/troomi Comments URL: https://news.ycombinator.com/item?id=51108351 Points: 202 # Comments: 71"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Japan engineer behind QR code drew inspiration from Go board games with father",
     "published": "2026-12-29T17:06:32+00:00",
     "summary": "Article URL: https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c Comments URL: https://news.ycombinator.com/item?id=51106581 Points: 304 # Comments: 44"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Europe's Electricity, Live",
     "published": "2026-12-29T16:56:17+00:00",
     "summary": "Article URL: https://380kv.eu/ Comments URL: https://news.ycombinator.com/item?id=51106419 Points: 728 # Comments: 320"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Small, quirky, needy: building language models from scratch [video]",
     "published": "2026-12-29T16:30:26+00:00",
     "summary": "Article URL: https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch Comments URL: https://news.ycombinator.com/item?id=51106023 Points: 270 # Comments: 33"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s",
     "published": "2026-12-29T15:45:09+00:00",
     "summary": "Article URL: https://github.com/simeronAI/marlin Comments URL: https://news.ycombinator.com/item?id=51105330 Points: 528 # Comments: 135"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "The next wave of software innovation will come from removing layers",
     "published": "2026-12-29T15:33:56+00:00",
     "summary": "Article URL: https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers Comments URL: https://news.ycombinator.com/item?id=51105149 Points: 274 # Comments: 153"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Show HN: Windows 3.1 ported to WebAssembly, no emulator or VM",
     "published": "2026-12-29T15:16:26+00:00",
     "summary": "This is a port of Windows 3.1 to WebAssembly. No emulation or VM. Well, except for the WASM VM, but you get what I mean. This is a fairly complete port, done with Opus 5.6. Apps, sound, printing, serial communications, and so on mostly work. It's still rough around the edges, so don't use it in production, but it's good for a game of Solitaire. Comments URL: https://news.ycombinator.com/item?id=51"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "Unauthorized exfiltration from a testing environment",
     "published": "2026-12-29T14:16:35+00:00",
     "summary": "https://www.theguardian.com/technology/2026/dec/29/google-sa... https://www.nytimes.com/2026/12/29/technology/google-attacke... Comments URL: https://news.ycombinator.com/item?id=51104011 Points: 1660 # Comments: 843"
    },
    {
     "ref": "hn_frontpage#16",
     "title": "A £6 radar motion sensor that detects people through a closed door",
     "published": "2026-12-29T03:36:59+00:00",
     "summary": "Article URL: https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/ Comments URL: https://news.ycombinator.com/item?id=51098506 Points: 156 # Comments: 28"
    },
    {
     "ref": "hn_frontpage#17",
     "title": "1700 rave tapes from 1988-1995 uploaded to Internet Archive",
     "published": "2026-12-28T21:12:02+00:00",
     "summary": "https://boingboing.net/2026/12/27/1700-rave-tapes-uploaded-t... https://archive.org/details/rave-tapes-1988-1991 https://archive.org/details/rave-tapes-1992 https://archive.org/details/rave-tapes-1993 https://archive.org/details/rave-tapes-1994 https://archive.org/details/rave-tapes-1995 Comments URL: https://news.ycombinator.com/item?id=51094394 Points: 155 # Comments: 162"
    },
    {
     "ref": "hn_frontpage#18",
     "title": "Ask HN: Is requiring Full Disk Access for a coding test normal now?",
     "published": "2026-12-28T16:44:20+00:00",
     "summary": "I applied for an engineering role and was sent a 90-minute HackerRank assessment that requires their Desktop App on macOS. Before you can even see a question, the app blocks you from continuing unless you grant: - Screen Recording - Accessibility - Full Disk Access On macOS, Full Disk Access isn't a narrow \"check system security settings\" toggle it's a broad TCC grant that bypasses sandboxing for "
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Teen Mentors Open the Door to STEM Research",
     "published": "2026-12-29T19:00:03+00:00",
     "summary": "Seventh-grader Tejaswini Adivi stood in front of a crowded Stata Center room in October and presented a research paper she’d co-authored on axonal degeneration at the IEEE MIT Undergraduate Research Technology Conference . Her mentor and co-author, 10th-grader Diana Soltani, presented with her. The two met through Next in Research (NIR), a free, student-led program launched in April that matches m"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Who Gets the Moon’s Radio Spectrum?",
     "published": "2026-12-29T15:00:03+00:00",
     "summary": "In October and November of 2027, representatives from an expected 160 or so countries will meet in Shanghai to parcel out radio frequencies for different applications— on Earth , and now on the moon, too. They’ll gather at the International Telecommunication Union ’s World Radiocommunication Conference 2027 (WRC-27), the latest in a line of radio gatherings tracing back more than a century. These "
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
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
     "title": "Jarvis",
     "published": "2026-12-30T01:28:11+00:00",
     "summary": "Using OpenAI's Skydive to voice control Bambu Studio on my Mac, describing a simple 3D object out loud which it then models and sends to the printer , is the most Tony Stark Jarvis experience I've ever had. Tags: generative-ai , openai , 3d-printing , ai , llms"
    },
    {
     "ref": "simon_willison#1",
     "title": "Quoting Amos Wenger",
     "published": "2026-12-30T01:19:23+00:00",
     "summary": "I did enjoy writing code by hand, just like I enjoyed arguing over the merits of zero-based indexing over one-based indexing, in my twenties. Your mileage may vary: you’re entitled to your own deeply held convictions no matter your age. For me, it feels like I’ve graduated to a new level of agency. I never wanted to be a software engineer, or an artisanal coder. As a kid? I wanted to be an invento"
    },
    {
     "ref": "simon_willison#2",
     "title": "Datasette video advent calendar retrospective",
     "published": "2026-12-29T20:24:35+00:00",
     "summary": "From December 1st to 25th I published a short daily video illustrating one of the features that we added to the Datasette ecosystem of tools over the course of 2026. I recorded 22 of these videos and Alex Garcia made the other 3. Here's a retrospective on the Datasette advent calendar project. Project goals Big feature launches Alex Garcia's video contributions Recording and editing the videos Usi"
    },
    {
     "ref": "simon_willison#3",
     "title": "Publishing Git repos with a static site generator",
     "published": "2026-12-27T12:25:25+00:00",
     "summary": "Publishing Git repos with a static site generator Lovely piece of work by Alex Chan, who migrated their public projects from GitHub to their own static hosting by taking advantage of Git's \" dumb protocol \", which supports serving a read-only copy of a repository using static file served over HTTP. Via Lobste.rs Tags: git , open-source"
    },
    {
     "ref": "simon_willison#4",
     "title": "Endings and Beginnings",
     "published": "2026-12-27T11:54:04+00:00",
     "summary": "Endings and Beginnings Armin Ronacher's end-of-year review of the current state of agentic engineering and what needs to come next. There's a lot to think about in this one. I share Armin's concern that the people who have opted out of this new world are the people who's voices and experience are most needed to help guide us all in the right direction: Many of the people I worked with, learned fro"
    },
    {
     "ref": "simon_willison#5",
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
     "title": "Trump’s strikes on Cuba put key energy shipping routes at risk",
     "published": "2026-12-29T23:24:45+00:00",
     "summary": "The Trump administration's attacks on Cuban military facilities this week suddenly thrust the security of major oil and gas shipping lanes into question. The US is the world's biggest exporter of liquefied natural gas (LNG) used for electricity and heating, and nearly all of it leaves from the Gulf Coast and passes near Cuba. The […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work",
     "published": "2026-12-29T22:44:41+00:00",
     "summary": "Alexandr Wang, Meta's 29-year-old AI chief, told a room of startup founders at a private event this year that the AI his company and others are developing would \"obviously\" outrun their capabilities at some point, reports The New York Times. In a recording obtained by the paper, he said, \"We're such retards. Humans are so […]"
    },
    {
     "ref": "the_verge#2",
     "title": "The Beats Powerbeats Pro 2 are $80 off, marking a new low price",
     "published": "2026-12-29T16:30:00+00:00",
     "summary": "If getting more exercise is on your list of New Year’s resolutions, some of our favorite fitness earbuds, the Beats Powerbeats Pro 2, have dropped to a new low price. Now through December 31st, you can buy the black-and-gray model for $169.99 ($80 off) at Best Buy. Other colors are also on sale for $10 […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Wooting’s 100HE is its next full-size keyboard, coming in 2027",
     "published": "2026-12-29T16:04:50+00:00",
     "summary": "Wooting is returning to full-size keyboards with the 100HE, the successor to the Wooting Two HE it launched nearly six years ago. The 100HE is slated to launch in Q3 2027, but Wooting hasn't announced how much it will cost yet. Its teaser video includes a glimpse at the design, which looks like a light […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The Aeon Pro is an elite controller for the gamer who has everything else",
     "published": "2026-12-29T14:00:00+00:00",
     "summary": "SteelSeries has spent the last few years focused on high-end gaming audio, so the Aeon Pro came as a bit of a surprise when it was announced in September. The controller nails the fundamentals, though, especially for a company that hasn't released one in some time. The buttons, joysticks, and triggers are excellent, and there […]"
    },
    {
     "ref": "the_verge#5",
     "title": "A new app tries to redefine your relationship with phone calls",
     "published": "2026-12-29T14:00:00+00:00",
     "summary": "Every new app or startup says they'll improve your life in some way; Catch is the rare service that sounds like it actually might. It's a phone dialer app from one of the cofounders of Clicks, and it's designed to help you find more time for calls with the people you care about. Sounds suspiciously […]"
    },
    {
     "ref": "the_verge#6",
     "title": "PlayStation has been training AI on your personal data for months",
     "published": "2026-12-29T13:57:14+00:00",
     "summary": "Sony may have been using personal data it automatically collects from PlayStation accounts to train its AI systems for the last few months despite informing users of the change only last week. According to a notification sent to PlayStation owners (including Verge editor Tom Warren) as of December 26th, Sony's updated privacy policy allows it […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Claude’s office suite is a logical step toward workplace slopification",
     "published": "2026-12-29T13:00:00+00:00",
     "summary": "Claude's version of Google Docs makes perfect sense. If you spend a lot of time with Claude at work, and I know people who do, then why not have a handy place to build shareable documents right alongside the chatbot? But something slippery nagged at me as I tried using Claude's office suite over the […]"
    },
    {
     "ref": "the_verge#8",
     "title": "A guide to Congress’ big plans for Big Tech",
     "published": "2026-12-29T13:00:00+00:00",
     "summary": "Democrats talked a big game in the 2026 midterm elections about Big Tech and AI regulation. Come January 3rd, they'll get a chance to put those plans into action. The election was dominated by messaging about accountability and affordability, some of which was connected to fears about AI data centers raising energy rates and tech […]"
    },
    {
     "ref": "the_verge#9",
     "title": "The movies we couldn’t stop talking about in 2026",
     "published": "2026-12-29T12:00:00+00:00",
     "summary": "2026 really brought new meaning to \"let's all go to the movies.\" Sure, there were (as always) IP-driven four-quadrant hits with something for everyone - the feat Hollywood has been trying to achieve since seemingly the silent era - but, more interestingly, people seemed to show up in droves for less expected, often more challenging […]"
    }
   ]
  }
 ]
}
</input>