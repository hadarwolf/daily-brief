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
     "title": "VMware migration reduces Romanoff Renovations IT costs by 40 percent",
     "published": "2026-11-30T23:29:26+00:00",
     "summary": "\"We made our accounting folks extremely ecstatic.\""
    },
    {
     "ref": "ars_technica#1",
     "title": "February's Steam Next Fest is canceled as Valve is swamped by AI slop",
     "published": "2026-11-30T22:19:21+00:00",
     "summary": "Platform review process can't keep up with \"the recent substantial increase in games.\""
    },
    {
     "ref": "ars_technica#2",
     "title": "China’s new export rules may block US access to robotics hardware",
     "published": "2026-11-30T22:07:30+00:00",
     "summary": "US companies like Tesla still depend heavily on China’s robotics supply chain."
    },
    {
     "ref": "ars_technica#3",
     "title": "Apple launches its first (RED) products in three years",
     "published": "2026-11-30T21:27:12+00:00",
     "summary": "(RED) Apple products return for World AIDS day."
    },
    {
     "ref": "ars_technica#4",
     "title": "Amazon takes another shot at productivity software, this time with AI agents",
     "published": "2026-11-30T20:13:36+00:00",
     "summary": "AI agents can make edits, leave comments on documents, spreadsheets, presentations."
    },
    {
     "ref": "ars_technica#5",
     "title": "The best Black Friday deals Ars could find, updated for Cyber Monday",
     "published": "2026-11-30T19:45:37+00:00",
     "summary": "Perhaps some commerce to help all the Turkey Day leftovers go down easier?"
    },
    {
     "ref": "ars_technica#6",
     "title": "Trump FCC chair shrugs off ABC's court win, vows to keep punishing TV networks",
     "published": "2026-11-30T19:38:05+00:00",
     "summary": "FCC targeting TV broadcasters \"on dozens of different fronts,\" Brendan Carr says."
    },
    {
     "ref": "ars_technica#7",
     "title": "Nvidia pressured to release Trump transcript before Congress grills Jensen Huang",
     "published": "2026-11-30T18:28:09+00:00",
     "summary": "Jensen Huang faces lawmakers who suspect he sold out US for Nvidia’s gain."
    },
    {
     "ref": "ars_technica#8",
     "title": "The Star Wars: Starfighter teaser is finally here",
     "published": "2026-11-30T18:18:28+00:00",
     "summary": "Gosling plays a cynical rogue with a mysterious past \"on a crash course with destiny.\""
    },
    {
     "ref": "ars_technica#9",
     "title": "Google announces expansion of SMS verification to unlock suspended accounts",
     "published": "2026-11-30T17:39:34+00:00",
     "summary": "Someone's account got suspended. Google moved quickly to clear Antigravity's good name."
    },
    {
     "ref": "ars_technica#10",
     "title": "Anthropic delays AI model training to address safety, \"self improvement\" concerns",
     "published": "2026-11-30T17:22:08+00:00",
     "summary": "And a new 14-day waiting period is meant to impose a \"speed limit\" on AI \"self-improvement.\""
    },
    {
     "ref": "ars_technica#11",
     "title": "F1 in Qatar: You can tell this track was made for motorbikes",
     "published": "2026-11-30T16:31:39+00:00",
     "summary": "George Russell’s yearlong streak of miserable luck continued in Qatar."
    },
    {
     "ref": "ars_technica#12",
     "title": "OpenAI says Apple is trying to crush its hardware ambitions",
     "published": "2026-11-30T14:40:03+00:00",
     "summary": "The former AI partners are trading accusations as they prepare to compete in hardware."
    },
    {
     "ref": "ars_technica#13",
     "title": "After 15 months with GrapheneOS, I won't go back to stock Android",
     "published": "2026-11-30T12:00:18+00:00",
     "summary": "It's not for everyone, but GrapheneOS isn't as much of a compromise as you might think."
    },
    {
     "ref": "ars_technica#14",
     "title": "Review: VisionQuest is a satisfying end to WandaVision trilogy",
     "published": "2026-11-29T18:23:27+00:00",
     "summary": "Clever production design, wry humor, and stellar performances make this a worthy MCU addition."
    }
   ]
  },
  {
   "outlet": "Hacker News (150+ points)",
   "lang": "en",
   "items": [
    {
     "ref": "hn_frontpage#0",
     "title": "Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]",
     "published": "2026-11-30T23:00:42+00:00",
     "summary": "Article URL: https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf Comments URL: https://news.ycombinator.com/item?id=50707904 Points: 189 # Comments: 90"
    },
    {
     "ref": "hn_frontpage#1",
     "title": "Best Buy will officially sell physical media in stores again",
     "published": "2026-11-30T22:58:26+00:00",
     "summary": "Article URL: https://media4k.pages.dev/best-buy-will-officially-sell-physical-media-in-stores-again/ Comments URL: https://news.ycombinator.com/item?id=50707866 Points: 225 # Comments: 151"
    },
    {
     "ref": "hn_frontpage#2",
     "title": "Initial Assessment of Anthropic's Findings on Lattice Cryptography (CIRG)",
     "published": "2026-11-30T22:55:32+00:00",
     "summary": "Article URL: https://cirg.org/statements/1/?dedupe Comments URL: https://news.ycombinator.com/item?id=50707834 Points: 373 # Comments: 238"
    },
    {
     "ref": "hn_frontpage#3",
     "title": "Usb2shell: Root on Linux from a USB Plug-In",
     "published": "2026-11-30T21:26:04+00:00",
     "summary": "Article URL: https://usb2shell.com/ Comments URL: https://news.ycombinator.com/item?id=50706614 Points: 151 # Comments: 57"
    },
    {
     "ref": "hn_frontpage#4",
     "title": "Behringer shuts down its German development center after 37 Years",
     "published": "2026-11-30T20:35:08+00:00",
     "summary": "Article URL: https://synthanatomy.com/2026/11/behringer-shuts-down-its-german-development-center-after-37-years.html Comments URL: https://news.ycombinator.com/item?id=50705876 Points: 226 # Comments: 143"
    },
    {
     "ref": "hn_frontpage#5",
     "title": "CrowdGPT – A Collaboratively Trained AI",
     "published": "2026-11-30T19:48:01+00:00",
     "summary": "Article URL: https://www.crowdgpt.net/ Comments URL: https://news.ycombinator.com/item?id=50705136 Points: 342 # Comments: 130"
    },
    {
     "ref": "hn_frontpage#6",
     "title": "People must remain in control of the future",
     "published": "2026-11-30T18:49:06+00:00",
     "summary": "Article URL: https://openai.com/index/people-must-remain-in-control-of-the-future/ Comments URL: https://news.ycombinator.com/item?id=50704063 Points: 169 # Comments: 264"
    },
    {
     "ref": "hn_frontpage#7",
     "title": "A 5090 has more transistors than existed on the planet in 1972",
     "published": "2026-11-30T18:28:15+00:00",
     "summary": "Article URL: https://piyh.github.io/transistor-history-vs-flagship-devices/ Comments URL: https://news.ycombinator.com/item?id=50703799 Points: 341 # Comments: 147"
    },
    {
     "ref": "hn_frontpage#8",
     "title": "A Visual Guide to Agent Harnesses",
     "published": "2026-11-30T16:45:17+00:00",
     "summary": "Article URL: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses Comments URL: https://news.ycombinator.com/item?id=50702171 Points: 200 # Comments: 32"
    },
    {
     "ref": "hn_frontpage#9",
     "title": "Cryptanalytic result from Anthropic: paper title leaked",
     "published": "2026-11-30T15:41:36+00:00",
     "summary": "See also https://www.theguardian.com/technology/2026/nov/30/anthropic... https://scottaaronson.blog/?p=10405 Comments URL: https://news.ycombinator.com/item?id=50701252 Points: 534 # Comments: 720"
    },
    {
     "ref": "hn_frontpage#10",
     "title": "We Must Pace the Frontier, Part 2",
     "published": "2026-11-30T13:35:52+00:00",
     "summary": "https://www.cnn.com/2026/11/30/tech/anthropic-pause-ai-model... Comments URL: https://news.ycombinator.com/item?id=50699609 Points: 397 # Comments: 828"
    },
    {
     "ref": "hn_frontpage#11",
     "title": "Uncovering Hidden TCP Throttling in the Linux Kernel",
     "published": "2026-11-30T13:15:32+00:00",
     "summary": "Article URL: https://www.cdn77.com/blog/debugging-nginx-linux-contribution Comments URL: https://news.ycombinator.com/item?id=50699391 Points: 331 # Comments: 37"
    },
    {
     "ref": "hn_frontpage#12",
     "title": "I built an LLM where Gemini 4 wrote the initial weights as code",
     "published": "2026-11-30T13:00:19+00:00",
     "summary": "Article URL: https://weights-as-code.pages.dev/ Comments URL: https://news.ycombinator.com/item?id=50699217 Points: 490 # Comments: 164"
    },
    {
     "ref": "hn_frontpage#13",
     "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
     "published": "2026-11-30T12:24:47+00:00",
     "summary": "Article URL: https://github.com/QuixiAI/nvdriver Comments URL: https://news.ycombinator.com/item?id=50698903 Points: 825 # Comments: 415"
    },
    {
     "ref": "hn_frontpage#14",
     "title": "Roc version 0.1.0, eight years in the making",
     "published": "2026-11-30T12:15:41+00:00",
     "summary": "Article URL: https://rtfeldman.com/roc-0.1.0 Comments URL: https://news.ycombinator.com/item?id=50698834 Points: 449 # Comments: 119"
    }
   ]
  },
  {
   "outlet": "IEEE Spectrum",
   "lang": "en",
   "items": [
    {
     "ref": "ieee_spectrum#0",
     "title": "Our 10 Favorite DIY Hands On Projects, 2026 Edition",
     "published": "2026-11-29T14:00:01+00:00",
     "summary": "It’s time to give you all another peek behind the curtain here at IEEE Spectrum . Back in 2022, I published a roundup of the most popular Hands On projects from the previous five years. This was pretty easy to do: I reached into the bowels of our web analytics software and pulled out the top 25 percent of our most-read articles. The big winners were radio, retrocomputing, and hi-fi audio projects."
    },
    {
     "ref": "ieee_spectrum#1",
     "title": "Poetry for Engineers: Prompt Engineering for Odysseus",
     "published": "2026-11-28T14:00:01+00:00",
     "summary": "I. Odysseus asks the oracle: Shortest route to Ithaca? Avoid Cyclops. Avoid Sirens. Prefer ferries with Wi-Fi. The oracle thinks for three seconds: Recalculating... Thinking... Would you like a more scenic route? II. Odysseus tries again: Tell me what lies beyond the known world. The oracle offers twelve sources, three maps, two warnings, and one confident island that has never existed. Odysseus m"
    },
    {
     "ref": "ieee_spectrum#2",
     "title": "This ER Doctor Became a Hospital’s First Clinical AI Engineer",
     "published": "2026-11-27T14:00:01+00:00",
     "summary": "When Boston Children’s Hospital posted a job listing for a prompt engineer in 2023, Dinesh Rai decided to apply. He didn’t expect to get the job. At the time, prompt engineering was being touted as one of the hot new jobs created by generative AI. Companies wanted people who knew how to coax the best answers from large language models (LLMs) by carefully wording instructions, supplying examples, a"
    },
    {
     "ref": "ieee_spectrum#3",
     "title": "How Engineers Designed a Mission to One of Jupiter’s Icy Moons",
     "published": "2026-11-26T14:00:02+00:00",
     "summary": "On 3 December 2026, a 30.5-meter-wide space probe will slingshot past Earth, picking up the speed it needs to reach Jupiter in 2030. The Europa Clipper is designed to investigate Jupiter’s enigmatic moon Europa and look for places that could support life in the ocean beneath the moon’s thick shell of ice. Tim Larson is the project manager for the mission at the Jet Propulsion Laboratory, and he sp"
    },
    {
     "ref": "ieee_spectrum#4",
     "title": "Mitsubishi Electric Research Lab CEO on How He Reached the C-Suite",
     "published": "2026-11-24T19:00:01+00:00",
     "summary": "The trajectory from researcher to top executive at a leading R&D organization doesn’t happen overnight. It took Anthony Vetro nearly 30 years to climb the corporate ladder at Mitsubishi Electric Research Laboratories , in Cambridge, Mass. He joined MERL in 1996, right out of college, and he has worked there ever since. Vetro probably is best known for his research in multimedia signal processing, "
    }
   ]
  },
  {
   "outlet": "MIT Technology Review",
   "lang": "en",
   "items": [
    {
     "ref": "mit_tech_review#0",
     "title": "AI has helped crack the No. 1 problem in math. What now?",
     "published": "2026-11-30T18:19:07+00:00",
     "summary": "This story originally appeared in The Algorithm, our weekly newsletter on AI. To get stories like this in your inbox first, sign up here. At a conference in the UK’s Houses of Parliament last week, Timothy Gowers, a mathematician at the University of Cambridge who won the Fields Medal (the most prestigious prize in math) in…"
    },
    {
     "ref": "mit_tech_review#1",
     "title": "Here’s what you need to know about AI’s potential threat to encryption",
     "published": "2026-11-30T16:40:30+00:00",
     "summary": "MIT Technology Review Explains: Let our writers untangle the complex, messy world of science and technology to help you understand what’s coming next. You can read more from the series here. A frontier lab is rumored to be sitting on a mathematical breakthrough that makes factoring large numbers far easier than previously thought. If true, this could have…"
    },
    {
     "ref": "mit_tech_review#2",
     "title": "The Download: AI’s prediction revolution and Starlink’s Iran controversy",
     "published": "2026-11-30T13:10:00+00:00",
     "summary": "This is today’s edition of The Download, our weekday newsletter that provides a daily dose of what’s going on in the world of technology. AI learns from us. How can we learn from AI? In this excerpt from their new book, The Prediction Revolution: AI and the Future of Science, out December 3, AI reporter…"
    },
    {
     "ref": "mit_tech_review#3",
     "title": "Greater Zurich: A frontier lab for physical AI",
     "published": "2026-11-30T13:00:00+00:00",
     "summary": "Zurich-based startup Enact Intelligence recently closed a $30 million pre-seed round backed by AI pioneer Yann LeCun, Mistral CEO Arthur Mensch, and Hugging Face co-founder Thomas Wolf. Their bet is giving robots a sense of touch. A robot can recognize a drinking glass in a split second, but knowing how to grip it firmly without…"
    },
    {
     "ref": "mit_tech_review#4",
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
     "title": "Week Progress",
     "published": "2026-11-30T19:57:27+00:00",
     "summary": "Tool: Week Progress Another extremely specific tool: my Anthropic subscription limits reset every Wednesday at 11am, but Claude Code reports quotas in terms of percentages. I'm currently 72% of the way through my allowance and it's Monday at 2:30pm - so I built this tool to visualize my progress through the week as a percentage that I can compare with my Anthropic allowance. Tags: anthropic , tool"
    },
    {
     "ref": "simon_willison#1",
     "title": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison",
     "published": "2026-11-29T23:58:09+00:00",
     "summary": "Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison I made my second appearance on Lenny Rachitsky's podcast this morning (recorded on the 16th of November), a follow-up to our conversation back in April . We talked about what has changed in software engineering over the past twelve months thanks to widespread adoption of coding agents. At one point Lenny asked me if I think we w"
    },
    {
     "ref": "simon_willison#2",
     "title": "sqlite-utils 4.2.2",
     "published": "2026-11-29T22:28:22+00:00",
     "summary": "Release: sqlite-utils 4.2.2 A pretty sizable bugfix release for sqlite-utils , featuring contributions from Sanidhya Saluja, Caldera, Ilya Khalafi, Syed Ahnaf Raza, Pengyi Peng, Agustin Saiz, Yewan Moon, Zihan Dai, Tanbir Hossain Ramim, Peter Olkhovets, and LucioLiu. Tags: sqlite-utils , sqlite"
    },
    {
     "ref": "simon_willison#3",
     "title": "Code-driven AI illustrations are more useful than images from dedicated image models",
     "published": "2026-11-28T17:45:40+00:00",
     "summary": "An interesting trend in frontier LLMs released in the second half of 2026 is that they tend to be much better at visual reasoning and creative \"design\" than their predecessors. If you ask these text-output models to create a 2D image (or a 3D model, as discussed here previously ), you're very likely to get a useful result, and you may even get one that's aesthetically impressive. Most importantly,"
    },
    {
     "ref": "simon_willison#4",
     "title": "datasette-charts-pie 0.1a0",
     "published": "2026-11-28T06:28:23+00:00",
     "summary": "Release: datasette-charts-pie 0.1a0 I don't like pie charts or donut charts, so I left them out of datasette-charts - but then I needed to build a plugin to exercise the ability to add new chart types... and here we are! Here are live demos (in Datasette Lite) of Pie , Donut , Sunburst , Rose . Tags: datasette-charts , datasette , visualization"
    }
   ]
  },
  {
   "outlet": "The Verge",
   "lang": "en",
   "items": [
    {
     "ref": "the_verge#0",
     "title": "The best last-minute deals to grab before Cyber Monday ends",
     "published": "2026-12-01T03:30:28+00:00",
     "summary": "Cyber Monday is drawing to a close, capping off the weekend full of holiday deals and discounts with one final round of offers. Only a few of the best deals have expired in the last few days; however, as the hours drag on and we approach midnight, more items — including AirPods Pro 3 and […]"
    },
    {
     "ref": "the_verge#1",
     "title": "Bose’s latest QuietComfort Headphones are still nearly half off for Cyber Monday",
     "published": "2026-12-01T03:12:56+00:00",
     "summary": "Cyber Monday is almost over, but there’s still time to save on an excellent set of headphones. The Bose QC Headphones Gen 2 are on sale in select colors at multiple retailers and directly from Bose, which offers several exclusive shades. Specifically, the mint (Amazon, Best Buy), green (Amazon, Best Buy), and brown (Amazon, Best […]"
    },
    {
     "ref": "the_verge#2",
     "title": "These are the Switch 2 deals we’d pick up before Cyber Monday closes out",
     "published": "2026-12-01T02:46:53+00:00",
     "summary": "Cyber Monday is in its final hours, but you still have time to save on a selection of great gaming gear, especially if you’re a Nintendo fan. Right now, for example, you can pick up a Switch 2 with a copy of Mario Kart World for $50 off, which is a rare discount and a […]"
    },
    {
     "ref": "the_verge#3",
     "title": "Many of our favorite holiday gifts are heavily discounted for Cyber Monday",
     "published": "2026-12-01T01:00:00+00:00",
     "summary": "Cyber Monday can be a great time to get some holiday shopping done, but sifting through thousands upon thousands of discounts can take a while. Luckily for you, we’ve revisited our past holiday gift guides and rounded up the best discounts on the litany of presents we’ve recommended over the past several years. Our picks […]"
    },
    {
     "ref": "the_verge#4",
     "title": "The SE 3 is the Apple Watch most people should buy on Cyber Monday",
     "published": "2026-12-01T00:44:30+00:00",
     "summary": "Thanks to an ongoing Black Friday / Cyber Monday promotion, the Apple Watch SE 3 is on sale in the 40mm / GPS configuration at Amazon and Target starting around $179 ($70 off), $20 less than its previous low. The 44mm variant, meanwhile, is on sale at Amazon and Target starting at around $209 (also […]"
    },
    {
     "ref": "the_verge#5",
     "title": "The 72 best last-minute Cyber Monday deals still available for $100 or less",
     "published": "2026-12-01T00:24:30+00:00",
     "summary": "Between holiday travel, gifts, and the rising cost of almost everything, expenses can quickly add up this time of year. Thankfully, you don’t have to dip too far into your savings to take advantage of some of the best Cyber Monday deals we’ve seen… as long as you act fast. Below, we’ve rounded up a […]"
    },
    {
     "ref": "the_verge#6",
     "title": "8BitDo’s Ultimate 2 is a Verge-favorite controller that’s rarely under $50 dollars",
     "published": "2026-12-01T00:00:00+00:00",
     "summary": "Looking for a compact, capable gaming controller at an excellent price? The 8BitDo Ultimate 2 Bluetooth is currently on sale for between $45 and $48 at Amazon, depending on color, and $52.49 at Best Buy, a nice discount from its usual price of $69.99. With TMR joysticks, adjustable trigger pull distances, and customizable back buttons, […]"
    },
    {
     "ref": "the_verge#7",
     "title": "I love this gaming ‘laptop,’ and now that it’s $500 off for Cyber Monday, you can too",
     "published": "2026-11-30T23:10:39+00:00",
     "summary": "I have an unhealthy love for the Asus ROG Flow Z13. I was so intrigued by the chunky “Surface Pro for gamers” tablet / laptop hybrid when I reviewed it that it’s lived rent-free in my head ever since. It’s a pricey Windows tablet built for gaming, and it uses a specialized AMD APU with […]"
    },
    {
     "ref": "the_verge#8",
     "title": "Anthropic says its AI hasn’t broken current encryption standards",
     "published": "2026-11-30T23:06:28+00:00",
     "summary": "Early Sunday morning (or late Saturday night), Anthropic software engineer Steve Weis posted a cryptic message on X: \"Cryptography Incident Review Group,\" followed by a link to a bare-bones website. The site listed \"a group of cryptographers\" from institutions like Stanford, MIT, and IBM Research, whose goal was dealing with advances in the field, including […]"
    },
    {
     "ref": "the_verge#9",
     "title": "Ugreen’s 240W USB-C cable with a built-in screen is a Cyber Monday bargain at $16",
     "published": "2026-11-30T21:30:00+00:00",
     "summary": "If you search for “USB-C cables with display” on Amazon, you’ll get countless results of varying quality. The thing is, these cables rule, and everyone should have at least one to make sure they’re getting the advertised charging speeds. So, if you’re shopping for one, I’ll make it easy: get Ugreen’s speedy 240W USB-C cable, […]"
    }
   ]
  }
 ]
}
</input>