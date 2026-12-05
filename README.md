# Simulationen für den Physikunterricht

Browserbasierte Simulationen für den Physikunterricht. Jede Simulation ist **eine einzige HTML-Datei**:
herunterladen (z. B. aus Teams oder Moodle) und per Doppelklick im Browser öffnen. Es ist keine Installation
und keine Internetverbindung nötig.

## Startseite

`index.html` ist die Startseite „NaWi zum Ausprobieren“ (Tafel & Heft mit einem Sonnensystem der Fächer). Mit GitHub Pages
ist sie unter `https://crakestone.github.io/nawisimulations/` erreichbar.

Jedes **Fach** ist ein Planet (Physik, Chemie, Biologie, Mathematik, Informatik, Geographie), jede Simulation ein Mond
ihres Fach-Planeten. Fächer ohne Simulation werden als „noch leer“ angezeigt. Ein Klick auf einen Planeten zeigt darunter
nur die Simulationen dieses Fachs.

**Neue Simulation eintragen:** In `index.html` in der Liste `SIMS` einen Eintrag ergänzen: Fach (`subject`, Pflicht),
Themengebiet innerhalb des Fachs (`topic`, optional, erscheint als Etikett auf der Karte), Titel, Dateipfad, Kurztext,
Schlagwörter. Ist nicht klar, in welches Fach eine neue Simulation gehört: nachfragen. Ein neues Fach kommt in die Liste
`SUBJECTS` und erscheint automatisch als neuer Planet; neue Themengebiete kommen in `TOPICS`.

## Übersicht

| Ordner | Simulation | Inhalt |
|---|---|---|
| `Stoßprozesse/` | `Stoss-Simulation.html` | Elastischer, plastischer (und teilelastischer) Stoß zweier Autos, gerade und schief |
| `Gravitation/` | `Gravitationslabor.html` | Gewicht & freier Fall auf neun Himmelskörpern (Waage, Fallturm mit Kugel und Feder, Lichtschranken), Gravitationsgesetz (zwei Körper, Cavendish-Drehwaage mit Lichtzeiger), Newtons Kanone (Satellitenbahnen bis Flucht- und Mondbahn, Energie), Keplersche Gesetze (Ellipse, Flächensatz, T² ~ a³, Massen von Sonne, Jupiter, Erde bestimmen), Gezeiten (Flutberge, Pegel, Spring- und Nippflut), Corioliskraft (Karussell aus zwei Kameras, Foucault-Pendel, Tiefdruckgebiet) |
| `Vektorfelder/` | `Feldlabor.html` | Elektrische, magnetische und Gravitationsfelder als strömende Teilchen, Feldlinien, Pfeile und Äquipotentiallinien; 51 Versuche, Baukasten, eigene Funktionen, 2D- und 3D-Ansicht |
| `Stromkreise/` | `Stromkreislabor.html` | Stromkreise bauen; Potenzial als Farbe, Höhe oder Elektronendruck; 12 Versuche, Messgeräte und Messspitzen |
| `Bandstruktur/` | `Bandstrukturlabor.html` | Freies Elektron, reziproker Raum und Brillouin-Zonen, Kronig-Penney, Bragg-Reflexion, Tight-Binding, Bänder füllen, Si und GaAs; Niveau „Studium“: SSH/Peierls, ebene Wellen, Phononen, Fermi-Flächen, Graphen & Chern-Zahl, sp³s*, Bloch-Oszillationen, Hofstadter |
| `Halbleiter/` | `Halbleiterlabor.html` | Bändermodell, Dotierung, innerer und äußerer Photoeffekt, pn-Übergang, Solarzelle, LED |
| `Quantenphysik/` | `Quantenlabor.html` | Photoeffekt, Spektren, Doppelspalt mit Einzelobjekten (mit Zeigermodell) und Mach-Zehnder-Interferometer mit Quantenradierer |
| `Quantenphysik/` | `Schroedingerlabor.html` | Lösungen der Schrödinger-Gleichung: Kasten (Messungen, Farbstoffe, Unschärfe), Schießverfahren, Potential-Baukasten, Wellenpaket (Tunneln, Resonanz), Überlagerung, Kristall (Bänder), 2D-Kasten und Wasserstoff-Orbitale in 3D, Stern-Gerlach |
| `Atommodelle/` | `Atomlabor.html` | Atommodelle chronologisch: Demokrit & Dalton (Teilen, Proportionen, Avogadro, Brownsche Bewegung), Thomson (e/m, Rosinenkuchen), Rutherford (Goldfolie, Bahnen, Instabilität), Bohr (Sprünge, Serien, Franck-Hertz, de Broglie), Sommerfeld (Ellipsen, Stern-Gerlach, Feinstruktur), Orbitalmodell (3D, Messung, Hybride, Überlagerung), Kugelwolken, Orbitale füllen für alle 118 Elemente |
| `Schall/` | `Schalllabor.html` | Schallwelle im Rohr (Teilchen, Druck, λ), 2D-Raum mit Reflexion, Absorption, Echo, Echolot, Beugung, Interferenz, Doppler; Nachhall nach Sabine mit Hörbeispielen |
| `Klang/` | `Klanglabor.html` | Saite (Monochord, Flageolett), Pfeife (offen/gedackt, Panflöte), Klangfarbe aus Teiltönen, Schwebung & Intervalle, Resonanz (Weinglas), Spektrum und Stimmgerät |
| `Wärme/` | `Waermetransportlabor.html` | Drei Wege der Wärme (Lagerfeuer, Quiz), Teilchen & Temperatur (Mischtemperatur), Wärmeleitung (Wachskugeln, Metall oder Holz anfassen), Wärmeströmung (2D-Strömung: Kochtopf, Zimmer, Kerze, Land-Seewind, Kühlschrank, See im Winter), Wärmestrahlung (Wärmebild, Planck-Spektrum), Absorption/Reflexion/Transmission (Dosen unter der Lampe, Glashaube), Treibhauseffekt, Thermoskanne und Hauswand |
| `Wärme/` | `Kalorimeterlabor.html` | Elektrisch heizen (c bestimmen, Wasserwert), Mischen (heißes Wasser, Metallkörper, Metall Y), Schmelzen & Verdampfen (Eis im Kalorimeter, Heizkurve Eis → Dampf), Anomalie des Wassers (Kolben mit Steigrohr, Hope’scher Versuch), Brennwert von Lebensmitteln – mit Waage, Stoppuhr, Messtabelle und Temperaturkurve |
| `Wärme/` | `Gaslabor.html` | Teilchenmodell (2D-Teilchensimulation mit Kolben, Heizplatte, Manometer, Geschwindigkeitsverteilung), Zusammendrücken (Boyle-Mariotte mit Spritze), Erwärmen & absoluter Nullpunkt (Gay-Lussac, Amontons), Zustandsänderungen im p-V-Diagramm (isotherm, isobar, isochor, adiabatisch, Kreisprozesse) |
| `Wärme/` | `Waermekraftmaschinenlabor.html` | Stirlingmotor (Schwungrad, Wärmequellen von Teelicht bis Eiswürfel, Generator, p-V-Schleife), Wirkungsgrad (Energieflussbild, Carnot-Grenze, echte Maschinen), Viertaktmotor (Otto/Diesel, Ventile, p-V-Diagramm, Verdichtung), Wärmepumpe & Kühlschrank (Kältemittelkreislauf, Leistungszahl) |
| `Klima/` | `Klimalabor.html` | Strahlungsbilanz & Treibhauseffekt (Licht- und Wärmeteilchen, CO₂- und Wasserdampfmoleküle, Energiebilanzmodell), Jahreszeiten & Klimazonen (Umlaufbahn, Erdachse, Taschenlampen-Effekt, Einstrahlung), Wetter (Wolken & Föhn mit Feuchtadiabate, Hoch & Tief mit Isobaren und Corioliskraft, Durchzug eines Tiefs mit Wetterstation), Wasserkreislauf (Tropfen verfolgen, Gletscher, Wald oder Beton), Meeresströmungen (Dichteversuch im Becken, Golfstrom und Stommel-Kipppunkt), Klimawandel (Zukunftspfade 1850–2200, Rückkopplungen, Meeresspiegel, Meereis, Restbudget), CO₂-Rechner |
| `Relativitätstheorie/` | `Relativitaetslabor.html` | Lichtuhr und Myonen, Gleichzeitigkeit, Längenkontraktion (Leiter-Garage), Geschwindigkeitsaddition, Zwillingsparadoxon, Raumzeit-Diagramm, Lichtmauer & E = mc², GPS, Doppler-Effekt; Wechsel des Bezugssystems |
| `Radioaktivität/` | `Radioaktivitaetslabor.html` | Atomkern & Isotope mit Periodensystem, Nuklidkarte (Z 0–118), Zerfallsarten, Zerfallsgesetz (Würfelmodell), Zerfallsreihen & Gleichgewicht, Strahlung messen & abschirmen, Nebelkammer, C-14-Datierung, Strahlung im Alltag (Österreich) |
| `Kernenergie/` | `Kernenergielabor.html` | Kernspaltung, Kettenreaktion, Kernreaktor (Fukushima/Tschernobyl-Szenario), Kernfusion (Tokamak, Lawson), Sonne, Energie aus Masse, Tschernobyl & Fukushima, Cäsium in Österreich; Reaktor und Fusion anschaulich oder mit Zahlen |
| `Enzyme/` | `Enzymlabor.html` | **Biologie:** Enzym und Substrat als Teilchen (Schlüssel-Schloss, Induced Fit), Aktivierungsenergie, Temperatur und pH mit Messreihen, Sättigungskurve (Michaelis-Menten), Hemmstoffe, Katalase-Versuch |
| `Stoffwechsel/` | `Stoffwechsellabor.html` | **Biologie:** Photosynthese im Chloroplasten (Lichtreaktion, Calvin-Zyklus, ¹⁸O-Markierung), Wasserpest-Versuch (begrenzende Faktoren), Engelmann-Versuch mit Absorptions- und Wirkungsspektrum, Zellatmung als Wasserkraftwerk (Gärung, Cyanid, Entkoppler), Hefe-Ballon-Versuch, Glasglocke nach Priestley |
| `Zellteilung/` | `Zellteilungslabor.html` | **Biologie:** Mitose und Meiose Schritt für Schritt (auch selbst ordnen und trennen), Vergleich, Vielfalt der Keimzellen und Geschwister, Nondisjunktion und Karyogramm-Rätsel, Zwiebelwurzelspitze mit Mitoseindex |
| `Vererbung/` | `Vererbungslabor.html` | **Biologie:** Erbsengarten (P, F1, F2, Rückkreuzung, Klassenstatistik), Kreuzungsschema zum Selbstausfüllen (ein/zwei Merkmale, Blutgruppen), Zufall und Chi-Quadrat, Fantasiewesen züchten mit Zuchtauftrag und Testkreuzung, Detektiv-Rätsel, Stammbaumanalyse |
| `Mathematik/` | `Trigonometrielabor.html` | **Mathematik:** Einheitskreis (sin, cos, tan, Vorzeichen, Symmetrien, Bogenmaß, exakte Werte), vom Kreis zur Kurve (Gleichungen sin x = k), rechtwinkeliges Dreieck mit Sachaufgaben und Aufgabengenerator, Sinusfunktion a · sin(b(x − c)) + d mit Rätsel und Ton, Sinus- und Kosinussatz mit Vermessung |
| `Mathematik/` | `Aenderungslabor.html` | **Mathematik:** absolute und relative Änderung (Säulen mit 10-%-Stücken, Vergleich, Prozent-Falle, Zinseszins), mittlere Änderungsrate mit Sekante und Ersatzbewegung, selbst fahren (Tacho, Radar, Section Control, Graph nachfahren), momentane Änderungsrate mit h → 0 und Lupe, Ableitungsfunktion mit „erst skizzieren, dann aufdecken“, eigene Funktion frei eingeben und untersuchen |
| `Informatik/` | `Binaerlabor.html` | **Informatik:** Zahlensysteme (Bits, Hex, Oktal, Divisionsverfahren, Rätsel), Logikgatter mit Wahrheitstafeln (DIN/US, Schaltermodell, Tafel ausfüllen, geheimes Gatter), Schaltungsbaukasten mit automatischer Wahrheitstafel und Aufgaben, Halb-/Volladdierer und Addierwerk, Zweierkomplement und Subtrahierwerk, schriftliches Rechnen im Zweiersystem |

