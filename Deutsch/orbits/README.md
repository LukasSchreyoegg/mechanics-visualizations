# Bahnen

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Bewegung unter einer Kraft, die wie 1/r² abnimmt: Bahnen um die Sonne oder die Erde sowie Teilchen, die an einem Atomkern oder an der Sonne vorbeifliegen; zum Vergleich eine Billardkugel, die von einer anderen abprallt.

**Öffnen:** index.html

## Keplerbahnen

![Eine elliptische Bahn um die Sonne mit Flächenstücken gleichen Flächeninhalts](kepler/preview.png)

Welche Bahn nimmt ein Körper um die Sonne oder die Erde? Ich wollte sehen, wie sich die Bahn allein aus Position und Geschwindigkeit ergibt. Ziehe den Körper und die Spitze seines Geschwindigkeitspfeils (oder stelle Abstand, Geschwindigkeit und Richtung mit Schiebereglern ein); sofort erscheint die Bahn: Kreis, Ellipse oder Hyperbel. Markiert sind der sonnennächste und der sonnenfernste Punkt, der leere zweite Brennpunkt und schattierte Flächenstücke, die in gleichen Zeiten überstrichen werden. Die Voreinstellungen sind echte Bahnen: Erde, Mars, Halleyscher Komet, ISS, geostationärer Satellit, Transferbahn, eine die Erde treffende Bahn und eine Fluchtbahn. Angezeigt werden Exzentrizität, große Halbachse, Umlaufzeit, T²/a³, Abstand und Geschwindigkeit am sonnennächsten und sonnenfernsten Punkt, Energie und Drehimpuls pro Kilogramm sowie Kreis- und Fluchtgeschwindigkeit am Startpunkt. Das effektive Potenzial lässt sich einblenden.

### Funktionsweise

Aus Position und Geschwindigkeit berechnet die Seite die Energie pro Kilogramm ε = v²/2 − GM/r, den Drehimpuls h = |r × v| und den Exzentrizitätsvektor. Daraus ergibt sich der Kegelschnitt r(ν) = p/(1 + e cos ν) mit p = h²/GM. Die Position des Körpers zum Zeitpunkt t folgt aus der Kepler-Gleichung M = E − e sin E (für eine Hyperbel: M = e sinh F − F), die mit dem Newton-Verfahren gelöst wird. Eine Umrundung wird in etwa 8 s abgespielt.

### Stimmen die Zahlen?

Auch die Bewegungsgleichung r̈ = −GM r/r³ wird mit Runge-Kutta integriert, ausgehend von 1 AU, 35 km/s und 20° nach außen:

- Umlaufzeit laut Simulation 749.748938 Tage; nach dem dritten Keplerschen Gesetz ebenfalls 749.748938 Tage
- Im ersten Viertel der Umlaufzeit überstrichene Fläche: 1.780196986 AU²; πab/4 = 1.780196996 AU²
- Abstand nach 0.37 T: laut Simulation und Kepler-Gleichung 2.379983899 AU
- Hyperbel (50 km/s): x-Koordinate nach 200 Tagen in beiden Berechnungen 2.231941199 AU

### Grenzen

Der Zentralkörper bewegt sich nicht (der umlaufende Körper ist viel leichter); weitere Planeten werden nicht berücksichtigt, die Gravitation ist Newtonsch.

## Streuung

![Ein Strahl von α-Teilchen wird an einem Goldkern abgelenkt; daneben die Rutherford-Verteilung](scattering/preview.png)

Um welchen Winkel wird ein Teilchen abgelenkt? Ein paralleler Strahl kommt von links. Drei Fälle stehen zur Wahl: α-Teilchen an einem Gold-, Silber- oder Aluminiumkern (abstoßende Kraft), Kometen auf dem Weg an der Sonne vorbei (anziehende Kraft) und eine Billardkugel, die auf eine andere trifft (harte Kugel, keine Kraft bis zur Berührung). Ziehe das hervorgehobene Teilchen nach oben oder unten, um den Stoßparameter b zu verändern, und stelle die Energie mit einem Schieberegler ein. Bei der Billardkugel lässt sich stattdessen der Kontaktradius R einstellen. Die Seite markiert b, den kleinsten Abstand und den Ablenkwinkel; hinter dem Ziel entsteht ein Schatten im Strahl. Rechts werden die Teilchen eines gleichmäßigen Strahls pro Raumwinkel gezählt und mit der Formel verglichen. Angezeigt werden Ablenkwinkel, kleinster Abstand, Frontalabstand d, der Stoßparameter für 90°, der differentielle Wirkungsquerschnitt dσ/dΩ, der Wirkungsquerschnitt für Ablenkungen über 90° und ob das α-Teilchen den Atomkern berührt.

### Funktionsweise

Bei einer 1/r²-Kraft gilt tan(θ/2) = d/(2b), mit d = kq₁q₂/E für Ladungen und d = 2GM/v∞² für Gravitation; dσ/dΩ = (d/4)²/sin⁴(θ/2). Die Bahnen werden mit Runge-Kutta in Einheiten von d integriert. Die Billardkugel prallt ab wie Licht an einem Spiegel: θ = 2 arccos(b/R). Daher ist dσ/dΩ = R²/4 in jeder Richtung gleich und der totale Wirkungsquerschnitt beträgt πR².

### Stimmen die Zahlen?

- Ablenkung bei b = 0.7 d, berechnet durch Integration von einer Million d Entfernung bis zum Vorbeiflug und zurück: 71.075383°; die Formel ergibt 71.075356° (die kleine Abweichung entsteht durch den endlichen Startabstand)
- Kleinster Abstand auf derselben Bahn: 1.360232 d; die Formel ergibt 1.360233 d
- Anteil eines gleichmäßigen Strahls (Kreis mit Radius 3 d), der in den Winkelbereich 80°–100° gestreut wird: gezählt 0.019895; Integration der Rutherford-Formel über diesen Ring ergibt 0.019894
- Billardkugel: Anteil eines gleichmäßigen Strahls (Kreis mit Radius 3 R), der in den Winkelbereich 80°–100° zurückgeworfen wird: gezählt 0.019295; R²/4 · ΔΩ/(π b_max²) = 0.019294

### Grenzen

Das Zielobjekt wird nicht zurückgestoßen; berücksichtigt werden nur die 1/r²-Kraft oder der harte Kontakt. Berührt das α-Teilchen den Atomkern, setzt die starke Kraft ein; die Seite weist nur darauf hin.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
