# Verbesserungsvorschläge für Morgenpfote

Stand: 26.12.2026

Diese Liste sammelt Ideen, um die Website schneller, besser bei Google auffindbar und technisch sauberer zu machen. Erledigte Punkte einfach abhaken (`[ ]` → `[x]`).

## ✅ Bereits erledigt

- [x] Tippfehler „WILLKOMMEN“ auf der Startseite korrigiert
- [x] Startbild verkleinert und als `hero-hund.webp` eingebunden
- [x] Eigene Seitentitel und Beschreibungen (`meta description`) für alle Unterseiten
- [x] Echte Hauptüberschrift `<h1>` auf der Startseite
- [x] Bildbeschreibungen (`alt`) für alle Bilder
- [x] Videos: `preload="metadata"` und Vorschaubild (`poster`)

## A. Wichtig – wenig Aufwand, grosse Wirkung

- [ ] **1. `<base href="…">` aus `index.html` entfernen**
  Solange diese Zeile drin ist, lädt die Startseite auch beim Testen auf dem eigenen Computer alles von der Live-Seite. Lokale Änderungen sieht man so erst nach dem Hochladen.
- [ ] **2. `sitemap.xml` und `robots.txt` anlegen**
  Damit findet Google alle Seiten schneller. Die Sitemap danach in der Google Search Console einreichen.
- [ ] **3. Google Unternehmensprofil einrichten** (business.google.com)
  Für Suchen wie „Hundetraining Liestal“ oft das Wichtigste überhaupt. Gratis.
- [ ] **4. Bilder erst beim Scrollen laden** (`loading="lazy"`)
  Bilder weiter unten werden erst geladen, wenn man hinscrollt – die Seiten öffnen schneller.

## B. Technische Fehler (unsichtbar, aber sinnvoll)

- [ ] **5. `script.js` vereinfachen**
  `console.log`-Zeilen entfernen, Sprachwechsel robuster machen. Dann wird auch `lang="en"` richtig gesetzt (wichtig für Google und Screenreader).
- [ ] **6. Sprachknopf als echten `<button>`**
  Funktioniert dann auch mit Tastatur und Screenreadern.
- [ ] **7. CSS-Fehler korrigieren**
  `font-weight: 200px` ist ungültig (richtig: `200`). `.adresse` ist doppelt definiert.
- [ ] **8. Google-Maps-Link: `rel="noopener"` ergänzen**
  Kleine Sicherheitsmassnahme bei Links mit `target="_blank"`.
- [ ] **9. Leere `<h1 class="en"></h1>` auf der Angebotsseite entfernen**

## C. Grösser – Struktur und Aufräumen

- [ ] **10. Unterseiten: Überschriften richtig verwenden** *(mittel)*
  Heute stehen bis zu 20 `<h1>` pro Seite. Besser: Zwischentitel als `<h2>`, Fliesstext als `<p>`. CSS muss dabei angepasst werden, damit alles gleich aussieht.
- [ ] **11. `<li>` ohne `<ul>` durch `<p>` ersetzen** *(klein)*
  Damit das HTML gültig ist.
- [ ] **12. Videos komprimieren** *(mittel)*
  Z.B. mit HandBrake auf 720p – die Dateien werden oft 5–10× kleiner.
- [ ] **13. Restliche JPG-Fotos in WebP umwandeln** *(klein)*
  `IMG-20260524-WA0008.jpg` (Agility) und `20250530_111756.jpg` (Preise), wie beim Startbild.
- [ ] **14. `trainingsangebot 1.html` umbenennen** *(klein)*
  Z.B. in `angebote.html` – Leerzeichen in Dateinamen vermeiden. Alle Links mit anpassen.
- [ ] **15. CSS aufräumen** *(mittel)*
  Leere Zeilen entfernen, doppelte Klassen zusammenlegen (z.B. `.sprachbutton`/`.sprachbutton6`), Farben als Variablen.
- [ ] **16. Navigation mit Flexbox statt fester Pixelwerte** *(gross)*
  Stabiler auf Tablets und unterschiedlichen Bildschirmgrössen.
- [ ] **17. Feste Breiten durch `max-width` ersetzen** *(klein)*
  Z.B. `width: 1000px` bei Videos und Bildern – verhindert Überlaufen auf Tablets.
- [ ] **18. Vorschau für WhatsApp/Facebook und Ortsangaben für Google** *(klein)*
  `og:image`/`og:title` für schöne Link-Vorschauen, Schema.org „LocalBusiness“ für lokale Suche.
- [ ] **19. Eigene Vorschaubilder für die Videos** *(klein)*
  Aktuell zeigen alle drei Videos `hero-hund.webp`. Ein Standbild aus jedem Video wäre passender.

## D. Dateien aufräumen

- [ ] **20. Altes `Zotteliger Hund zwischen Wanderbeinen (1).png` löschen** – wird nicht mehr verwendet
- [ ] **21. Leere `Aufnahmen/index.html` löschen**