## Stoßprozesse – Stoss-Simulation.html

- Zwei Autos mit einstellbarer Masse und Geschwindigkeit, wählbar als **Modellautos (Labor)**
  (0,1–5 kg, m/s) oder **echte Fahrzeuge** (500–40 000 kg, km/h; vom Kleinwagen bis zum LKW).
- **Gerader Stoß** (Ansicht von der Seite und von oben) oder **schiefer Stoß** mit einstellbarem
  Stoßwinkel (z. B. Kreuzungsunfall unter 90°).
- **Stoßart als Spektrum:** Schieberegler „Umgewandelte Energie“ von 0 % (elastisch) bis 100 % (plastisch);
  dazwischen teilelastisch. Auf „Anspruchsvoll“ wird zusätzlich die Stoßzahl k = √(1 − Anteil) angezeigt.
- **Drei Niveaustufen** für die Anzeige:
  - *Einfach:* Geschwindigkeit und Impuls mit Richtungspfeilen, Gesamtimpuls, einfacher Rechenweg.
  - *Mittel:* zusätzlich Bewegungsenergie, Energieverlust und die Stoßformeln mit eingesetzten Zahlen.
  - *Anspruchsvoll:* Komponenten, Schwerpunktgeschwindigkeit, Stoßzahl, reduzierte Masse,
    Schwerpunkt-Anzeige und Schwerpunktsystem.
- **Zeit-Diagramme:** v‑t, p‑t, E‑t und x‑t, die mit der Animation mitlaufen.
- Impulsdiagramm (Pfeiladdition), Energiebalken, automatische Beobachtungen.
- **Großansicht** für den Beamer: nur die Animation (auf Wunsch mit Diagramm) im Vollbild,
  mit einer Zeile mit den wichtigsten Werten. Taste G.
- **Übungsmodus:** Die Ergebnisse bleiben verborgen, bis man sie aufdeckt.
- Zeitlupe, Zeitregler, „beim Stoß anhalten“, Vollbild für den Beamer.
  Tasten: Leertaste = Start/Pause, R = zurück, G = Großansicht.

Modell: Die Fahrzeuge werden wie Massepunkte behandelt (zentraler Stoß, keine Reibung, keine Drehung).
Gerechnet wird exakt mit Impulserhaltung und der Stoßzahl k: v' = (1 + k)·v_S − k·v.

## Vektorfelder – Feldlabor.html

- Darstellung wie bei *Fieldplay*: Tausende Teilchen strömen mit dem Feld. Dazu lassen sich **Feldlinien**,
  **Pfeile**, **Äquipotentiallinien** und **Achsen** zuschalten.
- **51 fertige Versuche** mit Vorschaubild, Erklärung und Frage für den Unterricht: Elektrisch, Magnetisch,
  Gravitation und Mathe & Strömung (Phasenraum, Räuber-Beute, Zylinderumströmung …), dazu Versuche speziell für 3D (Dipol im Raum, Potentialgebirge, Gravitationstrichter, Elektron in der Spule).
  Antippen lädt einen Versuch. Zieht man die Kachel ins Feld, wird er zum bestehenden Feld **hinzugefügt** (Superposition).
- **Baukasten:** Ladungen, Stab- und Hufeisenmagnet, Stromleiter, Spule, Kondensator, Metallkugel, Planeten,
  Hohlkugel, Kompass und Messsonde per Drag & Drop. Ein angetipptes Objekt zeigt Regler für Stärke, Größe und Drehung.
- **Probekörper** (Testladung, Elektron, Satellit) bewegen sich im Feld und zeichnen ihre Bahn.
  Die Startgeschwindigkeit stellt man über die Pfeilspitze ein.
- **Eigene Funktion** in Schulschreibweise: `Fx = -y`, `Fy = x` oder ein Potential `φ = x^2 + y^2`.
  Dazu kommen homogene Zusatzfelder (E, g, B senkrecht zur Ebene) und ein mitrotierendes Bezugssystem (Lagrange-Punkte).
- **Spule, Leiterschleife und Helmholtz-Spulenpaar** werden räumlich nach Biot-Savart berechnet.
  In 2D sieht man den Schnitt durch die Achse, in 3D die Windungen bzw. den Ring
  und z. B. die Schraubenbahn eines Elektrons in der Spule.
- **2D / 3D umschaltbar** (oben rechts):
  - *Raumfeld:* Ladungen, Magnete und Planeten liegen im Raum; Feldlinien und Teilchen laufen in alle Richtungen.
    Objekte lassen sich auch in die Höhe verschieben (Regler „Höhe z“ oder Alt + Ziehen).
    Die 2D-Ansicht ist der Schnitt durch die Grundebene z = 0.
  - *Landschaft:* das Potential als Gebirge bzw. Gummituch (Gravitationstrichter, Potentialberge und -täler,
    Lagrange-Punkte); Teilchen und Probekörper laufen darauf bergab.
  - Kamera: Ziehen dreht, Shift oder rechte Maustaste verschiebt, Mausrad bzw. zwei Finger zoomen;
    „Drehen“ lässt die Szene langsam kreisen. Eigene Funktionen können in 3D zusätzlich `Fz(x, y, z)` haben.
- Heller Hintergrund für den Beamer, Vollbild. Tasten: Leertaste = Pause, Entf = Objekt löschen.

Modell: relative Einheiten (k = G = 1). Magnete werden als zwei Pole berechnet. Kondensatorplatten und
gerade Stromleiter werden im Querschnitt gerechnet (senkrecht zur Bildebene unendlich lang, im 3D-Raumfeld daher als lange senkrechte Leiter bzw. Platten dargestellt).

## Stromkreise – Stromkreislabor.html

Ziel: Die Spannung als **Potenzialdifferenz** sichtbar machen – die häufigste Fehlvorstellung ist, dass Spannung eine
Eigenschaft des Stroms sei.

- **Baukasten auf einem Steckbrett:** Kabel (von Punkt zu Punkt zeichnen), Batterie, Lämpchen, Widerstand, Schalter,
  Strom- und Spannungsmessgerät aus der Leiste aufs Brett ziehen. Antippen öffnet die Einstellungen (Spannung, Widerstand,
  Umdrehen, Entfernen); zurück auf die Leiste ziehen löscht. Rückgängig mit Strg+Z.
- **Drei Ansichten:**
  - *Farbe:* Jedes Kabel hat die Farbe seines Potenzials (blau = Minuspol, rot = Pluspol). Eine Spannung ist ein
    Farbunterschied. Über einem Kabel zeigt die Maus das Potenzial an.
  - *Höhe:* Höhenmodell in Schrägansicht – die Batterie hebt die Ladungen an, im Lämpchen rollen sie hinunter.
  - *Elektronengas:* Frankfurter Elektronengasmodell – viele Elektronen (hoher Druck) am Minuspol, wenige am Pluspol;
    Lämpchen und Widerstände als Engstellen.
- **Messspitzen:** zwei frei bewegliche Spitzen messen die Spannung zwischen beliebigen Punkten (z. B. am offenen Schalter).
- **12 Versuche** mit Frage und Erklärung: einfacher Stromkreis, Batterie ohne Lämpchen, offener Schalter, Reihe, parallel,
  überbrücktes Lämpchen, Kurzschluss, gemischte Schaltung, Spannungsteiler, zwei Batterien, „Wird Strom verbraucht?“, leerer Baukasten.
- **Drei Niveaustufen:** *Einfach* ohne Zahlenwerte an Bauteilen; *Mittel* mit U und I an den Bauteilen und U = R·I;
  *Anspruchsvoll* zusätzlich Leistung, Knotenregel (Maus auf einen Knoten) und Innenwiderstand der Batterie.
- Lämpchen brennen bei zu hoher Leistung durch, ein Kurzschluss wird gemeldet.

Modell: Knotenpotenzialverfahren; Kabel 0,0001 Ω, Lämpchen als ohmsche Widerstände (Helligkeit ∝ Leistung),
Batterie mit sehr kleinem Innenwiderstand und Strombegrenzung bei Kurzschluss (20 A). Bezugspunkt φ = 0 ist der Minuspol.

## Quantenphysik – Quantenlabor.html

Vier Stationen (oben umschaltbar, auch direkt über `#photoeffekt`, `#spektren`, `#doppelspalt`, `#interferometer`),
jeweils mit Aufträgen und Erklärungen:

- **Photoeffekt:** Lampe mit einstellbarer Wellenlänge (200–800 nm) und Helligkeit, sechs Metalle, Photonen und
  herausgelöste Elektronen, Energiediagramm (Photonenenergie, Austrittsarbeit, Bewegungsenergie). Ab *Mittel*:
  Gegenspannung. *Anspruchsvoll:* Messpunkte speichern, Ausgleichsgerade, Bestimmung von h, Grenzfrequenz und W.
- **Spektren:** Leuchtröhren (H, He, Na, Hg, Ne) und Absorption (weißes Licht durch Gas). Beim Wasserstoff ein
  Energieniveauschema zum Antippen: Das Elektron fällt zurück und sendet Photonen aus (Lyman im UV, Balmer sichtbar,
  Paschen im IR). Rätselgas mit Vergleichsspektren.
