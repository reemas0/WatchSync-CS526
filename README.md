# WatchSync

WatchSync is an Android application that helps friends decide what to watch together, organize watch parties, and track their viewing progress.

## Features

- User registration, login, and profile management.
- Create and manage groups with friends.
- Browse movies and TV shows.
- Add shows and vote on what to watch next.
- Schedule and manage watch parties.
- Track viewing progress.
- Spoiler protection and reminders.

## Technologies Used

- **Programming Language:** Java
- **User Interface:** XML
- **Development Environment:** Android Studio
- **Authentication:** Firebase Authentication
- **Databases:** Firebase Realtime Database and SQLite
- **Movie and TV Information:** TMDB API

## How to Run the Project

1. Download or clone this repository from GitHub.
2. Open Android Studio.
3. Select **Open** and choose the downloaded WatchSync project folder.
4. Allow Android Studio to complete Gradle Sync.
5. Make sure the required Firebase configuration (`app/google-services.json`) is available.
6. Configure a valid TMDB API key in a local `secrets.properties` file if required by the project configuration. Do not commit API keys to GitHub.
7. Select an Android emulator or connect an Android device.
8. Click **Run** to build and launch the application.

**Note:** Firebase services and TMDB features require valid configuration and an internet connection.

## Project Information

**Course:** CS 526 – Mobile Application Programming

**Project Type:** Android Group Project

## Team Members

- **Reemas Alshraim:** UI and Navigation
- **Lama Aseeri:** Watch Parties and Spoiler Protection
- **Jory Altwijry:** Groups and Database
- **Lama Alzahrani:** Shows and Voting