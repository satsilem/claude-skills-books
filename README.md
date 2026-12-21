# The Great Library

![The Great Library](repoimage.png)

> Timeless frameworks, on demand.

A collection of 18 Claude skills, each built around one book and one extractable mental model.
Named as a nod to the Library of Alexandria — the idea that the world's most useful thinking
should be accessible on demand, not buried in a shelf.

Invoke a framework by name. Get a structured thinking pass in seconds.

The goal is not to summarize books. The goal is to apply the single most useful
model from each book to whatever situation you're facing right now.

## Why Use This

- **Faster clarity:** invoke a framework instead of writing long setup prompts.
- **Better decisions:** apply a proven mental model before committing.
- **Less context drift:** each skill has a consistent workflow and quality gate.
- **Reusable thinking:** once you know the triggers, you can invoke in seconds.
- **Cross-domain:** works on career decisions, negotiations, habits, strategy, and more.

## See the Difference in One Problem

Same problem. Eighteen thinking frameworks. The goal is not one right answer — it is choosing the right lens.

**The problem:**
> "I have been building a side project for 8 months with one paying customer. I'm thinking about quitting my job to focus on it full time."

| Skill | Book | What it asks first |
|-------|------|--------------------|
| **kahneman** | *Thinking, Fast and Slow* | "Is the excitement of the idea (System 1) overriding a sober look at the numbers? Which cognitive system is actually driving this?" |
| **taleb** | *The Black Swan* | "What is the low-probability event that destroys this — the job market freezes, the one customer churns, a competitor raises funding — that I'm not pricing in at all?" |
| **antifragile** | *Antifragile* | "Quitting = concentration of risk. Staying = optionality. Is there a barbell strategy — keep income, ring-fence product time — that gets stronger from the stress of both?" |
| **kuhn** | *The Structure of Scientific Revolutions* | "Am I assuming 'build it and they will come' because that's what everyone in my industry believes? What if that consensus is wrong?" |
| **meadows** | *Thinking in Systems* | "What feedback loop actually drives early SaaS growth — and is the one-customer signal a real activation of that loop or a false start?" |
| **munger** | *Poor Charlie's Almanack* | "How would I guarantee this fails? Quit with one customer, little runway, and no way back. How much of that is already in the plan? Now, what does each discipline add?" |
| **cialdini** | *Influence* | "Am I being influenced by commitment bias (I've invested 8 months), social proof (a friend did this and it worked), or scarcity (now feels like the moment)?" |
| **duhigg** | *The Power of Habit* | "What cue-routine-reward loop keeps me pulling toward this decision every day — and is that loop insight or avoidance of something in my current job?" |
| **harari** | *Sapiens* | "What shared narrative am I inside — 'founder culture', 'build your own thing' — and is that story serving me or am I serving it?" |
| **frankl** | *Man's Search for Meaning* | "Is this really a situation you can't change? Quitting is a choice, so this lens doesn't fit yet. If you had to stay for now, what could you still choose inside that job?" |
| **voss** | *Never Split the Difference* | "Who else has a stake in this — a partner, your manager, that one customer — and what are they afraid of? Map their side before you tell any of them." |
| **fitzpatrick** | *The Mom Test* | "What have I asked the one paying customer — and did they give me opinion or behavior? 'I love it' is not the same as 'I renewed and referred someone'." |
| **thiel** | *Zero to One* | "What do I believe about this market that other builders don't? If I can't answer that, I'm competing on execution — and quitting doesn't solve an execution problem." |
| **debono** | *Lateral Thinking* | "What if the obvious move (quit vs. stay) is the wrong frame entirely? Are there non-obvious paths — find a co-founder, take a sabbatical, sell the product, raise a small pre-seed while employed?" |
| **aurelius** | *Meditations* | "What is genuinely in my control here — the quality of the product, the conversations I have this week — and what am I spending energy on that I can't control?" |
| **newport** | *Deep Work* | "How many focused hours per week is the product actually getting right now? Would quitting add deep work hours or just convert shallow anxiety into shallow busyness?" |
| **allen** | *Getting Things Done* | "What are all the open loops this decision is holding open — in my head, in my relationship, in my finances — and what is the very next physical action on each one?" |
| **ries** | *The Lean Startup* | "What is the single riskiest assumption embedded in quitting right now — and what is the cheapest experiment I could run in the next 30 days to test it without quitting?" |

Each skill asks a different first question. The right starting point depends on where you are stuck.

- **Before deciding:** kahneman, munger, aurelius
- **Before committing resources:** ries, taleb, antifragile
- **Before building or pivoting:** thiel, kuhn, debono
- **To understand the pattern driving the urge:** duhigg, cialdini, harari
- **To get unstuck or clear the fog:** allen, frankl, newport, voss, fitzpatrick, meadows

---

## How To Use It Well

1. Identify your bottleneck — not your solution.
2. Pick one skill that matches that bottleneck.
3. Run one focused pass.
4. Switch skills only when the bottleneck changes.

