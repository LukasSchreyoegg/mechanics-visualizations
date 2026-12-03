# Schwingungen

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Dinge, die schwingen: ein erzwungener Oszillator mit Resonanz, das Pendel bei großen Auslenkungen, zwei gekoppelte Pendel, das chaotische Doppelpendel und eine Schaukel, die durch Bewegung ihres Aufhängepunkts angetrieben wird.

**Öffnen:** index.html

## Erzwungener Oszillator

![Ein Klotz an einer Feder mit x(t) und der Resonanzkurve](oscillator/preview.png)

Wann schwingt ein Oszillator am stärksten? Ein Klotz an einer Feder mit Dämpfer, auf den die Kraft F₀ cos Ωt wirkt. Zwei Tastenreihen bestimmen die Ansicht: erzwungene oder freie Schwingung (ohne Antrieb) sowie den Dämpfungsfall: ungedämpft, unterkritisch, kritisch oder überkritisch. Die Dämpfungstasten legen die Dämpfung relativ zum kritischen Wert 2√(km) fest und bleiben daher passend, wenn du Masse oder Federkonstante änderst; der Dämpfungsregler kann dazwischen frei eingestellt werden. Einstellbar sind Masse, Federkonstante, Dämpfung, Antriebsamplitude und -frequenz (auch durch Ziehen in der Resonanzkurve). Alternativ kannst du den Klotz an eine andere Startposition ziehen. Unter dem Klotz ist seine Position während der letzten 20 s dargestellt, einschließlich Einschwingvorgang, Schwebungen und stationärer Amplitude. Für einen freien, unterkritisch gedämpften Klotz wird auch die abklingende Hüllkurve gezeigt. Rechts stehen Resonanzkurve A(Ω) und Phasenverschiebung φ(Ω). Angezeigt werden stationäre Amplitude, ω₀, Dämpfung und Dämpfungsfall, ω_d, Resonanzfrequenz und Amplitude dort, Güte, Phasenverschiebung, statische Auslenkung, Abklingzeit des Einschwingvorgangs, Schwebungsdauer und mittlere zugeführte Leistung.

### Funktionsweise

Die Seite verwendet die exakte Lösung von m ẍ + b ẋ + kx = F₀ cos Ωt: die stationäre Antwort A cos(Ωt − φ) zusammen mit der freien Lösung für die gewählte Startposition, für alle Dämpfungsfälle. Mit γ = b/2m schwingt das System bei fehlender oder unterkritischer Dämpfung mit ω_d = √(ω₀² − γ²) unter der Hüllkurve e^(−γt). Bei kritischer Dämpfung (γ = ω₀) kehrt es möglichst schnell zurück, ohne über die Ruhelage hinauszuschwingen; bei überkritischer Dämpfung nähert es sich mit zwei reellen Abklingraten langsam wieder der Ruhelage.

### Stimmen die Zahlen?

- Position nach 10 s (Antrieb mit 2.8 rad/s, ω₀ = 3.162 rad/s, Startposition 5 cm), Runge-Kutta: −53.354764271 cm; stimmt mit der exakten Lösung überein
- Stationäre Amplitude bei Ω_res und γ = 0.5/s, bestimmt aus einer 62-s-Simulation: 32.025631 cm; Formel F₀/(2mγω_d) ergibt 32.025631 cm
- Freie gedämpfte Schwingung: verbleibende Energie nach einer Periode 0.671942591; e^(−2γT_d) = 0.671942591

### Grenzen

Lineare Feder, Dämpfung proportional zur Geschwindigkeit, keine Reibung auf dem Boden.

## Pendel

![Ein Pendel neben seiner Kleinwinkelnäherung; die Schwingungsdauer wird der Amplitude gegenübergestellt](pendulum/preview.png)

