# Energie und Impuls

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Energieerhaltung bei einer Kugel auf einer frei formbaren Bahn, Stöße mit Impulserhaltung und möglichem Energieverlust sowie die Rakete.

**Öffnen:** index.html

## Energielandschaft

![Eine Kugel auf einer Bahn mit ihrem Energieverlauf über der Zeit](energy-landscape/preview.png)

Eine Kugel auf einer Bahn: Wo kehrt sie um, wie schnell ist sie und wie lange dauert eine Schwingung? Eine kleine Kugel gleitet reibungsfrei auf einer Bahn h(x) (wie eine Perle auf einem Draht). Oben ist die Bahn mit ihrer Höhe auf der linken Achse und der potenziellen Energie U = mgh auf der rechten Achse dargestellt. Die Gesamtenergie ist als gestrichelte Linie eingezeichnet (als Höhe E/(mg), die die Kugel erreichen könnte); die kinetische Energie entspricht der Lücke an der Kugel. Umkehrpunkte und unerreichbare Bereiche sind schattiert. Unten sieht man den Verlauf von Gesamt-, kinetischer und potenzieller Energie während der letzten 12 Sekunden. Ziehe die Kugel entlang der Bahn, um ihren Startpunkt zu wählen. Anfangsgeschwindigkeit, Masse und Reibung lassen sich über Schieberegler einstellen. Eine schwerere Kugel hat am gleichen Ort mehr potenzielle und kinetische Energie, bewegt sich aber auf dieselbe Weise. Zur Auswahl stehen ein Tal, zwei Täler, die Zykloide (bei der jede Schwingung gleich lange dauert) oder eine eigene Bahn, die sich durch Ziehen an neun Griffen formen lässt. Angezeigt werden Gesamt-, kinetische und potenzielle Energie, Höhe und Geschwindigkeit, der höchste erreichbare Punkt, die Umkehrpunkte, die Schwingungsdauer und die Höchstgeschwindigkeit.

### Funktionsweise

Exakte Bewegung einer Perle auf einem Draht im Schwerefeld: (1 + h′²)ẍ + h′h″ẋ² = −gh′. Die Bewegung wird in Echtzeit mit Runge-Kutta integriert; die Reibungskraft F = −γmv wirkt entlang der Bahn, an den Enden reflektieren die Wände. Die selbst geformte Bahn ist eine natürliche kubische Spline durch die Griffe. Die Schwingungsdauer T = 2∫√(1 + h′²) dx / √(2g(h_E − h)) wird nach der Substitution x = c − r cos θ mit Gauß-Legendre-Quadratur ausgewertet; die Substitution beseitigt die Quadratwurzel-Singularitäten an den Integrationsgrenzen.

### Stimmen die Zahlen?

- Tal, 40 s: größte Änderung der Gesamtenergie 1.1 · 10⁻⁷ von E
- Zykloide, Start bei 0.4 m und 2.0 m Abstand von der Mitte: Die aus dem Integral bestimmte Schwingungsdauer beträgt in beiden Fällen 3.356792 s; der tautochrone Wert 4π√(R/g) = 3.356792 s
- Zwei Täler, Start bei x = 1.55 m: Eine Schwingungsdauer in einer feineren Simulation beträgt 3.254131 s; das Integral ergibt ebenfalls 3.254131 s

### Grenzen

Eindimensionales Modell einer Perle auf einem Draht: Die Kugel gleitet, rollt nicht und verlässt die Bahn nie.

## Stöße

![Zwei Wagen auf einer Luftkissenbahn mit ihren Geschwindigkeiten im Zeitverlauf](collisions/preview.png)

Zwei Wagen auf einer Luftkissenbahn (eindimensional, mit Diagramm beider Geschwindigkeiten über der Zeit) oder zwei Pucks auf einem Luftkissentisch, von oben gesehen (zweidimensional). Ziehe einen Wagen oder Puck an die gewünschte Stelle und die Spitze seines Pfeils, um seine Geschwindigkeit einzustellen. Massen und Rückprallkoeffizient e (1 bedeutet elastischer Stoß, bei 0 bleiben die Körper zusammen) lassen sich über Schieberegler einstellen; Voreinstellungen gibt es für die Bahn (gleiche Massen, schwerer auf leichten, leichter auf schweren, sie bleiben zusammen) und den Tisch (zentraler Stoß, schräger Stoß, beide bewegen sich). Die Werte vor und nach dem Stoß werden verglichen: Geschwindigkeiten, Gesamtimpuls, gesamte kinetische Energie und die in Wärme umgewandelte Energie. Auf dem Tisch kommen Ablenkung und Winkel zwischen den Bahnen hinzu. Außerdem wird die Geschwindigkeit des Schwerpunkts angezeigt. Ein Kasten addiert die Impulse vor und nach dem Stoß Spitze an Spitze. Die Ansicht kann dem Schwerpunkt folgen, in dessen Bezugssystem der Gesamtimpuls null ist.

### Funktionsweise

Größe der Wagen und Pucks: 10 cm · (m/1 kg)^(1/3). Der Kontaktzeitpunkt wird exakt aus den geradlinigen Bahnen bestimmt. Die Stoßkraft wirkt entlang der Verbindungslinie der Mittelpunkte und folgt Newtons Stoßzahlregel; die Geschwindigkeitsanteile senkrecht dazu bleiben unverändert. Die Simulation läuft in Echtzeit und endet, wenn ein Puck den Rand des Tisches erreicht.

### Stimmen die Zahlen?

Der Stoß wird außerdem als sehr steife Feder mit Dämpfer simuliert (Runge-Kutta); die Parameter sind so abgestimmt, dass sich der Rückprallkoeffizient e ergibt:

