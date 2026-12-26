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
    },
    {
     "ref": "ars_technica#1",
     "title": "Celebrate nature's wild and wacky creatures with Animal Oddballs",
     "published": "2026-12-24T18:44:38+00:00",
     "summary": "Ryan Reynolds narrates hilarious new docuseries for NatGeo—a sequel of sorts to last year's Underdogs"
    },
    {
     "ref": "ars_technica#2",
     "title": "A spacecraft looked back at Earth to see how to spot oceans on exoplanets",
     "published": "2026-12-24T15:00:23+00:00",
     "summary": "Watching Earth from spacecraft to understand what living planets look like."
    },
    {
     "ref": "ars_technica#3",
     "title": "The best tech of 2026 wasn't the stuff companies wanted me to buy",
     "published": "2026-12-24T13:00:41+00:00",
     "summary": "Cheap hardware, custom firmware, and the enduring joy of doing it yourself."
    },
    {
     "ref": "ars_technica#4",
     "title": "We made some big predictions for 2026 in spaceflight. How did we do?",
     "published": "2026-12-24T12:00:10+00:00",
     "summary": "We're still waiting on 14 of the 20 things we thought might happen in 2026."
    }
   ]
  },
  {
   "outlet": "Geektime (Israeli tech)",
   "lang": "he",
   "items": [
    {
     "ref": "geektime#0",
     "title": "למה אחרי 4 שנים וחסכון של עשרות אלפי שקלים הרכב הבא שלי לא יהיה חשמלי?",
     "published": "2026-12-26T08:42:37+00:00",
     "summary": "ב-2022 עשיתי את אחת הרכישות הגדולות והמשמעותיות הראשונות בחיי, וקניתי רכב ראשון (ויחיד) מהניילונים. אבל זו לא היתה סתם קנייה של רכב. זה היה הרגע שבו החלטתי שהגיע הזמן לעשות את המעבר הגדול עוד יותר, ולעבור לרכב חשמלי. יותר מ-60 אלף קילומטרים אחרי, ולמרות שעברו כבר לא מעט שנים, יש לי לא מעט להגיד על […] The post למה אחרי 4 שנים וחסכון של עשרות אלפי שקלים הרכב הבא שלי לא יהיה חשמלי? appeared first on"
    },
    {
     "ref": "geektime#1",
     "title": "מנהלת המוצר בנתה פיצ'ר בקלוד? ב-42% מהחברות הקוד הזה נזרק לפח",
     "published": "2026-12-25T14:17:16+00:00",
     "summary": "מנהלת המוצר שלחה לכם לינק לפיצ'ר שהיא בנתה לבד עם קלוד בכמה שעות. שיחקתם איתו קצת ו… וואלה – עובד. עכשיו היא רוצה לדעת מתי אפשר להעלות אותו לפרודקשן, ואתם מנסים להבין איך להסביר לה שאתם בכלל מתחילים לפתח אותו רק בספרינט הבא. סטארטאפ ישראלי שוחח עם 131 חברות תוכנה וגילה למה הקוד שמג'נרטים מנהלי […] The post מנהלת המוצר בנתה פיצ'ר בקלוד? ב-42% מהחברות הקוד הזה נזרק לפח appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#2",
     "title": "הישראלי שיצר את הקאפצ'ה ממציא אותה מחדש: \"בעוד חמש שנים מעט מאוד אתרים יהיו מיועדים לבני אדם\"",
     "published": "2026-12-25T09:35:59+00:00",
     "summary": "עד לפני כמה שנים, מנגנוני CAPTCHA היו הדרך של אתרים ופלטפורמות לבלום בוטים למיניהם מלהציף אותם בעזרת בקשות כמו סמנו באילו תמונות יש אופניים, גשרים, סטארטאפים ישראליים שמצטלמים עם כלבים או רמזורים. עכשיו, בין פיתוחים מטורפים כמו Skydive של OpenAI והיכולות הבסיסיות של כל אייג'נט, די ברור לכולם ש\"האתגר\" של \"האם אתה רובוט\" פשוט לא […] The post הישראלי שיצר את הקאפצ'ה ממציא אותה מחדש: \"בעוד חמש שנים מע"
    },
    {
     "ref": "geektime#3",
     "title": "מדינה ראשונה באירופה אוסרת על מכירת \"משקפי הסוטים\"",
     "published": "2026-12-25T06:55:21+00:00",
     "summary": "רק לפני קצת יותר משבוע הרשות להגנת הפרטיות בישראל הזהירה מפני השימוש במשקפיים חכמים, ונראה שבינתיים מדינה ראשונה בעולם כבר החליטה כי דווקא הקילר-פיצ'ר שלהם הוא בדיוק הסיבה שהיא אוסרת מעתה את המכירה, והרבה מעבר לכך. האם זוהי תחילתה של מגמה? היתרון הגדול הוביל לחסימה בעקבות תביעה שהגישו 3 ארגוני צרכנים וזכויות דיגיטליות, בית המשפט […] The post מדינה ראשונה באירופה אוסרת על מכירת \"משקפי הסוטים\" appea"
    },
    {
     "ref": "geektime#4",
     "title": "שני ישראלים טוענים: מיוז מיזג על דעת עצמו את החשבונות שלנו",
     "published": "2026-12-24T14:35:55+00:00",
     "summary": "מטא השיקה לפני שבוע את Muse, הסוכן שלה, בישראל. אנחנו כבר התנסינו בו אחרי הרשמה דרך VPN, אך כעת נראה שהוא הופך לתופעה גם בשוק הישראלי, עם יותר ויותר משתמשים שמאמצים אותו. במקרה של שניים מהמשתמשים הללו, זה הפך לכאב ראש לא קטן. \"יכול לקרות לכל אחד\" \"אתם מפחדים מהסוכנים?\", פתח אתמול (ג') בצהריים אבשלום […] The post שני ישראלים טוענים: מיוז מיזג על דעת עצמו את החשבונות שלנו appeared first on גיקטיים ."
    },
    {
     "ref": "geektime#5",
     "title": "זה דבר אחד לאבטח אייג'נט, אבל איך מאבטחים אייג'נטים שלא ידעתם שקיימים?",
     "published": "2026-12-24T10:24:24+00:00",
     "summary": "מאת איתן מכטינגר כמעט כל ארגון מריץ היום אייג'נטים בפרודקשן, ומעניק להם גישה ל-LLMs ול-tools כמו דאטה בייסים, מייל וחשבונות ענן. אבל כשזה מגיע לאבטחה, צריך להבין שאייג'נט הוא לא עוד מיקרוסרוויס – הוא מקבל החלטות בזמן ריצה על סמך קלט שאף אחד לא שולט בו עד הסוף, ופרומפט אחד שנשתל במסמך או במייל עלול […] The post זה דבר אחד לאבטח אייג'נט, אבל איך מאבטחים אייג'נטים שלא ידעתם שקיימים? appeared first on"
    },
    {
     "ref": "geektime#6",
     "title": "בקרוב האוזניות המעולות והיקרות שלכם יתחברו למסך במטוס בלי כאב ראש",
     "published": "2026-12-24T10:00:58+00:00",
     "summary": "האם בקרוב נוכל לחבר במהירות את האוזניות המעולות והיקרות שלנו למערכת הבידור של המטוסים? אם זה תלוי בגוגל, בהחלט כן. הסמארטפון שלכם יחבר בין האוזניות למסך אם יצא לכם לטוס בשנים האחרונות באחד המטוסים החדשים יותר של יונייטד, למשל, אולי שמתם לב שלצד החיבור לאוזניות החוטיות המעפנות שמחלקים בטיסה, אפשר לחבר למערכת הבידור גם את […] The post בקרוב האוזניות המעולות והיקרות שלכם יתחברו למסך במטוס בלי כאב ראש"
    },
    {
     "ref": "geektime#7",
     "title": "טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין את מכונת הגילוח",
     "published": "2026-12-24T09:11:51+00:00",
     "summary": "בזמן שבישראל אנחנו עדיין תלויים בנהגי המוניות שמחליטים אם בא להם להסיע אתכם ממקום למקום ומתי ובאיזה תעריף ואם לקבל אשראי או שהמסופון ממש במקרה הפסיק לפעול… בעולם כבר מתקדמים לסוג אחר לחלוטין של תחבורה שיתופית אוטונומית: טסלה הגיעה אתמול לסוג של הישג משמעותי, כשהלקוח הפרטי הראשון קיבל את ה-Cybercab, המונית האוטונומית הפרטית הראשונה שלה. […] The post טסלה מסרה את ה-Cybercab הראשונה, ו-MKBHD כבר מכין"
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Evil Attractor States in LLMs",
     "published": "2026-12-25T23:17:07+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/Ya4d5kYsj4Epxo4W9/evil-attractor-states-in-llms Comments URL: https://news.ycombinator.com/item?id=51054983 Points: 185 # Comments: 116"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "End of an Era",
     "published": "2026-12-25T21:29:57+00:00",
     "summary": "Article URL: https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era Comments URL: https://news.ycombinator.com/item?id=51054158 Points: 362 # Comments: 299"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows",
     "published": "2026-12-25T20:26:59+00:00",
     "summary": "Article URL: https://github.com/daedlock/hyperbox Comments URL: https://news.ycombinator.com/item?id=51053511 Points: 171 # Comments: 93"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails",
     "published": "2026-12-25T19:58:31+00:00",
     "summary": "Article URL: https://twitter.com/_sholtodouglas/status/2136543791209455758 Comments URL: https://news.ycombinator.com/item?id=51053188 Points: 359 # Comments: 228"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Ask HN: What fiction books have you been reading in 2026?",
     "published": "2026-12-25T19:53:20+00:00",
     "summary": "Other book threads lean heavily, almost exclusively, towards non-fiction. However I'm interested in fiction novels hackers are reading. Whether they be ancient classics, 19th century authors, recently published novels, serious literary works or lighthearted fun summer readings. What have you read this year? As for myself, I've finally read A Tale of Two Cities, by Charles Dickens. The Power of the"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Astronauts conduct Christmas Eve spacewalk to repair ISS",
     "published": "2026-12-25T18:32:19+00:00",
     "summary": "https://www.space.com/space-exploration/international-space-... Comments URL: https://news.ycombinator.com/item?id=51052363 Points: 176 # Comments: 20"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Challenging projects every programmer should try (2019)",
     "published": "2026-12-25T18:26:27+00:00",
     "summary": "Article URL: https://austinhenley.com/blog/challengingprojects.html Comments URL: https://news.ycombinator.com/item?id=51052301 Points: 185 # Comments: 90"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Freenet 1.0",
     "published": "2026-12-25T18:01:56+00:00",
     "summary": "Article URL: https://freenet.org/about/news/freenet-1-0/ Comments URL: https://news.ycombinator.com/item?id=51052051 Points: 1049 # Comments: 348"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Inference Cooperative",
     "published": "2026-12-25T15:49:54+00:00",
     "summary": "Article URL: https://docs.inference.coop/ Comments URL: https://news.ycombinator.com/item?id=51050669 Points: 364 # Comments: 121"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?",
     "published": "2026-12-25T15:34:21+00:00",
     "summary": "Just read through Anthropic’s privacy policy https://www.anthropic.com/legal/privacy Section 10 says about my inputs and outputs: To improve the Services and conduct research (excluding model training) Section 2 says: ...to train and improve Anthropic AI models, unless you opt out through your account settings. Q: If I opt out, can they still use my traces to build RL environments to solve problem"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Found a backdoor on my NixOS laptop",
     "published": "2026-12-25T14:59:10+00:00",
     "summary": "Article URL: https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793 Comments URL: https://news.ycombinator.com/item?id=51050196 Points: 594 # Comments: 465"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ladybird 2026.52.0 (alpha); password manager improvements, among others",
     "published": "2026-12-25T14:05:26+00:00",
     "summary": "Article URL: https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0 Comments URL: https://news.ycombinator.com/item?id=51049698 Points: 185 # Comments: 58"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "The Grug Brained Developer (2022)",
     "published": "2026-12-25T13:35:44+00:00",
     "summary": "Article URL: https://grugbrain.dev/ Comments URL: https://news.ycombinator.com/item?id=51049398 Points: 647 # Comments: 203"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "C-Portify: USB-B to USB-C conversion kit",
     "published": "2026-12-25T09:12:35+00:00",
     "summary": "Article URL: https://github.com/1c3d1v3r/C-Portify Comments URL: https://news.ycombinator.com/item?id=51047663 Points: 203 # Comments: 55"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "A proposal for a new KDE design system",
     "published": "2026-12-25T04:38:21+00:00",
     "summary": "Article URL: https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ Comments URL: https://news.ycombinator.com/item?id=51046184 Points: 190 # Comments: 101"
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
    },
    {
     "ref": "ieee_spectrum#8",
     "title": "California Compels Big Tech to Label Media to Reveal Deepfakes",
     "published": "2026-12-19T14:00:01+00:00",
     "summary": "Generative AI has led to a global blight of deepfake media. In 2025, deepfake video impersonation scams on social media cost consumers and businesses an estimated US $1.73 billion , cybersecurity firm Surfshark says. The chairman of an Italian private bank mistakenly transferred € 95 million (US $107 million) in one recent case. The technology is so easy to use that schoolchildren bully each other"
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
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The problem with crop-based jet fuel",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Jet fuel prices have basically doubled over the past year. Wouldn’t it be great if we could just … grow more fuel to power our planes? That’s the promise of some sustainable aviation fuels, or SAFs, which can be made from crops like corn and soybeans. But while these alternatives might seem eco-friendly because they’re…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "See the data behind our investigation of deaths at the border",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "Our investigation into why people are dying where some of the country’s most advanced surveillance technology watches the US-Mexico border meant we worked with lots of data. Now, MIT Technology Review is making that data accessible for others to analyze and build upon. We believe this information could be broadly useful to a variety of…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Federal surveillance video could reveal the truth about border deaths. But local investigators don’t see it.",
     "published": "2026-12-23T17:00:00+00:00",
     "summary": "After his son’s death, Armando Ramírez received a call from the San Diego County Medical Examiner’s Office. The investigator on the phone walked Ramírez through the results of the autopsy. Ramírez knew his son Edson had crossed the US-Mexico border on foot in September 2022, that Border Patrol agents had found his body in the…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: Science’s existential AI crisis and the right to know",
     "published": "2026-12-23T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. How AI is creating an existential crisis in science AI has swept across science, logging discoveries and igniting worry among some researchers. Its progress anticipates a time when machines are so…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "This astrophysicist’s techniques could reveal the very first stars",
     "published": "2026-12-23T10:00:00+00:00",
     "summary": "Seiji Fujimoto arrived in Copenhagen in the middle of winter in 2019, just before the outbreak of the covid-19 pandemic. With only a few hours of sunlight a day, it was an unnerving transition from his home in Japan. “I was very scared,” he says. “I didn’t know anyone.” But it was here—as a postdoctoral…"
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
     "title": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24)",
     "published": "2026-12-24T22:58:15+00:00",
     "summary": "Sharing SQLite databases with others on dbshare.town (Datasette Advent Day 24) dbshare.town is Alex Garcia's project that supports publishing SQLite databases using the AT Protocol that backs Bluesky. In today's Datasette Advent video Alex shows how it works, its integration with Datasette Lite, and how using AT Protocol means Alex doesn't have to host any of the shared files himself despite opera"
    },
    {
     "ref": "simon_willison#4",
     "title": "Datasette Edit (Datasette Advent Day 23)",
     "published": "2026-12-23T23:55:15+00:00",
     "summary": "Datasette Edit (Datasette Advent Day 23) Datasette Edit (at edit.datasette.io ) provides a new way to use Datasette that's designed to help create, modify, and clean SQLite database files. Datasette Edit evolved from Datasette Lite - Datasette in your browser using WebAssembly and Pyodide - but with the new goal of supporting private file manipulation using editing tools that run entirely in your "
    },
    {
     "ref": "simon_willison#5",
     "title": "Quoting Boris Cherny",
     "published": "2026-12-23T10:29:47+00:00",
     "summary": "When Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic. Fifteen months later, it wrote more than 80%. Today it’s nearly 100% , and I haven’t written a line by hand in over a year. [...] When I started the Claude Code team, we built six-month roadmaps to plot the course for where the product is going. Our first roadmap took 4-6 months "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "I tried Adam Mosseri’s $300 Negroni and unfortunately it’s very good",
     "published": "2026-12-25T13:00:00+00:00",
     "summary": "I was tapping idly through Instagram stories earlier this year when a Negroni recipe stopped me in my tracks. Adam Mosseri, Meta's head of Instagram, was the author of the post. He and his friends, it said, had been working on a \"dialed\" Negroni recipe. For the uninitiated, a Negroni is a famously simple cocktail. […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Jensen Huang and the dark side of the founder myth",
     "published": "2026-12-25T12:00:00+00:00",
     "summary": "It was such a transparently bad idea to put Jensen Huang back in charge of Nvidia that I was amused that anyone would advocate for it, and surprised the board actually did it. But Huang himself wanted it - his post about being willing to come back signaled his regret at resigning, and he got […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Volkswagen is the canary in China’s automotive coal mine",
     "published": "2026-12-25T12:00:00+00:00",
     "summary": "Volkswagen Group is in crisis right now. The German auto giant is reeling from a $6.5 billion quarterly loss - and facing an existential threat that money alone can't fix. Some have even questioned whether it will live to see its 90th anniversary next year. Given this is a corporation that breezed through Dieselgate and […]"
    }
   ]
  }
 ]
}
</input>