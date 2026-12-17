Write the Ideas section: one essay or long read, summarized.

Step 1: pick the essay.
- Choose the ONE candidate that best rewards this reader's time: substantive, idea-dense, and not news.
- It must be a written piece. Skip link roundups, videos, podcasts and short blog notes.
- Only candidates with a full_text_file can be summarized properly. Prefer those.
- Today's rotation theme is a thought-provoking op-ed or essay. Prefer it if there is a strong candidate, but quality wins.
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
     "title": "Plato’s ship of state",
     "published": "2026-12-16T11:01:00+00:00",
     "summary": "For Plato, the state was a ship ruled by the power of persuasion rather than the art of navigation – sound familiar? - by Aeon Video Watch on Aeon",
     "full_text_file": "essays/aeon_0.txt"
    },
    {
     "ref": "aeon#1",
     "title": "Structural limits",
     "published": "2026-12-15T11:00:00+00:00",
     "summary": "AlphaFold is AI’s greatest gift to science. But predicting a protein’s shape is not the same as understanding why it folds - by Gregor Greslehner Read on Aeon"
    },
    {
     "ref": "aeon#2",
     "title": "Do forests feel?",
     "published": "2026-12-14T11:01:00+00:00",
     "summary": "From family networks to the wisdom of age, the study of plant intelligence is now testing the limits of Western science - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#3",
     "title": "Liberal absolutism",
     "published": "2026-12-14T11:00:00+00:00",
     "summary": "The great and misunderstood Louis Hartz warned that American liberalism, held as a national faith, leaves no room for dissent - by Harvey Neptune Read on Aeon"
    },
    {
     "ref": "aeon#4",
     "title": "The vindication of Ernst Mach?",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "Is physics meant to describe reality – or only what we observe? His explosive quarrel with Max Planck may finally be settled - by Katharine Mullen Read on Aeon"
    },
    {
     "ref": "aeon#5",
     "title": "Ani",
     "published": "2026-12-10T11:01:00+00:00",
     "summary": "To help the dead in their journey to reincarnation, these Tibetan nuns work, pray, and keep a light burning day and night - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#6",
     "title": "Our vital systems",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "The world runs on ecosystems. But most nations cannot say which they have, where they are, or whether they’re failing - by Nathalie Pettorelli Read on Aeon"
    },
    {
     "ref": "aeon#7",
     "title": "The mystery of ‘Green Arabia’",
     "published": "2026-12-09T11:01:00+00:00",
     "summary": "This ‘Empty Quarter’ of the world is teaching us that ancient humans were looking for more than just the right climate - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#8",
     "title": "The whole of capitalism",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "The economic order that made the modern world is as much Asian as European. Only its full history can explain the present - by Sven Beckert Read on Aeon"
    },
    {
     "ref": "aeon#9",
     "title": "The roots weaver",
     "published": "2026-12-07T11:01:00+00:00",
     "summary": "Ordinary blades of grass are transformed into works of art in the patient and skilled hands of this Indigenous artist - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#10",
     "title": "Permission to belong",
     "published": "2026-12-07T11:00:00+00:00",
     "summary": "From Mullaitivu to Vancouver Island, refugees are welcomed by people and detained by states. Who should get to decide? - by Ambihai Akilan Read on Aeon"
    },
    {
     "ref": "aeon#11",
     "title": "When I vanished",
     "published": "2026-12-04T11:00:00+00:00",
     "summary": "A seizure dissolved my sense of self, yet awareness remained. Years later, a philosopher helped me understand what I had glimpsed - by Webb Wright Read on Aeon"
    },
    {
     "ref": "aeon#12",
     "title": "A people’s history of cement",
     "published": "2026-12-03T11:01:00+00:00",
     "summary": "Magic dust? Cement bones? Archive footage mixes with local legend in this history of the cement boomtown of Davenport, CA - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#13",
     "title": "Should women be kings?",
     "published": "2026-12-03T11:00:00+00:00",
     "summary": "The throne was built for men who rule by force. But women have led differently – and now we need them to meet today’s crises - by Zachary H Garfield Read on Aeon"
    }
   ]
  },
  {
   "outlet": "LessWrong — Curated",
   "lang": "en",
   "items": [
    {
     "ref": "lesswrong_curated#0",
     "title": "Probably Set Up Security Keys",
     "published": "2026-12-17T06:19:48+00:00",
     "summary": "A lot of people are recommending setting up \"security keys\", which are small electronic devices that act like keys to protect your accounts. I've also recommended this , and as AI continues to make it easier to hack software I think it's increasingly important. A security key (or \"Yubikey\", \"Fido2 key\", \"U2F\", etc) plugs into your computer or you tap it on your phone. When you log in you enter you"
    },
    {
     "ref": "lesswrong_curated#1",
     "title": "Distributed AI training is less scary than I thought",
     "published": "2026-12-10T22:22:28+00:00",
     "summary": "Existing power-grid infrastructure can tell us what we need to know Right now, almost all AI training takes place in enormous datacenters; tracking it all down is an important component of 'verification', the nascent technology that would let us reliably make agreements about how AI is used, so we could pace the frontier, or even pause it . Each server rack keeps part of the model in memory [1] , "
    },
    {
     "ref": "lesswrong_curated#2",
     "title": "The Seven Virtues of Informing",
     "published": "2026-12-07T21:00:03+00:00",
     "summary": "As an individual, your strength as a rationalist is your ability to be more confused by fiction than reality . In a group, a strong rationalist is someone for whom the truth flows through them freely, but falsehood encounters friction. Does the information you emit reliably come out cleaner and more accurate than when it came to you? Do you direct it to the people who need it most? How easily can "
    }
   ]
  },
  {
   "outlet": "Marginal Revolution",
   "lang": "en",
   "items": [
    {
     "ref": "marginal_revolution#0",
     "title": "That was then, this is now (Cuba fact of the day)",
     "published": "2026-12-17T07:53:16+00:00",
     "summary": "…the Trump administration has made the Cuban government and its people highly dependent on the United States for everything from food to fuel. It has done so by turning the 64-year-old U.S. trade embargo against Cuba on its head. Instead of banning most American commerce with Cuba, President Trump has made the United States its […] The post That was then, this is now (Cuba fact of the day) appeare"
    },
    {
     "ref": "marginal_revolution#1",
     "title": "My excellent Conversation with Walter Isaacson",
     "published": "2026-12-17T05:26:28+00:00",
     "summary": "Here is the audio, video, and transcript. Here is part of the episode description: Tyler and Walter discuss who he’d trust to write his biography, if his new company Boswell & Co’s use of AI to gather research for people’s memoirs means robots will eventually out-write us too, why American elites have traded wisdom for […] The post My excellent Conversation with Walter Isaacson appeared first on M",
     "full_text_file": "essays/marginal_revolution_1.txt"
    },
    {
     "ref": "marginal_revolution#2",
     "title": "AI in science: early insights",
     "published": "2026-12-16T19:58:32+00:00",
     "summary": "Scientific progress is a key driver of economic growth and prosperity. There is great excitement- but also concerns- about how science could be transformed by AI, but, so far, limited data. We seek to address this with insights from four large data sources: about 1 million scientific interactions from Gemini (Gemini App, Google AI Mode […] The post AI in science: early insights appeared first on M",
     "full_text_file": "essays/marginal_revolution_2.txt"
    },
    {
     "ref": "marginal_revolution#3",
     "title": "Wednesday assorted links",
     "published": "2026-12-16T16:50:42+00:00",
     "summary": "1. Has Tom Whitwell become less interesting? 2. Greatest classical music written during WWII? I’ll say Ludus Tonalis, or Prokofiev sonata #7. For popular music maybe it is Kern-Hammerstein “All the Things You Are,” from October 1939? 3. Which universities are now receiving more federal funding? (NYT) 4. The dominant research fields in economics are […] The post Wednesday assorted links appeared fi"
    },
    {
     "ref": "marginal_revolution#4",
     "title": "*Google on the Brink*",
     "published": "2026-12-16T08:13:55+00:00",
     "summary": "The authors are David A. Vise and Mark Malseed, and the subtitle is Turmoil and Triumph on the Road to Superintelligence. This is a very good book. Like the Kevin Roose volume, it is a serious history, not just something packaged to take advantage of the growing interest in AI. Excerpt: Itt was a bitter […] The post *Google on the Brink* appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#5",
     "title": "Where do the very talented women end up?",
     "published": "2026-12-16T05:43:30+00:00",
     "summary": "The data-driven results of this paper are consistent with my intuitions: Canonical models of gender misallocation predict women will be positively selected in occupations where barriers are high but negatively selected where barriers are low. Instead, Norwegian and Swedish data on cognitive ability, measured from male relatives’ military conscription tests, show that women in 1970 […] The post Whe",
     "full_text_file": "essays/marginal_revolution_5.txt"
    },
    {
     "ref": "marginal_revolution#6",
     "title": "Why Chicago was beautiful? (from my email)",
     "published": "2026-12-15T19:59:46+00:00",
     "summary": "In 1894, the builders of the Chicago Stock Exchange spent as much on ornamental iron as they did on plumbing, gas, and sewers combined. From Adler & Sullivan’s original construction cost breakdown: Construction category Approximate original cost Structural iron $134,050 Ornamental iron $70,000 Plumbing, gas and sewers $70,000 Entire building $1,131,555 From 6.3 Astra…responding to pics […] The pos"
    },
    {
     "ref": "marginal_revolution#7",
     "title": "Tuesday assorted links",
     "published": "2026-12-15T17:30:03+00:00",
     "summary": "1. AI agent gets an online college degree (NYT). 2. Indonesia uh oh. 3. “The charter cities moment is here.” 4. “Mental health crises reduce employment by 13 percent and earnings by 22 percent over the following four years, with little recovery thereafter.” (Sweden) 5. Non-fiction recommended on MR over the years. 6. Is insurance […] The post Tuesday assorted links appeared first on Marginal REVOL"
    },
    {
     "ref": "marginal_revolution#8",
     "title": "My 2027 AI Prediction: Old Drugs, New Breakthrough Treatments",
     "published": "2026-12-15T12:13:27+00:00",
     "summary": "My prediction for 2027: AI will discover an important new treatment, probably for cancer. The treatment won’t be a new drug but a new use for an old drug or combination of drugs. When thinking about AI and new treatments, most people think about an AI-designed new molecule. That won’t happen in 2027. Even some […] The post My 2027 AI Prediction: Old Drugs, New Breakthrough Treatments appeared firs"
    },
    {
     "ref": "marginal_revolution#9",
     "title": "Los Angeles in the late 1980s",
     "published": "2026-12-15T07:36:31+00:00",
     "summary": "This was one of the most extraordinary times for any American city. Hollywood was on an incredible run from the 1970s through 1999. Economically speaking, television had not collapsed. It was the peak of the Showtime Lakers, and you could go see them at affordable rates by buying Clippers tickets. Nothing had burnt down yet, […] The post Los Angeles in the late 1980s appeared first on Marginal REV"
    },
    {
     "ref": "marginal_revolution#10",
     "title": "How does time allocation change during Xmas season?",
     "published": "2026-12-15T05:51:29+00:00",
     "summary": "We examine time use around Christmas using data from Poland (2003, 2023) and the U.S. (2003-07, 2021-25), the only countries whose data make this research possible. In both professedly religious countries little time was spent recently in religious activities during Christmas Week, 16 minutes/day in Poland, 8 in the U.S. This has not changed relative […] The post How does time allocation change du"
    },
    {
     "ref": "marginal_revolution#11",
     "title": "Is there a serious cost-benefit study of recent sports gambling?",
     "published": "2026-12-15T01:37:56+00:00",
     "summary": "Basically not. Here is GPT, you can try the same prompt on Claude. Worth doing, no? There should be much higher returns in the economics profession for doing this work, as it is obviously an issue of importance today. The post Is there a serious cost-benefit study of recent sports gambling? appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#12",
     "title": "Incentives matter",
     "published": "2026-12-14T19:25:57+00:00",
     "summary": "People think of cattle rustling as a relic of the Wild West. With the U.S. herd down to 86.2 million head, the fewest since 1951, and beef prices at a record, it’s flourishing. Ground beef hit $6.92 a pound in August, making a pasture full of bred cows a pasture full of money. Last year […] The post Incentives matter appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#13",
     "title": "Monday assorted links",
     "published": "2026-12-14T16:27:49+00:00",
     "summary": "1. “I used to eat receipt paper as a kid.” 2. “What if an AI or robotic system could autonomously manage the entire process of assisted dying—from assessing informed consent to administering the lethal procedure—without direct physician supervision?” 3. Henry Oliver book recommendations. 4. What happened to Northern Virginia’s labor market after the 2025 federal job […] The post Monday assorted li"
    },
    {
     "ref": "marginal_revolution#14",
     "title": "How AI can revolutionize historical research",
     "published": "2026-12-14T08:26:09+00:00",
     "summary": "Now we can! AI gives us unprecedented powers: a single researcher can read across millions of words in Classical Chinese, Arabic and Sanskrit, tracking change over time. The raw material is already online: heroic epigraphers and philologists have spent decades digitizing papyri, letters, court records, plays and poems. To me, this constitutes a major advance […] The post How AI can revolutionize h"
    }
   ]
  },
  {
   "outlet": "Psyche",
   "lang": "en",
   "items": [
    {
     "ref": "psyche#0",
     "title": "How to become dirtbag rich",
     "published": "2026-12-16T11:00:00+00:00",
     "summary": "Want to wake up excited for what you get to do, rather than have to do? You can, by pursuing a different kind of wealth - by Blake Boles Read on Psyche",
     "full_text_file": "essays/psyche_0.txt"
    },
    {
     "ref": "psyche#1",
     "title": "Why catharsis isn’t the answer to anger",
     "published": "2026-12-16T11:00:00+00:00",
     "summary": "Venting or lashing out when you’re riled up feels like it should help, yet the research points to a better approach - by Amy Arthur Read on Psyche",
     "full_text_file": "essays/psyche_1.txt"
    },
    {
     "ref": "psyche#2",
     "title": "I think about birds",
     "published": "2026-12-15T11:01:00+00:00",
     "summary": "A filmmaker falls down YouTube rabbit holes of toxic dating coaches, courting birds and her own fear of dying alone - Directed by Johanna Gustin Watch on Psyche"
    },
    {
     "ref": "psyche#3",
     "title": "Horseback spirituality",
     "published": "2026-12-15T11:00:00+00:00",
     "summary": "What Jazz, my sweet English cob, taught me about the joy of devotion - by Mariam Ansar Read on Psyche"
    },
    {
     "ref": "psyche#4",
     "title": "Are bedtime sounds actually helpful for getting to sleep?",
     "published": "2026-12-14T11:00:00+00:00",
     "summary": "From white-noise machines to a sonic ‘pacemaker’, scientists are putting sounds to the test as sleep aids - by Sophia La Banca Read on Psyche"
    },
    {
     "ref": "psyche#5",
     "title": "Matrescence",
     "published": "2026-12-11T11:01:00+00:00",
     "summary": "A meditation on ‘matrescence’, the profound biological, psychological and social transformations of motherhood - Directed by Elizabeth Laferrière Watch on Psyche"
    },
    {
     "ref": "psyche#6",
     "title": "The ride of his life",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "The big wave surfer Andrew Cotton says you get one good ride and then it’s gone. You come up to the surface, catch your breath, and paddle back out - by M M Owen Read on Psyche"
    },
    {
     "ref": "psyche#7",
     "title": "How to find your way through a cancer diagnosis",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "Amid the shock and uncertainty, there are ways you can steady yourself and support those close to you - by Jane Clark Read on Psyche"
    },
    {
     "ref": "psyche#8",
     "title": "Karl Ove Knausgård: writing for myself",
     "published": "2026-12-09T11:01:00+00:00",
     "summary": "‘The rule is go where it burns’: how Karl Ove Knausgård mined his vulnerabilities to write, and how it set him free - Video by BBC Global Watch on Psyche"
    },
    {
     "ref": "psyche#9",
     "title": "What an ancient Chinese parable tells us about caring well",
     "published": "2026-12-09T11:00:00+00:00",
     "summary": "From infants to animals, many of those we care for can’t tell us what they need. So we need a ‘know-how of not-knowing’ - by Lucas Tse Read on Psyche"
    },
    {
     "ref": "psyche#10",
     "title": "Someone else’s war",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "Like many young Nepalis, I went abroad for work. Mine happened to be Russia’s war - by Sunita Neupane Read on Psyche"
    },
    {
     "ref": "psyche#11",
     "title": "Your daydreams are stranger than you think",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "Research on mind wandering challenges the ideas of Descartes and others about what makes dreams different from waking life - by Jennifer M Windt & Manuela Kirberg Read on Psyche"
    },
    {
     "ref": "psyche#12",
     "title": "The neuroscience of how gaslighting makes you doubt your own mind",
     "published": "2026-12-07T11:00:00+00:00",
     "summary": "Freudian theories are rich but unscientific. A new explanation hints at a way for victims to recover their sense of reality - by Willis Klein Read on Psyche"
    },
    {
     "ref": "psyche#13",
     "title": "How the ‘surreal’ was drained of its radical potential",
     "published": "2026-12-04T11:00:00+00:00",
     "summary": "A century after Surrealism’s revolutionary origins, the word has come to mean nearly the opposite of what it used to - by Brittany Rosemary Jones Read on Psyche"
    },
    {
     "ref": "psyche#14",
     "title": "Anatomy of a fall",
     "published": "2026-12-03T11:00:00+00:00",
     "summary": "My ageing father loved to quote Rilke: ‘You must change your life.’ He resisted accepting that himself - by Vicky Grut Read on Psyche"
    }
   ]
  },
  {
   "outlet": "Quanta Magazine",
   "lang": "en",
   "items": [
    {
     "ref": "quanta#0",
     "title": "These Asteroids Are Spinning So Fast, They Should Self-Destruct. Why Don’t They?",
     "published": "2026-12-16T14:55:43+00:00",
     "summary": "Newly discovered ‘superfast rotators’ are challenging what scientists assumed about the makeup of asteroids. The post These Asteroids Are Spinning So Fast, They Should Self-Destruct. Why Don’t They? first appeared on Quanta Magazine",
     "full_text_file": "essays/quanta_0.txt"
    },
    {
     "ref": "quanta#1",
     "title": "A Protein-Folding Expert Would Like a Word With Mathematicians",
     "published": "2026-12-14T14:50:19+00:00",
     "summary": "Mohammed AlQuraishi lived through the AI apocalypse in structural biology. He shares his thoughts on interpretability, the frontier, and what it means to do science in this new world. The post A Protein-Folding Expert Would Like a Word With Mathematicians first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#2",
     "title": "The AI Avalanche Continues to Sweep Over Math",
     "published": "2026-12-11T16:15:03+00:00",
     "summary": "Since the start of December, AI models have resolved major open questions in analysis, topology, algebraic geometry, and number theory. The post The AI Avalanche Continues to Sweep Over Math first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#3",
     "title": "AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem",
     "published": "2026-12-09T17:05:25+00:00",
     "summary": "A pair of dramatic breakthroughs have revived a dormant area of mathematical physics. Now the researchers scrambling to keep up are reinventing the way they work as they go. The post AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#4",
     "title": "What Can We Learn From the Absurdity of Boltzmann Brains?",
     "published": "2026-12-07T15:30:54+00:00",
     "summary": "Statistical mechanics suggests that we could be disembodied brains at the end of the universe. Avoiding that conclusion can offer a useful theoretical measuring stick. The post What Can We Learn From the Absurdity of Boltzmann Brains? first appeared on Quanta Magazine"
    }
   ]
  }
 ],
 "recently_featured": [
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
  "The DNA Repair Machinery That Secretly Powers Gene Editing",
  "Will AI Growth Reach the Developing World? An Economist Pushes Back on a Pessimistic Model",
  "Two Researchers Found the Only Four Things That Can Break a 'Perfectly Resilient' Network",
  "AI Companions Don't Replace Parents — They Expose Where Parenting Already Failed",
  "If AI Isn't Conscious, Maybe Achilles Wasn't Either",
  "M.C. Escher Never Passed a Math Class. He Still Found Its Deepest Symmetries by Eye.",
  "Twenty years of precision cosmology hint that dark energy isn't constant after all",
  "Grain Didn't Build States — Horses, Boats and Conquest Did, a Historian Argues"
 ]
}
</input>