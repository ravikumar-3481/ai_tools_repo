# How to use Antigravity CLI better than 99% of people

<a href="https://www.youtube.com/watch?v=z0PfYBZ5z-o"><img src="https://i.ytimg.com/vi/z0PfYBZ5z-o/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Antigravity CLI (`agy`) is Google Antigravity in your terminal. One build, six levels, from your first command to a job that runs every week by itself.

**Who it's for:** anyone who wants Antigravity to run jobs on its own, even if the terminal scares you.

## Install and open it

```
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

(macOS; from the Antigravity download page.) Then go into a folder you made for this, type `agy` and press Enter. Sign in with Google, and trust only that folder.

## The commands

| Command | What it does |
|---|---|
| `/usage` | How much you have left this week (works on the free plan) |
| `/grill-me` | Reads your files, then asks you questions one at a time, with suggested answers |
| `/plan` | Writes the plan. Ctrl+R opens it, Y approves it |
| `/swarm` | Workers split the job and a verifier checks it. Alt+S opens the board full screen |
| `agy -p "your one sentence"` | Runs the whole job with no chat screen, then closes |
| `/goal` | Keeps going until the job is done and verified, and writes its own tests |
| `/diff` | Shows what changed, turn by turn. Go to a line, press C and comment |
| F6 | Talk to it out loud |

## Schedule it

Ask it to run your one-liner every Monday at 8 AM. **Read what it sets up first:** its first version gave itself permission to do anything without asking.

## What it costs

Most of this works on the free plan. Orchestrator, `/boost` and `/teamwork` need a paid plan.

## Official links

- [Download Antigravity (app and CLI)](https://antigravity.google/download)

**Related video:** [7 ways to run AI agents in Antigravity](../2026-11-21-antigravity-7-ways-to-run-agents/)
