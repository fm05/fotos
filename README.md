# Fotos – fotos.fm05.link

Meine Foto-Website. Läuft als Dockge-Stack `fotos` auf dem Homelab (nginx, Port 8082) und ist über den Cloudflare-Tunnel erreichbar.
Der `updater`-Container holt alle 5 Minuten den neuesten Stand von GitHub – ein Push geht also automatisch online.

## Bilder hinzufügen

1. Fotos in den Ordner `bilder/` legen. **Unterordner werden zu Alben**, z. B. `bilder/Landschaft/`, `bilder/Nacht/`.
2. Committen und pushen. Fertig – eine Liste muss nicht gepflegt werden, die Seite liest den Ordner selbst aus.

Tipps:
- Der Dateiname wird nicht angezeigt (nur als Alternativtext für Screenreader). Das Datum vorne (`2026-08-12_…`) sortiert die Bilder, neueste zuerst.
- **Aufnahmedaten** (Kamera, Brennweite, Blende, Verschlusszeit, ISO) liest die Seite automatisch aus den EXIF-Daten der Datei und zeigt sie unter jedem Bild. Beim Export die Metadaten also drinlassen (Lightroom: „Alle Metadaten außer Personen- und Standortinformationen“). Standort/GPS vorher entfernen.
- Neue Kameramodelle bekommen ihren schönen Namen über `KAMERAS` in `index.html` (z. B. `'ILCE-7CM2': 'Sony α7C II'`).
- Vor dem Hochladen verkleinern: lange Seite ca. 2400 px, JPEG-Qualität ~85 (z. B. beim Export in Ansel). Das hält die Seite schnell und das Repo klein.
- Erlaubt sind `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.gif`.

## Anpassen

Oben im `<script>` von `index.html` steht `KONFIG`: Name, Untertitel und optional eine E-Mail-Adresse (dann erscheint ein Kontakt-Hinweis).
Den Text unter „Über mich“ direkt in `index.html` ändern.

## Technik

- Statische Seite ohne Build-Schritt, ohne externe Dienste (Schriften liegen in `schriften/`, keine Google Fonts, keine Tracker).
- nginx liefert `bilder/` als JSON-Verzeichnisliste aus (`autoindex_format json`), daraus baut die Seite die Galerie.
- Ohne nginx (z. B. lokal) kann alternativ eine `liste.json` im jeweiligen Ordner liegen: `[{"name":"bild.jpg","type":"file"},{"name":"Album","type":"directory"}]`.
- Schriften: Instrument Serif und Inter, SIL Open Font License 1.1.
