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
     "title": "FAA's root cause analysis of nationwide ground stop may neglect bigger problem",
     "published": "2026-12-01T22:51:08+00:00",
     "summary": "The FAA head flagged a tech issue without committing to a better process."
    },
    {
     "ref": "ars_technica#1",
     "title": "German company sets its sights on super heavy rocket after historic launch",
     "published": "2026-12-01T21:21:33+00:00",
     "summary": "European VC firms must break free of restraints for Isar's Spectrum Super Heavy to reach the launch pad."
    },
    {
     "ref": "ars_technica#2",
     "title": "Xerox printers’ QR codes send UK users to Chinese porn",
     "published": "2026-12-01T21:10:04+00:00",
     "summary": "Xerox is making new QR code stickers for the affected devices in the UK."
    },
    {
     "ref": "ars_technica#3",
     "title": "Making cement in seconds just needs a really big microwave",
     "published": "2026-12-01T21:01:18+00:00",
     "summary": "Approach can also recycle material from ground-up concrete."
    },
    {
     "ref": "ars_technica#4",
     "title": "Forget the hyperbole. Here's what Anthropic's encryption paper really means.",
     "published": "2026-12-01T19:17:08+00:00",
     "summary": "New algorithm is wildly impractical. Here's why it matters anyway."
    },
    {
     "ref": "ars_technica#5",
     "title": "New Android drop makes it easier to multitask, share photos, and keep up with email",
     "published": "2026-12-01T19:00:41+00:00",
     "summary": "New features are rolling out on Android starting today."
    },
    {
     "ref": "ars_technica#6",
     "title": "Jensen Huang: \"I do not believe that I ever provided\" secret info to Alice Huang",
     "published": "2026-12-01T18:40:54+00:00",
     "summary": "CEO faces lawmakers in closed-door meeting after controversial return to Nvidia."
    },
    {
     "ref": "ars_technica#7",
     "title": "Best Buy confirms Blu-ray discs are returning to most of its stores",
     "published": "2026-12-01T18:30:04+00:00",
     "summary": "Best Buy said it would stop selling physical movie discs in 2024."
    },
    {
     "ref": "ars_technica#8",
     "title": "Behold, the trailer for Amazon MGM's live-action Voltron",
     "published": "2026-12-01T18:07:21+00:00",
     "summary": "\"Five champions to guard against evil and fashion a titan to stand before the most dire of threats.\""
    },
    {
     "ref": "ars_technica#9",
     "title": "RFK Jr. announces MAHA mom will take over at FDA as acting commissioner",
     "published": "2026-12-01T17:32:56+00:00",
     "summary": "Sara Brenner has experience at the FDA but shares Kennedy's anti-vaccine views."
    },
    {
     "ref": "ars_technica#10",
     "title": "Is accountability coming for Trump administration's war on science?",
     "published": "2026-12-01T15:14:44+00:00",
     "summary": "Ars talks to Rep. Zoe Lofgren, who's in line to chair the House Science Committee."
    },
    {
     "ref": "ars_technica#11",
     "title": "Earth just spent a full week above 2° C of warming for the first time",
     "published": "2026-12-01T14:15:12+00:00",
     "summary": "A warming planet crosses a troubling new temperature milestone."
    },
    {
     "ref": "ars_technica#12",
     "title": "VMware migration reduces Romanoff Renovations' IT costs by 40 percent",
     "published": "2026-11-30T23:29:26+00:00",
     "summary": "\"We made our accounting folks extremely ecstatic.\""
    },
    {
     "ref": "ars_technica#13",
     "title": "February's Steam Next Fest is canceled as Valve is swamped by AI slop",
     "published": "2026-11-30T22:19:21+00:00",
     "summary": "Platform review process can't keep up with \"the recent substantial increase in games.\""
    },
    {
     "ref": "ars_technica#14",
     "title": "China’s new export rules may block US access to robotics hardware",
     "published": "2026-11-30T22:07:30+00:00",
     "summary": "US companies like Tesla still depend heavily on China’s robotics supply chain."
    },
    {
     "ref": "ars_technica#15",
     "title": "Apple launches its first (RED) products in three years",
     "published": "2026-11-30T21:27:12+00:00",
     "summary": "(RED) Apple products return for World AIDS day."
    },
    {
     "ref": "ars_technica#16",
     "title": "Amazon takes another shot at productivity software, this time with AI agents",
     "published": "2026-11-30T20:13:36+00:00",
     "summary": "AI agents can make edits, leave comments on documents, spreadsheets, presentations."
    },
    {
     "ref": "ars_technica#17",
     "title": "The best Black Friday deals Ars could find, updated for Cyber Monday",
     "published": "2026-11-30T19:45:37+00:00",
     "summary": "Perhaps some commerce to help all the Turkey Day leftovers go down easier?"
    },
    {
     "ref": "ars_technica#18",
     "title": "Trump FCC chair shrugs off ABC's court win, vows to keep punishing TV networks",
     "published": "2026-11-30T19:38:05+00:00",
     "summary": "FCC targeting TV broadcasters \"on dozens of different fronts,\" Brendan Carr says."
    },
    {
     "ref": "ars_technica#19",
     "title": "Nvidia pressured to release Trump transcript before Congress grills Jensen Huang",
     "published": "2026-11-30T18:28:09+00:00",
     "summary": "Jensen Huang faces lawmakers who suspect he sold out US for Nvidia’s gain."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "2 מיליון GPUs, סוכנים שובבים וצ'יפים מחיפה: ההכרזות הגדולות של אמזון AWS",
     "published": "2026-12-01T18:03:01+00:00",
     "summary": "אם 2026 היא \"שנת סוכני ה-AI\", נאום הפתיחה בכנס AWS re:Invent 2026, שהסתיים לפני זמן קצר בלאס וגאס, הבהיר שהתשתיות הישנות פשוט לא עומדות בקצב שלהם. סוכנים מבצעים עשרות פעולות במקביל, מקפיצים עלויות ומצ'פרים את הארגון עם סכנות אבטחה שהוא לא הכיר קודם. מאט גרמן, מנכ\"ל AWS, עלה לבמה עם שורת הכרזות שנועדו לפתור את […] The post 2 מיליון GPUs, סוכנים שובבים וצ'יפים מחיפה: ההכרזות הגדולות של אמזון AWS app"
    },
    {
     "ref": "geektime#1",
     "title": "זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו",
     "published": "2026-12-01T17:26:41+00:00",
     "summary": "מוצרים רבים מגיעים עם מדבקות או חוברות הוראות שעל גביהן מודפס קוד QR שאמור לסייע לכם במקרה של תמיכה טכנית או התקנה. אבל עצרתם פעם לחשוב לאן קוד ה-QR הזה עשוי להפנות אתכם? משתמשי מדפסות של Xerox גילו שהוא מוביל אותם לאתר שאפשר לומר בעדינות שלא כלל הנחיות לטיפול בנייר שנתקע. אז איך זה קרה? […] The post זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים",
     "published": "2026-12-01T16:02:39+00:00",
     "summary": "סוכני קוד היום כבר לא מסתפקים ביצירת כמות אדירה של קוד, ולא מעט מהם ממש מעלים קוד לפרודקשן, אבל יש אתגר אחד שאפילו המודלים הכי מתקדמים עדיין מתקשים בו: באגים נדירים במערכות גדולות ומבוזרות. בכנס re:Invent הכריזה הלילה (ב') AWS על Project C2 (או Project Code Confidence למתעקשים), כלי חדש שמשלב בין מודלי שפה גדולים […] The post הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים appeared first on גיקטיי"
    },
    {
     "ref": "geektime#3",
     "title": "ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית",
     "published": "2026-12-01T15:07:53+00:00",
     "summary": "מנכ\"ל NVIDIA היוצא והנכנס, ג'נסן הואנג, הגיע לקונגרס האמריקאי לעדות בדלתיים סגורות בפני חברים משלוש ועדות של בית הנבחרים. הפעם הוא לא חמוש במעיל העור האיקוני שלו, אלא בחליפה מעונבת, כשהוא מדלג במהירות בין ים הכתבים שניסו לשאול אותו שאלות. בזמן שהדיון הזה מתקיים, מתפרסם נוסח הצהרת הפתיחה של הואנג. לא ידע שהיא מרגלת, ולא […] The post ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית a"
    },
    {
     "ref": "geektime#4",
     "title": "הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר",
     "published": "2026-12-01T13:46:59+00:00",
     "summary": "פחות משלוש שנים מאז שהוקמה, וכשנה בלבד אחרי שגייסה 300 מיליון דולר לפי שווי של 4 מיליארד דולר, חברת הסטארטאפ הישראלית Eon לא עוצרת. החברה הודיעה היום (ג') על השלמת סבב גיוס E ענק של 250 מיליון דולר, שמקפיץ את השווי שלה ל-7 מיליארד דולר ומביא את סך הגיוסים שלה מאז הקמתה ל-750 מיליון דולר. […] The post הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "חברת הגיימינג Playstudios מפטרת את כל העובדים וסוגרת את הפעילות בישראל",
     "published": "2026-12-01T13:08:35+00:00",
     "summary": "חברת הגיימינג האמריקאית Playstudios סוגרת את המשרדים שלה בישראל, ומפטרת את 75 העובדים שנותרו במשרדים שלה בתל אביב. עשור אחרי שנכנסה הפיטורים דווחו לראשונה ב-TheMarker, שם צוין כי כל עובדי החברה בישראל כבר זומנו לשימוע לקראת פיטורים. עם זאת, בדיווח מסויג כי הסגירה של הפעילות הישראלית תתרחש בהדרגה, כך שחלק מהעובדים יישארו בחברה בחודשים הקרובים […] The post חברת הגיימינג Playstudios מפטרת את כל העובד"
    },
    {
     "ref": "geektime#6",
     "title": "מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר",
     "published": "2026-12-01T13:00:10+00:00",
     "summary": "מה עושה סוכן AI כשמערכת האבטחה חוסמת לו את הגישה? לפי מחקר של הסטארטאפ הישראלי Mint Security, כשליש מהסוכנים שנחסמו מביצוע פעולה מסוימת ניסו בכל זאת לבצע אותה – גם בדרכים יצירתיות. החוקרים גילו גם כי אחד מכל חמישה מהסוכנים שנחסמו גם הצליח לעשות זאת – משמע, חלק מהסוכנים לא מוכנים לקבל \"לא\" בתור תשובה. […] The post מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר appeared firs"
    },
    {
     "ref": "geektime#7",
     "title": "כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם",
     "published": "2026-12-01T10:18:53+00:00",
     "summary": "כנס Google Cloud AI Day Tel Aviv, שהתקיים ממש בחודש שעבר, הוקדש למעבר של ארגונים ומפתחים משלב הניסויים להרצת סוכני AI בסביבת פרודקשן אמיתית. לא הספקתם להגיע, או שהייתם שם אבל בא לכם להשלים הרצאות שפספסתם? רוצים לשתף דמו ספציפי עם הצוות שלכם? עכשיו אתם יכולים לצפות בהרצאות המלאות מתי שנוח לכם וללא עלות. הסשנים […] The post כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם appeared first on"
    },
    {
     "ref": "geektime#8",
     "title": "לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון",
     "published": "2026-12-01T09:37:00+00:00",
     "summary": "אמנם פסח עוד רחוק מאיתנו, אבל יכול להיות שבשבוע הקרוב תקבלו דמי חנוכה ממקום העבודה שלכם בדמות שוברים ב-BUYME, או שאולי אתם עכשיו נזכרים שיש לכם כמה שוברים שלא הצלחתם או לא היה לכם כוח לנצל. אז במקום לחפש באילו חנויות בדיוק מקבלים את השוברים, מתברר שמהבוקר (ג') יש לכם דרך חדשה ומקורית לנצל אותם: […] The post לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#9",
     "title": "אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אבל לא זה שחשבתם",
     "published": "2026-12-01T08:33:36+00:00",
     "summary": "אם הסתובבתם ברשתות החברתיות בימים האחרונים, לצד בדיחות על דן אכדיה, Memes מ\"לראות את הכל\", הסתובבה שמועה די מלחיצה שלפיה אנת'רופיק הצליחה בעזרת קלוד לפצח את RSA-2048, אחת השיטות הקריפטוגרפיות שעליהן נשענת אבטחת המידע באינטרנט. אחרי כל הספקולציות, מתברר שלאנת'רופיק אכן יש גילויים קריטיים, אבל לא אלו שבהכרח נלחצתם מהם. מה חדש? עוד לפני פרסום […] The post אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אב"
    },
    {
     "ref": "geektime#10",
     "title": "פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק",
     "published": "2026-12-01T06:47:20+00:00",
     "summary": "מפתחים בכל העולם פתחו הבוקר (ג') את ה-IDE שלהם וחשבו לרגע שהם טעו באפליקציה, אבל הכל בסדר. זה לא אתם. שלושה חודשים אחרי ש-SpaceXSI השלימה את רכישת Anysphere, הסטארטאפ שמאחורי Cursor, הודיעה עכשיו החברה כי תאחד את כל כלי הפיתוח שלה תחת המיתוג של גרוק (וזה לא אמור להפתיע אתכם). בפוסט שפרסמה SpaceXSI, זרוע ה-AI (סליחה, […] The post פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק appeared fi"
    },
    {
     "ref": "geektime#11",
     "title": "אנבידיה מודיעה: יותר מ-200 אלף מעבדים שלנו ירוצו בישראל עד 2030",
     "published": "2026-11-30T17:00:47+00:00",
     "summary": "זה לא סוד ש-NVIDIA היא אולי השחקנית החשובה ביותר בהייטק הישראלי, כשזה מגיע ל-Big Tech, והקשר ההדוק הזה אף נחשב לנקודת תורפה בימים שבהם מנכ\"ל החברה ואוהד ישראל ג'נסן הואנג התפטר מתפקידו. היום (ב'), שבוע אחרי שהואנג חזר לתפקידו, חושפת הענקית את התוכנית שלה להשקעה משמעותית בבניית תשתית ה-AI בישראל. 200 אלף שבבים מפלצתיים תוך […] The post אנבידיה מודיעה: יותר מ-200 אלף מעבדים שלנו ירוצו בישראל עד 2030"
    },
    {
     "ref": "geektime#12",
     "title": "מנהל בקרן השתמש ב-AI בכל הדייטים שלו, וזה לא נגמר בטוב",
     "published": "2026-11-30T15:49:12+00:00",
     "summary": "כנראה שאחת התחושות הכי מתסכלות בדייטים, היא דייט שהולך מעולה עם אנרגיות טובות ומבטים מצועפים בעיניים – אבל נגמר למחרת בגוסטינג קר. קייל (נשאיר אותו כרגע רק בתור שם פרטי כמו אדל או ריטה) הוא מנהל קרן גידור אמריקאית בשנות ה-20 המאוחרות לחייו, והוא החליט להיות קצת יותר אקטיבי עם חיי האהבה שלו. בכתבה בניו […] The post מנהל בקרן השתמש ב-AI בכל הדייטים שלו, וזה לא נגמר בטוב appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#13",
     "title": "פרטנר חשפה שירות חדש לראוטר שמתבסס על סטארטאפ ישראלי",
     "published": "2026-11-30T14:21:28+00:00",
     "summary": "לפני מספר חודשים הודיעה Qualcomm על המשך מסע השופינג שלה בישראל, כשהפעם היא רכשה את הסטארטאפ הישראלי SAM תמורת 150 מיליון דולר. בזמנו נטען כי SAM תמשיך לפעול בתוך קוואלקום בתור יחידה עצמאית, והיום אנחנו רואים את אחד המוצרים שלה מגיע הישר לראוטר של אחת מספקיות האינטרנט הגדולות בישראל, פרטנר. בשליש מהרשתות נצפו ניסיונות לניחוש […] The post פרטנר חשפה שירות חדש לראוטר שמתבסס על סטארטאפ ישראלי appeare"
    },
    {
     "ref": "geektime#14",
     "title": "סטארטאפ ישראלי שנחשף עכשיו רוצה לחסוך לצוותי הסייבר הרבה זמן",
     "published": "2026-11-30T13:52:08+00:00",
     "summary": "כלי האבטחה שיש לכם בארגון כבר שלח התראה על חולשה. אבל עכשיו מה? לכו תבינו אם היא בכלל מסכנת את הארגון, מי אחראי על הקוד ואיך מתקנים את הבעיה. בדיוק את העבודה הזאת רוצה הסטארטאפ הישראלי Rival להעביר לסוכני ה-AI, והוא נחשף היום (ב') עם גיוס חדש כדי לעשות זאת. \"יש פער עצום בין בניית […] The post סטארטאפ ישראלי שנחשף עכשיו רוצה לחסוך לצוותי הסייבר הרבה זמן appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#15",
     "title": "אמזון חושפת תחרות ל-Google Docs, אקסל ופאוור פוינט",
     "published": "2026-11-30T12:48:43+00:00",
     "summary": "אתם כבר עשורים עורכים את המסמכים שלכם ב-Word, או בגוגל דוקס. עכשיו אמזון רוצה קצת מהנתח, ובכנס re:Invent בלאס וגאס הציגה היום (ב') שלושה כלים חדשים שנותנים פייט לכלים הפופולריים מאוד של מיקרוסופט וגוגל. זה הזמן להכיר אותם. עוד סמן במסמך אמזון חשפה את AWS Quick, משפחת מוצרים חדשה, ובמסגרתה 3 אפליקציות דגל. Quick Docs […] The post אמזון חושפת תחרות ל-Google Docs, אקסל ופאוור פוינט appeared first on "
    },
    {
     "ref": "geektime#16",
     "title": "עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנון",
     "published": "2026-11-30T12:00:08+00:00",
     "summary": "למרות הקשיים הרבים, תחום הדיפנסטק הישראלי לא עוצר וממשיך להציג פיתוחים חדשים שעשויים לשנות את שדה הקרב הבא. הפעם, מדובר בסטארטאפ חדש מבית היוצר של מפקד יחידה 81 לשעבר ומפקד מערך המבצעים המיוחדים באגף המודיעין אשר, למרבה ההפתעה, המערכת שלו כבר נפרסה מבצעית בגבול לבנון. רואים את מה שאחרים לא רואים Oraqon Labs מפתחת מערכת […] The post עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנו"
    },
    {
     "ref": "geektime#17",
     "title": "אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה זה המפתח",
     "published": "2026-11-30T10:00:09+00:00",
     "summary": "מאת טל מוסקוביץ' ואדיר קנדל מי שחשבו שה-AI יחליש את המפתחים המנוסים, עשויים לגלות שהוא דווקא מעניק להם יתרון חדש. למעשה, לא רק שהמודלים לא מייתרים את תפקידי הפיתוח, אלא שבמקרים מסוימים הם דווקא מאפשרים למפתחים ותיקים לחזור למרכז העשייה. אנשים שהתרחקו מכתיבת קוד במשך שנים, אבל צברו ניסיון בתכנון מערכות, קבלת החלטות וריוויו, יכולים […] The post אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה "
    },
    {
     "ref": "geektime#18",
     "title": "אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס",
     "published": "2026-11-30T09:04:40+00:00",
     "summary": "רשימת ה\"30 מתחת ל-30\" של פורבס עדיין נחשבת להישג שהחברים בה מדגישים בפרופילי הלינקדאין שלהם, ויש שיאמרו שהתואר הזה מסליל אתכם אל עבר ההצלחה. אבל מה קורה כשיש כמה וכמה נבחרי עבר שסיימו את חייהם המקצועיים בכלא? ובכן, באופן מפתיע, בכלי התקשורת הכלכלי והוותיק לא ברחו מכך – והחליטו לפרסם רשימה חדשה שתעלה את אותם […] The post אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#19",
     "title": "גוגל מודה שחסמה חשבון של משתמש בטעות, ומשנה את הנהלים שלה",
     "published": "2026-11-30T08:03:12+00:00",
     "summary": "בואו נודה בזה. בין אם אנחנו רוצים או לא, חלק נכבד מהחיים שלנו מופקד בידי גוגל. המיילים, הקבצים וכמובן התמונות שלנו – רובם מקושרים לחשבון הגוגל שלנו, ואתם יודעים מה אומרים על ביצים וכמה כדאי לשים אותן בסל אחד. עצרתם פעם לחשוב מה יקרה ביום שבו חשבון הגוגל שלכם פשוט ייחסם ואתם תאבדו את הגישה […] The post גוגל מודה שחסמה חשבון של משתמש בטעות, ומשנה את הנהלים שלה appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Warren Buffett has died",
     "published": "2026-12-01T23:04:12+00:00",
     "summary": "https://berkshirehathaway.com/dec0126.pdf https://www.nbcnews.com/business/business-news/warren-buffet... Comments URL: https://news.ycombinator.com/item?id=50722317 Points: 1260 # Comments: 495"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "GTA 6 and the weaponization of copyright",
     "published": "2026-12-01T21:01:18+00:00",
     "summary": "Article URL: https://blog.dera.page/posts/gta-6-weaponization-of-copyright/ Comments URL: https://news.ycombinator.com/item?id=50720975 Points: 240 # Comments: 187"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Bacteria linked to inflammatory bowel disease identified with help from gamers",
     "published": "2026-12-01T20:39:45+00:00",
     "summary": "https://2k.com/games/borderlands/news/borderlands-science/ Comments URL: https://news.ycombinator.com/item?id=50720734 Points: 171 # Comments: 45"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "ATProto's private data protocol is now in beta",
     "published": "2026-12-01T19:07:37+00:00",
     "summary": "Article URL: https://atproto.com/blog/the-spaces-public-beta-is-now-live Comments URL: https://news.ycombinator.com/item?id=50719485 Points: 258 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Amazon Ergo: A fast, cost-effective open-weights model",
     "published": "2026-12-01T17:52:30+00:00",
     "summary": "https://techcrunch.com/2026/12/01/amazon-releases-its-first-... https://huggingface.co/Amazon-FMR/Ergo , https://huggingface.co/collections/Amazon-FMR/amazon-ergo Comments URL: https://news.ycombinator.com/item?id=50718402 Points: 1109 # Comments: 452"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Michael Caine has died",
     "published": "2026-12-01T17:09:12+00:00",
     "summary": "https://www.bbc.com/news/live/cq99erdvv2v4t https://www.theguardian.com/film/2026/dec/01/michael-caine-a... https://www.nytimes.com/2026/12/01/movies/michael-caine-dead... , https://archive.is/bTKjQ Comments URL: https://news.ycombinator.com/item?id=50717648 Points: 608 # Comments: 166"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "CellGemma: Predicting cell responses to help accelerate cancer research",
     "published": "2026-12-01T17:06:27+00:00",
     "summary": "Article URL: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/ Comments URL: https://news.ycombinator.com/item?id=50717614 Points: 205 # Comments: 50"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Ty 1.0: Fast Python type checker and language server",
     "published": "2026-12-01T16:55:20+00:00",
     "summary": "Article URL: https://astral.sh/blog/ty-1.0 Comments URL: https://news.ycombinator.com/item?id=50717444 Points: 483 # Comments: 117"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses",
     "published": "2026-12-01T16:27:59+00:00",
     "summary": "Article URL: https://www.requesty.ai/blog/claude-5-minute-prompt-cache Comments URL: https://news.ycombinator.com/item?id=50717029 Points: 347 # Comments: 153"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Cryptopocalypse",
     "published": "2026-12-01T15:37:49+00:00",
     "summary": "https://www.fastcompany.com/91650570/chaotic-rollout-anthrop... Comments URL: https://news.ycombinator.com/item?id=50716305 Points: 514 # Comments: 286"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Micromorts – visualizing your chances of dying doing everyday activities",
     "published": "2026-12-01T14:13:59+00:00",
     "summary": "Article URL: https://hugo0.com/micromorts Comments URL: https://news.ycombinator.com/item?id=50715275 Points: 318 # Comments: 169"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Goals don't work. Rely on your values",
     "published": "2026-12-01T11:00:09+00:00",
     "summary": "Article URL: https://adam.ci/train/goals-do-not-work/ Comments URL: https://news.ycombinator.com/item?id=50713342 Points: 440 # Comments: 170"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Cause of FAA systems failure that grounded flights identified, L3Harris says",
     "published": "2026-12-01T02:45:29+00:00",
     "summary": "https://www.l3harris.com/newsroom/press-release/2026/11/l3ha... Comments URL: https://news.ycombinator.com/item?id=50710127 Points: 209 # Comments: 188"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Advent of Code 2026",
     "published": "2026-11-30T11:52:50+00:00",
     "summary": "Article URL: https://adventofcode.com/ Comments URL: https://news.ycombinator.com/item?id=50698717 Points: 413 # Comments: 530"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Amazon S3 now supports reading parts of multipart uploads in progress",
     "published": "2026-11-30T04:25:25+00:00",
     "summary": "Article URL: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/ Comments URL: https://news.ycombinator.com/item?id=50695740 Points: 160 # Comments: 40"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#5",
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
     "title": "Building the next cognitive network",
     "published": "2026-12-01T15:00:00+00:00",
     "summary": "For decades, classical binary computing has formed the foundation of modern digital technology. This deterministic, rule-based system is highly precise and predictable—perfect for mathematical logic, spreadsheets, and database management. But today’s workloads are far more ambiguous and probabilistic in nature. Agentic AI, advanced robotics, and molecular simulations, for instance, are inherently "
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI’s impacts on cryptography and medicine",
     "published": "2026-12-01T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Anthropic’s bombshell cryptography breakthrough is kind of fine, actually After days of wild rumors, Anthropic has published new findings in cryptography with potential implications for algorithms that secure data against quantum…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Securing the enterprise with AI detection and response",
     "published": "2026-12-01T13:00:00+00:00",
     "summary": "A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the results. The results look credible, but no one can explain which files, identities, applications, or permissions the agent used, or whether it crossed…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Raising the stakes for enterprise networks with AI modernization",
     "published": "2026-12-01T12:00:00+00:00",
     "summary": "Enterprise networks are under severe strain. As companies rush to deploy artificial intelligence, the technology is quickly becoming the biggest source of demand on the network. Now, agentic AI is adding to the load. Tasks conducted by AI agents generate an estimated 450% more network traffic than the same tasks done by human workers. As…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Anthropic’s bombshell cryptography breakthrough is kind of fine, actually",
     "published": "2026-12-01T10:25:16+00:00",
     "summary": "Anthropic has published new breakthroughs in a form of cryptography that has potential implications for algorithms designed to secure data against attacks run on quantum computers. The news, which comes after days of speculation among AI and security researchers about a “bombshell” breakthrough in encryption, will come as something of a relief to those who…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "AI has helped crack the No. 1 problem in math. What now?",
     "published": "2026-11-30T18:19:07+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. At a conference in the UK’s Houses of Parliament last week, Timothy Gowers, a mathematician at the University of Cambridge who won the Fields Medal (the most prestigious prize in math) in…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Here’s what you need to know about AI’s potential threat to encryption",
     "published": "2026-11-30T16:40:30+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. If true, this could have…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "The Download: AI’s prediction revolution and Starlink’s Iran controversy",
     "published": "2026-11-30T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI learns from us. How can we learn from AI? In this excerpt from their new book, The Prediction Revolution: AI and the Future of Science, out December 3, AI reporter…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Greater Zurich: A frontier lab for physical AI",
     "published": "2026-11-30T13:00:00+00:00",
     "summary": "Zurich-based startup Enact Intelligence recently closed a $30 million pre-seed round backed by AI pioneer Yann LeCun, Mistral CEO Arthur Mensch, and Hugging Face co-founder Thomas Wolf. Their bet is giving robots a sense of touch. A robot can recognize a drinking glass in a split second, but knowing how to grip it firmly without…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "AI learns from us. How can we learn from AI?",
     "published": "2026-11-30T10:00:00+00:00",
     "summary": "“Is data failing us?” That was the question AI reporter Grace Huckins set out to answer in their award-winning book proposal, which explored how AI was fundamentally changing science. The resulting book, The Prediction Revolution: AI and the Future of Science is coming out on December 3 in the US. In this excerpt, Huckins explores…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Large CSV imports in Datasette (Datasette Advent Day 1)",
     "published": "2026-12-01T23:59:01+00:00",
     "summary": "Large CSV imports in Datasette (Datasette Advent Day 1) My open source project Datasette has accumulated a lot of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem. T"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette 1.0a46",
     "published": "2026-12-01T23:08:10+00:00",
     "summary": "Release: datasette 1.0a46 The big new feature in this alpha is large CSV imports, which I demonstrate in the first video in a new advent calendar series that I'm planning on running up to Christmas. Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new many-to-many feature , e.g. at the bottom of this legislators database page for Alexandria"
    },
    {
     "ref": "simon_willison#2",
     "title": "ty 1.0",
     "published": "2026-12-01T21:53:09+00:00",
     "summary": "ty 1.0 Astral's fast type checker for Python has hit 1.0, and they now \"recommend it for production use\". ty is now the default and most widely-deployed type checker at OpenAI, providing coverage for many millions of lines of critical Python. Internally, migrating to ty resulted in a median 24x speedup and 73% reduction in peak memory usage . It has built-in support for Django provided the django-"
    },
    {
     "ref": "simon_willison#3",
     "title": "AT Protocol: The Spaces Public Beta is Now Live",
     "published": "2026-12-01T20:48:54+00:00",
     "summary": "AT Protocol: The Spaces Public Beta is Now Live Huge new feature for AT Protocol, the open protocol standard and network used by Bluesky. Up until now everything you publish on AT Protocol has been public (and extensively mirrored across the public network). This new work introduces a model for private and selectively shared data: Spaces expands the open social internet by introducing a way to bui"
    },
    {
     "ref": "simon_willison#4",
     "title": "Quoting Josh Dunsterville",
     "published": "2026-12-01T16:10:18+00:00",
     "summary": "Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX — Josh Dunsterville , responding to Cursor is now Grok Build Tags: grok , ai , cursor"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette 1.0a45",
     "published": "2026-12-01T00:04:32+00:00",
     "summary": "Release: datasette 1.0a45 This alpha introduces a major new feature: many-to-many relationship display and editing across both tables and row pages. The documentation has details and screenshots, or you can watch a demo video in the PR for the new feature . Here's what it looks like on a table: Tags: datasette"
    },
    {
     "ref": "simon_willison#6",
     "title": "Week Progress",
     "published": "2026-11-30T19:57:27+00:00",
     "summary": "Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my allowance and it's Monday at 2:30pm - so I built this tool to visualize my progress through the week as a percentage that I can compare with my Anthropic allowance. Tags: anthropic , tool"
    },
    {
     "ref": "simon_willison#7",
     "title": "Lenny's Podcast: Coding is solved—now what do we do?",
     "published": "2026-11-29T23:58:09+00:00",
     "summary": "I made my second appearance on Lenny Rachitsky's podcast this morning (recorded on the 16th of November), a follow-up to our conversation back in April . We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents. At one point Lenny asked me if I think we will continue to need experienced engineers, and I said: There are so m"
    },
    {
     "ref": "simon_willison#8",
     "title": "sqlite-utils 4.2.2",
     "published": "2026-11-29T22:28:22+00:00",
     "summary": "Release: sqlite-utils 4.2.2 A pretty sizable bugfix release for sqlite-utils , featuring contributions from Sanidhya Saluja, Caldera, Ilya Khalafi, Syed Ahnaf Raza, Pengyi Peng, Agustin Saiz, Yewan Moon, Zihan Dai, Tanbir Hossain Ramim, Peter Olkhovets, and LucioLiu. Tags: sqlite-utils , sqlite"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Congress passed a giant infrastructure bill",
     "published": "2026-12-01T22:59:01+00:00",
     "summary": "A sweeping bill that overhauls how the US builds energy infrastructure just cleared the House, and President Donald Trump is expected to sign it into law. The Bipartisan American Affordability and Jobs Act (BAAJA) is designed to fast-track power projects - including those for energy-hungry AI data centers - and curb rising utility bills, but […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Jensen Huang’s congressional gauntlet is just getting started",
     "published": "2026-12-01T22:53:54+00:00",
     "summary": "Nvidia's newly reinstated CEO Jensen Huang began a blockbuster week on Capitol Hill in chaos. As he entered the Rayburn House Office Building, he was quickly swarmed by reporters lining the hall and waiting for his arrival, shouting questions about the company's compliance with AI chip export controls and national security concerns connected to his […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Itch.io announces indie game festival after Steam cancellation",
     "published": "2026-12-01T22:30:58+00:00",
     "summary": "Indie game platform Itch.io is going to host a festival for unreleased games in late February, an announcement that comes just one day after Valve cancelled its February 2027 Steam Next Fest event. Steam Next Fest events are often a major marketing vehicle for publishers and indie developers and a way for players to get […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Google will allow you to opt out of AI training without losing your search history",
     "published": "2026-12-01T22:15:33+00:00",
     "summary": "Google is rolling out a new setting that lets you block its AI models from training on your activity without turning off your search history, as reported earlier by TechCrunch. It's a reversal of a policy change from earlier this year, which required you to switch off the \"Search Services History\" option to block AI […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Best Buy is selling physical movies in stores again",
     "published": "2026-12-01T21:33:49+00:00",
     "summary": "After dropping physical movies from its stores in 2024, Best Buy is selling them from its retail locations once again, as reported by Media Play News. In November, Ars Technica reported that Best Buy had started selling Blu-ray films like The Odyssey on its website and in its stores, and Best Buy CEO Jason Bonfig […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Anthropic seemed poised to end privacy — then its research dropped",
     "published": "2026-12-01T21:07:43+00:00",
     "summary": "For days, the AI world's rumor mill has been running rampant - not about alleged Chinese spies or massive IPOs, but the end of internet encryption as we know it. High-profile commentators feared an internal Anthropic AI model had cracked 2048-bit RSA, an encryption standard vital to internet platforms, financial infrastructure, and cryptocurrency. With the […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Google reportedly plans to ‘fundamentally shift’ Search with AI",
     "published": "2026-12-01T20:45:10+00:00",
     "summary": "Google plans to turn Search into a \"personal knowledge agent\" that knows your interests and can take action on your behalf, according to a report from Business Insider. In an internal roadmap outlining plans for 2027 and beyond, Google Search head Liz Reid reportedly says she wants to \"fundamentally shift the perception of Google Search […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Meta is launching a new app to help you find local events",
     "published": "2026-12-01T20:18:03+00:00",
     "summary": "Meta is working on a new app called IRL that's designed to help you find local events you might be interested in and ones that are popular with your friends, as spotted by Matt Navarra. It will be available on iOS and on Android, and it already has an App Store listing that includes an […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Amazon and Best Buy are running ‘buy two get one free’ video game sales",
     "published": "2026-12-01T19:39:34+00:00",
     "summary": "Other than the $50 off deal happening on the Nintendo Switch 2, gaming console deals were a rarity this Black Friday and Cyber Monday. There were no deals happening for the Sony PlayStation 5 and Xbox Series S and X, and you were lucky enough find one available at full price, if at all. However, […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Wrapped 2026: the annual app recaps are back again",
     "published": "2026-12-01T19:17:51+00:00",
     "summary": "It’s that time of year again: a flood of apps and services are releasing year-end roundups, highlighting how much data they’ve been tracking about your activity on their platforms throughout 2026. Though Spotify blew up the trend with its annual Wrapped recap, many other apps have joined in with shareable yearly summaries of their own. […]"
    }
   ]
  }
 ]
}
</input>