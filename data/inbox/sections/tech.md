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
     "title": "US official: China tested a new kind of space weapon nobody else has",
     "published": "2026-12-05T20:24:32+00:00",
     "summary": "\"China appears to have done something the United States has not done.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "How TikTok turns teenage insecurity into an algorithmic rabbit hole",
     "published": "2026-12-05T12:00:40+00:00",
     "summary": "Researchers say one in four recommended videos violated TikTok's own safety policies."
    },
    {
     "ref": "ars_technica#2",
     "title": "California to chatbot-weary customers: Starting in 2027, you can demand a human agent",
     "published": "2026-12-04T22:52:03+00:00",
     "summary": "Large companies must offer a real person within 15 minutes or schedule a call."
    },
    {
     "ref": "ars_technica#3",
     "title": "Canadian moron enrages LA Fire Department, gets nabbed by ICE after social media stunt",
     "published": "2026-12-04T22:14:15+00:00",
     "summary": "LA used 100+ people and 2 helicopters in search for man."
    },
    {
     "ref": "ars_technica#4",
     "title": "“Unbelievable”: Jensen Huang’s biggest stumbles at the Senate hearing",
     "published": "2026-12-04T21:12:07+00:00",
     "summary": "Jensen Huang wants to believe Nvidia did nothing wrong."
    },
    {
     "ref": "ars_technica#5",
     "title": "Robo-soldier startup imploding after co-founder firing, missed payrolls",
     "published": "2026-12-04T20:37:49+00:00",
     "summary": "Co-founder’s lawsuit accuses Foundation’s CEO of being a “serial fraudster.”"
    },
    {
     "ref": "ars_technica#6",
     "title": "Chrome will stop trusting popular HTTPS certificates in March",
     "published": "2026-12-04T20:09:20+00:00",
     "summary": "Google is suddenly hitting the gas on post-quantum HTTPS."
    },
    {
     "ref": "ars_technica#7",
     "title": "Ars Live: How to make sure AI benefits society",
     "published": "2026-12-04T19:48:39+00:00",
     "summary": "Join us for a talk with Alondra Nelson, who helped develop an AI Bill of Rights."
    },
    {
     "ref": "ars_technica#8",
     "title": "Trump bafflingly wants MMR vaccine split; FDA is bafflingly pursuing it: Report",
     "published": "2026-12-04T19:39:23+00:00",
     "summary": "The idea of splitting the MMR into separate shots is based on anti-vaccine misinformation."
    },
    {
     "ref": "ars_technica#9",
     "title": "The European Space Agency is seeking its own human spaceflight program",
     "published": "2026-12-04T18:27:06+00:00",
     "summary": "\"There's a huge uncertainty for Europe if we want to continue exploring space with humans.\""
    },
    {
     "ref": "ars_technica#10",
     "title": "Robot dogs and drones win DARPA's disaster triage challenge",
     "published": "2026-12-04T17:37:42+00:00",
     "summary": "How a university team mixed people and tech to decide who needs treatment fast."
    },
    {
     "ref": "ars_technica#11",
     "title": "Research roundup: 6 cool science stories we almost missed",
     "published": "2026-12-04T17:10:18+00:00",
     "summary": "Plus: a bull and a donkey find forbidden love, Iron Age king was really a queen, and more."
    },
    {
     "ref": "ars_technica#12",
     "title": "Rocket Report: Iran phones a friend for ICBMs; Amazon shores up launch capacity",
     "published": "2026-12-04T16:16:49+00:00",
     "summary": "Northrop Grumman continues relying on SpaceX to launch its Cygnus cargo ship to the ISS."
    },
    {
     "ref": "ars_technica#13",
     "title": "An unprecedented El Niño is making a bad climate situation worse",
     "published": "2026-12-04T14:59:01+00:00",
     "summary": "The weather pattern could push nearly 50 million more people into food insecurity."
    },
    {
     "ref": "ars_technica#14",
     "title": "Win hardware, collectibles, and more in the 2026 Ars Technica Charity Drive",
     "published": "2026-12-04T12:00:10+00:00",
     "summary": "Help yourself to prizes by helping us raise money for good causes."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "חברה ראשונה בישראל מציעה אינטרנט בהפסקות חשמל וכסף חזרה על תקלות",
     "published": "2026-12-06T10:32:57+00:00",
     "summary": "תקופת החורף הגיעה. הטמפרטורות צונחות. הרחובות מוצפים למרות שהרשות שלכם הבטיחה שטיפלה בכל הקולטנים, ורשמית מתחילה עונת הפסקות החשמל עם התשתיות המשובחות של אומת הסטארטאפ. היום (א') מכריזה חברת התקשורת הישראלית סלקום על פיצ'ר חדש ושירות מעניין שהיא משיקה עכשיו, שאמורים לטפל בדיוק בבעיות התקשורת הצפויות לכם בחורף. יש תקלה? קבלו כסף וגיבוי בואו נתחיל […] The post חברה ראשונה בישראל מציעה אינטרנט בהפסקו"
    },
    {
     "ref": "geektime#1",
     "title": "חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI",
     "published": "2026-12-06T09:37:41+00:00",
     "summary": "מאת עומר ניניו ארבעה מחשבים קומפקטיים על השולחן במשרד, כמה כבלים ביניהם – וזהו, יש לכם תשתית AI ארגונית. בלי להקים חדר שרתים, בלי לשלוח כל פיסת קוד לענן (ולשבור את הראש על אבטחה מורכבת) ובלי לחשוש מחשבונית שמנה בסוף החודש. נשמע קצת כמו פנטזיה? אז זהו, שזה בדיוק הרעיון מאחורי ה-Mac Studio Cluster. נניח […] The post חוות שרתים על השולחן: כך הופכים ארבעה מחשבי Mac לתשתית AI appeared first on גיקטיים "
    },
    {
     "ref": "geektime#2",
     "title": "יו! תראו איזו אפליקציה עושה קאמבק",
     "published": "2026-12-06T08:43:58+00:00",
     "summary": "בשנת 2014 קשה היה להתעלם מהתופעה הוויראלית שנקראה Yo. הרבה לפני הוייב-קודינג וכל האייג'נטים והקלודים שלכם, בנה המפתח הישראלי אור ארבל אפליקציית מובייל בתוך שמונה שעות בלבד (זמן שיא אז לבניית אפליקציה) שכל מה שהיא עשתה היה לשלוח התראת \"Yo\" לטלפון אחר. ארבל בנה את האפליקציה לבקשת משה חוגג, שהיה אז הבוס שלו ומנכ\"ל חברת […] The post יו! תראו איזו אפליקציה עושה קאמבק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-OpenAI מתריעות ביחד שגילו חולשות קריטיות",
     "published": "2026-12-06T07:56:35+00:00",
     "summary": "בשבוע שעבר התפרסמה הודעה משותפת חריגה מאוד, כאשר אנת'רופיק חברה לגוגל, OpenAI, אפל, Cloudflare, אמזון, מיקרוסופט ואורקל, כדי להזהיר את העולם כולו מפני סכנה הנמצאת בדרכה אלינו. עם זאת, ההצהרה הזאת הייתה מאוד מעורפלת. כעת, OpenAI ואנת'רופיק יוצאות בהצהרה משותפת נוספת – חריגה שוב – עם קצת יותר מידע, ובישראל כבר מתחילים להיערך למשבר שעומד […] The post יום הדין של ההצפנה: המצב כל-כך חמור שאנת'רופיק ו-O"
    },
    {
     "ref": "geektime#4",
     "title": "שני וובינרים מעולים (בחינם) וסיבה אחת טובה לצאת מהבית בגשם",
     "published": "2026-12-05T17:19:10+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Design AI 8.0 – הכנס הפרקטי לבינה מלאכותית מתי? 16 […] The post שני וובינרים מעולים (בחינם) וסיבה אחת טובה לצאת מהב"
    },
    {
     "ref": "geektime#5",
     "title": "אני צריך לסיים את GTA 6 בשביל הביקורת, אבל למשחק הזה יש תוכניות אחרות בשבילי",
     "published": "2026-12-05T15:03:29+00:00",
     "summary": "קשה לפעמים להאמין שהגענו לרגע הזה, אבל רק לפני קצת יותר משבועיים שוחרר GTA 6. לא משנה מי אתם ואיפה אתם עובדים, כנראה ששמתם לב שרבים סביבכם לא מצליחים להפסיק לדבר על זה. וזה לא קורה סתם ככה. בשבועות האחרונים אני חורש את העולם של GTA 6 כדי לכתוב את הסקירה המלאה שלנו למשחק, רק […] The post אני צריך לסיים את GTA 6 בשביל הביקורת, אבל למשחק הזה יש תוכניות אחרות בשבילי appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "אולי די כבר עם ה-LeetCode?!",
     "published": "2026-12-05T12:41:35+00:00",
     "summary": "לאחרונה שוחחתי עם כמה מפתחים בכירים שהתראיינו בחברות שונות. הם תיארו מבחני קוד מוכרים: שאלות אלגוריתמיות, תרגילים מבודדים, LeetCode ומשימות בית. מה שהפתיע אותי היה עד כמה המבחנים האלה כמעט לא בחנו עבודה עם AI, גם כשהמועמדים היו צפויים להשתמש בו אחרי שיצטרפו לחברה. העליתי את הנושא בפוסט בלינקדאין, בפודקאסט ואפילו גם בהרצאה שלי ב-Devoxx UK, […] The post אולי די כבר עם ה-LeetCode?! appeared first on "
    },
    {
     "ref": "geektime#7",
     "title": "עד 12 שנות המתנה: כמה זמן לקח לפיצ'רים של טלגרם להגיע לוואטסאפ?",
     "published": "2026-12-05T09:15:53+00:00",
     "summary": "פיצ'ר ההודעות המתוזמנות של וואטסאפ החל להגיע בשבוע האחרון למשתמשים, בשעה טובה. אבל מי מכם שמשתמש בטלגרם יודע שלאורך השנים WhatsApp \"שאלה\" הרבה יותר מפיצ'ר אחד בדרך, ולעיתים זה לקח לה לא מעט זמן. אז איגדנו בשבילכם כמה מהפיצ'רים השווים של טלגרם שהגיעו לוואטסאפ – וכמה זמן עבר עד שזה קרה. כמו הפער בין סמסונג […] The post עד 12 שנות המתנה: כמה זמן לקח לפיצ'רים של טלגרם להגיע לוואטסאפ? appeared first on"
    },
    {
     "ref": "geektime#8",
     "title": "ישראל רוצה להגיע לחלל, אבל הרגולציה תשאיר אותה על הקרקע",
     "published": "2026-12-04T15:06:32+00:00",
     "summary": "ישראל, מעצמת טכנולוגיה עולמית, היא אחת המדינות המפותחות היחידות שאין בהן חוק ייעודי לפעילות בחלל. תזכיר חוק החלל החיצון, התשפ\"ז-2027, שפרסם בשבוע שעבר משרד החדשנות, המדע והטכנולוגיה, אמור לשנות זאת. הכיוון המסתמן נכון, אבל כמה מההוראות בנוסח המוצע עלולות להשיג את התוצאה ההפוכה ולהכביד דווקא על התעשייה שהחוק נועד לשרת. העיקרון פשוט: כל \"פעילות חלל\" […] The post ישראל רוצה להגיע לחלל, אבל הרגולציה ת"
    },
    {
     "ref": "geektime#9",
     "title": "דמי חנוכה: הסטארטאפ Covenant גייס 500 מיליון דולר ושווה 4 מיליארד דולר",
     "published": "2026-12-04T14:30:35+00:00",
     "summary": "סטארטאפ הדיפנס-טק הישראלי Covenant נחשף רק בחודש ספטמבר האחרון עם גיוסים של רבע מיליארד דולר. עכשיו, הוא מודיע על השלמת סבב גיוס עצום בהיקף של 500 מיליון דולר. מערכות נשק במחיר נמוך המוצר המרכזי של החברה הוא Anthem, מערכת נשק לטווח ארוך שמסוגלת לשאת חימוש כבד. הרעיון של Covenant הוא לייצר את המערכת באלפי יחידות […] The post דמי חנוכה: הסטארטאפ Covenant גייס 500 מיליון דולר ושווה 4 מיליארד דולר app"
    },
    {
     "ref": "geektime#10",
     "title": "השימוע הסוער של ג'נסן הואנג בסנאט, והמחמאות שלו לישראל",
     "published": "2026-12-04T13:22:35+00:00",
     "summary": "אחרי שהתפטר והוחזר לתפקידו בעקבות התערבות הנשיא דונלד טראמפ, מנכ\"ל אנבידיה ג'נסן הואנג התייצב בפני ועדת הבנקאות של הסנאט בנושא הברחת שבבי AI לסין. הואנג הודה לראשונה כי מחשבים עם שבבים של החברה כנראה מוברחים לסין איפשהו בשרשרת האספקה אצל לקוחות של לקוחות של לקוחות, והוסיף כי \"קשה לנו לעקוב\" אחרי השבבים לאחר ההתקנה. עם […] The post השימוע הסוער של ג'נסן הואנג בסנאט, והמחמאות שלו לישראל appeared fir"
    },
    {
     "ref": "geektime#11",
     "title": "אנחנו לא יודעים למה, אבל מישהו הופך את הטראקפד של המקבוק שלכם לרמקול",
     "published": "2026-12-04T12:47:39+00:00",
     "summary": "הרמקולים של המקבוק של קודי קולייר מושתקים. ובכל זאת, בסרטון שהעלה ל-X שומעים את המחשב מדבר, מנגן מנגינה ואפילו עושה ראפ. אז איך הוא עושה את זה? כשקליק הופך לקול כשאתם לוחצים על משטח המגע במקבוק שלכם, חיישני לחץ מזהים את הלחיצה ומנוע קטן מרעיד לרגע את הזכוכית עם מה שמכונה פידבק הפטי. זה מה […] The post אנחנו לא יודעים למה, אבל מישהו הופך את הטראקפד של המקבוק שלכם לרמקול appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384",
     "published": "2026-12-06T05:37:18+00:00",
     "summary": "Article URL: https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94 Comments URL: https://news.ycombinator.com/item?id=50781297 Points: 180 # Comments: 31"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "MAI Transcribe 2.5: The new frontier of speech recognition",
     "published": "2026-12-06T04:03:56+00:00",
     "summary": "Article URL: https://microsoft.ai/news/mai-transcribe-2-5/ Comments URL: https://news.ycombinator.com/item?id=50780836 Points: 240 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Gaia unveils two-billion-star map of our galaxy and beyond",
     "published": "2026-12-06T02:14:12+00:00",
     "summary": "Article URL: https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond Comments URL: https://news.ycombinator.com/item?id=50780204 Points: 178 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Open Music Theory",
     "published": "2026-12-06T02:03:12+00:00",
     "summary": "Article URL: https://viva.pressbooks.pub/openmusictheory/ Comments URL: https://news.ycombinator.com/item?id=50780145 Points: 173 # Comments: 29"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "The bitter lesson for agent memory",
     "published": "2026-12-06T00:06:28+00:00",
     "summary": "Article URL: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory Comments URL: https://news.ycombinator.com/item?id=50779419 Points: 346 # Comments: 115"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "I gave Claude a $100 drone and some instructions",
     "published": "2026-12-05T23:13:03+00:00",
     "summary": "Article URL: https://oleksgorpynich.com/blog/claude-drone Comments URL: https://news.ycombinator.com/item?id=50778976 Points: 206 # Comments: 70"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "OpenBridge, a modern standard for industrial UIs",
     "published": "2026-12-05T21:31:51+00:00",
     "summary": "Article URL: https://www.openbridge.no Comments URL: https://news.ycombinator.com/item?id=50778049 Points: 323 # Comments: 69"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Cryptography rumors are getting more specific",
     "published": "2026-12-05T20:59:58+00:00",
     "summary": "Article URL: https://www.johndcook.com/blog/2026/12/05/dlp-attack/ Comments URL: https://news.ycombinator.com/item?id=50777765 Points: 207 # Comments: 136"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "The need for at least a third mobile OS option",
     "published": "2026-12-05T19:30:07+00:00",
     "summary": "Article URL: https://blog.ovalerio.net/archives/3359 Comments URL: https://news.ycombinator.com/item?id=50776982 Points: 285 # Comments: 215"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "DKIM was introduced at a unlucky time; or, happy 20 years of CVE-2008-0166",
     "published": "2026-12-05T19:12:56+00:00",
     "summary": "Article URL: https://dreamstation.systems/personal/dkimdebian.html Comments URL: https://news.ycombinator.com/item?id=50776787 Points: 213 # Comments: 36"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Yes, P-256 is probably cooked",
     "published": "2026-12-05T17:37:21+00:00",
     "summary": "Article URL: https://www.int08h.com/post/how-cooked-are-your-keys/ Comments URL: https://news.ycombinator.com/item?id=50775795 Points: 332 # Comments: 174"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Joint statement from Anthropic and OpenAI on recent advances in cryptography",
     "published": "2026-12-05T17:22:31+00:00",
     "summary": "https://openai.com/index/joint-statement-recent-advances-cry... Comments URL: https://news.ycombinator.com/item?id=50775641 Points: 1114 # Comments: 746"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Mistral Vibe: The coding agent for chonky codebases",
     "published": "2026-12-05T15:38:36+00:00",
     "summary": "Article URL: https://mistral.ai/products/vibe/ Comments URL: https://news.ycombinator.com/item?id=50774578 Points: 423 # Comments: 145"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Owls in Towels",
     "published": "2026-12-04T14:55:21+00:00",
     "summary": "Article URL: https://owlsintowels.org/ Comments URL: https://news.ycombinator.com/item?id=50761662 Points: 484 # Comments: 48"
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
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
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
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 4)",
     "published": "2026-12-05T23:57:34+00:00",
     "summary": "Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 4) A video introduction to Datasette Agent , the AI assistant for Datasette that can help analyze and explore data held in a SQLite database. This demo also shows Datasette Agent's integration with Datasette Charts , including asking the agent to add annotations to a chart to explain a gap in the visualized data. "
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette-llm 0.2a0",
     "published": "2026-12-05T23:12:52+00:00",
     "summary": "Release: datasette-llm 0.2a0 Installing Datasette Agent always pulls in the datasette-llm dependency, which itself pulls in LLM . datasette-llm now adds a datasette llm sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this: datasette llm keys set openai # Paste key here Previously you needed to use LLM directly, but "
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Joint statement from OpenAI and Anthropic",
     "published": "2026-12-05T18:13:53+00:00",
     "summary": "In recent months, while testing unreleased models, researchers at OpenAI and Anthropic separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public. [...] We strongly support the government’s ca"
    },
    {
     "ref": "simon_willison#3",
     "title": "Quoting Lawrence Lessig",
     "published": "2026-12-05T06:14:18+00:00",
     "summary": "The point is that we live in a society where all sorts of important people constantly use others to do their writing and speaking and preparation for speaking. All of us have adapted to that reality by ignoring the fact that the writing is not done exclusively by the person said to have written the work. All of us understand these important people have other people working for them. So why don’t o"
    },
    {
     "ref": "simon_willison#4",
     "title": "Talk Python: Hello Python 3.15, now we can use 3.11",
     "published": "2026-12-04T23:54:46+00:00",
     "summary": "Talk Python: Hello Python 3.15, now we can use 3.11 I'm the guest on the latest episode of the Talk Python podcast with Michael Kennedy. We talked about a bunch of different topics - Datasette Lite and Datasette Agent , my post about why Python 3.15 means I can start using Python 3.11 , and plenty of other fun tangents. I got a plug in for the PSF annual fundraiser and the Call for Proposals for P"
    },
    {
     "ref": "simon_willison#5",
     "title": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)",
     "published": "2026-12-04T23:34:10+00:00",
     "summary": "Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4) Datasette Lite at lite.datasette.io runs the server-side Datasette Python web application entirely in the browser, thanks to WebAssembly and Pyodide . Here's a video intro to what that can do and why it's useful. Also features data from the 2019 Squirrel Census ! Here are those squirrels on a map in Datasette Lite . See the Dat"
    },
    {
     "ref": "simon_willison#6",
     "title": "November sponsors-only newsletter",
     "published": "2026-12-04T18:48:52+00:00",
     "summary": "I just sent the November edition of my sponsors-only monthly newsletter . If you are a sponsor (or start a sponsorship now) you can access it here . This month: LLM inflection points at AIE Code Summit Engineering impact of LLMs on Lenny's Podcast My month of Claude Fable 5.2 External sandboxing for coding agents Claude helped solve the Riemann hypothesis Model releases in November My October news"
    },
    {
     "ref": "simon_willison#7",
     "title": "Creating tables and data entry in Datasette (Datasette Advent Day 3)",
     "published": "2026-12-03T23:59:21+00:00",
     "summary": "Creating tables and data entry in Datasette (Datasette Advent Day 3) Today's video covers creating tables in Datasette, inserting and updating data, altering tables, and setting up foreign key and many-to-many relationships. It also features the new ability to set the \"label column\" for a table ( added in Datasette 1.0a47 ), so that when that table is included in a relationship Datasette knows whi"
    },
    {
     "ref": "simon_willison#8",
     "title": "datasette-graphql 3.1a0",
     "published": "2026-12-03T19:04:57+00:00",
     "summary": "Release: datasette-graphql 3.1a0 The most notable features in this release for the Datasette GraphQL API endpoint plugin: GraphQL queries now run as the signed-in actor, so they work on instances and tables that require authentication - whether the actor signed in with a cookie or an API token. #97 Upgraded the bundled GraphiQL from 1.5.1 to 4.1.2. #106 GraphiQL now sends queries to the correct en"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Brooklyn art space faces backlash after hosting Palantir holiday party",
     "published": "2026-12-05T22:46:47+00:00",
     "summary": "Pioneer Works, a non-profit arts venue in Red Hook, Brooklyn, is facing intense backlash and has been forced to apologize after hosting Palantir's holiday party. Dozens of artists, including residents like DJ Haram, have spoken out against Pioneer Works. And it was forced to cancel its Press Play literary arts festival, and a security guard […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Yo, one of the most pointless apps ever, is back",
     "published": "2026-12-05T20:55:57+00:00",
     "summary": "A decade after it originally shut down, Yo is back. In 2014, one of the silliest apps ever created, Yo, debuted. It allowed you to send a \"yo\" to a friend - literally just the word \"yo\" - and then they could send one back. That was it. It eventually added some actual features, but […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Fortnite launches its ‘next era’ with a new way to play",
     "published": "2026-12-05T20:33:04+00:00",
     "summary": "Epic Games is rebooting Fortnite once again, and the game's \"next era,\" called Fortnite Infinite, comes with a major change. If you win a battle royale match, you can appear in another live match with the loadout you had from your previous one. When you show up in the new match, there will be a […]"
    },
    {
     "ref": "the_verge#3",
     "title": "OpenAI and Anthropic found ‘weaknesses’ in internet cryptography",
     "published": "2026-12-05T19:49:32+00:00",
     "summary": "OpenAI and Anthropic released a joint statement saying they had separately identified weaknesses in the cryptography that underlies internet security. These flaws are baked into the mathematics of our current cryptographic systems. The companies say they immediately disclosed these weaknesses to the US government and acknowledged that they were the \"frontier SI companies\" referred to […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Telepathic Instruments co-founder Charl Laubscher feels ‘gross’ about how much he relies on Google",
     "published": "2026-12-05T16:00:00+00:00",
     "summary": "Charl Laubscher doesn't have the name recognition of Tame Impala's Kevin Parker. But without him, the viral sensation that is the Orchid synth would not exist. Fourteen years ago, Laubscher founded the design firm Love and Money, which eventually led him to become a cofounder of Telepathic Instruments, where he acts as CEO. Since launching […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Hallmark’s PlayStation ornament is a great console replica for just $20",
     "published": "2026-12-05T15:58:00+00:00",
     "summary": "As a child of the ’90s, I admittedly have a soft spot for Sony’s original PlayStation console, which hit store shelves in the halcyon days of ’95. That’s probably why Hallmark’s new-ish Keepsake ornament hits me as hard as it does, even if the MSRP of $28.99 has often discouraged me from picking it up. […]"
    },
    {
     "ref": "the_verge#6",
     "title": "How to train your robot, with Odyssey CEO Oliver Cameron",
     "published": "2026-12-05T15:00:00+00:00",
     "summary": "We have a fun episode of Decoder today — a live taping we did at the AWS re:Invent conference with Oliver Cameron. He’s the CEO of Odyssey, an AI company building what are known as world models that can control robots and other mechanical devices in the real world. Oliver spent years working on self-driving […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Solitaire is having a moment",
     "published": "2026-12-05T13:00:00+00:00",
     "summary": "At the same time that I've been immersed in the most realistic virtual world ever created, I've also been spending a lot of time with a much simpler game: humble old solitaire. The card game is ubiquitous, which makes it familiar in any form but also prime for reinvention. Over the last few weeks there […]"
    },
    {
     "ref": "the_verge#8",
     "title": "A great new app for saving almost anything",
     "published": "2026-12-05T13:00:00+00:00",
     "summary": "Hi, friends! Welcome to Installer No. 154, your guide to the best and Verge-iest stuff in the world. (If you're new here, welcome, happy Wrapped Week, and also you can read all the old editions at the Installer homepage.) This week, I've been reading about Warren Buffett and Sarah Guo and Aaron Rodgers and Blade […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Chamberlain is giving itself a permanent license to your data and may use it to train AI",
     "published": "2026-12-04T23:32:35+00:00",
     "summary": "Chamberlain Group, the company behind the vast majority of garage door openers in the United States through its LiftMaster, MyQ, and Chamberlain brands, seems to be giving itself the right to reach into your home and do anything it likes with what it sees. On January 6th, 2027, it's overhauling its Terms of Service to […]"
    }
   ]
  }
 ]
}
</input>