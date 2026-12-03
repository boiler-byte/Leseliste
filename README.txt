LESELISTE – INSTALLIERBARE PWA
==============================

Inhalt:
  index.html                Die Leseliste-App (Version 12, als PWA)
  manifest.webmanifest      Installationsinformationen
  sw.js                     Offline-Funktion
  boiler-room.json          Boiler-Room-Metadaten (Standard v2)
  icons/                    App-Icons

INSTALLATION
1. ZIP entpacken.
2. Den kompletten entpackten Ordner (mit allen Dateien) auf einem
   HTTPS-Webserver hochladen, z. B. GitHub Pages, Netlify oder
   deinen eigenen Webspace. Alternativ lokal über http://localhost
   starten (Beispiel: python -m http.server 8000 im App-Ordner).
3. Den Link im Browser aufrufen und die Seite einmal online laden.
4. Über Browser-Menü „App installieren“ bzw. „Zum Home-Bildschirm“
   die PWA installieren. Danach lässt sich die App offline öffnen.

WICHTIG ZU DEINEN DATEN
- Comic-Daten und Cover liegen weiterhin ausschließlich lokal in der
  IndexedDB des jeweiligen Browsers/der Website, nicht in der ZIP.
- Eine PWA unter HTTPS hat ggf. einen anderen Speicherbereich als die
  bisherige lokal geöffnete HTML-Datei oder eine andere Domain.
- Um alte Daten mitzunehmen: In der alten Leseliste über Menü → Export
  ein JSON-Backup erstellen; auf der gehosteten PWA Menü → Import nutzen.
- Regelmäßig über Menü → Export Sicherungen anlegen.
- Änderungen der Domain bzw. das Löschen von Website-Daten können
  den Zugriff auf lokal gespeicherte Comics verlieren lassen.

HINWEIS
Eine direkt per Doppelklick geöffnete index.html ist keine installierbare
PWA: Service Worker funktionieren nur über HTTPS oder localhost.

Die App benötigt keine externen Bibliotheken oder Netzwerkdienste.

NEU IN VERSION 7
- Sortiergriff halten und bewegen: Die echte Comic-Karte folgt der Maus bzw.
  dem Finger direkt. Eine Markierung zeigt die Einfügeposition an.
- Funktioniert mit Touch, Stift und Maus; der Griff kann weiterhin per
  Pfeiltasten für eine barriereärmere manuelle Sortierung genutzt werden.
- Automatisches Scrollen beim Ziehen in die Nähe des Bildschirmrands.
- Optionale Notiz (maximal 220 Zeichen), direkt im Bearbeiten-Dialog.
- Notizen erscheinen auf der Karte; in der Mini-Ansicht auf zwei Zeilen
  begrenzt, die vollständige Notiz bleibt im Bearbeiten-Dialog erhalten.
- Notizen werden in IndexedDB und JSON-Backups gespeichert. Bestehende
  Datenbanken und bisherige JSON-Backups bleiben kompatibel.
- Offline-Cache für Version 7 aktualisiert.

NEU IN VERSION 8
- Dritte Darstellungsoption unter Menü -> Ansicht: Micro-Ansicht.
- Auf Tablets im Hochformat (ab 680 px) genau fünf Karten nebeneinander.
- Cover bildet weiterhin den gesamten Kartenhintergrund.
- Einzeiliger Titel, kleine Metadaten, kompakte Seitenzahl und Story-Status.
- Notiz wird bei Platzmangel auf eine Zeile gekürzt, bleibt beim Bearbeiten vollständig.
- Auf Smartphones je nach Breite zwei bis drei Karten nebeneinander.
- Ansichtswahl bleibt in IndexedDB gespeichert, bisherige Einträge kompatibel.
- Offline-Cache für Version 8 aktualisiert.

NEU IN VERSION 9
- Im Bearbeiten-Dialog haben Volume, Part, Ausgabe, Jahr und Seite eigene
  Plus-/Minus-Schaltflächen. Je Klick verändert sich die Zahl um eins.
- Bei leeren Volume-/Part-/Ausgabe-/Seitenfeldern setzt + den Wert auf 1;
  das erste + beim leeren Jahr setzt das aktuelle Kalenderjahr.
- Bei Textangaben wie „Annual 1“ bleiben die Felder manuell editierbar;
  die Schritt-Schaltflächen sind dann deaktiviert.
- Zahlen werden nicht negativ; Jahre liegen weiterhin zwischen 1800 und 2200.
- Seiten mit „...“ behalten beim Schrittzählen ihren Story-Status.
- Beim Bearbeiten bestehender Einträge öffnet sich nicht automatisch die
  Bildschirmtastatur.
- IndexedDB-Schema und JSON-Backupformat bleiben unverändert.
- Offline-Cache für Version 9 aktualisiert.


NEU IN VERSION 10 – BOILER ROOM STANDARD V2
- Technische App-Version 10 führt die dokumentierte Projektversion 9 fort.
- Das Datum der Erstveröffentlichung ist nicht belegt (created: null).
- updated: 2026-12-02 ist das Datum dieses bereitgestellten Paketstands.
  Bei späterer Veröffentlichung den Wert auf das tatsächliche Datum setzen.
- Vollständig offline nutzbar, sobald alle App-Ressourcen verfügbar sind.
- Bestehende PWA-Identität, IndexedDB und Backupformat bleiben unverändert.
- Der Offline-Cache wurde auf Version 10 aktualisiert.
- In Boiler Room muss die App-Basis-URL auf den veröffentlichten Ordner
  zeigen; der iframe-Einstieg ist index.html (bzw. die Basis-URL).
- Der Workspace muss Skripte und IndexedDB erlauben; für Import/Export,
  Dialoge und Zwischenablage gelten die jeweiligen Browser-/iframe-Rechte.
  Eine andere Domain oder Speicherpartition kann einen separaten lokalen
  Datenbestand bedeuten. Bestehende Daten bei Bedarf per JSON übertragen.

NEU IN VERSION 11
- Antippen der Seitenzahl zählt nur bei offener Story hoch.
- Bei beendeter Story bleibt die Seitenzahl unverändert.
- Cover und Cover-Platzhalter öffnen den Bearbeiten-Dialog in allen Ansichten.
- Manuelle Seiteneingabe im Bearbeiten-Dialog bleibt unverändert.
- Offline-Cache für Version 11 aktualisiert.

NEU IN VERSION 12
- Optionales Feld „Verfügbare Ausgaben“ im Hinzufügen-/Bearbeiten-Dialog
  mit Plus-/Minus-Schaltflächen.
- Unbeschrifteter Fortschrittsbalken am unteren Kartenrand in Standard-,
  Mini- und Micro-Ansicht: aktuelle numerische Ausgabe / verfügbare Ausgaben.
- Der Balken erscheint nur, wenn beide Werte numerisch vorliegen und die
  Gesamtzahl positiv ist. Bei Überschreitung bleibt der Balken bei 100 %.
- Der Wert wird in IndexedDB und JSON-Sicherungen gespeichert. Alte Daten
  und Sicherungen bleiben kompatibel; das Datenbankschema bleibt unverändert.
- Offline-Cache für Version 12 aktualisiert.
