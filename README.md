# Thomas Hoppes LMS-Plugin-Repository

Dieser Katalog bündelt Plugins für Lyrion Music Server (LMS). Die Plugins und
ihre Releases werden jeweils in eigenen GitHub-Repositories gepflegt.

## Installation

Unter **Einstellungen → Plugins → Zusätzliche Repositories** diese URL eintragen:

```text
https://raw.githubusercontent.com/th80de/lms-plugin-repository/main/repo.xml
```

Danach das gewünschte Plugin aktivieren und LMS bei Aufforderung neu starten.

## Verfügbare Plugins

- [Deezer-Suche für ähnliche Künstler](https://github.com/th80de/lms-related-artist-deezer-search): ergänzt die globale Suche um Deezer. Benötigt LMS 8.3 oder neuer und das angemeldete Deezer-Plugin.

- [Lokales Interpreten-Radio](https://github.com/th80de/lms-local-artist-radio): erstellt ein fortlaufendes Radio aus lokalen Titeln ähnlicher Künstler. Benötigt LMS 9.x, LastMix 2.4.2 oder neuer und Don't Stop The Music.

- [Deezer-Neuerscheinungen](https://github.com/th80de/lms-deezer-new-releases): zeigt aktuelle Deezer-Veröffentlichungen lokaler Albuminterpreten. Benötigt LMS 9.0 oder neuer und Deezer local.

## Pflege

Für ein neues Plugin einen eigenen `plugin`-Eintrag in `repo.xml` ergänzen.
Bei einem Update zuerst das versionierte ZIP im jeweiligen Plugin-Repository
veröffentlichen, dann Version, Download-URL und SHA-1-Prüfsumme im passenden
Eintrag aktualisieren. Die übrigen Einträge bleiben erhalten. Die Version und
der technische Name müssen zum Plugin und dessen `install.xml` passen.

Die SHA-1-Prüfsumme des veröffentlichten ZIPs lässt sich mit
`shasum -a 1 DATEINAME.zip` ermitteln. Die XML-Datei kann mit
`xmllint --noout repo.xml` auf syntaktische Gültigkeit geprüft werden.
