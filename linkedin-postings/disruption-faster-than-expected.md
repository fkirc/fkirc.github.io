The disruption is faster than I expected, even in regulated industries.
Recently, I introduced "risk-based AI coding", inspired by anti-financial-crime regulations and built on the "Triple Loop Condition" I proposed six months ago (links in comments).
Back then, people were still sceptical.
Many teams relied on isolated (mocked) unit tests to drive their agentic loops.
Now we see "gray factories" that drive execution end to end, with quality improving month by month.

Two interesting examples stood out to me: Bybit and SQUER.
Bybit recently published "Building a Production App from Scratch with AI Agents: Architecture and the Self-Evolving Governance System".
They built a risk-aware Governance System with a Self-Evolution Loop. Their skills are not one-shot instructions, but end-to-end workflows with gate assertions and deterministic scripts.
An important point is their "rule of three": to avoid premature rules, a single pitfall only becomes a formal rule once it occurs at least 3 times. Here, a "pitfall" means an easily reversible hiccup, whereas irreversible errors are typically addressed by blast-radius isolation and risk reviews.

Similarly, SQUER found credible evidence that a 10x AI can work, just not the way most teams and orgs build it today.
While many teams still work in two-week sprints, some already run "dark factories".
Personally, I am not yet convinced of "dark factories" and I rather prefer a concept of "gray factories", but the overall trend is clear to me:
The future belongs not to sprint point estimations, but to risk decisions and compounding rule sets.

- Bybit Article: [https://tech.bybit.com/posts/ai-governance-system.html](https://tech.bybit.com/posts/ai-governance-system.html)
- Risk-based AI coding: [https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html](https://fkirc.github.io/linkedin-postings/risk-based-ai-coding.html)
- Regulated AI adoption: [https://fkirc.github.io/linkedin-postings/regulated-ai-adoption.html](https://fkirc.github.io/linkedin-postings/regulated-ai-adoption.html)
- Triple Loop Condition: [https://fkirc.github.io/triple-loop-condition.html](https://fkirc.github.io/triple-loop-condition.html)
