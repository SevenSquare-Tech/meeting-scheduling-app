# Meeting Scheduling App

A **React Native (Expo)** mobile application for scheduling meetings, managing calendar events, and setting reminders.

## 🚀 Features

- Schedule, update, and delete meetings easily.
- Pick dates and times with native DateTime pickers.
- Local storage using AsyncStorage.
- Navigation between screens using React Navigation.
- UI components with React Native Paper.
- Secure data storage using Expo Secure Store.
- Responsive design compatible with Android, iOS, and Web.

  [Full Guide to Build a Smart Meeting Scheduling App in React Native.](https://www.sevensquaretech.com/react-native-meeting-scheduling-app-with-code/)

## 🧩 Tech Stack

- **Framework:** React Native (Expo SDK 50)
- **Language:** TypeScript
- **Navigation:** React Navigation (stack, native-stack, bottom-tabs)
- **UI Library:** React Native Paper
- **Storage:** AsyncStorage & SecureStore
- **API Requests:** Axios

## 🛠️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/SevenSquare-Tech/meeting-scheduling-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd meeting-scheduling-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the Expo development server:

   ```bash
   npm start
   ```

5. Run on Android, iOS, or Web:
   ```bash
   npm run android
   npm run ios
   npm run web
   ```

## 📁 Folder Structure

```
meeting-scheduling-app/
├── assets/               # App assets (images, icons, etc.)
├── components/           # Reusable UI components
├── screens/              # App screens (Home, Schedule, Settings)
├── navigation/           # Navigation configuration
├── utils/                # Helper functions
├── App.tsx               # Entry point
└── package.json          # Dependencies & scripts
```

## 📦 Dependencies Overview

Key dependencies include:

- `@react-navigation/native`
- `@react-navigation/bottom-tabs`
- `@react-navigation/native-stack`
- `react-native-paper`
- `axios`
- `expo-secure-store`
- `@react-native-community/datetimepicker`
- `react-native-modal-datetime-picker`

## 🔒 Environment Setup

Make sure you have:

- Node.js >= 18
- Expo CLI installed globally:
  ```bash
  npm install -g expo-cli
  ```
