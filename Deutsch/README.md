# Visualisierungen zur Mechanik

Lukas Schreyögg · Physik B.Sc., TU München

An der TU München habe ich Experimentalphysik 1 und Theoretische Physik 1 (klassische Mechanik) belegt. Ich wollte die Situationen aus Vorlesungen und Übungsaufgaben nicht nur berechnen, sondern auch ausprobieren. Deshalb entwickle ich für jedes Thema eine interaktive Seite: eine Szene, in der du die Parameter selbst einstellst und Messwerte abliest, das zugrunde liegende Modell und einen Vergleich der numerischen Berechnung mit einem exakten Ergebnis.

**Ausprobieren:** index.html

## Themen

Die Seiten sind nach Themen gruppiert. Zu jeder Gruppe gibt es eine Übersichtsseite und eine README-Datei mit Details, Prüfungen und den Grenzen jeder Seite.

- **[Bewegung](motion/README.md)**: Wurfbewegung mit Abwurfhöhe, Winkel und Geschwindigkeit; ein Klotz auf einer schiefen Ebene mit Reibung und einer Rolle
- **[Energie und Impuls](energy-momentum/README.md)**: Eine Kugel auf einer verformbaren Bahn mit Umkehrpunkten und Schwingungsdauer; Stöße auf einer Bahn oder einem Tisch; die Rakete
- **[Rotierende Bezugssysteme](rotating-frames/README.md)**: Eine Kugel am Faden und eine Kugel über einem Drehteller, betrachtet von außen und mitrotierend; das Foucaultsche Pendel
- **[Bahnen](orbits/README.md)**: Keplerbahnen um die Sonne oder die Erde mit frei wählbarem Start; Streuung von α-Teilchen an einem Atomkern, von Kometen an der Sonne und einer Billardkugel; dazu die Rutherford-Formel
- **[Schwingungen](oscillations/README.md)**: Freie und erzwungene Schwingungen mit Resonanz und allen Dämpfungsfällen; das Pendel bei großen Auslenkungen; gekoppelte Pendel; das chaotische Doppelpendel; parametrische Resonanz
- **[Starre Körper](rigid-body/README.md)**: Ein Rollrennen von Kugel, Zylinder, Rohr, Ring und gleitendem Klotz mit Rollen und Gleiten; freie Drehung um die Hauptachsen (Tennis-Schläger-Theorem); der Kreisel mit Präzession und Nutation
- **[Wellen](waves/README.md)**: Pulse, gezupfte Schwingungen und stehende Wellen auf einer Saite; ein Wellenpaket mit Gruppen- und Phasengeschwindigkeit; der Doppler-Effekt und der Mach-Kegel
- **[Strömungen](fluids/README.md)**: Bernoulli-Gleichung im Venturirohr; viskose Strömung im Rohr und eine Kugel mit ihrer Stokes-Endgeschwindigkeit; Auftrieb
- **[Analytische Mechanik](analytical-mechanics/README.md)**: Das Prinzip der kleinsten Wirkung; eine Perle auf einem rotierenden Reifen; der Phasenraum und der Satz von Liouville

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.

## Entstehung

Ich habe dieses Projekt gemeinsam mit Claude (Anthropic) als Programmierassistent entwickelt. Die Idee, die Auswahl der Darstellungen und die Überprüfungen der Physik stammen von mir. Den größten Teil des JavaScript-Codes hat Claude geschrieben.