- **Doppelspalt:** Photonen (400–700 nm) oder Elektronen (2–50 kV, λ = h/p) einzeln oder in großer Zahl; Schirm mit
  Einschlägen, Histogramm und Wahrscheinlichkeitskurve; einen Spalt schließen; Welcher-Weg-Detektor. Ab *Mittel*:
  Zeigermodell für einen antippbaren Punkt am Schirm.
- **Interferometer (Mach-Zehnder):** einzelne Photonen oder Laserlicht, Glasplatte als Phasenschieber, Wege blockieren,
  zweiten Strahlteiler entfernen, Zähler mit berechneter Wahrscheinlichkeit, Zeiger an den Detektoren. *Anspruchsvoll:*
  Polarisationsfilter (Weginformation) und 45°-Filter als Quantenradierer.

Modell: Austrittsarbeiten Cs 2,14 · K 2,29 · Na 2,36 · Zn 4,33 · Cu 4,65 · Pt 5,65 eV; Doppelspalt mit
I ∝ cos²(π d sinθ/λ)·sinc²(π b sinθ/λ) und Abstand 1 m; Interferometer mit Strahlteiler-Amplituden 1/√2 und i/√2,
Photonen unter 45° polarisiert. Die Stromstärke am Photoeffekt ist schematisch (ein Elektron je absorbiertem Photon).

## Relativitätstheorie – Relativitaetslabor.html

Neun Stationen (auch direkt über `#lichtuhr`, `#gleichzeitigkeit`, `#laengenkontraktion`, `#geschwindigkeiten`, `#zwillinge`,
`#raumzeit`, `#lichtmauer`, `#gps`, `#doppler`), jeweils mit Aufträgen, Erklärungen und drei Niveaustufen.

- **Sicht wechseln:** Über der Szene schaltet „Sicht von: Bahnsteig | Zug“ (bzw. Erde | Rakete, Garage | Leiter …) das
  Bezugssystem um. Die Szene geht dabei fließend in die andere Sicht über (Lorentz-Transformation). Taste B wechselt die Sicht.
- **Welt:** „Echte Welt“ oder Gedankenwelt mit c = 20 km/h (wie bei Mr Tompkins): Geschwindigkeiten und Zeiten werden in
  Alltagsgrößen angezeigt.
- **Lichtuhr:** zwei Lichtuhren (Bahnsteig, Zug) mit Lichtspur im Zickzack und Tick-Zählern; ab *Mittel* γ und Dreieck nach
  Pythagoras, *Anspruchsvoll* mit Herleitung. Szene **Myonen**: Schauer aus 500 Myonen in 15 km Höhe, Zerfall nach der
  Eigenzeit, Vergleich mit klassischer Rechnung; in der Sicht der Myonen ist die Atmosphäre verkürzt.
- **Gleichzeitigkeit:** Einsteins Zug mit zwei Blitzen, Lichtkreisen, Brandflecken und Lämpchen bei Paula (Bahnsteig) und
  Toni (Zug); Blitze gleichzeitig für Bahnsteig oder Zug; ab *Mittel* synchronisierte Uhren und Minkowski-Diagramm.
- **Längenkontraktion:** Zug und Tunnel gleicher Ruhelänge mit Maßstäben; *Anspruchsvoll:* Leiter-Garage-Paradoxon mit Toren.
- **Geschwindigkeiten:** Rakete schießt Kugel oder Lichtblitz; Alltagsregel und Einstein nebeneinander, Diagramm u(v),
  *Anspruchsvoll:* Stufenrakete und Rapidität.
- **Zwillinge:** Reise mit einstellbarer Geschwindigkeit und Entfernung, Geburtstagsgrüße als Lichtsignale, Alter beider
  Zwillinge, Sicht der Hin- und Rückflug-Rakete; Minkowski-Diagramm mit Gleichzeitigkeitslinien und „Sprung“ beim Umkehren.
- **Raumzeit:** Ereignisse ins Minkowski-Diagramm setzen und ziehen, System S′ mit einstellbarer Geschwindigkeit,
  Lichtkegel, Koordinaten in S und S′, zeitartig/raumartig/lichtartig, Gitter von S′, Eichhyperbeln, „Jetzt“-Linie.
- **Lichtmauer & E = mc²:** Elektron (Myon, Proton) mit 1 keV bis 10 TeV; Rennen gegen das Licht auf 8,4 m (wie bei
  Bertozzi 1964), Geschwindigkeit über der Energie klassisch und relativistisch, Energie und Impuls, E = mc² mit Haushalten.
- **GPS:** Satellitenuhr in einstellbarer Höhe (ISS, GPS, Galileo, geostationär); SRT und ART einzeln schaltbar,
  Positionsfehler im Navi, Gangunterschied über der Höhe; *Anspruchsvoll:* Verstimmung ab Werk.
- **Doppler-Effekt:** Rakete sendet Licht wählbarer Farbe, Wellenberge als Kreise, Farben bei den Personen vorne und hinten;
  Vergleich ohne Zeitdilatation; *Anspruchsvoll:* transversaler Doppler-Effekt.

Modell: Rechnung mit c = 1. Die Szenen sind als Weltlinien im Bahnsteig- bzw. Erdsystem beschrieben und werden für die
Anzeige exakt in das gewählte Bezugssystem transformiert. Myonen: mittlere Lebensdauer 2,197 µs. GPS: GM = 3,986·10¹⁴ m³/s²,
R = 6371 km, Kreisbahn, Erddrehung vernachlässigt (GPS: −7,2 µs + 45,7 µs = +38,5 µs pro Tag).
Doppler: λ = γ·λ₀·(1 − β·cos θ) mit dem Winkel beim Aussenden.

## Halbleiter – Halbleiterlabor.html

Sechs Stationen (auch direkt über `#baender`, `#dotierung`, `#photoeffekt`, `#diode`, `#solarzelle`, `#led`), jeweils mit
Aufträgen, Erklärungen und drei Niveaustufen:

- **Bänder:** Energieniveaus von 1, 2, … sehr vielen Atomen spalten bei kleinem Abstand zu Bändern auf (Tight-Binding-Schema).
  Kristall aus Kupfer, Germanium, Silizium, Galliumarsenid oder Diamant mit Valenz- und Leitungsband, Temperatur,
  angelegter Spannung und Licht (Fotoleitung). Spezifischer Widerstand über der Temperatur (logarithmisch).
- **Dotierung:** Siliziumgitter mit Bindungselektronen neben dem Bändermodell; Phosphor (Donator, fünftes Elektron) und
  Bor (Akzeptor, Lochwanderung durch springende Elektronen), Eigenleitung bei hoher Temperatur, Drift im Feld, Fermi-Niveau.
- **Photoeffekt außen & innen:** dasselbe Licht (200–2000 nm) auf ein Metall und einen Halbleiter im selben Energiemaßstab;
  Austrittsarbeit gegen Bandlücke, Thermalisierung, Fotowiderstand (z. B. CdS).
- **Diode:** p- und n-Gebiet mit Löchern, Elektronen und ortsfesten Ionen; Raumladungszone, die mit der Spannung schmaler
  oder breiter wird; Bandverbiegung mit Fermi-Niveaus; Stromkreis mit Lämpchen; Kennlinie nach Shockley (Si und Ge).
- **Solarzelle:** Querschnitt mit logarithmischer Tiefe, Photonen aus dem Sonnenspektrum oder einfarbig, Eindringtiefe je
  nach Wellenlänge, Trennung der Ladungsträger, Ventilator als Verbraucher; Kennlinie mit Leistungskurve, MPP und
  Widerstandsgerade; Verlustbilanz; Temperatur; Modul mit bis zu 60 Zellen; Wirkungsgrad je nach Bandlücke.
  Materialien: Si, CIGS, GaAs, CdTe, Perowskit, Ge.
- **LED:** Stromkreis mit Vorwiderstand (oder ohne – dann brennt sie durch), Rekombination im Bändermodell, Spektrum,
  sieben Farben und weiße LED; *Anspruchsvoll:* Bestimmung von h aus Schwellspannung und Frequenz.

Modell der Solarzelle: Sonnenspektrum als Schwarzer Strahler (5778 K) auf die Bestrahlungsstärke skaliert,
Quantenausbeute 90 %, Zellfläche 100 cm², Diodengleichung mit I₀ ∝ e^(−E_g/kT), so kalibriert, dass Silizium bei 25 °C
U_oc = 0,63 V hat (Si: η ≈ 19 %, Füllfaktor 0,83, −1,6 mV/K). Eigenleitungsdichte n_i = √(N_C·N_V)·(T/300 K)^1,5·e^(−E_g/2kT).
Die Zahl der gezeichneten thermischen Ladungsträger ist logarithmisch skaliert.

## Bandstruktur – Bandstrukturlabor.html

Sieben Stationen (auch direkt über `#freies-elektron`, `#reziproker-raum`, `#kristallpotential`, `#bragg`, `#atome-band`,
`#baender-fuellen`, `#si-gaas`), jeweils mit Aufträgen, Erklärungen und drei Niveaustufen:

- **Freies Elektron:** Parabel E = ħ²k²/(2m) mit den erlaubten Zuständen k = 2πn/(N·a) im Ring aus N Atomen; laufende Welle.
- **Reziproker Raum:** 2D-Gitter (quadratisch, rechteckig, hexagonal, schiefwinklig, frei einstellbar) neben dem reziproken
  Gitter; Gitterebenen zu einem angetippten Punkt G (d = 2π/|G|); Brillouin-Zonen 1–4 eingefärbt, Konstruktion über
  Mittelsenkrechten; Elektronenwelle k zum Ziehen mit Anzeige der Bragg-Bedingung |k| = |k − G|; Beugungsbild.
- **Kristallpotential:** Kronig-Penney-Modell exakt gelöst; Potential mit den erlaubten Energiebereichen; E(k) im erweiterten,
  reduzierten und periodischen Zonenschema; Vergleich mit dem freien Elektron; Zustandsdichte.
- **Bragg:** fast freie Elektronen an der Zonengrenze; Mischung aus hin- und rücklaufender Welle, stehende Wellen mit
  |ψ|² bei den Rümpfen (unteres Band) bzw. dazwischen (oberes Band); Lücke 2|U|; Gruppengeschwindigkeit.
- **Atome → Band:** Tight-Binding mit s- und p-Orbitalen, E(k) = E₀ − 2t·cos(ka), Bloch-Summe der Orbitale (bindend/antibindend),
  Niveauschema 1 Atom → N Atome, Bandbreite über den Atomabstand.
- **Bänder füllen:** 1–4 Elektronen pro Atom; besetzte Zustände, Fermi-Energie, Zustandsdichte; Metall/Halbleiter/Isolator;
  angelegte Spannung verschiebt die Besetzung (volles Band → kein Strom); Fermi-Dirac bei Temperatur.
