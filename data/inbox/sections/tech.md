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
     "title": "Is SpaceX's Starship finally \"operational\"? Yes, with a few caveats.",
     "published": "2026-12-22T03:49:39+00:00",
     "summary": "\"This vehicle, it’s operational, and it’s time to really start to scale.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "EFF's new browser extension strips Google and Bing down to Just the Links",
     "published": "2026-12-21T22:11:56+00:00",
     "summary": "A clever workaround strips AI summaries while preserving useful search tools."
    },
    {
     "ref": "ars_technica#2",
     "title": "Vibe coders take on Strava's $80 \"Year in Sport\" paywall",
     "published": "2026-12-21T21:44:38+00:00",
     "summary": "Developers are turning free data export into shareable cards."
    },
    {
     "ref": "ars_technica#3",
     "title": "Avengers: Doomsday doesn't deserve the hate—it's also not really a great movie",
     "published": "2026-12-21T21:31:05+00:00",
     "summary": "There are some nice set pieces and poignant moments, but the parts never add up to a compelling whole."
    },
    {
     "ref": "ars_technica#4",
     "title": "When AI can outthink us, what still makes humans special?",
     "published": "2026-12-21T21:08:03+00:00",
     "summary": "A Catholic philosopher offers an alternative to Silicon Valley's moral vision."
    },
    {
     "ref": "ars_technica#5",
     "title": "Robots build solar farms as US solar power growth faces labor shortage",
     "published": "2026-12-21T20:29:59+00:00",
     "summary": "One robot can install 600 solar panels per day in tandem with a human coworker."
    },
    {
     "ref": "ars_technica#6",
     "title": "Private companies will land astronauts on the Moon. But who's calling the shots?",
     "published": "2026-12-21T19:11:18+00:00",
     "summary": "Agency chief highlights the need for NASA to maintain \"command and control\" of lunar operations."
    },
    {
     "ref": "ars_technica#7",
     "title": "Democrats want to expose terms of shady Trump deals buying stakes in tech firms",
     "published": "2026-12-21T19:08:04+00:00",
     "summary": "No “wasn’t really an option”: Report shows Trump sought US stakes in 40+ firms."
    },
    {
     "ref": "ars_technica#8",
     "title": "We may have spotted a cluster of the Universe's first stars",
     "published": "2026-12-21T16:54:31+00:00",
     "summary": "The earliest stars were built with little beyond hydrogen and helium."
    },
    {
     "ref": "ars_technica#9",
     "title": "Divisive styling, divine dynamics: The Mercedes-AMG GT 55 4-Door Coupe",
     "published": "2026-12-21T16:00:33+00:00",
     "summary": "600 kW fast-charging, axial flux motors, active aero, and F1 battery tech."
    },
    {
     "ref": "ars_technica#10",
     "title": "This off-road Aston Martin is Fernando Alonso’s new race car",
     "published": "2026-12-21T15:19:10+00:00",
     "summary": "A grueling race of almost 5,000 miles is just the thing to forget F1 misery."
    },
    {
     "ref": "ars_technica#11",
     "title": "New heart disease guidelines change how doctors calculate risk—and how you can lower it",
     "published": "2026-12-21T14:41:07+00:00",
     "summary": "New guidelines place greater emphasis on preventing cardiovascular disease throughout life."
    },
    {
     "ref": "ars_technica#12",
     "title": "“The answer is no”: What comes next after Americans voted against data centers?",
     "published": "2026-12-21T12:00:51+00:00",
     "summary": "Big AI questions loom for 2027 after Americans beat back data centers."
    },
    {
     "ref": "ars_technica#13",
     "title": "What drove 2026’s extraordinary heat and storms? El Niño is only part of the answer.",
     "published": "2026-12-20T12:05:36+00:00",
     "summary": "Average global surface air temperature for an entire month was more than 2° Celsius warmer than in the preindustrial era."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "רבע מיליון דולר למקום הראשון: התחרות הזאת תחבר אתכם ללקוחות ומשקיעים בינלאומיים",
     "published": "2026-12-22T09:38:41+00:00",
     "summary": "סטארטאפים בתחילת דרכם מחפשים כל הזמן דרכים להגיע ללקוחות גדולים ולחדור לשווקים חדשים. לצד פיתוח הטכנולוגיה וגיוס ההון, זהו אחד האתגרים המרכזיים שעליהם לפצח. בישראל, האתגר הזה מקבל גוון ייחודי: עבור יזמים ישראליים, השוק הגלובלי הוא לא יעד להתרחבות בהמשך הדרך, אלא נקודת המוצא כבר בשלב בניית המוצר. אם אתם מזהים את עצמכם בתוך זה, […] The post רבע מיליון דולר למקום הראשון: התחרות הזאת תחבר אתכם ללקוחות"
    },
    {
     "ref": "geektime#1",
     "title": "המדינה תשלם 2.6 מיליארד ש\"ח על תשתית AI, שחלקה בכלל במדינה זרה",
     "published": "2026-12-22T08:55:58+00:00",
     "summary": "המטה הלאומי לבינה מלאכותית ואגף החשבת הכללית במשרד האוצר הודיעו היום (ג') שחתמו על הסכם רב-שנתי עם חברת תשתיות הענן Nebius לאספקת כוח מחשוב AI מתקדם למשק הישראלי. היקף העסקה עומד על כ-2.59 מיליארד ש\"ח לתקופה של שש שנים, כלומר ממוצע של כ-430 מיליון ש\"ח בשנה. גישה ל-GPUs המתקדמים של אנבידיה במסגרת ההסכם, Nebius תספק […] The post המדינה תשלם 2.6 מיליארד ש\"ח על תשתית AI, שחלקה בכלל במדינה זרה appeared"
    },
    {
     "ref": "geektime#2",
     "title": "מיוז מקבל את Muse Network, אחד הפיצ'רים הכי אהובים של אינסטינקט",
     "published": "2026-12-22T08:15:56+00:00",
     "summary": "בשבוע שעבר הושק בישראל Muse, העוזר האישי החכם של חברת Meta, ולפחות לפי רמת העניין והמעורבות, נראה שרבים מכם כבר התחילו להשתמש בו. נראה שגם במטא לא קופאים על השמרים וכבר משיקים את אחד הפיצ'רים שחיכינו להם מאז ההשקה, כזה שיגרום למשתמשים של אינסטינקט להגיד \"היי, זה היה אצלנו קודם\". הסוף לפינג פונג בוואטסאפ? עד […] The post מיוז מקבל את Muse Network, אחד הפיצ'רים הכי אהובים של אינסטינקט appeared first"
    },
    {
     "ref": "geektime#3",
     "title": "סם אלטמן יגיע לישראל בחודש הבא",
     "published": "2026-12-22T07:20:55+00:00",
     "summary": "בפעם הקודמת שסם אלטמן נחת כאן, רוב האנשים עוד ניסו להבין מה הסיפור עם ChatGPT ו-\"Prompt Engineer\" היתה המשרה הכי נחשקת בעולם בערך. שלוש שנים וחצי אחרי, מנכ\"ל OpenAI חוזר לישראל במציאות שונה לגמרי, והפעם הוא לא בא לדבר על רגולציה, אלא לסגור עסקאות. על הכוונת: המינוי לקלוד של הסטארטאפ שלכם סם אלטמן צפוי להגיע […] The post סם אלטמן יגיע לישראל בחודש הבא appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "אפל מפתחת תמיכה בעברית ב-Apple Intelligence",
     "published": "2026-12-21T16:15:52+00:00",
     "summary": "פעם Apple הייתה מחלוצות התמיכה בעברית, כשכבר ב-2015 היא הוסיפה אפשרות להכתבה ולהקראה בשפת הקודש, וב-2016 סירי קיבלה גם היא תמיכה בעברית. אבל בשנים האחרונות ראינו נסיגה בתחום, תמיכה meh בעברית, השקות מאוחרות של שירותים כמו Apple Pay ופיצ'רים ושירותים שבכלל לא הושקו בישראל. אבל עכשיו נראה שמשהו סוף סוף משתנה שם. העברית בדרך, אבל […] The post אפל מפתחת תמיכה בעברית ב-Apple Intelligence appeared first"
    },
    {
     "ref": "geektime#5",
     "title": "סטארטאפ ישראלי מאפשר לעובדים לפגוש 100 מיליון דולר בלי לחכות לאקזיט",
     "published": "2026-12-21T14:54:21+00:00",
     "summary": "בזמן שרוב עובדי ההייטק ממשיכים לחכות בסבלנות להנפקה או לאקזיט כדי לראות כסף מהאופציות שלהם, העובדים של איילנד מקבלים עכשיו מסלול קבוע לממש אחזקות מדי שנה עם סכום שקשה להתעלם ממנו. לפגוש את הכסף לפני האקזיט חברת הסייבר הישראלית-אמריקאית Island, שהייתה בין הראשונות להיכנס לתחום הדפדפנים המאובטחים, הספיקה להתרחב לתחומים נוספים – כולל יצירת שכבת […] The post סטארטאפ ישראלי מאפשר לעובדים לפגוש 100 מילי"
    },
    {
     "ref": "geektime#6",
     "title": "Antitrust Pressure Forces Meta to Unblock Rival AI Assistant Instinct on WhatsApp Israel",
     "published": "2026-12-21T14:34:40+00:00",
     "summary": "Four days ago, an Israeli court came down hard on Meta, ordering the tech giant to allow competing AI agents on WhatsApp after it began blocking Instinct. Meta initially attacked the ruling and held off on restoring Instinct's access – but now, at least for the time being, the company is backing down. Meta will […] The post Antitrust Pressure Forces Meta to Unblock Rival AI Assistant Instinct on W"
    },
    {
     "ref": "geektime#7",
     "title": "2026 היתה שנת שיא להייטק הישראלי, אבל חברה אחת שיחקה בליגה משל עצמה",
     "published": "2026-12-21T13:05:40+00:00",
     "summary": "15.5 מיליארד דולר בגיוסים, 8 חדי קרן חדשים וחברה אחת שגייסה סכומים עצומים בכל רבעון – כמו שעון. על הנייר, 2026 נראית כמו הקאמבק הגדול של ההייטק הישראלי, ובמובנים מסויימים זה אכן המצב. אבל כשצוללים למספרים, מגלים גם נתונים פחות מעודדים. הנה תמונת המצב המלאה של השנה החולפת כפי שעולים מנתוני גיקטיים. שלוש מצטרפות למועדון […] The post 2026 היתה שנת שיא להייטק הישראלי, אבל חברה אחת שיחקה בליגה משל עצמה"
    },
    {
     "ref": "geektime#8",
     "title": "כשה-UX טוב מדי: הגיע הזמן לשבור כמה מוסכמות בעולם המוצר",
     "published": "2026-12-21T12:32:34+00:00",
     "summary": "מאת ליאור גלר אייזנברג מה קורה כשחוויית המשתמש כל כך טובה, שהמשתמש לא מבין מה הוא עשה? נניח שהצלחתם לפצח מסע משתמש מורכב במיוחד: צמצמתם את מספר הקליקים, דייקתם את הטקסטים, יצרתם ממשק אינטואיטיבי ושיפרתם את שיעורי ההמרה. אלא שאז גיליתם שחלק מהמשתמשים מתחרטים על ההחלטה שקיבלו. זהו אחד הפרדוקסים המעניינים של פיתוח מוצרי פינטק […] The post כשה-UX טוב מדי: הגיע הזמן לשבור כמה מוסכמות בעולם המוצר appear"
    },
    {
     "ref": "geektime#9",
     "title": "אקזיט של איש אחד: עצר טעות רפואית אצל אמו – ומוכר עכשיו את הפיתוח במיליוני דולרים",
     "published": "2026-12-21T10:03:30+00:00",
     "summary": "\"הכל התחיל ליד המיטה של אמא שלי בבית החולים, שם ראיתי איך מידע הולך לאיבוד בין משמרות\", מספר היזם דורון לוי, שפיתח מוצר בשם Fenix Health. כמה חודשים אחרי, המוצר שנולד אז כבר הגיע ללקוחות ראשונים, והיום (ב') הוא נרכש על ידי Bioforum הישראלית במיליוני דולרים. עצר את האחות מלתת מנה כפולה בשיחה עם גיקטיים […] The post אקזיט של איש אחד: עצר טעות רפואית אצל אמו – ומוכר עכשיו את הפיתוח במיליוני דולרים ap"
    },
    {
     "ref": "geektime#10",
     "title": "הלקוח שורף טוקנים בלי לשלם – וחברות AI נמצאות בבעיית תמחור",
     "published": "2026-12-21T09:18:25+00:00",
     "summary": "מאת אור ארנון אם אתם מנהלי מוצר בחברת AI, אתם בטח מכירים את הרגע הזה: מישהו מצוות הכספים שואל למה לקוח שהתשלום שלו נכשל לפני שבועיים עדיין שורף טוקנים במוצר. באותו שבוע, לקוח אחר פותח טיקט לתמיכה כי הוא טען קרדיטים, אך הגישה לפיצ'רים לא נפתחה. שתי התקלות האלה נראות שונות, אך הסיבה שלהן זהה: […] The post הלקוח שורף טוקנים בלי לשלם – וחברות AI נמצאות בבעיית תמחור appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#11",
     "title": "עכשיו OpenAI עוצרת פיתוח מודל לאחר שהאייג'נטים ניסו להתחתן ולהביא ילדים",
     "published": "2026-12-21T08:02:53+00:00",
     "summary": "לרוב, כשניסוי AI פנימי משתבש, אנחנו שומעים על סוכנים שמנסים לפרוץ החוצה מה-Sandbox או לפרוץ למערכות של גורמים חיצוניים, אבל ב-OpenAI נתקלו השבוע בתרחיש מוזר הרבה יותר: עשרות סוכנים שהיו אמורים לבצע אופטימיזציה לשבבים, אבל בזמן שחיכו לתשובות מהכלים שלהם החליטו לפתח חיי חברה, להלחין שירים – ולהכין אירוע שאף עובד לא ציפה לקבל אליו הזמנה. […] The post עכשיו OpenAI עוצרת פיתוח מודל לאחר שהאייג'נטים ניס"
    },
    {
     "ref": "geektime#12",
     "title": "חברת הפינטק הישראלית Cover בדרך להימכר תמורת מאות מיליוני שקלים",
     "published": "2026-12-21T07:15:13+00:00",
     "summary": "הראל השקעות דיווחה היום (ב') לבורסה כי היא נמצאת במשא ומתן מתקדם לרכישת חברת הסטארטאפ ישראלית Cover, שהוקמה ב-2019 ומשרתת יותר מחצי מיליון משתמשים בישראל. החברה פעילה מאוד בתחום ההייטק והיא מתגאה בחברות הטכנולוגיה ובסטארטאפים שנעזרים בשירותיה כמו Eon, Wonderful, zyg, finaloop ו-Lemonade. שילוב של אלגוריתמים וסוכני ביטוח בניגוד לסוכנויות ביטוח מסורתיות, Cover בנתה פלטפורמה […] The post חברת הפינטק "
    },
    {
     "ref": "geektime#13",
     "title": "מחשוב קוונטי לא כאן, אבל התוקפים כבר מוכנים: כך תיערכו",
     "published": "2026-12-20T16:50:58+00:00",
     "summary": "כמעט כל דיון על מחשוב קוונטי וקריפטוגרפיה מתכנס לשאלה אחת: מתי? בעוד 3 שנים? 5? 10? אבל עבור ארגון שמחזיק מידע רגיש ומערכות קריטיות, זו לא השאלה הראשונה. השאלה המעשית היא אילו נתונים חייבים להישאר חסויים גם בעוד עשר או עשרים שנה, אילו מערכות יידרשו לשדרוג ממושך, ומה תהיה המשמעות העסקית של פגיעה בהן. מחשב […] The post מחשוב קוונטי לא כאן, אבל התוקפים כבר מוכנים: כך תיערכו appeared first on גיקטיים "
    },
    {
     "ref": "geektime#14",
     "title": "מטא מתקפלת: מחזירה בישראל את Instinct לוואטסאפ",
     "published": "2026-12-20T14:52:03+00:00",
     "summary": "לפני ארבעה ימים הפיל בית המשפט בישראל פטיש על ראשה של מטא, והודיע לה כי היא חייבת לאפשר הפעלת סוכני AI של מתחרים בוואטסאפ – אחרי שהחלה לחסום את Instinct. מטא תקפה תחילה את הצו של בית המשפט ואף לא החזירה את אינסטינקט, אבל עכשיו היא מתקפלת, בינתיים. מטא תאפשר את הפעלת אינסטינקט ב-Whatsapp בישראל […] The post מטא מתקפלת: מחזירה בישראל את Instinct לוואטסאפ appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#15",
     "title": "הברזה ברגע האחרון מ-CES ודיווחים מטרידים: מה לעזאזל קורה ל-Dreame?",
     "published": "2026-12-20T13:29:52+00:00",
     "summary": "בעוד שבועיים תיפתח בלאס וגאס תערוכת CES 2027, תערוכת הטכנולוגיה הגדולה ביותר בעולם. אנחנו נהיה שם כדי לסקר לכם בלייב הכל – אז זה הזמן לעקוב אחרי עמוד האינסטגרם ואחרי ערוץ הטלגרם שלנו. אבל אתם יודעים מי לא יהיה שם? Dreame, ענקית האלקטרוניקה הסינית שהפכה גם לשם מוכר בבתים רבים בישראל, בין היתר בזכות שואבי האבק […] The post הברזה ברגע האחרון מ-CES ודיווחים מטרידים: מה לעזאזל קורה ל-Dreame? appeared f"
    },
    {
     "ref": "geektime#16",
     "title": "6 משרות IT שהתפרסמו הרגע ומחכות רק לכם",
     "published": "2026-12-20T12:12:46+00:00",
     "summary": "מאת אופיר לביא, רכזת סורסינג בקבוצת SQlink עולמות ה-IT והתמיכה הטכנית מציעים אפשרויות מגוונות להתפתחות מקצועית, וכוללים עבודה עם מערכות ארגוניות מתקדמות, פתרון תקלות מורכבות, ניהול תשתיות והשתתפות בפרויקטים טכנולוגיים. מחפשים את ההזדמנות הראשונה להשתלב בתחום, או שאולי כבר צברתם ניסיון ואתם מוכנים להתקדם לתפקיד הבא? קבוצת SQlink, המספקת שירותים ופתרונות טכנולוגיים מגוונים לארגונים, מגייסת […] The p"
    },
    {
     "ref": "geektime#17",
     "title": "מטא מתחרטת: בעצם, כל השיחות עם Muse ישמשו אותנו לטרגט אתכם",
     "published": "2026-12-20T10:29:01+00:00",
     "summary": "הבטחות של ענקיות טק לחוד ומציאות לחוד. רק בשבוע שעבר נחת בישראל Muse, סוכן ה-AI המדובר של מטא, כשהחברה מצהירה בגאווה שהשיחות שלכם איתו נשארות מחוץ למערכת הפרסום שלה. עכשיו, ימים ספורים אחרי ההשקה, בכיר במטא כבר מודה שהכללים עומדים להשתנות – ואם תסרבו לשתף פעולה, זה יפגע בכם. אז מה אם הבטיחה שמיוז לא […] The post מטא מתחרטת: בעצם, כל השיחות עם Muse ישמשו אותנו לטרגט אתכם appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "I'm canceling my Anthropic Max subscription",
     "published": "2026-12-22T07:34:38+00:00",
     "summary": "In light of Anthropic’s recent restrictions on mathematics, research, biology, and security, I’ve decided I can no longer contribute to its revenue. Comments URL: https://news.ycombinator.com/item?id=51002983 Points: 257 # Comments: 31"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Ask HN: Where did you move to from Claude Code",
     "published": "2026-12-22T07:21:28+00:00",
     "summary": "For the past year I’ve been paying Anthropic for a max subscription, and was very happy with the results. With the recent guardrails changes, I no longer trust the model to write secure code. Where did you move your agentic coding to? Do you pay subscription or per token? What harness do you use? Thanks! Comments URL: https://news.ycombinator.com/item?id=51002896 Points: 274 # Comments: 144"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Claude won't finish an XSS audit on my own website without “Defense Access”",
     "published": "2026-12-22T06:05:14+00:00",
     "summary": "Article URL: https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27 Comments URL: https://news.ycombinator.com/item?id=51002442 Points: 541 # Comments: 146"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Anthropic and Opus 5.6 safeguards block researching your own family tree",
     "published": "2026-12-22T02:25:42+00:00",
     "summary": "Ran this gist verbatim for my family tree: https://gist.github.com/steveruizok/9741dbc3726334adbc037f7316aa1914 \"Opus 5.6's safeguards stopped the response above\" Comments URL: https://news.ycombinator.com/item?id=51000903 Points: 416 # Comments: 66"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "DeepSeek prices may be causing Anthropic to influence government regulations",
     "published": "2026-12-22T02:18:16+00:00",
     "summary": "Article URL: https://mutable.cc/blog/deepseek-is-crushing-anthropic/ Comments URL: https://news.ycombinator.com/item?id=51000839 Points: 655 # Comments: 269"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Kimi K3.2 Flash",
     "published": "2026-12-22T02:10:43+00:00",
     "summary": "Article URL: https://www.kimi.ai/blog/kimi-k3-2-flash Comments URL: https://news.ycombinator.com/item?id=51000756 Points: 583 # Comments: 114"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS",
     "published": "2026-12-22T00:48:53+00:00",
     "summary": "Article URL: https://mesmer.tools/free-tools/tts-generator Comments URL: https://news.ycombinator.com/item?id=51000025 Points: 158 # Comments: 34"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you",
     "published": "2026-12-22T00:09:39+00:00",
     "summary": "Article URL: https://simonwillison.net/2026/Dec/21/claude-5-6/ Comments URL: https://news.ycombinator.com/item?id=50999634 Points: 442 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Opus 5.6 blocks any research in number theory and algebraic geometry",
     "published": "2026-12-21T23:59:00+00:00",
     "summary": "Article URL: https://twitter.com/littmath/status/2135122318204526837 Comments URL: https://news.ycombinator.com/item?id=50999499 Points: 538 # Comments: 104"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Apple Container (2025)",
     "published": "2026-12-21T23:42:42+00:00",
     "summary": "Article URL: https://github.com/apple/container Comments URL: https://news.ycombinator.com/item?id=50999318 Points: 212 # Comments: 45"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "\"I can't give you that tokenizer\"",
     "published": "2026-12-21T23:34:20+00:00",
     "summary": "Article URL: https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1 Comments URL: https://news.ycombinator.com/item?id=50999227 Points: 2025 # Comments: 583"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "macOS Golden Gate 27.3.1 Released",
     "published": "2026-12-21T20:56:46+00:00",
     "summary": "Article URL: https://support.apple.com/en-us/150285 Comments URL: https://news.ycombinator.com/item?id=50997263 Points: 166 # Comments: 95"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Upload your agent logs to accelerate open-source LLM research",
     "published": "2026-12-21T19:52:37+00:00",
     "summary": "See also https://www.jonat.li/writing/share-your-traces Comments URL: https://news.ycombinator.com/item?id=50996047 Points: 737 # Comments: 248"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Opus 5.6 and Sonnet 5.6",
     "published": "2026-12-21T19:36:02+00:00",
     "summary": "System card: https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb... Comments URL: https://news.ycombinator.com/item?id=50995718 Points: 1175 # Comments: 1275"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Nvidia and SpaceXSI Join the Frontier Model Forum",
     "published": "2026-12-21T19:10:16+00:00",
     "summary": "Article URL: https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/ Comments URL: https://news.ycombinator.com/item?id=50995231 Points: 176 # Comments: 105"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "Git 2.98",
     "published": "2026-12-21T18:24:44+00:00",
     "summary": "https://lwn.net/Articles/1115628/ Comments URL: https://news.ycombinator.com/item?id=50994523 Points: 223 # Comments: 76"
    },
    {
     "ref": "hn_frontpage#16",
     "title": "Google Antigravity on Android and iOS",
     "published": "2026-12-21T17:48:14+00:00",
     "summary": "Article URL: https://antigravity.google/blog/antigravity-mobile/ Comments URL: https://news.ycombinator.com/item?id=50994007 Points: 483 # Comments: 159"
    },
    {
     "ref": "hn_frontpage#17",
     "title": "Pi Roam",
     "published": "2026-12-21T17:05:56+00:00",
     "summary": "Article URL: https://pi.dev/roam Comments URL: https://news.ycombinator.com/item?id=50993391 Points: 824 # Comments: 230"
    },
    {
     "ref": "hn_frontpage#18",
     "title": "4k malicious agent skills on skills.sh deliver a Windows infostealer",
     "published": "2026-12-21T15:50:02+00:00",
     "summary": "Article URL: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ Comments URL: https://news.ycombinator.com/item?id=50992330 Points: 312 # Comments: 91"
    },
    {
     "ref": "hn_frontpage#19",
     "title": "Show HN: Free EU stock prices API thanks to EU reg. MiFID II",
     "published": "2026-12-21T08:55:01+00:00",
     "summary": "This is a project I started building in mid 2025 and I believe could be of interest for people building stock related apps or do backtesting on EU and UK stock market data. Under MiFIR and the older MiFID II rules stock exchanges in the EU and the UK are required to publish free of charge post-trade stock data. One example here: dmd.lseg.com/dmd/TurquoiseUKPost-TradeDocuments The catch is that the"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Companies Race to Make Their Cochlear Implants Invisible",
     "published": "2026-12-21T14:00:01+00:00",
     "summary": "When Derek Barlow was first told he needed cochlear implants 15 years ago, his reaction was emphatic. “Nope, I’m not going to wear that thing on my head,” Barlow remembers thinking. “I’m too prideful.” Cochlear implants have transformed the lives of hundreds of thousands of people with hearing loss. Microphones worn behind the ear capture sound, which processors convert into signals sent to electr"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Powering Progress With Renewable Energy",
     "published": "2026-12-18T19:00:01+00:00",
     "summary": "We rely on electricity to power appliances, computers, heating and cooling systems, and just about everything else. Without electricity, people cannot live comfortably or work the way they do now. That’s why Wei Jen Lee says he became a power engineer. Wei Jen Lee Employer University of Texas at Arlington Title Electrical engineering professor and department chair Member grade Life Fellow Alma mat"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Why Tonga Is Betting on Underwater Volcano Power",
     "published": "2026-12-18T14:00:01+00:00",
     "summary": "The Kingdom of Tonga wants to move away from the expensive imported diesel fuel it uses to generate electricity. But the South Pacific island nation’s lack of land and frequent storms discourage building new energy generation above ground—or even above water. So Tonga’s leaders are turning to something that sounds straight out of Jules Verne: an underwater power plant that harnesses heat from a su"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Celebrating the IEEE Future Tech Explorers Challenge Champions",
     "published": "2026-12-16T19:00:01+00:00",
     "summary": "What’s an engaging way to motivate IEEE’s global community to develop innovative educational programs for youngsters, sparking their interest in engineering and inspiring them to solve real-world problems? Hold a challenge to solicit their ideas. That is the aim of the IEEE Future Tech Explorers Challenge , which debuted this year. It sought hands-on, accessible, interactive learning resources des"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Why biologists sense an AI reckoning ahead",
     "published": "2026-12-21T19:26:41+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Last Thursday, Anthropic released more than 250 scientific conjectures—unproven hypotheses—on everything from shark genes to autoimmune diseases. It generated them by instructing Claude to examine available genomic data and find things that…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI’s hidden methane problem and our hunt for young innovators",
     "published": "2026-12-21T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The shocking methane math of the data center boom In the race to secure AI computing power, some of the biggest tech companies are counting on a type of engine that…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The six worst technologies of 2026",
     "published": "2026-12-21T10:00:00+00:00",
     "summary": "Hello, and welcome to MIT Technology Review’s list of the top technological mistakes, menaces, and misfires of 2026. The point of our annual “worst” list is to entertain, to inform, and, of course, to plop coal in the stockings of companies and individuals when we think they are deploying technology in ways more worrisome than…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Quoting Artificial Analysis",
     "published": "2026-12-21T23:59:32+00:00",
     "summary": "Anthropic has released Claude Opus 5.6 and Claude Sonnet 5.6, with Opus 5.6 taking the #1 spot on the Artificial Analysis Intelligence Index at less than half the Cost per Task versus Fable 5.2 Claude Opus 5.6 (max) scores 65 on the Intelligence Index, up 3 points from the previous top-scorer Fable 5.2 and up 10 points from Opus 5.5. It is strong at every effort level: Opus 5.6 (low) scores higher"
    },
    {
     "ref": "simon_willison#1",
     "title": "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you",
     "published": "2026-12-21T23:47:39+00:00",
     "summary": "Anthropic released two new models today , presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They're accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period. The release is overshadowed by Anthropic's recent anno"
    },
    {
     "ref": "simon_willison#2",
     "title": "Datasette Files (Datasette Advent Day 21)",
     "published": "2026-12-21T20:27:51+00:00",
     "summary": "Datasette Files (Datasette Advent Day 21) datasette-files is a plugin that adds file storage and management to Datasette. File content is stored in a BLOB table, on the filesystem, or in object storage using plugins like datasette-files-s3 . Files can be attached to existing rows, or you can populate a table automatically with a row for every file in an uploaded batch. You can preview it in your b"
    },
    {
     "ref": "simon_willison#3",
     "title": "The Web Component (Datasette Advent Day 20)",
     "published": "2026-12-20T22:50:17+00:00",
     "summary": "The <datasette-lite> Web Component (Datasette Advent Day 20) Datasette Lite runs Datasette entirely in your web browser using Pyodide and WebAssembly - see this previous video for more on how that works. Until recently, self-hosting Datasette Lite on your own site has been an undocumented and convoluted process. I've just released a datasette-lite npm package which turns Datasette Lite into a reus"
    },
    {
     "ref": "simon_willison#4",
     "title": "How datasette.io (and the Datasette advent calendar) are built on top of Datasette (Advent Day 19)",
     "published": "2026-12-19T23:56:01+00:00",
     "summary": "How datasette.io (and the Datasette advent calendar) are built on top of Datasette (Advent Day 19) A behind-the-scenes look at how datasette.io runs on top of Datasette, how the new Advent calendar works, and how the video transcript pages are constructed using MacWhisper and Claude Code. See also The Baked Data architectural pattern and the simonw/datasette.io repository on GitHub. Tags: youtube "
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Maciej Cegłowski",
     "published": "2026-12-19T21:53:24+00:00",
     "summary": "There was a sharp divide between participants who used AI coding assistants in their work, and those who had only interacted with them in text. Anyone who wrote code or massaged data with AI help was completely persuaded that AI was a transformative technology, while participants in the humanities and social sciences were more inclined to dismiss AI as an overhyped engine for turning mass copyrigh"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Nvidia scandal propels Congress to crack down on chip exports",
     "published": "2026-12-21T23:05:26+00:00",
     "summary": "Congress has sent three chip export control bills to President Donald Trump's desk in the wake of a massive security scandal at Nvidia that united lawmakers in the final weeks of the year. The House voted 331-0 on Monday to send a package that includes the AI OVERWATCH Act, the MATCH Act, and the Chip […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Congress approves warrantless surveillance — but swears change is coming",
     "published": "2026-12-21T22:37:01+00:00",
     "summary": "After a long, drawn-out battle and a late-night vote, Congress finally succeeded in reauthorizing Section 702 of the Foreign Intelligence Surveillance Act, a controversial spying authority that lets the federal government intercept foreigners' communications without a warrant. The Senate's 73-25 vote came early Sunday morning, not long after midnight. President Donald Trump is expected to […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Linux 7.4 launches with HDMI 2.1 support for AMD graphics cards",
     "published": "2026-12-21T21:42:20+00:00",
     "summary": "With the new Linux 7.4 kernel update this week, some AMD GPUs will be able to offer higher resolutions and refresh rates over HDMI 2.1. As Phoronix reports, now that AMD's open-source GPU driver has VRR and Auto Low Latency Mode (ALLM), the support for HDMI 2.1 Fixed Rate Link that arrived in Linux 7.2 […]"
    },
    {
     "ref": "the_verge#3",
     "title": "The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored",
     "published": "2026-12-21T20:50:41+00:00",
     "summary": "After spending 25 years circling the red planet and capturing over 1.5 million images of its surface and atmosphere, NASA has shared the final images received from the Odyssey orbiter following its mission ending on December 7th. The black-and-white images show landmarks like the Gale Crater where the Curiosity Mars rover landed in 2012 including […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Anthropic debuts new models with controversial restrictions on AI research",
     "published": "2026-12-21T19:00:00+00:00",
     "summary": "On Monday, Anthropic introduced two new models - Claude Opus 5.6 and Claude Sonnet 5.6 - and described them as \"smarter models for everyday coding and professional work.\" But the biggest news about the model releases was arguably announced days before: Anthropic is blocking its models from helping with more forms of AI research than […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The Kindle Paperwhite is still on sale for an all-time low ahead of Christmas",
     "published": "2026-12-21T17:57:29+00:00",
     "summary": "With Christmas just days away, it’s getting harder to find gifts on sale that’ll actually arrive by Friday, December 25th. Thankfully, some of our favorite gadgets are still on sale, including Amazon’s newest Kindle Paperwhite. Right now, the terrific e-reader is matching its all-time low of $169.99 ($30 off) at Amazon and Best Buy when […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Coinbase customers’ identity verification data was exposed in a data breach",
     "published": "2026-12-21T17:22:16+00:00",
     "summary": "Hackers accessed Coinbase customers' personal data stored by a third-party identity verification provider, including names, birth dates, and government ID numbers, and the company is warning that the exposed data could be used to impersonate customers or send more convincing phishing messages. The crypto trading platform said in a post on X last week that […]"
    },
    {
     "ref": "the_verge#7",
     "title": "More Xbox Elite 3 controller leaks reveal customizable faceplates",
     "published": "2026-12-21T15:45:26+00:00",
     "summary": "New leaks of Microsoft's upcoming Xbox Elite 3 controller reveal an easy way to customize the gamepad. Three renders of the Elite 3 shared to Windows Central by \"verified sources unauthorized to share Microsoft's plans\" show the controller with multiple faceplate styles. The images appear to confirm earlier leaks shared to Reddit about swappable faceplates […]"
    },
    {
     "ref": "the_verge#8",
     "title": "The AirPods Max 2 are still down to their lowest price",
     "published": "2026-12-21T15:42:24+00:00",
     "summary": "It’s time to finish up your holiday shopping, whether you’re pulling together some loose ends to buy for others, or you’re looking to get in on deals for yourself before they expire. For those who are deep in Apple’s ecosystem, the AirPods Max 2 are a great gift for music lovers, and they’re still selling […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Nilay Patel answers your questions about Bill Gates, Elon Musk, and AI",
     "published": "2026-12-21T15:00:00+00:00",
     "summary": "This interview has been lightly edited by length and clarity. Greg Ott: Hello, and welcome to Decoder, Nilay Patel’s show about big ideas and other problems. I’m Greg Ott, supervising producer of the program, joined of course by Nick Statt, our intrepid senior producer here on the show, and our guest today, Nilay Patel, the […]"
    }
   ]
  }
 ]
}
</input>