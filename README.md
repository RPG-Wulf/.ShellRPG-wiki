# ShellRPG-wiki · v0.14.0

[Waren und Rezepte](systems/rezepte/README.md) · [Betriebe und Bedarf](systems/rezepte/betriebe.md) · [Rituale und Befehle](systems/rezepte/aktionen.md) · [Bünde und Dienste](systems/rezepte/buende.md)

Regen bringt Gras in die Wüste. Aus der Wiese kann Wald werden. `land bilanz` zeigt für jeden Wechsel die Gegenfläche. Prüfe vor dem Aufbruch `zustand` und `geruechte`. Im Terminal öffnet `m` das Menü.

Deutsch · [English](README.en.md) · [Inhaltsverzeichnis](index.md)

## Pangae · Spielanleitung für v0.36.0

[Bücher und Handschriften](systems/rezepte/buecher.md) · 28 Sprachen, umschaltbare Ausgaben und Wortpaare. Jedes menschliche Gesicht hat acht Ansichten, darunter Wellen und Locken.

Mit `sprache schlangenwesen` hörst du den Namen der Sssrathi in der eigenen Sprache. `reiche` zeigt die Karte deines Volkes. In `ort Khervad` und `ort Vardûr` findest du zwei getrennte Reiseziele. `sage vardur` erzählt, warum die Krone im Exil blieb.

Menschen starten mit 20 bis 30 Jahren. `techniken` erklärt die eigene Kampfklasse, `orden handel` führt zum Angebot der Jagdorden. `zustand` nennt Beschwerden und Ursachen. `gerichte alle` zeigt 25 Küchen.

[Sprachen und Ortsnamen](systems/rezepte/sprachen.md)


**Entwicklungsstand.** Die Versionsnummer des Wikis ist unabhängig von der Spielversion. Prüfe beim Einstieg, welchen Stand deine Spielwelt anbietet.

