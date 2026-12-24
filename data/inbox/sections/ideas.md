Write the Ideas section: one essay or long read, summarized.

Step 1: pick the essay.
- Choose the ONE candidate that best rewards this reader's time: substantive, idea-dense, and not news.
- It must be a written piece. Skip link roundups, videos, podcasts and short blog notes.
- Only candidates with a full_text_file can be summarized properly. Prefer those.
- Today's rotation theme is science. Prefer it if there is a strong candidate, but quality wins.
- Avoid anything in recently_featured.

Step 2: read the essay's full_text_file (under essays/) and summarize the author's argument faithfully. It is their argument, not yours.
- headline: the essay's core idea as a headline.
- scroll: the central claim.
- coffee: the argument, and why it's interesting.
- deep: a thorough walk through the argument's structure and key examples, followed by the strongest objection to it.
- Name the outlet and the author (if known) early in coffee and deep.
- Use kind "essay". source_refs is the essay's ref.

This section opens in Hebrew by default, so make the Hebrew version your best writing.

Output: write `drafts/ideas.json` matching `schemas/ideas.schema.json`.

<input>
{
 "candidates": [
  {
   "outlet": "Aeon",
   "lang": "en",
   "items": [
    {
     "ref": "aeon#0",
     "title": "Penny, here",
     "published": "2026-12-23T11:01:00+00:00",
     "summary": "On California’s wild coast, a free-spirited nonagenarian greets old age with Persian poetry and improvised piano - by Aeon Video Watch on Aeon",
     "full_text_file": "essays/aeon_0.txt"
    },
    {
     "ref": "aeon#1",
     "title": "Mapping our dynamic minds",
     "published": "2026-12-22T11:00:00+00:00",
     "summary": "Whole-brain modelling promises a cartography of the turbulent, efficient patterns that make emotion and thought possible - by Morten L Kringelbach & Gustavo Deco Read on Aeon"
    },
    {
     "ref": "aeon#2",
     "title": "Lost and found",
     "published": "2026-12-21T11:01:00+00:00",
     "summary": "Follow the Rohingya refugee who reconnects children and parents torn apart amid the chaos of fleeing violence in Myanmar - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#3",
     "title": "The hominin in the mirror",
     "published": "2026-12-21T11:00:00+00:00",
     "summary": "Our lesser doppelganger, a liminal figure between nature and culture, the Neanderthal has always been ‘good to think with’ - by Peter Sahlins Read on Aeon"
    },
    {
     "ref": "aeon#4",
     "title": "Doulas at the threshold",
     "published": "2026-12-18T11:00:00+00:00",
     "summary": "The war over childbirth pits safety against sovereignty. I’m a doula, and I’ve learned that each side sees only half the risk - by Sunni Hart Read on Aeon"
    },
    {
     "ref": "aeon#5",
     "title": "The search for dark matter",
     "published": "2026-12-17T11:01:00+00:00",
     "summary": "Something is holding galaxies together, and we know an awful lot about it, but we still don’t know what it actually is - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#6",
     "title": "The afterlife of certainty",
     "published": "2026-12-17T11:00:00+00:00",
     "summary": "In 1997, 39 members of Heaven’s Gate killed themselves to board a spacecraft. Two ex-members still believe they made it. Why? - by Henrick Karoliszyn Read on Aeon"
    },
    {
     "ref": "aeon#7",
     "title": "Plato’s ship of state",
     "published": "2026-12-16T11:01:00+00:00",
     "summary": "For Plato, the state was a ship ruled by the power of persuasion rather than the art of navigation – sound familiar? - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#8",
     "title": "Structural limits",
     "published": "2026-12-15T11:00:00+00:00",
     "summary": "AlphaFold is AI’s greatest gift to science. But predicting a protein’s shape is not the same as understanding why it folds - by Gregor Greslehner Read on Aeon"
    },
    {
     "ref": "aeon#9",
     "title": "Do forests feel?",
     "published": "2026-12-14T11:01:00+00:00",
     "summary": "From family networks to the wisdom of age, the study of plant intelligence is now testing the limits of Western science - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#10",
     "title": "Liberal absolutism",
     "published": "2026-12-14T11:00:00+00:00",
     "summary": "The great and misunderstood Louis Hartz warned that American liberalism, held as a national faith, leaves no room for dissent - by Harvey Neptune Read on Aeon"
    },
    {
     "ref": "aeon#11",
     "title": "The vindication of Ernst Mach?",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "Is physics meant to describe reality – or only what we observe? His explosive quarrel with Max Planck may finally be settled - by Katharine Mullen Read on Aeon"
    },
    {
     "ref": "aeon#12",
     "title": "Ani",
     "published": "2026-12-10T11:01:00+00:00",
     "summary": "To help the dead in their journey to reincarnation, these Tibetan nuns work, pray, and keep a light burning day and night - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#13",
     "title": "Our vital systems",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "The world runs on ecosystems. But most nations cannot say which they have, where they are, or whether they’re failing - by Nathalie Pettorelli Read on Aeon"
    }
   ]
  },
  {
   "outlet": "LessWrong — Curated",
   "lang": "en",
   "items": [
    {
     "ref": "lesswrong_curated#0",
     "title": "Elasticity of substitution: an extremely underrated concept",
     "published": "2026-12-24T04:31:51+00:00",
     "summary": "I learned about the definition of elasticity of substitution early this year, and it is my favorite concept that almost no-one I talk to knows (except for the many people who have endured me talking about it). The basic idea is: suppose you have an input that could be spent on two different resources, and there’s some function converting those resources into output. For example, maybe you have mon",
     "full_text_file": "essays/lesswrong_curated_0.txt"
    },
    {
     "ref": "lesswrong_curated#1",
     "title": "Are Alibaba's B300s in China?",
     "published": "2026-12-19T19:43:14+00:00",
     "summary": "I was messing around with a bunch of data I had downloaded, when I accidentally noticed something funny: certain Chinese repositories kept referring to a GPU called the “L20D”. Now, an L20 is, nominally, a mild-mannered GPU: similar to the L40 you can get in the US, [1] but with one-third less throughput. Now, you might wonder, in that case, what is an L20D? A more powerful variant of the L20, aki"
    },
    {
     "ref": "lesswrong_curated#2",
     "title": "Probably Set Up Security Keys",
     "published": "2026-12-17T06:19:48+00:00",
     "summary": "A lot of people are recommending setting up \"security keys\", which are small electronic devices that act like keys to protect your accounts. I've also recommended this , and as AI continues to make it easier to hack software I think it's increasingly important. A security key (or \"Yubikey\", \"Fido2 key\", \"U2F\", etc) plugs into your computer or you tap it on your phone. When you log in you enter you"
    },
    {
     "ref": "lesswrong_curated#3",
     "title": "Distributed AI training is less scary than I thought",
     "published": "2026-12-10T22:22:28+00:00",
     "summary": "Existing power-grid infrastructure can tell us what we need to know Right now, almost all AI training takes place in enormous datacenters; tracking it all down is an important component of 'verification', the nascent technology that would let us reliably make agreements about how AI is used, so we could pace the frontier, or even pause it . Each server rack keeps part of the model in memory [1] , "
    }
   ]
  },
  {
   "outlet": "Marginal Revolution",
   "lang": "en",
   "items": [
    {
     "ref": "marginal_revolution#0",
     "title": "Economic Development and the Production of Eminent Individuals",
     "published": "2026-12-24T07:08:45+00:00",
     "summary": "Why do some societies produce far more remembered scientists, writers, entrepreneurs, and leaders than others? We link the cross-verified database of notable people to the Maddison Project Database, building a panel of 77 countries and 594 birth-decade cells holding roughly 730,000 matched individuals. When countries are compared within the same world region and birth cohort, […] The post Economic"
    },
    {
     "ref": "marginal_revolution#1",
     "title": "Conduct in U.S. Labor Markets",
     "published": "2026-12-24T06:00:32+00:00",
     "summary": "This new working paper seems to be one of the more important papers of this year: A consensus has emerged that many labor markets are not perfectly competitive. What assumption replaces perfect competition? We develop a scalable framework for testing which labor market conduct best fits the data. Our approach distinguishes among perfect competition, monopsonistic […] The post Conduct in U.S. Labor",
     "full_text_file": "essays/marginal_revolution_1.txt"
    },
    {
     "ref": "marginal_revolution#2",
     "title": "The market is pricing AI for drug discovery",
     "published": "2026-12-23T19:54:09+00:00",
     "summary": "Life sciences equipment companies added almost $270bn to their valuations in 2026, as investors bet on the makers of genetic sequencers and lab supplies becoming the picks and shovels of an AI drug discovery boom. A basket of 115 global life sciences technology companies added 33 per cent to their market values between the start […] The post The market is pricing AI for drug discovery appeared fir"
    },
    {
     "ref": "marginal_revolution#3",
     "title": "Wednesday assorted links",
     "published": "2026-12-23T16:48:47+00:00",
     "summary": "1. Does using AI in recruitment favor women? 2. Progress with respect to U.S. clinical trials. 3. Tariffs and the missing trade collapse? 4. From Engelsberg Ideas, a very good books of the year set of lists. Truly excellent, I am now subscribed (for free). Here is GPT on them, sounds great! 5. There is […] The post Wednesday assorted links appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#4",
     "title": "Australia fact of the day",
     "published": "2026-12-23T08:02:58+00:00",
     "summary": "Paul Bloxham, chief economist at HSBC in Australia, said successive governments had failed to face up to that challenge. He said Australia’s productivity growth had averaged just 0.3 per cent a year over the past decade, compared with 2 per cent in the US. “It’s a homegrown downturn,” Bloxham said, pointing to the need to […] The post Australia fact of the day appeared first on Marginal REVOLUTION"
    },
    {
     "ref": "marginal_revolution#5",
     "title": "Matt Clifford on where the food is good and why",
     "published": "2026-12-23T05:43:19+00:00",
     "summary": "Borrowing an approach from the economist Joel Waldfogel, I ran this for 87 cuisines, using ~280,000 restaurant listings in 25 countries and adjusting for migration and distance. Then I added three opinion-based measures: YouGov asked 25,000 people in 24 countries whether they liked the cuisines they’d tried. I dropped everyone’s verdict on their own. TasteAtlas […] The post Matt Clifford on where "
    },
    {
     "ref": "marginal_revolution#6",
     "title": "Clint Eastwood, RIP",
     "published": "2026-12-23T02:28:59+00:00",
     "summary": "The post Clint Eastwood, RIP appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#7",
     "title": "A Theory of Complexity Aversion",
     "published": "2026-12-22T19:07:54+00:00",
     "summary": "New work from Xavier Gabaix, one of my favorite economists: This paper proposes a tractable model of “complexity aversion.” The key ingredient is first-order complexity aversion: when people know they are making a mistake because the situation is complex, they experience dread—a utility loss proportional to the expected size of the error in their action. […] The post A Theory of Complexity Aversio"
    },
    {
     "ref": "marginal_revolution#8",
     "title": "Tuesday assorted links",
     "published": "2026-12-22T16:58:35+00:00",
     "summary": "1. AI-driven cost-benefit study of sports gambling. Note it does not consider the enjoyment of gambling. 2. The Zvi, trying to save the argument. 3. Are buttons allowing dogs to talk with their humans? (Does Spinoza need buttons?) Seven-minute video. 4. Some history of LDS assimilation. 5. Updates on Fermi, and simulation. 6. Geneviève Bujold, […] The post Tuesday assorted links appeared first on "
    },
    {
     "ref": "marginal_revolution#9",
     "title": "The Rise of Non-Employment Among Prime-Aged Men",
     "published": "2026-12-22T10:52:02+00:00",
     "summary": "From a recent paper by Brian Curran, Bruce D. Meyer, Derek Wu: The non-employment rate of prime-aged men (ages 25-54) nearly quadrupled from 2.9% in 1965 to 11.1% in 2023. Using more than five decades of survey and Census data, we examine the nature and determinants of this rise and what it implies for welfare. […] The post The Rise of Non-Employment Among Prime-Aged Men appeared first on Marginal"
    },
    {
     "ref": "marginal_revolution#10",
     "title": "*The Race for Rare Earths*",
     "published": "2026-12-22T06:11:18+00:00",
     "summary": "The author is Keith Bradsher (of the NYT) and the subtitle is Why China is Winning the Contest for the World’s Most Critical Resources. This forthcoming book is clearly the best I have seen on its topic, and it also has plenty of (good) economic reasoning. The reader also learns how much of the rare […] The post *The Race for Rare Earths* appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#11",
     "title": "Who Benefits from U.S. Permitting Reform?",
     "published": "2026-12-21T19:50:48+00:00",
     "summary": "The Bipartisan American Affordability and Jobs Act of 2026 (BAAJA) aims to accelerate U.S. energy infrastructure through sweeping reforms to federal permitting. The breadth and complexity of these reforms make their net energy and climate con-sequences difficult to assess. This study estimates BAAJA’s impact across the energy supply chain as revealed by market expectations. Using […] The post Who "
    },
    {
     "ref": "marginal_revolution#12",
     "title": "Monday assorted links",
     "published": "2026-12-21T17:11:59+00:00",
     "summary": "1. Which states have more bowling alleys than bookstores? 2. Hit TV shows written by AI? 3. Arnold Kling on feminization. 4. David Gasca on what it means to write for the AI. 5. Gulliver in the House of Hermes. 6. Update on Atlas. 7. An AI like it is 1999. 8. The new regulations […] The post Monday assorted links appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#13",
     "title": "Germany fact of the day",
     "published": "2026-12-21T09:57:30+00:00",
     "summary": "On Friday, the Bundesrat — Germany’s upper chamber, which represents the country’s 16 federal states and scrutinises legislation — approved the creation of a working group tasked with examining the legal grounds for a ban under the country’s 1949 constitution. Only the country’s constitutional court, based in Karlsruhe, can impose a ban on a party. […] The post Germany fact of the day appeared fir"
    }
   ]
  },
  {
   "outlet": "Psyche",
   "lang": "en",
   "items": [
    {
     "ref": "psyche#0",
     "title": "Understanding seasonal affective disorder",
     "published": "2026-12-23T11:01:00+00:00",
     "summary": "As the days shorten, about one per cent of people fall into depression. A psychologist explains what scientists know so far - Video by TED-Ed Watch on Psyche",
     "full_text_file": "essays/psyche_0.txt"
    },
    {
     "ref": "psyche#1",
     "title": "The last heresy",
     "published": "2026-12-23T11:00:00+00:00",
     "summary": "When my fiancé pulled away from the new puppy, I saw a red flag. But I’m the one with the problem - by Olivia Richter Read on Psyche",
     "full_text_file": "essays/psyche_1.txt"
    },
    {
     "ref": "psyche#2",
     "title": "Grinding is making you worse",
     "published": "2026-12-22T11:01:00+00:00",
     "summary": "We’re told that to achieve greatness, we have to work harder – but research shows that it’s actually ‘no play, no gain’ - Video by Daniel Pink Watch on Psyche"
    },
    {
     "ref": "psyche#3",
     "title": "There is a transformative power in learning how to pause",
     "published": "2026-12-22T11:00:00+00:00",
     "summary": "As a therapist, I’ve seen how taking a moment between impulse and action can change how we relate to each other - by Maya Peretzman Read on Psyche"
    },
    {
     "ref": "psyche#4",
     "title": "Afterimages",
     "published": "2026-12-21T11:00:00+00:00",
     "summary": "Drawing on apartheid-era documentary photography, Lindokuhle Sobekwa turns the camera on his own family and township, showing how South Africa’s history lives on in private lives - by Bongani Kona Read on Psyche"
    },
    {
     "ref": "psyche#5",
     "title": "Still attached",
     "published": "2026-12-21T11:00:00+00:00",
     "summary": "I’d long mistaken volatility for connection. My late husband Ronz showed me a safer way to love - by Deborah Sarvis Read on Psyche"
    },
    {
     "ref": "psyche#6",
     "title": "The happiest people in the world?",
     "published": "2026-12-18T11:01:00+00:00",
     "summary": "The famous ranking rests on a single survey question – ask another one, and a very different country comes out on top - Video by Howtown Watch on Psyche"
    },
    {
     "ref": "psyche#7",
     "title": "Notes on lucidity",
     "published": "2026-12-18T11:00:00+00:00",
     "summary": "After learning to lucid dream, my consciousness stretched into sleep. Less was waiting when I awoke - by Lyndsey Garrett Read on Psyche"
    },
    {
     "ref": "psyche#8",
     "title": "The popular idea of ‘masked’ autism and ADHD doesn’t add up",
     "published": "2026-12-17T11:00:00+00:00",
     "summary": "When almost any behaviour can be read as a hidden symptom, diagnosis loses its meaning and people can get mislabelled - by Ben Lovett Read on Psyche"
    },
    {
     "ref": "psyche#9",
     "title": "Why catharsis isn’t the answer to anger",
     "published": "2026-12-16T11:00:00+00:00",
     "summary": "Venting or lashing out when you’re riled up feels like it should help, yet the research points to a better approach - by Amy Arthur Read on Psyche"
    },
    {
     "ref": "psyche#10",
     "title": "How to become dirtbag rich",
     "published": "2026-12-16T11:00:00+00:00",
     "summary": "Want to wake up excited for what you get to do, rather than have to do? You can, by pursuing a different kind of wealth - by Blake Boles Read on Psyche"
    },
    {
     "ref": "psyche#11",
     "title": "I think about birds",
     "published": "2026-12-15T11:01:00+00:00",
     "summary": "A filmmaker falls down YouTube rabbit holes of toxic dating coaches, courting birds and her own fear of dying alone - Directed by Johanna Gustin Watch on Psyche"
    },
    {
     "ref": "psyche#12",
     "title": "Horseback spirituality",
     "published": "2026-12-15T11:00:00+00:00",
     "summary": "What Jazz, my sweet English cob, taught me about the joy of devotion - by Mariam Ansar Read on Psyche"
    },
    {
     "ref": "psyche#13",
     "title": "Are bedtime sounds actually helpful for getting to sleep?",
     "published": "2026-12-14T11:00:00+00:00",
     "summary": "From white-noise machines to a sonic ‘pacemaker’, scientists are putting sounds to the test as sleep aids - by Sophia La Banca Read on Psyche"
    },
    {
     "ref": "psyche#14",
     "title": "Matrescence",
     "published": "2026-12-11T11:01:00+00:00",
     "summary": "A meditation on ‘matrescence’, the profound biological, psychological and social transformations of motherhood - Directed by Elizabeth Laferrière Watch on Psyche"
    },
    {
     "ref": "psyche#15",
     "title": "The ride of his life",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "The big wave surfer Andrew Cotton says you get one good ride and then it’s gone. You come up to the surface, catch your breath, and paddle back out - by M M Owen Read on Psyche"
    },
    {
     "ref": "psyche#16",
     "title": "How to find your way through a cancer diagnosis",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "Amid the shock and uncertainty, there are ways you can steady yourself and support those close to you - by Jane Clark Read on Psyche"
    }
   ]
  },
  {
   "outlet": "Quanta Magazine",
   "lang": "en",
   "items": [
    {
     "ref": "quanta#0",
     "title": "The Year Mathematics Changed Forever",
     "published": "2026-12-23T15:18:59+00:00",
     "summary": "This year’s video recapping the biggest breakthroughs in mathematics had to race to keep up with a torrent of groundbreaking AI-powered proofs. The post The Year Mathematics Changed Forever first appeared on Quanta Magazine",
     "full_text_file": "essays/quanta_0.txt"
    },
    {
     "ref": "quanta#1",
     "title": "Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling",
     "published": "2026-12-21T16:25:56+00:00",
     "summary": "The result, which deals with a question closely related to the famous “P versus NP” problem, has upended core assumptions about how hard computational problems really are. The post Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#2",
     "title": "Why Does Nature Rhyme?",
     "published": "2026-12-18T14:37:27+00:00",
     "summary": "Equations from disparate parts of physics can closely resemble one another. The reason for this spans coincidence, universal truth, and human nature. The post Why Does Nature Rhyme? first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#3",
     "title": "These Asteroids Are Spinning So Fast, They Should Self-Destruct. Why Don’t They?",
     "published": "2026-12-16T14:55:43+00:00",
     "summary": "Newly discovered ‘superfast rotators’ are challenging what scientists assumed about the makeup of asteroids. The post These Asteroids Are Spinning So Fast, They Should Self-Destruct. Why Don’t They? first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#4",
     "title": "A Protein-Folding Expert Would Like a Word With Mathematicians",
     "published": "2026-12-14T14:50:19+00:00",
     "summary": "Mohammed AlQuraishi lived through the AI apocalypse in structural biology. He shares his thoughts on interpretability, the frontier, and what it means to do science in this new world. The post A Protein-Folding Expert Would Like a Word With Mathematicians first appeared on Quanta Magazine"
    }
   ]
  }
 ],
 "recently_featured": [
  "Whole-Brain Models Want to Map the Mind's Turbulence — Not Just Its Wiring",
  "Neanderthals Are a Mirror, Not a Fossil Record",
  "How Online Sleuths Traced China's Hidden Nvidia Blackwell Chips",
  "Why the same equations keep turning up across unrelated parts of physics",
  "What Two Decades of Lucid Dreaming Taught One Writer About Surrender",
  "When Prophecy Fails, Certainty Doesn't",
  "Blake Boles on why 'dirtbag rich' beats getting rich",
  "AlphaFold Is a Triumph of Prediction, Not a Solution to Protein Folding",
  "America's Liberal Consensus Was Never a Compliment — It Was a Warning",
  "AI Models Are Now Proving Decades-Old Math Conjectures Faster Than Anyone Can Announce Them",
  "Tyler Cowen's Six Kinds of 'AI Disempowerment' — and Why Most Aren't Obviously Bad",
  "The Vindication of Ernst Mach: How Quantum Mechanics Settled a Century-Old Feud",
  "Catching a Secret AI Training Run: Watch the Power Grid, Not the Heat",
  "An Ancient Daoist Parable on the Difference Between Caring and Imposing",
  "An Economist Explains Why No One Should Go to War Over a New Gas Field",
  "The Boltzmann Brain Problem: Why Physics Keeps Predicting You're Not Real",
  "How Snow Flies Survive Freezing: A Genome Built From Borrowed Tricks",
  "How 'Surreal' Lost Its Radical Meaning",
  "A Seizure Taught Him the Self Is a Model, Not a Fact",
  "Two Paths to Power: Why Prestige, Not Dominance, Suits Today's Crises",
  "Mathematicians Prove That Perfect Fairness Can Be Impossible",
  "A Biologist's Case That Bodies and Minds Borrow Their Patterns From a Platonic Realm",
  "The World as Blind Will: Schopenhauer's One Big Idea",
  "India Is Breaking the 'Big and Poor' Rule",
  "Why democracy may have been about guns, not GDP — and what that means once AI can fight wars too",
  "Every theory of the mind skips its energy bill — and that's why some of them can't be true",
  "Pretendianism Isn't a Harmless Lie — It's Organized Theft, an Indigenous Scholar Argues",
  "The Hunt for Dark Matter Goes Ultralight",
  "Can Culture Rewire the Brain Behind Mental Illness?",
  "The DNA Repair Machinery That Secretly Powers Gene Editing"
 ]
}
</input>