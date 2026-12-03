# Physikalische Visualisierungen

Interaktive Lern-Webseiten für Lehrveranstaltungen an der JLU Gießen.
Jede App ist eine einzelne, eigenständige HTML-Datei ohne externe Abhängigkeiten und läuft direkt im Browser.

## Grundlagen der Plasmaphysik

| Ordner | Inhalt |
|---|---|
| [`driftlabor/`](driftlabor/) | **Driftlabor** – Einzelteilchenbewegung und Driften (E×B, ∇B, Krümmung u. a.) |
| [`debye/`](debye/) | **Debye-Labor** – Abschirmung im Plasma: 1D-Zwei-Fluid-Simulation mit Debye-Hückel-Vergleich |
| [`plasmawave/`](plasmawave/) | **Plasmaspiegel** – EM-Welle trifft auf ein Plasma: 1D-FDTD-Simulation von Reflexion, Eindringen und Transmission (Cutoff bei der Plasmafrequenz) |
| [`wellenpaket/`](wellenpaket/) | **Wellenpaketlabor** – Phasen- und Gruppengeschwindigkeit: Schwebung zweier Wellen und Wellenpaket, exakt aus der Dispersionsrelation überlagert (Vakuum, EM-Welle im Plasma, Langmuir-, Ionenschall- und Whistlerwelle), Marker auf Wellenberg und Einhüllender, Kamera ruhend oder mitfahrend mit v<sub>gr</sub> bzw. v<sub>ph</sub>, Raum-Zeit-Diagramm, Dispersionsdiagramm mit Sekante und Tangente, v(k), Zerfließen und Linearisierung, Umrechnung in SI-Einheiten |
| [`ionenakustik/`](ionenakustik/) | **Ionenakustikwelle messen** – virtuelles Experiment nach Gekelman et al.: Gitterantenne und verschiebbare Langmuir-Sonde im Argonplasma, Signalwege zum Oszilloskop, Phasenversatz an festem Ort, Vergleich gespeicherter und aktueller Sondenkurve bei festem Trigger, Wellenlänge aus Zeitcursorn (Δz/λ = Δt/T), Messpaare bei mehreren Frequenzen als ω(k)-Dispersionsdiagramm mit zuschaltbarer Theorie (kalte Ionen, Boltzmann-Elektronen), eingebauter Funktionstest |
| [`eswellen/`](eswellen/) | **Elektrostatische Wellen** – Elektronen- und Ionenwellen mit und ohne Magnetfeld im Teilchenbild: Plasmaschwingung und Langmuir-Welle, obere Hybride (Ellipsenbahnen gegen den Uhrzeigersinn, ω² = ω<sub>pe</sub>² + ω<sub>ce</sub>²), Ionenschall mit Boltzmann-Elektronen, elektrostatische Ionenzyklotronwelle, untere Hybride (E×B-Drift der Elektronen, exakte Dispersionsrelation); Dichte als Farbhintergrund, E<sub>1</sub>-Pfeile, Kraftpfeile (elektrisch, Lorentz, Druck) und Spur am gewählten Teilchen, Dispersionsdiagramm, Erklärtext, eingebauter Funktionstest |
| [`plasmakarte/`](plasmakarte/) | **Plasma-Landkarte** – Dichte-Temperatur-Karte idealer, nicht-idealer und entarteter Plasmen mit Teilchenbild, Längenvergleich und Beispielen vom Sonnenwind bis zum Weißen Zwerg |
| [`kopplung/`](kopplung/) | **Kopplungslabor** – stark gekoppelte Plasmen: 2D-Molekulardynamik geladener Teilchen (Yukawa) vom Gas über die Flüssigkeit zum Coulomb-Kristall, mit Paarkorrelation g(r), Phasendiagramm und Umrechnung auf Staubplasma, Ionenfalle und Elektronen auf Helium |
| [`entartung/`](entartung/) | **Entartungslabor** – das Elektronengas vom klassischen bis zum entarteten Grenzfall: Fermi-Kugel im Impulsraum, Fermi-Dirac gegen Maxwell-Boltzmann, Entartungsdruck, Debye- und Thomas-Fermi-Abschirmung, Masse-Radius-Beziehung weißer Zwerge mit Chandrasekhar-Grenze |
| [`ionisation/`](ionisation/) | **Ionisationslabor** – wann ein Gas zum Plasma wird: Saha-Gleichung für H, He, Na und Ar, Dichte-Temperatur-Karte des Ionisationsgrads, Kontinuumsabsenkung und Druckionisation, optional entartete Elektronen, Teilchenbild und Energieniveaus |

## Relativität

| Ordner | Inhalt |
|---|---|
| [`lichtfleck/`](lichtfleck/) | **Lichtfleck-Labor** – ein Laserpointer im Mittelpunkt eines kreisförmigen Schirms schwenkt mit einstellbarer Winkelgeschwindigkeit um den Winkel α von A nach B; jede Lichtportion läuft radial mit c, der Fleck folgt der Zielrichtung um R/c verzögert und wandert mit v = ωR, auch schneller als c; gekrümmter (spiralförmiger) Strahl, Nachlaufwinkel ωR/c, Lichtsignal von A entlang der Sehne als Vergleich, Weg-Zeit-Diagramm, bewegter Beobachter (Lorentz-Transformation, Minkowski-Diagramm mit Lichtkegel: bei raumartig getrennten Ereignissen leuchtet B für schnelle Beobachter vor A auf), Beispiele vom Hörsaal bis Erde–Mond |

