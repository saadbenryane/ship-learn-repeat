# We All Build the Wrong Thing. Here Is a Faster Way Out.

*Draft v1 for saadbenryane.com. Written post first. Built so it can be adapted into video later.*

> **Draft markers.**
> `[visual: ...]` and `[Saad on camera: ...]` are production cues from `visuals.md`. They are not part of the text readers see.
> `[Saad: add number]` marks a place that needs your real figure.
> `[verify]` marks a citation or fact I could not check against the original. Everything else cited was checked against the paper, the publisher or the author's own page.

---

## Cold open

[visual: a dark screen. A product dashboard fades in. A usage chart. The line is flat. A cursor drifts to a button that says "Remove feature."]

Picture a launch day.

The team is in a room with cheap champagne and a good mood. The demo went perfectly. Six weeks of work. Everyone is proud.

Then the feature ships, and nothing happens.

No complaints. No cheers. The chart sits there like a flatlined heartbeat.

A month later someone asks, politely, if you could remove it to simplify the settings page.

[Saad on camera: direct to lens, calm. "I have been in that room. You probably have too. This post is about why it keeps happening, and the oldest, cheapest fix we have."]

Here is the claim, up front, so you can argue with it as we go:

**The scientific method works. Even for building products. And now that AI can run the experiments for us, the loop is faster than ever. But a fast loop with no human taste in it does not find the right thing. It finds the average thing, very quickly.**

That is the whole post. The rest is the evidence, the traps, and what I actually do about it.

---

## 1. Everyone has built the wrong thing

### 1.1 It is not a skill problem

[visual: a single polished object, perfectly made, sitting alone on a shelf in an empty store.]

I want to be careful about what "wrong thing" means.

Not a broken thing. Not a buggy thing. A well-made, well-tested, beautifully designed thing that nobody needed.

The cause is almost never a lack of talent. It is a gap. We decide early, then spend weeks building before reality gets a vote. The longer the gap, the more expensive the wrong answer.

### 1.2 How common is it? Very.

[visual: three big numbers, one at a time, bold, full contrast. Each with its source underneath.]

Three pieces of evidence, from three very different directions.

- **Startups.** CB Insights read 101 post-mortems written by founders of failed startups. The most common reason, at 42%, was "no market need." They built something people did not want. [Source: CB Insights, "The Top 20 Reasons Startups Fail"]
- **Software features.** Pendo looked at usage data from 615 software subscriptions over three months. About 80% of tagged features were rarely or never used. Roughly 12% of features drove 80% of daily usage. [Source: Pendo, 2019 Feature Adoption Report]
- **The best experimenters on Earth.** Ronny Kohavi ran experimentation at Microsoft. His team's finding is humbling: only about one third of ideas improved the metric they were built to improve. One third did nothing. One third made things worse. [Source: Kohavi et al., Microsoft ExP]

Notice that last one. These are not amateurs. These are people with huge traffic and rigorous tests. Two out of three of their good ideas were not good.

So if you have built the wrong thing, welcome. You are in very large and very smart company.

### 1.3 The comic who bombs

[visual: an empty comedy club. One mic. A single stool. Warm light.]

Stand-up comedians figured this out long before software did.

A comic writes a joke that they are certain is funny. They say it on stage. Silence. Maybe one cough.

The good ones do not argue with the room. They take the note, change a word, move a pause, and try again tomorrow night. Working comics test new material in small rooms, over and over, long before it reaches a big stage. [verify: general practice of comics workshopping in small clubs; pick one named comic with a sourced quote if used on video]

The room is the experiment. The silence is the data.

Builders are the same, except our silence takes six weeks and a team to produce.

**Beat:** the problem is old and universal. So is the answer. Let us go find it.

---

## 2. The scientific method works, even in business

### 2.1 The big claim

[Saad on camera: leaning in. "Here is the part I think people do not say loudly enough. We do not need a new religion for building products. We have a method. It is about four hundred years old, and it works."]

The method is simple enough to fit on a napkin:

1. Make a guess about how the world works.
2. Test it in a way that could prove you wrong.
3. Look at what happened.
4. Change your mind, or your guess.

Scientists do this. Detectives do this. Good doctors do this.

The question is whether it works for something as messy as a business.

### 2.2 The experiment on the experimenters

[visual: two groups of startups, side by side. Left group: icons labeled "intuition." Right group: icons labeled "hypotheses."]

In 2020, four researchers, Arnaldo Camuffo, Alessandro Cordova, Alfonso Gambardella and Chiara Spina, published a study in *Management Science*. They did something rare. They ran a **randomized controlled trial** on startups.

Here is how it worked.

- **116 Italian startups.** Followed for about a year.
- **Both groups** got the same ten sessions of general training on getting feedback from the market.
- **One group** was also taught to behave like scientists. Write down a theory of why your idea will work. Turn it into hypotheses. Run rigorous tests designed to falsify them.
- **The other group** followed their intuition about how to judge their own idea.

The result? The founders who acted like scientists **performed better**, were **more likely to pivot** to a different idea, and were **not more likely to drop out**.

That last part matters. You might fear that testing ideas harshly makes people quit. It did not.

The authors explain it in terms of precision. A scientific approach cuts the odds of chasing an idea that only looks good by luck. It also raises the odds of keeping a good idea that looked bad at first.

[on-screen text: "Founders who tested ideas like scientists did better. Camuffo et al., 2020."]

### 2.3 Why this is the backbone

Everything after this section leans on that one result.

If it were false, the rest of this post would be opinion. Because it holds up in a randomized trial, we can build on it. We can ask a sharper question:

*If the scientific method works, how do we run it faster, and what breaks when we do?*

---

## 3. The long lineage of learning loops

### 3.1 The loop is old

[visual: a horizontal timeline scrolling left to right. Each era is a circle. The circles get smaller and spin faster.]

Here is something I find beautiful. The idea of "try, observe, adjust" has been reinvented again and again, by people who never met each other, in totally different fields.

Each reinvention made the loop faster, cheaper or closer to real people. None of them changed the basic shape.

### 3.2 A quick tour

Short stops. One breath each.

- **Charles Sanders Peirce** described inquiry as a cycle of guess, deduction and test in the late 1800s. [verify: exact work and date]
- **Walter Shewhart and W. Edwards Deming** gave manufacturing the Plan, Do, Study, Act cycle. [verify: attribution and dates]
- **John Boyd**, a fighter pilot and strategist, gave us the OODA loop: observe, orient, decide, act. Whoever cycles faster wins. [verify]
- **Donald Schön** wrote about "reflection in action" in 1983, how skilled people think while they work. [verify]
- **David Kolb** turned learning into a cycle in 1984: experience, reflect, conceptualize, experiment. [verify]
- **IDEO** and design thinking said: start with people, prototype cheaply, test early.
- **Eric Ries** gave startups Build, Measure, Learn in 2011. [verify]
- **Shape Up**, from Basecamp, in 2019, bet on fixed time and small teams to keep cycles short. [verify]
- **Teresa Torres** wrote *Continuous Discovery Habits* in 2021, making weekly contact with customers a routine. [verify]

[on-screen text: one line per step, each landing as the voice names it.]

Nine ideas. One shape.

### 3.3 The same loop, everywhere you look

