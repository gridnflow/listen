# Listen

A Flutter offline audio player for local files, podcasts, and free music — with built-in YouTube search and download so you can save audio for offline listening.

## Why this idea

The commit history shows this starting as a straightforward "local audio player MVP" and evolving in phases: a Phase 1 MVP, a QA pass fixing seven issues, then a Phase 2 that added podcast features — which were later ripped out entirely (`refactor: remove all podcast-related code`) in favor of YouTube search and download as the primary way to get new audio into the app. That pivot, plus the renamed package (`com.gridnflow.savetune` → `com.gridnflow.listen`), suggests the project adjusted its focus once underway: less "podcast client," more "turn any YouTube audio into something you own and can play offline."

## How it works

- **State management**: Riverpod (`flutter_riverpod` + code generation via `riverpod_generator`) drives state across the library, player, and YouTube search screens.
- **Routing**: `go_router` handles navigation between the library, player, playlists, and settings screens (`core/router/app_router.dart`).
- **Local library & playlists**: a `drift` (SQLite) database (`core/services/database.dart`) stores tracks and playlists, with `on_audio_query` and `file_picker` used to pull in audio already on the device.
- **Playback**: `just_audio` plus `audio_service` provide the actual audio engine and the background/lock-screen media session, surfaced through a persistent `MiniPlayer` widget.
- **YouTube search & download**: `features/youtube/data/youtube_service.dart` wraps the `youtube_explode_dart` package to search YouTube and paginate results (`search()` / `loadMore()`), then downloads the audio stream locally via `just_audio` and `path_provider` so it plays back without a network connection.
- **Permissions & release build**: `permission_handler` manages storage/media permissions, and the app ships with ProGuard rules, a custom launcher icon, and a native splash screen for a Play Store–ready release build, along with an in-app privacy policy screen.

## Running it

```bash
flutter pub get
flutter run
```
