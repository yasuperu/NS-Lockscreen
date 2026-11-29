# NS Lockscreen

Je NS-reis live op je Android-vergrendelscherm, zodat je niet steeds de NS-app hoeft te openen.

Kies een reis in de NS-app, tik op **Delen → "Op vergrendelscherm"**, en je ziet vertrektijd, vertraging, spoor en overstap meteen als **Live Update** op je vergrendelscherm en in de statusbalk.

```
16:01  Houten · over 28 min                  [ 1 ]
Sprinter → Den Haag C.
Overstap Utrecht C. · 6 min → 16:21 · sp. 12
━━━━━━━■━━━━━━━━━━━━  (gele tijdlijn)
```

## Downloaden

👉 **[NS-Lockscreen-v1.0.apk](https://github.com/yasuperu/NS-Lockscreen/releases/latest)** (laatste release)

## Functies

- **Live Update** (Android 16+): vaste melding bovenaan het vergrendelscherm, met een chip in de statusbalk (bijvoorbeeld "Sp. 5" of de aankomsttijd)
- **Opmaak zoals in de NS-app**: tijd + station, spoornummer in een blokje (rood bij een spoorwijziging) en een gele tijdlijn met overstappunten
- **Actueel**: elke 30 seconden ververst, met vertraging (+3), spoorwijzigingen, uitval en drukte
- **Overstappen**: de melding schuift automatisch door naar de volgende rit, met overstaptijd en een ⚠️ bij een krappe overstap
- **Elk vervoer**: het icoon verandert mee met trein, bus, tram, metro, veerboot of lopen
- **Looproute**: knop die Google Maps opent met de wandelroute naar je station of halte
- **Ruimt zichzelf op**: verdwijnt 10 minuten na aankomst
- **Delen in één tik**: de app opent niet; je blijft gewoon in de NS-app

## Installeren

1. **Download de APK** via de link hierboven, op je Android-telefoon.
2. **Open het bestand.** Vraagt Android of je apps uit deze bron wilt toestaan, zet dat dan aan.
3. **Vraag een gratis NS API-key aan:**
   1. Maak een account op [apiportal.ns.nl](https://apiportal.ns.nl).
   2. Ga naar **Products → Ns-App** en klik op **Subscribe**.
   3. Kopieer onder **Profile** de **Primary key**.
4. **Open NS Lockscreen**, plak je key en tik op **Key opslaan**.
5. **Sta meldingen toe.** Zie je de knop **Live Updates toestaan**, tik er dan op en zet het aan.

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
