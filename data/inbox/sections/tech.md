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
     "title": "Do drummers face higher death risk? An analysis of the Spinal Tap curse",
     "published": "2026-12-30T21:07:58+00:00",
     "summary": "\"Dozens of people spontaneously combust each year; it's just not widely reported.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "The Trump Administration doesn't have a science policy; it has four",
     "published": "2026-12-30T20:12:33+00:00",
     "summary": "The administration's approach to science is even more confused than it needs to be."
    },
    {
     "ref": "ars_technica#2",
     "title": "Customers paid the price for smart gadget companies’ growing pains in 2026",
     "published": "2026-12-30T13:00:27+00:00",
     "summary": "Op-ed: A fridge should keep food cold, even without the latest software."
    },
    {
     "ref": "ars_technica#3",
     "title": "Prediction markets in 2026: We don't offer gambling. Judges: Yes you do.",
     "published": "2026-12-30T12:00:04+00:00",
     "summary": "One court after another rejects claim that sports event contracts aren't gambling."
    },
    {
     "ref": "ars_technica#4",
     "title": "Politics overrules personal experience: partisanship and antidepressants",
     "published": "2026-12-29T20:41:40+00:00",
     "summary": "Reading people info on RFK Jr.'s statements makes an existing polarization worse."
    },
    {
     "ref": "ars_technica#5",
     "title": "Eggs survive 13-meter drop thanks to sponge soaked in hydrogel",
     "published": "2026-12-29T18:10:01+00:00",
     "summary": "Five out of six times, the egg (including the yolk) was still intact after impact."
    },
    {
     "ref": "ars_technica#6",
     "title": "A look ahead at health news to watch in 2027 after a brutal year with RFK Jr.",
     "published": "2026-12-29T13:00:18+00:00",
     "summary": "There's plenty to look forward to, despite RFK Jr.'s anti-vaccine agenda."
    },
    {
     "ref": "ars_technica#7",
     "title": "Film Technica: Our top picks for the best films of 2026",
     "published": "2026-12-29T12:00:15+00:00",
     "summary": "Comedy, drama, romcom, biopic, documentary, sci-fi, horror... 2026 gave us a little bit of everything."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "החברה שבה השקיע סם אלטמן רוצה להחזיר את רובוטי המשלוחים לתל אביב. יש רק בעיה אחת",
     "published": "2026-12-31T09:11:01+00:00",
     "summary": "כמעט קשה לזכור, אבל בתחילת העשור הנוכחי קרה בישראל משהו מפתיע יחסית בתחום המשלוחים, כאשר רובוטים אוטונומיים החלו לבצע משלוחים ברחובות תל אביב. ביולי 2022, בעקבות ציוץ שהפך לוויראלי בטוויטר (היי, אז זה עוד לא היה X), הודיעה העירייה שעצרה את פעילות הרובוטים. מאז אנחנו תלויים בשליחים בשר-ודם-וקטנועים-על-המדרכה בשביל כל משלוח. עכשיו, כארבע שנים וחצי […] The post החברה שבה השקיע סם אלטמן רוצה להחזיר את"
    },
    {
     "ref": "geektime#1",
     "title": "מאסק מודה: אימנו את גרוק על חשבון קלוד של אנת'רופיק",
     "published": "2026-12-31T08:02:51+00:00",
     "summary": "כשמהנדסי טסלה גילו בחודש שעבר שהגישה שלהם לקלוד נחסמה מהרגע להרגע, הם אולי חשבתו בהתחלה שמדובר בתקלה או איזה סכסוך מסחרי. אבל תחקיר חדש של הניו יורק טיימס חושף סיפור אחר לגמרי – כזה שמתחיל בחברה אחרת של מאסק, עובר דרך עקיפת חסימות ומגיע עד למאגרי האימון של גרוק. רצו מיליון דוגמאות, נעצרו ב-100 אלף […] The post מאסק מודה: אימנו את גרוק על חשבון קלוד של אנת'רופיק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "מי צריך מנכ\"לית כשיש AI? חברה אחת החליטה לבדוק",
     "published": "2026-12-30T16:58:43+00:00",
     "summary": "\"ה-AI בדרך לקחת את העבודה שלכם. הוא אפילו בדרך לעבודה שלי\", כתב לפני שנה וחצי מיכה קאופמן, מנכ\"ל פייבר הישראלית, במייל ששלח לעובדי החברה. מאז שמענו לא מעט מנכ\"לים שמספרים איך בזכות ה-AI הם יכולים לוותר על גיוס של עובדים חדשים, וחלקם אף התגאו במספר העובדים שכבר החליפו בעזרת כלי AI. עכשיו מגיעה חברה אוסטרלית […] The post מי צריך מנכ\"לית כשיש AI? חברה אחת החליטה לבדוק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "רשמי: MKBHD קיבל את המונית האוטונומית של טסלה, ואתם יודעים מה זה אומר",
     "published": "2026-12-30T14:58:09+00:00",
     "summary": "אני לא יודע מה איתכם, אבל כשאני מזמין לעצמי מוצר מאמזון או מכל אתר אחר, אני לא יכול לחכות שהוא יגיע אליי. גם אם זו חבילה של \"סקראב דדי\", אני בודק את הסטטוס של המשלוח כאילו מדובר בכליה להשתלה שבדרך אליי. אבל יש מישהו שהזמין לעצמו מתנה בעשרות אלפי דולרים, ונראה שממש, אבל ממש לא […] The post רשמי: MKBHD קיבל את המונית האוטונומית של טסלה, ואתם יודעים מה זה אומר appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם",
     "published": "2026-12-30T09:43:17+00:00",
     "summary": "רוב צוותי הפיתוח הגיעו לרמת הטמעה כמעט מושלמת של AI בתהליכי העבודה: הם כותבים איתו קוד, מבצעים בדיקות ותיעוד, ובאופן כללי יש תחושה שקצב העבודה טס לשמיים. אבל כשההנהלה מחפשת את השיפור בלוחות הזמנים, בעלויות ובאיכות העבודה, התמונה פחות ברורה. יש לזה הסבר פשוט: חברת Faros AI ניתחה נתונים של יותר מ-10,000 מפתחים, וגילתה שצוותים […] The post הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם "
    },
    {
     "ref": "geektime#5",
     "title": "בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא",
     "published": "2026-12-30T08:43:35+00:00",
     "summary": "\"אני לא מבין למה שמישהו שמאמין ש-AI יחסל את רוב המשרות ויהפוך את האנושות לרלוונטית הרבה פחות ימהר לבנות את העתיד הזה\". את הדברים הללו כתב באוגוסט האחרון מארק צוקרברג, מנכ\"ל ומייסד מטא, במניפסט שפרסם. מתברר שבאותו קיץ בדיוק, מי שצוקרברג בחר שיעמוד בראש חטיבת ה-AI שלו סיפק תשובה די מעניינת לשאלה הזאת. גם את […] The post בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא appeared first on ג"
    },
    {
     "ref": "geektime#6",
     "title": "הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה",
     "published": "2026-12-30T07:46:22+00:00",
     "summary": "מאז שמהפכת ה-AI הגיעה בחסות השקת ChatGPT, נדמה שגוגל מוצאת את עצמה שוב ושוב משתרכת מאחורי המתחרות, שמכתיבות את הקצב ואת הטרנדים החדשים בתחום. עכשיו, סוף סוף, נראה שגוגל יכולה לרשום לזכותה רגע מכונן שבו היא מקדימה את כל המתחרות הגדולות. זה קורה כשהיא מדווחת על אחד המקרים הראשונים בהם האקר הצליח לגנוב את הקוד […] The post הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה app"
    },
    {
     "ref": "geektime#7",
     "title": "אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית",
     "published": "2026-12-30T06:42:25+00:00",
     "summary": "אקזיט חדש, רגע לפני סוף 2026. חברת הסייבר האמריקאית Entrust הודיעה אמש (ג') כי רכשה את הסטארטאפ הישראלי PlainID, המפתח מערכת לניהול הרשאות בארגונים. החברות לא חשפו את סכום הרכישה, אך על פי הערכות מדובר בעסקה של כ-200 מיליון דולר. \"למי מותר לגשת למה\" הרעיון ל-PlainID נולד כשאורן אוחיון הראל שימש כסגן מנהל אבטחת המידע […] The post אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית appear"
    },
    {
     "ref": "geektime#8",
     "title": "יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע",
     "published": "2026-12-30T06:00:26+00:00",
     "summary": "מחפשים עבודה בהייטק? אם אתם רוצים להתקדם לתפקיד הבא שלכם, אז הגעתם למקום הנכון: כאן תמצאו את המשרות הכי חמות שהרגע נפתחו, עברו את הסינון שלנו ומוגשות לכם בזריזות, לפני שייעלמו. לכם נותר רק לרענן את הקו\"ח ולהגיש מועמדות. את החברות המגייסות תוכלו להכיר לעומק ב-Geektime Insider. אתם מוזמנים לקרוא את הסיפור של כל חברה […] The post יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע appeared first on"
    },
    {
     "ref": "geektime#9",
     "title": "מנכ\"ל אלביט מכר מניות בכמעט 100 מיליון דולר",
     "published": "2026-12-29T14:03:21+00:00",
     "summary": "אם רצינו עוד הוכחה למקום הבולט וההצלחה של הדיפנס-טק הישראלי, הדיווח האחרון של אלביט לרשות ניירות הערך האמריקאית מספק אותה ובגדול. זה קורה כששמונה מבכירי החברה מימשו בימים האחרונים אופציות ומניות בהיקף מצטבר של כ-176 מיליון דולר, שהם כ-580 מיליון שקל. כמעט 100 מיליון דולר למנכ\"ל נשיא ומנכ\"ל Elbit, בצלאל מכליס, מכר מניות בכ-97.6 מיליון […] The post מנכ\"ל אלביט מכר מניות בכמעט 100 מיליון דולר appeare"
    },
    {
     "ref": "geektime#10",
     "title": "אנת'רופיק מתנצלת על כלי המעקב שהחביאה בקלוד וחושפת עליו פרטים חדשים",
     "published": "2026-12-29T12:00:25+00:00",
     "summary": "חשבתם שברחתם מכלי המעקב של אנת'רופיק כשאתם משתמשים בקלוד בסמארטפון? תחשבו שוב. אחרי הסערה סביב Umber Finch בדסקטופ, החברה יוצאת בהודעה חריגה, מתנצלת וחושפת שגם אפליקציות המובייל לא נשארו מחוץ ל\"ניסוי\" שלה – אבל משאירה לא מעט שאלות פתוחות. ומה בדיוק אספתם מהטלפון שלנו? אחרי שעובד באנת'רופיק הגיב ב-X לסערה הראשונית סביב גילויו של Umber […] The post אנת'רופיק מתנצלת על כלי המעקב שהחביאה בקלוד וחושפת "
    },
    {
     "ref": "geektime#11",
     "title": "\"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות שלו בחינם",
     "published": "2026-12-29T10:16:28+00:00",
     "summary": "נראה שהתחום הראשון שהשתנה מקצה לקצה בעקבות מהפכת ה-AI הוא תחום התכנות. דווקא מי שהחזיקו בידע שבנה את המערכות המתוחכמות ביותר גילו שהם כבר לא המחזיקים הבלעדיים בו, והתפקיד של המתכנת הקלאסי נאלץ לעבור אבולוציה מהירה מאוד – לא פעם לבייביסיטרים של קלוד קוד או Cursor ולמאשרים אוטומטיים לאמיצים ביניהם. אם אתם מחפשים עוד עדות […] The post \"אין כבר טעם בלימוד תכנות מעשי\": רן בר-זיק משחרר את ספרי התכנות של"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "WhatsApp's metadata collection undermines end-to-end encryption",
     "published": "2026-12-31T06:05:35+00:00",
     "summary": "Article URL: https://symbolic.software/blog/2026-12-30-whatsapp/ Comments URL: https://news.ycombinator.com/item?id=51129195 Points: 174 # Comments: 50"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Computer, Please",
     "published": "2026-12-31T01:19:32+00:00",
     "summary": "Article URL: https://computerplease.dev/ Comments URL: https://news.ycombinator.com/item?id=51127216 Points: 199 # Comments: 60"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Cryptographic Algorithm Transitions",
     "published": "2026-12-30T22:47:32+00:00",
     "summary": "https://www.reuters.com/business/finance/after-weeks-specula... Comments URL: https://news.ycombinator.com/item?id=51125724 Points: 579 # Comments: 357"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "USG Follow-Up Joint Statement on Post Quantum Cryptography",
     "published": "2026-12-30T22:10:02+00:00",
     "summary": "Article URL: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/ Comments URL: https://news.ycombinator.com/item?id=51125217 Points: 208 # Comments: 77"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "BBB(3, 3) > 10 ↑↑↑ 3",
     "published": "2026-12-30T22:09:49+00:00",
     "summary": "Article URL: https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html Comments URL: https://news.ycombinator.com/item?id=51125212 Points: 168 # Comments: 50"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "RSS is the modern web at a more sensible pace",
     "published": "2026-12-30T20:12:23+00:00",
     "summary": "Article URL: https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html Comments URL: https://news.ycombinator.com/item?id=51123718 Points: 412 # Comments: 161"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Terminal Graphics Kit",
     "published": "2026-12-30T19:51:05+00:00",
     "summary": "Article URL: https://www.tgk.dev/ Comments URL: https://news.ycombinator.com/item?id=51123381 Points: 188 # Comments: 96"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Down the USB-C rabbit hole",
     "published": "2026-12-30T17:21:28+00:00",
     "summary": "Article URL: https://chuck.is/usb-c/ Comments URL: https://news.ycombinator.com/item?id=51121362 Points: 428 # Comments: 245"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Ladybird is now available for Windows",
     "published": "2026-12-30T16:50:14+00:00",
     "summary": "Article URL: https://ladybird.org/posts/windows-alpha/ Comments URL: https://news.ycombinator.com/item?id=51120999 Points: 1138 # Comments: 525"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Vegetables are now half as nutritious than 60 years ago?",
     "published": "2026-12-30T16:38:42+00:00",
     "summary": "Article URL: https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html Comments URL: https://news.ycombinator.com/item?id=51120890 Points: 366 # Comments: 177"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "How LLMs work, an intuitive and visual guide",
     "published": "2026-12-30T16:38:29+00:00",
     "summary": "Article URL: https://www.jonathanlhuang.com/llms/ Comments URL: https://news.ycombinator.com/item?id=51120884 Points: 1017 # Comments: 218"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Shrooms.md – recreational drugs for your agent",
     "published": "2026-12-30T16:34:35+00:00",
     "summary": "Article URL: https://github.com/xraymemory/shrooms.md Comments URL: https://news.ycombinator.com/item?id=51120843 Points: 558 # Comments: 164"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Why I love Julia",
     "published": "2026-12-30T09:22:20+00:00",
     "summary": "Article URL: https://blog.ofdisorder.de/blogs/006.html Comments URL: https://news.ycombinator.com/item?id=51116563 Points: 165 # Comments: 71"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "11 Engineering Milestones to Expect in 2027",
     "published": "2026-12-30T15:00:03+00:00",
     "summary": "Sunlike Fusion Reactors Practical fusion reactors have been an elusive goal for decades. But in 2027, two test facilities may finally demonstrate net energy generation. In Devens, Mass., Commonwealth Fusion Systems plans to switch on its Sparc test reactor. If successful, it will be the first fusion reactor from a commercial company to reach this milestone. Meanwhile, the Chinese Academy of Scienc"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Top Tech 2027",
     "published": "2026-12-30T13:51:35+00:00",
     "summary": "2026 will go down as one of the weirder years in tech. On the doorstep of 2027, nobody is quite sure what to expect. But let’s make a few predictions nonetheless. Much of the activity this year will revolve around either keeping the AI boom going—like power-grid-aware data centers and faster and cheaper AI models—or countering flagrant AI abuse, such as California’s rules to thwart deepfakes. Expe"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "AI Speeds Up Fab Investigations, but Engineers Still Determine the Root Cause",
     "published": "2026-12-29T23:09:36+00:00",
     "summary": "This article is brought to you by Spotfire . Root-cause analysis (RCA) of a yield excursion costs more the longer the investigation runs. Fabs usually detect an excursion quickly and contain the suspect lots or tools, but containment is not diagnosis. While the cause remains unconfirmed, containment stays broad, more wafers are at risk, suspect equipment stays idle, and recovery is delayed. A typi"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Teen Mentors Open the Door to STEM Research",
     "published": "2026-12-29T19:00:03+00:00",
     "summary": "Seventh-grader Tejaswini Adivi stood in front of a crowded Stata Center room in October and presented a research paper she’d co-authored on axonal degeneration at the IEEE MIT Undergraduate Research Technology Conference . Her mentor and co-author, 10th-grader Diana Soltani, presented with her. The two met through Next in Research (NIR), a free, student-led program launched in April that matches m"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Who Gets the Moon’s Radio Spectrum?",
     "published": "2026-12-29T15:00:03+00:00",
     "summary": "In October and November of 2027, representatives from an expected 160 or so countries will meet in Shanghai to parcel out radio frequencies for different applications— on Earth , and now on the moon, too. They’ll gather at the International Telecommunication Union ’s World Radiocommunication Conference 2027 (WRC-27), the latest in a line of radio gatherings tracing back more than a century. These "
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#9",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Job titles of the future: Neural implant trainer",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "One morning in the summer of 2023, Nicholas Card sat down for the first of 84 training sessions with Casey Harrell, a climate activist whose speech was greatly impaired by amyotrophic lateral sclerosis (ALS). Days earlier, surgeons had implanted four microelectrode arrays in Harrell’s speech motor cortex, positioned to record commands his body could no…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Here are the climate highs and lows of 2026",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Covering climate change in any given year requires making sense of a mishmash of advances and setbacks. We’re constantly bombarded with news of technological breakthroughs, market stumbles, policy progress, and worsening climate impacts. But 2026 was a particularly whiplash-inducing year. Renewable power smashed records around the world, and support for climate action is growing in…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Roundtables: Unveiling the 10 Breakthrough Technologies of 2027",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Tuesday, January 12, 2027 Each year, MIT Technology Review publishes an annual list of the top ten breakthrough technologies that will have the greatest impact on how we live and work in the future. Join editor in chief Mat Honan, executive editor Amy Nordrum, and senior editorial director Corinne Iozzio for a first look at…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "How will we know when we’ve found life beyond Earth?",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. Fifty years ago, an ungainly robot stood alone on the cold dry plains of Mars’s Chryse Planitia, extended its sampler arm, and scooped up a…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Four predictions for cybersecurity in 2027",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "In the final stretch of 2026, it seemed like every day brought news of another outage, breach, vulnerability, or cyberattack. Not even the world’s biggest companies or government agencies were immune. Over a single week in November, outages related to software updates—some rushed out to fix AI-discovered flaws—hit Microsoft, Amazon Web Services, JPMorgan Chase, Apple,…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "This invisible light could make indoor air safer",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "Hitching a ride on a microscopic respiratory particle, an influenza virus ventures from an infected person’s lungs. Before anyone else breathes it in, an air filter might capture it, ventilation might carry it outside, or—if new disease-zapping lamps catch on—a beam of invisible ultraviolet light could kill it. These lamps, which use a light called…"
    },
    {
     "ref": "mit_tech_review#6",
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
     "title": "Quoting Helen Toner",
     "published": "2026-12-30T12:44:22+00:00",
     "summary": "If Google's model weights were not stolen, they should make that crystal clear immediately. The current announcement makes it sound like the weights might indeed have been taken, which would be the first known case of this happening to a leading AI company. — Helen Toner , responding to Google's frustratingly vague announcement Unauthorized exfiltration from a testing environment Tags: ai-ethics ,"
    },
    {
     "ref": "simon_willison#1",
     "title": "Jarvis",
     "published": "2026-12-30T01:28:11+00:00",
     "summary": "Using OpenAI's Skydive to voice control Bambu Studio on my Mac, describing a simple 3D object out loud which it then models and sends to the printer , is the most Tony Stark Jarvis experience I've ever had. Tags: generative-ai , openai , 3d-printing , ai , llms"
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Amos Wenger",
     "published": "2026-12-30T01:19:23+00:00",
     "summary": "I did enjoy writing code by hand, just like I enjoyed arguing over the merits of zero-based indexing over one-based indexing, in my twenties. Your mileage may vary: you’re entitled to your own deeply held convictions no matter your age. For me, it feels like I’ve graduated to a new level of agency. I never wanted to be a software engineer, or an artisanal coder. As a kid? I wanted to be an invento"
    },
    {
     "ref": "simon_willison#3",
     "title": "Datasette video advent calendar retrospective",
     "published": "2026-12-29T20:24:35+00:00",
     "summary": "From December 1st to 25th I published a short daily video illustrating one of the features that we added to the Datasette ecosystem of tools over the course of 2026. I recorded 22 of these videos and Alex Garcia made the other 3. Here's a retrospective on the Datasette advent calendar project. Project goals Big feature launches Alex Garcia's video contributions Recording and editing the videos Usi"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The EPA won’t pull the plug on its online archive just yet",
     "published": "2026-12-30T22:59:07+00:00",
     "summary": "After initially setting a December 31st deadline to shutter its searchable web archive , the Environmental Protection Agency (EPA) now says it's going to keep the repository of tens of thousands of historical records alive for now. Dozens of health and environmental groups opposed plans to retire the archive, which scientists and advocates rely on […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Trump signs ban on prediction market gambling involving war and death",
     "published": "2026-12-30T18:25:25+00:00",
     "summary": "On Tuesday night, the White House announced that the president has signed new legislation widening the bans on what contracts Commodity Futures Trading Commission (CFTC)-registered prediction markets like Kalshi and Polymarket can offer. The CFTC had the power to block wagers on activities determined to be against the public interest, but backers have said the […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Snapchat will add a 90-minute time limit for teens as part of child safety settlement",
     "published": "2026-12-30T15:23:46+00:00",
     "summary": "Snapchat has agreed to implement a 90-minute daily time limit for teens, nighttime restrictions, and new controls over its algorithmic feed as part of the child safety settlement it reached with states across the US. In an announcement on Wednesday, Snapchat says it will pay $350 million to the 39 states and territories that are […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Google’s Gemini AI code breach is being investigated by the FBI",
     "published": "2026-12-30T14:28:47+00:00",
     "summary": "The FBI is reportedly investigating the cyberattack against Google that enabled hackers to steal code from two recently released Gemini AI models. Citing \"a person familiar with the matter,\" the Financial Times reports that Google is working with the agency to resolve the incident, though the extent of what was stolen from the Gemini 4 […]"
    },
    {
     "ref": "the_verge#4",
     "title": "SwitchBot’s new AI Art Frame made me rethink color E Ink",
     "published": "2026-12-30T14:00:00+00:00",
     "summary": "Ihave never been a big fan of color E Ink displays. I love artwork and photographs with rich, vibrant colors, and E Ink's muted palette has never appealed to me. But after spending some time with SwitchBot's second-generation Art Frame, I'm slowly coming around. Not only was I struck by how much some of the […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Nvidia funded an explosion of AI companies — now it might leave them hanging",
     "published": "2026-12-30T13:00:00+00:00",
     "summary": "Neoclouds, the companies that buy Nvidia chips and rent the compute to companies developing and running AI models, are poised for a tumultuous 2027. The industry was built with a great deal of support from Nvidia. The chipmaker has invested in neoclouds such as CoreWeave, Crusoe, Lambda, Nebius, Nscale, GMI Cloud, Volta, and IREN, among […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The year AI hacked it all",
     "published": "2026-12-30T12:00:00+00:00",
     "summary": "2026 was the year of fibermaxxing, Robert Pattinson's omnipresence, and the Knicks' historic championship run. It was also, undoubtedly, the year of AI security disasters - and the people trying to stop them. Starting in April, AI cybersecurity hiccups came fast and furious, with a new headline or disclosure every month, if not every week […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Google pulls yet another Pixel AI feature that it hyped at launch",
     "published": "2026-12-30T11:00:48+00:00",
     "summary": "After making its debut on the Pixel 10 last year, Google is now scrapping the Camera Coach feature that's designed to help you take better photos. In an email sent to Pixel users, Google says Camera Coach will be automatically removed from the Camera app on Pixel 10 and Pixel 11 devices on January 31st, […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Trump’s strikes on Cuba put key energy shipping routes at risk",
     "published": "2026-12-29T23:24:45+00:00",
     "summary": "The Trump administration's attacks on Cuban military facilities this week suddenly thrust the security of major oil and gas shipping lanes into question. The US is the world's biggest exporter of liquefied natural gas (LNG) used for electricity and heating, and nearly all of it leaves from the Gulf Coast and passes near Cuba. The […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work",
     "published": "2026-12-29T22:44:41+00:00",
     "summary": "Alexandr Wang, Meta's 29-year-old AI chief, told a room of startup founders at a private event this year that the AI his company and others are developing would \"obviously\" outrun their capabilities at some point, reports The New York Times. In a recording obtained by the paper, he said, \"We're such retards. Humans are so […]"
    }
   ]
  }
 ]
}
</input>