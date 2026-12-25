# WLAN-Check in Haiku

Sicherheitscheck fürs **eigene** Heimnetz, eine Task pro Haiku. Das Netz des Nachbarn hinter der Trennwand bleibt tabu.

**Voraussetzung:** Zugang zur Router-Oberfläche. Reihenfolge einhalten; bei Task 2.1 und 2.2 fliegen Geräte kurz aus dem Netz und müssen neu verbunden werden.

## Phase 1: Zugang

### Task 1.1: Geräte zählen
> Wer funkt hier im Haus?
> Zähl die Geräte einzeln,
> Fremde fliegen raus.

- [ ] Geräteliste im Router öffnen, jedes Gerät zuordnen, Unbekanntes sperren.

### Task 1.2: Router-Passwort
> Zettel am Router:
> das Passwort kennt jeder Gast.
> Denk dir ein neues.

- [ ] Passwort der Router-Oberfläche ändern, im Passwortmanager ablegen. Es ist nicht das WLAN-Passwort.

## Phase 2: Verschlüsselung

### Task 2.1: WPA3
> WPA3 an,
> nur für alte Geräte
> gemischt mit der Zwei.

- [ ] WPA3 aktivieren. Falls ein Gerät streikt: Mischmodus WPA2/WPA3. WEP, WPA und TKIP aus.

### Task 2.2: WLAN-Passwort
> Zwanzig Zeichen lang,
> kein Hund, keine Straße, kein
> Fußballverein drin.

- [ ] Zufälliges WLAN-Passwort mit mindestens 20 Zeichen setzen.

### Task 2.3: WPS
> WPS schläft jetzt.
> Ein Knopf, der Türen öffnet,
> gehört abgestellt.

- [ ] WPS deaktivieren, Taste und PIN.

## Phase 3: Trennung

### Task 3.1: Gästenetz
> Gäste kriegen Netz,
> doch nie den Weg zum Drucker.
> Eigenes WLAN.

- [ ] Gastzugang mit eigenem Passwort einschalten, Zugriff aufs Heimnetz aus.

### Task 3.2: Smart Home
> Die Lampe funkt mit,
> der Staubsauger tratscht nach Haus.
> Ab ins Gästenetz.

- [ ] Smart-Home-Geräte ins Gästenetz umziehen. Was lokal gesteuert wird, danach testen.

### Task 3.3: Ports und Fernzugriff
> Kein Port steht offen,
> kein Fernzugriff ohne Grund.
> Draußen bleibt draußen.

- [ ] Portfreigaben, UPnP und Fernzugriff prüfen, Unbenutztes löschen.

## Phase 4: Pflege

### Task 4.1: Firmware
> Firmware ist wie Brot:
> alt wird sie hart und löchrig.
> Auto-Update an.

- [ ] Firmware aktualisieren, automatische Updates einschalten.

### Task 4.2: Wiederholen
> Vier Mal im Jahr nur
> die Liste wieder lesen.
> Dann schläft auch das Haus.

- [ ] Task 1.1, 3.3 und 4.1 alle drei Monate wiederholen.
