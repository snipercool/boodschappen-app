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
      function hpath() { return /databases/$(database)/documents/gezinnen/$(gid); }
      function member() { return signedIn() && exists(hpath()) && request.auth.uid in get(hpath()).data.members; }
      function admin() { return member() && request.auth.uid in get(hpath()).data.get('admins', {}); }
      function inviteCode() { return get(/databases/$(database)/documents/gezinnen/$(gid)/beheer/uitnodiging).data.code; }

      allow get: if signedIn() && (resource == null || request.auth.uid in resource.data.members);
      allow create: if signedIn() && gid.size() >= 24 && gid.size() <= 64
        && request.resource.data.members.keys().hasOnly([request.auth.uid])
        && request.resource.data.admins.keys().hasOnly([request.auth.uid]);
      allow update: if signedIn() && (
        // beheerder: mag alles, zolang er een beheerder overblijft
        (request.auth.uid in resource.data.members && request.auth.uid in resource.data.get('admins', {})
          && request.resource.data.get('admins', {}).size() > 0)
        // gezin van voor de beheerders: het eerste lid wordt beheerder
        || (request.auth.uid in resource.data.members && !('admins' in resource.data)
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['admins'])
          && request.resource.data.admins.keys().hasOnly([request.auth.uid]))
        // gewoon lid: alleen de eigen naam wijzigen of zichzelf ontkoppelen
        || (request.auth.uid in resource.data.members
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['members'])
          && request.resource.data.members.diff(resource.data.members).affectedKeys().hasOnly([request.auth.uid]))
        // nieuw toestel: binnenkomen met de geldige uitnodiging
        || (!(request.auth.uid in resource.data.members)
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['members', 'joinedWith'])
          && request.resource.data.joinedWith == inviteCode()
          && request.resource.data.members.diff(resource.data.members).affectedKeys().hasOnly([request.auth.uid])));
      allow list, delete: if false;

      match /data/{doc} {
        allow get, create, update: if member() && doc in ['lijst', 'recepten', 'week'];
        allow list, delete: if false;
      }
      match /beheer/{doc} {
        allow get, create, update: if admin() && doc == 'uitnodiging';
        allow list, delete: if false;
      }
    }
  }
}
```

## Toestellen

Elk toestel heeft een eigen anonieme identiteit en staat in de ledenlijst van het gezin.
Wie de lijst aanmaakt is **beheerder**. Alleen beheerders zien de deellink, kunnen toestellen
verwijderen en andere toestellen beheerder maken. Bij het verwijderen wordt de uitnodiging
(`gezinnen/{gid}/beheer/uitnodiging`, alleen leesbaar voor beheerders) vernieuwd.
Gewone leden kunnen de lijst gebruiken, hun eigen naam wijzigen en zichzelf ontkoppelen.
