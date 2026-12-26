# Philip Maloney Feed

Ein kleiner, inoffizieller RSS-Podcast-Feed für die Hörspielreihe **Philip Maloney** von SRF.

Der Feed und die begleitende Website werden mit GitHub Actions erzeugt und über GitHub Pages veröffentlicht.

## Ziel

Das Projekt soll einen öffentlich abonnierbaren Podcast-Feed erzeugen, der:

- alle aktuell bei SRF abspielbaren Philip-Maloney-Folgen enthält
- neue Folgen automatisch erkennt
- Vorschaufolgen erst aufnimmt, sobald eine Audiodatei verfügbar ist
- Folgen nach Ablauf ihrer Verfügbarkeit wieder entfernt
- mit möglichst vielen Podcast-Apps kompatibel ist
- vollständig über GitHub Actions und GitHub Pages betrieben wird

## Grundprinzipien

- keine Speicherung oder Spiegelung von Audiodateien
- keine Veränderung oder Neukodierung der Audiodateien
- keine Datenbank
- kein eigener Server
- keine lokal zu installierende Desktop-App
- keine Unterstützung weiterer Podcasts
- Playwright nur als Fallback
- kleine, klar getrennte Python-Module
- automatisierte Tests von Anfang an

## Funktionsweise

Der Feed verweist ausschließlich auf öffentlich bereitgestellte SRF-Audiodateien.

Eine Episode wird nur veröffentlicht, wenn mindestens folgende Angaben vorhanden sind:

- stabile SRF-Episoden-ID
- Titel
- Veröffentlichungsdatum
- SRF-Episodenseite
- erreichbare direkte Audio-URL
- tatsächlich erkannter Audioinhalt

Vorschaufolgen ohne Audio erscheinen noch nicht im Feed und werden bei späteren Läufen erneut geprüft.

Folgen bleiben höchstens 365 Tage ab ihrem SRF-Veröffentlichungsdatum im Feed.

## Feed abonnieren

Die [Feed-Adresse](https://irwitzer.github.io/PhilipMaloney-feed/feed.xml) in einer Podcast-App als RSS-Abonnement hinzufügen. Auf der [Website](https://irwitzer.github.io/PhilipMaloney-feed/) gibt es weitere Informationen.

## Lokal prüfen

Python 3.12 und uv verwenden. Im Projektstamm ausführen.

```sh
uv sync --locked --dev
uv run --frozen pytest
uv run --frozen ruff check .
```

Für einen echten Abruf von SRF benötigt das Skript Netzwerkzugriff. Der folgende Aufruf ersetzt die lokale Datei `public/feed.xml`. Die Validierung prüft den erzeugten Feed.

```sh
uv run --frozen python scripts/build-feed.py
uv run --frozen python scripts/validate-feed.py
```

## Aufbau

- `src/maloney_feed/` enthält den SRF-Abruf, die Episodenprüfung und die Feed-Erzeugung.
- `public/` enthält die Website, Bilder und den Feed.
- `tests/` enthält die automatisierten Prüfungen.
- [GitHub Actions](.github/workflows/update-feed.yml) prüft den Code, baut den Feed und veröffentlicht den Inhalt von `public/`.

Änderungen stehen im [Changelog](CHANGELOG.md). Für Entwicklungsaufgaben gelten die [Projektregeln](AGENTS.md).
