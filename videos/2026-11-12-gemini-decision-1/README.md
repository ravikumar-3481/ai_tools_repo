# Gemini Decision 1: Google's decision model

<a href="https://www.youtube.com/watch?v=N0v0sY43o7I"><img src="https://i.ytimg.com/vi/N0v0sY43o7I/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Gemini Decision 1 is a model that never writes text. You give it a message, photo, call, video or PDF plus your questions, and it answers each one with a yes or no, a pick from a list, or a score, plus how sure it is.

**Who it's for:** any team, app or agent that makes the same call again and again: sorting an inbox, checking photos, reviewing chats.

## How to use it

1. Give it the thing to judge: text, a photo, a call recording, a video or a PDF.
2. Give it your questions, and for each one the only answers allowed (yes/no, a list to pick from, or a score range).
3. Read the answers and the confidence. Send anything below your bar (say, under 60% sure) to a person.
4. When you need words (a reply, a summary), pair it with a regular Gemini model.

## Where it fits

- Is this message urgent? Which team handles it? Does it need a reply?
- Is this parcel or product damaged in the photo?
- Did the agent get a fact wrong, or break a policy?
- Should a manager listen to this call?

## What it costs

You pay only for what goes in (about 10 cents per million tokens), and nothing for the answers. There's a free tier in AI Studio.

## Official links

- [Google's launch post](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)
- [Decisions API docs](https://aistudio.google.com/docs/decisions-api)
- [Gemini Decision 1 model page](https://aistudio.google.com/docs/models/gemini-decision-1)
- [Try Doorstep Parcels](https://aistudio.google.com/apps/bundled/doorstep-parcels-qa?fullscreenApplet=true) · [Find the Zoo Keeper](https://aistudio.google.com/apps/bundled/find-the-zoo-keeper?fullscreenApplet=true) · [Speed Sketch](https://aistudio.google.com/apps/bundled/speed-sketch?fullscreenApplet=true)
- [Gemini Decision 1 on OpenRouter](https://openrouter.ai/google/gemini-decision-1)
