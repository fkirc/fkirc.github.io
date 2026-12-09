Offensive vs. Defensive AI Players.
AI-native companies need fast decisions with controlled risk, on both the "offensive side" and the "defensive side".
The offensive side delivers products and drives growth. The defensive side uses agents for areas like compliance, resilience and cybersecurity.
But this split only works with proper accountability:
The offensive side should genuinely respect compliance, not treat it as a rubber stamp.
The defensive side should build self-service rails for agents, with human checkpoints where regulations or elevated risks require them.
Instead of shifting tickets, the goal should be to bake strong security and compliance into reusable rails, which may lead to a "gray factory": mostly automated, with humans at critical checkpoints.
I no longer believe that those rails can be built as a side project.
Instead, a strong core DevOps / platform engineering team needs to have both a "gray factory" vision and the teeth to enforce regulatory compliance at the infrastructure level.

Amazon's "one-way door / two-way door" framework may be a rough guideline for which decision should be done by an agent, and which decision needs human review.
Speed and quality go hand in hand: Typically, high quality will be reached with fast quality-iterations, while still maintaining stringent risk control.
To support fast iterations with low risk, I expect that many line managers will evolve into a hybrid position of managing people but also setting guidelines for agents.
Meanwhile, senior leaders may shift from pushing AI initiatives for "visibility" to steering by outcome metrics and risk budgets.

In contrast, both offensive and defensive metrics may drop if iteration speed is slowed to a crawl by a vague narrative of "stability".
One example of a slowdown is a "capacity-broker": accountable for neither offensive nor defensive metrics, but holding a stranglehold over resources.
An AI-native company should therefore build vertical ownership with clear accountability and remove latency.
Important: "Removing latency" does not mean slashing management down to a flattened skeleton, because an overworked manager with too many responsibilities may increase latency. Instead, the aim is to cut out "lateral latency" caused by people with unaligned incentives.

A similar tradeoff between offensive and defensive goals should be adopted for engineering:
A strong defensive rule is one that can be defensively enforced by an agent or by deterministic guardrails.
If the same class of error happens again and again, then the right solution is not "blaming the engineer who prompted the agent", but instead strengthening verifications to permanently remove said class of error.
Code reviews may feed this loop: each recurring finding is a candidate for a new guardrail.
While code reviews are genuinely valuable to assess risk, code reviews should not be abused as a replacement for dysfunctional automated safeguards or for asserting hierarchical authority and non-automated rules disguised as "technical prudence".

Interestingly, AI code review can borrow from the approach already used for financial crime regulations. I wrote a separate article about this: "Risk-Based AI Coding": [https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html](https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html)
Once code reviews focus on objective risk, "agile sprints" may be next to fall:
Instead of maintaining "sprints" to artificially stretch work into two-week slices according to Parkinson's Law, work can get done at the clock speed of risk-decisions.

The notion of "technical debt" also needs to be redefined.
If an internal sub-module is deemed to have a "code smell", then a risk judgement should be done to decide whether an agent can refactor it on the spot.
If code smells are not prompted away out of vague fear, then the real "technical debt" is not an internal code smell, but the lack of (generated) tests and a detailed risk policy that would let agents safely get rid of those code smells.

Finally, AI makes it cheaper to put "Inverse Conway's Law" into motion:
Shape reporting lines around direct business outcomes and programmatically enforced compliance, not around vague "shared synergies" and functional empires.
