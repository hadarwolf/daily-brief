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
     "title": "Man lands in ICU after eating bear meat salad riddled with sinister worms",
     "published": "2026-12-08T23:27:28+00:00",
     "summary": "In a bear vs. human vs. worms matchup, the worms have a sinister edge."
    },
    {
     "ref": "ars_technica#1",
     "title": "Outlook classic users will dodge a 2027 forced migration bullet",
     "published": "2026-12-08T23:09:00+00:00",
     "summary": "Microsoft hands migration control to IT administrators."
    },
    {
     "ref": "ars_technica#2",
     "title": "US government loosens block on wind power approvals",
     "published": "2026-12-08T20:14:43+00:00",
     "summary": "The recent infrastructure law may be driving the approvals."
    },
    {
     "ref": "ars_technica#3",
     "title": "Trump admin can't block Utah gambling laws, US judge rules in Kalshi case",
     "published": "2026-12-08T20:04:38+00:00",
     "summary": "Utah gambling ban survives despite lawsuits filed by Kalshi and US government."
    },
    {
     "ref": "ars_technica#4",
     "title": "Amazon rolls out delivery robots again for deliveries to Texas customers",
     "published": "2026-12-08T19:53:50+00:00",
     "summary": "Amazon’s new delivery robots are part of a broader push into robotics, drones."
    },
    {
     "ref": "ars_technica#5",
     "title": "Microsoft president says AI models converse using \"language\" humans don't understand",
     "published": "2026-12-08T19:44:47+00:00",
     "summary": "Executive floats pre-release testing or halting of models \"deemed too dangerous.\""
    },
    {
     "ref": "ars_technica#6",
     "title": "New York Times sues SpaceX to stop Grok from stealing news in real time",
     "published": "2026-12-08T19:22:29+00:00",
     "summary": "NYT wants all Grok models trained on its articles destroyed."
    },
    {
     "ref": "ars_technica#7",
     "title": "Car prices to tick up as AI data centers gobble up chips needed by automakers",
     "published": "2026-12-08T17:53:05+00:00",
     "summary": "Car buyers prepare to pay the toll as memory chip shortage comes for automakers."
    },
    {
     "ref": "ars_technica#8",
     "title": "A tale of two production designs: Ramayana and Whalefall",
     "published": "2026-12-08T17:42:47+00:00",
     "summary": "Production designer Ramsey Avery faced very different challenges bringing two worlds to vivid life."
    },
    {
     "ref": "ars_technica#9",
     "title": "Reminder: Donate to win swag in our annual Charity Drive sweepstakes",
     "published": "2026-12-08T17:23:27+00:00",
     "summary": "Help raise a charity haul that's already near $9,000 in just a few days."
    },
    {
     "ref": "ars_technica#10",
     "title": "Google unveils Nano Banana 3 image model supporting transparency and layers",
     "published": "2026-12-08T17:14:00+00:00",
     "summary": "The new model rolls out across Google's Gemini ecosystem today."
    },
    {
     "ref": "ars_technica#11",
     "title": "Toba supervolcano has fuel for eruptions, but not as big as its past ones",
     "published": "2026-12-08T16:52:35+00:00",
     "summary": "Map of a supervolcano's plumbing spots fresh magma remains of past eruptions."
    },
    {
     "ref": "ars_technica#12",
     "title": "The EV market isn't getting a fair shake in America",
     "published": "2026-12-08T15:00:12+00:00",
     "summary": "Shifting policies and shrinking choices make it harder to measure Americans' EV demand."
    },
    {
     "ref": "ars_technica#13",
     "title": "Ars Live: How to make sure AI benefits society, Tuesday at 1:30pm US Eastern",
     "published": "2026-12-08T14:30:39+00:00",
     "summary": "Join us for a talk with Alondra Nelson, who helped develop an AI Bill of Rights."
    },
    {
     "ref": "ars_technica#14",
     "title": "Unistellar Envision review: Smart binoculars at a stupid price",
     "published": "2026-12-08T14:12:55+00:00",
     "summary": "These have a few neat tricks, but none are worth the price of admission."
    },
    {
     "ref": "ars_technica#15",
     "title": "After efficiency and performance, Lucid’s new platform focuses on cost",
     "published": "2026-12-08T14:00:17+00:00",
     "summary": "Lucid now has to be as thoughtful about production efficiency as range efficiency."
    },
    {
     "ref": "ars_technica#16",
     "title": "NASA's Roman telescope opens its eyes to an infinitude of galactic wonders",
     "published": "2026-12-08T02:25:21+00:00",
     "summary": "\"I think you'll just be left in a state of wonder at what is out there.\""
    },
    {
     "ref": "ars_technica#17",
     "title": "Recovered files expose years of bar exam tampering in Arkansas",
     "published": "2026-12-07T22:30:19+00:00",
     "summary": "Alleged tampering went on for 5 years."
    },
    {
     "ref": "ars_technica#18",
     "title": "New obesity drug, retatrutide, confirmed as most powerful yet in head-to-head",
     "published": "2026-12-07T22:07:54+00:00",
     "summary": "People on retatrutide lost up to 29% of weight, while those on tirzepatide lost up to 23.5%."
    },
    {
     "ref": "ars_technica#19",
     "title": "California orders wireless carriers to publish accurate signal strength maps",
     "published": "2026-12-07T21:41:12+00:00",
     "summary": "AT&T, Verizon, and T-Mobile want to keep their internal coverage data secret."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "GameStop exits its entire Bitcoin position at below purchase price",
     "published": "2026-12-09T00:32:14+00:00",
     "summary": "https://investor.gamestop.com/news-releases/news-details/202... Comments URL: https://news.ycombinator.com/item?id=50816784 Points: 158 # Comments: 81"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "After the Lead Detonation in Iowa",
     "published": "2026-12-08T20:58:32+00:00",
     "summary": "Article URL: https://www.science.org/content/blog-post/after-lead-detonation-iowa Comments URL: https://news.ycombinator.com/item?id=50814491 Points: 301 # Comments: 202"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad",
     "published": "2026-12-08T19:57:30+00:00",
     "summary": "Article URL: https://web.eecs.umich.edu/~paulgrub/essay.html Comments URL: https://news.ycombinator.com/item?id=50813672 Points: 246 # Comments: 88"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Vega",
     "published": "2026-12-08T19:19:10+00:00",
     "summary": "Article URL: https://www.nianticspatial.com/blog/vega Comments URL: https://news.ycombinator.com/item?id=50813095 Points: 315 # Comments: 82"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Copilot Fusion",
     "published": "2026-12-08T17:50:55+00:00",
     "summary": "Article URL: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ Comments URL: https://news.ycombinator.com/item?id=50811663 Points: 168 # Comments: 102"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "Frank Miller has died",
     "published": "2026-12-08T17:15:28+00:00",
     "summary": "Article URL: https://www.hollywoodreporter.com/movies/movie-news/frank-miller-dead-batman-dark-knight-returns-sin-city-1236771716/ Comments URL: https://news.ycombinator.com/item?id=50811152 Points: 269 # Comments: 115"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Nano Banana 3",
     "published": "2026-12-08T17:03:55+00:00",
     "summary": "Article URL: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/ Comments URL: https://news.ycombinator.com/item?id=50810966 Points: 895 # Comments: 448"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "State of AI, 2026",
     "published": "2026-12-08T17:00:16+00:00",
     "summary": "Article URL: https://openrouter.ai/state-of-ai/2026 Comments URL: https://news.ycombinator.com/item?id=50810899 Points: 343 # Comments: 123"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "The EU is sneaking Chat Control through the backdoor",
     "published": "2026-12-08T16:59:41+00:00",
     "summary": "Article URL: https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance Comments URL: https://news.ycombinator.com/item?id=50810882 Points: 692 # Comments: 286"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Life has seven secrets but I can only remember one at a time",
     "published": "2026-12-08T16:36:12+00:00",
     "summary": "Article URL: https://www.experimental-history.com/p/life-has-seven-secrets-but-i-can Comments URL: https://news.ycombinator.com/item?id=50810573 Points: 216 # Comments: 83"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "On Donald Knuth’s lecture “Claude and The Art of Computer Programming”",
     "published": "2026-12-08T14:48:53+00:00",
     "summary": "Article URL: https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end Comments URL: https://news.ycombinator.com/item?id=50809071 Points: 716 # Comments: 501"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Ask HN: I'm burned out",
     "published": "2026-12-08T14:25:02+00:00",
     "summary": "I don't think I'm alone, or at least I don't want to think that I am, when I say that I'm equally excited about all the things that AI, agentic coding, and frontier models are allowing us to do. Yet at the same time, I don't think I've been this burnt out in my entire career. It feels that I can't keep up. There is too much to do, too much changing, too many ideas that I want to explore and work o"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "Security Update Regarding HashiCorp CI Systems",
     "published": "2026-12-08T12:57:15+00:00",
     "summary": "Article URL: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844 Comments URL: https://news.ycombinator.com/item?id=50807594 Points: 761 # Comments: 329"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Show HN: Gaussian Splat of a Blue Morpho Didius",
     "published": "2026-12-08T12:47:49+00:00",
     "summary": "Setup: https://x.com/DanyBittel/status/2097631968401777102 Morpho Achilles: https://superspl.at/scene/f51d32be Morpho Rhetenor: Helena: https://superspl.at/scene/e9214ff8 Morpho Telemachus: https://superspl.at/scene/f01c6926 Morpho Peleides: https://superspl.at/scene/baaae044 Comments URL: https://news.ycombinator.com/item?id=50807506 Points: 164 # Comments: 29"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Local LLM development is here?",
     "published": "2026-12-08T11:43:29+00:00",
     "summary": "Article URL: https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/ Comments URL: https://news.ycombinator.com/item?id=50806994 Points: 272 # Comments: 291"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Meet the Winners of the IEEE GenAI for Good Challenge",
     "published": "2026-12-07T19:00:01+00:00",
     "summary": "People are using generative AI to help them write messages, look up answers, and collect data. But can the technology help address some of the world’s problems ? That’s a question the 2026 GenAI for Good Challenge seeks to answer. The competition, created by IEEE and the International Telecommunication Union , pushes teams to build AI solutions to problems identified by the United Nations in three"
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "The Ups and Downs of Robot Sounds",
     "published": "2026-12-05T14:00:01+00:00",
     "summary": "Some of the most beloved robots of science fiction don’t use speech to communicate. Instead, robots like R2-D2, WALL-E, and Iron Giant rely on functional sounds (beeps, whirs), transformative sounds (altered versions of other sounds), and emotional sounds (melodic patterns that signal feelings like happiness or sadness). These beep boops, tones, and melodies can be cute and endearing, but they als"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Anthropic’s Claude Still Falls for Old Jailbreak Exploits",
     "published": "2026-12-04T14:00:01+00:00",
     "summary": "Last month, I was watching news of Anthropic’s initial public offering with a mix of awe and trepidation. Awe because this was the biggest IPO in history, valuing the company at a trillion and a half dollars; trepidation because of my security concerns with chatbots in general, and Claude in particular. Anthropic has consistently positioned itself as the responsible, safety-conscious AI company. Y"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "New Partnership Helps IEEE TryEngineering Summer Institute Expand",
     "published": "2026-12-03T19:00:01+00:00",
     "summary": "“I found a new passion in engineering and learned a lot of new things,” said a participant at this year’s IEEE TryEngineering Summer Institutes . Designed for high school students ages 14 to 17, the nine-day residential program at universities combines engineering experience with critical thinking, teamwork, and problem-solving exercises. Working alongside undergraduate mentors and practicing engi"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "The creator of Pokémon Go has built an AI model that mirrors the real world",
     "published": "2026-12-08T17:00:00+00:00",
     "summary": "Niantic Spatial has unveiled Vega, an AI model that can turn photos and sensor data into an accurate 3D map of the real world much faster than previously possible. The company—a spinout from Niantic, which created the hugely popular mobile game Pokémon Go—says the model will help machines navigate the real world. Today’s frontier models…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Energy Systems for the Future",
     "published": "2026-12-08T15:54:39+00:00"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The Download: The retro tech revival and AI’s communication problem",
     "published": "2026-12-08T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. Why nostalgia and retro tech went mainstream this year Engaging with throwback tech used to be a niche pursuit that would get you branded a Luddite, but over the past year,…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Why nostalgia and retro tech went mainstream this year",
     "published": "2026-12-08T09:40:15+00:00",
     "summary": "Kari Lawler isn’t your typical twentysomething. Talk of the latest smartphone is not her vibe. But mention the Commodore Amiga A500, a computer released in 1987, and her eyes light up. Lawler, a YouTuber, has amassed 100,000 followers by tinkering with old technology, from Game Boys to early-1980s speech synthesizers. As befits a streamer whose…"
    },
    {
     "ref": "mit_tech_review#4",
     "title": "AI’s cryptography scare exposed a communication problem that isn’t going away",
     "published": "2026-12-07T18:28:21+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. Cryptography—which hides sensitive data like bank information and state secrets behind exceedingly difficult math—is something you rarely hear about when it’s working properly. But last week, it seemed to be all anyone…"
    },
    {
     "ref": "mit_tech_review#5",
     "title": "The Download: OpenAI’s chief scientist has an AI slowdown plan",
     "published": "2026-12-07T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. OpenAI’s chief scientist: “We must establish a stopping point” —Will Douglas Heaven Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he…"
    },
    {
     "ref": "mit_tech_review#6",
     "title": "OpenAI’s chief scientist: “We must establish a stopping point”",
     "published": "2026-12-07T11:21:08+00:00",
     "summary": "Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he did the time before. “The scenario I am most concerned about is that we will enter an arms race on AI,” he told me last Tuesday. “I’m worried that unchecked development could lead to systems that…"
    }
   ]
  },
  {
   "outlet": "Simon Willison",
   "lang": "en",
   "items": [
    {
     "ref": "simon_willison#0",
     "title": "The Datasette JSON API (Datasette Advent Day 8)",
     "published": "2026-12-08T23:58:28+00:00",
     "summary": "The Datasette JSON API (Datasette Advent Day 8) A video introduction to the Datasette 1.0 alpha JSON API , for both reading and modifying data. Data modifications require API keys, so I demonstrate the new interface for creating an API key that can take action on your behalf using all or a subset of your account's permissions. Tags: json , youtube , datasette"
    },
    {
     "ref": "simon_willison#1",
     "title": "Earshot: speech to text that stays on your device",
     "published": "2026-12-08T22:38:00+00:00",
     "summary": "Earshot: speech to text that stays on your device I wrote about Cohere Transcript 2 Nano yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser... ... or so I thought. Robert Wittams used Opus 5.5 to help port the model to ONNX and quantiz it to 4 bits, reducing it in size to"
    },
    {
     "ref": "simon_willison#2",
     "title": "Quoting Anthropic",
     "published": "2026-12-08T19:17:25+00:00",
     "summary": "Starting today, our Usage Policy will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on. — Anthropic , Updates to our Usage Policy and cyber safeguards for cryptanalysis Tags: anthropic , claude , ai , llms , ai-ethics , generative-ai , ai-security-research , cryptography"
    },
    {
     "ref": "simon_willison#3",
     "title": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)",
     "published": "2026-12-07T23:57:32+00:00",
     "summary": "The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7) I've expanded the scope of my advent calendar series to include other projects in the wider Datasette ecosystem, so today's video is about LLM . I demonstrate the two biggest features to land in LLM this year, both from LLM 0.32 in August . The first is reasoning support: LLM can now display "
    },
    {
     "ref": "simon_willison#4",
     "title": "A web app for running live transcription through Cohere Transcribe 2",
     "published": "2026-12-07T21:46:56+00:00",
     "summary": "Cohere released their new Transcribe 2 family of speech-to-text models this morning - two models, one full-sized and one \"nano\" variant, both under the Apache 2.0 license. I had Claude Opus 5.5 help build a web app for exercising the models which upgrades them to handle live transcription. The new models score well on the Hugging Face OpenASR leaderboard . The full model is 4.32GB while the Nano m"
    },
    {
     "ref": "simon_willison#5",
     "title": "datasette-llm 0.3a0",
     "published": "2026-12-07T07:03:41+00:00",
     "summary": "Release: datasette-llm 0.3a0 Users with the new manage-llm-models permission can choose the default model for each purpose, and which models are allowed or blocked, at /-/llm . Settings in datasette.yaml take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what. #14 Today's advent calendar video includes a demo of this feature at 4m26s . I"
    },
    {
     "ref": "simon_willison#6",
     "title": "LLM UI Smells & How to Avoid Them",
     "published": "2026-12-07T05:33:18+00:00",
     "summary": "LLM UI Smells & How to Avoid Them Everyone is familiar with the tells of LLM-generated text - \"worth naming\", \"No X, no Y\", \"that's why X mattered\", etc . The more you lean into tools like Claude to help with UI design the more you start to notice the tells that show up in that context as well. Taylor Finley collected a bunch of these in this handy Gist. There are plenty that I've encountered in m"
    },
    {
     "ref": "simon_willison#7",
     "title": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6)",
     "published": "2026-12-06T21:40:29+00:00",
     "summary": "Datasette Apps - build custom HTML+JS apps against your data in Datasette (Datasette Advent Day 6) Datasette Apps are HTML+JavaScript applications that live inside Datasette, running in a sandbox that allows them controlled access to run queries against attached databases. In this video demo I use Datasette Apps to build a custom dashboard app against iNaturalist pelican sightings data. Read more "
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "Skydance’s co-CEO thinks it could be as big as YouTube",
     "published": "2026-12-08T22:37:20+00:00",
     "summary": "Skydance co-CEO Ynon Kreiz says he believes the newly merged company will be able to keep up with YouTube's viewership. During the UBS Global Media and Communications Conference on Tuesday, Kreiz said, \"We believe we can compete with YouTube in terms of eyeballs,\" as reported earlier by The Hollywood Reporter. Kreiz added that Skydance, which […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Anthropic blocks Claude from cybersecurity research that could crack encryption",
     "published": "2026-12-08T21:31:00+00:00",
     "summary": "Anthropic will now prevent Claude from developing new or improved ways to break cryptography - the backbone of internet security. In its announcement, Anthropic says it's updating its usage policy in light of recent advancements that led its AI models to find weaknesses in cryptography. The safeguards will prevent users from using Claude to research […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Apple’s robot HomeView may launch next year",
     "published": "2026-12-08T21:25:51+00:00",
     "summary": "Apple launched its HomeView smart display earlier this year, and it's looking to release a robotic version in 2027, Bloomberg reports. The rumored robot version will share \"design elements\" with the currently-available HomeView, but it has a rectangular 9-inch screen attached to a moveable robot arm and the base of the gadget can rotate. The […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Brand-new PS5 games can ship on disc in 2028",
     "published": "2026-12-08T20:34:50+00:00",
     "summary": "Sony announced in July that it would stop producing PlayStation discs for new games starting in January 2028, and it has informed publishers that they have to submit orders for discs for new games by December 1st, 2027, Game File reports. The deadline gives publishers a date to work against for their disc orders, though […]"
    },
    {
     "ref": "the_verge#4",
     "title": "With battery, MagSafe and kickstand, Mophie’s Juice Pack Extreme is the do-it-all iPhone case",
     "published": "2026-12-08T20:31:25+00:00",
     "summary": "When Mophie's famous Juice Pack returned in 2024, it had barely changed - still a boring black bumper with a big battery bump to extend your iPhone's day. Now, it's finally evolving with the new Juice Pack Extreme, a version with a built-in kickstand, better lens protection, an even larger battery, and a magnetic ring […]"
    },
    {
     "ref": "the_verge#5",
     "title": "DOJ links Megaspeed to alleged Nvidia chip smuggling",
     "published": "2026-12-08T19:40:46+00:00",
     "summary": "The US Department of Justice claims a Chinese tech executive worked on behalf of Megaspeed to divert Nvidia's powerful AI chips to China, as reported earlier by The Associated Press and The New York Times. The updated indictment, unsealed today, builds on a federal case against other individuals, including Super Micro cofounder Yih-Shyan \"Wally\" Liaw, […]"
    },
    {
     "ref": "the_verge#6",
     "title": "Vampire Survivors is joining Netflix’s TV games lineup",
     "published": "2026-12-08T19:23:46+00:00",
     "summary": "Netflix is adding Vampire Survivors to its growing lineup of games that you can stream from the cloud and play on your TV (and other devices) by using your phone as a controller. Vampire Survivors: Netflix Edition includes the Legacy of the Moonspell, Tides of Foscari, and Legacy of the Bloodmoon expansions, according to developer […]"
    },
    {
     "ref": "the_verge#7",
     "title": "A data center trade group set new standards for companies",
     "published": "2026-12-08T18:46:52+00:00",
     "summary": "The Data Center Coalition released a set of six standards it will hold members accountable to, yet another move the industry is taking in response to the fury data centers have sparked in communities across the US. The coalition includes Amazon Web Services, Google, Microsoft, Meta, Anthropic, OpenAI, CoreWeave and other companies that have now […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Microsoft says ‘humanity has lost control’ of AI, and it’s time to do something about it",
     "published": "2026-12-08T18:21:20+00:00",
     "summary": "Microsoft President Brad Smith delivered a stark warning to a crowd gathered in Washington, DC, on Tuesday: \"Humanity has lost control, collectively, over the AI we have created.\" The response, he said, should be swift legislative action as Congress' balance of power shifts. Smith said that IT teams across universities, utilities, and every other sector […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Xbox brings GTA VI to Samsung’s smart TVs, no console required",
     "published": "2026-12-08T18:14:38+00:00",
     "summary": "Microsoft is expanding access to Grand Theft Auto VI on Xbox Cloud Gaming today to Samsung smart TVs. Millions of Samsung smart TVs will now be able to stream GTA VI without needing to own an Xbox One or Xbox Series S / X console. \"Samsung is expanding access to GTA VI on select Samsung […]"
    }
   ]
  }
 ]
}
</input>