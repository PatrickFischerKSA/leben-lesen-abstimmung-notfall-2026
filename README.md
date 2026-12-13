# LEBEN LESEN – NOTFALLVERSION 2026

Eingefrorene Notfalloberfläche des am 13. Dezember 2026 vollständig geprüften Abstimmungssystems.

- **Notfallseite:** https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/
- **Notfallregie:** https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?admin
- **Notfallbeamer:** https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?beamer
- **Notfalljury:** https://patrickfischerksa.github.io/leben-lesen-abstimmung-notfall-2026/?jury
- **Hauptseite:** https://patrickfischerksa.github.io/leben-lesen-abstimmung/

Diese Oberfläche arbeitet mit demselben Abstimmungsdienst und denselben Stimmen wie die Hauptseite. Ein Wechsel erfordert keinen Import und keine erneute Abstimmung, solange der Dienst und seine Daten intakt sind. Ein vollständiger Ausfall des gemeinsamen Dienstes betrifft beide Oberflächen; dafür werden die lokale Backend-Sicherung und die laufenden lokalen Stimmdateien benötigt.

Basis: Oberfläche `b3c5e74f1305058e48174b00f187185204ef2e3b`; Backend `bce3f5639bcfb0803a3a1c9181dec4801868005f`, veröffentlichte Serverversion 45. Diese Notfallkopie ergänzt ausschliesslich die sichtbare Kennzeichnung, die eigene QR-Adresse und einen getrennten Browser-Cache. Die Abstimmungslogik, Timer, Rollen, laufenden lokalen Sicherungen und Importprüfungen bleiben erhalten. Versionsbeleg: [NOTFALLVERSION.json](NOTFALLVERSION.json).

Der letzte vollständige isolierte Test verwendete zehn echte 90-Sekunden-Runden, 500 Publikumsgeräte und zwölf Jurysitzungen je Buch. Nach SIGKILL in Buch 06 und Löschen beider Serverspeicher wurden alle 2700 Publikumswerte und 66 Jurybelege allein aus der lokalen Datei wiederhergestellt, danach bis zur Siegerverkündung fortgesetzt. Endstand 5000/120; keine bestätigte Stimme verloren oder doppelt gezählt. Die lokalen Prüfberichte bleiben beim Betreiber.

Passwörter, private Regieunterlagen, echte Stimmen, personenbezogene Daten, Laufzeitgeheimnisse und der lokale Backend-ZIP gehören nicht in dieses öffentliche Repository. Es ist eine zusätzliche Startadresse auf GitHub Pages, kein unabhängig betriebener zweiter Server.

## Wiederherstellung und Umschalten

Die genaue öffentliche Anleitung steht in [WIEDERHERSTELLUNG.md](WIEDERHERSTELLUNG.md). Die vollständige private Anleitung samt lokalen ZIP-Dateien befindet sich im Notfallpaket auf dem Regiecomputer.

Unveränderte Notfallversion: Tag `notfall-2026-12-13-v1`. Spätere Änderungen als neue Version kennzeichnen und erneut prüfen. Tests: `node --test tests/*.test.cjs`.
