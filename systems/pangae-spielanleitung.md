# Pangae spielen · v0.33.0

**Entwicklungsstand.** Diese Anleitung beschreibt v0.33.0. Prüfe die Versionsangabe deiner Spielwelt. Auf älteren Servern fehlen einige der folgenden Befehle. Die Befehle gelten auch in der englischen Oberfläche.

[Figur](#deine-figur) · [Infektion](#die-ersten-24-stunden) · [Küsten](#vier-kontinente-und-acht-häfen) · [Luftwege und Inseln](#luftwege-und-inseln) · [Weiler](#vom-lager-zum-königreich) · [Werkstatt](#vom-erz-zur-ausrüstung) · [Siedlungslager](#wenn-das-gepäck-voll-ist) · [Schafzucht](#werkzeuge-und-tierzucht) · [Identitäten](#häute-und-identitäten) · [Wein](#ernte-und-brauerei) · [Forschung](#verschollene-reiche) · [Rituale](#die-anderwelt)

## Deine Figur

Wähle Volk, Herkunft, Gesicht, die angebotenen Farbtöne, Kampfklasse und Startberuf. Die Haare gehören zum Gesicht. Bei färbbarem Haar kannst du später etwa `haarfarbe copper` eingeben. Ein fest gemaltes Fell braucht keine zusätzliche Haarschicht. Frühere Porträtzuordnungen bleiben lesbar.

| Heimat | Porträtreihe | An der Küste |
| --- | --- | --- |
| Isenmark | Eidfjorde | Die Lotsen vom Frostkai hören Wasser unter der alten Passstraße. |
| Dornwold | Thalven | Die Seiler versetzen ihre Pfähle jedes Jahr landeinwärts. |
| Sonnenried | Sahrava | Kähne bringen das Zuckerrohr durch die neuen Kanäle. |
| Ardenor | Lianshu, Karschan oder Qasira | Zwischen Flussgärten, Gebirgspass und Karawanenwegen liegen zwei große Umschlagplätze. |

Die sechs menschlichen Reihen haben eigene Gesichter und Farbpaletten. Für Orks gibt es Grün- und Blautöne, für Blutorks Rottöne, für Dunkelelfen und dämonische Wirte Mitternachtsblau. Der Wirt ist eine Porträtvariante. Ein Dämon in der Spielwelt braucht einen besessenen Wirt. Für die spätere Vampyrgestalt wählst du einen fahlblauen Ton.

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

## Die ersten 24 Stunden

Ohne ausdrückliche Wahl beginnst du gesund. Nur bei der Erschaffung kannst du **Vampyr** oder **Werwolf** als Infektion wählen. Im Terminal funktioniert etwa `create mensch mage vampyr`. Ein Lycaner ist ein eigenes Volk. Die Infektion ist davon unabhängig.

1. Prüfe mit `infektion` die Symptome und den Zeitpunkt der ersten Verwandlung. Die drei Phasen dauern jeweils acht echte Stunden.
2. Sammle mit `sammeln herb` Kräuter. `behandeln` kostet ein Kraut und lindert die Beschwerden einmal je Phase. Unbehandelt leidet beim Vampyr die Ausdauer, beim Werwolf die Geschicklichkeit. Jede versorgte Phase mindert den späteren Drang.
3. Nach 24 Stunden verwandelt sich die Figur automatisch. Die Zeit läuft auch bei abgemeldetem Konto weiter. Nach einer Pause siehst du die Änderung beim ersten Zugriff. Die Behandlung verschiebt den Termin nicht.
4. Danach wächst der Drang alle vier echten Stunden bis zur höchsten Stufe. Bei starkem Blutdurst leidet die Weisheit, bei starkem Jagdtrieb die Verteidigung.

| Gestalt | Umgebung und Folge | Was hilft |
| --- | --- | --- |
| Vampyr | Morgens und tagsüber an der Oberfläche −2 Ausdauer. Sonst +2 Heimlichkeit und +1 Geschicklichkeit. | `schattenbruehe` verbraucht eine Nahrung und ein Kraut. `blutjagd` kostet an der Oberfläche acht Ausdauer. |
| Werwolf | +2 Stärke und −1 Redegewandheit. Bei Vollmond +3 und −2. | `baendigen` verbraucht zwei Nahrung. Plane Proviant vor der nächsten Verhandlung ein. |

**Drei Uhren im Spiel.** Die Infektion folgt den tatsächlich vergangenen Stunden. Bürger und Suchtrupps arbeiten in Welttakten. Die Wirkungsdauer von Wein, Früchten und Aschepakt zählt die eigenen Takte der Figur. Für Läden und Rituale gilt Berliner Ortszeit.

## Vier Kontinente und acht Häfen

`küsten` zeigt drei wachsende Risse und die Handelsziele. Alle vier Landmassen sind noch zu Fuß verbunden. Die Messwerte ändern sich in der Spielzeit. Bestehende Wege und Siedlungen bleiben begehbar.

| Kontinent | Hafen und Export | Hafen und Export |
| --- | --- | --- |
| Isenmark | Frostkai · Schiffsnieten | Walfängerbucht · Kardierte Wolle |
| Dornwold | Dornhafen · Holzteer | Salzmarsch · Hanf- und Flachstau |
| Ardenor | Schilfwerder · Glas | Westkliff · Kammgarn |
| Sonnenried | Sonnenkai · Rohrzucker | Seidenbucht · Bambus |

Reise mit `gehe zu Frostkai` zur Mole. `werft` zeigt verfügbare Schiffe. Baue eines mit `werft bau <Schiff-ID>`. Halte Schiffsnieten und eine Nahrung bereit und schicke das Schiff mit `werft handel <Schiff-ID> Sonnenkai` los. Nach der Rückkehr erhältst du mit `werft ertrag` das Schiff und Rohrzucker. Für Fangfahrten gibt es `werft ausfahrt <Schiff-ID>`. Unterwegs bleibt das Schiff bei der Mannschaft.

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
3. Beginne mit `stadt anwerben bauer`, `stadt anwerben holzfaeller` und `stadt anwerben bergarbeiter`. Alle zwölf Welttakte entstehen je vier Nahrung, Holz und Stein. Diese drei Erträge reichen für weitere Häuser und den Ausbau bis zum Schloss.
4. Prüfe in der Übersicht Bestand, geplanten Bedarf, Ertrag, Saldo und fehlende Waren. Bei einer fehlenden Zutat siehst du den Grund direkt beim Beruf. Steuere eine Stelle mit `stadt pausieren bauer`, `stadt fortsetzen bauer` oder `stadt entlassen bauer`. Liefere fehlende Werkzeuge aus deiner Truhe zurück ins Gepäck.

| Ausbauziel | Häuser insgesamt | Holz | Stein | Nahrung |
| --- | ---: | ---: | ---: | ---: |
| Weiler | 1 | 8 | 2 | 4 |
| Burg | 3 | 16 | 16 | 8 |
| Festung | 6 | 28 | 30 | 15 |
| Schloss und Königreich | 9 | 40 | 48 | 25 |

Die Tabelle zeigt die Kosten des jeweiligen Ausbaus. Hausbau und Anwerbung kommen hinzu. Gebäude im Bezirk haben eigene Stufen. `gebiet bau gerberei` errichtet eine Gerberei, `gebiet ausbau gerberei 2` erweitert sie. `gebiet bau wahrzeichen` wählt das Wahrzeichen des Gründervolks.

### Wer übernimmt welche Arbeit?

Zur Wahl stehen **23 Spezialisten**. Holzfäller, Bergarbeiter und Bauer liefern die Grundversorgung. Hanfbauer, Seiler, Wagner, Papiermacher, Schäfer und Klosterbrauer ergänzen die Werkstätten. Der Hanfbauer braucht eine Sichel, der Seiler drei Litzen und ein Seilerrad. Der Schäfer in der Schäferei schert alle schurreifen Tiere mit einer Schafschere. Der Klosterbrauer prüft neben den Zutaten auch den Sockel der Abtei.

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
* **Nachzucht**. Errichte `gebiet bau schaeferei`. `hof wildschaf zucht` kostet eine Portion Zuchtfutter aus Gerste und Treber. Wähle dreimal über je zehn Welttakte die ruhige Linie. Die Schäferei kreuzt fremde Weidelinien ein. `hof wildschaf aufnehmen` bringt ein Hausschaf in den Stall. Ist er voll, wartet es. Zwei Hausschafe vermehren sich bis zur Grenze von zwölf. `hof scheren` ist erstmals nach sechs Takten mit einer Schafschere möglich.
* **Hanf und Flachs**. `hof saeen hanf` liefert Faserhanf. Röste ihn mit Wasser und trenne mit Breche und Hechel Langfasern und Werg. Die Spindel braucht einen Stab und einen gebrannten Wirtel. Spinne Langhanf zu Garn und schlage in der Seilerei drei Litzen zum Seil. Mit Leinengarn entsteht Schiffstau. `hof saeen flachs`, `acker spinnen` und `acker weben` führen über die Spindel zum Webstuhl.
* **Wagnerei**. Verbinde Nabe, Speichensatz und Felgenkranz mit einem eisernen Radreifen. Zwei Räder und eine Achse tragen den Marktkarren, vier Räder und zwei Achsen den Pferdewagen.
* **Schreibstube**. Mische Werg mit Flachsfasern zu Hadern. Die Papiermühle schlägt sie mit Wasser zu Brei, schöpft nasse Bogen und presst sie mit Leim zu Schreibpapier. Schneide mit dem Reisemesser Schreibfedern aus einem Kielbündel. Für Abschriften brauchst du Feder, Tintenfass, Bogen, Tinte und Einband. Der Mörser hilft bei Eisengallus-, Ruß-, Tang- und Schilftinte. Prüfe deinen Bezug mit `kette fehlt iron-gall-ink`.

## Ernte und Brauerei

### Siegel und Herkunft

1. Errichte `gebiet bau brauerei`. Jede Stadtbrauerei trägt den Namen ihres Sitzes. `rezepte brauerei` zeigt die eigene Rezeptgruppe. Ein Küchenauftrag verarbeitet kein Braurezept.
2. Plane `kette fehlt urkunde-zwergenmet`. Im Skriptorium werden Papier, Ruß, Schreibgummi und Bienenwachs mit Feder, Tintenfass, Mörser und Stempel zur gesiegelten Urkunde. `brauerei sockeln zwergenmet` setzt sie ein. Ein Wechsel gibt die bisherige Urkunde zurück. `brauerei entsockeln` leert den Sockel.
3. `brauen zwergenmet` braucht drei Honig, zwei Wasser, ein Gerstenmalz, eine Hefe und eine Glasflasche. Brau- und Gärfass bleiben erhalten. Nur wenn dein Sitz Eisenberg heißt und du dort dieses Rezept verwendest, entsteht **Eisenbergs Zwergenmet**. So ergeben sich in Raukamm **Raukammer Malzbier** und in Bruchtal **Bruchtals Hopfenbier**, jeweils erst nach dem entsprechenden Sud. Die Beispielsorte ist keine Vorgabe für den Ort.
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

Als Hautwechsler kannst du mit `wandel praegen orkhaut` eine rohe Haut für eine dauerhafte Identität verbrauchen. `menschenhaut` und `daemonenhaut` funktionieren ebenso. Alternativ bringt `wandel tauschen orkhaut` zwei Vorräte. `wandel archiv` zeigt bis zu 50 Identitäten. Im Spiegelhaus unter **Spionage und Spiegelwasser** siehst du die Namen und Gesichter. Beim Wechsel ändern sich der Anzeigename und das Porträt. Für Dämonenhaut zeigt das Porträt einen Dämon im Wirt. `wandel annehmen 1` kostet sechs Ausdauer. `wandel ablegen` bewahrt die Gestalt für später auf. Bei einer misslungenen Spionage wird nur die enttarnte Identität unbrauchbar. `wandel vergessen 1` entfernt sie unwiderruflich. Fähigkeiten, Herkunft, Eigentum und Fahndung bleiben an die Figur gebunden.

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

## Was zuerst ausprobieren?

- **Erkundung** – Mit `land` prüfst du den Ort. Im Wald kannst du ein Holzfällerlager bauen. Mit `beobachten` ergänzt du unter Tage dein Höhlenbuch. `bestiarium` zeigt das Feldbuch.
- **Geschichte** – `glocke classes` führt zur ersten Entscheidung in „Die versunkene Glocke“. `glocke alle` zeigt den Fortschritt. Jede der 18 Entscheidungen gilt einmal.
- **Handel und Zeit** – `handel` zeigt den örtlichen Markt. Die Geschäfte öffnen um 9 Uhr und schließen um 22 Uhr. Behalte unbekannte Funde bis zur nächsten Öffnung im Siedlungslager.
- **Darstellung** – **Javascript deaktivieren** schaltet die visuellen Effekte im Spiel ab. Die Spielbefehle bleiben verfügbar.
