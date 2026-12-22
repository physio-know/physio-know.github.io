# Physio-Know

Nachschlagen, Wiederholen und Lernen für die Physiotherapie: Krankheitsbilder, Tests, Verordnung, Anatomie, Forschung, Wochenquiz. Am 25.11.2026 aus Doku-Fix herausgelöst.

Dieses Repo ist öffentlich. Keine Patientendaten, nichts Persönliches. Den aktuellen Stand hält `STAND.md` fest.

## So läuft die App

- Live: https://physio-know.github.io/ (GitHub Pages, Branch `main`)
- `daten/`: Krankheitsbilder, Tests, Quellen, Verordnung
- `wissen/`, `patienteninfo/`, `fortbildung/`: Bilder, Patientenblätter, Wochenlektionen
- `anatomie.js` mit den `.wasm`-Dateien: 3D-Modell
- `sw.js`: Bei jeder Änderung `V` hochzählen (zuletzt `pk-v32`) und neue Dateien eintragen.

## Wo wird was gepflegt?

- **Nur hier:** Krankheitsbild-Karten, Plakate, Verordnung, Wiederholung, Quiz, Forschung, Patientenblätter, Anatomie
- **In Doku-Fix, hier als Kopie:** Grunddaten der Krankheitsbilder, Tests, Quellen. Ablauf in `werkzeug/LIESMICH.md`.

## Ändern und veröffentlichen

1. Vor der Arbeit `git pull`. Sonntags abends schreibt eine Aufgabe die neue Woche nach `fortbildung/`.
2. Änderungen als Bild im Chat zeigen, veröffentlichen nach Freigabe. Die Wochenlektionen sind dauerhaft freigegeben.
3. Krankheitsbilder in Dreierblöcken, nach Häufigkeit. Vor jedem neuen Block fragen.

## Inhalte und Bilder

- Nur belegte Inhalte aus Leitlinien und Studien, jede Quelle mit Nummer. Nie eine Quelle erfinden.
- Ungeprüftes heißt „Entwurf, fachlich prüfen“, bis es abgenommen ist.
- AWMF-Leitlinien: nur den Registerstatus prüfen, die Texte nicht per KI auswerten.
- Bilder entstehen bei ChatGPT. Gibt es eine Vorlage, wird sie nachgebaut und daneben gezeigt. Anatomie immer gegen einen Atlas prüfen.

## Gestaltung

Suche zuerst, darunter die Bereiche als Kacheln. Jede Kachel öffnet einen eigenen Bildschirm, ohne Reiterleiste.
