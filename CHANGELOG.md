# Changelog

## 1.4.1 – 2026-11-29

### Geändert
- Quellenangabe im Wortlaut, den GeoSphere Austria in den Nutzungsbedingungen vorschreibt: „Datenquelle: GeoSphere Austria - https://data.hub.geosphere.at“ (MET Norway entsprechend)
- Die ausführliche Darstellung zeigt „Angaben ohne Gewähr“. Filter `b83_wetter_disclaimer` zum Ändern oder Ausblenden
- MET Norway wird erst nach Ablauf von `Expires` erneut abgefragt, danach mit `If-Modified-Since`. Unveränderte Daten werden nicht neu geladen

## 1.4.0 – 2026-11-25

### Neu
- Mehrere Orte: Neben dem Hauptort lassen sich bis zu 4 weitere Orte eintragen. Einbindung mit `standort="kennung"` im Shortcode oder über die Auswahl im Elementor-Widget. Jeder Ort wird einzeln abgerufen, „Status“ zeigt jeden Ort getrennt. Der bisherige Ort bleibt der Hauptort, bestehende Shortcodes ändern sich nicht.
- Filter `b83_wetter_locations`. Die Action `b83_wetter_data_updated` übergibt zusätzlich die Kennung des Orts.
- Darstellung „Symbol“: großes Icon mit Temperatur, Wetterlage darunter. Shortcode `ansicht="symbol"`, Elementor-Widget und Backend-Vorschau. Einstellbar sind Farben, Schriftgrößen, Icon-Größe, Innenabstand, Ausrichtung, Wetterlage und Ortsname.

## 1.3.1 – 2026-11-13

### Behoben
- GeoSphere Austria wurde fast immer übersprungen und MET Norway verwendet: Das bisher abgefragte Modell `nwp-v1-1h-2500m` liefert seit 4.11.2026 keine neuen Läufe mehr. Das Plugin fragt jetzt das Nachfolgemodell `nwp-v2-1h-1km` ab (1 km statt 2,5 km Auflösung).

### Neu
- Liefert GeoSphere nur veraltete Modellläufe, nennt „Status“ das Datum des letzten Laufs, statt „zu wenige Daten“ zu melden

## 1.3.0 – 2026-11-13

### Neu
- Englische Übersetzung (en_US und en_GB): Wetterlagen, Wochentage, Beschriftungen und Quellenangabe erscheinen auf englischen Seiten auf Englisch
- Mehrsprachige Websites (WPML, Polylang): Das Widget erscheint in der Sprache der Seite – auch wenn es veraltete Werte aus dem Seiten-Cache nachlädt
- `wpml-config.xml`: Der Ortsname lässt sich in WPML → String-Übersetzung übersetzen
- Datumsformate je Sprache (z. B. „Friday, November 13“, „11/13“, „5:01 pm“)

## 1.2.1 – 2026-11-01

### Behoben
- b83-Übersicht: Plugin-Icons erschienen als defekte Bilder
- Icons von Pro-Versionen fehlten im b83-Menü (b83-Menü Version 3)

## 1.2.0 – 2026-11-01

### Neu
- b83-Menü (Version 2): Übersicht und Menüpunkte zeigen das Icon jedes b83-Plugins

## 1.1.0 – 2026-11-01

### Neu
- Eigenes Icon und Banner im b83-Stil: erscheinen in der Update-Liste und unter „Details ansehen“
- „Details ansehen“ zeigt jetzt eine Beschreibung des Plugins

## 1.0.0 – 2026-10-21

- Erste Version
- Wettervorhersage aus offenen Daten: GeoSphere Austria (Hauptquelle) und MET Norway
- Fallback auf die zweite Quelle bei Ausfall; Tage über die Reichweite von GeoSphere hinaus werden von MET Norway ergänzt
- Drei Darstellungen: klein (einzeilig, z. B. neben der Navigation), kompakt (Kopfzeile, Sidebar), ausführlich (Wetterseite)
- Vier Icon-Sets (farbig, Linie, Duoton, flach) als eigene Inline-SVGs
- Design im Backend: Text-, Neben-, Hintergrund-, Rahmen- und Akzentfarbe, Schrift- und Icon-Größen je Darstellung, Live-Vorschau hell/dunkel
- Shortcode `[b83_wetter]` mit kurzen Attributen (farbe, hintergrund, schrift …) und Elementor-Widget „b83 Wetter“
- Abruf nur über den Server per WP-Cron, keine Besucher-IPs an Dritte; veraltete Widgets aus dem Seiten-Cache laden aktuelle Werte über die eigene Website nach
- Quellenangabe laut CC BY 4.0, Status-Seite mit Kontrolltabelle, Ortssuche, Updates über GitHub-Releases
