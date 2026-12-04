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
     "title": "The NSA's six steps to prepare for post-quantum cryptography",
     "published": "2026-12-03T22:46:16+00:00",
     "summary": "Preparing for quantum-safe encryption means securing today's systems."
    },
    {
     "ref": "ars_technica#1",
     "title": "Man dies after eating cheesesteak, deepening mystery of tick-linked allergy",
     "published": "2026-12-03T22:27:30+00:00",
     "summary": "Researcher still don't know why tick bites sometimes spark deadly allergic reactions."
    },
    {
     "ref": "ars_technica#2",
     "title": "Amazon tightens safety rules after AI toys teach kids about knives and sex",
     "published": "2026-12-03T21:38:30+00:00",
     "summary": "Chatbot-powered toys need \"pre-approval,\" content filtering before being sold."
    },
    {
     "ref": "ars_technica#3",
     "title": "Two intact royal tombs discovered in Guatemalan jungle",
     "published": "2026-12-03T20:35:00+00:00",
     "summary": "The find could help resolve a longstanding debate about a crucial period in Maya history."
    },
    {
     "ref": "ars_technica#4",
     "title": "The Apollo 11 memorabilia hiding in Rocky for 50 years",
     "published": "2026-12-03T20:22:32+00:00",
     "summary": "Happy Rocky Day!"
    },
    {
     "ref": "ars_technica#5",
     "title": "Google gives Googlebook OS some much-needed attention in big December update",
     "published": "2026-12-03T20:01:42+00:00",
     "summary": "Google is addressing several notable pain points in its new laptop OS."
    },
    {
     "ref": "ars_technica#6",
     "title": "Ukraine’s robot missions and Russian war casualties both reach record highs",
     "published": "2026-12-03T19:50:34+00:00",
     "summary": "Ukraine quadruples-down on robots as Russia commits more human soldiers."
    },
    {
     "ref": "ars_technica#7",
     "title": "NSA advises immediate transition to quantum-safe crypto. What you should know.",
     "published": "2026-12-03T19:28:02+00:00",
     "summary": "Something is definitely afoot, but the NSA's vagueness makes it hard to know what."
    },
    {
     "ref": "ars_technica#8",
     "title": "Republican senator disrupts Ted Cruz attempt to stack FCC with Republicans",
     "published": "2026-12-03T19:17:46+00:00",
     "summary": "Sen. Tillis thwarts plan to confirm FCC candidate in package of 100 nominations."
    },
    {
     "ref": "ars_technica#9",
     "title": "Microsoft sued by families sick of data center’s 24/7 noise, high-pitched squealing",
     "published": "2026-12-03T18:39:06+00:00",
     "summary": "Microsoft-linked New Jersey data center is destroying kids’ lives, lawsuit says."
    },
    {
     "ref": "ars_technica#10",
     "title": "Ford issues massive recall after exhaust leaks kill two",
     "published": "2026-12-03T15:00:02+00:00",
     "summary": "Cracks in the catalyst’s intake cone can allow carbon monoxide into the cabin."
    },
    {
     "ref": "ars_technica#11",
     "title": "Flock's cameras are everywhere. Its customers are starting to disappear.",
     "published": "2026-12-03T14:50:20+00:00",
     "summary": "Flock is realizing that mass surveillance has a PR problem."
    },
    {
     "ref": "ars_technica#12",
     "title": "Cheaper, better, more efficient? Ford’s next hands-free assist.",
     "published": "2026-12-03T14:00:19+00:00",
     "summary": "It will show up first in the sub-$30,000 Fathom, then other gas and electric models."
    },
    {
     "ref": "ars_technica#13",
     "title": "AMD gives Ryzen 8000 lineup a second run with 7 new variants",
     "published": "2026-12-03T12:15:38+00:00",
     "summary": "New chip models match old variants, with 100 MHz trimmed off the clock speed."
    },
    {
     "ref": "ars_technica#14",
     "title": "Amazon just broke its own record for the largest launch contract in history",
     "published": "2026-12-03T10:31:08+00:00",
     "summary": "Blue Origin will supplant United Launch Alliance as Amazon Leo's leading launch provider."
    },
    {
     "ref": "ars_technica#15",
     "title": "Here's what we know about China's recent test of a space weapon",
     "published": "2026-12-03T00:54:35+00:00",
     "summary": "The test unfolded several hundred miles above Earth in late October."
    },
    {
     "ref": "ars_technica#16",
     "title": "Our 24 favorite Michael Caine performances",
     "published": "2026-12-02T21:59:12+00:00",
     "summary": "The beloved actor and two-time Oscar winner died at the age of 93."
    },
    {
     "ref": "ars_technica#17",
     "title": "Independent testing shows Army detonation didn’t spread lead through Iowa",
     "published": "2026-12-02T21:41:40+00:00",
     "summary": "The EPA said all of its data also shows no evidence of lead deposition."
    },
    {
     "ref": "ars_technica#18",
     "title": "Court forces Kalshi to stop offering underage sports gambling in New York",
     "published": "2026-12-02T20:35:19+00:00",
     "summary": "NYC residents ages 18 to 20 reportedly lost about $9 million on Kalshi this year."
    },
    {
     "ref": "ars_technica#19",
     "title": "Google reveals Gemini 4 Live and Gemini 4 Live Translate with a major speed boost",
     "published": "2026-12-02T19:21:36+00:00",
     "summary": "Google's voice models are finally getting the Gemini 4 treatment."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "אקזיט: Zenity הישראלית נמכרת ב-900 מיליון דולר",
     "published": "2026-12-04T00:17:25+00:00",
     "summary": "ענקית הסייבר האמריקאית F5 הודיעה היום (ו') שתרכוש את הסטארטאפ הישראלי Zenity ב-900 מיליון דולר בעסקה שכוללת מזומן, מניות, מענקי שימור ורכיבים נוספים. אם אכן זה יהיה הסכום הסופי מדובר יהיה ברכישה הגדולה ביותר שנרשמה אי פעם בתחום אבטחת ה-AI בישראל. זניטי, שהוקמה ב-2021 על ידי בן קליגר ומיכאל ברגורי, מפתחת פלטפורמה לאבטחת סוכני ה-AI […] The post אקזיט: Zenity הישראלית נמכרת ב-900 מיליון דולר appeared"
    },
    {
     "ref": "geektime#1",
     "title": "גופייה, זיקוקים ושיר על VPN: הכרזה כמו זו של מנכ\"ל טלגרם עוד לא ראיתם",
     "published": "2026-12-03T17:02:20+00:00",
     "summary": "אנחנו נשבעים שלא יצרנו את התמונה הזאת ב-AI. ככה באמת עלה פבל דורוב לבמה אתמול (ד') בכנס בלוקצ'יין שנערך בדובאי, בכניסה שנראתה כמו יותר כמו זו של קרב ב-WWE מאשר לכנס בלוקצ'יין. אבל אם נזיז הצידה את הצורה שבה דורוב החליט להציג אתם, על הבמה הוא הכריז על כמה שדרוגים מעניינים לטלגרם. כל הערוצים בפיד […] The post גופייה, זיקוקים ושיר על VPN: הכרזה כמו זו של מנכ\"ל טלגרם עוד לא ראיתם appeared first on גיק"
    },
    {
     "ref": "geektime#2",
     "title": "500 קורות חיים ב-3 ימים: למה תחום הגיוס בהייטק שבור?",
     "published": "2026-12-03T15:55:41+00:00",
     "summary": "כולנו מכירים מחפשי עבודה, מגייס או מגייסת ואולי אפילו חיפשתם בעצמכם עבודה לאחרונה. וגם אם לא, קראתם על זה איפשהו. תמיד שומעים את אותם הדברים, כמו: \"הגשתי מועמדות ולא חזרו אליי\", \"מועמדים עושים טעויות בריאיון\", \"עשיתם ככה? זה לא טוב\", וגם \"אם לא עשיתם ככה, זה גם לא טוב\". אז מה נכון? ואיך זה יכול […] The post 500 קורות חיים ב-3 ימים: למה תחום הגיוס בהייטק שבור? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "ענקית הדיפנס-טק Anduril פותחת משרדים בישראל",
     "published": "2026-12-03T14:57:18+00:00",
     "summary": "זה זמן מה שישנם דיווחים על כך שחברת הדיפנס-טק האמריקאית Anduril, שהוקמה על ידי ילד הפלא פאלמר לאקי (שהקים ומכר את Oculus למטא), רוצה נוכחות ישראלית. בעבר אף דווח כי לאקי נפגש עם ראש הממשלה נתניהו בצעד שנראה כמו שלב משמעותי לקראת הקמת נוכחות באזור. היום (ה') כבר קיבלנו לכך אישור רשמי. להכות שורשים בישראל […] The post ענקית הדיפנס-טק Anduril פותחת משרדים בישראל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "הגדיל בשקל תשעים: אסף רפפורט ומייסדי Wiz רכשו את מקדונלדס ישראל",
     "published": "2026-12-03T14:19:53+00:00",
     "summary": "מסע השופינג של אסף רפפורט ממשיך. אחרי שרכש בעשרות מיליוני שקלים את השליטה ב\"ישראל בידור\" ורכש את השליטה בערוץ רשת 13, עכשיו רפפורט מגדיל בשקל תשעים וביחד עם קבוצת המשקיעים שלו, הופך לבעלים החדש של רשת מקדונלדס, וזאת לאחר שהעסקה נחתמה באופן סופי ביממה האחרונה. מייסדי Wiz נכנסים לתחום הצ'יפס קבוצת הרכישה של רפפורט כוללת […] The post הגדיל בשקל תשעים: אסף רפפורט ומייסדי Wiz רכשו את מקדונלדס ישראל app"
    },
    {
     "ref": "geektime#5",
     "title": "סטארטאפ ישראלי משתמש בלייזרים כדי לייצר חשמל מהאדמה",
     "published": "2026-12-03T11:00:08+00:00",
     "summary": "הצורך במקור חשמל נקי הוא עדיין חלק משמעותי מחיינו, והכרחי עבור כדור הארץ. סטארטאפ ישראלי חושב שבניגוד למי שמחפשים חשמל נקי מהשמש (כלומר, סולארי), הם רוצים לאפשר את השימוש במקור החשמל הנקי הגדול בעולם – שנמצא דווקא מתחת לרגליים שלנו. להוזיל עלויות פי 20 הסטארטאפ הישראלי TerraWave מפתח מערכת קידוח בלייזר שרוצה להפוך את השימוש […] The post סטארטאפ ישראלי משתמש בלייזרים כדי לייצר חשמל מהאדמה appeared "
    },
    {
     "ref": "geektime#6",
     "title": "גוגל השיקה בישראל את סוכן ה-AI שלה, ועכשיו הוא חינמי",
     "published": "2026-12-03T08:33:49+00:00",
     "summary": "לפני כשבועיים גוגל הכריזה על מהלך מעניין מאוד, שהולך חזק על הראש של כל הסוכנים האישיים שכבר קיימים בשוק כמו אינסטינקט, Muse של מטא, Dots של OpenAI וקלוד דואט. היום הסוכן מתחיל להגיע גם למשתמשים שלה בישראל. מחליף שם, מגיע בחינם גוגל הכריזה לפני כשבועיים כי Gemini Spark ישנה את שמו ל-Tasks – ובמקום לקבל […] The post גוגל השיקה בישראל את סוכן ה-AI שלה, ועכשיו הוא חינמי appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "רשמי: סלקום רוכשת את אייקון גרופ, מפעילת iDigital",
     "published": "2026-12-03T08:05:25+00:00",
     "summary": "אחרי השמועות והדיווחים, עכשיו זה רשמי: סלקום הודיעה כי היא רוכשת את חברת האם של רשת iDigital, אייקון גרופ, בעסקת ענק של 500 מיליון שקלים. במסגרת העסקה, אייקון גרופ תימחק מהבורסה ותחזור להיות חברה פרטית. מקרן פיטנגו ועד לסלקום אייקון גרופ נוסדה ב-2007 על ידי שותפים בקרן פיטנגו, ובאותה השנה היא רכשה את חברת \"ידע […] The post רשמי: סלקום רוכשת את אייקון גרופ, מפעילת iDigital appeared first on גיקטיים"
    },
    {
     "ref": "geektime#8",
     "title": "עצרו הכל וקראו את ההצהרה המשותפת של אפל, גוגל, OpenAI, אנת'רופיק ועוד",
     "published": "2026-12-03T06:49:22+00:00",
     "summary": "רק בתחילת השבוע ניסתה אנת'רופיק להרגיע את עולם הטכנולוגיה ולהבהיר כי הגילויים שלה בתחום ההצפנה לא היו מסוכנים, אלא תיאורטיים בלבד – אחרי החשש ששברה את ההצפנה שעליה נבנה האינטרנט. הלילה (ה') היא פרסמה יחד עם גוגל, OpenAI, אפל, Cloudflare, אמזון, מיקרוסופט ואורקל קריאה חריגה ביותר לשנות את האופן שבו אנחנו מצפינים מידע. הרבה טיזרים, […] The post עצרו הכל וקראו את ההצהרה המשותפת של אפל, גוגל, OpenAI, "
    },
    {
     "ref": "geektime#9",
     "title": "המחשב הקוונטי הבא לא צריך עוד קיוביטים, הוא צריך פחות כבלים",
     "published": "2026-12-02T17:22:19+00:00",
     "summary": "אם תבקרו היום בכל מעבדה של מחשוב קוונטי מוליך-על, תראו את אותו המחזה: במרכז החדר תלוי מקרר דילול, אותו גליל מוזהב בגובה של אדם, ובתוכו, בטמפרטורה של 0.01 מעלות צלזיוס מעל האפס המוחלט, שבב קטן עם כמה עשרות או כמה מאות קיוביטים. מסביב למקרר, וזה החלק שאף אחד לא מצלם לפוסטר, עומדים ארונות תקשורת מלאים […] The post המחשב הקוונטי הבא לא צריך עוד קיוביטים, הוא צריך פחות כבלים appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#10",
     "title": "כמעט כל צ’יפ בעולם עובר כאן: קפצנו לסייט הישראלי של Applied Materials",
     "published": "2026-12-02T16:19:39+00:00",
     "summary": "כגיקים של טכנולוגיה אנחנו מריירים לא פעם כשאנחנו שומעים על המעבדים החדשים של אנבידיה, אפל או AMD, אבל מי שמבין, יודע ש\"בשרשרת המזון\" הטכנולוגית הזו יש חוליה, שבלעדיה, שום דבר לא היה קורה. אנחנו מדברים כמובן על החברות שמייצרות את המערכות ש… ובכן, מייצרות את השבבים האלה, ובראשן, Applied Materials. תעשיית ה-AI והסיליקון, שמגלגלת כיום […] The post כמעט כל צ’יפ בעולם עובר כאן: קפצנו לסייט הישראלי של Ap"
    },
    {
     "ref": "geektime#11",
     "title": "הכינו את הפיד: Spotify Wrapped 2026 הגיע",
     "published": "2026-12-02T15:15:27+00:00",
     "summary": "כן. חודש דצמבר הגיע, וזה אומר דבר אחד: זה שוב הזמן בשנה שבו הדופק שלכם עולה לפני שאתם מגלים את רשימת הבושה הגדולה שלכם, והרגע שבו הפידים שלכם מוצפים. ספוטיפיי השיקה היום (ד') את Wrapped 2026, סיכום השנה האישי שלה, שמגיע עם תשעה פיצ'רים חדשים, כולל אחד שיחליט אם אתם במשולש אהבה עם שני האמנים […] The post הכינו את הפיד: Spotify Wrapped 2026 הגיע appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#12",
     "title": "סטארטאפ ישראלי שנחשף הרגע עם 75 מיליון דולר רוצה להתאים את האינטרנט לסוכנים שלכם",
     "published": "2026-12-02T13:00:26+00:00",
     "summary": "לפני שבוע סיפרתי לכם כמה אני אוהב את ה-Muse שלי, ואיך הוא השיג לי כרטיסים להופעה עוד לפני שהיא נפתחה וגם סידר הנחה של מאות שקלים בביטוח הרכב. אבל גם Muse וגם שאר הסוכנים עובדים לפעמים באופן מאוד לא יעיל, פשוט כי האינטרנט לא באמת מותאם אליהם. הסתכלתם אי פעם על הסוכן שלכם מסתובב באתרים? […] The post סטארטאפ ישראלי שנחשף הרגע עם 75 מיליון דולר רוצה להתאים את האינטרנט לסוכנים שלכם appeared first on גי"
    },
    {
     "ref": "geektime#13",
     "title": "תיראו מופתעים: הפרסומות גם בדרך ל-Gemini של גוגל",
     "published": "2026-12-02T10:42:21+00:00",
     "summary": "אם ביקשתם מג'מיני המלצה על שואב רובוטי, ואז סיפרתם לו שיש לכם כלב, שטיח עבה ותקציב של 2,000 ש\"ח, נתתם לו מספיק מידע כדי לצמצם את רשימת הדגמים – ובתקווה לתת לכם את ההמלצה הכי טובה. מודעות דרושים חדשה של גוגל חושפת כי כל המידע הזה שתנדבו ל-Gemini עשוי לשמש את גוגל בקרוב כדי להציג […] The post תיראו מופתעים: הפרסומות גם בדרך ל-Gemini של גוגל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#14",
     "title": "הגאדג'ט הראשון של מיוז, Muse Charm, מגיע למשתמשים",
     "published": "2026-12-02T09:49:36+00:00",
     "summary": "מאז שמטא השיקה את סוכן הבינה המלאכותית שלה, Muse, הוא מסתמן כלהיט רציני. אני כבר סיפרתי לכם כמה אני אוהב אותו, ובתוך כשבועיים מההשקה שלו, מטא כבר הפכה את מיוז ללב של כנס המפתחים השנתי שלה. במסגרת אותו כנס, היא גם חשפה את Muse Charm, הגאדג'ט הראשון למיוז, והבטיחה כי הוא יגיע בזמן לתקופת החגים. […] The post הגאדג'ט הראשון של מיוז, Muse Charm, מגיע למשתמשים appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#15",
     "title": "פרסום ראשון: פלייטיקה מפטרת 15% מעובדיה, עשרות מהם בישראל",
     "published": "2026-12-02T08:58:09+00:00",
     "summary": "על פי המידע שהגיע לידי גיקטיים, חברת פיתוח משחקי המובייל הישראלית Playtika הודיעה היום (ד') לעובדיה על מהלך קיצוצים נרחב במסגרתו תפטר כ-15% מעובדיה. המשמעות הישירה היא שעשרות עובדים ישראליים יפוטרו במסגרת המהלך. עם זאת, רוב הפיטורים יתמקדו בסניפים של החברה בשאר העולם. המשחקים הוותיקים התכווצו, המשחק עם דיסני הפך ללהיט פלייטיקה מתמחה בפיתוח ובהפצה […] The post פרסום ראשון: פלייטיקה מפטרת 15% מעובדי"
    },
    {
     "ref": "geektime#16",
     "title": "התשובה האמריקאית למודלים הסינים: אמזון משיקה את Ergo",
     "published": "2026-12-02T07:43:46+00:00",
     "summary": "רבים חשבו שההשקעה של אמזון ב-AI מסתכמת בעיקר כסף שהיא שפכה על אנת'רופיק (18 מיליארד דולר) וב-OpenAI (כ-50 מיליארד) והאמת? קשה להאשים אותם, כי בשנה האחרונה אמזון די שקטה בכל הנוגע למודלים בפיתוח עצמי. את התחושה הזו שיקף על הבמה בכנס AWS re:Invent גם פיטר דה סנטיס, סגן נשיא בכיר ומוביל פעילות ה-AI של אמזון, […] The post התשובה האמריקאית למודלים הסינים: אמזון משיקה את Ergo appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Qwen4-35B-A3B",
     "published": "2026-12-04T02:12:12+00:00",
     "summary": "Article URL: https://huggingface.co/Qwen/Qwen4-35B-A3B Comments URL: https://news.ycombinator.com/item?id=50755448 Points: 238 # Comments: 46"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "I quit big tech to build with AI",
     "published": "2026-12-04T00:55:48+00:00",
     "summary": "Author here. I’m a career mechanical/product-design engineer (23 years in hardware, first real software build) who left Big Tech in April to build a first-principles engineering physics engine solo with coding agents (LLMs formulate symbolic residual equations R(x) = 0), and an independent deterministic solver handles all the math and goal-seeking. Across 1,000+ sessions, ~300k LOC, and a test sui"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "macOS 27.3: New \"Accessibility\" Permission Warning",
     "published": "2026-12-03T21:41:18+00:00",
     "summary": "Article URL: https://wojciechkulik.pl/blog/macos-27-3-new-accessibility-permission-warning-is-beyond-ridiculous/ Comments URL: https://news.ycombinator.com/item?id=50752861 Points: 241 # Comments: 175"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090",
     "published": "2026-12-03T20:30:54+00:00",
     "summary": "Article URL: https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 Comments URL: https://news.ycombinator.com/item?id=50751970 Points: 249 # Comments: 52"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "NixOS 26.11",
     "published": "2026-12-03T19:24:34+00:00",
     "summary": "Article URL: https://nixos.org/blog/announcements/2026/nixos-2611/ Comments URL: https://news.ycombinator.com/item?id=50751083 Points: 421 # Comments: 175"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Post-quantum key exchange in Tailscale v1.106",
     "published": "2026-12-03T18:29:02+00:00",
     "summary": "Article URL: https://tailscale.com/blog/pqc-key-exchange Comments URL: https://news.ycombinator.com/item?id=50750276 Points: 352 # Comments: 60"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Prelude 9B open European model",
     "published": "2026-12-03T17:32:51+00:00",
     "summary": "Article URL: https://openeurollm.eu/blog/prelude-announcement Comments URL: https://news.ycombinator.com/item?id=50749376 Points: 832 # Comments: 210"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Rex is now available to everyone",
     "published": "2026-12-03T17:20:53+00:00",
     "summary": "Article URL: https://www.superlogical.com/updates/rex-available-to-everyone Comments URL: https://news.ycombinator.com/item?id=50749139 Points: 721 # Comments: 247"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Laravel for COBOL",
     "published": "2026-12-03T16:37:44+00:00",
     "summary": "Article URL: https://github.com/pihedy/laravel-cobol Comments URL: https://news.ycombinator.com/item?id=50748433 Points: 401 # Comments: 124"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "How far behind are open-weight models?",
     "published": "2026-12-03T16:22:57+00:00",
     "summary": "Article URL: https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html Comments URL: https://news.ycombinator.com/item?id=50748168 Points: 566 # Comments: 457"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model",
     "published": "2026-12-03T15:52:34+00:00",
     "summary": "Article URL: https://github.com/MiniMax-AI/MiniMax-M4 Comments URL: https://news.ycombinator.com/item?id=50747624 Points: 441 # Comments: 150"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Mistral Crash Dynamics, aka Crashtral",
     "published": "2026-12-03T14:02:25+00:00",
     "summary": "Article URL: https://mistral.ai/news/mistral-crash-dynamics/ Comments URL: https://news.ycombinator.com/item?id=50745806 Points: 152 # Comments: 12"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "All software sucks (2007)",
     "published": "2026-12-03T13:16:56+00:00",
     "summary": "Article URL: https://harmful.cat-v.org/software/ Comments URL: https://news.ycombinator.com/item?id=50745164 Points: 190 # Comments: 221"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Cloudflare will be fully post-quantum in 2027",
     "published": "2026-12-03T12:26:38+00:00",
     "summary": "Article URL: https://blog.cloudflare.com/project-quantum-leap/ Comments URL: https://news.ycombinator.com/item?id=50744609 Points: 784 # Comments: 415"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Launching S3 Wormhole",
     "published": "2026-12-02T21:15:08+00:00",
     "summary": "Article URL: https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html Comments URL: https://news.ycombinator.com/item?id=50736311 Points: 176 # Comments: 48"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "Man hooks up his 1994 Jeep Cherokee to ChatGPT",
     "published": "2026-12-02T21:04:24+00:00",
     "summary": "Article URL: https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding Comments URL: https://news.ycombinator.com/item?id=50736151 Points: 188 # Comments: 104"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "IEEE President’s Note: A Global Enterprise, A Shared Mission",
     "published": "2026-12-01T19:00:01+00:00",
     "summary": "IEEE is the world’s largest technical professional organization, yet that distinction understates the breadth of what this community accomplishes. Serving as your 2026 president has been one of the greatest honors of my professional life, and it has offered a rare vantage point to witness the full reach of IEEE’s mission. Over the course of this year, I have seen IEEE not as a set of independent p"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Rethinking governance for AI at scale",
     "published": "2026-12-03T14:00:00+00:00",
     "summary": "The golden rule of good design is: The most sophisticated solutions are almost invisible. A well-designed transit system gets riders where they need to go without asking them to decipher cryptic signage. A thoughtfully designed machine displays operational controls where users intuitively expect to find them. That kind of frictionless experience starts at the blueprint…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Building for two complementary modes of AI work",
     "published": "2026-12-03T14:00:00+00:00",
     "summary": "To decide how much authority to grant an AI system, first ask whether having a human in the loop would actually improve the outcome. With Gartner predicting that AI will resolve 80% of common customer service issues by 2029, more companies are weighing where to draw the line between AI assistance and AI autonomy. Consider,…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The Download: A renewables power couple and encryption alarm bells",
     "published": "2026-12-03T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. How renewables can work together for cheaper power —Casey Crownhart A partnership can be a beautiful thing, especially when each member’s strengths complement the other’s. I’m thinking peanut butter and jelly,…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "How renewables can work together for cheaper power",
     "published": "2026-12-02T17:01:00+00:00",
     "summary": "A partnership can be a beautiful thing, especially when each member’s strengths complement the other’s. I’m thinking peanut butter and jelly, Thelma and Louise, and—of course—wind and solar power. Famously, the sun doesn’t always shine and the wind doesn’t always blow, so these key renewable resources don’t produce electricity constantly. But wind and solar are…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: Nvidia’s chip smuggling admission and the noise hurting animals",
     "published": "2026-12-02T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Jensen Huang has admitted Nvidia chips were smuggled into China After repeatedly dismissing claims that Nvidia’s chips were being diverted to China, Jensen Huang yesterday acknowledged for the first time that…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "Roundtables: What’s Working, What’s Changing, What’s Next in 2027",
     "published": "2026-12-02T10:00:00+00:00",
     "summary": "Thursday, December 10, 2026 As 2026 comes to a close, what were the biggest storylines that unfolded across AI and climate tech? And what’s coming in 2027? Join MIT Technology Review executive editor Niall Firth in conversation with senior climate reporter Casey Crownhart and AI reporter Grace Huckins as they dissect what happened and look…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Building the next cognitive network",
     "published": "2026-12-01T15:00:00+00:00",
     "summary": "For decades, classical binary computing has formed the foundation of modern digital technology. This deterministic, rule-based system is highly precise and predictable—perfect for mathematical logic, spreadsheets, and database management. But today’s workloads are far more ambiguous and probabilistic in nature. Agentic AI, advanced robotics, and molecular simulations, for instance, are inherently "
    },
    {
     "ref": "mit_tech_review#7",
     "title": "The Download: AI’s impacts on cryptography and medicine",
     "published": "2026-12-01T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Anthropic’s bombshell cryptography breakthrough is kind of fine, actually After days of wild rumors, Anthropic has published new findings in cryptography with potential implications for algorithms that secure data against quantum…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Securing the enterprise with AI detection and response",
     "published": "2026-12-01T13:00:00+00:00",
     "summary": "A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the results. The results look credible, but no one can explain which files, identities, applications, or permissions the agent used, or whether it crossed…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "Raising the stakes for enterprise networks with AI modernization",
     "published": "2026-12-01T12:00:00+00:00",
     "summary": "Enterprise networks are under severe strain. As companies rush to deploy artificial intelligence, the technology is quickly becoming the biggest source of demand on the network. Now, agentic AI is adding to the load. Tasks conducted by AI agents generate an estimated 450% more network traffic than the same tasks done by human workers. As…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Creating tables and data entry in Datasette (Datasette Advent Day 3)",
     "published": "2026-12-03T23:59:21+00:00",
     "summary": "Creating tables and data entry in Datasette (Datasette Advent Day 3) Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the \"label column\" for a table ( added in Datasette 1.0a47 ), so that when that table is included in a relationship Datasette knows whi"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette-graphql 3.1a0",
     "published": "2026-12-03T19:04:57+00:00",
     "summary": "Release: datasette-graphql 3.1a0 The most notable features in this release for the Datasette GraphQL API endpoint plugin: GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. #97 Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. #106 GraphiQL now sends queries to the correct en"
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Matthew Prince",
     "published": "2026-12-03T05:06:41+00:00",
     "summary": "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards. — Matthew Prince , Cloudflare CEO, on the Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle on t"
    },
    {
     "ref": "simon_willison#3",
     "title": "Datasette Charts: Datasette Advent Day 2",
     "published": "2026-12-02T23:59:03+00:00",
     "summary": "Datasette Charts: Datasette Advent Day 2 Datasette Charts is a brand new plugin for Datasette, which suggests charts automatically based on the shape of your data. I recorded a new video demo where I take iNaturalist sightings of brown pelicans and explore them using maps, line charts, bar charts, calendar heatmaps and box charts. Tags: visualization , youtube , datasette , datasette-charts"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette 1.0a47",
     "published": "2026-12-02T20:09:05+00:00",
     "summary": "Release: datasette 1.0a47 Several neat new features in today's Datasette alpha: Incoming many-to-one rows are now represented on the table page in the same way as many-to-many rows in Datasette 1.046 . You can now re-arrange the order in which columns are shown on the table in a way that mixes the relationship columns with the regular table content. Previously the relationships always came at the "
    },
    {
     "ref": "simon_willison#5",
     "title": "Large CSV imports in Datasette (Datasette Advent Day 1)",
     "published": "2026-12-01T23:59:01+00:00",
     "summary": "Large CSV imports in Datasette (Datasette Advent Day 1) My open source project Datasette has accumulated a lot of new features this year that I haven't done a great job in explaining. I've decided to fix that this December through an advent calendar format: every day up to Christmas I'll be publishing a short video demonstrating a new feature of Datasette or the wider Datasette plugin ecosystem. T"
    },
    {
     "ref": "simon_willison#6",
     "title": "datasette 1.0a46",
     "published": "2026-12-01T23:08:10+00:00",
     "summary": "Release: datasette 1.0a46 The big new feature in this alpha is large CSV imports, which I demonstrate in the first video in a new advent calendar series that I'm planning on running up to Christmas. Also in this release: row pages now list incoming many-to-one foreign key rows, in a similar format to the new many-to-many feature , e.g. at the bottom of this legislators database page for Alexandria"
    },
    {
     "ref": "simon_willison#7",
     "title": "ty 1.0",
     "published": "2026-12-01T21:53:09+00:00",
     "summary": "ty 1.0 Astral's fast type checker for Python has hit 1.0, and they now \"recommend it for production use\". ty is now the default and most widely-deployed type checker at OpenAI, providing coverage for many millions of lines of critical Python. Internally, migrating to ty resulted in a median 24x speedup and 73% reduction in peak memory usage . It has built-in support for Django provided the django-"
    },
    {
     "ref": "simon_willison#8",
     "title": "AT Protocol: The Spaces Public Beta is Now Live",
     "published": "2026-12-01T20:48:54+00:00",
     "summary": "AT Protocol: The Spaces Public Beta is Now Live Huge new feature for AT Protocol, the open protocol standard and network used by Bluesky. Up until now everything you publish on AT Protocol has been public (and extensively mirrored across the public network). This new work introduces a model for private and selectively shared data: Spaces expands the open social internet by introducing a way to bui"
    },
    {
     "ref": "simon_willison#9",
     "title": "Quoting Josh Dunsterville",
     "published": "2026-12-01T16:10:18+00:00",
     "summary": "Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX — Josh Dunsterville , responding to Cursor is now Grok Build Tags: grok , ai , cursor"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Tesla shareholders lavish praise on Elon Musk and his robots — and avoid SpaceX merger talks",
     "published": "2026-12-04T00:06:25+00:00",
     "summary": "At Tesla's annual meeting in Austin on Thursday, shareholders spent 90 minutes fawning over Elon Musk's sci-fi roadmap - robotaxis, humanoid armies, and an \"abundant\" future - while dutifully ignoring the $3.7 trillion elephant in the room: a potential merger with SpaceX. The reason they avoided the topic was clear from the get-go: Tesla said […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Silicon Valley, is this your king?",
     "published": "2026-12-03T23:15:00+00:00",
     "summary": "You know, I was told by a lot of AI-boosters that Jensen Huang was an indispensable genius, that Nvidia - no, the entire AI industry - couldn't possibly do without him, that he was ferociously competent and had negotiated supply chain deals no one else possibly could. And what I saw in the Senate Banking […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Rumors of the encryption AI apocalypse keep coming",
     "published": "2026-12-03T22:59:14+00:00",
     "summary": "The warnings have become dire. \"Do not ignore this. Do not underestimate it,\" Cloudflare CEO Matthew Prince wrote on X. \"hearing … it's probably over for [Bitcoin],\" read a popular X post. More advanced encryption standards are needed \"as soon as possible,\" declared a group of some of the world's most powerful tech companies. Rumors […]"
    },
    {
     "ref": "the_verge#3",
     "title": "9 big moments from Jensen Huang’s hearing",
     "published": "2026-12-03T21:47:18+00:00",
     "summary": "Nvidia CEO Jensen Huang just spent around three hours before the Senate Banking Committee, where lawmakers grilled him on national security concerns and AI chip smuggling to China. They also questioned him about his affairs with former Megaspeed executive and alleged Chinese spy Alice Huang and Nvidia vice president of healthcare Kimberly Powell. He was […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Congress to Jensen: Seriously?",
     "published": "2026-12-03T21:36:56+00:00",
     "summary": "In his first public hearing since his affair with a suspected Chinese spy came to light, Nvidia CEO Jensen Huang presented himself as a chastened man. For the last several years, he's led one of the most valuable companies in the world at the forefront of a rapidly developing technology. But for the first few […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Twitch’s new CEO says gaming prepared him to become an executive",
     "published": "2026-12-03T21:33:10+00:00",
     "summary": "Twitch announced today that its new CEO will be Stephen Gillett, who is currently the CEO of the health tech company Verily. The news comes one day after Dan Clancy, Twitch's current CEO, said he would be stepping down. Gillett, who in 2019 published a blog post titled \"How Gaming Prepared Me for the Business […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Google’s easy-to-use mesh router is on sale for nearly a third of its usual price",
     "published": "2026-12-03T21:28:07+00:00",
     "summary": "When it comes to home Wi-Fi, I’m firmly in the camp of “if it ain’t broke, don’t fix it,” but the Google Nest WiFi Pro might convince me to finally upgrade my aging setup. At just $69.99 per unit from Best Buy — down from the single-unit price of $199.99 — the prospect of equipping […]"
    },
    {
     "ref": "the_verge#7",
     "title": "OpenAI slapped with a human rights complaint over its climate pollution",
     "published": "2026-12-03T20:22:46+00:00",
     "summary": "OpenAI is failing to prevent \"human rights harms\" brought on by the effects of energy-hungry AI data centers on climate change, a new complaint filed with the United Nations Human Rights Council alleges. The complaint makes the case that OpenAI is \"failing to take adequate action to prevent or mitigate the human rights harms to […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Sony is offering preorders for refurbished PS5s — this is where we’re at",
     "published": "2026-12-03T20:13:23+00:00",
     "summary": "If you’ve been scrambling to buy a PlayStation 5 to gift for the holidays, or just to give yourself to play Grand Theft Auto VI, you know how difficult it’s been to find one. Third-party sellers are happy to gouge the price, but an opportunity to get one while also saving some money? I must […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Amazon and Best Buy are running ‘buy two get one free’ video game sales",
     "published": "2026-12-03T18:42:42+00:00",
     "summary": "Other than the $50 off deal happening on the Nintendo Switch 2, gaming console deals were a rarity this Black Friday and Cyber Monday. There were no deals happening for the Sony PlayStation 5 and Xbox Series S and X, and you were lucky enough find one available at full price, if at all. However, […]"
    }
   ]
  }
 ]
}
</input>