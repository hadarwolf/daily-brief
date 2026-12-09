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
     "title": "Vinyl in 2026: The state of an unlikely music-industry survivor",
     "published": "2026-12-09T12:00:04+00:00",
     "summary": "And what do you need if you want to join in on the fun?"
    },
    {
     "ref": "ars_technica#1",
     "title": "Man lands in ICU after eating bear meat salad riddled with sinister worms",
     "published": "2026-12-08T23:27:28+00:00",
     "summary": "In a bear vs. human vs. worms matchup, the worms have a sinister edge."
    },
    {
     "ref": "ars_technica#2",
     "title": "Outlook classic users will dodge a 2027 forced migration bullet",
     "published": "2026-12-08T23:09:00+00:00",
     "summary": "Microsoft hands migration control to IT administrators."
    },
    {
     "ref": "ars_technica#3",
     "title": "US government loosens block on wind power approvals",
     "published": "2026-12-08T20:14:43+00:00",
     "summary": "The recent infrastructure law may be driving the approvals."
    },
    {
     "ref": "ars_technica#4",
     "title": "Trump admin can't block Utah gambling laws, US judge rules in Kalshi case",
     "published": "2026-12-08T20:04:38+00:00",
     "summary": "Utah gambling ban survives despite lawsuits filed by Kalshi and US government."
    },
    {
     "ref": "ars_technica#5",
     "title": "Amazon rolls out delivery robots again for deliveries to Texas customers",
     "published": "2026-12-08T19:53:50+00:00",
     "summary": "Amazon’s new delivery robots are part of a broader push into robotics, drones."
    },
    {
     "ref": "ars_technica#6",
     "title": "Microsoft president says AI models converse using \"language\" humans don't understand",
     "published": "2026-12-08T19:44:47+00:00",
     "summary": "Executive floats pre-release testing or halting of models \"deemed too dangerous.\""
    },
    {
     "ref": "ars_technica#7",
     "title": "New York Times sues SpaceX to stop Grok from stealing news in real time",
     "published": "2026-12-08T19:22:29+00:00",
     "summary": "NYT wants all Grok models trained on its articles destroyed."
    },
    {
     "ref": "ars_technica#8",
     "title": "Car prices to tick up as AI data centers gobble up chips needed by automakers",
     "published": "2026-12-08T17:53:05+00:00",
     "summary": "Car buyers prepare to pay the toll as memory chip shortage comes for automakers."
    },
    {
     "ref": "ars_technica#9",
     "title": "A tale of two production designs: Ramayana and Whalefall",
     "published": "2026-12-08T17:42:47+00:00",
     "summary": "Production designer Ramsey Avery faced very different challenges bringing two worlds to vivid life."
    },
    {
     "ref": "ars_technica#10",
     "title": "Reminder: Donate to win swag in our annual Charity Drive sweepstakes",
     "published": "2026-12-08T17:23:27+00:00",
     "summary": "Help raise a charity haul that's already near $9,000 in just a few days."
    },
    {
     "ref": "ars_technica#11",
     "title": "Google unveils Nano Banana 3 image model supporting transparency and layers",
     "published": "2026-12-08T17:14:00+00:00",
     "summary": "The new model rolls out across Google's Gemini ecosystem today."
    },
    {
     "ref": "ars_technica#12",
     "title": "Toba supervolcano has fuel for eruptions, but not as big as its past ones",
     "published": "2026-12-08T16:52:35+00:00",
     "summary": "Map of a supervolcano's plumbing spots fresh magma remains of past eruptions."
    },
    {
     "ref": "ars_technica#13",
     "title": "The EV market isn't getting a fair shake in America",
     "published": "2026-12-08T15:00:12+00:00",
     "summary": "Shifting policies and shrinking choices make it harder to measure Americans' EV demand."
    },
    {
     "ref": "ars_technica#14",
     "title": "Ars Live: How to make sure AI benefits society, Tuesday at 1:30pm US Eastern",
     "published": "2026-12-08T14:30:39+00:00",
     "summary": "Join us for a talk with Alondra Nelson, who helped develop an AI Bill of Rights."
    },
    {
     "ref": "ars_technica#15",
     "title": "Unistellar Envision review: Smart binoculars at a stupid price",
     "published": "2026-12-08T14:12:55+00:00",
     "summary": "These have a few neat tricks, but none are worth the price of admission."
    },
    {
     "ref": "ars_technica#16",
     "title": "After efficiency and performance, Lucid’s new platform focuses on cost",
     "published": "2026-12-08T14:00:17+00:00",
     "summary": "Lucid now has to be as thoughtful about production efficiency as range efficiency."
    },
    {
     "ref": "ars_technica#17",
     "title": "NASA's Roman telescope opens its eyes to an infinitude of galactic wonders",
     "published": "2026-12-08T02:25:21+00:00",
     "summary": "\"I think you'll just be left in a state of wonder at what is out there.\""
    },
    {
     "ref": "ars_technica#18",
     "title": "Recovered files expose years of bar exam tampering in Arkansas",
     "published": "2026-12-07T22:30:19+00:00",
     "summary": "Alleged tampering went on for 5 years."
    },
    {
     "ref": "ars_technica#19",
     "title": "New obesity drug, retatrutide, confirmed as most powerful yet in head-to-head",
     "published": "2026-12-07T22:07:54+00:00",
     "summary": "People on retatrutide lost up to 29% of weight, while those on tirzepatide lost up to 23.5%."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "קורס חדש של Google ואוניברסיטת רייכמן הופך אתכם ממנהלי מוצר למנהלי מוצר בעידן ה-AI",
     "published": "2026-12-09T12:02:02+00:00",
     "summary": "תפקיד ניהול המוצר עובר את השינוי הגדול ביותר שלו מזה שנים. מנהלי מוצר כבר לא רק כותבים מסמכי דרישות ומעבירים אותם לפיתוח, אלא בונים קונטקסט למערכות AI, כותבים AI PRD שממנו אפשר להגיע לפרוטוטייפ עובד תוך שעות, ומגדירים Evals כדי לבדוק שפיצ'ר ה-AI החדש פועל באופן אמין, ולא רק נראה טוב בדמו. אבל כשהכלים חזקים, […] The post קורס חדש של Google ואוניברסיטת רייכמן הופך אתכם ממנהלי מוצר למנהלי מוצר בעידן "
    },
    {
     "ref": "geektime#1",
     "title": "מפה חדשה של משרד התקשורת תראה לכם לאיזו חברת סלולר שווה לכם להצטרף",
     "published": "2026-12-09T11:29:35+00:00",
     "summary": "מאז רפורמת הסלולר של השר לשעבר משה כחלון, מעבר בין חברות סלולר בישראל זה עניין של כמה דקות, וגם השוואה של מחירים וחבילות היא קלה יחסית. אבל לא פעם אנחנו מגלים את הבעיות רק אחרי שאנחנו מניידים את המספר, ורואים פתאום שבסלון או במשרד יש קו אחד מסכן של קליטה או ששיחות מתנתקות כל הזמן. […] The post מפה חדשה של משרד התקשורת תראה לכם לאיזו חברת סלולר שווה לכם להצטרף appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "תעשיית הדיפנס-טק מגייסת: מהם התפקידים הכי מבוקשים כרגע?",
     "published": "2026-12-09T10:02:10+00:00",
     "summary": "עולם ה-Defense Tech עובר שינוי משמעותי. האיומים הביטחוניים משתנים במהירות, טכנולוגיות AI נכנסות לתחומים שבעבר נשענו על מערכות מסורתיות, והגבול בין הייטק אזרחי לטכנולוגיות ביטחוניות הולך ומיטשטש. אחד התחומים המסקרנים ביותר הוא הגנה מפני רחפנים, או Counter-UAS, שבו אתגרים מבצעיים מורכבים דורשים שילוב של סייבר, עיבוד אותות, תקשורת, תוכנה וניהול מוצר חדשני. כל אלה יוצרים […] The post תעשיית הדיפנס-טק "
    },
    {
     "ref": "geektime#3",
     "title": "אפל עושה הכל כדי להשיק את הרובו-מסך שלה בקרוב",
     "published": "2026-12-09T08:53:56+00:00",
     "summary": "נראה שהכהונה של ג'ון טרנוס בתור מנכ\"ל Apple החדש מאופיינת יותר מכל בקצב השקות מטורף. ב-3 החודשים הראשונים שלו בלבד טרנוס היה אחראי על ההשקה של שלל מוצרים חדשים לחלוטין: מה-iPhone Duo, דרך ה-MacBook Pro עם מסך המגע הראשון ועד ל-HomeView שהוא כבר באמת מוצר חדש לחלוטין, ולא נראה שהקצב יואט בקרוב. הרובוט שאתם אמורים […] The post אפל עושה הכל כדי להשיק את הרובו-מסך שלה בקרוב appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "נשיא מיקרוסופט מזהיר: \"איבדנו שליטה על ה-AI שיצרנו\"",
     "published": "2026-12-09T07:50:58+00:00",
     "summary": "אם עד עכשיו אזהרות ה-AI נשמעו כמו תסריט הוליוודי או למתנגדי טכנולוגיה חובבי קונספירציות, הפעם הן מגיעות ישירות מצמרת מיקרוסופט. נשיא החברה, בראד סמית', מודה שאיבדנו שליטה ומבקש מהקונגרס להתערב לפני שיהיה מאוחר מדי – רגע אחרי שדיווח חדש חושף מה בדיוק הצליחו המודלים של אנת'רופיק ו-OpenAI לשבור מאחורי הקלעים. האנושות צריכה להחזיר שליטה \"כאנושות, […] The post נשיא מיקרוסופט מזהיר: \"איבדנו שליטה על ה-A"
    },
    {
     "ref": "geektime#5",
     "title": "מודל Nano Banana 3 החדש של גוגל מציג בפעם הראשונה יכולות של פוטושופ",
     "published": "2026-12-09T06:14:23+00:00",
     "summary": "אם יצא לכם לנסות לג'נרט או לערוך תמונה שנוצרה בעזרת AI, אתם בטח מכירים את זה: אתם כולה מבקשים להזיז כוס קפה שמאלה, והמודל מחליט על הדרך להחליף לכם את כל הסלון, להפוך את הכלב לחתול ואם אפשר גם לחרב את הטקסט שמופיע שם לג'יבריש. עכשיו גוגל מנסה לפתור את זה עם Nano Banana 3, […] The post מודל Nano Banana 3 החדש של גוגל מציג בפעם הראשונה יכולות של פוטושופ appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "אני מקווה שלא נקשרתם יותר מדי לדפדפן שלכם, כי הוא בדרך למוזיאון",
     "published": "2026-12-08T16:42:41+00:00",
     "summary": "להערכתי, הדפדפן הבא יהיה מסנג'ר. נפתח אותו כדי לדבר עם חברים, עמיתים וסוכני AI, והתשובה שנקבל תוכל להיות אפליקציית web אינטראקטיבית שנבנתה אד-הוק עבורנו. נבקש עזרה בבחירת גיטרה חשמלית, ונקבל כלי השוואה לפי התקציב, סגנון הנגינה וההעדפות שלנו. ככל שנחדד את הבקשה, האפליקציה תשתנה. בדפדפן אנחנו עוברים בין טאבים; במסנג'ר, בין שיחות. כשהסוכנים יכולים להשיב […] The post אני מקווה שלא נקשרתם יותר מדי לדפד"
    },
    {
     "ref": "geektime#7",
     "title": "משתמשים ב-TeamViewer? לכו לעדכן את התוכנה ורק אז תקראו את הכתבה הזו",
     "published": "2026-12-08T15:21:31+00:00",
     "summary": "אם אתם משתמשים ב-TeamViewer כדי להתחבר מרחוק למחשבים של לקוחות, הורים או לשרתים בעבודה, קודם כל, לפני שאתם ממשיכים לקרוא – לכו לעדכן את הגרסה שמותקנת אצלכם. החברה שחררה התראת אבטחה דחופה בעקבות גילוי חולשת אבטחה קריטית, שזכתה ל-CVE משלה – CVE-2026-125690 עם ציון חומרה מקסימלי של 10 מתוך 10. החומר שממנו עשויים הסיוטים שלכם […] The post משתמשים ב-TeamViewer? לכו לעדכן את התוכנה ורק אז תקראו את הכתבה"
    },
    {
     "ref": "geektime#8",
     "title": "\"מהירים פי 40 מ-Opus\": הסטארטאפ הישראלי Othello גייס 10 מיליון דולר",
     "published": "2026-12-08T14:51:10+00:00",
     "summary": "מרבית הכלים שמשמשים אנשי מכירות מתחלקים לשני סוגים: אלו שעוזרים להם להתכונן לפני השיחה, ואלו שמספקים להם תובנות בדיעבד אחרי שהלקוח כבר ניתק כמו למשל Gong הישראלית. הסטארטאפ הישראלי Othello, שהודיע היום (ג') על גיוס Seed של 10 מיליון דולר, מנסה לפתור את הבעיה בזמן אמת – תוך כדי שהשיחה מתנהלת. המערכת תגיד לנציג מה […] The post \"מהירים פי 40 מ-Opus\": הסטארטאפ הישראלי Othello גייס 10 מיליון דולר appea"
    },
    {
     "ref": "geektime#9",
     "title": "עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו",
     "published": "2026-12-08T13:05:01+00:00",
     "summary": "תחום הסייבר הישראלי מראה שהוא כנראה משחק בליגה משל עצמו. לפי דוח State of the Cyber Nation של קרן ההון סיכון YL Ventures שמתפרסם היום (ג'), חברות הסייבר הישראליות גייסו מתחילת 2026 סכום של 5.1 מיליארד דולר. מדובר בנתון זהה לזה של 2025 כולה – למרות שהשנה עוד לא נגמרה, כך שהוא יכול עוד לצמוח, […] The post עם 5.1 מיליארד דולר גיוסים, 29 אקזיטים ו-5 יוניקורנים חדשים, הסייבר הישראלי הוא ליגה משל עצמו a"
    },
    {
     "ref": "geektime#10",
     "title": "הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים",
     "published": "2026-12-08T13:00:05+00:00",
     "summary": "רבים מכירים את התחושה של המתנה אינסופית במסדרון של בית החולים, בזמן שברקע לוח הזמנים של המחלקה קורס בגלל בלת\"מ של הרגע האחרון או עומס צפוי-לא-צפוי. הסטארטאפ הישראלי Opmed.ai מגייס עכשיו 30 מיליון דולר כדי להכניס סוכני AI למרכז העצבים של בתי החולים – ולנהל את הכאוס בזמן אמת בלי להחליף את המערכות הקיימות. איש […] The post הסטארטאפ הזה גייס 30 מיליון דולר כדי לפתור את הכאוס בבתי החולים appeared first"
    },
    {
     "ref": "geektime#11",
     "title": "בואו לפגוש את הישראלים שאחראים על הפיתוחים החשובים ביותר של מיקרוסופט",
     "published": "2026-12-08T12:59:02+00:00",
     "summary": "הנה משהו שלא ידעתם: כמה מההכרזות המרכזיות בכנס Ignite האחרון של מיקרוסופט נבנו בישראל: Microsoft IQ, שמעניקה לסוכני AI את ההקשר הארגוני; Perception, מערכת אבטחת סייבר מבוססת סוכני AI; והיכולות החדשות בענן הריבוני, שמאפשרות להריץ מודלי AI וסוכנים גם בלי חיבור לאינטרנט. כולן פותחו במרכז המחקר והפיתוח של מיקרוסופט בישראל, יחד עם צוותי החברה בעולם. […] The post בואו לפגוש את הישראלים שאחראים על הפיתוח"
    },
    {
     "ref": "geektime#12",
     "title": "חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב",
     "published": "2026-12-08T12:00:17+00:00",
     "summary": "\"יש לי סטארטאפ, אבל אגיע ל-ARR של חצי מיליון דולר – ורק אז אתפטר מהעבודה\". המשפט הזה אולי נשמע אחראי, נשמע בוגר, נשמע כמו תוכנית, אבל בפועל, זו אחת מההחלטות היקרות ביותר שמייסד יכול לקבל. בשנים האחרונות אנחנו נחשפים לטרנד חדש – יותר ויותר יזמים ישראלים בוחרים להמשיך לעבוד במשרה מלאה בזמן שהם מקימים את […] The post חושבים להקים סטארטאפ בלי לעזוב את העבודה הנוכחית שלכם? תחשבו שוב appeared first on ג"
    },
    {
     "ref": "geektime#13",
     "title": "מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם",
     "published": "2026-12-08T09:38:02+00:00",
     "summary": "ארגונים רבים גילו בשנה האחרונה מכשול מרכזי בדרך לפרודקשן: הפער בין דמו מוצלח של סוכן AI לבין מערכת שבאמת מחוברת לדאטה העסקי, ופועלת בצורה מאובטחת. זאת כבר לא אפשרות תיאורטית, אלא דרישה עסקית מיידית למערכת סוכנים שמבינה את ההקשר הארגוני, משתמשת בכלים מותאמים אישית ושומרת על חיבוריות מאובטחת. כדי לגשר על הפער הזה, חברת Commit […] The post מהסדנה החדשה של AWS תצאו עם MVP של סוכן המבוסס על הדאטה שלכם "
    },
    {
     "ref": "geektime#14",
     "title": "חצי שנה אחרי שנחשף: A Security רוכש סטארטאפ ישראלי",
     "published": "2026-12-08T09:12:23+00:00",
     "summary": "חברת הסייבר הישראלית A Security, שיצאה מ-Stealth רק ביוני האחרון, מודיעה על רכישת Kritt. סכום העסקה לא פורסם רשמית, אך מוערך במיליוני דולרים בודדים במזומן ובמניות בעסקת acquihire. הטכנולוגיה של Kritt נועדה לפתור בעיה מוכרת בעולמות אבטחת המידע: כלי AI יודעים למצוא המון חולשות בקוד מקור ובקוד בינארי, אבל מציפים את צוותי האבטחה ב-False positives, […] The post חצי שנה אחרי שנחשף: A Security רוכש סטארט"
    },
    {
     "ref": "geektime#15",
     "title": "\"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA",
     "published": "2026-12-08T08:15:10+00:00",
     "summary": "בשבועות האחרונים NVIDIA היתה במוקד של הכותרות בעולם סביב שערוריות ג'נסן הואנג וקשריו עם אליס הואנג, החשודה לכאורה בריגול עבור סין. במקביל לשערוריות הללו, הגיעו החקירות של הממשל האמריקאי, וכעת גם מתחילים להיחשף סודות נוספים של החברה, כשהפעם גם הפעילות הישראלית של החברה נמצאת על המוקד. ההסכם הסודי של NVIDIA סביב ישראל ב-CBS News פרסמו […] The post \"הסעיף הסודי\" נחשף וגורר את ישראל לסערת NVIDIA appea"
    },
    {
     "ref": "geektime#16",
     "title": "וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות",
     "published": "2026-12-08T07:26:39+00:00",
     "summary": "כולנו מכירים את ההודעות האלו: \"החבילה שלך ממתינה במכס\" או הצעה מפתה להכנסה פסיבית מהבית ממספר לא מוכר. וואטסאפ החליטה לשים לזה סוף ומשיקה כלי הגנה חדש שיזהה ניסיונות עוקץ בזמן אמת. החלק המעניין? החברה מבטיחה לעשות את זה בלי לשבור את ההצפנה מקצה לקצה שלה. וואטסאפ הודיעה היום (ג') כי השיקה כלי חדש בשם […] The post וואטסאפ חושפת כלי חדש שיגן עליכם מעקיצות appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#17",
     "title": "4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר",
     "published": "2026-12-08T07:01:47+00:00",
     "summary": "כדי לנהל קשרים עם הלקוחות שלהן, חברות מחזיקות היום ערימה של מערכות נפרדות שלא ממש מדברות אחת עם השנייה – אחת לניהול הדאטה, כלומר CDP, אחת לבנייה של user journeys, אחת לשליחת מיילים והודעות כמו Klaviyo או Braze, ולאחרונה גם תוספי AI לכתיבת טקסטים או מודעות פרסומת. התוצאה היא צוותים ששורפים זמן על הגדרת חוקים […] The post 4 מיליון דולר מכירות בלי איש מכירות אחד: Apptor AI נחשף ומגייס 7 מיליון דולר a"
    },
    {
     "ref": "geektime#18",
     "title": "הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת",
     "published": "2026-12-07T17:22:52+00:00",
     "summary": "אני בנאדם מאוד אסוציאטיבי מטבעו, המוח שלי קופץ כל הזמן בין עולמות לא קשורים ומחבר נקודות שבמבט ראשון אין ביניהן שום קשר. בגלל המערכונים שלי על ההייטק, אנשים נוטים להניח שזו פשוט \"יצירתיות\", אבל בעולם הקומדיה יש לזה שם ושיטה. יש סטוריטלינג, יש הקצנה אבסורדית, ויש קומדיה אובזרבטיבית (שאני מת על זה), לתפוס סיטואציות יומיומיות […] The post הפסקת לכתוב קוד ועברת \"לנהל סוכנים\"? ברכותיי, נפלת למלכודת app"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Kodak Revives Microfilm for Long-Term Records Preservation",
     "published": "2026-12-09T05:08:06+00:00",
     "summary": "Article URL: https://www.kodak.com/en/company/press-release/kodak-revives-microfilm-for-long-term-records-preservation/ Comments URL: https://news.ycombinator.com/item?id=50818663 Points: 281 # Comments: 124"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Anneal – Formal verification for Rust programs in Lean 4",
     "published": "2026-12-09T03:30:24+00:00",
     "summary": "Article URL: https://github.com/google/anneal Comments URL: https://news.ycombinator.com/item?id=50818064 Points: 531 # Comments: 149"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Cloudflare CLI (cf) 1.0 is now generally available",
     "published": "2026-12-08T20:39:37+00:00",
     "summary": "Article URL: https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/ Comments URL: https://news.ycombinator.com/item?id=50814250 Points: 225 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad",
     "published": "2026-12-08T19:57:30+00:00",
     "summary": "Article URL: https://web.eecs.umich.edu/~paulgrub/essay.html Comments URL: https://news.ycombinator.com/item?id=50813672 Points: 414 # Comments: 165"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Vega",
     "published": "2026-12-08T19:19:10+00:00",
     "summary": "Article URL: https://www.nianticspatial.com/blog/vega Comments URL: https://news.ycombinator.com/item?id=50813095 Points: 449 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "I am curious about the anti-AI motivations",
     "published": "2026-12-08T18:25:27+00:00",
     "summary": "Article URL: https://twitter.com/ID_AA_Carmack/status/2130364067005251907 Comments URL: https://news.ycombinator.com/item?id=50812260 Points: 276 # Comments: 671"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Nano Banana 3",
     "published": "2026-12-08T17:03:55+00:00",
     "summary": "Article URL: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/ Comments URL: https://news.ycombinator.com/item?id=50810966 Points: 1170 # Comments: 538"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "State of AI, 2026",
     "published": "2026-12-08T17:00:16+00:00",
     "summary": "Article URL: https://openrouter.ai/state-of-ai/2026 Comments URL: https://news.ycombinator.com/item?id=50810899 Points: 531 # Comments: 178"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Life has seven secrets but I can only remember one at a time",
     "published": "2026-12-08T16:36:12+00:00",
     "summary": "Article URL: https://www.experimental-history.com/p/life-has-seven-secrets-but-i-can Comments URL: https://news.ycombinator.com/item?id=50810573 Points: 301 # Comments: 106"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Plasma physics progress towards fusion energy",
     "published": "2026-12-08T16:04:57+00:00",
     "summary": "Article URL: https://www.fusionenergybase.com/articles/fusion-physics-part-2-plasma-physics-progress-towards-fusion-energy-lawson-criteria Comments URL: https://news.ycombinator.com/item?id=50810109 Points: 174 # Comments: 140"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "On Donald Knuth’s lecture “Claude and The Art of Computer Programming”",
     "published": "2026-12-08T14:48:53+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end Comments URL: https://news.ycombinator.com/item?id=50809071 Points: 963 # Comments: 614"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: I'm burned out",
     "published": "2026-12-08T14:25:02+00:00",
     "summary": "I don't think I'm alone, or at least I don't want to think that I am, when I say that I'm equally excited about all the things that AI, agentic coding, and frontier models are allowing us to do. Yet at the same time, I don't think I've been this burnt out in my entire career. It feels that I can't keep up. There is too much to do, too much changing, too many ideas that I want to explore and work o"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Local LLM development is here?",
     "published": "2026-12-08T11:43:29+00:00",
     "summary": "Article URL: https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/ Comments URL: https://news.ycombinator.com/item?id=50806994 Points: 427 # Comments: 373"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "The New Autodidacts",
     "published": "2026-12-08T05:33:10+00:00",
     "summary": "Article URL: https://yalereview.org/article/charlie-tyson-new-autodidacts Comments URL: https://news.ycombinator.com/item?id=50804628 Points: 201 # Comments: 80"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "The War Thunder Forum Closure",
     "published": "2026-12-07T21:11:10+00:00",
     "summary": "Article URL: https://forum.warthunder.com/t/the-war-thunder-forum-closure/370315 Comments URL: https://news.ycombinator.com/item?id=50800730 Points: 179 # Comments: 264"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "New Data Center Demos an Energy-Saving Mode",
     "published": "2026-12-09T14:00:01+00:00",
     "summary": "As power- grid operators scramble to meet the skyrocketing electricity needs of AI data centers, one data center is being built the other way around: to meet the needs of the grid. When it begins operating in early 2027, this 96-megawatt facility will automatically dial down its electricity use when it receives signals that the grid is strained. And it will do so in a novel way: not by switching t"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#4",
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
     "title": "The Download: AI maps the world, and reverse game theory",
     "published": "2026-12-09T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The creator of Pokémon Go has built an AI model that mirrors the real world Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The creator of Pokémon Go has built an AI model that mirrors the real world",
     "published": "2026-12-08T17:00:00+00:00",
     "summary": "Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into an accurate 3D map of the real world much faster than previously possible. The company—a spinout from Niantic, which created the hugely popular mobile game Pokémon Go—says the model will help machines navigate the real world. Today’s frontier models…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Energy Systems for the Future",
     "published": "2026-12-08T15:54:39+00:00"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The Download: The retro tech revival and AI’s communication problem",
     "published": "2026-12-08T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Why nostalgia and retro tech went mainstream this year Engaging with throwback tech used to be a niche pursuit that would get you branded a Luddite, but over the past year,…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Why nostalgia and retro tech went mainstream this year",
     "published": "2026-12-08T09:40:15+00:00",
     "summary": "Kari Lawler isn’t your typical twentysomething. Talk of the latest smartphone is not her vibe. But mention the Commodore Amiga A500, a computer released in 1987, and her eyes light up. Lawler, a YouTuber, has amassed 100,000 followers by tinkering with old technology, from Game Boys to early-1980s speech synthesizers. As befits a streamer whose…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "AI’s cryptography scare exposed a communication problem that isn’t going away",
     "published": "2026-12-07T18:28:21+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Cryptography—which hides sensitive data like bank information and state secrets behind exceedingly difficult math—is something you rarely hear about when it’s working properly. But last week, it seemed to be all anyone…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "The Download: OpenAI’s chief scientist has an AI slowdown plan",
     "published": "2026-12-07T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. OpenAI’s chief scientist: “We must establish a stopping point” —Will Douglas Heaven Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he…"
    },
    {
     "ref": "mit_tech_review#7",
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
     "title": "datasette 1.0a48",
     "published": "2026-12-09T05:52:48+00:00",
     "summary": "Release: datasette 1.0a48 Another substantial feature release for the Datasette alpha series: A new table filter form, which now includes autocomplete search against foreign keys and common values. There's a video demo in the PR . A much improved UI for creating restricted API tokens. I demonstrated that one in yesterday's advent calendar video. Users with the trust-query permission can now create"
    },
    {
     "ref": "simon_willison#1",
     "title": "dbshare.town publishes SQLite databases via AT Protocol and Bluesky",
     "published": "2026-12-09T04:01:29+00:00",
     "summary": "dbshare.town by Alex Garcia is a neat new platform for sharing SQLite databases on top of Bluesky's AT Protocol distributed social network. AT Protocol is mostly used for social media posts, images, and videos, but the underlying PDS (Personal Data Server) mechanism can host files of other types as well, and the protocol actively supports experimentation with different formats. dbshare.town uses t"
    },
    {
     "ref": "simon_willison#2",
     "title": "The Datasette JSON API (Datasette Advent Day 8)",
     "published": "2026-12-08T23:58:28+00:00",
     "summary": "The Datasette JSON API (Datasette Advent Day 8) A video introduction to the Datasette 1.0 alpha JSON API , for both reading and modifying data. Data modifications require API keys, so I demonstrate the new interface for creating an API key that can take action on your behalf using all or a subset of your account's permissions. Tags: json , youtube , datasette"
    },
    {
     "ref": "simon_willison#3",
     "title": "Earshot: speech to text that stays on your device",
     "published": "2026-12-08T22:38:00+00:00",
     "summary": "Earshot: speech to text that stays on your device I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantize it to 4 bits, reducing it in size t"
    },
    {
     "ref": "simon_willison#4",
     "title": "Quoting Anthropic",
     "published": "2026-12-08T19:17:25+00:00",
     "summary": "Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on. — Anthropic , Updates to our Usage Policy and cyber safeguards for cryptanalysis Tags: anthropic , claude , ai , llms , ai-ethics , generative-ai , ai-security-research , cryptography"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette 0.65.7",
     "published": "2026-12-08T03:34:43+00:00",
     "summary": "Release: datasette 0.65.7 Fixed an exception caused by a POST to a non-write canned query. ( #3172 ) Tags: datasette"
    },
    {
     "ref": "simon_willison#6",
     "title": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)",
     "published": "2026-12-07T23:57:32+00:00",
     "summary": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) I've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM . I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August . The first is reasoning support: LLM can now display "
    },
    {
     "ref": "simon_willison#7",
     "title": "A web app for running live transcription through Cohere Transcribe 2",
     "published": "2026-12-07T21:46:56+00:00",
     "summary": "Cohere released their new Transcribe 2 family of speech-to-text models this morning - two models, one full-sized and one \"nano\" variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription. The new models score well on the Hugging Face OpenASR leaderboard . The full model is 4.32GB while the Nano m"
    },
    {
     "ref": "simon_willison#8",
     "title": "datasette-llm 0.3a0",
     "published": "2026-12-07T07:03:41+00:00",
     "summary": "Release: datasette-llm 0.3a0 Users with the new manage-llm-models permission can choose the default model for each purpose, and which models are allowed or blocked, at /-/llm . Settings in datasette.yaml take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what. #14 Today's advent calendar video includes a demo of this feature at 4m26s . I"
    },
    {
     "ref": "simon_willison#9",
     "title": "LLM UI Smells & How to Avoid Them",
     "published": "2026-12-07T05:33:18+00:00",
     "summary": "LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - \"worth naming\", \"No X, no Y\", \"that's why X mattered\", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in m"
    },
    {
     "ref": "simon_willison#10",
     "title": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)",
     "published": "2026-12-06T21:40:29+00:00",
     "summary": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6) Datasette Apps are HTML+JavaScript applications that live inside Datasette, running in a sandbox that allows them controlled access to run queries against attached databases. In this video demo I use Datasette Apps to build a custom dashboard app against iNaturalist pelican sightings data. Read more "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Google is rolling out its Gemini AI agent for work",
     "published": "2026-12-09T14:30:00+00:00",
     "summary": "Google is now globally rolling out the Gemini agent, a work-focused AI agent that can accomplish tasks inside Google Workspace products and other connected services like Slack, and it's also announcing that people will be able to make specialized \"Minis\" AI agents for individual or team use. The Gemini agent runs in the cloud, meaning […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Vevo is shutting down",
     "published": "2026-12-09T14:15:53+00:00",
     "summary": "Vevo, the music video distribution platform whose name was once ubiquitous across YouTube, is shutting down after 17 years, as reported earlier by Billboard. In a press release viewed by the outlet, Vevo says the company will end its sales and video operations by March 30th, 2027, but its videos will remain on YouTube. Vevo […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Spotify added a new catalog of unlimited audiobooks",
     "published": "2026-12-09T14:09:16+00:00",
     "summary": "Spotify subscribers who also pay for the Audiobooks Plus add-on to expand the number of hours they can listen to audiobooks each month now have access to a new Unlimited Listening Catalog featuring over 10,000 titles that don't count towards their monthly allotment, according to USA Today. Spotify's Premium Individual, Premium Duo, and Premium Family […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Rivian’s new point-to-point driving assistant surprised me with its confidence",
     "published": "2026-12-09T14:00:00+00:00",
     "summary": "Next year, Rivian plans on rolling out a point-to-point, hands-free (but eyes-on) assisted driving feature, marking the biggest test yet of its in-house autonomy push. The system is designed to handle local roads and complex urban environments, including traffic lights, stop signs, and unprotected left turns - without explicit driver inputs. In addition to point-to-point, […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Rivian unveils the D2, a purpose-built robotaxi bound for Uber’s network",
     "published": "2026-12-09T14:00:00+00:00",
     "summary": "At its AI and Autonomy event in Palo Alto today, Rivian unveiled the D2 - a purpose-built robotaxi version of its mid-sized R2 SUV. The new badge serves as both a nod to the Star Wars droid and a way to distinguish its autonomous fleet from consumer-owned vehicles. Rivian describes the D2 as a vehicle […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Oof, tech really got expensive this year",
     "published": "2026-12-09T12:00:00+00:00",
     "summary": "In the early part of 2026, the Mac Mini was such a deal that it became hard to find. AI fanatics were buying them in droves, on a whim, using them to set up experimental OpenClaw machines. At $599 for the base model, it was hard to beat. But thanks to RAMaggedon, that deal is […]"
    },
    {
     "ref": "the_verge#6",
     "title": "New York governor says she made ‘over 500’ reforms with the help of AI",
     "published": "2026-12-09T12:00:00+00:00",
     "summary": "New York Governor Kathy Hochul announced hundreds of regulatory reforms and changes across dozens of state agencies on Wednesday as part of a sweeping effort to cut red tape using artificial intelligence - with more changes on the horizon. In a draft document shared with The Verge, Hochul's office outlined 516 proposed regulatory changes across […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Spotify is cutting 5 percent of its global workforce",
     "published": "2026-12-09T09:03:19+00:00",
     "summary": "Spotify has announced that it's laying off roughly 400 employees, which it says make up around 5 percent of its global workforce. A further 250 employees could lose their jobs next year, with those cuts subject to workers council consultation. Spotify co-CEOs Alex Norström and Gustav Söderström announced the layoffs in a blog post today, […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Skydance’s co-CEO thinks it could be as big as YouTube",
     "published": "2026-12-08T22:37:20+00:00",
     "summary": "Skydance co-CEO Ynon Kreiz says he believes the newly merged company will be able to keep up with YouTube's viewership. During the UBS Global Media and Communications Conference on Tuesday, Kreiz said, \"We believe we can compete with YouTube in terms of eyeballs,\" as reported earlier by The Hollywood Reporter. Kreiz added that Skydance, which […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Anthropic blocks Claude from cybersecurity research that could crack encryption",
     "published": "2026-12-08T21:31:00+00:00",
     "summary": "Anthropic will now prevent Claude from developing new or improved ways to break cryptography - the backbone of internet security. In its announcement, Anthropic says it's updating its usage policy in light of recent advancements that led its AI models to find weaknesses in cryptography. The safeguards will prevent users from using Claude to research […]"
    }
   ]
  }
 ]
}
</input>