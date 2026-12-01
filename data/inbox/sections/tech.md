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
     "title": "Jensen Huang doesn't think he gave secret info to Chinese spy, he tells Congress",
     "published": "2026-12-01T18:40:54+00:00",
     "summary": "CEO faces lawmakers in closed-door meeting after controversial return to Nvidia."
    },
    {
     "ref": "ars_technica#1",
     "title": "Best Buy confirms Blu-ray discs are returning to most of its stores",
     "published": "2026-12-01T18:30:04+00:00",
     "summary": "Best Buy said it would stop selling physical movie discs in 2024."
    },
    {
     "ref": "ars_technica#2",
     "title": "Behold, the trailer for Amazon MGM's live-action Voltron",
     "published": "2026-12-01T18:07:21+00:00",
     "summary": "\"Five champions to guard against evil and fashion a titan to stand before the most dire of threats.\""
    },
    {
     "ref": "ars_technica#3",
     "title": "RFK Jr. announces MAHA mom will take over at FDA as acting commissioner",
     "published": "2026-12-01T17:32:56+00:00",
     "summary": "Sara Brenner has experience at the FDA but shares Kennedy's anti-vaccine views."
    },
    {
     "ref": "ars_technica#4",
     "title": "Is accountability coming for Trump administration's war on science?",
     "published": "2026-12-01T15:14:44+00:00",
     "summary": "Ars talks to Rep. Zoe Lofgren, who's in line to chair the House Science Committee."
    },
    {
     "ref": "ars_technica#5",
     "title": "Earth just spent a full week above 2° C of warming for the first time",
     "published": "2026-12-01T14:15:12+00:00",
     "summary": "A warming planet crosses a troubling new temperature milestone."
    },
    {
     "ref": "ars_technica#6",
     "title": "VMware migration reduces Romanoff Renovations' IT costs by 40 percent",
     "published": "2026-11-30T23:29:26+00:00",
     "summary": "\"We made our accounting folks extremely ecstatic.\""
    },
    {
     "ref": "ars_technica#7",
     "title": "February's Steam Next Fest is canceled as Valve is swamped by AI slop",
     "published": "2026-11-30T22:19:21+00:00",
     "summary": "Platform review process can't keep up with \"the recent substantial increase in games.\""
    },
    {
     "ref": "ars_technica#8",
     "title": "China’s new export rules may block US access to robotics hardware",
     "published": "2026-11-30T22:07:30+00:00",
     "summary": "US companies like Tesla still depend heavily on China’s robotics supply chain."
    },
    {
     "ref": "ars_technica#9",
     "title": "Apple launches its first (RED) products in three years",
     "published": "2026-11-30T21:27:12+00:00",
     "summary": "(RED) Apple products return for World AIDS day."
    },
    {
     "ref": "ars_technica#10",
     "title": "Amazon takes another shot at productivity software, this time with AI agents",
     "published": "2026-11-30T20:13:36+00:00",
     "summary": "AI agents can make edits, leave comments on documents, spreadsheets, presentations."
    },
    {
     "ref": "ars_technica#11",
     "title": "The best Black Friday deals Ars could find, updated for Cyber Monday",
     "published": "2026-11-30T19:45:37+00:00",
     "summary": "Perhaps some commerce to help all the Turkey Day leftovers go down easier?"
    },
    {
     "ref": "ars_technica#12",
     "title": "Trump FCC chair shrugs off ABC's court win, vows to keep punishing TV networks",
     "published": "2026-11-30T19:38:05+00:00",
     "summary": "FCC targeting TV broadcasters \"on dozens of different fronts,\" Brendan Carr says."
    },
    {
     "ref": "ars_technica#13",
     "title": "Nvidia pressured to release Trump transcript before Congress grills Jensen Huang",
     "published": "2026-11-30T18:28:09+00:00",
     "summary": "Jensen Huang faces lawmakers who suspect he sold out US for Nvidia’s gain."
    },
    {
     "ref": "ars_technica#14",
     "title": "The Star Wars: Starfighter teaser is finally here",
     "published": "2026-11-30T18:18:28+00:00",
     "summary": "Gosling plays a cynical rogue with a mysterious past \"on a crash course with destiny.\""
    },
    {
     "ref": "ars_technica#15",
     "title": "Google announces expansion of SMS verification to unlock suspended accounts",
     "published": "2026-11-30T17:39:34+00:00",
     "summary": "Someone's account got suspended. Google moved quickly to clear Antigravity's good name."
    },
    {
     "ref": "ars_technica#16",
     "title": "Anthropic delays AI model training to address safety, \"self improvement\" concerns",
     "published": "2026-11-30T17:22:08+00:00",
     "summary": "And a new 14-day waiting period is meant to impose a \"speed limit\" on AI \"self-improvement.\""
    },
    {
     "ref": "ars_technica#17",
     "title": "F1 in Qatar: You can tell this track was made for motorbikes",
     "published": "2026-11-30T16:31:39+00:00",
     "summary": "George Russell’s yearlong streak of miserable luck continued in Qatar."
    },
    {
     "ref": "ars_technica#18",
     "title": "OpenAI says Apple is trying to crush its hardware ambitions",
     "published": "2026-11-30T14:40:03+00:00",
     "summary": "The former AI partners are trading accusations as they prepare to compete in hardware."
    },
    {
     "ref": "ars_technica#19",
     "title": "After 15 months with GrapheneOS, I won't go back to stock Android",
     "published": "2026-11-30T12:00:18+00:00",
     "summary": "It's not for everyone, but GrapheneOS isn't as much of a compromise as you might think."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו",
     "published": "2026-12-01T17:26:41+00:00",
     "summary": "מוצרים רבים מגיעים עם מדבקות או חוברות הוראות שעל גביהן מודפס קוד QR שאמור לסייע לכם במקרה של תמיכה טכנית או התקנה. אבל עצרתם פעם לחשוב לאן קוד ה-QR הזה עשוי להפנות אתכם? משתמשי מדפסות של Xerox גילו שהוא מוביל אותם לאתר שאפשר לומר בעדינות שלא כלל הנחיות לטיפול בנייר שנתקע. אז איך זה קרה? […] The post זירוקס הדביקה קוד QR על המדפסות שלה. הבעיה? הוא מפנה לאתר פורנו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#1",
     "title": "הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים",
     "published": "2026-12-01T16:02:39+00:00",
     "summary": "סוכני קוד היום כבר לא מסתפקים ביצירת כמות אדירה של קוד, ולא מעט מהם ממש מעלים קוד לפרודקשן, אבל יש אתגר אחד שאפילו המודלים הכי מתקדמים עדיין מתקשים בו: באגים נדירים במערכות גדולות ומבוזרות. בכנס re:Invent הכריזה הלילה (ב') AWS על Project C2 (או Project Code Confidence למתעקשים), כלי חדש שמשלב בין מודלי שפה גדולים […] The post הכלי החדש של AWS מוצא באגים שסוכני ה-AI מפספסים appeared first on גיקטיי"
    },
    {
     "ref": "geektime#2",
     "title": "ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית",
     "published": "2026-12-01T15:07:53+00:00",
     "summary": "מנכ\"ל NVIDIA היוצא והנכנס, ג'נסן הואנג, הגיע לקונגרס האמריקאי לעדות בדלתיים סגורות בפני חברים משלוש ועדות של בית הנבחרים. הפעם הוא לא חמוש במעיל העור האיקוני שלו, אלא בחליפה מעונבת, כשהוא מדלג במהירות בין ים הכתבים שניסו לשאול אותו שאלות. בזמן שהדיון הזה מתקיים, מתפרסם נוסח הצהרת הפתיחה של הואנג. לא ידע שהיא מרגלת, ולא […] The post ג'נסן הואנג בחקירת הקונגרס: לא ידעתי שאליס הואנג היא מרגלת סינית a"
    },
    {
     "ref": "geektime#3",
     "title": "הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר",
     "published": "2026-12-01T13:46:59+00:00",
     "summary": "פחות משלוש שנים מאז שהוקמה, וכשנה בלבד אחרי שגייסה 300 מיליון דולר לפי שווי של 4 מיליארד דולר, חברת הסטארטאפ הישראלית Eon לא עוצרת. החברה הודיעה היום (ג') על השלמת סבב גיוס E ענק של 250 מיליון דולר, שמקפיץ את השווי שלה ל-7 מיליארד דולר ומביא את סך הגיוסים שלה מאז הקמתה ל-750 מיליון דולר. […] The post הסטארטאפ Eon עוד לא חגג 3 שנים, וכבר שווה 7 מיליארד דולר appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "חברת הגיימינג Playstudios מפטרת את כל העובדים וסוגרת את הפעילות בישראל",
     "published": "2026-12-01T13:08:35+00:00",
     "summary": "חברת הגיימינג האמריקאית Playstudios סוגרת את המשרדים שלה בישראל, ומפטרת את 75 העובדים שנותרו במשרדים שלה בתל אביב. עשור אחרי שנכנסה הפיטורים דווחו לראשונה ב-TheMarker, שם צוין כי כל עובדי החברה בישראל כבר זומנו לשימוע לקראת פיטורים. עם זאת, בדיווח מסויג כי הסגירה של הפעילות הישראלית תתרחש בהדרגה, כך שחלק מהעובדים יישארו בחברה בחודשים הקרובים […] The post חברת הגיימינג Playstudios מפטרת את כל העובד"
    },
    {
     "ref": "geektime#5",
     "title": "מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר",
     "published": "2026-12-01T13:00:10+00:00",
     "summary": "מה עושה סוכן AI כשמערכת האבטחה חוסמת לו את הגישה? לפי מחקר של הסטארטאפ הישראלי Mint Security, כשליש מהסוכנים שנחסמו מביצוע פעולה מסוימת ניסו בכל זאת לבצע אותה – גם בדרכים יצירתיות. החוקרים גילו גם כי אחד מכל חמישה מהסוכנים שנחסמו גם הצליח לעשות זאת – משמע, חלק מהסוכנים לא מוכנים לקבל \"לא\" בתור תשובה. […] The post מה קורה כשסוכן AI מסרב לקבל \"לא\"? מינט הישראלית נחשפת עם 35 מיליון דולר appeared firs"
    },
    {
     "ref": "geektime#6",
     "title": "כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם",
     "published": "2026-12-01T10:18:53+00:00",
     "summary": "כנס Google Cloud AI Day Tel Aviv, שהתקיים ממש בחודש שעבר, הוקדש למעבר של ארגונים ומפתחים משלב הניסויים להרצת סוכני AI בסביבת פרודקשן אמיתית. לא הספקתם להגיע, או שהייתם שם אבל בא לכם להשלים הרצאות שפספסתם? רוצים לשתף דמו ספציפי עם הצוות שלכם? עכשיו אתם יכולים לצפות בהרצאות המלאות מתי שנוח לכם וללא עלות. הסשנים […] The post כל ההרצאות מ-Google Cloud AI Day זמינות עכשיו לצפייה בחינם appeared first on"
    },
    {
     "ref": "geektime#7",
     "title": "לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון",
     "published": "2026-12-01T09:37:00+00:00",
     "summary": "אמנם פסח עוד רחוק מאיתנו, אבל יכול להיות שבשבוע הקרוב תקבלו דמי חנוכה ממקום העבודה שלכם בדמות שוברים ב-BUYME, או שאולי אתם עכשיו נזכרים שיש לכם כמה שוברים שלא הצלחתם או לא היה לכם כוח לנצל. אז במקום לחפש באילו חנויות בדיוק מקבלים את השוברים, מתברר שמהבוקר (ג') יש לכם דרך חדשה ומקורית לנצל אותם: […] The post לראשונה: השוברים שקיבלתם יכולים להפוך להשקעה בשוק ההון appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אבל לא זה שחשבתם",
     "published": "2026-12-01T08:33:36+00:00",
     "summary": "אם הסתובבתם ברשתות החברתיות בימים האחרונים, לצד בדיחות על דן אכדיה, Memes מ\"לראות את הכל\", הסתובבה שמועה די מלחיצה שלפיה אנת'רופיק הצליחה בעזרת קלוד לפצח את RSA-2048, אחת השיטות הקריפטוגרפיות שעליהן נשענת אבטחת המידע באינטרנט. אחרי כל הספקולציות, מתברר שלאנת'רופיק אכן יש גילויים קריטיים, אבל לא אלו שבהכרח נלחצתם מהם. מה חדש? עוד לפני פרסום […] The post אנת'רופיק באמת פיצחה פרוטוקול אבטחה קריטי, אב"
    },
    {
     "ref": "geektime#9",
     "title": "פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק",
     "published": "2026-12-01T06:47:20+00:00",
     "summary": "מפתחים בכל העולם פתחו הבוקר (ג') את ה-IDE שלהם וחשבו לרגע שהם טעו באפליקציה, אבל הכל בסדר. זה לא אתם. שלושה חודשים אחרי ש-SpaceXSI השלימה את רכישת Anysphere, הסטארטאפ שמאחורי Cursor, הודיעה עכשיו החברה כי תאחד את כל כלי הפיתוח שלה תחת המיתוג של גרוק (וזה לא אמור להפתיע אתכם). בפוסט שפרסמה SpaceXSI, זרוע ה-AI (סליחה, […] The post פתחתם את Cursor הבוקר והתבלבלתם? זה לא אתם, זה אילון מאסק appeared fi"
    },
    {
     "ref": "geektime#10",
     "title": "אנבידיה מודיעה: יותר מ-200 אלף מעבדים שלנו ירוצו בישראל עד 2030",
     "published": "2026-11-30T17:00:47+00:00",
     "summary": "זה לא סוד ש-NVIDIA היא אולי השחקנית החשובה ביותר בהייטק הישראלי, כשזה מגיע ל-Big Tech, והקשר ההדוק הזה אף נחשב לנקודת תורפה בימים שבהם מנכ\"ל החברה ואוהד ישראל ג'נסן הואנג התפטר מתפקידו. היום (ב'), שבוע אחרי שהואנג חזר לתפקידו, חושפת הענקית את התוכנית שלה להשקעה משמעותית בבניית תשתית ה-AI בישראל. 200 אלף שבבים מפלצתיים תוך […] The post אנבידיה מודיעה: יותר מ-200 אלף מעבדים שלנו ירוצו בישראל עד 2030"
    },
    {
     "ref": "geektime#11",
     "title": "מנהל בקרן השתמש ב-AI בכל הדייטים שלו, וזה לא נגמר בטוב",
     "published": "2026-11-30T15:49:12+00:00",
     "summary": "כנראה שאחת התחושות הכי מתסכלות בדייטים, היא דייט שהולך מעולה עם אנרגיות טובות ומבטים מצועפים בעיניים – אבל נגמר למחרת בגוסטינג קר. קייל (נשאיר אותו כרגע רק בתור שם פרטי כמו אדל או ריטה) הוא מנהל קרן גידור אמריקאית בשנות ה-20 המאוחרות לחייו, והוא החליט להיות קצת יותר אקטיבי עם חיי האהבה שלו. בכתבה בניו […] The post מנהל בקרן השתמש ב-AI בכל הדייטים שלו, וזה לא נגמר בטוב appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#12",
     "title": "פרטנר חשפה שירות חדש לראוטר שמתבסס על סטארטאפ ישראלי",
     "published": "2026-11-30T14:21:28+00:00",
     "summary": "לפני מספר חודשים הודיעה Qualcomm על המשך מסע השופינג שלה בישראל, כשהפעם היא רכשה את הסטארטאפ הישראלי SAM תמורת 150 מיליון דולר. בזמנו נטען כי SAM תמשיך לפעול בתוך קוואלקום בתור יחידה עצמאית, והיום אנחנו רואים את אחד המוצרים שלה מגיע הישר לראוטר של אחת מספקיות האינטרנט הגדולות בישראל, פרטנר. בשליש מהרשתות נצפו ניסיונות לניחוש […] The post פרטנר חשפה שירות חדש לראוטר שמתבסס על סטארטאפ ישראלי appeare"
    },
    {
     "ref": "geektime#13",
     "title": "סטארטאפ ישראלי שנחשף עכשיו רוצה לחסוך לצוותי הסייבר הרבה זמן",
     "published": "2026-11-30T13:52:08+00:00",
     "summary": "כלי האבטחה שיש לכם בארגון כבר שלח התראה על חולשה. אבל עכשיו מה? לכו תבינו אם היא בכלל מסכנת את הארגון, מי אחראי על הקוד ואיך מתקנים את הבעיה. בדיוק את העבודה הזאת רוצה הסטארטאפ הישראלי Rival להעביר לסוכני ה-AI, והוא נחשף היום (ב') עם גיוס חדש כדי לעשות זאת. \"יש פער עצום בין בניית […] The post סטארטאפ ישראלי שנחשף עכשיו רוצה לחסוך לצוותי הסייבר הרבה זמן appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#14",
     "title": "אמזון חושפת תחרות ל-Google Docs, אקסל ופאוור פוינט",
     "published": "2026-11-30T12:48:43+00:00",
     "summary": "אתם כבר עשורים עורכים את המסמכים שלכם ב-Word, או בגוגל דוקס. עכשיו אמזון רוצה קצת מהנתח, ובכנס re:Invent בלאס וגאס הציגה היום (ב') שלושה כלים חדשים שנותנים פייט לכלים הפופולריים מאוד של מיקרוסופט וגוגל. זה הזמן להכיר אותם. עוד סמן במסמך אמזון חשפה את AWS Quick, משפחת מוצרים חדשה, ובמסגרתה 3 אפליקציות דגל. Quick Docs […] The post אמזון חושפת תחרות ל-Google Docs, אקסל ופאוור פוינט appeared first on "
    },
    {
     "ref": "geektime#15",
     "title": "עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנון",
     "published": "2026-11-30T12:00:08+00:00",
     "summary": "למרות הקשיים הרבים, תחום הדיפנסטק הישראלי לא עוצר וממשיך להציג פיתוחים חדשים שעשויים לשנות את שדה הקרב הבא. הפעם, מדובר בסטארטאפ חדש מבית היוצר של מפקד יחידה 81 לשעבר ומפקד מערך המבצעים המיוחדים באגף המודיעין אשר, למרבה ההפתעה, המערכת שלו כבר נפרסה מבצעית בגבול לבנון. רואים את מה שאחרים לא רואים Oraqon Labs מפתחת מערכת […] The post עוד לפני שנחשף, הסטארטאפ של מפקד יחידה 81 לשעבר כבר פעל בגבול לבנו"
    },
    {
     "ref": "geektime#16",
     "title": "אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה זה המפתח",
     "published": "2026-11-30T10:00:09+00:00",
     "summary": "מאת טל מוסקוביץ' ואדיר קנדל מי שחשבו שה-AI יחליש את המפתחים המנוסים, עשויים לגלות שהוא דווקא מעניק להם יתרון חדש. למעשה, לא רק שהמודלים לא מייתרים את תפקידי הפיתוח, אלא שבמקרים מסוימים הם דווקא מאפשרים למפתחים ותיקים לחזור למרכז העשייה. אנשים שהתרחקו מכתיבת קוד במשך שנים, אבל צברו ניסיון בתכנון מערכות, קבלת החלטות וריוויו, יכולים […] The post אייג'נטים, אייג'נטים, אבל אם תהיה תקלה, מי שיקום בלילה "
    },
    {
     "ref": "geektime#17",
     "title": "אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס",
     "published": "2026-11-30T09:04:40+00:00",
     "summary": "רשימת ה\"30 מתחת ל-30\" של פורבס עדיין נחשבת להישג שהחברים בה מדגישים בפרופילי הלינקדאין שלהם, ויש שיאמרו שהתואר הזה מסליל אתכם אל עבר ההצלחה. אבל מה קורה כשיש כמה וכמה נבחרי עבר שסיימו את חייהם המקצועיים בכלא? ובכן, באופן מפתיע, בכלי התקשורת הכלכלי והוותיק לא ברחו מכך – והחליטו לפרסם רשימה חדשה שתעלה את אותם […] The post אלה הנוכלים שהסתננו לרשימת \"30 מתחת ל-30\" של פורבס appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#18",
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
     "title": "Michael Caine Has Died",
     "published": "2026-12-01T17:56:29+00:00",
     "summary": "http://archive.is/bTKjQ Comments URL: https://news.ycombinator.com/item?id=50718464 Points: 177 # Comments: 46"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Anthropic suspended us in the most critical time of the year",
     "published": "2026-12-01T15:41:50+00:00",
     "summary": "Article URL: https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/ Comments URL: https://news.ycombinator.com/item?id=50716345 Points: 245 # Comments: 180"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Cryptopocalypse",
     "published": "2026-12-01T15:37:49+00:00",
     "summary": "Article URL: https://www.argmin.net/p/cryptopocalypse Comments URL: https://news.ycombinator.com/item?id=50716305 Points: 237 # Comments: 118"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Micromorts – visualizing your chances of dying doing everyday activities",
     "published": "2026-12-01T14:13:59+00:00",
     "summary": "Article URL: https://hugo0.com/micromorts Comments URL: https://news.ycombinator.com/item?id=50715275 Points: 194 # Comments: 103"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Advent of Code 2026",
     "published": "2026-12-01T13:47:57+00:00",
     "summary": "Article URL: https://adventofcode.com/2026 Comments URL: https://news.ycombinator.com/item?id=50714945 Points: 664 # Comments: 293"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad",
     "published": "2026-12-01T13:36:15+00:00",
     "summary": "Article URL: https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/ Comments URL: https://news.ycombinator.com/item?id=50714812 Points: 323 # Comments: 144"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Show HN: A GUI for polishing the text your coding agent writes",
     "published": "2026-12-01T11:29:50+00:00",
     "summary": "Article URL: https://draftmux.raine.dev/ Comments URL: https://news.ycombinator.com/item?id=50713581 Points: 169 # Comments: 75"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Goals don't work. Rely on your values",
     "published": "2026-12-01T11:00:09+00:00",
     "summary": "Article URL: https://adam.ci/train/goals-do-not-work/ Comments URL: https://news.ycombinator.com/item?id=50713342 Points: 283 # Comments: 107"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Bob's Company",
     "published": "2026-12-01T08:46:34+00:00",
     "summary": "Article URL: https://lucumr.pocoo.org/2026/11/28/bob/ Comments URL: https://news.ycombinator.com/item?id=50712373 Points: 450 # Comments: 252"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "C++ Needs to Catch Up",
     "published": "2026-12-01T08:18:00+00:00",
     "summary": "Article URL: https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast Comments URL: https://news.ycombinator.com/item?id=50712143 Points: 218 # Comments: 221"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Cloudflare Clairic System One Extraction Models Are Now Open-Weight",
     "published": "2026-12-01T03:08:58+00:00",
     "summary": "Article URL: https://blog.cloudflare.com/open-clairic/ Comments URL: https://news.ycombinator.com/item?id=50710269 Points: 271 # Comments: 55"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Red heads are linked to a mutation that makes them resistant to anesthesia (2024)",
     "published": "2026-12-01T00:50:51+00:00",
     "summary": "Article URL: https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia Comments URL: https://news.ycombinator.com/item?id=50709211 Points: 293 # Comments: 173"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Best Buy Putting 4K UHD Discs Back on Store Shelves",
     "published": "2026-11-30T22:58:26+00:00",
     "summary": "Article URL: https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/ Comments URL: https://news.ycombinator.com/item?id=50707866 Points: 647 # Comments: 494"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Initial Assessment of Anthropic's Findings on Lattice Cryptography",
     "published": "2026-11-30T22:55:32+00:00",
     "summary": "Article URL: https://cirg.org/statements/1/ Comments URL: https://news.ycombinator.com/item?id=50707834 Points: 779 # Comments: 422"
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
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Mitsubishi Electric Research Lab CEO on How He Reached the C-Suite",
     "published": "2026-11-24T19:00:01+00:00",
     "summary": "The trajectory from researcher to top executive at a leading R&D organization doesn’t happen overnight. It took Anthony Vetro nearly 30 years to climb the corporate ladder at Mitsubishi Electric Research Laboratories , in Cambridge, Mass. He joined MERL in 1996, right out of college, and he has worked there ever since. Vetro probably is best known for his research in multimedia signal processing, "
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
     "title": "Quoting Josh Dunsterville",
     "published": "2026-12-01T16:10:18+00:00",
     "summary": "Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX — Josh Dunsterville , responding to Cursor is now Grok Build Tags: grok , ai , cursor"
    },
    {
     "ref": "simon_willison#1",
     "title": "Week Progress",
     "published": "2026-11-30T19:57:27+00:00",
     "summary": "Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my allowance and it's Monday at 2:30pm - so I built this tool to visualize my progress through the week as a percentage that I can compare with my Anthropic allowance. Tags: anthropic , tool"
    },
    {
     "ref": "simon_willison#2",
     "title": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison",
     "published": "2026-11-29T23:58:09+00:00",
     "summary": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison I made my second appearance on Lenny Rachitsky's podcast this morning (recorded on the 16th of November), a follow-up to our conversation back in April . We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents. At one point Lenny asked me if I think we w"
    },
    {
     "ref": "simon_willison#3",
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
     "title": "Beats’ fitness-focused Powerbeats Pro 2 are still at their Cyber Monday low",
     "published": "2026-12-01T17:58:48+00:00",
     "summary": "With the new year just a month away (!!), now is a great time to save on some fitness gear if you want to get a head start on your resolutions. Luckily, many of the best Cyber Monday deals we found are still hanging around, including one on the fitness-focused Beats Powerbeats Pro 2. Right […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Muse Charm launches this week, and it’s going on sale today",
     "published": "2026-12-01T17:34:13+00:00",
     "summary": "Meta has revealed that its Muse Charm AI gadget costs $299 and that you can order one right now by asking your Muse AI agent. It will launch in Meta's stores on Thursday, according to Bloomberg. The Muse Charm is a tiny gadget with a screen that resembles something like an AI-focused Tamagotchi. The idea […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Xbox finds a way forward for its Blade game and Arkane",
     "published": "2026-12-01T17:00:00+00:00",
     "summary": "Microsoft is close to finalizing a deal to divest Arkane Lyon, the development studio behind the Dishonored games and the upcoming Blade title. Sources familiar with Xbox's plans tell me that Microsoft's gaming arm has weighed up several options for the French studio, including selling to Ubisoft. Bloomberg reported last month that bidders for Arkane […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Threads will let you suggest and vote for new communities",
     "published": "2026-12-01T16:10:38+00:00",
     "summary": "Threads will now allow you to suggest new communities on the platform. Once you've picked a topic, you can share your idea with other users, who will vote on making it a community. Threads first began testing communities last year as a way to connect people with similar interests. It started by creating dedicated spaces […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Disney Plus finishes adding Hulu’s biggest features",
     "published": "2026-12-01T16:00:00+00:00",
     "summary": "The Disney Plus app is finally finishing its merge with Hulu. An update rolling out over the next few days will give Hulu with Live TV subscribers access to more than 100 channels through Disney Plus, along with premium streaming add-ons. This update will complete Disney's years-long effort to combine its streaming apps, which began […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Mercedes-Benz is partnering with Meta to better integrate smart glasses with your car",
     "published": "2026-12-01T15:58:17+00:00",
     "summary": "Mercedes-Benz announced a \"strategic collaboration\" with Meta today with the goal of improving how smart glasses integrate and work with a vehicle's infotainment system. The partnership will initially focus on streamlining audio-based interactions between a driver wearing Meta smart glasses and Mercedes-Benz vehicles featuring a front passenger display running the automaker's MB.OS operating syste"
    },
    {
     "ref": "the_verge#6",
     "title": "Read Jensen Huang’s opening remarks to Congress: ‘I made serious mistakes’",
     "published": "2026-12-01T15:21:28+00:00",
     "summary": "Nvidia CEO Jensen Huang says he \"did not believe\" Alice Huang was a spy or a Chinese asset during his \"interactions\" with her. Huang shared the opening remarks today as part of his testimony on Capitol Hill, where lawmakers will question him over the national security concerns posed by his relationship with the former Megaspeed […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Cyber Monday is over, but some great deals haven’t ended yet",
     "published": "2026-12-01T15:14:16+00:00",
     "summary": "Just as Black Friday deals materialized days before the annual shopping bonanza, not every deal has disappeared at once following Cyber Monday. However, there are significantly fewer available today, and the deals remaining typically aren’t happening at the same wide range of retailers. While far from being the last call for holiday deals (Black Friday’s […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Insta360’s new 8K action cam has autofocus, swappable lenses, and a variable aperture",
     "published": "2026-12-01T15:07:39+00:00",
     "summary": "Insta360 announced its new Ace Pro 3 action camera in China today with some major upgrades over the Ace Pro 2 that launched two years ago. The Ace Pro 3 carries forward features like an 8K sensor and a 2.5-inch hinged touchscreen on the back, but adds new functionality including swappable lenses, autofocus, and a […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Nvidia reveals AI servers designed for SpaceX satellites that will launch next year",
     "published": "2026-12-01T14:55:32+00:00",
     "summary": "Nvidia says it worked with SpaceX to co-design a new Kyber Galaxy AI server setup that can connect 72 Nvidia Rubin GPUs and 36 Vera CPUs in space. They say it fits the same compute density of servers made to operate on the ground into a package that's one-third of the space, built for cableless, […]"
    }
   ]
  }
 ]
}
</input>