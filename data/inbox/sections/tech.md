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
     "title": "It's been a long wait, but here's the Beyond the Spider-Verse trailer",
     "published": "2026-12-07T12:18:49+00:00",
     "summary": "“You always gotta make a choice, Miles, or the choice will make you.”"
    },
    {
     "ref": "ars_technica#1",
     "title": "Prime Video drops Vought Rising trailer at CCXP Brazil",
     "published": "2026-12-06T17:29:12+00:00",
     "summary": "\"We will transform you from tools of the military into symbols of prosperity.\""
    },
    {
     "ref": "ars_technica#2",
     "title": "Steam's canceled Next Fest leaves indie developers scrambling to survive",
     "published": "2026-12-06T12:15:42+00:00",
     "summary": "Waiting four more months isn't an option for developers “on the cusp of insolvency.\""
    },
    {
     "ref": "ars_technica#3",
     "title": "US official: China tested a new kind of space weapon nobody else has",
     "published": "2026-12-05T20:24:32+00:00",
     "summary": "\"China appears to have done something the United States has not done.\""
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש?",
     "published": "2026-12-07T12:00:19+00:00",
     "summary": "מאת גיל כהן נניח שחזרתם אחרי כמה ימים לשיחה ישנה בקלוד, וכתבתם רק חמש מילים: \"תקן את הבאג שמצאנו קודם\". מבחינתכם זו בקשה קטנה, אבל כדי להבין אותה, המודל זקוק להקשר: ההודעות הקודמות, הקוד שכתבתם, הקבצים שצירפתם ואולי גם פלט של פקודות שהסוכן הריץ לאורך השיחה. קלוד אמנם שומר את היסטוריית השיחה, אבל מודל השפה […] The post לפני שאתם רצים להוסיף עוד GPU… בדקתם את הקאש? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#1",
     "title": "חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו?",
     "published": "2026-12-07T11:17:56+00:00",
     "summary": "עונת הטיסות כבר מאחורינו וחופשת פסח נראית רחוקה מאי פעם, אולם חברת פלאפון הכריזה היום על כמה חבילות סלולר חדשות עם טוויסט שהחזיר אותנו ל-2018 ול-2022: החו\"ל כלול. לא צריך לרכוש חבילות או eSIM נפרד פלאפון השיקה הבוקר מספר חבילות סלולר יקרות יותר ופחות, וחלקן כוללות כבר חבילות גלישה ושיחות בחו\"ל במחיר החודשי שתשלמו. בואו […] The post חבילות \"החו\"ל כלול\" בסלולר חוזרות. כמה זה עולה ומה תקבלו? appeared"
    },
    {
     "ref": "geektime#2",
     "title": "מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35?",
     "published": "2026-12-07T09:01:49+00:00",
     "summary": "מאת קובי אוחנה נניח שאתם מרוויחים 25 אלף שקל ברוטו בחודש. לא רע בכלל. אולי יש לכם גם תוכנית בונוסים, רכב או אופציות בחברה. החלטתם לעשות סדר בחשבון שלכם ואתם פותחים סוף סוף את דוח הפנסיה, שמגיע כל חודש במייל המשעמם ביקום. ואז אתם מגלים משהו מעניין: הקרן מחשבת את הפנסיה שלכם לפי משכורת של […] The post מדריך ההייטקיסט לפנסיה: איך עושים 3.9 מיליון שקלים בגיל 35? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה",
     "published": "2026-12-07T07:49:48+00:00",
     "summary": "חודש דצמבר הגיע, וזה אומר שהגיע הזמן לסיכומי השנה. בין ה-Spotify Wrapped שלכם שמעיד על טעם מוזיקלי עילאי ויוצא דופן לתחרות פודקאסט השנה שתתחיל ממש בקרוב, יש גם את רשימת אפליקציות השנה של חברת Apple, שמדי שנה בוחרת את הזרקור על האפליקציות והמשחקים הכי טובים לדעתה. אז השנה אמנם אין אפליקציה או משחק ישראלי ברשימה […] The post אפל בחרה את המשחק הטוב ביותר ל-2026, וישראלים לא יאהבו את הבחירה appeared f"
    },
    {
     "ref": "geektime#4",
     "title": "מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD",
     "published": "2026-12-07T07:00:49+00:00",
     "summary": "יש לא מעט שיקולים שמשפיעים על קבלת החלטות בחברה של 1.5 טריליון דולר. זה יכול להיות נתונים, החלטות של רגולטור, נתחי שוק, בעיות בשרשראות אספקה וכן, לפעמים זה גם יכול להיות פשוט אגו. בפגישת המשקיעים השנתית של טסלה הודה אילון מאסק כי שינה את לוחות הזמנים של אחת ההשקות הקריטיות ביותר של החברה – ולא […] The post מאסק מודה: שינינו את ההשקה של טסלה כדי לנצח את MKBHD appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפית בעולם",
     "published": "2026-12-06T17:23:13+00:00",
     "summary": "אם השתמשתם במחשב בתחילת שנות ה-2000, יש סיכוי מצוין שהדבר הראשון שראיתם היה גבעה ירוקה, שמעליה שמיים כחולים יפהפיים עם עננים לבנים. על Bliss, התמונה הזו, שנחשבת לתמונה הנצפית ביותר בהיסטוריה, אחראי הצלם האמריקאי הוותיק צ'ארלס \"צ'אק\" או'ריר. עכשיו נודע שאו'ריר הלך לעולמו ב-17 בנובמבר בביתו בצפון קרוליינה בגיל 84, לאחר מאבק קצר במחלת הסרטן, […] The post הלך לעולמו צלם הרקע של Windows XP, התמונה הנצפ"
    },
    {
     "ref": "geektime#6",
     "title": "\"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\"",
     "published": "2026-12-06T15:17:07+00:00",
     "summary": "בואו נודה על האמת, עד שנסיים לכתוב את השורות האלה, בטח כבר נוציא עוד פוש על מודל שטורף מחדש את הקלפים במחלקות ה-R&D,‏ Product,‏ BizTech,‏ DevOps,‏ Data Science ועוד. קצב העדכונים סביבנו רץ על סטרואידים, ומושגים כמו יעילות וזמן עבודה משתנים ב-180 מעלות. אז איך בכלל מפתחים במציאות כזאת, ומה קריטי לעשות כדי להישאר במשחק? […] The post \"ב-3 ימים בניתי עם קלוד אפליקציית ספרינטים ל-28 צוותים\" appeared fi"
    },
    {
     "ref": "geektime#7",
     "title": "138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\"",
     "published": "2026-12-06T14:52:06+00:00",
     "summary": "אם חשבתם שהשבוע שלכם בעבודה היה קשוח, כנראה שלא ישבתם בחקירה של חברי הקונגרס האמריקאי. במהלך סוף השבוע התפרסם התמליל הרשמי מעדותו של מנכ\"ל אנבידיה, ג'נסן הואנג, שהעיד בדלתיים סגורות בפני ועדת החוץ של בית הנבחרים (להבדיל מעדותו מול ועדת הבנקאות של הסנאט), והמספרים שם… איך נאמר… לא מחמיאים במיוחד. על פי הודעת הוועדה, במהלך […] The post 138 פעמים \"אני לא זוכר\", 122 פעמים \"אני לא יודע\" appeared first "
    },
    {
     "ref": "geektime#8",
     "title": "היזם של Oculus ו-Anduril: \"אני ציוני רדיקלי\"",
     "published": "2026-12-06T12:47:06+00:00",
     "summary": "בשבוע שעבר, הכריז רשמית נשיא Anduril, מת'יו סטקמן, על פתיחה של משרדים בתל אביב של חברת הדיפנס-טק האמריקאית המצליחה. \"אני נרגש להיות פה, לפתוח משרד בתל אביב ולהכות כאן שורשים, באחד המקומות הראשונים בעולם שפיתחו תעשיית דיפנס-טק עצמאית\", אמר סטקמן במהלך כנס דיפנס-טק שנערך באוניברסיטת תל אביב. הצעד הזה הציף שוב ריאיון שהעניק לפני כשנה […] The post היזם של Oculus ו-Anduril: \"אני ציוני רדיקלי\" appeared "
    },
    {
     "ref": "geektime#9",
     "title": "חברה ראשונה בישראל מציעה אינטרנט בהפסקות חשמל וכסף חזרה על תקלות",
     "published": "2026-12-06T10:32:57+00:00",
     "summary": "תקופת החורף הגיעה. הטמפרטורות צונחות. הרחובות מוצפים למרות שהרשות שלכם הבטיחה שטיפלה בכל הקולטנים, ורשמית מתחילה עונת הפסקות החשמל עם התשתיות המשובחות של אומת הסטארטאפ. היום (א') מכריזה חברת התקשורת הישראלית סלקום על פיצ'ר חדש ושירות מעניין שהיא משיקה עכשיו, שאמורים לטפל בדיוק בבעיות התקשורת הצפויות לכם בחורף. יש תקלה? קבלו כסף וגיבוי בואו נתחיל […] The post חברה ראשונה בישראל מציעה אינטרנט בהפסקו"
    },
    {
     "ref": "geektime#10",
     "title": "חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI",
     "published": "2026-12-06T09:37:41+00:00",
     "summary": "מאת עומר ניניו ארבעה מחשבים קומפקטיים על השולחן במשרד, כמה כבלים ביניהם – וזהו, יש לכם תשתית AI ארגונית. בלי להקים חדר שרתים, בלי לשלוח כל פיסת קוד לענן (ולשבור את הראש על אבטחה מורכבת) ובלי לחשוש מחשבונית שמנה בסוף החודש. נשמע קצת כמו פנטזיה? אז זהו, שזה בדיוק הרעיון מאחורי ה-Mac Studio Cluster. נניח […] The post חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI appeared first on גיקטיים "
    },
    {
     "ref": "geektime#11",
     "title": "יו! תראו איזו אפליקציה עושה קאמבק",
     "published": "2026-12-06T08:43:58+00:00",
     "summary": "בשנת 2014 קשה היה להתעלם מהתופעה הוויראלית שנקראה Yo. הרבה לפני הוייב-קודינג וכל האייג'נטים והקלודים שלכם, בנה המפתח הישראלי אור ארבל אפליקציית מובייל בתוך שמונה שעות בלבד (זמן שיא אז לבניית אפליקציה) שכל מה שהיא עשתה היה לשלוח התראת \"Yo\" לטלפון אחר. ארבל בנה את האפליקציה לבקשת משה חוגג, שהיה אז הבוס שלו ומנכ\"ל חברת […] The post יו! תראו איזו אפליקציה עושה קאמבק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#12",
     "title": "יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-OpenAI מתריעות ביחד שגילו חולשות קריטיות",
     "published": "2026-12-06T07:56:35+00:00",
     "summary": "בשבוע שעבר התפרסמה הודעה משותפת חריגה מאוד, כאשר אנת'רופיק חברה לגוגל, OpenAI, אפל, Cloudflare, אמזון, מיקרוסופט ואורקל, כדי להזהיר את העולם כולו מפני סכנה הנמצאת בדרכה אלינו. עם זאת, ההצהרה הזאת הייתה מאוד מעורפלת. כעת, OpenAI ואנת'רופיק יוצאות בהצהרה משותפת נוספת – חריגה שוב – עם קצת יותר מידע, ובישראל כבר מתחילים להיערך למשבר שעומד […] The post יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-O"
    },
    {
     "ref": "geektime#13",
     "title": "שני וובינרים מעולים (בחינם) וסיבה אחת טובה לצאת מהבית בגשם",
     "published": "2026-12-05T17:19:10+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Design AI 8.0 – הכנס הפרקטי לבינה מלאכותית מתי? 16 […] The post שני וובינרים מעולים (בחינם) וסיבה אחת טובה לצאת מהב"
    },
    {
     "ref": "geektime#14",
     "title": "אני צריך לסיים את GTA 6 בשביל הביקורת, אבל למשחק הזה יש תוכניות אחרות בשבילי",
     "published": "2026-12-05T15:03:29+00:00",
     "summary": "קשה לפעמים להאמין שהגענו לרגע הזה, אבל רק לפני קצת יותר משבועיים שוחרר GTA 6. לא משנה מי אתם ואיפה אתם עובדים, כנראה ששמתם לב שרבים סביבכם לא מצליחים להפסיק לדבר על זה. וזה לא קורה סתם ככה. בשבועות האחרונים אני חורש את העולם של GTA 6 כדי לכתוב את הסקירה המלאה שלנו למשחק, רק […] The post אני צריך לסיים את GTA 6 בשביל הביקורת, אבל למשחק הזה יש תוכניות אחרות בשבילי appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single",
     "published": "2026-12-07T03:41:28+00:00",
     "summary": "Article URL: https://chetaslua.github.io/pelican-ride/ Comments URL: https://news.ycombinator.com/item?id=50790743 Points: 564 # Comments: 118"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "FreeCAD 26.3 released, moving to three releases a year",
     "published": "2026-12-07T03:31:52+00:00",
     "summary": "Article URL: https://github.com/FreeCAD/FreeCAD/releases/tag/26.3 Comments URL: https://news.ycombinator.com/item?id=50790663 Points: 193 # Comments: 113"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "I spent $715 trying to claim the Pangram bounty using the LessWrong corpus",
     "published": "2026-12-07T03:19:31+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the Comments URL: https://news.ycombinator.com/item?id=50790598 Points: 182 # Comments: 138"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Anonymous Lean proof of resolution of singularities",
     "published": "2026-12-07T01:58:58+00:00",
     "summary": "Article URL: https://www.math.ias.edu/~bhatt/resolutions/index.html Comments URL: https://news.ycombinator.com/item?id=50790089 Points: 427 # Comments: 295"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Show HN: German Enigma Machine Walkthrough",
     "published": "2026-12-06T21:36:50+00:00",
     "summary": "Article URL: https://raemond.com/enigma/ Comments URL: https://news.ycombinator.com/item?id=50788058 Points: 150 # Comments: 14"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Open source firmware for MediaTek MT7601U USB WiFi cards",
     "published": "2026-12-06T21:33:36+00:00",
     "summary": "Article URL: https://github.com/matu6968/open-mt7601u-fw Comments URL: https://news.ycombinator.com/item?id=50788025 Points: 200 # Comments: 69"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Build a 100% Local Family Medical Companion on Mac with Google MedGemma 2",
     "published": "2026-12-06T21:26:22+00:00",
     "summary": "Article URL: https://ashutoshai.com/showcase/guides/local-family-medical-companion Comments URL: https://news.ycombinator.com/item?id=50787943 Points: 185 # Comments: 67"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "NSA weighing restrictions on AI-powered cryptography work",
     "published": "2026-12-06T20:29:13+00:00",
     "summary": "Article URL: https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/ Comments URL: https://news.ycombinator.com/item?id=50787397 Points: 369 # Comments: 375"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Cracking the cryptogram in a Zürich law firm's window",
     "published": "2026-12-06T16:20:37+00:00",
     "summary": "Article URL: https://www.dogatekin.com/blog/zurich-cryptogram/ Comments URL: https://news.ycombinator.com/item?id=50785014 Points: 562 # Comments: 93"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Making open-source models reliable research assistants for mathematicians",
     "published": "2026-12-06T16:04:41+00:00",
     "summary": "Article URL: https://hy.tencent.ai/research/hymath?langVersion=en Comments URL: https://news.ycombinator.com/item?id=50784883 Points: 939 # Comments: 327"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Intel confirms hyper-threading flaw across multiple CPU generations",
     "published": "2026-12-06T07:53:47+00:00",
     "summary": "https://edc.intel.com/content/www/us/en/design/ipla/software... https://edc.intel.com/content/www/us/en/design/products/plat... https://edc.intel.com/content/www/us/en/design/products/plat... https://edc.intel.com/content/www/us/en/design/products/plat... Comments URL: https://news.ycombinator.com/item?id=50781892 Points: 350 # Comments: 159"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "The bitter lesson for agent memory",
     "published": "2026-12-06T00:06:28+00:00",
     "summary": "Article URL: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory Comments URL: https://news.ycombinator.com/item?id=50779419 Points: 649 # Comments: 193"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "IEEE President’s Note: A Global Enterprise, A Shared Mission",
     "published": "2026-12-01T19:00:01+00:00",
     "summary": "IEEE is the world’s largest technical professional organization, yet that distinction understates the breadth of what this community accomplishes. Serving as your 2026 president has been one of the greatest honors of my professional life, and it has offered a rare vantage point to witness the full reach of IEEE’s mission. Over the course of this year, I have seen IEEE not as a set of independent p"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#5",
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
     "title": "OpenAI’s chief scientist: “We must establish a stopping point”",
     "published": "2026-12-07T11:21:08+00:00",
     "summary": "Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he did the time before. “The scenario I am most concerned about is that we will enter an arms race on AI,” he told me last Tuesday. “I’m worried that unchecked development could lead to systems that…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: Air-breathing satellites and AI’s drug industry takeover",
     "published": "2026-12-04T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Air-breathing engines are in a race for the lowest Earth orbits An international race is on for dominion over very low Earth orbit, the region of space closest to our planet’s…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "LLM UI Smells & How to Avoid Them",
     "published": "2026-12-07T05:33:18+00:00",
     "summary": "LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - \"worth naming\", \"No X, no Y\", \"that's why X mattered\", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in m"
    },
    {
     "ref": "simon_willison#1",
     "title": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)",
     "published": "2026-12-06T21:40:29+00:00",
     "summary": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6) Datasette Apps are HTML+JavaScript applications that live inside Datasette, running in a sandbox that allows them controlled access to run queries against attached databases. In this video demo I use Datasette Apps to build a custom dashboard app against iNaturalist pelican sightings data. Read more "
    },
    {
     "ref": "simon_willison#2",
     "title": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 5)",
     "published": "2026-12-05T23:57:34+00:00",
     "summary": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 5) A video introduction to Datasette Agent , the AI assistant for Datasette that can help analyze and explore data held in a SQLite database. This demo also shows Datasette Agent's integration with Datasette Charts , including asking the agent to add annotations to a chart to explain a gap in the visualized data. "
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-llm 0.2a0",
     "published": "2026-12-05T23:12:52+00:00",
     "summary": "Release: datasette-llm 0.2a0 Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM . datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: datasette llm keys set openai # Paste key here Previously you needed to use LLM directly, but "
    },
    {
     "ref": "simon_willison#4",
     "title": "Quoting Joint statement from OpenAI and Anthropic",
     "published": "2026-12-05T18:13:53+00:00",
     "summary": "In recent months, while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public. [...] We strongly support the government’s ca"
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Lawrence Lessig",
     "published": "2026-12-05T06:14:18+00:00",
     "summary": "The point is that we live in a society where all sorts of important people constantly use others to do their writing and speaking and preparation for speaking. All of us have adapted to that reality by ignoring the fact that the writing is not done exclusively by the person said to have written the work. All of us understand these important people have other people working for them. So why don’t o"
    },
    {
     "ref": "simon_willison#6",
     "title": "Talk Python: Hello Python 3.15, now we can use 3.11",
     "published": "2026-12-04T23:54:46+00:00",
     "summary": "Talk Python: Hello Python 3.15, now we can use 3.11 I'm the guest on the latest episode of the Talk Python podcast with Michael Kennedy. We talked about a bunch of different topics - Datasette Lite and Datasette Agent , my post about why Python 3.15 means I can start using Python 3.11 , and plenty of other fun tangents. I got a plug in for the PSF annual fundraiser and the Call for Proposals for P"
    },
    {
     "ref": "simon_willison#7",
     "title": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)",
     "published": "2026-12-04T23:34:10+00:00",
     "summary": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4) Datasette Lite at lite.datasette.io runs the server-side Datasette Python web application entirely in the browser, thanks to WebAssembly and Pyodide . Here's a video intro to what that can do and why it's useful. Also features data from the 2019 Squirrel Census ! Here are those squirrels on a map in Datasette Lite . See the Dat"
    },
    {
     "ref": "simon_willison#8",
     "title": "November sponsors-only newsletter",
     "published": "2026-12-04T18:48:52+00:00",
     "summary": "I just sent the November edition of my sponsors-only monthly newsletter . If you are a sponsor (or start a sponsorship now) you can access it here . This month: LLM inflection points at AIE Code Summit Engineering impact of LLMs on Lenny's Podcast My month of Claude Fable 5.2 External sandboxing for coding agents Claude helped solve the Riemann hypothesis Model releases in November My October news"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Welcome to the age of AI paranoia",
     "published": "2026-12-07T12:30:00+00:00",
     "summary": "Hollywood has increasingly embraced AI, but many people have made it clear that they won't support entertainment that in any way uses machine-generated assets, which is probably why many studios aren't open about when they use the technology. But that opaqueness is feeding into a culture of paranoia where people are seeing AI that isn't […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Tesla and SpaceX give up on their mega merger",
     "published": "2026-12-07T12:14:03+00:00",
     "summary": "Tesla and SpaceX have ended talks on a possible merger, leaving Elon Musk's companies separate for now. Musk, who serves as CEO of both companies, had previously called the merger \"a good idea,\" but admitted that the required shareholder approval for any deal was \"a high hurdle to try to achieve.\" Special committees had been […]"
    },
    {
     "ref": "the_verge#2",
     "title": "The biggest game of the year is made up of the tiniest details",
     "published": "2026-12-07T12:00:00+00:00",
     "summary": "There is a lot you can do in Grand Theft Auto VI, and the game tracks much of it. So far during my time in Vice City I've died 30 times (twice from exploding), sold more than $10,000 worth of illegal drugs, and survived a fall of 193 feet. That's all typical GTA stuff. But […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Beyond the Spider-Verse’s first trailer asks what makes Miles a hero",
     "published": "2026-12-07T09:00:02+00:00",
     "summary": "The first trailer for Spider-Man: Beyond the Spider-Verse has arrived, and instead of focusing on the film's sprawling multiverse of Spider-Men, it's more interested in what happens when Miles Morales meets himself. The trailer follows a teaser the other day, and has been playing in front of the re-release of the live-action Spider-Man: Brand New […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Trump reportedly used TikTok settlement to fund DC arch and ballroom projects",
     "published": "2026-12-07T01:05:21+00:00",
     "summary": "The New York Times is reporting that the Trump administration used $300 million from the TikTok settlement to fund its dramatic remaking of DC, including the stalled arch project and the White House ballroom. The Times notes that these sorts of settlements are normally either deposited into the US Treasury or paid directly to groups […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Apple could build an App Store for AI agents",
     "published": "2026-12-06T19:11:59+00:00",
     "summary": "We know Apple is racing to turn Siri into a fully agentic AI chatbot and is working to integrate it with third-party services. There had been speculation that those third-party extensions could get their own section of the App Store. But the latest from Bloomberg's Mark Gurman suggests the company might go further, essentially bundling […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The uncredited father of the CD has died",
     "published": "2026-12-06T18:25:27+00:00",
     "summary": "James T. Russell conceived the idea of replacing the phonograph needle with a beam of light and storing music digitally as far back as 1964. He even developed an error correction process that could go back over digitally encoded music and remove cracks and pops. Unlike CDs, his version of optical music storage would have […]"
    },
    {
     "ref": "the_verge#7",
     "title": "YouTube is demonetizing AI music",
     "published": "2026-12-06T16:21:15+00:00",
     "summary": "YouTube is demonetizing AI-generated music across its platforms. The move comes after other streaming platforms including Tidal and Deezer have taken steps to remove most fully AI-generated music from their royalty pools. It's also launching a new likeness detection tool for flagging AI imitators that steal artists' voices. YouTube already had likeness detection for videos, […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Framework’s Laptop 12 is still flawed but it’s more fun with Linux",
     "published": "2026-12-06T14:00:00+00:00",
     "summary": "From the modular ports to the easy repairs and upgradeability, using a Framework laptop always feels a little special. But that sense of empowerment you feel can be offset a bit by Windows 11. Windows is fine, and still necessary for some apps and games, but it wastes no time hard-selling you on Microsoft services, […]"
    },
    {
     "ref": "the_verge#9",
     "title": "There are too many yearly app recaps",
     "published": "2026-12-06T13:00:00+00:00",
     "summary": "This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on tech trends, follow Emma Roth. The Stepback arrives in our subscribers' inboxes at 8AM ET. Opt in for The Stepback here. How it started Although many people associate year-end app recaps with Spotify, the trend didn't […]"
    }
   ]
  }
 ]
}
</input>