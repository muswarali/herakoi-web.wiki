# 🎵 Welcome to the Herakoi Sonification App Wiki
 The Herakoi Sonification App is a ReactJS project that detects your right-hand index fingertip using MediaPipe Hands and transforms its position into musical notes based on the color of an uploaded background image.

## 🧠 Key Features
* 🖐️ Right-hand detection only (ignores the left hand)
* 🎯 Tracks only the index fingertip (Landmark 8)
* 🖼️ Upload background images to interact with
* 🎶 Real-time sonification using pixel color values
* 🎵 Sound synthesis using Tone.js
* 📷 Webcam integration using [React Webcam](https://www.npmjs.com/package/react-webcam)
* 🎨 Styled with Material UI (MUI) for modern look

## 🚀 Quick Start
1. Clone the Repository 
* `git clone https://github.com/muswarali/herakoi-web.git`
* `cd herakoi-web`
2. Install Dependencies 
* `npm install`
3. Start the App
* `npm start`


The app will run at [http://localhost:3000.](http://localhost:3000.)

4. Usage
* Click Initialize Audio (required by browsers for sound)
* Upload a background image
* Move your right index finger in front of your webcam
* Hear sounds based on where your finger moves on the background!

## 📦 Technology Stack

| Technology          | Usage                   |
|---------------------|--------------------------|
| ReactJS             | Frontend framework       |
| Material UI (MUI)   | Styling and layout        |
| MediaPipe Hands     | Hand landmark detection   |
| Tone.js             | Sound generation         |
| React Webcam        | Webcam feed handling      |

## 🛠 Planned Future Improvements
* Multi-hand tracking
* Different sounds for different background colors
* Visual finger trace effect
* Mobile optimization
* Dark Mode UI toggle

## 🌍 Deployment
* You can easily deploy this app to platforms like Vercel, Netlify, or GitHub Pages for free hosting.


## 📜 License
MIT License © 2025 Herakoi Team

