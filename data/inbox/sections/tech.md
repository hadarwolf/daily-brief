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
     "title": "NASA's Mars Odyssey orbiter runs out of fuel after 25 years",
     "published": "2026-12-09T23:04:03+00:00",
     "summary": "\"There is a time for many words, and there is also a time for sleep.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "Microsoft finally addresses years of complaints about Windows Search",
     "published": "2026-12-09T22:18:23+00:00",
     "summary": "Windows 11's taskbar Search mercifully ditches its WebView2 shell and preview pane."
    },
    {
     "ref": "ars_technica#2",
     "title": "US babies may need extra measles shot as virus runs wild, pediatricians say",
     "published": "2026-12-09T21:49:28+00:00",
     "summary": "A \"dose zero\" is recommended for babies 6–11 months old in certain circumstances."
    },
    {
     "ref": "ars_technica#3",
     "title": "Spaceballs: The New One teaser sends up Star Wars, Dune, Avatar",
     "published": "2026-12-09T21:29:30+00:00",
     "summary": "Also: New teaser for Apple TV's Neuromancer , an adaptation of William Gibson's seminal novel."
    },
    {
     "ref": "ars_technica#4",
     "title": "Unsealed texts show Alice Huang’s alleged role in smuggling Nvidia chips to China",
     "published": "2026-12-09T21:15:28+00:00",
     "summary": "First US charges of Nvidia chip smugglers tiptoe around Jensen Huang’s missteps."
    },
    {
     "ref": "ars_technica#5",
     "title": "Google will spin up quantum computer at MIT in 2028",
     "published": "2026-12-09T20:36:12+00:00",
     "summary": "Google is being paid an undisclosed sum to build and operate the computer for MIT."
    },
    {
     "ref": "ars_technica#6",
     "title": "Supreme Court's 9-0 ruling against Paramount helps users fight privacy violations",
     "published": "2026-12-09T20:25:04+00:00",
     "summary": "Court says 1988 video privacy law applies even when consumers don't buy a video."
    },
    {
     "ref": "ars_technica#7",
     "title": "The catastrophic New Glenn failure appears to have transformed Blue Origin",
     "published": "2026-12-09T19:50:20+00:00",
     "summary": "Has the sleeping giant of the US space industry finally awoken?"
    },
    {
     "ref": "ars_technica#8",
     "title": "Backblaze customer found a tracking pixel that sent user file names to LinkedIn",
     "published": "2026-12-09T19:24:38+00:00",
     "summary": "Backblaze accidentally added a Facebook pixel to some website pages in 2021, too."
    },
    {
     "ref": "ars_technica#9",
     "title": "Ancient DNA shows no sign of modern dog breeds until the Middle Ages",
     "published": "2026-12-09T19:11:57+00:00",
     "summary": "Until recently, European dogs were genetically a lot like their Bronze Age ancestors."
    },
    {
     "ref": "ars_technica#10",
     "title": "Kodak revives microfilm production as analog backup with 500-year shelf life",
     "published": "2026-12-09T17:57:19+00:00",
     "summary": "Microfilm offers analog backup against risk of cyberattacks, digital data loss."
    },
    {
     "ref": "ars_technica#11",
     "title": "Chiding EPA, scientists say it’s clear climate change impacts health",
     "published": "2026-12-09T15:13:00+00:00",
     "summary": "Review calls emissions an “indisputable danger to human health.”"
    },
    {
     "ref": "ars_technica#12",
     "title": "A soldier made $400,000 betting on Maduro raid. Now he’s going on trial.",
     "published": "2026-12-09T14:58:49+00:00",
     "summary": "Jury will decide if special forces soldier broke insider trading laws betting on military actions on Polymarket."
    },
    {
     "ref": "ars_technica#13",
     "title": "Vinyl in 2026: The state of an unlikely music-industry survivor",
     "published": "2026-12-09T12:00:04+00:00",
     "summary": "And what do you need if you want to join in on the fun?"
    },
    {
     "ref": "ars_technica#14",
     "title": "Man lands in ICU after eating bear meat salad riddled with sinister worms",
     "published": "2026-12-08T23:27:28+00:00",
     "summary": "In a bear vs. human vs. worms matchup, the worms have a sinister edge."
    },
    {
     "ref": "ars_technica#15",
     "title": "Outlook classic users will dodge a 2027 forced migration bullet",
     "published": "2026-12-08T23:09:00+00:00",
     "summary": "Microsoft hands migration control to IT administrators."
    },
    {
     "ref": "ars_technica#16",
     "title": "US government loosens block on wind power approvals",
     "published": "2026-12-08T20:14:43+00:00",
     "summary": "The recent infrastructure law may be driving the approvals."
    },
    {
     "ref": "ars_technica#17",
     "title": "Trump admin can't block Utah gambling laws, US judge rules in Kalshi case",
     "published": "2026-12-08T20:04:38+00:00",
     "summary": "Utah gambling ban survives despite lawsuits filed by Kalshi and US government."
    },
    {
     "ref": "ars_technica#18",
     "title": "Amazon rolls out delivery robots again for deliveries to Texas customers",
     "published": "2026-12-08T19:53:50+00:00",
     "summary": "Amazon’s new delivery robots are part of a broader push into robotics, drones."
    },
    {
     "ref": "ars_technica#19",
     "title": "Microsoft president says AI models converse using \"language\" humans don't understand",
     "published": "2026-12-08T19:44:47+00:00",
     "summary": "Executive floats pre-release testing or halting of models \"deemed too dangerous.\""
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "בפעם השלישית השנה: סבב פיטורים ב-Moon Active",
     "published": "2026-12-09T17:19:02+00:00",
     "summary": "אם אתם מרגישים שכבר קראתם את הכותרת הזו השנה, אתם לא טועים. חברת הגיימינג הישראלית Moon Active יוצאת לסבב הפיטורים השלישי שלה מתחילת 2026. על פי דיווח ב-TheMarker, החברה תיפרד הפעם מכ-200 עובדים ברחבי העולם, המהווים כ-10% מכוח האדם הכולל שלה, שעומד על מעל 2,000 עובדים. לפי ההערכות, עשרות מהמפוטרים בסבב הנוכחי יהיו עובדים בישראל. […] The post בפעם השלישית השנה: סבב פיטורים ב-Moon Active appeared fi"
    },
    {
     "ref": "geektime#1",
     "title": "יותר מדי צילומי מסך? וואטסאפ תפנה לכם מקום בטלפון",
     "published": "2026-12-09T16:52:10+00:00",
     "summary": "אם אתם כמוני, הגלריה שלכם בטלפון כנראה נראית כמו בית קברות לצילומי מסך – מאישורי הזמנה ישנים ועד ממים שנשלחו בקבוצת המשפחה ב-2023. לנקות את כל זה ידנית? ובכן זה אפשרי, אבל בגדול זו משימה שדוחים עד שהטלפון צועק שנגמר האחסון. פיצ'ר חדש של וואטסאפ רוצה לשנות את זה ולסייע קצת במלאכה. וואטסאפ תמצא, אתם […] The post יותר מדי צילומי מסך? וואטסאפ תפנה לכם מקום בטלפון appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "קורס חדש של Google ואוניברסיטת רייכמן הופך אתכם ממנהלי מוצר למנהלי מוצר בעידן ה-AI",
     "published": "2026-12-09T12:02:02+00:00",
     "summary": "תפקיד ניהול המוצר עובר את השינוי הגדול ביותר שלו מזה שנים. מנהלי מוצר כבר לא רק כותבים מסמכי דרישות ומעבירים אותם לפיתוח, אלא בונים קונטקסט למערכות AI, כותבים AI PRD שממנו אפשר להגיע לפרוטוטייפ עובד תוך שעות, ומגדירים Evals כדי לבדוק שפיצ'ר ה-AI החדש פועל באופן אמין, ולא רק נראה טוב בדמו. אבל כשהכלים חזקים, […] The post קורס חדש של Google ואוניברסיטת רייכמן הופך אתכם ממנהלי מוצר למנהלי מוצר בעידן "
    },
    {
     "ref": "geektime#3",
     "title": "מפה חדשה של משרד התקשורת תראה לכם לאיזו חברת סלולר שווה לכם להצטרף",
     "published": "2026-12-09T11:29:35+00:00",
     "summary": "מאז רפורמת הסלולר של השר לשעבר משה כחלון, מעבר בין חברות סלולר בישראל זה עניין של כמה דקות, וגם השוואה של מחירים וחבילות היא קלה יחסית. אבל לא פעם אנחנו מגלים את הבעיות רק אחרי שאנחנו מניידים את המספר, ורואים פתאום שבסלון או במשרד יש קו אחד מסכן של קליטה או ששיחות מתנתקות כל הזמן. […] The post מפה חדשה של משרד התקשורת תראה לכם לאיזו חברת סלולר שווה לכם להצטרף appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "תעשיית הדיפנס-טק מגייסת: מהם התפקידים הכי מבוקשים כרגע?",
     "published": "2026-12-09T10:02:10+00:00",
     "summary": "עולם ה-Defense Tech עובר שינוי משמעותי. האיומים הביטחוניים משתנים במהירות, טכנולוגיות AI נכנסות לתחומים שבעבר נשענו על מערכות מסורתיות, והגבול בין הייטק אזרחי לטכנולוגיות ביטחוניות הולך ומיטשטש. אחד התחומים המסקרנים ביותר הוא הגנה מפני רחפנים, או Counter-UAS, שבו אתגרים מבצעיים מורכבים דורשים שילוב של סייבר, עיבוד אותות, תקשורת, תוכנה וניהול מוצר חדשני. כל אלה יוצרים […] The post תעשיית הדיפנס-טק "
    },
    {
     "ref": "geektime#5",
     "title": "אפל עושה הכל כדי להשיק את הרובו-מסך שלה בקרוב",
     "published": "2026-12-09T08:53:56+00:00",
     "summary": "נראה שהכהונה של ג'ון טרנוס בתור מנכ\"ל Apple החדש מאופיינת יותר מכל בקצב השקות מטורף. ב-3 החודשים הראשונים שלו בלבד טרנוס היה אחראי על ההשקה של שלל מוצרים חדשים לחלוטין: מה-iPhone Duo, דרך ה-MacBook Pro עם מסך המגע הראשון ועד ל-HomeView שהוא כבר באמת מוצר חדש לחלוטין, ולא נראה שהקצב יואט בקרוב. הרובוט שאתם אמורים […] The post אפל עושה הכל כדי להשיק את הרובו-מסך שלה בקרוב appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "נשיא מיקרוסופט מזהיר: \"איבדנו שליטה על ה-AI שיצרנו\"",
     "published": "2026-12-09T07:50:58+00:00",
     "summary": "אם עד עכשיו אזהרות ה-AI נשמעו כמו תסריט הוליוודי או למתנגדי טכנולוגיה חובבי קונספירציות, הפעם הן מגיעות ישירות מצמרת מיקרוסופט. נשיא החברה, בראד סמית', מודה שאיבדנו שליטה ומבקש מהקונגרס להתערב לפני שיהיה מאוחר מדי – רגע אחרי שדיווח חדש חושף מה בדיוק הצליחו המודלים של אנת'רופיק ו-OpenAI לשבור מאחורי הקלעים. האנושות צריכה להחזיר שליטה \"כאנושות, […] The post נשיא מיקרוסופט מזהיר: \"איבדנו שליטה על ה-A"
    },
    {
     "ref": "geektime#7",
     "title": "מודל Nano Banana 3 החדש של גוגל מציג בפעם הראשונה יכולות של פוטושופ",
     "published": "2026-12-09T06:14:23+00:00",
     "summary": "אם יצא לכם לנסות לג'נרט או לערוך תמונה שנוצרה בעזרת AI, אתם בטח מכירים את זה: אתם כולה מבקשים להזיז כוס קפה שמאלה, והמודל מחליט על הדרך להחליף לכם את כל הסלון, להפוך את הכלב לחתול ואם אפשר גם לחרב את הטקסט שמופיע שם לג'יבריש. עכשיו גוגל מנסה לפתור את זה עם Nano Banana 3, […] The post מודל Nano Banana 3 החדש של גוגל מציג בפעם הראשונה יכולות של פוטושופ appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "אני מקווה שלא נקשרתם יותר מדי לדפדפן שלכם, כי הוא בדרך למוזיאון",
     "published": "2026-12-08T16:42:41+00:00",
     "summary": "להערכתי, הדפדפן הבא יהיה מסנג'ר. נפתח אותו כדי לדבר עם חברים, עמיתים וסוכני AI, והתשובה שנקבל תוכל להיות אפליקציית web אינטראקטיבית שנבנתה אד-הוק עבורנו. נבקש עזרה בבחירת גיטרה חשמלית, ונקבל כלי השוואה לפי התקציב, סגנון הנגינה וההעדפות שלנו. ככל שנחדד את הבקשה, האפליקציה תשתנה. בדפדפן אנחנו עוברים בין טאבים; במסנג'ר, בין שיחות. כשהסוכנים יכולים להשיב […] The post אני מקווה שלא נקשרתם יותר מדי לדפד"
    },
    {
     "ref": "geektime#9",
     "title": "משתמשים ב-TeamViewer? לכו לעדכן את התוכנה ורק אז תקראו את הכתבה הזו",
     "published": "2026-12-08T15:21:31+00:00",
     "summary": "אם אתם משתמשים ב-TeamViewer כדי להתחבר מרחוק למחשבים של לקוחות, הורים או לשרתים בעבודה, קודם כל, לפני שאתם ממשיכים לקרוא – לכו לעדכן את הגרסה שמותקנת אצלכם. החברה שחררה התראת אבטחה דחופה בעקבות גילוי חולשת אבטחה קריטית, שזכתה ל-CVE משלה – CVE-2026-125690 עם ציון חומרה מקסימלי של 10 מתוך 10. החומר שממנו עשויים הסיוטים שלכם […] The post משתמשים ב-TeamViewer? לכו לעדכן את התוכנה ורק אז תקראו את הכתבה"
    },
    {
     "ref": "geektime#10",
     "title": "\"מהירים פי 40 מ-Opus\": הסטארטאפ הישראלי Othello גייס 10 מיליון דולר",
     "published": "2026-12-08T14:51:10+00:00",
     "summary": "מרבית הכלים שמשמשים אנשי מכירות מתחלקים לשני סוגים: אלו שעוזרים להם להתכונן לפני השיחה, ואלו שמספקים להם תובנות בדיעבד אחרי שהלקוח כבר ניתק כמו למשל Gong הישראלית. הסטארטאפ הישראלי Othello, שהודיע היום (ג') על גיוס Seed של 10 מיליון דולר, מנסה לפתור את הבעיה בזמן אמת – תוך כדי שהשיחה מתנהלת. המערכת תגיד לנציג מה […] The post \"מהירים פי 40 מ-Opus\": הסטארטאפ הישראלי Othello גייס 10 מיליון דולר appea"
    },
    {
     "ref": "geektime#11",
     "title": "עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו",
     "published": "2026-12-08T13:05:01+00:00",
     "summary": "תחום הסייבר הישראלי מראה שהוא כנראה משחק בליגה משל עצמו. לפי דוח State of the Cyber Nation של קרן ההון סיכון YL Ventures שמתפרסם היום (ג'), חברות הסייבר הישראליות גייסו מתחילת 2026 סכום של 5.1 מיליארד דולר. מדובר בנתון זהה לזה של 2025 כולה – למרות שהשנה עוד לא נגמרה, כך שהוא יכול עוד לצמוח, […] The post עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו a"
    },
    {
     "ref": "geektime#12",
     "title": "הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים",
     "published": "2026-12-08T13:00:05+00:00",
     "summary": "רבים מכירים את התחושה של המתנה אינסופית במסדרון של בית החולים, בזמן שברקע לוח הזמנים של המחלקה קורס בגלל בלת\"מ של הרגע האחרון או עומס צפוי-לא-צפוי. הסטארטאפ הישראלי Opmed.ai מגייס עכשיו 30 מיליון דולר כדי להכניס סוכני AI למרכז העצבים של בתי החולים – ולנהל את הכאוס בזמן אמת בלי להחליף את המערכות הקיימות. איש […] The post הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים appeared first"
    },
    {
     "ref": "geektime#13",
     "title": "בואו לפגוש את הישראלים שאחראים על הפיתוחים החשובים ביותר של מיקרוסופט",
     "published": "2026-12-08T12:59:02+00:00",
     "summary": "הנה משהו שלא ידעתם: כמה מההכרזות המרכזיות בכנס Ignite האחרון של מיקרוסופט נבנו בישראל: Microsoft IQ, שמעניקה לסוכני AI את ההקשר הארגוני; Perception, מערכת אבטחת סייבר מבוססת סוכני AI; והיכולות החדשות בענן הריבוני, שמאפשרות להריץ מודלי AI וסוכנים גם בלי חיבור לאינטרנט. כולן פותחו במרכז המחקר והפיתוח של מיקרוסופט בישראל, יחד עם צוותי החברה בעולם. […] The post בואו לפגוש את הישראלים שאחראים על הפיתוח"
    },
    {
     "ref": "geektime#14",
     "title": "חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב",
     "published": "2026-12-08T12:00:17+00:00",
     "summary": "\"יש לי סטארטאפ, אבל אגיע ל-ARR של חצי מיליון דולר – ורק אז אתפטר מהעבודה\". המשפט הזה אולי נשמע אחראי, נשמע בוגר, נשמע כמו תוכנית, אבל בפועל, זו אחת מההחלטות היקרות ביותר שמייסד יכול לקבל. בשנים האחרונות אנחנו נחשפים לטרנד חדש – יותר ויותר יזמים ישראלים בוחרים להמשיך לעבוד במשרה מלאה בזמן שהם מקימים את […] The post חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב appeared first on ג"
    },
    {
     "ref": "geektime#15",
     "title": "מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם",
     "published": "2026-12-08T09:38:02+00:00",
     "summary": "ארגונים רבים גילו בשנה האחרונה מכשול מרכזי בדרך לפרודקשן: הפער בין דמו מוצלח של סוכן AI לבין מערכת שבאמת מחוברת לדאטה העסקי, ופועלת בצורה מאובטחת. זאת כבר לא אפשרות תיאורטית, אלא דרישה עסקית מיידית למערכת סוכנים שמבינה את ההקשר הארגוני, משתמשת בכלים מותאמים אישית ושומרת על חיבוריות מאובטחת. כדי לגשר על הפער הזה, חברת Commit […] The post מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם "
    },
    {
     "ref": "geektime#16",
     "title": "חצי שנה אחרי שנחשף: A Security רוכש סטארטאפ ישראלי",
     "published": "2026-12-08T09:12:23+00:00",
     "summary": "חברת הסייבר הישראלית A Security, שיצאה מ-Stealth רק ביוני האחרון, מודיעה על רכישת Kritt. סכום העסקה לא פורסם רשמית, אך מוערך במיליוני דולרים בודדים במזומן ובמניות בעסקת acquihire. הטכנולוגיה של Kritt נועדה לפתור בעיה מוכרת בעולמות אבטחת המידע: כלי AI יודעים למצוא המון חולשות בקוד מקור ובקוד בינארי, אבל מציפים את צוותי האבטחה ב-False positives, […] The post חצי שנה אחרי שנחשף: A Security רוכש סטארט"
    },
    {
     "ref": "geektime#17",
     "title": "\"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA",
     "published": "2026-12-08T08:15:10+00:00",
     "summary": "בשבועות האחרונים NVIDIA היתה במוקד של הכותרות בעולם סביב שערוריות ג'נסן הואנג וקשריו עם אליס הואנג, החשודה לכאורה בריגול עבור סין. במקביל לשערוריות הללו, הגיעו החקירות של הממשל האמריקאי, וכעת גם מתחילים להיחשף סודות נוספים של החברה, כשהפעם גם הפעילות הישראלית של החברה נמצאת על המוקד. ההסכם הסודי של NVIDIA סביב ישראל ב-CBS News פרסמו […] The post \"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA appea"
    },
    {
     "ref": "geektime#18",
     "title": "וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות",
     "published": "2026-12-08T07:26:39+00:00",
     "summary": "כולנו מכירים את ההודעות האלו: \"החבילה שלך ממתינה במכס\" או הצעה מפתה להכנסה פסיבית מהבית ממספר לא מוכר. וואטסאפ החליטה לשים לזה סוף ומשיקה כלי הגנה חדש שיזהה ניסיונות עוקץ בזמן אמת. החלק המעניין? החברה מבטיחה לעשות את זה בלי לשבור את ההצפנה מקצה לקצה שלה. וואטסאפ הודיעה היום (ג') כי השיקה כלי חדש בשם […] The post וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#19",
     "title": "4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר",
     "published": "2026-12-08T07:01:47+00:00",
     "summary": "כדי לנהל קשרים עם הלקוחות שלהן, חברות מחזיקות היום ערימה של מערכות נפרדות שלא ממש מדברות אחת עם השנייה – אחת לניהול הדאטה, כלומר CDP, אחת לבנייה של user journeys, אחת לשליחת מיילים והודעות כמו Klaviyo או Braze, ולאחרונה גם תוספי AI לכתיבת טקסטים או מודעות פרסומת. התוצאה היא צוותים ששורפים זמן על הגדרת חוקים […] The post 4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר a"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Olo – A whole desktop for Linux, in the spirit of BeOS",
     "published": "2026-12-09T21:29:44+00:00",
     "summary": "Article URL: https://olo-desktop.com/ Comments URL: https://news.ycombinator.com/item?id=50829167 Points: 261 # Comments: 144"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "After Oakland installed classroom air purifiers, kids missed less school",
     "published": "2026-12-09T21:16:45+00:00",
     "summary": "Article URL: https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/ Comments URL: https://news.ycombinator.com/item?id=50828982 Points: 428 # Comments: 224"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Backblaze customer found a tracking pixel that sent user file names to LinkedIn",
     "published": "2026-12-09T21:12:15+00:00",
     "summary": "Article URL: https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/ Comments URL: https://news.ycombinator.com/item?id=50828924 Points: 201 # Comments: 55"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "How much water and electricity does AI use?",
     "published": "2026-12-09T21:02:22+00:00",
     "summary": "Article URL: https://openai.com/index/how-much-water-and-electricity-does-ai-use/ Comments URL: https://news.ycombinator.com/item?id=50828791 Points: 201 # Comments: 236"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "LibreOffice downloads and donations surge as Europe grows wary of US tech",
     "published": "2026-12-09T19:55:07+00:00",
     "summary": "Article URL: https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394 Comments URL: https://news.ycombinator.com/item?id=50827884 Points: 433 # Comments: 155"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "GPUI Has Its Own Repository",
     "published": "2026-12-09T19:05:35+00:00",
     "summary": "Article URL: https://zed.dev/blog/gpui-own-repository Comments URL: https://news.ycombinator.com/item?id=50827147 Points: 169 # Comments: 39"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Dario Amodei approved torrenting 5M books from LibGen, lawsuit filings say",
     "published": "2026-12-09T18:43:50+00:00",
     "summary": "Article URL: https://twitter.com/i/trending/2130681329087906197 Comments URL: https://news.ycombinator.com/item?id=50826766 Points: 717 # Comments: 399"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges",
     "published": "2026-12-09T18:24:12+00:00",
     "summary": "Article URL: https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges Comments URL: https://news.ycombinator.com/item?id=50826435 Points: 353 # Comments: 124"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Proofs for Free",
     "published": "2026-12-09T18:22:51+00:00",
     "summary": "Article URL: https://elm-lang.org/news/proofs-for-free Comments URL: https://news.ycombinator.com/item?id=50826406 Points: 181 # Comments: 49"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "The internet needs new locks. Don't let NSA pick them",
     "published": "2026-12-09T18:16:47+00:00",
     "summary": "Article URL: https://soghoian.net/blog/internet-needs-new-locks/ Comments URL: https://news.ycombinator.com/item?id=50826306 Points: 820 # Comments: 305"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "HashiCorp has identified unauthorized access to HCP Terraform",
     "published": "2026-12-09T17:01:47+00:00",
     "summary": "Article URL: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844 Comments URL: https://news.ycombinator.com/item?id=50825254 Points: 425 # Comments: 146"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Theta – A foundation model trained on neural network weights directly",
     "published": "2026-12-09T14:59:58+00:00",
     "summary": "Article URL: https://weightspacelabs.ai/theta/ Comments URL: https://news.ycombinator.com/item?id=50823377 Points: 501 # Comments: 167"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "SwiftCrossUI",
     "published": "2026-12-09T13:57:57+00:00",
     "summary": "Article URL: https://swiftcrossui.dev Comments URL: https://news.ycombinator.com/item?id=50822639 Points: 189 # Comments: 61"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Ask HN: What are the best resources/examples for writing well?",
     "published": "2026-12-09T10:29:58+00:00",
     "summary": "In this age of AI and machine-written text, it can be hard to find suitable resources and examples to learn from, when needing to improve writing technical articles for engineers, stakeholders and other more general readers. Search is no longer useful, assuming it hasn't been replaced with AI already, as many articles and examples are now AI-generated content or people using AI to edit, which pois"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "How to Future-Proof Careers in the Age of AI",
     "published": "2026-12-09T19:00:02+00:00",
     "summary": "Preuniversity students are watching the rise of artificial intelligence and are wondering: What can I study in college that is future-proof? The premise that AI will substantially reconfigure labor markets is well established. The 2025 World Economic Forum Future of Jobs Report —drawing on responses from more than 1,000 employers across 55 economies—projected that AI-driven structural labor-market"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "New Data Center Demos an Energy-Saving Mode",
     "published": "2026-12-09T14:00:01+00:00",
     "summary": "As power- grid operators scramble to meet the skyrocketing electricity needs of AI data centers, one data center is being built the other way around: to meet the needs of the grid. When it begins operating in early 2027, this 96-megawatt facility will automatically dial down its electricity use when it receives signals that the grid is strained. And it will do so in a novel way: not by switching t"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "A landmark report forecast AI doom by 2030. We checked if it’s on track",
     "published": "2026-12-09T14:54:05+00:00",
     "summary": "In April 2025, a nonprofit research group called the AI Futures Project released an influential report called “AI 2027,” which attempted to predict, in extreme detail, exactly how AI might develop over the following months and years. Its lead author Daniel Kokotajlo was a former OpenAI researcher whose previous attempt at prediction, “What 2026 Looks…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Fraud prevention as a catalyst for growth",
     "published": "2026-12-09T14:22:13+00:00",
     "summary": "At financing platform Fundwell, the organization wanted to go beyond lending to build a full suite of digital and financial tools that could help businesses manage money more efficiently. It was struggling to scale, however. New applicants had to go through a cumbersome process of uploading documents, leading many to abandon signing on or requiring…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The Download: AI maps the world, and reverse game theory",
     "published": "2026-12-09T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The creator of Pokémon Go has built an AI model that mirrors the real world Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The creator of Pokémon Go has built an AI model that mirrors the real world",
     "published": "2026-12-08T17:00:00+00:00",
     "summary": "Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into an accurate 3D map of the real world much faster than previously possible. The company—a spinout from Niantic, which created the hugely popular mobile game Pokémon Go—says the model will help machines navigate the real world. Today’s frontier models…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Energy Systems for the Future",
     "published": "2026-12-08T15:54:39+00:00"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: The retro tech revival and AI’s communication problem",
     "published": "2026-12-08T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Why nostalgia and retro tech went mainstream this year Engaging with throwback tech used to be a niche pursuit that would get you branded a Luddite, but over the past year,…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Why nostalgia and retro tech went mainstream this year",
     "published": "2026-12-08T09:40:15+00:00",
     "summary": "Kari Lawler isn’t your typical twentysomething. Talk of the latest smartphone is not her vibe. But mention the Commodore Amiga A500, a computer released in 1987, and her eyes light up. Lawler, a YouTuber, has amassed 100,000 followers by tinkering with old technology, from Game Boys to early-1980s speech synthesizers. As befits a streamer whose…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "AI’s cryptography scare exposed a communication problem that isn’t going away",
     "published": "2026-12-07T18:28:21+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Cryptography—which hides sensitive data like bank information and state secrets behind exceedingly difficult math—is something you rarely hear about when it’s working properly. But last week, it seemed to be all anyone…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "The Download: OpenAI’s chief scientist has an AI slowdown plan",
     "published": "2026-12-07T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. OpenAI’s chief scientist: “We must establish a stopping point” —Will Douglas Heaven Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he…"
    },
    {
     "ref": "mit_tech_review#9",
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
     "title": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)",
     "published": "2026-12-09T23:56:27+00:00",
     "summary": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9) datasette-llama-server is a brand new plugin for Datasette that uses a llama-server subprocess (from llama.cpp ) to serve local models that can then be prompted through Datasette Agent . In this video I demonstrate the new plugin running both Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) to explo"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette-llama-server-mac 1.1.1a0",
     "published": "2026-12-09T22:58:54+00:00",
     "summary": "Release: datasette-llama-server-mac 1.1.1a0 A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: uvx --with datasette-llama-server-mac \\ --with datasette-apps --with datasette-a"
    },
    {
     "ref": "simon_willison#2",
     "title": "datasette-llama-server 0.1a0",
     "published": "2026-12-09T22:49:53+00:00",
     "summary": "Release: datasette-llama-server 0.1a0 The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugi"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette 1.0a48",
     "published": "2026-12-09T05:52:48+00:00",
     "summary": "Release: datasette 1.0a48 Another substantial feature release for the Datasette alpha series: A new table filter form, which now includes autocomplete search against foreign keys and common values. There's a video demo in the PR . A much improved UI for creating restricted API tokens. I demonstrated that one in yesterday's advent calendar video. Users with the trust-query permission can now create"
    },
    {
     "ref": "simon_willison#4",
     "title": "dbshare.town publishes SQLite databases via AT Protocol and Bluesky",
     "published": "2026-12-09T04:01:29+00:00",
     "summary": "dbshare.town by Alex Garcia is a neat new platform for sharing SQLite databases on top of Bluesky's AT Protocol distributed social network. AT Protocol is mostly used for social media posts, images, and videos, but the underlying PDS (Personal Data Server) mechanism can host files of other types as well, and the protocol actively supports experimentation with different formats. dbshare.town uses t"
    },
    {
     "ref": "simon_willison#5",
     "title": "The Datasette JSON API (Datasette Advent Day 8)",
     "published": "2026-12-08T23:58:28+00:00",
     "summary": "The Datasette JSON API (Datasette Advent Day 8) A video introduction to the Datasette 1.0 alpha JSON API , for both reading and modifying data. Data modifications require API keys, so I demonstrate the new interface for creating an API key that can take action on your behalf using all or a subset of your account's permissions. Tags: json , youtube , datasette"
    },
    {
     "ref": "simon_willison#6",
     "title": "Earshot: speech to text that stays on your device",
     "published": "2026-12-08T22:38:00+00:00",
     "summary": "Earshot: speech to text that stays on your device I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantize it to 4 bits, reducing it in size t"
    },
    {
     "ref": "simon_willison#7",
     "title": "Quoting Anthropic",
     "published": "2026-12-08T19:17:25+00:00",
     "summary": "Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on. — Anthropic , Updates to our Usage Policy and cyber safeguards for cryptanalysis Tags: anthropic , claude , ai , llms , ai-ethics , generative-ai , ai-security-research , cryptography"
    },
    {
     "ref": "simon_willison#8",
     "title": "datasette 0.65.7",
     "published": "2026-12-08T03:34:43+00:00",
     "summary": "Release: datasette 0.65.7 Fixed an exception caused by a POST to a non-write canned query. ( #3172 ) Tags: datasette"
    },
    {
     "ref": "simon_willison#9",
     "title": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)",
     "published": "2026-12-07T23:57:32+00:00",
     "summary": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) I've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM . I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August . The first is reasoning support: LLM can now display "
    },
    {
     "ref": "simon_willison#10",
     "title": "A web app for running live transcription through Cohere Transcribe 2",
     "published": "2026-12-07T21:46:56+00:00",
     "summary": "Cohere released their new Transcribe 2 family of speech-to-text models this morning - two models, one full-sized and one \"nano\" variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription. The new models score well on the Hugging Face OpenASR leaderboard . The full model is 4.32GB while the Nano m"
    },
    {
     "ref": "simon_willison#11",
     "title": "datasette-llm 0.3a0",
     "published": "2026-12-07T07:03:41+00:00",
     "summary": "Release: datasette-llm 0.3a0 Users with the new manage-llm-models permission can choose the default model for each purpose, and which models are allowed or blocked, at /-/llm . Settings in datasette.yaml take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what. #14 Today's advent calendar video includes a demo of this feature at 4m26s . I"
    },
    {
     "ref": "simon_willison#12",
     "title": "LLM UI Smells & How to Avoid Them",
     "published": "2026-12-07T05:33:18+00:00",
     "summary": "LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - \"worth naming\", \"No X, no Y\", \"that's why X mattered\", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in m"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "House House confirms it pulled Untitled Goose Game from Xbox",
     "published": "2026-12-10T00:45:02+00:00",
     "summary": "Untitled Goose Game developer House House has delisted the game from the Xbox Store in line with the Palestinian-led BDS (Boycott, Divestment, Sanctions) movement, it confirms to The Verge. The BDS movement designated Microsoft a \"priority\" target in 2025 because of the company's connections with Israel and the Israeli military, and House House this year […]"
    },
    {
     "ref": "the_verge#1",
     "title": "OpenAI says ChatGPT has new interventions for conversations involving a ‘risk of violence’ to others",
     "published": "2026-12-09T23:19:04+00:00",
     "summary": "OpenAI detailed new safeguards in ChatGPT to intervene in conversations that \"show persistent and concerning interest in violence,\" including automated in-chat warnings, ending conversations, and pausing users' account access. It claims that in testing, accounts with the protections enabled sent 43 percent fewer messages deemed as \"indicating a potential risk of harm to others.\" The […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Dune: Part Three ends the trilogy in breathtaking form",
     "published": "2026-12-09T22:00:00+00:00",
     "summary": "With each of his previous Dune films, Denis Villeneuve managed to realize Frank Herbert's fantastical world of spice-fueled palace intrigue with a beauty and narrative clarity that felt almost supernatural. Dune: Part One and Part Two made Paul Atreides' universe feel like prime examples of what is captivating about classic cinema. Dune: Part Three is […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Just how shady is Trump’s Nvidia stock?",
     "published": "2026-12-09T21:00:00+00:00",
     "summary": "In late November, the stock market rallied immediately after Jensen Huang was reappointed as CEO of Nvidia - and so, likely, did President Donald Trump's portfolio. Trump reportedly faced up to $104 million in losses from the volatility that followed Huang's departure. When he pushed the board into bringing Huang back, the move fit a […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The Verge’s 2026 gift guide for dads",
     "published": "2026-12-09T20:30:00+00:00",
     "summary": "Gone are the days when you could just buy your father a random tie or some leather-clad alcohol vessel or a shaving kit. Dads want - nay, deserve - something memorable. Luckily for you, it's not that hard to find something special that he'll approve of, and we're here to guide you. We've curated this […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Here are the shipping deadlines to send your holiday gifts on time",
     "published": "2026-12-09T20:00:00+00:00",
     "summary": "Let’s face it, the same thing happens year after year. Things get busy with work, school, and life in general until you’re suddenly up against the clock, racing your gifts to your local post office, FedEx store, or UPS location. We’ve all been there, and we’d like to help as you plan your next move […]"
    },
    {
     "ref": "the_verge#6",
     "title": "YouTube now shows different thumbnails to different people",
     "published": "2026-12-09T19:47:51+00:00",
     "summary": "The YouTube thumbnail you see might now be different than what the platform shows to somebody else thanks to dynamic thumbnails, which are rolling out now. Creators can upload up to three thumbnails for one video and \"YouTube will show the version that resonates best with different audiences,\" according to YouTube CEO Neal Mohan. \"Someone […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Anker’s 140W charger can power four gadgets at once, and it’s down to $60",
     "published": "2026-12-09T19:30:00+00:00",
     "summary": "If you’re traveling for the holidays and want to pack light, Anker’s 140W four-port charger can save you from having to lug around multiple power adapters. And right now, you can pick it up at Amazon and directly from Anker (with code WS24GCIUE2) in one of two colors for $59.99 ($30 off) , which matches […]"
    },
    {
     "ref": "the_verge#8",
     "title": "SteelSeries’ lightweight gaming headset is on sale for under $70 for the first time",
     "published": "2026-12-09T18:31:46+00:00",
     "summary": "If heavy gaming headsets are giving you neck pain, the lightweight SteelSeries Arctis Nova 3 Wireless is on sale at Best Buy for an all-time low of $69.99 ($40 off) until 1AM ET tomorrow, December 10th. It’s an impressively comfortable wireless headset for the price, one that’s compatible with PC, the original Nintendo Switch and […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Matthew Prince’s security warning has turned X into crypto vs. Cloudflare",
     "published": "2026-12-09T18:20:18+00:00",
     "summary": "Cloudflare CEO Matthew Prince has ignited a firestorm on X, turning the crypto community against him after vaguely alluding to security flaws in Bitcoin. On Tuesday, Prince quote-posted X user Sami Ferahi. Ferahi lashed out at Bitcoin holders, accusing them of being naive and failing to take the threat of quantum computing seriously. Prince chimed […]"
    }
   ]
  }
 ]
}
</input>