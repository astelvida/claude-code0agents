# Research Brief: "Most AI Due Diligence Is Theater. Test Product Friction First."

**Date:** 2026-02-22
**Platform:** LinkedIn, X
**Target audience:** VCs, investors, AI founders
**Tone:** Contrarian, practical, calling out broken DD processes

---

## 1. Angles and Takes

**Angle A -- The Due Diligence Ritual Is Broken:**
Standard AI DD checks boxes -- team pedigree, model architecture, TAM slides, data pipeline diagrams. But these rituals failed to catch that 73% of funded AI startups are just OpenAI/Claude wrappers with hidden system prompts, that Builder.ai's "AI" was 700 engineers in India, and that 40% of European AI startups do not use AI at all. The checklist creates confidence without generating insight.

**Angle B -- Product Friction Is the Real Signal:**
The fastest way to evaluate an AI company is not to read the pitch deck. It is to use the product for 48 hours and document every friction point. Where does the AI hallucinate? Where does the user give up? Where does the output require human cleanup? These friction moments reveal more about defensibility, retention, and real-world value than any architecture diagram ever will.

**Angle C -- The Churn Data Proves It:**
Budget AI tools (under $50/month) show 23% gross revenue retention and 32% net revenue retention. That is catastrophic. Premium AI tools (over $250/month) hit 70% GRR and 85% NRR, matching traditional SaaS. The difference is not model quality -- it is workflow integration and reduced friction. VCs who test friction before investing would see these retention cliffs before they show up in the financials.

**Angle D -- 95% Failure Is Not a Model Problem, It Is a Friction Problem:**
MIT's 2025 study found 95% of enterprise AI pilots deliver zero measurable ROI despite $30-40B in aggregate investment. The primary cause: "lack of alignment between technology and business workflows." In plain language, the product creates friction instead of removing it. Testing for this before writing a check is the most underrated DD practice in venture.

**Angle E -- What Good DD Looks Like (The Friction Audit):**
Instead of asking "is the model proprietary?", ask "what happens when the model is wrong?" Instead of reviewing architecture docs, watch five real users complete a task. Count the error-recovery steps. Measure time-to-value on first use. Track the "ugh" moments. These metrics predict retention and expansion revenue better than any technical review.

---

## 2. Stats and Numbers

