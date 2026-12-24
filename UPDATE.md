# BetterBahnMobil · Split-Suche 15.11.2026 (3)

## Installieren

1. Sichere den bisherigen Stand. Ersetze in deinem bestehenden Webverzeichnis nur **index.html** und **admin.html**. Lass die aktuell auf deinem Server vorhandenen **users.json** und **admin.json** unverändert. Wenn du zwischenzeitlich Nutzer hinzugefügt hast, stehen diese nur im aktuellen Stand.
2. Öffne deine Anleitungsseite wie gewohnt über HTTPS und melde dich an. Lade die Seite bei Bedarf einmal neu.
3. Tippe auf **Code kopieren** und ersetze die Adresse des alten Lesezeichens durch den vollständigen kopierten Code. Das ist auf jedem Gerät einmal nötig. Auf dem Desktop kannst du auch das neue Lesezeichen in die Lesezeichenleiste ziehen.
4. Öffne www.bahn.de und starte das Lesezeichen. Unter den Einstellungen der Split-Suche sollte **Version 15.11.2026 (3)** stehen. Falls eine abweichende Version gemeldet wird, bleibt das bisherige Lesezeichen verfügbar.

Die beiden HTML-Dateien benötigen keine neuen externen Skripte oder Bilddateien. Das vollständige Archiv enthält zusätzlich die unveränderten JSON-Dateien aus der übermittelten ZIP. Ein Update wird nicht automatisch veröffentlicht und niemand erhält eine Nachricht.

## Was während der Suche passiert

- Im geöffneten Tab setzt die Suche nach kurzzeitigen Netzwerk- oder Serverfehlern die offene Abfrage höchstens zweimal automatisch fort. Ein Neuladen ist dafür unnötig.
- Bei einer Begrenzung (HTTP 429) erscheint der bremsende Zug. Funken entstehen nur während des Bremsens. Bei aktivierter Einstellung „Bewegung reduzieren“ wird ein Standbild gezeigt. Die Suche wartet vor den nächsten drei Versuchen mindestens 30, 60 und 120 Sekunden. Längere Vorgaben von bahn.de haben Vorrang. Bei Wartezeiten ab 45 Minuten wird die automatische Fortsetzung beendet.
- Bei verweigertem Zugriff (HTTP 403) endet die automatische Suche sofort. Vor einer weiteren Abfrage gilt eine lokale Pause von mindestens 30 Minuten. Falls bereits Halte geprüft wurden, bleiben die bisherigen Ergebnisse sichtbar. Eine erneute Freigabe durch bahn.de ist nicht garantiert.
- Während der Prüfung der Halte kannst du bei einer 429-Pause die bisherigen Ergebnisse anzeigen und die automatische Suche anhalten. „Weitersuchen“ berücksichtigt die verbleibende Wartezeit. „Schließen“ beendet die laufende Suche.
- Die Preisabfragen erfolgen einzeln mit mindestens sechs Sekunden Abstand. Nach einer Drosselung erhöht sich der Abstand für 15 Minuten auf zehn Sekunden. Unterstützt der Browser Web Locks, läuft pro Browserprofil auf www.bahn.de nur eine solche Suche gleichzeitig.
- Bereits geladene Daten werden bis zu 45 Minuten im Browser verwendet. Die Halteauswahl und der Fortschritt werden lokal gesichert, sofern der Browser Speicher zulässt. Preise können sich ändern. Prüfe sie vor dem Buchen noch einmal bei der Bahn.
- Lass den Tab geöffnet. iOS kann Tabs im Hintergrund anhalten. Beim Zurückkehren wird die Restzeit anhand der Uhr neu bestimmt. Nach einem echten Neuladen muss das Lesezeichen erneut geöffnet werden. Bei passendem gespeichertem Lauf setzt es die unterbrochene Prüfung im selben Tab automatisch fort. Sonst steht bei vorhandenem Zwischenstand „Suche fortsetzen“ zur Verfügung. Ein geschlossener Browser führt keine Suche aus.

## Umsetzung und Tests

Die Login-Seite aktualisiert die Fassung 15.11.2026 (2) nach der regulären Entschlüsselung im Browser vor der Ausgabe über Kopierknopf, Textfeld und Zieh-Link. Der verschlüsselte Inhalt der Ausgangsdatei bleibt unverändert. Die Verwaltung liest für ihre Updatevorlage die neue Versionsnummer. Bei späteren Änderungen am ursprünglichen Suchcode muss die Anpassung in index.html überprüft werden.

Getestet in Chromium mit einem synthetischen Testzugang, einem auf die relevanten Abschnitte des bereitgestellten Lesezeichens gekürzten Testskript und simulierten Auskünften. Geprüft wurden u. a. Übernahme des Codes, Anzeige, Zwischenspeicher, Wartezeiten als Sekunden und HTTP-Datum, Wiederaufnahme, Abbruch, Tab-Koordination, Fehlerfälle und reduzierte Bewegung. Kein Test mit echten Konten, Live-Anfragen bei der Bahn oder auf einem iPhone.
