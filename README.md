<p align="center"><img src="docs/images/banner.png" alt="PaperPilot, a webcam-powered instrument you draw on paper"></p>

PaperPilot lets anyone with a pen, paper and a webcam draw a musical instrument and play it by tapping the page.

![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat) ![Gemini](https://img.shields.io/badge/Google-Gemini_API-4285F4?style=flat&logo=google&logoColor=white)

## Highlights

- **Up to 32 controls per AI scan.** Turn boxes into piano keys, circles into drums and triangles into marimba notes, then change the assignments in the app.
- **Up to 10 fingertips.** Play with one index finger, both index fingers or all fingertips. Mouse and keyboard input also work.
- **55 test cases** cover tap detection, shape tracing, hand tracking, audio and more.
- Play a song or a one-button runner, control a 3D bracket with paper, or pinch to manipulate a cube.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-demo.gif" alt="Animation: a drawing on paper is scanned by Gemini, every shape is labeled as an instrument, then keys and drums light up as they are tapped" /><br /><sub>Scan a drawing and tap the shapes to play.</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Play tab with a scanned sheet of piano keys, drums and triangles, and a panel listing each shape with an instrument and note menu" /><br /><sub>Change the instrument or note assigned to a shape.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Game tab in Song mode with the scanned sheet, one piano key shown as the next note, and score, streak and time counters" /><br /><sub>Play the highlighted notes in Song mode.</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="CAD tab with the scanned sheet next to a 3D bracket model and a Desk controls panel for JOY, ZOOM and HOME" /><br /><sub>Orbit, zoom and reset a 3D bracket with paper controls.</sub></td>
  </tr>
</table>

## How it works

1. The local Vite server sends a webcam frame or uploaded photo to Gemini for shape outlines and handwritten labels.
2. The browser refines the outlines against the pen strokes when they match. Shape types set default sounds, and written notes like `F#` or `Bb4` can override pitches.
3. MediaPipe tracks fingertips on the live camera feed. When a tap lands inside a control, Web Audio plays its sound.

## Run it

Use Node.js 22.12+ with npm and open the app in Chrome.

```bash
git clone https://github.com/alaapjoshi/paperpilot.git
cd paperpilot
npm install
npm run dev
```

For Gemini scanning, get a key from [Google AI Studio](https://aistudio.google.com/apikey), run `cp .env.example .env.local`, and set `GEMINI_API_KEY` in `.env.local`. Restart the server after adding the key.

Open [http://127.0.0.1:5173](http://127.0.0.1:5173), turn on the camera and take a picture of your drawing. Tap the page to play. For a camera-free demo, choose **Use a photo instead** with the [sample drawing](docs/sample/sample-drawing.jpg) or select **Try without paper**.

```bash
npm test
npm run build
npm run preview
```

## Stack

React 19, TypeScript and Vite 6 power the app. MediaPipe Hand Landmarker tracks fingertips, Web Audio plays samples and synths, and a local Node.js route calls Gemini. Vitest runs the tests and Playwright renders gallery images. See the [development notes](docs/DEVELOPMENT.md) for setup and architecture details.

## Notes

- Keep the paper and camera still after scanning. Retake the picture if either moves.
- Gemini scans send the image to Google and keep the API key server-side. Without a key, the app uses a basic offline rectangle finder.
- Faint lines and ruled paper can affect outline tracing. Regularization can distort diamonds and stars. Tap thresholds were tuned on synthetic traces and one laptop webcam setup.

## Credits and license

Alaap Joshi ([GitHub](https://github.com/alaapjoshi) · [LinkedIn](https://linkedin.com/in/alaapjoshi)) and [Aryan Acharya](https://github.com/TheAryanAnode) are credited in the original project README.

PaperPilot uses the [MIT license](LICENSE). Alexander Holm’s bundled piano samples use CC BY 3.0. See the [audio licenses](docs/AUDIO-LICENSES.md).
