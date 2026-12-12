# Pixelgig Live 🔺

**En konsert på startsidan, gjord av ett fan för andra fans.** [English](README.md)

Jag heter **Andreas Hillborgh** och bygger prototyper med hjälp av AI. Jag skapade Pixelgig direkt i telefonen med Codex. Det roligaste var att få två små pixelmusiker att se ut som om de lyssnar på varandra. Håll utkik efter nickningen före ett riff, trumstocken som lyfts och publiken som hoppar strax efteråt.

![Duon, trummisen i närbild och spelaren i Pixelgig](media/stage.png)

**[Se Pixelgig Live Cut (44 sekunder, MP4)](https://github.com/SwedishGold/pixelgig/raw/main/media/Pixelgig-Live-Cut.mp4)**

Se hur du byter språk, väljer kamera och öppnar konsertläget på Android. I skärminspelningen hörs delar av *Fabienk*, *Mata Zyklek* och *Sherpa* av Angine de Poitrine.

[Se trailern](media/trailer.mp4) · [Stående klipp](media/vertical.mp4) · [Hämta Beta 6](https://github.com/SwedishGold/pixelgig/releases/download/v0.6.0-beta.6/Pixelgig-Live.owl)

## Första spelningen

**Spela musiken i din egen Spotify- eller YouTube Music-app.** Pixelgig följer Androids aktiva mediesession. Du behöver varken logga in i Pixelgig eller ange någon API-nyckel.

### Installera på Android

1. Installera [omalauncher från Google Play](https://play.google.com/store/apps/details?id=dev.omalauncher) och slutför Linux-installationen i appen. Du behöver Owl 23 eller senare. Pixelgig är en sida på hemskärmen, inte en separat APK.
2. [Hämta Pixelgig-Live.owl](https://github.com/SwedishGold/pixelgig/releases/download/v0.6.0-beta.6/Pixelgig-Live.owl) på telefonen. **Det är den enda fil du behöver.** Hoppa över zip-filen och videoklippen.
3. Öppna applådan i omalauncher och välj **Linux → Terminal**. Kör kommandot nedan och välj sedan `Pixelgig-Live.owl` i Androids mapp **Hämtade filer**:

   ```sh
   omalauncher pick
   ```

4. Filen kopieras nu till Linux. Kör följande i samma terminal:

   ```sh
   mkdir -p ~/.config/omalauncher/widgets && cp -i ~/Downloads/Pixelgig-Live.owl ~/.config/omalauncher/widgets/
   ```

   Om du får frågan om du vill skriva över en äldre version, svara `n` om du inte har säkerhetskopierat den och vill ersätta den. Hittas inte filen? Kontrollera namnet med `ls ~/Downloads`. En extra nedladdning kan ha fått ett tillägg i namnet.
5. Gå tillbaka till första hemskärmen i omalauncher. **Svep med fingret åt höger** för att se sidorna till vänster. Leta efter Pixelgig på sidan `-3` eller nästa lediga sida. För att avinstallera flyttar du ut Owl-filen ur mappen `widgets`.

### Starta konserten

Ge omalauncher **aviseringsåtkomst** om du litar på appen. Om frågan inte dyker upp, sök efter *aviseringsåtkomst* i Androids inställningar och välj omalauncher. Det är inte samma sak som att tillåta appen att skicka aviseringar.

Spela **albumversionen av Fabienk med Angine de Poitrine** på telefonen. Gå tillbaka till Pixelgig medan musiken spelar. Kontrollera att låttiteln syns och att tiden går framåt. Under **13 TRACKS** kan du välja svenska och ställa kameran på **Auto**. Tryck på **Concert Mode** för helskärm och på scenen för att gå tillbaka.

| Musikspelare | Så får du bäst resultat |
| --- | --- |
| Spotify | Starta albumspåret i Spotify. Välj den här telefonen vid första testet, inte en annan enhet via Spotify Connect. |
| YouTube Music | Välj **Låt** i stället för **Video** när valet finns. Musiken måste fortsätta när du lämnar appen, vilket kan kräva Premium. Öppna YouTube Music själv – Spotify-genvägen öppnar bara Spotify. |
| Andra Androidspelare | Kan fungera om de delar artist, titel, längd och uppspelningsposition via Androids mediesession. |

Det här är vägledning, inte en garanti för alla appar och telefoner. **Ingen titel?** Pausa andra spelare, kontrollera aviseringsåtkomsten och starta låten igen. **Titel men inga tajmade kamerabyten?** Prova albumversionen. Ett videointro eller en liveversion kan göra att längden avviker med mer än två sekunder.

Håll in triangeln under uppspelning för en rytmutmaning eller prova tre snabba tryck. [Alla kontroller på engelska](GUIDE.txt)

### Tack till Simon Schubert

Tack [Simon Schubert (@simonschubert)](https://x.com/simonschubert) för att du skapade [omalauncher](https://github.com/SimonSchubert/omalauncher). Din plattform gjorde det möjligt för mig att förvandla en sida på telefonen till en konsertscen.

## Så följer scenen musiken

I [Owl-filen](Pixelgig-Live.owl) finns uppskattade tidpunkter för rörelser, ljus och kamerabyten för 13 inspelningar, inklusive Gabriel Champagnes C64-version av *Fabienk*. Pixelgig använder låtuppgifter, längd och spelarens tidsposition, inte mikrofonen. Andra versioner eller saknade uppgifter kan ge enklare animationer. Tryck i takt på scenen för att ange tempot själv. Håll in för att återställa.

Sidan läser medieinformation och strömsparläge, letar efter Spotify i applistan och kan styra uppspelningen. Inställningar och framsteg kan sparas lokalt, liksom manuella rytmval kopplade till artist, låt och album. Själva Owl-filen gör inga nätverksanrop.

## Lyssna på Angine de Poitrine

[Officiell webbplats och turné](https://anginedepoitrine.com/en) · [Bandcamp](https://anginedepoitrine.bandcamp.com/music) · [YouTube](https://www.youtube.com/@AnginePoitrine)

Pixelgig är en inofficiell hyllning utan koppling till artisterna. Owl-filen innehåller ingen musik. Den korta trailern och det stående klippet har egen chiptunemusik.

**Andreas Hillborgh** · [X](https://x.com/swedish_gold) · [LinkedIn](https://www.linkedin.com/in/andreas-hillborgh-51581371/) · [Portfolio](https://swedishgold.github.io/portfolio/)