# K-Means:<br>

## Ablauf K-Means:
wir geben die Anzahl(k) der Cluster vor<br>
jeder Datenpunkt bekommt zufällig zahl zugewisen aus 1 bis k<br>
algorithmus läuft iterativ bis sich die Zuweisung nicht mehr ändert<br>
für jedes Cluster wird ein Zentroid berechnet, dh bei 2 datenpunkten eben die häflte aus x & y = neues Zentroid, kommt nun eine dritter punkt hinzu so wird der zentroid aus 2 Datenpunkten verwendet. der nächste punkt via euklid oder Manhatten<br>
mit jedem neuen Datenpunkt der zu einem Zentroid hinzukommt gibt es eine neue Position für das Zentroid<br>
jener Punkt der dem aktuell betrachteten Zentroid am nächsten liegt wird dem jeweiligen Cluster hinzugefügt => sind alle zentroide bestimmt next round<br>
<hr><hr>

## Pros & Cons:
### Pros:

leicht verständlich<br>
schenll<br>
Skalierbar bei großen Datensätzen<br>
erster Zentrodi wird smart gewählt<br>
<br>
### cons:
Anzahl K muss vorgegeben werden => Anzahl herausfinden ist eine Challenge<br>
kann nur lineare Grenzen feststellen // bei nicht linearen fragen ist K-Mean eine blöde Fragestellung<br>
!!! Outlier-Sensetive<br>
<hr><hr>

