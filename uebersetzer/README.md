# Übersetzer Niederländisch → Deutsch

Hört Niederländisch über das Mikrofon und schreibt fortlaufend Deutsch mit. Eine einzelne HTML-Seite ohne Build. Sie läuft als Artifact in claude.ai und hat mit dem Gebäudeplan nichts zu tun.

## Schnellstart
1. Artifact in Chrome oder Edge am Rechner öffnen, bei claude.ai angemeldet sein: <https://claude.ai/artifact/1XfiUiksEp3Pa1apFCF9gt>
2. Mikrofonknopf drücken und das Mikrofon erlauben.
3. Beim ersten Satz erlauben, dass die Seite Claude nutzt.
4. Mitlesen. Der neueste Satz steht unten und groß.
5. Knopf noch einmal drücken zum Beenden, dann **Kopieren** oder **Sichern** (`.md` mit Uhrzeit, Deutsch und Original).

Die Datei direkt von der Festplatte zu öffnen reicht nicht: Übersetzt wird nur innerhalb von claude.ai.

## Bedienung
| Element | Wirkung |
|---|---|
| Mikrofonknopf | Zuhören starten und beenden |
| Textfeld | Niederländisch eintippen oder einfügen, Enter übersetzt |
| Gründlicher übersetzen | Stärkeres Modell für alle neuen Sätze, langsamer |
| Bearbeiten | Hörfehler im Original korrigieren, neu oder gründlich übersetzen, Satz löschen |
| Leeren | Protokoll löschen, 9 Sekunden lang rückgängig zu machen |

## Welches Gerät geht?
| Umgebung | Hören |
|---|---|
| Chrome/Edge am Rechner, Claude-Desktop-App | Claude-Diktat, fest auf `nl` |
| Safari, Chrome am Handy | Spracherkennung des Browsers, `nl-NL` |
| Claude-App am Handy, Firefox | kein Mikrofon in der Seite. Ersatz: niederländische Tastatur und deren Diktiertaste ins Textfeld |

## So funktioniert es
1. **Hören:** Claude-Diktat. Falls es nicht verfügbar ist, die Spracherkennung des Browsers.
2. **Sätze bilden:** Ein Satz endet bei Satzzeichen, nach 1,3 s Pause oder ab 240 Zeichen.
3. **Übersetzen:** Immer nur eine Anfrage gleichzeitig, mit den letzten 4 Sätzen als Kontext. Kommt die Übersetzung nicht nach, werden wartende Sätze gebündelt.
4. **Fehler:** Bei Limit oder Verbindungsabbruch pausiert das Übersetzen. Mitgeschrieben wird weiter, **Weiter übersetzen** holt alles nach.

## Datenschutz
- Die Seite speichert keinen Ton, nur Text, und den nur im eigenen Browser (`localStorage`).
- Sprache geht an den Diktatdienst von Claude oder den des Browsers, der Text an Claude.
- Übersetzungen zählen auf das eigene Claude-Nutzungslimit.
- Gesprächspartnern vorher sagen, dass mitgeschrieben wird.

## Phasen und Tasks

### Phase 1: Grundfunktion
- [x] 1.1 Zuhören auf Niederländisch, zwei Wege plus Textfeld
- [x] 1.2 Live-Übersetzung mit Kontext
- [x] 1.3 Bearbeiten, Kopieren, Sichern, Leeren mit Rückgängig
- [x] 1.4 Automatischer Test mit simuliertem Mikrofon und simuliertem Claude

### Phase 2: Praxistest
- [ ] 2.1 Echtes Mikrofon am Rechner
- [ ] 2.2 Handy: Safari und Chrome
- [ ] 2.3 Pausenlänge (1,3 s) an echte Gespräche anpassen

### Phase 3: Ideen
- [ ] 3.1 Rückrichtung: Deutsch sprechen, Niederländisch vorlesen
- [ ] 3.2 Eigene Wortliste für Namen und Fachbegriffe

## Änderungen einspielen
`uebersetzer/index.html` ist die Quelle. Nach einer Änderung die Datei im selben Artifact als neue Version veröffentlichen. Benötigte Freigaben: `dictation`, `speech`, `sample`, `downloads`.
