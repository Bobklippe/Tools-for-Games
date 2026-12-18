# Werkzeuge – Arbeitsregeln für Claude

Dieses Repo enthält Hilfswerkzeuge für die Spieleentwicklung des Nutzers (aktuell für **Iron Rift**: RTS „Rostfront“ und Tower Defense, Repo `Bobklippe/iron-rift`).
Werkzeuge sollen spielunabhängig bleiben, damit sie auch für spätere Spiele funktionieren.

## Regeln
- Sprache mit dem Nutzer: **Deutsch**. Er arbeitet meist am Smartphone: keine Schritte verlangen, die einen PC brauchen.
- Vorschläge des Nutzers erst prüfen: Ist etwas ungünstig oder widersprüchlich → vor dem Einbau innehalten, erklären, bessere Lösung zur Wahl stellen.
- Vor jedem Komprimieren und bei Meilensteinen `STAND.md` aktualisieren und pushen. Nichts darf verloren gehen.
- Diese Sitzung ändert **nicht** das Repo `iron-rift`. Die Spiele-Chats (RTS-Sitzung, TD-Sitzung) nutzen die Werkzeuge selbst.
- Keine persönlichen Daten des Nutzers in externe Anfragen.

## Auswahl-Betrachter (`auswahl/index.html`)
- Läuft als Claude-Artefakt: https://claude.ai/artifact/MrmRSLKwxPtdFYYXjmSw8a (Capabilities: assets, db mit Regeln fragen/antworten: lesen view, schreiben admin).
  Neu veröffentlichen immer mit derselben URL (ohne `capabilities`, die bleiben erhalten).
- Fragen: Collection `fragen`, Dokument {ord, titel, text, optionen:[{key,label, model:{file,role} | bild:'/_blob/<id>' | video:'/_blob/<id>'}]}.
  3D-Modelle als veröffentlichte Dateien `m_<tag>.json` (Format: Rolle → {body,top,L,h,hover,sc}; Export-Beispiele in `aufnahme/`).
- Antworten: `antworten/<frage-id>` = {wahl, notiz, zeit}. Nutzer tippt eine Option zweimal (Bestätigung) und kann eine Anweisung schreiben.
- Zeigt die erste unbeantwortete Frage zuerst; unten Liste aller Seiten.

## Aufnahme-Werkzeuge (`aufnahme/`)
- Playwright-Skripte aus dem RTS (Kopien zum Nachschlagen): Videoaufnahme von Gefechten (MP4 per ffmpeg), Export von Modelldaten für den Betrachter.
  `r.js` leitet das gesperrte three.js-CDN auf ein lokales npm-three um.

## Ideen für weitere Werkzeuge
- Vorher/Nachher-Schieberegler, Abstimmung mit Freunden, Balance-Diagramme aus Simulationen, Sprite-/Icon-Generator.
