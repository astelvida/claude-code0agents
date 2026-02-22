# Research Brief: "AI Wrappers Is a Lazy Insult. Here Is When Wrappers Win."

**Date:** 2026-02-22
**Audience:** VCs, investors, AI founders
**Format:** Contrarian newsletter piece

---

## 1. The Common Critique of AI Wrappers

The "wrapper" insult carries three implied claims: you have no proprietary model, OpenAI can ship your feature overnight, and your UI is just paint on a commodity. Andrew Chen (a16z) crystallized the concern in his Feb 2025 essay "Revenge of the GPT Wrappers": state-of-the-art models only stay roughly 6 months ahead of open-source alternatives, data for training is nearing natural limits, and competitors replicate via distillation. The bear case: no moat, no lock-in, no defensibility -- a customer switches to ChatGPT in minutes.

But the critique is applied as a blanket dismissal when it should be a diagnostic question. "Wrapper" describes architecture, not destiny. Nobody calls Figma a "browser wrapper." Nobody calls Salesforce a "database wrapper."

---

## 2. Successful "Wrapper" Companies -- The Numbers

| Company | What They "Wrap" | Revenue / ARR | Valuation | Stand-Out Metric |
|---------|-----------------|---------------|-----------|------------------|
| **Cursor** | Multiple LLMs (GPT-4, Claude) in a code editor | $1B ARR in 24 months | $29.3B (Nov 2025) | Fastest SaaS to $1B ARR in history; 36% freemium conversion vs. 2-5% SaaS average; <20 employees; $0 marketing spend to $100M ARR |
| **Harvey** | Orchestrates multiple LLMs for legal workflows | $195M ARR end-2025 (3.9x YoY from $50M) | Raising at $11B (Feb 2026) | NRR >150%; ACV $200K+; chains different LLMs per task (doc analysis, research, drafting) |
| **Perplexity** | Multiple LLMs for search | ~$200M ARR (Sep 2025) | $20B | 780M queries/month, up 240% from mid-2024; built proprietary web index + Comet browser |
| **Midjourney** | Diffusion models for image generation | $500M annual revenue | Bootstrapped, no outside valuation | Profitable since month 2 of existence; 40 employees; $0 in venture funding raised |
| **Glean** | LLMs for enterprise search | $270M ARR | $4.6B | Clients: Databricks, Reddit, Sony; indexes entire company knowledge graphs |
| **Synthesia** | Video generation models | $54M annual revenue | $1B+ | 50,000+ companies; half of Fortune 100 as clients |

**Aggregate wrapper stats:**
- AI wrapper startups command 2-3x higher Series A valuations than traditional SaaS (median $16M vs. $7M rounds)
- Revenue multiples: 25-30x, roughly 4-5x those of public SaaS companies
- 61% of all global VC ($258.7B out of $427.1B) went to AI in 2025, more than doubling AI's share since 2022 (OECD data)

---

## 3. When Wrappers Have Strong Defensibility

Three moat categories that turn a "thin wrapper" into a defensible business:

**Domain data loops:**
Harvey ingests proprietary legal corpora; every client interaction improves its model. Glean indexes a company's entire internal knowledge graph. Perplexity processes 780M queries/month feeding back into its proprietary index. The data flywheel compounds and is impossible to replicate from outside. Flybridge VC thesis: "Data Control (exclusive access to proprietary datasets) and Data Loops (feedback cycles where usage generates better data) are the two critical data moats."

**Distribution and brand lock-in:**
Cursor hit $100M ARR with zero marketing spend. Midjourney built 22M+ users inside Discord before competitors shipped comparable models. Andrew Chen (a16z): "In the environment of competition among GPT wrappers, traditional defensibility strategies -- sustained advantages in distribution and network effects -- will return to the forefront." Owning the user is the moat.

**Deep workflow integration (the "thick wrapper"):**
Harvey chains different LLMs per task -- one for doc analysis, another for research, a third for contract drafting -- and integrates with law firm document management and compliance systems. Cursor owns the developer's entire context: file trees, error logs, terminal output, git history. Remagine Ventures: "Even the best AI can be replaced overnight if it's isolated from users' everyday operations -- deep workflow integration is the holy grail of SaaS defensibility." When the wrapper IS the workflow, switching costs become real.

2025 VC thesis shift (unnamed top-tier firm): "We only fund companies where the defensibility is NOT the AI capability itself but the distribution, data moat, or regulatory advantage."

---

## 4. The Surprising Stat / Contrarian Angle

**Midjourney generates $500M/year with 40 people and zero outside funding.** It is more capital-efficient than virtually every foundation model company, which collectively burn billions on compute. For reference, OpenAI reportedly lost $5B in 2024 despite $3.4B in revenue.

The contrarian reframe: **Foundation model companies need wrappers more than wrappers need any single foundation model.** Cursor, Harvey, and Perplexity are all model-agnostic, cherry-picking the best model per task. If Anthropic or OpenAI stumble, these companies swap providers. The dependency runs the other direction. Foundation model providers need solution-focused wrappers to take their technology to market and unlock its full potential for specific customer needs.

And a second power-law surprise: **90-92% of AI wrapper startups shut down within 18 months.** But the survivors are among the fastest-scaling SaaS companies ever built. This is a power-law market, not a failing category. Dismissing all wrappers because most fail is like dismissing all startups because most fail.

