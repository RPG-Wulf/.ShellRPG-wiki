# Terminal-Guide

[Entwicklungsstand v0.34.0](../systems/pangae-spielanleitung.md#die-kurzen-wege-im-terminal) · `m` öffnet die Auswahl. Nutze `i` fürs Gepäck, `t` für die Stadt und `j` fürs Handwerk. `0` kehrt aus einer Auswahlliste zurück.

[Waren und Rezepte](../systems/rezepte/README.md) · [Betriebe und Bedarf](../systems/rezepte/betriebe.md) · [Rituale und Befehle](../systems/rezepte/aktionen.md)

## Pangae · v0.34.0 im Entwicklungsstand

`flugplatz` und `ballon` zeigen die Startorte. Für einen Segelflug probiere `gehe zu Eschenkrone` und nach der Ankunft `fliegen Reifgrat`. An einer Mole führt `insel reise 5` mit eigenem Schiff auf die fünfte Insel, `insel zurück` bringt dich heim. [Luftwege und Seeatlas](../systems/pangae-spielanleitung.md#luftwege-und-inseln)

Starte gesund mit `create mensch mage`. `werte` zeigt deine Figur, `berufe` die Startberufe. Suche eine freie Siedlung mit `werft` und `gehe zu Frostkai`. `kette fehlt holzkiste` berechnet die fehlenden Bauteile. [Befehle und vollständige Beispiele](../systems/pangae-spielanleitung.md)

---

**Frühere Spielstände und Entwürfe**

## Start

```bash
python -m shellrpg_client
```

## Live-Status

Der Terminal-Client pollt den Server live während laufender Aktionen wie `hunt`, `gather` und `explore`.
Terminal-Medien bleiben lokal; die WWW-/CDN-Assetkette ist davon getrennt.
Wenn der Server Matrix-/Peer-Diagnostik liefert, erscheint in der letzten
HUD-Zeile zusaetzlich ein kompakter `Mx:`-Hinweis fuer den aktuellen
Matrixzustand.

## Wichtige Befehle

- `hunt N`
- `hunt 1,2`
- `gather wood`
- `gather gems`
- `explore`
- `attack` / `guard` / `dodge`
- `cast soultrap`
- `read chronicle_graufurt`
- `book next`
- `lang en` / `lang de`

## Matrixdiagnose

- `matrix health` zeigt den kompakten Matrixzustand mit Severity- und
  Reason-Code-Rollups sowie Hotspots
- `matrix status` erweitert dieselbe Sicht um bevorzugten Stand und
  Peer-Liste
- `matrix conflicts` zeigt Character-Konflikte mit stabilen IDs,
  Feld-Merges und kurzen Deltas
- `matrix conflicts <filter>` filtert lokal z. B. nach Character,
  Severity, Reason-Code, Feldname, `conflict_id` oder `field_conflict_id`
- `matrix inspect <conflict_id|field_conflict_id|character>` zeigt einen
  Drilldown mit Preferred-, Fallback- und Gemerged-Preview, Gewinnerseite,
  Merge-Modus und priorisierten Delta-Gruenden
- `matrix peers` fokussiert nur die Peer-Diagnose

## Glossar

- `catalog` zeigt das redigierte Kampf- und Attributglossar aus
  `/api/social/catalog`
- `catalog combat` fokussiert Rollenfamilien, Magieschulen und
  Stealth-/Support-Archetypen
- `catalog attributes` fokussiert Primaerring, zweiten Attributring,
  Runtime-Bruecken und Legacy-Begriffe
- `social catalog` bleibt als servernaher Alias fuer denselben Vertrag
