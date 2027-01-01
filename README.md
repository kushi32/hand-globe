<div align="center">

![banner](assets/banner.svg)

# 🌍 Hand Globe

Hold the Earth in your hand using your webcam.

![demo](demo.gif)

**[Try it live](https://kushi32.github.io/hand-globe/)**

</div>

<details>
<summary><b>gestures</b></summary>

- ✋ Open hand: globe appears above your palm
- 🤏 Pinch: resize the globe
- ✊ Fist: hide the globe
- ↔️ Tilt your hand: spin the globe
- 👉 Poke with your other hand: switch planet (Earth → night → Moon)
- ✨ Stars orbit the globe and burst when you switch planets

</details>

<details>
<summary><b>built with</b></summary>

- [MediaPipe Hand Landmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) for hand tracking
- [Three.js](https://threejs.org/) for 3D rendering

</details>

## how to run

1. open the live demo linked above
2. allow camera access when the browser asks
3. hold an open hand up to the webcam so the globe appears above your palm

to run it locally, serve this folder (for example `python -m http.server`) and open the page in your browser, since webcam access needs a secure context. good lighting and keeping your whole hand in frame make tracking much steadier.
