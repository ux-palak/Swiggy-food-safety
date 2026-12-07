# 🍔 Swiggy Food Ordering – Mobile UI Prototype

> A pixel-faithful, interactive **mobile web prototype** of a food-ordering flow with a **kitchen hygiene score** feature. Single HTML file, zero build step, zero dependencies.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Overview

This project is a mobile-first UI prototype that walks through a complete food-ordering journey:

1. **Home / search** – tap to search for food
2. **Loading state** – skeleton/pulse animation
3. **Results** – restaurant list
4. **Restaurant page** – menu with items
5. **Kitchen Hygiene sheet** – a bottom-sheet modal showing:
   - Hygiene score out of 100 (good and poor variants)
   - Score breakdown: Licence, Photos, Reviews
   - Kitchen photos carousel (swipeable, scrollbar hidden)
   - FSSAI licence validity
   - Customer hygiene ratings

Two restaurants demonstrate both states:
- **The Sandwich Factory** – excellent hygiene (98/100)
- **Dinosaur's Pizza** – questionable hygiene (12/100)

## 📸 Screenshots

| Home | Results | Restaurant |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-home.png" width="220"> | <img src="docs/screenshots/02-results.png" width="220"> | <img src="docs/screenshots/03-restaurant.png" width="220"> |

| Hygiene (good) | Hygiene (poor) |
|:---:|:---:|
| <img src="docs/screenshots/04-hygiene-good.png" width="220"> | <img src="docs/screenshots/05-hygiene-bad.png" width="220"> |

## 🚀 Live Demo

After enabling GitHub Pages (see below), your demo will be at:

```
https://<your-username>.github.io/<repo-name>/
```

Best viewed on a phone, or in desktop browser DevTools with a mobile viewport.

## 🕹️ How to Use the Prototype

- Tap the **search bar** on the home screen to start
- Pick a restaurant (**Sandwich Factory** or **Dinosaur's Pizza**)
- Tap the **hygiene badge** on the restaurant page to open the bottom sheet
- Swipe the **Kitchen Photos** strip sideways
- Tap the **✕** or outside the sheet to close it
- Use the back arrow to return to results

## 🛠️ Run Locally

No install needed.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# just open index.html in your browser, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 🌐 Deploy on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*
4. Choose branch **main** and folder **/ (root)**, then **Save**
5. Wait a minute – your site goes live

## 📁 Project Structure

```
.
├── index.html            # the entire app (HTML + CSS + JS, assets inlined)
├── docs/
│   └── screenshots/      # images used in this README
├── .nojekyll             # tells GitHub Pages to serve files as-is
├── .gitignore
├── LICENSE
└── README.md
```

## 🧩 Tech Notes

- Single self-contained file; images and icons are embedded as data URIs
- Layout is designed at 590px width and scaled to the device via a CSS variable (`--s`)
- Styling generated with Tailwind CSS v4 utilities plus a small custom stylesheet
- Fonts: Plus Jakarta Sans and Figtree via Google Fonts (falls back to system fonts offline)
- Screen switching and the bottom sheet are handled by ~40 lines of vanilla JavaScript

## 🔧 Changelog

- Removed the stray border box around the score breakdown in the hygiene sheet
- Hidden scrollbars on the kitchen photos strip and the sheet, while keeping touch/mouse scrolling

## ⚠️ Disclaimer

This is an **unofficial design prototype** made for learning and portfolio purposes. It is **not affiliated with, endorsed by, or connected to Swiggy**. All brand names and trademarks belong to their respective owners. Restaurant names, scores and data shown are fictional.

## 📄 License

Released under the [MIT License](LICENSE).
