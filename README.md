# RangeBook — Privacy Policy

_Last updated 27 December 2026. Applies to RangeBook (`se.cloudsite.rangebook`) on Android._

**Short version:** The developer collects nothing. RangeBook has no accounts of its own, no advertising, no
analytics and no crash reporting of its own, and the developer runs no server for it. Your tests, photos, registers and reports
stay on your device unless you send them somewhere yourself, for example as a backup to a server of your own. When you ask for the weather, a map or a place name, the app asks an outside
service directly, sending only the position or search text needed. At start it asks Google Play
whether there is a newer version. Finding the holes in a target and
reading ammunition boxes and chronograph displays happen entirely on your device. If you buy the
report, Google Play handles the payment.

Contact: **rangebookapp@gmail.com**

_[Svensk version nedan](#rangebook--integritetspolicy)_

---

## 1. Who is responsible

RangeBook is developed and published by the developer listed on the app's Google Play store
listing. Questions about this policy can be sent to rangebookapp@gmail.com.

## 2. What the developer collects

Nothing through the app itself. The developer does not receive, store, sell or share any personal data from this app.
There is no developer server, no account with the developer and no cloud sync run by the developer, and the app contains
no advertising, analytics or crash-reporting code of its own. If you connect a server of your own (section 7), you log in to
that server; the developer receives neither the login nor the files. The one exception is a purchase,
described in section 8.

If you write to rangebookapp@gmail.com, the developer receives your address and what you send. It is used only to answer
you and to fix the problem, and is deleted when you ask.

**How to check it yourself:** the app works in flight mode with Wi-Fi off, apart from the things in section 4 that need a network.
Android's settings show how much data the app has used. To see which servers it contacts, use a tool that lists an app's
connections on the phone, such as PCAPdroid: expect only those in section 4, your own server if you have connected one, and
those that Google Play uses. None of them is the developer's.

## 3. What the app stores on your device

In the app's own private storage (copies go elsewhere only as described in section 7):

- Ammunition tests: date, place, shooter, weapon, distance, weather, chronograph figures, marked
  holes, comments.
- Your registers: weapons, sights, suppressors, ammunition and places, including a place's
  coordinates and direction of fire if you give them.
- If you load your own ammunition: your recipes, loaded batches and case lots.
- Photos of targets you take or pick. A photo of a chronograph display or an ammunition box, taken in the app or
  shared to it from another app, is only read, and the app's copy is then deleted.
- Whether the report is bought.
- Generated PDF reports and your settings.
- The key made from your backup password, encrypted by your phone (Android Keystore). The password itself is not stored.
- If you connect a server: its address, your user name and the app password or link password, encrypted by your phone (Android Keystore), and
  when a backup was last saved there. None of this is put in a backup.
- If you use sync: the key the devices share, encrypted by your phone, and what this device knew of the others at the last sync, which includes
  a copy of your tests, registers and settings.
- Map squares you have looked at, for up to 60 days, so they need not be fetched again.

## 4. When the app uses the network

Only for the services in the table, each started by something you do in the app, and for Google Play
as described below it. The app talks to the service directly; nothing passes through the developer.

| What you do | Service | What is sent |
| --- | --- | --- |
| Get the weather for a test, or give a place a position (for its height above the sea) | MET Norway (the Norwegian Meteorological Institute, api.met.no) | The position, rounded to about 1 km |
| Open the map of a place | OpenStreetMap, and Esri (ArcGIS) for the satellite view | Which map squares to show, which reveals the area you look at |
| Look up an address, search for a place, get your position for a place, or move the point on its map (its address and height above the sea are then looked up) | Google's geocoder on your phone, else Esri (ArcGIS) | The position (Esri: rounded to about 10 m) or the text you searched for |
| Tap a link (a maker's product page or reticle drawing, a product search) | Your web browser | What the link opens |
| Connect your own server, save a backup to it, list or restore backups there, sync, or disconnect it | Your own server (WebDAV), and your web browser for a Nextcloud login | Your login to that server, the encrypted backup or sync files and their names, a small test file when connecting, and the app's name and version |

Each service sees your device's IP address, as any web request does, and handles it under its own
privacy policy. The app identifies itself to OpenStreetMap, Esri and MET Norway as "RangeBook" with its
version number and the app's contact address, and nothing about you. The connection to your own server is encrypted (https).

**Google Play:** by itself, at start and now and then on the start page, the app asks the Google Play
app on your phone whether there is a newer version, and at start whether you have bought the report
(section 8). For the version question Google uses device metadata, the app's version and which of its
modules are installed; it is encrypted, not passed on to others and deleted after a fixed time,
[according to Google](https://developer.android.com/guide/playcore/in-app-updates). The developer
receives none of it. Without Google Play on the phone, nothing is sent.

## 5. Hole finding and text recognition

Suggesting where the holes in a target are uses a model built into the app. It runs on your
device, and the photo is not sent anywhere.


Reading an ammunition box or a chronograph display uses Google's ML Kit text recognition, built
into the app. It runs on your device: the pictures and the text read from them are not sent
anywhere. ML Kit would normally also report statistics about its own use to Google (see
[Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure));
RangeBook removes the part of ML Kit that uploads them, so they are discarded on the device.

Barcodes on a box, the QR code of a recovery code and the one for connecting another device (section 7) are read by code built into the app, on your device.
The pictures of them are not sent anywhere. What the code for connecting
holds about your server is used only to connect to that server.

## 6. Camera and location

- **Camera** (`CAMERA`): asked for the first time you photograph a target or a chronograph, scan a
  box, scan a recovery code or the code for connecting another device, or aim the phone for a direction of fire (nothing is photographed then). Such a
  QR code is read straight from the camera's picture in the app, and no photo of it is taken or saved (versions 0.12.0 to 0.14.0 took a photo, read it and deleted it). Photos of targets are saved in the app's private storage. For other photos you can choose your
  phone's own camera app in Settings.
- **Location** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`): asked for only when you press
  "Get my position" on a place, get the weather for a test where no place with coordinates is chosen, or
  get the weather on the ballistics page. That page asks where the phone is, since the weather is wanted
  here and now; without a position it uses the place of the latest test with the weapon. For a place
  the position is saved with it and used for its weather and map, as in section 4; for the weather alone it
  is not saved. Once allowed, the phone's last known position is also used, on the phone only, to correct
  the compass when you aim for a direction of fire. The app never tracks your location in the background.

## 7. When data leaves your device because you send it

- **Share or save a PDF report**: you pick the app or folder it goes to.
- **Backup**: writes one file with your tests, photos, registers and settings to a place you choose, or to a server of your own that you connect, and restores from it. No backup is sent until you press the button. From version 0.12.0 the
  file is encrypted with a password you choose. The developer has neither the password nor the file and cannot open it
  for you. If you keep the file with a cloud service or on a server, whoever runs it can still see your account, your IP address, and the files' names, sizes, number
  and times. No encryption is guaranteed to be safe for ever, and a password that is easy to guess protects poorly.
  Backups made with earlier versions are not encrypted.
- **Recovery code**: opens, without the password, the backups saved with the password it was made from, and the sync files if sync was begun
  with that password. Anyone who has both the code and such files can read them. If you choose to print the code, or save it as a PDF, it goes to the
  printer or place you pick. Choosing a password again, even the same one, makes a new code. Sync between several
  devices keeps the password it began with: the old password and code still open the sync files. To change that, disconnect every device, delete the
  folder sync on the server, and sync again.
- **Your own server**: logging in to Nextcloud happens in your web browser; the app gets a password of its own and never sees yours. That password can
  reach the whole account (files and more, such as calendar and contacts), though the app only uses the folder RangeBook. A shared link reaches that folder only. Disconnecting removes the
  app's password at Nextcloud when the server can be reached.
- **Sync** (experimental, from version 0.13.0): keeps your own devices alike through the server you have connected, and only when you press Sync. Your tests,
  photos, registers and settings, and the name of each device's model, are encrypted on the device before they are sent. Whoever runs the server can see how many devices and
  photos there are, the files' sizes and when you sync. A change or deletion you sync reaches your other devices when they sync.
- **Connecting another device** (from version 0.14.0): the app can show a QR code for your next device. It holds the server's address, the key the sync files are
  encrypted with and, unless you logged in to Nextcloud in the browser, the user name and password, or link password, for the server. The key can also open
  backups saved with the same backup password. Anyone who photographs the code gets the key, and with a password in it can get into the server as you. If your phone
  has a screen lock, it is asked for first; without one the code is shown straight away. It is shown for one minute at most, and the app blocks screenshots
  meanwhile. Nothing is sent when it is shown.
- **Password manager**: if you use one, Android lets it fill in and save the backup password.

Versions up to 0.8.0 could also export training data (photos of marked targets and chronograph
displays) to a file you chose to make. That is gone from version 0.9.0.

Once you have sent a file elsewhere, that recipient's terms apply to it.

## 8. Purchases

The PDF report can be bought in the app. The purchase goes through Google Play: Google handles the
payment under its own terms and privacy policy, and the app never sees your card or account
details. The app asks Google Play which products your Google account owns, so a purchase follows
you to a new phone. Google gives the developer the order details it gives every seller on Google
Play, and the developer uses them only for accounting, refunds and support. They are kept as long as bookkeeping law requires.

## 9. Android backup

The app opts out of Android's Auto Backup, so your data is not copied into your Google account's
device backup. Some phones may still copy app data when you transfer directly to a new phone. The backup to rely on is the one you make in the app: Settings → Backup. Make one before
you reset or replace your phone, or uninstall the app.

## 10. Children

RangeBook is a tool for adult sport shooters. It is not directed at children.

## 11. Your rights

The developer holds no copy of the data in the app. What the developer may have is the order details of a purchase
(section 8), and your e-mail if you have written to us (section 2), so there is little for us to disclose, correct or erase.
Your data is only where you have put it: delete tests and register entries in the app, or uninstall the app to remove
everything on the phone. Backups, sync files and reports you have saved elsewhere are yours to delete there. Neither uninstalling nor disconnecting removes
files on a server: delete them there. Uninstalling also leaves the app's password at Nextcloud: disconnect first, or remove it in Nextcloud under Security. The backup gives you your tests, photos, registers and
settings in one file, which RangeBook can read on another phone. If you are in the EU or EEA and
believe the developer does process data about you, contact us.

## 12. Changes to this policy

If a future version changes what is described here, this page is updated before that version is released, and the date at the top changes.

## 13. Contact

rangebookapp@gmail.com

---
---

# RangeBook — Integritetspolicy

_Senast uppdaterad 27 december 2026. Gäller RangeBook (`se.cloudsite.rangebook`) för Android._

**Kort sagt:** Utvecklaren samlar inte in någonting. RangeBook har inga egna konton, ingen reklam, ingen
egen analys eller kraschrapportering, och utvecklaren har ingen server för appen. Dina tester, foton, register och rapporter
stannar på din telefon om du inte själv skickar dem någonstans, till exempel som säkerhetskopia till en egen server. När du ber om väder, en karta eller ett ortnamn frågar appen en extern
tjänst direkt och skickar bara den position eller söktext som behövs. Vid start frågar den Google Play
om det finns en nyare version. Att hitta hålen i en tavla och
läsa av ammunitionsaskar och kronografens display sker helt på telefonen. Köper du rapporten sköter
Google Play betalningen.

Kontakt: **rangebookapp@gmail.com**

## 1. Ansvarig

RangeBook utvecklas och ges ut av den utvecklare som anges i appens listning på Google Play.
Frågor om policyn skickas till rangebookapp@gmail.com.

## 2. Vad utvecklaren samlar in

Ingenting genom själva appen. Utvecklaren tar inte emot, lagrar, säljer eller delar några personuppgifter från appen.
Det finns ingen server hos utvecklaren, inga konton hos utvecklaren och ingen molnsynkronisering hos
utvecklaren, och appen har ingen egen kod för reklam, analys eller kraschrapportering. Ansluter du en egen server (avsnitt 7) loggar du
in på den; utvecklaren får varken inloggningen eller filerna. Det enda undantaget är
ett köp, som beskrivs i avsnitt 8.

Skriver du till rangebookapp@gmail.com får utvecklaren din adress och det du skickar. Det används bara för att svara dig
och rätta felet, och raderas när du ber om det.

**Så kan du kontrollera det själv:** appen fungerar i flygplansläge med wifi avstängt, förutom det i avsnitt 4 som behöver ett nät.
I Androids inställningar syns hur mycket data appen har använt. Vill du se vilka servrar den kontaktar kan du använda ett
verktyg som visar en apps anslutningar på telefonen, till exempel PCAPdroid. Där ska bara de i avsnitt 4 synas, din egen server
om du har anslutit en, och de som Google Play använder. Ingen av dem är utvecklarens.

## 3. Vad appen sparar på telefonen

I appens eget privata utrymme (kopior hamnar på andra ställen bara enligt avsnitt 7):

- Ammunitionstester: datum, plats, skytt, vapen, avstånd, väder, kronografens värden, markerade
  hål och kommentarer.
- Dina register: vapen, riktmedel, ljuddämpare, ammunition och platser, med platsens koordinater
  och skjutriktning om du anger dem.
- Om du laddar själv: dina recept, laddade serier och hylspartier.
- Foton av tavlor som du tar eller väljer. Ett foto av kronografens display eller en ammunitionsask, taget i appen
  eller delat till den från en annan app, läses bara av, och sedan raderas appens kopia.
- Om rapporten är köpt.
- PDF-rapporter du skapar och dina inställningar.
- Nyckeln som görs av ditt lösenord för säkerhetskopior, krypterad av telefonen (Android Keystore). Själva lösenordet sparas inte.
- Om du ansluter en server: dess adress, ditt användarnamn och applösenordet eller länkens lösenord, krypterat av telefonen (Android
  Keystore), och när en säkerhetskopia senast sparades där. Inget av detta följer med i en säkerhetskopia.
- Om du synkar: nyckeln som enheterna delar, krypterad av telefonen, och det enheten visste om de andra vid senaste synken. I det ingår
  en kopia av dina tester, register och inställningar.
- Kartrutor du har tittat på, i upp till 60 dagar, så att de inte behöver hämtas igen.

## 4. När appen använder nätet

Bara till tjänsterna i tabellen, och då för att du gör något i appen, och till Google Play enligt
nedan. Appen frågar tjänsten direkt; inget går via utvecklaren.

| Det du gör | Tjänst | Det som skickas |
| --- | --- | --- |
| Hämtar väder till ett test, eller ger en plats en position (för höjden över havet) | MET Norway (Meteorologisk institutt, api.met.no) | Positionen, avrundad till ungefär 1 km |
| Öppnar kartan för en plats | OpenStreetMap, och Esri (ArcGIS) för satellitbilden | Vilka kartrutor som ska visas, vilket avslöjar området du tittar på |
| Slår upp en adress, söker efter en plats, hämtar din position till en plats eller flyttar dess punkt på kartan (då hämtas dess adress och höjd över havet) | Telefonens geokodare från Google, annars Esri (ArcGIS) | Positionen (Esri: avrundad till ungefär 10 m) eller texten du sökte på |
| Trycker på en länk (tillverkarens sida eller riktmedelsritning, en produktsökning) | Din webbläsare | Det länken öppnar |
| Ansluter en egen server, sparar en säkerhetskopia dit, listar eller återställer därifrån, synkar eller kopplar från | Din egen server (WebDAV), och din webbläsare vid inloggning i Nextcloud | Din inloggning på servern, de krypterade säkerhetskopiorna eller synkfilerna och deras namn, en liten provfil vid anslutningen, och appens namn och version |

Varje tjänst ser telefonens IP-adress, som vid alla anrop på nätet, och hanterar den enligt sin
egen integritetspolicy. Mot OpenStreetMap, Esri och MET Norway presenterar sig appen som "RangeBook" med
sitt versionsnummer och appens kontaktadress, och inget om dig. Anslutningen till din egen server är krypterad (https).

**Google Play:** av sig själv, vid start och ibland på startsidan, frågar appen Google Play-appen på
telefonen om det finns en nyare version, och vid start om du har köpt rapporten (avsnitt 8). För
frågan om ny version använder Google uppgifter om enheten, appens version och vilka av dess moduler
som är installerade. De krypteras, lämnas inte vidare och raderas efter en bestämd tid,
[enligt Google](https://developer.android.com/guide/playcore/in-app-updates). Utvecklaren får inget
av det. Finns inte Google Play på telefonen skickas ingenting.

## 5. Hålhittning och textigenkänning

Förslagen på var hålen i en tavla sitter kommer från en modell som är inbyggd i appen. Den körs på
telefonen, och fotot skickas ingenstans.


Att läsa av en ammunitionsask eller kronografens display görs med Googles ML Kit, som är inbyggt i
appen. Det körs på telefonen: bilderna och den lästa texten skickas ingenstans. Normalt skickar ML
Kit också statistik om sin egen användning till Google (se
[Googles redovisning för ML Kit](https://developers.google.com/ml-kit/android-data-disclosure)).
RangeBook tar bort den del av ML Kit som laddar upp statistiken, så den kastas på telefonen.

Streckkoder på en ask, QR-koden på en återställningskod och den för att ansluta en enhet till (avsnitt 7) läses av kod som är inbyggd i appen, på telefonen.
Bilderna av dem skickas inte någonstans. Det som koden för att ansluta innehåller om din server används bara för att ansluta till
den servern.

## 6. Kamera och plats

- **Kamera** (`CAMERA`): frågas första gången du fotar en tavla eller en kronograf, läser av en
  ask, skannar en återställningskod eller koden för att ansluta en enhet till, eller siktar in en skjutriktning med telefonen (då tas inget
  foto). En sådan kod läses direkt ur kamerans bild i appen, och inget foto av den tas eller sparas (version 0.12.0 till 0.14.0 tog ett foto, läste av det och raderade det). Foton av tavlor sparas i appens privata utrymme. För andra foton kan du välja
  telefonens egen kameraapp i Inställningar.
- **Plats** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`): frågas bara när du trycker på
  "Hämta min position" för en plats, hämtar väder till ett test utan en vald plats med koordinater, eller
  hämtar väder på ballistiksidan. Den sidan frågar var telefonen är, eftersom vädret ska gälla här och nu;
  utan position används platsen för senaste testet med vapnet. För en plats
  sparas positionen med den och används för väder och karta, som i avsnitt 4. För bara vädret sparas den
  inte. Har du sagt ja används också telefonens senast kända position, bara på telefonen, för att rätta
  kompassen när du siktar in en skjutriktning. Appen följer aldrig din position i bakgrunden.

## 7. När uppgifter lämnar telefonen för att du skickar dem

- **Dela eller spara en PDF-rapport**: du väljer appen eller mappen den går till.
- **Säkerhetskopia**: skriver en fil med dina tester, foton, register och inställningar till en plats du väljer, eller till en egen
  server som du ansluter, och läser tillbaka från den. Ingen säkerhetskopia skickas förrän du trycker på knappen. Från version 0.12.0 krypteras filen med ett lösenord som du väljer. Utvecklaren har varken
  lösenordet eller filen och kan inte öppna den åt dig. Lägger du filen i en molntjänst eller på en server kan den som
  driver tjänsten ändå se ditt konto, din IP-adress och filernas namn, storlek, antal och tider. Ingen kryptering är garanterat säker för all framtid, och ett
  lösenord som är lätt att gissa skyddar dåligt. Säkerhetskopior från tidigare versioner är inte krypterade.
- **Återställningskod**: öppnar, utan lösenordet, de säkerhetskopior som sparats med det lösenord den gjordes av, och synkfilerna om synken
  påbörjades med det lösenordet. Den som har både koden och sådana filer kan läsa dem. Väljer du att skriva ut koden, eller spara den som PDF, går den till
  den skrivare eller plats du väljer. Väljer du lösenord på nytt, även samma, blir det en ny kod. Synk mellan
  flera enheter behåller lösenordet den började med: det gamla lösenordet och den gamla koden öppnar fortfarande synkfilerna. Vill du ändra det,
  koppla från alla enheter, ta bort mappen sync på servern och synka igen.
- **Egen server**: inloggning i Nextcloud sker i din webbläsare; appen får ett eget lösenord och ser aldrig ditt. Det lösenordet når hela
  kontot (filer och annat, till exempel kalender och kontakter), men appen använder bara mappen RangeBook. En delad länk når bara den mappen. När du kopplar från tas appens lösenord bort hos
  Nextcloud, om servern går att nå.
- **Synk** (experimentell, från version 0.13.0): håller dina egna enheter lika via servern du har anslutit, och bara när du trycker på Synka. Dina tester, foton,
  register och inställningar, och namnet på varje enhets modell, krypteras på enheten innan de skickas. Den som driver servern kan se hur många enheter och foton det
  finns, filernas storlek och när du synkar. En ändring eller radering som du synkar når dina andra enheter när de synkar.
- **Ansluta en enhet till** (från version 0.14.0): appen kan visa en QR-kod för din nästa enhet. Den innehåller serverns adress, nyckeln som synkfilerna är krypterade
  med och, om du inte har loggat in på Nextcloud i webbläsaren, användarnamnet och lösenordet, eller länkens lösenord, till servern. Nyckeln kan även öppna
  säkerhetskopior som sparats med samma lösenord. Den som fotar koden får nyckeln, och finns ett lösenord i den kan hen komma in på servern som du. Har telefonen
  skärmlås frågas det först efter; utan lås visas koden direkt. Den visas i högst en minut, och under tiden spärrar appen skärmbilder. Inget skickas när den visas.
- **Lösenordshanterare**: använder du en sådan låter Android den fylla i och spara lösenordet för säkerhetskopior.

Versioner till och med 0.8.0 kunde också exportera träningsdata (foton av markerade tavlor och
kronografens display) till en fil som du själv valde att skapa. Det är borta från version 0.9.0.

När du har skickat en fil vidare gäller mottagarens villkor för den.

## 8. Köp

PDF-rapporten kan köpas i appen. Köpet går via Google Play: Google sköter betalningen enligt sina
egna villkor och sin integritetspolicy, och appen ser aldrig dina kort- eller kontouppgifter. Appen
frågar Google Play vilka produkter ditt Google-konto äger, så att ett köp följer med till en ny
telefon. Google ger utvecklaren de orderuppgifter som alla säljare på Google Play får, och
utvecklaren använder dem bara till bokföring, återbetalningar och support. De sparas så länge bokföringslagen kräver.

## 9. Säkerhetskopiering i Android

Appen har valt bort Androids automatiska säkerhetskopiering, så dina uppgifter kopieras inte till
säkerhetskopian i ditt Google-konto. Vissa telefoner kan ändå föra över appens data när du flyttar direkt till en ny
telefon. Den säkerhetskopia du ska lita på är den du gör i appen:
Inställningar → Säkerhetskopia. Gör en innan du återställer eller byter telefon eller avinstallerar
appen.

## 10. Barn

RangeBook är ett verktyg för vuxna sportskyttar och riktar sig inte till barn.

## 11. Dina rättigheter

Utvecklaren har ingen kopia av uppgifterna i appen. Det utvecklaren kan ha är orderuppgifterna för ett köp (avsnitt 8),
och din e-post om du har skrivit till oss (avsnitt 2), så
det finns lite för oss att lämna ut, rätta eller radera. Dina uppgifter finns bara där du själv har lagt dem: radera tester och poster i registren i appen, eller avinstallera
appen för att ta bort allt på telefonen. Säkerhetskopior, synkfiler och rapporter du har sparat på andra ställen raderar du själv där.
Varken avinstallation eller frånkoppling tar bort filer på en server: radera dem där. Avinstallation lämnar också appens lösenord kvar hos
Nextcloud: koppla från först, eller ta bort det i Nextcloud under Säkerhet. Säkerhetskopian ger dig tester, foton, register och
inställningar i en fil som RangeBook kan läsa på en annan telefon. Om du finns inom EU
eller EES och anser att utvecklaren ändå behandlar uppgifter om dig, kontakta oss.

## 12. Ändringar i policyn

Om en kommande version ändrar något som beskrivs här, uppdateras sidan innan den versionen släpps, och datumet högst upp ändras.

## 13. Kontakt

rangebookapp@gmail.com
