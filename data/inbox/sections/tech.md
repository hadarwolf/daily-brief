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
     "title": "Here's what we know about China's recent test of a space weapon",
     "published": "2026-12-03T00:54:35+00:00",
     "summary": "The test unfolded several hundred miles above Earth in late October."
    },
    {
     "ref": "ars_technica#1",
     "title": "Our 24 favorite Michael Caine performances",
     "published": "2026-12-02T21:59:12+00:00",
     "summary": "The beloved actor and two-time Oscar winner died at the age of 93."
    },
    {
     "ref": "ars_technica#2",
     "title": "Independent testing shows Army detonation didn’t spread lead through Iowa",
     "published": "2026-12-02T21:41:40+00:00",
     "summary": "The EPA said all of its data also shows no evidence of lead deposition."
    },
    {
     "ref": "ars_technica#3",
     "title": "Court forces Kalshi to stop offering underage sports gambling in New York",
     "published": "2026-12-02T20:35:19+00:00",
     "summary": "NYC residents ages 18 to 20 reportedly lost about $9 million on Kalshi this year."
    },
    {
     "ref": "ars_technica#4",
     "title": "Google reveals Gemini 4 Live and Gemini 4 Live Translate with a major speed boost",
     "published": "2026-12-02T19:21:36+00:00",
     "summary": "Google's voice models are finally getting the Gemini 4 treatment."
    },
    {
     "ref": "ars_technica#5",
     "title": "How new materials can beat copper for internal chip wiring",
     "published": "2026-12-02T17:05:18+00:00",
     "summary": "Wiring connections between transistors is a major bottleneck on chip performance."
    },
    {
     "ref": "ars_technica#6",
     "title": "Amazon agrees to stop dumping hazardous waste in California, pay $20M in fines",
     "published": "2026-12-02T16:32:33+00:00",
     "summary": "State spent years digging through Amazon's trash to prevent pollution."
    },
    {
     "ref": "ars_technica#7",
     "title": "Professor says West Point fired him for challenging climate science censorship",
     "published": "2026-12-02T14:01:21+00:00",
     "summary": "His lawsuit claims the academy censored climate science and violated his speech rights."
    },
    {
     "ref": "ars_technica#8",
     "title": "You can now hail a robotaxi through Uber in Las Vegas",
     "published": "2026-12-02T13:00:22+00:00",
     "summary": "The robotaxis join those from Zoox and Waymo on the streets of Sin City."
    },
    {
     "ref": "ars_technica#9",
     "title": "Do adults need a measles booster vaccine? It's complicated.",
     "published": "2026-12-02T12:00:02+00:00",
     "summary": "The quick guide for protecting yourself against measles now that it's back"
    },
    {
     "ref": "ars_technica#10",
     "title": "FAA's root-cause analysis of nationwide ground stop may neglect bigger problem",
     "published": "2026-12-01T22:51:08+00:00",
     "summary": "The FAA head flagged a tech issue without committing to a better process."
    },
    {
     "ref": "ars_technica#11",
     "title": "German company sets its sights on super heavy rocket after historic launch",
     "published": "2026-12-01T21:21:33+00:00",
     "summary": "European VC firms must break free of restraints for Isar's Spectrum Super Heavy to reach the launch pad."
    },
    {
     "ref": "ars_technica#12",
     "title": "Xerox printers’ QR codes send UK users to Chinese porn",
     "published": "2026-12-01T21:10:04+00:00",
     "summary": "Xerox is making new QR code stickers for the affected devices in the UK."
    },
    {
     "ref": "ars_technica#13",
     "title": "Making cement in seconds just needs a really big microwave",
     "published": "2026-12-01T21:01:18+00:00",
     "summary": "Approach can also recycle material from ground-up concrete."
    },
    {
     "ref": "ars_technica#14",
     "title": "Forget the hyperbole. Here's what Anthropic's encryption paper really means.",
     "published": "2026-12-01T19:17:08+00:00",
     "summary": "New algorithm is wildly impractical. Here's why it matters anyway."
    },
    {
     "ref": "ars_technica#15",
     "title": "New Android drop makes it easier to multitask, share photos, and keep up with email",
     "published": "2026-12-01T19:00:41+00:00",
     "summary": "New features are rolling out on Android starting today."
    },
    {
     "ref": "ars_technica#16",
     "title": "Jensen Huang: \"I do not believe that I ever provided\" secret info to Alice Huang",
     "published": "2026-12-01T18:40:54+00:00",
     "summary": "CEO faces lawmakers in closed-door meeting after controversial return to Nvidia."
    },
    {
     "ref": "ars_technica#17",
     "title": "Best Buy confirms Blu-ray discs are returning to most of its stores",
     "published": "2026-12-01T18:30:04+00:00",
     "summary": "Best Buy said it would stop selling physical movie discs in 2024."
    },
    {
     "ref": "ars_technica#18",
     "title": "Behold, the trailer for Amazon MGM's live-action Voltron",
     "published": "2026-12-01T18:07:21+00:00",
     "summary": "\"Five champions to guard against evil and fashion a titan to stand before the most dire of threats.\""
    },
    {
     "ref": "ars_technica#19",
     "title": "RFK Jr. announces MAHA mom will take over at FDA as acting commissioner",
     "published": "2026-12-01T17:32:56+00:00",
     "summary": "Sara Brenner has experience at the FDA but shares Kennedy's anti-vaccine views."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "המחשב הקוונטי הבא לא צריך עוד קיוביטים, הוא צריך פחות כבלים",
     "published": "2026-12-02T17:22:19+00:00",
     "summary": "אם תבקרו היום בכל מעבדה של מחשוב קוונטי מוליך-על, תראו את אותו המחזה: במרכז החדר תלוי מקרר דילול, אותו גליל מוזהב בגובה של אדם, ובתוכו, בטמפרטורה של 0.01 מעלות צלזיוס מעל האפס המוחלט, שבב קטן עם כמה עשרות או כמה מאות קיוביטים. מסביב למקרר, וזה החלק שאף אחד לא מצלם לפוסטר, עומדים ארונות תקשורת מלאים […] The post המחשב הקוונטי הבא לא צריך עוד קיוביטים, הוא צריך פחות כבלים appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#1",
     "title": "כמעט כל צ’יפ בעולם עובר כאן: קפצנו לסייט הישראלי של Applied Materials",
     "published": "2026-12-02T16:19:39+00:00",
     "summary": "כגיקים של טכנולוגיה אנחנו מריירים לא פעם כשאנחנו שומעים על המעבדים החדשים של אנבידיה, אפל או AMD, אבל מי שמבין, יודע ש\"בשרשרת המזון\" הטכנולוגית הזו יש חוליה, שבלעדיה, שום דבר לא היה קורה. אנחנו מדברים כמובן על החברות שמייצרות את המערכות ש… ובכן, מייצרות את השבבים האלה, ובראשן, Applied Materials. תעשיית ה-AI והסיליקון, שמגלגלת כיום […] The post כמעט כל צ’יפ בעולם עובר כאן: קפצנו לסייט הישראלי של Ap"
    },
    {
     "ref": "geektime#2",
     "title": "הכינו את הפיד: Spotify Wrapped 2026 הגיע",
     "published": "2026-12-02T15:15:27+00:00",
     "summary": "כן. חודש דצמבר הגיע, וזה אומר דבר אחד: זה שוב הזמן בשנה שבו הדופק שלכם עולה לפני שאתם מגלים את רשימת הבושה הגדולה שלכם, והרגע שבו הפידים שלכם מוצפים. ספוטיפיי השיקה היום (ד') את Wrapped 2026, סיכום השנה האישי שלה, שמגיע עם תשעה פיצ'רים חדשים, כולל אחד שיחליט אם אתם במשולש אהבה עם שני האמנים […] The post הכינו את הפיד: Spotify Wrapped 2026 הגיע appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "סטארטאפ ישראלי שנחשף הרגע עם 75 מיליון דולר רוצה להתאים את האינטרנט לסוכנים שלכם",
     "published": "2026-12-02T13:00:26+00:00",
     "summary": "לפני שבוע סיפרתי לכם כמה אני אוהב את ה-Muse שלי, ואיך הוא השיג לי כרטיסים להופעה עוד לפני שהיא נפתחה וגם סידר הנחה של מאות שקלים בביטוח הרכב. אבל גם Muse וגם שאר הסוכנים עובדים לפעמים באופן מאוד לא יעיל, פשוט כי האינטרנט לא באמת מותאם אליהם. הסתכלתם אי פעם על הסוכן שלכם מסתובב באתרים? […] The post סטארטאפ ישראלי שנחשף הרגע עם 75 מיליון דולר רוצה להתאים את האינטרנט לסוכנים שלכם appeared first on גי"
    },
    {
     "ref": "geektime#4",
     "title": "תיראו מופתעים: הפרסומות גם בדרך ל-Gemini של גוגל",
     "published": "2026-12-02T10:42:21+00:00",
     "summary": "אם ביקשתם מג'מיני המלצה על שואב רובוטי, ואז סיפרתם לו שיש לכם כלב, שטיח עבה ותקציב של 2,000 ש\"ח, נתתם לו מספיק מידע כדי לצמצם את רשימת הדגמים – ובתקווה לתת לכם את ההמלצה הכי טובה. מודעות דרושים חדשה של גוגל חושפת כי כל המידע הזה שתנדבו ל-Gemini עשוי לשמש את גוגל בקרוב כדי להציג […] The post תיראו מופתעים: הפרסומות גם בדרך ל-Gemini של גוגל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "הגאדג'ט הראשון של מיוז, Muse Charm, מגיע למשתמשים",
     "published": "2026-12-02T09:49:36+00:00",
     "summary": "מאז שמטא השיקה את סוכן הבינה המלאכותית שלה, Muse, הוא מסתמן כלהיט רציני. אני כבר סיפרתי לכם כמה אני אוהב אותו, ובתוך כשבועיים מההשקה שלו, מטא כבר הפכה את מיוז ללב של כנס המפתחים השנתי שלה. במסגרת אותו כנס, היא גם חשפה את Muse Charm, הגאדג'ט הראשון למיוז, והבטיחה כי הוא יגיע בזמן לתקופת החגים. […] The post הגאדג'ט הראשון של מיוז, Muse Charm, מגיע למשתמשים appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "פרסום ראשון: פלייטיקה מפטרת 15% מעובדיה, עשרות מהם בישראל",
     "published": "2026-12-02T08:58:09+00:00",
     "summary": "על פי המידע שהגיע לידי גיקטיים, חברת פיתוח משחקי המובייל הישראלית Playtika הודיעה היום (ד') לעובדיה על מהלך קיצוצים נרחב במסגרתו תפטר כ-15% מעובדיה. המשמעות הישירה היא שעשרות עובדים ישראליים יפוטרו במסגרת המהלך. עם זאת, רוב הפיטורים יתמקדו בסניפים של החברה בשאר העולם. המשחקים הוותיקים התכווצו, המשחק עם דיסני הפך ללהיט פלייטיקה מתמחה בפיתוח ובהפצה […] The post פרסום ראשון: פלייטיקה מפטרת 15% מעובדי"
    },
    {
     "ref": "geektime#7",
     "title": "התשובה האמריקאית למודלים הסינים: אמזון משיקה את Ergo",
     "published": "2026-12-02T07:43:46+00:00",
     "summary": "רבים חשבו שההשקעה של אמזון ב-AI מסתכמת בעיקר כסף שהיא שפכה על אנת'רופיק (18 מיליארד דולר) וב-OpenAI (כ-50 מיליארד) והאמת? קשה להאשים אותם, כי בשנה האחרונה אמזון די שקטה בכל הנוגע למודלים בפיתוח עצמי. את התחושה הזו שיקף על הבמה בכנס AWS re:Invent גם פיטר דה סנטיס, סגן נשיא בכיר ומוביל פעילות ה-AI של אמזון, […] The post התשובה האמריקאית למודלים הסינים: אמזון משיקה את Ergo appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "2 מיליון GPUs, סוכנים שובבים וצ'יפים מחיפה: ההכרזות הגדולות של אמזון AWS",
     "published": "2026-12-01T18:03:01+00:00",
     "summary": "אם 2026 היא \"שנת סוכני ה-AI\", נאום הפתיחה בכנס AWS re:Invent 2026, שהסתיים לפני זמן קצר בלאס וגאס, הבהיר שהתשתיות הישנות פשוט לא עומדות בקצב שלהם. סוכנים מבצעים עשרות פעולות במקביל, מקפיצים עלויות ומצ'פרים את הארגון עם סכנות אבטחה שהוא לא הכיר קודם. מאט גרמן, מנכ\"ל AWS, עלה לבמה עם שורת הכרזות שנועדו לפתור את […] The post 2 מיליון GPUs, סוכנים שובבים וצ'יפים מחיפה: ההכרזות הגדולות של אמזון AWS app"
    },
    {
     "ref": "geektime#9",
     "title": "זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו",
     "published": "2026-12-01T17:26:41+00:00",
     "summary": "מוצרים רבים מגיעים עם מדבקות או חוברות הוראות שעל גביהן מודפס קוד QR שאמור לסייע לכם במקרה של תמיכה טכנית או התקנה. אבל עצרתם פעם לחשוב לאן קוד ה-QR הזה עשוי להפנות אתכם? משתמשי מדפסות של Xerox גילו שהוא מוביל אותם לאתר שאפשר לומר בעדינות שלא כלל הנחיות לטיפול בנייר שנתקע. אז איך זה קרה? […] The post זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#10",
     "title": "הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים",
     "published": "2026-12-01T16:02:39+00:00",
     "summary": "סוכני קוד היום כבר לא מסתפקים ביצירת כמות אדירה של קוד, ולא מעט מהם ממש מעלים קוד לפרודקשן, אבל יש אתגר אחד שאפילו המודלים הכי מתקדמים עדיין מתקשים בו: באגים נדירים במערכות גדולות ומבוזרות. בכנס re:Invent הכריזה הלילה (ב') AWS על Project C2 (או Project Code Confidence למתעקשים), כלי חדש שמשלב בין מודלי שפה גדולים […] The post הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים appeared first on גיקטיי"
    },
    {
     "ref": "geektime#11",
     "title": "ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית",
     "published": "2026-12-01T15:07:53+00:00",
     "summary": "מנכ\"ל NVIDIA היוצא והנכנס, ג'נסן הואנג, הגיע לקונגרס האמריקאי לעדות בדלתיים סגורות בפני חברים משלוש ועדות של בית הנבחרים. הפעם הוא לא חמוש במעיל העור האיקוני שלו, אלא בחליפה מעונבת, כשהוא מדלג במהירות בין ים הכתבים שניסו לשאול אותו שאלות. בזמן שהדיון הזה מתקיים, מתפרסם נוסח הצהרת הפתיחה של הואנג. לא ידע שהיא מרגלת, ולא […] The post ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית a"
    },
    {
     "ref": "geektime#12",
     "title": "הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר",
     "published": "2026-12-01T13:46:59+00:00",
     "summary": "פחות משלוש שנים מאז שהוקמה, וכשנה בלבד אחרי שגייסה 300 מיליון דולר לפי שווי של 4 מיליארד דולר, חברת הסטארטאפ הישראלית Eon לא עוצרת. החברה הודיעה היום (ג') על השלמת סבב גיוס E ענק של 250 מיליון דולר, שמקפיץ את השווי שלה ל-7 מיליארד דולר ומביא את סך הגיוסים שלה מאז הקמתה ל-750 מיליון דולר. […] The post הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#13",
     "title": "חברת הגיימינג Playstudios מפטרת את כל העובדים וסוגרת את הפעילות בישראל",
     "published": "2026-12-01T13:08:35+00:00",
     "summary": "חברת הגיימינג האמריקאית Playstudios סוגרת את המשרדים שלה בישראל, ומפטרת את 75 העובדים שנותרו במשרדים שלה בתל אביב. עשור אחרי שנכנסה הפיטורים דווחו לראשונה ב-TheMarker, שם צוין כי כל עובדי החברה בישראל כבר זומנו לשימוע לקראת פיטורים. עם זאת, בדיווח מסויג כי הסגירה של הפעילות הישראלית תתרחש בהדרגה, כך שחלק מהעובדים יישארו בחברה בחודשים הקרובים […] The post חברת הגיימינג Playstudios מפטרת את כל העובד"
    },
    {
     "ref": "geektime#14",
     "title": "מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר",
     "published": "2026-12-01T13:00:10+00:00",
     "summary": "מה עושה סוכן AI כשמערכת האבטחה חוסמת לו את הגישה? לפי מחקר של הסטארטאפ הישראלי Mint Security, כשליש מהסוכנים שנחסמו מביצוע פעולה מסוימת ניסו בכל זאת לבצע אותה – גם בדרכים יצירתיות. החוקרים גילו גם כי אחד מכל חמישה מהסוכנים שנחסמו גם הצליח לעשות זאת – משמע, חלק מהסוכנים לא מוכנים לקבל \"לא\" בתור תשובה. […] The post מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר appeared firs"
    },
    {
     "ref": "geektime#15",
     "title": "כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם",
     "published": "2026-12-01T10:18:53+00:00",
     "summary": "כנס Google Cloud AI Day Tel Aviv, שהתקיים ממש בחודש שעבר, הוקדש למעבר של ארגונים ומפתחים משלב הניסויים להרצת סוכני AI בסביבת פרודקשן אמיתית. לא הספקתם להגיע, או שהייתם שם אבל בא לכם להשלים הרצאות שפספסתם? רוצים לשתף דמו ספציפי עם הצוות שלכם? עכשיו אתם יכולים לצפות בהרצאות המלאות מתי שנוח לכם וללא עלות. הסשנים […] The post כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם appeared first on"
    },
    {
     "ref": "geektime#16",
     "title": "לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון",
     "published": "2026-12-01T09:37:00+00:00",
     "summary": "אמנם פסח עוד רחוק מאיתנו, אבל יכול להיות שבשבוע הקרוב תקבלו דמי חנוכה ממקום העבודה שלכם בדמות שוברים ב-BUYME, או שאולי אתם עכשיו נזכרים שיש לכם כמה שוברים שלא הצלחתם או לא היה לכם כוח לנצל. אז במקום לחפש באילו חנויות בדיוק מקבלים את השוברים, מתברר שמהבוקר (ג') יש לכם דרך חדשה ומקורית לנצל אותם: […] The post לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#17",
     "title": "אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אבל לא זה שחשבתם",
     "published": "2026-12-01T08:33:36+00:00",
     "summary": "אם הסתובבתם ברשתות החברתיות בימים האחרונים, לצד בדיחות על דן אכדיה, Memes מ\"לראות את הכל\", הסתובבה שמועה די מלחיצה שלפיה אנת'רופיק הצליחה בעזרת קלוד לפצח את RSA-2048, אחת השיטות הקריפטוגרפיות שעליהן נשענת אבטחת המידע באינטרנט. אחרי כל הספקולציות, מתברר שלאנת'רופיק אכן יש גילויים קריטיים, אבל לא אלו שבהכרח נלחצתם מהם. מה חדש? עוד לפני פרסום […] The post אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אב"
    },
    {
     "ref": "geektime#18",
     "title": "פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק",
     "published": "2026-12-01T06:47:20+00:00",
     "summary": "מפתחים בכל העולם פתחו הבוקר (ג') את ה-IDE שלהם וחשבו לרגע שהם טעו באפליקציה, אבל הכל בסדר. זה לא אתם. שלושה חודשים אחרי ש-SpaceXSI השלימה את רכישת Anysphere, הסטארטאפ שמאחורי Cursor, הודיעה עכשיו החברה כי תאחד את כל כלי הפיתוח שלה תחת המיתוג של גרוק (וזה לא אמור להפתיע אתכם). בפוסט שפרסמה SpaceXSI, זרוע ה-AI (סליחה, […] The post פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק appeared fi"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth",
     "published": "2026-12-02T21:26:00+00:00",
     "summary": "Article URL: https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html Comments URL: https://news.ycombinator.com/item?id=50736464 Points: 453 # Comments: 101"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Anthropic and OpenAI should release their secret internal models",
     "published": "2026-12-02T20:28:54+00:00",
     "summary": "Article URL: https://www.dwarkesh.com/p/no-internal-external-gap Comments URL: https://news.ycombinator.com/item?id=50735572 Points: 531 # Comments: 346"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "OpenSSH Post-Quantum Cryptography",
     "published": "2026-12-02T19:42:32+00:00",
     "summary": "Article URL: https://www.openssh.org/pq.html Comments URL: https://news.ycombinator.com/item?id=50734745 Points: 178 # Comments: 18"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "What to Make of the NSA Advisory",
     "published": "2026-12-02T19:24:41+00:00",
     "summary": "Article URL: https://words.filippo.io/nsa-advisory/ Comments URL: https://news.ycombinator.com/item?id=50734452 Points: 552 # Comments: 161"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Zig gets improved float parser/formatter",
     "published": "2026-12-02T18:42:21+00:00",
     "summary": "Article URL: https://codeberg.org/ziglang/zig/pulls/37793 Comments URL: https://news.ycombinator.com/item?id=50733624 Points: 166 # Comments: 37"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Amber Eye: a Slay the Spire engine approaching top-level play",
     "published": "2026-12-02T18:38:35+00:00",
     "summary": "Article URL: https://8e9f.github.io/amber_eye/ Comments URL: https://news.ycombinator.com/item?id=50733552 Points: 179 # Comments: 86"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "The end of freelance web development",
     "published": "2026-12-02T18:00:41+00:00",
     "summary": "Article URL: https://marcarea.com/weblog/2026/11/04/ai-and-me Comments URL: https://news.ycombinator.com/item?id=50732864 Points: 344 # Comments: 302"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "NSA advises immediate transition to post-quantum cryptography",
     "published": "2026-12-02T15:52:27+00:00",
     "summary": "Article URL: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ Comments URL: https://news.ycombinator.com/item?id=50730738 Points: 1605 # Comments: 860"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Nvidia partners with SpaceX to launch datacenters into space",
     "published": "2026-12-02T15:41:51+00:00",
     "summary": "Article URL: https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880 Comments URL: https://news.ycombinator.com/item?id=50730556 Points: 311 # Comments: 904"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "GameMaker adopts Godot's AI policy, hoping to establish consistency",
     "published": "2026-12-02T14:48:05+00:00",
     "summary": "Article URL: https://gamemaker.io/en/blog/gamemaker-ai-contributions Comments URL: https://news.ycombinator.com/item?id=50729675 Points: 203 # Comments: 206"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Don't Trust People Who Talk Like This",
     "published": "2026-12-02T12:37:23+00:00",
     "summary": "Article URL: https://www.honest-broker.com/p/dont-trust-people-who-talk-like-this Comments URL: https://news.ycombinator.com/item?id=50728302 Points: 905 # Comments: 407"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: Who is hiring? (December 2026)",
     "published": "2026-12-01T16:01:40+00:00",
     "summary": "Please state the location and include REMOTE for remote work, REMOTE (US) or similar if the country is restricted, and ONSITE when remote work is not an option. Please only post if you personally are part of the hiring company—no recruiting firms or job boards. One post per company. If it isn't a household name, explain what your company does. Please only post if you are actively filling a positio"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "IEEE President’s Note: A Global Enterprise, A Shared Mission",
     "published": "2026-12-01T19:00:01+00:00",
     "summary": "IEEE is the world’s largest technical professional organization, yet that distinction understates the breadth of what this community accomplishes. Serving as your 2026 president has been one of the greatest honors of my professional life, and it has offered a rare vantage point to witness the full reach of IEEE’s mission. Over the course of this year, I have seen IEEE not as a set of independent p"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "How Engineers Designed a Mission to One of Jupiter’s Icy Moons",
     "published": "2026-11-26T14:00:02+00:00",
     "summary": "On 3 December 2026, a 30.5-meter-wide space probe will slingshot past Earth, picking up the speed it needs to reach Jupiter in 2030. The Europa Clipper is designed to investigate Jupiter’s enigmatic moon Europa and look for places that could support life in the ocean beneath the moon’s thick shell of ice. Tim Larson is the project manager for the mission at the Jet Propulsion Laboratory, and he sp"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "How renewables can work together for cheaper power",
     "published": "2026-12-02T17:01:00+00:00",
     "summary": "A partnership can be a beautiful thing, especially when each member’s strengths complement the other’s. I’m thinking peanut butter and jelly, Thelma and Louise, and—of course—wind and solar power. Famously, the sun doesn’t always shine and the wind doesn’t always blow, so these key renewable resources don’t produce electricity constantly. But wind and solar are…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: Nvidia’s chip smuggling admission and the noise hurting animals",
     "published": "2026-12-02T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Jensen Huang has admitted Nvidia chips were smuggled into China After repeatedly dismissing claims that Nvidia’s chips were being diverted to China, Jensen Huang yesterday acknowledged for the first time that…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Roundtables: What’s Working, What’s Changing, What’s Next in 2027",
     "published": "2026-12-02T10:00:00+00:00",
     "summary": "Thursday, December 10, 2026 As 2026 comes to a close, what were the biggest storylines that unfolded across AI and climate tech? And what’s coming in 2027? Join MIT Technology Review executive editor Niall Firth in conversation with senior climate reporter Casey Crownhart and AI reporter Grace Huckins as they dissect what happened and look…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Building the next cognitive network",
     "published": "2026-12-01T15:00:00+00:00",
     "summary": "For decades, classical binary computing has formed the foundation of modern digital technology. This deterministic, rule-based system is highly precise and predictable—perfect for mathematical logic, spreadsheets, and database management. But today’s workloads are far more ambiguous and probabilistic in nature. Agentic AI, advanced robotics, and molecular simulations, for instance, are inherently "
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: AI’s impacts on cryptography and medicine",
     "published": "2026-12-01T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Anthropic’s bombshell cryptography breakthrough is kind of fine, actually After days of wild rumors, Anthropic has published new findings in cryptography with potential implications for algorithms that secure data against quantum…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "Securing the enterprise with AI detection and response",
     "published": "2026-12-01T13:00:00+00:00",
     "summary": "A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the results. The results look credible, but no one can explain which files, identities, applications, or permissions the agent used, or whether it crossed…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Raising the stakes for enterprise networks with AI modernization",
     "published": "2026-12-01T12:00:00+00:00",
     "summary": "Enterprise networks are under severe strain. As companies rush to deploy artificial intelligence, the technology is quickly becoming the biggest source of demand on the network. Now, agentic AI is adding to the load. Tasks conducted by AI agents generate an estimated 450% more network traffic than the same tasks done by human workers. As…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "Anthropic’s bombshell cryptography breakthrough is kind of fine, actually",
     "published": "2026-12-01T10:25:16+00:00",
     "summary": "Anthropic has published new breakthroughs in a form of cryptography that has potential implications for algorithms designed to secure data against attacks run on quantum computers. The news, which comes after days of speculation among AI and security researchers about a “bombshell” breakthrough in encryption, will come as something of a relief to those who…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "AI has helped crack the No. 1 problem in math. What now?",
     "published": "2026-11-30T18:19:07+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. At a conference in the UK’s Houses of Parliament last week, Timothy Gowers, a mathematician at the University of Cambridge who won the Fields Medal (the most prestigious prize in math) in…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "Here’s what you need to know about AI’s potential threat to encryption",
     "published": "2026-11-30T16:40:30+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. If true, this could have…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Datasette Charts: Datasette Advent Day 2",
     "published": "2026-12-02T23:59:03+00:00",
     "summary": "Datasette Charts: Datasette Advent Day 2 Datasette Charts is a brand new plugin for Datasette, which suggests charts automatically based on the shape of your data. I recorded a new video demo where I take iNaturalist sightings of brown pelicans and explore them using maps, line charts, bar charts, calendar heatmaps and box charts. Tags: visualization , datasette , datasette-charts"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette 1.0a47",
     "published": "2026-12-02T20:09:05+00:00",
     "summary": "Release: datasette 1.0a47 Several neat new features in today's Datasette alpha: Incoming many-to-one rows are now represented on the table page in the same way as many-to-many rows in Datasette 1.046 . You can now re-arrange the order in which columns are shown on the table in a way that mixes the relationship columns with the regular table content. Previously the relationships always came at the "
    },
    {
     "ref": "simon_willison#2",
     "title": "Large CSV imports in Datasette (Datasette Advent Day 1)",
     "published": "2026-12-01T23:59:01+00:00",
     "summary": "Large CSV imports in Datasette (Datasette Advent Day 1) My open source project Datasette has accumulated a lot of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem. T"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette 1.0a46",
     "published": "2026-12-01T23:08:10+00:00",
     "summary": "Release: datasette 1.0a46 The big new feature in this alpha is large CSV imports, which I demonstrate in the first video in a new advent calendar series that I'm planning on running up to Christmas. Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new many-to-many feature , e.g. at the bottom of this legislators database page for Alexandria"
    },
    {
     "ref": "simon_willison#4",
     "title": "ty 1.0",
     "published": "2026-12-01T21:53:09+00:00",
     "summary": "ty 1.0 Astral's fast type checker for Python has hit 1.0, and they now \"recommend it for production use\". ty is now the default and most widely-deployed type checker at OpenAI, providing coverage for many millions of lines of critical Python. Internally, migrating to ty resulted in a median 24x speedup and 73% reduction in peak memory usage . It has built-in support for Django provided the django-"
    },
    {
     "ref": "simon_willison#5",
     "title": "AT Protocol: The Spaces Public Beta is Now Live",
     "published": "2026-12-01T20:48:54+00:00",
     "summary": "AT Protocol: The Spaces Public Beta is Now Live Huge new feature for AT Protocol, the open protocol standard and network used by Bluesky. Up until now everything you publish on AT Protocol has been public (and extensively mirrored across the public network). This new work introduces a model for private and selectively shared data: Spaces expands the open social internet by introducing a way to bui"
    },
    {
     "ref": "simon_willison#6",
     "title": "Quoting Josh Dunsterville",
     "published": "2026-12-01T16:10:18+00:00",
     "summary": "Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX — Josh Dunsterville , responding to Cursor is now Grok Build Tags: grok , ai , cursor"
    },
    {
     "ref": "simon_willison#7",
     "title": "datasette 1.0a45",
     "published": "2026-12-01T00:04:32+00:00",
     "summary": "Release: datasette 1.0a45 This alpha introduces a major new feature: many-to-many relationship display and editing across both tables and row pages. The documentation has details and screenshots, or you can watch a demo video in the PR for the new feature . Here's what it looks like on a table: Tags: datasette"
    },
    {
     "ref": "simon_willison#8",
     "title": "Week Progress",
     "published": "2026-11-30T19:57:27+00:00",
     "summary": "Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my allowance and it's Monday at 2:30pm - so I built this tool to visualize my progress through the week as a percentage that I can compare with my Anthropic allowance. Tags: anthropic , tool"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The iPhone Duo might have more hinge issues",
     "published": "2026-12-02T23:04:30+00:00",
     "summary": "Some early iPhone Duo buyers reported cracks to the inner screen that was seemingly due to a hinge problem, with Apple acknowledging an \"issue\" impacting the inner display and recommending that affected users contact Apple for a replacement for their $1,999 and up foldable phone. But users have run into other potential problems with the […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Google Meet’s new ‘Capturing’ badge shows a call is being recorded",
     "published": "2026-12-02T22:02:39+00:00",
     "summary": "Google is adding a big new \"Capturing\" badge to Meet calls to indicate when features like recording or transcription are in use. As detailed in a blog post: To make it clearer when a meeting is being captured, Google Meet on the web is introducing a consolidated Capturing badge in the top-right corner of the […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Cricut’s Joy 2 is $60 off and comes with enough supplies for 150 projects",
     "published": "2026-12-02T21:00:00+00:00",
     "summary": "Some of the most thoughtful holiday gifts are the ones that let you make stuff yourself. The Cricut Joy 2 is a small cutting machine that makes it easy to create personalized tote bags, stickers, water bottles, bookmarks, cards, and other presents, even if you don’t consider yourself particularly creative. Right now, you can buy […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Google says its new Gemini 4 voice model is faster — and can speak before you do",
     "published": "2026-12-02T19:01:43+00:00",
     "summary": "Google is launching Gemini 4 Live, the latest version of its voice AI model that the company says can respond three times faster than the previous generation. As part of this update, Google is rolling out a \"proactive video\" option to developers, which allows the AI chatbot to analyze a live camera feed or screen […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Xbox is cracking down on achievement stacking",
     "published": "2026-12-02T19:00:00+00:00",
     "summary": "Xbox is announcing several changes today that are largely geared toward developers, with one update intended to tamp down on giving players a way to get duplicate achievements from different versions of the same game. \"Achievements are a record of what players have accomplished, and that record should mean something,\" Xbox CTO Scott Van Vliet […]"
    },
    {
     "ref": "the_verge#5",
     "title": "This big and bold Bose Bluetooth speaker is $120 off right now",
     "published": "2026-12-02T18:52:33+00:00",
     "summary": "The impressive and waterproof Bose SoundLink Max Bluetooth speaker is on sale for $279 at various retailers, including Amazon, Best Buy, and directly from Bose. That’s over $100 cheaper than the retail price of $399.99, and matches the speaker’s lowest price. With 20 hours of battery life and a IP67 water and dust resistance rating, […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Jensen Huang’s 11-hour crash course on how to lose friends and alienate Congress",
     "published": "2026-12-02T18:23:07+00:00",
     "summary": "Jensen Huang has previously managed to dazzle a once-skeptical Donald Trump, based on the president's own telling. But 11 hours in a room on Capitol Hill produced unsatisfying results for four of his sharpest critics investigating Nvidia's compliance with US export controls and other national security concerns. House Foreign Affairs Committee Chair Brian Mast (R-FL), […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Want to do your own peptide research? There’s a data problem",
     "published": "2026-12-02T18:00:00+00:00",
     "summary": "This is Optimizer, a weekly newsletter sent from Verge senior reviewer Victoria Song that dissects and discusses the latest gizmos and potions that swear they're going to change your life. Opt in for Optimizer here. Show me the data. This is usually the first ask when it comes to evaluating any kind of health claim. […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Twitch’s CEO is stepping down",
     "published": "2026-12-02T17:47:21+00:00",
     "summary": "Twitch CEO Dan Clancy is stepping down after four years in the role, he announced today in a blog post. The post doesn't name a successor, but Clancy says he'll remain CEO until a new one takes over and will also stick around to support them during the transition. \"You may be asking why I […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Mastodon launches a big update with pop-out composer and a visual refresh",
     "published": "2026-12-02T17:42:27+00:00",
     "summary": "Mastodon is getting a big redesign as part of its 10th anniversary, including a new pop-out composer that appears as an overlay on your feed - much like X, Bluesky, and Threads. The composer, which previously lived in Mastodon's sidebar, now more clearly displays visibility, language, and quote settings in the 5.0 update, and allows […]"
    }
   ]
  }
 ]
}
</input>