# Pilot article plan

The plan for the pilot article on saadbenryane.com. The visual treatment is in [visuals.md](visuals.md). Drafts and their status are in [drafts/](drafts/README.md). Every claim links to its entry in [the research library](../research/index.md). Facts live there, not here.

## Core claim

The scientific method works, even in business. Ship Learn Repeat is its fast-world form: an AI agent runs the experiments, and a human holds the judgment. Without human taste in the loop, a fast loop optimizes for what AI finds good, not for what people love.

## Angle options the library offers

| Option | Angle | Strongest support | Weakness |
|---|---|---|---|
| A | **Problem first.** "We all build the wrong thing." | [Kohavi](../research/evidence/kohavi-microsoft-experiments.md), [CB Insights](../research/evidence/cb-insights-no-market-need.md), [Pendo](../research/evidence/pendo-2019-feature-adoption.md) | Familiar. Needs a twist to feel new. |
| B | **Lineage first.** "Four hundred years of the same loop." | 44 framework entries, from [Peirce](../research/frameworks/scientific-method.md) to [RLHF](../research/frameworks/rlhf.md) | Can turn into a history lecture. |
| C | **Warning first.** "AI-only loops drift toward AI taste." | [AI-only loops](../research/critiques/ai-only-loops.md) and its four evidence entries | The central claim is an inference. Leading with it invites the strongest pushback. |
| D | **Mechanic first.** "Agent proposes, human disposes", as a how-to. | [Dell'Acqua](../research/evidence/dellacqua-jagged-frontier.md), [Dow](../research/evidence/dow-prototyping.md), [RLHF](../research/frameworks/rlhf.md) | Reads like a tip list without the why. |
| E | **Personal first.** Saad's projects as the spine. | Section 7 facts | Blocked until Saad adds his real numbers. |

## Chosen angle

**A as the hook, B as the spine, C as the turn, D as the payoff, E as the proof.**

Why this one:
1. **It earns the warning before making it.** Readers accept "AI-only loops drift" more easily after they have seen the loop work for four hundred years and seen what each speed-up cost.
2. **The strongest evidence carries the most weight.** A randomized trial ([Camuffo](../research/evidence/camuffo-2020-scientific-entrepreneurs.md)) is the backbone. The inference in section 4 is labeled as one.
3. **The lineage now has real depth.** Agile, Scrum, Kanban, XP and DevOps sit naturally between Toyota and Lean Startup, and each one shows the loop getting shorter.
4. **It ends on something the reader can do.** The mechanic leads into an invitation, not a pitch.
5. **It stays honest about Saad.** Section 7 is the proof, but only with his real numbers.

New in v2, compared with v1:
- The Office Online story opens section 1. A concrete scene from [Kohavi](../research/evidence/kohavi-microsoft-experiments.md) instead of a generic one.
- Royce's misread waterfall paper as the pivot of the lineage ([waterfall](../research/frameworks/waterfall.md)).
- The full Agile family in the lineage.
- RLHF as the strongest evidence that human taste in the loop beats raw scale.
- Two more traps: too much work in flight ([Kanban](../research/frameworks/kanban.md)) and judging by results ([Thinking in Bets](../research/frameworks/thinking-in-bets.md)).

## Outline

### Cold open: the flat chart
Launch day, the flat chart, the "Remove feature" button. State the claim in one bold paragraph.

### 1. Everyone has built the wrong thing
- **1.1 The five star mistake.** [Kohavi: Office Online lost over 80% of responses](../research/evidence/kohavi-microsoft-experiments.md).
- **1.2 How common it is.** [CB Insights 42%](../research/evidence/cb-insights-no-market-need.md), [Pendo 80%](../research/evidence/pendo-2019-feature-adoption.md), [Kohavi thirds](../research/evidence/kohavi-microsoft-experiments.md).
- **1.3 The comic who bombs.** [Stand-up](../research/culture/standup-comedy.md).

### 2. The scientific method works, even in business
- **2.1 The napkin version.** [Scientific method](../research/frameworks/scientific-method.md), [PDSA](../research/frameworks/pdsa.md).
- **2.2 The trial.** [Camuffo et al. 2020](../research/evidence/camuffo-2020-scientific-entrepreneurs.md).
- **2.3 Why it is the backbone.**

### 3. Four hundred years of the same loop
- **3.1 The scientists.** [Peirce](../research/frameworks/scientific-method.md), [Shewhart and Deming](../research/frameworks/pdsa.md).
- **3.2 The factory.** [Toyota and kaizen](../research/frameworks/toyota-production-system.md), [kanban cards](../research/frameworks/kanban.md).
- **3.3 The cockpit.** [OODA](../research/frameworks/ooda.md).
- **3.4 The diagram that lied.** [Royce and waterfall](../research/frameworks/waterfall.md), [Boehm's spiral](../research/frameworks/spiral-model.md).
- **3.5 The rebellion.** [Agile Manifesto](../research/frameworks/agile-manifesto.md), [Scrum](../research/frameworks/scrum.md), [Kanban for software](../research/frameworks/kanban.md), [XP](../research/frameworks/extreme-programming.md).
- **3.6 Shipping becomes boring.** [DevOps and CD](../research/frameworks/devops-continuous-delivery.md), [DORA](../research/frameworks/dora-accelerate.md).
- **3.7 The startup and the customer.** [Customer Development](../research/frameworks/customer-development.md), [Lean Startup](../research/frameworks/lean-startup.md), [design thinking](../research/frameworks/design-thinking.md), [Continuous Discovery](../research/frameworks/continuous-discovery.md), [A/B testing](../research/frameworks/ab-testing.md).
- **3.8 What changed and what did not.** The cycle shrank from years to minutes. The shape stayed.

### 4. What happens when AI runs the loop alone
- **4.1 The temptation.** [Agentic workflows](../research/frameworks/agentic-workflows.md).
- **4.2 to 4.5 Four findings.** [Model collapse](../research/evidence/shumailov-2024-model-collapse.md), [self-preference](../research/evidence/panickssery-2024-self-preference.md), [homogenization](../research/evidence/doshi-hauser-2024-homogenization.md), [specification gaming](../research/evidence/deepmind-specification-gaming.md).
- **4.6 What they add up to, labeled as inference.** [AI-only loops](../research/critiques/ai-only-loops.md).

### 5. The traps any fast loop falls into
- **5.1 Peeking.** [Johari 2017](../research/critiques/johari-2017-peeking.md).
- **5.2 Judging by results.** [Thinking in Bets](../research/frameworks/thinking-in-bets.md).
- **5.3 Bias.** [Felin 2020](../research/critiques/felin-2020-lean-startup-revisited.md), [Vinsel](../research/critiques/vinsel-2018-design-thinking-boondoggle.md), [Iskander](../research/critiques/iskander-2018-design-thinking-conservative.md).
- **5.4 The wrong hill.** [Norman and Verganti](../research/critiques/norman-verganti-2014-hill-climbing.md).
- **5.5 Converging too soon.** [Jansson and Smith](../research/critiques/jansson-smith-1991-design-fixation.md), [March](../research/critiques/march-1991-exploration-exploitation.md), [DJ](../research/culture/dj-reading-the-room.md).
- **5.6 Too much in flight.** [Kanban WIP limits](../research/frameworks/kanban.md), [Lean software wastes](../research/frameworks/lean-software-development.md).

### 6. The mechanic: agent proposes, human disposes
- **6.1 The rule.**
- **6.2 Where the line sits.** [Jagged frontier](../research/evidence/dellacqua-jagged-frontier.md), [parallel prototypes](../research/evidence/dow-prototyping.md).
- **6.3 The best evidence that taste matters.** [RLHF and InstructGPT](../research/frameworks/rlhf.md).
- **6.4 What disposing means.** Set the target first ([evals](../research/frameworks/evals-driven-development.md), [premortem](../research/frameworks/premortem.md)), judge with taste ([Schon](../research/frameworks/schon-reflection-in-action.md)), kill things ([Stage-Gate's kill decision](../research/frameworks/stage-gate.md)).
- **6.5 Rooms that already work this way.** [Pixar Braintrust](../research/culture/pixar-braintrust.md), [jazz](../research/culture/jazz-improvisation.md).
- **6.6 How the rule answers section 4.**

### 7. Worked examples from my own work
- **The examples:**
  - the support automation that resolved about 80% of requests,
  - 1 to 3 day prototypes ([pretotyping](../research/frameworks/pretotyping-rat.md)),
  - in-person customer visits ([Customer Development](../research/frameworks/customer-development.md)),
  - FixFlags and Archon.
- **All need [Saad: ...] inputs.**

### 8. What this means in other fields
- **Engineering:** [DORA](../research/frameworks/dora-accelerate.md).
- **Design:** [Dow](../research/evidence/dow-prototyping.md), [Double Diamond](../research/frameworks/double-diamond.md).
- **Business:** [Camuffo](../research/evidence/camuffo-2020-scientific-entrepreneurs.md), [effectuation](../research/frameworks/effectuation.md), [Cynefin](../research/frameworks/cynefin.md).
- **Art:** [Simonton](../research/evidence/simonton-equal-odds.md), [the quantity class](../research/culture/quantity-photography-class.md).
- **Learning:** [Kolb](../research/frameworks/kolb-experiential-learning.md), [deliberate practice](../research/frameworks/deliberate-practice.md), [Macnamara](../research/evidence/macnamara-2014-deliberate-practice.md).
- **Pop:**
  - [the Wright brothers](../research/culture/wright-brothers-wind-tunnel.md),
  - [game jams](../research/culture/game-jams.md),
  - [Dyson](../research/culture/dyson-prototypes.md).

### 9. The invitation
The question, a loop to run by Friday, and three things to keep in your pocket. No pitch, no book mention.

## Open items

- **Section 7:** every `[Saad: ...]` slot.
- **`[verify]` items carried in v2:**
  - the stand-up example,
  - Shewhart's dates and Deming's wording,
  - Peirce's framing,
  - the andon cord,
  - whether design fixation copies flaws,
  - the DJ illustration.
- **Channel link:** confirm the K Creative link for [visual-language](../research/visual-language/k-creative.md).
