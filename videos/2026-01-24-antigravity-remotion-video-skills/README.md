# Antigravity + Remotion: make videos by writing a prompt

<a href="https://www.youtube.com/watch?v=l5L3iZzk408"><img src="https://i.ytimg.com/vi/l5L3iZzk408/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Remotion is a tool that makes videos from code. Its agent skill teaches Google Antigravity how to write that code for you, so you describe the video in plain English and the agent builds it.

**Who it's for:** creators and marketers who want intros, explainers or animated clips without a video editor.

## How to set it up

1. Install Google Antigravity (link below) and open a new, empty folder for the project.
2. In the terminal, run the create command shown on remotion.dev.
3. When it asks: choose **Blank**, say **yes** to Tailwind, and **yes** to agent skills. The Remotion best-practices skill gets installed for Antigravity.
4. Install the dependencies (`npm i`), then start the preview (`npm run dev`). A blank editor opens in your browser.
5. Make a folder `public/assets` and put your own images in it (your photo, your logo).

## The prompt, in short

Point the agent at the skill and describe the video scene by scene:

```
Read the Remotion skills in this project. Create a cinematic YouTube intro for my channel.
Use the images in public/assets. Do not generate new images.
Scene 1: dark blue gradient background, my photo with a slow zoom.
Scene 2: the channel name animates in.
Scene 3: end on "Subscribe".
Keep it about 15 seconds.
```

Approve the plan it shows you, let it build, then run `npm run dev` again to watch the result. You can render it to a video file from the same editor.

## Tips

- Know what you want before you prompt. A scene-by-scene description works far better than "make me a cool intro".
- Use your own images so it doesn't invent new ones.
- Change the prompt and run again to build up new versions step by step.

## Official links

- [Remotion](https://remotion.dev)
- [Google Antigravity](https://antigravity.google)