- **Si & GaAs:** drehbare 1. Brillouin-Zone des fcc-Gitters (Oktaederstumpf) mit Γ, X, L, K; vereinfachte Bandstrukturen
  entlang L–Γ–X mit Energien nach Messwerten; Photonabsorption direkt (GaAs) bzw. mit Phonon (Si); effektive Masse.

Modell: ħ²/(2m_e) = 0,0381 eV·nm², Gitterkonstante der 1D-Modelle a = 0,4 nm.

### Niveau „Studium“

Das vierte Niveau schaltet eine zweite Reihe mit neun Stationen für Lehramts- und Physikstudium frei (auch direkt über
`#zwei-atome`, `#ebene-wellen`, `#phononen`, `#fermi-flaeche`, `#graphen-topologie`, `#sp3s`, `#bloch-oszillationen`,
`#hofstadter`, `#fermi-3d`; ein solcher Link stellt das Niveau automatisch ein). Alle Stationen rechnen numerisch mit einem eingebauten
Eigenwertlöser (Householder + QL, hermitesche Matrizen über die reelle 2n-Darstellung):

- **2 Atome pro Zelle:** ionische Lücke |ε_A − ε_B|, Dimerisierung (SSH) mit Lücke 2|t₁ − t₂|, endliche Kette exakt
  diagonalisiert, topologische Randzustände bei E = 0, Windungszahl von d(k), Unordnung in t (chiral) oder ε, Peierls-Energie E(δ).
- **Ebene Wellen:** zentrale Gleichung H_GG′ = ħ²(k+G)²/2m·δ + U_(G−G′) mit 3–31 ebenen Wellen; Kosinus, ein/zwei Gauß-Atome,
  Kronig-Penney mit exakter Lösung zum Vergleich; gemessene Lücken gegen 2|U_G|, Strukturfaktor, Konvergenz, ψ_k und u_k.
- **Phononen:** zweiatomige Kette (Massen in u, Federn in N/m), akustischer und optischer Zweig, animierte Schwingung,
  Zustandsdichte mit van-Hove-Singularitäten, Schallgeschwindigkeit, Wärmekapazität C_V(T) aus der Zustandsdichte.
- **Fermi-Fläche:** Quadrat-, Dreiecks- und Kagome-Gitter (Tight-Binding, t′), Farbkarte E(k) mit Fermi-Fläche (marching squares),
  Bänder entlang Hochsymmetriewegen, Zustandsdichte, Füllung, Geschwindigkeit ∇E/ħ, Nesting, Lifshitz-Übergang, flaches Band.
- **Graphen & Topologie:** Dirac-Kegel in 3D, Sublattice-Masse (hBN), Haldane-Modell, Berry-Krümmung und Chern-Zahl
  (Fukui-Hatsugai-Suzuki, 60×60), Phasendiagramm, Zickzack-Nanoband mit Randzuständen.
- **sp³s*-Bänder:** Tight-Binding nach Vogl, Hjalmarson & Dow (1983) für Si, Ge, Diamant, GaAs, AlAs und AlₓGa₁₋ₓAs:
  zehn Bänder entlang L–Γ–X–U|K–Γ, Färbung nach Atom oder Orbital, (projizierte) Zustandsdichte, Absorption aus der
  kombinierten Zustandsdichte, effektive Massen, Verspannung (Harrison d⁻²), 10×10-Hamilton-Matrix bei wählbarem k.
  Ergebnisse: Si 1,17 eV indirekt bei 0,73·X, Ge 0,77 eV an L, GaAs 1,55 eV direkt, Γ-X-Übergang in AlGaAs bei x ≈ 0,4.
- **Bloch-Oszillationen:** exakte Zeitentwicklung eines Wellenpakets in einer Kette aus 161 Quantentöpfen (a = 10 nm) im Feld,
  gekipptes Band, Orts-Zeit-Bild mit halbklassischer Bahn, k(t), Wannier-Stark-Leiter, Esaki-Tsu-Driftgeschwindigkeit.
- **3D-Fermi-Flächen:** fast freie Elektronen mit Pseudopotential (27 ebene Wellen, zwei Fourier-Komponenten) für Na, K, Li,
  Cu, Ag, Au, Al, Pb oder frei wählbar (sc/bcc/fcc, Z = 1–4) sowie Tight-Binding mit Füllung; Isoflächen per Marching
  Tetrahedra, WebGL-Darstellung in der 1. Zone oder periodisch, gefärbt nach Fermi-Geschwindigkeit oder Zone; Schnitt senkrecht
  zu B ∥ [001]/[110]/[111], Bahnfläche und de-Haas-van-Alphen-Frequenz F = ħA/(2πe) gegen die Lage, Extremalbahnen, offene Bahnen.
  Kupfer mit U₁₁₁ = −3,8 eV: Hals 2,18 kT, Bauch ≈ 59–62 kT.
- **Hofstadter:** Schmetterling aus der Harper-Gleichung (Bandkanten über die Chambers-Relation, q ≤ 48), Lücken nach
  Hall-Leitwert gefärbt (Diophantische Gleichung, TKNN), Landau-Niveaus, Teilbänder E(kₓ) mit Chern-Zahlen.

## Schall – Schalllabor.html

Drei Bereiche (auch direkt über `#welle`, `#raum`, `#hall`):

- **Schallwelle (Rohr):** Lautsprecher, Luftteilchen (drei markiert), Druckfarben, Druck- und Auslenkungskurve, Wellenlänge;
  Dauerton, Tonpuls oder Knall; Stoff (Luft mit Temperatur, Helium, Wasser, Stahl) und Rohrende (Wand, Holz, Vorhang,
  Schaumstoff, offen). Verschiebbares Mikrofon mit Laufzeitmessung; mit Ton hört man, was am Mikrofon ankommt. 9 Versuche.
- **Raum:** 2D-Wellensimulation (Wellengleichung auf einem Gitter) mit Wänden aus Beton, Holz, Vorhang, Schaumstoff, Fels;
  Werkzeuge Klatschen, Lautsprecher (auch gerichtet, gegenphasig, bewegt), Mikrofone (Pegel, Frequenz, Ankunftszeiten),
  Wände zeichnen. Ansicht Druck oder Lautstärke. 15 Versuche: Schallgeschwindigkeit, Reflexionsgesetz, Echo, Echolot,
  Absorption, Hallraum, Flüstergewölbe, Parabolspiegel, Beugung, Lärmschutzwand, Interferenz/Antischall, stehende Welle,
  Doppler-Effekt und Überschall.
- **Nachhall:** Sabine-Formel je Oktavband (125 Hz–4 kHz) mit Flächen, Materialien, Personen und Möbeln; Richtwert nach
  DIN 18041; Raumskizze, Nachhallzeit je Tonhöhe, Abklingkurve; Klatschen, Silben und Melodie mit berechnetem Nachhall.

Modell: Die Raum-Simulation ist zweidimensional (Pegelabnahme 3 dB statt 6 dB pro Abstandsverdopplung), Wände reflektieren
über eine Wandimpedanz aus dem Absorptionsgrad α.

## Klang – Klanglabor.html

Sechs Stationen (auch direkt über `#saite`, `#pfeife`, `#farbe`, `#schwebung`, `#resonanz`, `#spektrum`), drei Niveaustufen:

- **Saite:** Saite mit der Maus ziehen und loslassen; Teiltöne einzeln und als Spektrum; Zupfstelle, Länge, Spannkraft,
  Saitenart; zupfen, anschlagen, streichen; Flageolett (Finger auf 1/2 … 1/5); Monochord mit Teilungen (Oktave, Quinte …).
- **Pfeife:** offene und gedackte Pfeife mit stehender Welle (Teilchen, Druck, Knoten), Schwingungsformen 1–5,
  mögliche Teiltöne; Temperatur; Panflöte in C-Dur zum Antippen.
- **Klangfarbe:** 16 Teiltöne zum Ziehen, Wellenform, Tastatur; Vorlagen (Flöte, Klarinette, Oboe, Geige, Trompete, Orgel,
  Rechteck, Sägezahn, Dreieck); Phasen würfeln; fehlender Grundton; Hörrätsel.
- **Schwebung & Intervalle:** Schwebung zweier Töne, Instrument nach Gehör stimmen; 13 Intervalle rein und temperiert
  mit Lissajous-Figur und zusammenfallenden Teiltönen.
- **Resonanz:** angetriebenes Federpendel mit Resonanzkurve (Durchlauf, Messpunkte, Dämpfung), Phase; Weinglas, das bei
  der Eigenfrequenz zerbricht.
- **Spektrum:** Spektrogramm, Spektrum, Stimmgerät mit Cent-Anzeige; Mikrofon (auf der Website bzw. heruntergeladen),
  Audiodatei oder Beispielklänge (Instrumente, Vokale mit Formanten, Akkord, Glissando, Rauschen).

Modell: Töne werden additiv aus Sinustönen erzeugt (Web Audio). Saite ideal ohne Inharmonizität,
Pfeifen ohne Mündungskorrektur, Instrumentenspektren vereinfacht.

## Wärme – Waermetransportlabor.html

Acht Stationen (auch direkt über `#ueberblick`, `#teilchen`, `#leitung`, `#stroemung`, `#strahlung`, `#oberflaechen`, `#treibhaus`, `#daemmen`),
jeweils mit Aufträgen, Erklärungen und drei Niveaustufen. Schwerpunkt: qualitatives Verständnis für die Unterstufe, Zahlen und Formeln ab *Mittel*.

- **Drei Wege:** Lagerfeuer mit Grillspieß (Leitung), aufsteigender heißer Luft (Strömung) und Strahlung zum Gesicht; einzeln zeigbar,
  Gedankenversuch „luftleerer Raum“; Zuordnungsquiz mit zehn Alltagsbeispielen.
- **Temperatur & Teilchen:** zwei Körper (Kupfer, Aluminium, Eisen, Blei, Glas, Wasser) mit zitternden Teilchen zusammenschieben;
  Wärmepfeil von warm nach kalt („Kälte fließt nicht“), Styroporplatte dazwischen; ab *Mittel* Masse und Mischtemperatur, *Anspruchsvoll* übertragene Wärme.
- **Wärmeleitung:** drei Stäbe (Kupfer, Aluminium, Messing, Stahl, Edelstahl, Glas, Holz, PVC) in heißem Wasser, Flamme oder Eiswasser;
  Wachskugeln fallen bei 55 °C ab; Temperatur zum Abtasten, Temperaturprofil und Wärmestrom. **Anfassen:** sieben Gegenstände gleicher Temperatur
  mit der Hand berühren – Kontakttemperatur der Haut (Metall fühlt sich kalt an, Sauna, Winter).
