# Leitstelle Argumentation · Schülerversion (Webadresse)

Dieses Repository enthält **nur die Schülerdateien** des Spiels „Leitstelle Argumentation“ (Deutsch, Argumentation und Erörterung, Klasse 7 bis Q13). Aufgaben und Lösungen stecken **nicht** in diesen Dateien, sie liegen ausschließlich in den Lehrkraft-Dateien (nicht veröffentlicht).

## Nutzung
1. Die Lehrkraft öffnet ihre Lehrkraft-Datei. Die Leitstelle zeigt einen Verbindungscode und einen QR-Code.
2. Die Lernenden öffnen die Webadresse dieses Repositories (GitHub Pages) oder scannen den QR-Code, tragen Namen oder Kürzel und den Code ein.
3. In der Leitstelle trägt die Lehrkraft einmal die Webadresse dieses Ordners ein (Feld unter „QR-Code zum Schnelleinstieg“), damit der QR-Code die richtige Adresse enthält.

## Webadresse einschalten (einmalig)
Im Repository unter *Settings → Pages* „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen. Die Adresse lautet dann in der Regel `https://bildungshexe.github.io/Argumentation/` (bitte in den Pages-Einstellungen prüfen).

## Dateien
- `index.html`: Stufenwahl für Lernende
- `Leitstelle_Argumentation_Schule_Schueler.html`: die Schülerdatei mit allen vier Stufen (S1 bis S4), die Stufe kommt über `?k=S1` bis `?k=S4` oder die Auswahl in der Datei

Die Verbindung läuft über PeerJS (öffentlicher Vermittlungsdienst `0.peerjs.com`). Im Schulnetz ohne Internet nutzt die Lehrkraft stattdessen den Spielserver aus dem Lehrkraft-Paket. Hinweise zum Datenschutz stehen im Handbuch des Pakets: Lernende tragen am besten nur Kürzel statt Klarnamen ein.
