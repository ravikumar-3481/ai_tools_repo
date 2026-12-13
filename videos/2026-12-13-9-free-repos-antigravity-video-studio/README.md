# 9 free GitHub repos that turn Google Antigravity into a video studio

**What it's about:** I installed nine free GitHub repos in the Antigravity CLI and made something real with each one: a 3D object that takes itself apart, a stickman story, sound effects, a chart video, a promo, an explainer and more. Then I gave Antigravity one prompt and it made a full YouTube Short by itself.

**Who it's for:** anyone who needs short videos for work and doesn't want to open a design or editing app.

## How to set it up

Everything runs in the Antigravity CLI (`agy`), which lives in your terminal. You sign in with your Google account.

To install any of the nine tools, copy its GitHub link, paste it into Antigravity and say:

```
Install this and get it working: <paste the GitHub link here>
```

Twice something broke during my installs, and both times Antigravity found the problem and fixed it.

## The 9 tools

| | Tool | What it's for |
|---|---|---|
| 1 | [Cutaway](https://github.com/Nyxera0x/cutaway) | The 3D one: rebuilds an object from one photo and takes it apart on camera |
| 2 | [Stickman Video Director](https://github.com/kaomei/stickman-video-director) | The story one: plans and makes a short stickman video scene by scene |
| 3 | [earshot](https://github.com/Leonxlnx/earshot) | The sound one: listens to sound and makes sound effects in code |
| 4 | [rea-video](https://github.com/JuneYaooo/rea-video) | The study one: takes a video apart shot by shot so you can learn how it was made |
| 5 | [HyperFrames](https://github.com/heygen-com/hyperframes) | The numbers one: builds a video like a web page and turns it into an MP4 |
| 6 | [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | The promo one: product videos with a big library of camera moves |
| 7 | [brag](https://github.com/latent-spaces/brag) | The recap one: a short video about something you built |
| 8 | [anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | The teacher one: a narrated explainer on one topic |
| 9 | [OpenMotion](https://github.com/nexu-io/openmotion) | A whole studio: remakes a video you like, or one of its templates, with your own content |

Use rea-video to learn from videos, not to copy someone else's.

## The prompts I used

**The 3D one (Cutaway):**

```
Build the San Francisco cable car from this photo as a 3D object that takes itself apart, check it against the photo, and film a 10-second version with sound.
```

**A full Short in one prompt: the 3D explainer**

```
Make a 30-second vertical YouTube Short (1080x1920, MP4 with sound) in the style of a viral 3D animated explainer: why airplane windows are round. Start on a 1950s jet airliner with square windows flying high above the clouds. Show the cabin air pushing outward with a label "about 8 psi". Make red stress lines glow brighter and brighter at the sharp corners of a square window until a crack appears and lights up red, labelled "metal fatigue". Then show the same window with rounded corners: the stress spreads evenly around the curve in calm blue and nothing cracks. End inside a modern cabin on Shanaya looking out of a round window at a sunset over the clouds. Use a calm narrator voice that runs free on this Mac, big word-by-word captions, background music and sound effects (a whoosh, a creak, a crack, a soft ding at the end). Use the free tools already installed here, for example HyperFrames to build and render it, earshot for sound effects and three.js for the 3D. Before you finish, watch your own Short frame by frame and fix anything that looks wrong. Every fact must be true; if you are unsure of one, say so. Save the final MP4 in this folder as short-a-airplane-windows.mp4.
```

**A full Short in one prompt: the cartoon story**

```
Make a 30-second vertical YouTube Short (1080x1920, MP4 with sound) in a warm retro 2.5D cartoon style with thick outlines and grainy colours, like the viral cartoon story Shorts: Shanaya is at a grocery checkout with a full cart, taps her phone to pay, and the screen shows 1% battery. Show the battery icon draining in big close-ups, the queue behind her getting longer (count it up from 3 to 7 people), Jyoti behind her raising an eyebrow, and the cashier waiting. The phone dies. Shanaya slowly pulls out a crumpled paper bill from her pocket, the whole queue cheers, and it ends on a freeze frame with the caption "always carry cash". Use a narrator voice that runs free on this Mac, big word-by-word captions, playful music and sound effects (beeps, a groan, a cheer). Use the free tools already installed here. Before you finish, watch your own Short frame by frame and fix anything that looks wrong. Save the final MP4 in this folder as short-b-checkout.mp4.
```

Both Short prompts follow the same three parts: **the story** scene by scene, **the look** (a viral 3D explainer, a retro cartoon), and one line asking it to **check its own work** frame by frame.

## What I found

- Both Shorts came out on the first try, with no follow-up messages, in about 22 minutes each.
- Before handing the 3D one over, Antigravity watched its own Short, caught the camera going through the plane's wing, and fixed it.
- The free voices it picked said "Shanaya" and "Jyoti" a little wrong. The captions spelled them right.
- Of the nine tools, OpenMotion looked the best in my own scoring. If you install just one, make it that one.

## What it costs

All nine tools are free and open source. I ran everything in the Antigravity CLI on my Google AI Pro plan.

## Official links

- Google Antigravity: https://antigravity.google
- HyperFrames docs: https://hyperframes.heygen.com/introduction

**Related video:** [10 GitHub repos you need with Antigravity](../2026-12-06-10-github-repos-for-antigravity/)
