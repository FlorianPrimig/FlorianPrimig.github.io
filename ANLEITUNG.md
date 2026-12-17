# Website Florian Primig – Anleitung

Die Website wird mit [Hugo](https://gohugo.io) gebaut und kostenlos über GitHub Pages veröffentlicht. Es gibt keine Datenbank und keine Plugins und es fallen keine Updates an.

## Einmalig online stellen (ca. 10 Minuten)

1. **GitHub-Konto anlegen** unter github.com, falls du noch keins hast. Der Benutzername steckt später in der Adresse, z. B. `fprimig` → `fprimig.github.io`.
2. **Neues Repository anlegen:** oben rechts auf „+“ und dann „New repository“. Als Name nimmst du genau `BENUTZERNAME.github.io`. Stelle es auf „Public“ und klicke „Create repository“.
3. **Dateien hochladen:** Klicke auf „uploading an existing file“. Ziehe den *Inhalt* dieses Ordners hinein, also nicht den Ordner selbst. Danach auf „Commit changes“.
   - Wichtig: Der versteckte Ordner `.github` muss mit hoch. Am Mac blendest du ihn im Finder mit `Cmd + Shift + .` ein. Fehlt er, legst du in GitHub über „Add file → Create new file“ die Datei `.github/workflows/deploy.yml` an und kopierst den Inhalt hinein.
4. **Pages einschalten:** Gehe zu „Settings → Pages“ und wähle unter „Build and deployment → Source“ den Eintrag **„GitHub Actions“**.
5. Nach 1–2 Minuten ist die Seite unter `https://BENUTZERNAME.github.io` online. Den Fortschritt siehst du im Reiter „Actions“.

## Inhalte ändern

Jede Datei kannst du direkt auf github.com bearbeiten: Datei anklicken, auf den Stift klicken, ändern und „Commit changes“. Die Seite baut sich dann von selbst neu.

| Was | Datei |
|---|---|
| Name, Position, Links, Forschungsthemen | `hugo.toml` |
| Text „About“ auf der Startseite | `content/_index.md` |
| Publikationen | `data/publications.yaml` |
| Konferenzbeiträge | `data/presentations.yaml` |
| Eingeladene Workshops | `data/invited.yaml` |
| Lehre (`current: true` = „This term“ + Startseite) | `data/teaching.yaml` |
| Medien | `data/media.yaml` |
| CV-Abschnitte | `data/cv.yaml` |
| Impressum & Datenschutz | `content/legal.md` |

**Neue Publikation:** Kopiere einen bestehenden Eintrag in `data/publications.yaml`, setze ihn ganz oben ein und passe ihn an. Auf die Einrückung mit Leerzeichen kommt es an. Die obersten drei Einträge der Datei erscheinen automatisch auf der Startseite.

**Foto:** Dein Profilbild liegt unter `static/images/profile.jpg`. Zum Austauschen lädst du eine neue quadratische Datei mit genau diesem Namen hoch. Das Vortragsfoto auf der Media-Seite stellst du in `hugo.toml` ein, bei `mediaPhoto` und `mediaPhotoCaption`.

**PDFs deiner Artikel:** Lade dein akzeptiertes Manuskript nach `static/files/papers/` hoch. Beim passenden Eintrag in `data/publications.yaml` ergänzt du dann z. B. `pdf: "files/papers/primig-2024-journalism-practice.pdf"`. Daraufhin erscheint ein dunkelblauer Button „PDF ↓“. Lade nur Fassungen hoch, die der Verlag erlaubt, also bei Abo-Artikeln das akzeptierte Manuskript und nicht das Verlags-PDF.

**Preprints:** Mit `preprint: "https://…"` erscheint der Button „Preprint“. Beim OMA-Artikel ist er schon eingetragen. Für Technogarchy steht in `data/presentations.yaml` beim DGPuK-Beitrag eine vorbereitete Zeile: Entferne das `#` und füge den Link ein.

**Suchbegriffe:** Titel neuer Einträge landen automatisch in Google, in den strukturierten Daten und in der Datei `llms.txt` für KI-Tools. Zusätzlich kannst du bei jedem Eintrag eine Zeile `topics: ["Begriff 1", "Begriff 2"]` ergänzen. Diese Begriffe sieht man auf der Seite nicht, sie werden aber automatisch in deine Themenliste für Suchmaschinen übernommen.

**Open Access:** Mit `oa: true` erscheint ein grüner Button „Open Access“.

**CV als PDF:** Lade die Datei als `static/files/CV_Florian_Primig.pdf` hoch. Auf der CV-Seite erscheint dann automatisch ein Download-Button.

**Direktlinks auf der Kontaktseite:** Presseanfrage, Abschlussarbeit und Vortrag stehen in `data/contact.yaml`, jeweils auf Englisch und Deutsch (`_de`). Bei `hint` und `hint_de` kannst du zum Beispiel ergänzen, dass du gerade nur begrenzt Plätze für Abschlussarbeiten hast.

## Deutsch und Englisch

Englisch liegt unter `florian-primig.de/`, Deutsch unter `florian-primig.de/de/`. Der Umschalter EN / DE oben führt immer zur selben Seite in der anderen Sprache.

| Was | Englisch | Deutsch |
|---|---|---|
| Seitentexte (About, Kontakt, Impressum, Dissertation) | `content/_index.md` usw. | `content/_index.de.md` usw. |
| Position, Forschungsthemen, Beschreibung | `hugo.toml`, `[params]` | `hugo.toml`, `[languages.de.params]` |
| Publikationen, Vorträge, Lehre, Medien, CV, Aktuelles | `data/…yaml` | dieselbe Datei, Zeile mit `_de` |
| Knöpfe und Überschriften | `i18n/en.yaml` | `i18n/de.yaml` |

**Neuer Eintrag:** Du trägst ihn wie bisher einmal ein. Die deutsche Fassung kommt als Zeile darunter, zum Beispiel:

```yaml
- date: "12/2026"
  outlet: "taff (ProSieben)"
  kind: "TV"
  topic: "News avoidance: tips for a healthier relationship with the news"
  topic_de: "Nachrichtenvermeidung: Tipps für einen gesünderen Umgang mit Nachrichten"
```

Fehlt die Zeile mit `_de`, steht auf der deutschen Seite der englische Text. Es geht also nichts kaputt. Datumsangaben, Semester („Winter 2026/27“ → „WiSe 2026/27“) und häufige Angaben wie „Conference paper“ werden von selbst übersetzt. Die Wortliste dafür steht in `data/glossary.yaml`.

**Aktuelles auf der Startseite:** `data/latest.yaml`, neueste Einträge oben, angezeigt werden die ersten drei.

**FROG auf der Startseite:** Text und Links stehen in `data/software.yaml`. Löschst du den Eintrag, verschwindet der Block.

**CV als PDF auf Deutsch:** als `static/files/Lebenslauf_Florian_Primig.pdf` hochladen, dann erscheint der Knopf auf der deutschen CV-Seite.

## Eigene Domain (optional)

Eine Domain wie `florianprimig.de` bekommst du für ca. 10–15 € im Jahr bei einem Anbieter wie INWX, IONOS oder Strato. Trag sie unter „Settings → Pages → Custom domain“ ein und richte beim Domain-Anbieter die DNS-Einträge ein, die GitHub dort anzeigt.

## Lokal ansehen (optional)

Installiere Hugo und starte im Ordner `hugo server`. Die Seite läuft dann unter http://localhost:1313.
