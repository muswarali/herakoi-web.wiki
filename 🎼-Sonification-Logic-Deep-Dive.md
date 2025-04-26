# 🎼 Sonification Logic Deep Dive
This page explains in detail how the fingertip color is converted into musical notes using Tone.js.

## 🎯 1. Overview
* Capture fingertip position on the canvas

* Extract pixel color (RGB) at fingertip location

* Convert RGB to HSV (Hue, Saturation, Value)

* Map Hue to Pitch and Value (Brightness) to Volume

* Play Sound using Tone.js Synth

## 🧠 2. Detailed Logic Flow
| Step | What Happens                                       | Code Part                                        |
|------|----------------------------------------------------|--------------------------------------------------|
| 1    | Webcam feed analyzed by MediaPipe Hands            | useHandDetection.js                              |
| 2    | Only the right hand is processed                   | correctedHandedness === 'Right'                  |
| 3    | Only index fingertip (landmark 8) is read           | const fingertip = landmarks[8];                  |
| 4    | Canvas pixel color at fingertip position extracted | ctx.getImageData(x, y, 1, 1).data                 |
| 5    | Color converted from RGB to HSV                    | rgbToHsv(r, g, b)                                |
| 6    | Hue mapped to musical pitch                        | Tone.Frequency(hue / 2 + 60, "midi").toNote()     |
| 7    | Brightness (Value) mapped to volume                | volume = hsv[2] / 255                            |
| 8    | Synth plays the note with calculated pitch and volume | synth.triggerAttackRelease(pitch, '8n', undefined, volume) |


## 🎨 3. Color to Sound Mapping
| Pixel Color                 | Sound Property                                   |
|------------------------------|--------------------------------------------------|
| Hue (0°-360°)                | Controls Pitch (C4 to C6 musical range)          |
| Value (Brightness 0-100%)    | Controls Volume (soft to loud)                  |

### 🎵 Hue → Pitch Example
| Color Hue  | Approx. Color | Mapped Pitch   |
|------------|---------------|----------------|
| 0°         | Red           | C4 (Middle C)   |
| 60°        | Yellow        | E4              |
| 120°       | Green         | G4              |
| 180°       | Cyan          | B4              |
| 240°       | Blue          | D5              |
| 300°       | Magenta       | F5              |

## 🎛️ 4. Important Code Snippets
Extracting Pixel Color:

```javascript
const pixelData = ctx.getImageData(
  fingertip.x * canvas.width,
  fingertip.y * canvas.height,
  1, 1
).data;
const [r, g, b] = pixelData;
```

Mapping Color to Sound:
```javascript
const hsv = rgbToHsv(r, g, b);
const pitch = Tone.Frequency(hsv[0] / 2 + 60, 'midi').toNote();
const volume = hsv[2] / 255;
synth.triggerAttackRelease(pitch, '8n', undefined, volume);
```


## 🎯 5. Summary
* The brighter and more colorful the pixel your finger points to, the higher and louder the sound.

* Darker or less saturated areas produce softer or lower-pitch notes.

* This creates an interactive musical painting experience where movement and color control the sound.

## ✨ Future Enhancements (Sonification)
* Different musical scales (minor, pentatonic, etc.)

* Dynamic pitch bending based on movement speed

* Stereo effects based on X-axis position

* Harmonizing multiple fingers


