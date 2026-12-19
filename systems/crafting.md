# Crafting, Socketing, Enchanting, Seelenstein-Schmiede

[Entwicklungsstand v0.34.0](pangae-spielanleitung.md#vogelhandel-und-grube) · Spitzhacke, Schaufel und Wetterstollen gehören zum Bergwerk. `vogelhandel schacht` lässt einen Käfig mit gezähmtem Spatz liefern.

[Waren und Rezepte](rezepte/README.md) · [Betriebe und Bedarf](rezepte/betriebe.md) · [Rituale und Befehle](rezepte/aktionen.md)

Für **Eisenbergs Zwergenmet** brauchst du in Eisenberg eine Brauerei und den gesockelten Braubrief `urkunde-zwergenmet`. Wähle `brauerei sockeln zwergenmet`. Erst `brauen zwergenmet` verbraucht die Zutaten. Die Klosterbrauerei trägt den Namen ihrer Abtei und besitzt einen eigenen Sockel. [Siegel und Herkunft](pangae-spielanleitung.md#siegel-und-herkunft) · [Rezeptblätter lernen und verkaufen](pangae-spielanleitung.md#rezeptblätter)

## Pangae · v0.34.0 im Entwicklungsstand

Die Weberei fertigt die Ballonhülle, die Seilerei den Tragkorb und die Schmiede den Heizkorb. `kette fehlt linienballon` und `kette fehlt raubballon` zeigen auch alle Vorstufen. Nur Dryaden fertigen Laubflügel und Segelflugzeuge. [Reisebefehle und Baupläne](pangae-spielanleitung.md#luftwege-und-inseln)

Nutze `kette` für die vollständige Stückliste, `kette fehlt` für den Restbedarf und `verwendung` für Folgeschritte. `kette fehlt rucksack` plant auch Schnallen, Leder, Nieten und Riemen ein. [Vom Erz zur Ausrüstung](pangae-spielanleitung.md#vom-erz-zur-ausrüstung) · [Wein und Trester](pangae-spielanleitung.md#ernte-und-brauerei)

---

**Frühere Spielstände und Entwürfe**

## Crafting
Crafting verarbeitet Rohstoffe wie Holz, Eisenerz, Leder und Edelsteine in Waffen, Rüstungen, Accessoires und Munition.

Kuenftig sollen Fraktionen und Spezies auch eigene Craftinglinien tragen
duerfen. Redigierte Beispiele:
- Hainharz- und Wurzelarbeit fuer Natur-/Dryadenlinien
- Erz-, Druck- und Runenarbeit fuer zwergische Linien
- Sehnen-, Brut- und Parasitenmaterialien fuer Hive-nahe Monsterlinien
- Spezialressourcen wie `Infernit` fuer ausgepraegte Fraktionsrezepte

## Socketing
Edelsteine können in Waffen, Rüstungen oder Accessoires eingesetzt werden. Die Schadens- oder Wirkungsart richtet sich nach dem Stein.

Freigegeben:
- Rubin → Feuer
- Saphir → Blitz
- Diamant → Wasser/Eis
- Smaragd → Gift
- Calcedon → Seelenfalle / Seele
- Onyx → unheilig
- Bergkristall → heilig
- Zirkon → Erde
- Bernstein → Sturm/Statik
- Opal → Illusion/Blendung
- Obsidian → Feuer/Schatten

## Enchanting
Verzauberung verstärkt ausgerüstete Teile direkt und skaliert mit dem Verzauberungswert.

Kuenftig duerfen auch Fraktionen und Spezies eigene Enchanting-Traditionen
tragen, solange die komplette Resolvermatrix serverseitig privat bleibt.

## Seelenstein-Schmiede
Wenn `Seelenfalle` auf einem Ziel aktiv ist, lädt dessen Tod einen Seelenstein auf. Größe und spätere Wirkung richten sich nach Level und Rasse des Ziels.
