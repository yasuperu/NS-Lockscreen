# NS Lockscreen

Je NS-reis live op je Android-vergrendelscherm, zodat je niet steeds de NS-app hoeft te openen.

Kies een reis in de NS-app, tik op **Delen → "Op vergrendelscherm"**, en je ziet vertrektijd, vertraging, spoor en overstap meteen als **Live Update** op je vergrendelscherm en in de statusbalk.

<p align="center">
  <img src="screenshots/melding-vertrek.png" width="460" alt="Live Update vóór vertrek: Intercity naar Amsterdam vanaf spoor 7, rustig, trein van 6 bakken">
</p>

## Downloaden

👉 **[Download de nieuwste APK](https://github.com/yasuperu/NS-Lockscreen/releases/latest)**

## Zo ziet het eruit

### Vóór vertrek: je trein in beeld

<img src="screenshots/melding-vertrek.png" width="460" alt="Melding vóór vertrek">

Vertrektijd en station bovenaan, je spoor in het blauwe blokje rechts. De balk is je trein: één blokje per bak, en de pijl laat zien welke kant hij op rijdt. Achter de richting staat hoe druk het is.

### Onderweg: aankomst, overstap en vertraging

<img src="screenshots/melding-onderweg.png" width="460" alt="Melding onderweg met 2 minuten vertraging en een overstap">

Vertraging zoals bij NS: **09:16 +2 (09:18)**. Je ziet waar je uitstapt en hoeveel tijd je hebt voor je overstap. De gele balk loopt mee met de rit.

### Spoorwijziging

<img src="screenshots/melding-spoor.png" width="460" alt="Melding met een rood spoorblokje bij een spoorwijziging">

Verandert het spoor, dan wordt het blokje **rood**.

### Overstappen met lopen, ook naar bus of tram

<img src="screenshots/melding-lopen.png" width="460" alt="Melding tijdens het lopen naar een bushalte">

Hoe lang je loopt, hoeveel speling je hebt en welke bus of tram je daarna neemt. Het icoon verandert mee: trein, bus, tram, metro, veerboot of lopen.

### Naast de klok

<img src="screenshots/statusbalk.png" width="300" alt="Statusbalk met spoor 7 en vertrektijd 09:24">

Ook als je telefoon ontgrendeld is, zie je in de statusbalk je **spoor en tijd**: vóór vertrek je vertrekspoor, onderweg je overstap of aankomst.

### De app

<table>
  <tr>
    <td align="center"><img src="screenshots/app-welkom.png" width="240" alt="Welkomstscherm"><br><sub>Welkom</sub></td>
    <td align="center"><img src="screenshots/app-onboarding.png" width="240" alt="Stap voor stap een NS-key aanvragen"><br><sub>Stap voor stap een gratis key</sub></td>
    <td align="center"><img src="screenshots/app-hoofdscherm.png" width="240" alt="Hoofdscherm van de app"><br><sub>Overzicht</sub></td>
  </tr>
</table>

De app helpt je bij het aanvragen van een gratis NS-key en controleert of hij werkt. Daarna hoef je de app eigenlijk nooit meer te openen: delen vanuit de NS-app is genoeg.

## Alle functies

- **Live Update** (Android 16+): vaste melding bovenaan het vergrendelscherm, met spoor en tijd naast de klok in de statusbalk (bijvoorbeeld `5b · 17:20`): vóór vertrek je vertrekspoor, onderweg je overstap of aankomst
- **Opmaak zoals in de NS-app**: tijd + station, spoornummer in een blokje (rood bij een spoorwijziging) en een gele tijdlijn met overstappunten
- **Actueel**: elke 30 seconden ververst, met vertraging zoals NS het toont (21:43 +2), spoorwijzigingen en uitval
- **Je trein in beeld**: vóór vertrek en bij een overstap zie je de trein als blokjes (één per bak), met een pijl voor de rijrichting en hoe druk het is
- **Overstappen**: de melding schuift automatisch door naar de volgende rit, met overstaptijd en een ⚠️ bij een krappe overstap
- **Elk vervoer**: het icoon verandert mee met trein, bus, tram, metro, veerboot of lopen
- **Looproute**: knop die Google Maps opent met de wandelroute naar je station of halte
- **Ruimt zichzelf op**: verdwijnt 10 minuten na aankomst
- **Delen in één tik**: de app opent niet; je blijft gewoon in de NS-app
- **Hulp bij het instellen**: de app leidt je stap voor stap naar een gratis NS-key en controleert of hij werkt

## Installeren

1. **Download de APK** via de link hierboven, op je Android-telefoon.
2. **Open het bestand.** Vraagt Android of je apps uit deze bron wilt toestaan, zet dat dan aan.
3. **Open NS Lockscreen.** De app leidt je in een paar stappen naar het NS API-portaal om een gratis key aan te vragen. Ongeveer 3 minuten:
   - account maken
   - abonneren op **Ns-App**
   - de **Primary key** kopiëren
4. **Kom terug naar de app.** Hij ziet de gekopieerde key vanzelf en controleert of hij werkt.
5. **Sta meldingen en Live Updates toe.** Klaar.

Je API-key blijft alleen op je eigen telefoon.

## Gebruik

1. Plan een reis in de NS-app.
2. Tik op het deel-icoon en kies **NS Lockscreen – Op vergrendelscherm**.
3. Klaar. Wil je eerder stoppen, tik dan op **Stop** in de melding.

## Vereisten en beperkingen

- **Android 8 of nieuwer.** Live Updates werken vanaf **Android 16**; op oudere versies krijg je een gewone vaste melding.
- **Alleen van station naar station.** Reizen van of naar een adres (deur-tot-deur) kunnen niet met een gratis NS-key. Voor het lopen naar het station is er de Looproute-knop.
- **Geen rode tekst.** Android haalt kleuren uit de tekst van Live Updates. Belangrijke wijzigingen krijgen daarom een ⚠️ en een rood spoorblokje.

## Privacy

De app praat alleen met de NS API (voor je reis) en met `ns.nl` (om de gedeelde link te openen). Er worden geen gegevens verzameld of naar anderen gestuurd.

## Disclaimer

Dit is een persoonlijk hobbyproject en geen officiële app van NS. De app gebruikt de openbare NS API; "NS" is een merk van de Nederlandse Spoorwegen.
