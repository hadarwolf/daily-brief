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
     "title": "Forget the hyperbole. Here's what Anthropic's encryption paper really means.",
     "published": "2026-12-01T19:17:08+00:00",
     "summary": "New algorithm is wildly impractical. Here's why it matters anyway."
    },
    {
     "ref": "ars_technica#1",
     "title": "New Android drop makes it easier to multitask, share photos, and keep up with email",
     "published": "2026-12-01T19:00:41+00:00",
     "summary": "New features are rolling out on Android starting today."
    },
    {
     "ref": "ars_technica#2",
     "title": "Jensen Huang: \"I do not believe that I ever provided\" secret info to Alice Huang",
     "published": "2026-12-01T18:40:54+00:00",
     "summary": "CEO faces lawmakers in closed-door meeting after controversial return to Nvidia."
    },
    {
     "ref": "ars_technica#3",
     "title": "Best Buy confirms Blu-ray discs are returning to most of its stores",
     "published": "2026-12-01T18:30:04+00:00",
     "summary": "Best Buy said it would stop selling physical movie discs in 2024."
    },
    {
     "ref": "ars_technica#4",
     "title": "Behold, the trailer for Amazon MGM's live-action Voltron",
     "published": "2026-12-01T18:07:21+00:00",
     "summary": "\"Five champions to guard against evil and fashion a titan to stand before the most dire of threats.\""
    },
    {
     "ref": "ars_technica#5",
     "title": "RFK Jr. announces MAHA mom will take over at FDA as acting commissioner",
     "published": "2026-12-01T17:32:56+00:00",
     "summary": "Sara Brenner has experience at the FDA but shares Kennedy's anti-vaccine views."
    },
    {
     "ref": "ars_technica#6",
     "title": "Is accountability coming for Trump administration's war on science?",
     "published": "2026-12-01T15:14:44+00:00",
     "summary": "Ars talks to Rep. Zoe Lofgren, who's in line to chair the House Science Committee."
    },
    {
     "ref": "ars_technica#7",
     "title": "Earth just spent a full week above 2° C of warming for the first time",
     "published": "2026-12-01T14:15:12+00:00",
     "summary": "A warming planet crosses a troubling new temperature milestone."
    },
    {
     "ref": "ars_technica#8",
     "title": "VMware migration reduces Romanoff Renovations' IT costs by 40 percent",
     "published": "2026-11-30T23:29:26+00:00",
     "summary": "\"We made our accounting folks extremely ecstatic.\""
    },
    {
     "ref": "ars_technica#9",
     "title": "February's Steam Next Fest is canceled as Valve is swamped by AI slop",
     "published": "2026-11-30T22:19:21+00:00",
     "summary": "Platform review process can't keep up with \"the recent substantial increase in games.\""
    },
    {
     "ref": "ars_technica#10",
     "title": "China’s new export rules may block US access to robotics hardware",
     "published": "2026-11-30T22:07:30+00:00",
     "summary": "US companies like Tesla still depend heavily on China’s robotics supply chain."
    },
    {
     "ref": "ars_technica#11",
     "title": "Apple launches its first (RED) products in three years",
     "published": "2026-11-30T21:27:12+00:00",
     "summary": "(RED) Apple products return for World AIDS day."
    },
    {
     "ref": "ars_technica#12",
     "title": "Amazon takes another shot at productivity software, this time with AI agents",
     "published": "2026-11-30T20:13:36+00:00",
     "summary": "AI agents can make edits, leave comments on documents, spreadsheets, presentations."
    },
    {
     "ref": "ars_technica#13",
     "title": "The best Black Friday deals Ars could find, updated for Cyber Monday",
     "published": "2026-11-30T19:45:37+00:00",
     "summary": "Perhaps some commerce to help all the Turkey Day leftovers go down easier?"
    },
    {
     "ref": "ars_technica#14",
     "title": "Trump FCC chair shrugs off ABC's court win, vows to keep punishing TV networks",
     "published": "2026-11-30T19:38:05+00:00",
     "summary": "FCC targeting TV broadcasters \"on dozens of different fronts,\" Brendan Carr says."
    },
    {
     "ref": "ars_technica#15",
     "title": "Nvidia pressured to release Trump transcript before Congress grills Jensen Huang",
     "published": "2026-11-30T18:28:09+00:00",
     "summary": "Jensen Huang faces lawmakers who suspect he sold out US for Nvidia’s gain."
    },
    {
     "ref": "ars_technica#16",
     "title": "The Star Wars: Starfighter teaser is finally here",
     "published": "2026-11-30T18:18:28+00:00",
     "summary": "Gosling plays a cynical rogue with a mysterious past \"on a crash course with destiny.\""
    },
    {
     "ref": "ars_technica#17",
     "title": "Google announces expansion of SMS verification to unlock suspended accounts",
     "published": "2026-11-30T17:39:34+00:00",
     "summary": "Someone's account got suspended. Google moved quickly to clear Antigravity's good name."
    },
    {
     "ref": "ars_technica#18",
     "title": "Anthropic delays AI model training to address safety, \"self improvement\" concerns",
     "published": "2026-11-30T17:22:08+00:00",
     "summary": "And a new 14-day waiting period is meant to impose a \"speed limit\" on AI \"self-improvement.\""
    },
    {
     "ref": "ars_technica#19",
     "title": "F1 in Qatar: You can tell this track was made for motorbikes",
     "published": "2026-11-30T16:31:39+00:00",
     "summary": "George Russell’s yearlong streak of miserable luck continued in Qatar."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Ty 1.0: an extremely fast Python type checker and language server",
     "published": "2026-12-01T16:55:20+00:00",
     "summary": "Article URL: https://astral.sh/blog/ty-1.0 Comments URL: https://news.ycombinator.com/item?id=50717444 Points: 181 # Comments: 34"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses",
     "published": "2026-12-01T16:27:59+00:00",
     "summary": "Article URL: https://www.requesty.ai/blog/claude-5-minute-prompt-cache Comments URL: https://news.ycombinator.com/item?id=50717029 Points: 215 # Comments: 94"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Anthropic suspended us in the most critical time of the year",
     "published": "2026-12-01T15:41:50+00:00",
     "summary": "Article URL: https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/ Comments URL: https://news.ycombinator.com/item?id=50716345 Points: 342 # Comments: 243"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Cryptopocalypse",
     "published": "2026-12-01T15:37:49+00:00",
     "summary": "Article URL: https://www.argmin.net/p/cryptopocalypse Comments URL: https://news.ycombinator.com/item?id=50716305 Points: 276 # Comments: 143"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Micromorts – visualizing your chances of dying doing everyday activities",
     "published": "2026-12-01T14:13:59+00:00",
     "summary": "Article URL: https://hugo0.com/micromorts Comments URL: https://news.ycombinator.com/item?id=50715275 Points: 220 # Comments: 124"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Fake Meta Ads Manager apps passed App Store review; two ran as Apple's top ad",
     "published": "2026-12-01T13:36:15+00:00",
     "summary": "Article URL: https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/ Comments URL: https://news.ycombinator.com/item?id=50714812 Points: 363 # Comments: 157"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Show HN: A GUI for polishing the text your coding agent writes",
     "published": "2026-12-01T11:29:50+00:00",
     "summary": "Article URL: https://draftmux.raine.dev/ Comments URL: https://news.ycombinator.com/item?id=50713581 Points: 176 # Comments: 80"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Goals don't work. Rely on your values",
     "published": "2026-12-01T11:00:09+00:00",
     "summary": "Article URL: https://adam.ci/train/goals-do-not-work/ Comments URL: https://news.ycombinator.com/item?id=50713342 Points: 302 # Comments: 125"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "Bob's Company",
     "published": "2026-12-01T08:46:34+00:00",
     "summary": "Article URL: https://lucumr.pocoo.org/2026/11/28/bob/ Comments URL: https://news.ycombinator.com/item?id=50712373 Points: 465 # Comments: 265"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "C++ Needs to Catch Up",
     "published": "2026-12-01T08:18:00+00:00",
     "summary": "Article URL: https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast Comments URL: https://news.ycombinator.com/item?id=50712143 Points: 242 # Comments: 249"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "Cloudflare Clairic System One Extraction Models Are Now Open-Weight",
     "published": "2026-12-01T03:08:58+00:00",
     "summary": "Article URL: https://blog.cloudflare.com/open-clairic/ Comments URL: https://news.ycombinator.com/item?id=50710269 Points: 276 # Comments: 56"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Red heads are linked to a mutation that makes them resistant to anesthesia (2024)",
     "published": "2026-12-01T00:50:51+00:00",
     "summary": "Article URL: https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia Comments URL: https://news.ycombinator.com/item?id=50709211 Points: 300 # Comments: 176"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Best Buy Putting 4K UHD Discs Back on Store Shelves",
     "published": "2026-11-30T22:58:26+00:00",
     "summary": "Article URL: https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/ Comments URL: https://news.ycombinator.com/item?id=50707866 Points: 666 # Comments: 524"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Initial Assessment of Anthropic's Findings on Lattice Cryptography",
     "published": "2026-11-30T22:55:32+00:00",
     "summary": "Article URL: https://cirg.org/statements/1/ Comments URL: https://news.ycombinator.com/item?id=50707834 Points: 787 # Comments: 429"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "The Inventor of the Erector Set Believed Toys Were Transformative",
     "published": "2026-12-01T15:00:01+00:00",
     "summary": "Alfred Carlton Gilbert was a businessman and inventor whose toy company became synonymous with making science and engineering fun. In 1913, Gilbert introduced the product that made the company famous: the Erector Set. The kit included small metal beams, gears, pulleys, and other components that could be assembled and reassembled into an endless variety of structures. Over the next few decades, the"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Glenn Zorpette: The Editor Who Went to See for Himself",
     "published": "2026-12-01T14:00:01+00:00",
     "summary": "The year 1984 started with a bang if you were into technology. Apple debuted the Macintosh. AT&T was broken up. Domain Name System (DNS) servers began to proliferate, scaling the infrastructure for the internet, just as William Gibson’s novel Neuromancer gave us language like “cyberspace” and “jacking in” to describe the communications landscape to come. It was also the year that a precocious Brow"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "How Engineers Designed a Mission to One of Jupiter’s Icy Moons",
     "published": "2026-11-26T14:00:02+00:00",
     "summary": "On 3 December 2026, a 30.5-meter-wide space probe will slingshot past Earth, picking up the speed it needs to reach Jupiter in 2030. The Europa Clipper is designed to investigate Jupiter’s enigmatic moon Europa and look for places that could support life in the ocean beneath the moon’s thick shell of ice. Tim Larson is the project manager for the mission at the Jet Propulsion Laboratory, and he sp"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "Building the next cognitive network",
     "published": "2026-12-01T15:00:00+00:00",
     "summary": "For decades, classical binary computing has formed the foundation of modern digital technology. This deterministic, rule-based system is highly precise and predictable—perfect for mathematical logic, spreadsheets, and database management. But today’s workloads are far more ambiguous and probabilistic in nature. Agentic AI, advanced robotics, and molecular simulations, for instance, are inherently "
    },
    {
     "ref": "mit_tech_review#1",
     "title": "The Download: AI’s impacts on cryptography and medicine",
     "published": "2026-12-01T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Anthropic’s bombshell cryptography breakthrough is kind of fine, actually After days of wild rumors, Anthropic has published new findings in cryptography with potential implications for algorithms that secure data against quantum…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "Securing the enterprise with AI detection and response",
     "published": "2026-12-01T13:00:00+00:00",
     "summary": "A sales manager asks an AI agent to prepare a customer briefing. It searches internal files, the customer relationship management (CRM) system, and email threads, then invokes productivity tools and summarizes the results. The results look credible, but no one can explain which files, identities, applications, or permissions the agent used, or whether it crossed…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Raising the stakes for enterprise networks with AI modernization",
     "published": "2026-12-01T12:00:00+00:00",
     "summary": "Enterprise networks are under severe strain. As companies rush to deploy artificial intelligence, the technology is quickly becoming the biggest source of demand on the network. Now, agentic AI is adding to the load. Tasks conducted by AI agents generate an estimated 450% more network traffic than the same tasks done by human workers. As…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "Anthropic’s bombshell cryptography breakthrough is kind of fine, actually",
     "published": "2026-12-01T10:25:16+00:00",
     "summary": "Anthropic has published new breakthroughs in a form of cryptography that has potential implications for algorithms designed to secure data against attacks run on quantum computers. The news, which comes after days of speculation among AI and security researchers about a “bombshell” breakthrough in encryption, will come as something of a relief to those who…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "AI has helped crack the No. 1 problem in math. What now?",
     "published": "2026-11-30T18:19:07+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. At a conference in the UK’s Houses of Parliament last week, Timothy Gowers, a mathematician at the University of Cambridge who won the Fields Medal (the most prestigious prize in math) in…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "Here’s what you need to know about AI’s potential threat to encryption",
     "published": "2026-11-30T16:40:30+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. If true, this could have…"
    },
    {
     "ref": "mit_tech_review#7",
     "title": "The Download: AI’s prediction revolution and Starlink’s Iran controversy",
     "published": "2026-11-30T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI learns from us. How can we learn from AI? In this excerpt from their new book, The Prediction Revolution: AI and the Future of Science, out December 3, AI reporter…"
    },
    {
     "ref": "mit_tech_review#8",
     "title": "Greater Zurich: A frontier lab for physical AI",
     "published": "2026-11-30T13:00:00+00:00",
     "summary": "Zurich-based startup Enact Intelligence recently closed a $30 million pre-seed round backed by AI pioneer Yann LeCun, Mistral CEO Arthur Mensch, and Hugging Face co-founder Thomas Wolf. Their bet is giving robots a sense of touch. A robot can recognize a drinking glass in a split second, but knowing how to grip it firmly without…"
    },
    {
     "ref": "mit_tech_review#9",
     "title": "AI learns from us. How can we learn from AI?",
     "published": "2026-11-30T10:00:00+00:00",
     "summary": "“Is data failing us?” That was the question AI reporter Grace Huckins set out to answer in their award-winning book proposal, which explored how AI was fundamentally changing science. The resulting book, The Prediction Revolution: AI and the Future of Science is coming out on December 3 in the US. In this excerpt, Huckins explores…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "Quoting Josh Dunsterville",
     "published": "2026-12-01T16:10:18+00:00",
     "summary": "Grok Build (previously Cursor, not to be confused with the previous Grok Build, now the Grok Build terminal) by SpaceXSI (previously SpaceXAI, previously xAI, aka XAI Corp, owner of X (previously Twitter) by X Corp) by SpaceX — Josh Dunsterville , responding to Cursor is now Grok Build Tags: grok , ai , cursor"
    },
    {
     "ref": "simon_willison#1",
     "title": "Week Progress",
     "published": "2026-11-30T19:57:27+00:00",
     "summary": "Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my allowance and it's Monday at 2:30pm - so I built this tool to visualize my progress through the week as a percentage that I can compare with my Anthropic allowance. Tags: anthropic , tool"
    },
    {
     "ref": "simon_willison#2",
     "title": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison",
     "published": "2026-11-29T23:58:09+00:00",
     "summary": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison I made my second appearance on Lenny Rachitsky's podcast this morning (recorded on the 16th of November), a follow-up to our conversation back in April . We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents. At one point Lenny asked me if I think we w"
    },
    {
     "ref": "simon_willison#3",
     "title": "sqlite-utils 4.2.2",
     "published": "2026-11-29T22:28:22+00:00",
     "summary": "Release: sqlite-utils 4.2.2 A pretty sizable bugfix release for sqlite-utils , featuring contributions from Sanidhya Saluja, Caldera, Ilya Khalafi, Syed Ahnaf Raza, Pengyi Peng, Agustin Saiz, Yewan Moon, Zihan Dai, Tanbir Hossain Ramim, Peter Olkhovets, and LucioLiu. Tags: sqlite-utils , sqlite"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Amazon and Best Buy are running ‘buy two get one free’ video game sales",
     "published": "2026-12-01T19:39:34+00:00",
     "summary": "Other than the $50 off deal happening on the Nintendo Switch 2, gaming console deals were a rarity this Black Friday and Cyber Monday. There were no deals happening for the Sony PlayStation 5 and Xbox Series S and X, and you were lucky enough find one available at full price, if at all. However, […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Wrapped 2026: the annual app recaps are back again",
     "published": "2026-12-01T19:17:51+00:00",
     "summary": "It’s that time of year again: a flood of apps and services are releasing year-end roundups, highlighting how much data they’ve been tracking about your activity on their platforms throughout 2026. Though Spotify blew up the trend with its annual Wrapped recap, many other apps have joined in with shareable yearly summaries of their own. […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Android’s December update can tap to share Google Photos and turn ASL into text",
     "published": "2026-12-01T19:00:00+00:00",
     "summary": "When Google announced the Pixel 11 series in August, it also introduced a new accessibility feature called sign-to-text that uses the phone's camera to translate American Sign Language into text in real time as an alternative to typing or dictation. The feature has been exclusive to the Pixel 11 lineup, but through an update to […]"
    },
    {
     "ref": "the_verge#3",
     "title": "On the eve of a lockout, MLB is running influencer-driven pro-salary cap ads",
     "published": "2026-12-01T18:54:58+00:00",
     "summary": "The collective bargaining agreement between Major League Baseball and the union representing the players is set to expire at 11:59PM ET tonight. In the hours leading up to the contract's end, MLB is peppering the web with ads in support of its position, at times using influencers in its messaging. MLB has proposed capping player […]"
    },
    {
     "ref": "the_verge#4",
     "title": "Beats’ fitness-focused Powerbeats Pro 2 are still at their Cyber Monday low",
     "published": "2026-12-01T17:58:48+00:00",
     "summary": "With the new year just a month away (!!), now is a great time to save on some fitness gear if you want to get a head start on your resolutions. Luckily, many of the best Cyber Monday deals we found are still hanging around, including one on the fitness-focused Beats Powerbeats Pro 2. Right […]"
    },
    {
     "ref": "the_verge#5",
     "title": "Muse Charm launches this week, and it’s going on sale today",
     "published": "2026-12-01T17:34:13+00:00",
     "summary": "Meta has revealed that its Muse Charm AI gadget costs $299 and that you can order one right now by asking your Muse AI agent. It will launch in Meta's stores on Thursday, according to Bloomberg. The Muse Charm is a tiny gadget with a screen that resembles something like an AI-focused Tamagotchi. The idea […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Xbox finds a way forward for its Blade game and Arkane",
     "published": "2026-12-01T17:00:00+00:00",
     "summary": "Microsoft is close to finalizing a deal to divest Arkane Lyon, the development studio behind the Dishonored games and the upcoming Blade title. Sources familiar with Xbox's plans tell me that Microsoft's gaming arm has weighed up several options for the French studio, including selling to Ubisoft. Bloomberg reported last month that bidders for Arkane […]"
    },
    {
     "ref": "the_verge#7",
     "title": "Threads will let you suggest and vote for new communities",
     "published": "2026-12-01T16:10:38+00:00",
     "summary": "Threads will now allow you to suggest new communities on the platform. Once you've picked a topic, you can share your idea with other users, who will vote on making it a community. Threads first began testing communities last year as a way to connect people with similar interests. It started by creating dedicated spaces […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Disney Plus finishes adding Hulu’s biggest features",
     "published": "2026-12-01T16:00:00+00:00",
     "summary": "The Disney Plus app is finally finishing its merge with Hulu. An update rolling out over the next few days will give Hulu with Live TV subscribers access to more than 100 channels through Disney Plus, along with premium streaming add-ons. This update will complete Disney's years-long effort to combine its streaming apps, which began […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Mercedes-Benz is partnering with Meta to better integrate smart glasses with your car",
     "published": "2026-12-01T15:58:17+00:00",
     "summary": "Mercedes-Benz announced a \"strategic collaboration\" with Meta today with the goal of improving how smart glasses integrate and work with a vehicle's infotainment system. The partnership will initially focus on streamlining audio-based interactions between a driver wearing Meta smart glasses and Mercedes-Benz vehicles featuring a front passenger display running the automaker's MB.OS operating syste"
    }
   ]
  }
 ]
}
</input>