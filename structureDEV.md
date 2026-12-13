# Smart Pillow Mobile App (MY CSC) — FINAL PRODUCTION SPECIFICATION

---

## ⚠️ SYSTEM INSTRUCTION (CRITICAL FOR AI)

You are a senior React Native engineer.

You MUST:

* Write clean, modular, scalable code
* Use clear folder structure (no chaos)
* Avoid over-engineering
* Keep code simple, readable, maintainable
* Use reusable components
* Maintain consistent design system (colors, spacing, typography)
* Follow separation of concerns strictly
* Use TypeScript properly (no any abuse)

---

## 1. Project Overview

A production-grade React Native (Expo) mobile app for controlling and monitoring a smart calming cushion for children with ADHD.

Main features:

* Real-time control (vibration, sound)
* Sound selection system (multi audio modes)
* Movement analytics (charts)
* Time-based filtering
* Offline handling
* Error states
* Loading states
* Multi-language (EN / AR)
* Dark / Light theme

---

## 2. Tech Stack (STRICT)

* React Native (Expo)
* TypeScript
* NativeWind (Tailwind CSS)
* Zustand
* Firebase:

  * RTDB → Live control & sensors
  * Firestore → analytics & history
* AsyncStorage
* expo-blur
* react-native-linear-gradient
* lucide-react-native
* react-navigation
* i18next

---

## 3. Project Structure (MANDATORY CLEAN)

src/
├── assets/
│    └── logo.png
│
├── components/
│    ├── ui/
│    │    ├── GradientCard.tsx
│    │    ├── ToggleSwitch.tsx
│    │    ├── CustomButton.tsx
│    │    ├── VolumeSlider.tsx
│    │    └── Loader.tsx
│    │
│    ├── sound/
│    │    └── SoundOptionCard.tsx
│    │
│    ├── charts/
│    │    ├── LineChartComponent.tsx
│    │    └── BarChartComponent.tsx
│    │
│    └── layout/
│         └── GlobalHeader.tsx
│
├── screens/
│    ├── PairingScreen.tsx
│    ├── HomeScreen.tsx
│    ├── SoundSelectionScreen.tsx
│    ├── AnalyticsScreen.tsx
│    ├── ErrorScreen.tsx
│    ├── OfflineScreen.tsx
│    └── LoadingScreen.tsx
│
├── store/
│    └── useCushionStore.ts
│
├── services/
│    ├── firebase.ts
│    ├── rtdbService.ts
│    └── firestoreService.ts
│
├── hooks/
│    ├── useRealtimeSync.ts
│    └── useNetworkStatus.ts
│
├── navigation/
│    ├── AppNavigator.tsx
│    └── TabNavigator.tsx
│
├── locales/
│    ├── en.json
│    └── ar.json
│
└── constants/
├── colors.ts
└── sounds.ts

---

## 4. Navigation

Stack:

* PairingScreen
* MainApp

Tabs:

* Home
* Analytics
* Settings

---

## 5. Pairing System

* Input: systemId + pairingCode

* Validate:
  registry/{systemId}/pairCode

* If valid:

  * Save in AsyncStorage
  * Update Zustand
  * Navigate to Home

* If invalid:

  * Show error UI

---

## 6. Sound Selection System (IMPORTANT FEATURE)

### Behavior:

When user enables Sound Mode:

* Navigate to SoundSelectionScreen

### UI:

Grid of sound types (like design):

Each item:

* Icon
* Title
* Color
* Active state

### Sound Types:

* Nature
* Rain
* Ocean
* Forest
* Night
* Heartbeat
* White Noise
* Womb sound

### Data structure:

systems/{systemId}/commands/soundType: string

---

## 7. Dashboard (Home)

2x2 Grid:

1. Vibration
2. Sound (with selector)
3. Suppression
4. Analytics

---

## 8. Real-Time Firebase Logic

### Write:

systems/{systemId}/commands/vibration → boolean
systems/{systemId}/commands/sound → boolean
systems/{systemId}/commands/soundType → string

### Read:

systems/{systemId}/sensors/movement → number

Use:

* onValue()
* set()

---

## 9. Analytics Screen

### Charts:

* Line chart (movement over time)
* Bar chart (activity levels)

### Library:

react-native-chart-kit OR victory-native

---

## 10. Filtering System

User can filter by:

* Today
* 7 days
* 14 days
* 1 month
* 2 months

### Behavior:

* Filter applied before rendering charts
* Data fetched from Firestore

---

## 11. Error Handling Screens

### ErrorScreen:

* Firebase error
* Invalid device

### OfflineScreen:

* No internet
* Retry button

---

## 12. Loading States

Show loader during:

* Pairing
* Fetching data
* Syncing Firebase

---

## 13. Global State (Zustand)

State:

* systemId
* isConnected
* theme
* language
* vibrationStatus
* soundStatus
* soundType
* liveMovement

---

## 14. UI Design Rules

* Glassmorphism + gradients
* Rounded corners (3xl)
* Consistent spacing
* Same color system across all screens
* Same typography

---

## 15. Performance Rules

* Debounce Firebase writes
* Cleanup listeners on unmount
* Memoize components
* Avoid unnecessary renders

---

## 16. Security (IMPORTANT)

* Validate systemId before access
* Prevent public write access
* Use secure Firebase rules

---

## 17. Final Goal

Build a scalable, clean, high-performance mobile app with:

* Real-time IoT control
* Advanced UI
* Stable Firebase integration
* Maintainable codebase
