# Food App Project

A mobile application built with React Native and Expo for discovering, searching, and exploring recipes with AI-powered features.

## About This Project

This is my personal Food App Project - a feature-rich mobile application designed to help users explore recipes, discover new foods, and get AI-powered recipe recommendations.

## Features

- User authentication and account management
- Browse and search recipes from multiple sources
- Food detection using camera
- AI-powered recipe recommendations powered by Gemini
- Recipe details with instructions and ingredients
- Support for multiple countries and food preferences
- Dark mode support

## Technology Stack

- **Frontend**: React Native with Expo
- **Routing**: Expo Router (file-based routing)
- **Backend Services**: Firebase, Gemini AI, MealDB, Spoonacular API
- **Language**: JavaScript/JSX with TypeScript support
- **Styling**: Theme-based styling system

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Expo CLI

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/alfiyashajahan157-collab/Food_App_Project.git
   cd Food_App_Project
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Start the development server
   ```bash
   npx expo start
   ```

4. Run on your device or emulator:
   - Press `i` for iOS simulator
   - Press `a` for Android emulator
   - Scan QR code with Expo Go app on your phone

## Project Structure

```
app/                 - Main application screens and navigation
components/          - Reusable React components
context/            - React Context for state management
services/           - API integrations (Firebase, Gemini, MealDB, Spoonacular)
hooks/              - Custom React hooks
data/               - Static data files
constants/          - Theme and configuration constants
assets/             - Images and media files
```

## Configuration

Update your API keys and Firebase configuration in the respective service files:
- `services/firebase.js` - Firebase configuration
- `services/gemini.js` - Gemini AI API
- `services/mealdb.js` - MealDB API
- `services/spoonacular.js` - Spoonacular API

## License

This project is my personal work.

---

**Created and maintained by**: Alfiya Shajahan