Wie viel langsamer ist eine große Auslenkung? Ziehe das Pendelgewicht auf einen beliebigen Winkel bis 179° oder ziehe im Diagramm der Schwingungsdauer über der Amplitude. Daneben schwingt ein Pendel mit derselben Amplitude nach der Kleinwinkelnäherung – überlagert oder nebeneinander dargestellt. Die beiden Bewegungen laufen auseinander; jedes Pendel zählt seine Schwingungen. Voreinstellungen: Pendeluhr (5°), Sekundenpendel, 90° und fast aufrecht. Länge, Masse und Himmelskörper (Erde, Mond oder Mars) lassen sich frei wählen. Pfeile zeigen Geschwindigkeit, Gewichtskraft und Seilkraft; die Wiedergabe lässt sich verlangsamen oder beschleunigen. Rechts stehen Schwingungsdauer in Abhängigkeit von der Amplitude (exakt, mit 1 + θ₀²/16 und mit dem logarithmischen Grenzwert nahe der oberen Lage) sowie beide Winkel im Zeitverlauf. Angezeigt werden die exakte Schwingungsdauer, T₀ = 2π√(ℓ/g), die Verlängerung der Schwingung gegenüber der Näherung, deren Fehler, die Zahl der Schwingungen bis die beiden Pendel um eine halbe Schwingung auseinanderliegen, die Höchstgeschwindigkeit und die Seilkraft am tiefsten und am Umkehrpunkt (oberhalb von 90° würde ein Seil schlaff werden).

### Funktionsweise

Die Bewegungsgleichung θ̈ = −(g/ℓ) sin θ wird in Echtzeit mit Runge-Kutta integriert. Für die exakte Schwingungsdauer T = 4√(ℓ/g) K(sin θ₀/2) wird das vollständige elliptische Integral mithilfe des arithmetisch-geometrischen Mittels berechnet. Nahe der oberen Lage wächst T/T₀ ≈ (2/π) ln(8/(π − θ₀)) unbegrenzt an. Die Seilkraft beträgt mg(3 cos θ − 2 cos θ₀).

### Stimmen die Zahlen?

- Losgelassen bei 120° (ℓ = 1 m): Schwingungsdauer laut Simulation 2.754089829 s und laut elliptischem Integral ebenfalls 2.754089829 s
- Energie E/(mℓ²) nach 10 Schwingungen: 4.9050000000 1/s², unverändert
- Bei 10°: T/T₀ = 1.0019071881 aus K; die Reihenentwicklung 1 + θ₀²/16 + 11θ₀⁴/3072 ergibt 1.0019071815 (der nächste Term beträgt etwa 7 · 10⁻⁹)
- Bei 179.5°: T/T₀ = 4.342286 aus K; der logarithmische Grenzwert ergibt 4.342266

### Grenzen

Punktmasse an einer masselosen Stange, keine Reibung, keine Luft.

## Gekoppelte Pendel

![Zwei durch eine Feder verbundene Pendel mit ihren Auslenkungen und Energieanteilen](coupled-pendulums/preview.png)

Wie wird die Energie zwischen den Pendeln ausgetauscht? Zwei gleiche Pendel sind durch eine Feder verbunden. Ziehe die Pendelkörper, um die Anfangslage zu wählen; verschiebe die Feder an den Stangen nach oben oder unten oder wähle eine Voreinstellung (nur links, gleichphasig, gegenphasig). Federkonstante, Federhöhe, Pendellänge und Masse lassen sich einstellen. Kleine Darstellungen daneben zeigen die beiden Eigenschwingungen mit ihren Frequenzen. Unten siehst du die Auslenkungen beider Pendel mit ihrer langsamen Hüllkurve oder die beiden Normalkoordinaten sowie die Energie jedes Pendels und der Feder im Zeitverlauf. Gleichphasig und gegenphasig behalten ihre Form bei; bei jeder anderen Anfangslage wandert die Energie vom einen Pendel zum anderen und zurück. Angezeigt werden die Frequenzen beider Eigenschwingungen, die Schwebungsdauer, die Zeit für den Energieaustausch, die dafür nötige Zahl von Schwingungen, die Kopplungsstärke und der größte Energieanteil, der übertragen werden kann.

