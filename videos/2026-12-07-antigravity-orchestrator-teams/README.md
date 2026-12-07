# I tested every Antigravity Orchestrator team so you don't have to

<a href="https://www.youtube.com/watch?v=yo12aLljVyY"><img src="https://i.ytimg.com/vi/yo12aLljVyY/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it's about:** Google Antigravity's Custom Orchestrator lets one model plan the job and another build it. I tried all 11 teams on real apps to find which setup to use for which kind of work, and what each one costs your limit.

**Who it's for:** anyone using Antigravity on Google AI Pro or Ultra who wants faster builds without burning their limit.

## How to set it up

1. Open **Settings → Models**, then scroll down to **Orchestrator Settings**.
2. **Top box = the planner.** Choose Gemini 4 Neon, Gemini 4 Carbon or Claude Opus 5.5.
3. **Bottom box = the builder.** Choose Gemini 4 Hydrogen, Gemini 4 Neon or Claude Sonnet 5.5.
4. Each one has its own thinking level.
5. The builder you pick applies to every chat. To change the planner for just one chat, hover over **Orchestrator** in the model picker.
6. Want one model on its own? Pick that model instead of Orchestrator.

## What I found

- **Every team got every check right.** The real difference was time.
- **Hydrogen on its own was the fastest** for clear, simple jobs.
- **Google's default (Neon plans, Hydrogen builds) was about a third faster than Neon on its own**, with the same right answers.
- **Any team with Carbon as the planner was the slowest.** Carbon thinks the whole job through before anything gets built.
- **Teams with Claude Sonnet as the builder wrote many more tests** to check their own work, but used much more of the limit.

## Which team to use

| Your job | Team |
|---|---|
| Most everyday work | Neon plans, Hydrogen builds, both on high (Google's default) |
| A quick, clear job | Hydrogen on its own |
| When extra care is worth the limit | A Claude builder |

**My default:** Neon plans and Hydrogen builds, both on high. One build used about 1% of my 5-hour Gemini limit.

## What it costs

- Orchestrator is on Google AI Pro and Ultra. The Claude options need a paid Pro plan.
- The Claude models use a separate limit from Gemini. One build with Claude Opus planning and Claude Sonnet building took around 10% of that 5-hour limit.

## One more tip

If you think of something while it's building, just type it. Your message waits in a queue and goes in when the build is done, so it doesn't break what's running. You can change this in Settings under queued messages.

## Official links

- [Google Antigravity download](https://antigravity.google/download)
- [Choosing a model, including Orchestrator](https://antigravity.google/docs/models#orchestrator)

**Related video:** [Antigravity rate limit: 5 fixes](../2026-12-05-antigravity-rate-limit/)
