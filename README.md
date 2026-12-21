# RangeBook — Privacy Policy

_Last updated 19 December 2026. Applies to RangeBook (`se.cloudsite.rangebook`) on Android._

**Short version:** The developer collects nothing. RangeBook has no accounts, no advertising, no
analytics and no crash reporting of its own, and no server. Your tests, photos, registers and reports
stay on your device. When you ask for the weather, a map or a place name, the app asks a public
service directly, sending only the position or search text needed. Reading ammunition boxes and
chronograph displays happens entirely on your device.

Contact: **rangebookapp@gmail.com**

_[Svensk version nedan](#rangebook--integritetspolicy)_

---

## 1. Who is responsible

RangeBook is developed and published by the developer listed on the app's Google Play store
listing. Questions about this policy can be sent to rangebookapp@gmail.com.

## 2. What the developer collects

Nothing. The developer does not receive, store, sell or share any personal data from this app.
There is no developer server, no user account, no sign-in and no cloud sync, and the app contains
no advertising, analytics or crash-reporting code of its own.

## 3. What the app stores on your device

In the app's own private storage, and nowhere else:

- Ammunition tests: date, place, shooter, weapon, distance, weather, chronograph figures, marked
  holes, comments.
- Your registers: weapons, sights, suppressors, ammunition and places, including a place's
  coordinates and direction of fire if you give them.
- Photos of targets and chronograph displays you take or pick.
- Generated PDF reports and your settings.

## 4. When the app uses the network

Only for these, each started by something you do in the app. The app talks to the service directly;
nothing passes through the developer.

| What you do | Service | What is sent |
| --- | --- | --- |
| Get the weather for a test, or give a place a position (for its height above the sea) | MET Norway (the Norwegian Meteorological Institute, api.met.no) | The position, rounded to about 1 km |
| Open the map of a place | OpenStreetMap, and Esri (ArcGIS) for the satellite view | Which map squares to show, which reveals the area you look at |
| Look up an address, or search for a place | Google's geocoder on your phone, else Esri (ArcGIS) | The position (Esri: rounded to about 10 m) or the text you searched for |
| Tap a link (a maker's product page or reticle drawing, a product search) | Your web browser | What the link opens |

Each service sees your device's IP address, as any web request does, and handles it under its own
privacy policy. The app identifies itself to OpenStreetMap and MET Norway as "RangeBook" with its
version number and the app's contact address, and nothing about you.

## 5. Text recognition (Google ML Kit)

Reading an ammunition box or a chronograph display uses Google's ML Kit text recognition, built
into the app. It runs on your device: the pictures and the text read from them are not sent
anywhere. ML Kit would normally also report statistics about its own use to Google (see
[Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure));
RangeBook removes the part of ML Kit that uploads them, so they are discarded on the device.

## 6. Camera and location

- **Camera** (`CAMERA`): asked for the first time you photograph a target or a chronograph or scan a
  box. Photos are saved in the app's private storage. In Settings you can choose your phone's own
  camera app instead.
- **Location** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`): asked for only when you press
  "Get my position" on a place. The position is saved with that place and used for its weather
  and map, as in section 4. The app never tracks your location in the background.

## 7. When data leaves your device because you send it

- **Share or save a PDF report**: you pick the app or folder it goes to.
- **Backup**: writes one file with all your data to a place you choose, and restores from it.
- **Training data**: exports your marked targets as a file to a place you choose, for improving
  hole detection. It goes nowhere unless you send it on.

Once you have sent a file elsewhere, that recipient's terms apply to it.

## 8. Android backup

The app opts out of Android's Auto Backup, so your data is not copied into your Google account's
device backup. The only backup is the one you make in the app: Settings → Backup. Make one before
you reset or replace your phone, or uninstall the app.

## 9. Children

RangeBook is a tool for adult sport shooters. It is not directed at children.

## 10. Your rights

The developer holds no copy of your data, so there is nothing for us to disclose, correct or erase.
You hold the only copy: delete tests and register entries in the app, or uninstall the app to remove
everything. The backup file gives you all of it in a portable form. If you are in the EU or EEA and
believe the developer does process data about you, contact us.

## 11. Changes to this policy

If a future version changes what is described here, for example by adding purchases through Google
Play, this page is updated before that version is released, and the date at the top changes.

## 12. Contact

rangebookapp@gmail.com

---
---

# RangeBook — Integritetspolicy

_Senast uppdaterad 19 december 2026. Gäller RangeBook (`se.cloudsite.rangebook`) för Android._

**Kort sagt:** Utvecklaren samlar inte in någonting. RangeBook har inga konton, ingen reklam, ingen
egen analys eller kraschrapportering och ingen server. Dina tester, foton, register och rapporter
stannar på din telefon. När du ber om väder, en karta eller ett ortnamn frågar appen en öppen
tjänst direkt och skickar bara den position eller söktext som behövs. Avläsning av ammunitionsaskar
och kronografens display sker helt på telefonen.

Kontakt: **rangebookapp@gmail.com**

## 1. Ansvarig

RangeBook utvecklas och ges ut av den utvecklare som anges i appens listning på Google Play.
Frågor om policyn skickas till rangebookapp@gmail.com.

## 2. Vad utvecklaren samlar in

Ingenting. Utvecklaren tar inte emot, lagrar, säljer eller delar några personuppgifter från appen.
Det finns ingen server hos utvecklaren, inga användarkonton, ingen inloggning och ingen
molnsynkronisering, och appen har ingen egen kod för reklam, analys eller kraschrapportering.

## 3. Vad appen sparar på telefonen

I appens eget privata utrymme, och ingen annanstans:

- Ammunitionstester: datum, plats, skytt, vapen, avstånd, väder, kronografens värden, markerade
  hål och kommentarer.
- Dina register: vapen, riktmedel, ljuddämpare, ammunition och platser, med platsens koordinater
  och skjutriktning om du anger dem.
- Foton av tavlor och kronografens display som du tar eller väljer.
- PDF-rapporter du skapar och dina inställningar.

## 4. När appen använder nätet

Bara till följande, och alltid för att du gör något i appen. Appen frågar tjänsten direkt; inget
går via utvecklaren.

| Det du gör | Tjänst | Det som skickas |
| --- | --- | --- |
| Hämtar väder till ett test, eller ger en plats en position (för höjden över havet) | MET Norway (Meteorologisk institutt, api.met.no) | Positionen, avrundad till ungefär 1 km |
| Öppnar kartan för en plats | OpenStreetMap, och Esri (ArcGIS) för satellitbilden | Vilka kartrutor som ska visas, vilket avslöjar området du tittar på |
| Slår upp en adress eller söker efter en plats | Telefonens geokodare från Google, annars Esri (ArcGIS) | Positionen (Esri: avrundad till ungefär 10 m) eller texten du sökte på |
| Trycker på en länk (tillverkarens sida eller riktmedelsritning, en produktsökning) | Din webbläsare | Det länken öppnar |

Varje tjänst ser telefonens IP-adress, som vid alla anrop på nätet, och hanterar den enligt sin
egen integritetspolicy. Mot OpenStreetMap och MET Norway presenterar sig appen som "RangeBook" med
sitt versionsnummer och appens kontaktadress, och inget om dig.

## 5. Textigenkänning (Google ML Kit)

Att läsa av en ammunitionsask eller kronografens display görs med Googles ML Kit, som är inbyggt i
appen. Det körs på telefonen: bilderna och den lästa texten skickas ingenstans. Normalt skickar ML
Kit också statistik om sin egen användning till Google (se
[Googles redovisning för ML Kit](https://developers.google.com/ml-kit/android-data-disclosure)).
RangeBook tar bort den del av ML Kit som laddar upp statistiken, så den kastas på telefonen.

## 6. Kamera och plats

- **Kamera** (`CAMERA`): frågas första gången du fotar en tavla eller en kronograf eller läser av en
  ask. Foton sparas i appens privata utrymme. I Inställningar kan du välja telefonens egen
  kameraapp i stället.
- **Plats** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`): frågas bara när du trycker på
  "Hämta min position" för en plats. Positionen sparas med platsen och används för väder och karta, som
  i avsnitt 4. Appen följer aldrig din position i bakgrunden.

## 7. När uppgifter lämnar telefonen för att du skickar dem

- **Dela eller spara en PDF-rapport**: du väljer appen eller mappen den går till.
- **Säkerhetskopia**: skriver en fil med alla dina uppgifter till en plats du väljer, och läser
  tillbaka från den.
- **Träningsdata**: exporterar dina markerade tavlor som en fil till en plats du väljer, för att
  förbättra hålhittningen. Den går ingenstans om du inte skickar den vidare.

När du har skickat en fil vidare gäller mottagarens villkor för den.

## 8. Säkerhetskopiering i Android

Appen har valt bort Androids automatiska säkerhetskopiering, så dina uppgifter kopieras inte till
säkerhetskopian i ditt Google-konto. Den enda säkerhetskopian är den du gör i appen:
Inställningar → Säkerhetskopia. Gör en innan du återställer eller byter telefon eller avinstallerar
appen.

## 9. Barn

RangeBook är ett verktyg för vuxna sportskyttar och riktar sig inte till barn.

## 10. Dina rättigheter

Utvecklaren har ingen kopia av dina uppgifter, så det finns inget för oss att lämna ut, rätta eller
radera. Du har den enda kopian: radera tester och poster i registren i appen, eller avinstallera
appen för att ta bort allt. Säkerhetskopian ger dig allt i en flyttbar form. Om du finns inom EU
eller EES och anser att utvecklaren ändå behandlar uppgifter om dig, kontakta oss.

## 11. Ändringar i policyn

Om en kommande version ändrar något som beskrivs här, till exempel genom att lägga till köp via
Google Play, uppdateras sidan innan den versionen släpps, och datumet högst upp ändras.

## 12. Kontakt

rangebookapp@gmail.com