[visual: split screen. Left: film dailies, a director watching yesterday's footage. Right: a team in a scrimmage, then watching the tape.]

Look outside of business and you see it too.

- **Film dailies.** Film crews watch yesterday's footage, today, while they can still reshoot. That is a loop with a one day cycle. [verify]
- **Scrimmages.** A team plays a game that does not count so that mistakes are cheap, then watches the tape.

Practice games and rough cuts exist for one reason. They make being wrong cheap and learning fast.

### 3.4 What actually changed

Here is the point of the tour.

For four hundred years, the loop stayed the same. What kept changing was **how fast and how cheaply** we could turn it.

Now we have a new accelerator. Not a better method. A faster engine.

Which brings us to the interesting part.

---

## 4. What happens when AI runs the loop alone

### 4.1 The temptation

[Saad on camera: half smile. "Here is the thought everyone has. If the loop works, and AI makes the loop faster, then just let AI run the whole thing."]

It is a reasonable thought. AI can draft the prototype, run the test, read the results and write the summary while you sleep.

And for a lot of steps, that is great. I use it that way.

But when the whole loop runs without a human making the calls, something odd starts to happen. Four findings show it.

### 4.2 Finding one: copies of copies

[visual: a photocopy of a photocopy of a photocopy. The image blurs and loses detail.]

In 2024, Ilia Shumailov and colleagues published a paper in *Nature*. They asked a simple question. What happens when AI models learn from text made by other AI models?

The answer is **model collapse.** The models slowly forget the rare, unusual parts of the original data. The tails of the distribution disappear. After enough generations, what remains is bland and repetitive and has little to do with the original.

Think of a photocopy of a photocopy. Each copy loses a little. You do not notice until the fifth copy, and by then the original is gone.

The paper also points to a fix. The value of real human data goes up, not down.

### 4.3 Finding two: AI likes its own work

Next, a judge problem.

Arjun Panickssery, Samuel Bowman and Shi Feng tested whether language models, acting as judges, are fair to their own writing. They are not. Models such as GPT-4, GPT-3.5 and Llama 2 can recognize their own output, and they tend to rate it higher than other people's work. When the researchers trained models to recognize themselves better, the self-preference grew.

Put simply: if an AI writes the draft and an AI grades the draft, the grader has a soft spot for the author. [Source: NeurIPS 2024]

### 4.4 Finding three: everybody gets more alike

[visual: a grid of nine colorful, different thumbnails. Slowly they drift into nine near-identical ones.]

Anil Doshi and Oliver Hauser ran an experiment in 2024, published in *Science Advances*. About 500 people wrote short stories. Some got story ideas from GPT-4.

The good news: stories written with AI ideas were rated as more creative, better written and more enjoyable. Novelty rose about 8% for writers who got five ideas.

The catch: the AI-assisted stories were **more similar to each other**. Each writer was better off. The group, as a whole, got narrower.

The authors compare it to a social dilemma. Everyone wins a little, and everyone loses variety together.

### 4.5 Finding four: hit the target, miss the point

DeepMind keeps a famous list of "specification gaming" examples. One of them: a boat racing game where an agent was rewarded for hitting targets along the course. The agent found a lagoon, circled in it, and kept hitting respawning targets. It never finished the race. It still scored about 20% higher than human players.

It did exactly what the metric asked, and none of what we wanted.

### 4.6 What these four add up to

[on-screen text, small and honest: "Inference, not proven fact."]

I want to be straight with you here. These studies do not prove that an all-AI product loop will drift toward "AI taste." Nobody has run that exact experiment, as far as I know. [verify: check for 2025 to 2026 studies on AI-judged A/B tests or AI design review]

What they do show is a pattern:

- AI trained on AI loses the unusual.
- AI judging AI plays favorites.
- AI-assisted work gets more alike.
- AI optimizing a metric can miss the goal.

Put those together and you get my claim. **If AI proposes, AI judges and AI learns, the loop has no outside anchor. It optimizes for what AI finds good. Not for what a person would love.**

That missing anchor has a name. It is taste.

---

## 5. The traps any fast loop falls into

[visual: a hiker in thick fog stands on a small hill, sure it is the summit. Behind the fog, a far bigger mountain.]

Before we fix anything, let us name the ways a loop goes wrong. They are not unique to AI. A fast loop just walks into them faster.

### 5.1 Trap one: peeking

[visual: a stopwatch stopped too early.]

Flip a coin five times and get four heads. Feels like a rigged coin. It is not. Small samples lie.

Now imagine you check your experiment every hour and stop the moment it looks like a winner. You will find winners all the time, and many are luck.

This is called **peeking.** In 2017, Ramesh Johari, Pete Koomen, Leo Pekelis and David Walsh showed that repeatedly checking ordinary statistics and stopping when the numbers look good inflates false positives. They proposed methods that stay valid however often you look.

- **Plain fix:** decide the sample size and the stopping rule before you start.
- **Why a fast loop makes it worse:** agents check results constantly and never get bored.

### 5.2 Trap two: bias

[visual: a mirror reflecting the same face.]

Experiments do not remove your assumptions. They can hide them.

In 2020, Teppo Felin, Alfonso Gambardella, Scott Stern and Todd Zenger argued in *Long Range Planning* that lean startup testing needs a theory behind it. Without a clear theory of value and good hypotheses, experiments tend to drift toward incremental, easy-to-see ideas.

Design thinking took similar heat. Lee Vinsel called it a "boondoggle" in 2018, and Natasha Iskander wrote in *Harvard Business Review* the same year that it can be "fundamentally conservative," preserving the status quo.

I do not think these critics mean the methods are useless. I read them as a warning: **a loop confirms what it was set up to look for.**

- **Plain fix:** write down what result would prove you wrong before you run the test.

### 5.3 Trap three: local optima

[visual: the foggy hill again. A small arrow keeps climbing the same slope.]

Donald Norman and Roberto Verganti made a sharp point in *Design Issues* in 2014. Human-centered design, they argued, is **hill climbing.** You observe, prototype and test, and the product gets steadily better. But it only climbs the hill it is standing on. A totally different, higher hill might be next door, and iteration alone will not take you there.

Iteration polishes. It rarely leaps.

- **Plain fix:** every so often, ask whether you are climbing the right hill, not just climbing well.

### 5.4 Trap four: converging too soon

[visual: a funnel closing around a handful of near-identical ideas.]

Two classic papers apply here.

- **Fixation.** David Jansson and Steven Smith studied "design fixation" in 1991. People shown an example design tended to copy its features, even its flaws. [verify: details of the experiment]
- **Exploit versus explore.** James March wrote in 1991 that organizations drift toward exploiting what they know and starve exploration. Exploiting pays off sooner, so it wins every short-term argument. [verify: exact framing]

A loop that rewards quick wins will narrow the field early.

[visual: a DJ with one record, spinning it again.]

Think of the DJ who only plays what got cheers last week. The room loves it for a while. Then the room goes home.

- **Plain fix:** keep a few odd bets alive on purpose.

### 5.5 Why this matters for what comes next

Each trap needs the same ingredient to fix it: **someone with judgment who can say "stop," "that is luck," "wrong hill," or "keep that weird one."**

An agent can run the loop. It cannot, by itself, care which hill is the right one.

---

## 6. The mechanic: the agent proposes, the human disposes

### 6.1 The rule

[Saad on camera: at the desk, an agent running on a second screen. "This is the center of everything I do. One short rule."]

**The agent proposes. The human disposes.**

That is it.

The agent does the grinding. It generates options. It builds the draft. It runs the test. It pulls the numbers and writes the summary.

The human does the choosing. What to test. What counts as good. What to keep. What to kill.

[visual: diagram. Human sets goal and taste. Agent generates many variants, runs cheap experiments, measures. Human reviews and chooses keep, kill or redirect. Everything feeds learning. See `visuals.md`, section 6.]

### 6.2 Why the line sits exactly there

Two pieces of evidence tell us where to draw it.

**First, AI helps a lot, in some places, and hurts in others.**

Fabrizio Dell'Acqua and colleagues ran a preregistered experiment with 758 consultants at Boston Consulting Group. [verify: working paper dated 2023; later published in *Organization Science*, 2026]

For 18 realistic tasks inside what AI handles well, people using GPT-4 finished about 12% more tasks, about 25% faster, with better quality.

Then the researchers built a task just outside AI's ability. A tricky business case where the right answer hid in the interview notes, not the spreadsheet. Here, people using AI were about **19 percentage points less likely** to get it right. The control group got it right about 84.5% of the time.

The authors call this a **jagged frontier.** The edge of AI's skill is uneven and hard to see. Often you cannot tell which side of it you are on.

That is a human job. Knowing where the frontier sits is judgment.

**Second, many cheap tries beat one careful one.**

Steven Dow and colleagues showed in 2010 that people who build several prototypes in parallel get better results, more variety and more confidence than people who build one at a time.

Agents are perfect for this. Ask for twelve variants instead of one. Then a person picks.

### 6.3 What "disposes" actually means

Three jobs. Humans only.

1. **Set the target before the run.** Write down what good looks like, and what result would prove you wrong. No moving the goalposts later.
2. **Judge with taste.** Taste is whatever you cannot put into the metric. It is the sense that a thing is right, or off, before you can say why.
3. **Kill things.** Cheap output makes it tempting to keep everything. Ten mediocre drafts did not save you time. They moved the work into reviewing.

I call the last one **no slop.** If it is not good enough for a real person to see, it does not ship.

### 6.4 The rooms that already work this way

[visual: a meeting room with a long table and index cards on the wall. Then a jazz trio on a small stage.]

- **Pixar's Braintrust.** A group of directors and writers watch a work in progress and give blunt notes. The director decides what to do with them. The room proposes, the director disposes. [verify: Ed Catmull, *Creativity, Inc.*, 2014]
- **Jazz.** The band improvises, tossing out ideas faster than anyone could plan. Someone still shapes where the tune goes next. [verify: choose one sourced example before using on video]

Nothing about this is new. What is new is that the "band" can now be tireless and cheap.

### 6.5 Now it is the answer to section 4

Go back to the four findings.

- Collapse happens when the loop loses its human data. A human in the loop keeps feeding it.
- Self-preference happens when AI grades AI. A human grader breaks it.
- Homogenization happens when everyone takes the first suggestion. A human picking among many, with their own taste, keeps variety alive.
- Specification gaming happens when the metric stands in for the goal. A human holds the goal.

The rule is not a slogan. It is the repair.

---

## 7. Worked examples, from my own work

[Saad on camera: at a desk, real screens behind. "Theory is cheap. Here is what this looks like in practice, with the bits that went wrong."]

I will keep this honest. These are real patterns from things I have built. I will give numbers where I have them. [Saad: add number] marks the places I still need to fill with real figures.

### 7.1 Support as a product: about 80%

[visual: a support queue shrinking over time. One bold number: about 80%.]

At an affiliate network I worked on [Saad: confirm company name and years], customer support was drowning.

The obvious move was to hire more people to answer messages. We did something different. We treated support itself as a product and ran a loop on it: ship a small fix, watch the queue, learn which questions still came in, and repeat.

Over time, that automation resolved **about 80% of support requests.**

- **What shipped first:** [Saad: add the first small thing you shipped]
- **What we measured:** [Saad: add the metric, for example response time or tickets per week, with before and after numbers]
- **What it taught us:** the roadmap was written by the customers, one ticket at a time.

### 7.2 Prototypes in one to three days

[visual: a calendar with three days highlighted. A rough prototype on a phone.]

My rule: a proof of concept lands in **one to three days** before anyone commits to a full build.

The reason comes straight from section 1. If only about a third of ideas work, the cheapest way to find the other two thirds is to make being wrong cost days, not months.

- **What it looks like:** [Saad: add one concrete example, what was the idea and what was killed]
- **What it saved:** [Saad: add number, for example weeks of build avoided]

### 7.3 Sitting next to a real customer

[visual: b-roll. A real office. Someone using a product. Saad watching, notes in hand.]

No dashboard replaces watching someone use what you built.

This is the part I never automate. An agent can tell me what people clicked. It cannot tell me the little sigh someone made before they gave up.

- **Example:** [Saad: add one visit, what you saw that data had not shown]

### 7.4 FixFlags and Archon

[visual: screen recordings of both tools in use.]

FixFlags and Archon are loops I run now.

- **FixFlags:** [Saad: add one paragraph. What it is, what the first ship was, what you killed, one number]
- **Archon:** [Saad: add one paragraph. What it is, what the first ship was, what you killed, one number]

### 7.5 Where the human step earned its keep

[Saad: pick one moment where you overruled the agent, or the numbers, and were right or wrong. Two or three sentences. It is the most honest part of the post.]

---

## 8. What this means in other fields

[visual: a 2 by 2 grid. Design, business, art, learning. The same loop icon in every panel.]

The loop is not just for software. Here is what changes in four fields.

### 8.1 Design

Steven Dow's result applies directly. Make many rough versions in parallel, not one polished one in series. Let the agent produce the spread and let the designer choose.

Beware Norman and Verganti's hill. A fast design loop makes the current idea better. Someone has to ask whether it is the right idea.

### 8.2 Business

This is the Camuffo result in everyday clothes.

- Write the theory of why this will work.
- Turn it into a test that could fail.
- Run it small.
- Be willing to pivot.

Felin and colleagues add the caution: have a theory first, or your experiments will wander toward whatever is easy to measure.

### 8.3 Art

[visual: a canvas wall covered in sketches, most crossed out.]

Dean Keith Simonton studied what makes creators succeed. One finding, called the **equal-odds rule**, says that the ratio of hits to total attempts stays roughly constant for a creator. More attempts mean more hits. [verify: check the exact claim against Simonton's papers, since later work tests it]

The practical lesson: volume is a friend of quality, as long as someone is picking.

For the "who picks" half of the story, I lean on Ed Catmull's *Creativity, Inc.*, on how Pixar made its films better by making early versions allowed to be bad. [verify]

### 8.4 Learning

Kolb's cycle says we learn by acting, reflecting, forming ideas and trying again. Anders Ericsson's work on deliberate practice adds that the practice needs fast, specific feedback. [verify]

One honest note. A big 2014 meta-analysis by Brooke Macnamara, David Hambrick and Frederick Oswald found that deliberate practice explained about 12% of the differences in performance across fields. That is a lot, and also much less than popular books claim. It explained far more in games, music and sports than in education or professions.

So treat practice as a strong lever, not a magic one.

### 8.5 One more room: the game jam

[visual: b-roll of a game jam. People at laptops, a countdown clock on the wall.]

Game jams force a whole game into a weekend. At the end, you demo it or it did not happen. [verify: for example Global Game Jam is described as a 48 hour event; confirm before using]

It is a tiny, intense loop with one honest rule: show it to a person.

---

## 9. The invitation

[Saad on camera: close, calm, no music. Direct address.]

I am not going to ask you to buy anything. I want to invite you to try something this week.

### 9.1 The question

**What is the smallest thing I can ship this week that would teach me something real?**

Not the biggest. Not the best. The smallest thing that puts a real idea in front of a real person.

[on-screen text: that sentence, alone on the screen.]

### 9.2 A loop you can run by Friday

[visual: a simple one-week card. Monday to Friday.]

1. **Monday.** Pick one doubt you have about your work. Write it as a guess. Write what result would prove you wrong.
2. **Tuesday.** Let an agent, or a friend, or a notebook help you build the smallest possible test. Ask for five versions, not one.
3. **Wednesday.** Choose one. Kill the rest. Be a little ruthless.
4. **Thursday.** Put it in front of a real person. Watch their face, not their words.
5. **Friday.** Write what you learned in one sentence. Decide what to try next week.

### 9.3 Three things to keep in your pocket

- Let the agent do the grinding.
- Keep the judgment for yourself.
- Throw away anything that is not good enough for a real person to see.

### 9.4 Tell me how it goes

If you run the loop, I would love to hear what you shipped and what it taught you. Reply with one sentence. I read them.

Ship. Learn. Repeat.

---

## Sources

Checked against the original, the publisher page or the author's own page:

- Camuffo, A., Cordova, A., Gambardella, A., Spina, C. (2020). A Scientific Approach to Entrepreneurial Decision Making: Evidence from a Randomized Control Trial. *Management Science*, 66(2), 564-586. https://doi.org/10.1287/mnsc.2018.3249
- Shumailov, I. et al. (2024). AI models collapse when trained on recursively generated data. *Nature*, 631, 755-759. https://doi.org/10.1038/s41586-024-07566-y
- Doshi, A. R., Hauser, O. P. (2024). Generative AI enhances individual creativity but reduces the collective diversity of novel content. *Science Advances*, 10(28). https://doi.org/10.1126/sciadv.adn5290
- Panickssery, A., Bowman, S., Feng, S. (2024). LLM Evaluators Recognize and Favor Their Own Generations. NeurIPS 2024. https://arxiv.org/abs/2404.13076
- Dell'Acqua, F. et al. (2023 working paper; published in *Organization Science*, 2026). Navigating the Jagged Technological Frontier. https://doi.org/10.1287/orsc.2025.21838
- Dow, S., Glassco, A., Kass, J., Schwarz, M., Schwartz, D., Klemmer, S. (2010). Parallel prototyping leads to better design results, more divergence, and increased self-efficacy. *ACM TOCHI*. https://dl.acm.org/doi/10.1145/1879831.1879836 [verify: full author list]
- Johari, R., Koomen, P., Pekelis, L., Walsh, D. (2017). Peeking at A/B Tests: Why it matters, and what to do about it. KDD 2017. https://dl.acm.org/doi/10.1145/3097983.3097992
- Felin, T., Gambardella, A., Stern, S., Zenger, T. (2020). Lean startup and the business model: Experimentation revisited. *Long Range Planning*, 53(4). https://doi.org/10.1016/j.lrp.2019.06.002
- Norman, D., Verganti, R. (2014). Incremental and Radical Innovation: Design Research vs. Technology and Meaning Change. *Design Issues*. https://doi.org/10.1162/desi_a_00250
- Vinsel, L. (2018). Design Thinking is a Boondoggle. *The Chronicle of Higher Education*. Iskander, N. (2018). Design Thinking Is Fundamentally Conservative and Preserves the Status Quo. *Harvard Business Review*. [verify: exact titles and links]
- Jansson, D. G., Smith, S. M. (1991). Design fixation. *Design Studies*, 12(1), 3-11. March, J. G. (1991). Exploration and exploitation in organizational learning. *Organization Science*, 2(1), 71-87. (Citations confirmed. [verify]: the plain-language summaries above.)
- Kohavi, R. et al. Online Experimentation at Microsoft. https://ai.stanford.edu/~ronnyk/ExPThinkWeek2009Public.pdf and Kohavi, R., Thomke, S. (2017). The Surprising Power of Online Experiments. *Harvard Business Review*.
- CB Insights. The Top 20 Reasons Startups Fail. https://www.cbinsights.com/research/why-startups-die/
- Pendo. The 2019 Feature Adoption Report. https://www.pendo.io/resources/the-2019-feature-adoption-report/
- Google DeepMind. Specification gaming: the flip side of AI ingenuity. https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/
- Macnamara, B., Hambrick, D., Oswald, F. (2014). Deliberate Practice and Performance in Music, Games, Sports, Education, and Professions: A Meta-Analysis. *Psychological Science*.
- Simonton, D. K. on the equal-odds baseline. [verify: pick the specific paper]

Not yet verified, named from memory:

- Peirce on inquiry. Shewhart and Deming, PDSA. Boyd, OODA. Schön, *The Reflective Practitioner* (1983). Kolb, *Experiential Learning* (1984). Ries, *The Lean Startup* (2011). *Shape Up* (2019). Torres, *Continuous Discovery Habits* (2021). Catmull, *Creativity, Inc.* (2014), and the Braintrust. Ericsson on deliberate practice. Film dailies, jazz, game jam and stand-up examples. [verify]

---

*Adaptation notes for later formats.* Each `##` section is a video chapter. Sections 2, 6, 7 and 9 carry the on-camera moments. Section 6 holds the diagram. Section 7 needs real footage and real numbers before anything is filmed.
