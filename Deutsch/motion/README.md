# Bewegung

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Wie sich Körper unter einer Kraft bewegen: ein geworfener Ball und ein Klotz auf einer schiefen Ebene.

**Öffnen:** index.html

## Wurfbewegung

![Ein Ball wird von einer Plattform geworfen; eingezeichnet sind sein höchster Punkt und der Auftreffpunkt](projectile/preview.png)

Wirf einen Ball: Wie weit und wie hoch fliegt er, und wie lange ist er unterwegs? Richte den Pfeil aus (Richtung = Abwurfwinkel zwischen 0° und 90°, Länge = Abwurfgeschwindigkeit) und ziehe die obere Kante der Plattform, um die Abwurfhöhe einzustellen. Lass den Ball dann los; mit Schiebereglern kannst du genaue Werte festlegen. Das Bild markiert den höchsten Punkt und den Auftreffpunkt samt Zeiten auf einem Raster in Metern. Darunter stehen Wurfweite, Flugzeit, Zeit bis zum höchsten Punkt, dessen Höhe über dem Boden sowie Geschwindigkeit und Winkel beim Auftreffen. Angezeigt wird auch der beste Winkel für die aktuelle Geschwindigkeit und Höhe, mit einer Schaltfläche zum Übernehmen. Optionen: Luftwiderstand (proportional zu v²; der Wurf ohne Luftwiderstand ist gestrichelt), Geschwindigkeitspfeile mit ihren Komponenten sowie Erde, Mond oder Mars.

### Funktionsweise

Tennisball (57 g, 6.7 cm, c_w = 0.5). Erde: g = 9.81 m/s², Luftdichte 1.2 kg/m³; Mars: g = 3.71 m/s², Luftdichte 0.020 kg/m³; Mond: g = 1.62 m/s², keine Luft. Die Bahnen werden mit einem Runge-Kutta-Verfahren 4. Ordnung und Zeitschritten von 1/240 s integriert; der Auftreffpunkt wird zwischen den letzten beiden Schritten bestimmt. Ohne Luftwiderstand stammen die Werte aus den exakten Formeln, mit Luftwiderstand aus der berechneten Bahn. Der optimale Winkel mit Luftwiderstand wird durch eine Suche nach dem Goldenen Schnitt bestimmt. Lange Flüge werden schneller abgespielt; die Wiedergabegeschwindigkeit steht in der Ecke.

### Stimmen die Zahlen?

Abwurfhöhe 15 m, Geschwindigkeit 20 m/s und Winkel 30°, ohne Luftwiderstand:

- Wurfweite 52.715414 m (v₀ cos α · T)
- Flugzeit 3.043526 s ([v₀ sin α + √(v₀² sin²α + 2gh)]/g)
- Auftreffgeschwindigkeit 26.349573 m/s (√(v₀² + 2gh))
- Optimaler Winkel bei 15 m Abwurfhöhe und 20 m/s, bestimmt durch Suche der berechneten Wurfweiten: 37.1994° (tan α* = v₀/√(v₀² + 2gh))
- Mit Luftwiderstand: Ein Tennisball, der 3 s aus der Ruhe fällt, erreicht 19.692769 m/s (v_T tanh(gt/v_T))

### Grenzen

Keine Drehung (kein Magnus-Effekt), kein Wind, konstanter Luftwiderstandsbeiwert; die Plattform behindert steile Würfe nicht.

## Schiefe Ebene

![Ein Klotz auf einer schiefen Ebene; seine Gewichtskraft wird in zwei Komponenten zerlegt und die Kräfte entlang der Ebene dem Neigungswinkel gegenübergestellt](incline/preview.png)

Ein Klotz auf einer schiefen Ebene: Rutscht er, und wie schnell? Ziehe den Klotz an den Startpunkt und die obere Ecke der Ebene, um den Neigungswinkel einzustellen. Optional führt ein Seil über eine Rolle am oberen Ende zu einer hängenden Masse. Über Schieberegler lassen sich die Massen, Haft- und Gleitreibung sowie ein anfänglicher Schubs einstellen. Die Kräfte auf den Klotz sind mit ihren Beträgen eingezeichnet (Gewichtskraft, Normalkraft, Haft- oder Gleitreibung, Seilkraft und die beiden Komponenten der Gewichtskraft). Ein Diagramm zeigt die Geschwindigkeit entlang der Ebene im Zeitverlauf. Standardmäßig wird der Ablauf mit einem Viertel der Echtzeit abgespielt; Schaltflächen ermöglichen halbe Geschwindigkeit und Echtzeit. In der Geometrieansicht wird die Gewichtskraft in m₁g sin α entlang und m₁g cos α senkrecht zur Ebene zerlegt. Der rechte Winkel und der Winkel α zwischen Gewichtskraft und senkrechter Komponente sind markiert. Daneben zeigt ein Diagramm die Kräfte entlang der Ebene in Abhängigkeit vom Winkel: die Hangabtriebskraft (mit Seil: |m₂g − m₁g sin α|), die maximale Haftreibung μ_s m₁g cos α und die Gleitreibung μ_k m₁g cos α. Schattiert sind die Winkelbereiche, in denen sich der Klotz bewegt, sowie der Winkel, ab dem die Gewichtskraft überwiegt. Ziehen in diesem Diagramm verändert den Winkel. Unter dem Bild steht, was der Klotz tut (ruhen, abwärts- oder aufwärtsgleiten, anhalten und zurückrutschen), außerdem die Beschleunigung in jeder Phase, alle Kräfte, die Zeit bis zum Ende und die dortige Geschwindigkeit sowie der größte Winkel, bei dem er noch ruht (tan α = μ_s).

### Funktionsweise

Die Bewegung wird in Phasen konstanter Beschleunigung berechnet: Im Ruhezustand entscheidet die Haftreibung, ob der Klotz zu rutschen beginnt. Während des Gleitens wirkt die Reibung entgegen der Geschwindigkeit; bei jedem Anhalten beginnt eine neue Phase. Beide Massen bewegen sich gemeinsam; a = [m₂g − m₁g sin α ∓ μ_k m₁g cos α]/(m₁ + m₂), Seilkraft T = m₂(g − a). Die schiefe Ebene ist 3 m lang; das Seil ist masselos, die Rolle reibungsfrei. Die Simulation endet am Fuß der Ebene, an der Rolle oder wenn die hängende Masse den Boden erreicht.

### Stimmen die Zahlen?

- Ohne Reibung, Neigungswinkel 25°, Start 2.5 m vom Fuß entfernt: Zeit bis zum Fuß der Ebene 1.055631532 s (√(2d/(g sin α)))
- Seil und Reibung, 20°: kinetische Energie am Ende 7.290494554 J; Arbeit aller Kräfte ebenfalls 7.290494554 J (Arbeits-Energie-Satz, im Code nicht verwendet)
- Bei 35° mit 2.5 m/s nach oben geschoben: Weg bis zum Stillstand 0.353461307 m (v₀²/(2g(sin α + μ_k cos α)))
- Neigungswinkel, bei dem der Klotz zu rutschen beginnt, durch Halbierung im Simulationsmodell bestimmt: 24.227745° (arctan μ_s für μ_s = 0.45)

### Grenzen

Konstante Reibungskoeffizienten; der Klotz wird für die Kräfte als Punkt behandelt und kippt nicht um.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
