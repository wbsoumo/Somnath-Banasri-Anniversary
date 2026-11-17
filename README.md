# Online Invitation Card (শুভ বিবাহ · Rahul & Priya)

Complete local mirror and deployment of the wedding invitation card web application.

## 📁 Project Structure

```
online-invitation-card/
├── assets/                  # All media assets (images, audio, videos, styles, scripts)
│   ├── bgm.mp3              # Background music / song (3.5MB)
│   ├── hero-tall.mp4        # Stage loop video (portrait)
│   ├── hero-wide.mp4        # Stage loop video (landscape)
│   ├── opening-tall.mp4     # Opening curtain video (portrait)
│   ├── opening-wide.mp4     # Opening curtain video (landscape)
│   ├── bride.webp           # Bride photo
│   ├── groom.webp           # Groom photo
│   ├── couple.webp          # Couple photo
│   ├── venue.webp           # Venue photo
│   ├── kolkata-1.webp       # Gallery - Prinsep Ghat
│   ├── kolkata-2.webp       # Gallery - College Street
│   ├── kolkata-3.webp       # Gallery - Howrah Bridge
│   ├── kolkata-4.webp       # Gallery - Victoria Memorial
│   ├── kolkata-5.webp       # Gallery - Shobhabazar Rajbari
│   ├── event-ashirbad.webp  # Event - Ashirbad
│   ├── event-holud.webp     # Event - Gaye Holud
│   ├── event-biye.webp      # Event - Biye
│   ├── event-boubhat.webp   # Event - Boubhat
│   ├── stage-open-wide.webp # Stage open graphics
│   ├── stage-closed-wide.webp # Stage closed graphics
│   ├── alpona.webp          # Traditional Bengali Alpona graphics
│   ├── damask.webp          # Damask background pattern
│   ├── index-CWei9tAn.js    # Compiled React + GSAP application logic
│   └── index-VTS40Rz6.css   # Stylesheet
├── index.html               # Main entry HTML
├── local-server.js          # Node.js server with HTTP 206 Partial Content (Audio/Video Range streaming)
├── server.py                # Python 3 alternative server
├── vercel.json              # Vercel static deployment configuration
├── package.json             # NPM package scripts
└── README.md                # Documentation
```

## 🚀 Running on Localhost

### Option 1: Node.js (Recommended)
```bash
npm start
# or
node local-server.js
```
Then visit **http://localhost:3000** in your browser.

### Option 2: Python 3
```bash
python3 server.py
```
Then visit **http://localhost:3000** in your browser.

## ☁️ Deploying to Vercel
This repository is configured for 1-click static deployment on Vercel:
1. Push to your GitHub repository.
2. In Vercel, click **Import** and select the repository.
3. Framework Preset: Leave as **Other** (Root directory `./`, no build command needed).
4. Click **Deploy**. Vercel will serve all assets directly via its global Edge CDN with full video/audio streaming support.

### Option 3: Custom Port
```bash
PORT=8080 node server.js
```

## 🎵 Features Included
- **Music & Sound**: Full high-quality background audio (`bgm.mp3`) with play/pause disc animation and auto-fade.
- **Stage & Curtains Animation**: High-definition opening curtains video (`opening-wide.mp4`, `opening-tall.mp4`) and stage background loop.
- **Scratch Card**: Interactive canvas scratch-off reveal for the wedding date and lagna.
- **Event Timeline**: Ashirbad, Gaye Holud, Biye, and Boubhat with timings, Google Maps links, and Bengali descriptions.
- **Interactive Bengali Calendar**: Bengali date converter and "Add to Calendar" Google Calendar sync.
- **Photo Gallery**: Kolkata story moments with smooth scroll animations.
- **RSVP & Closing**: Shareable invite links, map directions, and dress code recommendations.