- [Figur erstellen, Herkunft wählen und die ersten 24 Stunden überstehen](systems/pangae-spielanleitung.md)
- [Gleiter, Ballons und 100 Inseln](systems/pangae-spielanleitung.md#luftwege-und-inseln)
- [Vom ersten Wohnhaus zum Königreich](systems/pangae-spielanleitung.md#vom-lager-zum-königreich)
- [Rüstung, Rucksack und beschlagene Holzkiste herstellen](systems/pangae-spielanleitung.md#vom-erz-zur-ausrüstung)
- [Volles Gepäck, Abholung und Siedlungslager](systems/pangae-spielanleitung.md#wenn-das-gepäck-voll-ist)
- [Früchte, Wein, Grappa und Rum](systems/pangae-spielanleitung.md#ernte-und-brauerei)
- [Freie Dörfer, Suchtrupps und Maschinen](systems/pangae-spielanleitung.md#verschollene-reiche)
- [Nekromantie, Dämonen und Rituale](systems/pangae-spielanleitung.md#die-anderwelt)
- [Tagesereignisse und Schwarmrat](systems/pangae.md)

## Pflegehinweis

Jede Änderung mit Folgen für Spieler umfasst im selben Arbeitsschritt die Spielanleitung und die betroffenen Wiki-Seiten. Beachte die [verbindliche Pflegeregel](meta/redaction-policy.md#sync-regel).

- Bei relevanten Content-, Contract-, Feature- oder Redaktionsaenderungen an
  diesem Endpunkt `README.md`, `README.en.md` und `VERSION` gemeinsam
  aktualisieren.

## Redigierte Kanonlinien ab rev88

- `Monster` ist eine eigene Fraktion; `Hive` wird darunter als parasitaere
  Monster-Subfraktion mit Ork- und Zwerg-Splittern gelesen
- `Wildtiere` bilden eine eigene NPC-Fraktion mit Beute-/Raubtier-Trennung
  und tile-gebundenem Wanderverhalten
- Fraktionen und Spezies duerfen eigene Klassen-, Rezept-, Enchanting- und
  Craftingtraditionen besitzen
- `Infernit`, Materialwaffenfamilien und sechs Ringslots gehoeren zur
  redigiert erklaerbaren Ausbauplanung
- der redigierte Kampf- und Attributglossarpfad fuehrt jetzt auch
  ShellRPG-Rollenfamilien, Magieschulen, Stealth-/Support-Archetypen und
  einen expliziten zweiten Attributring; `Arkana` darf dabei bewusst
  sowohl als Magieschule als auch als Attributbegriff auftreten, aber in
  getrennten Glossargruppen
- redigierte Fraktions-, Spezies- und Overlay-Begriffe folgen jetzt einer
  festeren kanonischen Katalogbasis statt losem Mischgebrauch
- Fraktionsueberblick und Bestiary fuehren jetzt den aktuellen
  registry-gebundenen Stand fuer Voelker, Titanen und Giganten mit
  redigierter Land-/Meer-Schichtung
- der redigierte Terminal-Guide dokumentiert jetzt auch den lokalen
  `matrix`-Befehlsbaum fuer Matrix-/Peer-Diagnostik im oeffentlichen
  Terminal-Client
- derselbe redigierte Terminal-Pfad beschreibt jetzt ausserdem den
  kompakten `Mx:`-HUD-Hinweis fuer laufende Matrix-Gesundheit im
  Terminal-Client
- derselbe redigierte Terminal-Pfad dokumentiert jetzt zusaetzlich
  filterbare `matrix conflicts`-Ausgaben und einen echten
  `matrix inspect`-Drilldown fuer Character-, Conflict- und Feld-IDs
- redigierte Karten- und Stadtansichten duerfen jetzt auch erste
  Zivilisations- und Gouvernancehinweise wie Leitkoerper, Entwicklungsstufe,
  Protektoratsstatus und Autonomie-Rueckgewinn zeigen, ohne interne Kriegs-
  oder Diagnoseheuristiken offenzulegen
- dieselben redigierten Stadtansichten duerfen diese Besatzungs- und
  Autonomielage jetzt auch als dynamisch fortgeschriebenen Serverzustand
  beschreiben, statt nur als statischen Marker
- derselbe redigierte Pfad darf Entwicklungsstufen jetzt auch als echte
  Stadtfeld-, Material- und Dialoggrenzen verwenden: Stadtansichten duerfen
  redigierte `Stadtfeldgrenzen` zeigen, und NPC-/WWW-Verbraucher duerfen
  stage-abhaengig kuerzere oder komplexere Interaktionspfade lesen
- redigierte Stadt- und NPC-Ansichten duerfen jetzt ausserdem explizite
  `Stadttraeger`, `Materialbasis` und `Ruestkammer` zeigen, wenn derselbe
  Vertrag sie aus der sicheren Serveransicht liefert
- `Neutrale Kommunen` duerfen damit redigiert als echte multiethnische
  Stadttraeger lesbar werden, ohne interne Governance- oder
  Rezeptheuristiken offenzulegen
- redigierte NPC-Ansichten duerfen jetzt ausserdem `Wirtschaftsprofil`,
  `Handelsfokus`, `Servicefokus`, `Werkfokus` und `Rollen-Craftables`
  zeigen, wenn dieselbe sichere Serveransicht Trader-/Mechanic-Berufe aus
  carrier- und materialgebundenen Runtime-Profilen ableitet
- dieselben redigierten NPC-Pfade duerfen jetzt ausserdem
  `Angebotsrotation` und `Handelsdynamik` beschreiben, solange diese nur den
  oeffentlichen Warenwechsel und sichtbaren Marktdruck pro Ware erklaeren
- dieselben redigierten Stadt- und NPC-Pfade duerfen jetzt ausserdem
  `Regionale Knappheit`, `Bauprofil` und `Spezialressourcen` beschreiben,
  solange dabei nur oeffentlich sichere Handelsknappheit,
  Bau-/Produktionsneigung und sichtbare Spezialwaren erklaert werden
- dieselben redigierten Stadt- und NPC-Pfade duerfen jetzt ausserdem
  `Regionale Ader` und `Splitterdruck` beschreiben, solange dabei nur
  oeffentlich sichere Spezialfunde, kontrollierte Splitterware und
  sichtbare Marktverfuegbarkeit erklaert werden
- dieselben redigierten Stadt- und NPC-Pfade duerfen jetzt ausserdem
  `Nachfrage`, `Lagerdruck` und `Karawanenfluss` beschreiben, solange
  dabei nur oeffentlich sichere Stadtlagerlage, sichtbarer Umschlag und
  redigierter Fernbedarf erklaert werden
- dieselben redigierten Stadtpfade duerfen jetzt ausserdem
  `Baustellenkapazitaet` und laufende `Baustellen` beschreiben, solange
  dabei nur oeffentlich sichere Bauauftraege und sichtbarer Tick-Fortschritt
  gezeigt werden
- `Haendlergilde` darf dabei redigiert als multiethnischer Stadt- und
  Handelskoerper erscheinen, wenn dieselbe sichere Serveransicht sie ueber
  Registry, Spawn und Governance bereits kanonisch fuehrt
- redigierte Markt- und NPC-Pfade duerfen jetzt ausserdem oeffentliche
  `Handelsstrom`- und `Karawanenumschlag`-Preisgruende beschreiben, solange
  dabei nur sichtbarer Marktdruck statt interner Simulationsheuristiken
  dokumentiert wird

## Redaktionsgrenze

Spiel- und redigiertes Designerwissen: ja
private Server-, Sicherheits- und Missbrauchsdetails: nein

[Zum vollständigen Inhaltsverzeichnis](index.md)
