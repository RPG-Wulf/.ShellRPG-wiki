# fraktion_npc.db und Stadtbewohner

[Entwicklungsstand v0.34.0](pangae-spielanleitung.md#gerüchte-häuser-und-aufträge) · `haus` zeigt die Türen auf dem aktuellen Feld. Angeworbene Fachkräfte ziehen in die Siedlung ein. Die Arbeitszeit steht beim Bewerber. Die drei Varianten haben verschiedene Schichten. In der Freizeit wechseln die Pläne. Selbst ein Streit in der Taverne kann den nächsten Arbeitstag beeinflussen.

[Waren und Rezepte](rezepte/README.md) · [Betriebe und Bedarf](rezepte/betriebe.md) · [Rituale und Befehle](rezepte/aktionen.md)

## Pangae · v0.34.0 im Entwicklungsstand

Die vier Reisenden des Stadtadels fliegen ausschließlich mit Gleitern. Auf der Karte unter **Luftwege und Inseln** kannst du ihre Ziele und die tatsächlich verfügbaren Gleiter nachsehen. [Reisebefehle und Baupläne](pangae-spielanleitung.md#luftwege-und-inseln)

Mit `stadt anwerben bauer` gewinnst du einen Bewohner für die Versorgung. Produktionsberufe arbeiten alle zwölf Welttakte. Unter `bewohner` erscheinen auch aufgestellte Maschinen mit ihrem jeweiligen Auftrag. [Fachkräfte](pangae-spielanleitung.md#vom-lager-zum-königreich) · [Automaten](pangae-spielanleitung.md#verschollene-reiche)

---

**Frühere Spielstände und Entwürfe**

Das Spiel enthält nun eine SQLite-Datenbank `fraktion_npc.db` mit Stadtbewohnern, Fraktion, Rasse, Rolle, Level, Gold, Inventar und Ausrüstung.

Befehle:
- `townfolk`
- `talk <name>`
