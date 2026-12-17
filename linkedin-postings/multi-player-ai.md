Single Player AI vs. Multi Player AI: Twilight Factories or AI as Teammate.
Can you scale AI-benefits in your organization, or are you entrenched in pre-existing processes and ticket-shifting?

Recently, I got inspired by a presentation by SQUARE about Ethan Mollick's "Organizational AI Gap".
Many companies have a few people who have quietly become more efficient with AI.
But all too often, the company-wide gains remain low, with neither faster delivery nor stronger quality-guardrails.
Ethan Mollick observed that this is not due to a lack of AI-capability, but often due to a passive-aggressive rejection of new workflows (link in comment below).
To unlock real gains, he presented "Multi Player AI" as a solution.
Within "Multi Player AI", two solutions stand out to me:
"Twilight Factories" and "AI as teammate".

Torben AI is a successful example of "AI as teammate".
By putting Torben AI into their Slack, Chatarmin significantly increased revenue per employee and laid off 10 employees (whether this is a success or a threat depends on which side you stand on).

Meanwhile, Bybit is a successful example of building a "Twilight Factory" named "ByDevs" (link below).
A Twilight Factory is an agentic platform with human checkpoints where regulations or elevated risks require it.
My thesis is that for regulated industries, Twilight Factories are well-suited for building rock-solid compliance rails, programmatically enforced wherever possible.

We may split a Twilight Factory into two parts:
An intake-filter and an execution-pipeline.
In the intake-filter, ByDevs enforces high quality-criteria for product requirements documents (PRDs). A PRD should only be approved once "substantive open questions" are addressed.
Once approved, the execution pipeline uses agentic verifications optimized for the task at hand.

For frontend-UI-tasks, Bybit achieved a Design to code (D2C) pipeline that generates pixel-accurate pages with a good "first-pass fidelity", to reduce the need for token-expensive screenshot-loops (link below).
Interestingly, the ByDevs execution-pipeline supports both local agents and cloud-execution, giving developers flexibility.
Personally, I prefer cloud-execution for its stronger security-isolation and collaboration-options, connecting to a remote VSCode IDE if needed, as I detailed in the OpenHands cloud agents workshop that I co-hosted three months ago.

Crucially, a Twilight Factory shifts the bottleneck away from the traditional zero-sum horse-trading of "sprint-capacity".
The filtering-question shifts from "Does this request have political priority to allocate sprint-capacity?" towards "Does this request meet our acceptance-criteria?".
I recommend reading specky.space from Fathy Shalaby about such acceptance-criteria.
Instead of pushing for raw "velocity", specky.space treats new features as scientific experiments, applying scientific rigor in the intake-filter of a Twilight Factory.

- Ethan Mollick: [https://www.oneusefulthing.org/p/the-organizational-ai-gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap)
- ByDevs: [https://tech.bybit.com/posts/bydevs.html](https://tech.bybit.com/posts/bydevs.html)
- Design to code (D2C): [https://fkirc.github.io/linkedin-postings/design-to-code.html](https://fkirc.github.io/linkedin-postings/design-to-code.html)
