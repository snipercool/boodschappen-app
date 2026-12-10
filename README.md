# Boodschappen

Boodschappenlijst, weekmenu en recepten, gesynchroniseerd tussen al je toestellen.
Geen account nodig: toestellen koppel je met een **gezinscode** of deellink.

- **Website / app:** https://snipercool.github.io/boodschappen-app/ (map `docs/`, via GitHub Pages).
  In Chrome of Edge kun je hem ook installeren als app (Android en Windows).
- **Opslag:** Google Firebase (Firestore). De instellingen staan in `docs/firebase-config.js`.
- **Android-app:** de map `app/`. GitHub bouwt de APK vanzelf; hij staat onder
  **Releases → Boodschappen-app → Boodschappen.apk**. Wijzigingen in `docs/` hebben geen nieuwe APK nodig.

## Firestore-regels

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /gezinnen/{code}/data/{doc} {
      allow get, create, update: if code.size() >= 24 && code.size() <= 64
        && doc in ['lijst', 'recepten', 'week'];
      allow list, delete: if false;
    }
  }
}
```

Wie de gezinscode kent, kan de lijst lezen en aanpassen: deel hem alleen met wie je vertrouwt.