### Funktionsweise

Für kleine Winkel zerfallen die Bewegungsgleichungen in die Summe und die Differenz der beiden Winkel. Diese schwingen mit ω₁ = √(g/ℓ) und ω₂ = √(g/ℓ + 2kd²/(mℓ²)); d ist die Höhe der Feder unterhalb der Aufhängepunkte. Je höher die Feder angebracht ist, desto schwächer ist die Kopplung. Die Seite verwendet diese exakte Lösung.

### Stimmen die Zahlen?

- Linker Winkel nach 30 s (k = 2 N/m bei d = 0.7 ℓ, Start nur links), Runge-Kutta: 1.140709628°; die Lösung aus den Eigenschwingungen ergibt 1.140709627°
- Gesamtenergie nach 30 s unverändert (0.1643410980 J)
- Periodendauer der gegenphasigen Eigenschwingung laut Simulation 1.831435537 s; 2π/√(g/ℓ + 2kd²/(mℓ²)) = 1.831435537 s

### Grenzen

Kleine Auslenkungen, masselose Feder, keine Reibung.

## Doppelpendel

![Zwei Doppelpendel mit winzig unterschiedlicher Anfangsauslenkung; ihre Abweichung ist logarithmisch skaliert](double-pendulum/preview.png)

Wie schnell wächst ein winziger Unterschied? Zwei Doppelpendel, weiß und grau, starten nahezu gleich: Die untere Stange des grauen Pendels ist um δ = 10⁻⁹ bis 10⁻¹ rad weiter gedreht. Überlagert wird der Moment sichtbar, ab dem sich die Bewegungen trennen; alternativ können sie nebeneinander dargestellt werden. Ziehe die weißen Pendelkörper oder stelle die Anfangslage, die obere Länge sowie das Verhältnis von Längen und Massen mit Schiebereglern ein. Voreinstellungen: kleine Schwingung, die beiden Eigenschwingungen (sie bleiben beieinander), beide Stangen waagerecht, hohe Anfangslage und eine wilde Bewegung. Während des Ablaufs misst die Seite den Lyapunov-Exponenten λ. Die Diagramme zeigen die Abweichung auf logarithmischer Skala samt Vorhersage δe^(λt) und die horizontale Position der beiden unteren Pendelkörper. Angezeigt werden der Zeitpunkt, an dem sie sichtbar auseinanderlaufen, und die Vorhersage dafür aus λ; außerdem λ und Verdopplungszeit, aktuelle Abweichung, Frequenzen und Formen der beiden Eigenschwingungen, ob eine der Stangen überschlagen kann und wie gut die Integration die Energie erhält.

### Funktionsweise

Die Lagrange-Gleichungen des Doppelpendels werden für beide Pendel mit denselben Zeitschritten von höchstens 1/2000 s mithilfe von Runge-Kutta integriert. Eine dritte Kopie mit einem anfänglichen Abstand von 10⁻⁸ wird alle 0.05 s zurückskaliert; aus den Logarithmen ihrer Verschiebung geteilt durch die Zeit ergibt sich λ (Methode von Benettin). Die Abweichung erreicht 0.1 rad nach etwa ln(0.1/δ)/λ. Die Eigenschwingungen ergeben sich aus m₁ℓ₁ℓ₂ω⁴ − (m₁ + m₂)g(ℓ₁ + ℓ₂)ω² + (m₁ + m₂)g² = 0. Eine Stange kann sich nur überschlagen, wenn die Energie 2m₂gℓ₂ (untere Stange) beziehungsweise 2(m₁ + m₂)gℓ₁ (obere Stange) übersteigt.

### Stimmen die Zahlen?

