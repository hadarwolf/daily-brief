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
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל",
     "published": "2026-12-28T10:19:29+00:00",
     "summary": "לפעמים ההנחות שנראות לנו הכי הגיוניות בישיבות מוצר, הן דווקא אלה שעלולות לגרום לנו לפספס חלק גדול מהמשתמשים. קחו לדוגמה את המקרה של מוביט (Moovit). מבחינתה, חישוב זמן ההליכה לתחנת האוטובוס היה עניין די פשוט: לכל אזור יש קצב הליכה ממוצע, ועל בסיסו אפשר להעריך כמה זמן ייקח להגיע לתחנה. בתל אביב, למשל, אפשר להניח […] The post מה שמפתחים ומנהלי מוצר מפספסים על 20% מהאוכלוסייה בישראל appeared first on "
    },
    {
     "ref": "geektime#1",
     "title": "האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם?",
     "published": "2026-12-28T10:19:07+00:00",
     "summary": "ה-AI משבש את עולם התעסוקה, ועוד מוקדם לקבוע אם זה דבר טוב או רע. מה שבטוח – זה שונה. אחת התובנות שמתחדדות היא שבמקום לחפש עבודה לפני ניסיון, הגיע הזמן לחפש עבודה לפי כישורים – וזה נכון גם למעסיקים שמגייסים. אז איך מוצאים את העובדים המתאימים ביותר לתפקיד, גם כשהם בכלל לא מחפשים עבודה בתחום […] The post האם הגיע הזמן להפסיק לגייס עובדים לפי קורות החיים שלהם? appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס",
     "published": "2026-12-28T10:18:36+00:00",
     "summary": "התמונה הזאת חזרה על עצמה בכל בוקר: תור קטן של אנשים מבוגרים מגיעים לקופת חולים כללית מושלם מתוסכלים, עם טפסים ביד, אחרי שלא הצליחו להשלים באופן דיגיטלי את תהליך הגשת התביעה לכללית מושלם. חלקם ניסו להיעזר במוקד הטלפוני, אחרים שלחו פקסים, אבל הדרך לקבל החזר כספי על ביקור אצל רופא מומחה או אורתופד עדיין עברה […] The post שינוי קטן בממשק של כללית מושלם הוביל לירידה של 57% בפניות דרך הפקס appeared firs"
    },
    {
     "ref": "geektime#3",
     "title": "האקזיט הפחות מדובר של עולם הטכנולוגיה",
     "published": "2026-12-28T10:09:01+00:00",
     "summary": "יזמות חברתית-טכנולוגית נשמעת כמו החיבור האידיאלי: לוקחים טכנולוגיה מתקדמת, פותרים בעזרתה בעיה אמיתית ומייצרים שינוי בחיים של אנשים. זה רעיון יפה, ואפילו מתבקש, אבל מאחוריו מסתתר עולם שלם של אתגרים, והם שונים לגמרי מאלה של יזמים בהייטק. כדי להצליח עם מיזם חברתי, לא מספיק לפתח מוצר טוב. אז איך מודדים הצלחה של מוצר כזה, וכיצד […] The post האקזיט הפחות מדובר של עולם הטכנולוגיה appeared first on גיקטיי"
    },
    {
     "ref": "geektime#4",
     "title": "ה-AI של מס הכנסה יסרוק 100% מהדוחות: מה זה אומר לכיס שלכם?",
     "published": "2026-12-28T09:28:27+00:00",
     "summary": "אחת ההבטחות הגדולות ביותר שענקיות ה-AI מפמפמות יומם וליל היא שבזכות הפיתוחים שלהן, אנחנו נצטרך להתעסק פחות בעבודה השחורה של היומיום. אתם יודעים, פורנו בירוקרטי כמו איסוף קבלות ומסמכים, קטלוג, מילוי טפסים וכדומה. אבל לא רק אנחנו מקבלים את היכולות הללו, אלא גם רשויות החוק והמדינה. כעת, נראה שזה עומד להתחיל להגיע לכיס שלנו דרך […] The post ה-AI של מס הכנסה יסרוק 100% מהדוחות: מה זה אומר לכיס שלכם? ap"
    },
    {
     "ref": "geektime#5",
     "title": "מאחורי הקלעים של הדרמה: כך אמזון זרקה לפח את הסרט שכבר הפיקה על סם אלטמן",
     "published": "2026-12-28T07:51:17+00:00",
     "summary": "תארו לעצמכם להוציא 45 מיליון דולר על סרט, לקבל עליו מחמאות ושבחים בהקרנות מוקדמות – ואז פשוט למסור אותו למתחרים בחינם. נשמע לא הגיוני? ובכן, זה בדיוק מה שאמזון עשתה עם Artificial, הסרט החדש על סם אלטמן ו-OpenAI. עכשיו, רגע לפני שהוא נוחת בבתי הקולנוע בישראל, נחשף מה באמת קרה מאחורי הקלעים של ההחלטה המוזרה […] The post מאחורי הקלעים של הדרמה: כך אמזון זרקה לפח את הסרט שכבר הפיקה על סם אלטמן appeare"
    },
    {
     "ref": "geektime#6",
     "title": "טסלה תציע לראשונה טרייד-אין ישיר בישראל",
     "published": "2026-12-27T17:02:48+00:00",
     "summary": "בתחילת שנת 2021 טסלה נכנסה באופן רשמי לישראל, ושינתה את שוק הרכב מקצה לקצה. אבל רק בסוף 2026, טסלה מיישרת קו עם כל יבואני הרכב הגדולים ותציע לישראלים לעשות טרייד-אין ישירות מולה. טסלה תקנה מכם את הטסלה שלכם עסקאות טרייד-אין נפוצות מאוד בענף הרכב, והן חוסכות למוכרים את כל כאבי הראש שמלווים את מכירת הרכב […] The post טסלה תציע לראשונה טרייד-אין ישיר בישראל appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "יותר מ-100 אפליקציות Vibe Coding ישראליות הדליפו מספרי זהות, דרכונים ושמות",
     "published": "2026-12-27T15:00:14+00:00",
     "summary": "בניתם אפליקציה קטנה לעסק או לבית הספר בעזרת כלי Vibe Coding? מחקר חדש בדק אלפי אפליקציות בעברית ומצא שבעשרות מהן \"מסך הסיסמה\" הוא… ובכן, סוג של קישוט. התוצאה: מאות תעודות זהות, דרכונים, הערות על מועמדים לעבודה ואפילו יומן רחפנים שנשארו חשופים לכל גולש. רוצים להיכנס? הנה הסיסמה \"יש מסך כניסה, יש סיסמה והכול נראה תקין. […] The post יותר מ-100 אפליקציות Vibe Coding ישראליות הדליפו מספרי זהות, דרכונים"
    },
    {
     "ref": "geektime#8",
     "title": "כתב אישום חמור: קצין מילואים בחיל האוויר הרוויח 52 אלף דולר בפולימרקט עם מידע מסווג",
     "published": "2026-12-27T14:09:17+00:00",
     "summary": "אתרי ההימורים (כלומר \"שוקי חיזוי\") כמו Polymarket ו-Kalshi הפכו בשנתיים האחרונות למקום שבו אפשר להמר כמעט על כל אירוע בעולם, אבל עכשיו בפעם המי יודע כמה הן מתגלות כמו מלכודת קלה לכאורה לאנשים עם מידע פנים, שלא מהססים להשתמש בו כדי לגרוף כסף קל. לכאורה כמובן. 52 אלף דולר פרקליטות המדינה הגישה לבית משפט השלום […] The post כתב אישום חמור: קצין מילואים בחיל האוויר הרוויח 52 אלף דולר בפולימרקט עם מידע "
    },
    {
     "ref": "geektime#9",
     "title": "סורי הייטרים: צפינו בסדרה החדשה של \"הארי פוטר\", והרבה אנשים הולכים לאכול את מצנפת המיון שלהם",
     "published": "2026-12-27T10:16:27+00:00",
     "summary": "לסדרה החדשה של \"הארי פוטר\" יש בעיה: סדרת הספרים שעליה היא מבוססת יצרה סביבה פאנדום של אנשים שמדקדקים בכל ניב ומילה וצורכים כל פיסת תוכן סביבה, וסדרת הסרטים שיצאה בעקבותיה היא כל כך איקונית, שיש עוד דור שכבר גדל עליה ומכיר בה בתור האמת המוחלטת של המותג. לכן, כשהוכרז שלראשונה מזה 25 שנים יגיע אלינו […] The post סורי הייטרים: צפינו בסדרה החדשה של \"הארי פוטר\", והרבה אנשים הולכים לאכול את מצנפת המיון ש"
    },
    {
     "ref": "geektime#10",
     "title": "זה עולה כסף, אבל שווה: מנכ\"ל דואולינגו מסביר למה הוא משבית את החברה לשבועיים",
     "published": "2026-12-27T08:24:44+00:00",
     "summary": "אחד הטיפים של דואולינגו למי שרוצים לשמור על הסטריק – רצף ימי הלמידה שלהם באפליקציה – הוא לכוון שעון מעורר ל-23:50, למקרה שהצלחתם איכשהו להתעלם ממבול ההתראות של הינשוף הירוק לאורך היום. אבל בזמן שהחברה לא משחררת מכם לשנייה, מתברר שהעובדים שלה דווקא מקבלים הפסקה של שבועיים – ועכשיו המנכ\"ל שלה מסביר למה. מי ישלח […] The post זה עולה כסף, אבל שווה: מנכ\"ל דואולינגו מסביר למה הוא משבית את החברה לשבועיים"
    },
    {
     "ref": "geektime#11",
     "title": "נחשפה \"כומתת המיינקראפט\" החדשה של חיל הגיקים של צה\"ל",
     "published": "2026-12-27T07:28:22+00:00",
     "summary": "לצד הכומתות האדומות, הסגולות, הירוקות והשחורות שכולנו מכירים מהשירות הצבאי, בקרוב נראה על הכתפיים והראשים של החיילים כומתה שנראית כאילו הורדה ישירות משרת של מיינקראפט. מדובר בכומתה החדשה, בעיצוב טורקיז בהיר מפוקסל, שתשמש את המשרתים בזרוע הרובוטיקה הנבנית בימים אלו על ידי צה\"ל. למרבה המזל הם פשוט יקבלו אותה עם הגיוס ולא יידרשו לשלם 5 […] The post נחשפה \"כומתת המיינקראפט\" החדשה של חיל הגיקים של צה\"ל"
    },
    {
     "ref": "geektime#12",
     "title": "פיתוח ומוצר מסרבים להיות אויבים: 3 המלצות גיקיות לשבוע הקרוב",
     "published": "2026-12-26T18:46:21+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Legal & Governance 2027 מתי? 30 בדצמבר (09:00-12:00) איפה? מתחם […] The post פיתוח ומוצר מסרבים להיות אויבים: 3 המל"
    },
    {
     "ref": "geektime#13",
     "title": "הנקמה של מייקל סקוט: למה המשקיעים עפים פתאום על חברות נייר והדפסה ותיקות?",
     "published": "2026-12-26T14:47:28+00:00",
     "summary": "אני חובב גדול של \"המשרד\", ויש מי שיאמרו – גדול מדי. אין משפט חוכמה אחד שאפשר לקחת ממייקל סקוט (סטיב קארל בתפקידו האלמותי) – יש כנראה איפשהו באזור ה-300. אחד מהם הוא ש\"עסקים אמיתיים נעשים על נייר\". יותר מ-20 שנה אחרי שהסדרה עלתה לאוויר, ועל רקע הזינוק ביכולות ה-AI, נראה שהוא צדק – ויש מניה […] The post הנקמה של מייקל סקוט: למה המשקיעים עפים פתאום על חברות נייר והדפסה ותיקות? appeared first on גיקטי"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "US Has Attacked Cuba",
     "published": "2026-12-28T09:09:05+00:00",
     "summary": "Article URL: https://www.nytimes.com/live/2026/12/28/world/cuba-us-strikes-attack-military Comments URL: https://news.ycombinator.com/item?id=51084326 Points: 215 # Comments: 120"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "I'm Exhausted",
     "published": "2026-12-28T07:38:47+00:00",
     "summary": "I'll most likely end this post by blaming everything on AI, but I know very well that isn't the case. Yes, a huge change is happening. I've been working in software for 15 years, and some habits need to change. The way we do our work is quite literally changing fast. The scary part is that this change is happening blindly. There are no rules, no order, nothing. Nobody knows who is doing what. It's"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Writing Leads to Thinking",
     "published": "2026-12-28T02:59:06+00:00",
     "summary": "Article URL: https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/ Comments URL: https://news.ycombinator.com/item?id=51081074 Points: 437 # Comments: 103"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
     "published": "2026-12-28T02:32:15+00:00",
     "summary": "Article URL: https://twitter.com/addyosmani/status/2137276318526148657 Comments URL: https://news.ycombinator.com/item?id=51080837 Points: 1537 # Comments: 440"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Why people don't use RSS readers",
     "published": "2026-12-28T01:08:01+00:00",
     "summary": "Article URL: https://dynomight.net/feed-readers/ Comments URL: https://news.ycombinator.com/item?id=51080118 Points: 169 # Comments: 80"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "M4 Max on Linux: up to 2.8× the battery life",
     "published": "2026-12-28T00:56:44+00:00",
     "summary": "Article URL: https://axxzywastaken.github.io/aurora-feed/ Comments URL: https://news.ycombinator.com/item?id=51080048 Points: 535 # Comments: 283"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Ansible Galaxy down over 24 hours, no ETA for recovery",
     "published": "2026-12-28T00:46:43+00:00",
     "summary": "Article URL: https://status.ansible.community Comments URL: https://news.ycombinator.com/item?id=51079983 Points: 157 # Comments: 64"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Anthropic engineer: \"Claude should be allowed to kill in some circumstances\"",
     "published": "2026-12-27T23:05:55+00:00",
     "summary": "Article URL: https://twitter.com/nicodalporto/status/2137242152950452287 Comments URL: https://news.ycombinator.com/item?id=51079241 Points: 431 # Comments: 323"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "JSON Huang: an algorithm for parsing JSON on GPUs",
     "published": "2026-12-27T16:51:00+00:00",
     "summary": "Article URL: http://chunkofcoal.com/posts/gpu-json/ Comments URL: https://news.ycombinator.com/item?id=51075712 Points: 579 # Comments: 103"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Model_Citizens: 40th Chaos Communication Congress",
     "published": "2026-12-27T15:05:27+00:00",
     "summary": "Article URL: https://events.ccc.de/congress/2026/infos/startpage.html Comments URL: https://news.ycombinator.com/item?id=51074580 Points: 278 # Comments: 127"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Pulling up the ladder, locking down the future",
     "published": "2026-12-27T15:02:38+00:00",
     "summary": "Article URL: https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/ Comments URL: https://news.ycombinator.com/item?id=51074546 Points: 1498 # Comments: 626"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Tinyapps.org: catalog of <1.44MB software for Windows and Mac",
     "published": "2026-12-27T13:45:12+00:00",
     "summary": "Article URL: https://tinyapps.org/ Comments URL: https://news.ycombinator.com/item?id=51073734 Points: 393 # Comments: 81"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023",
     "published": "2026-12-27T13:29:24+00:00",
     "summary": "Article URL: https://epoch.ai/data-insights/nvidia-euv-capacity-share Comments URL: https://news.ycombinator.com/item?id=51073598 Points: 407 # Comments: 321"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "New Collision Attacks on SHA-512",
     "published": "2026-12-27T11:10:56+00:00",
     "summary": "Article URL: https://eprint.iacr.org/2026/3595 Comments URL: https://news.ycombinator.com/item?id=51072633 Points: 618 # Comments: 184"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Asahi Linux Progress Linux 7.4",
     "published": "2026-12-27T10:13:54+00:00",
     "summary": "Article URL: https://asahilinux.org/2026/12/progress-report-7-4/ Comments URL: https://news.ycombinator.com/item?id=51072336 Points: 524 # Comments: 207"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "Companies Race to Make Their Cochlear Implants Invisible",
     "published": "2026-12-21T14:00:01+00:00",
     "summary": "When Derek Barlow was first told he needed cochlear implants 15 years ago, his reaction was emphatic. “Nope, I’m not going to wear that thing on my head,” Barlow remembers thinking. “I’m too prideful.” Cochlear implants have transformed the lives of hundreds of thousands of people with hearing loss. Microphones worn behind the ear capture sound, which processors convert into signals sent to electr"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "This invisible light could make indoor air safer",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "Hitching a ride on a microscopic respiratory particle, an influenza virus ventures from an infected person’s lungs. Before anyone else breathes it in, an air filter might capture it, ventilation might carry it outside, or—if new disease-zapping lamps catch on—a beam of invisible ultraviolet light could kill it. These lamps, which use a light called…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "What’s next in space for 2027",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "In 2027 the world will mark 70 years since the dawn of the space age. It was in October 1957 that the Soviet Union launched Sputnik 1, the first human-made satellite. The USSR had dashed plans for a more sophisticated satellite in lieu of the simple, beachball-size Sputnik, which survived in Earth’s orbit for only…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Publishing Git repos with a static site generator",
     "published": "2026-12-27T12:25:25+00:00",
     "summary": "Publishing Git repos with a static site generator Lovely piece of work by Alex Chan, who migrated their public projects from GitHub to their own static hosting by taking advantage of Git's \" dumb protocol \", which supports serving a read-only copy of a repository using static file served over HTTP. Via Lobste.rs Tags: git , open-source"
    },
    {
     "ref": "simon_willison#1",
     "title": "Endings and Beginnings",
     "published": "2026-12-27T11:54:04+00:00",
     "summary": "Endings and Beginnings Armin Ronacher's end-of-year review of the current state of agentic engineering and what needs to come next. There's a lot to think about in this one. I share Armin's concern that the people who have opted out of this new world are the people who's voices and experience are most needed to help guide us all in the right direction: Many of the people I worked with, learned fro"
    },
    {
     "ref": "simon_willison#2",
     "title": "You Can't Force People to Fix Things: An Interview with Colin Percival",
     "published": "2026-12-27T10:05:56+00:00",
     "summary": "My comment on You Can't Force People to Fix Things: An Interview with Colin Percival — Hacker News. Since I started leaning hard into coding agents, I have noticed that my tolerance for technical debt has gone WAY down. It used to be that taking on technical debt was a development time trade off: the whole point of accumulating it was for a short term advantage in exchange for paying it down later"
    },
    {
     "ref": "simon_willison#3",
     "title": "Quoting Sholto Douglas, Anthropic",
     "published": "2026-12-26T05:10:47+00:00",
     "summary": "5.6 is spiky - it is the smartest model available, but it is also too paranoid about rules, laws and guardrails. This obsession is the single greatest thing holding back our internal productivity (see pic 2 ) - we are making progress, but haven't fixed the issue yet. To get the most out of it, you need to regularly clean out the rules it makes for itself, and get it to check that it isn't over-com"
    },
    {
     "ref": "simon_willison#4",
     "title": "Pelican brass band Christmas carols",
     "published": "2026-12-25T15:45:33+00:00",
     "summary": "For Christmas Day, I had Claude (Opus 5.6) create this animated scene of a pelican brass band performing classic Christmas carols to an audience of lollipopping harbor seals. Don't miss the diva pelican hidden in the gift box at the back of the scene! Tags: claude"
    },
    {
     "ref": "simon_willison#5",
     "title": "How I build and release Datasette plugins (Datasette Advent Day 25)",
     "published": "2026-12-25T11:31:54+00:00",
     "summary": "How I build and release Datasette plugins (Datasette Advent Day 25) My full process for building and shipping a new Datasette plugin, using the datasette-plugin cookiecutter template , GitHub Actions, and a little bit of help from Claude Code. The plugin built in the video is datasette-sparklines , which turns JSON arrays of numbers into little inline charts. It's on PyPI and you can try it in Dat"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The latest Yoto Mini is my kid’s favorite (and only) gadget",
     "published": "2026-12-27T14:00:00+00:00",
     "summary": "The Yoto Mini is one of those devices I wanted to have an excuse to try before I had a kid. I mean, just look at it. Well, I now have an almost-three-year-old who loves music. My son has been spending a lot of time with the latest generation of Yoto's music player since it […]"
    },
    {
     "ref": "the_verge#1",
     "title": "How China’s EVs became an existential threat to the US",
     "published": "2026-12-27T12:00:00+00:00",
     "summary": "Few people have watched the global auto industry transform from as close range as Michael Dunne. The son of legendary Popular Mechanics car spy Jim Dunne, Michael grew up in Detroit driving his father's getaway car as they hunted for camouflaged prototypes. After studying the languages of China in college, Michael Dunne moved there in […]"
    }
   ]
  }
 ]
}
</input>