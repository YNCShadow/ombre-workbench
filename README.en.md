<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo-light.png" alt="多维影奏 Ombre" width="420">
  </picture>
</p>

<h1 align="center">Ombre Workbench (多维影奏工作台)</h1>

<p align="center"><b>A live-streaming workbench for Bilibili streamers</b></p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.1.0%20closed%20beta-b0485a">
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20Web-4a3532">
  <img alt="stack" src="https://img.shields.io/badge/TypeScript-Node.js%2022-3178c6">
  <img alt="updated" src="https://img.shields.io/badge/updated-2026--12-8a6d6a">
</p>

<p align="center"><a href="README.md">中文</a></p>

<p align="center"><img src="assets/cover.png" alt="Ombre Workbench" width="880"></p>

<p align="center">
  <img src="assets/live-mode.gif" alt="Live mode demo animation" width="720">
  <br>
  <sub>Live mode (demo data)</sub>
</p>

Ombre Workbench is a live-streaming workbench for streamers on Bilibili. Once a stream starts, it receives the room's chat messages, gifts, Super Chats and Captain subscriptions through Bilibili's official Live Open Platform API, and turns them into a dashboard, a song-request queue, interactive tools and post-stream reports. It also produces overlay widgets that can be added to Bilibili's streaming tool or OBS as browser sources.

There are two editions: a Windows desktop app and a web edition. The desktop app is the main product and has the full feature set. The web edition covers the core features. Both share one codebase and the same data rules.

The project is in closed testing and has not been released yet. This repository contains only a description and screenshots, with no source code. All screenshots use demo data.

## Screenshots

The overview page summarises the current stream: gifts, Super Chats, subscriptions, a live feed, the song queue and the daily goal.

![Overview](assets/01-overview.png)

Live mode puts chat, gifts, the paying-viewer ranking and the song queue on one screen, designed to sit in a separate window during a stream.

![Live mode](assets/02-live-mode.png)

Three built-in looks are included: Shadow Letter, Nightfall and Quiet Ink. They differ in layout, component shapes and motion, and animation has three levels (full, reduced, off) for slower computers.

![Three looks](assets/03-themes.png)

## Main features

**Live data.** Running totals for gifts, Super Chats and subscriptions, a live event feed, blind-box profit and loss, an overtime countdown and a daily goal.

**Song requests.** Viewers send "点歌 song name" in chat and the song joins a queue. The streamer marks songs as sung or skipped. The song list supports tags, search and bulk import, with a learning list, lyrics display and a public request page for viewers.

![Song queue](assets/04-songs.png)

**Interactive tools.** Queues, a question box, polls and ratings, a prize wheel, image unlock, a message wall, a typewriter for scripted lines, a drawing-and-guessing game, and small chat games.

**Overlay widgets.** More than thirty, including a song board, gift list, big-screen chat, blind-box stats, wish list, gift pile and overtime clock. Each widget has its own link and works as a browser source. Widget styles can follow the workbench theme.

![Widgets](assets/05-widgets.png)

**Viewers and points.** Viewer profiles, returning-viewer detection, a points system for subscriptions, prize redemption and a promise tracker.

**Records and reports.** Per-stream records, trends, subscription statistics and monthly reports, with Excel export.

![Gifts](assets/06-gifts.png)

**AI assistance.** AI stream reports, quiet-moment topic suggestions and post-stream summaries. The streamer supplies their own API key, and every AI feature is off by default.

**More.** Pre-stream checks, a schedule, timed reminders, voice announcements, gift sounds, hotkeys, an away mode, multi-device viewing, backup and restore. The full feature manual lists more than 200 entries.

## Privacy and safety

- Only Bilibili's official Live Open Platform API is used.
- The streamer's identity code is stored encrypted and is used only to open the data channel for the room.
- Viewer data is shown only to the streamer. It is never aggregated across streamers, shared or sold.
- All records of a viewer can be deleted on request, and a streamer can delete all of their data and close the account in one step.
- Risky features are off by default and require reading and accepting a risk notice the first time they are turned on.

## Tech stack

- Language and runtime: TypeScript on Node.js 22
- Server: Fastify, SQLite (`node:sqlite`), WebSocket
- Front end: Vite with plain TypeScript and no UI framework. Widgets must run in the older browser engine inside Bilibili's streaming tool, so styles and scripts are written conservatively.
- Desktop: Electron with automatic updates
- Tests: `node:test` and Playwright. Every page is checked at widths from 360 to 2560 pixels to make sure nothing scrolls horizontally.
- CI: GitHub Actions on a self-hosted runner

## Scale

- About 270,000 lines of TypeScript and scripts, 70,000 lines of styles and 200,000 lines of test code
- 78 database migrations, 36 overlay widgets, 3 looks
- 213 entries in the feature manual

## How it is built

One person leads the project and works heavily with AI coding agents. Each feature starts as a written brief. An agent implements it and opens a pull request, and a second agent reviews it. Changes that touch money and points, login and authorisation, stream-session logic or data deletion are checked by two separate agents before merging.

## Planned Grok integration

The workbench already has an AI layer that uses the widely supported `chat/completions` and `audio/speech` request formats (the OpenAI-compatible format, which many providers implement). In the settings, the streamer enters the endpoint, API key and model name from their provider and pays that provider per usage. The software ships no provider keys and does not use any chat product's subscription plan. The xAI API uses the same format, so the first step is to add Grok as a selectable provider and complete adaptation and testing.

Three things are planned after that:

1. **Draft replies to viewer questions.** When the workbench detects a viewer's question, Grok drafts a reply and the streamer confirms it before it is posted or shown on screen.
2. **Quiet-moment topics and post-stream summaries.** Topic suggestions during quiet moments, and a review with suggestions for the next stream based on that stream's data. Both exist today, and Grok will be compared against the current model.
3. **Voice announcements.** Evaluating xAI's voice capabilities as one source for the "online voice" option.

Every AI feature follows three rules: off by default, the streamer's own key, and no nicknames or account identifiers in the chat text sent to the model. Generated content is used only after the streamer confirms it.

## Author

YNC小影子

- GitHub: [@YNCShadow](https://github.com/YNCShadow)
- X: [@YNCShadow](https://x.com/YNCShadow)

Studio credit: 多维影奏 Ombre

All rights reserved.
