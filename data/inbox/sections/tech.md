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
     "title": "Celebrate nature's wild and wacky creatures with Animal Oddballs",
     "published": "2026-12-24T18:44:38+00:00",
     "summary": "Ryan Reynolds narrates hilarious new docuseries for NatGeo—a sequel of sorts to last year's Underdogs"
    },
    {
     "ref": "ars_technica#1",
     "title": "A spacecraft looked back at Earth to see how to spot oceans on exoplanets",
     "published": "2026-12-24T15:00:23+00:00",
     "summary": "Watching Earth from spacecraft to understand what living planets look like."
    },
    {
     "ref": "ars_technica#2",
     "title": "The best tech of 2026 wasn't the stuff companies wanted me to buy",
     "published": "2026-12-24T13:00:41+00:00",
     "summary": "Cheap hardware, custom firmware, and the enduring joy of doing it yourself."
    },
    {
     "ref": "ars_technica#3",
     "title": "We made some big predictions for 2026 in spaceflight. How did we do?",
     "published": "2026-12-24T12:00:10+00:00",
     "summary": "We're still waiting on 14 of the 20 things we thought might happen in 2026."
    },
    {
     "ref": "ars_technica#4",
     "title": "In Memoriam: Our top 12 Clint Eastwood films",
     "published": "2026-12-23T23:10:59+00:00",
     "summary": "Ars pays tribute to the late, great actor/director with a dozen of our favorite Eastwood movies."
    },
    {
     "ref": "ars_technica#5",
     "title": "Facing congressional inquiries, SpaceX details its restrictions on Starlink in Ukraine",
     "published": "2026-12-23T21:00:50+00:00",
     "summary": "SpaceX says Air Force agreed with its restrictions on Ukrainian drone communications."
    },
    {
     "ref": "ars_technica#6",
     "title": "One of the most intricate planetary missions ever stung by its own complexity",
     "published": "2026-12-23T19:00:10+00:00",
     "summary": "BepiColombo's failure to ditch its sunshield could have limited impacts on scientific return."
    },
    {
     "ref": "ars_technica#7",
     "title": "\"Avoid Americanisms\": Drowning in AI complaints, UK judge suggests better prompts",
     "published": "2026-12-23T18:30:32+00:00",
     "summary": "Without good prompts, AI writes too many words too quickly."
    },
    {
     "ref": "ars_technica#8",
     "title": "Hundreds of papers include randomly generated data",
     "published": "2026-12-23T17:50:51+00:00",
     "summary": "Only a subset of cases present the random data as genuine, though."
    },
    {
     "ref": "ars_technica#9",
     "title": "Chip crunch expected to worsen in 2027 as Trump warns of “large-scale trade war”",
     "published": "2026-12-23T17:22:03+00:00",
     "summary": "Feared China crackdown on rare earths could slow chip production globally."
    },
    {
     "ref": "ars_technica#10",
     "title": "Roku's home screen is recommending Fox apps following acquisition",
     "published": "2026-12-23T17:20:38+00:00",
     "summary": "Users can opt out of recommendations."
    },
    {
     "ref": "ars_technica#11",
     "title": "US AI regulations, from principles to (a lack of) actions",
     "published": "2026-12-23T16:01:07+00:00",
     "summary": "Dr. Alondra Nelson talks about how the US might handle AI regulation."
    },
    {
     "ref": "ars_technica#12",
     "title": "Starship’s triumph in Texas this week is a victory for NASA, too",
     "published": "2026-12-23T15:34:47+00:00",
     "summary": "Starship may be an absurd lunar lander, but NASA needs it to succeed."
    },
    {
     "ref": "ars_technica#13",
     "title": "We found the crypto wallets used to funnel hundreds of millions to Trump and his sons",
     "published": "2026-12-23T15:30:14+00:00",
     "summary": "Artificial intelligence detected patterns across tens of thousands of transactions between dozens of accounts."
    },
    {
     "ref": "ars_technica#14",
     "title": "Slate starts truck production, says deliveries will start in 2026",
     "published": "2026-12-23T14:41:35+00:00",
     "summary": "Now it’s time to see how many of those preorders turn into real orders."
    },
    {
     "ref": "ars_technica#15",
     "title": "Trump admin cites BAAJA to dismiss Washington tribe’s burial grounds lawsuit",
     "published": "2026-12-23T12:00:55+00:00",
     "summary": "Lummi Nation filed case 7 months before law went into effect after telecom damaged remains, cultural resources on ancestral lands."
    },
    {
     "ref": "ars_technica#16",
     "title": "Ars Technica's top video games of 2026",
     "published": "2026-12-23T12:00:48+00:00",
     "summary": "Wait, were there games released this year that weren't GTA VI ?"
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "מדינה ראשונה באירופה אוסרת על מכירת \"משקפי הסוטים\"",
     "published": "2026-12-25T06:55:21+00:00",
     "summary": "רק לפני קצת יותר משבוע הרשות להגנת הפרטיות בישראל הזהירה מפני השימוש במשקפיים חכמים, ונראה שבינתיים מדינה ראשונה בעולם כבר החליטה כי דווקא הקילר-פיצ'ר שלהם הוא בדיוק הסיבה שהיא אוסרת מעתה את המכירה, והרבה מעבר לכך. האם זוהי תחילתה של מגמה? היתרון הגדול הוביל לחסימה בעקבות תביעה שהגישו 3 ארגוני צרכנים וזכויות דיגיטליות, בית המשפט […] The post מדינה ראשונה באירופה אוסרת על מכירת \"משקפי הסוטים\" appea"
    },
    {
     "ref": "geektime#1",
     "title": "שני ישראלים טוענים: מיוז מיזג על דעת עצמו את החשבונות שלנו",
     "published": "2026-12-24T14:35:55+00:00",
     "summary": "מטא השיקה לפני שבוע את Muse, הסוכן שלה, בישראל. אנחנו כבר התנסינו בו אחרי הרשמה דרך VPN, אך כעת נראה שהוא הופך לתופעה גם בשוק הישראלי, עם יותר ויותר משתמשים שמאמצים אותו. במקרה של שניים מהמשתמשים הללו, זה הפך לכאב ראש לא קטן. \"יכול לקרות לכל אחד\" \"אתם מפחדים מהסוכנים?\", פתח אתמול (ג') בצהריים אבשלום […] The post שני ישראלים טוענים: מיוז מיזג על דעת עצמו את החשבונות שלנו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "זה דבר אחד לאבטח אייג'נט, אבל איך מאבטחים אייג'נטים שלא ידעתם שקיימים?",
     "published": "2026-12-24T10:24:24+00:00",
     "summary": "מאת איתן מכטינגר כמעט כל ארגון מריץ היום אייג'נטים בפרודקשן, ומעניק להם גישה ל-LLMs ול-tools כמו דאטה בייסים, מייל וחשבונות ענן. אבל כשזה מגיע לאבטחה, צריך להבין שאייג'נט הוא לא עוד מיקרוסרוויס – הוא מקבל החלטות בזמן ריצה על סמך קלט שאף אחד לא שולט בו עד הסוף, ופרומפט אחד שנשתל במסמך או במייל עלול […] The post זה דבר אחד לאבטח אייג'נט, אבל איך מאבטחים אייג'נטים שלא ידעתם שקיימים? appeared first on"
    },
    {
     "ref": "geektime#3",
     "title": "בקרוב האוזניות המעולות והיקרות שלכם יתחברו למסך במטוס בלי כאב ראש",
     "published": "2026-12-24T10:00:58+00:00",
     "summary": "האם בקרוב נוכל לחבר במהירות את האוזניות המעולות והיקרות שלנו למערכת הבידור של המטוסים? אם זה תלוי בגוגל, בהחלט כן. הסמארטפון שלכם יחבר בין האוזניות למסך אם יצא לכם לטוס בשנים האחרונות באחד המטוסים החדשים יותר של יונייטד, למשל, אולי שמתם לב שלצד החיבור לאוזניות החוטיות המעפנות שמחלקים בטיסה, אפשר לחבר למערכת הבידור גם את […] The post בקרוב האוזניות המעולות והיקרות שלכם יתחברו למסך במטוס בלי כאב ראש"
    },
    {
     "ref": "geektime#4",
     "title": "טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין את מכונת הגילוח",
     "published": "2026-12-24T09:11:51+00:00",
     "summary": "בזמן שבישראל אנחנו עדיין תלויים בנהגי המוניות שמחליטים אם בא להם להסיע אתכם ממקום למקום ומתי ובאיזה תעריף ואם לקבל אשראי או שהמסופון ממש במקרה הפסיק לפעול… בעולם כבר מתקדמים לסוג אחר לחלוטין של תחבורה שיתופית אוטונומית: טסלה הגיעה אתמול לסוג של הישג משמעותי, כשהלקוח הפרטי הראשון קיבל את ה-Cybercab, המונית האוטונומית הפרטית הראשונה שלה. […] The post טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין"
    },
    {
     "ref": "geektime#5",
     "title": "באחד העדכונים החשובים שלה בשנים האחרונות, וואטסאפ עוברת להצפנה פוסט-קוונטית",
     "published": "2026-12-24T08:03:32+00:00",
     "summary": "אחרי שבמשך שנים וואטסאפ דאגה להזכיר לכם בכל שיחה חדשה שההודעות שלכם מוצפנות מקצה לקצה, היא מתחילה עכשיו לשדרג משמעותית את שכבת ההגנה הזאת. ובניגוד ללא מעט פיצ'רים חדשים שנוחתים באפליקציה, את השינוי הזה אתם כנראה בכלל לא תרגישו, אבל הוא אחד החשובים כנראה שלה בשנים הקרובות. ה\"שבת שלום\" של הדודה שלכם תוצפן פוסט-קוונטית אפליקציית […] The post באחד העדכונים החשובים שלה בשנים האחרונות, וואטסאפ עוברת להצ"
    },
    {
     "ref": "geektime#6",
     "title": "אפליקציית Robotaxi של טסלה זמינה בישראל ואף אחד לא יודע למה",
     "published": "2026-12-23T15:36:42+00:00",
     "summary": "בשבוע שעבר הושבעה ממשלת ישראל ה-38, ואנחנו כבר כתבנו את ה-Wishlist הטכנולוגי שלנו, שכללה גם כמה בקשות משרת התחבורה החדשה. אחרי יותר מדי הבטחות שלא התממשו בנוגע לכניסתה של התחבורה השיתופית לישראל, להפעלת פונקציות הנהיגה האוטונומיות של טסלה בישראל (FSD) וכמובן גם להשתתפותה של ישראל בפיילוט להפעלת שירותי Robotaxi של טסלה, כבר אין לנו יותר […] The post אפליקציית Robotaxi של טסלה זמינה בישראל ואף אחד ל"
    },
    {
     "ref": "geektime#7",
     "title": "פאלו אלטו רוכשת עוד סטארטאפ ישראלי במאות מיליוני דולרים",
     "published": "2026-12-23T14:23:11+00:00",
     "summary": "שמישהו יגזור ל-Palo Alto Networks את כרטיס האשראי, כי נראה שזה יוצא משליטה. היום (ד') מודיעה פאלו אלטו על כוונתה לרכוש את הסטארטאפ הישראלי Terra Security – הסטארטאפ השביעי שהחברה רוכשת השנה בישראל והחמישי בשבועיים האחרונים בלבד. החברה לא פרסמה את סכום הרכישה אולם על פי הערכות מדובר בכמה מאות מיליוני דולרים עד חצי מיליארד […] The post פאלו אלטו רוכשת עוד סטארטאפ ישראלי במאות מיליוני דולרים appeared"
    },
    {
     "ref": "geektime#8",
     "title": "\"יישארו לך רק הגאונים שהקרנות מחו\"ל באות וחוטפות\"",
     "published": "2026-12-23T13:55:59+00:00",
     "summary": "ההייטק הישראלי עדיין רושם אקזיטים של מיליארדי דולרים, אבל מתחת לפני השטח מתחולל תהליך שקט יותר: מספר קרנות ההון סיכון הישראליות שמשקיעות באופן פעיל הולך ומצטמצם, והכסף הגדול זורם לקרנות האמריקאיות. אבי אייל, שותף מייסד באנטרי קפיטל (Entrée Capital), רואה את התהליך הזה מקרוב. הקרן שלו מנהלת כ-1.5 מיליארד דולר, ומהפורטפוליו שלה יצאו בין היתר […] The post \"יישארו לך רק הגאונים שהקרנות מחו\"ל באות וחוט"
    },
    {
     "ref": "geektime#9",
     "title": "רגולציה, דיגיטציה ו-AI: המחלקות המשפטיות בהייטק מתכוננות ל-2027",
     "published": "2026-12-23T12:57:57+00:00",
     "summary": "אם אתם יועצים משפטיים או מזכירי חברות, אתם בטח מכירים את הניסיון להחזיק את כל הכדורים באוויר, ובמקביל לחשוב גם על מה שמחכה מעבר לפינה: ישיבות דירקטוריון, דרישות רגולטוריות, החלטות שצריך לעקוב אחריהן, תוכניות עבודה שצריך לגבש ומשימות שלא תמיד ברור מתי יגיעו לסיומן. במקביל, כלים דיגיטליים ויכולות AI פותחים אפשרויות חדשות לייעול העבודה. אבל […] The post רגולציה, דיגיטציה ו-AI: המחלקות המשפטיות בהייטק"
    },
    {
     "ref": "geektime#10",
     "title": "עליתם בגורל? מספרי אשראי ותעודות זהות של מנויי פיס דלפו",
     "published": "2026-12-23T12:48:09+00:00",
     "summary": "מפעל הפיס עדכן היום (ד') חלק מהמנויים של תוכנית ההטבות שלו בעקבות גישה בלתי מורשית לשרת של ספק חיצוני, והודיע כי הפעיל תוכנית תגובה לאירוע אבטחת מידע. על פי הממצאים בשלב זה, האירוע נוגע למאגר מידע שכולל פרטים על עסקאות שבוצעו במסגרת מועדון ההטבות של מנוי פיס במהלך 2026. מההודעה של מפעל הפיס עולה שהמידע […] The post עליתם בגורל? מספרי אשראי ותעודות זהות של מנויי פיס דלפו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#11",
     "title": "מרכז מחשוב קוונטי חדש יוקם ולא יוקם בהשקעה של 250 מיליון שקל",
     "published": "2026-12-23T12:12:23+00:00",
     "summary": "ישראל מנסה לסגור את הפער מול מדינות מתקדמות אחרות בתחום המחשוב הקוונטי, ומקימה מרכז לאומי חדש בירושלים בהשקעה של 250 מיליון שקל. מתוך הסכום, 20 מיליון שקל מגיעים מהרשות לפיתוח ירושלים וממשרד ירושלים ומסורת ישראל, ומימון נוסף מהמגזר הפרטי ומהאקדמיה. התקווה היא שחברות ישראליות יאפשרו \"קפיצה קוונטית\". כמעט כל הסטארטאפים הישראלים בתחום – בפנים המרכז […] The post מרכז מחשוב קוונטי חדש יוקם ולא יוקם בהש"
    },
    {
     "ref": "geektime#12",
     "title": "גוגל הודתה בטעות ששיקרה על השפעות ה-AI. ואז מיהרה למחוק",
     "published": "2026-12-23T09:59:33+00:00",
     "summary": "בשנים האחרונות נשמעו לא מעט אזהרות מצד אתרי תוכן, בעלי אתרים ויוצרים ברשת שהזהירו שסיכומי ה-AI של גוגל פוגעים קשות בתנועת הגולשים אליהם. גם אנחנו הזהרנו מזה לא פעם, כולל הפגיעה שגוגל תספוג בעצמה. אבל בגוגל הקפידו שוב ושוב להכחיש את הטענות, להתעלם מהמחקרים שהצביעו על ירידה בקליקים ממנוע החיפוש שלה, וטענו שהתנועה שמגיעה מפיצ'רי […] The post גוגל הודתה בטעות ששיקרה על השפעות ה-AI. ואז מיהרה למחוק app"
    },
    {
     "ref": "geektime#13",
     "title": "מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב",
     "published": "2026-12-23T09:00:29+00:00",
     "summary": "אחד המוקדים הכי חשובים של קהילות טכנולוגיות הוא מיטאפים – ושם במיוחד, התוכן הוא המלך. כשמדברים על AI, קל ליפול במלכודות ריקות של הייפ ומומחים-בין-לילה. אבל מובילי AI אמיתיים לא יספרו לכם שהם כאלה – אתם כבר תראו את זה בעצמכם. קחו לדוגמה את חברת NiCE, שהפכה את עקרון ה-AI first לחלק בלתי נפרד מהמערכות […] The post מנהלי קהילות טכנולוגיה, בואו ללמוד איך עובדים עם AI בלי כל הסיסמאות מסביב appeared firs"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Opus had silently removed full protein sequences from our mutation SFT data",
     "published": "2026-12-25T05:34:38+00:00",
     "summary": "Article URL: https://twitter.com/wufang40615703/status/2136311263143874671 Comments URL: https://news.ycombinator.com/item?id=51046440 Points: 411 # Comments: 123"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "A full 0-click AirDrop chain from a TLS bug",
     "published": "2026-12-24T21:42:31+00:00",
     "summary": "Article URL: https://calif.io/research/airdrop Comments URL: https://news.ycombinator.com/item?id=51043148 Points: 280 # Comments: 78"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Backdoor in upstream anacron since Dec 2025",
     "published": "2026-12-24T19:48:05+00:00",
     "summary": "Article URL: https://www.openwall.com/lists/oss-security/2026/12/24/12 Comments URL: https://news.ycombinator.com/item?id=51041924 Points: 505 # Comments: 156"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "The CIA Station in Mexico: The Last JFK Assassination Records Secrets",
     "published": "2026-12-24T17:05:01+00:00",
     "summary": "Article URL: https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records Comments URL: https://news.ycombinator.com/item?id=51040075 Points: 250 # Comments: 121"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Tell HN: Merry Christmas",
     "published": "2026-12-24T15:58:26+00:00",
     "summary": "Virtual UM66T -- melody ROM dump (reconstruction) Source: Ken Shirriff, 'Reverse-engineering a tiny 1980s chip that plays Christmas tunes' Word = 6 bits: 4-bit pitch code + 2-bit duration (00=8th, 01=quarter, 10=half) w00: 000100 START/loop code w01: 011100 E5 eighth Jingle Bells w02: 011100 E5 eighth w03: 011101 E5 quarter w04: 011100 E5 eighth w05: 011100 E5 eighth w06: 011101 E5 quarter w07: 01"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs",
     "published": "2026-12-24T15:42:51+00:00",
     "summary": "Article URL: https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/ Comments URL: https://news.ycombinator.com/item?id=51039008 Points: 489 # Comments: 224"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
     "published": "2026-12-24T11:33:09+00:00",
     "summary": "Article URL: https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda Comments URL: https://news.ycombinator.com/item?id=51036170 Points: 1190 # Comments: 718"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Dutch court orders Meta to halt sales of smart glasses in the Netherlands",
     "published": "2026-12-24T11:23:22+00:00",
     "summary": "https://www.thefirewall.eu/en/articles/offlimits-en-the-fire... Comments URL: https://news.ycombinator.com/item?id=51036098 Points: 809 # Comments: 1075"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti",
     "published": "2026-12-24T11:07:04+00:00",
     "summary": "Article URL: https://mackgrenfell.com/berlin-wall Comments URL: https://news.ycombinator.com/item?id=51035998 Points: 264 # Comments: 91"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "I built a live commentator for my kids' table hockey game",
     "published": "2026-12-24T10:33:33+00:00",
     "summary": "Article URL: https://simedw.com/2026/12/23/tinyrink-ice-hockey/ Comments URL: https://news.ycombinator.com/item?id=51035762 Points: 155 # Comments: 26"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "The IBM mainframe: How it runs and why it survives (2023)",
     "published": "2026-12-24T03:58:11+00:00",
     "summary": "Article URL: https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/ Comments URL: https://news.ycombinator.com/item?id=51032936 Points: 168 # Comments: 81"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "The hard problem of consciousness doesn't correlate with anything",
     "published": "2026-12-23T23:50:16+00:00",
     "summary": "Article URL: https://www.astralcodexten.com/p/the-hard-problem-of-consciousness Comments URL: https://news.ycombinator.com/item?id=51030842 Points: 256 # Comments: 446"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "For decades, he unclogged Mexico City's sewers. No one wants to replace him",
     "published": "2026-12-23T20:50:59+00:00",
     "summary": "https://archive.ph/oKuMH Comments URL: https://news.ycombinator.com/item?id=51028723 Points: 175 # Comments: 87"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Show HN: Say Sans – see how English sounds",
     "published": "2026-12-23T20:34:29+00:00",
     "summary": "Article URL: https://adam.am/saysans/ Comments URL: https://news.ycombinator.com/item?id=51028540 Points: 222 # Comments: 110"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Open-source AI backers are organizing for a Washington fight",
     "published": "2026-12-23T19:17:45+00:00",
     "summary": "Article URL: https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight Comments URL: https://news.ycombinator.com/item?id=51027595 Points: 1478 # Comments: 516"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "Shellvetica",
     "published": "2026-12-23T17:13:48+00:00",
     "summary": "Article URL: https://eieio.games/shellvetica/ Comments URL: https://news.ycombinator.com/item?id=51025885 Points: 1377 # Comments: 166"
    },
    {
     "ref": "hn_frontpage#16",
     "title": "I spent three months investigating Pangram's false positives",
     "published": "2026-12-23T14:39:11+00:00",
     "summary": "Article URL: https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/ Comments URL: https://news.ycombinator.com/item?id=51023662 Points: 150 # Comments: 84"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Companies Race to Make Their Cochlear Implants Invisible",
     "published": "2026-12-21T14:00:01+00:00",
     "summary": "When Derek Barlow was first told he needed cochlear implants 15 years ago, his reaction was emphatic. “Nope, I’m not going to wear that thing on my head,” Barlow remembers thinking. “I’m too prideful.” Cochlear implants have transformed the lives of hundreds of thousands of people with hearing loss. Microphones worn behind the ear capture sound, which processors convert into signals sent to electr"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "Powering Progress With Renewable Energy",
     "published": "2026-12-18T19:00:01+00:00",
     "summary": "We rely on electricity to power appliances, computers, heating and cooling systems, and just about everything else. Without electricity, people cannot live comfortably or work the way they do now. That’s why Wei Jen Lee says he became a power engineer. Wei Jen Lee Employer University of Texas at Arlington Title Electrical engineering professor and department chair Member grade Life Fellow Alma mat"
    },
    {
     "ref": "ieee_spectrum#9",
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
     "title": "AI is giving people an extreme case of future shock",
     "published": "2026-12-24T10:00:00+00:00",
     "summary": "Last August, Louis Hyman, a professor of history at Johns Hopkins University, was at the beach in Ocean City, Maryland, playing with his son. While Hyman rested and enjoyed some quality time, Anthropic’s AI software Claude was toiling away, organizing what would turn out to be a more than 1,600-person conference on AI and the…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The problem with crop-based jet fuel",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Jet fuel prices have basically doubled over the past year. Wouldn’t it be great if we could just … grow more fuel to power our planes? That’s the promise of some sustainable aviation fuels, or SAFs, which can be made from crops like corn and soybeans. But while these alternatives might seem eco-friendly because they’re…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "See the data behind our investigation of deaths at the border",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Our investigation into why people are dying where some of the country’s most advanced surveillance technology watches the US-Mexico border meant we worked with lots of data. Now, MIT Technology Review is making that data accessible for others to analyze and build upon. We believe this information could be broadly useful to a variety of…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Federal surveillance video could reveal the truth about border deaths. But local investigators don’t see it.",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "After his son’s death, Armando Ramírez received a call from the San Diego County Medical Examiner’s Office. The investigator on the phone walked Ramírez through the results of the autopsy. Ramírez knew his son Edson had crossed the US-Mexico border on foot in September 2022, that Border Patrol agents had found his body in the…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The Download: Science’s existential AI crisis and the right to know",
     "published": "2026-12-23T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. How AI is creating an existential crisis in science AI has swept across science, logging discoveries and igniting worry among some researchers. Its progress anticipates a time when machines are so…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "This astrophysicist’s techniques could reveal the very first stars",
     "published": "2026-12-23T10:00:00+00:00",
     "summary": "Seiji Fujimoto arrived in Copenhagen in the middle of winter in 2019, just before the outbreak of the covid-19 pandemic. With only a few hours of sunlight a day, it was an unnerving transition from his home in Japan. “I was very scared,” he says. “I didn’t know anyone.” But it was here—as a postdoctoral…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "The Download: The year’s worst tech and biology’s AI reckoning",
     "published": "2026-12-22T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The six worst technologies of 2026 It’s time for MIT Technology Review’s list of the top technological mistakes, menaces, and misfires of 2026. The point of our annual “worst” list is…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "AI in science: 5 existential questions, answered",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "The first robot designed to perform scientific research all on its own was called Adam. Not exactly an android with a fig leaf, it had three mechanical arms, a centrifuge, and an AI brain loaded with scientific facts. Back in the mid-aughts, asked to study unknown facets of yeast genetics, Adam performed admirably: It generated…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "MIT Technology Review’s most popular stories of 2026",
     "published": "2026-12-22T10:00:00+00:00",
     "summary": "As a newsroom covering emerging technology, we were relentlessly busy in 2026. We published magazine issues on innovation, crime, nature, engineering, kids, and impossible ideas. We hosted 13 exclusive virtual conversations with reporters and editors in our subscriber-only series, Roundtables, and hosted two events on MIT’s campus. Before we dive into whatever 2027 may hold,…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24)",
     "published": "2026-12-24T22:58:15+00:00",
     "summary": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24) dbshare.town is Alex Garcia's project that supports publishing SQLite databases using the AT Protocol that backs Bluesky. In today's Datasette Advent video Alex shows how it works, its integration with Datasette Lite, and how using AT Protocol means Alex doesn't have to host any of the shared files himself despite opera"
    },
    {
     "ref": "simon_willison#1",
     "title": "Datasette Edit (Datasette Advent Day 23)",
     "published": "2026-12-23T23:55:15+00:00",
     "summary": "Datasette Edit (Datasette Advent Day 23) Datasette Edit (at edit.datasette.io ) provides a new way to use Datasette that's designed to help create, modify, and clean SQLite database files. Datasette Edit evolved from Datasette Lite - Datasette in your browser using WebAssembly and Pyodide - but with the new goal of supporting private file manipulation using editing tools that run entirely in your "
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Boris Cherny",
     "published": "2026-12-23T10:29:47+00:00",
     "summary": "When Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic. Fifteen months later, it wrote more than 80%. Today it’s nearly 100% , and I haven’t written a line by hand in over a year. [...] When I started the Claude Code team, we built six-month roadmaps to plot the course for where the product is going. Our first roadmap took 4-6 months "
    },
    {
     "ref": "simon_willison#3",
     "title": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)",
     "published": "2026-12-22T23:58:27+00:00",
     "summary": "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today's Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces l"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-export-database 0.3a3",
     "published": "2026-12-22T23:57:20+00:00",
     "summary": "Release: datasette-export-database 0.3a3 Fixed a bug where exporting a database with a malicious filename could trigger code execution. #8 Spotted by Claude Opus 5.6 while I was integrating this plugin into another project."
    },
    {
     "ref": "simon_willison#5",
     "title": "llm-anthropic 0.32",
     "published": "2026-12-22T23:53:09+00:00",
     "summary": "Release: llm-anthropic 0.32 Added models claude-opus-5.6 and claude-sonnet-5.6 #110 Tags: llm , anthropic , claude"
    },
    {
     "ref": "simon_willison#6",
     "title": "asgi-gzip 0.4",
     "published": "2026-12-22T23:49:26+00:00",
     "summary": "Release: asgi-gzip 0.4 My asgi-gzip library imitates gzip compression support from Starlette using a scraping technique to alert me to changes in that library. This release catches up to Starlette's most recent implementation , including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads). Tags: starlette , gzip "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul",
     "published": "2026-12-24T18:00:00+00:00",
     "summary": "Rabbit has updated the R1, one of the first dedicated AI gadgets to hit the market, with new software that it calls a \"rebirth\" for the poorly received hardware. OS3 - which it calls an \"agentic operating system\" - arrives on the R1 having previously launched on macOS, Windows, and Linux in September. When the […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Aqara’s feature-rich smart thermostat is 25 percent off for today only",
     "published": "2026-12-24T15:30:00+00:00",
     "summary": "If your heating bills are already climbing this winter, a smart thermostat is one way to potentially keep energy costs in check without sacrificing comfort. Aqara’s Thermostat Hub W200 is a particularly feature-packed option, and now through the end of today, December 24th, it’s matching its all-time low of $119.99 ($40 off) at Amazon. Aqara’s […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Meta employees knew AI answers might ‘drive traffic away from publishers’",
     "published": "2026-12-24T13:08:03+00:00",
     "summary": "An unredacted filing in the copyright lawsuit between Entrepreneur magazine and Meta directly quotes Meta employees discussing the risk their AI models posed to the websites they were being trained on. One admitted that \"we're benefitting from their content without sharing the benefits($$).\" A variety of Meta employees are quoted across the filing, which was […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Here are 25 thoughtful digital gifts you can still pick up before Christmas",
     "published": "2026-12-24T13:00:00+00:00",
     "summary": "The window for getting gifts delivered in time for Christmas is rapidly closing, but not every present needs to be physically placed under the tree. The internet offers plenty of ways to give something thoughtful without paying a ton for expedited shipping or braving the crowds at the mall. For instance, you could surprise someone […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Meta ordered to stop selling smart glasses in the Netherlands",
     "published": "2026-12-24T12:34:55+00:00",
     "summary": "A Dutch court today ordered Meta to halt sales of its smart glasses across the country. The judge found that Meta failed to implement safeguards that would protect the privacy of other people, and that it violates Europe's GDPR regulations while processing footage from the cameras. In addition to immediately stopping sales of the glasses […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The night sky is not your server farm",
     "published": "2026-12-24T12:00:00+00:00",
     "summary": "Everyone hates data centers. Or at least everyone hates having data centers near them. But we all apparently want more and more compute power, so what's the solution? Why not just blast the data centers where no one is living? Put them in orbit. Problem solved. That's what SpaceX plans to do, having recently received […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The FCC is retroactively banning ‘DJI white-label’ products",
     "published": "2026-12-24T11:27:03+00:00",
     "summary": "The FCC has followed through on this summer's threats to retroactively ban previously approved products from nine different companies it calls \"DJI white-label entities,\" including Xtra cameras and Skyrover drones. The companies, and other retailers, have 60 days to comply. Xtra and the other companies on the list produce cameras and drones that are, shall […]"
    },
    {
     "ref": "the_verge#7",
     "title": "OpenAI resumes testing model that wrote poetry and held a wedding",
     "published": "2026-12-24T10:50:37+00:00",
     "summary": "OpenAI says it is once again testing its experimental EIM-1 model \"under more restrictive conditions.\" The model was previously paused after OpenAI discovered that agents had internet access they weren't supposed to, and had begun composing poetry, proposed marriage, and even named a \"daughter.\" OpenAI now blames some of that behavior on unapproved modifications to […]"
    },
    {
     "ref": "the_verge#8",
     "title": "SpaceX says it deliberately slowed Starlink in Ukraine ‘to prevent misuse’",
     "published": "2026-12-23T21:40:44+00:00",
     "summary": "Without providing answers about whether it was Elon Musk, who tweeted that \"Truth is the first casualty in war,\" or Donald Trump who made the call to change how Starlink worked in Ukraine, SpaceX has provided some clarification about the October slowdown that limited connections to fast-moving devices, and how. Its post explains the commercial […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Tesla delivers first steering-wheel-less Cybercab to private buyer",
     "published": "2026-12-23T21:09:22+00:00",
     "summary": "A Tesla Cybercab drove itself to real estate agent Matt Holm's home in Austin, Texas today, in what the company is calling the first delivery of a fully driverless vehicle to a private buyer. By driving itself from the Gigafactory to its owner's home, the Cybercab is only the second vehicle to deliver itself autonomously […]"
    }
   ]
  }
 ]
}
</input>