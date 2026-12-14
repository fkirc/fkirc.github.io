Design to code (D2C): not for quickly prompted prototypes, but for user-facing production-apps with the highest design fidelity.
Another uncomfortable prediction is coming true.
Six months ago, I predicted that traditional frontend code-review will be replaced with a risk-based approach, based on my blast radius analysis from the "Triple Loop Condition" (links below).
Back then, people were sceptical: D2C-pipelines were feared to introduce "inconsistent code" and to burn too many tokens.
That argument was already weak, and now it is crumbling entirely.
New D2C-approaches explicitly optimize for high "first-pass fidelity", to reduce the token-expensive screenshot loops.
Security gets locked down by strict frontend dependency controls and guardrails.

Once again, Bybit is among the leaders here.
Bybit recently published a D2C-architecture that turns Figma into a framework-independent intermediate representation, which plugs easily into targets like React.js.
Bybit extracts design-metadata such that even cheaper models like Claude-Haiku keep pixel-fidelity, relying on deterministic scripts wherever possible.
They also cover other frontend-aspects like state management and performance with a Self-Evolving Governance System (link below).

So what work is still left for frontend developers?
Depends on your standpoint.
If you are a product-engineer close to your business-line, it empowers you and amplifies your effectiveness.
If you are a sprint-planner who used to spread frontend-rollouts over multiple weeks, your role may need to change.
If you are a junior-developer looking for a job in this area, the outlook is unfortunately not good either.
I do not say this lightly: for years I worked as a product-engineer with React.js, and briefly with Angular.
Personally, I abandoned frontend-development to focus on my roots in Computer Science and Web3.

- Bybit D2C: [https://tech.bybit.com/posts/figma-to-code.html](https://tech.bybit.com/posts/figma-to-code.html)
- Self-Evolving Governance System: [https://fkirc.github.io/linkedin-postings/disruption-faster-than-expected.html](https://fkirc.github.io/linkedin-postings/disruption-faster-than-expected.html)
- Blast radius analysis: [https://fkirc.github.io/blast-radius.html](https://fkirc.github.io/blast-radius.html)
- Risk-based AI coding: [https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html](https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html)
