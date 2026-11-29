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
     "title": "2026 Kindle Paperwhite review: Page-turn buttons are back, for a price",
     "published": "2026-11-28T12:00:20+00:00",
     "summary": "Kindles are getting costlier faster than they're getting better."
    },
    {
     "ref": "ars_technica#1",
     "title": "The best Black Friday deals Ars could find",
     "published": "2026-11-27T17:05:37+00:00",
     "summary": "Perhaps some commerce, to help all the Turkey Day leftovers go down easier?"
    },
    {
     "ref": "ars_technica#2",
     "title": "Intel faced a choice: Give Trump 10% or face the consequences",
     "published": "2026-11-27T12:05:01+00:00",
     "summary": "Intel faced pressure to surrender a 10% stake to unlock billions in promised grants."
    },
    {
     "ref": "ars_technica#3",
     "title": "Books, bikes, and The Burbs: These are Ars staff’s holiday gift picks for 2026",
     "published": "2026-11-27T11:30:04+00:00",
     "summary": "We polled the Ars staff about their favorite pickups this year; here's the list."
    },
    {
     "ref": "ars_technica#4",
     "title": "Volvo's big batteries: We drive its updated 2028 plug-in hybrids",
     "published": "2026-11-27T08:00:53+00:00",
     "summary": "There’s just one thing we still don’t know: How much will they cost?"
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "להביא סוכנים לפרודקשן ואז לתקוף אותם בעצמכם: האירועים המומלצים של השבוע",
     "published": "2026-11-28T17:00:58+00:00",
     "summary": "ההייטק הישראלי לא עוצר: הנה המיטאפים, הכנסים והרצאות הטכנולוגיה המסקרנים שצפויים בקרוב. בפיזי או ברשת – אלו אירועי ההייטק המומלצים שאתם רוצים לשריין להם מקום ביומן. מארגנים אירוע או שמעתם על אירוע לקהילה הטכנולוגית בישראל? מוזמנים לעדכן אותנו כאן ולפרסם אותו בחינם בלוח האירועים שלנו. Agents at Work: Delegate, Automate, Stay in Control מתי? 7 […] The post להביא סוכנים לפרודקשן ואז לתקוף אותם בעצמכם"
    },
    {
     "ref": "geektime#1",
     "title": "החוקרים הישראלים שמלמדים AI לעצב פונטים",
     "published": "2026-11-28T11:12:45+00:00",
     "summary": "לפני עשר שנים, בסתיו 2016, התכנסו בוורשה הצוננת שבפולין נציגי גוגל, מיקרוסופט, אפל ואדובי, עמדו כנראה בפעם הראשונה בהיסטוריה יחדיו על במה, והכריזו על הסטנדרט (תקן) המשותף של הפונטים הווריאביליים. הפונטים (גופנים) שרובנו מכירים הם סטטיים ואינם ווריאביליים (משתנים). כאשר אנחנו משנים את הסגנון להיות נטוי (Italic), בעצם אנחנו מקבלים גרסה שונה לחלוטין של הפונט, […] The post החוקרים הישראלים שמלמדים AI "
    },
    {
     "ref": "geektime#2",
     "title": "לכל אחד יש פודקאסט? המספרים שמאחורי שוק הפודקאסטים הישראלי",
     "published": "2026-11-28T08:24:02+00:00",
     "summary": "ממדיום שולי של יודעי דבר עילאיים שמאזינים ל-Serial, הפודקאסטים נכנסו היטב למיינסטרים הישראלי וסביר להניח שכבר שמעתם את הבדיחה \"לכל אחד יש פודקאסט\". אבל כמה פודקאסטים פעילים באמת יש בישראל? שנת שיא בהשקות של פודקאסטים חדשים על פי הנתונים החדשים שהגיעו לידי גיקטיים, נכון לחודש נובמבר 2026 ישנם 1,249 פודקאסטים פעילים בעברית, מתוכם 286 הינם […] The post לכל אחד יש פודקאסט? המספרים שמאחורי שוק הפודקאסט"
    },
    {
     "ref": "geektime#3",
     "title": "אקזיט-לא-אקזיט, יוניקורן בן 3 חודשים ו-750 מיליון דולר. אין ספק שהיה כאן מעניין החודש",
     "published": "2026-11-27T13:29:51+00:00",
     "summary": "חודש נובמבר בהייטק הישראלי הוכיח שוב שגם כשהכותרות מדברות על אקזיט או עסקת \"לא-רכישה\" מסקרנת של הסטארטאפ דקארט על ידי אמזון, מתחת לפני השטח הכסף הגדול ממשיך לזרום. עם 750 מיליון דולר שגויסו, חד קרן חדש שנולד במהירות שיא ושורה של אקזיטים – הנה כל המספרים והעסקאות שעשו את החודש. חד קרן חריג הסטארטאפים הישראליים […] The post אקזיט-לא-אקזיט, יוניקורן בן 3 חודשים ו-750 מיליון דולר. אין ספק שהיה כאן מענ"
    },
    {
     "ref": "geektime#4",
     "title": "המודרים מנסים להביא את GTA 6 למחשב לפני Rockstar. אבל עורכי הדין כבר בדרך אליהם",
     "published": "2026-11-27T09:15:17+00:00",
     "summary": "אני לא יודע אם שמתם לב, אבל לפני שבוע שוחרר משחק אינדי קטן וצנוע בשם GTA 6 שהספיק להרוויח מיליארדי דולרים ולעשות היסטוריה. אנחנו כבר כתבנו לכם מה אנחנו חושבים עליו במיני ביקורת שלנו, וגם הוזמנו להתארח בפודקאסט \"אחד ביום\" כדי לדבר עליו. אבל ישנה קבוצה שממש לא מרוצה מההשקה הזאת: שחקני ה-PC. ב-Rockstar Games […] The post המודרים מנסים להביא את GTA 6 למחשב לפני Rockstar. אבל עורכי הדין כבר בדרך אליהם "
    },
    {
     "ref": "geektime#5",
     "title": "אני לא מאמין שאני אומר את זה, אבל אני מת על Muse של מטא",
     "published": "2026-11-27T07:27:11+00:00",
     "summary": "יום שישי, ערב סוכות, בשעות אחר הצהריים. צ'יפ שולח לי התראה שהוא מצא לי כרטיסים למופע הפרידה של טייכר וזרחוביץ'. הייתי בטוח שהוא טועה. בכל זאת, בעמוד הפייסבוק הודיעו שהמכירה תיפתח רק בשבוע הבא, ולא פירטו איפה זה יקרה. נכנסתי לאתר שצ'יפ מצא, ותוך כמה דקות היו לי כרטיסים במקומות מצוינים. עד היום אני לא […] The post אני לא מאמין שאני אומר את זה, אבל אני מת על Muse של מטא appeared first on גיקטיים ."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "PocketBase has moved off GitHub",
     "published": "2026-11-28T22:12:15+00:00",
     "summary": "Article URL: https://github.com/pocketbase/pocketbase/issues/7872 Comments URL: https://news.ycombinator.com/item?id=50682659 Points: 226 # Comments: 96"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "The importance of understanding what the fuck is going on",
     "published": "2026-11-28T21:41:36+00:00",
     "summary": "Article URL: https://blog.jsbarretto.com/post/understanding Comments URL: https://news.ycombinator.com/item?id=50682381 Points: 167 # Comments: 89"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Show HN: I made a tiny live replica of SFO",
     "published": "2026-11-28T20:19:37+00:00",
     "summary": "Hey all! For the past few weeks, I've been working on a tiny replica of SFO that runs in the browser. It has live planes, real ATC, custom liveries, AirTrain, BART, and a TON of easter eggs! I grew up in the bay area and have spent a lot of time at this airport, so it felt like a good way to pay omage to a place that almost feels like a second home. I welcome feedback, and hope you have fun explor"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Gmail \"Send as\" ends January 2027",
     "published": "2026-11-28T20:07:37+00:00",
     "summary": "Article URL: https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing Comments URL: https://news.ycombinator.com/item?id=50681509 Points: 315 # Comments: 194"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "M 5.0 earthquake - 5 km SW of Manhattan Beach, CA",
     "published": "2026-11-28T17:53:53+00:00",
     "summary": "Article URL: https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive Comments URL: https://news.ycombinator.com/item?id=50680175 Points: 169 # Comments: 99"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Computer Disease (2020)",
     "published": "2026-11-28T17:12:25+00:00",
     "summary": "Article URL: https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/ Comments URL: https://news.ycombinator.com/item?id=50679708 Points: 211 # Comments: 81"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Silently degrading the model's capabilities is sabotage",
     "published": "2026-11-28T15:55:54+00:00",
     "summary": "Article URL: https://twitter.com/TimSweeneyEpic/status/2126682647862862063 Comments URL: https://news.ycombinator.com/item?id=50678901 Points: 699 # Comments: 285"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Physics Breakthrough Simulator",
     "published": "2026-11-28T14:52:45+00:00",
     "summary": "Article URL: https://pages.ethanmdavidson.com/ai-physics-breakthrough Comments URL: https://news.ycombinator.com/item?id=50678273 Points: 166 # Comments: 62"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims",
     "published": "2026-11-28T11:57:04+00:00",
     "summary": "Article URL: https://malspark.com/blog/malicious-gguf-models-hugging-face/ Comments URL: https://news.ycombinator.com/item?id=50676752 Points: 279 # Comments: 89"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Audible removes download option for purchased audiobooks",
     "published": "2026-11-28T11:51:27+00:00",
     "summary": "Article URL: https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks Comments URL: https://news.ycombinator.com/item?id=50676723 Points: 1179 # Comments: 452"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Farewell",
     "published": "2026-11-28T11:42:26+00:00",
     "summary": "Article URL: https://github.com/p-e-w/heretic/issues/601 Comments URL: https://news.ycombinator.com/item?id=50676672 Points: 1057 # Comments: 418"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Does Task Framing Change How Claude Code Works? A Preliminary Study",
     "published": "2026-11-28T10:37:40+00:00",
     "summary": "Article URL: https://xinyadu.github.io/blog/claude-code-sabotage.html Comments URL: https://news.ycombinator.com/item?id=50676390 Points: 935 # Comments: 360"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Diablo II",
     "published": "2026-11-28T09:54:19+00:00",
     "summary": "Article URL: https://www.filfre.net/2026/11/diablo-ii/ Comments URL: https://news.ycombinator.com/item?id=50676199 Points: 267 # Comments: 98"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "How Engineers Designed a Mission to One of Jupiter’s Icy Moons",
     "published": "2026-11-26T14:00:02+00:00",
     "summary": "On 3 December 2026, a 30.5-meter-wide space probe will slingshot past Earth, picking up the speed it needs to reach Jupiter in 2030. The Europa Clipper is designed to investigate Jupiter’s enigmatic moon Europa and look for places that could support life in the ocean beneath the moon’s thick shell of ice. Tim Larson is the project manager for the mission at the Jet Propulsion Laboratory, and he sp"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Mitsubishi Electric Research Lab CEO on How He Reached the C-Suite",
     "published": "2026-11-24T19:00:01+00:00",
     "summary": "The trajectory from researcher to top executive at a leading R&D organization doesn’t happen overnight. It took Anthony Vetro nearly 30 years to climb the corporate ladder at Mitsubishi Electric Research Laboratories , in Cambridge, Mass. He joined MERL in 1996, right out of college, and he has worked there ever since. Vetro probably is best known for his research in multimedia signal processing, "
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Learn How 5G NTN Architecture, Mobility, and Testing Shape 6G",
     "published": "2026-11-23T14:08:53+00:00",
     "summary": "What you will learn about: How 3GPP standards from Release 15 to Release 19 built the foundation of NR-NTN, and why NTN extends 5G coverage to oceans, rural regions, and disaster zones. How transparent and regenerative satellite payload architectures differ, and what each choice means for round trip time, link budget, and hardware complexity. Why long distances, fast-moving satellites, and Doppler"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The Download: Innovators Under 35 nominations are open, and a bionic window into the mind",
     "published": "2026-11-27T13:00:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Our 2027 Innovators Under 35 competition is now open Every year, MIT Technology Review honors 35 of the world’s brightest young scientists, entrepreneurs, and inventors in our Innovators Under 35 list.…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Our 2027 Innovators Under 35 competition is now open",
     "published": "2026-11-27T10:48:47+00:00",
     "summary": "Every year, the editors at MIT Technology Review select 35 of the world’s top young scientists, entrepreneurs, and inventors to honor as our newest class of Innovators Under 35. And starting today, our 2027 competition is officially open for nominations. We’re on the hunt for researchers and founders who are engineering solutions to some of…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "How cutting-edge prosthetics can help probe the human mind",
     "published": "2026-11-27T10:00:00+00:00",
     "summary": "Over the last few weeks, I’ve been talking to Alexander (Avi) Davidson. There are a lot of remarkable things about Avi. He sustained a horrific injury as a teenager, which left him paralyzed and without a left hand. Today, he uses his own experience to guide his practice as a trauma therapist. He’s also taking…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "The Download: Better bionic hands and AI’s natural-gas boom",
     "published": "2026-11-26T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. The next generation of bionic hands is here—and they can feel Avi Davidson lost his left hand as a teenager. Since then, he’s cycled through a few prosthetics. But his latest…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "The next generation of bionic hands is here—and they can feel",
     "published": "2026-11-26T09:59:00+00:00",
     "summary": "Avi Davidson lost his left hand as a teenager. Since then, he’s cycled through a few prosthetics. But his latest is different—it’s wired up to nerves in the upper part of his forearm and allows him to feel pressure. For the first time in years, he can use his left limb to handle delicate objects…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Code-driven AI illustrations are more useful than images from dedicated image models",
     "published": "2026-11-28T17:45:40+00:00",
     "summary": "An interesting trend in frontier LLMs released in the second half of 2026 is that they tend to be much better at visual reasoning and creative \"design\" than their predecessors. If you ask these text-output models to create a 2D image (or a 3D model, as discussed here previously ), you're very likely to get a useful result, and you may even get one that's aesthetically impressive. Most importantly,"
    },
    {
     "ref": "simon_willison#1",
     "title": "datasette-charts-pie 0.1a0",
     "published": "2026-11-28T06:28:23+00:00",
     "summary": "Release: datasette-charts-pie 0.1a0 I don't like pie charts or donut charts, so I left them out of datasette-charts - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are! Here are live demos (in Datasette Lite) of Pie , Donut , Sunburst , Rose . Tags: datasette-charts , datasette , visualization"
    },
    {
     "ref": "simon_willison#2",
     "title": "datasette-charts 0.4a0",
     "published": "2026-11-27T23:57:17+00:00",
     "summary": "Release: datasette-charts 0.4a0 The new datasette-charts plugin has its own plugin hook to allow other plugins to define new chart types, but I hadn't actually used it for anything yet. I had Claude Opus 5.5 build an experimental plugins just to try out the hook and it came up with a bunch of friction points in the design. This release addresses those, which should make building additional chart p"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-mcp 0.4",
     "published": "2026-11-27T00:26:17+00:00",
     "summary": "Release: datasette-mcp 0.4 Fixed for compatibility with Datasette 1.0a44 . Tags: model-context-protocol , datasette"
    },
    {
     "ref": "simon_willison#4",
     "title": "Quoting Jack Despain Zhou",
     "published": "2026-11-26T15:09:31+00:00",
     "summary": "Among the many already existing effects of AI has been a great de-individualization. I open a YouTube video, and I hear Claude. I sit in a conference presentation, and I hear Claude. I open my email inbox, and I find pitches and articles from ostensibly serious people with ostensibly serious credentials attached to ostensibly serious institutions who want to publish things attached to their reputa"
    },
    {
     "ref": "simon_willison#5",
     "title": "sqlite3_rsync: Database Remote-Copy Tool For SQLite",
     "published": "2026-11-26T06:08:25+00:00",
     "summary": "sqlite3_rsync: Database Remote-Copy Tool For SQLite This additional SQLite tool has been around for a while now - it was added as \"experimental\" in SQLite 3.47.0 in October 2024 and enhanced in SQLite 3.50.0 in May 2025 . It was only today that I understood one of its most attractive characteristics. Normally, if you want to grab a snapshot copy of a SQLite database, you need to use either the bac"
    },
    {
     "ref": "simon_willison#6",
     "title": "The New York Times warns photographers not to update Photoshop over AI features",
     "published": "2026-11-26T05:08:46+00:00",
     "summary": "My comment on The New York Times warns photographers not to update Photoshop over AI features — Hacker News. I had a NYT photographer take my picture at my home earlier this year (for a story about Moltbook, oddly enough). At one point I asked if they could fix things up if I had a stain on my shirt and they said absolutely not - they present photographs as they were taken, with cropping and balan"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Almost every great Black Friday deal is still available",
     "published": "2026-11-29T00:29:18+00:00",
     "summary": "Black Friday has passed, but that doesn’t mean you missed out. Far from it. Almost all of the same deals from yesterday are still available, but some retailers plan to end theirs once the clock turns to early Sunday morning. True, expired deals you had your eye on are likely to return for Cyber Monday, […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Govee’s smart outdoor lights are 30 percent off just in time for the holidays",
     "published": "2026-11-28T21:15:00+00:00",
     "summary": "If you’re starting to decorate for the holidays, Govee’s 50-foot Permanent Outdoor Lights 2 are currently on sale at Amazon and Govee for $125.99 ($54 off) for Black Friday, matching their lowest price to date. If you need a longer strand, the 100-foot string is down to $179.99 ($100 off) at Amazon, Walmart, and Govee, […]"
    },
    {
     "ref": "the_verge#2",
     "title": "A tech girlie’s Black Friday guide to fabulous nails",
     "published": "2026-11-28T20:15:00+00:00",
     "summary": "You may have noticed some chic press-on nails in The Verge’s product photography over the last few years. I say this because some of you have commented on posts asking where I get these nails. The answer: I buy them in bulk on various shopping holidays like Black Friday, Cyber Monday, and Amazon’s various Prime […]"
    },
    {
     "ref": "the_verge#3",
     "title": "People are pissed about Shrek 5’s new look",
     "published": "2026-11-28T20:04:57+00:00",
     "summary": "A new Shrek 5 teaser was posted to X this morning, and many fans are not thrilled with the tweaks to the characters' classic looks. People had already been grumbling about the more modern animation style when a teaser dropped in June. But today's post, showing off an extended cast of characters, has drawn even […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Birdbuddy’s latest smart feeders are still at their low Black Friday prices",
     "published": "2026-11-28T19:15:00+00:00",
     "summary": "If you’ve been wondering which winged visitors have been frequenting your backyard, wonder no more as Birdbuddy’s entire lineup of smart feeders is discounted for Black Friday — including the recently released Nook and Home models. You have a few options to choose from, but our favorite, the Birdbuddy Nook, is on sale directly from […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Samsung is testing a feature that changes the angle of photos you’ve already taken",
     "published": "2026-11-28T18:54:58+00:00",
     "summary": "Android Authority found code in the beta for One UI 9.5 referring to a feature called Recompose that might let you change the angle of a photo after you've taken it. The code is part of Samsung's Photo Editor app and builds on the existing Move tool. Users would be able to toggle between Move […]"
    },
    {
     "ref": "the_verge#6",
     "title": "You can save $20 on Nimble’s splittable 10,000mAh power bank right now",
     "published": "2026-11-28T18:15:00+00:00",
     "summary": "Thanks to a lingering Black Friday promo, Nimble’s 10,000mAh SharePower portable charger is available from Nimble and Amazon (for Prime members) for $59.96 ($20 off), which is the lowest price we’ve seen for the clever charging gadget. The discount extends to all four colors, too, though the blue hue is currently only available directly from […]"
    },
    {
     "ref": "the_verge#7",
     "title": "You can get a Pixel 11 Pro for what flagship phones used to cost",
     "published": "2026-11-28T17:15:00+00:00",
     "summary": "Before the RAM crisis, you could get a new, high-end phone for well under $1,000. Those days are gone, and flagship phones now start at a grand or more. Not to mention that you can easily spend double that on a phone that folds in half. But let’s turn back the clock for a moment […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Here’s what other Verge readers bought during Black Friday",
     "published": "2026-11-28T16:17:05+00:00",
     "summary": "We’ve covered a lot of deals so far that we think are fantastic during Black Friday, but readers gravitated to some more than others. Price is a major factor, unsurprisingly, but for the holidays, some people care more about novelty above all else. They just want to gift something cool (or get something nice for […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Police reportedly turn water cannons on protesters outside Meta offices in India",
     "published": "2026-11-28T16:04:47+00:00",
     "summary": "Police in the Indian state of Haryana turned water cannons on protesters from the opposition Congress party outside Meta's offices, according to Reuters. The protests are just the latest from the party's youth wing, which has accused Meta of bowing to pressure from Prime Minister Narendra ​Modi's Bharatiya Janata Party (BJP) and censoring Congress party […]"
    }
   ]
  }
 ]
}
</input>