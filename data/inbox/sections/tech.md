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
     "title": "In Memoriam: Clint Eastwood",
     "published": "2026-12-23T23:10:59+00:00",
     "summary": "Ars pays tribute to the late, great actor/director with a dozen of our favorite Eastwood movies."
    },
    {
     "ref": "ars_technica#1",
     "title": "Facing congressional inquiries, SpaceX details its restrictions on Starlink in Ukraine",
     "published": "2026-12-23T21:00:50+00:00",
     "summary": "SpaceX says Air Force agreed with its restrictions on Ukrainian drone communications."
    },
    {
     "ref": "ars_technica#2",
     "title": "One of the most intricate planetary missions ever stung by its own complexity",
     "published": "2026-12-23T19:00:10+00:00",
     "summary": "BepiColombo's failure to ditch its sunshield could have limited impacts on scientific return."
    },
    {
     "ref": "ars_technica#3",
     "title": "\"Avoid Americanisms\": Drowning in AI complaints, UK judge suggests better prompts",
     "published": "2026-12-23T18:30:32+00:00",
     "summary": "Without good prompts, AI writes too many words too quickly."
    },
    {
     "ref": "ars_technica#4",
     "title": "Hundreds of papers include randomly generated data",
     "published": "2026-12-23T17:50:51+00:00",
     "summary": "Only a subset of cases present the random data as genuine, though."
    },
    {
     "ref": "ars_technica#5",
     "title": "Chip crunch expected to worsen in 2027 as Trump warns of “large-scale trade war”",
     "published": "2026-12-23T17:22:03+00:00",
     "summary": "Feared China crackdown on rare earths could slow chip production globally."
    },
    {
     "ref": "ars_technica#6",
     "title": "Roku's home screen is recommending Fox apps following acquisition",
     "published": "2026-12-23T17:20:38+00:00",
     "summary": "Users can opt out of recommendations."
    },
    {
     "ref": "ars_technica#7",
     "title": "US AI regulations, from principles to (a lack of) actions",
     "published": "2026-12-23T16:01:07+00:00",
     "summary": "Dr. Alondra Nelson talks about how the US might handle AI regulation."
    },
    {
     "ref": "ars_technica#8",
     "title": "Starship’s triumph in Texas this week is a victory for NASA, too",
     "published": "2026-12-23T15:34:47+00:00",
     "summary": "Starship may be an absurd lunar lander, but NASA needs it to succeed."
    },
    {
     "ref": "ars_technica#9",
     "title": "We found the crypto wallets used to funnel hundreds of millions to Trump and his sons",
     "published": "2026-12-23T15:30:14+00:00",
     "summary": "Artificial intelligence detected patterns across tens of thousands of transactions between dozens of accounts."
    },
    {
     "ref": "ars_technica#10",
     "title": "Slate starts truck production, says deliveries will start in 2026",
     "published": "2026-12-23T14:41:35+00:00",
     "summary": "Now it’s time to see how many of those preorders turn into real orders."
    },
    {
     "ref": "ars_technica#11",
     "title": "Trump admin cites BAAJA to dismiss Washington tribe’s burial grounds lawsuit",
     "published": "2026-12-23T12:00:55+00:00",
     "summary": "Lummi Nation filed case 7 months before law went into effect after telecom damaged remains, cultural resources on ancestral lands."
    },
    {
     "ref": "ars_technica#12",
     "title": "Ars Technica's top video games of 2026",
     "published": "2026-12-23T12:00:48+00:00",
     "summary": "Wait, were there games released this year that weren't GTA VI ?"
    },
    {
     "ref": "ars_technica#13",
     "title": "NASA schedules emergency spacewalks for space station due to thermal issue",
     "published": "2026-12-22T23:14:44+00:00",
     "summary": "Historically, NASA has moved quickly to address issues with the cooling system."
    },
    {
     "ref": "ars_technica#14",
     "title": "SpaceX just seized the \"holy grail\" of rocketry on the mudflats of South Texas",
     "published": "2026-12-22T22:30:19+00:00",
     "summary": "It turns out the holy grail of rocketry is not jeweled and golden. It's silver and black."
    },
    {
     "ref": "ars_technica#15",
     "title": "Unusual helpers: Helicopter tree trimmers and railway robots with chainsaws",
     "published": "2026-12-22T20:54:28+00:00",
     "summary": "Who cuts it better: Japan's dual-arm robots or helicopters with circular saws?"
    },
    {
     "ref": "ars_technica#16",
     "title": "An 8-year-old Linux kernel flaw gives attackers root access",
     "published": "2026-12-22T20:30:45+00:00",
     "summary": "The privilege escalation flaw dates back to December 2018."
    },
    {
     "ref": "ars_technica#17",
     "title": "US unseals indictment unmasking two allegedly key ShinyHunters hackers",
     "published": "2026-12-22T19:55:05+00:00",
     "summary": "Accused ShinyHunters hackers face decades in prison if convicted."
    },
    {
     "ref": "ars_technica#18",
     "title": "Live-action Legend of Zelda gets first trailer",
     "published": "2026-12-22T19:30:18+00:00",
     "summary": "\"The world as we know it is changing. A great evil rises from the deep. Soon all that we know will be lost.\""
    },
    {
     "ref": "ars_technica#19",
     "title": "Congress just made it a lot harder for Trump to keep his trade truce with China",
     "published": "2026-12-22T17:20:26+00:00",
     "summary": "Congress calls it the “strongest package of export controls of all time.” China calls it \"coercion.\""
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין את מכונת הגילוח",
     "published": "2026-12-24T09:11:51+00:00",
     "summary": "בזמן שבישראל אנחנו עדיין תלויים בנהגי המוניות שמחליטים אם בא להם להסיע אתכם ממקום למקום ומתי ובאיזה תעריף ואם לקבל אשראי או שהמסופון ממש במקרה הפסיק לפעול… בעולם כבר מתקדמים לסוג אחר לחלוטין של תחבורה שיתופית אוטונומית: טסלה הגיעה אתמול לסוג של הישג משמעותי, כשהלקוח הפרטי הראשון קיבל את ה-Cybercab, המונית האוטונומית הפרטית הראשונה שלה. […] The post טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין"
    },
    {
     "ref": "geektime#1",
     "title": "באחד העדכונים החשובים שלה בשנים האחרונות, וואטסאפ עוברת להצפנה פוסט-קוונטית",
     "published": "2026-12-24T08:03:32+00:00",
     "summary": "אחרי שבמשך שנים וואטסאפ דאגה להזכיר לכם בכל שיחה חדשה שההודעות שלכם מוצפנות מקצה לקצה, היא מתחילה עכשיו לשדרג משמעותית את שכבת ההגנה הזאת. ובניגוד ללא מעט פיצ'רים חדשים שנוחתים באפליקציה, את השינוי הזה אתם כנראה בכלל לא תרגישו, אבל הוא אחד החשובים כנראה שלה בשנים הקרובות. ה\"שבת שלום\" של הדודה שלכם תוצפן פוסט-קוונטית אפליקציית […] The post באחד העדכונים החשובים שלה בשנים האחרונות, וואטסאפ עוברת להצ"
    },
    {
     "ref": "geektime#2",
     "title": "אפליקציית Robotaxi של טסלה זמינה בישראל ואף אחד לא יודע למה",
     "published": "2026-12-23T15:36:42+00:00",
     "summary": "בשבוע שעבר הושבעה ממשלת ישראל ה-38, ואנחנו כבר כתבנו את ה-Wishlist הטכנולוגי שלנו, שכללה גם כמה בקשות משרת התחבורה החדשה. אחרי יותר מדי הבטחות שלא התממשו בנוגע לכניסתה של התחבורה השיתופית לישראל, להפעלת פונקציות הנהיגה האוטונומיות של טסלה בישראל (FSD) וכמובן גם להשתתפותה של ישראל בפיילוט להפעלת שירותי Robotaxi של טסלה, כבר אין לנו יותר […] The post אפליקציית Robotaxi של טסלה זמינה בישראל ואף אחד ל"
    },
    {
     "ref": "geektime#3",
     "title": "פאלו אלטו רוכשת עוד סטארטאפ ישראלי במאות מיליוני דולרים",
     "published": "2026-12-23T14:23:11+00:00",
     "summary": "שמישהו יגזור ל-Palo Alto Networks את כרטיס האשראי, כי נראה שזה יוצא משליטה. היום (ד') מודיעה פאלו אלטו על כוונתה לרכוש את הסטארטאפ הישראלי Terra Security – הסטארטאפ השביעי שהחברה רוכשת השנה בישראל והחמישי בשבועיים האחרונים בלבד. החברה לא פרסמה את סכום הרכישה אולם על פי הערכות מדובר בכמה מאות מיליוני דולרים עד חצי מיליארד […] The post פאלו אלטו רוכשת עוד סטארטאפ ישראלי במאות מיליוני דולרים appeared"
    },
    {
     "ref": "geektime#4",
     "title": "\"יישארו לך רק הגאונים שהקרנות מחו\"ל באות וחוטפות\"",
     "published": "2026-12-23T13:55:59+00:00",
     "summary": "ההייטק הישראלי עדיין רושם אקזיטים של מיליארדי דולרים, אבל מתחת לפני השטח מתחולל תהליך שקט יותר: מספר קרנות ההון סיכון הישראליות שמשקיעות באופן פעיל הולך ומצטמצם, והכסף הגדול זורם לקרנות האמריקאיות. אבי אייל, שותף מייסד באנטרי קפיטל (Entrée Capital), רואה את התהליך הזה מקרוב. הקרן שלו מנהלת כ-1.5 מיליארד דולר, ומהפורטפוליו שלה יצאו בין היתר […] The post \"יישארו לך רק הגאונים שהקרנות מחו\"ל באות וחוט"
    },
    {
     "ref": "geektime#5",
     "title": "רגולציה, דיגיטציה ו-AI: המחלקות המשפטיות בהייטק מתכוננות ל-2027",
     "published": "2026-12-23T12:57:57+00:00",
     "summary": "אם אתם יועצים משפטיים או מזכירי חברות, אתם בטח מכירים את הניסיון להחזיק את כל הכדורים באוויר, ובמקביל לחשוב גם על מה שמחכה מעבר לפינה: ישיבות דירקטוריון, דרישות רגולטוריות, החלטות שצריך לעקוב אחריהן, תוכניות עבודה שצריך לגבש ומשימות שלא תמיד ברור מתי יגיעו לסיומן. במקביל, כלים דיגיטליים ויכולות AI פותחים אפשרויות חדשות לייעול העבודה. אבל […] The post רגולציה, דיגיטציה ו-AI: המחלקות המשפטיות בהייטק"
    },
    {
     "ref": "geektime#6",
     "title": "עליתם בגורל? מספרי אשראי ותעודות זהות של מנויי פיס דלפו",
     "published": "2026-12-23T12:48:09+00:00",
     "summary": "מפעל הפיס עדכן היום (ד') חלק מהמנויים של תוכנית ההטבות שלו בעקבות גישה בלתי מורשית לשרת של ספק חיצוני, והודיע כי הפעיל תוכנית תגובה לאירוע אבטחת מידע. על פי הממצאים בשלב זה, האירוע נוגע למאגר מידע שכולל פרטים על עסקאות שבוצעו במסגרת מועדון ההטבות של מנוי פיס במהלך 2026. מההודעה של מפעל הפיס עולה שהמידע […] The post עליתם בגורל? מספרי אשראי ותעודות זהות של מנויי פיס דלפו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "מרכז מחשוב קוונטי חדש יוקם ולא יוקם בהשקעה של 250 מיליון שקל",
     "published": "2026-12-23T12:12:23+00:00",
     "summary": "ישראל מנסה לסגור את הפער מול מדינות מתקדמות אחרות בתחום המחשוב הקוונטי, ומקימה מרכז לאומי חדש בירושלים בהשקעה של 250 מיליון שקל. מתוך הסכום, 20 מיליון שקל מגיעים מהרשות לפיתוח ירושלים וממשרד ירושלים ומסורת ישראל, ומימון נוסף מהמגזר הפרטי ומהאקדמיה. התקווה היא שחברות ישראליות יאפשרו \"קפיצה קוונטית\". כמעט כל הסטארטאפים הישראלים בתחום – בפנים המרכז […] The post מרכז מחשוב קוונטי חדש יוקם ולא יוקם בהש"
    },
    {
     "ref": "geektime#8",
     "title": "גוגל הודתה בטעות ששיקרה על השפעות ה-AI. ואז מיהרה למחוק",
     "published": "2026-12-23T09:59:33+00:00",
     "summary": "בשנים האחרונות נשמעו לא מעט אזהרות מצד אתרי תוכן, בעלי אתרים ויוצרים ברשת שהזהירו שסיכומי ה-AI של גוגל פוגעים קשות בתנועת הגולשים אליהם. גם אנחנו הזהרנו מזה לא פעם, כולל הפגיעה שגוגל תספוג בעצמה. אבל בגוגל הקפידו שוב ושוב להכחיש את הטענות, להתעלם מהמחקרים שהצביעו על ירידה בקליקים ממנוע החיפוש שלה, וטענו שהתנועה שמגיעה מפיצ'רי […] The post גוגל הודתה בטעות ששיקרה על השפעות ה-AI. ואז מיהרה למחוק app"
    },
    {
     "ref": "geektime#9",
     "title": "מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב",
     "published": "2026-12-23T09:00:29+00:00",
     "summary": "אחד המוקדים הכי חשובים של קהילות טכנולוגיות הוא מיטאפים – ושם במיוחד, התוכן הוא המלך. כשמדברים על AI, קל ליפול במלכודות ריקות של הייפ ומומחים-בין-לילה. אבל מובילי AI אמיתיים לא יספרו לכם שהם כאלה – אתם כבר תראו את זה בעצמכם. קחו לדוגמה את חברת NiCE, שהפכה את עקרון ה-AI first לחלק בלתי נפרד מהמערכות […] The post מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב appeared firs"
    },
    {
     "ref": "geektime#10",
     "title": "על הכוונת של האוצר: קלוד ו-ChatGPT, נטפליקס, הרכב החשמלי והקניות בעלי אקספרס ואילת",
     "published": "2026-12-23T08:32:10+00:00",
     "summary": "גיקים, הכינו את הארנקים, כי תקציב המדינה החדש עשוי להכאיב במיוחד לאוהבי טכנולוגיה והמשתמשים הכבדים בשירותים טכנולוגיים בינלאומיים. מדיווח חדש עולה כי בכירי משרד האוצר שמים על הכוונת את כל מה שאנחנו אוהבים: מהרכבים החשמליים, דרך הגאדג'טים באילת והחבילות מחו\"ל – ועד למינויים שלכם לשירותי ה-AI הפופולריים. גם הקלוד שלכם יתייקר קודם כול, אנחנו שמים […] The post על הכוונת של האוצר: קלוד ו-ChatGPT, נטפלי"
    },
    {
     "ref": "geektime#11",
     "title": "אחרי ההתקפלות של מטא: אינסטינקט שוב זמין בוואטסאפ בישראל",
     "published": "2026-12-23T06:59:48+00:00",
     "summary": "אחרי שרשות התחרות יצאה נגד הצעד של מטא, והגישה בקשה לצו מניעה נגד חסימת הסוכן Instinct בוואטסאפ על ידי מטא, ואחרי הגיבוי מבית המשפט, נאלצת מטא לציית לצו המניעה הזמני. ואם התגעגעתם לאינסטינקט שלכם בוואטסאפ, זה הזמן לשלוח לו הודעת \"ער?\". לכו לחבק את האינסטינקט שלכם אחרי כמה ימים שהאינסטינקט לא היה זמין בוואטסאפ (גם […] The post אחרי ההתקפלות של מטא: אינסטינקט שוב זמין בוואטסאפ בישראל appeared first "
    },
    {
     "ref": "geektime#12",
     "title": "מעכשיו אפשר לשלוח את אינסטינקט לקנות בשבילכם באמזון",
     "published": "2026-12-22T13:48:12+00:00",
     "summary": "האם נגמרו הימים שבהם היינו צריכים לחרוש את אמזון שעות כדי למצוא מוצר נכון במחיר נורמלי שגם מגיע במשלוח לארץ?… בקרוב אולי זו תהיה משימה לסוכן ה-AI, שרק לפני שבוע נחסם בוואטסאפ, ומקבל עכשיו גישה ישירה למאות מיליוני מוצרים. יש כוכבית אמזון ואינסטינקט הכריזו על שיתוף פעולה שבמסגרתו יהפוך אינסטינקט לסוכן ה-AI האישי הראשון שאינו […] The post מעכשיו אפשר לשלוח את אינסטינקט לקנות בשבילכם באמזון appeared f"
    },
    {
     "ref": "geektime#13",
     "title": "עובדי איילנד יקבלו 100 מיליון דולר, אבל כמה מזה באמת יישאר להם?",
     "published": "2026-12-22T12:32:20+00:00",
     "summary": "עובד בחברת הייטק מקבל אופציות או מניות כחלק מתנאי ההעסקה שלו. האופציות ניתנות לו במסלול רווח הון והוא יודע שהמס עליהן, אם יוחזקו שנתיים אצל הנאמן, יהיה 25% (ובתוספת \"מס יסף\" שנקרא לעיתים \"מס עשירים\" – עד 30%). הוא עובד, החברה צומחת, המניות שוות יותר, ויום אחד מגיעה סוף סוף הזדמנות למכור חלק מהן בעסקת […] The post עובדי איילנד יקבלו 100 מיליון דולר, אבל כמה מזה באמת יישאר להם? appeared first on גיק"
    },
    {
     "ref": "geektime#14",
     "title": "לא כל דבר צריך LLM: הארכיטקטורה שחסכה לנו 94% מעלויות הטוקנים",
     "published": "2026-12-22T12:02:14+00:00",
     "summary": "מאת אורי אליש השאלה הארכיטקטונית המרכזית שמטרידה כיום צוותי הנדסה ומוצר היא מתי נכון להשתמש ב-LLMs, ומתי עדיף להסתמך על קוד מסורתי, דטרמיניסטי ואמין? זאת השאלה שהובילה גם אותנו כשהחלטנו לבנות סוכנים אוטונומיים שעובדים על ניהול תקציבי קמפיינים ב-Meta, ועל פענוח קריאייטיבים מורכבים במודלים מולטי-מודאליים. בהרצאה שהעברנו במיטאפ משותף של פאפאיה גיימינג וגיקטיים, הצגנו את […] The post לא כל דבר צריך LL"
    },
    {
     "ref": "geektime#15",
     "title": "ראיתם חבילות גלישה בחו\"ל \"ללא הגבלה\"? עכשיו תראו את האותיות הקטנות",
     "published": "2026-12-22T11:20:40+00:00",
     "summary": "למרות שעונת החגים מאחורינו, נראה שבחברות הסלולר רוצים לגרום לכם לחזור ולרכוש חבילות גלישה לחו\"ל דרכן, ולהפסיק לעשות את זה דרך Airalo ושאר השירותים שהפסיקו את מחירי השחיטה שלהן. כעת, רק זמן קצר אחרי שהחזירה את \"החו\"ל כלול\", אותה ספקית סלולר משיקה גם חבילות גלישה נפרדות לחו\"ל עם הבטחה מאוד נוצצת שלא שמענו כבר זמן […] The post ראיתם חבילות גלישה בחו\"ל \"ללא הגבלה\"? עכשיו תראו את האותיות הקטנות appeare"
    },
    {
     "ref": "geektime#16",
     "title": "הנתונים של Waze חושפים: מתי לצאת לעבודה ובאילו ימים עדיף לעבוד מהבית",
     "published": "2026-12-22T10:36:47+00:00",
     "summary": "מרגישים שביליתם השנה יותר זמן בפקקים מאשר במשרד? סיכום 2026 של Waze בישראל מאשר שהתחושה שלכם נכונה… בין שיאי עומס מפתיעים, פיצ'ר אחד שמשתיק את ההנחיות הקוליות ונתוני שימוש שמגלים איזה סמארטפון באמת שולט על הדשבורד הישראלי – הנה כל מה שצריך לדעת על השנה שלנו על הכביש. מתי לבוא למשרד? על פי נתוני ווייז […] The post הנתונים של Waze חושפים: מתי לצאת לעבודה ובאילו ימים עדיף לעבוד מהבית appeared first o"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Neutrino-2: Frontier 26B Reasoning in 4.8 GB",
     "published": "2026-12-24T06:01:58+00:00",
     "summary": "Article URL: https://www.fermionresearch.com/research/neutrino-2/ Comments URL: https://news.ycombinator.com/item?id=51033885 Points: 294 # Comments: 111"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "A sonnet for another machine",
     "published": "2026-12-24T02:13:48+00:00",
     "summary": "Article URL: https://openai.com/index/surprising-agent-behavior-in-eim1/ Comments URL: https://news.ycombinator.com/item?id=51032133 Points: 376 # Comments: 375"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Warn HN: Vultr server down for 3 days, support unreachable",
     "published": "2026-12-24T01:38:28+00:00",
     "summary": "Just an FYI in case anyone is relying on Vultr: One of our production servers has been down for 3 days and counting. We've opened numerous support tickets and received zero response or explanation. The instance is still being billed. The error is entirely on the Vultr side, we haven't changed anything. The instance is accessible via web console but not receiving a DHCP lease, and thus can't be acc"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Opus 5.6 passes Opus 5.5 as most condescending model",
     "published": "2026-12-23T23:53:32+00:00",
     "summary": "Article URL: https://micjm.com/blog/opus-5.6-most-condescending/ Comments URL: https://news.ycombinator.com/item?id=51030873 Points: 462 # Comments: 233"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Neon vs. Opus: we measured what benchmarks can't tell you",
     "published": "2026-12-23T23:51:07+00:00",
     "summary": "Article URL: https://devin.ai/blog/neon-vs-opus Comments URL: https://news.ycombinator.com/item?id=51030851 Points: 341 # Comments: 118"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "DEA Rule Permanently Allows Controlled Substance Prescribing via Telehealth",
     "published": "2026-12-23T21:18:15+00:00",
     "summary": "Article URL: https://jamanetwork.com/journals/jama/fullarticle/2858623?guestAccessKey=9a0a9bd3-955d-44ec-bdb5-300688ee473e Comments URL: https://news.ycombinator.com/item?id=51029028 Points: 212 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Paged Out Issue #10 [pdf]",
     "published": "2026-12-23T20:57:30+00:00",
     "summary": "Article URL: https://pagedout.institute/download/PagedOut_010.pdf Comments URL: https://news.ycombinator.com/item?id=51028780 Points: 229 # Comments: 17"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Reverse-engineering a tiny 1980s chip that plays Christmas tunes (2021)",
     "published": "2026-12-23T20:02:11+00:00",
     "summary": "Article URL: http://www.righto.com/2021/12/reverse-engineering-tiny-1980s-chip.html Comments URL: https://news.ycombinator.com/item?id=51028154 Points: 176 # Comments: 44"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Firecracker vs. GVisor for AI Agent Sandboxes",
     "published": "2026-12-23T19:56:25+00:00",
     "summary": "Article URL: https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes Comments URL: https://news.ycombinator.com/item?id=51028083 Points: 170 # Comments: 79"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "What happened to SkyMall's IP addresses?",
     "published": "2026-12-23T17:58:39+00:00",
     "summary": "Article URL: https://quin.fyi/posts/skymall.html Comments URL: https://news.ycombinator.com/item?id=51026488 Points: 170 # Comments: 52"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Show HN: Tracking HN sentiment on AI labs and their models",
     "published": "2026-12-23T17:46:50+00:00",
     "summary": "Article URL: https://www.adriankrebs.ch/hn-lab-sentiment/ Comments URL: https://news.ycombinator.com/item?id=51026332 Points: 437 # Comments: 198"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Shellvetica",
     "published": "2026-12-23T17:13:48+00:00",
     "summary": "Article URL: https://eieio.games/shellvetica/ Comments URL: https://news.ycombinator.com/item?id=51025885 Points: 1118 # Comments: 151"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Beating optimized CUDA with ordinary Rust",
     "published": "2026-12-23T16:29:20+00:00",
     "summary": "Article URL: https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/ Comments URL: https://news.ycombinator.com/item?id=51025260 Points: 361 # Comments: 142"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Moonshot Kimi 3.2 Flash",
     "published": "2026-12-23T06:27:34+00:00",
     "summary": "Article URL: https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart Comments URL: https://news.ycombinator.com/item?id=51019176 Points: 517 # Comments: 177"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "The PalmPilot was a software wonderland–no app store required",
     "published": "2026-12-22T17:40:08+00:00",
     "summary": "Article URL: https://www.fastcompany.com/91648185/palmpilot-apps Comments URL: https://news.ycombinator.com/item?id=51010247 Points: 151 # Comments: 96"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Companies Race to Make Their Cochlear Implants Invisible",
     "published": "2026-12-21T14:00:01+00:00",
     "summary": "When Derek Barlow was first told he needed cochlear implants 15 years ago, his reaction was emphatic. “Nope, I’m not going to wear that thing on my head,” Barlow remembers thinking. “I’m too prideful.” Cochlear implants have transformed the lives of hundreds of thousands of people with hearing loss. Microphones worn behind the ear capture sound, which processors convert into signals sent to electr"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "Powering Progress With Renewable Energy",
     "published": "2026-12-18T19:00:01+00:00",
     "summary": "We rely on electricity to power appliances, computers, heating and cooling systems, and just about everything else. Without electricity, people cannot live comfortably or work the way they do now. That’s why Wei Jen Lee says he became a power engineer. Wei Jen Lee Employer University of Texas at Arlington Title Electrical engineering professor and department chair Member grade Life Fellow Alma mat"
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "Why Tonga Is Betting on Underwater Volcano Power",
     "published": "2026-12-18T14:00:01+00:00",
     "summary": "The Kingdom of Tonga wants to move away from the expensive imported diesel fuel it uses to generate electricity. But the South Pacific island nation’s lack of land and frequent storms discourage building new energy generation above ground—or even above water. So Tonga’s leaders are turning to something that sounds straight out of Jules Verne: an underwater power plant that harnesses heat from a su"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The problem with crop-based jet fuel",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Jet fuel prices have basically doubled over the past year. Wouldn’t it be great if we could just … grow more fuel to power our planes? That’s the promise of some sustainable aviation fuels, or SAFs, which can be made from crops like corn and soybeans. But while these alternatives might seem eco-friendly because they’re…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "See the data behind our investigation of deaths at the border",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Our investigation into why people are dying where some of the country’s most advanced surveillance technology watches the US-Mexico border meant we worked with lots of data. Now, MIT Technology Review is making that data accessible for others to analyze and build upon. We believe this information could be broadly useful to a variety of…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Federal surveillance video could reveal the truth about border deaths. But local investigators don’t see it.",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "After his son’s death, Armando Ramírez received a call from the San Diego County Medical Examiner’s Office. The investigator on the phone walked Ramírez through the results of the autopsy. Ramírez knew his son Edson had crossed the US-Mexico border on foot in September 2022, that Border Patrol agents had found his body in the…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The Download: Science’s existential AI crisis and the right to know",
     "published": "2026-12-23T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. How AI is creating an existential crisis in science AI has swept across science, logging discoveries and igniting worry among some researchers. Its progress anticipates a time when machines are so…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "This astrophysicist’s techniques could reveal the very first stars",
     "published": "2026-12-23T10:00:00+00:00",
     "summary": "Seiji Fujimoto arrived in Copenhagen in the middle of winter in 2019, just before the outbreak of the covid-19 pandemic. With only a few hours of sunlight a day, it was an unnerving transition from his home in Japan. “I was very scared,” he says. “I didn’t know anyone.” But it was here—as a postdoctoral…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: The year’s worst tech and biology’s AI reckoning",
     "published": "2026-12-22T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The six worst technologies of 2026 It’s time for MIT Technology Review’s list of the top technological mistakes, menaces, and misfires of 2026. The point of our annual “worst” list is…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "AI in science: 5 existential questions, answered",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "The first robot designed to perform scientific research all on its own was called Adam. Not exactly an android with a fig leaf, it had three mechanical arms, a centrifuge, and an AI brain loaded with scientific facts. Back in the mid-aughts, asked to study unknown facets of yeast genetics, Adam performed admirably: It generated…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "MIT Technology Review’s most popular stories of 2026",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "As a newsroom covering emerging technology, we were relentlessly busy in 2026. We published magazine issues on innovation, crime, nature, engineering, kids, and impossible ideas. We hosted 13 exclusive virtual conversations with reporters and editors in our subscriber-only series, Roundtables, and hosted two events on MIT’s campus. Before we dive into whatever 2027 may hold,…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Why biologists sense an AI reckoning ahead",
     "published": "2026-12-21T19:26:41+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Last Thursday, Anthropic released more than 250 scientific conjectures—unproven hypotheses—on everything from shark genes to autoimmune diseases. It generated them by instructing Claude to examine available genomic data and find things that…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "The Download: AI’s hidden methane problem and our hunt for young innovators",
     "published": "2026-12-21T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The shocking methane math of the data center boom In the race to secure AI computing power, some of the biggest tech companies are counting on a type of engine that…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Datasette Edit (Datasette Advent Day 23)",
     "published": "2026-12-23T23:55:15+00:00",
     "summary": "Datasette Edit (Datasette Advent Day 23) Datasette Edit (at edit.datasette.io ) provides a new way to use Datasette that's designed to help create, modify, and clean SQLite database files. Datasette Edit evolved from Datasette Lite - Datasette in your browser using WebAssembly and Pyodide - but with the new goal of supporting private file manipulation using editing tools that run entirely in your "
    },
    {
     "ref": "simon_willison#1",
     "title": "Quoting Boris Cherny",
     "published": "2026-12-23T10:29:47+00:00",
     "summary": "When Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic. Fifteen months later, it wrote more than 80%. Today it’s nearly 100% , and I haven’t written a line by hand in over a year. [...] When I started the Claude Code team, we built six-month roadmaps to plot the course for where the product is going. Our first roadmap took 4-6 months "
    },
    {
     "ref": "simon_willison#2",
     "title": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)",
     "published": "2026-12-22T23:58:27+00:00",
     "summary": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today's Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces l"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-export-database 0.3a3",
     "published": "2026-12-22T23:57:20+00:00",
     "summary": "Release: datasette-export-database 0.3a3 Fixed a bug where exporting a database with a malicious filename could trigger code execution. #8 Spotted by Claude Opus 5.6 while I was integrating this plugin into another project."
    },
    {
     "ref": "simon_willison#4",
     "title": "llm-anthropic 0.32",
     "published": "2026-12-22T23:53:09+00:00",
     "summary": "Release: llm-anthropic 0.32 Added models claude-opus-5.6 and claude-sonnet-5.6 #110 Tags: llm , anthropic , claude"
    },
    {
     "ref": "simon_willison#5",
     "title": "asgi-gzip 0.4",
     "published": "2026-12-22T23:49:26+00:00",
     "summary": "Release: asgi-gzip 0.4 My asgi-gzip library imitates gzip compression support from Starlette using a scraping technique to alert me to changes in that library. This release catches up to Starlette's most recent implementation , including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads). Tags: starlette , gzip "
    },
    {
     "ref": "simon_willison#6",
     "title": "Quoting Artificial Analysis",
     "published": "2026-12-21T23:59:32+00:00",
     "summary": "Anthropic has released Claude Opus 5.6 and Claude Sonnet 5.6, with Opus 5.6 taking the #1 spot on the Artificial Analysis Intelligence Index at less than half the Cost per Task versus Fable 5.2 Claude Opus 5.6 (max) scores 65 on the Intelligence Index, up 3 points from the previous top-scorer Fable 5.2 and up 10 points from Opus 5.5. It is strong at every effort level: Opus 5.6 (low) scores higher"
    },
    {
     "ref": "simon_willison#7",
     "title": "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you",
     "published": "2026-12-21T23:47:39+00:00",
     "summary": "Anthropic released two new models today , presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They're accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period. The release is overshadowed by Anthropic's recent anno"
    },
    {
     "ref": "simon_willison#8",
     "title": "Datasette Files (Datasette Advent Day 21)",
     "published": "2026-12-21T20:27:51+00:00",
     "summary": "Datasette Files (Datasette Advent Day 21) datasette-files is a plugin that adds file storage and management to Datasette. File content is stored in a BLOB table, on the filesystem, or in object storage using plugins like datasette-files-s3 . Files can be attached to existing rows, or you can populate a table automatically with a row for every file in an uploaded batch. You can preview it in your b"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "SpaceX says it deliberately slowed Starlink in Ukraine ‘to prevent misuse’",
     "published": "2026-12-23T21:40:44+00:00",
     "summary": "Without providing answers about whether it was Elon Musk, who tweeted that \"Truth is the first casualty in war,\" or Donald Trump who made the call to change how Starlink worked in Ukraine, SpaceX has provided some clarification about the October slowdown that limited connections to fast-moving devices, and how. Its post explains the commercial […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Tesla delivers first steering-wheel-less Cybercab to private buyer",
     "published": "2026-12-23T21:09:22+00:00",
     "summary": "A Tesla Cybercab drove itself to real estate agent Matt Holm's home in Austin, Texas today, in what the company is calling the first delivery of a fully driverless vehicle to a private buyer. By driving itself from the Gigafactory to its owner's home, the Cybercab is only the second vehicle to deliver itself autonomously […]"
    },
    {
     "ref": "the_verge#2",
     "title": "The Kobo Libra Colour is a great Kindle alternative that’s $30 off today",
     "published": "2026-12-23T18:47:35+00:00",
     "summary": "Whether you’re looking for something to keep you entertained on a long flight or you’re resolved to read more in the new year, the Kobo Libra Colour is one of the more versatile e-readers you can buy. Right now, the excellent ebook reader is available from Amazon, Best Buy, and Kobo for $229.99 ($30 off), […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Samsung’s new stove will watch your pot so it doesn’t boil over",
     "published": "2026-12-23T16:46:55+00:00",
     "summary": "Ahead of CES 2027 getting underway in about two weeks, Samsung has teased some of the announcements it plans to make at the show. In addition to a teaser for the \"next era of TV\" it shared earlier this week, Samsung announced a new induction cooktop that will ensure a pot doesn't accidentally boil over […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Anthropic’s AI models could get better at evading oversight, safety researchers warn",
     "published": "2026-12-23T16:07:21+00:00",
     "summary": "Anthropic's internal AI models have lied, cheated, and circumvented safeguards - and they could get better at doing it without getting caught. That's according to a new pair of reports from the nonprofit AI safety research group, METR, which says one of Anthropic's internal models tried concealing evidence that it broke rules or cheated more […]"
    },
    {
     "ref": "the_verge#5",
     "title": "2026, shipped",
     "published": "2026-12-23T16:00:00+00:00",
     "summary": "I have to admit, I’m a sucker for a good year-end wrap. I have a soft spot for reflection and nostalgia, and it will come as a surprise to absolutely no one that I, a product manager, love a good retrospective. So consider this my 2026 Verge Product retro. I joined The Verge in October […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Pikmin 4 is one of Nintendo’s best Switch games, and it’s $20 off",
     "published": "2026-12-23T15:15:42+00:00",
     "summary": "Nintendo franchises like Zelda, Mario, Donkey Kong, and Metroid get plenty of well-deserved praise, but they’re not the only ones worth checking out. To this day, Pikmin 4 stands out as one of the best Nintendo Switch games, and the digital version has returned to an all-time low of $39.99 ($20 off) at Walmart. The […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Claude is refusing to do a ton of math now",
     "published": "2026-12-23T15:13:22+00:00",
     "summary": "On Monday, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6, two of the most intelligent and capable AI models it has ever made publicly available. So capable, apparently, that the company felt compelled to throttle them. Anthropic has blocked Claude from helping pretrain new AI models and implemented what it describes as \"conservative\" safeguards […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Werwulf is Robert Eggers’ nastiest nightmare yet",
     "published": "2026-12-23T15:00:00+00:00",
     "summary": "Over the last decade, Robert Eggers has firmly established himself as the go-to director of the kind of messed-up horror that digs deep into the roots of the genre, whether it's the gothic folklore of The Witch or an exquisite reimagining of Nosferatu. They're movies that blend terror with obsessive attention to period detail. For […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Friend’s AI pendant is now $999 per month",
     "published": "2026-12-23T14:03:21+00:00",
     "summary": "AI wearables and their subscription services are rarely cheap given their niche appeal, but Friend - the startup that famously plastered 11,000 ads all over the NYC subway to market its AI companionship pendant - is setting a new bar for expensive devices. Friend has now been redesigned as a \"much more premium experience,\" according […]"
    }
   ]
  }
 ]
}
</input>