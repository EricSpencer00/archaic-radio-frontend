## Vibe Coded Radios

A prompt only shows what a model can do if you can compare the results. This repo runs one radio-player prompt through four models and keeps each single-file front end, so the outputs can be opened and compared side by side.

- **Four outputs, one prompt.** Claude Haiku 4.5, Claude Opus 4.5, a second Opus 4.5 run with a reprompt, and ChatGPT Web.
- **Single-file.** Each front end is one HTML file in `src/`, with no build step.
- **Working controls.** Buttons and sliders respond, though no real audio plays.
- **Screenshots.** `out/` holds a screenshot of each output.

## Run it

```sh
python3 -m http.server 8000 --directory src
# open http://localhost:8000/Opus-4dot5.html
```

All prompts had this attached screenshot:
![target.PNG](target.PNG)

### Claude Haiku 4.5:
```
make this radio frontend using any components necessary. make it frontend functional (ie it doesn't have to hook up to real music but the buttons and sliders need to click and move)
```

![out/haiku-4dot5.png](out/haiku-4dot5.png)

### Claude Opus 4.5:
```
Copy this component exactly and create it using any open source components necessary. Output the result as Opus-4dot5.html, openable via browser
```

![out/opus-4dot5.png](out/opus-4dot5.png)

Continued prompt with Haiku 4.5:
```
create a new html file based off of Opus that uses this implementation but is more faithful to the original image with blurred and rounded edges
```

![out/opus-reprompt.png](out/opus-reprompt.png)

### ChatGPT Web:
```
give me a one file index.html demo for this screenshot

frontend only with movable components
```
![out/chatgpt-web.png](out/chatgpt-web.png)