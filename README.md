# SYN Industries

SYN Industries is a premium Android technology news application built with Kotlin, Material Design 3, Retrofit, Room, RecyclerView, and the NewsAPI service.

## Setup

1. Open the project in Android Studio.
2. Add your NewsAPI key to `local.properties`:

```properties
sdk.dir=/Users/your-user/Library/Android/sdk
NEWS_API_KEY=your_newsapi_key_here
```

3. Sync Gradle and run the `app` module on a device or emulator.

## Notes

- If `NEWS_API_KEY` is missing or the live feed is unavailable, the app falls back to curated sample stories so the UI remains usable.
- The project targets `compileSdk 36`, `targetSdk 36`, and `minSdk 26`.
- Bookmarks are stored locally with Room.
