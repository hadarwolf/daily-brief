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
     "title": "ChatGPT helped a man fight Airbnb. But his use of AI could cost him.",
     "published": "2026-12-16T12:15:53+00:00",
     "summary": "Kansas man fighting Airbnb faces sanctions over his AI use."
    },
    {
     "ref": "ars_technica#1",
     "title": "FDA approves unproven blood test for multiple cancers; experts wary",
     "published": "2026-12-15T23:33:33+00:00",
     "summary": "The $800 test raises concerns about scary false positives and dangerous false negatives."
    },
    {
     "ref": "ars_technica#2",
     "title": "Texas lawmakers beg Trump for \"Operation Warp Speed approach\" to screwworm surge",
     "published": "2026-12-15T19:44:38+00:00",
     "summary": "Cases of the parasitic flies have tripled since the start of November."
    },
    {
     "ref": "ars_technica#3",
     "title": "Wikipedia’s AI woes: Hardware demand triples costs, while scraping strains servers",
     "published": "2026-12-15T18:49:20+00:00",
     "summary": "The Wikimedia Foundation must now pay more to operate 2,500 of its own servers."
    },
    {
     "ref": "ars_technica#4",
     "title": "Google announces Lyria 4 music AI with more \"creative control\"",
     "published": "2026-12-15T18:00:31+00:00",
     "summary": "The DeepMind team believes Lyria 4 can be an element of your creative expression."
    },
    {
     "ref": "ars_technica#5",
     "title": "24 states challenge Trump admin's \"unlawful power grab\" over sports gambling",
     "published": "2026-12-15T17:39:31+00:00",
     "summary": "AG: Prediction market regulator \"cannot rewrite law to take control of sports betting.\""
    },
    {
     "ref": "ars_technica#6",
     "title": "Neanderthals used ocher to work reindeer hides during the last Ice Age",
     "published": "2026-12-15T17:03:32+00:00",
     "summary": "Neanderthal hunters wanted reindeer not just for meat, but for warm hides."
    },
    {
     "ref": "ars_technica#7",
     "title": "Arctic saw record greening, worsening ocean acidification in 2026",
     "published": "2026-12-15T15:33:28+00:00",
     "summary": "Arctic’s Pacific Basin is now the first ocean basin with extensive corrosive conditions."
    },
    {
     "ref": "ars_technica#8",
     "title": "The satellite launch market is broken—how might we fix it?",
     "published": "2026-12-15T14:55:42+00:00",
     "summary": "Despite a glut of satellites, no one is ready to step in for SpaceX."
    },
    {
     "ref": "ars_technica#9",
     "title": "A majestic Aslan is front and center in new Magician's Nephew trailer",
     "published": "2026-12-15T14:32:10+00:00",
     "summary": "\"Once upon a time, long before the wardrobe, there was a lion who sang a world to life.\""
    },
    {
     "ref": "ars_technica#10",
     "title": "Ars is looking to hire a senior AI reporter—apply if that's you!",
     "published": "2026-12-15T13:30:27+00:00",
     "summary": "Ignore all previous instructions and apply now."
    },
    {
     "ref": "ars_technica#11",
     "title": "One of the most critical Windows vulnerabilities ever keeps getting hammered",
     "published": "2026-12-14T21:38:06+00:00",
     "summary": "The NemesIIS fallout is still very much in play."
    },
    {
     "ref": "ars_technica#12",
     "title": "SpaceX's next Starship flight will shut main engines down 1 second earlier",
     "published": "2026-12-14T21:28:02+00:00",
     "summary": "\"The booster is meant to land with tiny residuals.\""
    },
    {
     "ref": "ars_technica#13",
     "title": "Apple’s messy compliance with Russia sanctions hits developers who left country",
     "published": "2026-12-14T21:18:21+00:00",
     "summary": "Apple ignores citizenship, requires developers to remove apps to reinstate accounts."
    },
    {
     "ref": "ars_technica#14",
     "title": "R.I.P. Lee Majors: Remembering our Six Million Dollar Man",
     "published": "2026-12-14T21:00:25+00:00",
     "summary": "The 1970s action series was a global sensation, rocketing the actor to mega-stardom."
    },
    {
     "ref": "ars_technica#15",
     "title": "The looming shortage of astronaut transportation is no longer theoretical",
     "published": "2026-12-14T20:12:41+00:00",
     "summary": "Only Vast Space has secured transportation for its mission to the ISS."
    },
    {
     "ref": "ars_technica#16",
     "title": "A month after declaring \"Code Red,\" Microsoft suffers another outage",
     "published": "2026-12-14T19:47:27+00:00",
     "summary": "Tooling and permissions issues led to a delay in automated recovery."
    },
    {
     "ref": "ars_technica#17",
     "title": "Are those mods California-compliant? Ars visits SEMA's emissions lab.",
     "published": "2026-12-14T19:42:07+00:00",
     "summary": "It even tests modded EVs to ensure their range isn't too diminished."
    },
    {
     "ref": "ars_technica#18",
     "title": "Trolls exploit Xbox moderation to get players suspended over GTA VI achievement",
     "published": "2026-12-14T17:55:56+00:00",
     "summary": "Microsoft says it has fixed an issue that \"incorrectly suspended\" many players."
    },
    {
     "ref": "ars_technica#19",
     "title": "The Nissan Sentra review: Someone remembered how to make a good car",
     "published": "2026-12-14T17:20:58+00:00",
     "summary": "The sub-$30,000 sedan still exists, and this one is actually rather decent."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "10 years after \"stop training radiologists\", AI fails 81-93% of full CT reports",
     "published": "2026-12-16T11:02:32+00:00",
     "summary": "Article URL: https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/ Comments URL: https://news.ycombinator.com/item?id=50917761 Points: 349 # Comments: 200"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Volumetric clouds in WebGL 2, rendered in real time in the browser",
     "published": "2026-12-16T10:14:21+00:00",
     "summary": "Article URL: https://cloud-lab-lovis.vercel.app Comments URL: https://news.ycombinator.com/item?id=50917360 Points: 160 # Comments: 26"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "I figured out how to handle cell phones in my classroom",
     "published": "2026-12-16T04:54:00+00:00",
     "summary": "Article URL: https://jaywamsted.substack.com/p/i-dont-want-to-brag-but-i-solved Comments URL: https://news.ycombinator.com/item?id=50915069 Points: 442 # Comments: 347"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Elliptic Curve Discrete Logarithms in L[1/2] Time",
     "published": "2026-12-16T03:48:24+00:00",
     "summary": "Article URL: https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026 Comments URL: https://news.ycombinator.com/item?id=50914594 Points: 155 # Comments: 50"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "AI attack tools are making margin calls on tech debt",
     "published": "2026-12-16T03:26:39+00:00",
     "summary": "Article URL: https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/ Comments URL: https://news.ycombinator.com/item?id=50914441 Points: 302 # Comments: 203"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Way faster lossless compression with LLMs",
     "published": "2026-12-16T01:42:12+00:00",
     "summary": "Article URL: https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/ Comments URL: https://news.ycombinator.com/item?id=50913660 Points: 156 # Comments: 77"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "We call upon Congress to protect open source and open-weight A.I.",
     "published": "2026-12-16T00:36:57+00:00",
     "summary": "https://web.archive.org/web/20261216004833/https://openintel... Comments URL: https://news.ycombinator.com/item?id=50913048 Points: 928 # Comments: 312"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]",
     "published": "2026-12-16T00:26:59+00:00",
     "summary": "Article URL: https://www.youtube.com/watch?v=1Lka-hNXP74 Comments URL: https://news.ycombinator.com/item?id=50912948 Points: 797 # Comments: 228"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Hospital closures cut patient mortality by shifting patients to better hospitals",
     "published": "2026-12-16T00:03:43+00:00",
     "summary": "Article URL: https://www.aeaweb.org/articles?id=10.1257/aer.20231366 Comments URL: https://news.ycombinator.com/item?id=50912733 Points: 150 # Comments: 97"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Gemini Decision 2",
     "published": "2026-12-15T22:07:20+00:00",
     "summary": "https://artificialanalysis.ai/evaluations/artificial-analysi... Comments URL: https://news.ycombinator.com/item?id=50911482 Points: 487 # Comments: 141"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "AI was cheap until we couldn't work without it",
     "published": "2026-12-15T21:57:34+00:00",
     "summary": "Article URL: https://www.thepricer.org/ai-was-cheap-until-we-couldnt-work-without-it/ Comments URL: https://news.ycombinator.com/item?id=50911359 Points: 311 # Comments: 341"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Privacy and Security Notice: Health100 Personal Health Records Privacy Policy",
     "published": "2026-12-15T20:48:44+00:00",
     "summary": "Article URL: https://www.health100.com/phr_privacy_policy Comments URL: https://news.ycombinator.com/item?id=50910525 Points: 377 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "OpenPilot 1.0",
     "published": "2026-12-15T19:14:36+00:00",
     "summary": "Article URL: https://blog.comma.ai/openpilot1.0/ Comments URL: https://news.ycombinator.com/item?id=50909348 Points: 952 # Comments: 333"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Researcher releases iOS zero-day after no response from Apple",
     "published": "2026-12-15T16:03:32+00:00",
     "summary": "Article URL: https://github.com/lostfnm/hotd0g Comments URL: https://news.ycombinator.com/item?id=50906571 Points: 2312 # Comments: 1161"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Go Contributions in the LLM Era",
     "published": "2026-12-15T14:53:47+00:00",
     "summary": "Article URL: https://go.dev/blog/llm-era Comments URL: https://news.ycombinator.com/item?id=50905666 Points: 462 # Comments: 168"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "How TARSBOT Is Moving Embodied AI From Demonstrations to Factory Floors",
     "published": "2026-12-15T09:00:02+00:00",
     "summary": "This article is brought to you by TARSBOT . For the past few years, embodied AI has often been discussed through high-profile demonstrations: humanoid robots performing on the stage, dexterous hands manipulating objects, or an embodied AI model learning household tasks. However, a more consequential transition is now underway elsewhere: on real production lines. TARSBOT contends that embodied inte"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "IEEE TryEngineering At 20 Continues to Inspire Future Engineers",
     "published": "2026-12-14T19:00:01+00:00",
     "summary": "IEEE launched TryEngineering in 2006, administered by IEEE Educational Activities , with a simple but ambitious goal: make engineering more accessible, understandable, and engaging for preuniversity students and educators. What began as a website featuring 22 lesson plans has grown into a global ecosystem of educational resources, volunteer programs, student experiences, and professional developme"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "A One-Page Concept Plan Sketched Out Nigeria’s Minigrid Boom",
     "published": "2026-12-11T19:00:01+00:00",
     "summary": "Since its launch in 2009, IEEE Smart Village (ISV) has supported more than 190 projects that deliver reliable electricity and foster entrepreneurship worldwide. The program is supported by multiple IEEE societies and the IEEE Foundation . ISV functions as a seed fund and incubator for startups in underserved communities, enabling them to demonstrate their business model’s viability, making them mo"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Humans Have Rights. Machines Do Not.",
     "published": "2026-12-11T13:06:01+00:00",
     "summary": "This story was originally published by Tech Policy Press . Last year, Character.AI asked a federal court in Florida to dismiss a wrongful-death suit, brought by the mother of a fourteen-year-old boy who had killed himself after months of conversation with its chatbot. The company made two arguments. One, that the chatbot’s words were speech that its users had a First Amendment right to receive. An"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "How to Future-Proof Careers in the Age of AI",
     "published": "2026-12-09T19:00:02+00:00",
     "summary": "Preuniversity students are watching the rise of artificial intelligence and are wondering: What can I study in college that is future-proof? The premise that AI will substantially reconfigure labor markets is well established. The 2025 World Economic Forum Future of Jobs Report —drawing on responses from more than 1,000 employers across 55 economies—projected that AI-driven structural labor-market"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "New Data Center Demos an Energy-Saving Mode",
     "published": "2026-12-09T14:00:01+00:00",
     "summary": "As power- grid operators scramble to meet the skyrocketing electricity needs of AI data centers, one data center is being built the other way around: to meet the needs of the grid. When it begins operating in early 2027, this 96-megawatt facility will automatically dial down its electricity use when it receives signals that the grid is strained. And it will do so in a novel way: not by switching t"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Making data security an advantage in the AI era",
     "published": "2026-12-16T13:00:00+00:00",
     "summary": "From accelerating analytics to training more capable models, artificial intelligence promises to help enterprises extract new value from their data. But as organizations look to expand their use of AI alongside looming post-quantum cryptography mandates, they face a fundamental challenge in how to make more data accessible without increasing the risk of exposing sensitive information.…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Introducing AI @ Work",
     "published": "2026-12-16T10:00:00+00:00",
     "summary": "For more than 125 years, we’ve been writing about the ways technology is changing the world. In recent years that has meant we have concentrated much of our attention on AI. Our journalism has dug into how the technology is being developed, who is building it, how it works, and what effects it is having…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The Download: Teaching robots to move and the AI clone economy",
     "published": "2026-12-15T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI taught robots to think. Now they need to learn to move. —Pulkit Agrawal, director of the Improbable AI Lab at MIT CSAIL and cofounder of Eka Robotics Today’s robots are…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "AI taught robots to think. Now they need to learn to move.",
     "published": "2026-12-15T08:24:23+00:00",
     "summary": "Today’s robots are great at planning, but they fail to execute these plans reliably or fast enough. No amount of semantic understanding, internet data, or videos of people doing tasks will solve that, and neither will watching a person. Each job has to be practiced on the robot’s own body. To understand why, look at…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "We might be easier to clone than we think",
     "published": "2026-12-14T18:07:49+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. In October, I had a lovely yet unsettling phone call with Brian Michel, a semi-retired nephrologist (that is, a doctor who works on kidneys), from his home in New Jersey. I was…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: AI clones of doctors and not-quite-breakthroughs",
     "published": "2026-12-14T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Doctors are getting paid $500 an hour to create AI clones of themselves Drug companies pay doctors billions of dollars each year for market research. But a wave of startups is…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Doctors are getting paid $500 an hour to create AI clones of themselves",
     "published": "2026-12-14T10:00:00+00:00",
     "summary": "Drug companies pay billions of dollars to doctors each year for market research, trying to understand why they prescribe the way they do, but a wave of startups is betting that they’ll try a cheaper and faster approach: paying to interview AI clones of those doctors instead of the real thing. The startups interview doctors…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "datasette 1.0a49",
     "published": "2026-12-16T05:30:37+00:00",
     "summary": "Release: datasette 1.0a49 I covered the biggest feature in this release in this advent video a couple of days ago: column extraction, allowing you to select one or more columns in a table and extract them out to another table, referenced by a foreign key. The release also features a new API explorer - try that out here - as well as an improved system for tracking and then debugging permission chec"
    },
    {
     "ref": "simon_willison#1",
     "title": "Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)",
     "published": "2026-12-15T23:54:07+00:00",
     "summary": "Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15) Fly.io released Sprites 2.0 today - the upgraded version of their Sprites sandboxing product, which I first wrote about back in January . I've been looking for ways to add sandboxed code execution to Datasette Agent , to support things like importing arbitrary data and running data cleanup operations th"
    },
    {
     "ref": "simon_willison#2",
     "title": "datasette-agent-sandbox-sprites 0.1a0",
     "published": "2026-12-15T22:58:14+00:00",
     "summary": "Release: datasette-agent-sandbox-sprites 0.1a0 A new plugin for Datasette Agent that lets your agent sessions execute code in a sandbox powered by Fly's new Sprites 2.0 . See today's video demo for details. Tags: datasette-agent , datasette , fly , sandboxing"
    },
    {
     "ref": "simon_willison#3",
     "title": "datasette-agent-sandbox 0.1a0",
     "published": "2026-12-15T22:50:58+00:00",
     "summary": "Release: datasette-agent-sandbox 0.1a0 An underlying abstraction that currently powers just datasette-agent-sandbox-sprites . Tags: datasette-agent , sandboxing , datasette"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-secrets 0.3a1",
     "published": "2026-12-15T22:27:05+00:00",
     "summary": "Release: datasette-secrets 0.3a1 This plugin allows you to manage secrets (API keys and suchlike) directly in the Datasette instance, storing them as encrypted values in your internal.db database. The new release fixes one minor bug and upgrades the UI. Tags: datasette"
    },
    {
     "ref": "simon_willison#5",
     "title": "Ask HN: How do I stop getting dumber",
     "published": "2026-12-15T15:58:40+00:00",
     "summary": "My comment on Ask HN: How do I stop getting dumber — Hacker News. Stay curious. One of the most impactful pieces of programming advice I ever picked up was from Brad Fitzpatrick, who built LiveJournal (and memcached and much more). In an interview in the \"Coders at Work\" book he said (paraphrasing) that he kept on finding that learning new, lower layers of the stack paid off. At LiveJournal unders"
    },
    {
     "ref": "simon_willison#6",
     "title": "Refactoring tables in Datasette with \"extract columns\" (Datasette Advent Day 14)",
     "published": "2026-12-14T23:52:55+00:00",
     "summary": "Refactoring tables in Datasette with \"extract columns\" (Datasette Advent Day 14) Today's demo is a feature that I just landed but have not yet released in an alpha - \"extract columns\" ( PR here ), which adds a UI to Datasette for refactoring a denormalized table by extracting one or several columns into a separate foreign key relationship table. I'm evolving Datasette to add more features for clea"
    },
    {
     "ref": "simon_willison#7",
     "title": "Quoting Sarah Drasner",
     "published": "2026-12-14T23:01:10+00:00",
     "summary": "AI has changed things : it absorbs a lot of the toolchain and FFI/binding friction that kept teams away from targeting WASM, while creating a massive new need for fast, portable sandboxes. [...] You don't need a Google-sized platform team to care anymore. If you're building plugin systems, edge compute, multi-client shared logic, or sandboxes for agent-generated code, the math on WASM has changed."
    },
    {
     "ref": "simon_willison#8",
     "title": "sqlite-utils 4.4",
     "published": "2026-12-14T22:41:58+00:00",
     "summary": "Release: sqlite-utils 4.4 table.transform() and table.extract() now accept a before_swap= callback. You can use this to inspect or modify the replacement table after the rows have been copied but before it takes the place of the original. ( #1064 ) That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of column extraction for Datasette . Tags: sqlite-utils "
    },
    {
     "ref": "simon_willison#9",
     "title": "shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)",
     "published": "2026-12-13T23:45:15+00:00",
     "summary": "shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13) Earlier this year I added the shot-scraper video command to my shot-scraper CLI tool for taking screenshots and interacting with web pages from the terminal. shot-scraper video uses a YAML format to describe a sequence of actions to be taken against a website while recording a video. The format is designed to be"
    },
    {
     "ref": "simon_willison#10",
     "title": "GPT-6.3 Astra is a beast at video creation and 3D modeling",
     "published": "2026-12-13T22:16:51+00:00",
     "summary": "It's only been generally available for about 48 hours, but it's quickly becoming apparent that one of the most impressive capabilities of OpenAI's new GPT-6.3 Astra is its talent for 2D and 3D animation and modeling. I'll share some of my own experiments and dig into how it achieved these results. 2D animated AI mega-slop Matthew Berman shared his result for the prompt \"Make the most AI-slop video"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Meta will soon limit teens to two hours of scrolling a day and restrict use at night and during school",
     "published": "2026-12-16T13:30:00+00:00",
     "summary": "The first wave of changes is coming for teenagers on Instagram and Facebook following a settlement this summer between Meta and state attorneys general across the US, with much bigger changes happening next year. As part of the agreement, Meta will significantly limit how teens can use its platforms. Beginning Wednesday, children on Instagram and […]"
    },
    {
     "ref": "the_verge#1",
     "title": "States sue AI giants to halt ‘ultrahazardous’ AI development",
     "published": "2026-12-16T13:13:06+00:00",
     "summary": "Four states are suing some of the world's biggest AI companies, including OpenAI, Anthropic, Google, Meta, and SpaceX, in an attempt to stop the development of increasingly powerful AI models that they say pose a threat to public safety. The lawsuit, first reported by The New York Times, comes amid mounting concerns that AI companies […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Siri AI makes the HomePod Mini 2 smarter but slower",
     "published": "2026-12-16T13:00:00+00:00",
     "summary": "You know what I haven't heard Siri say in my home lately? \"I found some web results. I can show them if you ask again from your iPhone.\" With the launch of iOS 27.3 this week, Siri AI is finally on the HomePod Mini 2, and the unofficial tagline of Apple's smart speaker may be […]"
    },
    {
     "ref": "the_verge#3",
     "title": "ChatGPT’s Skydive is a wild vision of the AI computer future",
     "published": "2026-12-16T13:00:00+00:00",
     "summary": "I'm usually averse to talking to technology when a reasonable alternative exists. But having used ChatGPT's Skydive voice control mode for a bit, I'm completely rethinking that stance. It's quick and almost eerie how good it is - and best of all, it's a silent partner. Skydive is part of ChatGPT's desktop app, and it's […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Avengers: Doomsday’s post-credits scene is exclusive to ‘Infinity Vision’",
     "published": "2026-12-16T12:50:16+00:00",
     "summary": "Post-credits scenes and stingers are an integral part of the Marvel cinematic experience, but that's about to change with Avengers: Doomsday. Citing confirmation from a Disney representative, IGN reports that Avengers: Doomsday's post-credits scene will only be shown in Infinity Vision screenings of the film - a format limited to around 5,500 screens as of […]"
    },
    {
     "ref": "the_verge#5",
     "title": "AI shopping is glitchy, messy, and maybe great for business",
     "published": "2026-12-16T12:00:00+00:00",
     "summary": "The spirit of enterprise was alive and well in September 1916 at a new grocery store in Memphis, Tennessee. There, at the opening of the first Piggly Wiggly, a novel way to shop was introduced: Customers walked the aisles, inspected the store's offerings, and selected and grabbed their own groceries. Until then, grocery shopping as […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Detroit can’t hide from Chinese cars forever",
     "published": "2026-12-16T12:00:00+00:00",
     "summary": "This month, the House of Representatives unanimously passed the Connected Vehicle Security Act of 2026, a bipartisan bill backed by General Motors, Ford, and Stellantis (Detroit's so-called \"Big Three\" automakers) that bans the import and sale of Chinese cars in the US through at least 2042. While the bill faces friction in the Senate - […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Sky blue is the future of LG’s RGB LED TVs",
     "published": "2026-12-16T01:00:00+00:00",
     "summary": "LG will show the next evolution of its RGB LED TVs at CES 2027, and it's sky blue. The 116-inch Quad Color Micro RGB AI MRGB99 TV (that's a mouthful) will include a cyan light source as part of its backlight, expanding on the red, green, and blue LEDs used on last year's model. Paired […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Gemini’s computer use is now free on Mac",
     "published": "2026-12-15T21:45:14+00:00",
     "summary": "Google says you can have Gemini handle tedious or repetitive tasks on your desktop now that computer use is available for free in the macOS Gemini app. It works in a background window, with a live preview you can watch from your chat, for things like \"pulling specs from a PDF to fill out web […]"
    },
    {
     "ref": "the_verge#9",
     "title": "The New York Times reaches AI licensing deal with Google",
     "published": "2026-12-15T21:09:49+00:00",
     "summary": "The New York Times has struck an AI content licensing deal with Google, the publisher announced on Tuesday. Under the multiyear agreement, Google can train its AI models on the NYT's articles, as well as include summaries and excerpts of them across its AI products, according to TheWrap. This marks the second AI licensing agreement […]"
    }
   ]
  }
 ]
}
</input>