# Contacts Manager App (Final Project)

**Course:** Mobile App Development 1  
**Language:** Java  

## Description
An Android application built using modern Android architecture (**MVVM** with **Room Database**, **LiveData**, **ViewModel**, and **Repository**). It allows users to store, view, search, update, and delete contacts locally with persistent storage.

## Key Features
- **Room Database & MVVM:** Full CRUD operations (Insert, Update, Delete, Query) with automatic UI updates via `LiveData`.
- **RecyclerView & CardView:** Displays contacts with name, phone number, and avatar.
- **Layout Switcher:** Toggle between **Linear** and **Grid** layouts, saved permanently using `SharedPreferences`.
- **Navigation & Intents:** Uses `Explicit Intent` to pass contact data to `DetailsActivity`, and `Implicit Intents` to make phone calls or send emails.
- **Bonus Features:** Real-time search filter and swipe-to-delete functionality.

## Setup & Build Instructions
1. Download or extract the source code ZIP file from this repository.
2. Open the project in **Android Studio**.
3. Sync Gradle files and run the app on an Android Emulator or physical device.

## APK Location
The working APK file (`ContactsManager.apk`) is uploaded directly in the root directory of this repository.

