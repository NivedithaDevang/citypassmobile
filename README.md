# citypassmobile

[![TypeScript](https://img.shields.io/badge/language-TypeScript-blue.svg?style=flat-square)](https://www.typescriptlang.org/)
[![Expo](https://img.shields.io/badge/framework-Expo-4c9be8?style=flat-square&logo=expo)]
[![MIT License](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE)

## Overview

**citypassmobile** is a mobile application built with React Native and Expo, designed to manage city pass features such as user authentication, event viewing, booking management, and user profile handling. The app integrates with backend APIs for data retrieval and submission, offers secure token storage, and provides a seamless navigation experience using bottom tabs and native stacks.

## Tech Stack

- **Languages:** TypeScript, JavaScript
- **Framework:** React Native (Expo)
- **Navigation:** @react-navigation/bottom-tabs, @react-navigation/native, @react-navigation/native-stack
- **API Integration:** axios
- **Storage:** @react-native-async-storage/async-storage, expo-secure-store
- **UI:** react-native-vector-icons/ionicons, expo-linear-gradient, expo-status-bar
- **Utilities:** react-native-safe-area-context, react-native-screens
- **Dev Tools:** eslint, typescript

## Prerequisites

- **Node.js** (>= 14.x recommended)
- **npm** or **yarn**
- **Expo CLI** (install globally: `npm install -g expo-cli`)
- A device or emulator for Android/iOS, or a web browser for web preview

## Installation

1. **Clone the repository:**
    ```bash
    git clone https://github.com/NivedithaDevang/citypassmobile.git
    cd citypassmobile
    ```

2. **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

## Usage

- **Run on your preferred platform:**
    - **Start Expo server:**
        ```bash
        npm run start
        ```
    - **Run on Android:**
        ```bash
        npm run android
        ```
    - **Run on iOS:**
        ```bash
        npm run ios
        ```
    - **Run on Web:**
        ```bash
        npm run web
        ```
- **Lint the code:**
    ```bash
    npm run lint
    ```

### Typical Workflow

1. Authenticate via the app's login/register screens.
2. Browse events and details on the home and event screens.
3. Book events through the booking screens.
4. Manage your profile in the profile screens.

## Project Structure

```
citypassmobile/
│
├── App.tsx                # Main entry point
├── app.json               # Expo app configuration
├── assets/
│   └── logo.png           # App logo and images
├── src/
│   ├── components/        # Reusable UI components
│   │   └── profile/       # Profile-related components
│   ├── config/
│   │   ├── PasswordRules.tsx
│   │   └── TermsConditions.tsx
│   ├── constants/
│   │   └── Color.tsx      # App-wide color constants
│   ├── context/
│   │   ├── AuthContext.tsx
│   │   └── UserContext.tsx
│   ├── navigation/
│   │   └── AppNavigation.tsx
│   ├── screens/
│   │   ├── EventDetailsScreen.tsx
│   │   ├── WelcomeScreen.tsx
│   │   ├── auth/          # Authentication screens
│   │   ├── booking/       # Booking screens
│   │   ├── home/          # Home screens
│   │   └── profile/       # User profile screens
│   ├── services/
│   │   ├── api.ts         # API integration logic
│   │   ├── path.ts        # API endpoint paths
│   │   └── tokenStorage.ts# Secure token management
│   ├── types/
│   │   └── auth.ts        # TypeScript types
│   └── utils/
│       └── dateUtils.ts   # Date and time utilities
├── LICENSE                # MIT License
├── package.json           # Project metadata and scripts
├── tsconfig.json          # TypeScript configuration
└── .gitignore
```

## API Endpoints

| Method | Endpoint     | Description                   |
|--------|--------------|------------------------------|
| GET    | /auth        | User authentication           |
| POST   | /booking     | Booking management            |
| GET    | /home        | Home screen data retrieval    |
| GET    | /profile     | User profile information      |

## Contributing

Contributions are welcome! Follow these steps:

1. **Fork** this repository.
2. **Create a branch** for your feature or bugfix.
    ```bash
    git checkout -b feature/my-feature
    ```
3. **Commit** your changes.
4. **Push** to your branch.
5. **Open a Pull Request** describing your changes.

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and distribute this code as per the license terms.

---
[![README powered by ReadmeAI](https://img.shields.io/badge/README-powered%20by%20ReadmeAI-4c9be8?style=flat-square&logo=markdown)](https://www.readmeai.in)
