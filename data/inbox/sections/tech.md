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
     "title": "My smoke alarm expired like a carton of milk—your holiday gadgets don’t have to",
     "published": "2026-12-25T11:00:28+00:00",
     "summary": "This holiday season, give the gift of repairability."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "זה עולה כסף, אבל שווה: מנכ\"ל דואולינגו מסביר למה הוא משבית את החברה לשבועיים",
     "published": "2026-12-27T08:24:44+00:00",
     "summary": "אחד הטיפים של דואולינגו למי שרוצים לשמור על הסטריק – רצף ימי הלמידה שלהם באפליקציה – הוא לכוון שעון מעורר ל-23:50, למקרה שהצלחתם איכשהו להתעלם ממבול ההתראות של הינשוף הירוק לאורך היום. אבל בזמן שהחברה לא משחררת מכם לשנייה, מתברר שהעובדים שלה דווקא מקבלים הפסקה של שבועיים – ועכשיו המנכ\"ל שלה מסביר למה. מי ישלח […] The post זה עולה כסף, אבל שווה: מנכ\"ל דואולינגו מסביר למה הוא משבית את החברה לשבועיים"
    },
    {
     "ref": "geektime#1",
     "title": "נחשפה \"כומתת המיינקראפט\" החדשה של חיל הגיקים של צה\"ל",
     "published": "2026-12-27T07:28:22+00:00",
     "summary": "לצד הכומתות האדומות, הסגולות, הירוקות והשחורות שכולנו מכירים מהשירות הצבאי, בקרוב נראה על הכתפיים והראשים של החיילים כומתה שנראית כאילו הורדה ישירות משרת של מיינקראפט. מדובר בכומתה החדשה, בעיצוב טורקיז בהיר מפוקסל, שתשמש את המשרתים בזרוע הרובוטיקה הנבנית בימים אלו על ידי צה\"ל. למרבה המזל הם פשוט יקבלו אותה עם הגיוס ולא יידרשו לשלם 5 […] The post נחשפה \"כומתת המיינקראפט\" החדשה של חיל הגיקים של צה\"ל"
    },
    {
     "ref": "geektime#2",
     "title": "פיתוח ומוצר מסרבים להיות אויבים: 3 המלצות גיקיות לשבוע הקרוב",
     "published": "2026-12-26T18:46:21+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Legal & Governance 2027 מתי? 30 בדצמבר (09:00-12:00) איפה? מתחם […] The post פיתוח ומוצר מסרבים להיות אויבים: 3 המל"
    },
    {
     "ref": "geektime#3",
     "title": "הנקמה של מייקל סקוט: למה המשקיעים עפים פתאום על חברות נייר והדפסה ותיקות?",
     "published": "2026-12-26T14:47:28+00:00",
     "summary": "אני חובב גדול של \"המשרד\", ויש מי שיאמרו – גדול מדי. אין משפט חוכמה אחד שאפשר לקחת ממייקל סקוט (סטיב קארל בתפקידו האלמותי) – יש כנראה איפשהו באזור ה-300. אחד מהם הוא ש\"עסקים אמיתיים נעשים על נייר\". יותר מ-20 שנה אחרי שהסדרה עלתה לאוויר, ועל רקע הזינוק ביכולות ה-AI, נראה שהוא צדק – ויש מניה […] The post הנקמה של מייקל סקוט: למה המשקיעים עפים פתאום על חברות נייר והדפסה ותיקות? appeared first on גיקטי"
    },
    {
     "ref": "geektime#4",
     "title": "למה אחרי 4 שנים וחסכון של עשרות אלפי שקלים הרכב הבא שלי לא יהיה חשמלי?",
     "published": "2026-12-26T08:42:37+00:00",
     "summary": "ב-2022 עשיתי את אחת הרכישות הגדולות והמשמעותיות הראשונות בחיי, וקניתי רכב ראשון (ויחיד) מהניילונים. אבל זו לא היתה סתם קנייה של רכב. זה היה הרגע שבו החלטתי שהגיע הזמן לעשות את המעבר הגדול עוד יותר, ולעבור לרכב חשמלי. יותר מ-60 אלף קילומטרים אחרי, ולמרות שעברו כבר לא מעט שנים, יש לי לא מעט להגיד על […] The post למה אחרי 4 שנים וחסכון של עשרות אלפי שקלים הרכב הבא שלי לא יהיה חשמלי? appeared first on"
    },
    {
     "ref": "geektime#5",
     "title": "מנהלת המוצר בנתה פיצ'ר בקלוד? ב-42% מהחברות הקוד הזה נזרק לפח",
     "published": "2026-12-25T14:17:16+00:00",
     "summary": "מנהלת המוצר שלחה לכם לינק לפיצ'ר שהיא בנתה לבד עם קלוד בכמה שעות. שיחקתם איתו קצת ו… וואלה – עובד. עכשיו היא רוצה לדעת מתי אפשר להעלות אותו לפרודקשן, ואתם מנסים להבין איך להסביר לה שאתם בכלל מתחילים לפתח אותו רק בספרינט הבא. סטארטאפ ישראלי שוחח עם 131 חברות תוכנה וגילה למה הקוד שמג'נרטים מנהלי […] The post מנהלת המוצר בנתה פיצ'ר בקלוד? ב-42% מהחברות הקוד הזה נזרק לפח appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#6",
     "title": "הישראלי שיצר את הקאפצ'ה ממציא אותה מחדש: \"בעוד חמש שנים מעט מאוד אתרים יהיו מיועדים לבני אדם\"",
     "published": "2026-12-25T09:35:59+00:00",
     "summary": "עד לפני כמה שנים, מנגנוני CAPTCHA היו הדרך של אתרים ופלטפורמות לבלום בוטים למיניהם מלהציף אותם בעזרת בקשות כמו סמנו באילו תמונות יש אופניים, גשרים, סטארטאפים ישראליים שמצטלמים עם כלבים או רמזורים. עכשיו, בין פיתוחים מטורפים כמו Skydive של OpenAI והיכולות הבסיסיות של כל אייג'נט, די ברור לכולם ש\"האתגר\" של \"האם אתה רובוט\" פשוט לא […] The post הישראלי שיצר את הקאפצ'ה ממציא אותה מחדש: \"בעוד חמש שנים מע"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Is buffer overflow detection already clean in Qwen3-32B?",
     "published": "2026-12-26T21:18:28+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b Comments URL: https://news.ycombinator.com/item?id=51066798 Points: 161 # Comments: 38"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "UK Pirate Radio – Archive of British pirate radio stations",
     "published": "2026-12-26T20:44:20+00:00",
     "summary": "Article URL: https://ukpirateradio.co.uk/ Comments URL: https://news.ycombinator.com/item?id=51066416 Points: 179 # Comments: 51"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "C/C++: Faster Than Light Compiler",
     "published": "2026-12-26T20:23:20+00:00",
     "summary": "Article URL: https://rysana.com/ftlc Comments URL: https://news.ycombinator.com/item?id=51066178 Points: 151 # Comments: 132"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Filling arbitrary shapes with non-overlapping procedural floral patterns",
     "published": "2026-12-26T20:01:22+00:00",
     "summary": "Article URL: https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/ Comments URL: https://news.ycombinator.com/item?id=51065904 Points: 251 # Comments: 13"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Proxmox VE flaw lets container console users run commands as root on the host",
     "published": "2026-12-26T17:35:31+00:00",
     "summary": "Article URL: https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root Comments URL: https://news.ycombinator.com/item?id=51063954 Points: 189 # Comments: 84"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Frontier AI arrives in laptop-sized open models approximately 11 months later",
     "published": "2026-12-26T16:19:19+00:00",
     "summary": "Article URL: https://epoch.ai/data-insights/laptop-open-models-eci-gap Comments URL: https://news.ycombinator.com/item?id=51062875 Points: 993 # Comments: 397"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Tell HN: Everyone is building something and no one is using anything",
     "published": "2026-12-26T15:10:46+00:00",
     "summary": "We have a serious supply and demand problem in software right now. There are thousands of amazing non \"fire and forget slop\" projects being released every single day but no one is actually installing and using any of it. Every person that is part of a niche community or used to be the audience is now spending all their time building their own thing for their community of users to also not try beca"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "The bitter lesson of biology: Compute doesn’t always win",
     "published": "2026-12-26T14:51:39+00:00",
     "summary": "Article URL: https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology Comments URL: https://news.ycombinator.com/item?id=51061657 Points: 371 # Comments: 390"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Pebble mosaic found at the school where Aristotle taught Alexander the Great",
     "published": "2026-12-26T06:07:48+00:00",
     "summary": "Article URL: https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/ Comments URL: https://news.ycombinator.com/item?id=51057952 Points: 221 # Comments: 60"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Pill designed to remove radioactive metals well tolerated in first human trial",
     "published": "2026-12-26T00:31:37+00:00",
     "summary": "Article URL: https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial Comments URL: https://news.ycombinator.com/item?id=51055663 Points: 314 # Comments: 75"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Roughly Here: Finds where you are from network delay alone",
     "published": "2026-12-25T20:55:43+00:00",
     "summary": "Article URL: https://roughlyhere.com/ Comments URL: https://news.ycombinator.com/item?id=51053815 Points: 289 # Comments: 127"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Project Skymetal: Incrementally Porting Bazel from Java to Rust",
     "published": "2026-12-25T19:02:26+00:00",
     "summary": "Article URL: https://github.com/bazelbuild/bazel/issues/32824 Comments URL: https://news.ycombinator.com/item?id=51052680 Points: 184 # Comments: 40"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "IEEE Virtual Career Fair Connected 11,000 Engineers With Jobs",
     "published": "2026-12-21T19:00:02+00:00",
     "summary": "For engineering graduates and experienced professionals alike, finding the right career opportunity often depends on access to employers, professional networks, and information about international job listings. Geographical boundaries and time zones can limit connections between talented individuals and organizations looking to recruit them. To address the challenge, IEEE held its first virtual Gl"
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "China’s Memory-Chip Makers Will Take on the World in 2027",
     "published": "2026-12-21T15:00:02+00:00",
     "summary": "In September, Chinese electronics maker Xiaomi began selling a version of its premium 18 Fold smartphone , which uses an advanced memory from Chinese memory maker CXMT. It’s the first consumer electronics device anywhere with such a memory, called LPDDR6 DRAM, and a milestone in the Chinese memory industry’s decades-long journey. Prior to 2016, Chinese companies weren’t at all relevant in the glob"
    },
    {
     "ref": "ieee_spectrum#7",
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
     "title": "Tiny trackers are unlocking the lives of insects",
     "published": "2026-12-25T10:00:00+00:00",
     "summary": "In an app on his phone, Jaret Daniels could see the line of small blue dots heading north from central Florida. They started near Gainesville and popped up again near Atlanta, in eastern Tennessee, and finally in southeastern Ohio. Daniels, an entomologist at the University of Florida, was watching a single monarch butterfly migrate north,…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "AI is giving people an extreme case of future shock",
     "published": "2026-12-24T10:00:00+00:00",
     "summary": "Last August, Louis Hyman, a professor of history at Johns Hopkins University, was at the beach in Ocean City, Maryland, playing with his son. While Hyman rested and enjoyed some quality time, Anthropic’s AI software Claude was toiling away, organizing what would turn out to be a more than 1,600-person conference on AI and the…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Quoting Sholto Douglas, Anthropic",
     "published": "2026-12-26T05:10:47+00:00",
     "summary": "5.6 is spiky - it is the smartest model available, but it is also too paranoid about rules, laws and guardrails. This obsession is the single greatest thing holding back our internal productivity (see pic 2 ) - we are making progress, but haven't fixed the issue yet. To get the most out of it, you need to regularly clean out the rules it makes for itself, and get it to check that it isn't over-com"
    },
    {
     "ref": "simon_willison#1",
     "title": "Pelican brass band Christmas carols",
     "published": "2026-12-25T15:45:33+00:00",
     "summary": "For Christmas Day, I had Claude (Opus 5.6) create this animated scene of a pelican brass band performing classic Christmas carols to an audience of lollipopping harbor seals. Don't miss the diva pelican hidden in the gift box at the back of the scene! Tags: claude"
    },
    {
     "ref": "simon_willison#2",
     "title": "How I build and release Datasette plugins (Datasette Advent Day 25)",
     "published": "2026-12-25T11:31:54+00:00",
     "summary": "How I build and release Datasette plugins (Datasette Advent Day 25) My full process for building and shipping a new Datasette plugin, using the datasette-plugin cookiecutter template , GitHub Actions, and a little bit of help from Claude Code. The plugin built in the video is datasette-sparklines , which turns JSON arrays of numbers into little inline charts. It's on PyPI and you can try it in Dat"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-sparklines 0.1",
     "published": "2026-12-25T08:57:27+00:00",
     "summary": "Release: datasette-sparklines 0.1 The plugin I built while recording this video . Tags: datasette"
    },
    {
     "ref": "simon_willison#4",
     "title": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24)",
     "published": "2026-12-24T22:58:15+00:00",
     "summary": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24) dbshare.town is Alex Garcia's project that supports publishing SQLite databases using the AT Protocol that backs Bluesky. In today's Datasette Advent video Alex shows how it works, its integration with Datasette Lite, and how using AT Protocol means Alex doesn't have to host any of the shared files himself despite opera"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "One company says Congress just gave it a green light for deep-sea mining",
     "published": "2026-12-26T13:00:00+00:00",
     "summary": "The Trump administration just certified one company's plans to mine the deep sea, the latest step in a contentious saga over what rules would govern such an endeavor. Democrats and lawmakers from other countries have criticized the Trump administration for attempting to unilaterally allow mining companies to raid the seafloor while international negotiations are still […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Europe finally builds world-class EVs — but will Americans pay the price?",
     "published": "2026-12-26T12:00:00+00:00",
     "summary": "Driven gently, the 2027 BMW iX3 50 xDrive can range for a class-whipping 430 miles in the real world, about 130 more than a Tesla Model Y Performance - enough for useful extra hours on the road before you recharge, especially around town. I tested BMW's much-hyped \"Neue Klasse\" EV alongside the 2027 Mercedes-Benz GLC […]"
    }
   ]
  }
 ]
}
</input>