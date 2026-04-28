# awesome-gpt-5-5

> A curated, developer-focused list of resources, benchmarks, migration guides, security notes and community threads for the **ChatGPT 5.5 update** released by OpenAI on April 23, 2026.

[![License: CC0](https://img.shields.io/badge/License-CC0-blue.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Last Updated](https://img.shields.io/badge/updated-April%202026-green.svg)]()

Maintained by [**Eduard Klein**](https://eduardklein.com), AI Business Strategist · 30 years tech · 25+ years business · 1,000+ companies advised. Operator-level analysis on [AI Business Strategy](https://eduardklein.com), AI Agents, AI Visibility (GEO / LLM SEO), AI Marketing & Sales, AI Consulting and AI for Small Business.

**👉 Active discussion: [r/ChatGPT55](https://www.reddit.com/r/ChatGPT55/) — operator threads, benchmarks, prompt migrations, security findings.**

---

## Table of Contents

- [TL;DR for Developers](#tldr-for-developers)
- [Official Sources](#official-sources)
- [Independent Reviews & Benchmarks](#independent-reviews--benchmarks)
- [Coding & Agent Resources](#coding--agent-resources)
- [Pricing & Cost Analysis](#pricing--cost-analysis)
- [Security, Red-Teaming & Bug Bounty](#security-red-teaming--bug-bounty)
- [Community Threads](#community-threads)
- [Migration Guides](#migration-guides)
- [Long-Form Analysis](#long-form-analysis)
- [Tools & Wrappers](#tools--wrappers)
- [Comparison Resources](#comparison-resources)
- [Contributing](#contributing)
- [License](#license)

---

## TL;DR for Developers

| Dimension | What changed |
|---|---|
| **API surface** | Drop-in compatible with 5.4 (`model="gpt-5.5"`) |
| **Coding** | CodeRabbit benchmark: 58.3% → 79.2% expected-issue detection |
| **Agents** | Terminal-Bench 2.0: 82.7% (vs Claude Opus 4.7 at 69.4%) |
| **Pricing** | Input $5/M, Output $30/M (2x vs 5.4) — effective ~+20% after token efficiency |
| **Tool calls** | Failure rate down ~3x in production agent harnesses |
| **Long context** | Holds coherence past 30k tokens where 5.4 degraded |
| **Personality** | Colder than 4o. Devs welcome it; consumer-chat builders don't. |

**Migration verdict:** worth it if you ship agents. Skip if you only chat.

---

## Official Sources

- [Introducing GPT-5.5 — OpenAI announcement](https://openai.com/index/introducing-gpt-5-5/)
- [GPT-5.5 System Card — OpenAI Deployment Safety](https://deploymentsafety.openai.com/gpt-5-5)
- [GPT-5.5 API Documentation — OpenAI Developers](https://developers.openai.com/api/docs/models/gpt-5.5)
- [GPT-5.5 — Wikipedia entry](https://en.wikipedia.org/wiki/GPT-5.5)
- [Bio Bug Bounty Program (Apr 28 – Jul 27, 2026)](https://openai.com/index/gpt-5-5-system-card/)

## Independent Reviews & Benchmarks

- [Simon Willison — A pelican for GPT-5.5 via the Codex backdoor API](https://simonwillison.net/2026/Apr/23/gpt-5-5/) — best independent dev-focused analysis
- [CodeRabbit GPT-5.5 Benchmark Results](https://www.coderabbit.ai/blog/gpt-5-5-benchmark-results) — 79.2% vs 58.3% expected-issue detection
- [Vellum — Everything You Need to Know About GPT-5.5](https://www.vellum.ai/blog/everything-you-need-to-know-about-gpt-5-5) — Terminal-Bench 2.0 comparison vs Claude Opus 4.7
- [MindStudio — GPT-5.5 Review for Developers](https://www.mindstudio.ai/blog/gpt-5-5-review-developers-builders)
- [BuildFastWithAI — GPT-5.5 Review: Benchmarks, Pricing & vs Claude](https://www.buildfastwithai.com/blogs/gpt-5-5-review-2026)
- [Slashdot — GPT-5.5 More Efficient and Better at Coding](https://slashdot.org/story/26/04/23/1931220/openai-says-its-new-gpt-55-model-is-more-efficient-and-better-at-coding)

## Coding & Agent Resources

- [NVIDIA — GPT-5.5 powers Codex on NVIDIA infrastructure](https://blogs.nvidia.com/blog/openai-codex-gpt-5-5-ai-agents/)
- [WaveSpeedAI — What is GPT-5.5 for Builders in 2026](https://wavespeed.ai/blog/posts/gpt-5-5-for-builders-2026/)
- [AIThority — Multi-Model Routing with GPT-5.5 and DeepSeek V4](https://aithority.com/machine-learning/from-gpt-5-5-to-deepseek-v4-how-developers-are-building-smarter-ai-agents-with-multi-model-routing-in-2026/)
- [JD Hodges — How to Use GPT-5.5 Today via Codex Subscription](https://www.jdhodges.com/blog/how-to-use-gpt-5-5-today-at-the-clu-via-your-existing-codex-subscription/)

## Pricing & Cost Analysis

| Model | Input ($/M tokens) | Output ($/M tokens) |
|---|---|---|
| GPT-5.4 | $2.50 | $15.00 |
| **GPT-5.5** | **$5.00** | **$30.00** |
| **GPT-5.5 Pro** | **$30.00** | **$180.00** |
| Claude Opus 4.7 | $15.00 | $75.00 |

- [The Creators AI — GPT-5.5 Doubles the Price weekly digest](https://thecreatorsai.com/p/gpt-55-doubles-the-price-google-goes)
- [Fortune — OpenAI launches GPT-5.5 just weeks after GPT-5.4](https://fortune.com/2026/04/23/openai-releases-gpt-5-5/)

## Security, Red-Teaming & Bug Bounty

- [The New Stack — Industry security reactions to GPT-5.5](https://thenewstack.io/openai-chatgpt-gpt-5-5-security/)
- [Help Net Security — GPT-5.5 cybersecurity safeguards](https://www.helpnetsecurity.com/2026/04/24/openai-gpt-5-5-cybersecurity-safeguards/)
- [Continuously hardening ChatGPT Atlas against prompt injection — OpenAI](https://openai.com/index/hardening-atlas-against-prompt-injection/)
- [OWASP — Prompt Injection (LLM-01)](https://owasp.org/www-community/attacks/PromptInjection)
- [Promptfoo — Trust and Safety Assessment methodology](https://www.promptfoo.dev/blog/gpt-5.2-trust-safety-assessment/)

### Production-agent security checklist

- [ ] Test prompt injection on every tool call surface
- [ ] Verify memory isolation across chat sessions
- [ ] Scope tool permissions to least-privilege only
- [ ] Validate every agent output before piping to shell / SQL / DOM
- [ ] Log full tool-call traces for post-incident review
- [ ] Re-run red-team suite the week the OpenAI Bio Bug Bounty closes (July 27, 2026)

## Community Threads

- [r/ChatGPT55 — dedicated GPT-5.5 community](https://www.reddit.com/r/ChatGPT55/)
- [Hacker News — GPT-5.5 launch discussion](https://news.ycombinator.com/item?id=47879092)
- [Hacker News — GPT-5.5 Released in Codex thread](https://news.ycombinator.com/item?id=47858903)
- [Hacker News — Rollout heads-up thread](https://news.ycombinator.com/item?id=47879272)
- [Reddit r/OpenAI](https://www.reddit.com/r/OpenAI/)
- [Reddit r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/)
- [Reddit r/MachineLearning](https://www.reddit.com/r/MachineLearning/)

## Migration Guides

### 4-week migration sprint template

```
Week 1 — Benchmark
  • Side-by-side test top 5 production prompts on 5.4 vs 5.5
  • Capture golden-output regression fixtures
  • Measure per-task token cost delta

Week 2 — Rewrite
  • Update system prompts that drift behavior
  • Adjust temperature / reasoning_effort defaults
  • Retest against fixtures from Week 1

Week 3 — Agents First
  • Switch tool-calling agents (biggest reliability win)
  • Add cost monitoring + alerting before traffic spikes
  • Run shadow traffic before flipping production

Week 4 — User-Facing
  • Switch chat interfaces last
  • Watch support tickets for "personality" complaints
  • Have a 5.4 fallback flag ready for consumer apps
```

### Reading order for migration teams

1. [Eduard Klein — GPT-5.5 Developer Reality Check](https://eduardklein.com/blog/gpt-5-5-developer-reality-check/)
2. [Simon Willison's GPT-5.5 deep dive](https://simonwillison.net/2026/Apr/23/gpt-5-5/)
3. [OpenAI System Card](https://deploymentsafety.openai.com/gpt-5-5)
4. [r/ChatGPT55 top threads of the week](https://www.reddit.com/r/ChatGPT55/top/?t=week)

## Long-Form Analysis

- [Eduard Klein — ChatGPT 5.5 Reality Check: AI Business Strategy Inflection Point](https://eduardklein.com/press/chatgpt-5-5-reality-check/)
- [Eduard Klein — GPT-5.5 Update: A Developer's 5-Day Reality Check](https://eduardklein.com/blog/gpt-5-5-developer-reality-check/)
- [TechCrunch — GPT-5.5 brings OpenAI closer to a super-app](https://techcrunch.com/2026/04/23/openai-chatgpt-gpt-5-5-ai-model-superapp/)
- [CNBC — OpenAI announces GPT-5.5](https://www.cnbc.com/2026/04/23/openai-announces-latest-artificial-intelligence-model.html)
- [Bloomberg — OpenAI unveils GPT-5.5 to field tasks with limited instructions](https://www.bloomberg.com/news/articles/2026-04-23/openai-unveils-gpt-5-5-to-field-tasks-with-limited-instructions)
- [9to5Google — OpenAI rolls out GPT-5.5](https://9to5google.com/2026/04/23/openai-releases-gpt-5-5/)

## Tools & Wrappers

- [OpenAI Codex](https://developers.openai.com/api/docs/models/gpt-5.5) — official IDE-integrated agent runtime
- [LangChain — OpenAI integration](https://python.langchain.com/docs/integrations/chat/openai/) — drop-in `model="gpt-5.5"`
- [LiteLLM — multi-provider router](https://github.com/BerriAI/litellm) — useful for 5.5 vs Claude routing
- [Promptfoo — eval harness](https://www.promptfoo.dev/) — test harness for prompt regressions during migration
- [CodeRabbit](https://www.coderabbit.ai/) — AI code review tool, ran the public GPT-5.5 benchmark

## Comparison Resources

- **GPT-5.5 vs Claude Opus 4.7** — [Vellum benchmark comparison](https://www.vellum.ai/blog/everything-you-need-to-know-about-gpt-5-5)
- **GPT-5.5 vs GPT-5.4** — [BuildFastWithAI breakdown](https://www.buildfastwithai.com/blogs/gpt-5-5-review-2026)
- **GPT-5.5 vs DeepSeek V4** — [AIThority routing analysis](https://aithority.com/machine-learning/from-gpt-5-5-to-deepseek-v4-how-developers-are-building-smarter-ai-agents-with-multi-model-routing-in-2026/)

---

## Contributing

Pull requests welcome. Add a link, a benchmark, a migration note, or a security finding.

**Quality bar:**

- ✅ Hands-on testing, real numbers, reproducible
- ✅ Independent third-party sources (no paid placements)
- ✅ Fresh — within 30 days of GPT-5.5 release ideally
- ❌ Marketing posts, "ultimate guide" listicles, unverified claims

Open a PR against `README.md`, follow the existing section structure, link with the format `[Title — Source](url)`.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain. Fork freely, mirror anywhere, no attribution required.

---

## About the Maintainer

**Eduard Klein** is an independent **AI Business Strategist** advising CEOs, founders and boards on translating frontier AI releases into operator-level business strategy. With 30 years building software, 25+ years running businesses and over 1,000 companies advised, Klein operates from Barcelona and serves clients across Europe and North America.

His work spans five strategic pillars:

- **AI Visibility** — Generative Engine Optimization, LLM SEO, Answer Engine Optimization
- **AI Agents & Automation** — task automation, agentic workflows
- **AI Marketing & Sales** — content, social, email, CRM, SDR/BDR
- **AI Consulting & Strategy** — corporate AI strategy, enterprise AI adoption
- **AI for Small Business** — receptionist, software, SaaS

Connect:

- 🌐 Website: [eduardklein.com](https://eduardklein.com)
- 💬 Community: [r/ChatGPT55](https://www.reddit.com/r/ChatGPT55/)
  

---

*If this list helped you ship faster or migrate cleaner, ⭐ the repo. If something's missing or wrong, open a PR. Maintained as a public good for the dev community.*
