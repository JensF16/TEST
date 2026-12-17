# Übergabeprotokoll: Klangzoo

Stand: 17.12.2026 · Übergabe aus einer Claude-Chat-Sitzung an Claude Code

## 1. Worum es geht

Klangzoo ist eine Web-App für das iPad, gedacht für Kinder von 4 bis 6 Jahren. Das Kind nimmt Klänge auf, die es mit Gegenständen und dem eigenen Körper macht (klatschen, klopfen, singen, stampfen). Die Klänge laufen als bis zu 4 Tonspuren in einer Schleife übereinander und lassen sich als Lied speichern.

- Die App ist **eine einzige Datei**: `index.html` (früher `Klangzoo.html`). Sie braucht keinen Build, kein Framework und kein Backend.
- Sie läuft in iPad-Safari und soll über „Zum Home-Bildschirm“ wie eine App gestartet werden.
- Auftraggeber ist Jens. Sein GitHub-Konto heißt **JensF16**.

## 2. Arbeitsweise mit Jens (bitte einhalten)

- Fragt Jens „Kannst du …?“, ist das **nur eine Frage**. Antworte, ob und wie es geht, und führe erst etwas aus, wenn er es ausdrücklich beauftragt.
- Ist etwas mehrdeutig, frag nach, statt zu raten.
- Antworte auf Deutsch.

## 3. Aktueller Stand

| Punkt | Status |
|---|---|
| Konzept freigegeben | ✅ |
| `index.html` gebaut | ✅ in Chromium mit simuliertem Mikrofon getestet: Aufnahme, Loops, Effekte, Speichern, Galerie ohne Fehler |
| Test auf echtem iPad | ❌ offen |
| GitHub-Repo | ✅ Die App liegt im Repo `JensF16/TEST` (öffentlich, im Root). Ein eigenes Repo `klangzoo` gibt es nicht. |
| GitHub Pages | ✅ ist für `JensF16/TEST` eingeschaltet (Branch `main`, Root). Die App ist live, sobald sie auf `main` liegt. |
| Feature „Auslöser + blinkender Button“ | ❌ nur als Wunsch notiert (siehe Abschnitt 7) |

## 4. Hosting

Das Mikrofon geht in Safari **nur über https**. Aus der Dateien-App geöffnet funktioniert die Aufnahme nicht. Claude-Artifacts sind ebenfalls ungeeignet, weil sie keinen Mikrofonzugriff erlauben.

- Repo: `JensF16/TEST`. Es ist öffentlich und GitHub Pages ist eingeschaltet (Quelle `main` / Root). Am 17.12.2026 wurde das alte Adventsquiz dort entfernt und durch Klangzoo ersetzt.
- URL: **https://jensf16.github.io/test/** (GitHub schreibt den Repo-Namen in der URL klein).
- Schritte fürs iPad, die Jens bekommt: Safari öffnen, „Los geht's“ tippen, Mikrofon erlauben, Selbsttest machen, dann Teilen → „Zum Home-Bildschirm“.

## 5. Technischer Aufbau von `index.html`

Ganz außen sitzt ein einziges `<script>` in einem `{ }`-Block. Externe Abhängigkeit ist nur Google Fonts („Baloo 2“).

### Oberfläche
- **Kopfzeile:** Galerie, ein großer Play/Pause-Knopf, Stern zum Speichern und ein Zahnrad (2 s halten öffnet die Einstellungen für Eltern).
- **4 Kacheln** (`.tile[data-i]`), in dieser Reihenfolge: Frosch `#2fbf71`, Elefant `#5b8def`, Vogel `#ff6b4a`, Biene `#f5b800`. Die Tiere sind Inline-SVGs im Objekt `ANI`.
- Ein Tap auf `.rec` startet `tap(i)`. Es folgt ein Countdown 3-2-1 (Pieptöne im Abstand von 0,6 s), dann die Aufnahme. Ein weiterer Tap stoppt sie.
- Pro Spur gibt es die Effekte `hoch` (Resampling ×1,5), `tief` (×0,7) und `echo` (Delay mit Feedback, auf die Schleife synchronisiert). Dazu kommen ein Lautstärkeregler und ein Löschknopf (1 s halten, Helfer `hold()`).
- **Overlays:** `#start` (Start und Mikrofon-Freigabe), `#test` (Selbsttest), `#setOv` (Einstellungen), `#galOv` (Galerie).

### Audio-Graph
```
Spur: BufferSource(loop) → t.g (Lautstärke) → master
                             └→ t.dl (Delay) ⇄ t.fb → t.wet → master
master (Gain, wird beim Aufnehmen gesenkt) → DynamicsCompressor → destination
Mikrofon → MediaStreamSource → ScriptProcessor(2048) → sink(Gain 0) → destination
```
- Der ScriptProcessor schreibt laufend in einen Ringpuffer `ring` (40 s). Der Zähler `ringN` hält die Gesamtzahl der Samples.
- **Zeitzuordnung:** `startEst` ist das gleitende Minimum von `ctx.currentTime − ringN/sr` über die letzten ca. 200 Callbacks. Für ein Sample k gilt damit ctx-Zeit ≈ `startEst + k/sr`.
- **Latenzausgleich:** Eine musikalische Zeit t entspricht dem Sample `kOf(t) = (t + D − startEst)·sr`. `D` ist die gemessene Gesamtlatenz aus Ausgabe und Eingabe. Fehlt die Messung, gilt der Standardwert `outputLatency|baseLatency + 25 ms`.
- **Schleifen:** Die erste Aufnahme legt die Länge `L` fest (mindestens 1 s, höchstens 12 s), der Startzeitpunkt ist `T0`. Spätere Aufnahmen dauern höchstens `L` und haben eine Phase `(a − T0) mod L`. `build(t)` baut daraus einen Loop-Puffer der Länge L und legt das Segment ab dieser Phase hinein, mit Umbruch am Ende. So bleiben alle Spuren exakt synchron.
- Jede Aufnahme wird auf einen Spitzenpegel von 0,85 normalisiert, höchstens um Faktor 8. An den Rändern liegen Fades von 6 ms.

