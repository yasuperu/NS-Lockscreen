# NS Lockscreen

Je NS-reis live op je Android-vergrendelscherm. Je ziet je spoor, je tijd en je overstap in één oogopslag, zonder de NS-app te openen.

<p align="center">
  <img src="beelden/hero.gif" width="320" alt="Animatie: een reis van Zwolle naar Terschelling op het vergrendelscherm, met trein, lopen en veerboot">
</p>

<p align="center">
  👉 <b><a href="https://github.com/yasuperu/NS-Lockscreen/releases/latest">Download de nieuwste APK</a></b>
</p>

Hierboven een reis van Zwolle naar Terschelling: met de Intercity naar Leeuwarden, overstappen op de stoptrein naar Harlingen, lopen naar de boot en de veerboot naar het eiland. De melding schuift bij elke stap vanzelf door.

> Dit is een onafhankelijke hobby-app en **geen officiële app van NS**.

## Zo werkt het

### 1. Deel je reis vanuit de NS-app

<img src="beelden/delen.gif" width="320" alt="Animatie: reis delen, 'Op vergrendelscherm' kiezen, de melding verschijnt">

Plan een reis in de NS-app, tik op **Delen** en kies **Op vergrendelscherm**. De app opent niet: je blijft gewoon in de NS-app en je reis staat meteen op je vergrendelscherm.

### 2. Vóór vertrek: je spoor en je trein

<img src="beelden/trein.png" width="560" alt="Uitleg van de melding vóór vertrek: spoorblokje, de trein als blokjes en de rijrichting">

- **Rechts** staat je vertrekspoor, omlijnd zoals in de NS-app.
- **De balk is je trein.** Elk blokje is één bak, zodat je ziet hoe lang hij is.
- **De pijl** wijst naar de voorkant: daar rijdt de trein heen.
- Achter de richting staat **hoe druk** het is: rustig, vrij druk of druk.

### 3. In de trein: waar je uitstapt én waar je heen moet

<img src="beelden/overstap.gif" width="560" alt="Animatie: melding in de trein naar Sittard met een klein blokje 3 en een groot blokje 1">

Moet je overstappen, dan zie je **twee blokjes**:

- **klein en grijs:** het spoor waar je aankomt
- **groot en blauw:** het spoor waar je overstapt

Die zie je de hele rit al, niet pas bij aankomst. Ze blijven ook staan tijdens de overstap, zodat je meteen weet van welk naar welk perron je moet. De gele balk loopt mee met de rit. Vertraging staat erbij zoals NS het toont: **09:16 +2 (09:18)**.

### 4. Lopen, bus, tram, metro en boot

<img src="beelden/lopen.gif" width="400" alt="Animatie: lopen naar bus 80 bij halte B, met het loop-icoon op de balk">

Niet alleen de trein: ook **bus, tram, metro, veerboot en lopen** staan erin. Moet je lopen, dan zie je hoeveel minuten, hoeveel speling je hebt en wat je daarna neemt. Het grote blokje toont de **halte waar je heen loopt**. Het **lijnnummer** van je bus, tram of metro staat vetgedrukt in de tekst. Heeft je volgende rit geen spoor of halte, zoals de veerboot, dan staat daar het icoon van het vervoer.

### 5. Spoorwijziging? Dan wordt het blokje rood

<img src="beelden/spoor.gif" width="400" alt="Animatie: in Roermond verandert het spoorblokje van blauw 2 naar rood 3">

Het rood is hetzelfde als bij vertraging in de NS-app, zodat het meteen opvalt.

### 6. Ook naast de klok

<img src="beelden/statusbalk.gif" width="340" alt="Animatie: statusbalk met spoor en tijd, die meeverandert met de reis">

Ook als je telefoon ontgrendeld is, zie je in de statusbalk je **spoor en tijd**: vóór vertrek je vertrekspoor, onderweg je overstap en daarna je aankomst.

## De app

<table>
  <tr>
    <td align="center"><img src="screenshots/app-welkom.png" width="220" alt="Welkomstscherm"><br><sub>Welkom</sub></td>
    <td align="center"><img src="screenshots/app-onboarding.png" width="220" alt="Stap voor stap een NS-key aanvragen"><br><sub>Stap voor stap een gratis key</sub></td>
    <td align="center"><img src="screenshots/app-hoofdscherm.png" width="220" alt="Hoofdscherm van de app"><br><sub>Overzicht</sub></td>
  </tr>
</table>

De app helpt je een gratis NS-key aan te vragen en controleert of hij werkt. Daarna hoef je de app eigenlijk nooit meer te openen: delen vanuit de NS-app is genoeg.

## Alle functies

- **Live Update** (Android 16+): vaste melding bovenaan je vergrendelscherm, met spoor en tijd naast de klok
- **Spoorblokjes zoals in de NS-app**: omlijnd, rood bij een spoorwijziging
- **Van welk naar welk spoor**: bij een overstap een klein blokje (aankomst) en een groot blokje (vertrek)
- **Actueel**: elke 30 seconden ververst, met vertraging, spoorwijzigingen en uitval
- **Je trein in beeld**: lengte, rijrichting en drukte vóór vertrek en bij een overstap
- **Elk vervoer**: trein, bus, tram, metro, veerboot en lopen, met halte en lijnnummer
- **Looproute**: knop die Google Maps opent met de wandelroute naar je station of halte
- **Ruimt zichzelf op**: verdwijnt 10 minuten na aankomst
- **Rustig icoon**: valt niet op tussen je meldingen

## Installeren

1. **Download de APK** via de link bovenaan, op je Android-telefoon.
2. **Open het bestand.** Vraagt Android of je apps uit deze bron wilt toestaan, zet dat dan aan.
3. **Open NS Lockscreen.** De app leidt je in een paar stappen naar het NS API-portaal om een gratis key aan te vragen. Dat duurt ongeveer 3 minuten:
   - account maken
   - abonneren op **Ns-App**
   - de **Primary key** kopiëren
4. **Kom terug naar de app.** Hij ziet de gekopieerde key vanzelf en controleert of hij werkt.
5. **Sta meldingen en Live Updates toe.** Klaar.

Je API-key blijft alleen op je eigen telefoon.

## Vereisten en beperkingen

- **Android 8 of nieuwer.** Live Updates werken vanaf **Android 16**; op oudere versies krijg je een gewone vaste melding.
- **Alleen van station naar station.** Reizen van of naar een adres (deur-tot-deur) kunnen niet met een gratis NS-key. Voor het lopen naar het station is er de Looproute-knop.
- **Geen gekleurde tekst.** Android haalt kleuren uit de tekst van Live Updates. Belangrijke wijzigingen krijgen daarom een ⚠️ en een rood spoorblokje.

## Privacy

De app praat alleen met de NS API (voor je reis) en met `ns.nl` (om de gedeelde link te openen). Er worden geen gegevens verzameld of naar anderen gestuurd.

## Disclaimer

Dit is een persoonlijk hobbyproject en geen officiële app van NS. De app gebruikt de openbare NS API; "NS" is een merk van de Nederlandse Spoorwegen. De afbeeldingen hierboven zijn nagemaakt en tonen een voorbeeldreis.
