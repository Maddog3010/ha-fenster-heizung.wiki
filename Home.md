# Strom & Wärme

**Strom & Wärme** ist eine Home-Assistant-Integration, die Energie, Heizung und Haus in einem eigenen Dashboard zusammenführt. Sie besteht aus einzelnen Modulen, die du nach Bedarf nutzt. Das Repository heißt `ha-fenster-heizung`.

## Installation

1. Im Marketplace die Repository-URL als benutzerdefiniertes Repository eintragen, Kategorie „Integration“.
2. Integration installieren und Home Assistant neu starten.
3. Unter **Einstellungen → Geräte & Dienste** die Integration „Strom & Wärme“ hinzufügen.
4. Das Dashboard erscheint in der Seitenleiste, für Handy und Desktop, hell oder dunkel.

## Module

| Modul | Thema |
|---|---|
| 0 | Haus & Grundriss (Beta) |
| 1 | Fenster & Heizung |
| 4 | Gerätestrom |
| 8 | Elektroauto & Wallbox |
| 10 | Garten & Bewässerung |
| 11 | Rauch- & Sicherheitsmelder |
| 17 | Müllabfuhr |
| 18 | Licht & Lampen |
| Mosaik | Beliebige Teile aus allen Modulen auf einer Seite (nur Kanal `next`) |

Jedes Modul hat eigene Einstellungen im Dashboard und lässt sich einzeln einrichten.

## Modul 1: Fenster & Heizung

- Pro Raum ein Eintrag mit auswählbaren Fenstersensoren und Thermostaten
- Thermostat ausschalten oder auf Absenktemperatur stellen
- Verzögerung nach dem Öffnen und nach dem Schließen
- Sperrzeit (z. B. nachts) und Bedingung über die Außentemperatur
- Erinnerung per Benachrichtigung, wenn ein Fenster zu lange offen ist
- Geregelt werden nur Thermostate im Modus `heat` oder `auto`
- Optionaler eigener Heizungs-Sensor (z. B. Sommer-Modus)

**Entitäten:**
- Sensoren „Heizung pausiert“ (heute, Monat, Jahr, gesamt) mit geschätzter Gaseinsparung
- Betriebszustand: „Regelung aktiv“, „Heizung pausiert“, „Heizung aus“, „Regelung deaktiviert“
- Schalter „Fensterregelung aktiv“ pro Raum

## Versionen und Kanäle

| Branch | Inhalt |
|---|---|
| `main` | stabile Versionen und Hotfixes (z. B. `2026.11.5`) |
| `beta` | nächste Version als Beta (z. B. `2026.12.1b17`) |
| `next` | frühe Entwicklung neuer Module |

Alle Änderungen stehen im `CHANGELOG.md` und in den GitHub-Releases.

## Sponsoren

Sponsoren erhalten zusätzliche Extras (Sponsor und Sponsor Max), z. B. Wohnklima-Zeugnis, Heizkosten je Raum und Wand-Tablet-Extras.

## Statistik

Optional und mit Zustimmung gibt es eine anonyme Versions- und Fehler-Statistik, die der Weiterentwicklung dient.

## Weihnachts-Theme

Vom 1.12. bis 27.12. ist automatisch ein weihnachtliches Theme mit Adventskalender aktiv.

## Hilfe

Fehler und Wünsche bitte als [Issue](https://github.com/Maddog3010/ha-fenster-heizung/issues) melden.

Entwickelt von [Maddog3010](https://github.com/Maddog3010).