- Zentraler Stoß: 1 kg mit 2 m/s auf 3 kg mit −0.5 m/s, e = 0.6. Geschwindigkeiten nach dem Stoß: Vergleich des Kontaktmodells mit der Formel; Abweichung 2 · 10⁻¹³ m/s
- Schräger, elastischer Stoß gleicher Massen, Körper B ruht: Winkel zwischen den Bahnen nach dem Stoß 90.0000°
- Schräger Stoß mit 2 kg und 1 kg, e = 0.5: in Wärme umgewandelte Energie 0.64969 J (½μ(1 − e²)u_n² = 0.64969 J)

### Grenzen

Keine Reibung und keine Drehung; der Stoß ist momentan. Die Simulation endet am Ende der Bahn oder am Rand des Tisches.

## Rakete

![Eine Rakete stößt im leeren Weltraum Gas aus; Masse, Beschleunigung und Geschwindigkeit im Zeitverlauf](rocket/preview.png)

Eine Rakete: Sie stößt Masse aus und wird dadurch immer schneller. Stelle die Anfangsmasse, den Treibstoffanteil, die Ausströmgeschwindigkeit und die Brenndauer ein. Zwei Modi stehen zur Wahl:

- **Im leeren Weltraum** (Startansicht): Die Rakete ist von der Seite zu sehen. Das ausgestoßene Gas wird als Punkte dargestellt, die sich mit Geschwindigkeit u aus der Düse bewegen; Sterne ziehen mit der Geschwindigkeit der Rakete vorbei. Der Schub auf die Rakete und die gleich große Gegenkraft auf das Gas sind mit ihren Beträgen eingezeichnet. Die Beschleunigung a = F/m(t) ist als wachsender Pfeil dargestellt. Darunter sieht man die gleichmäßig abnehmende Masse, die zunehmende Beschleunigung und den Geschwindigkeitsverlauf im Vergleich zur Geraden F t/m₀, der die Rakete folgen würde, wenn ihre Masse konstant bliebe.
- **Start von der Erde**: Die Rakete fliegt senkrecht nach oben; die Schwerkraft nimmt mit der Höhe ab, und optional wird auch die Luft berücksichtigt, deren Dichte mit der Höhe sinkt. Das Bild folgt der Rakete und die Höhenskala wächst mit ihr. Dadurch ist sowohl der Start von der Plattform als auch der Aufstieg auf Hunderte Kilometer sichtbar. Schub, Gewichtskraft und Luftwiderstand sind an der Rakete eingezeichnet; Diagramme zeigen diese Kräfte, die Beschleunigung und die Geschwindigkeit während des Brennens.

Die Wiedergabegeschwindigkeit bleibt während eines Durchlaufs konstant (Echtzeit, 5×, 20×, 100×). Angezeigt werden die Geschwindigkeit beim Brennschluss, die ideale Δv = u ln(m₀/m₁), Schub und Massenstrom sowie Masse und Beschleunigung zu Beginn und am Brennschluss. Im Weltraum kommen die Geschwindigkeit bei konstanter Masse und die bis zum Brennschluss zurückgelegte Strecke hinzu. Beim Start von der Erde werden außerdem der durch Schwerkraft und Luftwiderstand verursachte Geschwindigkeitsverlust, der Abhebezeitpunkt, der größte Luftwiderstand samt Höhe, die Höhe beim Brennschluss und der höchste Punkt angezeigt (oder ob die Rakete entkommt). Ist der Schub kleiner als die Gewichtskraft, bleibt sie auf der Plattform, bis genügend Treibstoff verbrannt ist – oder sie hebt nie ab.

### Funktionsweise

Konstanter Massenstrom μ und konstante Ausströmgeschwindigkeit u, Schubkraft F = μu. Im Weltraum werden die exakten Formeln v = u ln(m₀/m(t)) und für die Strecke verwendet. Beim Start von der Erde wird m dv/dt = F − m g(h) − D mit g(h) = g₀R²/(R + h)² und D = ½ρ₀e^(−h/8.5 km) c_w A v² (c_w = 0.5, A = 0.2 m² · (m₀/1 t)^(2/3)) mit Runge-Kutta integriert: während des Brennens in Schritten von 0.01 s. Gleichzeitig werden die beiden Verluste ∫g dt und ∫D/m dt berechnet. Der höchste Punkt wird durch Interpolation innerhalb des letzten Zeitschritts bestimmt.

### Stimmen die Zahlen?

Für 1 t, 80 % Treibstoff, 2500 m/s und 60 s:

- Im Weltraum: 200 000 kleine Gaspakete werden nacheinander ausgestoßen, wobei der Gesamtimpuls jedes Mal erhalten bleibt. Endgeschwindigkeit: 4023.6148 m/s; Vergleichswert u ln(m₀/m₁) = 4023.5948 m/s. Die Abweichung wird bei kleineren Paketen geringer.
- Integrator für den Raketenstart bei konstantem g und ohne Luft: Geschwindigkeit beim Brennschluss 3434.994781 m/s (u ln(m₀/m₁) − g t_b); Höhe beim Brennschluss 71988.0783 m (exakte Formel)
- Mit abnehmender Schwerkraft bei zunehmender Höhe und ohne Luft: höchster Punkt 753.650844 km; derselbe Wert ergibt sich aus der Energieerhaltung nach dem Brennschluss
- Mit Luft: Geschwindigkeit beim Brennschluss 2861.793110 m/s = u ln(m₀/m₁) − ∫g dt − ∫D/m dt; höchster Punkt 508.811234 km, unverändert bei halbierter Schrittweite

### Grenzen

Senkrechter Aufstieg, einstufige Rakete, kein zusätzlicher Schub durch den Druck des Abgasstrahls, einfache exponentielle Atmosphäre; die Simulation endet am höchsten Punkt.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