Quick examples:
- "Am I being rational or just excited?" → kahneman
- "What could blow this up that I'm not thinking about?" → taleb
- "Is this product actually new?" → thiel
- "What's the smallest thing I can test before building?" → ries
- "What am I missing from other disciplines?" → munger

---

## Installation

Each skill is a folder containing a `SKILL.md` file. To use them with Claude Code:

1. Clone or download this repo.
2. Copy the skill folder(s) you want into your Claude skills directory
   (typically `~/.claude/skills/`).
3. Invoke a skill by name — for example: "use kahneman on this decision".

---

## Skill Index

### Universal Thinking

| Skill | Book | Model | What it does |
|-------|------|-------|--------------|
| [kahneman](skills/kahneman/SKILL.md) | *Thinking, Fast and Slow* | Cognitive bias audit | Identifies which mental system is driving a decision and whether that's the right one |
| [taleb](skills/taleb/SKILL.md) | *The Black Swan* | Tail-risk surfacer | Forces the question: what low-probability, high-impact outcome am I not modeling? |
| [antifragile](skills/antifragile/SKILL.md) | *Antifragile* | Fragility classifier | Classifies fragile / robust / antifragile and pushes toward optionality |
| [kuhn](skills/kuhn/SKILL.md) | *The Structure of Scientific Revolutions* | Paradigm shift detector | Asks whether the assumptions everyone shares might be about to break |
| [meadows](skills/meadows/SKILL.md) | *Thinking in Systems* | Leverage point finder | Maps feedback loops to find where intervention actually has leverage |
| [munger](skills/munger/SKILL.md) | *Poor Charlie's Almanack* | Multi-disciplinary checklist | Starts by asking how the decision would fail, then checks it from six disciplines |

### Human Behavior

| Skill | Book | Model | What it does |
|-------|------|-------|--------------|
| [cialdini](skills/cialdini/SKILL.md) | *Influence* | Persuasion pattern scanner | Identifies which influence lever is active — and whether it's being used on you or by you |
| [duhigg](skills/duhigg/SKILL.md) | *The Power of Habit* | Habit loop dissector | Breaks behavior into cue → routine → reward to find the intervention point |
| [harari](skills/harari/SKILL.md) | *Sapiens* | Scale lens | Asks what shared fiction or collective narrative a situation depends on |
| [frankl](skills/frankl/SKILL.md) | *Man's Search for Meaning* | Meaning reframe | When a situation can't be changed, shifts focus to what can still be chosen |

### Communication & Decisions

| Skill | Book | Model | What it does |
|-------|------|-------|--------------|
| [voss](skills/voss/SKILL.md) | *Never Split the Difference* | Tactical empathy navigator | Maps the other side's emotional reality before proposing anything |
| [fitzpatrick](skills/fitzpatrick/SKILL.md) | *The Mom Test* | Research question auditor | Rewrites leading questions so past behavior answers instead of opinion |

### Creativity & Problem-Solving

| Skill | Book | Model | What it does |
|-------|------|-------|--------------|
| [thiel](skills/thiel/SKILL.md) | *Zero to One* | Contrarian originality test | Tests whether an idea is genuinely new or disguised imitation |
| [debono](skills/debono/SKILL.md) | *Lateral Thinking* | Lateral entry generator | Forces a non-obvious approach when the obvious path is stuck |

### Personal Effectiveness

| Skill | Book | Model | What it does |
|-------|------|-------|--------------|
| [aurelius](skills/aurelius/SKILL.md) | *Meditations* | Stoic control filter | Separates what's in your control from what isn't — acts only there |
| [newport](skills/newport/SKILL.md) | *Deep Work* | Focus time auditor | Maps where deep focus hours actually go and what shallow work is consuming them |
| [allen](skills/allen/SKILL.md) | *Getting Things Done* | Open loop processor | Captures every uncommitted task and reduces it to a concrete next action |
| [ries](skills/ries/SKILL.md) | *The Lean Startup* | Riskiest assumption tester | Identifies the single most dangerous unvalidated assumption and designs the smallest test |

---

## Books & Authors — Quick Reference

