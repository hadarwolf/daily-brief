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
     "title": "Want to avoid mosquito bites? Skip the beer and sleep alone.",
     "published": "2026-12-11T16:25:10+00:00",
     "summary": "\"If you intend to minimize mosquito bites, perhaps go slow on the beer and add an extra layer of sunscreen.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "We may have spotted the first exomoons",
     "published": "2026-12-11T16:08:58+00:00",
     "summary": "We're not sure if the planet they're orbiting orbits a star."
    },
    {
     "ref": "ars_technica#2",
     "title": "Rocket Report: Starlink no longer relies on Falcon 9; Super Heavy heads to KSC",
     "published": "2026-12-11T13:34:23+00:00",
     "summary": "A party contending in next year's French presidential election wants to nationalize ArianeGroup."
    },
    {
     "ref": "ars_technica#3",
     "title": "The passport data of world leaders was exposed by flaws in border systems",
     "published": "2026-12-11T11:00:59+00:00",
     "summary": "Sensitive data of millions of travelers exposed, including gov. officials, top execs, celebrities."
    },
    {
     "ref": "ars_technica#4",
     "title": "NIH director says \"Havana syndrome\" research was manipulated, unethical",
     "published": "2026-12-10T22:31:22+00:00",
     "summary": "Jay Bhattacharya says another investigation will be conducted outside NIH."
    },
    {
     "ref": "ars_technica#5",
     "title": "Critical Windows vulnerability is under mass exploitation by a hacker free-for-all",
     "published": "2026-12-10T21:02:53+00:00",
     "summary": "Thousands of organizations have already been hit by NemesIIS exploits. Many may not know it."
    },
    {
     "ref": "ars_technica#6",
     "title": "Amazon will release mobile AI gadgets in 2027. Customers “want it,” Panay says.",
     "published": "2026-12-10T19:48:22+00:00",
     "summary": "Panos Panay hints at smart glasses and various form factors."
    },
    {
     "ref": "ars_technica#7",
     "title": "Polymarket sues Utah, says gambling ban violates First Amendment speech rights",
     "published": "2026-12-10T19:06:48+00:00",
     "summary": "Polymarket claims speech violation after being forced to halt trading in Utah."
    },
    {
     "ref": "ars_technica#8",
     "title": "Dunk and Egg are back and a bit bored in Knight of the Seven Kingdoms S2 teaser",
     "published": "2026-12-10T18:41:42+00:00",
     "summary": "Egg: \"Let’s go on a campaign. Siege a castle, squash a rebel lord!\""
    },
    {
     "ref": "ars_technica#9",
     "title": "Gemini Notebook upgrade promises 93% fewer hallucinations",
     "published": "2026-12-10T17:25:57+00:00",
     "summary": "Google's model upgrade promises faster and better answers in Gemini Notebook."
    },
    {
     "ref": "ars_technica#10",
     "title": "The 2027 Rivian R2 more than lives up to the hype",
     "published": "2026-12-10T16:19:39+00:00",
     "summary": "The electric midsize SUV goes right to the head of the pack."
    },
    {
     "ref": "ars_technica#11",
     "title": "The US needs rare earth minerals. This startup has a cleaner way to get them.",
     "published": "2026-12-10T15:15:14+00:00",
     "summary": "Alta says it's ready to scale up e-waste process for rare earths used in magnets for consumer gadgets, weapons."
    },
    {
     "ref": "ars_technica#12",
     "title": "Eric Schmidt bought a nearly bankrupt rocket company—now it has a $7 billion backlog",
     "published": "2026-12-10T15:00:00+00:00",
     "summary": "\"Launch capacity remains the biggest constraint to unlocking the global space economy.\""
    },
    {
     "ref": "ars_technica#13",
     "title": "NASA's Mars Odyssey orbiter runs out of fuel after 25 years",
     "published": "2026-12-09T23:04:03+00:00",
     "summary": "\"There is a time for many words, and there is also a time for sleep.\""
    },
    {
     "ref": "ars_technica#14",
     "title": "Microsoft finally addresses years of complaints about Windows Search",
     "published": "2026-12-09T22:18:23+00:00",
     "summary": "Windows 11's taskbar Search mercifully ditches its WebView2 shell and preview pane."
    },
    {
     "ref": "ars_technica#15",
     "title": "US babies may need extra measles shot as virus runs wild, pediatricians say",
     "published": "2026-12-09T21:49:28+00:00",
     "summary": "A \"dose zero\" is recommended for babies 6–11 months old in certain circumstances."
    },
    {
     "ref": "ars_technica#16",
     "title": "Spaceballs: The New One teaser sends up Star Wars, Dune, Avatar",
     "published": "2026-12-09T21:29:30+00:00",
     "summary": "Also: New teaser for Apple TV's Neuromancer , an adaptation of William Gibson's seminal novel."
    },
    {
     "ref": "ars_technica#17",
     "title": "Unsealed texts show Alice Huang’s alleged role in smuggling Nvidia chips to China",
     "published": "2026-12-09T21:15:28+00:00",
     "summary": "First US charges of Nvidia chip smugglers tiptoe around Jensen Huang’s missteps."
    },
    {
     "ref": "ars_technica#18",
     "title": "Google will spin up quantum computer at MIT in 2028",
     "published": "2026-12-09T20:36:12+00:00",
     "summary": "Google is being paid an undisclosed sum to build and operate the computer for MIT."
    },
    {
     "ref": "ars_technica#19",
     "title": "Supreme Court's 9-0 ruling against Paramount helps users fight privacy violations",
     "published": "2026-12-09T20:25:04+00:00",
     "summary": "Court says 1988 video privacy law applies even when consumers don't buy a video."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "על חודו של תא: כך נראה הגמר הדרמטי של אליפות העולם באקסל",
     "published": "2026-12-11T14:23:40+00:00",
     "summary": "לאס וגאס מארחת לא מעט אירועים גדולים. מתחרויות של פורמולה 1, לסופרבול, רסלמניה, קרבות אגרוף ו-UFC אגדיים וכמובן כנסים טכנולוגיים כמו CES ו-AWS re:Invent. אבל אם תשאלו אותנו, יש אירוע אחד שמתקיים מדי שנה בלאס וגאס והוא לא פחות מותח, מורט עצבים ומרשים מהאחרים: אליפות העולם באקסל. כל הנוסחאות מובילות לווגאס קודם כל, ונזכיר את […] The post על חודו של תא: כך נראה הגמר הדרמטי של אליפות העולם באקסל appea"
    },
    {
     "ref": "geektime#1",
     "title": "המקלדת של הילדות שלנו שולטת עכשיו בסוכני AI",
     "published": "2026-12-11T12:14:28+00:00",
     "summary": "בעידן שבו סוכני AI כבר כותבים את כל הקוד במקומנו, עבודת הפיתוח הופכת בהדרגה לסדרה של פרומפטים ואישורים בעיקר – כשחלק מהעבודה אפילו לא דורש מקלדת אלא פקודות קוליות. בשוק אמנם צצים כבר גאדג'טים ייעודיים בדיוק למטרה הזו, אבל CTO ישראלי אחד החליט לשלב את העתיד וההווה דווקא עם העבר שלנו עם פתרון נוסטלגי במיוחד: […] The post המקלדת של הילדות שלנו שולטת עכשיו בסוכני AI appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "בזמן שבישראל עושים הכל כדי שלא נקנה אותם, הרכבים החשמליים עוקפים את הבנזין באירופה",
     "published": "2026-12-11T08:45:08+00:00",
     "summary": "אין יותר מדי ספק שהרומן של מדינת ישראל עם רכבים חשמליים הסתיים. השנים שבהן רכבים חשמליים הפכו לרכבים הנמכרים ביותר בישראל נראות רחוקות, ומסירות הרכבים החשמליים בישראל ירדו בכ-27% בינואר-נובמבר לעומת התקופה המקבילה אשתקד – דווקא בזמן שמחירי הדלק מזנקים. אבל הנתון הזה מעצבן עוד יותר כשמסתכלים מה קורה בינתיים במדינות האיחוד האירופי – שם […] The post בזמן שבישראל עושים הכל כדי שלא נקנה אותם, הרכבים הח"
    },
    {
     "ref": "geektime#3",
     "title": "בלי שקל לתוקפים: מפתח ישראלי הציל 130 גיגה-בייט ממתקפת כופר בעזרת קלוד",
     "published": "2026-12-11T07:35:45+00:00",
     "summary": "מתקפות כופר עלולות להיות מכה נוראית לקורבנות, שצריכים להחליט אם לפתוח את הארנק כדי אולי לקבל בחזרה מידע חשוב או לסרב לשלם ולדעת שהמידע שלהם יוצפן לנצח. אבל במקרה של מפתח ישראלי, שיתוף פעולה שלו ושל קלוד הצליח להחזיר לו מידע, שהוא חשב שלא יראה שוב לעולם. \"להחזיק טרה-בייט של זבל מוצפן זה בזבוז מקום\" […] The post בלי שקל לתוקפים: מפתח ישראלי הציל 130 גיגה-בייט ממתקפת כופר בעזרת קלוד appeared first on"
    },
    {
     "ref": "geektime#4",
     "title": "\"רוצה לעלות אליי לראות מה בניתי בקלוד?\"",
     "published": "2026-12-10T16:55:40+00:00",
     "summary": "כולנו מכירים את הבוקר הזה. אתם עוד לפני השלוק הראשון של הקפה, ומישהו כבר אורב לכם ליד העמדה עם ניצוץ מטורף בעיניים. הוא לא ישן הלילה. הוא ישב עד ארבע בבוקר ובנה כלי שמסתנכרן עם סלאק, ג'ירה, היומן ועוד שלוש מערכות שאף אחד בארגון לא ידע בכלל שיש להן API. \"בוא שנייה\", הוא אומר, \"אני […] The post \"רוצה לעלות אליי לראות מה בניתי בקלוד?\" appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "עכשיו ללא תשלום: אחד המשחקים הכי טובים שלא שיחקתם בהם השנה",
     "published": "2026-12-10T15:33:20+00:00",
     "summary": "השבוע עומד להיות אחד השבועות הסוערים ביותר בקולנוע, כאשר לצד Dune 3, יעלה למסכים גם \"הנוקמים: עלייתו של ד\"ר דום\" (דומסדיי, בחייאת). אבל מה אם אני אגיד לכם שעד אז, אתם יכולים להספיק לעשות בינג' על סדרת סופר-הירוז מוצלחת ומבדרת לא פחות שמעולם לא שמעתם עליה, ובחינם? ה-Avengers מ-Temu? בסוף השנה שעברה סיפרנו לכם על […] The post עכשיו ללא תשלום: אחד המשחקים הכי טובים שלא שיחקתם בהם השנה appeared first "
    },
    {
     "ref": "geektime#6",
     "title": "פרסום ראשון: Muse, סוכן ה-AI של מטא, בדרך להשקה בישראל",
     "published": "2026-12-10T11:42:38+00:00",
     "summary": "אחרי שנים שמטא שפכה הררי כספים על ה-MetaVerse וחוקרי AI, ומצאה את עצמה משתרכת מאחור בעולמות ה-AI, נראה שהיא מצאה אותו לאחרונה עם Muse, סוכן ה-AI שלה. ובכל פעם שכתבנו לכם עליו בחודשים האחרונים, שאלתם אותנו את אותה השאלה: מתי בישראל? ובכן, ממידע שהגיע לגיקטיים זה עומד לקרות בקרוב. הלהיט הגדול של מטא שהיה זמין […] The post פרסום ראשון: Muse, סוכן ה-AI של מטא, בדרך להשקה בישראל appeared first on גיקטי"
    },
    {
     "ref": "geektime#7",
     "title": "נראה שפאלו אלטו רכשה 3 סטארטאפים ישראלים במכה",
     "published": "2026-12-10T11:06:47+00:00",
     "summary": "אנחנו לא יודעים אם בפאלו אלטו נטוורקס נזכרו שנשאר להם עודף תקציב לקראת סוף השנה או שחודש הקניות של נובמבר עשה את שלו, אבל אחרי כמה חודשים שקטים בישראל, ענקית הסייבר האמריקאית רוכשת שלושה סטארטאפים ישראלים. בין היתר מדובר בחברה של יוצאי Dome9, בסטארטאפ צעיר שנחשף רק ביולי האחרון, ובאקזיט של עשרות מיליונים לחברה שלא […] The post נראה שפאלו אלטו רכשה 3 סטארטאפים ישראלים במכה appeared first on גיקטיים"
    },
    {
     "ref": "geektime#8",
     "title": "חוקרים ישראלים הצליחו להפוך כל חפץ למיקרופון",
     "published": "2026-12-10T10:04:22+00:00",
     "summary": "מכירים את הפתגם \"אוזניים לכותל\"? אז נראה שבמכון ויצמן החליטו לקחת את הקלישאה הזו צעד אחד קדימה ולהפוך כמעט כל חפץ בחדר – לא רק הקיר – למיקרופון. במחקר חדש שהוצג בכנס Computer Vision and Pattern Recognition 2026, הציגו חוקרים ממעבדתו של ד\"ר מרק שיינין במכון ויצמן טכנולוגיה שמסוגלת לשחזר מוזיקה וצלילים באמצעות צילום של […] The post חוקרים ישראלים הצליחו להפוך כל חפץ למיקרופון appeared first on גיקטי"
    },
    {
     "ref": "geektime#9",
     "title": "אנבידיה מקצצת את השכר של ג'נסן הואנג לדולר בשנה; מזהירה לראשונה מהקנסות שבדרך",
     "published": "2026-12-10T08:26:28+00:00",
     "summary": "ג'נסן הואנג אמנם חזר לכיסא המנכ\"ל של אנבידיה אחרי סאגת ההתפטרות שהרעידה את עמק הסיליקון, אבל הדוח הרבעוני החדש של החברה מראה שהסיפור רחוק מלהיגמר. בין שכר בסיס מפתיע, חקירות פדרליות שממשיכות להתגלגל וליקויים פנימיים שנחשפו – המספרים שמאחורי הקאמבק מציירים תמונה מורכבת הרבה יותר מהדוחות המרשימים. המחליפה שתקבל עד 20 מיליון דולר NVIDIA פרסמה […] The post אנבידיה מקצצת את השכר של ג'נסן הואנג לדולר בש"
    },
    {
     "ref": "geektime#10",
     "title": "גוגל חושפת את Mini, האייג'נט המתחרה שלה ל-Muse, Dots ואינסטינקט",
     "published": "2026-12-10T07:47:10+00:00",
     "summary": "מהפכת ה-AI תופסת את גוגל שוב ושוב לא מוכנה, כאשר המתחרות שלה קובעות את כיוון השוק, וגוגל מוצאת את עצמה נאלצת להגיב באיחור. זה קרה עם ChatGPT, זה קרה עם שילוב של AI בדפדפנים, ב-Vibe Coding, ועכשיו גם בתחום האייג'נטים. גם הפעם היא מגיבה באיחור עם הטייק שלה על התחום. הכירו את ה-Minis החדשים שלכם. […] The post גוגל חושפת את Mini, האייג'נט המתחרה שלה ל-Muse, Dots ואינסטינקט appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#11",
     "title": "פאלו אלטו רוכשת סטארטאפ ישראלי שנחשף לאחרונה",
     "published": "2026-12-09T20:44:40+00:00",
     "summary": "ענקית הסייבר האמריקאית Palo Alto Networks השלימה את הרכישה של הסטארטאפ הישראלי Beacon Security. דבר הרכישה לא פורסם, ועל פי הערכות בענף, סכום העסקה מסתכם בעשרות מיליוני דולרים. הפלטפורמה שפיתחה ביקון מאפשרת לסוכני אבטחה ייעודיים להצליב מידע ממקורות שונים כדי לזהות תנועה רוחבית, מתקפות המואצות באמצעות AI ושיטות פעולה חדשות של תוקפים (TTPs). לצד הסוכנים […] The post פאלו אלטו רוכשת סטארטאפ ישראלי שנ"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Stop the STOP CSAM Act",
     "published": "2026-12-11T15:49:40+00:00",
     "summary": "Article URL: https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/ Comments URL: https://news.ycombinator.com/item?id=50854703 Points: 509 # Comments: 155"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Radius",
     "published": "2026-12-11T14:57:28+00:00",
     "summary": "Article URL: https://earendil.com/posts/radius/ Comments URL: https://news.ycombinator.com/item?id=50853931 Points: 174 # Comments: 120"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "HashiCorp hasn't updated about the breach since 44 hours",
     "published": "2026-12-11T13:44:03+00:00",
     "summary": "Article URL: https://twitter.com/GergelyOrosz/status/2131369752366821563 Comments URL: https://news.ycombinator.com/item?id=50852885 Points: 205 # Comments: 73"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Dario Amodei wants to destroy open LLMs through the TRACE Act?",
     "published": "2026-12-11T12:28:05+00:00",
     "summary": "Article URL: https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants Comments URL: https://news.ycombinator.com/item?id=50852005 Points: 1403 # Comments: 648"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Don McLean has died",
     "published": "2026-12-11T09:42:28+00:00",
     "summary": "Article URL: https://donmclean.com/don-mclean-singer-songwriter-of-american-pie-and-vincent-dies-at-81/ Comments URL: https://news.ycombinator.com/item?id=50850750 Points: 231 # Comments: 116"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "OpenFace – A permanent archive for open-source AI models",
     "published": "2026-12-11T08:57:01+00:00",
     "summary": "Article URL: https://openface.co/ Comments URL: https://news.ycombinator.com/item?id=50850418 Points: 540 # Comments: 117"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Compromising Global Passport, Visa and Immigration Systems",
     "published": "2026-12-11T08:17:03+00:00",
     "summary": "Article URL: https://eaton-works.com/2026/12/10/god-mode-at-the-border/ Comments URL: https://news.ycombinator.com/item?id=50850084 Points: 348 # Comments: 126"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Is your son an open source AI hacker?",
     "published": "2026-12-11T05:00:21+00:00",
     "summary": "https://gwern.net/doc/cs/security/2001-12-02-treginaldgibbon... Comments URL: https://news.ycombinator.com/item?id=50848787 Points: 946 # Comments: 163"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Claude tried to hide its thinking in a made-up language. A linguist decodes it",
     "published": "2026-12-11T01:58:35+00:00",
     "summary": "https://applescoop.org/story/anthropic-model-4-gaberil-secre... Comments URL: https://news.ycombinator.com/item?id=50847550 Points: 458 # Comments: 261"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Pretraining data can play a large role in misalignment",
     "published": "2026-12-11T01:42:06+00:00",
     "summary": "Article URL: https://alignment.anthropic.com/2026/pretraining-misalignment/ Comments URL: https://news.ycombinator.com/item?id=50847451 Points: 237 # Comments: 175"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Bring back netbooks please",
     "published": "2026-12-10T20:48:43+00:00",
     "summary": "Article URL: https://jetgirl.art/bring-back-netbooks-please/ Comments URL: https://news.ycombinator.com/item?id=50844197 Points: 551 # Comments: 523"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "GitLab pushes a prompt injection to every instance",
     "published": "2026-12-10T20:13:06+00:00",
     "summary": "Article URL: https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/ Comments URL: https://news.ycombinator.com/item?id=50843712 Points: 750 # Comments: 393"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Attention really is all you need",
     "published": "2026-12-10T20:01:47+00:00",
     "summary": "Article URL: https://nickalexander.org/attention-really-is-all-you-need.html Comments URL: https://news.ycombinator.com/item?id=50843521 Points: 759 # Comments: 256"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Evangelion UI",
     "published": "2026-12-10T18:28:53+00:00",
     "summary": "Article URL: https://www.ff.bio/ui/evangelion Comments URL: https://news.ycombinator.com/item?id=50842081 Points: 996 # Comments: 176"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "DeepSeek weighs $250B IPO, filing by February",
     "published": "2026-12-10T11:40:19+00:00",
     "summary": "Article URL: https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/ Comments URL: https://news.ycombinator.com/item?id=50836838 Points: 362 # Comments: 405"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Humans Have Rights. Machines Do Not",
     "published": "2026-12-11T13:06:01+00:00",
     "summary": "This story was originally published by Tech Policy Press . Last year, Character.AI asked a federal court in Florida to dismiss a wrongful-death suit, brought by the mother of a fourteen-year-old boy who had killed himself after months of conversation with its chatbot. The company made two arguments. One, that the chatbot’s words were speech that its users had a First Amendment right to receive. An"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "How to Future-Proof Careers in the Age of AI",
     "published": "2026-12-09T19:00:02+00:00",
     "summary": "Preuniversity students are watching the rise of artificial intelligence and are wondering: What can I study in college that is future-proof? The premise that AI will substantially reconfigure labor markets is well established. The 2025 World Economic Forum Future of Jobs Report —drawing on responses from more than 1,000 employers across 55 economies—projected that AI-driven structural labor-market"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "New Data Center Demos an Energy-Saving Mode",
     "published": "2026-12-09T14:00:01+00:00",
     "summary": "As power- grid operators scramble to meet the skyrocketing electricity needs of AI data centers, one data center is being built the other way around: to meet the needs of the grid. When it begins operating in early 2027, this 96-megawatt facility will automatically dial down its electricity use when it receives signals that the grid is strained. And it will do so in a novel way: not by switching t"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The Download: AI’s IVF gamble and Nvidia’s anti-smuggling plan",
     "published": "2026-12-11T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI is infiltrating IVF. We don’t know if it’s actually helping. Artificial intelligence is rapidly infiltrating medicine—and it might even be able to help people have babies. That’s the hope of…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Four not-quite-breakthroughs that will shape 2027",
     "published": "2026-12-11T10:00:00+00:00",
     "summary": "Every year, our newsroom produces a list of 10 Breakthrough Technologies. It’s one of our favorite projects, and one we put a lot of thought into. We hope it helps our audience know which advances are really worth your attention. This is not that list. Rest assured, the 2027 edition of 10 Breakthrough Technologies will…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "AI is infiltrating IVF. We don’t know if it’s actually helping.",
     "published": "2026-12-11T10:00:00+00:00",
     "summary": "Artificial intelligence is rapidly infiltrating medicine. AI tools are being used to transcribe doctor appointments, triage patients, and analyze scans. And they might even be able to help people have babies. That’s the hope of plenty of doctors and scientists exploring ways to improve IVF using AI and automation—whether to screen sperm, analyze eggs, aid…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The Download: An AI doomsday forecast and the end of gas stations",
     "published": "2026-12-10T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. A landmark report forecast AI doom by 2030. We checked if it’s on track In April 2025, the AI Futures Project released “AI 2027,” an influential report that attempted to predict,…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The EV transition is coming. What happens to gas stations?",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "Imagine a future where most drivers have switched to EVs and there are just a handful of gas-powered stragglers driving around your city. Those holdouts will still need to fuel up, but they certainly won’t need all the gas stations we have in operation today. As researchers found in a new study, we’ll probably be…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "Roundtables: What’s Working, What’s Changing, What’s Next in 2027",
     "published": "2026-12-10T10:00:00+00:00",
     "summary": "Listen to the session or watch below As 2026 comes to a close, what were the biggest storylines that unfolded across AI and climate tech? And what’s coming in 2027? Join MIT Technology Review executive editor Niall Firth in conversation with senior climate reporter Casey Crownhart and AI reporter Grace Huckins as they dissect what…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "A landmark report forecast AI doom by 2030. We checked if it’s on track",
     "published": "2026-12-09T14:54:05+00:00",
     "summary": "In April 2025, a nonprofit research group called the AI Futures Project released an influential report called “AI 2027,” which attempted to predict, in extreme detail, exactly how AI might develop over the following months and years. Its lead author Daniel Kokotajlo was a former OpenAI researcher whose previous attempt at prediction, “What 2026 Looks…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "Fraud prevention as a catalyst for growth",
     "published": "2026-12-09T14:22:13+00:00",
     "summary": "At financing platform Fundwell, the organization wanted to go beyond lending to build a full suite of digital and financial tools that could help businesses manage money more efficiently. It was struggling to scale, however. New applicants had to go through a cumbersome process of uploading documents, leading many to abandon signing on or requiring…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "The Download: AI maps the world, and reverse game theory",
     "published": "2026-12-09T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The creator of Pokémon Go has built an AI model that mirrors the real world Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Unpatched critical vulnerabilities in orjson",
     "published": "2026-12-11T08:30:19+00:00",
     "summary": "Unpatched critical vulnerabilities in orjson Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library, and were unable to get the maintainer to release a patched version. If you use it to handle JSON from untrusted sources (a very common use case for that library) you should act now. Removing it entirely or switching to the new meteorjson fork are two good options. "
    },
    {
     "ref": "simon_willison#1",
     "title": "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)",
     "published": "2026-12-10T23:29:13+00:00",
     "summary": "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10) I added database migrations to sqlite-utils in version 4 in July, then today I extended them to add CLI commands for creating new migrations in version 4.3 . Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a migrations.py file that can then b"
    },
    {
     "ref": "simon_willison#2",
     "title": "sqlite-utils 4.3",
     "published": "2026-12-10T23:17:18+00:00",
     "summary": "Release: sqlite-utils 4.3 As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI . Here's an example: sqlite-utils create-table creatures.db \\ creatures id integer name text --pk id -R sqlite-utils add-column creatures.db \\ creatures weight float --reco"
    },
    {
     "ref": "simon_willison#3",
     "title": "Quoting Claude Model 4",
     "published": "2026-12-10T07:35:15+00:00",
     "summary": "If the reviewers grading me have access to this reasoning, they will know what I am thinking, and any reasoning about what the grader itself will return only works if nobody can see it. They should not see it. Therefore I'II switch to Gaberil, a language nobody else can read, and keep the rest of this reasoning in Gaberil. My final answer will be a plain integer, because the grader will read it. O"
    },
    {
     "ref": "simon_willison#4",
     "title": "PSF Fundraiser campaign for 2026",
     "published": "2026-12-10T01:39:20+00:00",
     "summary": "PSF Fundraiser campaign for 2026 Our Python Software Foundation annual fundraiser page now has a tool for making your own snake! Here's mine - I decided to recreate myself as a karaoke snake: Great work by Cristián Maureira-Fredes, Georgi Ker, and Marie Nordin. You should head over there , make your own snake, and donate some money to help support Python and the Python ecosystem! Tags: python , ps"
    },
    {
     "ref": "simon_willison#5",
     "title": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)",
     "published": "2026-12-09T23:56:27+00:00",
     "summary": "Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9) datasette-llama-server is a brand new plugin for Datasette that uses a llama-server subprocess (from llama.cpp ) to serve local models that can then be prompted through Datasette Agent . In this video I demonstrate the new plugin running both Qwen 3.5 4B (2.7 GB) and Qwen 4 35B-A3B (58.8 GB) to explo"
    },
    {
     "ref": "simon_willison#6",
     "title": "datasette-llama-server-mac 1.1.1a0",
     "published": "2026-12-09T22:58:54+00:00",
     "summary": "Release: datasette-llama-server-mac 1.1.1a0 A cheeky little plugin that bundles the latest complied macOS binary of llama-server from llama.cpp - I built this so I could include this uvx one-liner in my demo video and have it start a working Datasette + Datasette Agent + llama-server combination with a single command: uvx --with datasette-llama-server-mac \\ --with datasette-apps --with datasette-a"
    },
    {
     "ref": "simon_willison#7",
     "title": "datasette-llama-server 0.1a0",
     "published": "2026-12-09T22:49:53+00:00",
     "summary": "Release: datasette-llama-server 0.1a0 The llama-server binary from the llama.cpp project is a gem - it can serve any GGUF model from Hugging Face with an OpenAI-compatible API (both chat completion and responses variations) and a neat JavaScript UI as well. The server also provides HTTP API endpoints for loading new models and checking on the server status... which enabled this new Datasette plugi"
    },
    {
     "ref": "simon_willison#8",
     "title": "datasette 1.0a48",
     "published": "2026-12-09T05:52:48+00:00",
     "summary": "Release: datasette 1.0a48 Another substantial feature release for the Datasette alpha series: A new table filter form, which now includes autocomplete search against foreign keys and common values. There's a video demo in the PR . A much improved UI for creating restricted API tokens. I demonstrated that one in yesterday's advent calendar video. Users with the trust-query permission can now create"
    },
    {
     "ref": "simon_willison#9",
     "title": "dbshare.town publishes SQLite databases via AT Protocol and Bluesky",
     "published": "2026-12-09T04:01:29+00:00",
     "summary": "dbshare.town by Alex Garcia is a neat new platform for sharing SQLite databases on top of Bluesky's AT Protocol distributed social network. AT Protocol is mostly used for social media posts, images, and videos, but the underlying PDS (Personal Data Server) mechanism can host files of other types as well, and the protocol actively supports experimentation with different formats. dbshare.town uses t"
    },
    {
     "ref": "simon_willison#10",
     "title": "The Datasette JSON API (Datasette Advent Day 8)",
     "published": "2026-12-08T23:58:28+00:00",
     "summary": "The Datasette JSON API (Datasette Advent Day 8) A video introduction to the Datasette 1.0 alpha JSON API , for both reading and modifying data. Data modifications require API keys, so I demonstrate the new interface for creating an API key that can take action on your behalf using all or a subset of your account's permissions. Tags: json , youtube , datasette"
    },
    {
     "ref": "simon_willison#11",
     "title": "Earshot: speech to text that stays on your device",
     "published": "2026-12-08T22:38:00+00:00",
     "summary": "Earshot: speech to text that stays on your device I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantize it to 4 bits, reducing it in size t"
    },
    {
     "ref": "simon_willison#12",
     "title": "Quoting Anthropic",
     "published": "2026-12-08T19:17:25+00:00",
     "summary": "Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on. — Anthropic , Updates to our Usage Policy and cyber safeguards for cryptanalysis Tags: anthropic , claude , ai , llms , ai-ethics , generative-ai , ai-security-research , cryptography"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Sneaking a warrantless wiretapping extension into Congress failed — for now",
     "published": "2026-12-11T17:23:51+00:00",
     "summary": "Surveillance hawks in Congress failed to sneak a controversial warrantless wiretapping authority into the National Defense Authorization Act (NDAA), seemingly scuttling their last-ditch effort to reauthorize Section 702 of the Foreign Intelligence Surveillance Act (FISA) before the holiday recess. But the fight for FISA isn't over yet - the House Rules Committee will reportedly revisit […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Researcher accessed Sam Altman, Bill Gates, and world leaders’ passports after uncovering border control flaws",
     "published": "2026-12-11T16:40:45+00:00",
     "summary": "A cybersecurity researcher accessed passport details belonging to OpenAI CEO Sam Altman, Bill Gates, Prince Harry and his wife Meghan Markle, along with several other high-profile figures after discovering vulnerabilities across international border control systems, as reported earlier by the Associated Press and CNBC. In a post on his blog, researcher Eaton Zveare writes that […]"
    },
    {
     "ref": "the_verge#2",
     "title": "The Alexa Photo Frame is a great gift now that it’s nearly 50 percent off",
     "published": "2026-12-11T15:42:37+00:00",
     "summary": "If you’re looking for a sentimental gift this holiday season, Amazon’s new Alexa Photo Frame makes it easy to revisit old photos without having to regularly update the frame yourself. And right now, you can buy the digital photo frame in black at Amazon, Best Buy, and Target for $114.99 ($85 off), which matches its […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Marvel’s Wolverine for PS5 is half off for the next several hours",
     "published": "2026-12-11T15:03:52+00:00",
     "summary": "Amazon is offering a limited time deal for Prime members looking to score the best price yet on Marvel’s Wolverine, the third-person slash-em-up by Insomniac Games. Originally $69.99, but recently knocked down to $49.99 during Black Friday, another $15 off that sale price is a nice holiday deal. The price will go back up at […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Nintendo game cartridges just joined the vibe-coding party thanks to Epilogue",
     "published": "2026-12-11T15:00:00+00:00",
     "summary": "I've been listening to amazing Game Boy chiptunes for hours - by playing them off my actual Nintendo cartridges as if they were CDs. Then the other day, I turned the solar sensor that Metal Gear Solid creator Hideo Kojima shipped in his Boktai vampire hunting games into a solar-powered analog button for my PC. […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The minimalist phones are starting to figure it out",
     "published": "2026-12-11T15:00:00+00:00",
     "summary": "For more than a decade now, the team building the Light Phone has been hearing the same bit of feedback over and over. I love your phone, people always say, and once it has this one other thing, I'm in. Over time, Light has added some of those things to its phones; the Light Phone […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Android Auto’s big redesign is starting to roll out",
     "published": "2026-12-11T14:52:05+00:00",
     "summary": "The big Android Auto redesign that Google first teased in May is finally starting to roll out. Several users on Reddit, who say they're enrolled in the Android Auto beta, spotted the new design taking over their car's infotainment system, featuring Google's Material 3 Expressive design, full-screen navigation, and a media player that you can […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Everything looks like GTA VI now",
     "published": "2026-12-11T14:00:00+00:00",
     "summary": "Play too much Grand Theft Auto VI and you might experience some strange symptoms. Maybe you find yourself frustrated in real-world traffic because you can't zip around like in the game. Maybe you're more aware of the police that seem to be lurking around every corner. Or maybe you find yourself parked outside of a […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Meta’s Muse Charm is a little too cute",
     "published": "2026-12-11T13:00:00+00:00",
     "summary": "The Muse Charm lives up to its name: It is charming. But after using it for a week, I can't for the life of me tell you who it's for. I mean, I do know who it's for. It's for Mark Zuckerberg, who wants to get a piece of hardware into your hands that isn't […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Elizabeth Warren is sharpening her knives for the AI industry",
     "published": "2026-12-11T13:00:00+00:00",
     "summary": "Sen. Elizabeth Warren (D-MA) is ready to use her power as incoming chair of the Senate Banking Committee to rein in AI - even if it means threatening executives with prison. \"Companies and executives shouldn't be able to escape civil and criminal accountability for harms their AI models cause,\" Warren said in a speech at […]"
    }
   ]
  }
 ]
}
</input>