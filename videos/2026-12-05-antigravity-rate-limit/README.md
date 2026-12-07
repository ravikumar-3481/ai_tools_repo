# Google Antigravity rate limit: 5 fixes that saved me 4X

<a href="https://www.youtube.com/watch?v=Xj8qsdO79SU"><img src="https://i.ytimg.com/vi/Xj8qsdO79SU/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it's about:** the same job in Google Antigravity can use 3 to 5 times more of your limit just because of how the chat is set up. These are the five problems people hit most, and the fix for each.

**Who it's for:** anyone on Google AI Pro or Ultra who keeps running out of their 5-hour or weekly Antigravity limit.

## The one idea behind every fix

Every message you send re-sends the whole chat from the top: Antigravity's own instructions, your rules (like `gemini.md`), every earlier message, then your new one. Gemini remembers the start of that request for a while (this is called caching) and charges much less for the part it remembers. But it only remembers it if the start is exactly the same as last time.

So the rules are simple:

1. If anything near the top of the chat changes, everything after it is read again at full price.
2. Caching kicks in on its own once the shared start is big enough. You can't switch it on.
3. The first message of a new chat always costs full price.
4. Every model has its own memory. Switching models mid-chat starts that model cold.
5. Caching only helps with reading. Thinking and writing are never discounted.

## The 5 fixes

| Problem | Fix |
|---|---|
| Hitting the 5-hour limit | Check what's eating it, and lower your thinking level for small jobs |
| Long, slow chats | Stay in the same chat for the same job, and don't paste big things in |
| Automatic compact at the worst time | Compact yourself, and say what to keep |
| Switching models mid-chat | Let Orchestrator do the switching |
| A messy `gemini.md` | Keep it short, and put nothing in it that changes every day |

## Commands and settings

| What | Where |
|---|---|
| See how much of your limit is left | `/usage` in the CLI. In the app: Settings |
| See what's taking up each request | `/context` in the CLI |
| Set the thinking level (low, medium, high, extra) | `/effort` in the CLI |
| Turn off tools you don't use | Customizations → Installed (do it between chats, not during one) |
| Point at a file instead of pasting it | Type `@` and the file name, or select lines and press Cmd+L (Ctrl+L on Windows) |
| Ask a side question that stays out of the chat | `/btw` then your question |
| Undo a wrong turn | Hover over the message → Undo to this point |
| Rules you only need sometimes | One rule file per topic in the rules folder, trigger set to Model Decision |

## The compact prompt I used

```
/compact keep the key decisions, the file paths, and the failing tests, then do the next step
```

This works in the CLI. The app chat can't run `/compact`.

## What to put in gemini.md

- **Yes:** how you like to work and your project's rules. Things that don't change.
- **No:** today's date, a to-do list, anything that changes every day. Put those in a separate file.
- **Keep it short.** It should fit on one screen.

## What it costs

Nothing extra. These are settings and habits. You need a Google AI Pro or Ultra plan for the 5-hour limit and Orchestrator.

## Official links

- [Google Antigravity docs](https://antigravity.google/docs/home)
- [Choosing a model, including Orchestrator](https://antigravity.google/docs/models#orchestrator)
- [Gemini API context caching](https://ai.google.dev/gemini-api/docs/caching)