| Skill | Book | Author | Common edition | One-line bio |
|-------|------|--------|----------------|--------------|
| [kahneman](skills/kahneman/SKILL.md) | *Thinking, Fast and Slow* | Daniel Kahneman | 2011 | Nobel-winning psychologist who mapped the two systems behind every human decision |
| [taleb](skills/taleb/SKILL.md) | *The Black Swan* | Nassim Nicholas Taleb | 2007 | Former derivatives trader and philosopher of uncertainty, randomness, and hidden risk |
| [antifragile](skills/antifragile/SKILL.md) | *Antifragile* | Nassim Nicholas Taleb | 2012 | Same author as *The Black Swan* — here he classifies systems by how they respond to volatility and stress |
| [kuhn](skills/kuhn/SKILL.md) | *The Structure of Scientific Revolutions* | Thomas S. Kuhn | 1962 | Philosopher of science who argued that long stretches of normal science are broken by paradigm shifts |
| [meadows](skills/meadows/SKILL.md) | *Thinking in Systems* | Donella H. Meadows | 2008 | Systems scientist who made feedback loops, stocks, and leverage points accessible to non-engineers |
| [munger](skills/munger/SKILL.md) | *Poor Charlie's Almanack* | Charles T. Munger, ed. Peter D. Kaufman | 2005 | Warren Buffett's partner at Berkshire Hathaway, advocate for multi-disciplinary mental model stacks |
| [cialdini](skills/cialdini/SKILL.md) | *Influence* | Robert B. Cialdini | 1984 (expanded 2021) | Social psychologist who identified six universal principles of persuasion through field research (the 2021 edition adds a seventh, Unity) |
| [duhigg](skills/duhigg/SKILL.md) | *The Power of Habit* | Charles Duhigg | 2012 | Pulitzer-winning journalist who synthesized habit-loop research into an actionable framework |
| [harari](skills/harari/SKILL.md) | *Sapiens* | Yuval Noah Harari | 2014 (English) | Historian who reframed human civilization as a network of shared fictions enabling mass cooperation |
| [frankl](skills/frankl/SKILL.md) | *Man's Search for Meaning* | Viktor E. Frankl | 1959 (English) | Psychiatrist and Holocaust survivor who developed logotherapy — meaning as the primary human drive |
| [voss](skills/voss/SKILL.md) | *Never Split the Difference* | Chris Voss with Tahl Raz | 2016 | Former FBI lead hostage negotiator who brought tactical empathy into business negotiation |
| [fitzpatrick](skills/fitzpatrick/SKILL.md) | *The Mom Test* | Rob Fitzpatrick | 2013 | Entrepreneur and educator who solved the problem of biased user research with one simple rule |
| [thiel](skills/thiel/SKILL.md) | *Zero to One* | Peter Thiel with Blake Masters | 2014 | Co-founder of PayPal and Palantir, early Facebook investor — argues genuine innovation requires contrarian secrets |
| [debono](skills/debono/SKILL.md) | *Lateral Thinking* | Edward de Bono | 1970 | Physician and creativity researcher who formalized techniques for generating non-obvious solutions |
| [aurelius](skills/aurelius/SKILL.md) | *Meditations* | Marcus Aurelius | ~170–180 CE | Roman emperor and Stoic philosopher who wrote private journals on reason, virtue, and the limits of control |
| [newport](skills/newport/SKILL.md) | *Deep Work* | Cal Newport | 2016 | Computer scientist and author who makes the economic case for sustained, distraction-free cognitive effort |
| [allen](skills/allen/SKILL.md) | *Getting Things Done* | David Allen | 2001 (revised 2015) | Productivity consultant who built the GTD system — capture everything, reduce it to a next physical action |
| [ries](skills/ries/SKILL.md) | *The Lean Startup* | Eric Ries | 2011 | Entrepreneur who formalized the build-measure-learn loop and the concept of the minimum viable product |

---

## Test Scenarios

The `test/` folder contains public example scenarios — fictional, no personal data — showing multiple skills applied to the same situation. Good for learning which skill to reach for.

| Scenario | Domain | Skills compared |
|----------|--------|-----------------|
| [career](test/career/test.md) | Career / Entrepreneurship | kahneman, ries, taleb, thiel, munger |
| [habits](test/habits/test.md) | Habits / Behavior | duhigg, kahneman, aurelius, newport, frankl |
| [negotiation](test/negotiation/test.md) | Negotiation / Client work | voss, cialdini, aurelius, fitzpatrick, meadows |
| [strategy](test/strategy/test.md) | Business Strategy | ries, taleb, kuhn, meadows, thiel |
| [finance](test/finance/test.md) | Personal Finance | kahneman, taleb, munger, antifragile, frankl |
| [leadership](test/leadership/test.md) | Team / Leadership | voss, cialdini, meadows, harari, duhigg |

---

## Contributing

1. Fork this repo.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md).
3. Open a PR with the new or modified `SKILL.md`.

Core bar:
- One book = one model (not a summary of every idea in the book)
- Single-purpose — one mode of thinking, not a swiss-army knife
- Universally applicable — no domain-specific assumptions baked in
- Self-documenting in `SKILL.md`

---

## Companion Repo

**[The Pantheon](https://github.com/satsilem/claude-skills-pantheon)** — the sister collection.
Same format, different lens: thinkers as thinking modes (Socrates, Feynman, Newton, etc.)
rather than books as frameworks. The Great Library and The Pantheon are designed to work together.

---

## License

[MIT](LICENSE).

---

## Credits

Built by [Nick Melistas](https://github.com/satsilem).

Cover image generated with Google AI, then re-lettered.
