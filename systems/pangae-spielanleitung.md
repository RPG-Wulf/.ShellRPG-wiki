# Pangae spielen · v0.36.0

**Entwicklungsstand.** Diese Anleitung beschreibt v0.36.0. Prüfe die Versionsangabe deiner Spielwelt. Auf älteren Servern fehlen einige der folgenden Befehle. Die Befehle gelten auch in der englischen Oberfläche.

[Figur](#deine-figur) · [Infektion](#die-ersten-24-stunden) · [Gerüchte](#gerüchte-häuser-und-aufträge) · [Schutz](#körper-und-schutz) · [Terminal](#die-kurzen-wege-im-terminal) · [Landschaft](#gaias-gleichgewicht) · [Küsten](#vier-kontinente-und-acht-häfen) · [Luftwege und Inseln](#luftwege-und-inseln) · [Weiler](#vom-lager-zum-königreich) · [Werkstatt](#vom-erz-zur-ausrüstung) · [Siedlungslager](#wenn-das-gepäck-voll-ist) · [Schafzucht](#werkzeuge-und-tierzucht) · [Identitäten](#häute-und-identitäten) · [Wein](#ernte-und-brauerei) · [Forschung](#verschollene-reiche) · [Rituale](#die-anderwelt)

## Deine Figur

Wähle Volk, Herkunft und Gesicht. Probiere danach die für dieses Gesicht gezeichneten Frisuren. Alle 120 menschlichen Gesichter sind 20 bis 30 Jahre alt. Jedes besitzt acht vollständige Ansichten. **Wellig** und **Lockig** sind wie Zopf, Kamm, kurzer, langer und gebundener Schnitt jeweils eigene Porträts desselben Gesichts. Mit `frisur wellig` und `frisur lockig` wechselst du später im Spiel. Orks, Blutorks und Katzenwesen haben ebenfalls je einen eigenen Irokesen. Ältere Menschen triffst du im Handel. Mit `herkunft` liest du die Geschichte deiner Heimat nach. Andere Gesichter haben eigene Varianten oder ihre natürliche Kontur. Eine Glatze steht nicht zur Wahl. Bei färbbarem Haar gibt es Schwarz, Dunkelbraun, Blond, Kupferrot und Grau. Bart und Haupthaar bekommen denselben Farbton. Später geht zum Beispiel `haarfarbe copper`. Fell, Hörner und Schuppen behalten ihre Form.

Wähle Kampfklasse, Startberuf und bei Bedarf einen Bund. 25 Völker stehen zur Wahl. Antiker und Hautwechsler bleiben Figuren der Spielwelt. `fraktionen alle` listet die Bünde auf. Mit `fraktionen wolfsmeisterei` liest du die Geschichte eines Bundes. `fraktion dienst` kostet je nach Auftrag zwei Nahrung, Holz oder Stein. Frühestens 144 Welttakte später kannst du wieder dienen. Dein Ruf beim Bund steigt, ein benannter Gegenbund reagiert ablehnend. Ein Saatdienst verbessert den Boden um sechs Punkte, ein Kahlschlag schwächt ihn ebenso stark. Im Umland wird darüber gesprochen.

| Heimat | Porträtreihe | An der Küste |
| --- | --- | --- |
| Isenmark | Eidfjorde | Drei Schläge unter dem Eis verhindern eine Erbteilung am Frostkai. |
| Dornwold | Thalven | Bei Ebbe führt der alte Gerichtsweg zur versunkenen Stadt Unterweid. |
| Sonnenried | Sahrava | Die Gärten von Sahrava wandern mit den Familien vor dem Salz ins Inland. |
| Ardenor | Lianshu, Karschan oder Qasira | Zwischen Flussgärten, Gebirgspass und Karawanenwegen liegen zwei große Umschlagplätze. |

Die sechs menschlichen Reihen haben eigene Gesichter und Farbpaletten. Für Orks gibt es Grün- und Blautöne, für Blutorks Rottöne, für Dunkelelfen und dämonische Wirte Mitternachtsblau. Ein spielbarer Dämon erwacht an einem freien Beschwörungsort unter Tage. Ein im Ritual gerufener Dämon hat als eigenständige Figur einen Wirt. Für die spätere Vampyrgestalt wählst du einen fahlblauen Ton.

Jedes **+** gibt genau einen der 18 Startpunkte an den gewählten Wert. Vor dem Speichern nimmt **−** ihn zurück. Du kannst bis zu drei Punkte je Wert verteilen und den Rest aufsparen. Jede neue Stufe bringt fünf Punkte. Vorübergehende Wirkungen verbrauchen keine Punkte.

### Den ersten Ertrag verdienen

| Startberuf | Arbeit | Zusatzertrag |
| --- | --- | --- |
| Holzfäller | `sammeln wood` | 1 Holz |
| Bergarbeiter | `abbau stone` | 2 Stein |
| Schmied | `abbau iron` | 2 Eisen |
| Bauer | `sammeln food` | 2 Nahrung |
| Alchemist | `sammeln herb` | 2 Kräuter |

`berufe` zeigt die Auswahl. Mit `beruf bauer` wechselst du den Beruf. Die Kampfklasse bleibt erhalten. Bildhauer, Wachszieher und andere Spezialisten kannst du später im Weiler beschäftigen. Für ein Rezept zählen seine Zutaten, Werkzeuge, der Betriebsort und gegebenenfalls das erlernte Wissen.

## Sprachen und Reiche

Eine Händlerin zeigt dir auf der Karte Kerven. Ihr Großvater nennt die Stadt **Die Hallen der Heimkehr**. An ihrem Tor steht **Khervad**. Mit `ort Khervad` siehst du die drei Namen, die Schrift der Urvân und die Lage im Berg **Gorath**. `gehe zu Kerven` und `gehe zu Die Hallen der Heimkehr` führen an dasselbe Tor. Auch die Angabe der Ebene ist bei Doppelorten möglich.

**Vardûr** ist das Reich, das sieben Familien während der Verbannung gründeten. Der Rat tagt bis heute am Ort der ersten Wahl. `ort Vardûr` und `gehe zu Tiefenkrone` zeigen dir den anderen Sitz. `sage vardur` erzählt, was nach der Heimkehr geschah. `sage silber` führt zu Savas Entdeckung. `sage veyr` erzählt, weshalb ein Turm schwieg.

- Unter `y` im Terminal oder **Aktionen** im Browser findest du Sprache und Schrift. `sprachen` listet die 27 Völker und die gemeinsame Sprache von Fünfklang auf. `reiche` zeigt die 28 Reiche aus deiner Sicht. Mit `reiche elf` wechselst du für die Abfrage die Sprache. Alle 784 Reichsnamen bezeichnen Reiseziele auf dem großen Atlas. 838 NPC-Orte tragen jeweils Eigenname, Reisename und Chroniknamen.
- `sprache schlangenwesen`, `alphabet zwerg` und `lexikon elf` zeigen Satzbau, Schriftzeichen und Wörter. `schrift zwerg Khervad` schreibt einen Namen. Die Umschrift steht darüber. Die Handschriften werden im Terminal mit Punktzeichen dargestellt.
- `sprich zwerg heute ich suche Wasser` bildet einen Satz. Probiere auch `sprich elf wir bringen nicht Brot`. Ein Verb und ein Hauptwort genügen. `wir`, `heute`, `nicht` und `mehrere` ändern Person, Satzfolge, Verneinung oder Zahl. Das Wörterbuch ist auf diese Reisesätze beschränkt.
- Die **Sssrathi** haben sich selbst so genannt. Das Zischen setzt jedes Wort ein, auch einen fremden Reichsnamen. Für `Sss` gibt es ein eigenes Zeichen. `stimme Sssrathi Ich suche Wasser` gibt die Gemeinsprache als „Sssich Sssuche Ssswasser“ wieder. Die Antwortoptionen bleiben in der gewohnten Schreibweise.

## Bücher in den Sprachen der Völker

Edda wird nach einer Glocke gefragt, die jemand in ein Tuch gewickelt hat. Auf der Tafel ihrer Familie in Khervad steht **throk**. Im deutschen Text liest du **Glocke**. Schlägst du ein anderes Buch der Urvân auf, findest du dasselbe Wort wieder. Probiere `lexikon zwerg Glocke` und `buch b0000 1`.

Die 6.500 Bände sind nach der Sprache der überlieferten Aussage oder Erzählung geordnet. Das gilt auch für die 1.500 Bände, die du im Gepäck tragen kannst. Die 28 Überlieferungen schließen die Antiker, die Hautwechsler und Fünfklang ein. Ein fremdes Buch kannst du sofort lesen.

Im **Kompendium** unter **Bücher** wählst du die Ursprungssprache. Suche nach Titel, Umschrift, Person oder Kennung. Im offenen Buch liegen Schrift und Deutsch nebeneinander. Wähle ein Wort, um seine Bedeutung an dieser Stelle zu sehen. Klappe den Herkunftsvermerk auf, um zu erfahren, wer das Blatt aufbewahrt hat. Unter **Ausgabe** liest du dieselbe Seite in einer anderen Sprache. Die Kennung bleibt gleich.

Im Terminal öffnet `y` die **Chroniken**. Wähle **Bibliothek** und dann die gewünschte Sprache. Die kurzen Eingaben funktionieren auch im Browser.

| Eingabe | Wirkung |
| --- | --- |
| `buecher meine` | Texte aus der eigenen Sprachgemeinschaft |
| `buecher Sssrathi` | Die 90 Überlieferungen der Sssrathi, zehn Treffer in der Kurzansicht |
| `buch b5004 1` | Die erste Seite aus Nives’ Bericht mit deutscher Lesefassung |
| `buch b5004 1 schrift` | Die Schrift Sssira Sssali mit dem eigenen Zeichen für den Anlaut Sss |
| `buch b5004 2 woerter` | Wortpaare der zweiten Seite |
| `buch b5004 2 meine` | Übertragung in die Sprache deiner Figur |
| `buch b5004 2 elf` | Übertragung ins Aelir |
| `buch b5004 1 quelle` | Eintrag über die Haut der Zeugin in Sssarath |
| `buch b0469 4 deutsch` | Lesbare Ritualseite mit unveränderter lateinischer Formel |

Die literarischen Fassungen benutzen einen festen Wortschatz für die vorhandenen Geschichten. Die deutsche Fassung gibt die Bedeutung des gesamten Satzes wieder. Die einzelnen Wortpaare helfen beim Entziffern. Herkunft, Suche und Wortliste geben kein Ritual frei. Das Öffnen der Ritualseite mit deiner Figur lehrt den Ruf einmal. Du kannst dieselbe Seite danach beliebig oft umschalten. Eine Abschrift im Skriptorium behält ihre Ursprungssprache.

Mit `buch kopieren b5004` bindest du im Skriptorium eine Abschrift aus Papier oder Pergament, Tinte und Einband. Schreibfeder und Tintenfass bleiben bei dir. Stelle im Schuppen ein Bücherregal auf. Mit `regal einlagern b5004` wandert der Band aus dem Gepäck ins Regal. `regal liste` nennt Titel und Sprache, `regal entnehmen b5004` holt das Buch zurück. Hänge für ein weiteres Regal seine Nummer an. Pro Regal passen 160 Bücher hinein. Ist im Gepäck kein Platz, bleibt der Band im Regal.

## Kampf und Jagdorden

`techniken` nennt den Befehl, die Kosten und die Wirkung. Im Terminal öffnet `c` den Kampf. Ein misslungener Versuch kostet seinen Einsatz. Warte die angezeigten Zwischenzüge ab. Mit `abwehr` kannst du dich auch ohne Munition schützen.

| Klasse | Besonderheit |
| --- | --- |
| Ritter | Nur Menschen. Bollwerk profitiert vom Schild, Lanzenstoß von gegnerischer Deckung. |
| Paladin | Nur Menschen. Lichturteil trifft Unheilige härter. Handauflegen gibt bis zu zwölf LP zurück. |
| Illusionist | Nur Menschen. `zaubern spiegelbild` kann die nächste Antwort abfangen. Lockruf schwächt zwei Angriffe. Scheinlücke erleichtert den nächsten Angriff und Nebelpfad die Flucht. Ein W20 prüft die Täuschung mit 15–75 % Chance. Misstrauen, Erfahrung und die Art des Gegners beeinflussen sie. |
| Beschwörer | Nur Menschen. Ein Glutfalke versucht zwei Angriffe mit je 60 % Chance. Ein Felsgeist schützt zwei Züge. Nur ein Geist zur Zeit. |
| Bogenschütze | Alle spielbaren Völker. Sehnenzug erhöht Kraft und Genauigkeit. Streifschuss schwächt bei einem Treffer den Gegenschlag. Elfen und Dryaden erhalten mit Pfeilen +2 Schaden. |
| Armbrustschütze | Nur Menschen spezialisieren sich. Panzerfuge umgeht bis zu fünf Rüstungspunkte. Nach einem Schuss brauchst du einen Zwischenzug. Nutze Abwehr oder Spannhebel. |
| Berserker | Nur Orks. Blutsturm erhöht auch die Kraft der gegnerischen Antwort. |

`ausruesten silber-pfeil` lädt einen Bogen, `ausruesten silber-bolzen` eine Armbrust. Jeder Schuss verbraucht ein passendes Geschoss, auch bei einem Fehlschuss. Silber stärkt den jeweiligen Waffenteil gegen Werwölfe um 50 % und gegen Untote einschließlich Vampyren um 25 %. `kette silberwacht` zeigt die zwergische Mechanik. Die Sperrklinke am Schmuckplatz mindert unheilige Angriffe. Diese Technik bleibt bei den Urvân.

| Variante für Pfeile und Bolzen | Wirkung |
| --- | --- |
| `breit-pfeil` | +3 bei Rüstung 0–2 |
| `dorn-bolzen` | Ab Rüstung 3 sinkt die Schwierigkeit um 3 |
| `gift-pfeil` | Schattenharz kostet Lebende zwei Runden je 2 LP. Gleiche Wirkung stapelt sich nicht. |
| `magischer-bolzen` | +4 gegen Vampyre und Werwölfe |
| `geweihter-pfeil` | +5 gegen Vampyre und Dämonen |

Die Vampyrjäger und die Wolfsmeisterei stellen die geweihten Stücke her. `werk kirche priester` versorgt ein menschliches Hauptquartier mit Weihwasser. In einer errichteten Abtei, einem Kloster oder einer Kathedrale funktionieren `werk abtei`, `werk kloster` und `werk kathedrale`. `kette geweihter-harnisch` zeigt Futter, Gurte, Riemen und Platten. Die beiden Orden verkaufen auch das geweihte Schwert und Geschosse. Besuche den Markt in einer bewohnten Siedlung oder in Tiefenkrone. `orden handel` zeigt die Preise. `orden kaufen geweihter-bolzen wolfsmeisterei` kauft drei Stück. Je Orden, Markt und Ware sind drei Lose in 24 Welttakten erhältlich.

## Landesküchen und Krankheiten

`gerichte alle` zeigt 25 Küchen, `gerichte zwerg` den Gerstenkessel. Prüfe `kette fehlt gericht-zwerg`. Mit einer Küche und der eigenen Tradition oder drei Ruf kochst du mit `kochen gericht-zwerg`. `essen gericht-zwerg` stillt Hunger und gibt bei Bedarf LP und Ausdauer. `pflanzenwissen` erklärt die Ausschlüsse. Die erfundene Nachtglut vertragen nur Dämonen. Für andere Figuren hält eine Warnung den Verzehr an. `essen gericht-daemon trotzdem` vergiftet die Figur. `schutz gift` benötigt die Gegentinktur.

`zustand` zeigt Ursache, Restdauer und betroffene Probe. Beschwerden beginnen drei persönliche Takte nach einer Ansteckung. Der Abzug beträgt zwei Punkte bei der passenden Probe. `medizin` verbraucht einen Lindertrank und halbiert den Abzug für zwölf Takte. Mehrere Dosen addieren sich nicht. Akute Beschwerden klingen ab. `rasten` verkürzt ihre Dauer. Ein unpassendes Heilmittel bleibt im Gepäck.

| Erkrankung | Auslöser | Betroffene Probe und Hilfe |
| --- | --- | --- |
| Halsinfekt | Husten am gemeinsamen Tisch einer Dorftaverne | Redegewandheit, 15 Takte |
| Wundinfekt | Mit offener Wunde beim Abbau gearbeitet | Stärke, 18 Takte |
| Glashusten | Wiederholter Abbau unter Tage ohne Grubentuch | Ausdauer, chronisch bis `heilen glasbalsam` |
| Schilffieber | Wiederholt Reusen ohne Mückenschleier geleert | Geschicklichkeit, chronisch bis `heilen schilfsud` |

Vor Glashusten und Schilffieber warnen zwei Begegnungen. Trage den Schutz im Gepäck oder raste vor dem nächsten Versuch. Beide Heilmittel sowie Lindertrank und Tau der Namenlosen findest du auch bei den Jagdorden.

**Veyrs letzter Eid** ist die Klinge des Risswirts. Dringt ihr Gift beim Treffer durch, bindet die **Bleischuld von Nhal** 30 Ausdauer. Auch nach dem Rasten bleibt die Grenze bei 70. Weitere Treffer erhöhen die Schuld nicht. `kette namenstau` führt zu Mondfarn, Quarz, Honig und Wasser. `heilen namenstau` löst den chronischen Fluch. Danach kannst du dich wieder bis 100 erholen.

## Die ersten 24 Stunden

Bei der Erschaffung kannst du **Vampyr** oder **Werwolf** als Infektion wählen, etwa mit `create mensch mage vampyr`. Du erwachst nach dem Angriff einen Wegschritt von einer zufällig gewählten menschlichen Siedlung entfernt. Die Wahl des Volkes Lycaner schließt den Werwolfsbiss ein. Dämonen starten im Aschekreis ohne Infektion. Alle übrigen Figuren beginnen ohne ausdrückliche Wahl gesund.

1. Prüfe mit `infektion` die Symptome und den Zeitpunkt der ersten Verwandlung. Die drei Phasen dauern jeweils acht echte Stunden.
2. Sammle mit `sammeln herb` Kräuter. `behandeln` kostet ein Kraut und lindert die Beschwerden einmal je Phase. Unbehandelt leidet beim Vampyr die Ausdauer, beim Werwolf die Geschicklichkeit. Jede versorgte Phase mindert den späteren Drang.
3. Nach 24 Stunden verwandelt sich die Figur automatisch. Die Zeit läuft auch bei abgemeldetem Konto weiter. Nach einer Pause siehst du die Änderung beim ersten Zugriff. Die Behandlung verschiebt den Termin nicht.
4. Danach wächst der Drang alle vier echten Stunden bis zur höchsten Stufe. Bei starkem Blutdurst leidet die Weisheit, bei starkem Jagdtrieb die Verteidigung.

| Gestalt | Umgebung und Folge | Was hilft |
| --- | --- | --- |
| Vampyr | Morgens und tagsüber an der Oberfläche −2 Ausdauer. Sonst +2 Heimlichkeit und +1 Geschicklichkeit. | `schattenbruehe` verbraucht eine Nahrung und ein Kraut. `blutjagd` kostet an der Oberfläche acht Ausdauer. |
| Werwolf | +2 Stärke und −1 Redegewandheit. Bei Vollmond +3 und −2. | `baendigen` verbraucht zwei Nahrung. Plane Proviant vor der nächsten Verhandlung ein. |

**Drei Uhren im Spiel.** Die Infektion folgt den tatsächlich vergangenen Stunden. Bürger und Suchtrupps arbeiten in Welttakten. Die Wirkungsdauer von Wein, Früchten und Aschepakt zählt die eigenen Takte der Figur. Für Läden und Rituale gilt Berliner Ortszeit.

## Gerüchte Häuser und Aufträge

Bei der Wolfsmeisterei und den Silbermähnen geht es um Werwölfe, bei Vampyrjägern und Bluthof um Vampyre. `orden` nennt Rang und Gegenpartei. Suche mit `orden spur` vor den Toren eine Fährte. Am selben Ort bleiben zwölf Welttakte für `orden schutz` mit einem Kraut und einer Nahrung. So gewinnst du auf beiden Seiten Ansehen. Angehörige der Jägerorden können ab Stufe vier stattdessen `orden jagd` wählen.

`geruechte` merkt sich, was du hier hörst. Am Ursprung kannst du mit `geruechte pruefen 1` die erste Meldung prüfen. Reise weiter und nutze `geruechte erzaehlen 1`. Verwende jeweils die angezeigte Nummer. Eine Nachricht bleibt 120 Welttakte im Umlauf. Augenzeugen können an deinem Ruf etwas ändern. Das spürst du beim Einkauf. Rituale hinterlassen auch ohne Zeugen Spuren, die in der Nähe die Begegnungen beeinflussen. Die Spur verblasst mit der Zeit.

`haus` zeigt die Türen auf deinem Feld. Nutze die angezeigte Kennung für `haus besuchen ID` oder `haus zweikampf ID`. Der Besitzer trägt einen Schlüssel, seine Ausrüstung bestimmt die Stärke im Übungskampf. Je nach Tageszeit ist er unterwegs. Nach einem Streit in der Taverne kann ihn die Wache bei regulärer Tagschicht bis zehn Uhr am nächsten Morgen festhalten. Bei `haus einbrechen ID` riskierst du eine Anzeige. Nach Erfolg kannst du mit `haus stehlen ID Ware` ein Stück aus dem Vorrat nehmen. Dann verlässt du das Haus.

`quest tafel` zeigt die Aufträge. Ein Ortsauftrag braucht mindestens drei Stunden, eine Spurensuche zwölf, eine Fernreise drei Tage, eine Expedition eine Woche, ein Feldzug zwei und eine Sage drei Wochen. Die Zeit läuft auch abgemeldet. Erst ein erreichtes Ziel startet die Frist für das nächste. Prüfe mit `quest ID`, wann du die nächste Aufgabe erfüllen kannst. Andere Arbeiten und Reisen bleiben möglich. Am Ende holst du mit `quest abholen ID` deinen Lohn.

## Körper und Schutz

`zustand` zeigt Hunger, Müdigkeit, Gift und Flüche. Ab 60 Hunger sinkt die Stärke, ab 60 Müdigkeit leidet das Geschick. `mahlzeit` kostet einen Vorrat und stillt 35 Hunger. Gerichte und kleine Happen sättigen unterschiedlich. `rasten` senkt Müdigkeit. `schutz gift` verbraucht eine Gegentinktur. Ein angelegter Heilsbringer verkürzt die Giftwirkung und hilft beim Rasten. Der Glücksbringer erleichtert Angriffe.

* `schutz knoblauch` verbraucht einen Knoblauchkranz und schwächt sechs Vampyrtreffer. Die Frist der Infektion läuft weiter. Gegen Mondreißer helfen eine Silberwaffe, ein Jagdbogen mit Silberpfeilen oder eine Bannfalle.
* Für den erfundenen Ahnenabend brauchst du ein Ahnenband, ein Wasser und eine Nahrung. Besuche Friedhof, Kirche oder Abtei. `voodoo gabe` löst den Fluch Bleizunge. `voodoo schutz` ruft einen Schutzgeist.
* `falle jagd` stellt die Kastenfalle in Wald oder Gras auf. `falle fisch` setzt eine Reuse am Wasser. `falle bann` bindet einen Mondreißer. Mit `falle` prüfst du den Ort und die Restzeit. Kehre für `falle holen` oder `falle abbauen` dorthin zurück.

## Gaias Gleichgewicht

Alle 144 Welttakte sucht Gaia eine freie Düne. Gras fasst Wurzeln und ein bisheriges Grasland wird zur Wüste. Bleibt die neue Wiese frei und gesund, wird sie im nächsten Zyklus zu Wald. Ein anderer Wald weicht dafür einer Wiese. Jede der drei Landschaften behält bei jedem Tausch ihre Fläche. Die Bodenart am Ort kann sich trotzdem mehrfach ändern, auch wenn niemand eingreift.

Mit `land bilanz` siehst du die wandelbaren Flächen, beide Koordinaten und den Anlass der letzten Wechsel. Die Vorschau nennt den nächsten Naturzyklus und zeigt nach der Regenzeit, wo sich Wald bilden könnte. Im Terminal öffnet `z` die Bodenpflege und die Bilanz. `gaia` beschreibt zusätzlich die Schäden am Boden. Siedlungen, bewirtschaftete Außenposten, Bergzüge, Wasserflächen und besondere Wälder bleiben geschützt. Ohne geeignete Gegenfläche entfällt der Tausch. Ein stark geschädigter Standort braucht zuerst Erholung. Freier Boden mit negativer Vitalität erholt sich alle 144 Welttakte um sechs Punkte bis auf null. In dieser Zeit dürfen dort weder ein Lager noch ein laufendes Vorhaben stehen.

* Erkunde mit `land` die Lage. Für `land begruenen` brauchst du in der Wüste zwei Nahrung und ein Brunnenwasser. Auf Grasland kostet `land pflanzen` zwei Nahrung. Nach jeweils 24 Welttakten wird getauscht, sofern die Gegenfläche frei ist. Auch nach einer Begrünung kann ohne weiteres Zutun Wald entstehen. `land` zeigt das früheste Ende der 144 Takte Jungwuchs an. Die Pflanzung auf Gras beschleunigt das Wachstum.
* Für `holzfaellerlager bauen` brauchst du im Wald drei Holz und zwei Stein. Du erhältst beim Holzsammeln dort zwei Holz zusätzlich. `holzfaellerlager roden` bringt dem Besitzer acht Holz. Die Stümpfe zählen bereits zur Grasfläche und verschwinden nach 48 Welttakten.
* Holzeinschlag senkt die Vitalität. Stark geschädigter Wald kann zu Grasland werden. Ab −30 Vitalität droht Grasland die Verödung. Bodenpflege mit `reinigen` kann den Wandel beschleunigen oder vor dem Umschlag aufhalten. Die Karte im Terminal, Gaias Ortsangabe, Sandabbau, Pflanzen, Wildtiere und Geländeziele von Aufträgen richten sich nach dem veränderten Boden. Wege und Tore bleiben an ihrem Ort.

### Die Flur erkunden

`flur` zeigt deinen Standort als @. Weltfeld und Flur haben getrennte Koordinaten. So liegt die Flur 540,250 in der Mitte des Weltfeldes 54,25. Für die Anreise zählt das Weltfeld. Gehe mit `flur n`, `flur o`, `flur s` oder `flur w`. Das große Kartenraster bleibt für Fernreisen erhalten. Jedes Feld enthält 100 Teilfelder. Im großen Atlas sind das 3 360 × 2 160 Positionen pro Ebene einschließlich Wasser und Fels. Am Rand einer Flur beginnt ein normaler Reiseabschnitt. Versperrte Wege bleiben gesperrt.

`flur sammeln` kostet vier Ausdauer. H bedeutet Holz, S Stein, E Eisen, D Sand, K Kräuter, F Fasern und N Nahrung. Nimm für Holz die Holzfälleraxt mit, für Stein und Eisen eine Spitzhacke und für Sand eine Schaufel. Ein Punkt in halber Höhe markiert eine abgeerntete Stelle. Sie erholt sich für alle gemeinsam in 144 Welttakten.

## Vier Kontinente und acht Häfen

`küsten` zeigt drei wachsende Risse und die Handelsziele. Alle vier Landmassen sind noch zu Fuß verbunden. Die Messwerte ändern sich in der Spielzeit. Bestehende Wege und Siedlungen bleiben begehbar.

| Kontinent | Hafen und Export | Hafen und Export |
| --- | --- | --- |
| Isenmark | Frostkai · Schiffsnieten | Walfängerbucht · Kardierte Wolle |
| Dornwold | Dornhafen · Holzteer | Salzmarsch · Hanf- und Flachstau |
| Ardenor | Schilfwerder · Glas | Westkliff · Kammgarn |
| Sonnenried | Sonnenkai · Rohrzucker | Seidenbucht · Bambus |

Reise mit `gehe zu Frostkai` zur Mole. `werft` zeigt verfügbare Schiffe. Baue eines mit `werft bau <Schiff-ID>`. Halte Schiffsnieten und eine Nahrung bereit und schicke das Schiff mit `werft handel <Schiff-ID> Sonnenkai` los. Nach der Rückkehr erhältst du mit `werft ertrag` das Schiff und Rohrzucker. Für Fangfahrten gibt es `werft ausfahrt <Schiff-ID>`. Unterwegs bleibt das Schiff bei der Mannschaft.

### Auf dem Handelsweg

`karren wood 2` schickt zwei Holz mit Karren und Reiseproviant zu einem erreichbaren Käufer. Auf dem großen Atlas prüfen Händler Bestände, Preis und Geldbeutel. Der Wagen fährt pro Welttakt höchstens ein begehbares Feld. Der Fuhrmann kann beim Aufbruch eine Meldung mitnehmen, die am Ziel unbekannt ist. Erst bei der Ankunft erzählt er sie weiter, sofern sie dort noch neu ist. Datum, Quelle und Wahrheitsstatus bleiben gleich. Nach der Heimfahrt findest du dieselbe Tür und denselben Bewohner wieder. Erst die Ankunft entscheidet den Verkauf. Dein Karren kommt mit Erlös und Restware zurück.

Am Hafen nutzt du einen Kutter mit `werft fischen ID`. Für einen Frachter wählst du mit `werft fracht ID Hafen Menge` einen Handelshafen und eine bis acht Ladungen. Die Mole hat begrenzten Warenumschlag. Prüfe die Fahrt mit `werft` und hole mit `werft ertrag` die Rückladung ab.

## Luftwege und Inseln

Öffne unter der Karte **Luftwege und Inseln**. Dort siehst du die erreichbaren Plätze, die Gleiter in den Hangars und den Seeatlas. Wähle **Zum Platz gehen** oder gib zum Beispiel `gehe zu Eschenkrone` ein. Warte die Ankunft ab. Beende laufende Aufgaben und Automatik und steige vor dem Einsteigen mit `absitzen` ab.

| Land | Segelflugplatz | Ballonplätze |
| --- | --- | --- |
| Ardenor | Eschenkrone | Schilfturm und Westwind |
| Isenmark | Reifgrat | Schneeglocke und Walwacht |
| Dornwold | Dornsporn | Torfkranz und Marschlicht |
| Sonnenried | Sonnenast | Goldstaub und Seidenhain |

### Gleiter der Dryaden

`flugplatz` zeigt die Hangars. In Eschenkrone hast du genau drei Ziele. Wähle beispielsweise `fliegen Reifgrat`. Das Wurzelkatapult startet einen Gleiter. Nach vier Welttakten steht er am Ziel für die nächste Person bereit. Jeder Hangar beginnt mit **100 Gleitern**. Wenn er leer ist, warte auf einen Rückflug oder eine Lieferung. Eine laufende Fahrt kannst du mit `status` verfolgen. Die Reise bleibt nach dem Abmelden gebucht.

Alle Völker können mitfliegen. Nur Dryaden weben Laubflügel und montieren das Segelflugzeug in der Schreinerei. `kette fehlt segelflugzeug` berücksichtigt den Zukauf von Holzkohle. Mit `flugplatz liefern` übergibt eine Dryade einen Gleiter aus ihrem Gepäck an den örtlichen Hangar. Die vier Reisenden des Stadtadels fliegen ausschließlich mit diesen Gleitern. Sie nehmen alle 48 Welttakte denselben Bestand in Anspruch wie du. Bei einem leeren Hangar warten sie.

### Heißluftballons

`ballon` zeigt die Plätze. An jedem Platz kannst du einen der sieben anderen ansteuern. Eine Fahrt dauert acht Welttakte.

* **Menschen** fahren mit der sicheren Werkslinie. Reise zu Schneeglocke und wähle `ballon reise Walwacht`. Die Mannschaft prüft den Ballon und übernimmt die Fahrt für drei Gold. Mit eigenem Linienballon entfällt der Fahrpreis.
* **Goblins** benötigen einen Raubballon und pro Start ein Feuerholz. `ballon einbruch Walwacht` ist von 22 bis vor 9 Uhr Berliner Zeit möglich, `ballon ueberfall Walwacht` rund um die Uhr. Bei jedem Start besteht ein Risiko von 25 Prozent. Bei einer Notlandung bleibst du am Startplatz, verlierst den Ballon und bis zu acht Ausdauer. Bei Erfolg landest du am Ziel, behältst den Ballon und erbeutest fünf oder acht Gold aus der Stadtkasse. Die Wache sucht dich. `justiz` zeigt die Anklage. Das Eigentum anderer Spieler bleibt unberührt.

| Bauteil | Werkstatt | Zutaten im Spiel |
| --- | --- | --- |
| Ballonhülle | Weberei | 4 Leinen, 2 Papierbogen, 2 Lastbänder, 2 Kammgarn, 1 Harzleim und eine wiederverwendbare Stahlnadel |
| Tragkorb | Seilerei | 3 Bambus, 4 Fasern, 2 Hanf- und Flachstaue |
| Heizkorb | Schmiede | 2 Eisenbarren, 4 Kupfernieten |
| Linienballon | Maschinenhalle der Menschen | alle drei Bauteile, 2 Ledergurte, 2 Riemenbänder |
| Raubballon | Maschinenhalle der Goblins | alle drei Bauteile, 1 Riemenband |

`kette fehlt linienballon` oder `kette fehlt raubballon` berechnet die noch fehlenden Materialien. Lege vorher den Rucksack an. Einschließlich Werkzeugen können 40 Stapel gleichzeitig anfallen. Nur das jeweilige Volk beherrscht die Endmontage. Diese Rezepte beschreiben Spielwaren.

### Hundert Inseln

1. `inseln 1` bis `inseln 10` blättern durch den Seeatlas. Mit einem Fernglas verrät `fernglas 5`, ob eine Insel bewohnt ist und was du dort finden kannst. 58 Inseln sind verlassen, auf 42 triffst du Bewohner.
2. Reise etwa mit `gehe zu Frostkai` zur Mole. Du brauchst ein eigenes Schiff und eine Nahrung für Hin- und Rückfahrt. Hole eine laufende Werftfahrt zuerst mit `werft ertrag` zurück.
3. `insel reise 5` nimmt ein verfügbares Schiff. Mit `insel reise 5 <Schiff-ID>` bestimmst du es selbst. Die Reisezeit hängt von der Entfernung ab. Das Schiff bleibt für dich reserviert.
4. `insel erkunden` bringt jeder Figur einmal pro Insel einen Fund. `insel zurück` bringt dich und dein Schiff auch ohne weitere Nahrung zur Ausgangsmole. Die Inseln haben keine Land-, Portal- oder Flugverbindung.

### Weitere Ausrüstung

* Für das **Fernglas** verbindet der Schmied zwei gefasste Fernrohre mit Kupfernieten und Leder. Für das **Stundenglas** brauchst du zwei Glaskolben, gesiebten und getrockneten Uhrensand, Holzstäbe und Kupfer. `stundenglas drehen` setzt nach zwölf Welttakten ein Zeitzeichen im Reisebuch.
* Auf dem Festland kannst du gehen, mit `reiten p1` reiten oder mit `anspannen p1` ein geeignetes eigenes Pferd vor deinen **Pferdewagen** spannen. Er braucht vier Räder, zwei Achsen, eine Deichsel, Zuggeschirr, Balken, Bretter und Nägel. Der Wagen fährt in acht Takten pro Abschnitt. Ersetze `p1` durch die Kennung aus `stall`.
* Das **Katapult** braucht ein Wurfgestell und ein Torsionsbündel, das **Trebuchet** ein Wurfgestell und ein Gegengewicht. `platz vertreiben katapult` verstärkt deinen Vorstoß gegen Wegelagerer um drei für einen Felsbrocken. `platz erobern trebuchet` bringt gegen eine fremde Fraktion fünf zusätzliche Punkte für zwei Felsbrocken. Ein normaler Vorstoß verbraucht keine Munition. Das Startkatapult am Flugplatz gehört zur Station.

## Vom Lager zum Königreich

Suche einen freien Gründungsplatz. Am markierten Platz liefert `gebiet versorgung` im Abstand von zwölf Welttakten Baumaterial und Proviant. Nach zwei Lieferungen reicht der Vorrat für `gebiet gruenden Hafenlicht`. Für das erste Wohnhaus brauchst du noch sechs Holz, drei Stein und zwei Nahrung. Bleib für den Ausbau im eigenen Bezirk oder kehre mit `heim` zurück.

1. Baue mit `stadt bauen haus` dein erstes Wohnhaus. `stadt ausbau` bezahlt den nächsten Schritt, wenn du genug Häuser und Vorräte hast.
2. Ab dem Weiler öffnet `königreich` die Übersicht. Zwei Grundplätze plus ein Platz je Wohnhaus stehen zur Verfügung. Jede Anwerbung kostet zwei Nahrung. Jede Rolle kann einmal besetzt werden.
3. Beginne mit `stadt anwerben bauer`, `stadt anwerben holzfaeller` und `stadt anwerben bergarbeiter`. Während der Arbeitszeiten entstehen alle zwölf Welttakte je vier Nahrung, Holz und Stein. Diese drei Erträge reichen für weitere Häuser und den Ausbau bis zum Schloss.
4. Prüfe in der Übersicht Bestand, geplanten Bedarf, Ertrag, Saldo und fehlende Waren. Bei einer fehlenden Zutat siehst du den Grund direkt beim Beruf. Steuere eine Stelle mit `stadt pausieren bauer`, `stadt fortsetzen bauer` oder `stadt entlassen bauer`. Liefere fehlende Werkzeuge aus deiner Truhe zurück ins Gepäck.

| Ausbauziel | Häuser insgesamt | Holz | Stein | Nahrung |
| --- | ---: | ---: | ---: | ---: |
| Weiler | 1 | 8 | 2 | 4 |
| Burg | 3 | 16 | 16 | 8 |
| Festung | 6 | 28 | 30 | 15 |
| Schloss und Königreich | 9 | 40 | 48 | 25 |

Die Tabelle zeigt die Kosten des jeweiligen Ausbaus. Hausbau und Anwerbung kommen hinzu. Gebäude im Bezirk haben eigene Stufen. `gebiet bau gerberei` errichtet eine Gerberei, `gebiet ausbau gerberei 2` erweitert sie. `gebiet bau wahrzeichen` wählt das Wahrzeichen des Gründervolks.

Die Hauszahlen sind Mindestwerte für die nächste Stufe. Weitere Wohnhäuser kannst du ohne feste Obergrenze errichten. Der erste Weiler hat ein Wohnhaus und zwei Diensthäuser. Für jede Anwerbung vergibst du automatisch eine freie Adresse. Die Liste `stadt gebaeude` zeigt Bauwerke. Für eine gewöhnliche Werkstatt kannst du weitere Arbeitsorte bezahlen. `stadt zweig schreinerei` eröffnet nach der ersten Schreinerei einen eigenen Standort. Lege Material und Werkzeug dort ein, dann nutze etwa `lager schreinerei-2 herstellen werkzeugstiel`. Unikate, Brauerei und Abtei haben keine Zweigstellen.

Stelle dich als Regent auf ein freies Nachbarfeld der Hauptstadt oder eines bereits angeschlossenen Feldes. `stadt besetzen` verbindet es in einer der vier Hauptrichtungen mit dem Reich. Bis zu acht zusätzliche Felder sind möglich. Jeder Anschluss kostet sechs Holz, vier Stein und zwei Nahrung, mit Rathaus drei Holz, zwei Stein und zwei Nahrung. Auf den angeschlossenen Feldern wächst der Ertrag einer Flursuche um ein Stück. Eine Badestube hilft beim Ausruhen. Der Taubenschlag beschleunigt Nachrichten und die Zehntscheune bringt bei jeder zehnten Getreideernte eine zusätzliche Einheit.

### Wer übernimmt welche Arbeit?

`stadt bewerber schmied zwerg 1` zeigt drei Varianten. `stadt anwerben schmied zwerg 1 b` wählt die zweite aus. Insgesamt gibt es 100.000 Grundfiguren mit jeweils drei Varianten. Eine Kennung kann nur einmal gleichzeitig besetzt sein. Neben dem Namen steht die Arbeitszeit nach der Berliner Spieluhr. Variante a arbeitet von 9 bis 12 und von 14 bis 18 Uhr, b von 17 bis 20 und von 22 bis 2 Uhr, c von 1 bis 4 und von 6 bis 10 Uhr. Die Ruhezeiten und die Freilassung nach einem Streit verschieben sich mit der Schicht. Schlaf, Essenspausen und Haft unterbrechen die Arbeit. Ausgefallene Schichten werden nicht nachbezahlt. Der Zwergenschmied gibt einer passenden Metallwaffe oder Metallrüstung mit `schmiede auftrag CODE` einen Punkt Qualität. Dafür braucht er eine eigene Schmiede und die Zutaten. Ein menschliches Reich erwirbt so keine zwergischen Mithrilrezepte.

### Vogelhandel und Grube

Baue `stadt bauen vogelhandel` und `stadt bauen minenschacht`. Wirb Vogelfänger und Vogelhändler an. Lege Fangnetz, Vogelkäfig, Gerste und Wasser in den Vogelhandel. `vogelhandel lager` beauftragt Fang und Zähmung. Beim gezähmten Spatz bleibt der Käfig gebunden. `vogelhandel markt` beauftragt einen Verkauf und `vogelhandel schacht` die Lieferung in den freien Schacht. `vogelhandel pause` hält den Auftrag an.

Lege Spitzhacke, Schaufel, zwei Grubenausbauten, Handhaspel, Förderkübel und Wasserrinne in das Schachtlager. Nutze `schacht ausbauen`, `schacht wetterstollen` und `schacht entwaessern`. `schacht` zeigt den Zustand. Ein versorgter Warnvogel braucht Gerste und Wasser. Mit `werk mine` arbeitest du am Schacht. Bei einer Sperre folgst du dem Hinweis auf `schacht lueften` oder `schacht schoepfen`. Der Warnspatz gehört zur Spielwelt.

### Weitere Berufe

Zur Wahl stehen **25 Spezialisten**. Vogelfänger und Vogelhändler arbeiten im Vogelhandel. Holzfäller, Bergarbeiter und Bauer liefern die Grundversorgung. Hanfbauer, Seiler, Wagner, Papiermacher, Schäfer und Klosterbrauer ergänzen die Werkstätten. Der Hanfbauer braucht eine Sichel, der Seiler drei Litzen und ein Seilerrad. Der Schäfer in der Schäferei schert alle schurreifen Tiere mit einer Schafschere. Der Klosterbrauer prüft neben den Zutaten auch den Sockel der Abtei.

Außerdem liefern Schmied, Alchemist und Flachsbauer Eisen, Kräuter und Fasern. Der Bildhauer verarbeitet Stein für einen Auftrag. Der Wachszieher braucht Wachs, Docht und Wachszieherei. Winzer, Weintraubenstampferin, Halblingsgärtner und Brauer versorgen Hof und Brauerei. Walfänger, Totengräber, Kleriker und Druide helfen bei besonderen Tätigkeiten. Der Kundschafter führt die Expeditionen.

## Vom Erz zur Ausrüstung

Öffne **Aktionen → Produktion → Ernte, Handwerk und Warenketten**. Suche ein Ziel und wähle eine Menge. `kette rucksack` zeigt den vollständigen Weg. `kette fehlt rucksack` zieht den vorhandenen Bestand ab. `verwendung ledergurt` führt vom Bauteil zu seinen Einsatzmöglichkeiten. Bestätige jeden Arbeitsgang einzeln. Für zwei Barren brauchst du zwei Arbeitsgänge.

### Rucksack und Panzer

| Arbeitsgang | Material | Ergebnis |
| --- | --- | --- |
| `herstellen gurtschnalle` in der Schmiede | 1 Eisenbarren | 4 Gurtschnallen |
| `herstellen ledergurt` in der Gerberei | 2 Leder (`leather-strip`), 1 Gurtschnalle, 2 Kupfernieten | 1 Ledergurt |
| `herstellen riemenband` in der Gerberei | 1 Leder (`leather-strip`), 1 Faser | 2 Riemenbänder |
| `herstellen rucksack` in der Gerberei | 2 Leinen, 2 Ledergurte, 2 Riemenbänder | 1 Rucksack |

Stelle für den Rucksack **zweimal** einen Ledergurt her. Lege ihn mit `ausruesten rucksack` an. Für eine Eisenplattenrüstung zeigt `kette fehlt iron-plate` außerdem die Platten und das Futter. Jede herstellbare Körperrüstung braucht mindestens einen Ledergurt und zwei Riemenbänder. Bei legendären Fundrüstungen erfolgt die Anpassung beim ersten Anlegen. Beachte die Mindeststufe.

Für Felle baust du mit `gebiet bau jaeger` einen Jagdbetrieb. `werk jäger fuchs` legt die Jagd fest. In der Gerberei erhältst du mit `gerben Bär` aus passendem Fell und Salz Bärenleder. Haut und Leder behalten ihre Herkunft. Orks und Trolle können Fellrüstungen tragen. Katzenwesen lehnen sie ab.

### Von zwei Eisenluppen zur beschlagenen Holzkiste

1. Stelle am Verhüttungsplatz mit zweimal `herstellen iron-ingot` zwei Eisenbarren her.
2. `herstellen naegel` macht aus einem Barren acht Nägel. `herstellen scharnier` braucht den anderen Barren und zwei Nägel. Übrig bleiben zwei Scharniere und sechs Nägel.
3. Zweimal `herstellen boards` verarbeitet zwei Stämme zu vier Brettern. `herstellen leim` macht am Kochtopf mit Feuerstelle aus zwei Baumharz und einem Feuerholz zwei Harzleim. Fehlt der Kochtopf, plane zwei weitere Barren ein.
4. `herstellen holzkiste` verbraucht vier Bretter, beide Scharniere, die sechs Nägel und einen Leim. Baue mit `gebiet bau schuppen` einen Schuppen. Halte dafür 13 Baumstämme, zehn weitere Bretter, eine Holztür und vier Fenster bereit. Stelle die Kiste mit `gebiet moeblieren holzkiste` auf.

## Wenn das Gepäck voll ist

Ein Stapel derselben Ware belegt einen Platz. Du hast **24 Plätze**, mit angelegtem Rucksack **48**. Gold und Grundvorräte zählen separat.

Vor dem Weiler landen neue Stapel bei Platzmangel in der Abholung. **Weiler, Burg, Festung und Königreich haben unbegrenzte Lagerplätze.** Alte Truheninhalte erscheinen dort automatisch. Holzkisten dienen als Möbel. `lager` zeigt die Bestände und die Abholung. Ein Verkauf erfordert deine Entscheidung.

Jedes eigene Gebäude hat ein getrenntes, unbegrenztes Inventar. Wähle im eigenen Bezirk unter **Gepäck und Lager** das Gebäude. `lager brauerei` zeigt seinen Inhalt. `lager brauerei ein honey 3` nimmt drei Honig aus dem Gepäck, `lager brauerei aus honey` holt einen zurück. `lager brauerei hin honey` schiebt einen aus dem Siedlungslager in den Betrieb. `lager brauerei zurueck honey` macht den Weg umgekehrt. `lager brauerei herstellen zwergenmet` nutzt den Bestand der Brauerei und legt das Ergebnis dort ab. Das persönliche Handwerk verwendet weiter das Gepäck und deine Grundvorräte.

| Ziel | Befehl |
| --- | --- |
| Zwei Gurte privat aufbewahren | `lager ein ledergurt 2` |
| Einen Gurt zurücknehmen | `lager aus ledergurt` |
| Wartende Ware übernehmen | `lager abholen ledergurt` |
| Ohne freien Platz einen ganzen Stapel austauschen | `lager tauschen <ID im Gepäck> <ID in der Abholung>` |
| Einen eingelagerten Rucksack direkt anlegen | `lager rucksack` |

Ohne eigenen Sitz kannst du Lieferungen unterwegs abholen. Nach der Gründung kannst du sie im eigenen Bezirk abholen. Angelegte, geprägte und verfluchte Ausrüstung bleibt bei dir. Überzählige Stapel in alten Spielständen bleiben erhalten. Schaffe Platz, bevor du weitere Stapel entnimmst.

## Werkzeuge und Tierzucht

* **Schmiede**. Für Schafschere, Sichel, Sense und viele Waffen brauchst du Amboss, Schmiedezange, Schmiedehammer und Esse. Baue zuerst den Blasebalg aus Brettern, Leder und Nieten. `kette fehlt esse` zeigt die Ofenbauteile. Die Werkzeuge bleiben erhalten. `acker ernten 1` benötigt bei Getreide eine Sense oder Sichel, `acker dreschen weizen` den Dreschflegel.
* **Schäferei**. Suche Wildschafe zu Fuß in Steppe, Hügeln, Gebirge, Frostheide oder am Pass. Nutze `zaehmen wildschaf` dreimal auf demselben Feld mit jeweils einem Vorrat und mindestens einem Welttakt Abstand. Wiederhole die Annäherung für das zweite Tier. Zahme Tiere sind das Gründerpaar.
* **Nachzucht**. Errichte `gebiet bau schaeferei`. Mit `hof wildschaf domestizieren` übernimmst du ein zahmes Wildschaf direkt. Für die Zucht aus zwei zahmen Tieren brauchst du einen aktiven Schäfer. `hof wildschaf zucht` kostet eine Portion Zuchtfutter aus Gerste und Treber. Wähle dreimal über je zehn Welttakte die ruhige Linie. Die Schäferei kreuzt fremde Weidelinien ein. `hof wildschaf aufnehmen` bringt ein Hausschaf in den Stall. Ist er voll, wartet es. Zwei Hausschafe vermehren sich bis zur Grenze von zwölf. Ein aktiver Schäfer braucht je angefangene vier Tiere alle zehn Takte ein Heu und ein Wasser im Lager der Schäferei. Heu fällt bei Gerste und Weizen an. Ohne Versorgung ruhen Wollwachstum und Nachwuchs. `hof scheren` ist erstmals nach sechs Takten mit einer Schafschere möglich.
* **Hanf und Flachs**. `hof saeen hanf` liefert Faserhanf. Röste ihn mit Wasser und trenne mit Breche und Hechel Langfasern und Werg. Die Spindel braucht einen Stab und einen gebrannten Wirtel. Spinne Langhanf zu Garn und schlage in der Seilerei drei Litzen zum Seil. Mit Leinengarn entsteht Schiffstau. `hof saeen flachs`, `acker spinnen` und `acker weben` führen über die Spindel zum Webstuhl.
* **Wagnerei**. Verbinde Nabe, Speichensatz und Felgenkranz mit einem eisernen Radreifen. Zwei Räder und eine Achse tragen den Marktkarren, vier Räder und zwei Achsen den Pferdewagen.
* **Schreibstube**. Mische Werg mit Flachsfasern zu Hadern. Die Papiermühle schlägt sie mit Wasser zu Brei, schöpft nasse Bogen und presst sie mit Leim zu Schreibpapier. Schneide mit dem Reisemesser Schreibfedern aus einem Kielbündel. Für Abschriften brauchst du Feder, Tintenfass, Bogen, Tinte und Einband. Der Mörser hilft bei Eisengallus-, Ruß-, Tang- und Schilftinte. Prüfe deinen Bezug mit `kette fehlt iron-gall-ink`.

## Ernte und Brauerei

### Siegel und Herkunft

1. Errichte `gebiet bau brauerei`. Jede Stadtbrauerei trägt den Namen ihres Sitzes. `rezepte brauerei` zeigt die eigene Rezeptgruppe. Ein Küchenauftrag verarbeitet kein Braurezept.
2. Plane `kette fehlt urkunde-zwergenmet`. Im Skriptorium werden Papier, Ruß, Schreibgummi und Bienenwachs mit Feder, Tintenfass, Mörser und Stempel zur gesiegelten Urkunde. `brauerei sockeln zwergenmet` setzt sie ein. Ein Wechsel gibt die bisherige Urkunde zurück. `brauerei entsockeln` leert den Sockel.
3. `brauen zwergenmet` braucht drei Honig, zwei Wasser, ein Gerstenmalz, eine Hefe und eine Glasflasche. Brau- und Gärfass bleiben erhalten. Nur wenn dein Sitz Khervad heißt und du dort dieses Rezept verwendest, entsteht **Khervads Zwergenmet**. So ergeben sich in Raukamm **Raukammer Malzbier** und in Bruchtal **Bruchtals Hopfenbier**, jeweils erst nach dem entsprechenden Sud. Die Beispielsorte ist keine Vorgabe für den Ort.
4. `hof saeen gerste` und `brauerei maelzen` liefern Malz. Stelle mit Mühlstein, Maischbottich und Läuterbottich Schrot, Maische und Würze her. Treber wird Schaffutter oder Brot. `hof saeen hopfen` liefert Dolden. `brauerei brauen` beauftragt den Hof mit der gesockelten Sorte. Für Auenbier gilt `brauerei sockeln field-beer`.
5. `gebiet bau abtei` errichtet ein Ordenshaus mit eigener Klosterbrauerei. Es trägt den Namen eines Schutzpatrons und einen Ortsbeinamen. `abtei sockeln abteibier` verlangt die eigene Urkunde im Gepäck. `abtei herstellen abteibier` benötigt Gerstenmalz, Wasser, Hopfen, Klosterhefe, Flasche und beide Fässer. Der städtische Sockel bleibt frei für eine andere Sorte.

### Rezeptblätter

In der Bibliothek findet `rezept suchen` für ein Gold ein Blatt. Mit `rezept studieren treberbrot` wählst du für zwei Gold gezielt eine Abschrift. Zwischen Besuchen liegen sechs Welttakte. `rezept lernen treberbrot` verbraucht eine Abschrift dauerhaft. Weitere Exemplare kannst du auf einem geöffneten NSC-Markt mit `verkaufe rezept-treberbrot` für ein Gold abgeben. Auch Honiglaib, Kräuterkäse, Reisekeks und Wollmantel haben solche Blätter. Die Grundrezepte bleiben frei verfügbar. Gesiegelte Sorten und geheiligte Technik folgen eigenen Regeln.

### Obst, Wein und Rum

`obst` durchsucht die Früchte. `ernte Apfel`, `kochen Apfel` und `keltern Apfel` führen vom Fund zur Speise oder zum Fruchtwein. Manche Arten eignen sich nur für die Küche. Prüfe mit `verwendung` auch Kerne, Schalen und Trester.

**Von der Rebe bis ins Glas**

1. Baue `gebiet bau bauernhof` und `gebiet bau brauerei`. `stadt anwerben winzer` versorgt dich mit vier Trauben je Schicht. Halte ein Gärfass und Hefe bereit.
2. `stampfen Weintrauben` verbraucht vier Weintrauben und eine Hefe. Die Weintraubenstampferin übernimmt das automatisch, sobald du sie mit `stadt anwerben weintraubenstampferin` angeworben hast. Du erhältst ein Weinfass und Traubentrester. Das Gärfass bleibt erhalten.
3. `keltern Weintraube` braucht das Weinfass und eine Glasflasche. `trinken Wein` gibt die Flasche zurück und gewährt zwölf eigene Takte lang +1 Redegewandheit. Mehrere Schlucke addieren den Bonus nicht.
4. `brauen trestermaische` verarbeitet den Trester mit Hefe im Gärfass. `brauen grappa` braucht die Maische, Feuerholz und eine Glasflasche.

**Zucker und Rum.** `ernte zuckerrohr` liefert die Grundlage für `herstellen rohrsaft`. In der Zuckermühle ergeben vier Rohre zwei Saft. `herstellen rohrzucker` braucht zusätzlich ein Feuerholz. Dabei entstehen drei Rohrzucker und eine Melasse. Verarbeite die Melasse mit Wasser und Hefe über `brauen rummaische` und `brauen rumbrand` bis zu `brauen rum`. Für die Flasche macht der Glaser aus zwei Sand und einer Holzkohle drei Glas. `herstellen glasflasche` braucht davon eines. Die Saline verarbeitet Sole zu Salz für Gerberei und Küche. `kette fehlt rum` zeigt auch die nötigen Gefäße.

**Halblingsgärten.** Auf dem Bauernhof verarbeitet der Halblingsgärtner ein Kraut und eine Nahrung zu Sternapfel, Mondbirne und Glutbeere. `essen sternapfel` erhöht die Geschicklichkeit, `essen mondbirne` die Weisheit und `essen glutbeere` die Stärke um je einen Punkt. Der Segen hält zwölf eigene Takte. Erst danach kannst du einen neuen wählen.

## Verschollene Reiche

Die Völker Pangaes hüten ihre Technik als Heiligtum. Die Zwerge gelten wegen ihrer Kenntnis der Mechanik als besonders gottverbunden. Jede Gemeinschaft muss verlorene Verfahren selbst wiederentdecken. Baupläne, geweihte Bauteile und Automaten sind vom Handel ausgeschlossen. Gewöhnliche Rohstoffe und Erzeugnisse können die Küsten wechseln. `wissen zwerge`, `wissen orks` und `wissen halblinge` erzählen die Sicht der Völker.

### Drei freie Dörfer

`dörfer` zeigt die Lage und ob ein Ort frei ist. Reise etwa mit `gehe zu Wattlicht` zur Taverne. `dorf taverne` gibt eine Spur zum versunkenen Reich. `dorf markt` tauscht alle zwölf Welttakte zwei Holz für den Backofen gegen eine Frucht.

| Ort | Taverne | Spur | Erntekorb |
| --- | --- | --- | --- |
| Freihalm | Zum siebten Halm | Keldrun | Sternapfel |
| Wattlicht | Die schwimmende Glocke | Veyr | Mondbirne |
| Bruchsteg | Zum steinernen Schuh | Orunthal | Glutbeere |

Orks und Blutorks können mit `dorf versklaven` ein ungeschütztes Dorf besetzen. Die dunkle Stimme nutzt ihren Stolz aus und verlangt Unterwerfung. Die Besetzung kostet zwölf Ausdauer und zwölf Moral. Sie zwingt Menschen zur Arbeit, schließt Taverne und Markt und bringt dem Besatzer eine zusätzliche Einheit bei Feldarbeit, Hofobst und geeigneten Serien im Handwerk. Eine Figur kann höchstens ein Dorf besetzen.

`dorf befreien` kostet acht Ausdauer und zwei Nahrung. Die Befreiten öffnen Taverne und Markt. Der Ertragsvorteil erlischt. Das Dorf ist 120 Welttakte geschützt und die erste Befreiung bringt drei Moral. Du kannst alle Baupläne auch über friedliche Expeditionen entdecken.

### Einen Suchtrupp führen

Wirb im Weiler mit `stadt anwerben kundschafter` einen Kundschafter an. `forschung` zeigt die Ziele und die Rückkehr. Sende den Trupp mit `forschung senden keldrun` los. Jede Reise benötigt zwei Nahrung und ein Holz. Warte die Rückkehr ab. Jede neue Schicht der Ruine liefert einen weiteren Plan. Nach dem dritten Besuch bleiben die Materialfunde nutzbar.

| Ziel | Grunddauer in Welttakten | Erste, zweite und dritte Entdeckung |
| --- | ---: | --- |
| `keldrun` | 12 | Zahnrad, Bronzelager, Aderläufer |
| `veyr` | 16 | Kupferspule, goldene Kontaktbrücke, Lotkäfer |
| `orunthal` | 20 | Titanrahmen, Mithrilkern, Zwergen-Wächtermechanismus |

Das Zahnrad öffnet beide weiteren Routen. Ein Tavernengerücht kann die jeweilige Route schon vorher öffnen. Ein Hinweis und die Bibliothek sparen je zwei Welttakte. Ein eingesetzter Lotkäfer spart vier weitere.

### Maschinen als Bewohner

Schmelze die Metalle an den im Bauplan genannten Orten. Für Titan brauchst du den Hochofen. In der Schmiede verarbeitest du Bronze zu Rädern und Lagern, Kupfer zu Spulen, Gold zu Kontakten und Titan zu Rahmen. Aus Mithril und Quarz entsteht der Kern. `kette fehlt waechtermechanismus` zeigt dir die zwei Zahnräder und je ein weiteres Bauteil aller fünf Arten.

Errichte `gebiet bau maschinenhalle`. Montiere die Maschine etwa mit `herstellen lotkaefer` und setze sie mit `gebiet aufstellen lotkaefer` ein. `bewohner` führt sie als Maschine. Der Aderläufer erhöht den örtlichen Abbau um eine Einheit, der Lotkäfer verkürzt neue Reisen und der Wächter verstärkt die Verteidigung um eins.

## Häute und Identitäten

Im Flussland kannst du ab Stufe zwei mit `jagen furtraeuber` einen menschlichen Gegner suchen. Nach einem Sieg erhältst du Menschenhaut, Kleidung, Schuhe, eine wechselnde Geldbörse und Reiseproviant. Kakaobohnen werden im Mörser mit Feuerholz zu Kakaomasse und mit Rohrzucker zu einem Schokoriegel. Orkgruppen liefern Orkhaut, der besiegte Risswirt Dämonenhaut.

Entscheide vor dem Gerben. `gerben ork` verarbeitet eine rohe Orkhaut mit Salz zu orkischem Leder. `leder schneiden ork` liefert zwei Lederstücke. Eine gegerbte Haut hat ihre Gestalt verloren.

Hautwechsler sind von der neuen Charakterwahl ausgeschlossen. Nur bei einer schon bestehenden Hautwechslerfigur kannst du mit `wandel praegen orkhaut` eine rohe Haut für eine dauerhafte Identität verbrauchen. `menschenhaut` und `daemonenhaut` funktionieren ebenso. Alternativ bringt `wandel tauschen orkhaut` zwei Vorräte. `wandel archiv` zeigt bis zu 50 Identitäten. Im Spiegelhaus unter **Spionage und Spiegelwasser** siehst du die Namen und Gesichter. Beim Wechsel ändern sich der Anzeigename und das Porträt. Für Dämonenhaut zeigt das Porträt einen Dämon im Wirt. `wandel annehmen 1` kostet sechs Ausdauer. `wandel ablegen` bewahrt die Gestalt für später auf. Bei einer misslungenen Spionage wird nur die enttarnte Identität unbrauchbar. `wandel vergessen 1` entfernt sie unwiderruflich. Fähigkeiten, Herkunft, Eigentum und Fahndung bleiben an die Figur gebunden.

## Die Anderwelt

Mit `ritual ausfuehren schutzgeist rufen` kannst du ein gelerntes Ritual in einer Aktion vollziehen. Der Befehl prüft die Buchseite, die Gabe, ein eventuell nötiges Schattenopfer, Ort, Zeit, Ziel und Mana. Die Figur zieht den Kreis, spricht die Formel und verbraucht die Zutaten einmal. Ein vorbereiteter Kreis wird separat abgeschlossen oder mit `ritual abbrechen` aufgehoben.

Ein Nekromant kann die Toten befragen, die Ruhe eines Friedhofs stören oder ihn schützen. Ein Dämon tritt durch einen Wirt auf. Das Porträt allein löst keine Besessenheit aus. Überlege vor dem Pakt, ob du die nächste Begegnung mit Magie oder im Gespräch lösen willst.

1. Lies mit der eigenen Figur Seite vier, zum Beispiel `buch b0469 4`. `ritual` zeigt die erlernten Rufe. Die vier folgenden Rituale brauchen je ein Salz, fünf Wachskerzen, die angegebene Gabe und Mana.
2. Gehe an den genannten Ort und nutze etwa `ritual vorbereiten ahnenrat`. Bleibe dort. Beim Aschepakt brauchst du zusätzlich einen Schatten. `ritual binden` kostet fünf Mana und gelingt unter Tage oder auf einem Friedhof.
3. Sprich die Formel aus dem Buch mit `ritual sprechen Maiores, viam mihi monstrate.` oder nutze die Schaltfläche. Erst `ritual vollziehen` verbraucht die Zutaten. `ritual abbrechen` hebt den Kreis auf. Nach einer falschen Formel, zum falschen Zeitpunkt oder bei einem Wechsel des Wirts bleiben die Zutaten bei dir.

| Buch und Ruf | Ort, Zeit, Gabe | Mana | Formel und Folge |
| --- | --- | ---: | --- |
| `b0468` · `totenruhe` | Friedhof, Nacht, Talgkerze | 12 | *Mortui, in pace requiescite. Custos, vigila.* Die Toten ruhen 36 Welttakte. |
| `b0469` · `ahnenrat` | Friedhof, Nacht, Hofblumen | 10 | *Maiores, viam mihi monstrate.* Eine vergessene Route, für Nekromanten bis zu zwei. |
| `b0470` · `wirtebann` | Beim selben besessenen Wirt, Dämmerung, Weihwasser | 14 | *Spiritus alienus, exi. Anima libera sit.* Die Manifestation zerbricht und der Wirt ist frei. |
| `b0471` · `aschepakt` | An Veyrs erwachtem Aschetor unter Tage, Nacht, Holzkohle und Schatten | 14 | *Veyr, da mihi vim. Accipe vocem meam.* Zwölf eigene Takte lang +2 Zerstörung und −2 Redegewandheit. Der Pakt kostet drei Moral. |

Nacht gilt von 22 bis vor 9 Uhr. Die Dämmerung für den Wirtebann reicht von 5 bis vor 10 Uhr oder von 19 bis vor 23 Uhr. Für andere Rufe können Mondphase, Weihe, Gilde oder Gegenstand maßgeblich sein. Das vierte Blatt nennt die Bedingungen.

## Die kurzen Wege im Terminal

Öffne mit `m` das Menü. Wähle eine Nummer, suche mit `/` oder kehre mit `0` zurück. Die Pfeiltasten oder `n o s w` gehen in eine Himmelsrichtung. `k` zeigt die Karte, `z` die Ziele und `x` bricht den Weg ab. Mit `i` prüfst du Ausrüstung und Gepäck. `j rucksack` zeigt die fehlenden Teile. `b` öffnet den Bau, `t` die Stadt, `q` die Aufträge und `c` den Kampf und die Rituale. `g` zeigt Meldungen, `y` die Völker und Bünde. Bei der Erschaffung prüfst du Frisur und Haarfarbe am fertigen Gesicht.

## Was zuerst ausprobieren?

- **Erkundung** – Mit `land` prüfst du den Ort. Im Wald kannst du ein Holzfällerlager bauen. Mit `beobachten` ergänzt du unter Tage dein Höhlenbuch. `bestiarium` zeigt das Feldbuch.
- **Geschichte** – `glocke classes` führt zur ersten Entscheidung in „Die versunkene Glocke“. `glocke alle` zeigt den Fortschritt. Jede der 18 Entscheidungen gilt einmal.
- **Handel und Zeit** – `handel` zeigt den örtlichen Markt. Die Geschäfte öffnen um 9 Uhr und schließen um 22 Uhr. Behalte unbekannte Funde bis zur nächsten Öffnung im Siedlungslager.
- **Darstellung** – **Javascript deaktivieren** schaltet die visuellen Effekte im Spiel ab. Die Spielbefehle bleiben verfügbar.
