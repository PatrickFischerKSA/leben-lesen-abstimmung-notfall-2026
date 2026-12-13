# Notfallversion verwenden und wiederherstellen

## 1. Nur die Hauptoberfläche ist ausgefallen

1. Den aktuellen Ablauf ansagen und vor weiteren Regieklicks den tatsächlichen Serverstand prüfen. Die gemeinsame 90-Sekunden-Frist läuft serverseitig weiter.
2. Auf dem Regiecomputer im bisherigen Regie-Tab die Adresse durch `https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?admin` ersetzen. Nur ein Regiefenster darf die laufende lokale Sicherung steuern. Ein altes paralleles Regiefenster schliessen. Die Sicherungsfreigabe des alten Fensters kann bis zu zehn Sekunden nachwirken.
3. Wenn nötig mit dem gültigen Regiepasswort anmelden. In Chrome oder Edge denselben lokalen Sicherungsordner freigeben und auf «Lokal gesichert und zurückgelesen» warten.
4. Buch, Phase, Restzeit und gespeicherte Stimmenzahlen kontrollieren. Beim vorhandenen Menüschritt fortfahren. Keine neue Runde auf Verdacht starten und keinen Datenimport auslösen, wenn die vorhandenen Daten vollständig sind.
5. Auf dem Projektionsgerät `https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?beamer` öffnen. Buch und QR-Code kontrollieren.
6. Die Jury navigiert im bisherigen Jury-Tab zu `https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?jury`. Vorhandene Jury-Tabs offen lassen und nicht erneut anmelden, um unklare Abgaben zu wiederholen. Ein neuer Jurylogin erzeugt eine andere anonyme Sitzung.
7. Publikum verwendet denselben Browser und dasselbe Gerät wie zuvor. Den neuen QR-Code nur für den Wiedereinstieg verwenden. Browserspeicher nicht löschen und nicht in ein privates Fenster wechseln. Beide GitHub-Adressen haben denselben Ursprung und verwenden dieselbe Gerätekennung und denselben Abstimmungsdienst.

## 2. Den Quellcode der Oberfläche erneut auf GitHub Pages veröffentlichen

1. Im Repository den Tag `notfall-2026-12-13-v1` auswählen und den Quellcode herunterladen. Alternativ den lokalen Oberflächen-ZIP verwenden.
2. Für exakt diese Notfalladresse das Repository `PatrickFischerKSA/leben-lesen-abstimmung-notfall-2026` erhalten oder unter demselben Namen wiederherstellen.
3. Die Dateien des Ordners `notfall-webseite` aus dem lokalen ZIP in die Wurzel des Branches `main` übernehmen. `index.html`, `app.js`, `local-live.js`, `sw.js`, `qr.svg`, alle weiteren Skripte und `vendor` müssen vorhanden sein. Keine privaten Unterlagen oder Stimmdateien hochladen.
4. In GitHub: Repository → Settings → Pages → Build and deployment → Source «Deploy from a branch» → Branch `main`, Folder `/(root)` → Save.
5. Auf erfolgreichen Pages-Build und erfolgreiche Tests warten. Die Notfall-URL öffnen; Kennzeichnung, QR, Regieanmeldung und Beamer prüfen. In einem laufenden echten Anlass keine Teststimmen abgeben.
6. Bei einer anderen Repository-Adresse müssen QR-Code, eingebetteter Präsentations-QR, Präsentationslink und dokumentierte Adressen vor der Verwendung passend neu erzeugt werden. Der enthaltene QR gehört genau zur oben genannten Notfalladresse.

## 3. Der gemeinsame Abstimmungsdienst ist ausgefallen

Ein zweites GitHub-Repository ersetzt den ausgefallenen Dienst nicht. Zuerst den vorhandenen Backend-Dienst aus der privaten lokalen Sicherung wieder erreichbar machen. Der ursprüngliche Systemschlüssel muss erhalten bleiben. Bei intakter Datenbank danach den tatsächlichen Menüstand laden und dort fortfahren.

Bei verlorenen Serverdaten: die neueste laufende lokale Datei `LEBEN-LESEN_LAUFEND_<Standnummer>_<Kennung>.json` über «Notfall: Sicherung wiederherstellen» prüfen, Zahlen kontrollieren und den Import ausdrücklich bestätigen. Bei fehlender Bestätigung denselben Importbeleg prüfen. Bestätigte Stimmen bleiben erhalten; nur fehlende Abgaben erhalten gegebenenfalls eine Nachrunde. Die genaue Backend- und Datenwiederherstellung steht ausschliesslich im privaten lokalen Notfallpaket.

## 4. Technische Grenzen

- Beide Seiten verwenden denselben Server und dieselben Serverdaten. Auch GitHub-Konto und GitHub-Pages-Plattform sind gemeinsam.
- Die lokalen Programm-ZIP-Dateien enthalten Quellcode und das geprüfte Hosting-Artefakt. Der laufende Stimmenstand wird separat in den lokalen JSON-, CSV- und PDF-Dateien gesichert.
- Der ursprüngliche Systemschlüssel befindet sich als geschütztes Geheimnis beim Hostingdienst und wird nicht in diesem Repository veröffentlicht.
- Einen anderen Hostingursprung vor dem Einsatz gesondert auf CORS, sichere Browserfunktionen, QR-Adressen und erhaltene Geräte-/Jurysitzungen prüfen. Ein Wechsel auf eine andere Domain übernimmt die bisherigen Browserkennungen nicht automatisch.
