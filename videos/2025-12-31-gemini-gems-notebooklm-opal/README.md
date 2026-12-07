# Gemini Gems with NotebookLM and Opal

<a href="https://www.youtube.com/watch?v=X0ecbCwSr10"><img src="https://i.ytimg.com/vi/X0ecbCwSr10/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Gems are saved assistants in Gemini, so you don't repeat your instructions in every chat. Two upgrades made them much stronger: a Gem can use a **NotebookLM notebook** as its knowledge, and you can build **Opal** mini-apps as Gems.

**Who it's for:** anyone who keeps giving Gemini the same context again and again.

> **Note:** Google is moving Gems over to Skills. See [The end of Gems](../2026-10-18-gemini-skills-end-of-gems/) for what changes.

## The idea

1. Collect your material in **NotebookLM** first (documents, links, spreadsheets). It keeps the full text, which Gemini alone can't hold.
2. Create a Gem, and under **Knowledge** add that notebook.
3. Give the Gem a clear job and, if it needs one, a tool (Deep Research, image generation).

## Three Gems worth making (lite)

| Gem | Its job | Tool |
|---|---|---|
| Strategist | Talks through ideas using what's in your notebook | None |
| Writer | Turns an idea into a researched draft | Deep Research |
| Visual helper | Makes images in your style | Image generation |

## An Opal app as a Gem

Describe an app in plain English, like: *"Take a picture and a short text, then write a LinkedIn post and make a matching image for LinkedIn and Instagram."* It builds a small app with its own screen that you can reuse any time.

## Official links

- [NotebookLM](https://notebooklm.google.com)
