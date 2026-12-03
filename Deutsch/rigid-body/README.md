# Starre Körper

Teil der [Mechanik-Visualisierungen](../README.md) · Lukas Schreyögg · B.Sc. Physik, TU München

Körper, die sich sowohl drehen als auch bewegen: die Rollbahn, die freie Rotation um die Hauptachsen und das Gyroskop. Aus Experimentalphysik 1 und Theoretischer Physik 1 an der TU München.

**Öffnen:** index.html

## Rollrennen

![Ein Klotz, eine Vollkugel, ein Vollzylinder, ein dickwandiges Rohr und ein dünner Ring rollen ein Gefälle hinab](rolling/preview.png)

Welche Form rollt zuerst das Gefälle hinunter? Ein reibungsfreier Klotz, eine Vollkugel, ein Vollzylinder, eine Hohlkugel, ein dickwandiges Rohr und ein dünner Ring starten gemeinsam. Ziehe den oberen Rand des Gefälles, um seine Neigung einzustellen, und wähle den Untergrund (Gummi auf Beton, Holz auf Holz, Stahl auf Eis oder keine Reibung). Bei einem steilen Gefälle und wenig Reibung rutschen die Körper, statt zu rollen. Masse und Größe spielen keine Rolle; entscheidend ist nur, wie weit die Masse von der Drehachse entfernt ist. Neben dem Rennen werden die Geschwindigkeit jedes Körpers über die Zeit, die Aufteilung der Energie in Translation, Rotation und Wärme sowie ein Kräftebild des ausgewählten Körpers angezeigt. Alternativ sind dort die Geschwindigkeiten seiner einzelnen Punkte zu sehen. Angezeigt werden Zielzeiten und Reihenfolge, Beschleunigung, Reibungskraft, Endgeschwindigkeit und Energieanteile.

### Funktionsweise

Mit I = β m r² und Rollen ohne Gleiten (v = ω r) verteilt sich die Energie m g h auf ½ m v² (1 + β). Daher gilt v_end = √(2 g h / (1 + β)); m und r kürzen sich heraus. Aus den Kräften ergeben m a = m g sin α − f und I ω̇ = f r die Beschleunigung a = g sin α / (1 + β) und die Reibungskraft f = m g sin α · β / (1 + β). Dasselbe folgt bei einer Drehung um den Kontaktpunkt mit I_P = I_S + m r² (Steinerscher Satz). Übersteigt die erforderliche Reibung μ m g cos α, rutscht der Körper. Dann verwendet die Seite a = g (sin α − μ cos α); die Reibungswärme entsteht am Kontaktpunkt.

### Stimmen die Zahlen?

α = 20°, L = 2 m, μ = 0.4; die Simulation löst das Kontaktproblem in jedem Zeitschritt (Velocity-Verlet-Verfahren, Δt = 0.25 ms):

- Vollkugel: Zielzeit laut Simulation und nach t = √(2L/a) 1.291914187 s
- Vollzylinder 1.337258229 s, dickwandiges Rohr 1.415221085 s, dünner Ring 1.544132797 s, reibungsfreier Klotz 1.091866772 s; alle Werte stimmen bis auf etwa 10⁻¹³ mit der jeweiligen Formel überein
- Energie am Ziel: Translation + Rotation + Wärme = m g h = 6.710435212 J für jeden Körper

### Grenzen

Starre Körper auf einer starren Oberfläche; kein Rollwiderstand und kein Luftwiderstand; ein Reibungskoeffizient für Haft- und Gleitreibung; gleichförmige Körper. Körper werden größer als maßstabsgetreu gezeichnet, wenn ihr tatsächlicher Radius sonst zu klein wäre, um sie zu erkennen.

## Freie Rotation

![Warum überschlägt sich ein rotierendes Telefon?](free-rotation/preview.png)

**Warum überschlägt sich ein rotierendes Telefon?** Setze den Quader um seine Achse mit dem kleinsten oder größten Trägheitsmoment in Drehung: Er dreht sich stabil weiter. Bei einer Drehung um die mittlere Achse schlägt er dagegen immer wieder um. Ziehe an der Szene, um die Ansicht zu drehen.

Das Modell, seine Grenzen und der Abgleich der numerischen Berechnung mit einem exakten Ergebnis stehen auf der Seite unter *Funktionsweise* und *Prüfung*.

## Kreisel

![Warum fällt ein rotierendes Rad nicht von seiner Halterung?](gyroscope/preview.png)

**Warum fällt ein rotierendes Rad nicht von seiner Halterung?** Das Drehmoment der Schwerkraft lenkt den Drehimpuls seitwärts ab. Dadurch schwingt die Achse herum (Präzession) und nickt auf und ab (Nutation), statt einfach herunterzufallen. Ziehe am Rad, um seine Neigung einzustellen; ziehe an anderer Stelle, um die Ansicht zu drehen.

Das Modell, seine Grenzen und der Abgleich der numerischen Berechnung mit einem exakten Ergebnis stehen auf der Seite unter *Funktionsweise* und *Prüfung*.

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.
