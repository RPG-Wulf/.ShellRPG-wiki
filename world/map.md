# Die wandelbare Welt von Pangae

Jedes Kartenfeld umfasst 100 Teilfelder. Erkunde sie mit `flur`. Über `land bilanz` siehst du, wie Wald, Grasland und Wüste ihren Platz wechseln, während die Gesamtflächen gleich bleiben. [Gaias Gleichgewicht und Flurkarte](../systems/pangae-spielanleitung.md#gaias-gleichgewicht)

## Pangae · v0.34.0 im Entwicklungsstand

Zu jedem der vier Segelflugplätze gehören drei Flugziele. Auf den acht Ballonplätzen wählen Menschen eine sichere Linie, Goblins einen riskanten Raubzug. Die 100 Inseln erreichst du nur von der Küstenmole mit einem eigenen Schiff. [Reisebefehle und Baupläne](../systems/pangae-spielanleitung.md#luftwege-und-inseln)

`küsten` zeigt die drei Risse sowie die acht Häfen und ihre Waren. Von einem Hafen aus kannst du die Häfen der anderen drei Kontinente anfahren. Zum Beispiel bringt die Fahrt vom Frostkai zum Sonnenkai Rohrzucker zurück. [Alle Küsten und Befehle](../systems/pangae-spielanleitung.md#vier-kontinente-und-acht-häfen)

---

**Frühere Spielstände und Entwürfe**

Die Welt ist als große Chunk-Karte mit 4096×4096 Tiles angelegt. Die Public-Clients sehen nur einen Ausschnitt plus bekannten Wissensstand.

## Prinzip
- riesige Welt
- Chunking statt flacher Vollauflistung
- Mengenwahrscheinlichkeit für Biome, Ressourcen und Monster
- authored Spezialorte + systemische Außenräume

## Besonderer Ort
- schwarzer Kubus bei Route `cube`
