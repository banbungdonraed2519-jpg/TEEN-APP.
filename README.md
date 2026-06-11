# Teen Health & Life Companion Super App

A progressive web app (PWA) providing a safe space for teenagers to track health, learn wellness topics, connect with community, and access services.

## Features

- 📱 **Responsive PWA** - Works on desktop, tablet, and mobile
- 🔄 **Offline-first** - Service Worker caching for offline access
- 📊 **Health Tracking** - Mood, sleep, stress, and daily goals
- 📚 **Learning** - Curated wellness content
- 👥 **Anonymous Community** - Safe peer support board
- 🏥 **Service Booking** - Clinic appointment scheduling
- 🎮 **Gamification** - Coins and streak system

## Tech Stack

- **Frontend**: HTML5, CSS3 (Glass-morphism design), Vanilla JavaScript
- **Backend**: Google Apps Script + Google Sheets
- **PWA**: Service Worker, Web Manifest
- **Language**: Thai (Thai interface with multilingual support ready)

## File Structure

```
teen_health_super_app/
├── index.html           # Main app shell
├── manifest.json        # PWA manifest
├── service-worker.js    # Offline caching
├── css/
│   └── styles.css       # Responsive styling
└── js/
    └── app.js           # Application logic
```

## Deployment

This app is deployed to GitHub Pages. Every push to `main` triggers automatic deployment.

### Local Development

1. Extract `teen_health_super_app.zip` to get the source files
2. Open `index.html` in a web browser
3. No build step required — pure HTML/CSS/JS

### Install as PWA

On supported browsers and devices:
1. Open the app in your browser
2. Click "Install" (or menu → "Install app")
3. Access directly from home screen

## Age Range

Designed for ages 10-24 with culturally appropriate Thai content and peer support features.

## Security & Privacy

- Anonymous posting option for community content
- Client-side first processing (offline-first architecture)
- No personal data stored without consent

---

Built with ❤️ for teen health and wellness
