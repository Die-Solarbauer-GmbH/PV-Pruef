# Gerätekatalog für „PV Prüfprotokoll“

Diese `katalog.json` ist die Online-Datenbank der App. Sie enthält Wechselrichter, PV-Module, Speicher,
Wallboxen und Messgeräte. Die App lädt die Datei bei jedem Start, speichert sie für den Offline-Betrieb,
und Monteure wählen die Geräte nur noch per Auswahlliste. Datenblattwerte (z. B. Uoc, Isc, Leistung)
werden dabei automatisch in das Protokoll übernommen.

## Einrichtung (einmalig, kostenlos)
1. Kostenloses Konto auf https://github.com anlegen (z. B. Firmenkonto).
2. Neues Repository erstellen, z. B. `pv-katalog`, Sichtbarkeit **Public**.
   (Die App lädt die Datei ohne Anmeldung – sie darf daher keine vertraulichen Daten enthalten.)
3. Die Dateien dieses Ordners hochladen: `katalog.json`, `katalog.schema.json`, `README.md` und den Ordner `.github`.
4. In der App unter **Einstellungen → Gerätekatalog** diese URL eintragen
   (FIRMA und Repository-Namen anpassen) und „Speichern & jetzt aktualisieren“ tippen:

   `https://raw.githubusercontent.com/FIRMA/pv-katalog/main/katalog.json`

## Geräte pflegen
- Auf github.com die Datei `katalog.json` öffnen → Stift-Symbol (Bearbeiten) → Eintrag ergänzen → „Commit changes“.
- Bei jeder Änderung `version` um 1 erhöhen und `updated` anpassen.
- Nach dem Speichern prüft GitHub die Datei automatisch (Reiter „Actions“). Grüner Haken = in Ordnung.
- Die Apps übernehmen die Änderung beim nächsten Start (GitHub liefert Änderungen nach bis zu ca. 5 Minuten aus).
- Ist die Datei fehlerhaft, behält die App den letzten gültigen Stand – es geht nichts verloren.

## Aufbau
Jede Liste ist ein Array von Objekten. `manufacturer` + `model` ergeben die angezeigte Bezeichnung
(alternativ `label` oder `name`). Zahlen mit Punkt schreiben (`38.9`), nicht mit Komma.

| Liste | Bedeutung | Eigenschaften, die automatisch übernommen werden |
|---|---|---|
| `modules` | PV-Module | `powerWp`, `voc`, `isc`, `vmpp`, `impp`, `maxSystemVoltage`, `tempCoeffVoc` |
| `inverters` | Wechselrichter | `acPowerKw`, `maxDcVoltage`, `mppt`, `maxInputCurrent`, `phases` |
| `storage` | Batteriespeicher | `capacityKwh` |
| `wallboxes` | Ladeeinrichtungen | `powerKw`, `rcd` |
| `meters` | Messgeräte der Firma | `serial`, `calibrationUntil` (füllen Seriennr. und Kalibrierdatum im Protokollkopf) |

Eigene Listen (z. B. `"breakers": [...]`) und weitere Eigenschaften sind erlaubt. Im Vorlagen-Editor der App
kann jedem Feld „Automatisch füllen aus Katalog“ zugeordnet werden, und neue Auswahlfelder können jede Liste nutzen.

Beispiel Modul:
```json
{ "manufacturer": "Hersteller", "model": "Typ 430 W", "powerWp": 430, "voc": 38.9, "isc": 14.1, "vmpp": 32.4, "impp": 13.3 }
```

> Die mitgelieferten Einträge sind **Platzhalter** („Beispiel-…“). Bitte durch echte Geräte mit Werten aus den
> Datenblättern ersetzen.
