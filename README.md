# 🌿 EcoTrack – Carbon Emission Analytics & Community Platform

> **EcoTrack** is a Next.js-powered web application that helps users track, analyze, and reduce their carbon footprint from daily commutes.  
> It features real-time route calculation with multi-mode CO₂ comparison, a personal vehicle garage backed by Firebase Firestore, and a 30-day emissions analytics dashboard built with Recharts.  
> Users earn Eco Points for every journey saved, competing on community leaderboards with friends and globally.  
> The platform supports dynamic group creation with shareable invite links, making sustainability a collaborative challenge.  
> Built with glassmorphic UI design, Google Authentication, and cloud-synced trip history for a premium, presentation-ready experience.

---

## ✨ Features

### 🚗 Smart Vehicle Garage
- Add vehicles by registration number with auto-detection of make, model, fuel type, mileage, and BS-norm
- Pre-loaded database of 12 real Indian vehicles for instant demo
- Synced to Firebase Firestore — persists across devices and sessions

### 📊 Route Calculator & CO₂ Comparison
- Enter origin and destination to calculate real driving distance via OSRM
- Interactive map powered by Leaflet with animated route visualization
- Side-by-side emissions comparison across **all transport modes** (Walking, Train, Bus, Your Vehicle, Standard Car)
- Click any mode to view detailed breakdown, then save the journey to the cloud

### 📈 Analytics Dashboard
- 30-day area chart (Recharts) showing daily CO₂ saved vs emitted
- Live data injection — saved trips instantly update the graph
- Tree Score with visual progress bar (1 tree = 21 kg CO₂ absorbed)
- Consistent Eco Points displayed across every tab

### 👥 Community & Leaderboard
- **My Groups** — create named groups with a single click
- **Invite Links** — generate shareable, group-specific invite URLs
- **Global Top 100** — compete against users worldwide
- Your Eco Points sync in real-time across all community views

### 🎁 Rewards (Coming Soon)
- Teaser page showcasing future redeemable rewards (EV charging, organic coffee, eco-store discounts)
- Points-based unlock system ready for future integration

### 🔐 Authentication & Security
- Google Sign-In via Firebase Authentication
- Protected dashboard routes with automatic redirect
- Per-user data isolation in Firestore

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Next.js 16 (App Router, Turbopack) |
| **Language** | TypeScript |
| **Styling** | Tailwind CSS + Custom Glassmorphism |
| **Auth** | Firebase Authentication (Google) |
| **Database** | Cloud Firestore |
| **Charts** | Recharts |
| **Maps** | React Leaflet + OSRM Routing |
| **Icons** | Lucide React |
| **Animations** | Framer Motion |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- A Firebase project with Authentication and Firestore enabled

### 1. Clone the repository
```bash
git clone https://github.com/your-username/ecotrack.git
cd ecotrack
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure environment variables
Create a `.env.local` file in the root directory:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

### 4. Set up Firestore rules
In your Firebase Console → Firestore → Rules, paste:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
> ⚠️ This is for development/demo only. Use proper security rules in production.

### 5. Run the development server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx                    # Landing page with Google Sign-In
│   ├── layout.tsx                  # Root layout with AuthProvider
│   ├── api/vehicle/route.ts        # Vehicle lookup API (mock DB + smart generator)
│   └── dashboard/
│       ├── layout.tsx              # Sidebar, topbar, protected routing
│       ├── page.tsx                # Main dashboard with route calculator
│       ├── garage/page.tsx         # Vehicle garage management
│       ├── trips/page.tsx          # Cloud-synced trip history
│       ├── analytics/page.tsx      # 30-day emissions chart + tree score
│       ├── leaderboard/page.tsx    # Community groups + global rankings
│       └── rewards/page.tsx        # Rewards coming soon page
├── components/ui/
│   ├── glass-card.tsx              # Reusable glassmorphic card component
│   └── route-map.tsx               # Leaflet map with animated routing
├── context/
│   └── AuthContext.tsx             # Firebase Auth state management
├── data/
│   └── vehiclesDb.ts              # Pre-loaded 12-vehicle mock database
├── hooks/
│   ├── useVehicles.ts             # Firestore-backed vehicle CRUD
│   └── useTrips.ts                # Cloud trips + global points calculator
└── lib/
    └── firebase.ts                # Firebase app initialization
```

---

## 📸 Screenshots

| Dashboard | Analytics | Community |
|-----------|-----------|-----------|
| Route calculator with CO₂ comparison | 30-day emissions graph with tree score | Dynamic groups with invite links |

---

## 👨‍💻 Authors

- **Durga Prasad J** — Full-stack development & design

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
