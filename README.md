# Stickmanify

Turns a video of a person into a stickman animation. Made by HackOSS, part of the NTU Open Source Society.

This repository holds the website, in [`frontend`](frontend). The other parts:

| Part | Repository |
| --- | --- |
| GPU worker that makes the animation | [hackoss-workflow-serverless](https://github.com/HackOSS-Stickmanify/hackoss-workflow-serverless) |
| Model training setup | [Comfy-Lora-Train-Stickmanify](https://github.com/HackOSS-Stickmanify/Comfy-Lora-Train-Stickmanify) |
| Training experiments (see the branches) | [Video-Model-Dev](https://github.com/HackOSS-Stickmanify/Video-Model-Dev) |
| Backend and queue worker | Private for now |

## Run the website

```sh
cd frontend
cp .env.example .env
npm install
npm run dev
```
