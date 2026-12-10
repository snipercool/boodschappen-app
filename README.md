# Boodschappen – Android-app

Deze app opent je Boodschappen-app (lijst, weekmenu en recepten) schermvullend op je gsm.
Alles synchroniseert met je pc en tablet, omdat het dezelfde app en hetzelfde claude.ai-account is.

## APK downloaden

GitHub bouwt de APK vanzelf na elke wijziging (zie het tabblad **Actions**).
Daarna staat hij onder **Releases → Boodschappen-app → Boodschappen.apk**.

## Installeren op je gsm

1. Open de Releases-pagina op je gsm en tik op `Boodschappen.apk`.
2. Sta toe dat Chrome apps installeert ("onbekende bronnen") als je gsm daarom vraagt.
3. Open de app. Meld je de eerste keer aan bij claude.ai met hetzelfde account als op je pc.

De app gebruikt Chrome. Zorg dus dat Chrome op je gsm staat.

## Broncode van de app

`web/index.html` is een kopie van de Boodschappen-app zelf (lijst, weekmenu, recepten), als back-up.
De app draait op claude.ai; wijzigingen daar zie je meteen op al je apparaten, ook in de Android-app.
Aanpassingen in `web/` starten geen nieuwe APK-build.
