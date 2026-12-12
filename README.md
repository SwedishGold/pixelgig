# Pixelgig Live 🔺

**My Android home screen plays gigs.**

I built Pixelgig on my phone with Codex for fellow **Angine de Poitrine** fans. I wanted two tiny pixel musicians to look like they were listening to each other. Watch for the nod before a riff, the drummer lifting a stick and the crowd jumping a moment later.

![Pixelgig Live: the duo on stage, a drum close-up and the full Fabienk player](media/stage.png)

**[Watch the 16-second trailer](media/trailer.mp4) · [Vertical video](media/vertical.mp4) · [Download Beta 6](https://github.com/SwedishGold/pixelgig/releases/download/v0.6.0-beta.6/Pixelgig-Live.owl) · [Svenska](README.sv.md)**

The clips use an original chiptune soundtrack. Pixelgig plays along with **your** music. No band recordings are included.

## Your first gig

1. You need [omalauncher](https://github.com/SimonSchubert/omalauncher) on Android with Owl 23 or newer. Pixelgig is a home screen page, not a standalone APK.
2. Save `Pixelgig-Live.owl` in `~/.config/omalauncher/widgets/` **inside the launcher's Linux environment**. Back up any previous copy first. Look for page `-3` or the next free page on the left.
3. Start the album version of **Fabienk** in your usual Android music player. The launcher may ask for notification access to read the active media session. Only grant it if you trust the launcher.
4. Open **13 TRACKS → Camera → Auto**, then tap **Concert Mode**. Tap the stage to bring the controls back. To uninstall, move the Owl file out of the widgets folder.

<a href="media/vertical.mp4"><img align="right" width="205" src="media/crowd.png" alt="The duo and the front row under the stage lights — open the vertical clip"></a>

## Things to try between riffs

- Switch from the whole stage to **Strings**, **Drums**, **Crowd**, **Pedals** or **Side**. Turn on **VHS / CRT** for scanlines.
- Hold the triangle during playback for an eight-beat rhythm challenge. Or tap it three times quickly and see what happens.
- Keep the page open through each complete recording. Collect all 13 stars for an encore.
- Choose English, Swedish, French, Spanish or Japanese under **13 TRACKS**.

[Full controls and hidden features](GUIDE.txt)

<br clear="right">

## How the show follows the music

The [Owl source](Pixelgig-Live.owl) contains timing maps for 13 recordings: the two albums plus Gabriel Champagne’s C64 version of *Fabienk*. Pixelgig matches track metadata and checks the duration against the expected recording (within two seconds). It uses the player’s reported position to time gestures, camera cuts and lighting. These are estimated cues, not live microphone analysis. Different edits or missing metadata can mean simpler animation. Tap along on the stage to set a tempo manually; hold to reset.

**Privacy:** The page reads Android media information, checks for Spotify or Spotify Lite in the app list and reads power mode. It can send playback controls to your player. Preferences, progress and manual timing settings keyed by artist, title and album can persist locally. The Owl file contains no network requests. Notification access belongs to the launcher and is broader than this page’s needs.

## Support the band

[Official site & tour dates](https://anginedepoitrine.com/en) · [Bandcamp](https://anginedepoitrine.bandcamp.com/music) · [YouTube](https://www.youtube.com/@AnginePoitrine)

This is an independent fan project, not affiliated with or endorsed by Angine de Poitrine or the other artists mentioned here.

## Behind Pixelgig

I’m **Andreas Hillborgh**, an independent creator in Sweden. I build prototypes with AI, from local knowledge tools to a pixel concert on my phone. I made this one for fun, and for fans who want to see the show from the drummer’s side for a change.

[X · @swedish_gold](https://x.com/swedish_gold) · [LinkedIn](https://www.linkedin.com/in/andreas-hillborgh-51581371/) · [Portfolio](https://swedishgold.github.io/portfolio/)

Spot a missed cue? [Open an issue](https://github.com/SwedishGold/pixelgig/issues/new) with the recording, timestamp, player and launcher version. Please crop private notifications and account details out of screenshots.
