Offensive vs. Defensive AI Players.
AI-native companies need fast decisions with controlled risk, on both the "offensive side" and the "defensive side".
The offensive side delivers products and drives growth. The defensive side uses agents for areas like compliance, resilience and cybersecurity.
But this split only works with proper accountability:
The offensive side should genuinely respect compliance, not treat it as a rubber stamp.
The defensive side should build self-service rails for agents, with human checkpoints where regulations or elevated risks require them.
Instead of shifting tickets, the goal is to bake security and compliance into reusable rails, which may lead to a "gray factory": mostly automated, with humans at critical checkpoints.
I no longer believe these rails can be built as a side project.
Instead, a strong core DevOps / platform engineering team needs both a "gray factory" vision and the teeth to enforce regulatory compliance at the infrastructure level.

Amazon's "one-way door / two-way door" framework can roughly guide which decisions an agent may make, and which decisions need human review.
Speed and quality go hand in hand: high quality often comes from fast iterations under stringent risk control.
To support fast, low-risk iterations, I expect many line managers to evolve into a hybrid role: managing people, but also setting guidelines for agents.
Meanwhile, senior leaders may shift from pushing AI initiatives for "visibility" to steering by outcome metrics and risk budgets.

In contrast, both offensive and defensive metrics may drop if iteration-speed slows down.
One example of a slowdown is a "capacity-broker": accountable for neither offensive nor defensive metrics, but holding a stranglehold over resources.
An AI-native company should therefore build vertical ownership with clear accountability and remove latency.
Important: "Removing latency" does not mean flattening management to a skeleton, because overworked managers add latency too. Instead, the aim is to cut "lateral latency" caused by people with unaligned incentives.

Engineering needs a similar tradeoff between offensive and defensive goals:
A strong defensive rule is one that an agent or a deterministic guardrail can enforce.
Code reviews may feed these guardrails: each recurring finding is a candidate for a new one.
While code reviews are genuinely valuable to assess risk, code reviews should not be used as a replacement for dysfunctional automated safeguards.

Interestingly, AI code review can borrow from the risk-based approach of financial crime regulation. I wrote a separate article about this: "Risk-Based AI Coding": [https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html](https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html)
Once code reviews focus on objective risk, "agile sprints" may be next to fall:
Instead of stretching work into two-week sprints according to Parkinson's Law, work can get done at the clock speed of risk-decisions.

The notion of "technical debt" also needs redefining.
If an internal sub-module has a "code smell", a risk-judgement should decide whether an agent can refactor it on the spot.
If code smells are not prompted away out of vague fear, then the real "technical debt" is not the smell itself, but the lack of (generated) tests and a detailed risk policy that would let agents remove it safely.

Finally, AI makes it cheaper to put "Inverse Conway's Law" into motion:
Shape reporting lines around direct business outcomes and (programmatically) enforced compliance, not around vague "shared synergies" and functional empires.
