# NS Lockscreen

Je NS-reis live op je Android-vergrendelscherm, zodat je niet steeds de NS-app hoeft te openen.

Kies een reis in de NS-app, tik op **Delen → "Op vergrendelscherm"**, en je ziet vertrektijd, vertraging, spoor en overstap meteen als **Live Update** op je vergrendelscherm en in de statusbalk.

```
16:01  Houten · over 28 min                  [ 1 ]
Sprinter → Den Haag C. · rustig
Overstap Utrecht C. · 6 min → 16:21 · sp. 12
◀▬▬ ▬▬ ▬▬ ▬▬ ▬▬ ▬▬   (de trein: 6 bakken, rijdt naar links)
```

## Downloaden

👉 **[Download de nieuwste APK](https://github.com/yasuperu/NS-Lockscreen/releases/latest)**

## Functies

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
