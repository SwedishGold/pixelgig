# Pixelgig Live 🔺

**My Android home screen plays gigs.**

I built Pixelgig on my phone with Codex for fellow **Angine de Poitrine** fans. I wanted two tiny pixel musicians to look like they were listening to each other. Watch for the nod before a riff, the drummer lifting a stick and the crowd jumping a moment later.

![Pixelgig Live: the duo on stage, a drum close-up and the full Fabienk player](media/stage.png)

**[Watch Pixelgig Live Cut (44 seconds, MP4)](https://github.com/SwedishGold/pixelgig/raw/main/media/Pixelgig-Live-Cut.mp4)**

See the language switch, camera controls and Concert Mode on Android. The screen recording features excerpts from *Fabienk*, *Mata Zyklek* and *Sherpa* by Angine de Poitrine.

**[Watch the 16-second trailer](media/trailer.mp4) · [Vertical video](media/vertical.mp4) · [Download Beta 6](https://github.com/SwedishGold/pixelgig/releases/download/v0.6.0-beta.6/Pixelgig-Live.owl) · [Svenska](README.sv.md)**

The 16-second trailer and vertical video use an original chiptune soundtrack. The Owl file contains no music. Pixelgig plays along with **your** music.

## Your first gig

**Play music in your own Spotify or YouTube Music app.** Pixelgig follows Android’s active media session. You don’t sign in to Pixelgig or give it an API key.

### Install on Android

1. Install [omalauncher from Google Play](https://play.google.com/store/apps/details?id=dev.omalauncher) and complete its Linux setup. Use a version with Owl 23 or newer. Pixelgig is a home screen page, not an APK.
2. On your phone, [download Pixelgig-Live.owl](https://github.com/SwedishGold/pixelgig/releases/download/v0.6.0-beta.6/Pixelgig-Live.owl). **That’s the only file you need.** Skip the source ZIP and videos.
3. In omalauncher, open the app drawer → **Linux → Terminal**. Run this command, then select `Pixelgig-Live.owl` in Android’s Downloads folder:

   ```sh
   omalauncher pick
   ```

4. The picker copies the file into Linux. In the same terminal, run:

   ```sh
   mkdir -p ~/.config/omalauncher/widgets && cp -i ~/Downloads/Pixelgig-Live.owl ~/.config/omalauncher/widgets/
   ```

   If asked to overwrite an existing version, answer `n` unless you’ve backed it up and want to replace it. If the file isn’t found, check the exact name with `ls ~/Downloads` — a second download may have a suffix.
5. Return to omalauncher’s first home page. **Swipe right** to visit the pages on the left. Look for Pixelgig on page `-3` or the next free page. To uninstall, move the Owl file out of the widgets folder.

### Start the show

Allow **notification access** for omalauncher if you trust it. If there’s no prompt, search Android Settings for *Notification access* and select omalauncher. This is different from allowing an app to send notifications.

Play the **album version of Fabienk by Angine de Poitrine** on your phone. Return to Pixelgig while the music keeps playing. Check that the song title appears and the playback time advances. Choose **13 TRACKS → Camera → Auto**, then **Concert Mode**. Tap the stage to return.

| Player | What to expect |
| --- | --- |
| Spotify | Start the album track in Spotify. Choose **This phone** rather than a remote Spotify Connect device for the first test. |
| YouTube Music | Choose **Song** rather than **Video** when available. Playback must continue when you leave the app; this may require Premium. Open YouTube Music yourself — the Spotify shortcut only opens Spotify. |
| Other Android players | May work if they share the artist, title, duration and playback position through Android’s media session. |

These are compatibility guidelines, not a guarantee for every player or phone. **No title?** Pause other players, check notification access and resume the song. **Title but no timed cuts?** Try the album recording: a video intro or live edit can put the duration outside the two-second tolerance.

### Platform credit

Thank you, [Simon Schubert (@simonschubert)](https://x.com/simonschubert), for creating [omalauncher](https://github.com/SimonSchubert/omalauncher). Your platform made it possible for me to turn a page on my phone into a concert venue.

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