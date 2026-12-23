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
     "title": "NASA schedules emergency spacewalks for space station due to thermal issue",
     "published": "2026-12-22T23:14:44+00:00",
     "summary": "Historically, NASA has moved quickly to address issues with the cooling system."
    },
    {
     "ref": "ars_technica#1",
     "title": "SpaceX just seized the \"holy grail\" of rocketry on the mudflats of South Texas",
     "published": "2026-12-22T22:30:19+00:00",
     "summary": "It turns out the holy grail of rocketry is not jeweled and golden. It's silver and black."
    },
    {
     "ref": "ars_technica#2",
     "title": "Unusual helpers: Helicopter tree trimmers and railway robots with chainsaws",
     "published": "2026-12-22T20:54:28+00:00",
     "summary": "Who cuts it better: Japan's dual-arm robots or helicopters with circular saws?"
    },
    {
     "ref": "ars_technica#3",
     "title": "An 8-year-old Linux kernel flaw gives attackers root access",
     "published": "2026-12-22T20:30:45+00:00",
     "summary": "The privilege escalation flaw dates back to December 2018."
    },
    {
     "ref": "ars_technica#4",
     "title": "US unseals indictment unmasking two allegedly key ShinyHunters hackers",
     "published": "2026-12-22T19:55:05+00:00",
     "summary": "Accused ShinyHunters hackers face decades in prison if convicted."
    },
    {
     "ref": "ars_technica#5",
     "title": "Live-action Legend of Zelda gets first trailer",
     "published": "2026-12-22T19:30:18+00:00",
     "summary": "\"The world as we know it is changing. A great evil rises from the deep. Soon all that we know will be lost.\""
    },
    {
     "ref": "ars_technica#6",
     "title": "Congress just made it a lot harder for Trump to keep his trade truce with China",
     "published": "2026-12-22T17:20:26+00:00",
     "summary": "Congress calls it the “strongest package of export controls of all time.” China calls it \"coercion.\""
    },
    {
     "ref": "ars_technica#7",
     "title": "Uh-oh—Congress is no longer reaffirming support for its favorite rocket",
     "published": "2026-12-22T15:22:25+00:00",
     "summary": "Because I’m tall enough, I’m orange enough, but doggone it, Senators no longer like me."
    },
    {
     "ref": "ars_technica#8",
     "title": "\"Pervert glasses\" are just the start of the wearable surveillance nightmare",
     "published": "2026-12-22T14:12:21+00:00",
     "summary": "Companies are trying to make smart glasses less creepy. But they're not the only devices recording everything around you."
    },
    {
     "ref": "ars_technica#9",
     "title": "Is SpaceX's Starship finally \"operational\"? Yes, with a few caveats.",
     "published": "2026-12-22T03:49:39+00:00",
     "summary": "\"This vehicle, it’s operational, and it’s time to really start to scale.\""
    },
    {
     "ref": "ars_technica#10",
     "title": "EFF's new browser extension strips Google and Bing down to Just the Links",
     "published": "2026-12-21T22:11:56+00:00",
     "summary": "A clever workaround strips AI summaries while preserving useful search tools."
    },
    {
     "ref": "ars_technica#11",
     "title": "Vibe coders take on Strava's $80 \"Year in Sport\" paywall",
     "published": "2026-12-21T21:44:38+00:00",
     "summary": "Developers are turning free data export into shareable cards."
    },
    {
     "ref": "ars_technica#12",
     "title": "Avengers: Doomsday doesn't deserve the hate—it's also not really a great movie",
     "published": "2026-12-21T21:31:05+00:00",
     "summary": "There are some nice set pieces and poignant moments, but the parts never add up to a compelling whole."
    },
    {
     "ref": "ars_technica#13",
     "title": "When AI can outthink us, what still makes humans special?",
     "published": "2026-12-21T21:08:03+00:00",
     "summary": "A Catholic philosopher offers an alternative to Silicon Valley's moral vision."
    },
    {
     "ref": "ars_technica#14",
     "title": "Robots build solar farms as US solar power growth faces labor shortage",
     "published": "2026-12-21T20:29:59+00:00",
     "summary": "One robot can install 600 solar panels per day in tandem with a human coworker."
    },
    {
     "ref": "ars_technica#15",
     "title": "Private companies will land astronauts on the Moon. But who's calling the shots?",
     "published": "2026-12-21T19:11:18+00:00",
     "summary": "Agency chief highlights the need for NASA to maintain \"command and control\" of lunar operations."
    },
    {
     "ref": "ars_technica#16",
     "title": "Democrats want to expose terms of shady Trump deals buying stakes in tech firms",
     "published": "2026-12-21T19:08:04+00:00",
     "summary": "No “wasn’t really an option”: Report shows Trump sought US stakes in 40+ firms."
    },
    {
     "ref": "ars_technica#17",
     "title": "We may have spotted a cluster of the Universe's first stars",
     "published": "2026-12-21T16:54:31+00:00",
     "summary": "The earliest stars were built with little beyond hydrogen and helium."
    },
    {
     "ref": "ars_technica#18",
     "title": "Divisive styling, divine dynamics: The Mercedes-AMG GT 55 4-Door Coupe",
     "published": "2026-12-21T16:00:33+00:00",
     "summary": "600 kW fast-charging, axial flux motors, active aero, and F1 battery tech."
    },
    {
     "ref": "ars_technica#19",
     "title": "This off-road Aston Martin is Fernando Alonso’s new race car",
     "published": "2026-12-21T15:19:10+00:00",
     "summary": "A grueling race of almost 5,000 miles is just the thing to forget F1 misery."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב",
     "published": "2026-12-23T09:00:29+00:00",
     "summary": "אחד המוקדים הכי חשובים של קהילות טכנולוגיות הוא מיטאפים – ושם במיוחד, התוכן הוא המלך. כשמדברים על AI, קל ליפול במלכודות ריקות של הייפ ומומחים-בין-לילה. אבל מובילי AI אמיתיים לא יספרו לכם שהם כאלה – אתם כבר תראו את זה בעצמכם. קחו לדוגמה את חברת NiCE, שהפכה את עקרון ה-AI first לחלק בלתי נפרד מהמערכות […] The post מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב appeared firs"
    },
    {
     "ref": "geektime#1",
     "title": "על הכוונת של האוצר: קלוד ו-ChatGPT, נטפליקס, הרכב החשמלי והקניות בעלי אקספרס ואילת",
     "published": "2026-12-23T08:32:10+00:00",
     "summary": "גיקים, הכינו את הארנקים, כי תקציב המדינה החדש עשוי להכאיב במיוחד לאוהבי טכנולוגיה והמשתמשים הכבדים בשירותים טכנולוגיים בינלאומיים. מדיווח חדש עולה כי בכירי משרד האוצר שמים על הכוונת את כל מה שאנחנו אוהבים: מהרכבים החשמליים, דרך הגאדג'טים באילת והחבילות מחו\"ל – ועד למינויים שלכם לשירותי ה-AI הפופולריים. גם הקלוד שלכם יתייקר קודם כול, אנחנו שמים […] The post על הכוונת של האוצר: קלוד ו-ChatGPT, נטפלי"
    },
    {
     "ref": "geektime#2",
     "title": "אחרי ההתקפלות של מטא: אינסטינקט שוב זמין בוואטסאפ בישראל",
     "published": "2026-12-23T06:59:48+00:00",
     "summary": "אחרי שרשות התחרות יצאה נגד הצעד של מטא, והגישה בקשה לצו מניעה נגד חסימת הסוכן Instinct בוואטסאפ על ידי מטא, ואחרי הגיבוי מבית המשפט, נאלצת מטא לציית לצו המניעה הזמני. ואם התגעגעתם לאינסטינקט שלכם בוואטסאפ, זה הזמן לשלוח לו הודעת \"ער?\". לכו לחבק את האינסטינקט שלכם אחרי כמה ימים שהאינסטינקט לא היה זמין בוואטסאפ (גם […] The post אחרי ההתקפלות של מטא: אינסטינקט שוב זמין בוואטסאפ בישראל appeared first "
    },
    {
     "ref": "geektime#3",
     "title": "מעכשיו אפשר לשלוח את אינסטינקט לקנות בשבילכם באמזון",
     "published": "2026-12-22T13:48:12+00:00",
     "summary": "האם נגמרו הימים שבהם היינו צריכים לחרוש את אמזון שעות כדי למצוא מוצר נכון במחיר נורמלי שגם מגיע במשלוח לארץ?… בקרוב אולי זו תהיה משימה לסוכן ה-AI, שרק לפני שבוע נחסם בוואטסאפ, ומקבל עכשיו גישה ישירה למאות מיליוני מוצרים. יש כוכבית אמזון ואינסטינקט הכריזו על שיתוף פעולה שבמסגרתו יהפוך אינסטינקט לסוכן ה-AI האישי הראשון שאינו […] The post מעכשיו אפשר לשלוח את אינסטינקט לקנות בשבילכם באמזון appeared f"
    },
    {
     "ref": "geektime#4",
     "title": "עובדי איילנד יקבלו 100 מיליון דולר, אבל כמה מזה באמת יישאר להם?",
     "published": "2026-12-22T12:32:20+00:00",
     "summary": "עובד בחברת הייטק מקבל אופציות או מניות כחלק מתנאי ההעסקה שלו. האופציות ניתנות לו במסלול רווח הון והוא יודע שהמס עליהן, אם יוחזקו שנתיים אצל הנאמן, יהיה 25% (ובתוספת \"מס יסף\" שנקרא לעיתים \"מס עשירים\" – עד 30%). הוא עובד, החברה צומחת, המניות שוות יותר, ויום אחד מגיעה סוף סוף הזדמנות למכור חלק מהן בעסקת […] The post עובדי איילנד יקבלו 100 מיליון דולר, אבל כמה מזה באמת יישאר להם? appeared first on גיק"
    },
    {
     "ref": "geektime#5",
     "title": "לא כל דבר צריך LLM: הארכיטקטורה שחסכה לנו 94% מעלויות הטוקנים",
     "published": "2026-12-22T12:02:14+00:00",
     "summary": "מאת אורי אליש השאלה הארכיטקטונית המרכזית שמטרידה כיום צוותי הנדסה ומוצר היא מתי נכון להשתמש ב-LLMs, ומתי עדיף להסתמך על קוד מסורתי, דטרמיניסטי ואמין? זאת השאלה שהובילה גם אותנו כשהחלטנו לבנות סוכנים אוטונומיים שעובדים על ניהול תקציבי קמפיינים ב-Meta, ועל פענוח קריאייטיבים מורכבים במודלים מולטי-מודאליים. בהרצאה שהעברנו במיטאפ משותף של פאפאיה גיימינג וגיקטיים, הצגנו את […] The post לא כל דבר צריך LL"
    },
    {
     "ref": "geektime#6",
     "title": "ראיתם חבילות גלישה בחו\"ל \"ללא הגבלה\"? עכשיו תראו את האותיות הקטנות",
     "published": "2026-12-22T11:20:40+00:00",
     "summary": "למרות שעונת החגים מאחורינו, נראה שבחברות הסלולר רוצים לגרום לכם לחזור ולרכוש חבילות גלישה לחו\"ל דרכן, ולהפסיק לעשות את זה דרך Airalo ושאר השירותים שהפסיקו את מחירי השחיטה שלהן. כעת, רק זמן קצר אחרי שהחזירה את \"החו\"ל כלול\", אותה ספקית סלולר משיקה גם חבילות גלישה נפרדות לחו\"ל עם הבטחה מאוד נוצצת שלא שמענו כבר זמן […] The post ראיתם חבילות גלישה בחו\"ל \"ללא הגבלה\"? עכשיו תראו את האותיות הקטנות appeare"
    },
    {
     "ref": "geektime#7",
     "title": "הנתונים של Waze חושפים: מתי לצאת לעבודה ובאילו ימים עדיף לעבוד מהבית",
     "published": "2026-12-22T10:36:47+00:00",
     "summary": "מרגישים שביליתם השנה יותר זמן בפקקים מאשר במשרד? סיכום 2026 של Waze בישראל מאשר שהתחושה שלכם נכונה… בין שיאי עומס מפתיעים, פיצ'ר אחד שמשתיק את ההנחיות הקוליות ונתוני שימוש שמגלים איזה סמארטפון באמת שולט על הדשבורד הישראלי – הנה כל מה שצריך לדעת על השנה שלנו על הכביש. מתי לבוא למשרד? על פי נתוני ווייז […] The post הנתונים של Waze חושפים: מתי לצאת לעבודה ובאילו ימים עדיף לעבוד מהבית appeared first o"
    },
    {
     "ref": "geektime#8",
     "title": "רבע מיליון דולר למקום הראשון: התחרות הזאת תחבר אתכם ללקוחות ומשקיעים בינלאומיים",
     "published": "2026-12-22T09:38:41+00:00",
     "summary": "סטארטאפים בתחילת דרכם מחפשים כל הזמן דרכים להגיע ללקוחות גדולים ולחדור לשווקים חדשים. לצד פיתוח הטכנולוגיה וגיוס ההון, זהו אחד האתגרים המרכזיים שעליהם לפצח. בישראל, האתגר הזה מקבל גוון ייחודי: עבור יזמים ישראליים, השוק הגלובלי הוא לא יעד להתרחבות בהמשך הדרך, אלא נקודת המוצא כבר בשלב בניית המוצר. אם אתם מזהים את עצמכם בתוך זה, […] The post רבע מיליון דולר למקום הראשון: התחרות הזאת תחבר אתכם ללקוחות"
    },
    {
     "ref": "geektime#9",
     "title": "המדינה תשלם 2.6 מיליארד ש\"ח על תשתית AI, שחלקה בכלל במדינה זרה",
     "published": "2026-12-22T08:55:58+00:00",
     "summary": "המטה הלאומי לבינה מלאכותית ואגף החשבת הכללית במשרד האוצר הודיעו היום (ג') שחתמו על הסכם רב-שנתי עם חברת תשתיות הענן Nebius לאספקת כוח מחשוב AI מתקדם למשק הישראלי. היקף העסקה עומד על כ-2.59 מיליארד ש\"ח לתקופה של שש שנים, כלומר ממוצע של כ-430 מיליון ש\"ח בשנה. גישה ל-GPUs המתקדמים של אנבידיה במסגרת ההסכם, Nebius תספק […] The post המדינה תשלם 2.6 מיליארד ש\"ח על תשתית AI, שחלקה בכלל במדינה זרה appeared"
    },
    {
     "ref": "geektime#10",
     "title": "מיוז מקבל את Muse Network, אחד הפיצ'רים הכי אהובים של אינסטינקט",
     "published": "2026-12-22T08:15:56+00:00",
     "summary": "בשבוע שעבר הושק בישראל Muse, העוזר האישי החכם של חברת Meta, ולפחות לפי רמת העניין והמעורבות, נראה שרבים מכם כבר התחילו להשתמש בו. נראה שגם במטא לא קופאים על השמרים וכבר משיקים את אחד הפיצ'רים שחיכינו להם מאז ההשקה, כזה שיגרום למשתמשים של אינסטינקט להגיד \"היי, זה היה אצלנו קודם\". הסוף לפינג פונג בוואטסאפ? עד […] The post מיוז מקבל את Muse Network, אחד הפיצ'רים הכי אהובים של אינסטינקט appeared first"
    },
    {
     "ref": "geektime#11",
     "title": "סם אלטמן יגיע לישראל בחודש הבא",
     "published": "2026-12-22T07:20:55+00:00",
     "summary": "בפעם הקודמת שסם אלטמן נחת כאן, רוב האנשים עוד ניסו להבין מה הסיפור עם ChatGPT ו-\"Prompt Engineer\" היתה המשרה הכי נחשקת בעולם בערך. שלוש שנים וחצי אחרי, מנכ\"ל OpenAI חוזר לישראל במציאות שונה לגמרי, והפעם הוא לא בא לדבר על רגולציה, אלא לסגור עסקאות. על הכוונת: המינוי לקלוד של הסטארטאפ שלכם סם אלטמן צפוי להגיע […] The post סם אלטמן יגיע לישראל בחודש הבא appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#12",
     "title": "אפל מפתחת תמיכה בעברית ב-Apple Intelligence",
     "published": "2026-12-21T16:15:52+00:00",
     "summary": "פעם Apple הייתה מחלוצות התמיכה בעברית, כשכבר ב-2015 היא הוסיפה אפשרות להכתבה ולהקראה בשפת הקודש, וב-2016 סירי קיבלה גם היא תמיכה בעברית. אבל בשנים האחרונות ראינו נסיגה בתחום, תמיכה meh בעברית, השקות מאוחרות של שירותים כמו Apple Pay ופיצ'רים ושירותים שבכלל לא הושקו בישראל. אבל עכשיו נראה שמשהו סוף סוף משתנה שם. העברית בדרך, אבל […] The post אפל מפתחת תמיכה בעברית ב-Apple Intelligence appeared first"
    },
    {
     "ref": "geektime#13",
     "title": "סטארטאפ ישראלי מאפשר לעובדים לפגוש 100 מיליון דולר בלי לחכות לאקזיט",
     "published": "2026-12-21T14:54:21+00:00",
     "summary": "בזמן שרוב עובדי ההייטק ממשיכים לחכות בסבלנות להנפקה או לאקזיט כדי לראות כסף מהאופציות שלהם, העובדים של איילנד מקבלים עכשיו מסלול קבוע לממש אחזקות מדי שנה עם סכום שקשה להתעלם ממנו. לפגוש את הכסף לפני האקזיט חברת הסייבר הישראלית-אמריקאית Island, שהייתה בין הראשונות להיכנס לתחום הדפדפנים המאובטחים, הספיקה להתרחב לתחומים נוספים – כולל יצירת שכבת […] The post סטארטאפ ישראלי מאפשר לעובדים לפגוש 100 מילי"
    },
    {
     "ref": "geektime#14",
     "title": "Antitrust Pressure Forces Meta to Unblock Rival AI Assistant Instinct on WhatsApp Israel",
     "published": "2026-12-21T14:34:40+00:00",
     "summary": "Four days ago, an Israeli court came down hard on Meta, ordering the tech giant to allow competing AI agents on WhatsApp after it began blocking Instinct. Meta initially attacked the ruling and held off on restoring Instinct's access – but now, at least for the time being, the company is backing down. Meta will […] The post Antitrust Pressure Forces Meta to Unblock Rival AI Assistant Instinct on W"
    },
    {
     "ref": "geektime#15",
     "title": "2026 היתה שנת שיא להייטק הישראלי, אבל חברה אחת שיחקה בליגה משל עצמה",
     "published": "2026-12-21T13:05:40+00:00",
     "summary": "15.5 מיליארד דולר בגיוסים, 8 חדי קרן חדשים וחברה אחת שגייסה סכומים עצומים בכל רבעון – כמו שעון. על הנייר, 2026 נראית כמו הקאמבק הגדול של ההייטק הישראלי, ובמובנים מסויימים זה אכן המצב. אבל כשצוללים למספרים, מגלים גם נתונים פחות מעודדים. הנה תמונת המצב המלאה של השנה החולפת כפי שעולים מנתוני גיקטיים. שלוש מצטרפות למועדון […] The post 2026 היתה שנת שיא להייטק הישראלי, אבל חברה אחת שיחקה בליגה משל עצמה"
    },
    {
     "ref": "geektime#16",
     "title": "כשה-UX טוב מדי: הגיע הזמן לשבור כמה מוסכמות בעולם המוצר",
     "published": "2026-12-21T12:32:34+00:00",
     "summary": "מאת ליאור גלר אייזנברג מה קורה כשחוויית המשתמש כל כך טובה, שהמשתמש לא מבין מה הוא עשה? נניח שהצלחתם לפצח מסע משתמש מורכב במיוחד: צמצמתם את מספר הקליקים, דייקתם את הטקסטים, יצרתם ממשק אינטואיטיבי ושיפרתם את שיעורי ההמרה. אלא שאז גיליתם שחלק מהמשתמשים מתחרטים על ההחלטה שקיבלו. זהו אחד הפרדוקסים המעניינים של פיתוח מוצרי פינטק […] The post כשה-UX טוב מדי: הגיע הזמן לשבור כמה מוסכמות בעולם המוצר appear"
    },
    {
     "ref": "geektime#17",
     "title": "אקזיט של איש אחד: עצר טעות רפואית אצל אמו – ומוכר עכשיו את הפיתוח במיליוני דולרים",
     "published": "2026-12-21T10:03:30+00:00",
     "summary": "\"הכל התחיל ליד המיטה של אמא שלי בבית החולים, שם ראיתי איך מידע הולך לאיבוד בין משמרות\", מספר היזם דורון לוי, שפיתח מוצר בשם Fenix Health. כמה חודשים אחרי, המוצר שנולד אז כבר הגיע ללקוחות ראשונים, והיום (ב') הוא נרכש על ידי Bioforum הישראלית במיליוני דולרים. עצר את האחות מלתת מנה כפולה בשיחה עם גיקטיים […] The post אקזיט של איש אחד: עצר טעות רפואית אצל אמו – ומוכר עכשיו את הפיתוח במיליוני דולרים ap"
    },
    {
     "ref": "geektime#18",
     "title": "הלקוח שורף טוקנים בלי לשלם – וחברות AI נמצאות בבעיית תמחור",
     "published": "2026-12-21T09:18:25+00:00",
     "summary": "מאת אור ארנון אם אתם מנהלי מוצר בחברת AI, אתם בטח מכירים את הרגע הזה: מישהו מצוות הכספים שואל למה לקוח שהתשלום שלו נכשל לפני שבועיים עדיין שורף טוקנים במוצר. באותו שבוע, לקוח אחר פותח טיקט לתמיכה כי הוא טען קרדיטים, אך הגישה לפיצ'רים לא נפתחה. שתי התקלות האלה נראות שונות, אך הסיבה שלהן זהה: […] The post הלקוח שורף טוקנים בלי לשלם – וחברות AI נמצאות בבעיית תמחור appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "UTM 5 brings snapshots and disposable VMs to Apple Virtualization",
     "published": "2026-12-23T04:44:21+00:00",
     "summary": "Article URL: https://github.com/utmapp/UTM/releases/tag/v5.0.8 Comments URL: https://news.ycombinator.com/item?id=51018472 Points: 164 # Comments: 11"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "The bitter lesson is still upon us",
     "published": "2026-12-23T02:59:09+00:00",
     "summary": "Article URL: https://plicara.ai/essays/bitter-lesson-still-upon-us/ Comments URL: https://news.ycombinator.com/item?id=51017768 Points: 152 # Comments: 75"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Clint Eastwood has died",
     "published": "2026-12-23T01:42:43+00:00",
     "summary": "Article URL: https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html Comments URL: https://news.ycombinator.com/item?id=51017091 Points: 655 # Comments: 151"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Cloudflare's Responsible AI page stops saying they don't train LLMs on your data",
     "published": "2026-12-23T00:28:03+00:00",
     "summary": "On December 8, the page said: > What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs. https://web.archive.org/web/20261208220914/https://www.cloud... By December 15 (the next archive.org snapshot), that sentence had been removed. https://web.archive.org/web/20261215162727/https://www.cloud... Does anyon"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Mistral launching new Max-Tier: $1.8k in Vibe usage",
     "published": "2026-12-22T22:02:33+00:00",
     "summary": "Article URL: https://mistral.ai/pricing/ Comments URL: https://news.ycombinator.com/item?id=51014479 Points: 306 # Comments: 75"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "The Blood programming language",
     "published": "2026-12-22T20:37:35+00:00",
     "summary": "Article URL: https://github.com/anomalyco/blood Comments URL: https://news.ycombinator.com/item?id=51013015 Points: 475 # Comments: 239"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Verified ZDR",
     "published": "2026-12-22T20:33:31+00:00",
     "summary": "Article URL: https://openrouter.ai/blog/announcements/verified-zdr/ Comments URL: https://news.ycombinator.com/item?id=51012951 Points: 472 # Comments: 211"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Google got Gemini back to the frontier",
     "published": "2026-12-22T19:47:35+00:00",
     "summary": "Article URL: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/ Comments URL: https://news.ycombinator.com/item?id=51012173 Points: 403 # Comments: 193"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Starship Caught",
     "published": "2026-12-22T19:46:26+00:00",
     "summary": "https://www.bbc.com/news/live/c6y9948vyq7xt https://www.cnn.com/2026/12/21/science/live-news/spacex-star... Starship Flight 16 - https://news.ycombinator.com/item?id=50997451 (135 comments) Comments URL: https://news.ycombinator.com/item?id=51012156 Points: 1450 # Comments: 757"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Tell HN: Upvote interesting stories on /newest",
     "published": "2026-12-22T16:16:01+00:00",
     "summary": "Friendly reminder: You can influence what appears on the HN frontpage. Use the \"upvote\" triangle button next to any story to boost its points. The /newest page is the best place to catch stories early. [0] https://news.ycombinator.com/newest There are no \"downvote\" buttons on stories, but you can promote content that you personally prefer. If there are no interesting stories on /newest, consider s"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Mistral Discovery: Frontier AI in the hands of scientists",
     "published": "2026-12-22T15:58:09+00:00",
     "summary": "Article URL: https://mistral.ai/news/mistral-discovery/ Comments URL: https://news.ycombinator.com/item?id=51008586 Points: 1481 # Comments: 304"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: Best book you read in 2026?",
     "published": "2026-12-22T15:24:53+00:00",
     "summary": "As we head into the holidays and people will have more time to pick up a book, this seems like an opportune time to do another \"best book\" thread :) Comments URL: https://news.ycombinator.com/item?id=51008021 Points: 379 # Comments: 540"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "New York governor vetoes threat to the open web",
     "published": "2026-12-21T22:11:36+00:00",
     "summary": "See also https://blog.archive.org/2026/12/21/internet-archive-welcome... Comments URL: https://news.ycombinator.com/item?id=50998293 Points: 435 # Comments: 110"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Companies Race to Make Their Cochlear Implants Invisible",
     "published": "2026-12-21T14:00:01+00:00",
     "summary": "When Derek Barlow was first told he needed cochlear implants 15 years ago, his reaction was emphatic. “Nope, I’m not going to wear that thing on my head,” Barlow remembers thinking. “I’m too prideful.” Cochlear implants have transformed the lives of hundreds of thousands of people with hearing loss. Microphones worn behind the ear capture sound, which processors convert into signals sent to electr"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Powering Progress With Renewable Energy",
     "published": "2026-12-18T19:00:01+00:00",
     "summary": "We rely on electricity to power appliances, computers, heating and cooling systems, and just about everything else. Without electricity, people cannot live comfortably or work the way they do now. That’s why Wei Jen Lee says he became a power engineer. Wei Jen Lee Employer University of Texas at Arlington Title Electrical engineering professor and department chair Member grade Life Fellow Alma mat"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Why Tonga Is Betting on Underwater Volcano Power",
     "published": "2026-12-18T14:00:01+00:00",
     "summary": "The Kingdom of Tonga wants to move away from the expensive imported diesel fuel it uses to generate electricity. But the South Pacific island nation’s lack of land and frequent storms discourage building new energy generation above ground—or even above water. So Tonga’s leaders are turning to something that sounds straight out of Jules Verne: an underwater power plant that harnesses heat from a su"
    },
    {
     "ref": "ieee_spectrum#7",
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
     "title": "The Download: The year’s worst tech and biology’s AI reckoning",
     "published": "2026-12-22T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The six worst technologies of 2026 It’s time for MIT Technology Review’s list of the top technological mistakes, menaces, and misfires of 2026. The point of our annual “worst” list is…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "AI in science: 5 existential questions, answered",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "The first robot designed to perform scientific research all on its own was called Adam. Not exactly an android with a fig leaf, it had three mechanical arms, a centrifuge, and an AI brain loaded with scientific facts. Back in the mid-aughts, asked to study unknown facets of yeast genetics, Adam performed admirably: It generated…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "MIT Technology Review’s most popular stories of 2026",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "As a newsroom covering emerging technology, we were relentlessly busy in 2026. We published magazine issues on innovation, crime, nature, engineering, kids, and impossible ideas. We hosted 13 exclusive virtual conversations with reporters and editors in our subscriber-only series, Roundtables, and hosted two events on MIT’s campus. Before we dive into whatever 2027 may hold,…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Why biologists sense an AI reckoning ahead",
     "published": "2026-12-21T19:26:41+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Last Thursday, Anthropic released more than 250 scientific conjectures—unproven hypotheses—on everything from shark genes to autoimmune diseases. It generated them by instructing Claude to examine available genomic data and find things that…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: AI’s hidden methane problem and our hunt for young innovators",
     "published": "2026-12-21T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The shocking methane math of the data center boom In the race to secure AI computing power, some of the biggest tech companies are counting on a type of engine that…"
    },
    {
     "ref": "mit_tech_review#5",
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
     "title": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)",
     "published": "2026-12-22T23:58:27+00:00",
     "summary": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today's Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces l"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette-export-database 0.3a3",
     "published": "2026-12-22T23:57:20+00:00",
     "summary": "Release: datasette-export-database 0.3a3 Fixed a bug where exporting a database with a malicious filename could trigger code execution. #8 Spotted by Claude Opus 5.6 while I was integrating this plugin into another project."
    },
    {
     "ref": "simon_willison#2",
     "title": "llm-anthropic 0.32",
     "published": "2026-12-22T23:53:09+00:00",
     "summary": "Release: llm-anthropic 0.32 Added models claude-opus-5.6 and claude-sonnet-5.6 #110 Tags: llm , anthropic , claude"
    },
    {
     "ref": "simon_willison#3",
     "title": "asgi-gzip 0.4",
     "published": "2026-12-22T23:49:26+00:00",
     "summary": "Release: asgi-gzip 0.4 My asgi-gzip library imitates gzip compression support from Starlette using a scraping technique to alert me to changes in that library. This release catches up to Starlette's most recent implementation , including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads). Tags: starlette , gzip "
    },
    {
     "ref": "simon_willison#4",
     "title": "Quoting Artificial Analysis",
     "published": "2026-12-21T23:59:32+00:00",
     "summary": "Anthropic has released Claude Opus 5.6 and Claude Sonnet 5.6, with Opus 5.6 taking the #1 spot on the Artificial Analysis Intelligence Index at less than half the Cost per Task versus Fable 5.2 Claude Opus 5.6 (max) scores 65 on the Intelligence Index, up 3 points from the previous top-scorer Fable 5.2 and up 10 points from Opus 5.5. It is strong at every effort level: Opus 5.6 (low) scores higher"
    },
    {
     "ref": "simon_willison#5",
     "title": "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you",
     "published": "2026-12-21T23:47:39+00:00",
     "summary": "Anthropic released two new models today , presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They're accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period. The release is overshadowed by Anthropic's recent anno"
    },
    {
     "ref": "simon_willison#6",
     "title": "Datasette Files (Datasette Advent Day 21)",
     "published": "2026-12-21T20:27:51+00:00",
     "summary": "Datasette Files (Datasette Advent Day 21) datasette-files is a plugin that adds file storage and management to Datasette. File content is stored in a BLOB table, on the filesystem, or in object storage using plugins like datasette-files-s3 . Files can be attached to existing rows, or you can populate a table automatically with a row for every file in an uploaded batch. You can preview it in your b"
    },
    {
     "ref": "simon_willison#7",
     "title": "Fetching and streaming user-provided URLs with safehttpx",
     "published": "2026-12-21T04:55:00+00:00",
     "summary": "Research: Fetching and streaming user-provided URLs with safehttpx Making user-initiated HTTP requests from inside a web application is a surprisingly gnarly problem. You need to consider attacks like Server-side request forgery , where an attacker uses your server to proxy access to something they could not otherwise access, such as the AWS EC2 http://169.254.169.254/latest/meta-data/ endpoint. Y"
    },
    {
     "ref": "simon_willison#8",
     "title": "The Web Component (Datasette Advent Day 20)",
     "published": "2026-12-20T22:50:17+00:00",
     "summary": "The <datasette-lite> Web Component (Datasette Advent Day 20) Datasette Lite runs Datasette entirely in your web browser using Pyodide and WebAssembly - see this previous video for more on how that works. Until recently, self-hosting Datasette Lite on your own site has been an undocumented and convoluted process. I've just released a datasette-lite npm package which turns Datasette Lite into a reus"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Grammarly settles lawsuit from authors over its AI ‘expert review’ feature",
     "published": "2026-12-22T22:54:35+00:00",
     "summary": "Grammarly parent company Superhuman has agreed to pay $3 million to $3.5 million to settle a lawsuit over its \"Expert Review\" AI feature that used the names of Verge staff members and other experts without permission. Journalist Julia Angwin filed the class-action lawsuit earlier this year, alleging Superhuman violated the privacy and publicity rights of […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Mathematicians challenge OpenAI to show its receipts",
     "published": "2026-12-22T19:43:10+00:00",
     "summary": "OpenAI and Anthropic claim to have solved some of the biggest mathematics problems in the world. But they seem reluctant to follow the field's cardinal rule - \"show your work,\" a basic step that any serious practitioner should know - and seem to have even given up on even properly announcing their discoveries (the latest […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Xbox service is ‘back to normal’ after this morning’s outage",
     "published": "2026-12-22T19:33:44+00:00",
     "summary": "Xbox Live experienced a \"major\" outage that left players unable to sign into their accounts and play games. The issue was first reported at around 5:30AM ET according to the Xbox support page, with reports on Downdetector suggesting the issue impacted users globally. \"We're aware some players may be having trouble with signing in to […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Steam’s Winter Sale is a great chance to grab some of our favorite games of 2026",
     "published": "2026-12-22T17:49:44+00:00",
     "summary": "Like clockwork, Steam’s annual Winter Sale has returned. The ongoing promotion — which kicked off last week and runs through 10AM PT on January 4th — is a great opportunity for PC gamers to save on a variety of great titles both new and old, including some of our favorite games from the past year […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Amazon is now knocking more than 80 percent off select streaming services",
     "published": "2026-12-22T16:00:00+00:00",
     "summary": "Whether you’re in the mood for a cheesy Christmas movie marathon or need to keep the kids entertained over winter break, Amazon’s Digital Deals Week event has you covered. Now through January 2nd, Amazon is taking up to 82 percent off Prime Video add-on subscriptions, with many available for just $1.99 a month for two […]"
    },
    {
     "ref": "the_verge#5",
     "title": "FTC sues Roblox for allegedly misleading parents about child safety",
     "published": "2026-12-22T15:19:40+00:00",
     "summary": "The FTC filed a lawsuit with Pennsylvania and Utah on Monday against Roblox and its CEO, David Baszucki, for allegedly engaging in deceptive trade practices, deceiving parents about its safety features, and failing to protect kids' and teens' personal information, Reuters reports. The lawsuit says Roblox's advertised safety protections, like chat filters and COPPA compliance, […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Cheap stuff that doesn’t suck, take 4",
     "published": "2026-12-22T14:44:11+00:00",
     "summary": "We live in a world where there’s no shortage of inexpensive goods. Much of it is bad, but some of it isn’t. In fact, some of it is just fantastic. While we don’t deliberately seek out cheap stuff here at The Verge, it often finds us because of our various needs and hobbies. Enough time […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Hyrule comes to life in the first Legend of Zelda movie trailer",
     "published": "2026-12-22T14:09:36+00:00",
     "summary": "Nintendo is capping off The Legend of Zelda's 40th anniversary in a big way: Today, the company released the very first trailer for the upcoming live-action film. The trailer included sweeping looks at the realm of Hyrule and plenty of action, as well a number of familiar Zelda elements like the Triforce, Gorons, and the […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Google admits AI search is making ‘far fewer people’ visit websites",
     "published": "2026-12-22T13:27:18+00:00",
     "summary": "Google has acknowledged that AI search features are actively reducing traffic to the publishers and websites they're sourcing information from. In a now-deleted Google Cloud blog post, published on December 15th and spotted by Search Engine Roundtable, Google representatives Vinod Muralidhar and Mike Hansen said that \"far fewer people\" are clicking through to the sources […]"
    },
    {
     "ref": "the_verge#9",
     "title": "The Arc browser is dead. It’s also everywhere",
     "published": "2026-12-22T13:00:00+00:00",
     "summary": "There are two important things to understand about Arc, the web browser that is officially going out of service this week after more than five years in development. First, it was a beloved browser with a dedicated group of fans who cared deeply about the product and the folks at The Browser Company who made […]"
    }
   ]
  }
 ]
}
</input>