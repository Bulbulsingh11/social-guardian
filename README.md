# 🛡️ Social Guardian - Cyber Harassment Detector

**A Chrome extension that spots abusive comments on social media with AI and helps victims prepare an FIR complaint.**

![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Detoxify](https://img.shields.io/badge/AI-Detoxify-8A2BE2)
![ReportLab](https://img.shields.io/badge/PDF-ReportLab-B71C1C)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

<p align="center"><img src="extension/logo/logo-128.png" alt="Social Guardian logo" width="96"></p>

## About

Victims of online harassment often struggle to collect evidence and turn it into a formal complaint. Social Guardian runs right where the abuse happens: it reads the comments on the page you are viewing, scores each one with the Detoxify toxicity model through a local Flask API, highlights the toxic ones, and builds a formal FIR (First Information Report) style complaint from the worst comment and your saved profile.

*Built for a hackathon - Cyber Safety Track.*

## Features

- **Scan comments** on Instagram, Twitter/X, YouTube and Facebook automatically (on page load and every 10 seconds) or on demand with **Scan Now**
- **AI toxicity scoring** (0-100%) with the Detoxify `original` model, including a category label (threat, insult, severe toxicity, obscene, identity-based harassment, general toxicity)
- **On-page highlighting** of toxic comments (red for high, orange for medium) with a tooltip showing score and category
- **Popup dashboard** showing counts of toxic and moderate comments, plus backend online/offline status
- **Victim profile** (name, handle, email, platform, date of incident) stored locally in `chrome.storage.local`
- **FIR complaint PDF** generation with ReportLab, citing relevant IT Act 2000 and IPC sections
- **Settings page** for the extension

### Toxicity score scale (popup)

| Score | Level | Meaning |
|---|---|---|
| 85% - 100% | HIGH | Threatening / severe abuse |
| 60% - 84% | MEDIUM | Moderate harassment |
| 0% - 59% | LOW | Likely safe |

On the backend, a comment is flagged `is_toxic` when toxicity > 0.60, insult > 0.60 or threat > 0.50.

## Tech stack

| Layer | Technology |
|---|---|
| Chrome extension | Manifest V3, vanilla JavaScript, HTML/CSS |
| Toxicity detection | [Detoxify](https://github.com/unitaryai/detoxify) |
| Backend API | Python, Flask, Flask-CORS |
| PDF generation | ReportLab |
| Storage | `chrome.storage.local` |

## How it works

```
Social media page (Instagram / Twitter / YouTube / Facebook)
        |
        v
foreground.js  - reads comments from the page DOM
        |   POST /analyze
        v
Flask backend (backend/app.py) - Detoxify scores each comment 0.0 - 1.0
        |
        v
Results stored in chrome.storage -> popup dashboard + red highlights
        |   POST /generate_fir
        v
PDF complaint downloaded via chrome.downloads
```

### API endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Check if the backend is running |
| `POST` | `/analyze` | Analyze a list of comments for toxicity |
| `POST` | `/generate_fir` | Generate an FIR PDF from evidence |

Example `/analyze` request:

```json
{
  "comments": ["You should die", "Great post!"],
  "platform": "Instagram",
  "victim_handle": "@your_handle"
}
```

Each result contains `comment`, `toxicity_score`, `is_toxic`, `category`, `offender` and `all_scores`. Results are sorted most toxic first, and the response also includes `total` and `toxic_count`.

## Getting started

### 1. Run the backend

```bash
git clone https://github.com/Bulbulsingh11/social-guardian.git
cd social-guardian/backend
pip install -r requirements.txt
python app.py
```

The API starts on `http://localhost:5000`. The first run downloads the Detoxify model, so it may take a minute. Keep this terminal open while using the extension.

### 2. Load the Chrome extension

1. Open Chrome and go to `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. Click **Load unpacked** and select the `extension/` folder
4. Pin Social Guardian from the puzzle-piece menu

### 3. Use it

1. Open the popup, go to **My Profile**, fill in your details and click **Save Profile**
2. Open a post on Instagram, Twitter/X, YouTube or Facebook
3. Comments are scanned automatically; click the shield icon and **Scan Now** to rescan. Toxic comments are highlighted on the page
4. Click **Generate FIR Complaint PDF** to download the complaint

## Project structure

```
social-guardian/
├── extension/                 # Load this folder in Chrome
│   ├── manifest.json          # Manifest V3 config
│   ├── foreground.js          # Reads and highlights comments on the page
│   ├── service-worker.js      # Handles PDF downloads
│   ├── popup/                 # Dashboard, profile and FIR UI
│   ├── settings/              # Settings page
│   └── logo/                  # Extension icons
├── backend/
│   ├── app.py                 # Flask API (/health, /analyze, /generate_fir)
│   ├── generate_report.py     # ReportLab legal complaint PDF builder
│   └── requirements.txt
└── requirements.txt
```

## Legal sections referenced in the complaint

- IT Act 2000 - Section 66A and Section 67
- IPC Sections 354D, 499/500, 503, 507 and 509

The complaint PDF is a drafting aid, not legal advice. Check the current applicable law before filing.

## Privacy

- Profile data is stored **locally** on your device with `chrome.storage.local`
- Comments are sent only to your local Flask backend (`localhost:5000`)

## Troubleshooting

| Problem | Fix |
|---|---|
| Popup shows **offline** | Run `python app.py` in the `backend` folder |
| Extension won't load | Select the `extension/` folder, which has `manifest.json` at its root |
| Port 5000 already in use | Change `app.run(port=5000)` in `backend/app.py` (and `BACKEND` in `extension/popup/popup.js` and `extension/foreground.js`) |
| Comments not detected | Platforms change their page markup often. Update `PLATFORM_SELECTORS` in `extension/foreground.js` |

## Known issues

- `backend/backend/app.py` is an older copy of `backend/app.py` and is not used.

## Acknowledgements

- [SimGus/chrome-extension-v3-starter](https://github.com/SimGus/chrome-extension-v3-starter) - extension boilerplate
- [Detoxify](https://github.com/unitaryai/detoxify) - toxicity detection model
- [ReportLab](https://www.reportlab.com/) - PDF generation

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Bulbul Singh** - [@Bulbulsingh11](https://github.com/Bulbulsingh11)
