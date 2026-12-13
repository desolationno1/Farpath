<p align="center">
  <img src="docs/screenshots/ocean.png" width="300" alt="Farpath watch face">
</p>

<h1 align="center">Farpath</h1>

<p align="center"><b>A landscape on your wrist that changes with the day, with a glowing path that follows your steps.</b></p>

Farpath is a watch face for Wear OS watches. It was made on a Galaxy Watch7.

At a glance you see:

- **The time**, big and easy to read, and the date
- **A place** whose light changes from dawn to night
- **Your steps**, as a glowing path through the scene. It reaches the end when you reach your goal
- **Your steps and battery** in two small pills, which you can change to show something else
- **The song you're playing** (coming soon, see [Your song](#your-song))

<p align="center"><sub>The pictures use made-up numbers and songs, not real ones.</sub></p>

## Pick your place

<p align="center">
  <img src="docs/screenshots/mountains.png" width="200" alt="Mountains">
  <img src="docs/screenshots/lake.png" width="200" alt="Lake">
  <img src="docs/screenshots/forest.png" width="200" alt="Forest">
</p>
<p align="center">
  <img src="docs/screenshots/canyon.png" width="200" alt="Canyon">
  <img src="docs/screenshots/volcano.png" width="200" alt="Volcano">
  <img src="docs/screenshots/dunes.png" width="200" alt="Dunes">
</p>
<p align="center"><sub>Mountains · Lake · Forest · Canyon · Volcano · Dunes</sub></p>

There's also the ocean, and the dunes come in gold, rose, black and white.

## Make it yours

Press and hold the watch face, then tap **Customise**. You can change:

- **Place:** any of the ten pictures
- **Light:** follow the time of day, always sunset or always night
- **Step trail:** gold, white, ice blue or off
- **Clock:** regular or bold
- **The two pills:** what each one shows

## Your song

**Coming soon.** This needs the free [Now Playing](https://github.com/desolationno1/Now-Playing) app, version 1.4 or
newer, which isn't out yet. Until then, Farpath simply shows the date.

When you play music on your phone, the date changes to **the song's name**, then slides over to show
**the artist**, with little bars bouncing next to it. When the music stops, the date comes back.

<p align="center">
  <img src="docs/screenshots/song.png" width="220" alt="Song name">
  <img src="docs/screenshots/artist.png" width="220" alt="Artist">
</p>

## How to install it

1. Download `Farpath-vX.apk` from the **[Releases](../../releases/latest)** page.
2. Put it on your watch. Watches can't install apps from a download by tapping them, so use a phone
   app that does it for you (for example **Wear Installer** or **Bugjaeger**), or
   [ADB](https://developer.android.com/tools/adb): `adb install Farpath-vX.apk`.
3. On the watch, press and hold the current watch face, swipe to the end, tap **Add watch face**
   and choose **Farpath**.

Only download Farpath from this page. Copies from other places could have been changed.

Found a problem or have an idea? Open an [issue](../../issues).

## Good to know

- Your watch needs Wear OS 4 or newer. It has only been tried on a Galaxy Watch7 so far.
- When your watch dims (with Always On Display turned on), it shows only the time, a thin outline of
  the place and your path.
- The clock uses the [Geist](https://github.com/vercel/geist-font) font (SIL Open Font License),
  with the numbers moved closer together.

## Made with AI

This watch face was designed and built with the help of AI: [Claude](https://claude.com/claude-code)
wrote the face, tested it and took the pictures, working from my ideas, feedback and testing.
