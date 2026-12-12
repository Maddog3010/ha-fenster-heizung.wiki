# Modul 1 Fenster und Heizung

Pausiert Heizungsthermostate, solange ein Fenster offen ist.

## Funktionen
- Pro Raum ein Eintrag mit auswählbaren Fenstersensoren und Thermostaten
- Thermostat ausschalten oder auf Absenktemperatur stellen
- Verzögerung nach dem Öffnen und nach dem Schließen
- Sperrzeit (z. B. nachts) und Bedingung über die Außentemperatur
- Erinnerung per Benachrichtigung, wenn ein Fenster zu lange offen ist, mit Platzhaltern für Raum, Minuten und Fenster
- Optionaler eigener Heizungs-Sensor (z. B. climate, Schalter oder Sommer-Modus). Steht er auf „Heizung aus“, wird nicht geregelt.

## Wichtig
Geregelt werden nur Thermostate im Modus `heat` oder `auto`. Steht ein Thermostat auf `off`, bleibt nur die Fenstermeldung aktiv.

## Einstellungen
Raum, Fenstersensoren und Thermostate wählst du über Menüs. Elektroheizer lassen sich im Reiter **Geräte** der Modul-1-Einstellungen hinzufügen und wieder löschen.

## Entitäten
- Sensoren „Heizung pausiert“ für heute, Monat, Jahr und gesamt (Minuten). Als Attribut gibt es die geschätzte Gaseinsparung in m³ und kWh, optional berechnet aus Raumfläche, Heizlast und Außentemperatur.
- Betriebszustand: „Regelung aktiv“, „Heizung pausiert“, „Heizung aus“ oder „Regelung deaktiviert“
- Schalter „Fensterregelung aktiv“ pro Raum

Zurück zur [Startseite](Home).
