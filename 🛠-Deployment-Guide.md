# 🛠 Deployment Guide
This page explains how to deploy the Herakoi Sonification App for free using Vercel or GitHub Pages.

## ⚡ Option 1: Deploying on Vercel (Recommended)
| Step | Action                                                                 |
|------|------------------------------------------------------------------------|
| 1️⃣   | Go to https://vercel.com/import/git                                    |
| 2️⃣   | Log in with GitHub                                                     |
| 3️⃣   | Import your repository `herakoi-web`                                   |
| 4️⃣   | Vercel will automatically detect it as a React app                    |
| 5️⃣   | Click Deploy                                                           |
| 6️⃣   | Done! 🎉 Vercel gives you a live URL instantly                         |

### 🌟 Why Vercel?
* Auto-builds and deploys after every GitHub push

* Free for hobby projects

* Fast global CDN

### Required Files for Vercel

| File               | Purpose                                        |
|--------------------|------------------------------------------------|
| package.json       | Defines app dependencies and build scripts     |
| public/index.html  | React entry point                              |
| src/               | Your app code (components, hooks, etc.)        |


## 🌍 Option 2: Deploying on GitHub Pages (Manual)
| Step | Action                                      |
|------|--------------------------------------------|
| 1️⃣   | Install `gh-pages` package                |
| 2️⃣   | Update your `package.json` scripts        |
| 3️⃣   | Run deployment command                    |


### 🔥 Steps:
1. Install gh-pages
`npm install --save gh-pages`

2. Update package.json
`"homepage": "https://your-username.github.io/herakoi-web",`

> And add scripts:
```json
"scripts": {
  "start": "react-scripts start",
  "build": "react-scripts build",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

3. Deploy
`npm run deploy`

### 🔥 Example Live URL
`https://muswarali.github.io/herakoi-web/
`

## 💡 Tips for Best Deployment
* Make sure your homepage URL matches your GitHub repo name.

* Always commit and push changes before redeploying.

* Vercel automatically redeploys on push; GitHub Pages requires manual npm run deploy.



## 🏁 Final Summary

| Method         | Best For                        | Auto-deploy  | Speed      |
|----------------|---------------------------------|--------------|------------|
| Vercel         | Personal projects, live demos   | ✅ Yes       | ⚡ Fast    |
| GitHub Pages   | Documentation sites, free hosting | 🚫 No (manual) | 🐢 Slower |