- Energie nach 20 s bei einer wilden Anfangslage (120°, −20°): 30.021615389 J; zu Beginn waren es 30.021615390 J
- Kleine Schwingungen in den beiden Formen der Eigenschwingungen (gleiche Massen und Längen): Perioden 2.6210524 s und 1.0856755 s; die lineare Theorie 2π/√(g/ℓ (2 ∓ √2)) ergibt dieselben Werte
- Ungleiches Pendel (m₂/m₁ = 0.5, ℓ₂/ℓ₁ = 1.5), schnellere Eigenschwingung: 1.4185034 s laut Simulation und quartischer Gleichung

### Grenzen

Punktmassen an masselosen Stangen, keine Reibung. Sobald die Abweichung auf etwa 10⁻¹³ der Winkel angewachsen ist, wirken sich auch Rundungsfehler aus.

## Parametrische Resonanz

![Ein Pendel mit beweglichem Aufhängepunkt und Stabilitätsdiagramm](parametric/preview.png)

Wie kommt eine Schaukel in Gang? Der Aufhängepunkt eines Pendels bewegt sich auf und ab, wie bei einem Kind, das die Schaukel mit Körperbewegungen antreibt. Stelle die Antriebsfrequenz als Vielfaches der Eigenfrequenz des Pendels ein, die Amplitude des Aufhängepunkts (maßstabsgetreu dargestellt, auch durch Ziehen am Endanschlag veränderbar), den Anfangswinkel, die Dämpfung und die Pendellänge. Oder ziehe den Ring im Diagramm, in dem Bereiche markiert sind, in denen kleine Schwingungen anwachsen. Voreinstellungen: Anregung mit doppelter Frequenz, knapp außerhalb des instabilen Bereichs, zweite Instabilitätszunge bei Ω = ω₀, unterhalb der Dämpfungsschwelle und ohne Anregung. Bei der doppelten Pendelfrequenz wächst eine zunächst winzige Schwingung exponentiell an; bei großen Auslenkungen verliert sie ihre Synchronität und wächst nicht weiter. Das Winkeldiagramm zeigt θ(t) und gestrichelt die lineare Mathieu-Gleichung oder die Amplitude auf logarithmischer Skala samt vorhergesagtem Wachstum. Angezeigt werden Anregungsstärke h = aΩ²/g, beide Frequenzen, die Wachstumsrate kleiner Schwingungen (nach Floquet-Theorie und gemessen), die Breite des instabilen Bereichs, die Schwelle h > 4γ/ω₀ und der bisher größte Winkel.

### Funktionsweise

Im Bezugssystem des Aufhängepunkts pulsiert die Schwerkraft: θ̈ + 2γθ̇ + ω₀²(1 + h cos Ωt) sin θ = 0. Die Animation integriert diese nichtlineare Gleichung und parallel dazu die lineare Mathieu-Gleichung. Für jeden Punkt im Stabilitätsdiagramm wird die lineare Gleichung über eine Antriebsperiode integriert. Bereiche, in denen ein Floquet-Multiplikator größer als 1 ist, sind schattiert. Nahe Ω = 2ω₀ + ε wachsen kleine Schwingungen mit μ = ½√((hω₀/2)² − ε²) − γ.

### Stimmen die Zahlen?

- Wachstumsrate bei Ω = 2ω₀ und h = 0.02: 0.0049999 pro Einheit ω₀t; Theorie erster Ordnung h/4 = 0.005
- Mit Dämpfung γ = 0.004 ω₀: 0.0010000; h/4 − γ/ω₀ = 0.0010000
- Oberer Rand des instabilen Bereichs für h = 0.02: 2.0099874; Näherung zweiter Ordnung √(4 + 2h + h²/8) = 2.0099876
- Die nichtlineare Simulation wächst ausgehend von 10⁻⁶ rad bei h = 0.3 zwischen der 20. und der 30. Antriebsperiode um den Faktor 10.485737; der Floquet-Multiplikator sagt 10.485788 voraus

### Grenzen

Punktmasse an einer masselosen Stange, Dämpfung proportional zur Geschwindigkeit, exakt sinusförmig bewegter Aufhängepunkt. Das Stabilitätsdiagramm gilt für kleine Schwingungen.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