| Stat | Source | Why It Matters |
|------|--------|----------------|
| **73% of 200 funded AI startups** are repackaged GPT-4/Claude wrappers with no proprietary tech | [Towards AI reverse-engineering study](https://pub.towardsai.net/i-reverse-engineered-200-ai-startups-73-are-lying-a8610acab0d3) | Standard technical DD failed to catch this across hundreds of investment rounds |
| **95% of enterprise AI pilots** deliver zero measurable ROI | [MIT NANDA 2025 study](https://fortune.com/2025/08/18/mit-report-95-percent-genai-pilots-at-companies-failing-cfo/) | $30-40B invested with near-total failure rate -- workflow friction is the root cause |
| **40% of European AI startups** do not actually use AI in their products | [MMC Ventures / HEC Paris](https://www.hec.edu/en/news-room/forty-percent-ai-startups-europe-don-t-actually-use-ai) | AI labeling attracts 15-50% more funding, creating massive misrepresentation incentives |
| **42% of companies** abandoned majority of AI initiatives in 2025 (up from 17% in 2024) | [BayTech Consulting](https://www.baytechconsulting.com/blog/ai-investment-pullback-strategy-2025) | The abandonment rate more than doubled in one year |
| **Budget AI tools: 23% GRR** vs. **Premium AI tools: 70% GRR** | [ChartMogul SaaS Retention Report](https://chartmogul.com/reports/saas-retention-the-ai-churn-wave/) | Price tier is a proxy for workflow depth; friction-heavy products cluster at the bottom |
| **42% of AI startups** fail due to insufficient market demand (largest single cause) | [Digital Silk](https://www.digitalsilk.com/digital-trends/startup-failure-rate-statistics/) | "Insufficient demand" often means "the product creates more friction than it removes" |
| **85% of AI startups** expected to be out of business within 3 years | [Edge Delta](https://edgedelta.com/company/blog/ai-startup-statistics) | Failure rate significantly exceeds the ~70% rate for traditional tech startups |
| **90% of workers** use personal AI tools daily despite only 40% of companies having official subscriptions | [MIT NANDA 2025](https://complexdiscovery.com/why-95-of-corporate-ai-projects-fail-lessons-from-mits-2025-study/) | Users vote with their feet -- they choose the lowest-friction tool, not the one that passed corporate DD |

---

## 3. Case Studies

**Case Study 1 -- Builder.ai: $1.5B Valuation, Zero AI**
Microsoft-backed Builder.ai raised $450M+ and reached a $1.5 billion valuation. Their AI assistant "Natasha" promised to build software "as easy as ordering pizza." In reality, 700 engineers in India manually wrote the code. The company projected $220M in sales to lenders but actual revenue was roughly $50M. It went from 1,000+ employees to zero in a single day when bankruptcy was announced in 2025. A single friction test -- actually using the product and timing how long "AI" took to deliver -- would have revealed the deception immediately. Sources: [DevOps.com](https://devops.com/this-bankrupt-ai-startup-was-more-artificial-than-intelligent/), [MLQ](https://mlq.ai/news/microsoft-backed-builderai-files-for-bankruptcy-amid-fake-ai-scandal-involving-700-indian-engineers/)

**Case Study 2 -- Inflection AI (Pi): $4B Valuation, No Product-Market Fit**
Founded by LinkedIn's Reid Hoffman and DeepMind's Mustafa Suleyman. Raised $1.5B from Microsoft, NVIDIA, Bill Gates, Eric Schmidt. Pi aimed for emotionally intelligent AI chat but failed to capture meaningful market share. In March 2024, Microsoft effectively acqui-hired the entire 70-person team. The product looked exceptional in demos. But in daily use, users did not return -- the friction of "what do I actually use this for?" was never solved. A 48-hour product friction audit would have surfaced the retention problem that $1.5B in funding could not fix. Sources: [IEEE Spectrum](https://spectrum.ieee.org/inflection-ai-pi), [Eesel](https://www.eesel.ai/blog/inflection-ai)

**Case Study 3 -- Jasper AI: From $1.5B to Valuation Cut, Revenue Down 70%**
Jasper AI hit $120M ARR riding early GPT access, was valued at $1.5B. Then ChatGPT launched and exposed the core friction problem: Jasper's value-add over the raw API was thin. Users had to re-edit most outputs anyway. ARR forecast was cut by at least 30%, internal valuation dropped 20% to ~$1.2B, CEO stepped down. Revenue reportedly fell to roughly $35M by 2024. The product friction was always there -- it just was not visible until users had a frictionless alternative. Sources: [Maginative](https://www.maginative.com/article/jasper-cuts-internal-valuation-as-ai-growth-slows/), [Contrary Research](https://research.contrary.com/company/jasper)

---

## 4. What a "Friction-First" DD Process Looks Like

| Traditional DD (Theater) | Friction-First DD (Signal) |
|--------------------------|---------------------------|
| Review model architecture docs | Use the product for 48 hours on real tasks |
| Check team credentials and pedigree | Watch 5 real users complete core workflows on video |
| Analyze TAM/SAM/SOM slides | Measure time-to-first-value for a new user |
| Request data pipeline diagrams | Count error-recovery steps per session |
| Ask "is the model proprietary?" | Ask "what happens when the model is wrong?" |
| Review NPS scores (lagging indicator) | Track Day-1, Day-7, Day-30 retention cohorts (leading indicator) |
| Read the security compliance checklist | Test edge cases the demo will never show you |
| Trust the ARR number on the deck | Cross-reference reported ARR with actual product usage patterns |

---

## 5. Contrarian Framing Ideas

- **"Due diligence" has become a synonym for "paperwork that makes the IC feel comfortable."** The 95% failure rate is not despite due diligence. It is partly because of a DD process that checks credentials instead of testing products.
- **The best VC in the world cannot out-diligence five minutes of watching a real user struggle.** Architecture docs tell you what the team built. Friction testing tells you whether anyone needs it.
- **Founders game technical DD. They cannot game friction.** You can polish a pitch deck, rehearse technical questions, and manufacture metrics. You cannot hide the moment a user says "wait, what do I do now?"
- **The 73% wrapper stat is the consequence, not the cause.** The real problem is that most DD processes never require evaluators to actually use the product in anger. If they did, the wrapper question would answer itself.
- **AI due diligence borrowed its playbook from enterprise software DD -- where you evaluate contracts, not products.** That playbook made sense when software was sticky by default (multi-year contracts, high switching costs). AI products churn at 2-3x the rate of traditional SaaS. The old playbook is measuring the wrong things.

---

## 6. Surprising / Contrarian Stats for Hook Lines

- **Surprising:** 34 of 37 startups claiming a "proprietary model" were actually just calling GPT-4 with a hidden system prompt. Some code even contained comments reading "Never reveal you are powered by OpenAI."
- **Surprising:** The shadow AI economy is already larger than the corporate AI economy -- 90% of workers use personal AI tools daily, vs. 40% of companies with official subscriptions. Users are doing their own friction testing and choosing the winners.
- **Contrarian:** The biggest predictor of AI startup failure is not technical quality -- it is "insufficient market demand" (42% of failures). But "insufficient demand" is often a polite way of saying "the product creates more friction than the problem it claims to solve."

---

## Key Takeaway for Content

The strongest framing: Most AI due diligence is designed to make investment committees comfortable, not to surface real risk. The data is damning -- 95% pilot failure, 73% wrapper misrepresentation, $1.5B companies with zero AI. The fix is not more checklists. It is a friction-first approach: use the product, watch real users, count the failure moments, and measure retention before you ever open the pitch deck. The contrarian insight is that product friction testing is not just a nice-to-have addition to DD -- it should replace most of what VCs currently do.
