# Übersetzer Niederländisch → Deutsch

Hört Niederländisch über das Mikrofon und schreibt fortlaufend Deutsch mit. Eine einzelne HTML-Seite ohne Build. Sie läuft als Artifact in claude.ai oder direkt in Chrome und hat mit dem Gebäudeplan nichts zu tun.

## Schnellstart

### Weg A: in claude.ai
1. Artifact in Chrome oder Edge am Rechner öffnen, bei claude.ai angemeldet sein: <https://claude.ai/artifact/1XfiUiksEp3Pa1apFCF9gt>
2. Mikrofonknopf drücken und im Fenster auf „Allow“ oder „Erlauben“ gehen. Das ist nur einmal nötig.
3. Lädt die Seite dabei neu, den Knopf noch einmal drücken.
4. Mitlesen. Der neueste Satz steht unten und groß.
5. Knopf noch einmal drücken zum Beenden, dann **Kopieren** oder **Sichern** (`.md` mit Uhrzeit, Deutsch und Original).

### Am Handy: Tastatur-Diktat
Am Handy bekommt die Seite in claude.ai kein Mikrofon, weder in der Claude-App noch in Chrome. Zuhören kann aber die Tastatur.

1. Einmalig Niederländisch als Tastatursprache hinzufügen.
   - Android (Gboard): Einstellungen der Tastatur → Sprachen → Tastatur hinzufügen → Niederländisch
   - iPhone: Einstellungen → Allgemein → Tastatur → Tastaturen → Tastatur hinzufügen → Niederländisch
2. Artifact öffnen, Mikrofonknopf antippen, einmal Claude erlauben, noch einmal antippen.
3. Tastatur auf Niederländisch stellen und **deren** Mikrofon drücken.
4. Sprechen lassen. Nach jeder Pause von 1,5 s wird das Neue übersetzt.

### Weg B: ohne claude.ai
1. `index.html` herunterladen und in Chrome (ab 138) oder Edge (ab 148) am Rechner öffnen.
2. Mikrofonknopf drücken, Mikrofon erlauben.
3. Beim ersten Mal lädt der Browser ein Sprachpaket.

Weg B nutzt den Übersetzer des Browsers. Er kostet kein Claude-Limit, übersetzt aber ohne Kontext.

## Wenn etwas nicht geht
1. **Selbsttest** unten in der orangen Fläche öffnen.
2. **Testsatz übersetzen** drücken. Kommt Deutsch, liegt es am Mikrofon. Kommt nichts, an der Freigabe für Claude.
3. **Diagnose kopieren** und weitergeben. Darin stehen Ereignisse und Browser, nichts Gesprochenes.

| Anzeige | Bedeutung und Lösung |
|---|---|
| Diese Ansicht gibt kein Mikrofon frei | Der Browser kann es nicht. In Chrome am Rechner öffnen oder Weg B |
| Unsinn statt Niederländisch | Die Tastatur steht noch auf Deutsch |
| Wartet auf deine Freigabe | Ein Fenster ist offen. „Allow“ oder „Erlauben“ drücken |
| Ich höre noch nichts | Falsches Mikrofon oder Ton zu leise |

## Bedienung
| Element | Wirkung |
|---|---|
| Mikrofonknopf | Zuhören starten und beenden |
| Textfeld | Niederländisch eintippen oder einfügen, Enter übersetzt |
| Gründlicher, aber langsamer | Stärkeres Modell für alle neuen Sätze, langsamer |
| Bearbeiten | Hörfehler im Original korrigieren, neu oder gründlich übersetzen, Satz löschen |
| Selbsttest | Zeigt, welcher Weg läuft und wo es klemmt |
| Leeren | Protokoll löschen, 9 Sekunden lang rückgängig zu machen |

## Welches Gerät geht?
| Umgebung | Hören |
|---|---|
| Chrome/Edge am Rechner, Claude-Desktop-App | Claude-Diktat, fest auf `nl` |
| Safari am Mac | Spracherkennung des Browsers, `nl-NL` |
| Handy, App und Browser | Mikrofon der Tastatur, siehe oben |

## So funktioniert es
1. **Hören:** Claude-Diktat. Falls es nicht verfügbar ist, die Spracherkennung des Browsers.
2. **Sätze bilden:** Ein Satz endet bei Satzzeichen, nach 1,3 s Pause oder ab 240 Zeichen.
3. **Übersetzen:** Immer nur eine Anfrage gleichzeitig, mit den letzten 4 Sätzen als Kontext. Kommt die Übersetzung nicht nach, werden wartende Sätze gebündelt.
4. **Fehler:** Bei Limit oder Verbindungsabbruch pausiert das Übersetzen. Mitgeschrieben wird weiter, **Weiter übersetzen** holt alles nach.

## Datenschutz
- Die Seite speichert keinen Ton, nur Text, und den nur im eigenen Browser (`localStorage`).
- Weg A: Sprache geht an den Diktatdienst von Claude oder den des Browsers, der Text an Claude.
- Weg B: Sprache geht an die Spracherkennung des Browsers, übersetzt wird im Browser.
- Weg A: Übersetzungen zählen auf das eigene Claude-Nutzungslimit.
- Gesprächspartnern vorher sagen, dass mitgeschrieben wird.

## Phasen und Tasks

### Phase 1: Grundfunktion
- [x] 1.1 Zuhören auf Niederländisch, zwei Wege plus Textfeld
- [x] 1.2 Live-Übersetzung mit Kontext
- [x] 1.3 Bearbeiten, Kopieren, Sichern, Leeren mit Rückgängig
- [x] 1.4 Automatischer Test mit simuliertem Mikrofon und simuliertem Claude

### Phase 2: Fehlerbehebung (v2)
Rückmeldung: Es wird nichts mitgeschrieben und nichts übersetzt.

- [x] 2.1 Freigaben vorab in einem Schritt statt mitten im Gespräch
- [x] 2.2 Klare Ansage beim Warten auf Freigabe und nach dem Neuladen (vorher passierte sichtbar nichts)
- [x] 2.3 Hängenbleiben beim Stoppen behoben
- [x] 2.4 Hinweis nach 12 s ohne Sprache
- [x] 2.5 Selbsttest mit kopierbarer Diagnose
- [x] 2.6 Weg B ohne claude.ai
- [x] 2.7 Ursache bestätigt: Getestet wurde am Handy, dort erscheint keine Mikrofon-Freigabe
- [x] 2.8 Tastatur-Diktat am Handy mit automatischer Übersetzung in jeder Pause (v3)

### Phase 3: Praxistest
- [ ] 3.1 Echtes Mikrofon am Rechner
- [ ] 3.2 Tastatur-Diktat auf echtem Android und iPhone
- [ ] 3.3 Pausenlänge (1,3 s) an echte Gespräche anpassen

### Phase 4: Ideen
- [ ] 4.1 Rückrichtung: Deutsch sprechen, Niederländisch vorlesen
- [ ] 4.2 Eigene Webseite mit echtem Mikrofon am Handy. Der eingebaute Übersetzer kommt in Chrome für Android erst mit Version 161, bis dahin braucht sie einen anderen Übersetzer
- [ ] 4.3 Eigene Wortliste für Namen und Fachbegriffe

## Änderungen einspielen
`uebersetzer/index.html` ist die Quelle. Nach einer Änderung die Datei im selben Artifact als neue Version veröffentlichen. Benötigte Freigaben: `dictation`, `speech`, `sample`, `downloads`.
