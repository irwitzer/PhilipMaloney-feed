# Philip Maloney Feed

## Arbeitsweise

Bei lokaler Arbeit unter Codex_DB vor Beginn den Codex-Master unter `../../01_General/CODEX-MASTER.md` relativ zum Repo-Stamm lesen. Bei fehlendem Zugriff im lokalen Aufbau darauf hinweisen. Außerhalb dieser Umgebung gelten die folgenden Projektregeln eigenständig. Ein ausdrücklicher Auftrag hat Vorrang vor Projektregeln, diese vor allgemeinen Vorgaben.

- Vor und nach Änderungen den Git-Status prüfen und fremde Änderungen erhalten.
- Der Feed verweist auf SRF. Keine Audiodateien spiegeln, keine persönlichen Medien oder lokalen Arbeitsdaten veröffentlichen.
- Für lokale Arbeiten unter Codex_DB temporäre Dateien und Testausgaben in ../CodexWork halten. In PowerShell vor den Befehlen aus der README die Umgebung setzen.

```powershell
$work = (Resolve-Path ../CodexWork).Path
$env:UV_PROJECT_ENVIRONMENT = Join-Path $work '.venv'
$env:UV_CACHE_DIR = Join-Path $work 'uv-cache'
$env:RUFF_CACHE_DIR = Join-Path $work 'ruff'
$env:PYTHONDONTWRITEBYTECODE = '1'
$env:PYTEST_ADDOPTS = '-p no:cacheprovider'
$env:TEMP = $env:TMP = $work
```

- Im Codex_DB-Aufbau vor dem Ersetzen oder Entfernen einer Grafik unter public und nach jeder Asset-Änderung ../Local/ShadowAssets gemäß Codex-Master abgleichen. Nur neue Varianten ergänzen und Zuordnung.csv verlustfrei pflegen. Bei fehlendem Zugriff in CodexWork zwischensichern und melden. Sonstige Änderungen in Local erfordern ausdrückliche Zustimmung.
- Tests und Ruff gemäß README ausführen. Für lokale Vorschauen eine isolierte Kopie verwenden. Der Live-Build überschreibt public/feed.xml und braucht Netzwerkzugriff.
- README aktuell halten und relevante Änderungen in der einzigen CHANGELOG.md sammeln. Keine eigenen Berichtsdateien im Repo anlegen.
