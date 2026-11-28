# Campus Navigation — LPU

A smart campus navigation and exploration web application for Lovely Professional University (LPU), Phagwara, Punjab. Built with React, TypeScript, Vite, Tailwind CSS, and OpenStreetMap.

## Features

- 🗺️ **Interactive Campus Map**: Leaflet & OpenStreetMap integration customized for LPU campus.
- 🚶 **Smart Routing**: Foot and drive routing via OSRM with distance and time estimates.
- 📍 **Points of Interest**: Overpass API sync for campus blocks, libraries, hostels, food courts, and facilities.
- 🚨 **Emergency Services**: Instant access to campus security, medical, and emergency contacts.
- 📲 **QR Code Sharing**: Generate QR codes for any campus location to share with peers.
- ♿ **Accessibility Options**: Route preferences including wheelchair accessibility and shortest paths.
- ⚡ **Vercel-Ready**: Preconfigured with `vercel.json` for seamless SPA deployment.

## Tech Stack

- **Framework**: React 19 + TypeScript
- **Bundler**: Vite
- **Styling**: Tailwind CSS
- **Maps**: Leaflet & OpenStreetMap (OSM)
- **Routing**: OSRM API & Overpass API
- **Icons**: Lucide React
- **Animations**: Motion

## Getting Started

### Prerequisites

- Node.js (v18+)
- npm / bun / pnpm

### Installation

```bash
npm install
```

### Local Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Production Build

```bash
npm run build
```

The output files will be in the `dist` directory.

## Deployment to Vercel

1. Push this repository to GitHub.
2. Go to [Vercel](https://vercel.com) and click **"Add New Project"**.
3. Import your GitHub repository.
4. Vercel automatically detects the Vite framework and uses `vercel.json` for SPA route rewrites.
5. Click **Deploy**.
