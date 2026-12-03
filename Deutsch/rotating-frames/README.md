# Rotierende Bezugssysteme

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Bewegungen aus Sicht eines mitdrehenden Bezugssystems: Kreisbewegung, Drehteller, Zentrifugal- und Corioliskraft sowie das Foucaultsche Pendel.

**Öffnen:** index.html

## Kreisbewegung

![Ein Ball wird über einen Drehteller geworfen; zu sehen ist die Bewegung von außen und vom Drehteller aus](circular-motion/preview.png)

Bewegung aus Sicht eines mitdrehenden Bezugssystems. Zwei Darstellungen derselben Bewegung in zwei Aufbauten. **Kugel am Faden:** Links sieht man die Bewegung von außen: Die Kugel bewegt sich auf einem Kreis, weil der Faden sie mit F = mv²/r zum Mittelpunkt zieht. Rechts sieht man sie aus Sicht der Hand, die sich mit dem Faden dreht. Die Darstellung ist so ausgerichtet, dass der Faden immer gerade nach vorn (nach oben) zeigt: Die Kugel ruht, und die Zugkraft des Fadens wird durch die Zentrifugalkraft ausgeglichen. Die Kreuze sind feststehende Markierungen im Raum und drehen sich rückwärts. Wird der Faden zu einem beliebigen Zeitpunkt durchtrennt, fliegt die Kugel von außen gesehen tangential geradeaus. Aus Sicht der mitdrehenden Hand driftet sie auf einer Kurve nach außen, beeinflusst durch Zentrifugal- und Corioliskraft. Geschwindigkeit, Fadenlänge (auch durch Ziehen an der Kugel) und Masse sind frei wählbar. Geschwindigkeitspfeil, Kräfte samt Beträgen und Beschleunigung lassen sich ein- und ausblenden. Angezeigt werden ω, Umlaufzeit, Umdrehungen pro Minute, v²/r, Zugkraft des Fadens, Drehimpuls und nach dem Durchtrennen Zeit und Abstand zur Hand. **Über einen Drehteller geworfener Ball:** Eine Person am Rand zielt auf die Mitte. Von außen gesehen fliegt der Ball geradeaus, trägt aber die Geschwindigkeit des Rands mit und verfehlt deshalb die Mitte. Vom Drehteller aus (die werfende Person bleibt immer unten und wirft nach oben) erscheint seine Bahn gekrümmt. Umdrehungen pro Minute, Wurfgeschwindigkeit und Richtung sind frei wählbar. Angezeigt werden Randgeschwindigkeit, Geschwindigkeit vom Raum aus gesehen, geringster Abstand zur Mitte, Zeit auf dem Drehteller und Corioliskraft.

### Funktionsweise

Die rechte Darstellung ergibt sich, indem die linke um ωt zurückgedreht wird. Geschwindigkeiten im mitdrehenden Bezugssystem sind v′ = v − ω × r; die dort eingezeichneten Scheinkräfte sind die Zentrifugalkraft mω²r′ und die Corioliskraft −2mω × v′. Auch nach dem Durchtrennen dreht sich die Hand mit derselben Winkelgeschwindigkeit ω weiter. Danach läuft die Animation höchstens mit einem Viertel der Geschwindigkeit, damit sich die Kurve verfolgen lässt.

### Stimmen die Zahlen?

Bei 3 m/s, 1.2 m und 200 g:

- Nach dem Durchtrennen: Bewegungsgleichung im mitdrehenden Bezugssystem m a′ = mω²r′ − 2mω × v′ (Runge-Kutta, Zeitschritte von 0.1 ms), verglichen mit dem von außen gesehenen geradlinigen Flug, zurückgedreht um ωt: Abweichung nach 1 s nur 1 · 10⁻¹⁴ m
- Der Faden wird als sehr steife Feder modelliert, die allein die Kugel bewegt: mittlere Zugkraft pro Umdrehung 1.499953 N (m v²/r = 1.499953 N)
- Drehimpuls 1 s nach dem Durchtrennen, aus der Lösung im mitdrehenden System zurücktransformiert: 0.720000000 kg m²/s (m r v)

### Grenzen

Draufsicht auf eine horizontale Ebene ohne Schwerkraft; masseloser Faden; die Hand dreht sich mit konstanter Geschwindigkeit.

## Foucaultsches Pendel

![Der Boden unter einem Foucaultschen Pendel mit der sich drehenden Schwingungsebene](foucault/preview.png)

Wie schnell dreht sich die Schwingungsebene eines Foucaultschen Pendels? Wähle einen Ort (Paris, München, Nordpol, Äquator), ziehe das Pendel auf dem Globus oder stelle Breitengrad, Länge und Amplitude ein. Die Hauptansicht zeigt den Boden unter dem Pendel von oben, mit einem am Boden befestigten Kompass, der Bahn des Pendelkörpers und der Ebene, in der es losgelassen wurde. Die Zeit läuft in Echtzeit, eine Minute pro Sekunde oder eine Stunde pro Sekunde. Die Erde kann 500-mal schneller rotieren, um die gekrümmte Pendelbahn sichtbar zu machen. Die Uhr zeigt dann die Erdzeit – das 500-Fache der verstrichenen Pendelzeit –, denn nach dieser Zeitspanne hat sich die Schwingungsebene genauso weit gedreht wie auf der echten Erde. Angezeigt werden die Drehgeschwindigkeit Ω sin φ, die Zeit für eine volle Umdrehung 23.93 h/|sin φ|, die Schwingungsdauer, Schwingungen pro Stunde, die seitliche Verschiebung pro Schwingung und der bisherige Drehwinkel aus der Simulation im Vergleich zu Ω sin φ · t.

### Funktionsweise

Die Gleichungen für kleine Schwingungen im Bezugssystem des Bodens berücksichtigen den vertikalen Anteil der Corioliskraft: ẍ = −ω₀²x + 2Ω sin φ ẏ, ÿ = −ω₀²y − 2Ω sin φ ẋ. Sie werden mit Runge-Kutta und einer Schrittweite von 1/200 einer Periode integriert. Die Richtung der Schwingungsebene wird aus der letzten Pendelschwingung als Hauptachse der Bahn bestimmt.

### Stimmen die Zahlen?

- Paris, 67 m, nach 1 h: Die Ebene hat sich in der Simulation um 11.3004° gedreht; Ω sin φ · (t − T/2) = 11.2999° (die Richtung wird in der Mitte der letzten Schwingung bestimmt)
- Nordpol, 20 m, nach 3 h: 45.1021°; Ω (t − T/2) = 45.1045°
- Energie während dieser 3 h: Änderung 3 · 10⁻⁶ (die Corioliskraft verrichtet keine Arbeit; die übrige Änderung ist ein numerisches Abdriften)

### Grenzen

Kleine Schwingungen, keine Dämpfung; der Zentrifugalanteil der Erdrotation ist in g berücksichtigt.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
