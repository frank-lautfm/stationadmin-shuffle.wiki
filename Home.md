# Verfügbare Versionen

| Name  | Version |
| ----- | --------|
| Station Admin - Shuffle | 4.5.0 |
| Station Admin - Shuffle (vorherige Version) | 3.0.12 |
| Station Admin - Shuffle (Beta) | 4.5.0 |

# Änderungen

4.5.0
* Datumstags können deutsche Feiertage referenzieren (z. B. "@Ostern -7 +3")
* Programmelemente mit Datum/Zeitfilter: Zufallsauswahl wenn mehrere Tracks matchen

4.4.0
* Wochentage können als Datumstags verwendet werden, z. B. @Montag, @Dienstag etc

4.3.0
* Tracktyp wird jetzt für Programmelemente ausgewertet wenn diese mit Station Admin 5.7.0 abgespeichert wurden.


4.2.2
* Fix: News-Tracks können wieder in Programmelementen verwendet werden

4.2.1
* Fix: Nachrichten dürfen auch bei laufenden Playlists nicht mehrfach eingefügt werden. 

4.2.0
* Unterstützung für alle 3 laut.fm-News-Tracks (Nachrichten & Wetter, Nachrichten, Wetter)
* Erweiterte Erkennung von News/Jingle-Pattern am Playlistanfang - z. B. Jingle - Nachrichten - Jingle - Wetter etc

4.1.1
* Bessere Vermeidung von Artist-Wiederholungen wenn vorgegebener Song über Programmelement eingefügt wird

4.1.0
* Interne Restrukturierung für bessere Lesbarkeit / Wartbarkeit

4.0.0
* Grundlegende Überarbeitung - alle Tracks, inklusive Jingles, Ad-Trigger, News, Programmelemente, werden in einem Durchgang anstatt nacheinander eingefügt
* Wechsel zu TypeScript als primärer Sprache