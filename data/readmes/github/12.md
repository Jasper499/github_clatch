# C++ 3D Styles

**[Browse all 630 styles on ChatGPT Sites](https://cpp-3d-styles.petergostev.chatgpt.site/)** · [Explore 15 longer films](films/README.md) · [Watch the 20-second demo](https://github.com/petergpt/cpp-3d-styles/releases/download/v1.0.0/demo.mp4)

Coding agents are surprisingly good at making 3D films with C++. They can model a scene, light it, animate it and render every frame. Because the scene is code, you can change the timing of one movement and keep everything else in the shot.

Each style comes with a six-second film, a short recipe for the look and the C++ that made it.

[![The style viewer zooms in on a rainy street. A tram passes and its headlamp ripples across the road.](docs/viewer.webp)](https://github.com/petergpt/cpp-3d-styles/releases/download/v1.0.0/demo.mp4)

## Inside the films

[**Night Shift · 13 short films**](films/night-shift/README.md) runs for 23 minutes and 44 seconds. In one film a conductor has to keep the orchestra together while somebody unwraps a sweet. In another, a dog chases a ball through five paintings. [Pick a film](films/night-shift/README.md#the-films) to download the MP4, find a shot in the edit and see the C++ that draws it and plays the score.

[<img src="films/night-shift/film02/frame.jpg" width="32%" alt="Automatic. A hotel floor polisher is surrounded by autumn leaves.">](films/night-shift/film02/README.md) [<img src="films/night-shift/film11/frame.jpg" width="32%" alt="Bread. A scored loaf steams on the baker’s table.">](films/night-shift/film11/README.md) [<img src="films/night-shift/film16/frame.jpg" width="32%" alt="The Trespasser. A wire walker crosses high above Manhattan.">](films/night-shift/film16/README.md)

[**Twelve Steps from the Sea**](films/twelve-steps-from-the-sea/README.md) follows Mei back to Hong Kong at ninety with a map she drew at seven. The sea has moved. Explore all 20 shots, the camera moves and the score. You can render the night market with sound on a Mac or Linux machine.

[**Parkour**](films/parkour/README.md) reconstructs a five-shot sequence from WWDC24. The picture turns from full colour to clay and architectural linework while the camera keeps moving. Build both versions in C++. The optional 4K comparison uses a local copy of the original clip.

## Make a film with your agent

Give your agent the link and a story. Try this prompt or swap in your own idea.

```text
Open https://github.com/petergpt/cpp-3d-styles
Read AGENTS.md and follow the Code to Video (C++) skill.

Make a 12-second film. The last ferry has just left. We see its
lights receding in a puddle on the pier. A bicycle wheel rolls
up and stops. Hold for a beat. The lights come back.

Suggest up to three styles and recommend one. Once I choose,
adapt its C++ to this story. Test the reflection in motion,
render and review the film, then give me the MP4 and editable C++.
```

## What the agent does

1. **Finds a look.** It suggests a few styles and explains how each would change the feel of the film.
2. **Builds your scene.** Say you pick **#503 · Wet streets at night**. The agent studies the code behind the tram’s reflection in the demo above and adapts it to the ferry lights on the pier.
3. **Tests the shot in motion.** It renders a short preview. Can you tell the ferry is coming back without ever seeing the boat?
4. **Finishes the film.** It renders the frames, assembles the MP4, reviews the result and gives you the code so you can direct another take.

Already have a look in mind? Pick a clip in the [viewer](https://cpp-3d-styles.petergostev.chatgpt.site/), click **Copy recipe** and paste it into your prompt instead of asking for suggestions.

## The skill and the library

- **[Code to Video (C++) skill](skills/code-to-video-cpp/SKILL.md)** guides the agent through choosing a style, adapting the code and reviewing the film. [Download the skill (33 MB)](https://github.com/petergpt/cpp-3d-styles/releases/download/v1.0.0/code-to-video-cpp.zip) to attach it to a chat.
- **[Style library](https://cpp-3d-styles.petergostev.chatgpt.site/)** lets you watch all 630 films and copy their recipes. [Download the offline library (1.1 GB)](https://github.com/petergpt/cpp-3d-styles/releases/download/v1.0.0/cpp-3d-styles.zip) to keep the films, skill and source code together.

[Agent instructions](AGENTS.md) · [Render a frame yourself](docs/maintainers.md#render-a-frame-yourself)

## Licence

The [MIT licence](LICENSE) covers the code, viewer, skill, recipes, examples, documentation and [original films, frames and soundtracks](films/README.md#licence). Include the copyright and permission notice when distributing copies or substantial portions. Third-party material, including Apple’s footage and audio, is excluded.

The [earlier MIT-0 grant](https://github.com/petergpt/cpp-3d-styles/blob/eaf95cbd064ae80239eb92606503886857b27d9c/LICENSE) remains available for the material previously released under it.
