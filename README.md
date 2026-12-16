# lion-project-animation

## deploy: https://animated-lion-magamed.netlify.app/

![Animated Lion image](https://github.com/AndyMagwayer/lion-project-animation/blob/main/Screenshot%202023-09-17%20075956.png)

## Separate the scene dependencies

[index.html](index.html) loads OrbitControls after Three.js and before [script.js](script.js). When moving the demo to a new preview, keep that order so the controls can use the Three.js API. If the library loads but the controls do not, inspect the separate OrbitControls request first.
