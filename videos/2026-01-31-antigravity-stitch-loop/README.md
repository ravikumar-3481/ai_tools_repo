# Antigravity + Stitch: the loop that builds a whole site

<a href="https://www.youtube.com/watch?v=AUNzWyjYIi0"><img src="https://i.ytimg.com/vi/AUNzWyjYIi0/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Google Stitch is an AI design tool. Its agent skills let Google Antigravity design, build and check a whole multi-page site in a loop, page after page, while you watch.

**Who it's for:** product people and founders who want a site or app screens without a designer.

## How to set it up

1. Open Stitch, go to **Settings**, and click **Create API key**. Copy it.
2. In Antigravity, open the agent's menu (the three dots) → **MCP servers** → Stitch → **Configure**, paste the key, and refresh.
3. Test it: ask the agent to list your Stitch projects.
4. Add the Stitch agent skills from Google's GitHub (link below): `design-md`, `stitch-loop`, `enhance-prompt` and `react-components`.

## The two prompts I used

First, capture your design style from a project you like:

```
Use the style of my Stitch project <project name> and create a DESIGN.md file for me.
```

Then let the loop build:

```
Use the stitch-loop skill. Read its SKILL.md, follow its instructions, and use the Stitch MCP to generate the UI.
```

Approve the plan, and if it can't find the Stitch MCP server, tell it the server's name.

## Official links

- [Stitch](https://stitch.withgoogle.com)
- [Stitch agent skills (GitHub)](https://github.com/google-labs-code/stitch-skills)
- [Stitch MCP setup docs](https://stitch.withgoogle.com/docs/mcp/setup)

**Related video:** [Stitch CLI + Loop](../2026-10-25-google-stitch-cli-and-loop/)
