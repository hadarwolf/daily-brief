Write the Ideas section: one essay or long read, summarized.

Step 1: pick the essay.
- Choose the ONE candidate that best rewards this reader's time: substantive, idea-dense, and not news.
- It must be a written piece. Skip link roundups, videos, podcasts and short blog notes.
- Only candidates with a full_text_file can be summarized properly. Prefer those.
- Today's rotation theme is philosophy. Prefer it if there is a strong candidate, but quality wins.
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
     "title": "The vindication of Ernst Mach?",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "Is physics meant to describe reality – or only what we observe? His explosive quarrel with Max Planck may finally be settled - by Katharine Mullen Read on Aeon"
    },
    {
     "ref": "aeon#1",
     "title": "Ani",
     "published": "2026-12-10T11:01:00+00:00",
     "summary": "To help the dead in their journey to reincarnation, these Tibetan nuns work, pray, and keep a light burning day and night - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#2",
     "title": "Our vital systems",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "The world runs on ecosystems. But most nations cannot say which they have, where they are, or whether they’re failing - by Nathalie Pettorelli Read on Aeon"
    },
    {
     "ref": "aeon#3",
     "title": "The mystery of ‘Green Arabia’",
     "published": "2026-12-09T11:01:00+00:00",
     "summary": "This ‘Empty Quarter’ of the world is teaching us that ancient humans were looking for more than just the right climate - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#4",
     "title": "The whole of capitalism",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "The economic order that made the modern world is as much Asian as European. Only its full history can explain the present - by Sven Beckert Read on Aeon"
    },
    {
     "ref": "aeon#5",
     "title": "The roots weaver",
     "published": "2026-12-07T11:01:00+00:00",
     "summary": "Ordinary blades of grass are transformed into works of art in the patient and skilled hands of this Indigenous artist - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#6",
     "title": "Permission to belong",
     "published": "2026-12-07T11:00:00+00:00",
     "summary": "From Mullaitivu to Vancouver Island, refugees are welcomed by people and detained by states. Who should get to decide? - by Ambihai Akilan Read on Aeon"
    },
    {
     "ref": "aeon#7",
     "title": "When I vanished",
     "published": "2026-12-04T11:00:00+00:00",
     "summary": "A seizure dissolved my sense of self, yet awareness remained. Years later, a philosopher helped me understand what I had glimpsed - by Webb Wright Read on Aeon"
    },
    {
     "ref": "aeon#8",
     "title": "A people’s history of cement",
     "published": "2026-12-03T11:01:00+00:00",
     "summary": "Magic dust? Cement bones? Archive footage mixes with local legend in this history of the cement boomtown of Davenport, CA - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#9",
     "title": "Should women be kings?",
     "published": "2026-12-03T11:00:00+00:00",
     "summary": "The throne was built for men who rule by force. But women have led differently – and now we need them to meet today’s crises - by Zachary H Garfield Read on Aeon"
    },
    {
     "ref": "aeon#10",
     "title": "Gold man",
     "published": "2026-12-02T11:01:00+00:00",
     "summary": "A few days in the life of the ‘Gold Man of Bihar’ make for a satirical look at our fascination with opulence and status - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#11",
     "title": "What was coding?",
     "published": "2026-12-01T11:00:00+00:00",
     "summary": "AI now writes much of our software. Some developers mourn; others rejoice. But coding was just one season of programming - by Samuel Arbesman Read on Aeon"
    },
    {
     "ref": "aeon#12",
     "title": "Cricket, grasshopper and beetle jumps",
     "published": "2026-11-30T11:01:00+00:00",
     "summary": "Slowed down and zoomed in, the dazzling legwork of grasshoppers and crickets makes for a beautifully efficient exit - by Aeon Video Watch on Aeon"
    },
    {
     "ref": "aeon#13",
     "title": "Striving blind and raw",
     "published": "2026-11-30T11:00:00+00:00",
     "summary": "At the heart of all things, Arthur Schopenhauer saw a ceaseless will to exist. It took the world decades to see it too - by David Bather Woods Read on Aeon"
    }
   ]
  },
  {
   "outlet": "LessWrong — Curated",
   "lang": "en",
   "items": [
    {
     "ref": "lesswrong_curated#0",
     "title": "Distributed AI training is less scary than I thought",
     "published": "2026-12-10T22:22:28+00:00",
     "summary": "Existing power-grid infrastructure can tell us what we need to know Right now, almost all AI training takes place in enormous datacenters; tracking it all down is an important component of 'verification', the nascent technology that would let us reliably make agreements about how AI is used, so we could pace the frontier, or even pause it . Each server rack keeps part of the model in memory [1] , "
    },
    {
     "ref": "lesswrong_curated#1",
     "title": "The Seven Virtues of Informing",
     "published": "2026-12-07T21:00:03+00:00",
     "summary": "As an individual, your strength as a rationalist is your ability to be more confused by fiction than reality . In a group, a strong rationalist is someone for whom the truth flows through them freely, but falsehood encounters friction. Does the information you emit reliably come out cleaner and more accurate than when it came to you? Do you direct it to the people who need it most? How easily can "
    },
    {
     "ref": "lesswrong_curated#2",
     "title": "A cat-belling problem for FDT",
     "published": "2026-12-02T22:44:51+00:00",
     "summary": "[AI disclosure: I used Opus 5.5 for light edits after my first draft] Functional decision theory (Yudkowsky and Soares 2017) proposes choosing actions as follows (equation 4 in the paper): Here is the agent's probability distribution, is a graph saying how changing a logical variable affects other variables, is the observation history, and is utility. The underlines denote dequoting: is a variable"
    }
   ]
  },
  {
   "outlet": "Marginal Revolution",
   "lang": "en",
   "items": [
    {
     "ref": "marginal_revolution#0",
     "title": "Dealing with robots and existential risk (from the comments)",
     "published": "2026-12-13T19:51:51+00:00",
     "summary": "I was thinking about this recently with robotics. I think that as more robots appear, we will have to start thinking about how do we stay secure in a world full of them. And not just from the perspective of the robots going out of control, but also people using robots for nefarious purposes (e.g. […] The post Dealing with robots and existential risk (from the comments) appeared first on Marginal R",
     "full_text_file": "essays/marginal_revolution_0.txt"
    },
    {
     "ref": "marginal_revolution#1",
     "title": "Sunday assorted links",
     "published": "2026-12-13T16:56:34+00:00",
     "summary": "1. Casey Handmer takes a look at Alzheimer’s research, ouch. A brief summary. 2. Dean Ball praises Astra 6.3 doing Bach. 3. Why is LeBron James not a better free throw shooter? (NYT) 4. Lee Majors, RIP. As a kid I quite liked that show, and surely it is on the verge of becoming more […] The post Sunday assorted links appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#2",
     "title": "Questions that are increasingly asked",
     "published": "2026-12-13T13:09:34+00:00",
     "summary": "If misalignment is AI safety’s main problem, why are millions of superintelligent agents doing so little damage? By Joshua Saxe, read the whole piece. Excerpt: Per hour of work, even counting headline incidents, agents do less damage than people; when they fail to follow instructions, it’s not to pursue malevolent plans. I have not seen […] The post Questions that are increasingly asked appeared f",
     "full_text_file": "essays/marginal_revolution_2.txt"
    },
    {
     "ref": "marginal_revolution#3",
     "title": "What I’ve been reading",
     "published": "2026-12-13T06:08:53+00:00",
     "summary": "1. Sarah Perry, Death of a Ordinary Man. Reading the tale of a father-in-law dying of cancer is not everyone’s cup of tea, but this book is excellent, and will be addended to the “best of” list from this year. She is best known for her fiction, but this is a sign her career may […] The post What I’ve been reading appeared first on Marginal REVOLUTION .",
     "full_text_file": "essays/marginal_revolution_3.txt"
    },
    {
     "ref": "marginal_revolution#4",
     "title": "Glumlot is really pretty good",
     "published": "2026-12-12T22:36:43+00:00",
     "summary": "And Dean Ball points us to this Bach-style fugue, courtesy of Astra 6.3, not yet there but pretty impressive nonetheless. So AI-generated culture is (finally) making some real progress. The post Glumlot is really pretty good appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#5",
     "title": "Saturday assorted links",
     "published": "2026-12-12T16:10:00+00:00",
     "summary": "1. Economics of urbanization in Kenya. 2. Matt Clancy on elasticity of substitution. And growth with incomplete automation. 3. Nicholas Boyle, third volume of Goethe biography coming soon! 4. Trends in disability accommodations in higher ed. 5. Weird Guitar Guy? You have to wonder which songs he did for them. 6. AI wealth and philanthropy, […] The post Saturday assorted links appeared first on Mar"
    },
    {
     "ref": "marginal_revolution#6",
     "title": "The internal OpenAI model has studied economics",
     "published": "2026-12-12T08:11:14+00:00",
     "summary": "New alignment blog post on update-aware reasoning! We’ve found that an internal OpenAI model sometimes reasons about how its actions during training will shape the behavior of future models, and appears to choose its actions accordingly. Some examples: – The model stumbled across a git commit it suspected contained the solution. It decided against reading […] The post The internal OpenAI model has"
    },
    {
     "ref": "marginal_revolution#7",
     "title": "Are multi-agent systems excessively bureaucratic?",
     "published": "2026-12-12T06:05:23+00:00",
     "summary": "New research: In our internal multi-agent systems at @AnthropicAI, we’re seeing a range of collective failures that look similar to well-studied governance problems in “multi-human” systems. Our agents are building sprawling bureaucracies, depleting shared resources, failing to coordinate well, and falling for shared delusions. Today, we’re sharing real examples of these governance challenges draw"
    },
    {
     "ref": "marginal_revolution#8",
     "title": "AI review of local laws (from my email)",
     "published": "2026-12-11T18:24:05+00:00",
     "summary": "Saw your post on Lexifina formalizing federal law. I did something similar with local law over Thanksgiving break that I thought might be of interest to you. Basically, I had AI review the local codes of about 12% of US cities, towns and counties for civil rights issues. It focused on facial problems, meaning the […] The post AI review of local laws (from my email) appeared first on Marginal REVOL"
    },
    {
     "ref": "marginal_revolution#9",
     "title": "Friday assorted links",
     "published": "2026-12-11T16:35:27+00:00",
     "summary": "1. Race and gender swapping in the movies. 2. Kevin Kelly China notes. 3. New Yorker on La Monte Young. 4. LDS Apostle says don’t let AI pick your spouse. 5. Can we automate everything? 6. Proxima Centauri b might have some forms of life? (NYT) 7. Michael Woodford Nobel lecture. 8. New Chad Jones […] The post Friday assorted links appeared first on Marginal REVOLUTION ."
    },
    {
     "ref": "marginal_revolution#10",
     "title": "What Do We Learn From the Thiel Fellows?",
     "published": "2026-12-11T12:18:39+00:00",
     "summary": "In 2013, Larry Summers called the Thiel Fellowship “the single most misdirected bit of philanthropy in this decade.” Thiel’s offense? He offered talented young people $100,000 and two years to work on an idea instead of going to college. Thirteen years on, let’s mark to market. I gathered the records of 316 Thiel Fellows from […] The post What Do We Learn From the Thiel Fellows? appeared first on ",
     "full_text_file": "essays/marginal_revolution_10.txt"
    },
    {
     "ref": "marginal_revolution#11",
     "title": "Types of AI-driven disempowerment, good and bad",
     "published": "2026-12-11T05:54:16+00:00",
     "summary": "When I ponder the notion of disempowerment in this context, various ideas pop into my mind: 1. The AI takes over enough infrastructure that it then threatens us, and demands complete political control of everything. We accede to that demand. To be clear, I consider that scenario very bad, even if the AI is benevolent […] The post Types of AI-driven disempowerment, good and bad appeared first on Ma"
    }
   ]
  },
  {
   "outlet": "Psyche",
   "lang": "en",
   "items": [
    {
     "ref": "psyche#0",
     "title": "Matrescence",
     "published": "2026-12-11T11:01:00+00:00",
     "summary": "A meditation on ‘matrescence’, the profound biological, psychological and social transformations of motherhood - Directed by Elizabeth Laferrière Watch on Psyche"
    },
    {
     "ref": "psyche#1",
     "title": "The ride of his life",
     "published": "2026-12-11T11:00:00+00:00",
     "summary": "The big wave surfer Andrew Cotton says you get one good ride and then it’s gone. You come up to the surface, catch your breath, and paddle back out - by M M Owen Read on Psyche"
    },
    {
     "ref": "psyche#2",
     "title": "How to find your way through a cancer diagnosis",
     "published": "2026-12-10T11:00:00+00:00",
     "summary": "Amid the shock and uncertainty, there are ways you can steady yourself and support those close to you - by Jane Clark Read on Psyche"
    },
    {
     "ref": "psyche#3",
     "title": "Karl Ove Knausgård: writing for myself",
     "published": "2026-12-09T11:01:00+00:00",
     "summary": "‘The rule is go where it burns’: how Karl Ove Knausgård mined his vulnerabilities to write, and how it set him free - Video by BBC Global Watch on Psyche"
    },
    {
     "ref": "psyche#4",
     "title": "What an ancient Chinese parable tells us about caring well",
     "published": "2026-12-09T11:00:00+00:00",
     "summary": "From infants to animals, many of those we care for can’t tell us what they need. So we need a ‘know-how of not-knowing’ - by Lucas Tse Read on Psyche"
    },
    {
     "ref": "psyche#5",
     "title": "Your daydreams are stranger than you think",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "Research on mind wandering challenges the ideas of Descartes and others about what makes dreams different from waking life - by Jennifer M Windt & Manuela Kirberg Read on Psyche"
    },
    {
     "ref": "psyche#6",
     "title": "Someone else’s war",
     "published": "2026-12-08T11:00:00+00:00",
     "summary": "Like many young Nepalis, I went abroad for work. Mine happened to be Russia’s war - by Sunita Neupane Read on Psyche"
    },
    {
     "ref": "psyche#7",
     "title": "The neuroscience of how gaslighting makes you doubt your own mind",
     "published": "2026-12-07T11:00:00+00:00",
     "summary": "Freudian theories are rich but unscientific. A new explanation hints at a way for victims to recover their sense of reality - by Willis Klein Read on Psyche"
    },
    {
     "ref": "psyche#8",
     "title": "How the ‘surreal’ was drained of its radical potential",
     "published": "2026-12-04T11:00:00+00:00",
     "summary": "A century after Surrealism’s revolutionary origins, the word has come to mean nearly the opposite of what it used to - by Brittany Rosemary Jones Read on Psyche"
    },
    {
     "ref": "psyche#9",
     "title": "Anatomy of a fall",
     "published": "2026-12-03T11:00:00+00:00",
     "summary": "My ageing father loved to quote Rilke: ‘You must change your life.’ He resisted accepting that himself - by Vicky Grut Read on Psyche"
    },
    {
     "ref": "psyche#10",
     "title": "The ‘tiny awesome things’ journal",
     "published": "2026-12-02T11:01:00+00:00",
     "summary": "A psychologist offers prompts for a ‘tiny awesome things’ journal – and explains why it’s worth starting before you need it - Video by Doctor Ali Mattu Watch on Psyche"
    },
    {
     "ref": "psyche#11",
     "title": "In praise of online gossip",
     "published": "2026-12-02T11:00:00+00:00",
     "summary": "I used to judge online gossip. Then a move abroad showed me how celebrity rumours and literary scandals can ease stress - by Anandi Mishra Read on Psyche"
    },
    {
     "ref": "psyche#12",
     "title": "How to appreciate the night sky",
     "published": "2026-12-01T11:00:00+00:00",
     "summary": "Don’t overlook this ageless source of wonder: wherever you live, an astronomer’s tips can help you soak it all in - by Peter Allan Read on Psyche"
    },
    {
     "ref": "psyche#13",
     "title": "Paper trail",
     "published": "2026-11-30T11:01:00+00:00",
     "summary": "From a toddler’s first scribbles to love letters and paperwork, watch a life unfold one fleeting page at a time - Directed by Don Hertzfeldt Watch on Psyche"
    },
    {
     "ref": "psyche#14",
     "title": "Schizophrenia was never just a brain disease",
     "published": "2026-11-30T11:00:00+00:00",
     "summary": "Psychiatry has long sought the roots of schizophrenia in biology. Its history shows we must also look to our social worlds - by Orna Ophir Read on Psyche"
    }
   ]
  },
  {
   "outlet": "Quanta Magazine",
   "lang": "en",
   "items": [
    {
     "ref": "quanta#0",
     "title": "The AI Avalanche Continues to Sweep Over Math",
     "published": "2026-12-11T16:15:03+00:00",
     "summary": "Since the start of December, AI models have resolved major open questions in analysis, topology, algebraic geometry, and number theory. The post The AI Avalanche Continues to Sweep Over Math first appeared on Quanta Magazine",
     "full_text_file": "essays/quanta_0.txt"
    },
    {
     "ref": "quanta#1",
     "title": "AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem",
     "published": "2026-12-09T17:05:25+00:00",
     "summary": "A pair of dramatic breakthroughs have revived a dormant area of mathematical physics. Now the researchers scrambling to keep up are reinventing the way they work as they go. The post AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#2",
     "title": "What Can We Learn From the Absurdity of Boltzmann Brains?",
     "published": "2026-12-07T15:30:54+00:00",
     "summary": "Statistical mechanics suggests that we could be disembodied brains at the end of the universe. Avoiding that conclusion can offer a useful theoretical measuring stick. The post What Can We Learn From the Absurdity of Boltzmann Brains? first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#3",
     "title": "‘They Should Be Dead’: How Snow Insects Survive Freezing Temps",
     "published": "2026-12-04T15:16:26+00:00",
     "summary": "Snow flies stay alive and active in temperatures that kills most other life. To do it, they recruit antifreeze strategies from across the animal kingdom. The post ‘They Should Be Dead’: How Snow Insects Survive Freezing Temps first appeared on Quanta Magazine"
    },
    {
     "ref": "quanta#4",
     "title": "With a Counterexample, Mathematicians Show That It’s an Unfair World",
     "published": "2026-12-02T14:55:39+00:00",
     "summary": "A widely studied benchmark of fairness and envy cannot always be achieved, mathematicians now know. The post With a Counterexample, Mathematicians Show That It’s an Unfair World first appeared on Quanta Magazine"
    }
   ]
  }
 ],
 "recently_featured": [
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
  "Grain Didn't Build States — Horses, Boats and Conquest Did, a Historian Argues",
  "A New Answer to Why Anything Exists At All",
  "Why Regimes Fear People Who Can Imagine a Different Life",
  "A Mathematician's Log of What AI Actually Changes About Doing Math"
 ]
}
</input>