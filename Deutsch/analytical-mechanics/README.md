# Analytische Mechanik

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Lagrange und Hamilton: das Prinzip der geringsten Wirkung, die Perle auf einem rotierenden Reifen und Bewegung im Phasenraum. Aus der Theoretischen Physik 1 der TU München.

**Öffnen:** index.html

## Prinzip der kleinsten Wirkung

![Welchen Weg wählt die Natur zwischen zwei Zeitpunkten?](least-action/preview.png)

**Welchen Weg wählt die Natur zwischen zwei Zeitpunkten?** Ziehe an den Punkten, um den versuchsweisen Weg q(t) zu verändern. Die tatsächliche Bewegung ist derjenige Weg, dessen Wirkung S = ∫(T − V) dt sich nicht ändert, wenn du den Weg ein wenig verformst.

Das Modell, seine Grenzen und der Abgleich der numerischen Berechnung mit einem exakten Ergebnis stehen auf der Seite unter *Funktionsweise* und *Prüfung*.

## Perle auf einem rotierenden Reifen

![Warum klettert eine Perle an einem rotierenden Reifen nach oben?](bead-on-hoop/preview.png)

**Warum klettert eine Perle an einem rotierenden Reifen nach oben?** Ziehe die Perle entlang des Reifens und stelle die Winkelgeschwindigkeit Ω ein. Oberhalb von Ω_c = √(g/R) ist der tiefste Punkt nicht mehr stabil; die Perle kommt an der Stelle zur Ruhe, für die cos θ₀ = g/(RΩ²) gilt.

Das Modell, seine Grenzen und der Abgleich der numerischen Berechnung mit einem exakten Ergebnis stehen auf der Seite unter *Funktionsweise* und *Prüfung*.

## Phasenraum

![Warum behält eine Wolke von Zuständen im Phasenraum ihre Fläche?](phase-space/preview.png)

**Warum behält eine Wolke von Zuständen im Phasenraum ihre Fläche?** Klicke ins Phasenporträt, um eine Bahnkurve zu starten, und ziehe die graue Wolke der Anfangszustände. Ohne Dämpfung bleibt ihre Fläche exakt gleich (Satz von Liouville); mit Dämpfung schrumpft sie wie e^(−γt).

Das Modell, seine Grenzen und der Abgleich der numerischen Berechnung mit einem exakten Ergebnis stehen auf der Seite unter *Funktionsweise* und *Prüfung*.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
