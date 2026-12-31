# Shiori: privacy

Last changed: 31 December 2026

## In short

Shiori has no account of its own, no ads and no analytics. Its developer receives nothing about you or what you read. Your data stays on your computer, except for the requests listed below, which go straight from your computer to the services named.

## What is kept on your computer

- Your library, reading history, progress, statistics and settings.
- The source lists and sources you add, and their settings. A source site's sign-in, if you use one, is kept there as plain text.
- Sign-ins to AniList, MyAnimeList and MangaBaka, encrypted for your Windows user.
- If you connect AniTrack, the key the two apps share.
- Models and dictionaries you download.

The PIN hides parts of Shiori's window. It does not encrypt your data.

## What is sent, and where

Every service below sees your internet address and answers under its own privacy policy.

- Source lists and sources you add: your searches, and the pages, covers and chapters you open. Installed sources are also asked for new chapters once a day unless you turn that off.
- MangaBaka, AniList, MyAnimeList's data through Tenrai, and MangaUpdates: titles or numbers of manga, to show details, covers, genres, suggestions, magazines and the schedule. This happens by itself, without an account.
- AniList, MyAnimeList and MangaBaka, only if you sign in: your list, progress, scores and dates. Shiori reads the lists when it starts and every hour, and sends waiting changes every minute.
- Discord, only if you turn it on: the title, chapter, page, time and cover of what you read. Discord shows them on your profile. The cover's address also goes to wsrv.nl, which shapes the picture.
- GitHub and Hugging Face, only when you download a model or a dictionary, or check for updates.
- AniTrack on the same computer, only if you connect it: your library, progress, statistics and sign-ins.

Shiori's window uses Microsoft Edge WebView2, which has its own updates and diagnostics from Microsoft.

## Removing your data

- Settings > Hub accounts > Sign out removes a sign-in from this computer. To cancel Shiori's access completely, also remove it on the service's own site.
- To remove everything, close Shiori (also from the tray) and delete these folders, then the app itself:
  - `%APPDATA%\app.shiori.desktop`
  - `%LOCALAPPDATA%\app.shiori.desktop`
  - `%LOCALAPPDATA%\ShioriAniTrackLink` (AniTrack's side of the connection is there too)
- If notifications were on, Windows also keeps one small registry entry with Shiori's name:
  - `HKEY_CURRENT_USER\Software\Classes\AppUserModelId\app.shiori.desktop`

## Questions

https://github.com/ISdook
