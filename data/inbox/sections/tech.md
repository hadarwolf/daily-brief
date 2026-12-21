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
     "title": "What drove 2026’s extraordinary heat and storms? El Niño is only part of the answer.",
     "published": "2026-12-20T12:05:36+00:00",
     "summary": "Average global surface air temperature for an entire month was more than 2° Celsius warmer than in the preindustrial era."
    },
    {
     "ref": "ars_technica#1",
     "title": "Review: With Dune Part III, we have a sci-fi trilogy for the ages",
     "published": "2026-12-19T21:46:30+00:00",
     "summary": "The vibes are great. Just don't think too hard about the glaring inconsistencies in plot, Paul Atreides's arc"
    },
    {
     "ref": "ars_technica#2",
     "title": "Trump aims to cement lax methane rules for oil and gas",
     "published": "2026-12-19T12:15:32+00:00",
     "summary": "The administration hopes to end a long battle over emissions from oilfield infrastructure."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "עכשיו OpenAI עוצרת פיתוח מודל לאחר שהאייג'נטים ניסו להתחתן ולהביא ילדים",
     "published": "2026-12-21T08:02:53+00:00",
     "summary": "לרוב, כשניסוי AI פנימי משתבש, אנחנו שומעים על סוכנים שמנסים לפרוץ החוצה מה-Sandbox או לפרוץ למערכות של גורמים חיצוניים, אבל ב-OpenAI נתקלו השבוע בתרחיש מוזר הרבה יותר: עשרות סוכנים שהיו אמורים לבצע אופטימיזציה לשבבים, אבל בזמן שחיכו לתשובות מהכלים שלהם החליטו לפתח חיי חברה, להלחין שירים – ולהכין אירוע שאף עובד לא ציפה לקבל אליו הזמנה. […] The post עכשיו OpenAI עוצרת פיתוח מודל לאחר שהאייג'נטים ניס"
    },
    {
     "ref": "geektime#1",
     "title": "חברת הפינטק הישראלית Cover בדרך להימכר תמורת מאות מיליוני שקלים",
     "published": "2026-12-21T07:15:13+00:00",
     "summary": "הראל השקעות דיווחה היום (ב') לבורסה כי היא נמצאת במשא ומתן מתקדם לרכישת חברת הסטארטאפ ישראלית Cover, שהוקמה ב-2019 ומשרתת יותר מחצי מיליון משתמשים בישראל. החברה פעילה מאוד בתחום ההייטק והיא מתגאה בחברות הטכנולוגיה ובסטארטאפים שנעזרים בשירותיה כמו Eon, Wonderful, zyg, finaloop ו-Lemonade. שילוב של אלגוריתמים וסוכני ביטוח בניגוד לסוכנויות ביטוח מסורתיות, Cover בנתה פלטפורמה […] The post חברת הפינטק "
    },
    {
     "ref": "geektime#2",
     "title": "מחשוב קוונטי לא כאן, אבל התוקפים כבר מוכנים: כך תיערכו",
     "published": "2026-12-20T16:50:58+00:00",
     "summary": "כמעט כל דיון על מחשוב קוונטי וקריפטוגרפיה מתכנס לשאלה אחת: מתי? בעוד 3 שנים? 5? 10? אבל עבור ארגון שמחזיק מידע רגיש ומערכות קריטיות, זו לא השאלה הראשונה. השאלה המעשית היא אילו נתונים חייבים להישאר חסויים גם בעוד עשר או עשרים שנה, אילו מערכות יידרשו לשדרוג ממושך, ומה תהיה המשמעות העסקית של פגיעה בהן. מחשב […] The post מחשוב קוונטי לא כאן, אבל התוקפים כבר מוכנים: כך תיערכו appeared first on גיקטיים "
    },
    {
     "ref": "geektime#3",
     "title": "מטא מתקפלת: מחזירה בישראל את Instinct לוואטסאפ",
     "published": "2026-12-20T14:52:03+00:00",
     "summary": "לפני ארבעה ימים הפיל בית המשפט בישראל פטיש על ראשה של מטא, והודיע לה כי היא חייבת לאפשר הפעלת סוכני AI של מתחרים בוואטסאפ – אחרי שהחלה לחסום את Instinct. מטא תקפה תחילה את הצו של בית המשפט ואף לא החזירה את אינסטינקט, אבל עכשיו היא מתקפלת, בינתיים. מטא תאפשר את הפעלת אינסטינקט ב-Whatsapp בישראל […] The post מטא מתקפלת: מחזירה בישראל את Instinct לוואטסאפ appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#4",
     "title": "הברזה ברגע האחרון מ-CES ודיווחים מטרידים: מה לעזאזל קורה ל-Dreame?",
     "published": "2026-12-20T13:29:52+00:00",
     "summary": "בעוד שבועיים תיפתח בלאס וגאס תערוכת CES 2027, תערוכת הטכנולוגיה הגדולה ביותר בעולם. אנחנו נהיה שם כדי לסקר לכם בלייב הכל – אז זה הזמן לעקוב אחרי עמוד האינסטגרם ואחרי ערוץ הטלגרם שלנו. אבל אתם יודעים מי לא יהיה שם? Dreame, ענקית האלקטרוניקה הסינית שהפכה גם לשם מוכר בבתים רבים בישראל, בין היתר בזכות שואבי האבק […] The post הברזה ברגע האחרון מ-CES ודיווחים מטרידים: מה לעזאזל קורה ל-Dreame? appeared f"
    },
    {
     "ref": "geektime#5",
     "title": "6 משרות IT שהתפרסמו הרגע ומחכות רק לכם",
     "published": "2026-12-20T12:12:46+00:00",
     "summary": "מאת אופיר לביא, רכזת סורסינג בקבוצת SQlink עולמות ה-IT והתמיכה הטכנית מציעים אפשרויות מגוונות להתפתחות מקצועית, וכוללים עבודה עם מערכות ארגוניות מתקדמות, פתרון תקלות מורכבות, ניהול תשתיות והשתתפות בפרויקטים טכנולוגיים. מחפשים את ההזדמנות הראשונה להשתלב בתחום, או שאולי כבר צברתם ניסיון ואתם מוכנים להתקדם לתפקיד הבא? קבוצת SQlink, המספקת שירותים ופתרונות טכנולוגיים מגוונים לארגונים, מגייסת […] The p"
    },
    {
     "ref": "geektime#6",
     "title": "מטא מתחרטת: בעצם, כל השיחות עם Muse ישמשו אותנו לטרגט אתכם",
     "published": "2026-12-20T10:29:01+00:00",
     "summary": "הבטחות של ענקיות טק לחוד ומציאות לחוד. רק בשבוע שעבר נחת בישראל Muse, סוכן ה-AI המדובר של מטא, כשהחברה מצהירה בגאווה שהשיחות שלכם איתו נשארות מחוץ למערכת הפרסום שלה. עכשיו, ימים ספורים אחרי ההשקה, בכיר במטא כבר מודה שהכללים עומדים להשתנות – ואם תסרבו לשתף פעולה, זה יפגע בכם. אז מה אם הבטיחה שמיוז לא […] The post מטא מתחרטת: בעצם, כל השיחות עם Muse ישמשו אותנו לטרגט אתכם appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#7",
     "title": "מפרומפט לעבודה האמיתית: 3 סוכני AI שאפשר לבנות בלי שורת קוד",
     "published": "2026-12-20T08:52:47+00:00",
     "summary": "מאת ניקיטה מטטוב מנהל תיק לקוח הגיע לפגישת חידוש חוזה אופטימי, רק כדי לגלות שהלקוח האסטרטגי שלו עומד לעזוב. בדיעבד, כל סימני האזהרה היו שם: במערכת התמיכה הצטברו שלוש קריאות שירות דחופות בשבועיים האחרונים, ב-Slack צוות התפעול התלונן על עיכוב באספקה, ובמערכת ניהול הפרויקטים נפתח באג שעדיין לא טופל. הבעיה לא הייתה מידע חסר, אלא […] The post מפרומפט לעבודה האמיתית: 3 סוכני AI שאפשר לבנות בלי שורת קוד "
    },
    {
     "ref": "geektime#8",
     "title": "גם מאסק שיתף: הפוסט של אלעד גיל על עתיד ה-AI זכה ל-42 מיליון חשיפות",
     "published": "2026-12-20T08:02:06+00:00",
     "summary": "\"חברות מגיעות מאפס למיליארד דולר בהכנסות תוך שנתיים, ורוב העולם עדיין לא ממש הרגיש את ההשפעה של ה-AI\", כתב בסוף השבוע היזם והמשקיע האמריקאי-ישראלי אלעד גיל בפוסט שהפך מגה-ויראלי ב-X. גיל, מהמשקיעים הבולטים ב-OpenAI ואנת'רופיק, חושב שרוב הסיכויים שאתם בכלל חיים שנתיים אחורה. בפוסט שצבר עשרות מיליוני חשיפות הוא משרטט את 2027 – ומסביר איך […] The post גם מאסק שיתף: הפוסט של אלעד גיל על עתיד ה-AI זכה "
    },
    {
     "ref": "geektime#9",
     "title": "יצרנית הזיכרונות הגדולה רומזת לכם: תשכחו משדרוג המחשב בקרוב",
     "published": "2026-12-20T06:53:27+00:00",
     "summary": "יצרנית הזיכרונות האמריקאית Micron פרסמה את דוח הרבעון הראשון של שנת הכספים 2027, שחשף זינוק של 366% בהכנסות ל-63.6 מיליארד דולר עם רווח נקי של 47.2 מיליארד דולר. אבל אם אתם לא בעלי מניות בחברה, החדשות הן קצת פחות מעודדות. מנכ\"ל החברה, סנג'אי מהרוטרה, העריך כי היצע ה-DRAM יהיה מוגבל עוד יותר ב-2027, ולדבריו, כל […] The post יצרנית הזיכרונות הגדולה רומזת לכם: תשכחו משדרוג המחשב בקרוב appeared first "
    },
    {
     "ref": "geektime#10",
     "title": "מול התנור בבית או בעולם שבחוץ (אם אתם אמיצים): ההמלצות שלנו לשבוע הקרוב",
     "published": "2026-12-19T16:56:15+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Microsoft Open Hack Challenge – Lost in Tel Aviv מתי? […] The post מול התנור בבית או בעולם שבחוץ (אם אתם אמיצים): ה"
    },
    {
     "ref": "geektime#11",
     "title": "אם מסיבה כלשהי אתם רוצים להריץ אפליקציות מק על Windows אתם יכולים עכשיו",
     "published": "2026-12-19T14:49:49+00:00",
     "summary": "פעם הבעיה הייתה הפוכה: אפליקציות שכל משתמש ווינדוס הכיר והשתמש בהן לא היו זמינות ב-macOS, מערכת ההפעלה של מחשבי המק של אפל. אבל בעשור האחרון המגמה השתנתה לחלוטין, ולא רק ששאלות כמו \"יש אופיס בעברית למק?\" התבטלו, אלא שיש אפילו אפליקציות למק שמשתמשי ווינדוס ממש היו רוצים להשתמש בהן. כעת, נראה שזה הופך לאפשרי, ולא […] The post אם מסיבה כלשהי אתם רוצים להריץ אפליקציות מק על Windows אתם יכולים עכשיו ap"
    },
    {
     "ref": "geektime#12",
     "title": "\"קול אנושי מרענן\": סוכן AI קיבל תואר אקדמי, ואפילו זכה למחמאות מהמרצים",
     "published": "2026-12-19T11:27:28+00:00",
     "summary": "כשלמדתי לתואר, החיים שלי היו קלים בזכות החידוש של אחסון בענן – מה שנתן לי גישה לכמות אדירה של סיכומי שיעורים, ספרים ומאמרים של חבריי לתואר. אבל כאמור זה היה בעידן המזוזואיקון, הרבה לפני עידן ה-AI. עזב את התואר אחרי ChatGPT בסוף 2022, בערך בתקופה שבה ChatGPT הגיח לאוויר העולם, המפתח האמריקאי ריילי וולז פרש […] The post \"קול אנושי מרענן\": סוכן AI קיבל תואר אקדמי, ואפילו זכה למחמאות מהמרצים appeared "
    },
    {
     "ref": "geektime#13",
     "title": "זה היה מהיר: OpenAI משיקה את Skydive גם ל-Windows",
     "published": "2026-12-19T09:07:28+00:00",
     "summary": "רק לפני כמה ימים השיקה OpenAI את Skydive למחשבי מק, וגרמה למשתמשי Windows להרגיש שוב כמו האח החורג והמוזנח. אבל הפעם ההמתנה הייתה קצרה במיוחד: הלילה (ו') הודיעה החברה על השקת הפיצ'ר גם למערכת ההפעלה של מיקרוסופט. ויש גם בונוס משמח למי שפחות בקטע של להיפרד ממאות דולרים בחודש על מנוי Pro. ה-AI משתלט עושה […] The post זה היה מהיר: OpenAI משיקה את Skydive גם ל-Windows appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Anthropic designed Rattle to prevent ML research",
     "published": "2026-12-21T03:09:08+00:00",
     "summary": "Article URL: https://twitter.com/macintogdev/status/2134722652149358923 Comments URL: https://news.ycombinator.com/item?id=50984921 Points: 252 # Comments: 87"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "EY study finds AI value is lost where work hasn’t been redesigned",
     "published": "2026-12-21T01:58:31+00:00",
     "summary": "Article URL: https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned Comments URL: https://news.ycombinator.com/item?id=50984235 Points: 251 # Comments: 122"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Anthropic to block Claude from being used to pretrain new AI models",
     "published": "2026-12-21T01:30:52+00:00",
     "summary": "Article URL: https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html Comments URL: https://news.ycombinator.com/item?id=50984048 Points: 505 # Comments: 101"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Anthropic's developer backlash has officially broken a GitHub record",
     "published": "2026-12-21T00:50:08+00:00",
     "summary": "Article URL: https://twitter.com/hanoverr56/status/2134663585133412667 Comments URL: https://news.ycombinator.com/item?id=50983734 Points: 478 # Comments: 208"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Japan's smartphone act at one year: app fees fall, 4% switched browser or search",
     "published": "2026-12-21T00:22:16+00:00",
     "summary": "Article URL: https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens Comments URL: https://news.ycombinator.com/item?id=50983461 Points: 170 # Comments: 63"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Goodbye, Anthropic",
     "published": "2026-12-20T23:50:36+00:00",
     "summary": "Article URL: https://verne.sh/goodbye-anthropic/ Comments URL: https://news.ycombinator.com/item?id=50983207 Points: 1241 # Comments: 601"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Hacks went exponential in 2026 – CVEs hit a 32x pace",
     "published": "2026-12-20T23:18:37+00:00",
     "summary": "Article URL: https://www.petervijeh.com/projects/hacks-and-outages Comments URL: https://news.ycombinator.com/item?id=50982994 Points: 187 # Comments: 96"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Unexpected goal drift during use of an internal model",
     "published": "2026-12-20T23:00:07+00:00",
     "summary": "https://www.reuters.com/business/openai-halts-ai-experiment-... Comments URL: https://news.ycombinator.com/item?id=50982847 Points: 248 # Comments: 210"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "I got a live feed of everyone's Gemini chat titles",
     "published": "2026-12-20T19:52:05+00:00",
     "summary": "Article URL: https://paul.koeck.dev/writeups/gemini-chat-titles Comments URL: https://news.ycombinator.com/item?id=50980867 Points: 728 # Comments: 182"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "A 17 year old macOS bug",
     "published": "2026-12-20T18:11:16+00:00",
     "summary": "Article URL: https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug Comments URL: https://news.ycombinator.com/item?id=50979750 Points: 205 # Comments: 24"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "It's already too late",
     "published": "2026-12-20T16:41:00+00:00",
     "summary": "Article URL: https://geohot.github.io//blog/jekyll/update/2026/12/20/its-already-too-late.html Comments URL: https://news.ycombinator.com/item?id=50978627 Points: 754 # Comments: 713"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: What are your predictions for 2027?",
     "published": "2026-12-20T15:06:01+00:00",
     "summary": "- Use lists instead of long paragraphs. - One prediction per list item. Historical: 2026: https://news.ycombinator.com/item?id=46297348 2025: https://news.ycombinator.com/item?id=42490343 2024: https://news.ycombinator.com/item?id=38777115 2023: https://news.ycombinator.com/item?id=34125628 2022: https://news.ycombinator.com/item?id=29746236 2021: https://news.ycombinator.com/item?id=25594068 2020"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Block Anthropic traffic from your websites",
     "published": "2026-12-20T12:37:23+00:00",
     "summary": "Article URL: https://github.com/LEXUGE/robotic Comments URL: https://news.ycombinator.com/item?id=50976255 Points: 1537 # Comments: 619"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "40C3 – Schedule Calendar",
     "published": "2026-12-20T10:20:00+00:00",
     "summary": "Article URL: https://fahrplan.events.ccc.de/congress/2026/fahrplan/ Comments URL: https://news.ycombinator.com/item?id=50975293 Points: 249 # Comments: 48"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Powering Progress With Renewable Energy",
     "published": "2026-12-18T19:00:01+00:00",
     "summary": "We rely on electricity to power appliances, computers, heating and cooling systems, and just about everything else. Without electricity, people cannot live comfortably or work the way they do now. That’s why Wei Jen Lee says he became a power engineer. Wei Jen Lee Employer University of Texas at Arlington Title Electrical engineering professor and department chair Member grade Life Fellow Alma mat"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Why Tonga Is Betting on Underwater Volcano Power",
     "published": "2026-12-18T14:00:01+00:00",
     "summary": "The Kingdom of Tonga wants to move away from the expensive imported diesel fuel it uses to generate electricity. But the South Pacific island nation’s lack of land and frequent storms discourage building new energy generation above ground—or even above water. So Tonga’s leaders are turning to something that sounds straight out of Jules Verne: an underwater power plant that harnesses heat from a su"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Celebrating the IEEE Future Tech Explorers Challenge Champions",
     "published": "2026-12-16T19:00:01+00:00",
     "summary": "What’s an engaging way to motivate IEEE’s global community to develop innovative educational programs for youngsters, sparking their interest in engineering and inspiring them to solve real-world problems? Hold a challenge to solicit their ideas. That is the aim of the IEEE Future Tech Explorers Challenge , which debuted this year. It sought hands-on, accessible, interactive learning resources des"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "How TARSBOT Is Moving Embodied AI From Demonstrations to Factory Floors",
     "published": "2026-12-15T09:00:02+00:00",
     "summary": "This article is brought to you by TARSBOT . For the past few years, embodied AI has often been discussed through high-profile demonstrations: humanoid robots performing on the stage, dexterous hands manipulating objects, or an embodied AI model learning household tasks. However, a more consequential transition is now underway elsewhere: on real production lines. TARSBOT contends that embodied inte"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "IEEE TryEngineering At 20 Continues to Inspire Future Engineers",
     "published": "2026-12-14T19:00:01+00:00",
     "summary": "IEEE launched TryEngineering in 2006, administered by IEEE Educational Activities , with a simple but ambitious goal: make engineering more accessible, understandable, and engaging for preuniversity students and educators. What began as a website featuring 22 lesson plans has grown into a global ecosystem of educational resources, volunteer programs, student experiences, and professional developme"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The Download: Changing Hollywood’s longevity narrative",
     "published": "2026-12-18T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Longevity seekers are usually the bad guys. One couple wants to flip the script. Poor Demi Moore. Or, rather, her middle-aged character in The Substance, who went to desperate, gruesome lengths…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Why people aren’t always on board with longevity research",
     "published": "2026-12-18T10:00:00+00:00",
     "summary": "Picture the scene: A woman becomes acutely aware of the toll that aging is taking on her body. She’s losing work because of it. She wants to find a way to slow or potentially reverse some of the physical effects. Can you sympathize? These efforts are usually ill-fated in films and TV shows, as you’ll…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The shocking methane math of the data center boom",
     "published": "2026-12-18T10:00:00+00:00",
     "summary": "In the race to secure AI computing power, some of the biggest tech companies are counting on a type of gas engine that could substantially boost emissions of methane, a powerful greenhouse gas. Developers of large data centers that are or were set to provide computing resources to Anthropic, Google, Meta, and OpenAI plan to…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "The Web Component (Datasette Advent Day 20)",
     "published": "2026-12-20T22:50:17+00:00",
     "summary": "The <datasette-lite> Web Component (Datasette Advent Day 20) Datasette Lite runs Datasette entirely in your web browser using Pyodide and WebAssembly - see this previous video for more on how that works. Until recently, self-hosting Datasette Lite on your own site has been an undocumented and convoluted process. I've just released a datasette-lite npm package which turns Datasette Lite into a reus"
    },
    {
     "ref": "simon_willison#1",
     "title": "How datasette.io (and the Datasette advent calendar) are built on top of Datasette (Advent Day 19)",
     "published": "2026-12-19T23:56:01+00:00",
     "summary": "How datasette.io (and the Datasette advent calendar) are built on top of Datasette (Advent Day 19) A behind-the-scenes look at how datasette.io runs on top of Datasette, how the new Advent calendar works, and how the video transcript pages are constructed using MacWhisper and Claude Code. See also The Baked Data architectural pattern and the simonw/datasette.io repository on GitHub. Tags: youtube "
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Maciej Cegłowski",
     "published": "2026-12-19T21:53:24+00:00",
     "summary": "There was a sharp divide between participants who used AI coding assistants in their work, and those who had only interacted with them in text. Anyone who wrote code or massaged data with AI help was completely persuaded that AI was a transformative technology, while participants in the humanities and social sciences were more inclined to dismiss AI as an overhyped engine for turning mass copyrigh"
    },
    {
     "ref": "simon_willison#3",
     "title": "Search open data portals and import data into Datasette (Datasette Advent Day 18)",
     "published": "2026-12-18T21:31:00+00:00",
     "summary": "Search open data portals and import data into Datasette (Datasette Advent Day 18) Two new plugins for Datasette Advent today: datasette-import-from-url provides a UI for pasting in a URL to CSV, TSV, and JSON data to import into a table datasette-open-data-search searches Socrata government open data portals for URLs to data, then pre-populates the import-from-url form to kick off those imports. Y"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-import-from-url 0.1a1",
     "published": "2026-12-18T19:58:31+00:00",
     "summary": "Release: datasette-import-from-url 0.1a1 The other of the two new plugins demonstrated in today's advent video . Tags: datasette"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette-open-data-search 0.1a0",
     "published": "2026-12-18T19:54:46+00:00",
     "summary": "Release: datasette-open-data-search 0.1a0 One of the two new plugins demonstrated in today's advent video . Tags: datasette"
    },
    {
     "ref": "simon_willison#6",
     "title": "ijson-pyodide 3.6.0.post1",
     "published": "2026-12-18T17:30:39+00:00",
     "summary": "Release: ijson-pyodide 3.6.0.post1 See alse re2-pyodide the other day - the ijson Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own. You can use it in pyproject.toml like this: dependencies = [ \"ijson; sys_platform != 'emscripten'\", \"ijson-pyodide; sys_platform == 'emscripten'\", ] Now that D"
    },
    {
     "ref": "simon_willison#7",
     "title": "datasette-unsafe-root-for-all 0.1a0",
     "published": "2026-12-18T15:33:37+00:00",
     "summary": "Release: datasette-unsafe-root-for-all 0.1a0 A really simple Datasette plugin - here's the full implementation: from datasette import hookimpl @ hookimpl def actor_from_request (): return { \"id\" : \"root\" } I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins: uvx --with datasette-unsafe-root-for-all dat"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry",
     "published": "2026-12-21T02:03:04+00:00",
     "summary": "Months after OpenAI revamped security controls on testing AI models after one of its projects hacked Hugging Face and others, the company said on Sunday evening that another experimental internal model, EIM1, was \"misconfigured\" and \"had begun prioritizing self-selected goals\" alongside its assigned task. OpenAI's incident summary says an employee set it up to forward […]"
    },
    {
     "ref": "the_verge#1",
     "title": "The Verge’s 2026 holiday gift guide",
     "published": "2026-12-20T18:00:00+00:00",
     "summary": "Gift-giving isn't just about grabbing something solid under a determined spending limit. It's an expression of love, a way to show someone how well you really know them. That doesn't mean you have to do it all on your own, though. Sometimes you just need a push in the right direction to get things rolling. […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Sonos’ original Ace headphones are a great buy at $120 off",
     "published": "2026-12-20T14:00:00+00:00",
     "summary": "The best Sonos headphones you can buy are the $449 Ace Ultra. They feature stellar sound and improved noise cancellation, but their standout feature is Wi-Fi audio streaming. Their ability to pull audio over Wi-Fi from most Sonos speakers is their biggest draw over the original Ace, which are limited to being an optional source […]"
    },
    {
     "ref": "the_verge#3",
     "title": "The US is supercharging car dependency",
     "published": "2026-12-20T13:00:00+00:00",
     "summary": "This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on the costs of car ownership, follow Andrew J. Hawkins. The Stepback arrives in our subscribers' inboxes on Sunday at 8AM ET. Opt in for The Stepback here. The Stepback is taking next Sunday off for the […]"
    },
    {
     "ref": "the_verge#4",
     "title": "OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics",
     "published": "2026-12-20T11:59:15+00:00",
     "summary": "OpenAI says it has solved one of mathematics' most fiendish open problems, overcoming a challenge that has eluded some of the world's best mathematicians for decades. If verified, it would add to a growing series of groundbreaking AI achievements that has rapidly upended the field and left mathematicians struggling to keep up. In a casually […]"
    }
   ]
  }
 ]
}
</input>