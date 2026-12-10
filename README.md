# Boodschappen

Boodschappenlijst, weekmenu en recepten, gesynchroniseerd tussen al je toestellen.
Geen account nodig: toestellen koppel je met een **gezinscode** of deellink.

- **Website / app:** https://snipercool.github.io/boodschappen-app/ (map `docs/`, via GitHub Pages).
  In Chrome of Edge kun je hem ook installeren als app (Android en Windows).
- **Opslag:** Google Firebase (Firestore). De instellingen staan in `docs/firebase-config.js`.
- **Android-app:** de map `app/`. GitHub bouwt de APK vanzelf; hij staat onder
  **Releases → Boodschappen-app → Boodschappen.apk**. Wijzigingen in `docs/` hebben geen nieuwe APK nodig.

## Firestore-regels

Ingesteld in de Firebase-console (Firestore → Regels). Daarnaast staat **Authentication → Anoniem** aan
(zonder "Auto clean-up", anders verliezen toestellen na 30 dagen hun toegang).

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /gezinnen/{gid} {
      function signedIn() { return request.auth != null; }
      function member() {
        return signedIn()
          && exists(/databases/$(database)/documents/gezinnen/$(gid))
          && request.auth.uid in get(/databases/$(database)/documents/gezinnen/$(gid)).data.members;
      }
      allow get: if signedIn() && (resource == null || request.auth.uid in resource.data.members);
      allow create: if signedIn() && gid.size() >= 24 && gid.size() <= 64
        && request.resource.data.members.keys().hasOnly([request.auth.uid])
        && request.resource.data.invite is string && request.resource.data.invite.size() >= 8;
      allow update: if signedIn() && (
        request.auth.uid in resource.data.members
        || (request.resource.data.diff(resource.data).affectedKeys().hasOnly(['members', 'joinedWith'])
            && request.resource.data.joinedWith == resource.data.invite
            && request.resource.data.members.diff(resource.data.members).affectedKeys().hasOnly([request.auth.uid])));
      allow list, delete: if false;

      match /data/{doc} {
        allow get, create, update: if member() && doc in ['lijst', 'recepten', 'week'];
        allow list, delete: if false;
      }
    }
  }
}
```

## Toestellen

Elk toestel heeft een eigen anonieme identiteit en staat in de ledenlijst van het gezin.
In de app (sync-knop rechtsboven) zie je alle toestellen en kun je er een verwijderen.
Daarbij wordt de uitnodiging in de deellink vernieuwd, zodat oude links niet meer werken.
