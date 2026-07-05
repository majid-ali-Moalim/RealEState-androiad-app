# Real Estate Android App

A production-ready, offline-first Real Estate Android application built with pure SQLite persistence, following Google Clean Architecture and Material Design 3 standards.

## Features

- ✅ **100% Offline** - No internet dependency
- ✅ **Dual Role System** - User (Buyer/Renter) and Agent (Property Owner)
- ✅ **Secure Authentication** - SHA-256 password hashing with salt
- ✅ **Material Design 3** - Modern, premium UI
- ✅ **Clean MVVM Architecture** - Repository pattern with thread-safe operations
- ✅ **Property Management** - Browse, search, filter, and favorite properties
- ✅ **Google Maps Integration** - View properties on map (requires API key)

## Tech Stack

- **Language**: Java
- **Min SDK**: 23 (Android 6.0+)
- **Target SDK**: 34
- **Architecture**: MVVM + Repository Pattern
- **Database**: SQLite
- **UI**: Material Design 3
- **Image Loading**: Glide
- **Maps**: Google Maps SDK

## Getting Started

### Prerequisites

- Android Studio Hedgehog (2023.1.1) or later
- Java 17
- Android SDK 34

### Setup

1. Clone/Open the project in Android Studio
2. Add your Google Maps API key to `local.properties`:
   ```
   MAPS_API_KEY=your_api_key_here
   ```
3. Sync Gradle dependencies
4. Build and run the app

## Project Structure

```
app/src/main/java/com/antigravity/realestate/
├── data/
│   ├── database/     # SQLite database helper
│   ├── dao/          # Data Access Objects
│   ├── model/        # Data models
│   └── repository/   # Repository layer
├── ui/
│   ├── auth/         # Login & Registration
│   ├── property/     # Property browsing
│   ├── agent/        # Agent features
│   └── favorites/    # Favorites management
└── utils/            # Utility classes
```

## Database Schema

- **users** - User accounts with roles (USER/AGENT)
- **properties** - Property listings
- **property_images** - Property photos (local storage)
- **favorites** - User's saved properties

## Security

- Password hashing with SHA-256 + salt
- SQL injection prevention (parameterized queries)
- Input validation and sanitization
- Session persistence with SharedPreferences

## License

This project is created for demonstration purposes.

## Author

Built by Antigravity AI