- **Wärmeströmung:** 2D-Strömungssimulation mit Temperaturfarben, Schwebeteilchen, Pfeilen und Tinte bzw. Rauch zum Antippen.
  Versuche: Kochtopf (Kaliumpermanganat-Kristall), Zimmer mit Heizkörper (unter dem Fenster oder an der Innenwand, Fenster gekippt),
  Kerze im Raum, Land und Meer bei Tag und Nacht, Kühlschrank, See im Winter (Anomalie des Wassers, Gedankenversuch ohne Anomalie).
- **Wärmestrahlung:** Eiswürfel, Mensch, Tee, Herdplatte, glühendes Eisen, Glühdraht, Sonne; Ansicht Auge (dunkler Raum, Glühfarbe) oder
  Wärmebildkamera; Wellen werden mit der Temperatur kürzer; ab *Mittel* Planck-Spektrum mit sichtbarem Bereich, λ<sub>max</sub>, Kurven merken;
  *Anspruchsvoll* M = εσT⁴ und Emissionsgrad.
- **Absorbieren & Reflektieren:** drei Dosen (schwarz, weiß, Alu, rot) unter einer Lampe, wahlweise mit Glashaube oder Klarsichtfolie;
  Lichtteilchen werden absorbiert, reflektiert oder durchgelassen; Temperaturkurven; Abkühlen mit heißem Wasser (Kirchhoff);
  Woods Versuch Glas gegen Folie.
- **Treibhauseffekt:** Sonnenlicht- und Wärmestrahlungsteilchen, CO₂- und H₂O-Moleküle, die Infrarot schlucken und in alle Richtungen
  wieder aussenden; CO₂ 100–1200 ppm (Eiszeit, 1850, heute, doppelt), Albedo der Oberfläche, Wolken; Gleichgewichtskurve und Strahlungsbilanz.
- **Dämmen:** Thermoskanne aus Becher, Doppelwand, Vakuum, Verspiegelung, Deckel und Wollpullover bauen; heißer Tee oder Eiswürfel;
  Anteile von Leitung, Strömung und Strahlung; Abkühlkurven über 12 Stunden. **Hauswand:** Ziegel, Vollziegel, Beton oder Holz mit Styropor,
  Fenster; Temperaturverlauf im Schnitt, Schimmelgefahr, Wärmebild des Hauses, U-Wert und Heizenergie pro Jahr.

Modell: Wärmeleitung explizit nach Fourier mit Wärmeverlust an die Luft (h = 10 W/(m²·K)); Kontakttemperatur mit b = √(λρc).
Strömung: inkompressibles Fluid mit Boussinesq-Auftrieb (semi-Lagrange, Druckprojektion), nur qualitativ. Treibhauseffekt: Einschicht-Modell,
ε(CO₂) logarithmisch, 3 °C pro CO₂-Verdopplung, −18,6 °C ohne Treibhausgase. Dosen und Thermoskanne: Wärmeleitwerte (Strömung h = 6 W/(m²·K),
Strahlung nach σT⁴); Eis mit Schmelzwärme. Hauswand: U = 1/(R<sub>si</sub> + Σ d/λ + R<sub>se</sub>), 3400 Heizgradtage.

## Wärme – Kalorimeterlabor.html

Virtueller Labortisch zum Messen wie im echten Versuch: Waage mit Tara, Kalorimeter mit Deckel und Rührer, Netzgerät mit
Spannungs- und Strommessung (Stufe *Einfach*: Leistung und Energiezähler), Thermometer mit Ansprechzeit und Ablesegenauigkeit 0,1 °C,
Stoppuhr, Messtabelle (von Hand oder automatisch, zum Kopieren nach Excel/GeoGebra) und laufende Temperaturkurve. Zeitraffer.
Die Schüler:innen rechnen selbst; unter „Auswertung“ können sie ihr Ergebnis prüfen oder die Lösung anzeigen.
Stationen auch direkt über `#heizen`, `#mischen`, `#latent`, `#anomalie`, `#brennwert`.

- **Elektrisch heizen:** Wasser, Speiseöl, Ethanol, Glycerin oder „Flüssigkeit X“ (zufällig: Ethylenglykol, Methanol, Paraffinöl
  oder Salzwasser) abwiegen und mit der Heizspirale erwärmen; c = U·I·t/(m·ΔT). Realistische Effekte: Wasserwert des Kalorimeters
  (80 J/K), Wärmeverluste (ohne Deckel mehr, Verdunstung), Schichtung ohne Rühren, Nachheizen der Spirale, Spirale muss eintauchen
  (sonst Überhitzung und Sicherung), Sieden. *Anspruchsvoll*: Ausgleichsgerade im Heizabschnitt.
- **Mischen:** kaltes Leitungswasser im Kalorimeter; heißes Wasser aus dem Becherglas (kühlt beim Warten und Umgießen ab) oder
  Metallkörper aus dem siedenden Wasserbad (Kupfer, Aluminium, Eisen, Messing, Blei, „Metall Y“ = Zinn, Zink oder Titan).
- **Schmelzen & Verdampfen:** Eiswürfel (0 °C abgetrocknet oder −18 °C) in warmes Wasser → Schmelzwärme. Heizkurve mit Tauchsieder
  (≈ 300 W, Energiemessgerät) von −18 °C bis zum Sieden mit Haltepunkten und Waage → Schmelz- und Verdampfungswärme.
- **Anomalie des Wassers:** Kolben (250 g) mit Steigrohr (Ø 2,5 mm) im Eiswasser, Eis-Salz-Bad (Wasser gefriert, Kolben platzt) oder
  Warmwasser; Steighöhe über Temperatur mit Minimum bei 4 °C (*Anspruchsvoll*: mit Glasausdehnung, Minimum bei etwa 4,6 °C);
  Dichtekurve. Hope’scher Versuch: Säule mit Kältemischung in der Mitte, Thermometer oben und unten (unten 4 °C, oben gegen 0 °C).
- **Brennwert:** Erdnuss, Walnuss, Chip, Erdnussflip, Marshmallow oder Kerzenwachs auf der Feinwaage wiegen, anzünden und unter einer
  Aludose mit Wasser verbrennen; Abstand (2/5/10 cm) und Windschutz wählbar, Flamme kann ausgehen, Rest wiegen. Vergleich mit der
  Packungsangabe, Wirkungsgrad meist 20–40 %.

Modell: Kalorimeterinhalt als zwei Schichten (oben/unten) mit Durchmischung durch Rührer bzw. Konvektion, Heizspirale als eigener
Körper, Wärmeverluste über Wärmeleitwerte; Eiswürfel einzeln mit Schmelzwärme 334 kJ/kg; Heizkurve über die Enthalpie
(Verdampfungswärme 2257 kJ/kg, Verlust 0,6 W/K); Dichte nach Thiesen; Hope-Säule als 1D-Modell mit konvektivem Ausgleich.

## Wärme – Gaslabor.html

Vier Stationen (auch über `#modell`, `#boyle`, `#temperatur`, `#prozesse`), drei Niveaustufen, Messtabellen wie im Kalorimeterlabor.

- **Teilchenmodell:** 2D-Teilchensimulation (elastische Stöße) in einem Zylinder; Kolben festhalten (Volumen 0,3–1,6 L) oder frei mit
  Gewicht (Außendruck); Boden als Heizplatte mit fester Temperatur (Teilchen nehmen beim Aufprall deren Temperatur an) oder isolierend;
  Gas hineinpumpen und ablassen; Manometer aus den Wandstößen, Thermometer aus der mittleren Bewegungsenergie; Zeitlupe und ein
  Teilchen verfolgen. Schnelles Zusammendrücken erwärmt das Gas. *Mittel*: Geschwindigkeitsverteilung mit Maxwell-Kurve;
  *Anspruchsvoll*: p·V/(N·T).
- **Zusammendrücken:** Spritze (15–100 ml) mit Manometer; schnelles Verstellen erwärmt die Luft kurz (adiabatisch), danach kühlt sie
  ab; Totvolumen 3 ml im Schlauch; bei hohem Druck leicht undicht. Diagramm p über V bzw. p über 1/V.
- **Erwärmen & absoluter Nullpunkt:** Glaskolben (250 ml) im Wasserbad (Eiswasser bis siedend, heiße Bäder kühlen langsam ab);
  wahlweise Volumen bei gleichem Druck (Tropfen im Rohr) oder Druck bei gleichem Volumen (Manometer). Ausgleichsgerade mit
  Verlängerung bis zur Temperaturachse.
- **Zustandsänderungen:** isotherm, isobar, isochor, adiabatisch (ab *Mittel*) vom Startzustand 1 bar, 1 L, 27 °C; Schritte
  hintereinander zu Kreisprozessen; Kolben-Animation mit Wärmezufuhr/-abgabe; p-V-Diagramm mit Isothermen, Arbeit als Fläche;
  fertige Kreisprozesse Rechteck, Stirling, Otto, Carnot (*Anspruchsvoll*: Q, ΔU, W, Wirkungsgrad; Carnot 300 K/600 K → 50 %).

## Wärme – Waermekraftmaschinenlabor.html

Vier Stationen (auch über `#stirling`, `#wirkungsgrad`, `#motor`, `#waermepumpe`), drei Niveaustufen.

- **Stirlingmotor:** Alpha-Stirling (zwei Zylinder, 90° versetzt) mit Schwungrad; Wärmequelle Teelicht, heißes Wasser, Hand,
  Eiswürfel (läuft rückwärts) oder eigene Temperaturen; heiße Seite erwärmt sich langsam; Schwungrad anstoßen (vorwärts/rückwärts),
  Generator mit Lämpchen, Zeitlupe. *Mittel*: p-V-Schleife, Arbeit pro Umdrehung, Leistung; *Anspruchsvoll*: Wirkungsgrad des
  Kreisprozesses und Carnot-Grenze. Modell: Schmidt-Analyse mit isothermen Räumen, drehzahlabhängiger Wärmeübergang, Reibung.
- **Wirkungsgrad:** Energieflussbild (Wärme → Arbeit + Abwärme) für Dampfmaschine, Dampflok, Otto- und Dieselmotor, Kohle-,
  GuD-, Kern- und Geothermiekraftwerk, Stirling-Modell oder eine eigene Maschine (Warnung bei Perpetuum mobile bzw. über der
  Carnot-Grenze); Vergleichsdiagramm; *Anspruchsvoll*: Entropiebilanz.
- **Viertaktmotor:** animierter Zylinder mit Ventilen, Zündkerze bzw. Einspritzdüse, Kolben, Pleuel und Kurbel; Ottomotor mit
  Drosselklappe (Gaspedal) oder Diesel (Last über Kraftstoffmenge, zündet erst ab ε ≈ 14); Verdichtung, Drehzahl, Zeitlupe.
  *Mittel*: p-V-Diagramm nach Takten gefärbt, Spitzendruck, Arbeit, Leistung; *Anspruchsvoll*: Wirkungsgrad im Vergleich zum
  idealen Otto-Prozess. Modell: 1. Hauptsatz mit Vibe-Brennfunktion, κ = 1,35, ohne Wandwärmeverluste.