## Tutorium Raumfahrt

| Ordner | Inhalt |
|---|---|
| [`raumfahrt/potential/`](raumfahrt/potential/) | **Potentiallabor** – konservative Kräfte und Potentialfelder: Äquipotentiallinien und Feldvektoren mehrerer Massen, Arbeit entlang zweier Wege und auf geschlossenen Umläufen, Vergleich mit Wirbelfeld und Reibung, Probekörper mit Energiebilanz, mgh-Näherung gegen −GMm/r |
| [`raumfahrt/kanonenball/`](raumfahrt/kanonenball/) | **Newtons Kanonenball** – vom Wurf zur Umlaufbahn: Newtons Gedankenexperiment mit Bahnschar vom Berg, Wurfparabel auf flacher Erde gegen 1/r²-Gravitation, Fallstrecke gegen Erdkrümmung, Kreisbahn- und Fluchtgeschwindigkeit, optional Luftwiderstand |
| [`raumfahrt/startlabor/`](raumfahrt/startlabor/) | **Startlabor 3D** – von Newtons Kanonenkugel zum Raketenstart auf einer 3D-Erde: Startort und Startrichtung bestimmen die Bahnneigung, Gewinn durch die Erdrotation, Inertial- und mitrotierendes System, Bodenspur; zweistufige Rakete mit Gravity Turn, Δv-Bilanz (Raketengleichung, Schwerkraft- und Luftwiderstandsverluste) und Staudruck. Enthält three.js (MIT) und ein Erdbild der NASA |
| [`raumfahrt/kepler/`](raumfahrt/kepler/) | **Keplerlabor** – das Kepler-Problem: Bahnen aus Startort und -geschwindigkeit, Kegelschnitte, effektives Potential, Flächensatz, drittes Keplergesetz, Vis-viva-Gleichung, Kreisbahn- und Fluchtgeschwindigkeit, Beispiele von der ISS bis zum Hohmann-Transfer zum Mars |
| [`raumfahrt/zweikoerper/`](raumfahrt/zweikoerper/) | **Zweikörperlabor** – Schwerpunkt- und Relativbewegung zweier Massen, reduzierte Masse, Labor- und Schwerpunktsystem, Baryzentrum und Radialgeschwindigkeit, Beispiele von Erde–Mond bis zum Doppelstern |
| [`raumfahrt/gitterlabor/`](raumfahrt/gitterlabor/) | **Gitterlabor** – Schub im Gitterionentriebwerk (RIT-2X): Ionen zwischen Schirm- und Beschleunigungsgitter als Plattenkondensator, Potential, Feld, Ladungsdichte, Geschwindigkeit und Stromdichte im Spalt; homogene Raumladung, selbstkonsistente Lösung und Child-Langmuir-Grenze; elektrostatischer Druck auf die Gitter, T = ½ε₀(E₀² − E_d²) gegen ṁ·v_ex, Treibstoffe Xe, Kr, Ar; dazu ein 2D-Beamlet (ein Gitterloch, selbstkonsistent mit Boltzmann-Elektronen): Plasmameniskus, Ionenbahnen, Divergenz und Perveanzkurve, Auftreffen auf das Beschleunigungsgitter, Sattelpunkt gegen Elektronenrückströmung, Neutralisator |
| [`raumfahrt/diodenlabor/`](raumfahrt/diodenlabor/) | **Diodenlabor** – Raumladung in der Vakuumdiode (Child-Langmuir): Glühkathode nach Richardson-Dushman (Wolfram, LaB₆), Potential, Feld und Elektronendichte im Spalt, selbstkonsistent mit thermischen Startgeschwindigkeiten nach Langmuir (1923); virtuelle Kathode mit Potentialminimum und umkehrenden Elektronen, Vergleich mit Vakuum und kaltem U^(4/3)-Profil; Kennlinie I(U) mit Steigung 3/2 und Sättigung, I(T) wie in Langmuirs Messung, Perveanz, Elektronen gegen Xenonionen |
| [`raumfahrt/rueckstoss/`](raumfahrt/rueckstoss/) | **Rückstoßlabor** – ein Maschinengewehr als Triebwerk: Plattform auf Luftlager mit Zielscheibe (Rückstoß hin und zurück, Schwerpunkt in Ruhe, Geschwindigkeitspulse und mittlere Geschwindigkeit) gegen Raumsonde im All (Masse verlässt das System); Geschwindigkeitszuwachs Schuss für Schuss, Einzelschüsse gegen c·ln(M₀/M), Riemann-Summe gegen Integral, Einfluss der Feuerrate, Treibstoffbedarf in Abhängigkeit von der Ausstoßgeschwindigkeit |

## Aufbau

Pro Ordner:

- `index.html` – die App (lokal im Browser öffnen)
- `*_ilias.zip` – Paket für ein ILIAS-HTML-Lernmodul (Startdatei: `index.html`)
- `*_kachel.png` – Kachelbild für ILIAS