---

## 5. Key Talking Points for the Piece

1. **"Wrapper" is architecture, not a verdict.** Every SaaS company is a "wrapper" around a database. Apple wraps other people's chips, displays, and storage. The value is in integration, design, and ecosystem.
2. **The AI value stack is inverting.** As models commoditize, value accrues to the application layer -- just as it did with cloud (AWS vs. Salesforce/Stripe). Summit Partners and others now publish theses titled "The Real Value of AI Lies in Applications."
3. **Sequoia called 60% of AI startups "API-zombies" -- then led Harvey's $300M Series D.** The wrapper critique is valid in aggregate but lazy when applied as a blanket dismissal.
4. **The model is the ingredient, the wrapper is the restaurant.** Nobody eats raw flour. OpenAI is a flour mill. Cursor is a Michelin-star kitchen.
5. **Model commoditization is a tailwind for smart wrappers, not a threat.** When you can swap GPT-4 for Claude for Gemini at will, the companies with the deepest user relationships and workflow integration become MORE valuable, not less.
6. **The "just a wrapper" framing is the 2025 version of "it's just a website" in 2005.** Every dismissive shorthand in tech history has been proven wrong by the companies that understood distribution and UX beat raw technology.

---

## 6. Counter-Arguments to Pre-empt

| Critique | Rebuttal |
|----------|----------|
| **Commodity risk:** Models improve and make wrappers obsolete | Model commoditization actually helps wrappers -- they swap models while retaining users. Cursor uses multiple models. The switching cost is in the workflow, not the model. |
| **Margin compression:** API costs eat margins | Successful wrappers maintain 60%+ gross margins. Harvey's ACV is $200K+. API costs are 15-30% of revenue and falling as compute costs decline. |
| **Platform provider competition:** OpenAI/Google will just build it | Google has been "about to kill" every search wrapper for 20 years. Platform companies are bad at vertical UX. OpenAI building a generic legal tool does not threaten Harvey's 1,000+ law firm integrations. |
| **No technical moat:** Anyone can call the same API | The moat is the data flywheel, the workflow integration, and the brand trust -- not the API call. |

---

## Sources

- [Andrew Chen / a16z - Revenge of the GPT Wrappers](https://andrewchen.substack.com/p/revenge-of-the-gpt-wrappers-defensibility)
- [SaaStr - Cursor Hit $1B ARR in 24 Months](https://www.saastr.com/cursor-hit-1b-arr-in-17-months-the-fastest-b2b-to-scale-ever-and-its-not-even-close/)
- [CNBC - Cursor raises $2.3B at $29.3B valuation](https://www.cnbc.com/2025/11/13/cursor-ai-startup-funding-round-valuation.html)
- [Fortune - Cursor $1B revenue, CEO not focused on IPO](https://fortune.com/2025/12/11/cursor-ipo-1-billion-revenue-brainstorm-ai/)
- [TechCrunch - Harvey confirms $8B valuation](https://techcrunch.com/2025/12/04/legal-ai-startup-harvey-confirms-8b-valuation/)
- [TechCrunch - Harvey reportedly raising at $11B](https://techcrunch.com/2026/02/09/harvey-reportedly-raising-at-11b-valuation-just-months-after-it-hit-8b/)
- [Fortune - Harvey $100M ARR target, Series D](https://fortune.com/2025/02/12/legal-ai-startup-harvey-300-million-series-d-funding-3-billion-valuation-sequoia/)
- [Sacra - Perplexity Revenue & Valuation](https://sacra.com/c/perplexity/)
- [TechCrunch - Perplexity $20B valuation](https://techcrunch.com/2025/09/10/perplexity-reportedly-raised-200m-at-20b-valuation/)
- [DemandSage - Perplexity AI Statistics](https://www.demandsage.com/perplexity-ai-statistics/)
- [Getlatka - Midjourney $500M revenue](https://getlatka.com/companies/midjourney)
- [OECD - AI firms capture 61% of global VC in 2025](https://www.oecd.org/en/about/news/announcements/2026/02/ai-firms-capture-61-percent-of-global-venture-capital-in-2025.html)
- [VC Cafe - Are AI Wrappers Investable?](https://www.vccafe.com/2025/05/14/are-ai-wrappers-investable-the-case-for-and-against/)
- [VC Cafe - Vertical Integration as True AI Defensibility](https://www.vccafe.com/2025/10/29/why-vertical-integration-is-the-only-true-defensibility-in-ai/)
- [Flybridge - Building Defensibility with Proprietary Data](https://www.flybridge.com/ideas/the-bow/building-defensibility-in-vertical-saas-with-proprietary-data-y5ehh)
- [Tech Startups - Value Moving Up the Stack](https://techstartups.com/2025/03/31/the-rise-of-ai-wrappers-why-value-is-moving-up-the-stack-from-foundation-models-to-ai-apps/)
- [Summit Partners - Real Value of AI Lies in Applications](https://www.summitpartners.com/resources/beyond-foundation-models-the-real-value-of-ai-lies-in-applications)
- [AI Journ - AI Wrappers Creating Multi-Million Dollar Businesses](https://aijourn.com/how-ai-wrappers-are-creating-multi-million-dollar-businesses/)
- [Sacra - Cursor Revenue & Funding](https://sacra.com/c/cursor/)
