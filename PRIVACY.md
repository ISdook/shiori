# Shiori: privacy

Last changed: 1 January 2027

## In short

Shiori has no account of its own, no ads and no analytics, and its developer isn't told what you read or what's on your lists. Your data stays on your computer, except for what is listed below, which goes to the services named. If you turn on Phone (PC relay), Shiori's website can also see what any website sees of a visitor: an internet address, times and sizes.

## What is kept on your computer

- Your library, collections, reading history, progress, statistics, saved words and settings.
- The source lists and sources you add, and their settings. A source site's sign-in, or a site check you passed, is in those settings, and they are encrypted for your Windows user.
- Sign-ins to AniList, MyAnimeList and MangaBaka, encrypted for your Windows user.
- If you connect AniTrack, the key the two apps share.
- Models and dictionaries you download.
- Chapters you download, until you delete them. They stay when you remove their source.
- If you brought a backup back: what Shiori had before it, so you can go back.
- If you use Phone (PC relay): Cloudflare's tunnel program, the devices you let in and their keys. The keys are encrypted for your Windows user.

The PIN hides parts of Shiori's window. It does not encrypt your data, and downloaded chapters aren't encrypted either.

## Backup files

A backup is a file you make yourself, in your Downloads folder. It holds your library, locked categories included, collections, history, read chapters, statistics, saved words and settings, with the addresses of your source lists and the names of your sources. It isn't encrypted, so anyone who opens it can see what you read. Sign-ins, keys, connected devices, your PIN and downloaded chapters are not in it. Shiori sends it nowhere.

## What is sent, and where

Every service below sees your internet address and answers under its own privacy policy.

- **Source lists and sources you add:** your searches, and the pages, covers and chapters you open or download. Sites are told that it's Shiori asking, unless the source gives another name itself. If you pass a site's check in Shiori's window, that site is asked under that window's browser name from then on, until Shiori closes. Shiori reads your source lists again when it starts and every six hours. Once a day it asks the sources of the manga in your library for new chapters, unless you turn that off or change how often.
- **MangaBaka, AniList, MyAnimeList's data through Tenrai, and MangaUpdates:** titles or numbers of manga, to show details, covers, genres, suggestions, magazines and the schedule. This happens by itself, without an account.
- **AniList, MyAnimeList and MangaBaka, only if you sign in:** your list, progress, scores and dates. Shiori reads the lists when it starts and about every hour, and tries changes that are still waiting every minute. Collections and your own order aren't sent to them.
- **Discord, only if you turn it on:** the title, chapter, page, time and cover of what you read. Discord shows them on your profile. The cover's address also goes to wsrv.nl, which shapes the picture.
- **GitHub and Hugging Face:** only when you download a model or a dictionary, when you use Phone, when Shiori checks for updates, or when you press Update. With Phone on, Shiori gets Cloudflare's tunnel program from GitHub and asks once a day for a newer one. The check for Shiori's own updates runs when you press the button, or by itself if you turn it on, when Shiori starts and every few hours. A new Shiori is only fetched when you press Update.
- **Cloudflare, only if you turn on Phone (PC relay):** see below.
- **AniTrack on the same computer, only if you connect it:** your library, progress, statistics and sign-ins.

Shiori's window uses Microsoft Edge WebView2, which has its own updates and diagnostics from Microsoft.

## Phone (PC relay)

PC relay lets a phone, tablet or other computer read while this computer does the work. It is off until you turn it on.

- **What goes between them:** what you look at and read on the other device, and your place. It is encrypted on the way, so that only that device and this computer can open it. Sign-ins, hidden manga and locked categories are not sent.
- **Through Cloudflare:** Shiori downloads Cloudflare's tunnel program from GitHub, and that program opens a tunnel to this computer. Cloudflare can't read what goes through it, but sees internet addresses, times and sizes.
- **Shiori's website:** run by Shiori's developer, on Cloudflare. It gives the other device the page. While a tunnel is new, it also passes on the encrypted questions and answers, without keeping them.
- **What the website keeps:** an encrypted note of where your computer's tunnel is, with your computer's address in your home network, for up to 90 days after the last use. For a pairing code it keeps an encrypted note for 10 minutes. The website doesn't have the keys to open them.
- **On your home network:** a device you let in talks to this computer directly, also encrypted, and that doesn't go through Cloudflare. For this, Shiori listens on your home network while PC relay is on. A device you haven't let in gets nothing from it.
- **On the other device:** its browser keeps the device's own key, how Shiori looks there, and where you were. If you download chapters there, it also keeps those, with their manga's details and covers, and what you read without the computer until it has been sent to it. They aren't encrypted there.

## Removing your data

- Settings > Hub accounts > Sign out removes a sign-in from this computer. To cancel Shiori's access completely, also remove it on the service's own site.
- Settings > Phone > Remove shuts a device out. On the device, Settings > Disconnect, or clearing the website's data in its browser, removes its key and the chapters downloaded there. Removing it on the computer alone leaves those chapters on the device. Do it on the device if others use it.
- On the Downloads page, the bin beside a manga or a chapter deletes what you downloaded.
- Backup files are yours to delete, where you saved them.
- To remove everything, close Shiori (also from the tray) and delete these folders, then the app itself:
  - `%APPDATA%\app.shiori.desktop`
  - `%LOCALAPPDATA%\app.shiori.desktop` (your downloaded chapters are in it)
  - `%LOCALAPPDATA%\ShioriAniTrackLink` (AniTrack's side of the connection is there too)
- If notifications were on, Windows also keeps one small registry entry with Shiori's name:
  - `HKEY_CURRENT_USER\Software\Classes\AppUserModelId\app.shiori.desktop`

## Questions

https://github.com/ISdook