### Echo-Strategie (mit Jens abgestimmt)
1. `getUserMedia` mit `echoCancellation: true`. `noiseSuppression` und `autoGainControl` sind **aus**, sonst würde Klatschen herausgefiltert.
2. Während der Aufnahme wird `master` gesenkt: auf 0,5, bei deutlichem Echo auf 0,15, im Kopfhörer-Modus bleibt es bei 1.
3. **Selbsttest beim ersten Start:** 3 Pieptöne mit 1 kHz. Gemessen werden der Grundrausch-Pegel, der Einsatz des Signals (daraus `D`) und der Spitzenpegel beim letzten Piepton. Liegt der über `max(0,03; 10 × Rauschen)`, wird `cfg.echo = true` gesetzt.
4. **Kopfhörer-Schalter** in den Einstellungen: holt das Mikrofon neu, diesmal ohne Echo-Unterdrückung, und lässt die Wiedergabe beim Aufnehmen bei voller Lautstärke.

### Speicherung
- `localStorage['klangzoo.cfg']` enthält `{D, echo, hp, tested}`.
- IndexedDB `klangzoo` (Version 1):
  - Store `state`, Schlüssel `current`: die automatisch gesicherte aktuelle Session.
  - Store `songs` (keyPath `id`): die Galerie.
  - Format: `{id, date, L, sr, tracks:[{seg: Float32Array, phase, fx, vol}]}`. Bei abweichender Abtastrate wird beim Laden resampelt.
- **Export:** Eine `OfflineAudioContext` rendert mindestens 16 s (mindestens 2 Schleifendurchläufe, plus 1,5 s Echo-Ausklang) als 16-Bit-Mono-WAV. Geteilt wird über `navigator.share({files})`, als Rückfalllösung dient `<a download>`.
- Schlüssel und Format bitte beibehalten oder migrieren, damit gespeicherte Lieder erhalten bleiben.

## 6. Bekannte Risiken und Prüfpunkte für den iPad-Test

- [ ] Funktioniert die Echo-Unterdrückung von iPadOS bei Wiedergabe über den Lautsprecher? Wird die Wiedergabe bei aktivem Mikrofon leiser („Ducking“)?
- [ ] Liegt die zweite Spur im Takt? Falls nicht, `D` prüfen. Der Selbsttest misst `D` nur, wenn der Piepton nicht komplett herausgefiltert wird, sonst gilt der Schätzwert.
- [ ] `ScriptProcessorNode` ist veraltet, läuft in Safari aber noch. Langfristig sollte ein AudioWorklet (per Blob-URL) ihn ersetzen.
- [ ] Gibt es nach App-Wechsel oder Bildschirmsperre noch Ton? Dafür gibt es `visibilitychange` → `ctx.resume()`. Zu prüfen ist, ob iOS den AudioContext in den Zustand „interrupted“ versetzt.
- [ ] Bleiben Lieder dauerhaft gespeichert? Als Home-Bildschirm-App sollten die IndexedDB-Daten erhalten bleiben. Jens trotzdem empfehlen, wichtige Lieder per Export zu sichern.
- [ ] Bluetooth-Kopfhörer verzögern den Ton stark, deshalb Kabel-Kopfhörer empfehlen.
- [ ] Sind die Bedienelemente groß genug für Kinderhände (Ziele mindestens 44 px)? Löst der Geführte Zugriff (iPadOS) Probleme aus?

## 7. Offener Feature-Wunsch (von Jens, „für später“)

> Durch einen Auslöser (evtl. Button) soll eine Aufnahme abgespielt werden, dann soll der Button für die Aufnahme der ersten Tonspur blinken.

Erst umsetzen, wenn Jens es beauftragt. Vorher mit ihm klären:
- Welche Aufnahme wird abgespielt? Eine Ansage, die ein Erwachsener vorher aufnimmt (z. B. „Jetzt bist du dran – mach ein Geräusch!“), eine fest eingebaute Datei oder ein Beispiel-Loop?
- Wo sitzt der Auslöser? Ein eigener Knopf in der Kopfzeile, der Start-Screen oder etwas anderes?
- Soll der Ablauf weitergehen, also nach Spur 1 die Spur 2 blinken lassen usw. (geführter Modus)?
- Wann hört das Blinken auf? Beim Tap, nach einer Zeit, oder bleibt es an?

Ansatzpunkt für die Umsetzung: eine CSS-Klasse `.tile.hint .disc` mit Blink-Animation (unter `prefers-reduced-motion` abgeschaltet). Sie wird gesetzt, wenn das Abspielen der Aufnahme endet (`source.onended`), und in `tap()` wieder entfernt. Eine Ansage könnte man in den Elterneinstellungen aufnehmen, dafür lassen sich `capture()` und die IndexedDB wiederverwenden (eigener Schlüssel im Store `state`).