- **Wärmepumpe & Kühlschrank:** Kältemittelkreislauf (Verdampfer, Verdichter, Verflüssiger, Expansionsventil) mit fließendem
  Kältemittel und Energiepfeilen; Wärmepumpe mit Außenluft (−20 bis 20 °C), Erdreich oder Grundwasser und Fußbodenheizung bzw.
  Heizkörpern; Kühlschrank/Gefrierschrank mit „Tür offen“ (die Küche wird wärmer). Leistungszahl aus Carnot-Wert × Gütegrad
  (50 %, *Anspruchsvoll* einstellbar).

## Gravitation – Gravitationslabor.html

Sechs Stationen (auch über `#schwere`, `#gesetz`, `#bahnen`, `#kepler`, `#gezeiten`, `#coriolis`), drei Niveaustufen.

- **Gewicht & Fall:** Astronautin auf Personenwaage (Anzeige in „kg“ wie zu Hause) auf Erde, Mond, Mars, Venus, Jupiter, Sonne,
  Titan, Ceres und Pluto; Kugel und Feder im Fallturm (Feder mit Luftwiderstand je nach Atmosphäre, „Luft abpumpen“), Sprung der
  Astronautin. *Mittel*: Lichtschranken (ms), Höhe über der Oberfläche, g(h)-Diagramm, g = 2h/t² prüfen; *Anspruchsvoll*: Masse
  des Himmelskörpers aus g und r bestimmen.
- **Gravitationsgesetz:** Zwei Körper (Bowlingkugeln bis Sonne–Jupiter) mit Massen- und Abstandsfaktoren, gleich große
  Kraftpfeile, Vergleich mit einem Gewicht („ein Sandkorn“); *Mittel*: F-r-Diagramm mit 1/r²-Kurve und Messpunkten. Drehwaage
  (Cavendish) in Draufsicht mit Lichtzeiger auf Skala, Stellung I/II, gedämpfte Schwingung (T ≈ 9 min), Stoppuhr, Messtabelle,
  Zeitraffer; T, ΔS und G = π² b² d ΔS / (M T² L) prüfen.
- **Satellitenbahnen:** Newtons Kanone auf einem Berg, maßstäbliche Erde, RK4-Bahnrechnung; Beispiele (Kanonenkugel, Kreisbahn,
  ISS, Ellipse, bis zur Mondbahn, Fluchtgeschwindigkeit, geostationär); *Mittel*: große Höhen, Kreisbahngeschwindigkeit;
  *Anspruchsvoll*: Abschusswinkel, Fluchtgeschwindigkeit, Energiediagramm (kinetisch, potentiell, gesamt).
- **Keplersche Gesetze:** Ellipse mit Brennpunkten, überstrichene Flächen (festhalten und vergleichen), Geschwindigkeitspfeil,
  alle Planeten mitlaufen lassen; *Mittel*: Tabelle und log-log-Diagramm T gegen a; *Anspruchsvoll*: Jupitermonde sowie Mond und
  Satelliten der Erde, Masse des Zentralkörpers bestimmen.
- **Gezeiten:** Draufsicht auf den Nordpol, drehende Erde mit Hafen, überhöhte Flutberge, Pfeile für Anziehung bzw. Gezeitenkraft,
  Pegelkurve (3 oder 30 Tage), Hochwasserzeiten, Mondphase, Sonne zuschaltbar (Spring-/Nippflut). *Anspruchsvoll*: Mondabstand,
  Gezeitenbeschleunigungen 2GMR/d³. Modell: Gleichgewichtsflut.
- **Corioliskraft:** Karussell aus ruhender und mitdrehender Kamera (Wurf aus der Mitte oder vom Rand, Zielrichtung, Schein-
  kräfte als Pfeile); Foucault-Pendel (Breite wählbar, Drehung 15,04° · sin φ pro Stunde); Tiefdruck-/Hochdruckgebiet mit
  Luftpaketen (Breite, Reibung, ohne Erddrehung).

## Klima – Klimalabor.html

Sieben Stationen (auch über `#strahlung`, `#jahreszeiten`, `#wetter`, `#wasser`, `#meer`, `#wandel`, `#rechner`), drei Niveaustufen.

- **Treibhauseffekt:** Sonnenlicht (gelb) und Wärmestrahlung (rot, wellig) als Teilchen; CO₂- und Wasserdampfmoleküle
  verschlucken und senden Wärmestrahlung in alle Richtungen; Regler für CO₂ (150–1600 ppm), Albedo, Sonnenleistung,
  Wasserdampf-Verstärkung, „alle Treibhausgase entfernen“ (−18,6 °C). Energiebilanzmodell: 14 °C bei 280 ppm, +3 °C pro
  Verdopplung, Antwortzeit ≈ 12 Jahre. *Mittel*: Temperaturverlauf, Energieflüsse in W/m²; *Anspruchsvoll*: Strahlungsantrieb.
- **Jahreszeiten & Klimazonen:** Umlaufbahn mit fester Achsrichtung, Seitenansicht mit Beleuchtungszonen, Taschenlampen-Effekt
  mit Schatten, Mittagshöhe, Tageslänge, Tagesmittel der Einstrahlung; *Mittel*: Einstrahlung im Jahreslauf;
  *Anspruchsvoll*: Achsneigung 0–90°.
- **Wetter:** Föhn (Luftpakete über den Alpen, Kondensationsniveau, Feuchtadiabate, Regen an/aus), Hoch & Tief (H und T ziehen,
  Isobaren, Wind mit/ohne Corioliskraft und Bodenreibung, Wind in Wien), Durchzug eines Tiefs (Warm- und Kaltfront im Schnitt,
  Wolkenfolge, Wetterstation mit Temperatur, Luftdruck, Niederschlag).
- **Wasserkreislauf:** über 300 Wasserteilchen zwischen Meer, Dampf, Wolke, Regen/Schnee, Gletscher, Fluss, Grundwasser und
  Pflanzen; Tropfen markieren und Reise mitlesen; Erwärmung (Schneegrenze, Verdunstung), Wind, Wald oder versiegelter Boden;
  *Mittel*: globale Speicher und Verweilzeiten; *Anspruchsvoll*: Sättigungsdampfdichte (7 %/K).
