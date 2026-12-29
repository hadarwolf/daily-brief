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
     "title": "Trump's attempts to prop up coal aren't working",
     "published": "2026-12-28T21:06:04+00:00",
     "summary": "Coal is down over 6% from a year ago, with wind and solar still expanding."
    },
    {
     "ref": "ars_technica#1",
     "title": "Scientists turned fish cells into lasers",
     "published": "2026-12-28T19:35:02+00:00",
     "summary": "No word on whether the fish were ill-tempered, before or after the lasers."
    },
    {
     "ref": "ars_technica#2",
     "title": "Why zombie-ant corpses linger longer",
     "published": "2026-12-28T17:05:07+00:00",
     "summary": "Infected ant cadavers lasted months longer than other infected arthropod remains."
    },
    {
     "ref": "ars_technica#3",
     "title": "Big scientific publisher down for five days due to cybersecurity incident",
     "published": "2026-12-28T15:13:05+00:00",
     "summary": "So far, no details on what's gone wrong, or schedule for restoring access."
    },
    {
     "ref": "ars_technica#4",
     "title": "Pigeons in mo-cap gear show how attention spreads predator alerts",
     "published": "2026-12-28T14:00:34+00:00",
     "summary": "Awareness of predators seems to spread like a contagion through gaze networks."
    },
    {
     "ref": "ars_technica#5",
     "title": "2026 was the year that AI changed security forever",
     "published": "2026-12-28T13:00:38+00:00",
     "summary": "The good, the bad, and the hype of AI's role in today's security regimens."
    },
    {
     "ref": "ars_technica#6",
     "title": "TV Technica: Our picks for best 2026 shows",
     "published": "2026-12-28T12:00:05+00:00",
     "summary": "Streaming television still reigns supreme, with Netflix and Prime Video dominating this year's selection."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Fraude – Anthropic Wall of Shame",
     "published": "2026-12-28T20:39:57+00:00",
     "summary": "Article URL: https://edison-land.github.io/fraude/?lang=en Comments URL: https://news.ycombinator.com/item?id=51093899 Points: 434 # Comments: 89"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Check if Claude Desktop's hidden device check ran on your computer",
     "published": "2026-12-28T20:36:56+00:00",
     "summary": "Article URL: https://github.com/LayoutXML/Umber-Finch-check Comments URL: https://news.ycombinator.com/item?id=51093851 Points: 748 # Comments: 267"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Time to DeClaude",
     "published": "2026-12-28T20:36:07+00:00",
     "summary": "Article URL: https://de-claude.net/ Comments URL: https://news.ycombinator.com/item?id=51093837 Points: 1337 # Comments: 294"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Linux man-pages are no longer maintained due to lack of funding",
     "published": "2026-12-28T20:16:25+00:00",
     "summary": "Article URL: https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/ Comments URL: https://news.ycombinator.com/item?id=51093501 Points: 655 # Comments: 324"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "The Mind of a DeepSeek Engineer",
     "published": "2026-12-28T19:51:59+00:00",
     "summary": "Article URL: https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer Comments URL: https://news.ycombinator.com/item?id=51093131 Points: 329 # Comments: 183"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "What will enter the public domain in 2027?",
     "published": "2026-12-28T19:39:32+00:00",
     "summary": "Article URL: https://publicdomainreview.org/features/entering-the-public-domain/2027/ Comments URL: https://news.ycombinator.com/item?id=51092981 Points: 329 # Comments: 101"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "Major breach of Ansible's official registry",
     "published": "2026-12-28T17:00:54+00:00",
     "summary": "Article URL: https://lava.security/blog/ansible-galaxy-compromise Comments URL: https://news.ycombinator.com/item?id=51090466 Points: 468 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "Claymation with Three.js",
     "published": "2026-12-28T16:52:49+00:00",
     "summary": "Article URL: https://github.com/fournarin/claymation Comments URL: https://news.ycombinator.com/item?id=51090336 Points: 666 # Comments: 109"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "QBasically",
     "published": "2026-12-28T15:40:59+00:00",
     "summary": "Article URL: https://www.qbasically.com/ Comments URL: https://news.ycombinator.com/item?id=51089265 Points: 223 # Comments: 90"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "OpenSSH 10.7",
     "published": "2026-12-28T13:41:43+00:00",
     "summary": "Article URL: https://www.openssh.org/releasenotes.html Comments URL: https://news.ycombinator.com/item?id=51087429 Points: 526 # Comments: 144"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "A SpaceX Odyssey: Hacking the Starlink User Terminal",
     "published": "2026-12-28T13:07:00+00:00",
     "summary": "https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-th... Comments URL: https://news.ycombinator.com/item?id=51086990 Points: 290 # Comments: 67"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Anthropic is stealing researchers' work and banning their accounts?",
     "published": "2026-12-28T12:36:17+00:00",
     "summary": "Article URL: https://twitter.com/centendwiz/status/2137249654743941211 Comments URL: https://news.ycombinator.com/item?id=51086611 Points: 1874 # Comments: 545"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Brain-Like Computing Is Coming to Consumers in 2027",
     "published": "2026-12-28T15:00:03+00:00",
     "summary": "Neuromorphic computers —which draw inspiration from the brain’s wiring and its knack for doing a lot with just a little energy—have so far remained largely in the domain of research and niche applications. But the coming year could mark a shift, in which neuromorphic chips reach consumers in a new market. The most promising early applications are small, always-on devices that process data and run "
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "A Flying Wing Jet Speeds Toward a 2027 First Flight",
     "published": "2026-12-27T15:00:02+00:00",
     "summary": "A full-scale demonstration aircraft shaped like a manta ray is taking form in a hangar in California’s Mojave Desert. JetZero , a startup based in Long Beach, Calif., says this flying wing could cut airliner fuel use by up to half. The company aims to fly the demonstrator, called Jet1 , by the end of 2027. Jet1 is a proof of concept for a future passenger plane. A successful flight would help JetZ"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "Power-Hungry Data Centers Welcome Analog Chips in 2027",
     "published": "2026-12-26T15:00:02+00:00",
     "summary": "In 2027, chipmaker Mythic AI will launch Vanguard , a data-processing device designed for the hefty workloads of large language models. AI accelerators and related hardware abound these days, but Vanguard’s product isn’t like most others in one crucial regard: It does analog computation. Analog AI is not a new idea. It operates right on the computer memory, eliminating the time- and energy-consumi"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "IEEE Commemorates 150 Years of the Telephone",
     "published": "2026-12-24T19:00:03+00:00",
     "summary": "You might not think twice about calling your distant friends and family to share news. But someone who wanted to do so before the invention of the telephone 150 years ago would have had to send a letter, which might have taken weeks or months to be delivered. It wasn’t until 1876 that Alexander Graham Bell made the first phone call using his harmonic telegraph. To celebrate the 150th anniversary o"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Humanoid Robots Take a Step Back From Legs",
     "published": "2026-12-24T14:00:03+00:00",
     "summary": "The promise of fully humanoid robots is that by replicating the human form, they will rapidly be able to integrate into all sorts of jobs that humans do now. So far, this promise remains unrealized. Despite splashy, high-profile demonstrations, humanoid robots have yet to be deployed in any large-scale commercial setting. Cost, complexity, and the fundamental risk of a robot that has to constantly"
    },
    {
     "ref": "ieee_spectrum#5",
     "title": "Guarding the Planet from Solar Storms",
     "published": "2026-12-23T14:00:01+00:00",
     "summary": "European engineers are readying a CubeSat jam-packed with innovative technologies for its mission to help protect Earth’s pipelines and power grids from the impacts of severe solar storms. The mission will also pave the way for cheaper, more agile deep-space exploration using CubeSats. HENON will be the first CubeSat to use its own thrusters to cross a vast region of space to reach a destination, "
    },
    {
     "ref": "ieee_spectrum#6",
     "title": "Can Microfluidics Solve the Biggest Data Center Cooling Challenges?",
     "published": "2026-12-23T12:17:45+00:00",
     "summary": "This article is brought to you by The Lee Company . Cooling accounts for up to 40 percent of a data center’s overall energy consumption — and that share is rising as modern CPUs and GPUs push processor thermal loads to new heights. As AI workloads continue to scale, energy demand is rising fast enough to stress existing infrastructures. When cooling can’t keep up with modern workloads, the consequ"
    },
    {
     "ref": "ieee_spectrum#7",
     "title": "AI’s Next New Thing Could Be an Old Idea",
     "published": "2026-12-22T14:00:01+00:00",
     "summary": "In 2017, a paper transformed the AI industry by introducing the transformer. This software building block is now central to large language models and therefore chatbots (it’s the T in ChatGPT). At the time, the standard for processing data sequences such as text was a method called recurrence. According to that 2017 paper, transformers allowed for “dispensing with recurrence…entirely.” But recentl"
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "This invisible light could make indoor air safer",
     "published": "2026-12-28T10:00:00+00:00",
     "summary": "Hitching a ride on a microscopic respiratory particle, an influenza virus ventures from an infected person’s lungs. Before anyone else breathes it in, an air filter might capture it, ventilation might carry it outside, or—if new disease-zapping lamps catch on—a beam of invisible ultraviolet light could kill it. These lamps, which use a light called…"
    },
    {
     "ref": "mit_tech_review#1",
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
     "title": "Publishing Git repos with a static site generator",
     "published": "2026-12-27T12:25:25+00:00",
     "summary": "Publishing Git repos with a static site generator Lovely piece of work by Alex Chan, who migrated their public projects from GitHub to their own static hosting by taking advantage of Git's \" dumb protocol \", which supports serving a read-only copy of a repository using static file served over HTTP. Via Lobste.rs Tags: git , open-source"
    },
    {
     "ref": "simon_willison#1",
     "title": "Endings and Beginnings",
     "published": "2026-12-27T11:54:04+00:00",
     "summary": "Endings and Beginnings Armin Ronacher's end-of-year review of the current state of agentic engineering and what needs to come next. There's a lot to think about in this one. I share Armin's concern that the people who have opted out of this new world are the people who's voices and experience are most needed to help guide us all in the right direction: Many of the people I worked with, learned fro"
    },
    {
     "ref": "simon_willison#2",
     "title": "You Can't Force People to Fix Things: An Interview with Colin Percival",
     "published": "2026-12-27T10:05:56+00:00",
     "summary": "My comment on You Can't Force People to Fix Things: An Interview with Colin Percival — Hacker News. Since I started leaning hard into coding agents, I have noticed that my tolerance for technical debt has gone WAY down. It used to be that taking on technical debt was a development time trade off: the whole point of accumulating it was for a short term advantage in exchange for paying it down later"
    },
    {
     "ref": "simon_willison#3",
     "title": "Quoting Sholto Douglas, Anthropic",
     "published": "2026-12-26T05:10:47+00:00",
     "summary": "5.6 is spiky - it is the smartest model available, but it is also too paranoid about rules, laws and guardrails. This obsession is the single greatest thing holding back our internal productivity (see pic 2 ) - we are making progress, but haven't fixed the issue yet. To get the most out of it, you need to regularly clean out the rules it makes for itself, and get it to check that it isn't over-com"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The Apple Watch Series 12 is back to its best price ahead of the new year",
     "published": "2026-12-28T17:16:06+00:00",
     "summary": "If you didn’t get the Apple Watch you were hoping for this Christmas, you can still treat yourself to one for considerably less ahead of the new year. Right now, Amazon, Best Buy, and Target are once again selling the 42mm, GPS-enabled Apple Watch Series 12 for $299 ($100 off), which is its best price […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Springer Nature’s websites have been offline for days after a cyberattack",
     "published": "2026-12-28T15:46:39+00:00",
     "summary": "Nature, BioMed Central, and other websites from Springer Nature have been unavailable for three days after the publisher detected a cyberattack on December 24th, Bleeping Computer reports. Springer Nature said in a LinkedIn post on Friday that it had \"proactively suspended some systems\" while it investigated the cybersecurity incident, noting that \"there is currently no […]"
    },
    {
     "ref": "the_verge#2",
     "title": "Trump refuses to sign tougher AI export control bill — but will let it become law",
     "published": "2026-12-28T15:13:10+00:00",
     "summary": "President Donald Trump says he won't sign an export control bill limiting China's access to advanced AI chips, but will allow it to become law, as reported earlier by CNBC. In a Truth Social post on Sunday, Trump writes that the new legislation is \"misguided\" and will do \"serious damage to our relationship with China.\" […]"
    },
    {
     "ref": "the_verge#3",
     "title": "With the Echo Show 16, Amazon finally put a computer in my kitchen",
     "published": "2026-12-28T14:00:00+00:00",
     "summary": "Amazon's new Echo Show 16 shows just what you can do with a family computer in your kitchen. The newest smart display is better at helping keep my family organized, serving as a smart home control panel, showing my photos, and giving me access to a smarter, more conversational voice assistant with Alexa Plus. But […]"
    },
    {
     "ref": "the_verge#4",
     "title": "I’m ready to hand my inbox over to AI",
     "published": "2026-12-28T13:00:00+00:00",
     "summary": "I never want to look directly into my email inbox ever again. I delete the emails, then they come right back the next day. I unsubscribe from a list, and then somehow I'm signed right back up. Managing an inbox is a chore that's rarely worth the effort. But I think the time is near […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The year AI broke our faith in the written world",
     "published": "2026-12-28T12:30:00+00:00",
     "summary": "AI writing is everywhere: on fanfiction websites and the opinion pages of major newspapers, in small literary journals you've never heard of, and magazines you have. Publishers are pulling books whose authors have been credibly accused of using AI; literary prizes are being awarded to stories likely generated, or perhaps assisted, by large language models. […]"
    },
    {
     "ref": "the_verge#6",
     "title": "The Pixel Tag is almost the best Android tracker around",
     "published": "2026-12-28T12:00:00+00:00",
     "summary": "Google has always been late to smart trackers. It didn't launch its tracking network, now called Find Hub, until April 2024 - three years after Apple released the AirTag, and over a decade after the first Tile. It took it another two and a half years to release its own hardware: the Pixel Tag. Was […]"
    },
    {
     "ref": "the_verge#7",
     "title": "The AI race to where?",
     "published": "2026-12-28T12:00:00+00:00",
     "summary": "Whatever it is we're trying to achieve with AI, it feels like we're not doing it fast enough. We hear so much about the great AI race - the wonderfully versatile excuse for everything from spending extraordinary sums of money on compute and unleashing torrents of slop to relaxing safety standards and accelerating the development […]"
    }
   ]
  }
 ]
}
</input>