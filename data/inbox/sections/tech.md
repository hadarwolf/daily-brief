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
     "title": "California to chatbot-weary customers: Starting in 2027, you can demand a human agent",
     "published": "2026-12-04T22:52:03+00:00",
     "summary": "Large companies must offer a real person within 15 minutes or schedule a call."
    },
    {
     "ref": "ars_technica#1",
     "title": "Canadian moron enrages LA Fire Department, gets nabbed by ICE after social media stunt",
     "published": "2026-12-04T22:14:15+00:00",
     "summary": "LA used 100+ people and 2 helicopters in search for man."
    },
    {
     "ref": "ars_technica#2",
     "title": "“Unbelievable”: Jensen Huang’s biggest stumbles at the Senate hearing",
     "published": "2026-12-04T21:12:07+00:00",
     "summary": "Jensen Huang wants to believe Nvidia did nothing wrong."
    },
    {
     "ref": "ars_technica#3",
     "title": "Robo-soldier startup imploding after co-founder firing, missed payrolls",
     "published": "2026-12-04T20:37:49+00:00",
     "summary": "Co-founder’s lawsuit accuses Foundation’s CEO of being a “serial fraudster.”"
    },
    {
     "ref": "ars_technica#4",
     "title": "Chrome will stop trusting popular HTTPS certificates in March",
     "published": "2026-12-04T20:09:20+00:00",
     "summary": "Google is suddenly hitting the gas on post-quantum HTTPS."
    },
    {
     "ref": "ars_technica#5",
     "title": "Ars Live: How to make sure AI benefits society",
     "published": "2026-12-04T19:48:39+00:00",
     "summary": "Join us for a talk with Alondra Nelson, who helped develop an AI Bill of Rights."
    },
    {
     "ref": "ars_technica#6",
     "title": "Trump bafflingly wants MMR vaccine split; FDA is bafflingly pursuing it: Report",
     "published": "2026-12-04T19:39:23+00:00",
     "summary": "The idea of splitting the MMR into separate shots is based on anti-vaccine misinformation."
    },
    {
     "ref": "ars_technica#7",
     "title": "The European Space Agency is seeking its own human spaceflight program",
     "published": "2026-12-04T18:27:06+00:00",
     "summary": "\"There's a huge uncertainty for Europe if we want to continue exploring space with humans.\""
    },
    {
     "ref": "ars_technica#8",
     "title": "Robot dogs and drones win DARPA's disaster triage challenge",
     "published": "2026-12-04T17:37:42+00:00",
     "summary": "How a university team mixed people and tech to decide who needs treatment fast."
    },
    {
     "ref": "ars_technica#9",
     "title": "Research roundup: 6 cool science stories we almost missed",
     "published": "2026-12-04T17:10:18+00:00",
     "summary": "Plus: a bull and a donkey find forbidden love, Iron Age king was really a queen, and more."
    },
    {
     "ref": "ars_technica#10",
     "title": "Rocket Report: Iran phones a friend for ICBMs; Amazon shores up launch capacity",
     "published": "2026-12-04T16:16:49+00:00",
     "summary": "Northrop Grumman continues relying on SpaceX to launch its Cygnus cargo ship to the ISS."
    },
    {
     "ref": "ars_technica#11",
     "title": "An unprecedented El Niño is making a bad climate situation worse",
     "published": "2026-12-04T14:59:01+00:00",
     "summary": "The weather pattern could push nearly 50 million more people into food insecurity."
    },
    {
     "ref": "ars_technica#12",
     "title": "Win hardware, collectibles, and more in the 2026 Ars Technica Charity Drive",
     "published": "2026-12-04T12:00:10+00:00",
     "summary": "Help yourself to prizes by helping us raise money for good causes."
    },
    {
     "ref": "ars_technica#13",
     "title": "The NSA's six steps to prepare for post-quantum cryptography",
     "published": "2026-12-03T22:46:16+00:00",
     "summary": "Preparing for quantum-safe encryption means securing today's systems."
    },
    {
     "ref": "ars_technica#14",
     "title": "Man dies after eating cheesesteak, deepening mystery of tick-linked allergy",
     "published": "2026-12-03T22:27:30+00:00",
     "summary": "Researchers still don't know why tick bites sometimes spark deadly allergic reactions."
    },
    {
     "ref": "ars_technica#15",
     "title": "Amazon tightens safety rules after AI toys teach kids about knives and sex",
     "published": "2026-12-03T21:38:30+00:00",
     "summary": "Chatbot-powered toys need \"pre-approval,\" content filtering before being sold."
    },
    {
     "ref": "ars_technica#16",
     "title": "Two intact royal tombs discovered in Guatemalan jungle",
     "published": "2026-12-03T20:35:00+00:00",
     "summary": "The find could help resolve a longstanding debate about a crucial period in Maya history."
    },
    {
     "ref": "ars_technica#17",
     "title": "The Apollo 11 memorabilia hiding in Rocky for 50 years",
     "published": "2026-12-03T20:22:32+00:00",
     "summary": "Happy Rocky Day!"
    },
    {
     "ref": "ars_technica#18",
     "title": "Google gives Googlebook OS some much-needed attention in big December update",
     "published": "2026-12-03T20:01:42+00:00",
     "summary": "Google is addressing several notable pain points in its new laptop OS."
    },
    {
     "ref": "ars_technica#19",
     "title": "Ukraine’s robot missions and Russian war casualties both reach record highs",
     "published": "2026-12-03T19:50:34+00:00",
     "summary": "Ukraine quadruples-down on robots as Russia commits more human soldiers."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "ישראל רוצה להגיע לחלל, אבל הרגולציה תשאיר אותה על הקרקע",
     "published": "2026-12-04T15:06:32+00:00",
     "summary": "ישראל, מעצמת טכנולוגיה עולמית, היא אחת המדינות המפותחות היחידות שאין בהן חוק ייעודי לפעילות בחלל. תזכיר חוק החלל החיצון, התשפ\"ז-2027, שפרסם בשבוע שעבר משרד החדשנות, המדע והטכנולוגיה, אמור לשנות זאת. הכיוון המסתמן נכון, אבל כמה מההוראות בנוסח המוצע עלולות להשיג את התוצאה ההפוכה ולהכביד דווקא על התעשייה שהחוק נועד לשרת. העיקרון פשוט: כל \"פעילות חלל\" […] The post ישראל רוצה להגיע לחלל, אבל הרגולציה ת"
    },
    {
     "ref": "geektime#1",
     "title": "דמי חנוכה: הסטארטאפ Covenant גייס 500 מיליון דולר ושווה 4 מיליארד דולר",
     "published": "2026-12-04T14:30:35+00:00",
     "summary": "סטארטאפ הדיפנס-טק הישראלי Covenant נחשף רק בחודש ספטמבר האחרון עם גיוסים של רבע מיליארד דולר. עכשיו, הוא מודיע על השלמת סבב גיוס עצום בהיקף של 500 מיליון דולר. מערכות נשק במחיר נמוך המוצר המרכזי של החברה הוא Anthem, מערכת נשק לטווח ארוך שמסוגלת לשאת חימוש כבד. הרעיון של Covenant הוא לייצר את המערכת באלפי יחידות […] The post דמי חנוכה: הסטארטאפ Covenant גייס 500 מיליון דולר ושווה 4 מיליארד דולר app"
    },
    {
     "ref": "geektime#2",
     "title": "השימוע הסוער של ג'נסן הואנג בסנאט, והמחמאות שלו לישראל",
     "published": "2026-12-04T13:22:35+00:00",
     "summary": "אחרי שהתפטר והוחזר לתפקידו בעקבות התערבות הנשיא דונלד טראמפ, מנכ\"ל אנבידיה ג'נסן הואנג התייצב בפני ועדת הבנקאות של הסנאט בנושא הברחת שבבי AI לסין. הואנג הודה לראשונה כי מחשבים עם שבבים של החברה כנראה מוברחים לסין איפשהו בשרשרת האספקה אצל לקוחות של לקוחות של לקוחות, והוסיף כי \"קשה לנו לעקוב\" אחרי השבבים לאחר ההתקנה. עם […] The post השימוע הסוער של ג'נסן הואנג בסנאט, והמחמאות שלו לישראל appeared fir"
    },
    {
     "ref": "geektime#3",
     "title": "אנחנו לא יודעים למה, אבל מישהו הופך את הטראקפד של המקבוק שלכם לרמקול",
     "published": "2026-12-04T12:47:39+00:00",
     "summary": "הרמקולים של המקבוק של קודי קולייר מושתקים. ובכל זאת, בסרטון שהעלה ל-X שומעים את המחשב מדבר, מנגן מנגינה ואפילו עושה ראפ. אז איך הוא עושה את זה? כשקליק הופך לקול כשאתם לוחצים על משטח המגע במקבוק שלכם, חיישני לחץ מזהים את הלחיצה ומנוע קטן מרעיד לרגע את הזכוכית עם מה שמכונה פידבק הפטי. זה מה […] The post אנחנו לא יודעים למה, אבל מישהו הופך את הטראקפד של המקבוק שלכם לרמקול appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "\"אל תהיו 'פרוקסי אנושי' שרק לוחץ אישור לסוכן\"",
     "published": "2026-12-04T09:14:42+00:00",
     "summary": "אם אתם מפתחים ומסתובבים מדי פעם ביוטיוב או בטוויץ', יש סיכוי לא רע שנתקלתם בדארקו מסארוש. היום הוא אמנם אחד האנשים שהכי מזוהים עם קהילת המפתחים של AWS, אבל המסלול שעשה הוא רחוק מלהיות שגרתי: הוא התחיל בכלל כמנהל רשתות במזרח אירופה, הצטרף ל-AWS לפני כעשור בתמיכה הטכנית בדבלין (\"להרים את הטלפון כשמפתחים תקועים\" כמו […] The post \"אל תהיו 'פרוקסי אנושי' שרק לוחץ אישור לסוכן\" appeared first on גיקטיים "
    },
    {
     "ref": "geektime#5",
     "title": "חנות המשחקים Steam ביטלה אירוע מרכזי אחרי שהוצפה במשחקי AI Slop",
     "published": "2026-12-04T07:46:50+00:00",
     "summary": "עבור מפתחי אינדי, Steam Next Fest הוא הזדמנות לשים דמו חינמי מול שחקנים, לקבל פידבק ולהיכנס ל-Wishlist שלהם עוד לפני ההשקה. אבל מי מהם שתכננו להיכנס לאירוע שתוכנן להתקיים בעוד כחודשיים יצטרכו לחכות, כי כל \"מפתח AI\" שהחליט ליצור משחק עם קלוד חנק את Steam. לא עומדים בעומס Valve, חברת האם של Steam, הודיעה שהיא […] The post חנות המשחקים Steam ביטלה אירוע מרכזי אחרי שהוצפה במשחקי AI Slop appeared first"
    },
    {
     "ref": "geektime#6",
     "title": "אקזיט: Zenity הישראלית נמכרת בכ-900 מיליון דולר",
     "published": "2026-12-04T00:17:25+00:00",
     "summary": "ענקית הסייבר האמריקאית F5 הודיעה היום (ו') שתרכוש את הסטארטאפ הישראלי Zenity ב-700 מיליון דולר לפני התאמות שוטפות וסגירת חובות ומזומנים. בעברית מדוברת, זה אומר שבנוסף לתג המחיר הזה, F5 תוסיף מענקי מניות כדי להשאיר את היזמים וחלק מהעובדים של Zenity אצלה. בנוסף, על פי ההערכות, כ-100 מיליון דולר שנשארו בקופה של זניטי מהגיוס הקודם, […] The post אקזיט: Zenity הישראלית נמכרת בכ-900 מיליון דולר appeared "
    },
    {
     "ref": "geektime#7",
     "title": "גופייה, זיקוקים ושיר על VPN: הכרזה כמו זו של מנכ\"ל טלגרם עוד לא ראיתם",
     "published": "2026-12-03T17:02:20+00:00",
     "summary": "אנחנו נשבעים שלא יצרנו את התמונה הזאת ב-AI. ככה באמת עלה פבל דורוב לבמה אתמול (ד') בכנס בלוקצ'יין שנערך בדובאי, בכניסה שנראתה כמו יותר כמו זו של קרב ב-WWE מאשר לכנס בלוקצ'יין. אבל אם נזיז הצידה את הצורה שבה דורוב החליט להציג אתם, על הבמה הוא הכריז על כמה שדרוגים מעניינים לטלגרם. כל הערוצים בפיד […] The post גופייה, זיקוקים ושיר על VPN: הכרזה כמו זו של מנכ\"ל טלגרם עוד לא ראיתם appeared first on גיק"
    },
    {
     "ref": "geektime#8",
     "title": "500 קורות חיים ב-3 ימים: למה תחום הגיוס בהייטק שבור?",
     "published": "2026-12-03T15:55:41+00:00",
     "summary": "כולנו מכירים מחפשי עבודה, מגייס או מגייסת ואולי אפילו חיפשתם בעצמכם עבודה לאחרונה. וגם אם לא, קראתם על זה איפשהו. תמיד שומעים את אותם הדברים, כמו: \"הגשתי מועמדות ולא חזרו אליי\", \"מועמדים עושים טעויות בריאיון\", \"עשיתם ככה? זה לא טוב\", וגם \"אם לא עשיתם ככה, זה גם לא טוב\". אז מה נכון? ואיך זה יכול […] The post 500 קורות חיים ב-3 ימים: למה תחום הגיוס בהייטק שבור? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#9",
     "title": "ענקית הדיפנס-טק Anduril פותחת משרדים בישראל",
     "published": "2026-12-03T14:57:18+00:00",
     "summary": "זה זמן מה שישנם דיווחים על כך שחברת הדיפנס-טק האמריקאית Anduril, שהוקמה על ידי ילד הפלא פאלמר לאקי (שהקים ומכר את Oculus למטא), רוצה נוכחות ישראלית. בעבר אף דווח כי לאקי נפגש עם ראש הממשלה נתניהו בצעד שנראה כמו שלב משמעותי לקראת הקמת נוכחות באזור. היום (ה') כבר קיבלנו לכך אישור רשמי. להכות שורשים בישראל […] The post ענקית הדיפנס-טק Anduril פותחת משרדים בישראל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#10",
     "title": "הגדיל בשקל תשעים: אסף רפפורט ומייסדי Wiz רכשו את מקדונלדס ישראל",
     "published": "2026-12-03T14:19:53+00:00",
     "summary": "מסע השופינג של אסף רפפורט ממשיך. אחרי שרכש בעשרות מיליוני שקלים את השליטה ב\"ישראל בידור\" ורכש את השליטה בערוץ רשת 13, עכשיו רפפורט מגדיל בשקל תשעים וביחד עם קבוצת המשקיעים שלו, הופך לבעלים החדש של רשת מקדונלדס, וזאת לאחר שהעסקה נחתמה באופן סופי ביממה האחרונה. מייסדי Wiz נכנסים לתחום הצ'יפס קבוצת הרכישה של רפפורט כוללת […] The post הגדיל בשקל תשעים: אסף רפפורט ומייסדי Wiz רכשו את מקדונלדס ישראל app"
    },
    {
     "ref": "geektime#11",
     "title": "סטארטאפ ישראלי משתמש בלייזרים כדי לייצר חשמל מהאדמה",
     "published": "2026-12-03T11:00:08+00:00",
     "summary": "הצורך במקור חשמל נקי הוא עדיין חלק משמעותי מחיינו, והכרחי עבור כדור הארץ. סטארטאפ ישראלי חושב שבניגוד למי שמחפשים חשמל נקי מהשמש (כלומר, סולארי), הם רוצים לאפשר את השימוש במקור החשמל הנקי הגדול בעולם – שנמצא דווקא מתחת לרגליים שלנו. להוזיל עלויות פי 20 הסטארטאפ הישראלי TerraWave מפתח מערכת קידוח בלייזר שרוצה להפוך את השימוש […] The post סטארטאפ ישראלי משתמש בלייזרים כדי לייצר חשמל מהאדמה appeared "
    },
    {
     "ref": "geektime#12",
     "title": "גוגל השיקה בישראל את סוכן ה-AI שלה, ועכשיו הוא חינמי",
     "published": "2026-12-03T08:33:49+00:00",
     "summary": "לפני כשבועיים גוגל הכריזה על מהלך מעניין מאוד, שהולך חזק על הראש של כל הסוכנים האישיים שכבר קיימים בשוק כמו אינסטינקט, Muse של מטא, Dots של OpenAI וקלוד דואט. היום הסוכן מתחיל להגיע גם למשתמשים שלה בישראל. מחליף שם, מגיע בחינם גוגל הכריזה לפני כשבועיים כי Gemini Spark ישנה את שמו ל-Tasks – ובמקום לקבל […] The post גוגל השיקה בישראל את סוכן ה-AI שלה, ועכשיו הוא חינמי appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#13",
     "title": "רשמי: סלקום רוכשת את אייקון גרופ, מפעילת iDigital",
     "published": "2026-12-03T08:05:25+00:00",
     "summary": "אחרי השמועות והדיווחים, עכשיו זה רשמי: סלקום הודיעה כי היא רוכשת את חברת האם של רשת iDigital, אייקון גרופ, בעסקת ענק של 500 מיליון שקלים. במסגרת העסקה, אייקון גרופ תימחק מהבורסה ותחזור להיות חברה פרטית. מקרן פיטנגו ועד לסלקום אייקון גרופ נוסדה ב-2007 על ידי שותפים בקרן פיטנגו, ובאותה השנה היא רכשה את חברת \"ידע […] The post רשמי: סלקום רוכשת את אייקון גרופ, מפעילת iDigital appeared first on גיקטיים"
    },
    {
     "ref": "geektime#14",
     "title": "עצרו הכל וקראו את ההצהרה המשותפת של אפל, גוגל, OpenAI, אנת'רופיק ועוד",
     "published": "2026-12-03T06:49:22+00:00",
     "summary": "רק בתחילת השבוע ניסתה אנת'רופיק להרגיע את עולם הטכנולוגיה ולהבהיר כי הגילויים שלה בתחום ההצפנה לא היו מסוכנים, אלא תיאורטיים בלבד – אחרי החשש ששברה את ההצפנה שעליה נבנה האינטרנט. הלילה (ה') היא פרסמה יחד עם גוגל, OpenAI, אפל, Cloudflare, אמזון, מיקרוסופט ואורקל קריאה חריגה ביותר לשנות את האופן שבו אנחנו מצפינים מידע. הרבה טיזרים, […] The post עצרו הכל וקראו את ההצהרה המשותפת של אפל, גוגל, OpenAI, "
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "My OpenAI Dot made a discovery without me asking",
     "published": "2026-12-05T00:32:42+00:00",
     "summary": "Article URL: https://echo.ls/dots-cwc/ Comments URL: https://news.ycombinator.com/item?id=50768834 Points: 256 # Comments: 106"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519",
     "published": "2026-12-04T22:28:51+00:00",
     "summary": "Article URL: https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys Comments URL: https://news.ycombinator.com/item?id=50767789 Points: 151 # Comments: 55"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "I just heard from a reliable source that ECC P-256 was broken",
     "published": "2026-12-04T21:25:29+00:00",
     "summary": "Article URL: https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html Comments URL: https://news.ycombinator.com/item?id=50767100 Points: 318 # Comments: 145"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Measuring model capabilities for pacing the frontier",
     "published": "2026-12-04T19:32:35+00:00",
     "summary": "Article URL: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier Comments URL: https://news.ycombinator.com/item?id=50765700 Points: 150 # Comments: 71"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Our next chapter: Thunderbird Technologies Corporation",
     "published": "2026-12-04T18:12:51+00:00",
     "summary": "Article URL: https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/ Comments URL: https://news.ycombinator.com/item?id=50764602 Points: 189 # Comments: 112"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Claude still falls for old jailbreak exploits",
     "published": "2026-12-04T18:03:19+00:00",
     "summary": "Article URL: https://spectrum.ieee.org/anthropic-ipo-security Comments URL: https://news.ycombinator.com/item?id=50764475 Points: 321 # Comments: 181"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Rare books destroyed in truck crash, upending Oakland man's future",
     "published": "2026-12-04T17:56:12+00:00",
     "summary": "https://oaklandside.org/2026/06/15/pratum-eviction-occult-bo... https://oaklandside.org/2026/07/29/sold-oakland-bookseller-e... Comments URL: https://news.ycombinator.com/item?id=50764364 Points: 219 # Comments: 67"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Into which trinitarian heresy hath ye fallen?",
     "published": "2026-12-04T17:48:54+00:00",
     "summary": "Article URL: https://blesswrong.com Comments URL: https://news.ycombinator.com/item?id=50764235 Points: 391 # Comments: 299"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "The spectrum between coding and vibe coding",
     "published": "2026-12-04T16:33:53+00:00",
     "summary": "Article URL: https://dmitryfrank.com/articles/ai_for_coding_in_2026 Comments URL: https://news.ycombinator.com/item?id=50763084 Points: 156 # Comments: 100"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX",
     "published": "2026-12-04T16:03:19+00:00",
     "summary": "Hi HN, I built Weavon, a drop-in Pandoc 3.13 replacement written in safe Rust. Pandoc ships as a 195 MB binary, and producing PDFs usually requires installing gigabytes of TeX Live. Weavon is a single 9.3 MB stripped binary on macOS ARM64 with no runtime dependencies beyond libSystem. It supports all 52 Pandoc 3.13 input formats and 77 output formats, including Lua 5.4.8, LPeg, citeproc, and 194 s"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Did AI rediscover a cryptographic attack NSA had known since 2015?",
     "published": "2026-12-04T16:00:11+00:00",
     "summary": "Article URL: https://an.dywa.ng/ecc.html Comments URL: https://news.ycombinator.com/item?id=50762585 Points: 802 # Comments: 565"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "CleanYourTV: Remove Ads and Bloat from Android TV and Google TV",
     "published": "2026-12-04T15:44:29+00:00",
     "summary": "Article URL: https://cleanyour.tv Comments URL: https://news.ycombinator.com/item?id=50762368 Points: 435 # Comments: 158"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Wax: A User-Friendly Syntax for WebAssembly",
     "published": "2026-12-04T15:12:21+00:00",
     "summary": "Article URL: https://tarides.com/blog/2026-11-26-wax/ Comments URL: https://news.ycombinator.com/item?id=50761885 Points: 186 # Comments: 44"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Got PQC?",
     "published": "2026-12-04T11:50:20+00:00",
     "summary": "Article URL: https://www.gotpqc.com Comments URL: https://news.ycombinator.com/item?id=50759568 Points: 313 # Comments: 158"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "An OS with no threads: The Actor Model",
     "published": "2026-12-04T09:34:13+00:00",
     "summary": "Article URL: https://www.timdbg.com/posts/dbgos-actor-model/ Comments URL: https://news.ycombinator.com/item?id=50758542 Points: 306 # Comments: 141"
    },
    {
     "ref": "hn_frontpage#15",
     "title": "How I almost found the eMudhra d=4 Private Key",
     "published": "2026-12-04T09:15:31+00:00",
     "summary": "Article URL: https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html Comments URL: https://news.ycombinator.com/item?id=50758376 Points: 353 # Comments: 75"
    },
    {
     "ref": "hn_frontpage#16",
     "title": "Avoiding embarrassment is getting expensive",
     "published": "2026-12-04T07:29:18+00:00",
     "summary": "Article URL: https://tornikeo.com/avoiding-embarrassment/ Comments URL: https://news.ycombinator.com/item?id=50757548 Points: 457 # Comments: 258"
    },
    {
     "ref": "hn_frontpage#17",
     "title": "Intellectual Debt After Generative AI",
     "published": "2026-12-04T07:24:44+00:00",
     "summary": "Article URL: https://www.noemamag.com/intellectual-debt-after-generative-ai/ Comments URL: https://news.ycombinator.com/item?id=50757517 Points: 502 # Comments: 354"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "IEEE President’s Note: A Global Enterprise, A Shared Mission",
     "published": "2026-12-01T19:00:01+00:00",
     "summary": "IEEE is the world’s largest technical professional organization, yet that distinction understates the breadth of what this community accomplishes. Serving as your 2026 president has been one of the greatest honors of my professional life, and it has offered a rare vantage point to witness the full reach of IEEE’s mission. Over the course of this year, I have seen IEEE not as a set of independent p"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The Download: Air-breathing satellites and AI’s drug industry takeover",
     "published": "2026-12-04T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Air-breathing engines are in a race for the lowest Earth orbits An international race is on for dominion over very low Earth orbit, the region of space closest to our planet’s…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Here’s how AI is hijacking the drug industry from the inside",
     "published": "2026-12-04T10:00:00+00:00",
     "summary": "In the film Captain Phillips with Tom Hanks, a hungry-looking pirate boards a cargo ship and delivers the memorable, and menacing, line: “I am the captain now.” Lately, Anthropic, the frontier AI lab that went public in history’s largest stock offering, seems to be making a similar statement to the drug industry. Its CEO, Dario…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Air-breathing engines are in a race for the lowest Earth orbits",
     "published": "2026-12-04T10:00:00+00:00",
     "summary": "An international race is on for dominion over very low Earth orbit, the region of space closest to our planet’s atmosphere. Multiple teams are working on technology that will allow satellites to remain in this orbit for an extended period, using a novel propulsion system that can scoop up Earth’s wispy atmosphere and use it…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Rethinking governance for AI at scale",
     "published": "2026-12-03T14:00:00+00:00",
     "summary": "The golden rule of good design is: The most sophisticated solutions are almost invisible. A well-designed transit system gets riders where they need to go without asking them to decipher cryptic signage. A thoughtfully designed machine displays operational controls where users intuitively expect to find them. That kind of frictionless experience starts at the blueprint…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Building for two complementary modes of AI work",
     "published": "2026-12-03T14:00:00+00:00",
     "summary": "To decide how much authority to grant an AI system, first ask whether having a human in the loop would actually improve the outcome. With Gartner predicting that AI will resolve 80% of common customer service issues by 2029, more companies are weighing where to draw the line between AI assistance and AI autonomy. Consider,…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: A renewables power couple and encryption alarm bells",
     "published": "2026-12-03T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. How renewables can work together for cheaper power —Casey Crownhart A partnership can be a beautiful thing, especially when each member’s strengths complement the other’s. I’m thinking peanut butter and jelly,…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "How renewables can work together for cheaper power",
     "published": "2026-12-02T17:01:00+00:00",
     "summary": "A partnership can be a beautiful thing, especially when each member’s strengths complement the other’s. I’m thinking peanut butter and jelly, Thelma and Louise, and—of course—wind and solar power. Famously, the sun doesn’t always shine and the wind doesn’t always blow, so these key renewable resources don’t produce electricity constantly. But wind and solar are…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "The Download: Nvidia’s chip smuggling admission and the noise hurting animals",
     "published": "2026-12-02T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Jensen Huang has admitted Nvidia chips were smuggled into China After repeatedly dismissing claims that Nvidia’s chips were being diverted to China, Jensen Huang yesterday acknowledged for the first time that…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Roundtables: What’s Working, What’s Changing, What’s Next in 2027",
     "published": "2026-12-02T10:00:00+00:00",
     "summary": "Thursday, December 10, 2026 As 2026 comes to a close, what were the biggest storylines that unfolded across AI and climate tech? And what’s coming in 2027? Join MIT Technology Review executive editor Niall Firth in conversation with senior climate reporter Casey Crownhart and AI reporter Grace Huckins as they dissect what happened and look…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Talk Python: Hello Python 3.15, now we can use 3.11",
     "published": "2026-12-04T23:54:46+00:00",
     "summary": "Talk Python: Hello Python 3.15, now we can use 3.11 I'm the guest on the latest episode of the Talk Python podcast with Michael Kennedy. We talked about a bunch of different topics - Datasette Lite and Datasette Agent , my post about why Python 3.15 means I can start using Python 3.11 , and plenty of other fun tangents. I got a plug in for the PSF annual fundraiser and the Call for Proposals for P"
    },
    {
     "ref": "simon_willison#1",
     "title": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)",
     "published": "2026-12-04T23:34:10+00:00",
     "summary": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4) Datasette Lite at at lite.datasette.io runs the server-side Datasette Python web application entirely in the browser, thanks to WebAssembly and Pyodide . Here's a video intro to what that can do and why it's useful. Also features data from the 2019 Squirrel Census ! Here are those squirrels on a map in Datasette Lite . See the "
    },
    {
     "ref": "simon_willison#2",
     "title": "November sponsors-only newsletter",
     "published": "2026-12-04T18:48:52+00:00",
     "summary": "I just sent the November edition of my sponsors-only monthly newsletter . If you are a sponsor (or start a sponsorship now) you can access it here . This month: LLM inflection points at AIE Code Summit Engineering impact of LLMs on Lenny's Podcast My month of Claude Fable 5.2 External sandboxing for coding agents Claude helped solve the Riemann hypothesis Model releases in November My October news"
    },
    {
     "ref": "simon_willison#3",
     "title": "Creating tables and data entry in Datasette (Datasette Advent Day 3)",
     "published": "2026-12-03T23:59:21+00:00",
     "summary": "Creating tables and data entry in Datasette (Datasette Advent Day 3) Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the \"label column\" for a table ( added in Datasette 1.0a47 ), so that when that table is included in a relationship Datasette knows whi"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-graphql 3.1a0",
     "published": "2026-12-03T19:04:57+00:00",
     "summary": "Release: datasette-graphql 3.1a0 The most notable features in this release for the Datasette GraphQL API endpoint plugin: GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. #97 Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. #106 GraphiQL now sends queries to the correct en"
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Matthew Prince",
     "published": "2026-12-03T05:06:41+00:00",
     "summary": "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards. — Matthew Prince , Cloudflare CEO, on the Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle on t"
    },
    {
     "ref": "simon_willison#6",
     "title": "Datasette Charts: Datasette Advent Day 2",
     "published": "2026-12-02T23:59:03+00:00",
     "summary": "Datasette Charts: Datasette Advent Day 2 Datasette Charts is a brand new plugin for Datasette, which suggests charts automatically based on the shape of your data. I recorded a new video demo where I take iNaturalist sightings of brown pelicans and explore them using maps, line charts, bar charts, calendar heatmaps and box charts. Tags: visualization , youtube , datasette , datasette-charts"
    },
    {
     "ref": "simon_willison#7",
     "title": "datasette 1.0a47",
     "published": "2026-12-02T20:09:05+00:00",
     "summary": "Release: datasette 1.0a47 Several neat new features in today's Datasette alpha: Incoming many-to-one rows are now represented on the table page in the same way as many-to-many rows in Datasette 1.046 . You can now re-arrange the order in which columns are shown on the table in a way that mixes the relationship columns with the regular table content. Previously the relationships always came at the "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Chamberlain is giving itself a permanent license to your data and may use it to train AI",
     "published": "2026-12-04T23:32:35+00:00",
     "summary": "Chamberlain Group, the company behind the vast majority of garage door openers in the United States through its LiftMaster, MyQ, and Chamberlain brands, seems to be giving itself the right to reach into your home and do anything it likes with what it sees. On January 6th, 2027, it's overhauling its Terms of Service to […]"
    },
    {
     "ref": "the_verge#1",
     "title": "TSMC breaks ground on fifth Arizona chipmaking plant",
     "published": "2026-12-04T22:57:28+00:00",
     "summary": "Taiwan Semiconductor Manufacturing Company (TSMC) broke ground on its fifth chipmaking facility in Arizona on Friday, CNBC and the Associated Press report. President Donald Trump joined major tech leaders, including former Apple CEO Tim Cook, AMD CEO Lisa Su, Broadcom CEO Hock Tan, and Qualcomm CEO Cristiano Amon, at the groundbreaking ceremony in Phoenix. The […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Drugs aren’t good for everyone",
     "published": "2026-12-04T22:57:14+00:00",
     "summary": "You know, I had been hoping that someone else would write this, but it's been long enough and the field of journalism has contracted enough that it has occurred to me that I may be one of the few fuck-up party girls left. So, fine, I will say it: Some people should not do drugs. […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Ex-NASA contractor admits he tried to sell a stolen rover wheel on Facebook",
     "published": "2026-12-04T21:42:36+00:00",
     "summary": "Former NASA contractor Christopher Garcia pleaded guilty to theft of government property on Wednesday after stealing a rover wheel worth over $40,000, according to the US Attorney's Office for the Southern District of Texas. The wheel Garcia stole was from NASA's Volatiles Investigating Polar Exploration Rover (VIPER), which is designed to search for ice and […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The Verge’s 2026 holiday gift guide",
     "published": "2026-12-04T19:27:07+00:00",
     "summary": "Gift-giving isn't just about grabbing something solid under a determined spending limit. It's an expression of love, a way to show someone how well you really know them. That doesn't mean you have to do it all on your own, though. Sometimes you just need a push in the right direction to get things rolling. […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Trump is flip-flopping on Jensen Huang — or is he?",
     "published": "2026-12-04T18:45:03+00:00",
     "summary": "President Donald Trump is sticking by embattled Nvidia CEO Jensen Huang - for now. Friday morning, after Huang's two-day grilling before the Senate Banking Committee, Trump told reporters that he came away from the hearings thinking there had been \"nothing criminal, certainly.\" Just one day earlier, Trump told The New York Times that \"Republicans should […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Apple’s latest entry-level AirPods are on sale for just $99 today",
     "published": "2026-12-04T17:53:03+00:00",
     "summary": "Black Friday has come and gone, and with it, the excellent deal we saw on the AirPods Pro 3. However, if you missed your chance to pick up a set of wireless earbuds during the lengthy shopping holiday, the standard AirPods 5 are now on sale at Amazon, Best Buy, and Target for $99 ($30 […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Sonos adds iPhone home screen widgets to its iOS app",
     "published": "2026-12-04T16:00:12+00:00",
     "summary": "After adding support for iOS' Live Activities in August, an update to the Sonos iPhone app earlier this week introduced three home screen widgets providing quick access to playback controls and favorites without having to completely open the app. The Recently Played widget starts playing music you've recently enjoyed with a single tap, while Sonos […]"
    },
    {
     "ref": "the_verge#8",
     "title": "The director of The Incredibles made a slick sci-fi caper for Netflix",
     "published": "2026-12-04T16:00:00+00:00",
     "summary": "Few directors have had the impact on animation that Brad Bird has. His first three projects as director were The Iron Giant, The Incredibles, and Ratatouille, all of which left a lasting mark on the field, with a level of appreciation that only seems to have grown over time. This means that any new film […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Jensen Huang’s testimony does not compute",
     "published": "2026-12-04T15:03:43+00:00",
     "summary": "Nvidia CEO Jensen Huang spent most of this week in Washington, DC, answering questions from members of Congress. Much of it was in a marathon private session that did not seem to appease lawmakers; the rest of it was a public hearing on Thursday that might have made things even worse. Everyone seems to have […]"
    }
   ]
  }
 ]
}
</input>