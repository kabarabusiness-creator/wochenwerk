# Wochenwerk · Duo

Schlankes Wochen-Cockpit für zwei Personen im AutoLeitwerk × HIS-Objektmanagement-Design. Die Oberfläche kombiniert eine violette Seitenleiste mit einem hellen, reduzierten Aufgabenbereich, inspiriert von Leadmode und ClickUp. Es gibt keine technische Anbindung an diese Dienste. Die Anwendung besteht aus einer HTML-Datei und läuft ohne Build-Schritt im Browser.

## Starten

`index.html` herunterladen und in einem aktuellen Desktop-Browser öffnen. Alternativ die Datei über HTTPS ausliefern. Für einen lokalen Test:

```sh
python3 -m http.server 8765
```

Danach `http://localhost:8765` öffnen. Es werden keine Pakete benötigt. Die erste Ansicht enthält ausdrücklich gekennzeichnete Beispieldaten.

## Funktionen

- Zwei unabhängig gespeicherte persönliche Wochen-Check-ins mit Stimmung, Energielevel, Rückblick und Fokus
- Zwei lokal änderbare Namen; keine Konten oder Einladungen
- Gemeinsame To-dos mit Verantwortlichkeit, optionalem Fälligkeitsdatum sowie Offen / In Arbeit / Erledigt
- Aufgaben als Liste oder optional als Board, mit Personen- und Statusfilter
- Ruhige Startseite mit drei Kennzahlen und maximal vier offenen Aufgaben
- Erfolge und Motivationsimpulse
- Jour fixe mit Agenda, Termin, Protokoll und ICS-Kalenderexport
- Wochenweise lokale Speicherung sowie JSON-Backup und -Import
- Telefon- und Videobereich mit Rufnummernübergabe an eine installierte Telefon-App
- Experimentelle Browser-Audio-/Videogespräche und Live-Chat für zwei Personen über WebRTC
- Externer Jitsi-Raum als Videoalternative

## Vorhandene Daten

Die Speicherung verwendet weiterhin denselben lokalen Schlüssel `wochenwerk-v1`. Bereits vorhandene Wochen, Aufgaben und Notizen bleiben beim Wechsel auf diese Version erhalten. Bisherige persönliche Check-ins werden Person 1 zugeordnet; für Person 2 entsteht ein separater Check-in. Die Namen lassen sich über „Namen ändern“ anpassen. Ein JSON-Backup vor größeren Änderungen ist trotzdem sinnvoll. Daten anderer Browser, Geräte oder Datei-/Web-Adressen werden nicht automatisch übernommen.

## Audio, Video und Live-Chat

Diese Funktionen sind experimentell und nicht als produktionsreif bestätigt. Der lokale Test mit zwei Browserfenstern hat keine erfolgreiche Direktverbindung hergestellt. Audio- und Videogespräche zwischen zwei Geräten sind nicht bestätigt.

Ohne Signalisierungsserver werden Verbindungscodes manuell ausgetauscht:

1. Beide Personen öffnen die Anwendung und den Bereich „Telefon & Video“.
2. Person A bereitet Audio, Video oder nur Live-Chat vor und gibt den Angebotscode über einen vertrauten Kanal an Person B weiter.
3. Person B fügt das Angebot ein, klickt „Angebot beantworten“ und gibt den Antwortcode zurück.
4. Person A fügt die Antwort ein und klickt „Antwort übernehmen“.
5. Nur bei geöffnetem Datenkanal wird die Live-Chat-Eingabe freigegeben.

Der optionale Google-STUN-Dienst ist standardmäßig deaktiviert. Seine Aktivierung übermittelt Netzwerkdaten an den Dienst und kann beim Verbindungsaufbau helfen. Ohne STUN wird nur eine lokale Netzwerkverbindung versucht. Es gibt keinen TURN-Relay; deshalb können Verbindungen abhängig von Firewall, NAT und Netzwerk scheitern. Mikrofon und Kamera benötigen Browserberechtigungen und eine sichere Browserumgebung. Die Browser-Sitzung muss geöffnet bleiben.

„Wählen“ startet keinen integrierten Telefonanruf, sondern öffnet einen `tel:`-Link. Die installierte Telefon-App übernimmt den weiteren Ablauf; mögliche Gebühren richten sich nach dem jeweiligen Anbieter. Für Jitsi gelten die Bedingungen des externen Dienstes.

## Daten und Datenschutz

- Wocheninhalte und private Gesprächsnotizen liegen im `localStorage` des Browsers. Sie werden nicht zwischen Geräten synchronisiert und sind nicht durch einen App-Login geschützt.
- Live-Nachrichten werden nicht im `localStorage` gespeichert. Der Sitzungsverlauf geht beim Neuladen verloren. „Übertragen“ ist keine Lesebestätigung.
- Verbindungscodes können IP-Adressen und andere technische Verbindungsdaten enthalten. Nur mit der beabsichtigten Gesprächsperson teilen und nicht öffentlich veröffentlichen.
- Google Fonts wird für die Schriftarten extern geladen. Ohne Verbindung werden lokale Ersatzschriften verwendet.
- Es gibt keine Benutzerverwaltung, Cloud-Datenbank, automatische Einladung oder integrierte Gesprächsaufzeichnung.
- Browserdaten können gelöscht werden; wichtige Inhalte regelmäßig als Backup exportieren. Backups können vertrauliche Inhalte enthalten.
- Dieses Repository enthält nur Anwendungscode und die Anleitung, keine persönlichen Wochenstände oder Verbindungscodes.

## Technischer Stand

Die Anwendung nutzt HTML, CSS und JavaScript ohne Framework. Geprüft wurden unter anderem Navigation, To-do-Status, Wochentrennung, Check-in, Eingabe-Escaping, Backup-Validierung sowie die Kommunikationslogik mit einem Testdatenkanal. Diese Prüfungen ersetzen keinen erfolgreichen Anruftest über zwei Geräte und unterschiedliche Netzwerke.

Das Hochladen des Codes auf GitHub aktiviert weder GitHub Pages noch einen Kommunikationsserver.