- **Meeresströmungen:** Becken mit Leitungs-, Meer- oder geschichtetem Wasser, farbiges Wasser mit wählbarer Temperatur und
  Salzgehalt schichtet sich ein; Atlantik-Umwälzung im Schnitt mit Stommel-Zwei-Kasten-Modell, Süßwasserzufuhr, Kipppunkt und
  Hysterese (*Mittel*/*Anspruchsvoll*: Diagramm), grobe Winteränderung in Nordwesteuropa.
- **Klimawandel:** Emissionen 1850–2025 und Zukunftspfade (Netto-Null 2050, langsamer Rückgang, weiter wie bisher, Sofort-Stopp,
  eigener Pfad), Kohlenstoffkreislauf (Impulsantwort nach Joos et al.), Zwei-Schichten-Temperaturmodell, Rückkopplungen
  (Wasserdampf, Eis-Albedo, Wolken, Permafrost), Meeresspiegel (halbempirisch), Arktis-Meereis, Restbudget 130 Gt CO₂ ab 2026;
  Messwerte zum Vergleich. Kalibriert auf ≈ 425 ppm und ≈ 1,3 °C im Jahr 2025.
- **CO₂-Rechner:** Mobilität, Wohnen, Essen, Einkaufen und öffentlicher Anteil mit Faustwerten; Vergleich mit Österreich
  (≈ 11 t inkl. Importe), Welt (≈ 7 t) und Ziel 2050 (≈ 1 t); „Was bringt am meisten?“; *Anspruchsvoll*: persönlicher Anteil
  am 1,5-°C-Budget.

## Navigation

In jeder Simulation führt ein Klick auf den Titel oben links (z. B. „Feldlabor“, „Stromkreislabor“, „Quantenlabor“, „Halbleiterlabor“, „Bandstrukturlabor“, „Relativitätslabor“, „Schalllabor“, „Klanglabor“, „Wärmetransportlabor“, „Kalorimeterlabor“, „Gaslabor“, „Wärmekraftmaschinenlabor“ oder „Gravitationslabor“, „Klimalabor“, „Atomlabor“) zurück zur Startseite `index.html`.

## Radioaktivität – Radioaktivitaetslabor.html

- Neun Stationen, direkt aufrufbar: `#kern`, `#nuklidkarte`, `#zerfallsarten`, `#zerfallsgesetz`, `#zerfallsreihen`, `#strahlung`, `#nebelkammer`, `#datierung`, `#alltag`.
- Rund 250 stabile und 150 radioaktive Nuklide mit gemessenen Halbwertszeiten; übrige Felder der Nuklidkarte mit dem Tröpfchenmodell abgeschätzt (blass dargestellt).
- Zerfallsreihen nach den Bateman-Gleichungen mit Verzweigungen; Geigerzähler mit Nullrate, Abstandsgesetz, Abschirmung und Messprotokoll zum Kopieren.
- Dosiswerte für Österreich nach „Radioaktivität und Strahlung in Österreich 2023“ (BMK/BMSGPK).

## Kernenergie – Kernenergielabor.html

- Acht Stationen, direkt aufrufbar: `#spaltung`, `#kettenreaktion`, `#reaktor`, `#fusion`, `#sonne`, `#energie`, `#unfaelle`, `#caesium`.
- Reaktor: Punktkinetik mit verzögerten Neutronen, Temperaturrückkopplung und Nachzerfallswärme; Druckwasser- oder RBMK-Typ; Szenarien Normalbetrieb, Fukushima, Tschernobyl.
- Reaktor und Fusion mit Umschalter **Anschaulich | Mit Zahlen** (Niveau „Einfach“ startet anschaulich).
- Freisetzungen nach UNSCEAR; Cäsium-137 in Österreich (Mittel 21 kBq/m², Spitzen über 150 kBq/m²) nach AGES.

## Enzyme – Enzymlabor.html (Biologie)

- Sechs Stationen, direkt aufrufbar: `#modell`, `#energie`, `#temperatur`, `#konzentration`, `#hemmung`, `#katalase`; jeweils mit Aufträgen, Erklärungen und drei Niveaustufen.
- **Enzym & Substrat:** Teilchen-Becher mit Enzymen (aktives Zentrum als Mulde), Substrat, Produkten und nicht passenden Molekülen; Zähler zeigt, dass Enzyme nicht verbraucht werden. Ab *Mittel*: Schlüssel-Schloss oder Induced Fit, Zeitverlauf; *Anspruchsvoll*: Wechselzahl.
- **Aktivierungsenergie:** Energiediagramm für H₂O₂ ohne Katalysator (75 kJ/mol), mit Braunstein (49 kJ/mol) und Katalase (23 kJ/mol, mit ES-Komplex); Teilchen springen über den Berg; Anteil mit genug Energie und Beschleunigungsfaktor bei wählbarer Temperatur; Arrhenius ab *Anspruchsvoll*.
- **Temperatur & pH:** fünf Enzyme (Katalase, Amylase, Pepsin, Trypsin, Taq-Polymerase); Denaturierung bleibt beim Abkühlen; Messreihen über Temperatur und pH, bei denen jeder Punkt eine eigene Simulation ist.
- **Substratmenge:** Sättigungskurve entsteht aus den Zusammenstößen; Anpassung von v_max und K_M; Lineweaver-Burk ab *Anspruchsvoll*.
- **Hemmstoffe:** kompetitiv, allosterisch, Schwermetall; Messreihen mit und ohne Hemmstoff.
- **Versuch: Katalase:** fünf Röhrchen mit Leber, Kartoffel (roh/gekocht), Hefe, Braunstein, Wasser, Sand; Wasserbad, Essig, Natronlauge, Kupfersulfat; Glimmspanprobe; Messprotokoll mit CSV-Export.

Modell: Moleküle bewegen sich mit Zufallsrichtung, die Geschwindigkeit wächst mit √T. Substrat bindet nur, wenn es auf das aktive Zentrum trifft (Wahrscheinlichkeit nach pH-Glockenkurve). Umbauzeit nach Arrhenius (E_A = 50 kJ/mol); Denaturierung zufällig mit stark steigender Rate oberhalb einer Grenztemperatur. Kompetitiver Hemmstoff besetzt das Zentrum für 1,6–4 s, allosterischer verformt das Enzym für 2,5–5,5 s, Schwermetall bindet dauerhaft.

## Stoffwechsel – Stoffwechsellabor.html (Biologie)

- Sechs Stationen, direkt aufrufbar: `#photosynthese`, `#wasserpest`, `#spektrum`, `#zellatmung`, `#gaerung`, `#glocke`; jeweils mit Aufträgen, Erklärungen und drei Niveaustufen.
- **Photosynthese:** Chloroplast mit Thylakoiden und Calvin-Zyklus; ATP und NADPH als „Akkus“; Licht, Lichtstärke, Lichtfarbe und CO₂ schaltbar (Licht aus → Calvin-Zyklus läuft kurz weiter; ohne CO₂ stoppt auch die Lichtreaktion); Balken zur Herkunft der Zuckermasse (van Helmont); ab *Mittel*: ¹⁸O-Markierung von Wasser oder CO₂ (Ruben/Kamen), Verlaufsdiagramm.
- **Versuch: Wasserpest:** Bläschen zählen bei Lampenabstand (Lux nach 1/r²), Farbfilter, Natron (CO₂) und Temperatur; Messreihen und Protokoll mit CSV-Export; ab *Mittel* Anzeige des begrenzenden Faktors.
- **Licht & Farbe:** Engelmann-Versuch mit sauerstoffsuchenden Bakterien am Algenfaden (Spektrum, weiß, nur grün); ab *Mittel* Absorptionsspektren von Chlorophyll a, b, Carotinoiden und Wirkungsspektrum.
- **Zellatmung:** Glykolyse, Citratzyklus und Atmungskette; H⁺-„Stausee“ mit ATP-Synthase als Turbine; Muskel- oder Hefezelle, ATP-Bedarf (Ruhe, Gehen, Sprint), Sauerstoff, Cyanid, Entkoppler; Anzeige ATP pro Glukose (≈ 32 mit O₂, 2 bei Gärung).
- **Versuch: Gärung:** vier Kolben mit Ballon (Traubenzucker, Haushaltszucker, Stärke, Süßstoff, ohne Zucker, ohne Hefe), Wasserbad, wenig oder viel Luft; Kalkwasser-Probe; Protokoll mit Gasvolumen und Alkohol.
- **Glasglocke:** Pflanze, Maus und Kerze unter einer Glocke (60 L), Tag-Nacht-Wechsel; O₂- und CO₂-Verlauf über mehrere Tage; Versuch bricht ab und befreit die Maus bei Atemnot.

Modelle: Photosynthese mit Pools für ATP und NADPH (Lichtreaktion 3 ATP + 2 NADPH je O₂, Calvin-Zyklus 3 ATP + 2 NADPH je CO₂). Wasserpest: weiches Minimum aus Licht-, CO₂- und Temperaturterm minus Atmung, Poisson-Streuung. Zellatmung: Glykolyse (ATP-gehemmt), Citratzyklus, Gärung (bei NADH-Stau), Atmungskette mit Gegendruck, ATP-Synthase mit Atmungskontrolle. Gärung: V(t) = 600 ml · (1 − e^(−r·t/40 min)). Glocke: Maus 90 ml O₂/h, Pflanze bis 300 ml/h (CO₂-abhängig), Kerze 3 L/h bis 16 % O₂.

## Zellteilung – Zellteilungslabor.html (Biologie)

- Sechs Stationen, direkt aufrufbar: `#mitose`, `#meiose`, `#vergleich`, `#vielfalt`, `#fehler`, `#mikroskop`; jeweils mit Aufträgen, Erklärungen und drei Niveaustufen.
- **Mitose:** Interphase (G1, S) bis zwei Tochterzellen; Chromosomen rot (mütterlich) und blau (väterlich); Zähler für Chromosomen, Chromatiden und Chromosomensatz; Modus „ich selbst“: Chromosomen in die Äquatorebene ziehen und per Klick trennen; ab *Mittel*: DNA-Menge in c, 1–4 Chromosomenpaare.
- **Meiose:** Paarung der Homologen, Crossing-over (wählbar), Metaphase I mit zufälliger Orientierung (im Selbst-Modus per Klick drehbar), Meiose II bis vier Keimzellen.
- **Vergleich:** Mitose und Meiose nebeneinander aus derselben Startzelle; Vergleichstabelle; DNA-Kurven.
- **Vielfalt:** Keimzellen bei 1–23 Paaren bilden, verschiedene Kombinationen zählen (2ⁿ); Crossing-over; zwei Geschwister mit nach Großeltern gefärbten Chromosomen und Übereinstimmung in %.
- **Fehler & Karyogramm:** Nondisjunktion von Chromosom 21 in Meiose I oder II mit Tabelle der Keimzellen und Befruchtungsergebnis; schematische Karyogramme (46,XX, 46,XY, Trisomie 21/18/13, Turner, Klinefelter) mit Rätselmodus; ab *Mittel*: Häufigkeit von Trisomie 21 nach Alter der Mutter (gerundete Literaturwerte).
- **Mikroskop:** gefärbte Zwiebelwurzelspitze mit zufällig verteilten Phasen; Zellen nach Phase markieren, sofortige Rückmeldung abschaltbar; Auszählung, Mitoseindex, geschätzte Phasendauer (Anteil · 20 h).

## Vererbung – Vererbungslabor.html (Biologie)

- Sechs Stationen, direkt aufrufbar: `#mendel`, `#punnett`, `#zufall`, `#wesen`, `#detektiv`, `#stammbaum`; jeweils mit Aufträgen, Erklärungen und drei Niveaustufen.
- **Erbsengarten:** Blütenfarbe, Samenform, Samenfarbe oder Wunderblume (intermediär); P → F1 → F2 mit 4–1000 Nachkommen; ab *Mittel*: Genotypen, Rückkreuzung; Klassenstatistik zum Sammeln mehrerer F2-Zählungen.
- **Kreuzungsschema:** Keimzellen-Kärtchen antippen und an den Rand legen (Mutter links, Vater oben), dann Felder aufdecken; ein Merkmal, zwei Merkmale (ab *Mittel*, 9 : 3 : 3 : 1) oder Blutgruppen AB0 (kodominant); Ergebnis mit Anteilen und Genotypen.
- **Zufall:** Familien mit 1–8 Kindern von Aa × Aa; Verteilung gegen Binomialverteilung; ab *Mittel* Vergleich beobachtet/erwartet, ab *Anspruchsvoll* Chi-Quadrat-Test (z. B. mit Mendels Zahlen).
- **Wesen züchten:** „Flauschis“ mit drei Genen (Fellfarbe, Hörner, Schwanz); Dominanz je Gen tauschen oder auf intermediär stellen; Eltern wählen, 4–32 Nachkommen, Nachkommen als neue Eltern, Testkreuzung, Zuchtauftrag (reinerbiges Wesen mit Zielaussehen).
- **Detektiv:** Eltern und 40 Nachkommen sichtbar, Genotypen gesucht; ein oder zwei Gene; Prüfung über die erwarteten Verhältnisse.
- **Stammbaum:** zufällig erzeugte, eindeutige Stammbäume (autosomal-dominant, autosomal-rezessiv, X-chromosomal-rezessiv) über drei Generationen; Antwort mit Begründung; ab *Mittel* Genotypen und Überträger:innen.

## Atommodelle – Atomlabor.html

Acht Tabs in der Reihenfolge der Entdeckung (direkt über `#dalton`, `#thomson`, `#rutherford`, `#bohr`, `#sommerfeld`,
`#orbitale`, `#kugelwolken`, `#periodensystem`), vier Niveaus (Einfach, Mittel, Anspruchsvoll, Studium) mit 51 Aufträgen.
Jeder Tab hat mehrere Ansichten, die je nach Niveau freigeschaltet werden:

- **Demokrit & Dalton:** Goldwürfel bis zum Atom halbieren (Größenleiter); Gesetz der konstanten und multiplen Proportionen mit
  Daltons Symbolen; Gay-Lussac und Avogadro (zweiatomige Gase); Brownsche Bewegung mit echtem D = k_BT/(6πηr) und Bestimmung von N_A.
- **Thomson:** Kathodenstrahlröhre mit gekreuzten Feldern (Geschwindigkeitsfilter, e/m-Messprotokoll); Rosinenkuchenmodell mit
  Elektronen, die sich zu Ringen ordnen; schwingendes Elektron (ω² = e²/(4πε₀mR³)).
- **Rutherford:** Goldfolien-Experiment im Zeitraffer (Rutherford- gegen Thomson-Modell, Zählrate pro Raumwinkel gegen 1/sin⁴(θ/2),
  Folie, Dicke, Energie); Hyperbelbahnen am Kern mit Stoßparameter und anomaler Streuung; klassischer Absturz in 16 ps.
- **Bohr:** Bahnen und Quantensprünge mit Photonen (H, He⁺, Li²⁺; Studium: D, myonischer Wasserstoff), Niveauschema, Spektrometer;
  Serien Lyman bis Pfund mit Balmer-Tabelle (berechnet, Luft, gemessen); Franck-Hertz mit Hg; stehende de-Broglie-Wellen.
- **Sommerfeld:** Ellipsen zu n mit relativistischer Periheldrehung; Stern-Gerlach (klassisch/Bohr-Sommerfeld/gemessen, Studium:
  zwei Magnete, cos²(θ/2)); Feinstruktur n = 2, 3 nach Dirac-/Sommerfeld-Formel und Hα mit Doppler-Verbreiterung.
- **Orbitalmodell:** Wasserstofforbitale bis n = 6 als WebGL-Glasflächen, fest oder Punktwolke; Ortsmessungen mit Histogramm;
  Schnittbild, R(r), r²R², Winkelanteil; sp-, sp²-, sp³-Hybride; Studium: Überlagerungen mit schwingendem Dipol.
- **Kugelwolken (Kimball):** Valenzwolken für H bis Ca, Moleküle mit Bindungswinkeln aus Abstoßung (freie Paare ×1,3:
  NH₃ 107,0°, H₂O 104,8°); Grenzen (PES von Methan, Paramagnetismus von O₂).
- **Orbitale füllen:** alle 118 Elemente im Stil leuchtender Glasorbitale (dunkler Hintergrund, Schalenkugeln, Radius-Skala);
  Konfiguration nach Madelung mit allen gemessenen Ausnahmen, Größen nach den Slater-Regeln; Periodensystem zum Antippen,
  Schalenmodell, Kästchenschema, Radientrend, radiale Dichte; Unsöld-Summe, Phase, relativistische s-Kontraktion und 7p₁/₂.

## Quantenphysik – Schroedingerlabor.html

Acht Stationen (auch direkt über `#kasten`, `#schiessen`, `#baukasten`, `#paket`, `#ueberlagerung`, `#kristall`, `#atom`, `#spin`),
jeweils mit Aufträgen, Erklärungen, drei Niveaustufen und CSV-Export (Strichpunkt, Dezimalkomma):

- **Kasten:** unendlich oder endlich tief, ψ und |ψ|² auf den Energieniveaus, Ortsmessungen mit Histogramm, klassischer Vergleich,
  Elektronen einfüllen (Farbstoffmoleküle), Photon beim Übergang, Unschärfe, Eindringtiefe.
- **Schießverfahren:** Numerov-Integration, ψ explodiert außer bei Eigenwerten, Eigenwertsuche per Bisektion.
- **Potential-Baukasten:** Oszillator, Doppelmulde, Morse, endlicher Topf oder selbst gemaltes Potential; Erwartungswerte, Virialsatz.
- **Wellenpaket:** Zerfließen, Tunneln, Stufe, Doppelbarriere (Resonanz), Bragg-Reflexion, kohärenter Zustand; Ortsmessung mit Kollaps, T(E).
- **Überlagerung:** bis zu sechs Zustände, Wiederkehr, Quantenteppich.
- **Kristall:** Kette aus 1–12 Töpfen, Aufspaltung in Bänder, Störstelle, E(k).
- **2D & Atom:** 2D-Kasten mit Knotenlinien; Wasserstoff-Orbitale bis n = 4 als Schnitt und als drehbare 3D-Punktwolke.
- **Spin:** Stern-Gerlach mit bis zu drei Magneten, P = cos²(Δθ/2).

Modell: Einheiten nm, eV, fs (ħ²/2mₑ = 0,0381 eV·nm²); Eigenzustände über finite Differenzen, Zeitentwicklung mit Crank-Nicolson.

## Mathematik – Trigonometrielabor.html

Fünf Stationen (auch direkt über `#kreis`, `#kurve`, `#dreieck`, `#funktion`, `#saetze`), drei Niveaustufen.
Gleiche Farben überall: Sinus rot, Kosinus blau, Tangens violett, Winkel orange.

- **Einheitskreis:** Punkt P ziehen, sin und cos als Strecken, tan auf der Tangente, Vorzeichen in den Quadranten, Symmetrien
  (180° − α, 360° − α, 180° + α), Bogenlänge, exakte Werte; Aufgaben „finde α mit sin α = … und cos α < 0“.
- **Vom Kreis zur Kurve:** Kreis und Graph im selben Maßstab, sin, cos, tan, Grad oder Bogenmaß, Nullstellen, Extrema, Periode,
  Polstellen; Gleichungen sin x = k und cos x = k mit allen Lösungen.
- **Rechtwinkeliges Dreieck:** Gegenkathete, Ankathete, Hypotenuse für α oder β, ähnliche Dreiecke, Leiter, Straßensteigung,
  Baumhöhe; Aufgabengenerator mit Prüfen, Tipp und Lösungsweg.
- **Sinusfunktion:** f(x) = a · sin(b · (x − c)) + d mit Hilfslinien, Eigenschaften, Ton (220 Hz · b) und Rätsel „Graph nachbauen“.
- **Sinus- und Kosinussatz:** Dreieck mit ziehbaren Ecken, Winkelsumme, Sinussatz mit Umkreis, Kosinussatz, Flächenformeln,
  Vermessung einer Flussbreite.

## Informatik – Binaerlabor.html

Sechs Stationen (auch direkt über `#zahlen`, `#gatter`, `#bauen`, `#addierer`, `#minus`, `#rechner`), jeweils mit Versuchen,
Aufträgen, Erklärungen und drei Niveaustufen:

- **Zahlensysteme:** 1–16 Bit als Lämpchen mit Stellenwerten zum Antippen; Zählen (Überlauf), verdoppeln/halbieren durch Verschieben,
  Dezimal-, Binär- und Hex-Eingabe; ab *Mittel* Hex-Gruppen und Divisionsverfahren, *Anspruchsvoll* Zweierpotenzen, Oktalgruppen.
  Rätsel „Zahl einstellen“ und „Zahl ablesen“.
- **Logikgatter:** UND, ODER, NICHT, NAND, NOR, XOR, XNOR mit 2 oder 3 Eingängen; Schaltzeichen nach DIN EN 60617 oder US-Norm;
  Wahrheitstafel mit antippbaren Zeilen; Schaltermodell (Reihe, parallel, Öffner, Wechselschaltung); Schreibweisen in Worten,
  Logik, Schaltalgebra und Programmiersprachen. Üben: Wahrheitstafel ausfüllen, geheimes Gatter erraten.
- **Schaltungen bauen:** Schalter, Lämpchen und Gatter (2–4 Eingänge) hinzufügen und mit Kabeln verbinden; Wahrheitstafel und
  Formel entstehen automatisch, *Anspruchsvoll* mit disjunktiver Normalform. Aufgaben mit Live-Prüfung (Alarmanlage,
  Mehrheitsentscheid, NICHT/UND/ODER nur aus NAND, Halb- und Volladdierer), dazu De Morgan, RS-Flipflop und Taktgeber.
  Zeitlupe, Rückgängig.
- **Addierer:** Halbaddierer und Volladdierer aus Gattern mit Wahrheitstafel; Addierwerk mit 4 oder 8 Volladdierern,
  Überlauf, Gatterlaufzeit in Zeitlupe (wandernder Übertrag), schriftliche Rechnung.
- **Negative Zahlen:** Zahlenkreis mit 4 Bit (ohne Vorzeichen, Zweierkomplement, Vorzeichen und Betrag), Rechnen am Kreis
  (3 − 5 = 3 + 11); Zweierkomplement Schritt für Schritt mit Probe; Addier-/Subtrahierwerk mit XOR-Gattern und Steuerbit M,
  Deutung mit und ohne Vorzeichen, Carry und Overflow.
- **Binärrechner:** schriftliches Addieren, Subtrahieren (Ergänzungsverfahren), Multiplizieren und Dividieren im Zweiersystem
  Spalte für Spalte; bitweise UND, ODER, XOR, NICHT (Bitmaske, ASCII, XOR-Verschlüsselung) und Verschieben.

Modell: Schaltungen werden schrittweise ausgewertet, bis sie stabil sind (Rückkopplungen behalten ihren Zustand); in der Zeitlupe
schalten alle Gatter gleichzeitig mit einer Gatterlaufzeit von 0,35 s.

## Mathematik – Aenderungslabor.html

Sechs Stationen (auch direkt über `#aenderung`, `#mittel`, `#fahren`, `#momentan`, `#ableitung`, `#eigene`), drei Niveaustufen.
Gleiche Farben überall: Graph blau, Sekante rot, Tangente violett, Steigungsdreieck orange.

- **Absolut & relativ:** zwei Säulen zum Ziehen, Ausgangswert in 10-%-Stücke geteilt; absolute und relative Änderung, Änderungsfaktor;
  Vergleich zweier Paare mit eigenem Maßstab (Baby/Schulkind, Dorf/Stadt); Ketten mehrerer Prozentschritte (Prozent-Falle, Rabatt auf Rabatt,
  Zinseszins); Aufgabengenerator (absolut, relativ, Faktor, neuer Wert, ab „Anspruchsvoll“ Grundwert zurückrechnen).
- **Mittlere Änderungsrate:** Punkte A und B auf Wanderung, Temperaturtag, Autofahrt, Bevölkerung Österreichs (gerundet, Statistik Austria),
  Sonnenblume, Funktionen oder selbst gezeichneter Kurve; Sekante, Steigungsdreieck, Deutungssatz mit Einheit, „Ersatzbewegung“ (gleichmäßig);
  Aufgaben: Differenzenquotient berechnen, A und B passend einstellen, steilsten Abschnitt finden.
- **Selbst fahren:** Gas und Bremse halten (oder ↑/↓), Tacho und Weg-Zeit-Diagramm live; Auswertung mit A und B;
  Section Control (Durchschnitt) und Radar (momentan), Graph nachfahren, 600 m in genau 30 s.
- **Momentane Änderungsrate (7. Klasse):** P und Q, „h → 0“-Animation, Tabelle der Differenzenquotienten, Tangente, Lupe (×1 bis ×1000),
  Tangente selbst schätzen; ab „Anspruchsvoll“ h < 0 und die algebraische Rechnung für x² und x³ − 3x.
- **Ableitungsfunktion (7. Klasse):** Tangente fährt die Kurve ab und zeichnet f′; Hoch- und Tiefpunkte; f′ erst selbst skizzieren, dann aufdecken.
- **Eigene Funktion:** beliebigen Term eingeben (z. B. `0,5x^3 - 2x`, `sin(2x)`, `|x|`, `sqrt(x)`, `e^(-x^2)`, mit Dezimalkomma und `2x` ohne Malzeichen),
  Parameter a, b, c mit Schiebereglern, x- und y-Bereich; Sekante A–B, Tangente in P mit Tangentengleichung, Graph von f′ (numerisch),
  Nullstellen, Hoch-, Tief-, Wende- und Sattelpunkte, Wertetabelle; erkennt Knick (|x|), Polstellen und senkrechte Tangenten.
  Der zuletzt eingegebene Term bleibt im Browser gespeichert.

