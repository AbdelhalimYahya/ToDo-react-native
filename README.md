# To-Do List App

A cross-platform To-Do list application built with React Native, Expo, and Convex.

## Overview

This project is a fully functional To-Do list application that runs on iOS, Android, and the web. It utilizes React Native for the user interface, Expo for development and deployment, and Convex for real-time data synchronization.

## Features

-   Add, edit, and delete tasks
-   Mark tasks as complete/incomplete
-   Real-time synchronization across devices using Convex
-   Settings tab with dark mode toggle
-   Progress statistics

## Technologies Used

-   React Native
-   Expo
-   Convex
-   React Navigation
-   TypeScript
-   Expo Linear Gradient
-   react-native-reanimated
-   Other Expo libraries (Blur, Haptics, Image, Linking, Splash Screen, Status Bar, Symbols, System UI, Web Browser, Constants, Font)

## Prerequisites

-   Node.js (>=18)
-   npm or yarn
-   Expo CLI (`npm install -g expo-cli`)
-   Convex account and project

## Installation

1.  Clone the repository:

    ```bash
    git clone <repository_url>
    cd <repository_directory>
    ```

2.  Install dependencies:

    ```bash
    npm install
    # or
    yarn install
    ```

3.  Configure environment variables:

    -   Create a `.env` file in the project root.
    -   Add your Convex deployment URL:

        ```env
        CONVEX_DEPLOYMENT=<your_convex_deployment_url>
        EXPO_PUBLIC_CONVEX_URL=<your_convex_deployment_url>
        ```

## Running the App

1.  Start the Expo development server:

    ```bash
    npm start
    # or
    yarn start
    ```

2.  You can then run the app on:

    -   iOS simulator (using `npm run ios` or pressing `i` in the Expo CLI)
    -   Android emulator (using `npm run android` or pressing `a` in the Expo CLI)
    -   Web browser (using `npm run web` or pressing `w` in the Expo CLI)

## Running Convex

In a separate terminal, start the Convex development server:

```bash
npx convex dev
```

## Scripts

The following scripts are available in `package.json`:

-   `start`: Starts the Expo development server.
-   `android`: Starts the Expo development server and runs the app on Android.
-   `ios`: Starts the Expo development server and runs the app on iOS.
-   `web`: Starts the Expo development server and runs the app in the web browser.
-   `lint`: Runs ESLint to check for code quality issues.

## Contributing

Contributions are welcome! Please feel free to submit a pull request.