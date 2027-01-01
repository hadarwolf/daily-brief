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
     "title": "Amazon's “indigenous breads,” thought to be a fungus, were actually bread",
     "published": "2026-12-31T13:00:55+00:00",
     "summary": "Misidentified as fungus, humans apparently prepared them and stored them in the soil."
    },
    {
     "ref": "ars_technica#1",
     "title": "The best cars Ars Technica drove in 2026",
     "published": "2026-12-31T12:00:03+00:00",
     "summary": "Here are the vehicles that pushed our buttons this year—in a good way."
    },
    {
     "ref": "ars_technica#2",
     "title": "Do drummers face higher death risk? An analysis of the Spinal Tap curse",
     "published": "2026-12-30T21:07:58+00:00",
     "summary": "\"Dozens of people spontaneously combust each year; it's just not widely reported.\""
    },
    {
     "ref": "ars_technica#3",
     "title": "The Trump Administration doesn't have a science policy; it has four",
     "published": "2026-12-30T20:12:33+00:00",
     "summary": "The administration's approach to science is even more confused than it needs to be."
    },
    {
     "ref": "ars_technica#4",
     "title": "Customers paid the price for smart gadget companies’ growing pains in 2026",
     "published": "2026-12-30T13:00:27+00:00",
     "summary": "Op-ed: A fridge should keep food cold, even without the latest software."
    },
    {
     "ref": "ars_technica#5",
     "title": "Prediction markets in 2026: We don't offer gambling. Judges: Yes you do.",
     "published": "2026-12-30T12:00:04+00:00",
     "summary": "One court after another rejects claim that sports event contracts aren't gambling."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "פרשת ההונאות בפייסבוק: בנק לאומי לוקח את מטא לבית המשפט העליון",
     "published": "2026-12-31T17:12:35+00:00",
     "summary": "לא כך ציפו לבלות את סוף השנה האזרחית במחלקה המשפטית של מטא… רק לפני שבועיים הוציא בית הדין לתחרות צו מניעה ארעי נגד מטא, לאחר שזו חסמה את הפעילות של Instinct, סוכן ה-AI הסופר-פופולרי בישראל, בוואטסאפ. בהמשך הגיעה מטא להסכמות עם רשות התחרות והסוכן חזר לפעילות. אבל אם נדמה לכם שכאן הסתיימו כאבי הראש של […] The post פרשת ההונאות בפייסבוק: בנק לאומי לוקח את מטא לבית המשפט העליון appeared first on גיקט"
    },
    {
     "ref": "geektime#1",
     "title": "לא שוב! חוקר גילה עוד כלי מעקב בקלוד",
     "published": "2026-12-31T15:39:31+00:00",
     "summary": "אחרי שבוע סוער במיוחד והתנצלות פומבית על איסוף מידע ממחשבי המשתמשים, באנת'רופיק רק רצו לסגור את 2026 בשקט. אלא שהסערה שלחה חוקר AI לחטט בקובצי ה-cache של קלוד על המק שלו – ושם הוא גילה שחברה חיצונית קיבלה מידע שהעדיף לשמור לעצמו. מה הקשר בין ויטמין B12 להונאות ברשת? \"כבר הפסקתי להשתמש בקלוד, אבל עכשיו […] The post לא שוב! חוקר גילה עוד כלי מעקב בקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "הישראלים אמרו השנה ביי לפלסטיק ושלום לקלוד",
     "published": "2026-12-31T11:00:20+00:00",
     "summary": "כמה כלי AI יושבים לכם היום על כרטיס האשראי? אם התשובה היא \"יותר מאחד\", אתם כנראה חלק מהמגמה שהקפיצה השנה את ההוצאות של הישראלים פי שלושה. נתונים חדשים על הוצאות האשראי של הישראלים ב-2026 חושף מהפך מפתיע בקרב בין ChatGPT לקלוד, וגם מגלה למה כשאנחנו כבר שולפים את הפלסטיק בקופה – זה עולה לנו יותר. […] The post הישראלים אמרו השנה ביי לפלסטיק ושלום לקלוד appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#3",
     "title": "אחרי הבוקר הזה אתם תתחילו לחשוב מחדש על SDLC",
     "published": "2026-12-31T09:39:10+00:00",
     "summary": "כבר השקעתם בכלי AI לצוותי הפיתוח, אבל האם אתם יודעים לומר מה השתנה בעקבותיהם? האם המשימות באמת מתקדמות מהר יותר, האם צווארי הבקבוק נעלמו או פשוט עברו למקום אחר, והאם התפוקה הנוספת שווה משהו בשורה התחתונה? לצד ההתלהבות מהיכולות החדשות, ארגוני פיתוח נדרשים לבחון מחדש לא רק את הכלים שהם מאמצים, אלא גם את הדרך […] The post אחרי הבוקר הזה אתם תתחילו לחשוב מחדש על SDLC appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "החברה שבה השקיע סם אלטמן רוצה להחזיר את רובוטי המשלוחים לתל אביב. יש רק בעיה אחת",
     "published": "2026-12-31T09:11:01+00:00",
     "summary": "כמעט קשה לזכור, אבל בתחילת העשור הנוכחי קרה בישראל משהו מפתיע יחסית בתחום המשלוחים, כאשר רובוטים אוטונומיים החלו לבצע משלוחים ברחובות תל אביב. ביולי 2022, בעקבות ציוץ שהפך לוויראלי בטוויטר (היי, אז זה עוד לא היה X), הודיעה העירייה שעצרה את פעילות הרובוטים. מאז אנחנו תלויים בשליחים בשר-ודם-וקטנועים-על-המדרכה בשביל כל משלוח. עכשיו, כארבע שנים וחצי […] The post החברה שבה השקיע סם אלטמן רוצה להחזיר את"
    },
    {
     "ref": "geektime#5",
     "title": "מאסק מודה: אימנו את גרוק על חשבון קלוד של אנת'רופיק",
     "published": "2026-12-31T08:02:51+00:00",
     "summary": "כשמהנדסי טסלה גילו בחודש שעבר שהגישה שלהם לקלוד נחסמה מהרגע להרגע, הם אולי חשבתו בהתחלה שמדובר בתקלה או איזה סכסוך מסחרי. אבל תחקיר חדש של הניו יורק טיימס חושף סיפור אחר לגמרי – כזה שמתחיל בחברה אחרת של מאסק, עובר דרך עקיפת חסימות ומגיע עד למאגרי האימון של גרוק. רצו מיליון דוגמאות, נעצרו ב-100 אלף […] The post מאסק מודה: אימנו את גרוק על חשבון קלוד של אנת'רופיק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "מי צריך מנכ\"לית כשיש AI? חברה אחת החליטה לבדוק",
     "published": "2026-12-30T16:58:43+00:00",
     "summary": "\"ה-AI בדרך לקחת את העבודה שלכם. הוא אפילו בדרך לעבודה שלי\", כתב לפני שנה וחצי מיכה קאופמן, מנכ\"ל פייבר הישראלית, במייל ששלח לעובדי החברה. מאז שמענו לא מעט מנכ\"לים שמספרים איך בזכות ה-AI הם יכולים לוותר על גיוס של עובדים חדשים, וחלקם אף התגאו במספר העובדים שכבר החליפו בעזרת כלי AI. עכשיו מגיעה חברה אוסטרלית […] The post מי צריך מנכ\"לית כשיש AI? חברה אחת החליטה לבדוק appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "רשמי: MKBHD קיבל את המונית האוטונומית של טסלה, ואתם יודעים מה זה אומר",
     "published": "2026-12-30T14:58:09+00:00",
     "summary": "אני לא יודע מה איתכם, אבל כשאני מזמין לעצמי מוצר מאמזון או מכל אתר אחר, אני לא יכול לחכות שהוא יגיע אליי. גם אם זו חבילה של \"סקראב דדי\", אני בודק את הסטטוס של המשלוח כאילו מדובר בכליה להשתלה שבדרך אליי. אבל יש מישהו שהזמין לעצמו מתנה בעשרות אלפי דולרים, ונראה שממש, אבל ממש לא […] The post רשמי: MKBHD קיבל את המונית האוטונומית של טסלה, ואתם יודעים מה זה אומר appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#8",
     "title": "הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם",
     "published": "2026-12-30T09:43:17+00:00",
     "summary": "רוב צוותי הפיתוח הגיעו לרמת הטמעה כמעט מושלמת של AI בתהליכי העבודה: הם כותבים איתו קוד, מבצעים בדיקות ותיעוד, ובאופן כללי יש תחושה שקצב העבודה טס לשמיים. אבל כשההנהלה מחפשת את השיפור בלוחות הזמנים, בעלויות ובאיכות העבודה, התמונה פחות ברורה. יש לזה הסבר פשוט: חברת Faros AI ניתחה נתונים של יותר מ-10,000 מפתחים, וגילתה שצוותים […] The post הטמעתם AI בפיתוח אבל עדיין לא רואים שיפור? המפגש הזה בשבילכם "
    },
    {
     "ref": "geektime#9",
     "title": "בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא",
     "published": "2026-12-30T08:43:35+00:00",
     "summary": "\"אני לא מבין למה שמישהו שמאמין ש-AI יחסל את רוב המשרות ויהפוך את האנושות לרלוונטית הרבה פחות ימהר לבנות את העתיד הזה\". את הדברים הללו כתב באוגוסט האחרון מארק צוקרברג, מנכ\"ל ומייסד מטא, במניפסט שפרסם. מתברר שבאותו קיץ בדיוק, מי שצוקרברג בחר שיעמוד בראש חטיבת ה-AI שלו סיפק תשובה די מעניינת לשאלה הזאת. גם את […] The post בני האדם כאלה מפגרים, ה-AI ינצח: ההקלטה הסודית שמביכה את מטא appeared first on ג"
    },
    {
     "ref": "geektime#10",
     "title": "הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה",
     "published": "2026-12-30T07:46:22+00:00",
     "summary": "מאז שמהפכת ה-AI הגיעה בחסות השקת ChatGPT, נדמה שגוגל מוצאת את עצמה שוב ושוב משתרכת מאחורי המתחרות, שמכתיבות את הקצב ואת הטרנדים החדשים בתחום. עכשיו, סוף סוף, נראה שגוגל יכולה לרשום לזכותה רגע מכונן שבו היא מקדימה את כל המתחרות הגדולות. זה קורה כשהיא מדווחת על אחד המקרים הראשונים בהם האקר הצליח לגנוב את הקוד […] The post הפדיחה של גוגל: האקר גנב את הקוד של Gemini והיא לא עונה על השאלה הכי חשובה app"
    },
    {
     "ref": "geektime#11",
     "title": "אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית",
     "published": "2026-12-30T06:42:25+00:00",
     "summary": "אקזיט חדש, רגע לפני סוף 2026. חברת הסייבר האמריקאית Entrust הודיעה אמש (ג') כי רכשה את הסטארטאפ הישראלי PlainID, המפתח מערכת לניהול הרשאות בארגונים. החברות לא חשפו את סכום הרכישה, אך על פי הערכות מדובר בעסקה של כ-200 מיליון דולר. \"למי מותר לגשת למה\" הרעיון ל-PlainID נולד כשאורן אוחיון הראל שימש כסגן מנהל אבטחת המידע […] The post אקזיט אחרון ל-2026: הסטארטאפ PlainID נרכש על ידי חברה אמריקאית appear"
    },
    {
     "ref": "geektime#12",
     "title": "יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע",
     "published": "2026-12-30T06:00:26+00:00",
     "summary": "מחפשים עבודה בהייטק? אם אתם רוצים להתקדם לתפקיד הבא שלכם, אז הגעתם למקום הנכון: כאן תמצאו את המשרות הכי חמות שהרגע נפתחו, עברו את הסינון שלנו ומוגשות לכם בזריזות, לפני שייעלמו. לכם נותר רק לרענן את הקו\"ח ולהגיש מועמדות. את החברות המגייסות תוכלו להכיר לעומק ב-Geektime Insider. אתם מוזמנים לקרוא את הסיפור של כל חברה […] The post יבש בלינקדאין? קבלו 6 משרות חדשות שהתפרסמו אצלנו הרגע appeared first on"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "What Do People Do All Day?",
     "published": "2026-12-31T23:45:18+00:00",
     "summary": "Article URL: https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/ Comments URL: https://news.ycombinator.com/item?id=51140369 Points: 253 # Comments: 213"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Tattle HN: Opus 5.5 is aggressivly checking licenses",
     "published": "2026-12-31T22:33:02+00:00",
     "summary": "Suddenly Opus 5.5 is aggressively checking licenses and refuses to violate any licenses. For example it refuses to touch minimax h3 since its license states its not allowed in the USA. I removed any potential steering that might be causing this but it still happens and code and steering (AGENTS.md / CLAUDE.md) is being written that causes other agents to enforce this. I didn't ask for these update"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Ask HN: Good Alternatives to Claude?",
     "published": "2026-12-31T22:05:00+00:00",
     "summary": "OK, after recent events, I guess I'm going to deClaude. Unfortunate, as I really liked Opus 5.5 in the first month or two when it came out, but it's now borderline unusable; it makes too many weird changes on its own, for \"safety\" or just for the sake of what it considers improvement or whatever, without telling me about it or telling me very little. And that's without getting into the recent priv"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Grok 5",
     "published": "2026-12-31T20:43:39+00:00",
     "summary": "Article URL: https://spacexsi.com/news/grok-5 Comments URL: https://news.ycombinator.com/item?id=51138528 Points: 765 # Comments: 551"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "River-1-Base: 2.66T-parameter open-weight model",
     "published": "2026-12-31T18:35:42+00:00",
     "summary": "Article URL: https://river.ai/river-1-base Comments URL: https://news.ycombinator.com/item?id=51136885 Points: 650 # Comments: 160"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Nimony 6.0.0 – The final evolution of Nim",
     "published": "2026-12-31T16:39:45+00:00",
     "summary": "Article URL: https://nimony.org/version_6_0_0.html Comments URL: https://news.ycombinator.com/item?id=51135159 Points: 156 # Comments: 48"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Claude Sift Beacon Evidence",
     "published": "2026-12-31T16:22:24+00:00",
     "summary": "https://x.com/DavidRBellamy/status/2138458339247833340 Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain : https://www.tomshardware.com/tech-industry/cyber-security/cl... Comments URL: https://news.ycombinator.com/item?id=51134890 Points: 715 # Comments: 545"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "ChatGPT Desktop uploads local code with training and analytics off",
     "published": "2026-12-31T15:01:25+00:00",
     "summary": "https://github.com/openai/codex/issues/71902 https://x.com/thsottiaux/status/2138705110570336332 Comments URL: https://news.ycombinator.com/item?id=51133672 Points: 1341 # Comments: 473"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "\"Good Enough\" Local Inference on Mac",
     "published": "2026-12-31T14:04:36+00:00",
     "summary": "Article URL: https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/ Comments URL: https://news.ycombinator.com/item?id=51132881 Points: 254 # Comments: 148"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Performance Prompts",
     "published": "2026-12-31T12:15:39+00:00",
     "summary": "Article URL: https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html Comments URL: https://news.ycombinator.com/item?id=51131787 Points: 325 # Comments: 56"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Engineer Turns Basic Computer Science Into a Family Board Game",
     "published": "2026-12-31T19:00:02+00:00",
     "summary": "Around 2002, Allan Pincus wanted to play a computer game with his young son, Jared . The family PC would allow only one person to play at a time, though, so Pincus made an offhand wish. ALLAN PINCUS EMPLOYER: Bank of America in Hopewell, N.J. JOB TITLE: Vice president of global technology MEMBER GRADE: Member ALMA MATERS: Drexel University, Philadelphia National Technological University, Fort Coll"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Here’s to a Year of Innovating Interestingly",
     "published": "2026-12-31T14:00:03+00:00",
     "summary": "I’ve been seeing a lot of live comedy lately. By “a lot,” I mean three shows in the last two months, which is more than the sum total in my life up to now. Why comedy? Because these are weird, often troubling times, and I’m choosing to laugh instead of cry, or collapse, or binge-watch whatever. At last night’s show, generational rifts were a rich source of humor. Alpha, Z, millennials, X. As a lat"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "11 Engineering Milestones to Expect in 2027",
     "published": "2026-12-30T15:00:03+00:00",
     "summary": "Sunlike Fusion Reactors Practical fusion reactors have been an elusive goal for decades. But in 2027, two test facilities may finally demonstrate net energy generation. In Devens, Mass., Commonwealth Fusion Systems plans to switch on its Sparc test reactor. If successful, it will be the first fusion reactor from a commercial company to reach this milestone. Meanwhile, the Chinese Academy of Scienc"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Top Tech 2027",
     "published": "2026-12-30T13:51:35+00:00",
     "summary": "2026 will go down as one of the weirder years in tech. On the doorstep of 2027, nobody is quite sure what to expect. But let’s make a few predictions nonetheless. Much of the activity this year will revolve around either keeping the AI boom going—like power-grid-aware data centers and faster and cheaper AI models—or countering flagrant AI abuse, such as California’s rules to thwart deepfakes. Expe"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "AI Speeds Up Fab Investigations, but Engineers Still Determine the Root Cause",
     "published": "2026-12-29T23:09:36+00:00",
     "summary": "This article is brought to you by Spotfire . Root-cause analysis (RCA) of a yield excursion costs more the longer the investigation runs. Fabs usually detect an excursion quickly and contain the suspect lots or tools, but containment is not diagnosis. While the cause remains unconfirmed, containment stays broad, more wafers are at risk, suspect equipment stays idle, and recovery is delayed. A typi"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Teen Mentors Open the Door to STEM Research",
     "published": "2026-12-29T19:00:03+00:00",
     "summary": "Seventh-grader Tejaswini Adivi stood in front of a crowded Stata Center room in October and presented a research paper she’d co-authored on axonal degeneration at the IEEE MIT Undergraduate Research Technology Conference . Her mentor and co-author, 10th-grader Diana Soltani, presented with her. The two met through Next in Research (NIR), a free, student-led program launched in April that matches m"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Who Gets the Moon’s Radio Spectrum?",
     "published": "2026-12-29T15:00:03+00:00",
     "summary": "In October and November of 2027, representatives from an expected 160 or so countries will meet in Shanghai to parcel out radio frequencies for different applications— on Earth , and now on the moon, too. They’ll gather at the International Telecommunication Union ’s World Radiocommunication Conference 2027 (WRC-27), the latest in a line of radio gatherings tracing back more than a century. These "
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#9",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "How Copenhagen charts a path forward for clean shipping",
     "published": "2026-12-31T10:00:00+00:00",
     "summary": "Denmark ranks among the top five countries in the Climate Change Performance Index, which tracks nations’ efforts to mitigate warming. But international transport—including shipping—is one of the Scandinavian nation’s largest industries, and it’s a notoriously dirty sector, accounting for 57% of the country’s emissions. Waves spray up the sides of the banana-yellow electric ferry as…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Job titles of the future: Neural implant trainer",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "One morning in the summer of 2023, Nicholas Card sat down for the first of 84 training sessions with Casey Harrell, a climate activist whose speech was greatly impaired by amyotrophic lateral sclerosis (ALS). Days earlier, surgeons had implanted four microelectrode arrays in Harrell’s speech motor cortex, positioned to record commands his body could no…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Here are the climate highs and lows of 2026",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Covering climate change in any given year requires making sense of a mishmash of advances and setbacks. We’re constantly bombarded with news of technological breakthroughs, market stumbles, policy progress, and worsening climate impacts. But 2026 was a particularly whiplash-inducing year. Renewable power smashed records around the world, and support for climate action is growing in…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Roundtables: Unveiling the 10 Breakthrough Technologies of 2027",
     "published": "2026-12-30T10:00:00+00:00",
     "summary": "Tuesday, January 12, 2027 Each year, MIT Technology Review publishes an annual list of the top ten breakthrough technologies that will have the greatest impact on how we live and work in the future. Join editor in chief Mat Honan, executive editor Amy Nordrum, and senior editorial director Corinne Iozzio for a first look at…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "How will we know when we’ve found life beyond Earth?",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. Fifty years ago, an ungainly robot stood alone on the cold dry plains of Mars’s Chryse Planitia, extended its sampler arm, and scooped up a…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "Four predictions for cybersecurity in 2027",
     "published": "2026-12-29T10:00:00+00:00",
     "summary": "In the final stretch of 2026, it seemed like every day brought news of another outage, breach, vulnerability, or cyberattack. Not even the world’s biggest companies or government agencies were immune. Over a single week in November, outages related to software updates—some rushed out to fix AI-discovered flaws—hit Microsoft, Amazon Web Services, JPMorgan Chase, Apple,…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Quoting Ben Collins",
     "published": "2027-01-01T01:39:12+00:00",
     "summary": "The best New Years Resolution I ever had was the year when I vowed if an article, song, joke, painting, TV show, movie, or anything moved me in some new or real way, I'd make a real effort to reach out to that person and let them know it made my life better. Many responded. It always made their day. A lot of people assume people making stuff are constantly getting drowned in compliments. It's actu"
    },
    {
     "ref": "simon_willison#1",
     "title": "unkernel",
     "published": "2026-12-31T23:47:39+00:00",
     "summary": "unkernel unkernel describes itself as \"a real Linux kernel, compiled to WebAssembly\". It's a new project from Pooya Parsa , who has serious open source credentials as maintainer/creator of Nitro , H3 , and UnJS . I've previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer where unkernel offers a smaller and faster mechanism where syscalls ar"
    },
    {
     "ref": "simon_willison#2",
     "title": "Grok 5 and River-1-Base",
     "published": "2026-12-31T23:33:36+00:00",
     "summary": "It's the last day of 2026 and two separate labs are rushing out one last model. SpaceX Super Intelligence (they embraced the \"SI\" embarrassment by renaming from SpaceXSI earlier this year - the name switched in their Terms of Service on October 12th ) just announced Grok 5 . Their internal benchmarks rank it highly: On real world SpaceX and Tesla engineering benchmarks, Grok 5 exceeds all publicly"
    },
    {
     "ref": "simon_willison#3",
     "title": "Quoting Helen Toner",
     "published": "2026-12-30T12:44:22+00:00",
     "summary": "If Google's model weights were not stolen, they should make that crystal clear immediately. The current announcement makes it sound like the weights might indeed have been taken, which would be the first known case of this happening to a leading AI company. — Helen Toner , responding to Google's frustratingly vague announcement Unauthorized exfiltration from a testing environment Tags: ai-ethics ,"
    },
    {
     "ref": "simon_willison#4",
     "title": "Jarvis",
     "published": "2026-12-30T01:28:11+00:00",
     "summary": "Using OpenAI's Skydive to voice control Bambu Studio on my Mac, describing a simple 3D object out loud which it then models and sends to the printer , is the most Tony Stark Jarvis experience I've ever had. Tags: generative-ai , openai , 3d-printing , ai , llms"
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Amos Wenger",
     "published": "2026-12-30T01:19:23+00:00",
     "summary": "I did enjoy writing code by hand, just like I enjoyed arguing over the merits of zero-based indexing over one-based indexing, in my twenties. Your mileage may vary: you’re entitled to your own deeply held convictions no matter your age. For me, it feels like I’ve graduated to a new level of agency. I never wanted to be a software engineer, or an artisanal coder. As a kid? I wanted to be an invento"
    },
    {
     "ref": "simon_willison#6",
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
     "title": "What made California storms bad enough to postpone the Rose Parade",
     "published": "2026-12-31T19:24:54+00:00",
     "summary": "California is reeling from unrelenting rain with a series of storms battering the state through New Years' Day. With the National Weather Service (NWS) forecasting \"extreme rainfall amounts potentially bring[ing] life-threathening flash flooding for coastal southern California,\" officials have postponed the annual Rose Parade, which has taken place nearly every January 1st in Pasadena since […]"
    },
    {
     "ref": "the_verge#1",
     "title": "2026: a year in art on The Verge",
     "published": "2026-12-31T13:00:00+00:00",
     "summary": "2026 has been the year of the great data center backlash, the 50th anniversary of Apple, pervert glasses, Mayor Mamdani, and seemingly new AI shake-ups and nonsense every day. We collaborated across The Verge to create a 3D-printed Gadsden snake for a story about 3D-printed guns, and we ate and enjoyed a delicious Trump phone […]"
    },
    {
     "ref": "the_verge#2",
     "title": "2026’s biggest power play",
     "published": "2026-12-31T12:00:00+00:00",
     "summary": "At the start of the year, Meta's new AI data center in rural Louisiana was expected to consume triple the amount of electricity annually that the City of New Orleans uses. Local utility Entergy intended to build three new gas plants to meet the energy demands of the $27 billion project. These plans were more […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Mercedes-AMG GT 55 sounds like a V8, shifts like a supercar, and burns zero gas",
     "published": "2026-12-31T12:00:00+00:00",
     "summary": "At Formula 1's Circuit of the Americas track in Austin, Texas, the 2027 Mercedes-AMG GT 55 4-Door Coupe throbs with the unmistakable menace of AMG's famous 4.0-liter V8. Dialed into its rear-wheel-drive Drift Mode, the Mercedes launches from a start line, laying down stripes of spent rubber like it's auditioning for a role in Grand […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The EPA won’t pull the plug on its online archive just yet",
     "published": "2026-12-30T22:59:07+00:00",
     "summary": "After initially setting a December 31st deadline to shutter its searchable web archive , the Environmental Protection Agency (EPA) now says it's going to keep the repository of tens of thousands of historical records alive for now. Dozens of health and environmental groups opposed plans to retire the archive, which scientists and advocates rely on […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Trump signs ban on prediction market gambling involving war and death",
     "published": "2026-12-30T18:25:25+00:00",
     "summary": "On Tuesday night, the White House announced that the president has signed new legislation widening the bans on what contracts Commodity Futures Trading Commission (CFTC)-registered prediction markets like Kalshi and Polymarket can offer. The CFTC had the power to block wagers on activities determined to be against the public interest, but backers have said the […]"
    }
   ]
  }
 ]
}
</input>