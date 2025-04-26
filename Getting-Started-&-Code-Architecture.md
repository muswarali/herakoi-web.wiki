# 📘 Getting Started & Code Architecture
This page explains:

* How the app works (UX/Flow)
* Important files and their roles
* Main methods and logic
* Understanding features clearly

## 🖼️ 1. How Herakoi App Works (User Experience)
* Upload Background: User uploads an image which becomes the visual background.

* Initialize Audio: User must click Initialize Audio (because browsers block sound without user interaction).

* Webcam Hidden View: The webcam is activated silently and mirrored (hidden webcam feed, but landmarks drawn).

* Right Hand Only: MediaPipe detects only the right hand (mirrored correction applied).

* Index Finger Tracking: Only the index fingertip (landmark 8) is tracked.

* Color Sonification:
> *  Wherever the fingertip is placed on the background image, the app reads the pixel color under it.
> *  Pixel color (Hue) is mapped to pitch, and (Value/Brightness) to volume.

* Sound Output: Using Tone.js, real-time musical notes are played based on your fingertip's color location.


## 📁 2. Project Structure and Main Files

| File                        | Purpose                                                      |
|------------------------------|--------------------------------------------------------------|
| src/App.js                   | Main app container. Combines webcam, canvas, controls, and hooks. |
| src/components/Header.js     | MUI AppBar with app title.                                   |
| src/components/Controls.js   | Upload image button and Initialize Audio button.             |
| src/components/CanvasDisplay.js | Hidden webcam and canvas for drawing hand landmarks.      |
| src/hooks/useHandDetection.js | Handles all hand detection, background drawing, and sonification logic. |
| src/theme.js                 | Material UI custom theme (colors, font, border-radius).      |
| public/index.html            | React app entry point.                                       |



## 🔍 3. Main Methods and Their Logic
| Method                | What It Does                                                                            |
|------------------------|-----------------------------------------------------------------------------------------|
| initializeAudio()      | Starts Tone.js audio context and creates a Synth                                        |
| handleImageUpload()    | Uploads and reads background image file                                                  |
| drawBackgroundImage()  | Draws the uploaded image onto canvas                                                     |
| rgbToHsv()             | Converts pixel color from RGB to HSV (Hue, Saturation, Value)                            |
| handleSonification()   | Reads fingertip position, extracts color, maps color to sound                           |
| onResults()            | Handles MediaPipe's detection output (filters right hand, draws hand, triggers sound)   |


## 🛠️ 4. Important Logic
* Right Hand Correction: Because webcam view is mirrored (scaleX(-1)), when MediaPipe says Left, it actually means user's right hand. We fix that:



```javascript
const correctedHandedness = handedness === 'Left' ? 'Right' : 'Left';
```

* Index Fingertip Only: We focus only on landmark 8 (landmarks[8]) to detect fingertip.
* Sound Mapping:
> * Hue → Pitch (Higher color hue = higher musical note)
> * Value → Volume (Brighter colors = louder sound)

```javascript
const pitch = Tone.Frequency(hsv[0] / 2 + 60, 'midi').toNote();
const volume = hsv[2] / 255;
```

## 🎯 5. Features Summary
| Feature               | Details                                       |
|------------------------|-----------------------------------------------|
| Image upload           | Any JPG/PNG as background                    |
| Right hand only        | Left hand is ignored                         |
| Index finger sonification | Color to sound mapping                   |
| Clean MUI interface    | Simple UX for easy use                        |
| Auto-scaling background| Resizes background image to canvas           |

## 🌍 Future Enhancements
* Multi-hand support (left and right separately)
* Visualizing fingertip path
* Preset musical modes (e.g., minor scale, major scale)
* Improved mobile responsiveness
* Adding audio effects (delay, reverb)
