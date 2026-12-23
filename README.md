# Hochzeitseinladung – Maryam El Masri & Mohamad Walid Itani

Statisches Bundle exakt der Einladung (gleiche App, gleiches Theme,
alle Fotos) für GitHub Pages. Persönliche Link-Parameter wirken
direkt – kein Code, keine Eingabe für Gäste.

## Auf GitHub Pages stellen

Den **Inhalt dieses Ordners** (`index.html`, `assets/`, `.nojekyll`)
ins Root des Repos pushen und unter *Settings → Pages* die Branch
(z. B. `main`, Ordner `/ (root)`) als Quelle wählen. Alle Pfade sind
relativ, die Seite läuft also auch unter
`https://<konto>.github.io/<repo>/`.

## Persönliche Links (Parameter direkt)

| Parameter | Bedeutung | Beispiele |
| --- | --- | --- |
| `name` | Name des Gastes | `Abdul Rahman`, `Nonna`, `Abed & Manessa` |
| `lang` | Sprache | `de`, `it`, `ar`, `en` |
| `gruss` | Grußform | `salaam`, `ciao`, `liebe`, `lieber` |
| `personen` | erlaubte Personenanzahl | `1`, `2`, `3` |
| `form` | mehrere ansprechen | `ihr` |

Beispiele (an die eigene Pages-Adresse anhängen):

- `?name=Abdul+Rahman&lang=de&gruss=salaam&personen=1`
  → „Assalamu alaikum Abdul Rahman“
- `?name=Nonna&lang=it&gruss=ciao&personen=1`
  → „Ciao Nonna“ auf Italienisch
- `?name=Abed+%26+Manessa&lang=de&gruss=lieber&personen=2&form=ihr`

## Link-Generator (Admin)

`?admin=1` an die Adresse anhängen: Dann erscheint oben der
Link-Generator (Gast eintragen, fertigen Direkt-Link kopieren,
senden) und unten der Bereich für Namen/QR-Code/Rückmeldungen.
Normale Gäste sehen davon nichts.

## Rückmeldung – wichtig

GitHub Pages hat kein Backend. Die Rückmeldung (Zusage/Absage,
+1/+2/+3 mit Erwachsener/Kind + Alter, Frist 01.02.2027) wird
aktuell nur lokal auf dem Gerät des Gastes gespeichert und erreicht
das Paar noch nicht zentral. Für den echten Versand später ein
Backend oder einen Formular-Dienst an `submitRsvp` in
`export-src/shims/api.ts` anbinden und neu bauen.

## Neu bauen

Im Einladungs-Projekt:

```sh
bun scripts/build-github-pages.mjs
```

Das baut aus `client/src/App.tsx`, `client/src/theme.css` und allen
Fotos in `client/src/assets/` (Hero-Bogen, fünf Fotos des Paares,
Kartenbild) ein frisches Bundle nach `github-pages/`.
